# Book API object ownership and authorization boundaries

## Objective
Prevent insecure direct object references when clients submit IDs for books, loans, reviews, or user-owned lists.

## Policy
Authenticate the caller, load the target resource, and authorize the requested action against its owner or assigned role. Never treat an unguessable UUID as an authorization mechanism. For nested resources, verify the parent-child relationship rather than trusting both IDs independently.

## Endpoint review
For every read, update, delete, and relationship operation, document whether it is public, authenticated, owner-only, or role-restricted. Apply the policy in the service layer so alternate controllers and background paths cannot bypass it.

## Negative tests
- User A reads, updates, or deletes User B's private list.
- User A submits a review ID belonging to User B.
- A nested route combines a valid parent ID with a child ID from another parent.
- A regular user invokes an administrator-only moderation action.
- An unauthenticated caller accesses a private endpoint.

## Assertions
Denied writes must leave persisted state unchanged. Responses should avoid disclosing whether another user's private object exists when that distinction is sensitive. Record authorization failures with a correlation ID, not secrets or full payloads.

## Maintenance
When adding a new endpoint, require an ownership test and an explicit entry in the endpoint authorization inventory.
