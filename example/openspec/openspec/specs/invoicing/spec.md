# Invoicing Specification

## Purpose

Folio helps small studios issue invoices and follow up on unpaid balances.
Bookkeepers record payments in Folio. Bank transfers happen outside the app.

## Requirements

### Requirement: Outstanding balance
Folio SHALL show the invoice total minus all recorded payments as the outstanding balance.

#### Scenario: Bookkeeper records a partial payment
- **GIVEN** Studio Lark issued invoice INV-042 for €600 due on 3 March
- **WHEN** a bookkeeper records a €200 payment on 6 March
- **THEN** the invoice shows €400 outstanding

#### Scenario: Unrecorded transfer
- **WHEN** a customer transfers money but the bookkeeper has not recorded the payment
- **THEN** the outstanding balance in Folio remains unchanged

### Requirement: Settlement
Folio SHALL mark an invoice paid immediately when its outstanding balance reaches zero and exclude it from overdue follow-up.

#### Scenario: Final payment
- **GIVEN** INV-042 has €400 outstanding
- **WHEN** the bookkeeper records the remaining €400
- **THEN** the invoice is marked paid
- **AND** the invoice is excluded from all overdue follow-up

### Requirement: Studio calendar
Folio SHALL calculate overdue days by calendar date in the studio's time zone. The day after the due date is day 1, even across daylight saving changes.

#### Scenario: Clocks move forward
- **GIVEN** an invoice in Europe/Brussels is due on 28 March 2026
- **WHEN** the studio's local date reaches 4 April 2026
- **THEN** the unpaid invoice is 7 days overdue despite the shorter week
