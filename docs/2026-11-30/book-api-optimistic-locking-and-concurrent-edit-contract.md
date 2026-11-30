# Book API Optimistic Locking and Concurrent Edit Contract

## Purpose

Prevent one library client from silently overwriting another client's newer book edits. This is a proposed API contract; verify current entity and endpoint behavior before treating it as implemented.

## Version token

Expose a version field or ETag for mutable book resources. A client should submit the version it originally read when updating a book. The server must compare that token atomically with the persisted version.

## Update behavior

- Matching version: apply the update and increment the version.
- Stale version: reject the update with a documented conflict or precondition response.
- Missing version: reject if the endpoint requires concurrency protection.
- No-op update: define whether the version changes and keep behavior consistent.

## Client recovery

On conflict, preserve the user's draft, fetch the latest resource, and present a safe merge/review path. Do not automatically resubmit the old payload over the latest data.

## Verification scenarios

- Two clients read version 4; first update succeeds and second is rejected as stale.
- A retry after a successful update cannot apply the same stale payload twice.
- Concurrent updates to different fields follow the documented merge policy.
- Failed transactions do not increment the version.
- API documentation and generated clients expose the version contract.

## Acceptance criteria

Version comparison and update occur atomically, conflict responses are stable, and tests cover concurrent writes, stale retries, and transaction rollback.
