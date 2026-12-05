# Refresh-token rotation and reuse response

## Contract
A successful refresh exchanges one valid refresh token for a new access token and a new refresh token. The previous refresh token becomes unusable immediately.

## Token family
Associate rotated tokens with a session/token-family identifier. Store only a secure hash of refresh tokens, plus expiry, issue time, revocation state, and family linkage.

## Reuse detection
If a previously rotated token is presented again, treat it as possible theft: revoke the token family, invalidate the session, and require fresh authentication. Return a generic authentication failure that does not reveal token state.

## Concurrency
Use an atomic compare-and-swap or transaction so two simultaneous refresh requests cannot both succeed. Define client behavior for a lost refresh response; avoid unsafe grace periods unless explicitly designed and bounded.

## Tests
Cover expiry, replay, concurrent refresh, logout, password change, account disablement, and refresh after revocation. Never log raw tokens.