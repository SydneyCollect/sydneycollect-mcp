# SydneyCollect for Claude, ChatGPT and other AI apps

Australia's first LLM powered debt collection platform.

SydneyCollect sends letters of demand for Australian businesses that are owed money, follows up with the debtor by email and text (Collect+), and refers unpaid debts to partner law firms. We act where the debtor is in NSW, Victoria, Queensland or the ACT.

This connector lets you work with your SydneyCollect account from an AI app:

- See overdue invoices from the accounting software you've connected (Xero, QuickBooks, Square, Odoo and others)
- See your debts and how each one is going
- Prepare letters of demand, and send them once you confirm (sending is included in Collect+ Enterprise)
- Pause and resume reminders, and record an agreed payment plan
- Use our calculators: court interest, time limits, ABN lookup, progress claims, payment plans and NSW strata levies

It never records payments, closes debts, charges your card or changes your plan. You do those on your [dashboard](https://sydneycollect.com/dashboard).

## Connect

**Address:** `https://sydneycollect.com/mcp`

| App | How |
|---|---|
| Claude | Settings, Connectors: find SydneyCollect, or add a custom connector with the address above. [Guide](https://sydneycollect.com/help/ai/claude) |
| ChatGPT | Apps: search for SydneyCollect. [Guide](https://sydneycollect.com/help/ai/chatgpt) |
| Claude Code | `claude mcp add --transport http sydneycollect https://sydneycollect.com/mcp` |
| Cursor and others | Add a remote (HTTP) connector with the address above |

The app opens our page. Log in to SydneyCollect (no account yet? logging in with your email makes one) and press **Allow**. Disconnect at any time from your Account page.

## How sign-in works

OAuth 2.1 with PKCE (S256), dynamic client registration and client ID metadata documents, through Cloudflare's [workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider). Discovery:

- `https://sydneycollect.com/.well-known/oauth-protected-resource/mcp`
- `https://sydneycollect.com/.well-known/oauth-authorization-server`

Each connection belongs to one person in one SydneyCollect account. Access is checked against your live membership on every call: someone removed from the account stops working at once.

## Tools

See [TOOLS.md](TOOLS.md).

## Data

We read and write only your own SydneyCollect account. We don't receive your conversations, only the tool calls the app makes. See our [privacy policy](https://sydneycollect.com/privacy).

## Support and security

- Help: [sydneycollect.com/help](https://sydneycollect.com/help), or email info@sydneycollect.com
- Security reports: see [SECURITY.md](SECURITY.md)

SydneyCollect is made by Aus Paid Pty Ltd, ABN 29 697 527 843.
