# Folio

Folio helps small studios issue invoices, record payments and follow up on
outstanding balances. Studios can connect a CRM through [webhooks](contract.md).

## Users

- Studio owners send invoices and decide when to contact a customer.
- Bookkeepers record payments, including partial payments.

## Non-goals

Folio doesn't move money. A bank transfer affects an invoice only once the
bookkeeper records it.

## Requirements

- **R1-invoice-balance** Show the invoice total less all recorded payments as
  the [outstanding balance](glossary.md#outstanding-balance).
- **R2-paid-invoice** Mark an invoice paid as soon as its outstanding balance
  reaches zero. Exclude paid invoices from [overdue follow-up](invoice-reminders/spec.md#requirements).
- **R3-studio-calendar** Use the studio's local calendar for due dates and
  overdue days, including across daylight saving changes.
