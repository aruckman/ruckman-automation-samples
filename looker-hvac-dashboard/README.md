# A QuickBooks dashboard the owner can trust (n8n + Looker Studio)

Set up for a fictional HVAC company, **Ridgeline Heating & Air**. All customers, accounts and amounts are demo data from a QuickBooks sandbox.

## The problem

Most owners see their numbers once a month, when the bookkeeper sends a PDF. By then the month is over, a cost that jumped has already been paid, and nobody can say which kind of work (install, repair or maintenance) actually earns the money. A dashboard that nobody trusts is worse: one wrong number and the owner stops looking.

## What it does

Every night, it pulls the last 12 months of profit and loss, the balance sheet and the invoices from QuickBooks Online and writes them to a Google Sheet. A Looker Studio report reads the Sheet and shows:

- Income, gross profit and net income by month.
- Install, repair and maintenance side by side.
- Flags for the two things worth a second look: a cost that jumped, and money sitting in an "uncategorized" account.
- A "Last refreshed" date, so a stopped job is visible without opening n8n.

Before anything reaches the report, the workflow adds up its own tables and compares them with QuickBooks' own totals, month by month. After it writes, it reads the Sheet back and compares again. Plain rules decide what is flagged. No AI is used.

## The result

In a live QuickBooks sandbox run, the report's net income for the 12 months was $212,919.14, the same as QuickBooks' own Profit and Loss for the same dates, to the cent. Income and gross profit matched too. The run log shows the Sheet reconciled, and the flags page found 3 items: a vehicle and fuel cost of $7,400 against a $2,100 average, and two uncategorized entries.

## How it's built

```mermaid
flowchart LR
    A[QuickBooks Online<br>P&L, balance sheet, invoices] --> B[Flat tables<br>one row per month and account]
    B --> C[Flag cost spikes and<br>uncategorized entries]
    C --> D{Tables add up to<br>QuickBooks' totals?}
    D -- no --> H[Stop: owner emailed,<br>dashboard keeps last good data]
    D -- yes --> E[Replace the Sheet tabs]
    E --> F{Sheet read back<br>matches?}
    F -- no --> H
    F -- yes --> G[Run log row,<br>Looker Studio report]
    X[Any failure] -.-> Y[Error alert to the owner]
```

## When something goes wrong

- **The totals don't match QuickBooks:** the run stops before writing anything. The owner gets an email and the dashboard keeps the last good data.
- **QuickBooks returns an empty or cut-off answer:** same. An empty report is a failure, not a quiet month.
- **The Sheet write half-worked:** the read-back catches it, the run is logged as not reconciled, and the owner is emailed.
- **The dashboard goes stale:** the report shows its last refresh date from the run log.
- **No classes set up in QuickBooks:** the Service lines page says so instead of showing a convincing wrong chart.
- **Any step fails:** it retries first. If it still fails, the error alert workflow emails the owner a link to the failed run.

## Acceptance tests

| Input | Expected | Actual | Pass |
|---|---|---|---|
| Live sandbox run, 12 months | Report net income equals QuickBooks' P&L | $212,919.14 on both | ✅ |
| Income and gross profit, same run | Equal QuickBooks | Equal to the cent | ✅ |
| Install, repair, maintenance | Equal QuickBooks' class report | Equal | ✅ |
| Planted cost spike and two uncategorized entries | 3 flags | 3 flags | ✅ |
| Sub-account with the same short name as another | Names stay distinct (parent shown) | As expected | ✅ |
| Wrong Sheet id | Run fails, owner emailed with the failed step | Email names the step | ✅ |
| Totals that differ from QuickBooks | Nothing written | As expected | ✅ |

## Screenshots

![Dashboard overview](screenshots/1-overview.png)

![Report net income next to QuickBooks' own Profit and Loss](screenshots/2-matches-quickbooks.png)

![Profit by service line](screenshots/3-service-lines.png)

![Costs flagged for review](screenshots/4-flags.png)

![The n8n workflow](screenshots/5-workflow.png)

![Failure alert email](screenshots/6-failure-alert.png)
