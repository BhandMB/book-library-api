# Pagination Cursor Stability and Filter Binding

## Problem
Offset pagination can produce duplicates or missing records when a collection changes between page requests.

## Cursor design
Use a stable sort key with a unique tie-breaker, such as creation timestamp plus record ID. Encode the cursor so clients cannot alter internal query values. Bind the cursor to the normalized filter and sort definition used for the first request.

## Validation
Reject malformed, expired, or mismatched cursors with a consistent client error. Apply maximum page sizes and allowlist sortable fields. Never concatenate cursor content into raw SQL.

## Consistency expectations
Document whether pagination provides best-effort traversal or a snapshot-like view. For rapidly changing circulation data, consider a snapshot timestamp or another explicit consistency boundary.

## Acceptance criteria
- Repeated page requests do not return duplicate records under stable data.
- A cursor cannot be reused with different filters.
- Invalid cursors fail safely.
- Ordering is deterministic, including records with equal timestamps.