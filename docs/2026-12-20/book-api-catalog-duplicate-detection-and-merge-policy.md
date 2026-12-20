# Catalog Duplicate Detection and Merge Policy

## Purpose

Define how duplicate book records are detected and reviewed. Compare normalized identifiers such as ISBN alongside title and author metadata, but do not automatically merge records based only on fuzzy similarity. Preserve copy-level circulation history and map references to the surviving catalog record. Require an authorized review for ambiguous matches and record the merge provenance. Test duplicate identifiers, missing ISBN values, conflicting metadata, and rollback or correction of an erroneous merge.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
