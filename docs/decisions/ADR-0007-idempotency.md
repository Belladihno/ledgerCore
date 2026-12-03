# ADR-0007: Idempotency design

- Status: proposed
- Date: 2026-11-23
- Related: brief FR-06; playbook `API-07`; ADR-0012 (RLS), ADR-0015 (tests)

## Context

A client retries a transfer because the network dropped after the server
committed. If we cannot tell "same request" from "new request", we move money
twice. FR-06 requires: uniqueness enforced by the database; the record committed
atomically with the financial effect; a duplicate returns the original result; a
reused key with a different body is a conflict; and documented behaviour while the
first request is still running and after the record expires.

An application-level check-then-insert is a race. Redis is a cache and can evict
the record that prevents a double charge. The idempotency record must live where
the money does, in the same transaction.

## Decision

Store idempotency records in `idempotency_records`, unique per
`(tenant_id, endpoint, key)`, and apply them **inside** the application
transaction (`IUnitOfWork`), before locking the accounts.

### Record

| Column | Notes |
| --- | --- |
| `id` | UUIDv7 |
| `tenant_id` | RLS-scoped; part of the uniqueness key |
| `endpoint` | e.g. `POST /api/v1/transfers` |
| `key` | the client `Idempotency-Key` header |
| `request_hash` | SHA-256 over a canonical serialisation of the request body |
| `response_status`, `response_body` | written when the work succeeds; null while in flight |
| `created_at`, `expires_at` | retention |
| `UNIQUE (tenant_id, endpoint, key)` | **the** uniqueness guarantee |

### Algorithm (one transaction)

1. Authenticate, resolve the tenant, capture `Idempotency-Key` and `request_hash`
   at the HTTP edge, pass them into the application command.
2. Open `IUnitOfWork`; set `app.tenant_id`.
3. `INSERT … ON CONFLICT (tenant_id, endpoint, key) DO NOTHING RETURNING id`.
4. **Inserted → we own it.** Proceed: lock accounts (sorted ids), validate,
   post, write the response status/body onto the row, write the outbox row,
   commit. Record and effect are one transaction.
5. **Conflict → a row exists.** Lock/read it:
   - `request_hash` differs → `409` `IDEMPOTENCY_KEY_MISMATCH`; do nothing.
   - `request_hash` matches and a response is stored → replay the stored status
     and body; do nothing.
   - `request_hash` matches but no response (the original has not committed) —
     see below.

### "A second request while the first is running"

Because the row is inserted in the same transaction as the effect, an
uncommitted row is invisible to other transactions. The second request's `INSERT`
therefore **blocks on the unique index** until the first transaction ends:

- first **commits** → the second sees the row, replays the stored result;
- first **rolls back** → the row disappears, the second's insert succeeds and it
  becomes the owner, doing the work exactly once.

This is atomic without an explicit "in progress" state. Set a bounded
`lock_timeout`/transaction timeout; on timeout return `409`
`IDEMPOTENCY_IN_PROGRESS` (or `503` with `Retry-After`), never a silent success.

### Retention

- Default **24h**, configurable, written to `expires_at`.
- A cleanup job hard-deletes expired rows (the table is on the hard-delete
  allowlist; there is no ledger data in it).
- After expiry the key is reusable; a replay arriving later is treated as a new
  request. **Documented trade-off:** retention must exceed the client's maximum
  retry window; beyond it, idempotency no longer protects.
- The client sees the same success response whether it is the first call or a
  replay; it never sees an expired record.

### Scope

`endpoint` is part of the key so the same key on two different operations cannot
collide. Tenant scoping means one tenant's key never affects another's.

## Alternatives considered

| Alternative | Why it lost |
| --- | --- |
| Redis-only | A cache eviction charges twice; not durable with the effect. |
| Application check-then-insert | Two requests pass the check before either inserts — a race. |
| Middleware before the transaction | Cannot see the tenant (RLS) and cannot commit atomically with the effect. |
| Storing only the request, not the response | A duplicate must return the *original* result, not re-run. |

## Consequences

Easy: duplicate detection is the database's job; the record and the money cannot
diverge; in-flight duplicates resolve by commit order.

Committed to: a durable row per mutating financial request; a canonical request
hash; a cleanup job; a bounded lock timeout; the header captured at the edge and
applied inside `IUnitOfWork`.

Hard: every mutating endpoint must route through the same helper; the request hash
must be stable across harmless serialisation differences (canonicalisation
versioned like the hash chain); retention is a real operational setting.

## What would make us revisit this

- A client base whose retry window exceeds the retention default.
- A need for idempotency on read-heavy endpoints where a durable row is overkill.
