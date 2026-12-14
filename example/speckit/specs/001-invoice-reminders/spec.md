# Feature Specification: Invoice reminders

**Feature Branch**: `001-invoice-reminders` | **Created**: 2026-01-06 | **Status**: Existing behaviour

**Input**: “Help a studio follow up on unpaid invoices without chasing customers who have paid.”

## User Scenarios & Testing

### User Story 1 - Follow up on a balance (Priority: P1)

As a studio owner, I want Folio to remind a customer once and tell me
when I should consider calling.

**Why this priority** — This saves the owner a daily review of overdue invoices.

**Independent Test** — Follow Studio Lark's invoice INV-042 from its due date
on 3 March 2026 through 17 March in Europe/Brussels.

**Acceptance Scenarios**

1. **Given** a €600 invoice due on 3 March, **When** the bookkeeper records €200 on 6 March, **Then** the invoice shows €400 outstanding.
2. **Given** that balance, **When** local time reaches 09:00 on 10 March, **Then** the customer gets one reminder naming INV-042 and €400.
3. **Given** €400 remains due, **When** the owner opens INV-042 on 17 March, **Then** they see **Call customer**, which opens the contact details, and no further email goes out.
4. **Given** the final €400 is recorded at 08:59 on 10 March, **When** the reminder falls due, **Then** the invoice is paid and neither an email nor a later call prompt is due.

### User Story 2 - Pause contact (Priority: P2)

As an owner negotiating payment, I want to pause emails for one invoice.

**Why this priority** — A customer already speaking with the studio should be able to avoid an automated email.

**Independent Test** — Pause INV-042 and leave another overdue invoice enabled.

**Acceptance Scenarios**

1. **Given** I pause INV-042 on 9 March, **When** I resume on 11 March, **Then** it receives neither the 10 March email nor a catch-up email. The other invoice follows its schedule.
2. **Given** emails remain paused, **When** 17 March arrives with a balance due, **Then** the call prompt is still visible.

### User Story 3 - See who was contacted (Priority: P3)

As a bookkeeper, I want Folio and the studio's CRM to agree on which reminders went out.

**Why this priority** — People working in either system can see previous contact before following up.

**Independent Test** — Record an accepted reminder, repeat its confirmation, then pay the invoice.

**Acceptance Scenarios**

1. **Given** a queued email, **When** the provider accepts it at 09:00, **Then** activity shows one entry for accounts@example.org and €400 at 09:00 and the CRM records the same contact.
2. **Given** the same confirmation arrives twice, **When** the bookkeeper records the final payment, **Then** both histories still show just the original €400 reminder and the invoice hides its follow-up actions.

### Edge Cases

- A transfer the bookkeeper has yet to record leaves the outstanding balance unchanged.
- For an invoice due on 28 March 2026 in Brussels, 4 April is day 7 despite the clock change.
- A lost acknowledgement must never cause a second distinct reminder.

## Requirements

### Functional Requirements

- **FR-001** Folio MUST subtract recorded payments from the total and mark an invoice paid immediately at zero.
- **FR-002** Folio MUST count the next local date after the due date as overdue day 1.
- **FR-003** Folio MUST send one email at 09:00 on overdue day 7 with the invoice number and current balance, skipping paid and paused invoices.
- **FR-004** Owners MUST be able to pause or resume emails per invoice. Resuming MUST skip missed dates.
- **FR-005** Folio MUST show **Call customer** from day 14 until payment, including while paused. The action MUST open customer contact details.
- **FR-006** Folio MUST show each accepted reminder once with time, recipient and amount, preserve it after payment and hide follow-up actions on paid invoices.
- **FR-007** A connected CRM MUST be able to record each accepted reminder once even after repeated delivery.

### Key Entities

- **Invoice** — A studio's request for payment with a number, customer, amount, due date and pause state.
- **Payment** — An amount the bookkeeper records against an invoice.
- **Sent reminder** — An email accepted for delivery. Queueing alone does not count and acceptance does not guarantee receipt.

## Success Criteria

### Measurable Outcomes

- **SC-001** Across the worked cases, exactly one reminder goes to each eligible invoice and zero to paid or paused invoices.
- **SC-002** On day 14 every unpaid invoice offers a call and no customer receives another email.
- **SC-003** After repeated confirmation and payment, the owner and CRM can each find exactly one record of the €400 reminder.

## Assumptions

Studios issue invoices and record payments in Folio. Money moves outside
the app. Only studios that connect a CRM receive contact events.
