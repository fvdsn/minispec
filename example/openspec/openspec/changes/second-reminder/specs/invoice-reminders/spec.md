# Spec Delta

## ADDED Requirements

### Requirement: First reminder required
Folio SHALL send a second reminder only if the email provider has accepted the first reminder for that invoice. A queued or skipped first reminder does not qualify.

#### Scenario: First reminder skipped during a pause
- **GIVEN** INV-042 was paused on 10 March and resumed on 11 March
- **WHEN** the invoice reaches day 14 on 17 March with €400 outstanding
- **THEN** Folio sends no follow-up email

#### Scenario: First reminder still waiting for acceptance
- **WHEN** day 14 arrives and the first reminder is queued without confirmation from the provider
- **THEN** Folio sends no follow-up email

## MODIFIED Requirements

### Requirement: Overdue reminder schedule
Folio SHALL email the customer at 09:00 in the studio's time zone on overdue day 7 and again on day 14 if the first reminder was sent. Before each send it SHALL skip paid or paused invoices and include the invoice number and outstanding balance at send time in each email.

#### Scenario: Partial payment before day 7
- **GIVEN** Studio Lark uses Europe/Brussels time and INV-042 for €600 was due on 3 March
- **AND** the bookkeeper recorded €200 on 6 March
- **WHEN** local time reaches 09:00 on 10 March
- **THEN** the customer is emailed a reminder for INV-042 showing €400 outstanding

#### Scenario: Paid just before the scheduled send
- **WHEN** the bookkeeper records the final €400 at 08:59 on 10 March
- **THEN** Folio sends no reminder at 09:00

#### Scenario: Balance remains unpaid on day 14
- **GIVEN** the provider accepted the first reminder for INV-042 on 10 March
- **WHEN** local time reaches 09:00 on 17 March with €400 outstanding and emails enabled
- **THEN** Folio emails the customer a second reminder for €400 and shows no call prompt
- **AND** on acceptance, invoice activity shows both sends and the CRM receives a second event with a distinct ID

#### Scenario: Paid between reminders
- **GIVEN** the first reminder was sent on 10 March
- **WHEN** the bookkeeper records the remaining €400 on 16 March
- **THEN** no email or reminder event is produced on 17 March

#### Scenario: Partial payment between reminders
- **GIVEN** the first reminder showed €400 outstanding on 10 March
- **WHEN** the bookkeeper records another €150 on 16 March
- **THEN** the second reminder on 17 March shows €250
- **AND** the first activity entry still shows €400

#### Scenario: Emails paused after the first reminder
- **GIVEN** the first reminder was sent on 10 March
- **WHEN** the owner pauses emails on 16 March and leaves them paused
- **THEN** no second reminder is sent on 17 March
- **AND** the first reminder stays in the invoice activity

## REMOVED Requirements

### Requirement: Call customer prompt
**Reason**: A call prompt on the day of the second email encourages duplicate contact.

**Migration**: Studio owners can open the customer's contact details directly if they decide to call. Existing reminder history is preserved.
