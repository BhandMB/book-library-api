# Reservation Queue Fairness and Expiry

## Goal
Make reservation allocation predictable and prevent expired holds from blocking circulation.

## Queue rules
Define queue ordering, tie-breaking, eligibility, maximum active reservations, and treatment of suspended members. Queue position should be computed from authoritative reservation state rather than trusted from client input.

## Allocation lifecycle
When a copy becomes available, allocate it to the next eligible reservation and create a hold with an explicit expiry instant. Notify the member through the configured channel. If the hold expires or is cancelled, release the copy and process the next eligible reservation.

## Concurrency
Allocation must be atomic so two workers cannot assign the same copy to different members. Use database constraints or locking and make scheduled expiry processing idempotent.

## Audit and visibility
Record allocation, notification outcome, cancellation, and expiry events. Expose only the requesting member's appropriate reservation details, not other members' personal information.

## Tests
Cover simultaneous availability events, notification failure, expiry retries, queue skips, cancellation, and daylight-saving/timezone boundaries.