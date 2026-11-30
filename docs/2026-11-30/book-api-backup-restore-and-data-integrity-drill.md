# Book API Backup, Restore, and Data Integrity Drill

## Purpose

Define a practical recovery exercise for the library catalog and its related data. This document is a runbook template; it does not state that a backup or restore has been performed.

## Preparation

- Identify authoritative database and file-storage sources.
- Confirm backup schedule, encryption, access controls, and retention.
- Document dependencies, secrets recovery, and compatible application versions.
- Choose a non-production restore target isolated from live traffic.
- Define recovery time and recovery point objectives with the service owner.

## Restore procedure

1. Select a known backup and record its timestamp and checksum.
2. Restore into an isolated environment.
3. Apply required database migrations in the documented order.
4. Validate schema version and referential integrity.
5. Compare record counts and key aggregates with backup metadata.
6. Verify uploaded cover references and any object-storage dependencies.
7. Run read/write smoke tests using non-production test data.

## Integrity checks

Check unique ISBN constraints, foreign keys, orphaned references, duplicate records, and expected catalog totals. Confirm that secrets and production credentials are not copied into an insecure test environment.

## Exercise evidence

Record backup identifier, restore duration, validation results, failures, corrective actions, and reviewer sign-off. Never overwrite production data during a drill.

## Acceptance criteria

The runbook is executable by an authorized operator, recovery objectives are measurable, and restore evidence demonstrates both database and dependent-file integrity.
