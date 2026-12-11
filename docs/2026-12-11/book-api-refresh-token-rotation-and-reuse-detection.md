# Book API refresh token rotation and reuse detection

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Design refresh-token rotation with hashed token storage, one-time use, family/session identifiers, expiry, revocation, and reuse detection. Explain concurrent refresh behavior, secure cookie or client storage considerations, logout semantics, and tests for replay and revoked sessions. Avoid logging bearer credentials.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
