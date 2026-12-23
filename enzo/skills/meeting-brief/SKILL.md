---
name: meeting-brief
description: Use when someone is preparing for a customer or prospect meeting, asks "brief me before my call", or asks what their next meeting is and what they need to know going in.
---

# Meeting brief

## Steps

1. Find the meeting. If they named the account, skip to step 2. Otherwise call `list_upcoming_meetings` (default 7 days) and take the meeting they mean; with no hint, the soonest external one. Each meeting names its `accounts`.
   - No upcoming meeting: say so. Do not brief a different account.
2. Call `get_account` for that account. The default brief has what a prep needs.
3. Write the prep in this order:
   - the meeting: when, and who from their side is expected
   - where the account stands and what blocks it
   - the people who matter: champion and economic buyer by name if recorded, and anyone who has gone quiet
   - the live deal: stage, amount, close date, the top risk, the next milestone
   - what to get out of this meeting: the next move, and the gaps Enzo lists as still missing
   - open actions that touch this account
4. If they ask what was said last time, call `search_comms` for the account with `comm_kind` `meeting`, then `get_comm` on the most recent one.

## Rules

- One account, one meeting. Never mix in facts from another account.
- Say when Enzo's read was made. A meeting held yesterday may not be reflected until tonight's run.
- Do not write to Enzo while preparing. After the meeting, if they tell you what happened, offer to save it with `add_note` (it shows at once and changes Enzo's analysis tonight).
