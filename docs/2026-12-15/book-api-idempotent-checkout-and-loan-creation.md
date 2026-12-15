# Idempotent Checkout and Loan Creation

## Problem
A client retry after a timeout must not create two active loans for one checkout attempt.

## Contract
Accept an idempotency key scoped to the authenticated member and operation. Store a request fingerprint with the result. Reuse of the same key and same payload returns the original outcome; reuse with a different payload returns a conflict.

## Transaction boundary
Within one database transaction:
1. Validate member eligibility and item availability.
2. Reserve or transition the copy to the checked-out state.
3. Create the loan record.
4. Persist the idempotency result.
5. Commit all state changes together.

Use a database constraint or locking strategy to prevent concurrent checkouts from both succeeding. Application-level pre-checks alone are insufficient.

## Failure behavior
A rolled-back transaction must not leave a loan without a corresponding copy state. Define retention for idempotency records and ensure keys cannot be reused while a retry could still arrive.

## Tests
Cover duplicate requests, concurrent checkout attempts, same key with changed payload, rollback after a simulated failure, and retry after a successful response was lost.