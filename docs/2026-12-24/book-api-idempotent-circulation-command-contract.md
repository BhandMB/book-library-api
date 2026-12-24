# Idempotent circulation command contract

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Recommend idempotency behavior for checkout, return, renewal, and reservation commands. Define key scope, duplicate request handling, response replay, expiry, and conflict cases. Include API and concurrency test ideas. Confirm actual endpoint behavior before treating this as implemented.

## Review checklist

- Confirm actual application behavior and repository evidence before treating recommendations as implemented.
- Identify responsible roles, permissions, and approvals.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context without exposing secrets or unnecessary personal data.
- Record assumptions, unresolved questions, and follow-up work.

## Verification notes

- Review relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual application as it evolves.
