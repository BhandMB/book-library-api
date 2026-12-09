# Book API request validation and error schema compatibility

## Contract
Define a stable error response containing a machine-readable code, safe message, field-level details where appropriate, and correlation identifier. Avoid returning stack traces, SQL details, or internal class names. Distinguish malformed input, validation failure, missing resource, forbidden access, conflict, and transient server failure.

## Compatibility
Treat error fields and codes as public API behavior. Add optional fields compatibly; do not repurpose an existing code with a different meaning. Document which errors clients may safely retry.

## Tests
Validate malformed JSON, missing fields, invalid formats, oversized payloads, unknown identifiers, authorization failures, and unexpected exceptions. Confirm clients can parse errors without depending on message wording.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
