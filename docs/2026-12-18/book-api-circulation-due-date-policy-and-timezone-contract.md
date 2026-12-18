# Circulation Due-Date Policy and Timezone Contract

## Purpose

Document how due dates are calculated and represented by the API. Define the library's business timezone, whether due dates are date-only or timestamps, grace periods, closed-day adjustments, and daylight-saving behaviour. Keep storage and serialization conventions consistent and avoid deriving due dates from the server's local timezone. Explain boundary behaviour for checkout near midnight and for policy changes. Test daylight-saving transitions, leap days, closed dates, client timezone differences, and repeatable calculations.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
