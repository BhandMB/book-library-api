# Inventory Adjustment Authorization and Audit

## Purpose

Specify authorized inventory adjustment workflows for lost, damaged, withdrawn, and newly acquired copies. Record the reason category, actor, timestamp, affected copy, and approval reference. Keep circulation history intact when a copy changes availability. Prevent patrons from invoking staff-only adjustments and guard against duplicate submissions. Test invalid state transitions, concurrent adjustments, reversals, and audit completeness.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
