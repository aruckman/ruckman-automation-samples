# Card payments into QuickBooks without double-counted revenue (n8n + QuickBooks Online)

Set up for a fictional HVAC company, **Ridgeline Heating & Air**. All customers, invoices, payments and amounts are demo data.

## The problem

A shop takes card payments in its field-service software. The card processor pays the bank once a day, in one lump, after its fee. The bank feed brings that lump into QuickBooks, and the synced payments bring the same money in a second time. Revenue is counted twice, the fee goes missing, and month-end turns into finding out why the books and the bank disagree.

## What it does

Every morning, it posts each field-service payment to its invoice in QuickBooks as a Receive Payment, held in Undeposited Funds, after checking three places that it isn't already there. Then it builds one bank deposit per processor payout, grouping that payout's payments, with the card fee as a negative line. The deposit equals the net payout to the cent, so the bank feed matches it and nothing is counted twice. A Mapping sheet records every write, and the whole run is safe to repeat. Anything that doesn't fit (an unknown invoice, an overpayment, a refund, a payout that doesn't add up) is held back and emailed to the owner, never guessed. No AI is used.

## The result

The bookkeeper stops matching deposits by hand. In a live QuickBooks sandbox run, 15 payments were posted and 3 payout deposits created, each equal to its payout to the cent. Two re-runs of the whole backfill created nothing new.

## How it's built

```mermaid
flowchart LR
    A[Field-service payments<br>+ processor payout report] --> B[Read amounts<br>as whole cents]
    B --> C{Already posted?<br>Mapping tab, QuickBooks,<br>request id}
    C -- yes --> S[Skip]
    C -- no --> D[Find the invoice<br>and check the amount]
    D -- no match --> H[Held back: owner's report]
    D --> E[Receive Payment<br>in Undeposited Funds]
    E --> M[Mapping tab]
    M --> G[Group by payout]
    G --> K{Paid, complete and<br>payments less fees<br>equals the payout?}
    K -- no --> H
    K -- yes --> F[One deposit per payout:<br>payments + negative fee line]
    F --> M
    X[Any failure] -.-> Y[Error alert to the owner]
```

## When something goes wrong

- **A payment can't be matched** (no such invoice, already paid, more or less than owed): held back and listed. Nothing is guessed.
- **A payout doesn't add up:** no deposit is made for it, and the report says by how much it is off.
- **A payout isn't paid yet:** its payments wait in Undeposited Funds.
- **QuickBooks refuses or doesn't answer:** held back with QuickBooks' own reason. An unanswered check is never read as "not found".
- **A refund, chargeback or partial payment:** not posted automatically; held back so a person enters it.
- **The Mapping tab is lost:** QuickBooks is asked by reference number, nothing is written twice, and the records are listed so the tab can be rebuilt.
- **Any other failure:** the error alert workflow emails the owner a link to the failed run.

## Acceptance tests

| Input | Expected | Actual | Pass |
|---|---|---|---|
| Payout of 4 card payments, fees withheld (three payouts) | Deposit = net payout | Equal to the cent | ✅ |
| Payment for an invoice that is not in QuickBooks | Flagged, not posted | As expected | ✅ |
| Payment larger than the invoice balance | Flagged, not posted | As expected | ✅ |
| A refund in the export | Flagged, not posted | As expected | ✅ |
| Same CRM payment id twice in one export | Posted once | As expected | ✅ |
| Payout whose payments are not all posted | No deposit, flagged | As expected | ✅ |
| Processor net is $1.00 off the payments less fees | No deposit, flagged | As expected | ✅ |
| Payout not paid yet | Payments wait in Undeposited Funds | As expected | ✅ |
| Full backfill re-run (twice) | 0 new payments, 0 new deposits | As expected | ✅ |
| Mapping sheet deleted, then re-run | 0 duplicates | As expected | ✅ |
| QuickBooks refuses a payment | Flagged with its reason; next run completes it once | As expected | ✅ |
| QuickBooks does not answer the duplicate check | Nothing posted, flagged | As expected | ✅ |
| Backfill one day, then the whole range | Each payment posted once | As expected | ✅ |

The demo data is in `example-data/`: the payment export and the payout report.

## Screenshots

From the live run against a QuickBooks Online sandbox. All customers and amounts are demo data.

One payout's deposit in QuickBooks: four payments and one negative fee line, equal to the net payout:

![QuickBooks deposit equal to the payout](screenshots/1-deposit-matches-payout.png)

The owner's report after a re-run of the whole backfill: nothing new, and five items held back for a person:

![Report email after a re-run](screenshots/2-rerun-report-email.png)

The Mapping tab, one row per payment and per deposit:

![Mapping tab](screenshots/3-mapping-sheet.png)

A failed run, with the alert email the owner gets:

![Failure alert email](screenshots/4-failure-alert.png)

## In this folder

- `payment-deposit-matching.skeleton.json`: the node flow, with the field maps, queries, request bodies and check logic replaced by stubs marked `STUB`.
- `payment-error-alert.skeleton.json`: the error alert.
- `example-data/`: the fictional payment export and payout report.

The full workflow, its tests and the walkthrough are shared with clients.
