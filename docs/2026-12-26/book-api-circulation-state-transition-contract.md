# Book Circulation State Transition Contract

## Purpose
Define expected borrow, return, renew, and reserve behavior. This is an API contract and QA guide, not proof of implementation.

## Transitions
- Borrow: require an eligible member and available copy; create one active loan.
- Return: close the active loan once and update availability, considering reservations.
- Renew: validate renewal limits, due date, and reservation queue.
- Reserve: prevent duplicate active reservations unless policy permits.
- Cancel: close the reservation and advance the queue consistently.

## Consistency
Make state changes transactional where possible. Concurrent requests for the last copy must not both succeed. Repeated returns and cancellations should be idempotent or return a clear conflict.

## Tests
Cover last-copy races, repeated returns, renewal with a waiting reservation, and cancellation at the queue head. Verify inventory and loan history after failures.