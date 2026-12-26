---
name: migration-safety-gate
description: >-
  Audit and plan database schema and data migrations for zero-downtime safety,
  locking hazards, rolling-deploy compatibility (expand-and-contract),
  idempotent chunked backfills, data reconciliation, and verified rollback.
  Use whenever adding, modifying, or reviewing SQL/ORM migrations (PostgreSQL,
  MySQL, SQLite, Prisma, Alembic, Drizzle, Knex, EF Core) or running production
  data backfills. Do not use for read-only reporting queries or local-only
  throwaway prototypes.
---

# Migration Safety Gate

## Mission

Prevent schema changes and data backfills from locking production tables, breaking in-flight rolling deploys, or silently corrupting live data.

Every migration must pass five safety gates before execution: **Lock Safety**, **Rolling-Deploy Compatibility**, **Backfill Safety**, **Data Reconciliation**, and **Rollback Clarity**.

## Phase 1: Inventory & Risk Classification

Before approving or writing migration SQL:

1. Identify the **database engine & version** (PostgreSQL, MySQL/MariaDB, SQL Server, SQLite) and **migration tool** (raw SQL, Prisma, Alembic, Drizzle, Knex, Flyway, EF Core).
2. Identify **deployment topology**: rolling/blue-green zero-downtime deploy (old app code and new app code hit the DB simultaneously!) vs. explicit maintenance window.
3. Classify every operation in the migration:
   - **Additive (generally low risk):** new table, nullable column without volatile default, concurrent index.
   - **Constraining / Rewriting (high lock risk):** `NOT NULL`, `UNIQUE`, foreign key, `ALTER COLUMN TYPE`, non-concurrent index, large table backfill.
   - **Destructive / Lossy (irreversible risk):** `DROP TABLE`, `DROP COLUMN`, narrowing column type, `TRUNCATE`, `DELETE` cleanup.
4. Check table scale and write hotness — an `ALTER TABLE` that takes 10ms in local dev can stall production for minutes on a 10M-row write-heavy table.

## Phase 2: Lock & Blocking Hazard Audit

Check engine-specific locking traps:

### PostgreSQL
- **Indexes:** Always use `CREATE INDEX CONCURRENTLY` and `DROP INDEX CONCURRENTLY` on live tables (must run outside a transaction block). Standard `CREATE INDEX` blocks all writes.
- **Constraints (`NOT NULL`, `CHECK`, `FOREIGN KEY`):** Add as `NOT VALID` first (minimal metadata lock), then run `ALTER TABLE ... VALIDATE CONSTRAINT ...` (uses `SHARE UPDATE EXCLUSIVE`, does not block reads/writes). For `NOT NULL` on PG < 18, add a `CHECK (col IS NOT NULL) NOT VALID` constraint, validate it, then promote.
- **Column defaults:** Adding a column with a constant default is metadata-only in PG 11+, **but** volatile defaults (e.g., `random()`, `clock_timestamp()`, functions) rewrite the entire table under `ACCESS EXCLUSIVE` lock!
- **Column type changes:** Most `ALTER COLUMN TYPE` statements rewrite the table under `ACCESS EXCLUSIVE` lock (exceptions include widening `varchar(N)` to `varchar(M)` or `text`). Prefer expand-and-contract instead.
- **Lock queue protection:** Set explicit `SET lock_timeout = '3s';` and `SET statement_timeout = '30s';` so a blocked DDL fails fast instead of queueing every subsequent app query behind an `ACCESS EXCLUSIVE` wait!

### MySQL / MariaDB
- Explicitly check whether `ALGORITHM=INPLACE, LOCK=NONE` (or `ALGORITHM=INSTANT` where supported) applies; avoid operations that trigger a full table copy (`ALGORITHM=COPY`) on live tables without online schema change tooling.

### General (All Engines)
- Never run a large `UPDATE` or `DELETE` across an entire table in one transaction.
- Never mix slow data backfills inside the same transaction as DDL locks.

## Phase 3: Expand-and-Contract (Rolling-Deploy Safety)

During a rolling deploy, **old application instances** and **new application instances** talk to the database at the same time.

**Golden rule:** Never break old running code with a schema change in the same release.

For column renames, type changes, splits, or removals, enforce a 3-release **Expand → Migrate → Contract** sequence:

1. **Release 1 (Expand):** Add new column/table (nullable or safe default). Deploy app code that **dual-writes** both old and new locations while still reading old (or reading new with fallback to old).
2. **Backfill & Verify:** Backfill historical rows in throttled, idempotent chunks; verify zero drift between old and new columns.
3. **Release 2 (Switch Reads):** Deploy app code that reads exclusively from the new column/table (and stops writing/relying on the old).
4. **Release 3 (Contract):** Only after Release 2 is fully rolled out and stable, drop the obsolete column/table/constraint.

Flag any single-PR migration that simultaneously renames/drops a column AND updates application queries to the new name as **`BLOCKED` for zero-downtime deploys**.

## Phase 4: Backfill Safety & Data Reconciliation

Every data migration or backfill must satisfy:

- **Chunked & throttled:** Process in bounded batches (e.g., 1,000–10,000 rows per transaction using keyset/primary-key pagination, never `OFFSET`), with brief pauses if replication lag or I/O climbs.
- **Idempotent & resumable:** Running the backfill twice produces identical results and can safely resume after interruption without duplicating or corrupting rows.
- **Reconciliation proof:** Define exact pre- and post-migration verification queries:
  - Row counts before vs. after (and count of `NULL` / unmigrated rows == `0`).
  - Financial or aggregate checksums (e.g., `SUM(amount_cents)`, distinct entity counts) match before and after.
  - Spot-check boundary rows (oldest, newest, nulls, edge values).

## Phase 5: Rollback Proof & Dry Run

- Write the exact rollback procedure (or down-migration) and verify it does **not** destroy data written after deploy.
- **Irreversible / lossy operations (`DROP COLUMN`, `DROP TABLE`, destructive `DELETE`, lossy casts):**
  - Require explicit user/owner approval before execution.
  - Require verified snapshot/backup taken immediately prior.
- When a local/staging DB is available, dry-run: `up` → verify schema & reconciliation queries → test app queries (both old-code and new-code shapes) → verify rollback path.

## Output Format

```text
MIGRATION SAFETY GATE: [SAFE TO RUN | NEEDS REWORK | BLOCKED]
Engine & Topology: [e.g., PostgreSQL 16 | Zero-downtime rolling deploy]
Target Migration(s): [file path(s)]

1. OPERATION RISK MATRIX
   | Statement / Operation | Lock Risk | Rolling-Deploy Safe? | Reversible? | Required Change |

2. REQUIRED ROLLOUT SEQUENCE
   [Single release, or exact Expand → Backfill → Contract steps]

3. BACKFILL & RECONCILIATION CHECKS
   [Chunk strategy + exact SQL assertions to prove zero data drift]

4. ROLLBACK PLAN
   [Exact rollback steps + explicit warning for any irreversible step]

5. DRY-RUN VERIFICATION
   [Commands run and observed results, or UNVERIFIED if no DB available]
```

## Non-Negotiable Rules

- **Never run a destructive or irreversible migration without explicit owner confirmation and a backup check.**
- **Never skip `lock_timeout` on production DDL against active tables.**
- **Never combine destructive schema drops with application cutover in one rolling release.**
- **Reconcile counts and aggregates after every data backfill — never assume it succeeded just because the script exited 0.**
