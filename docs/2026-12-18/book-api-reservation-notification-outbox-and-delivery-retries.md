# Reservation Notification Outbox and Delivery Retries

## Purpose

Define reliable notification delivery for reservation availability and expiry. Persist a notification intent in the same transaction as the reservation state change using an outbox pattern or equivalent durable mechanism. Process delivery asynchronously with bounded retries and a dead-letter or manual review path. Use stable event identifiers to avoid duplicate user-visible notifications. Do not include unnecessary patron or account information in message payloads. Test process crashes, provider timeouts, duplicate delivery, out-of-order events, and permanent delivery failures.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
