# Book API Authentication Token Expiry and Revocation Contract

## Purpose

Specify how API clients behave when credentials expire, are revoked, or become invalid.

## Token lifecycle

Document token type, issuer, audience, expiry, renewal mechanism, and revocation expectations. Keep access tokens short-lived where appropriate and protect refresh credentials as high-value secrets.

## Authorization checks

Authentication establishes the caller identity; every resource operation must still enforce ownership and role permissions. A valid token must not grant access to another user's books or private lists.

## Expiry behavior

Return a stable unauthorized response for expired or invalid credentials without exposing token-validation internals. Clients should avoid infinite refresh loops and clear local session state when renewal is no longer possible.

## Revocation

Define how logout, account disablement, credential reset, and suspected compromise affect active tokens. Document any propagation delay and the security trade-off of stateless validation.

## Verification scenarios

Test expired tokens, malformed tokens, revoked refresh credentials, disabled users, and attempts to access another user's resource. Verify secrets are absent from logs.

## Acceptance criteria

Token lifecycle, revocation guarantees, error semantics, and client recovery are documented and tested.
