# Book API Observability, Correlation, and Sensitive Log Redaction

## Purpose

Make failures diagnosable without leaking credentials or personal information.

## Correlation

Accept or generate a validated request correlation identifier and propagate it across application logs and downstream calls. Do not trust arbitrary client values as log-safe strings; constrain length and character set.

## Structured events

Record event time, operation, outcome, duration, service version, and correlation identifier. Add resource identifiers only when they are non-sensitive and useful for diagnosis.

## Redaction

Never log passwords, access tokens, refresh tokens, session cookies, or full payment credentials. Review request bodies and exception messages before logging. Prefer allowlisted fields over attempting to redact every possible secret after the fact.

## Monitoring

Define latency, error-rate, saturation, and dependency-health indicators. Avoid high-cardinality labels that include raw user input or identifiers.

## Verification scenarios

Inject sensitive values into headers and request bodies, trigger validation errors, and inspect logs and traces. Verify correlation survives asynchronous boundaries without exposing secrets.

## Acceptance criteria

Logging fields, redaction rules, correlation behavior, and alert ownership are documented and tested.
