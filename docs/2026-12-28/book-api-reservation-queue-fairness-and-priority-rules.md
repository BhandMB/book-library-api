# Reservation Queue Fairness and Priority Rules

## Purpose
Document predictable reservation ordering. This is a proposed domain contract, not proof that queue-priority behavior is implemented.

## Ordering policy
Choose and publish a deterministic ordering rule, such as reservation creation time with a stable identifier as tie-breaker. If priority classes exist, document eligibility, precedence, and how ties are resolved.

## Queue transitions
When a reservation is fulfilled, cancelled, expired, or becomes ineligible, advance the queue consistently. Avoid allowing a later reservation to bypass an earlier eligible member without a recorded policy reason.

## Concurrency
Use a transactional or otherwise safe approach when multiple copies become available or multiple workers process the queue. A reservation should not be fulfilled twice.

## QA
Test equal timestamps, cancellation at the head, expired members, multiple available copies, concurrent fulfillment, and retry after a timeout. Preserve a traceable event history for queue changes.