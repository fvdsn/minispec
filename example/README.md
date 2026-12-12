# Folio

Folio is a fictional invoicing app for small studios. This example contains
only the specs. Start with the [product overview](specs/prd.md).

Studio Lark sent an invoice for €600, due on 3 March. The customer paid €200
and then went quiet. What should happen on 10 March? What about 17 March?

| Question | Where to look |
| --- | --- |
| What does Folio do today? | [Reminder requirements](specs/invoice-reminders/prd.md) and [worked scenarios](specs/invoice-reminders/scenarios.md) |
| What does the studio see? | [Invoice screen](specs/invoice-reminders/ui.md) |
| Can a retry send the same email twice? | [Reminder design](specs/invoice-reminders/design.md) and [messaging principles](specs/architecture/messaging.md) |
| How does the studio's CRM find out? | [Webhook contract](specs/contract.md) |
| What counts as a sent reminder? | [Glossary](specs/glossary.md) |

## Proposed change

Studio Lark wants a second email instead of a prompt to call the customer.
Compare **R2-overdue-reminder** in the [current requirements](specs/invoice-reminders/prd.md)
and the [proposal](specs/changes/second-reminder/prd.md). The ID stays the
same, but the outcome on 17 March changes.

The [proposed scenarios](specs/changes/second-reminder/scenarios.md) cover
payments between reminders. The [delivery plan](specs/plans/second-reminder.md)
shows which parts can be built independently.
