# Invoice reminders

Folio emails customers about [overdue invoices](../glossary.md#overdue-day).
The [invoice screen](ui.md) shows when the studio should take over.
The [delivery design](design.md) explains how Folio handles retries.

The examples follow Studio Lark in Europe/Brussels. Its €600 invoice
INV-042 is due on 3 March. The bookkeeper records €200 on 6 March.

## Requirements

### R1-pause-reminders

Let the owner pause automatic emails for one invoice. Resuming skips
any reminder dates missed during the pause.

> #### Scenario S3-paused-invoice
>
> The owner pauses INV-042 on 9 March and resumes on 11 March. Folio sends
> no email on 10 March and no catch-up email on 11 March.

### R2-overdue-reminder

Email the customer when an invoice is 7 days overdue. Include the invoice
number and the [outstanding balance](../glossary.md#outstanding-balance)
at send time. Skip paused or paid invoices.

> #### Scenario S2-paid-before-send
>
> The bookkeeper records the final €400 at 08:59 on 10 March. Folio sends
> no reminder at 09:00 and shows no call prompt on 17 March.

### R3-reminder-history

Show each [sent reminder](../glossary.md#sent-reminder) once in invoice
activity, with its time, recipient and amount.

> #### Scenario S4-retried-send
>
> The provider accepts the email but its response times out. When the worker
> retries, the provider accepts only one distinct message and the owner
> sees one activity entry.

### R4-call-prompt

From overdue day 14, show **Call customer** until the invoice is paid.
Pausing emails leaves this prompt visible.

## Constraints

Reminders are scheduled for 09:00 in the studio's time zone. The
[product calendar rule](../prd.md#requirements) applies even when the
customer lives abroad.

## Scenarios

### S1-partial-payment: Follow up on the remaining balance

1. On 10 March at 09:00, Folio emails the customer about the remaining
   €400 ([R2-overdue-reminder](#r2-overdue-reminder)).
2. The provider accepts the email. The owner sees one €400 reminder in
   invoice activity ([R3-reminder-history](#r3-reminder-history)).
3. On 17 March the €400 is still outstanding. Folio shows **Call customer**
   and sends no further email ([R4-call-prompt](#r4-call-prompt)).
