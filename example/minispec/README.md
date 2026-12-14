# Folio in MiniSpec

Folio is a fictional invoicing app for small studios. This example contains
only the specs. Start with [Folio's main spec](specs/current/main.md) for
the rules that govern every invoice, including how payments affect the balance.

Studio Lark sent an invoice for €600, due on 3 March. The customer paid €200
and then went quiet. What should happen on 10 March? What about 17 March?

## What happens today?

The [main spec for reminders](specs/current/invoice-reminders/main.md)
describes the day-7 email and day-14 call prompt. A short case like
[`S-paused-invoice`](specs/current/invoice-reminders/main.md#scenario--a-pause-spans-the-reminder-date-s-paused-invoice)
sits under the rule it illustrates. The [partial payment walkthrough](specs/current/invoice-reminders/main.md#scenarios)
connects three rules. The technical design and UI have their own files.

| Question | Where to look |
| --- | --- |
| What does the studio see? | [Invoice screen](specs/current/invoice-reminders/ui.md) |
| Can a retry send the same email twice? | [Technical design](specs/current/invoice-reminders/design.md) and [messaging principles](specs/current/messaging.md) |
| How does the studio's CRM find out? | [Webhook contract](specs/current/webhooks.md) |
| What counts as a sent reminder? | [Glossary](specs/current/glossary.md) |

## What could change?

Studio Lark wants a second email instead of a prompt to call the customer.
Follow `R-overdue-reminder` across the two versions. The title changes
with the schedule. The ID stays the same, so a search finds the rule,
its amendment and the task that implements it.

| Specification | What happens |
| --- | --- |
| [`current/invoice-reminders/main.md`](specs/current/invoice-reminders/main.md#remind-customers-after-seven-days-r-overdue-reminder) | Folio sends one email on day 7. |
| [`future/invoice-reminders.md`](specs/future/invoice-reminders.md#changed) | Folio would send another email on day 14 if the first went out and the invoice is still eligible. |

The definition of a [sent reminder](specs/current/glossary.md#sent-reminder)
and the [webhook contract](specs/current/webhooks.md) still apply.
The [payment scenarios](specs/future/invoice-reminders.md#eligibility-on-17-march)
show how much the customer would see in the second email.

## How could we deliver it?

In the [delivery plan](specs/plans/second-reminder.md),
[`T-schedule-follow-up`](specs/plans/second-reminder.md#schedule-the-follow-up-t-schedule-follow-up)
and [`T-update-invoice-screen`](specs/plans/second-reminder.md#update-the-invoice-screen-t-update-invoice-screen)
can run in parallel. Before launch, [`G-launch-eligibility`](specs/plans/second-reminder.md#confirm-the-launch-population-g-launch-eligibility)
requires a decision about invoices that received their first reminder
before the change.

[Compare MiniSpec, OpenSpec and GitHub Spec Kit](../).
