# Circulation Due-Date and Timezone Policy

## Goal
Make loan due dates consistent for members, administrators, reminders, and reports regardless of server timezone.

## Rules to define
- The library's authoritative timezone.
- Whether due dates represent a local calendar date or an exact instant.
- Closing-time and non-working-day adjustments.
- Grace periods and renewal effects.
- Treatment of daylight-saving transitions where applicable.

## Data model guidance
Store instants in UTC when a precise event time matters. Store policy calendar dates as dates, not as midnight timestamps that can shift when converted. Keep the timezone identifier used for policy calculations.

## API behavior
Return due date in an unambiguous ISO format and expose the applicable timezone or policy context where clients need it. Avoid parsing locale-formatted date strings.

## Validation
Test dates around midnight, month/year boundaries, leap days, closed days, and daylight-saving transitions. Verify that reminder jobs and overdue calculations use the same policy function as the API.