# Job-to-invoice check for an electrical contractor (n8n + QuickBooks Online + Claude)

Set up for a fictional electrical contractor, **Copperline Electric**. All jobs and amounts are demo data.

## The problem

A job gets done, but the invoice never goes out. Or it goes out without the permit fee, twice, or to
the wrong customer. Each mistake is small, and together they are real money that nobody notices until
the books are closed.

## What it does

Every weekday morning, it reads the newest completed-jobs export, reads the QuickBooks invoices for the
same weeks, matches them, and the bookkeeper gets one email that lists what doesn't line up, biggest amounts first.

## The result

Unbilled and misbilled jobs get caught while the job is still fresh. From the demo day:

| Problem | Example from the demo | To review |
|---|---|---|
| Not invoiced | EV charger install, finished two weeks ago | $1,450.00 |
| Different customer | Smoke detectors billed to Harbor Point HOA instead of Harbor View Apartments | $1,040.00 |
| Invoiced twice | Landscape lighting, two invoices | $425.00 |
| Invoice with no job | Outdoor outlets, but the job is still "Scheduled" | $290.00 |
| Invoiced for less | Panel upgrade invoiced without the permit | $285.00 |
| Invoiced for more | Invoice adds a trip charge | $60.00 |

Claude adds a short note to each problem, for example "The job includes a city permit, but the invoice
lists only the panel upgrade." The code finds every problem and every dollar amount; the AI only
writes the notes. The workflow only reads QuickBooks and never changes it.

## How it's built

```mermaid
flowchart LR
    A[Every weekday 6am] --> B[Google Drive:<br>newest completed-jobs export]
    B --> C{Export from today or<br>the last business day?}
    C -- no --> M[Email: the check didn't run, and why]
    C -- yes --> D[QuickBooks Online:<br>invoices for the same weeks]
    D --> E[Match jobs to invoices:<br>job number, or customer + amount]
    E --> F[Claude: a note per problem]
    F --> G[Email the bookkeeper]
    X[Any failure] -.-> Y[Error alert workflow<br>emails the bookkeeper]
```

The export comes from the shop's field-service app (Jobber, Housecall Pro, ServiceTitan or a spreadsheet),
saved as a CSV to a Drive folder. `example-export.csv` shows the format, with demo data.

## When something goes wrong

- **The email goes out every weekday, also when everything matches.** If it doesn't arrive, something is wrong.
- **No export, or an old one:** the email says the check didn't run. It never sends an all-clear based on stale jobs.
- **The export's columns changed:** the email names the missing columns.
- **QuickBooks returns no invoices at all:** the email warns about the connection instead of flagging every job as unbilled.
- **Claude is unavailable:** the report still lists every problem and says the notes are missing.
- **Any other failure:** the error alert workflow emails the bookkeeper a link to the failed run.

## Acceptance tests

| Test | Input | Expected | Actual | Pass |
|---|---|---|---|---|
| Demo day in n8n | 17 jobs, 15 invoices, no accounts | The six problems above, $3,550.00, biggest first | The same six, $3,550.00 | ✅ |
| Things that look wrong but aren't | A job finished yesterday, two no-charge jobs, an invoice without a job number | None flagged | None flagged | ✅ |
| Old export on a Monday | Export from Thursday | "Didn't run" email | "Didn't run" email | ✅ |
| Weekend and time zone | Friday-evening export, read Monday in Denver | Accepted | Accepted | ✅ |
| Wrong columns | Export with renamed columns | Email names what's missing | Names the missing columns | ✅ |
| Empty QuickBooks result | Jobs, but no invoices | Connection warning, not 16 unbilled jobs | Connection warning | ✅ |
| Claude fails | AI step errors | Full report, notes marked missing | Full report, notes marked missing | ✅ |
| Live QuickBooks sandbox run | Demo jobs and invoices in a QuickBooks sandbox, export in Google Drive | The same six problems, $3,550.00 | The same six, $3,550.00, each with a note from Claude (screenshot 1) | ✅ |
| No export (live) | Export removed from the Drive folder | "Didn't run" email, no all-clear | "Didn't run" email (screenshot 5) | ✅ |
| Error alert (live) | Wrong Drive folder in a published copy | Alert email with a link to the failed run | Alert email (screenshot 4) | ✅ |

## Screenshots

From the live run against a QuickBooks Online sandbox (December 9, 2026). All jobs, customers and amounts are demo data.

The bookkeeper's report: six problems, $3,550.00 to review, biggest amounts first, each with a note from Claude:

![Job check report email](screenshots/1-report-email.png)

The sandbox invoices the check read, including the duplicate (1108 and 1110) and the wrong customer (1111):

![QuickBooks sandbox invoice list](screenshots/2-quickbooks-invoices.png)

The workflow after the live run, with item counts on each step:

![n8n canvas after the live run](screenshots/3-canvas.png)

Any other failure runs the error alert, which names the failed step and links to the run:

![Error alert email](screenshots/4-error-alert-email.png)

With no export in the Drive folder, the email says the check didn't run, instead of an all-clear (December 6 run):

![Didn't-run email](screenshots/5-didnt-run-email.png)

## Running costs (estimates)

| Service | Cost |
|---|---|
| n8n | Free self-hosted, or n8n Cloud from about $20-25 a month |
| QuickBooks Online | The shop's existing plan |
| Google Drive, Gmail | Free |
| Claude (Haiku) | A fraction of a cent per day, and nothing on days without problems |

## In this folder

- `job-invoice-check.skeleton.json`: the workflow's node flow, with the matching logic, settings and AI prompt replaced by stubs marked `STUB`.
- `job-check-error-alert.skeleton.json`: the error alert workflow.
- `example-export.csv`: a demo completed-jobs export.

The full workflow, its tests, the sandbox test setup and the walkthrough are shared with clients.
