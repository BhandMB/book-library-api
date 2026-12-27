# Circulation Idempotency and Retry Contract

## Purpose
Describe safe retry behavior for state-changing circulation endpoints. This is API design guidance, not confirmation that idempotency keys are implemented.

## Contract
For operations where duplicate execution would change inventory or member state, accept a client-generated idempotency key or equivalent request identity. Define key scope, retention period, and behavior when the same key is reused with a different payload.

## Expected behavior
- Same key and same payload returns the original outcome where safe.
- Same key with a different payload returns a conflict.
- A retry after a timeout does not create a second loan, return, or reservation.
- Keys are scoped to the authenticated actor and operation.
- Sensitive request data is not exposed in key storage or logs.

## QA
Simulate response loss after commit, repeated requests, concurrent retries, expired keys, and mismatched payloads. Verify the stored business state and returned response remain consistent.