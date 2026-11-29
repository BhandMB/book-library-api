# Book API transaction boundary and partial failure review

## Objective
Identify operations that can leave related records inconsistent when one step fails.

## Review method
For each write workflow, list database changes, external calls, emitted events, and file operations. Mark the required atomic boundary and identify actions that cannot participate in the same database transaction.

## Design guidance
- Keep related database mutations in one transaction where appropriate.
- Do not hold database transactions open across slow external calls without a clear reason.
- Use an outbox or durable retry mechanism when event publication must follow a committed write.
- Make compensating actions explicit for non-transactional side effects.
- Ensure retries are idempotent.

## Evidence
Test failures before commit, during event publication, after commit but before response, and during compensation. Verify persisted state and emitted events agree.
