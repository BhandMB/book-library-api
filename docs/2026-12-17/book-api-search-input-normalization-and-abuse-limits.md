# Search Input Normalization and Abuse Limits

## Purpose

Define robust search API behaviour for titles, authors, identifiers, and free-text queries. Normalize whitespace and supported Unicode consistently while preserving meaningful punctuation. Validate query length and page size, allowlist sort options, and apply request rate limits appropriate to the deployment. Use parameterized queries and escape wildcard semantics where required. Return stable pagination metadata and avoid leaking database errors. Tests should cover empty input, very long strings, unusual Unicode, wildcard characters, invalid sort values, and rate-limit responses. Document expected behaviour in the OpenAPI contract.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
