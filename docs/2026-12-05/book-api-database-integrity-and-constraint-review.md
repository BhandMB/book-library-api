# Database integrity and constraint review

## Objective
Move durable invariants into the database where practical, rather than relying solely on controller validation.

## Review areas
- Primary and foreign keys for books, users, loans, and categories.
- Unique constraints for stable identifiers and user email.
- NOT NULL constraints for mandatory domain fields.
- Check constraints for valid quantities and allowed status values where supported.
- Indexes for common joins, ownership filters, and overdue-loan queries.

## Migration discipline
Use forward-only versioned migrations. For large tables, separate additive expansion from destructive contraction and backfill in bounded batches. Confirm rollback strategy before release; a down migration is not always safe after writes occur.

## Verification
Run migrations against an empty database and a representative prior version. Test duplicate inserts, missing references, concurrent updates, and deletion behavior. Document any invariant intentionally enforced in application code only.