# Book Library API Validation and Error Response Catalog

## Purpose
A proposed validation and error contract, not a claim about current endpoint behavior.

## Validation
Check required fields, lengths, identifier formats, numeric ranges, enum values, and domain references before changing state.

## Error envelope
Use a stable machine-readable code, safe human-readable message, optional field errors, and correlation ID. Never expose stack traces, SQL details, secrets, or internal class names.

## Status and compatibility
Document status codes consistently for malformed input, authentication, authorization, missing resources, and state conflicts. Treat error-code changes as API contract changes.

## Tests
Cover missing fields, malformed IDs, unknown enums, unavailable references, forbidden operations, concurrent conflicts, and unexpected failures without internal details.