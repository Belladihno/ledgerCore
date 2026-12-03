# Capability Map: LedgerCore

- Status: **Approved (revised 2026-11-23 after review)**. Worker deferred until `events`.
- Date: 2026-11-23
- Source: `docs-local/LedgerCore Ledger Engine Engineering Brief.md` (§8, §14)
- Convention: stable kebab-case module ids. Specs, plans and tasks select work by
  these ids. Each module gets its own `SPEC-<id>.md` after this map is approved.

## Modules

| Module id | Responsibility | Depends on |
|---|---|---|
| `platform` | Solution skeleton, config validation at boot, single error envelope + error catalogue, correlation ids, structured logging with redaction, health/readiness, migration pipeline, Docker Compose, CI gates. | — |
| `tenancy` | Tenants, API keys (hashed at rest, prefix, scope, revoke), authentication, tenant scoping and RLS binding. | `platform` |
| `ledger` | Ledgers, accounts (normal side, constraint flags, status, metadata), balance projection reads, paginated entry history, point-in-time balances. | `tenancy` |
| `events` | Outbox ownership, the outbox worker, webhook subscriptions, signed deliveries, retries, dead-letter, replay. Ships in **two slices**: `outbox-append` (needed inside posting transactions) and `delivery`. | `platform` |
| `posting` | The heart. Transfers, holds (post/void/expire), atomic batches, idempotency, locking, journals, entries, counter mutation, hash-chain extension. | `ledger`, `events` (outbox-append port only) |
| `integrity` | Hash-chain verification, projection check, ledger-balance check, admin endpoints. Read-only over posting and ledger. | `posting` (read port), `ledger` |
| `reconciliation` | Statement import (idempotent by checksum), pluggable matching (exact reference → fuzzy), runs/items, reporting only. Never writes the ledger. | `ledger`, `posting` (read port) |

## Dependency direction

```
platform
   ├── tenancy
   │      └── ledger
   │             └── posting ──→ events (outbox-append)
   │             │                 └── events (delivery)
   │             └── integrity
   └── reconciliation
```

Arrows point one way, no cycles. `posting` is the only writer of journals,
entries and account counters. `integrity` and `reconciliation` reach posting
through published read ports, never its tables (brief §8; playbook `ARCH-02`).
The outbox table is owned by `events`; `posting` appends through `events`'
`IOutboxWriter` **inside its own transaction** so no event can outlive a rollback
(FR-09).

## Hosts and projects

Four product projects now; the fifth project (`Worker`) joins with `events`:

- `LedgerCore.Api` — API host (HTTP only)
- `LedgerCore.Application` — use cases, `IUnitOfWork`, `ITenantContext`, ports
- `LedgerCore.Domain` — entities, state machines, invariants; no I/O
- `LedgerCore.Infrastructure` — EF Core/Npgsql, migrations, RLS interceptor, adapters

`LedgerCore.Worker` is scaffolded only when `events` needs delivery or the sweep —
the brief forbids empty projects for unbuilt concepts.

Module boundaries are **folders inside Application/Domain/Infrastructure, not
assemblies**, so they are enforced by architecture tests (NetArchTest): a
forbidden module-to-module reference, or Infrastructure leaking into Domain,
fails the build.

## Database roles

Four cluster roles, created once by a bootstrap script as superuser (Docker
`docker-entrypoint-initdb.d`), never by a migration:

| Role | Login | RLS | Used by | Can | Cannot |
| --- | --- | --- | --- | --- | --- |
| `ledgercore_migrator` | yes | subject (owner) | migrations only | own tables, DDL, grants | run at runtime |
| `ledgercore_app` | yes | no bypass | API host | read/write tenant rows under RLS | DDL, bypass RLS, UPDATE/DELETE entries |
| `ledgercore_worker` | yes | no bypass | worker host | outbox, deliveries, sweep, cleanup | business tables except scoped functions |
| `ledgercore_definer` | **no** | **BYPASSRLS** | owns definer functions only | read across tenants inside two narrow functions | log in, own tables, be called directly |

`ledgercore_definer` exists because `FORCE ROW LEVEL SECURITY` subjects the table
owner to policies; a `SECURITY DEFINER` function owned by the migrator would see
zero rows. Full design: `docs/decisions/ADR-0012-tenancy-isolation.md`.

## Build order

1. `platform` — skeleton, config, error envelope, correlation id, health, roles/DB bootstrap, migrations, CI
2. `tenancy` — tenants, API keys, auth, tenant scoping + RLS
3. `ledger` — ledgers, accounts, balances, history
4. `events` (slice 1: `outbox-append`) — table + `IOutboxWriter` used inside posting transactions
5. `posting` (slice 1: immediate transfers) — idempotency, locking, journals/entries, counters, **chain fields written from the first entry**
6. `integrity` (slice 1) — **projection check + ledger-balance check; the FsCheck property suite starts here**
7. `posting` (slice 2: holds) — post/void/expire, release-on-touch, sweep
8. `posting` (slice 3: batches)
9. `integrity` (slice 2) — hash-chain verification endpoint + admin endpoints
10. `events` (slice 2: `delivery`) — worker, subscriptions, signed webhooks, retries, dead-letter, replay
11. `reconciliation`

