# Circulation Idempotency and Concurrent Checkout

## Purpose

Set requirements for safe checkout and return operations. Each client mutation should carry an idempotency key or equivalent request identity so retries do not create duplicate circulation events. Enforce copy availability and borrower eligibility inside a transaction with appropriate database constraints or locking. Define how conflicting requests are reported and how clients recover from timeouts with unknown outcomes. Keep an immutable circulation history rather than relying only on a mutable status field. Test simultaneous checkout attempts, repeated returns, retry after timeout, and transaction rollback.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
