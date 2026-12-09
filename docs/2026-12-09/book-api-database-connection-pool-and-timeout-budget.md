# Book API database connection pool and timeout budget

## Timeout design
Set explicit budgets for inbound requests, connection acquisition, database statements, and downstream calls. Ensure nested timeouts fit within the overall request deadline. Avoid unbounded waits and retries that amplify database saturation.

## Pool sizing and observability
Choose pool limits based on database capacity and expected application instances, not arbitrary maximums. Monitor active, idle, pending, and timed-out connections. Ensure connections are returned on exceptions and long-running work is not performed while holding a transaction open.

## Verification
Load-test representative read/write traffic, simulate slow queries and database unavailability, and inspect pool exhaustion behavior. Confirm errors are bounded, resources recover after load, and sensitive connection details are not logged.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
