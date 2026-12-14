# Second invoice reminder

This spec amends [invoice reminders](../current/invoice-reminders/main.md).
All other rules stay in effect.

Studios want to give customers one more chance to pay by email before
deciding whether to call.

## Non-goals

Custom schedules and reminders beyond day 14 are out of scope.

## Requirements

### Added

#### Require a confirmed first reminder `R-first-send-required`

Only send a second reminder if the first counts as a
[sent reminder](../current/glossary.md#sent-reminder). A follow-up should
never refer to an email that was skipped or is still queued.

### Changed

#### Remind customers after seven and fourteen days `R-overdue-reminder`

Extend the [current schedule](../current/invoice-reminders/main.md#remind-customers-after-seven-days-r-overdue-reminder).
Email the customer when an invoice is seven days overdue and again at
fourteen days if [`R-first-send-required`](#require-a-confirmed-first-reminder-r-first-send-required)
holds. Check the pause state and outstanding balance before each send.
Skip paused or paid invoices. Include the invoice number and current
outstanding balance in each email.

### Removed

#### Prompt the owner to call on day 14 `R-call-prompt`

Remove the [call prompt](../current/invoice-reminders/main.md#prompt-the-owner-to-call-on-day-14-r-call-prompt)
from the [invoice screen](../current/invoice-reminders/ui.md#invoice-detail).
Prompting a call on the same day as the second email risks contacting
the customer twice.

## Scenarios

### Follow up on a partial payment `S-partial-payment`

The [original scenario](../current/invoice-reminders/main.md#follow-up-on-a-partial-payment-s-partial-payment)
stays the same through 10 March. All dates in these cases fall after launch.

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

Use the [day-7 delivery record](../current/invoice-reminders/design.md#approach)
to check provider acceptance. Give day 14 its own delivery record so
retries reuse the second message and the first amount stays intact.

## Open questions

- Should invoices that already received their first reminder before launch
  be eligible for a second email?
