# Spec: `platform`

- Status: **Revised — awaiting review**
- Module id: `platform`
- Date: 2026-11-23
- Depends on: —
- Implements: brief §14 Phase 0 (foundation), FR-12 (operability), NFR (security, observability, maintainability)
- Capability map: `CAPABILITY-MAP.md`

## Objective

Build the foundation every other module sits on and owns no business logic:

- the four-project solution (Worker deferred) and build settings;
- configuration validated once at boot, failing closed;
- one error contract (envelope + stable codes) and one exception handler;
- correlation ids end to end;
- structured JSON logging with redaction;
- liveness and readiness;
- the transaction boundary and tenancy ports every command goes through;
- PostgreSQL roles, a migration pipeline, and the CI gates that prove them;
- Docker Compose, and architecture tests that keep module boundaries honest.

**Who it serves:** the engineers (and agents) building `tenancy`, `ledger`,
`posting`, `integrity`, `events`, `reconciliation`. Success is that they inherit a
correct, fenced foundation instead of re-deciding it per module.

**Done looks like:** an unauthenticated probe endpoint returns the canonical
envelope carrying a correlation id; the app refuses to start on a placeholder
secret; migrations apply from an empty database as the migrator while the app
role cannot DDL; CI runs all of it on a clean checkout.

## Assumptions I'm making — correct me now

1. .NET **10.0.301**, PostgreSQL **18** (`postgres:18-alpine`), EF Core 10 + Npgsql.
2. **One host in this phase: `LedgerCore.Api`.** `LedgerCore.Worker` is scaffolded
   when `events` needs delivery or the sweep — not before (brief §8: no empty
   folders for unbuilt concepts).
3. **Four product projects now:** Api, Application, Domain, Infrastructure. The
   fifth (`Worker`) joins with `events`.
4. Docker engine runs in **WSL2**; CI runs on GitHub Actions (Ubuntu, Docker available).
5. No browser client → CORS closed by default (no wildcard).
6. Money is `long` minor units; handled by other modules, not exercised here.
7. `/api/v1` URL prefix for all endpoints.
8. FluentValidation is used for **request shape only**; it is listed by the
   playbook, not the brief, and business rules never live in a validator.

## Tech stack

| Concern | Choice |
| --- | --- |
| Runtime | .NET 10 (pinned via `global.json`) |
| Web | ASP.NET Core Minimal APIs, endpoint groups per module |
| Data | EF Core 10 + Npgsql, PostgreSQL 18, `timestamptz` everywhere |
| Migrations | EF Core migrations + `dotnet ef migrations bundle`; no `EnsureCreated`, no auto-DDL |
| Validation | FluentValidation for request shape (endpoint filter); business rules return `Result<T>` |
| Logging | Serilog → JSON console; OpenTelemetry tracing wired later (Phase 9) |
| API docs | `Microsoft.AspNetCore.OpenApi`, emitted at build, diffed in CI |
| Tests | xUnit, Testcontainers (CI), NetArchTest; Respawn limited to mutable infra tables (ADR-0015) |
| Packaging | Central package management (`Directory.Packages.props`), committed lock files |

## Commands

```powershell
# Tools + restore / build / format
dotnet tool restore
dotnet restore --locked-mode
dotnet build LedgerCore.slnx -warnaserror
dotnet format LedgerCore.slnx --verify-no-changes

# Tests
dotnet test tests/LedgerCore.UnitTests
$env:LEDGERCORE_TEST_DB = "Host=localhost;Port=5434;Database=ledgercore_test;Username=ledgercore_app;Password=..."
dotnet test tests/LedgerCore.IntegrationTests
dotnet test tests/LedgerCore.ArchitectureTests

# Database (Docker in WSL2)
wsl docker compose up -d postgres
wsl docker compose down
$env:ConnectionStrings__Migrator = "Host=localhost;Port=5434;Database=ledgercore;Username=ledgercore_migrator;Password=..."
dotnet ef database update --project src/LedgerCore.Infrastructure --startup-project src/LedgerCore.Api
dotnet ef migrations bundle --project src/LedgerCore.Infrastructure --startup-project src/LedgerCore.Api -o ./artifacts/efbundle

# Run
dotnet run --project src/LedgerCore.Api --urls http://0.0.0.0:5080

# Gates
dotnet ef migrations has-pending-model-changes --project src/LedgerCore.Infrastructure --startup-project src/LedgerCore.Api
gitleaks detect --redact
dotnet list package --vulnerable --include-transitive
```

