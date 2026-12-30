# Book Copy Condition and Withdrawal Audit

> Review guidance and proposed acceptance criteria. This document does not claim that the capability is implemented.

## Purpose

This guide captures practical design and verification considerations for library inventory API.

## Recommended rules

- Define condition states and permitted transitions for each physical copy.
- Require a reason and staff identity when a copy is marked damaged, lost, or withdrawn.
- Prevent unavailable copies from being newly borrowed or reserved.
- Preserve inventory history so catalog totals can be reconciled.

## Review workflow

1. Inspect the current implementation and identify the relevant UI, service, persistence, or configuration boundary.
2. Describe expected behavior for success, empty results, invalid input, authorization failure, and transient errors.
3. Check that retries and repeated user actions do not create duplicate or inconsistent state.
4. Update tests and documentation with the smallest coherent implementation change.
5. Verify the result using reproducible steps and record any remaining limitations.

## Acceptance checklist

- [ ] Behavior is deterministic and documented.
- [ ] Validation and authorization are enforced at the appropriate boundary.
- [ ] Loading, success, empty, and failure states are distinguishable where applicable.
- [ ] Sensitive values are not exposed in logs, URLs, or user-facing errors.
- [ ] Automated checks cover important boundary and regression cases.
- [ ] Public documentation matches verified repository behavior.

## Verification evidence

For an implemented change, attach relevant test names, sample scenarios, and a concise manual verification note. Until then, use this document as a proposal and review checklist, not as evidence of shipped functionality.
