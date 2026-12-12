# Invoice reminders

Folio follows up on [overdue invoices](../glossary.md#overdue-day) for the
studio. The [invoice screen](ui.md) shows when the studio needs to take over.

## Requirements

- **R1-pause-reminders** Let a studio pause automatic emails for one invoice.
  Resuming skips any reminder dates missed during the pause.
- **R2-overdue-reminder** Email the customer when an invoice is 7 days overdue.
  Include the invoice number and the [outstanding balance](../glossary.md#outstanding-balance)
  at send time. Skip paused or paid invoices.
- **R3-reminder-history** Show each [sent reminder](../glossary.md#sent-reminder)
  once in the invoice activity, with its time, recipient and amount.
- **R4-call-prompt** From overdue day 14, show **Call customer** until the
  invoice is paid. Pausing emails leaves this prompt visible.

## Constraints

Reminders are scheduled for 09:00 in the studio's time zone. The
[product calendar rule](../prd.md) applies even when the customer lives abroad.
