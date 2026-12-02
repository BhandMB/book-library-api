# Book API Integration Test Fixture Isolation and Deterministic Cleanup

## Purpose

Keep integration tests repeatable when executed individually, concurrently, or in a CI pipeline.

## Isolation strategy

Choose an isolated database/schema or unique test namespace for each test run. Avoid sharing mutable fixtures across parallel tests unless access is explicitly synchronized.

## Fixture design

Create only the records required by a scenario. Use stable identifiers generated within the test context and avoid depending on insertion order or pre-existing developer data.

## Cleanup

Prefer transaction rollback when compatible with the test architecture. For tests involving asynchronous work or separate transactions, use explicit cleanup in dependency order. Cleanup must be safe when setup fails partway through.

## Verification scenarios

Run tests individually, in random order, and in parallel. Interrupt setup and confirm cleanup leaves no orphaned rows. Verify tests do not connect to a developer's production-like database.

## Acceptance criteria

Test data ownership, setup, teardown, and parallel execution rules are documented. CI demonstrates repeatable results across clean runs.
