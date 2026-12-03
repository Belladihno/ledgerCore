# ADR-0012: Tenancy isolation (RLS and roles)

- Status: **proposed** (rewritten after review; not accepted until the author can defend it)
- Date: 2026-11-23
- Deciders: engineering (human) + agent
- Related: brief FR-01, Scenario P; playbook `TEN-01`–`TEN-09`, `DATA-06`; ADR-0007, ADR-0015

## Context

Every command and query belongs to exactly one tenant (FR-01), and Scenario P
requires that one tenant's key can never reach another tenant's data. An
application-level guard is necessary but not sufficient: it fails open on the
query someone forgets — a raw SQL call, a bulk `UPDATE` whose `WHERE` is wrong, a
join that bypasses the filter.

The database is the last layer that can refuse. This ADR makes isolation a
property of the storage layer, not of reviewer attention, and defines the roles,
the fail-closed behaviour, and the two places (authentication, background sweep)
that legitimately need to read across tenants.

## Decision

Enforce isolation at the database with Row-Level Security, scoped by a
`tenant_id` denormalised onto every tenant-scoped table, and run the application
as a role that neither owns the tables nor bypasses RLS. Boundary work that
cannot know the tenant (authentication) or must cross tenants (the hold-expiry
sweep) goes through **narrowly scoped `SECURITY DEFINER` functions owned by a
dedicated no-login role**.

### 1. Four roles, four jobs

Roles are cluster-level, so a migration cannot create them safely. A bootstrap
script run once as superuser (Docker `docker-entrypoint-initdb.d`; the same script
under Testcontainers) creates them. Passwords come from environment variables.

| Role | Login | RLS | Purpose |
| --- | --- | --- | --- |
| `ledgercore_migrator` | yes | subject (owns tables) | DDL and ownership only; never runtime |
| `ledgercore_app` | yes | **no bypass** | API runtime, under RLS |
| `ledgercore_worker` | yes | **no bypass** | outbox, deliveries, sweep, retention |
| `ledgercore_definer` | **no** | **BYPASSRLS** | owns only the scoped definer functions |

```sql
CREATE ROLE ledgercore_migrator LOGIN PASSWORD :'migrator_pw';
CREATE ROLE ledgercore_app      LOGIN PASSWORD :'app_pw'    NOBYPASSRLS;
CREATE ROLE ledgercore_worker   LOGIN PASSWORD :'worker_pw' NOBYPASSRLS;
CREATE ROLE ledgercore_definer  NOLOGIN BYPASSRLS;

CREATE DATABASE ledgercore OWNER ledgercore_migrator;
REVOKE ALL ON DATABASE ledgercore FROM PUBLIC;

-- migrations run as migrator but must be able to hand function ownership
-- to the definer role, which is otherwise unreachable (NOLOGIN)
GRANT ledgercore_definer TO ledgercore_migrator;
```

`ledgercore_definer` can read every tenant's rows, so it is dangerous by design.
It is contained by four constraints: it cannot log in, it owns only the two
functions below and nothing else, it holds `SELECT` on only the two tables those
functions read (`api_keys`, `transfers`), and those functions return the minimum
columns needed.

### 2. Grants

```sql
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT USAGE ON SCHEMA public TO ledgercore_app, ledgercore_worker;

GRANT SELECT, INSERT, UPDATE ON accounts, transfers TO ledgercore_app;
GRANT SELECT, INSERT         ON entries, journals    TO ledgercore_app;  -- no UPDATE/DELETE
```

`entries` and `journals` get no `UPDATE`/`DELETE` privilege. This is the first
line of defence for Scenario E; the triggers in §7 are the second.

### 3. Denormalise `tenant_id`, and make cross-tenant rows impossible

`tenant_id` lives on every tenant-scoped table — including `entries`, `journals`
and reconciliation tables — so each policy is a single column comparison, not a
join. Foreign-key and unique checks bypass RLS, so the schema itself must make a
cross-tenant reference unrepresentable:

```sql
ALTER TABLE ledgers  ADD CONSTRAINT ledgers_tenant_id_id_key UNIQUE (tenant_id, id);
ALTER TABLE accounts ADD CONSTRAINT accounts_tenant_ledger_fk
  FOREIGN KEY (tenant_id, ledger_id) REFERENCES ledgers (tenant_id, id);
```

Indexes on tenant-scoped queries lead with `tenant_id`.

### 4. The policy and why it fails closed

```sql
ALTER TABLE accounts ENABLE ROW LEVEL SECURITY;
ALTER TABLE accounts FORCE  ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON accounts
  USING      (tenant_id = (SELECT NULLIF(current_setting('app.tenant_id', true), '')::uuid))
  WITH CHECK (tenant_id = (SELECT NULLIF(current_setting('app.tenant_id', true), '')::uuid));
```

The expression is deliberately defensive:

- `current_setting('app.tenant_id', true)` yields `NULL` when the setting was
  never set, instead of raising.
