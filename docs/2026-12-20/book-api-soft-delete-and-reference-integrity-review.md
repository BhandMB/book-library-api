# Soft Delete and Reference Integrity Review

## Purpose

Review whether catalog and borrower-related records require soft deletion, archival, or hard deletion. Define which records must remain because of circulation history, audit requirements, or legal retention. Ensure deleted or archived records cannot be used in new transactions while historical references remain readable to authorized users. Document restoration rules and prevent accidental cascade deletion. Test deletion with active loans, historical transactions, linked reservations, and restoration.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
