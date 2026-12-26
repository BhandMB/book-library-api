# Library Inventory Reconciliation and Audit Events

## Purpose
Describe a controlled comparison of authoritative inventory and application records. This guidance does not assert that reconciliation tooling exists.

## Process
1. Define snapshot date and source of truth.
2. Compare copy identifiers and status.
3. Categorize missing, duplicated, damaged, and mismatched copies.
4. Require review before changing inventory.
5. Apply approved corrections with actor, timestamp, reason, and batch reference.
6. Produce a post-change report.

## Audit fields
Consider event ID, entity type and ID, action, actor, timestamp, reason code, correlation ID, and minimal before/after summary. Avoid unnecessary member personal data.

## Acceptance
Corrections are attributable, duplicate identifiers are detected, failed batches can resume safely, and reports distinguish observed discrepancies from approved changes.