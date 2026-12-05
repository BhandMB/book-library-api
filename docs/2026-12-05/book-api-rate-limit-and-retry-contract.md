# Rate-limit and retry contract

## Policy
Apply limits by authenticated user where available and by a conservative client/IP key for anonymous traffic. Use separate budgets for login, search, and ordinary reads/writes. Avoid leaking account existence through limit behavior.

## Response
Return HTTP 429 with a stable machine-readable error code and a Retry-After value when known. Include correlation metadata, but no internal limiter details.

## Client guidance
Clients should honor Retry-After, use bounded exponential backoff with jitter for retryable requests, and avoid retrying non-idempotent writes unless an idempotency key is supported.

## Operations
Make limits configurable, observable, and documented. Ensure shared deployments use a distributed limiter rather than per-instance memory when consistent enforcement is required.

## Tests
Verify burst limits, window reset, authenticated key isolation, proxy header trust configuration, and that a throttled request does not partially mutate data.