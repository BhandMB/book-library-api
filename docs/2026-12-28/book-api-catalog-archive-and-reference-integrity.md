# Catalog Archive and Reference Integrity

## Purpose
Define safe handling for catalog entries that should no longer be offered for circulation. This is design guidance, not a claim that archival support exists.

## Archive criteria
Distinguish a title that is no longer available from a physical copy that is lost, damaged, or withdrawn. Define whether a title can be archived while active loans or reservations remain.

## Referential integrity
Preserve loan and reservation history when catalog visibility changes. Do not cascade-delete circulation records merely because a title is archived. Validate references before applying status changes.

## API behavior
Document how archived titles appear in search, detail, and administrative endpoints. Prevent new circulation actions when policy disallows them while keeping authorized historical lookups available.

## QA
Test archive with active loans, pending reservations, multiple copies, repeated archive requests, and attempted new borrowing. Verify that history and inventory counts remain consistent.