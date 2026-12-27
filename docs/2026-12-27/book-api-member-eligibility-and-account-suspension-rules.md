# Member Eligibility and Account Suspension Rules

## Purpose
Specify API expectations when a library member's account is inactive or restricted. This is a proposed contract and test guide, not proof that member eligibility checks are implemented.

## Eligibility
Before borrowing, renewing, or reserving, evaluate the member's current status and applicable policy restrictions. Define whether outstanding overdue items, unpaid charges, expired membership, or administrative suspension affect each operation.

## Authorization and privacy
Return a consistent, non-sensitive explanation when an action is denied. Do not expose internal suspension notes or another member's information. Administrative override must require an explicit permission and audit record.

## State changes
A suspension or reactivation should not erase circulation history. Define how existing loans and reservations are handled when an account becomes restricted.

## QA
Test expired membership, suspended accounts, permitted read-only access, administrative override, reactivation, and concurrent status changes during a circulation request.