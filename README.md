# WhatsApp AI Booking Automation

An AI assistant that handles furnished monthly stay enquiries on WhatsApp, from the first message to property viewing, booking request and follow-up.

Built with **Make**, **OpenAI GPT-5**, **GoHighLevel**, **Airtable**, **WhatsApp Business Cloud API** and **Gmail**.

![WhatsApp AI agent scenario](images/01-whatsapp-ai-agent.png)

## The problem

Guests ask about monthly stays on WhatsApp at any hour. Each enquiry needs quick replies, matching properties, a viewing or a booking request, coordination with the property and steady follow-up. This system automates that journey and passes the chat to a human when needed.

## What it does

- Replies to guests in their own language and collects budget, dates and preferred areas
- Searches the property catalogue and shortlists up to 3 options
- Books property viewings through a calendar link, with reschedule and cancel support
- Collects booking details and emails a booking request to the property
- Reads the property's email reply with AI and updates the guest
- Keeps the CRM pipeline, tags, notes and tasks up to date
- Follows up with guests who go quiet or plan to move later
- Hands over to the team for payments, complaints, negotiation and other sensitive cases

## How it works

```mermaid
flowchart TD
    G[Guest on WhatsApp] --> A[AI agent]
    A <--> C[(Property catalogue<br/>Airtable)]
    A --> R[Rules in Make]
    R --> CRM[(CRM<br/>GoHighLevel)]
    CRM --> V[Visit path]
    CRM --> B[Booking path]
    CRM --> F[Follow-ups]
    V --> V1[Calendar booking, confirmation,<br/>reminders, post-visit messages]
    B --> B1[Email to property, reply handling,<br/>payment status, confirmation]
    F --> F1[Quiet guests and future stays]
```

## Design principles

| Principle | How it is applied |
|---|---|
| The AI talks, the rules decide | The agent only searches the catalogue and returns strict JSON. Make performs every CRM write and stage change. |
| One source of truth | Every automation reads stage, fields and tags from the CRM. |
| No duplicate messages | Each reminder adds a "sent" tag, reset when a new visit, request or date appears. |
| WhatsApp 24-hour rule | Free-form messages inside the window, approved templates outside it. |
| Human takeover | A single tag silences the agent and follow-ups for that contact. |
| One reply per burst | Quick messages are buffered for 15 seconds and answered together. |

## Tech stack

| Tool | Role |
|---|---|
| Make | Automation scenarios and AI agent module |
| OpenAI GPT-5 | Language model |
| GoHighLevel | CRM, pipeline, calendar and workflows |
| Airtable | Property catalogue |
| WhatsApp Business Cloud API | Guest and team messages |
| Gmail | Booking requests and property replies |
| QuickEmailVerification | Guest email verification |
| Make data stores | Message buffer and short-term memory |

## Pipeline

`New Lead → Qualifying → Qualified → Introduction Sent → Offer Received → Visit Requested → Visit Confirmed → Booking Pending → Booking Requested → Awaiting Payment → Paid & Confirmed → Won`

Side stages: `Future Stay`, `Inactive`, `Lost`

## The automations

### 1. WhatsApp AI agent

**Trigger:** incoming WhatsApp message.

Buffers quick messages, finds or creates the contact and opportunity, runs the AI agent with the saved guest context, parses its JSON reply and then decides the stage, saves fields, adds tags and sends the answer. Scenario shown at the top of this page.

### 2. Visit events

**Trigger:** visit booked, rescheduled or cancelled in the calendar.

Updates the stage and visit date, resets reminder tags, sends the matching WhatsApp template and alerts the team.

![Visit events](images/02-visit-events.png)

### 3. Booking request email

**Trigger:** opportunity reaches the booking requested stage.

Creates a reference code, verifies the guest email and checks the booking details. Valid requests are emailed to the property with a confirmation to the guest. Incomplete ones return to qualifying with a note.

![Booking request email](images/03-booking-request-email.png)

### 4. Future stay follow-up

**Trigger:** daily at 10:00.

Sends consented guests a reminder 90, 60, 30, 14, 7 and 3 days before check-in.

![Future stay follow-up](images/04-future-stay-follow-up.png)

### 5. Property follow-up

**Trigger:** every 30 minutes.

Reminds the property when there is no reply, creates team tasks for urgent check-ins and reminds guests about pending payments.

![Property follow-up](images/05-hotel-follow-up.png)

### 6. Property reply handler

**Trigger:** checks Gmail every 15 minutes.

AI classifies the reply as payment link sent, payment confirmed, needs a human or other. The CRM is updated and the guest is informed.

![Property reply handler](images/06-hotel-reply-handler.png)

### 7. Qualification follow-up

**Trigger:** every 30 minutes, 09:00 to 22:00.

Nudges silent guests after 2 hours, 24 hours and 3 days. After 7 days the lead is marked inactive.

![Qualification follow-up](images/07-qualification-follow-up.png)

### 8. Visit booking follow-up

**Trigger:** every 30 minutes, 09:00 to 22:00.

Sends the calendar link again after 2 hours and creates a team task after 24 hours if no visit is booked.

![Visit booking follow-up](images/08-visit-booking-follow-up.png)

### 9. Visit flow

**Trigger:** every 15 minutes.

Sends guest and team reminders before a viewing, follows up after it and flags missed visits.

![Visit flow](images/09-visit-flow.png)

## Lessons learned

- Ask the model for strict JSON and keep business rules outside the prompt.
- Never let the model type CRM record IDs.
- Buffer quick messages before replying.
- CRM search results can lag, so remember the active opportunity in a data store.
- In Make, a filter stops the rest of its route, so put optional sends last.

---

*Portfolio case study. Business, client and personal details have been removed. Source exports, credentials and the agent prompt are not included.*
