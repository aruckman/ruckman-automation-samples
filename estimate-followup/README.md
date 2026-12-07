# Estimate follow-up for an HVAC company (n8n + QuickBooks Online + Claude)

Set up for a fictional HVAC company, **Ridgeline Heating & Air**. All names, jobs and amounts are demo data.

## The problem

Estimates go out, the trucks get busy, and nobody follows up. Most unsold estimates didn't lose to a
competitor. They just needed one nudge.

## What it does

Every morning it reads the shop's recent QuickBooks Online estimates and decides what each open one needs:

- **Day 3, 7 and 14:** a follow-up email about the job on the estimate, warmer at day 3 and more
  direct at day 14. Claude writes it, and it lands in **Gmail Drafts**. Nothing reaches a customer
  until a person sends it.
- **Day 21 and later:** the owner's **likely lost** list: call or close.
- **Skipped, with the reason:** accepted or invoiced, no email on file, on the do-not-contact list,
  or that follow-up was already drafted.

A Google Sheet holds the do-not-contact list and a log of every draft, so a second run never makes a
second draft. The owner gets one email a day.

## The result

From the demo day, 15 estimates:

| | |
|---|---|
| Open estimates | $60,590.00 across 13 |
| Follow-up drafts | 6 (2 at day 3, 2 at day 7, 2 at day 14) |
| Likely lost, call or close | 2 ($16,380.00) |
| Skipped, with reason | 6 |
| Not due yet | 1 |

**The AI never sets terms.** Claude never sees a price or a date. Each reply is checked, and one that
mentions a price, a discount, a deadline, a date or a number that isn't on the estimate is replaced by
the shop's plain template. The daily email counts these and shows why.

![The owner's daily email](screenshots/2-owner-summary.png)

![A day-14 follow-up in Gmail Drafts: it names the job and leaves prices and deadlines out](screenshots/3-gmail-draft.png)

## How it's built

```mermaid
flowchart LR
    A[Every day 8am] --> B[QuickBooks Online:<br>recent estimates]
    B --> C[Google Sheet:<br>do-not-contact list + follow-up log]
    C --> D{Each estimate}
    D -- day 3 / 7 / 14 --> E[Claude writes the follow-up]
    E --> F{Check: no prices,<br>deadlines or dates}
    F -- fails --> G[Shop's template]
    F -- passes --> H[Gmail Drafts]
    G --> H
    H --> I[Log the draft in the sheet]
    D -- day 21+ --> J[Likely-lost list]
    D -- skip --> K[Skipped, with reason]
    I & J & K --> L[Owner's daily email]
    X[Any failure] -.-> Y[Error alert workflow<br>emails the owner]
```

![The workflow in n8n after a demo run](screenshots/1-canvas.png)

## When something goes wrong

- **The summary arrives every day, even when nothing is due.** If it doesn't arrive, something is wrong.
- **QuickBooks returns no estimates:** the email warns about the connection instead of reporting a quiet day.
- **Claude is down or writes something off-limits:** the template is used, so every follow-up still gets a draft.
- **Gmail can't save a draft:** it's listed at the top of the email and tried again on the next run.
- **The sheet can't be updated:** the email lists the rows to add, so the next run can't make a duplicate.
- **Anything else fails:** steps retry first, then the error alert workflow emails the owner a link to the failed run.

![The failure alert from a scheduled run](screenshots/4-failure-alert.png)

## From the live sandbox run

![The open estimates in the QuickBooks sandbox: 8 pending, 1 accepted, plus Intuit's own sample estimates](screenshots/8-quickbooks-estimates.png)

![A day-3 follow-up: warmer than day 14, greets by first name, no prices](screenshots/7-day3-draft.png)

![The follow-up log in Google Sheets: one row per draft, so a rerun never drafts it again](screenshots/5-followup-log.png)

![A rerun's summary: one new draft, and every skip with its reason and next date](screenshots/6-rerun-summary.png)

![The live runs in n8n, all green](screenshots/9-live-runs.png)

## Acceptance tests

| Test | Input | Expected | Actual | Pass |
|---|---|---|---|---|
| Demo in n8n, run from the canvas | 15 demo estimates, no accounts | 6 drafts, 2 likely lost, 6 skipped, 1 not due, $60,590.00 open | Same | ✅ |
| Every stage | Estimates at day 1, 3-4, 7-9, 14-17, 23-30 | Wait, day 3, day 7, day 14, likely lost | Same | ✅ |
| Every skip rule | Accepted, invoiced, no email, do-not-contact, already drafted | Skipped, each with its reason | Same | ✅ |
| Rerun the same day | The log after the first run | 0 new drafts | 0 | ✅ |
| Missed runs | Day-17 estimate, nothing logged | One day-14 draft, not three | One | ✅ |
| Claude invents a discount | "10% off if you book by Friday" | Template draft, reason counted | Template, reason counted | ✅ |
| Normal words | "quote", "price", "feel free" | Claude's draft kept | Kept | ✅ |
| Claude unreachable | The API can't be reached | Every draft from the template | Every draft from the template | ✅ |
| Gmail fails one draft | One draft errors | Listed at the top, not logged | Listed, not logged | ✅ |
| Sheet refuses the log | The log write errors | "Action needed" email with rows to add | Same | ✅ |
| QuickBooks returns nothing | 0 estimates | Connection warning | Warning | ✅ |
| Live QuickBooks sandbox run (n8n 2.35.7) | 9 sandbox estimates, real Gmail, Sheets and Claude | Drafts for the 5 that are due, log rows, summary | 5 drafts, all written by Claude (0 template swaps), $51,940.00 open, 1 likely lost | ✅ |
| Live rerun | The same day, log in place | 0 new drafts | 0, each skip with the date it was drafted | ✅ |
| Live failure alert | Scheduled run, sheet that doesn't exist | Alert email naming the failed step, with a link | "Estimate follow-up failed at Read do-not-contact list" | ✅ |

## Running costs (estimates)

| Service | Cost |
|---|---|
| n8n | Free self-hosted, or n8n Cloud from about $20-25 a month |
| QuickBooks Online | The shop's existing plan |
| Google Sheets, Gmail | Free |
| Claude (Haiku) | A fraction of a cent per draft |

## In this folder

- `estimate-followup.skeleton.json`: the workflow's node flow, with the follow-up rules, skip rules, AI prompt and checks replaced by stubs marked `STUB`.
- `estimate-error-alert.skeleton.json`: the error alert workflow.
- `screenshots/`: the workflow after a demo run and the owner's daily email, with demo data.

The full workflow, its tests and setup are shared with clients.
