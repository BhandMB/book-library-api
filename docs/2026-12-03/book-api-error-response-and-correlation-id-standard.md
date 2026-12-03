# Book API error response and correlation ID standard

## Goal
Give API clients stable, actionable errors without exposing internal implementation details.

## Response shape
Standardize an error code, human-readable message, optional field-level validation details, timestamp, and correlation ID. Keep the shape consistent across authentication, validation, not-found, conflict, rate-limit, and unexpected server errors.

## Status mapping
Use 400 for malformed or invalid input, 401 for missing or invalid authentication, 403 for authenticated but forbidden actions, 404 for absent resources where disclosure is safe, 409 for state conflicts, 429 for throttling, and 500 for unexpected failures. Confirm mappings against the API's existing compatibility contract before changing them.

## Correlation
Accept a validated incoming request ID or generate a new one. Return it in a response header and error body. Include it in structured server logs so support can trace a request across layers.

## Security
Never return stack traces, SQL messages, filesystem paths, tokens, or raw exception text. Sanitize user-controlled values before logging to prevent log injection. Validation errors should identify the field and rule without echoing sensitive input.

## Tests
Verify serialization for each exception category, header/body correlation consistency, and absence of secrets in unexpected-error responses. Ensure successful responses also carry the correlation header if that is the chosen global policy.
