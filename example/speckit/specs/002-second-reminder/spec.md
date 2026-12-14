# Feature Specification: Second invoice reminder

**Feature Branch**: `002-second-reminder` | **Created**: 2026-02-16 | **Status**: Draft

**Input**: “Give customers one more chance to pay by email before we decide whether to call.”

## User Scenarios & Testing

### User Story 1 - Follow up once more (Priority: P1)

As a studio owner, I want a second email to replace the day-14 call prompt
when a customer still owes money after the first reminder.

**Why this priority** — A customer gets another chance to pay without the
studio contacting them twice on the same day.

**Independent Test** — Start with a confirmed day-7 reminder for INV-042.
Advance to day 14 with €400 outstanding, then repeat with the invoice paid.

**Acceptance Scenarios**

1. **Given** Studio Lark's €600 invoice was due on 3 March and €200 was recorded on 6 March, **When** the first reminder is accepted on 10 March and €400 is still due at 09:00 Brussels time on 17 March, **Then** Folio sends one more email for INV-042 showing €400 and the owner sees no **Call customer** prompt.
2. **Given** the first reminder went out, **When** the bookkeeper records the final €400 on 16 March, **Then** no second email goes out and the CRM receives no new event.
3. **Given** the owner paused emails on 10 March, **When** they resume on 11 March, **Then** no follow-up goes out on 17 March because the first reminder was skipped.
4. **Given** the first reminder went out, **When** the owner pauses emails on 16 March, **Then** there is no second email or call prompt on 17 March and the first activity entry remains.

### User Story 2 - Reconcile the two contacts (Priority: P2)

As a bookkeeper, I want to see exactly what the customer was asked to pay
each time, even when the amount changes.

**Why this priority** — The owner and CRM users need to explain the two
amounts without reconstructing the payment history.

**Independent Test** — Start with two accepted reminders for €400 and €250.
Compare the invoice history with the CRM after re-delivering the second event.

**Acceptance Scenarios**

1. **Given** the first email showed €400, **When** another €150 is recorded on 16 March, **Then** the email on 17 March shows €250 and both amounts remain visible in chronological order on the invoice.
2. **Given** both reminders were accepted, **When** the CRM receives the second event twice, **Then** it can identify two distinct contacts for INV-042 and the customer receives no extra email.

### Edge Cases

- A queued first email without confirmation does not qualify. Late confirmation after the second scheduled time triggers no catch-up.
- A payment or pause after selection but before sending still prevents an ineligible email.
- Retrying a send after a lost response must preserve its original balance.

## Requirements

### Functional Requirements

- **FR-001** Folio MUST preserve the [day-7 schedule](../001-invoice-reminders/spec.md#functional-requirements) and send a second reminder at 09:00 on local overdue day 14 only if the provider accepted the first on or after the studio's chosen cutoff date.
- **FR-002** Folio MUST check the current balance and pause state before each send, skip paid or paused invoices and include the invoice number and outstanding balance in each email.
- **FR-003** Folio MUST remove **Call customer** for all invoices when the new schedule takes effect, retaining access to customer details.
- **FR-004** Each accepted reminder MUST appear once in activity with its own acceptance time, recipient and amount. Later payments MUST preserve both entries.
- **FR-005** A connected CRM MUST receive a distinct event for each accepted reminder and be able to recognise repeat deliveries of the same event.

### Key Entities

- **Eligible invoice** — An unpaid, unpaused invoice on day 14 whose first reminder was accepted and falls within the launch window.
- **Reminder history** — The individual contacts for an invoice, each with the amount shown at that time.

## Success Criteria

### Measurable Outcomes

- **SC-001** The five day-14 cases yield exactly two follow-ups (€400 unchanged and €250 after payment) and zero for paid, skipped-first or paused cases.
- **SC-002** No invoice in those cases displays **Call customer** after activation.
- **SC-003** After a duplicate delivery, the €400 and €250 reminders appear exactly once each in both histories.

## Assumptions

The scenarios take place after launch. The studio will choose the earliest
eligible first-send date before activation. Whether that date includes
pre-launch reminders remains open. Custom schedules, a third reminder and
changes to the CRM event format are outside this feature.
