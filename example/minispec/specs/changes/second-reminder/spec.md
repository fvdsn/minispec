# Second invoice reminder

This proposal amends [invoice reminders](../../invoice-reminders/spec.md).
Studios want to give customers one more chance to pay by email before
deciding whether to call.

## Non-goals

Custom schedules and reminders beyond day 14 are out of scope.

## Requirements

### Added

- **R5-first-send-required** Send the second reminder only if the first
  counts as a [sent reminder](../../glossary.md#sent-reminder). A studio
  that skipped the first email should never send a follow-up referring to it.

### Changed

- **[R2-overdue-reminder](../../invoice-reminders/spec.md#r2-overdue-reminder)**
  Email the customer when an invoice is 7 days overdue
  and again at 14 days if it remains unpaid and **R5-first-send-required**
  holds. Check the pause state and outstanding balance before each send.
  Skip paused or paid invoices. Include the invoice number and current
  outstanding balance in each email.

### Removed

- **[R4-call-prompt](../../invoice-reminders/spec.md#r4-call-prompt)**
  Remove **Call customer** from the
  [invoice screen](../../invoice-reminders/ui.md). Prompting a call on the
  same day as the second email risks contacting the customer twice.

## Design

Use the [day-7 delivery record](../../invoice-reminders/design.md#approach)
to check provider acceptance. Give day 14 its own delivery record so
retries reuse the second message and the first amount stays intact.

## Scenarios

### S1-partial-payment: Follow up on the remaining balance

The [original scenario](../../invoice-reminders/spec.md#s1-partial-payment-follow-up-on-the-remaining-balance)
stays the same through 10 March. All dates in these cases fall after launch.

On 17 March at 09:00 the invoice still has €400 outstanding. Folio sends
a second reminder for €400 and shows no call prompt. The CRM receives a
second [event](../../contract.md) with the same invoice number and a new ID.

### Eligibility on 17 March

Each row varies one detail of **S1-partial-payment**.

| ID | Scenario | Expected |
| --- | --- | --- |
| S5-paid-between | The bookkeeper records the remaining €400 on 16 March. | No second email or new reminder event. |
| S6-balance-changed | The bookkeeper records another €150 on 16 March. | The second email shows €250. The first activity entry still shows €400. |
| S7-first-skipped | Emails were paused on 10 March and resumed on 11 March. | No email on 17 March, per **R5-first-send-required**. |
| S8-second-paused | The owner pauses emails on 16 March. | No second email. The first reminder stays in the activity history. |

## Open questions

- Should invoices that already received their first reminder before launch
  be eligible for a second email?
