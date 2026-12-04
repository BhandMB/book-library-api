# Book API rate limit policy and client retry guidance

## Objective
Protect API availability while giving clients predictable recovery behavior.

## Policy
Define limits by authenticated user or client identity, endpoint sensitivity, and time window. Apply stricter controls to authentication and expensive search operations. Document whether limits are fixed-window, sliding-window, or token-bucket based.

## Response contract
Return a consistent rate-limit error and, where supported, retry timing metadata. Avoid exposing internal infrastructure details. Ensure proxy and application layers agree on the trusted client identity.

## Client behavior
Clients should respect retry timing, use bounded exponential backoff with jitter where appropriate, and avoid retrying non-idempotent operations without an idempotency key.

## Acceptance checks
- Limits are applied consistently across application instances.
- Anonymous callers cannot bypass limits by manipulating untrusted headers.
- Rate-limit responses include documented metadata.
- Retry behavior does not create duplicate writes.
- Monitoring can distinguish legitimate bursts from sustained abuse.
