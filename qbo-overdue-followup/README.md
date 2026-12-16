# QuickBooks overdue invoice follow-up (n8n + QuickBooks Online + Claude + Gmail)

Set up for a fictional HVAC company, **Ridgeline Heating & Air**. Tested against a QuickBooks Online sandbox.

## The problem

Chasing unpaid invoices is the job that slips when the trucks are busy. Invoices drift to 30, 60, 90
days late because nobody had an hour to write the reminders.

## What it does

Every Monday at 7am:

1. Reads the open invoices in QuickBooks Online and keeps the ones past due.
2. Groups them by customer, oldest first.
3. Has Claude draft a reminder for each customer: friendly when the invoice is recent, firm but polite
   when it's long overdue.
4. Saves each reminder as a **Gmail draft**. A person reviews and sends it. Nothing goes to a customer on its own.
5. Emails the owner one summary: total overdue, totals by age (1-30, 31-60, 61-90, 90+ days) and who owes what.

## The result

Monday morning starts with the reminders already written and one email that says where the money is.
The total **matches QuickBooks' own overdue report to the cent**, partly paid invoices included.

## When something goes wrong

- **Nothing is overdue:** the owner still gets the weekly email, saying so. A quiet week never looks like a broken one.
- **QuickBooks returns no open invoices at all:** the summary becomes a warning to check the connection, instead of a cheerful "nothing overdue".
- **Claude's reply can't be read:** a plain template is used, so every customer still gets a draft.
- **Any step fails:** it retries first. If it still fails, the error alert workflow posts to Slack and emails the owner: the failed step, the customer's invoices and a link to the failed run. A daily heartbeat also alerts if the Monday run never happened.

## How it's built

```mermaid
flowchart LR
    A[Every Monday 7am] --> B[QuickBooks Online:<br>open invoices]
    B --> C[Keep past-due invoices,<br>tag days late and age]
    C --> D[Group by customer]
    D --> E[Claude drafts<br>one reminder each]
    E --> F[Gmail draft<br>for a person to send]
    D --> G[Owner summary email]
    X[Any failure] -.-> Y[Error alert workflow<br>Slack and email]
```

## Acceptance tests

| Test | Input | Expected | Actual | Pass |
|---|---|---|---|---|
| Live sandbox run (December 9, 2026) | Intuit's QuickBooks sandbox company | Summary total equals QuickBooks' overdue total | $4,127.67 in both, 14 customers | ✅ |
| Partly paid invoices | Sandbox invoices with partial payments | Only the balance still due counts | Matches QuickBooks to the cent | ✅ |
| Reminder drafts | 14 overdue customers | 14 Gmail drafts, none sent | 14 drafts, none sent | ✅ |
| Demo path in n8n | 7 demo invoices, no accounts | 5 overdue, 4 customers, $10,410.50 | 5 overdue, 4 customers, $10,410.50 | ✅ |
| Nothing overdue | All invoices current | Weekly email says nothing is overdue | Email says nothing is overdue | ✅ |
| Broken connection | QuickBooks returns no invoices | Connection warning, not "nothing overdue" | Connection warning | ✅ |
| Unreadable AI reply | Claude returns broken output | Plain template draft | Plain template draft | ✅ |

The live tests ran in n8n against the sandbox. The last three run in the logic's test suite.

## Screenshots

From the live sandbox run on December 9, 2026.

The owner summary: $4,127.67 overdue across 14 customers, oldest first:

![Owner summary email](screenshots/1-summary-email.png)

A reminder waiting in Gmail Drafts for a property manager, listing both invoices for one property:

![Gmail reminder draft](screenshots/2-gmail-draft.png)

QuickBooks' own Overdue total for the same day: $4,127.67, the same to the cent. The workflow counts
the balance still due, so partly paid invoices count only what is owed.

![QuickBooks overdue invoices](screenshots/3-quickbooks-overdue.png)

The workflow after the run, with item counts on each step:

![n8n canvas after a live run](screenshots/4-canvas.png)

A forced failure raises both alerts, Slack and email. Each names the failed step and the customer's invoices, and links to the run:

![Failure alerts in Slack and email](screenshots/5-failure-alert.png)

## Running costs (estimates)

| Service | Cost |
|---|---|
| n8n | Free self-hosted, or n8n Cloud from about $20-25 a month |
| QuickBooks Online | The shop's existing plan |
| Claude (Haiku) | A fraction of a cent per reminder |
| Gmail | Free |

## In this folder

- `qbo-overdue-invoice-followup.skeleton.json`: the workflow's node flow. The logic, the AI prompt and the reminder rules are replaced by stubs marked `STUB`.

The full workflow, its tests, the setup guide and the walkthrough are shared with clients.
