# Database Constraint and Integrity Review

## Purpose

Review database constraints that protect catalog and circulation invariants. Identify required unique keys, foreign keys, non-null fields, check constraints, and indexes supporting common queries. Document migration order and safe handling of existing invalid data. Do not rely solely on application validation for invariants that the database can enforce. Test migration on representative data, duplicate inserts, orphan references, rollback behaviour, and query plans for high-use endpoints.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
