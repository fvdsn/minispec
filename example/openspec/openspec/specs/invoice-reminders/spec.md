# Invoice Reminders Specification

## Purpose

Studio owners use automatic emails and the invoice detail screen to follow up
on outstanding balances calculated by [invoicing](../invoicing/spec.md).

## Requirements

### Requirement: Pause automatic emails
Folio SHALL let the studio pause or resume automatic emails for an individual invoice. Resuming SHALL skip any scheduled reminders missed during the pause.

#### Scenario: Pause across a scheduled reminder
- **GIVEN** INV-042 is due on 3 March and has €400 outstanding
- **WHEN** the owner opens Invoices, selects INV-042 and chooses **Pause emails** under Reminders on 9 March
- **THEN** the action changes to **Resume emails**
- **AND** Folio sends no email on 10 March

#### Scenario: Resume after the scheduled date
- **WHEN** the owner resumes emails on 11 March after missing the 10 March reminder
- **THEN** Folio does not send a catch-up email

### Requirement: Overdue reminder schedule
Folio SHALL email the customer at 09:00 in the studio's time zone on overdue day 7. It SHALL skip paid or paused invoices and include the invoice number and outstanding balance at send time.

#### Scenario: Partial payment before day 7
- **GIVEN** Studio Lark uses Europe/Brussels time and INV-042 for €600 was due on 3 March
- **AND** the bookkeeper recorded €200 on 6 March
- **WHEN** local time reaches 09:00 on 10 March
- **THEN** the customer is emailed a reminder for INV-042 showing €400 outstanding

#### Scenario: Paid just before the scheduled send
- **WHEN** the bookkeeper records the final €400 at 08:59 on 10 March
- **THEN** Folio sends no reminder at 09:00

### Requirement: Reminder activity
Folio SHALL show each sent reminder exactly once in invoice activity with its time, recipient and amount. A reminder counts as sent when the email provider accepts it for delivery. Queueing alone does not count, and acceptance does not guarantee receipt.

#### Scenario: Provider confirms acceptance
- **WHEN** the provider accepts the €400 reminder at 09:00 on 10 March
- **THEN** the owner sees one entry for 10 March at 09:00, accounts@example.org and €400
- **AND** Folio emits one [reminder.sent event](../webhooks/spec.md)

#### Scenario: Paid invoice retains history
- **WHEN** the bookkeeper records the final payment after a reminder was sent
- **THEN** the invoice retains the original reminder entry and hides the pause and resume actions

### Requirement: Call customer prompt
Folio SHALL show **Call customer** on invoice detail from overdue day 14 until payment, even if emails are paused. Selecting the prompt SHALL open the customer's contact details.

#### Scenario: Balance remains unpaid on day 14
- **GIVEN** the customer received the 10 March reminder for INV-042
- **WHEN** the invoice still has €400 outstanding on 17 March
- **THEN** the owner sees **Call customer** and Folio sends no further email

```text
INV-042                              €400 outstanding
Due 3 March                           [Call customer]

Reminders                              [Pause emails]
10 Mar 09:00   Sent to accounts@example.org      €400
```

#### Scenario: Owner follows up by phone
- **WHEN** the owner selects **Call customer** on a paused overdue invoice on day 14
- **THEN** Folio opens the customer's contact details
