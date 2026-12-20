# API Rate Limit Contract and Client Retry Guidance

## Purpose

Document rate-limit behaviour for public and authenticated endpoints. Specify applicable limits, response headers, retry guidance, and whether limits are scoped by user, token, or client address. Return a stable response shape and avoid leaking internal infrastructure details. Clients should respect retry guidance and avoid tight retry loops. Test burst traffic, boundary requests, authenticated and anonymous callers, and consistent behaviour across application instances.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