`.env.example` documents every variable; real values never enter the repo.

## Project structure

```
LedgerCore/
  LedgerCore.slnx                # .NET 10 default solution format
  global.json                    # pin SDK 10.0.301
  Directory.Build.props          # nullable, warnings-as-errors, EnforceCodeStyleInBuild, analyzers
  Directory.Packages.props       # central package versions
  .editorconfig                  # so dotnet format has teeth
  .env.example
  CONSTRAINTS.md                 # quality floor (playbook Appendix A)
  docker-compose.yml
  docker/postgres/init/00-roles.sql
  openapi/v1.json                # generated, committed, CI-diffed
  src/
    LedgerCore.Api/              # host: pipeline, endpoints registration, health
    LedgerCore.Application/      # use cases, IUnitOfWork, ITenantContext, Result/Error, ports
    LedgerCore.Domain/           # entities, value objects, no I/O
    LedgerCore.Infrastructure/   # DbContext, Npgsql, migrations, adapters, RLS interceptor
  tests/
    LedgerCore.UnitTests/
    LedgerCore.IntegrationTests/ # Testcontainers or LEDGERCORE_TEST_DB (ADR-0015)
    LedgerCore.ArchitectureTests/# NetArchTest rules
  docs/                          # public: architecture, decisions, api, operations
  docs-local/                    # private ledger (ignored)
```

`LedgerCore.Worker/` is added when `events` lands. No empty folders before then.

## Code style

Nullable reference types on, warnings are errors, `EnforceCodeStyleInBuild` with an
`.editorconfig`, no `dynamic`, no null-forgiving `!` to hide a real null,
`async`/`await` end to end. Endpoints are one-liners over one application call and
one result mapping — no decisions:

```csharp
// LedgerCore.Api/Endpoints/ProbeEndpoints.cs
internal static class ProbeEndpoints
{
    public static IEndpointRouteBuilder MapProbeEndpoints(this IEndpointRouteBuilder app)
    {
        app.MapGet("/api/v1/probe", (IProbeService probe) => probe.Ping().ToHttpResult())
           .WithName("Probe")
           .AllowAnonymous();
        return app;
    }
}
```

- Endpoints: parsing, status mapping, nothing else.
- Application: rules, transaction boundary, returns `Result<T>`.
- Repository: queries for its own module's entities; joins the caller's transaction.
- Domain: no HTTP, EF, or PostgreSQL references.
- DTOs are `record`s; money is `long`, never `double`/`decimal`.

Two filters do all cross-cutting work in one place: request validation (FluentValidation,
shape only) and `Result`→envelope mapping. Business rejections (`insufficient funds`,
`account closed`, `hold not pending`) are `Result` failures from Domain/Application,
never validator failures.

## Transaction boundary and tenancy ports

Nothing in a module opens a transaction directly. `platform` provides two ports in
`LedgerCore.Application` and their EF implementations in `LedgerCore.Infrastructure`:

- `ITenantContext` — the current `tenant_id`, populated by `tenancy` right after
  authentication. A scoped value, not ambient process state.
- `IUnitOfWork.ExecuteAsync(work)` — begins a transaction, runs
  `set_config('app.tenant_id', …, true)`, invokes `work`, commits or rolls back.

Every command and every read goes through `IUnitOfWork` (reads use a read-only
transaction). `platform` owns the mechanism; `tenancy` owns the tenant value.
Idempotency is **inside** this boundary, not middleware (ADR-0007).

## Configuration

One typed settings object, validated at boot; nothing reads environment
variables outside it. The process refuses to start when:

- a required value is missing or malformed;
- a secret is a known placeholder (`changeme`, `secret`, `your-…`, empty);
- production runs with TLS verification off, wildcard CORS, or debug docs on;
- the **database session** timezone is not UTC (queried and checked at boot).

