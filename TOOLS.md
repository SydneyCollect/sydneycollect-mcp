# Tools

| Tool | What it does | Changes anything? |
|---|---|---|
| `list_overdue_invoices` | Unpaid invoices from your connected software, most overdue first, with whether a letter has been sent | No |
| `list_debts` | Your debts: amount, what's still owed, where each stands | No |
| `get_debt` | One debt: what has happened and what's next | No |
| `get_plan` | Your plan and letters left this month | No |
| `prepare_letters` | Checks letters against our rules and prepares them, sending nothing | Prepares only |
| `send_letters` | Sends prepared letters, after you confirm | Yes: emails each debtor. Can't be undone |
| `pause_reminders` | Pauses reminders on a debt for up to 30 days | Yes |
| `resume_reminders` | Starts reminders again | Yes |
| `agree_payment_plan` | Records a payment plan you agreed with the debtor | Yes |
| `calculate_court_interest` | Court interest on a debt in NSW, VIC, QLD or the ACT | No |
| `check_time_limit` | When the time limit to recover a debt ends | No |
| `look_up_abn` | A business on the Australian Business Register | No |
| `progress_claim_dates` | A construction progress claim's amounts (GST added unless you're not registered), retention and due date | No |
| `payment_plan_schedule` | Equal instalments from a start date | No |
| `strata_levies` | Each lot's NSW strata levies from the budgets | No |
| `strata_notice_dates` | Key dates for unpaid NSW strata levies (s 86) | No |

Every tool carries `title` (also as `annotations.title`), `readOnlyHint`, `destructiveHint` and `openWorldHint`. Descriptions state what a tool does and nothing else; the one behaviour rule (show the summary and declaration, send only after a yes) is in the server's instructions and is enforced by the server.
