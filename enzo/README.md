# Enzo for Claude

Enzo shows where each of your account relationships stands, who decides, and what would move it forward.
This plugin connects Claude to your Enzo workspace and adds six skills for the questions people ask most.

## What you need

An Enzo account in a workspace your company has set up.
To get one, see [getenzo.io](https://getenzo.io).

## Install

In Claude Code:

```
/plugin install enzo --marketplace Enzo-Technology/enzo-plugin
```

Then connect the `enzo` connector, sign in with your work Google or Microsoft account, and approve access.

## Skills

| Skill | Ask something like |
| --- | --- |
| `account-brief` | "Where does Acme stand?" |
| `morning-plan` | "What should I work on today?" |
| `meeting-brief` | "Brief me before my 2pm" |
| `pipeline-review` | "Which deals could slip this quarter?" |
| `renewals-and-expansion` | "Who renews in the next 90 days?" |
| `fix-a-suggestion` | "We already did that", "Her title is wrong" |

## What it connects to

The plugin talks to one server, `https://app.getenzo.io/mcp`, which Enzo runs.
It contains no scripts or hooks, and nothing runs on your computer.

- **Reads:** the accounts, contacts, deals, meetings, messages and suggested actions that you can already see in Enzo.
- **Writes:** corrections and notes in Enzo, such as marking an action done or fixing a contact's title. The skills tell Claude to change something only when you ask.

You can disconnect at any time in Claude's connector settings.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "No MCP server was found at the provided URL" | You added Enzo by hand and the address is incomplete. Remove it and add `https://app.getenzo.io/mcp`, with `/mcp` at the end. |
| You can't sign in | Use the work Google or Microsoft account that your Enzo login uses. If it still fails, ask your Enzo admin whether you have been added. |
| "Approval already used" | If you already approved it, check whether Enzo is connected. If not, start the connection again from Claude and approve it once. |
| Claude can't edit company knowledge or merge accounts | Only Enzo workspace admins can do this. Ask one of yours. |
| Claude can't find an account | You see only what your Enzo login can see. Check that the account opens for you in Enzo. |
| Claude says it has made too many requests | Wait a few seconds and ask again. |
| Claude doesn't know about a new Enzo feature | Disconnect Enzo in Claude's connector settings and connect it again. |

Still stuck? Email support@getenzo.io with your company name and what you saw.
Please don't send passwords or customer emails.

## Help

- Support: [getenzo.io/support](https://getenzo.io/support) or support@getenzo.io
- Privacy: [getenzo.io/privacy](https://getenzo.io/privacy)
- Terms: [getenzo.io/terms](https://getenzo.io/terms)
