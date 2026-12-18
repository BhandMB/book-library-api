# API Authorization Negative Test Matrix

## Purpose

Create a repeatable negative authorization test matrix for circulation and catalog endpoints. Cover anonymous callers, authenticated patrons, staff, administrators, and resource owners where applicable. Verify both endpoint-level permissions and object-level ownership checks. Confirm that forbidden responses do not reveal whether protected records exist when that distinction is sensitive. Include tests for forged identifiers, changed roles, revoked sessions, and direct API calls that bypass the frontend. Keep expected status codes and response shapes aligned with the published API contract.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
