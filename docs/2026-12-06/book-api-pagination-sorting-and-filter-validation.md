# Pagination, sorting, and filter validation

## Request contract
Define page or cursor semantics, maximum page size, supported sort fields, sort direction, and filter syntax. Reject invalid values rather than silently accepting arbitrary property names.

## Stable results
Use a deterministic tie-breaker such as the primary key. Document how concurrent inserts and updates affect offset pagination. Prefer cursor pagination for large or frequently changing collections when suitable.

## Query safety
Parameterize filters, cap search length, escape wildcard characters according to the contract, and avoid exposing unindexed expensive query combinations.

## Response
Return a consistent page envelope with items and navigation metadata. Include total counts only when they are useful and safe for the caller's authorization scope.

## Tests
Cover empty pages, maximum limits, invalid sort keys, duplicate sort values, malicious filter strings, and user-scoped totals.