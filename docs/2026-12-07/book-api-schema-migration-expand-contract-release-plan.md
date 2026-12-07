# Database schema migration: expand-contract release plan

## Principle
Deploy schema changes in stages so old and new application versions can coexist during rolling releases.

## Expand phase
Add nullable columns, new tables, or compatible indexes first. Deploy application code that can read old and new representations. Backfill existing rows in bounded, restartable batches.

## Transition
Verify data parity and monitor reads/writes. Switch application behavior only after the new representation is complete and validated.

## Contract phase
Remove obsolete columns or constraints only after all deployed versions no longer depend on them and a recovery window has passed.

## Release evidence
Record migration duration, lock impact, row counts, backfill checkpoints, verification queries, rollback/forward-fix plan, and owner. Test against a representative prior schema and production-sized data characteristics.