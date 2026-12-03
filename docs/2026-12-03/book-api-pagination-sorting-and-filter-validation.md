# Book API pagination, sorting, and filter validation

## Contract
Expose a bounded page size and documented default sort. Validate page index, size, direction, and sort property against an allowlist. Do not concatenate client-supplied sort names into SQL or JPQL.

## Determinism
Add a unique secondary sort key so equal titles or publication dates do not move unpredictably between pages. Define whether page indexes are zero-based and whether out-of-range pages return an empty list or a validation error.

## Filtering
Normalize supported filters such as title query, author, genre, and publication year. Define case sensitivity and whitespace behavior. Reject malformed year ranges and contradictory parameters. Apply authorization constraints before user filters.

## Performance
Use database-side filtering and pagination. Review query plans for common combinations and add indexes only after measuring representative workloads. If total counts are expensive, consider an optional count mode or a cursor-based endpoint.

## Acceptance checks
- Invalid sort keys are rejected.
- Excessive page sizes are rejected or safely capped according to the API contract.
- Repeated requests with unchanged data return stable ordering.
- Filters are parameterized and do not broaden access scope.
- Empty results have a consistent response shape.
- Count and content queries apply equivalent filters.

## Documentation
Include request examples, response metadata, limits, and error response examples in the OpenAPI description.
