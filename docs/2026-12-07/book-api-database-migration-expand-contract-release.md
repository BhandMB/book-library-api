# Expand-contract database migration release plan

Deploy schema changes in backward-compatible stages so old and new application versions can coexist during rollout.

Expand: add nullable columns, new tables, or compatible indexes first. Deploy code that can read old and new representations. Backfill existing rows in bounded, observable batches.

Migrate: verify row counts, null rates, uniqueness, and application behavior. Make the new representation authoritative only after validation.

Contract: remove obsolete columns or constraints only after all deployed code versions no longer depend on them. Schedule destructive changes separately.

Define a forward recovery plan for each stage. Test from a representative prior schema and with partial backfill. Monitor migration duration, locks, and error rates.