# ADR-0015: Test database strategy

- Status: proposed
- Date: 2026-11-23
- Related: brief §13, §16; playbook `TEST-01`, `TEST-02`; ADR-0012 (RLS), ADR-0009 (immutability)

## Context

The brief requires financial behaviour to be proven against a **real PostgreSQL**
database; the in-memory provider is not evidence. Two facts force the design:

1. Local development runs Docker inside **WSL2**, so a Windows-side `dotnet test`
   cannot reach the Docker API that Testcontainers needs.
2. Ledger tables are **immutable by trigger** (`UPDATE`/`DELETE`/`TRUNCATE`
   forbidden). Respawn resets a database by deleting rows, so it would fail the
   first time it touched `entries` or `journals`.

A test strategy that ignores either fact is a strategy that breaks on first run.

## Decision

One test suite, two ways to obtain a real PostgreSQL, and isolation by **unique
tenant per test** instead of row deletion.

### Where the database comes from

- **CI:** Testcontainers starts a fresh `postgres:18-alpine` per job and runs the
  same role-bootstrap script the app uses.
- **Local (Windows):** `dotnet test` reads `LEDGERCORE_TEST_DB` and connects to a
  throwaway PostgreSQL running in WSL2. No Docker Desktop, no Testcontainers
  locally.

### The guard (never point at dev)

When `LEDGERCORE_TEST_DB` is set, the suite refuses to run unless:

- the database name contains `ledgercore_test`;
- the database name is not the configured development database;
- `ASPNETCORE_ENVIRONMENT` is `Test` (or unset).

A misconfigured variable fails fast with a message naming the fix, instead of
running destructive tests against real data.

### Isolation between tests

- Each test gets a **fresh tenant** (UUIDv7). Every row it creates carries that
  tenant; RLS keeps it invisible to other tests. Ledger tables are never cleaned.
- This is fast, preserves immutability triggers, and exercises the RLS policies in
  the process.
- **Respawn is allowed only on mutable infrastructure tables** that hold no ledger
  history — `idempotency_records`, `outbox_messages`, `webhook_deliveries` — when a
  test needs a clean queue. It is never run against `entries`, `journals`,
  `accounts`, `transfers`, or any append-only table.
- Migrations are applied once per container (CI) or by the developer before the
  run (local), as the migrator role. Tests connect as the app role.

### Reset

No global reset is required. CI gets a fresh container per job. Locally, a
throwaway database can be dropped and recreated between full runs, but individual
tests rely on tenant isolation, not truncation.

## Alternatives considered

| Alternative | Why it lost |
| --- | --- |
| Respawn everywhere | `DELETE`/`TRUNCATE` hit the immutability triggers; the suite cannot reset. |
| Fresh database per test | Correct but slow; container/template creation dominates runtime. |
| Template database per run | Faster than per-test, more moving parts than tenant isolation; revisit only if tenant isolation proves insufficient. |
| Application-level cleanup | Defeats immutability by design; the cleanup itself would be blocked or would weaken the guarantee. |
| In-memory provider | Not real PostgreSQL; explicitly rejected by the brief. |

## Consequences

Easy: tests are real, fast, and prove both immutability and RLS; the same suite
runs locally and in CI with only the database source differing.

Committed to: a per-test tenant convention; a guard that refuses a non-test
database; Respawn limited to mutable infrastructure tables.

Hard: tests that assert on *global* counts must scope to their tenant; the test
database accumulates rows within a run (acceptable, since it is thrown away);
local developers must start the WSL2 PostgreSQL before running integration tests.

## What would make us revisit this

- Tenant isolation proving insufficient for a class of tests (then a template
  database per run).
- Containers becoming available to Windows-side tests (then Testcontainers
  everywhere).
