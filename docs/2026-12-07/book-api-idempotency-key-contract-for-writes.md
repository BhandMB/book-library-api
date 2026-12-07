# Idempotency key contract for write operations

## Purpose
Make client retries safe when a write request times out and the client cannot determine whether the server committed it.

## Request rules
Require an idempotency key for selected non-idempotent operations. Scope keys to the authenticated principal and operation. Store a request fingerprint so reuse with different parameters is rejected.

## Persistence
Persist key, fingerprint, processing state, response status, and safe response body reference atomically with the business operation. Define expiry and cleanup without allowing a still-active operation to be duplicated.

## Concurrency
Concurrent requests with the same key must converge on one operation. A request arriving while the first is processing should receive a documented in-progress response or the stored final result.

## Tests
Cover duplicate submission, same key with changed payload, concurrent requests, timeout after commit, server restart, and key reuse after expiry.