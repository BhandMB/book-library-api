# Book API audit event schema and sensitive-field redaction

## Event design
Define a versioned audit schema with event ID, actor, action, target type/reference, timestamp, outcome, and correlation ID. Capture enough context to investigate changes without copying entire request or response bodies.

## Redaction
Never store passwords, access tokens, refresh tokens, session cookies, or unnecessary personal data in audit events. Use an explicit allowlist of safe metadata and document retention and access permissions for audit records.

## Verification
Test successful and denied operations, sensitive-field payloads, schema evolution, clock consistency, and audit-write failure behavior. Ensure audit records cannot be edited through ordinary application endpoints.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
