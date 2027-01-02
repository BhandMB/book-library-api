# Book renewal eligibility and reservation priority contract

## Purpose
Describe a predictable renewal decision contract. This is a proposed API and domain review guide.

## Suggested decision order
Evaluate whether the loan is active, the member is eligible, the renewal limit remains, the item is renewable, and another member has a qualifying reservation. Return a stable reason code when renewal is denied.

## Contract considerations
- Make renewal idempotent or protect retries from extending the due date twice.
- Calculate due dates using the library's configured calendar policy.
- Keep reservation priority consistent under concurrent renewal attempts.
- Return the updated due date and renewal count on success.
- Avoid leaking another member's identity or reservation details.

## Test cases
Cover first and final allowed renewal, overdue loans, suspended members, reserved items, concurrent requests, and retries after a network timeout.

## Open decisions
Specify reservation priority, grace periods, renewal limits, and whether staff overrides require an audit reason.