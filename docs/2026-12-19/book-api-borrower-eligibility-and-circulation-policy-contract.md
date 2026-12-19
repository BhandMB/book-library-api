# Borrower Eligibility and Circulation Policy Contract

## Purpose

Document borrower eligibility checks for checkout and reservation operations. Define how account status, outstanding items, overdue items, and configured limits affect eligibility. Keep policy decisions centralized so endpoints do not implement conflicting rules. Return stable, actionable error codes without disclosing private account details. Test boundary limits, suspended accounts, concurrent checkouts, policy changes, and attempts to bypass checks through alternate endpoints.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
