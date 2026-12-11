# Supplier bills into QuickBooks, checked and approved (n8n + Claude + QuickBooks Online)

Set up for a fictional HVAC company, **Ridgeline Heating & Air**. All suppliers, bills and amounts are demo data.

## The problem

Supplier invoices pile up in a shared inbox, and a bookkeeper types each one into QuickBooks by
hand. It's slow, and duplicates and typos slip through.

## What it does

A supplier bill lands in a Gmail label. Claude reads the PDF or scan into fixed fields. The workflow
checks the math to the cent, looks for the same vendor and invoice number in QuickBooks, matches the
vendor to an existing one (it never creates vendors) and picks the expense account from the
bookkeeper's vendor list. The bookkeeper gets one review email per bill with every flag at the top
and answers Approve or Reject with a reason. Only an approved bill without problems is created in
QuickBooks, with the original PDF attached. Every Monday, one summary: entered, rejected and open.

## The result

Typing becomes reviewing: one click per clean bill, and the problem bills stand out. A person approves
every bill, and a bill with a problem can't be created at all.

## How it's built

```mermaid
flowchart LR
    A[Gmail label:<br>Bills to enter] --> B[One run per attachment]
    B --> C[Claude reads the bill<br>into fixed fields]
    C -- unreadable twice --> R
    C --> D[Checks: math, duplicate,<br>vendor, expense account]
    D --> R[Review email to the bookkeeper:<br>Approve or Reject + reason]
    R -- Approve, no flags --> E[Duplicate check again]
    E --> F[Create the bill in QuickBooks]
    F --> G[Attach the original PDF]
    R -- Reject, flags or no answer --> H[Label: Needs manual entry]
    F & G & H --> L[Bill log in Google Sheets]
    L --> W[Monday summary]
    X[Any failure] -.-> Y[Error alert to the owner]
```

## When something goes wrong

- **Claude can't read a bill:** one more try, then the bill reaches the bookkeeper flagged for manual entry. A bill is never dropped.
- **No answer in 7 days:** manual entry, never QuickBooks.
- **QuickBooks refuses a bill:** the owner is alerted. The create step is never retried, so it can't make a duplicate.
- **The PDF won't attach:** the bill stays, the log says so, and the owner is alerted.
- **Approved twice, or entered by hand while waiting:** the check right after approval catches both. Nothing is created twice.
- **Any other failure:** the error alert workflow emails the owner a link to the failed run.

## Acceptance tests

| # | Input | Expected | Actual | Pass |
|---|---|---|---|---|
| 01 | Clean one-page bill | Approved and entered | Entered | ✅ |
| 02 | Two-page bill, 24 lines | Entered; a failed file upload keeps the bill and alerts the owner | As expected | ✅ |
| 03 | Tilted, speckled scan | Read on the second try, entered | As expected | ✅ |
| 04 | Credit memo | Flagged; approval does not create it | As expected | ✅ |
| 05 | Re-sent copy of bill 01 | Flagged as already in QuickBooks | As expected | ✅ |
| 06 | Subtotal $9.00 over the lines | Flagged with both amounts | As expected | ✅ |
| 07 | Supplier not in QuickBooks | Flagged, no vendor created | As expected | ✅ |
| 08 | No invoice number | Flagged; the order number is not used | As expected | ✅ |
| 09 | Entered by hand while waiting | Not created | As expected | ✅ |
| 10 | Approve clicked twice | Entered once | As expected | ✅ |

Three of the sample bills are in `sample-bills/`: a clean bill, the scan and the math mismatch.

## Screenshots

From the live run against a QuickBooks Online sandbox. All suppliers and amounts are demo data.

After approval, from the live run of bill SH-20433: QuickBooks is checked again, the bill is created once and its PDF attached:

![n8n workflow from approval to QuickBooks, live run](screenshots/1-canvas.png)

A review email for a bill whose lines don't add up. It can't be approved into QuickBooks:

![Review email with a math flag](screenshots/2-review-email-flag.png)

The approved bill in the QuickBooks sandbox, with its PDF attached:

![QuickBooks bill with attachment](screenshots/3-quickbooks-bill.png)

QuickBooks refused one bill, so the owner got an email with QuickBooks' reason. The create is never retried, so a failure can't make a duplicate:

![Failure alert email](screenshots/4-failure-alert.png)

## In this folder

- `vendor-bill-extraction.skeleton.json`: the node flow, with the extraction prompt, the JSON schema, the check thresholds and the account map replaced by stubs marked `STUB`.
- `bill-weekly-summary.skeleton.json` and `bill-error-alert.skeleton.json`: the Monday summary and the error alert.
- `sample-bills/`: three fictional supplier bills.

The full workflow, its tests, the sandbox test setup and the walkthrough are shared with clients.
