# Book API pagination count and snapshot consistency

## Contract
Document whether page results and total counts represent the same logical snapshot when records are changing concurrently.

## Requirements
Use deterministic ordering with a unique tie-breaker. Validate page size and offsets. Ensure count queries apply the same authorization and filter predicates as data queries. Avoid exposing records outside the caller's scope through totals.

## Consistency options
For ordinary catalog browsing, eventual consistency may be acceptable if documented. For exports or workflows requiring stable traversal, consider cursor pagination or snapshot-based reads.

## Tests
Insert and delete records between page requests, update sort keys, use equal sort values, change filters, and compare count/data authorization. Verify no duplicate or skipped records beyond the documented consistency model.
