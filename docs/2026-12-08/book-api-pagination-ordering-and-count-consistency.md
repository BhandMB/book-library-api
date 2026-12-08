# Book API pagination, ordering, and count consistency

Specify page numbering, maximum size, default sort, allowlisted sort fields, and empty-page behavior. Use deterministic ordering with a unique tie-breaker. Ensure content and total-count queries apply identical filters and authorization scope; document snapshot guarantees when records change during paging.

Test first, middle, last, and out-of-range pages, duplicate sort values, concurrent inserts/deletes, invalid sizes, unsupported sort fields, and filtered counts. Inspect SQL plans and query counts to detect unbounded scans, private-record leakage, and N+1 behavior.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
