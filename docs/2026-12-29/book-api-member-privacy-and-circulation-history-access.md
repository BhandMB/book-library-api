# Member Privacy and Circulation History Access

> Design and review guidance. This document describes recommended behavior and acceptance criteria; it does not claim that the capability is already implemented.

## Purpose

This note captures a focused review area for Library member data. Use it when planning changes, reviewing a pull request, or preparing a reproducible demonstration.

## Recommended rules

- Scope circulation history to the authenticated member unless an authorized staff workflow applies.
- Avoid exposing another member's borrowing activity through search, error messages, or nested responses.
- Define retention and deletion handling for historical records while preserving required aggregate accounting.
- Add negative authorization cases for guessed member IDs and direct object references.

## Review workflow

1. Confirm the current behavior from the source code, API contract, and existing tests before changing anything.
2. Identify the responsible controller, service, persistence model, and authorization boundary.
3. Document normal, boundary, invalid-input, retry, and unauthorized scenarios.
4. Implement the smallest coherent change and update API or user-facing documentation where behavior changes.
5. Add focused automated tests for the rules above and run the relevant build and test suite.

## Acceptance checklist

- [ ] Business rules and state transitions are explicit and consistent.
- [ ] Validation occurs at the application boundary and is repeated where integrity requires it.
- [ ] Authorization is enforced server-side for every protected operation.
- [ ] Failure and retry behavior cannot create duplicate or partially committed records.
- [ ] Audit information is sufficient for review without exposing secrets or unnecessary personal data.
- [ ] Documentation and examples match verified implementation behavior.

## Operational considerations

Review migration and backward-compatibility impact before changing persisted data or response contracts. Prefer observable, reversible changes and record any unresolved assumptions as follow-up work.

## Verification evidence

For a completed implementation, attach the relevant test names, sample request/response, and a concise manual verification note. Until that evidence exists, treat this document as a proposal and review checklist only.
