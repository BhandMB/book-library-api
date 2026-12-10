# Book API rate-limit keying and abuse response

## Policy design
Define limits by authenticated principal and, for unauthenticated endpoints, by a carefully chosen network or client signal. Document burst and sustained limits, response headers, retry guidance, and exemptions for trusted internal operations. Avoid using a client-controlled identifier as the sole rate-limit key.

## Failure behavior
Return a stable rate-limit error with a safe retry hint. Ensure throttling does not reveal whether a private resource exists. Apply limits consistently across alternate routes that perform the same costly operation.

## Verification
Test boundary bursts, parallel requests, spoofed headers, account switching, distributed application instances, and recovery after the window resets. Monitor false positives and avoid logging raw credentials or unnecessary IP-linked personal data.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
