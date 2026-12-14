# Folio

Folio helps small studios issue invoices, record payments and follow up on
outstanding balances. Studios can connect a CRM through [webhooks](webhooks.md).

## Users

- Studio owners send invoices and decide when to contact a customer.
- Bookkeepers record payments, including partial payments.

## Non-goals

Folio doesn't move money. A bank transfer affects an invoice only once the
bookkeeper records it.

## Requirements

### Calculate the unpaid balance `R-invoice-balance`

Show the invoice total less all recorded payments as the
[outstanding balance](glossary.md#outstanding-balance).

### Stop follow-up at settlement `R-paid-invoice`

Mark an invoice paid as soon as its outstanding balance reaches zero.
Exclude paid invoices from [overdue follow-up](invoice-reminders/main.md#requirements).

### Count days in the studio's time zone `R-studio-calendar`

Use the studio's local calendar for due dates and overdue days, including
across daylight saving changes.
