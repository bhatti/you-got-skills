# Specialist: Data and Schema Migrations

Review scope: schema changes, data backfills, format changes of stored or transmitted data, and any code that must run in a specific order with a migration.

## Checks

- **Order of rollout:** during a rolling deploy old and new code run together against the same data. Does the old code still work with the new schema and the new code with the old schema? A migration that must run before the code ships should be its own change, deployed first.
- **Expand then contract:** additive first, then switch readers and writers, then remove. A column drop or type change in the same release as the code that stops using it breaks rollback.
- **Locks and size:** does the statement take a long lock or rewrite a large table? Can it run on the biggest table in production within the maintenance window? Is a backfill batched, resumable and throttled?
- **Rollback:** can this be undone without data loss? If not, is that stated and accepted?
- **Constraints and defaults:** a new NOT NULL or unique constraint on existing rows; defaults that silently change meaning of old rows.
- **Referential behavior:** cascades and deletes that remove more than intended.
- **Idempotency:** a migration or backfill that is run twice or stopped halfway.
- **Stored-format changes:** serialized data, cache entries and queue messages written by the old version must still be readable.

## Severity guidance

| Level | Example |
|-------|---------|
| P1 | Deploy order that breaks running code or loses data; irreversible destructive change with no backup path |
| P1 | Long exclusive lock on a hot table |
| P2 | Backfill that is not batched, resumable or idempotent |
| P2 | Migration bundled with the code that needs it to run first |
| P3 | Missing comment explaining why a constraint exists |
