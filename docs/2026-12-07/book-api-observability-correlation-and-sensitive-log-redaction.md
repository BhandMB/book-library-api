# API correlation and sensitive log redaction

## Correlation
Accept a validated request correlation identifier or generate one at the service boundary. Propagate it through application logs and downstream calls while preventing untrusted values from injecting log lines.

## Safe telemetry
Record route template, method, status, duration, and safe diagnostic context. Do not log passwords, access/refresh tokens, session cookies, full payment details, or unnecessary personal data.

## Error handling
Return the correlation identifier in the standard error envelope. Keep stack traces and internal implementation details in restricted server-side diagnostics only.

## Retention and access
Restrict log access, define retention, and protect exported diagnostics. Review third-party telemetry destinations and data residency requirements.

## Verification
Use test payloads containing known secret markers and assert that they do not appear in application logs, error responses, or telemetry exports.