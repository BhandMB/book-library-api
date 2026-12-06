# Object ownership and authorization boundaries

## Principle
Every operation on a user-owned resource must establish authorization from the authenticated principal, not from a caller-supplied owner ID.

## Review points
- Scope reads, updates, and deletes to the authenticated user or an explicitly authorized librarian role.
- Avoid mass assignment of owner, role, status, and internal identifiers.
- Apply authorization before returning existence-sensitive details.
- Define whether shared resources are public, organization-scoped, or individually owned.
- Ensure nested routes validate ownership of both parent and child resources.

## Error behavior
Use a consistent response policy that does not disclose another user's private record. Include a correlation ID without leaking internal stack traces.

## Tests
Attempt ID substitution, cross-user nested resource access, role escalation through JSON fields, and access after account disablement.