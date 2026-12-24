# Database migration review and rollback checklist

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Provide a review checklist for schema changes covering compatibility, indexes, constraints, backfills, deployment order, data validation, rollback feasibility, and backup verification. Do not treat the checklist as evidence that a migration has been run.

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
