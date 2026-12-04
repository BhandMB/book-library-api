# Book API database constraint and integrity review

## Purpose
Keep domain invariants safe even when requests race or application code has a defect.

## Constraint inventory
Review primary and foreign keys, unique constraints, nullability, check constraints, and indexes for books, users, loans, reviews, and relationship tables. Identify which rules belong in the database as well as in service validation.

## Concurrency cases
Test simultaneous creation of duplicate identifiers, overlapping active loans, repeated review submission, and deletion of records with dependent relationships. Use transactions and appropriate locking or uniqueness constraints rather than relying only on pre-check queries.

## Migration safety
Before adding a constraint, identify existing violating rows and define a remediation plan. Deploy compatible cleanup before enforcing a new non-null or unique rule.

## Acceptance checks
- Concurrent duplicate creation results in one valid record.
- Referential integrity prevents orphaned dependent rows.
- Constraint violations map to stable API errors.
- Migration validation reports pre-existing conflicts.
- Application tests cover database-enforced invariants.
