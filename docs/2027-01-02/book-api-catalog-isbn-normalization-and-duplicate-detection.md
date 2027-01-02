# Catalog ISBN normalization and duplicate detection

## Purpose
Set review criteria for ISBN handling during catalog creation and updates. This is guidance, not a claim that duplicate detection exists.

## Normalization
Accept common ISBN-10 and ISBN-13 input forms, remove permitted separators, and validate check digits. Preserve the canonical normalized value separately from any display formatting.

## Duplicate policy
Define whether editions, formats, translations, and physical copies are separate records. A matching ISBN may indicate the same edition, but should not automatically merge records without a reviewable rule.

## API behavior
Return a clear validation error for malformed identifiers. For likely duplicates, provide a safe conflict response without exposing restricted catalog metadata.

## Test scenarios
Test valid and invalid check digits, hyphenated values, whitespace, leading zeros, ISBN-10 to ISBN-13 conversion, and concurrent create requests.

## Decisions
Confirm identifier uniqueness scope, alternate identifiers, and manual duplicate-resolution permissions.