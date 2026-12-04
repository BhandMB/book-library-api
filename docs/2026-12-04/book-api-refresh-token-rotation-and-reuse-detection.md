# Book API refresh token rotation and reuse detection

## Objective
Reduce the impact of stolen refresh tokens and make token lifecycle behavior explicit.

## Rotation behavior
On successful refresh, invalidate the presented refresh token and issue a replacement. Store only a secure hash or equivalent protected representation of refresh tokens. Associate token families with a user session and device context where appropriate.

## Reuse handling
If an already-rotated token is presented again, treat it as a possible compromise. Revoke the affected token family according to policy and require fresh authentication. Avoid revealing token validity details to unauthenticated callers.

## Operational controls
Apply expiry, revocation, logout, password-change, and account-disable rules consistently. Never log raw tokens.

## Acceptance checks
- A refresh token can be used successfully only once.
- Reuse of a rotated token triggers the documented response.
- Logout revokes the active session tokens.
- Disabled accounts cannot refresh credentials.
- Concurrent refresh attempts cannot produce two valid descendants unexpectedly.
