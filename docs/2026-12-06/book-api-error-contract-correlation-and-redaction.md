# Error response, correlation ID, and redaction standard

## Response shape
Use a stable machine-readable error code, human-readable safe message, optional field violations, and correlation ID. Keep the shape consistent across validation, authorization, conflict, and server errors.

## Status mapping
Use appropriate HTTP status codes and do not return stack traces, SQL messages, filesystem paths, or secrets. Avoid exposing whether a private resource exists when authorization fails.

## Logging
Log the correlation ID, route template, outcome, and safe diagnostic context. Redact credentials, tokens, personal data, and request fields not needed for diagnosis.

## Client compatibility
Treat error codes as the stable contract; messages may change. Document retryable and non-retryable errors, especially for writes with uncertain outcomes.

## Verification
Assert response schema and redaction in integration tests. Confirm that a single request can be traced across logs without recording sensitive payloads.