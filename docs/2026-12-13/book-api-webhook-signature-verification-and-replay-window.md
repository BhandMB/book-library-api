# Book API webhook signature verification and replay window

**Date:** 2026-12-13  
**Document type:** Engineering design and review note

## Objective

Design webhook verification using raw request bytes, keyed signatures, constant-time comparison, timestamp tolerance, and event identifiers. Cover secret rotation, duplicate delivery, replay protection, safe error responses, and tests for tampered payloads and stale timestamps.

## Review checklist

- [ ] Confirm the proposal against the current repository structure and implemented behavior.
- [ ] Identify security, privacy, data-integrity, and operational failure modes.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Document observability and recovery expectations where relevant.
- [ ] Update implementation status only after code and tests provide evidence.

## Scope note

This document is design guidance. It does not claim that the described capability is already implemented, tested, or deployed.
