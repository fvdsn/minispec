# Second invoice reminder

This proposal amends [invoice reminders](../../invoice-reminders/prd.md).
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

- **R2-overdue-reminder** Email the customer when an invoice is 7 days overdue
  and again at 14 days if it remains unpaid and **R5-first-send-required**
  holds. Check the pause state and outstanding balance before each send.
  Skip paused or paid invoices. Include the invoice number and current
  outstanding balance in each email.

### Removed

- **R4-call-prompt** Remove **Call customer** from the
  [invoice screen](../../invoice-reminders/ui.md). Prompting a call on the
  same day as the second email risks contacting the customer twice.

## Open questions

- Should invoices that already received their first reminder before launch
  be eligible for a second email?