We deliberately do **not** assert the process timezone: a Windows dev machine is
not UTC. Correctness comes from `timestamptz` columns, `DateTimeOffset`, an
injected `TimeProvider`, and a UTC database session (Npgsql `Timezone=UTC` plus a
boot assertion on `SHOW timezone`).

| Key | Type | Secret | Notes |
| --- | --- | --- | --- |
| `ConnectionStrings__App` | string | yes | runtime role, RLS applies |
| `ConnectionStrings__Migrator` | string | yes | migrations only |
| `ASPNETCORE_ENVIRONMENT` | enum | no | `Development` / `Test` / `Production` |
| `Api__Port` | int | no | binds `0.0.0.0` in a container |
| `Logging__MinimumLevel` | enum | no | default `Information` |
| `RateLimiting__PermitLimit` / `WindowSeconds` | int | no | global limiter |

`.env.example` mirrors this table with placeholders. No config exists for systems
that are not built yet.

## Error contract

One envelope for success and one for failure, produced by one filter and one
exception handler (`API-03`, `API-04`).

```jsonc
// success
{ "success": true, "message": "ok", "data": { }, "error": null,
  "meta": { "requestId": "018f3c…", "timestamp": "2026-11-23T10:00:00Z" } }

// failure
{ "success": false, "message": "Request validation failed", "data": null,
  "error": { "code": "VALIDATION_ERROR", "message": "Request validation failed",
             "details": [{ "field": "amountMinor", "issue": "must be greater than zero" }] },
  "meta": { "requestId": "018f3c…", "timestamp": "2026-11-23T10:00:00Z" } }
```

Base catalogue (stable, public contract; renaming is breaking):

