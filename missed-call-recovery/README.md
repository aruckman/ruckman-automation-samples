# Missed-call recovery for a plumbing shop (n8n + Twilio + HubSpot + Claude)

Set up for a fictional plumbing company, **Bluepoint Plumbing & Drain**. Live-tested with real Twilio, HubSpot, Gmail and Claude accounts.

## The problem

When a plumbing shop doesn't answer, the caller calls the next plumber on the list. Missed calls
after hours and on busy mornings are lost jobs, and an emergency left on voicemail can sit until
someone checks.

## What it does

Within seconds of a missed call, day or night:

1. **Texts the caller back.** During business hours it asks what's going on and for the address.
   After hours it says when the shop opens and how to flag an emergency.
2. **Gets emergencies to the on-call plumber right away.** A voicemail or text about a burst pipe,
   flooding, no water, a sewage backup or a gas smell texts the on-call plumber. A gas smell gets
   safety instructions first.
3. **Turns replies into leads.** Claude pulls the name, address, job and preferred time out of the
   caller's text, and the dispatcher gets it as an email, ready to book.
4. **Logs everything in HubSpot.** New callers become leads, and every call, voicemail and reply is a
   note on the contact.
5. **Sends the owner an evening summary:** calls, missed, texted back, replies and emergencies.

It never texts someone who replied STOP, never texts the same person twice in a row, and customers
only receive fixed messages the shop can edit. Claude reads and summarizes; it doesn't write to customers.

## The result

Every missed caller hears back in seconds, emergencies reach a plumber instead of a voicemail box,
and the dispatcher gets leads that are ready to book, all logged in the CRM the shop already uses.

## When something goes wrong

- **A text won't send:** the dispatcher gets an email with the number and the message, so the person still gets a call.
- **Any other failure** (HubSpot down, Gmail sign-in expired): the error alert workflow emails and texts the owner a link to the failed run.
- **The phone hookup breaks quietly:** if no calls arrive on a business day, the evening summary's subject says so.
- **Claude is unavailable:** keyword rules still catch emergencies. Claude can add an emergency the rules missed, but can never cancel one they caught.

## How it's built

```mermaid
flowchart LR
    T1[Twilio: missed call] --> S[Check the call:<br>repeat? opted out? robocall?<br>business hours?]
    T2[Twilio: voicemail] --> V[Keyword rules + Claude<br>triage the voicemail]
    T3[Twilio: text reply] --> R[Keyword rules + Claude<br>read the reply]
    S --> O[Send by type]
    V --> O
    R --> O
    O --> SMS[Text the caller or<br>on-call plumber]
    O --> EM[Lead email<br>to the dispatcher]
    O --> HS[HubSpot: find or<br>create contact, add note]
    SMS -. text fails .-> FB[Email the dispatcher<br>to call instead]
    D[Every evening 7pm] --> SUM[Owner summary]
    X[Any failure] -.-> Y[Error alert:<br>email and text the owner]
```

## Acceptance tests

| Test | Input | Expected | Actual | Pass |
|---|---|---|---|---|
| Missed call (live) | Missed-call event from Twilio | Caller texted, HubSpot lead created, note logged | Text sent, lead created, note logged | ✅ |
| Text reply (live) | "Kitchen drain is backing up, 77 Alder Ct, Thursday morning works" | Lead email with job, address and time | Lead email with all three (screenshot 1) | ✅ |
| Burst-pipe voicemail (live) | Voicemail transcript | On-call plumber texted, caller texted, note added | All three (screenshots 3 and 4) | ✅ |
| Text can't be delivered (live) | A number Twilio refuses | Dispatcher gets a "please call" email | Email arrived (screenshot 5) | ✅ |
| Three events 20 seconds apart (live) | Call, reply and voicemail from one number | One HubSpot contact with three notes | One contact, three notes (screenshot 2) | ✅ |
| Error alert (live) | A forced failure | Owner gets an email and a text | Both arrived | ✅ |
| Demo day in n8n | 25 demo events, no accounts | Repeat caller, STOP, robocaller, gas smell and after-hours burst pipe handled | Same 25 actions as the test suite | ✅ |
| Webhook login | Request without the password | Rejected | Rejected | ✅ |

The three-events test first made a duplicate contact, because HubSpot's search takes up to a minute
to see a new contact. The fix remembers new contacts for an hour; the re-test passed.

Not yet tested: a real call ringing through a paid Twilio number, and Twilio's own voicemail transcription.

## Screenshots

From a live run on December 9, 2026. The caller is a fictional 555 number, so Twilio refused the texts to it, which shows the fallback.

The lead email the dispatcher got when the caller texted back. Claude pulled out the job, address and preferred time, and the on-call plumber was texted:

![Lead email to the dispatcher](screenshots/1-lead-email.png)

The caller's HubSpot contact: one lead with three notes, each recording what Twilio did with the text:

![HubSpot contact with three notes](screenshots/2-hubspot-contact.png)

The workflow in n8n, part 1: calls, voicemails and texts come in and Claude reads them:

![n8n canvas, incoming side](screenshots/3-canvas-incoming.png)

Part 2: texts go out, failures become emails, and HubSpot is updated:

![n8n canvas, outgoing side](screenshots/4-canvas-outgoing.png)

A text Twilio couldn't deliver became an email asking the dispatcher to call:

![Failed text fallback email](screenshots/5-text-failed-email.png)

## Running costs (estimates)

| Service | Cost |
|---|---|
| n8n | Free self-hosted, or n8n Cloud from about $20-25 a month |
| Twilio | A local number is about $1-2 a month; texts and call minutes about a cent each plus carrier fees; US business texting needs a one-time registration |
| HubSpot | The free CRM is enough |
| Claude (Haiku) | A fraction of a cent per voicemail or reply |
| Gmail | Free |

## In this folder

- `missed-call-recovery.skeleton.json`: the workflow's node flow. The logic, AI prompts, customer messages, emergency rules and HubSpot field mappings are replaced by stubs marked `STUB`.
- `missed-call-error-alert.skeleton.json`: the error alert workflow.

The full workflow, its tests, the setup guide and the walkthrough are shared with clients.
