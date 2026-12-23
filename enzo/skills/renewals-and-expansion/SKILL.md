---
name: renewals-and-expansion
description: Use when someone asks which customers renew soon, which are at risk of not renewing or churning, which have an expansion or win-back deal open, or who to talk to before a renewal.
---

# Renewals and expansion

## Steps

Pick the list that fits the question. All of these are `list_accounts`; add `owner` `"team"` or `"all"` when they are asking beyond their own book.

- **Renewing soon:** `renews_within_days`, for example 90. Each row has `renews_on`.
- **At risk of not renewing:** `deal_stage` `["at_risk", "renewing"]`. `at_risk` is a customer with no live deal who is not renewing; `renewing` has a renewal deal open.
- **Expansion or win-back in progress:** `deal_stage` `["expanding", "win_back"]`.
- **Lost customers:** `deal_stage` `["former_customer"]`.

Then, for each account they care about, call `get_account`: the brief gives the reason behind its standing, the renewal date and term, the renewal or expansion goal, and the people to talk to with how recently each replied.

## Rules

- Give the reason from the account's own brief. If the list is empty, say there are none in that state; do not widen the search without saying so.
- A renewal date comes from the contract or subscription on record. If an account has none, say the date is not recorded.
- Usage or overage signals are not in Enzo today. Do not imply them.
- To record a renewal term Enzo is missing, `set_subscription_term`, only when the person asks for it.