| Code | HTTP | When |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | malformed or failed request-shape validation |
| `UNAUTHENTICATED` | 401 | missing/invalid/revoked key — **identical** for unknown and wrong so prefixes do not leak |
| `FORBIDDEN` | 403 | authenticated, not allowed |
| `NOT_FOUND` | 404 | absent **or not yours** (never 403 for another tenant's id) |
| `CONFLICT` | 409 | conflict / lost update / idempotency body mismatch |
| `UNPROCESSABLE` | 422 | well-formed but rejected by a domain rule |
| `RATE_LIMITED` | 429 | throttle; sends `Retry-After` |
| `INTERNAL_ERROR` | 500 | ours; detail in the log only, never in the body |
| `SERVICE_UNAVAILABLE` | 503 | dependency down (readiness) |

Each module registers its own **specific** codes under these families — e.g.
`INSUFFICIENT_FUNDS` and `ACCOUNT_CLOSED` (422), `HOLD_NOT_PENDING` (409),
`IDEMPOTENCY_KEY_MISMATCH` (409). Modules own a code registry; the HTTP status
derives from the family unless a code overrides it. Renaming a published code is
a breaking change.

No stack trace, SQL fragment, class name or constraint name ever reaches a client
(`SEC-14`). Business rejections are expected outcomes: the application returns
`Result<T>` with an `Error(code, message, details)`, not exceptions. Exceptions
are for the unexpected and are caught by the single handler.

## Correlation and logging

Pipeline order (`ARCH-12`, `ARCH-14`), applied globally:

```
correlation id → security headers → rate limiter → authentication →
authorization → request validation → handler → envelope → exception handler
```

Idempotency is intentionally **not** a pipeline stage: the HTTP layer reads the
`Idempotency-Key` header and passes it into the application command, which applies
it inside the transaction so the record and the effect commit together (FR-06,
ADR-0007).

- Honour inbound `X-Request-Id`; generate a UUIDv7 if absent; echo it in
  `meta.requestId`, every log line, and outbound calls.
- Serilog JSON to console, enriched with `requestId`, `tenantId`, route.
- Redaction list: `Authorization`, cookies, API keys, webhook secrets, passwords,
  tokens. Do not build a log string containing a secret in the first place.
- Business-critical events logged explicitly (auth success/failure, permission
  denial), not inferred from request logs.

## Health

| Endpoint | Meaning |
| --- | --- |
| `GET /health/live` | process is alive; no dependencies |
| `GET /health/ready` | DB reachable **as the app role** and no pending migrations; else 503 |
| `GET /health` | alias of readiness (brief lists it) |

Readiness reads applied migrations from `__EFMigrationsHistory`, so the app role
gets `SELECT` on that table (granted by the first migration, once EF creates it).
Readiness never uses the migrator role and never returns secret detail.

## Database roles and migrations

Roles, grants, RLS, the definer role and immutability follow
`docs/decisions/ADR-0012-tenancy-isolation.md`. This module delivers the mechanics:

- `docker/postgres/init/00-roles.sql` creates `ledgercore_migrator`,
  `ledgercore_app`, `ledgercore_worker`, and `ledgercore_definer`
  (`NOLOGIN BYPASSRLS`, owns the scoped definer functions), plus
  `GRANT ledgercore_definer TO ledgercore_migrator` so migrations can assign
  function ownership. Passwords come from environment variables; Testcontainers
  runs the same script.
- The app never creates schema. Migrations run as the migrator via
  `dotnet ef migrations bundle`, a separate deploy step (PD12).
- **Forward-only in production.** `Down` is implemented and tested only where it
  cannot lose data; destructive `Down` is documented as unsupported. Schema changes
  that break use expand/contract. (Deviation from playbook `DATA-15`, recorded.)
- CI proves: the bundle applies to an empty database; `has-pending-model-changes`
  is empty (schema drift); the app role cannot run DDL; readiness can read the
  history table; the bootstrap creates all four roles.
- **Data migrations under `FORCE` RLS:** a backfill run as the migrator sees zero
  rows. Either loop tenants with `set_config` per tenant, or temporarily
  `ALTER TABLE … NO FORCE ROW LEVEL SECURITY` in a controlled window and restore
  it. Assert affected-row counts so a silent no-op fails the migration.
- Migration filenames are timestamp-ordered; CI fails if two share a timestamp or
  a new one sorts before the last applied.

## CI gates (GitHub Actions, Ubuntu)

1. `dotnet restore --locked-mode`
2. `dotnet build -warnaserror`
3. `dotnet format --verify-no-changes`
4. Architecture tests (NetArchTest)
5. Unit tests
6. Integration tests against Testcontainers PostgreSQL
7. Migration bundle applied from empty; drift check; role/bootstrap test
8. `gitleaks` (secrets) and `dotnet list package --vulnerable`
9. Regenerate OpenAPI and fail on diff (`openapi/v1.json` committed)
10. Upload test results and OpenAPI as artifacts

A red gate blocks the merge; a skipped test is reported as not-green.

## Testing strategy

- **Unit** (beside source): config refusals (placeholder, missing, DB session not
  UTC), error-code mapping, envelope shape, correlation-id generation, `Result`
  mapping, the validation filter, `IUnitOfWork` setup.
- **Integration** (real PostgreSQL; Testcontainers on CI, `LEDGERCORE_TEST_DB`
  locally): boot the host, hit probe endpoints, assert status + envelope + echoed
  correlation id; readiness fails when the DB is unreachable; migrations, drift,
  and role bootstrap. Tests isolate by **unique tenant per test**; ledger tables
  are never cleaned (see ADR-0015).
- **Architecture** (NetArchTest): Domain references no Infrastructure/EF/ASP.NET;
  Application references no Infrastructure; module namespaces do not cross.
- **Test DB guard:** when `LEDGERCORE_TEST_DB` is set, the suite refuses to run
  unless the database name contains `ledgercore_test` and is not the configured
  dev database. Respawn is used only on mutable infrastructure tables, never on
  immutable ledger tables (its `DELETE`/`TRUNCATE` would hit the triggers).

## Boundaries

- **Always:** build + tests before commit; return the canonical envelope; add a
  migration with every entity change; use `DateTimeOffset`/`timestamptz` and a UTC
  DB session; cite rule IDs in PRs.
- **Ask first:** add a NuGet package; change CI or a gate; change the error
  catalogue; change a database role or grant.
- **Never:** `EnsureCreated`/auto-DDL; log a secret; put business logic in an
  endpoint or a validator; float money; commit a secret; skip or weaken a test;
  commit/push without explicit permission.

## Success criteria

- [ ] `dotnet build LedgerCore.slnx -warnaserror` and `dotnet format --verify-no-changes` are clean.
- [ ] The app refuses to boot on a placeholder secret, a missing value, or a non-UTC **database session**; a non-UTC Windows process still boots.
- [ ] A probe endpoint returns the canonical envelope with a correlation id, echoed in the header and logs.
- [ ] `/health/live` is independent of the DB; `/health/ready` returns 503 when the DB is down and can read `__EFMigrationsHistory` as the app role.
- [ ] Migrations apply from an empty database as `ledgercore_migrator` via the bundle; the app role is refused DDL.
- [ ] `has-pending-model-changes` is empty; forward-only policy is documented and enforced.
- [ ] The bootstrap creates all four roles; `ledgercore_app` cannot read `api_keys` directly.
- [ ] Architecture tests pass (project and module boundaries).
- [ ] `gitleaks` and the dependency scan are clean.
- [ ] `openapi/v1.json` is generated and CI fails on drift.
- [ ] `docker compose up -d postgres` (via WSL) brings up Postgres with all four roles.
- [ ] All of the above run in CI on a clean checkout.

## Decisions (settled per review)

| # | Decision | Rationale | Alternative rejected |
| --- | --- | --- | --- |
| PD1 | Minimal APIs with endpoint groups per module | Less boilerplate, per-module registration; composes with the modular monolith | MVC controllers — more ceremony for the same thin layer |
| PD2 | Envelope `{success,message,data,error,meta}` | One shape, stable codes, matches playbook `API-03` | RFC 9457 `ProblemDetails` — the playbook warns against carrying two shapes |
| PD3 | Serilog JSON console | Redaction + enrichers out of the box | Built-in `ILogger` JSON — fewer redaction features |
| PD4 | FluentValidation for **request shape only** | Validators beside DTOs, unit-testable shape checks (`amount > 0`, formats, lengths); business rules stay in Domain/Application | DataAnnotations — weaker composition; using validators for business rules — wrong layer |
| PD5 | Central package management + lock files | Reproducible builds, one version source | Per-project versions — drift |
| PD6 | Built-in analyzers + `EnforceCodeStyleInBuild` + `.editorconfig`; no StyleCop yet | `dotnet format` gets teeth; style noise deferred | StyleCop/Roslynator — revisit if reviews ask |
| PD7 | `Microsoft.AspNetCore.OpenApi` | First-party, no third-party doc tool | Swashbuckle — extra dependency |
| PD8 | `/health/live`, `/health/ready`, `/health` alias | Separates liveness from readiness (`OBS-03`) | Single `/health` — conflates two questions |
| PD9 | `Result<T>` for expected outcomes, exceptions for unexpected | Stable codes without exception-driven flow | Exceptions for business rejections — slow, obscures control flow |
| PD10 | Global fixed-window limiter before auth | Refuses floods before auth cost (`ARCH-12`) | Per-endpoint only — later, when patterns emerge |
| PD11 | Two connection strings (`App`, `Migrator`) | Least privilege; app cannot DDL | One superuser connection — defeats RLS/immutability |
| PD12 | Migrations as a separate deploy step via `migrations bundle`; forward-only | Predictable deploys, no boot race, no destructive down | Auto-migrate on boot; reversible down for a ledger — data loss |
| PD13 | Worker deferred to `events` | Brief forbids empty projects; no behaviour exists yet | Scaffold now — an empty host contradicts §8 |
| PD14 | Tests isolate by unique tenant; no Respawn on ledger tables | Preserves immutability triggers; also exercises RLS | Respawn everywhere — blocked by triggers; fresh DB per test — slow |
| PD15 | `platform` owns `IUnitOfWork` + `ITenantContext`; `tenancy` supplies the value | Every command needs the boundary; tenant value belongs to auth | Middleware-only transaction — no atomic idempotency |

## Open questions

None. All four from the previous draft are answered (Minimal APIs, FluentValidation,
built-in analyzers, Worker deferred).

## Out of scope for this module

Business modules and their tables; outbox/delivery; webhooks; reconciliation; any
domain endpoint beyond the probe. Those arrive in their own specs.
