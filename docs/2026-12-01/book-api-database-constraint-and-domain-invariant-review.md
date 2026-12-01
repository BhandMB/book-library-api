# Book API Database Constraint and Domain Invariant Review

## Purpose

Identify integrity rules that should be enforced by the database as well as by application validation.

## Invariant inventory

Review unique identifiers such as ISBN where applicable, required title/ownership fields, valid foreign keys, and permitted status values. Distinguish global uniqueness from uniqueness within a tenant or library.

## Constraint strategy

Use database constraints for invariants that must hold under concurrent writes. Keep application validation for friendly feedback, but do not rely on a pre-check alone to prevent duplicates. Translate constraint violations into stable API errors.

## Migration considerations

Before adding a constraint, profile existing data for duplicates, nulls, and orphan references. Define a cleanup and exception process. Deploy compatible application validation before enabling stricter constraints where necessary.

## Verification scenarios

- Two concurrent requests create the same unique identifier.
- A referenced category is deleted while a book uses it.
- Existing duplicate records are detected before migration.
- A failed constraint does not leave a partial related record.
- API errors do not leak raw SQL or constraint names.

## Acceptance criteria

Each invariant has a documented owner, enforcement layer, migration plan, and concurrency test.