- `NULLIF(…, '')` handles the empty string a setting reads back as after a
  `SET LOCAL` transaction ends; without it, `''::uuid` throws.
- The `(SELECT …)` wrapper makes the setting read once per query rather than once
  per row.

Together: **an unset tenant matches zero rows.** That is the correct failure mode
for money — an empty result is safer than a leak or a 500.

`WITH CHECK` rejects inserts or updates that would put a row into another tenant.
`FORCE` applies the policy to the table owner too (which is why §5 is needed).

Policies are generated from a helper in migration code, once per table; they are
never hand-copied.

### 5. Why `FORCE` breaks `SECURITY DEFINER` — and the fix

This is the subtle part. `FORCE ROW LEVEL SECURITY` subjects the **table owner**
to the policies. A `SECURITY DEFINER` function runs with the privileges of its
owner. If that owner is `ledgercore_migrator` (the table owner), the function is
subject to RLS with no tenant set, and it sees **zero rows**.

The hold-expiry sweep reads `transfers`, which is under `FORCE`, so a
migrator-owned sweep would run, find zero rows, expire zero holds, and report
success. Authentication reads `api_keys`, which is on the RLS allowlist (no
policy, not forced), so it would still work with a migrator owner — but it would
break the same way the day `api_keys` is put under `FORCE`.

The fix: own the definer functions with `ledgercore_definer`, which has
`BYPASSRLS`. A `BYPASSRLS` role bypasses RLS even under `FORCE`, so the functions
see the rows they need, while the app and worker do not.

`BYPASSRLS` bypasses policies; it does not grant table privileges. The definer
role therefore also needs `SELECT` on exactly the tables its functions read —
`api_keys` and `transfers` — and nothing more.

```sql
CREATE FUNCTION auth_lookup_api_key(p_prefix text)
RETURNS TABLE (key_id uuid, tenant_id uuid, key_hash bytea, scope text, revoked_at timestamptz)
LANGUAGE sql SECURITY DEFINER SET search_path = pg_catalog, public AS
$$ SELECT id, tenant_id, key_hash, scope, revoked_at FROM api_keys WHERE prefix = p_prefix $$;

ALTER FUNCTION auth_lookup_api_key(text) OWNER TO ledgercore_definer;
REVOKE ALL ON api_keys FROM ledgercore_app;
REVOKE ALL ON FUNCTION auth_lookup_api_key(text) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION auth_lookup_api_key(text) TO ledgercore_app;
-- BYPASSRLS does not grant table privileges; grant only what the functions read.
GRANT SELECT ON api_keys, transfers TO ledgercore_definer;
```

- `SET search_path = pg_catalog, public` (not just `public`) and
  `REVOKE … FROM PUBLIC` are mandatory hardening for any `SECURITY DEFINER`
  function; otherwise a caller can shadow objects and escalate.
- `BYPASSRLS` implies no table privilege: the definer role gets `SELECT` only on
  the tables its functions read. A missing grant fails loudly (`42501`), which
  the sweep regression test would catch.
- `api_keys` is on the **RLS allowlist** (see §8): key lookup happens before a
  tenant exists, so a tenant policy is meaningless there. It is protected instead
  by the app role having **no table privileges** and only `EXECUTE` on this
  function, which returns at most the rows matching the supplied prefix.

The hold-expiry sweep follows the same pattern, but over `transfers`, which *is*
under `FORCE` RLS. The function returns only `(tenant_id, transfer_id)`;
`ledgercore_worker` executes it, then processes each hold in a tenant-scoped
transaction through the normal posting path, so expiry obeys every invariant.

### 6. Setting the tenant per transaction

```sql
SELECT set_config('app.tenant_id', @tenantId, true);  -- true = local to the transaction
```

- Must run inside an explicit transaction; outside one it vanishes and every
  query returns zero rows.
- A connection-open interceptor is too early (the transaction has not begun).
  Set it immediately after `BeginTransaction`, inside `IUnitOfWork`.
- Reads use a read-only transaction through the same wrapper.
- Do not depend on Npgsql's pool reset; `SET LOCAL` is explicit and safe.

`platform` owns `IUnitOfWork`; `tenancy` supplies the authenticated tenant id.

### 7. Immutability, belt and braces

Privileges stop the app role; triggers stop everyone else, including a careless
migration:

```sql
CREATE FUNCTION forbid_mutation() RETURNS trigger LANGUAGE plpgsql AS
$$ BEGIN RAISE EXCEPTION 'ledger records are immutable'; END $$;

CREATE TRIGGER entries_immutable BEFORE UPDATE OR DELETE ON entries
  FOR EACH ROW EXECUTE FUNCTION forbid_mutation();
CREATE TRIGGER entries_no_truncate BEFORE TRUNCATE ON entries
  FOR EACH STATEMENT EXECUTE FUNCTION forbid_mutation();
```

