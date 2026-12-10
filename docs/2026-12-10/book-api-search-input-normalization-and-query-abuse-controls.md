# Book API search normalization and query abuse controls

## Input contract
Set maximum query length, allowed filter combinations, page-size limits, and supported sort fields. Normalize whitespace and Unicode consistently while preserving legitimate titles and author names. Treat wildcard and reserved characters as data, not executable query syntax.

## Query safety
Use parameterized queries and allowlisted sort expressions. Bound expensive filters and avoid unbounded relationship fetches. Apply the caller's authorization scope before returning results or aggregate counts.

## Verification
Test very long strings, Unicode normalization variants, wildcard characters, malformed filters, invalid sort fields, high page sizes, and concurrent expensive searches. Inspect query plans and verify private records do not leak through facets or counts.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
