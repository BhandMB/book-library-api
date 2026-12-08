# Book API idempotent writes and retry safety

For retryable writes, accept an idempotency key scoped to principal and operation. Persist the key, request fingerprint, processing state, and original outcome reference for a documented retention period. A repeated key with the same payload returns the original outcome; reuse with a different payload returns conflict.

Define crash behavior before commit, after commit but before response, and while processing. Test simultaneous duplicate requests, timeout/retry, changed payload, expired key, and rollback. Keep idempotency persistence and domain mutation within a reliable transaction boundary; retain database uniqueness constraints as a second safeguard.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
