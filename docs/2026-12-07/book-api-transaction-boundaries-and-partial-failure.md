# Transaction boundaries and partial failure review

Trace each write from controller through service and repository. Identify database writes, external calls, event publication, and side effects. Keep transaction boundaries in the service layer around cohesive domain operations.

A database rollback cannot undo an email, file upload, or remote API call. Use an outbox or compensating workflow where reliable delivery is required.

Return a stable error contract and ensure failed operations do not leak internal details. Preserve correlation information for diagnosis.

Inject failures between writes, during event publication, and after a remote timeout. Verify rollback, retry safety, and consistency of related records.