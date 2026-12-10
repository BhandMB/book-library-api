# Book API outbox delivery and consumer idempotency

## Reliable event publication
When a database mutation must trigger an event, record the event in an outbox within the same transaction as the domain change. Publish asynchronously and track pending, attempted, and delivered states. Do not assume a successful database commit means the message broker received the event.

## Consumer behavior
Consumers should deduplicate using a stable event identifier and make side effects idempotent. Define retry limits, backoff, dead-letter handling, and operational replay permissions. Preserve event ordering only where the domain requires it.

## Verification
Test process crash after commit, broker outage, duplicate delivery, out-of-order events, poison messages, and replay. Confirm the source record and outbox remain consistent and no event is silently lost.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
