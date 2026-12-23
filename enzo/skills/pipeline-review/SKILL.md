---
name: pipeline-review
description: Use when someone asks for a pipeline or forecast review, which deals are at risk, what will close this month or quarter, what could slip, or how a rep's or the team's deals look.
---

# Pipeline and forecast review

## Steps

1. Decide whose deals. No `owner` means the signed-in person's. A leader asking about the team passes `owner` `"team"`; about one rep, that rep's email (`find` with `types` `["user"]` turns a name into an email; `whoami` lists their direct reports). The whole company is `"all"`.
2. Call `list_deals` for that owner. For a period, pass `close_on_or_after` and `close_on_or_before` as dates. For at-risk deals only, pass `stalled` true.
3. Report each deal with its account, owner, stage, amount, close date, whether it is `stalled`, its `top_risk` and its `next_milestone`.
4. For a forecast, total the amounts of the open deals closing in the period and list separately the ones that could slip: stalled deals, and deals whose top risk or missing next milestone puts the date in doubt. Show the arithmetic.
5. For any deal they want to dig into, open its account with `get_account`.

## Rules

- A workspace without an approved scoring model has no chance of winning on its deals. When `chance_note` is present, say what it says, and build the forecast from stage, amount, close date and risk. Never invent a percentage.
- Use the stage names the rows carry. Where a row has a CRM stage, that is the stage their CRM shows.
- This is for coaching and planning. Do not count or rank what reps did or did not do with Enzo's suggestions.
- Lists page: if `has_more` is true, say the list is partial or fetch the next page before totaling.
