# Book API Search Index and Query Plan Review

## Purpose

Provide a repeatable review process for search performance as the book catalog grows. This is a measurement plan, not a claim that specific indexes are present.

## Query inventory

List the actual search endpoints and capture representative query shapes: exact ISBN lookup, title prefix, author match, category filter, combined filters, and paginated browsing. Record expected selectivity and sort order.

## Index review

Use database execution plans to determine whether indexes support the real predicates and ordering. Consider composite indexes only when their leading-column order matches common query patterns. Avoid adding indexes solely because a field appears in a filter; measure write overhead and storage cost.

## Measurement protocol

- Record database version, dataset size, and hardware/runtime context.
- Use representative data distribution, including common and rare terms.
- Capture baseline latency and rows examined.
- Compare warm and cold cache results where meaningful.
- Run concurrent read/write workloads.
- Track p50, p95, and p99 latency, not only averages.

## Safety checks

Ensure search input is parameterized and normalized. Avoid leading-wildcard scans for large catalogs unless the chosen search technology supports them. Confirm tenant or ownership filters remain part of the query.

## Acceptance criteria

The review includes query plans, before/after measurements, index rationale, write-impact assessment, and regression thresholds. Every proposed index is tied to an observed query pattern.