Applied to `journals` too. `transfers` change only through status transitions,
guarded by a conditional `UPDATE … WHERE status = 'Pending'` (and, if useful, a
transition trigger).

### 8. The RLS catalog test and its allowlist

A catalog test asserts every table in `public` has RLS **enabled and forced**,
unless it is on an explicit allowlist with a written reason:

| Allowlisted table | Reason |
| --- | --- |
| `api_keys` | Lookup precedes tenant resolution; app has no table privilege, only `EXECUTE` on the definer function. |
| `__EFMigrationsHistory` | EF metadata, not tenant data; app needs `SELECT` for readiness. |
| `outbox_messages` (see `events`) | Cross-tenant by nature; worker policy, not a tenant policy. |
| `tenants` (see `tenancy`) | The row *is* the tenant; access is resolved in the tenancy spec. |

The test fails when a new table is added without a policy or an allowlist entry —
that is the point.

### 9. Data migrations under `FORCE`

A backfill run as `ledgercore_migrator` is subject to the policies and sees zero
rows, so a naive `UPDATE` silently changes nothing. Two acceptable patterns:

1. **Tenant loop** (preferred for tenant-scoped backfills): enumerate tenants,
   `set_config` per tenant inside a transaction, run the update, assert the
   affected row count.
2. **Controlled `NO FORCE`**: `ALTER TABLE … NO FORCE ROW LEVEL SECURITY`, run the
   set-based migration in a deploy window with no traffic, restore `FORCE`, assert
   counts.

Either way, a data migration that affects fewer rows than expected **fails**; it
never reports success on a silent no-op.

## Tests that prove it

Connect as `ledgercore_app` (not the owner) unless stated:

- no tenant set → `accounts` returns zero rows;
- tenant A set → tenant B's rows invisible; inserting tenant B's id rejected;
- `UPDATE entries` / `DELETE FROM entries` fail (Scenario E), and the trigger
  blocks the same attempt as the owner;
- cross-tenant foreign-key references rejected;
- `ledgercore_app` cannot `SELECT` from `api_keys`; the auth function returns the
  matching row;
- the sweep function, owned by `ledgercore_definer`, returns expired holds **under
  `FORCE` RLS** (the regression test for §5);
- `ledgercore_definer` has `SELECT` on `api_keys` and `transfers` and is refused
  (`42501`) on any other table;
- a data migration backfill affects the expected row count under RLS;
- catalog test: every table is forced or allowlisted with a reason.

## Alternatives considered

| Alternative | Why it lost |
| --- | --- |
| Application guard only | Fails open on raw SQL and bulk writes; Scenario P becomes a promise. Kept as a layer, not the guarantee. |
| Schema-per-tenant | Multiplies migrations and routing; excluded complexity. |
| EF query filter only | Bypassable via `IgnoreQueryFilters`, raw SQL, joins; no storage-level protection. |
| `BYPASSRLS` on the app role | Deletes the guarantee; one stray query leaks everything. |
| Definer functions owned by the migrator | Broken under `FORCE` — the owner is subject to RLS and sees zero rows (§5). |
| Making `api_keys` tenant-policied | Impossible: the lookup happens before the tenant is known. |

## Consequences

Easy: Scenario P is a database-level guarantee; a missing tenant fails closed;
cross-tenant references are unrepresentable; immutability survives a careless
migration.

Committed to: four roles and a bootstrap step; `tenant_id` on every tenant table;
`IUnitOfWork` around every command; definer functions for the two cross-tenant
paths; database tests that connect as the app role.

Hard: RLS adds a predicate per row access and slows joins; policies are generated,
not copied; local tooling must connect as the correct role; the definer role is a
sharp tool that needs review whenever it is touched.

## Known limitations and time-box

Ship in layers; stop at the last completed one:

1. Roles, grants, immutability triggers — cheap, covers Scenario E.
2. `tenant_id` everywhere + composite keys.
3. Policies, `IUnitOfWork`, catalog test, definer functions.

If layer 3 threatens the schedule, fall back to layers 1–2 plus the application
guard and tests, and record the gap here. Never drop it silently.

## What would make us revisit this

- Measured RLS overhead above an agreed threshold on hot paths.
- Cross-tenant reporting that cannot be expressed through scoped functions.
- A managed Postgres that restricts role creation, `BYPASSRLS`, or
  `SECURITY DEFINER`.

## One-breath summary (for defending it)

> We lock the data at the database, not just in code. Every row carries its
> tenant, every tenant-scoped table is forced under RLS, and the app runs as a
> role that cannot bypass it — so a forgotten filter returns nothing instead of
> someone else's money. The two operations that cannot work that way, login and
> the expiry sweep, go through tiny functions owned by a no-login role that can
> bypass RLS, returning only the columns they need. A test proves the sweep still
> works under forced RLS, because that is exactly the interaction that breaks it
> if you get it wrong.
