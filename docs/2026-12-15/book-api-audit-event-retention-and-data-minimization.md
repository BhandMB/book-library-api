# API Audit Event Retention and Data Minimization

## Principles
Audit events should support security review and operational troubleshooting without becoming a second store of sensitive user data.

## Event design
Record event type, actor reference, target reference, timestamp, outcome, correlation ID, and a concise reason code. Prefer stable identifiers and structured metadata over copying entire request bodies.

## Exclusions
Never store passwords, access tokens, session cookies, full payment details, or unnecessary personal data in audit payloads. Sanitize user-controlled strings to prevent log injection.

## Access and retention
Restrict audit access to authorized operators. Define retention by event category and applicable policy. Protect exports and record access to sensitive audit searches.

## Integrity and operations
Use append-only semantics where practical. Monitor ingestion failures and storage growth. If events are forwarded to another system, define retry and duplicate-handling behavior.

## Acceptance checks
- Sensitive fields are absent from persisted audit events.
- Events can be correlated across API requests.
- Retention and deletion are testable and documented.
- Audit failure behavior is explicit and does not silently hide critical security events.