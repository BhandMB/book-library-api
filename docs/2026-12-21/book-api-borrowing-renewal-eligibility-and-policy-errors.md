# Borrowing renewal eligibility and policy errors

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Specify a consistent API contract for renewal eligibility, including overdue items, active reservations, renewal limits, account standing, and policy changes. Recommend stable error codes and tests for allowed and denied cases. The contract is a proposal and must not be mistaken for current API behavior.

## Review checklist

- Confirm the current application behavior and repository evidence before treating any recommendation as implemented.
- Define the responsible role and required authorization for each sensitive action.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context without exposing credentials or unnecessary personal data.
- Record unresolved assumptions and follow-up work explicitly.

## Verification notes

- Review the relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual API and user interface as they evolve.
