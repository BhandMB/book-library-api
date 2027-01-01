# Member Notification Preferences and Delivery Audit

> Proposed design and review guidance. This document is not evidence that the capability is already implemented.

## Purpose

Capture a practical review baseline for library notifications.

## Recommended rules

- Store explicit member preferences for supported notification categories and channels.
- Respect opt-out and account status before scheduling non-essential messages.
- Avoid including sensitive circulation details in notification previews or logs.
- Record delivery attempts and outcomes without treating a provider acceptance as guaranteed delivery.

## Review workflow

1. Inspect the current implementation and identify the responsible UI, service, persistence, or device boundary.
2. Specify expected success, failure, retry, and recovery behavior.
3. Check authorization, privacy, and data-integrity requirements before changing state.
4. Add focused tests for important edge cases and update project documentation.
5. Verify the result with reproducible steps and record remaining limitations.

## Acceptance checklist

- [ ] Behavior and state transitions are deterministic.
- [ ] Validation and authorization are applied at the correct boundary.
- [ ] Failures and retries cannot create duplicate or misleading state.
- [ ] Sensitive data is excluded from logs and public examples.
- [ ] Relevant edge cases are covered by automated checks.
- [ ] Documentation reflects verified implementation behavior.

## Verification evidence

When implemented, record relevant test names, representative scenarios, and concise manual verification steps. Until then, treat this document as a proposal and review checklist only.
