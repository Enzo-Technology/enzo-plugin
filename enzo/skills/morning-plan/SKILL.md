---
name: morning-plan
description: Use when someone asks what to work on today, for their top accounts, their priorities, or a plan for the day or week. Builds a short ranked plan from their own book in Enzo.
---

# Morning plan

## Steps

1. Call `list_accounts` with no `owner`. That is the signed-in person's book, already ranked by priority. If `scope.book_empty_fallback` is true they have no book yet and the list is the whole workspace: say so.
2. Take the top accounts in the order given (five unless they ask for another number). For each, give the account, one line on where it stands (`headline`), and its `next_move`: the text and the due date. Use each account's own next move, never another's.
3. Call `list_upcoming_meetings` with `days` 1 for today, or up to 7 for the week, and put the meetings beside the accounts they belong to.
4. If they want more on one account, use the account brief (`get_account`).

## Rules

- Keep Enzo's order unless they give a reason to change it. Its ranking already puts real deadlines and replies owed first.
- An account can have no next move. Say so instead of inventing one.
- `list_actions` gives every suggested action across the book. Reach for it only when asked for the full list: it is long, and the next move on each row is the one that matters today.
- For a leader asking about a rep's day, pass that rep's email as `owner`. For the whole team, pass `"team"`. `whoami` says who reports to them.
