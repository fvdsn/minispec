# Invoice reminders

Folio emails customers about [overdue invoices](../glossary.md#overdue-day).
The [invoice screen](ui.md) shows when the studio should take over.
The [delivery design](design.md) explains how Folio handles retries.

The examples follow Studio Lark in Europe/Brussels. Its €600 invoice
INV-042 is due on 3 March. The bookkeeper records €200 on 6 March.

## Requirements

### Pause emails for one invoice `R-pause-reminders`

Let the owner pause automatic emails for an invoice. Resuming skips
any reminder dates missed during the pause.

> #### Scenario — A pause spans the reminder date `S-paused-invoice`
>
> The owner pauses INV-042 on 9 March and resumes on 11 March. Folio sends
> no email on 10 March and no catch-up email on 11 March.

### Remind customers after seven days `R-overdue-reminder`

Email the customer when an invoice is seven days overdue. Include the invoice
number and the [outstanding balance](../glossary.md#outstanding-balance)
at send time. Skip paused or paid invoices.

> #### Scenario — Payment arrives just before sending `S-paid-before-send`
>
> The bookkeeper records the final €400 at 08:59 on 10 March. Folio sends
> no reminder at 09:00 and shows no call prompt on 17 March.

### Record each reminder once `R-reminder-history`

Show each [sent reminder](../glossary.md#sent-reminder) once in invoice
activity, with its time, recipient and amount. A retry must never produce
a duplicate email or activity entry.

> #### Scenario — The provider response is lost `S-retried-send`
>
> The provider accepts the email but its response times out. When the worker
> retries, the provider recognises the original message. The owner sees
> one activity entry.

### Prompt the owner to call on day 14 `R-call-prompt`

From overdue day 14, show **Call customer** until the invoice is paid.
Pausing emails leaves this prompt visible.

## Constraints

Schedule reminders for 09:00 in the studio's time zone. The
[studio calendar rule `R-studio-calendar`](../main.md#count-days-in-the-studios-time-zone-r-studio-calendar)
applies even when the customer lives abroad.

## Scenarios

### Follow up on a partial payment `S-partial-payment`

1. On 10 March at 09:00, Folio emails the customer about the remaining
   €400 ([`R-overdue-reminder`](#remind-customers-after-seven-days-r-overdue-reminder)).
2. The provider accepts the email. The owner sees one €400 reminder in
   invoice activity ([`R-reminder-history`](#record-each-reminder-once-r-reminder-history)).
3. On 17 March the €400 is still outstanding. Folio shows **Call customer**
   and sends no further email ([`R-call-prompt`](#prompt-the-owner-to-call-on-day-14-r-call-prompt)).
