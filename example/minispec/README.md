# Folio in MiniSpec

Folio is a fictional invoicing app for small studios. This example contains
only the specs. Start with the [product overview](specs/prd.md).

Studio Lark sent an invoice for €600, due on 3 March. The customer paid €200
and then went quiet. What should happen on 10 March? What about 17 March?

## Current behaviour

Start with [invoice reminders](specs/invoice-reminders/spec.md). A short
case like [S3-paused-invoice](specs/invoice-reminders/spec.md#scenario-s3-paused-invoice)
sits under the rule it illustrates. The [partial payment walkthrough](specs/invoice-reminders/spec.md#scenarios)
connects three rules. The design and UI have their own files.

| Question | Where to look |
| --- | --- |
| What does the studio see? | [Invoice screen](specs/invoice-reminders/ui.md) |
| Can a retry send the same email twice? | [Reminder design](specs/invoice-reminders/design.md) and [messaging principles](specs/architecture/messaging.md) |
| How does the studio's CRM find out? | [Webhook contract](specs/contract.md) |
| What counts as a sent reminder? | [Glossary](specs/glossary.md) |

## Proposed change

Studio Lark wants a second email instead of a prompt to call the customer.
The [proposal](specs/changes/second-reminder/spec.md) fits its requirements,
design and scenarios in one file. Compare **R2-overdue-reminder**
[today](specs/invoice-reminders/spec.md#r2-overdue-reminder) and
[as proposed](specs/changes/second-reminder/spec.md#changed).

The [proposed scenarios](specs/changes/second-reminder/spec.md#eligibility-on-17-march) cover
payments between reminders. The [delivery plan](specs/plans/second-reminder.md)
shows which parts can be built independently.

[Compare MiniSpec, OpenSpec and GitHub Spec Kit](../).
