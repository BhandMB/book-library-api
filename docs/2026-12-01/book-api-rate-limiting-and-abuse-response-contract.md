# Book API Rate Limiting and Abuse Response Contract

## Purpose

Specify fair request limits and predictable client behavior without treating rate limiting as a substitute for authentication or authorization.

## Policy dimensions

Define limits by authenticated principal, endpoint sensitivity, and any shared infrastructure constraints. Document burst allowance, sustained rate, window algorithm, and trusted service exceptions. Avoid relying only on IP addresses where many legitimate users may share an address.

## Response contract

For rejected requests, return a stable rate-limit response and a retry hint where safe. Ensure clients do not retry immediately in a tight loop. Do not expose internal capacity details.

## Client guidance

Use bounded exponential backoff with jitter for retryable requests. Respect server retry guidance and stop retrying after a documented maximum. Do not automatically retry non-idempotent mutations unless an idempotency contract exists.

## Monitoring

Track allowed and rejected request counts, top affected endpoint classes, and unusual bursts. Avoid logging access tokens or unnecessary personal identifiers.

## Verification scenarios

- Exceed a configured limit and inspect response headers/body.
- Verify limits are isolated appropriately between users.
- Confirm trusted internal operations follow an explicit policy.
- Simulate client retries and verify backoff.
- Verify sensitive endpoints have stricter controls where justified.

## Acceptance criteria

Limits, response semantics, client retry behavior, monitoring, and exception policy are documented and tested under representative load.
