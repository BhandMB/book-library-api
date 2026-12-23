# Sensitive operation audit event schema

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Recommend an audit event structure for sensitive catalog and circulation actions, including actor, action, target, timestamp, outcome, correlation identifier, and safe change summary. Exclude secrets and unnecessary personal data. Verify actual logging before describing it as implemented.

## Review checklist

- Confirm actual application behavior and repository evidence before treating recommendations as implemented.
- Define responsible roles, permissions, and required approvals.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context while avoiding unnecessary personal or sensitive data.
- Record assumptions, unresolved questions, and follow-up work.

## Verification notes

- Review relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual application as it evolves.