The chain **verification endpoint** waits for Phase 6, but the chain **fields**
(`account_sequence`, `previous_hash`, `hash`) are written from the first entry,
because posted entries are immutable and cannot be backfilled.

## Cross-cutting concerns owned by `platform`

Correlation id end to end, one error envelope + catalogue, config schema with
placeholder refusal, JSON logs with redaction, liveness vs readiness, UTC
**database session** (not process) with `timestamptz`, `IUnitOfWork` +
`ITenantContext` ports, graceful shutdown, migration bundle + drift test
(forward-only), OpenAPI generation, CI.

## Out of scope (map level)

No user accounts, profiles, registration, roles, frontend, FX, multi-currency
within a ledger, provider simulation, fees, interest, microservices, queue
broker or cache. A demo client lives outside the engine.

## Sequencing risks

- **Outbox timing.** FR-09 requires events written in the same transaction as the
  change. Handled by building the outbox-append slice before posting.
- **Immutability vs phase order.** The brief puts hash chain at Phase 6, but
  entries can never be updated; therefore chain fields ship with the first entry
  and only verification waits. Recorded as a deliberate ordering decision.
- **Expiry liveness.** Lazy release alone locks funds on an untouched hold;
  sweeps are required for liveness, not housekeeping (see decision 4).
- **RLS schedule.** Time-boxed. Fallback layers are defined in ADR-0012; if RLS
  threatens Phase 0, ship layers 1–2 plus the app guard and document the gap.

## Decisions (settled)

| # | Decision | Resolution |
| --- | --- | --- |
| 1 | Tenant isolation | Application guard **+ forced RLS**, three DB roles, `tenant_id` denormalised on every tenant table, composite FKs. Time-boxed; layered fallback in ADR-0012. |
| 2 | Concurrency | Pessimistic `SELECT … FOR UPDATE`, rows locked in sorted-id order. |
| 3 | Hash chain | **Per account**, gapless `account_sequence` under the account lock. Canonical serialisation **versioned from v1** so the encoding can change without breaking old chains. |
| 4 | Hold expiry | **Release-on-touch is the guarantee**: a new hold/transfer on the account releases its expired holds under the lock before checking available. **A sweep is required for liveness**, not housekeeping. Balance reads exclude expired holds. Index: `(account_id, expires_at) WHERE status = 'Pending'`. |
| 5 | Point-in-time | Pure computation from entries first. `asOf` is taken on the **DB clock after the account lock**; entry timestamps are **strictly monotonic per account** (`max(clock_timestamp(), last.created_at + 1µs)` under the lock) so timestamp order equals sequence order. |
| 6 | Idempotency | Insert the idempotency row (`ON CONFLICT`) **before** locking accounts. Durable row commits with the effect. 24h retention (configurable) + cleanup job; after expiry the key is reusable and a replay is treated as new. |
| 7 | Webhooks | HMAC-SHA256 over `timestamp.body` (Stripe-style); receivers reject outside a tolerance window; unique event id for dedupe. 5 attempts with a written exponential backoff, then dead-letter (replay is the recovery path). |
| 8 | Immutability | Privileges **and** triggers: the app role has no UPDATE/DELETE on entries/journals; a `forbid_mutation` trigger on UPDATE/DELETE/TRUNCATE blocks everyone, including migrations. |
| 9 | Test database | Testcontainers in CI; local `LEDGERCORE_TEST_DB` must point at a **throwaway** DB (guard rejects a dev DB). Isolation by **unique tenant per test**; Respawn only on mutable infra tables, never on ledger tables (triggers forbid `DELETE`/`TRUNCATE`). See ADR-0015. |
| 10 | Transaction boundary | `platform` provides `IUnitOfWork` (begin, `set_config`, commit) and `ITenantContext`; `tenancy` supplies the tenant value. Idempotency lives inside this boundary, not middleware. |
| 11 | Worker host | Deferred until `events` (delivery or sweep). The `ledgercore_worker` and `ledgercore_definer` roles exist from bootstrap; the project does not. |
| 12 | Migrations | Forward-only in production via `dotnet ef migrations bundle`; destructive `Down` documented unsupported; data migrations respect `FORCE` RLS and assert affected counts. |

## Approval

Revised per human review 2026-11-23. Treat as approved unless objected. No
module spec is written until this revision is accepted.
