# Ruckman Automation: proof of work

n8n and AI automations for owner-led home-service businesses (HVAC, plumbing, electrical) and the
bookkeepers who serve them. Each workflow connects software the shop already pays for, catches the
work that falls through the cracks, and is built like a production system: tested, documented,
monitored and handed off cleanly. The shop keeps every account.

This repo shows what the workflows do and how they were tested. It is a **stripped-down public
version**: each workflow file is a skeleton with the real nodes and wiring, but the logic, AI prompts,
field mappings and test data are withheld. The full workflows, tests and setup guides are shared with
clients.

| Sample | Trade | What it does |
|---|---|---|
| [QuickBooks overdue follow-up](qbo-overdue-followup/) | HVAC | Every Monday: finds overdue QuickBooks Online invoices, has Claude draft a reminder per customer as a Gmail draft for a person to review, and emails the owner an aging summary that matches QuickBooks to the cent. |
| [Missed-call recovery](missed-call-recovery/) | Plumbing | Texts missed callers back within seconds, texts the on-call plumber about emergencies, turns text replies into leads for the dispatcher, and logs every call in HubSpot. |
| [Job-to-invoice check](job-invoice-check/) | Electrical | Every weekday: compares the field-service app's completed jobs with QuickBooks invoices and emails the bookkeeper what was never billed, billed short, billed twice or billed to the wrong customer. Read-only. |
| [Estimate follow-up](estimate-followup/) | HVAC | Every morning: reads open QuickBooks Online estimates, has Claude draft a follow-up on day 3, 7 and 14 as a Gmail draft for a person to send, puts day-21 estimates on the owner's call-or-close list, and never drafts the same follow-up twice. |
| [Supplier bill entry](vendor-bill-extraction/) | HVAC | Supplier bills emailed to a Gmail label are read by Claude, checked to the cent and for duplicates, and sent to the bookkeeper for approval. Only approved bills go into QuickBooks Online, once, with the PDF attached. |
| [Payment and deposit matching](payment-deposit-matching/) | HVAC | Posts the field-service app's card payments to their QuickBooks Online invoices, then makes one bank deposit per processor payout with the fee as a negative line, equal to the net payout to the cent. Safe to re-run: nothing is posted twice. Anything that doesn't fit is held back and emailed. |
| [Looker dashboard from QuickBooks](looker-hvac-dashboard/) | HVAC | Every night: pulls 12 months of QuickBooks Online profit and loss, balance sheet and invoices into a Google Sheet behind a Looker Studio report. Checks its own totals against QuickBooks before and after writing, flags cost spikes and uncategorized entries, and emails the owner if anything doesn't match. |

## How every workflow is built

- **Tested.** The logic of each Code node lives in its own file with tests that run outside n8n.
  Each workflow also has a demo path that runs in n8n with no accounts.
- **Never silent.** A failure posts to Slack and emails someone, naming the failed step and the customer's invoices, with a link to the failed run. A daily heartbeat catches scheduled runs that never happened. A quiet day
  still sends its report, so a missing report means something is wrong. A broken connection shows up
  as a warning, not a false all-clear.
- **People decide, AI assists.** The code finds the problems and the numbers. Claude reads and
  writes notes or drafts, and anything a customer receives is either a fixed message or a draft a
  person sends.
- **Handed off cleanly.** Each delivery has a README written for the shop owner, setup steps, running
  costs and a short walkthrough video.

All company names, people, phone numbers and amounts in this repo are demo data. Phone numbers use
the fictional 555 range, and the QuickBooks screenshots come from Intuit's sandbox company.

## Files in each folder

| File | What it is |
|---|---|
| `README.md` | The problem, what it does, the result, failure handling, the architecture and the test results |
| `*.skeleton.json` | The n8n workflow with its logic stubbed. It imports into n8n to show the node flow, but it doesn't do the job |
| `screenshots/` | Screenshots from live runs, with demo data |

More samples are added after their live test runs.

## License

Copyright (c) 2026 TechNest Outdoors LLC d/b/a Ruckman Automation. All rights reserved. This repo is here to show the work; no
open-source license is offered, so the code and workflows may not be copied or reused. See [LICENSE](LICENSE).
