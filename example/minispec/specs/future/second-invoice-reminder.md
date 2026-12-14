# Second invoice reminder

Replace the day-14 call prompt with a second email so customers have
one more chance to pay before the studio calls.

This amends the [reminder rules](../current/invoice-reminders/main.md),
[invoice screen](../current/invoice-reminders/ui.md) and
[delivery design](../current/invoice-reminders/design.md).
All other rules stay in effect.

## Non-goals

Custom schedules and reminders beyond day 14 are out of scope.

## Requirements

### Added

#### Require a confirmed first reminder `R-first-send-required`

Only send a second reminder if the first counts as a
[sent reminder](../current/glossary.md). A follow-up should
never refer to an email that was skipped or is still queued.

### Changed

#### Remind customers after seven and fourteen days `R-overdue-reminder`

Email the customer when an invoice is seven days overdue and again at
fourteen days if `R-first-send-required` holds. Use the same send time
([`R-reminder-time`](../current/invoice-reminders/main.md)) for both.
Check the pause state and outstanding balance before each send. Skip
paused or paid invoices. Include the invoice number and current outstanding
balance in each email.

> #### Scenario — Payment arrives just before sending `S-paid-before-send`
>
> The bookkeeper records the final €400 at 08:59 on 10 March. Folio sends
> no email on 10 or 17 March.

### Removed

#### Prompt the owner to call on day 14 `R-call-prompt`

Remove **Call customer** from the invoice screen.
Prompting a call on the same day as the second email risks contacting
the customer twice.

## Scenarios

### Follow up on a partial payment `S-partial-payment`

The [original scenario](../current/invoice-reminders/main.md) stays the
same through 10 March. All dates in these cases fall after launch.

On 17 March at 09:00 the invoice still has €400 outstanding. Folio sends
a second reminder for €400 and shows no call prompt. The CRM receives a
second [event](../current/webhooks.md) with the same invoice number and a new ID.

### Eligibility on 17 March

Each row varies one detail of `S-partial-payment`.

| Scenario | Expected | ID |
| --- | --- | --- |
| The bookkeeper records the remaining €400 on 16 March. | No second email or new reminder event. | `S-paid-between` |
| The bookkeeper records another €150 on 16 March. | The second email shows €250. The first activity entry still shows €400. | `S-balance-changed` |
| Emails were paused on 10 March and resumed on 11 March. | No email on 17 March, per `R-first-send-required`. | `S-first-skipped` |
| The owner pauses emails on 16 March. | No second email. The first reminder stays in the activity history. | `S-second-paused` |

## Design

Use the day-7 delivery record to check provider acceptance. Give day 14
its own delivery record so retries reuse the second message and the
first amount stays intact.

## Open questions

- Should invoices that already received their first reminder before launch
  be eligible for a second email?
