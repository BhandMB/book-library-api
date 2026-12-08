# Book API authentication and object authorization tests

Document authentication requirements and object-level permissions for every endpoint. Derive ownership from the authenticated principal, not a client-supplied owner ID. Enforce checks in the service layer and cover both detail and collection/search endpoints.

Test unauthenticated and expired sessions, cross-user reads and writes, guessed identifiers, role escalation, and attempts to change immutable ownership. Verify denied operations do not mutate data. Return consistent safe errors and redact credentials, tokens, and personal data from logs while retaining correlation identifiers.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
