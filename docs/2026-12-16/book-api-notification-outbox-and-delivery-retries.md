# Notification Outbox and Delivery Retries

## Objective
Prevent important circulation notifications from being lost when a database transaction succeeds but an external email or messaging provider is unavailable.

## Outbox pattern
Write the business change and a notification-outbox event in the same database transaction. A background worker claims pending events, sends them, and records delivery outcome and attempt metadata.

## Retry policy
Use bounded exponential backoff with jitter and a maximum attempt count. Distinguish transient provider errors from permanent invalid-recipient errors. Move exhausted events to a reviewable dead-letter state rather than retrying forever.

## Duplicate handling
Delivery may be at least once. Include a stable event identifier and use provider idempotency support where available. Notification templates should avoid exposing unnecessary member or loan details.

## Operations
Monitor queue age, retry volume, and dead-letter count. Provide a safe replay action with authorization and audit logging.

## Acceptance criteria
- Business transactions do not depend on provider availability.
- Failed delivery is observable and retryable.
- Replaying an event does not duplicate the underlying circulation action.
- Sensitive content is minimized in stored payloads and logs.