# Folio in OpenSpec

This is the same fictional invoicing app as the [MiniSpec example](../minispec/),
using OpenSpec's default [`spec-driven` schema](https://github.com/Fission-AI/OpenSpec/blob/v2.4.1/schemas/spec-driven/schema.yaml).
Both examples stop before implementation and contain only documentation.

[Compare MiniSpec, OpenSpec and GitHub Spec Kit](../).

Studio Lark invoices a customer for €600, due on 3 March. The customer pays
€200 on 6 March. Folio sends a reminder for €400 on 10 March. **What happens
on 17 March if the customer still owes €400?**

- **Today** the studio sees **Call customer**. Folio sends no further email.
- **Proposed** Folio sends a second email if the provider accepted the first
  and reminders are still enabled. The call prompt disappears.

## Compare the two projects

| What to look for | MiniSpec | OpenSpec |
| --- | --- | --- |
| Balance and overdue days | [Product PRD](../minispec/specs/prd.md) and [glossary](../minispec/specs/glossary.md) | [Invoicing](openspec/specs/invoicing/spec.md) defines both terms alongside the rules |
| Current reminders | [Requirements](../minispec/specs/invoice-reminders/spec.md#requirements), [scenarios](../minispec/specs/invoice-reminders/spec.md#scenarios) and [screen](../minispec/specs/invoice-reminders/ui.md) | [Invoice reminders](openspec/specs/invoice-reminders/spec.md) groups scenarios and the screen example under individual requirements |
| Retries and CRM events | [Messaging principles](../minispec/specs/architecture/messaging.md) and [webhook contract](../minispec/specs/contract.md) | [Outbound messaging](openspec/specs/outbound-messaging/spec.md) and [webhooks](openspec/specs/webhooks/spec.md) each have a capability spec |
| Second reminder | [Requirements](../minispec/specs/changes/second-reminder/spec.md#requirements) and [amended scenarios](../minispec/specs/changes/second-reminder/spec.md#eligibility-on-17-march) | [Proposal](openspec/changes/second-reminder/proposal.md) explains why and [spec delta](openspec/changes/second-reminder/specs/invoice-reminders/spec.md) gives the exact edits |
| How to deliver it | [Current design](../minispec/specs/invoice-reminders/design.md) and [standalone plan](../minispec/specs/plans/second-reminder.md) | [Design](openspec/changes/second-reminder/design.md) and [tracked tasks](openspec/changes/second-reminder/tasks.md) belong to the change |

## Follow one edit

Start with the two versions of the second reminder. Both restate the
complete scheduling rule. The difference is easiest to see in the scenarios.

**MiniSpec** keeps the ID `R2-overdue-reminder`. The change to
[`S1-partial-payment`](../minispec/specs/changes/second-reminder/spec.md#scenarios)
picks up after 10 March and gives the story a new ending.

**OpenSpec** matches the requirement by its heading, `Overdue reminder schedule`.
The [`MODIFIED` block](openspec/changes/second-reminder/specs/invoice-reminders/spec.md#modified-requirements)
includes the day-7 scenarios again because it replaces the whole requirement.
`ADDED` introduces the first-send condition and `REMOVED` retires the call
prompt. Only `invoice-reminders` changes. The webhook contract already
allows two distinct events for the same invoice.

## Inspect the change

MiniSpec leaves progress tracking to the team. In this OpenSpec workflow,
the proposal identifies the affected capabilities, the spec delta and design
guide the tasks, and the CLI tracks the checkboxes during implementation.
After implementation, archiving folds the changes into the current specs
and moves the change folder into `openspec/changes/archive/`.

With the OpenSpec CLI installed, run these from the repository root.

```sh
cd example/openspec
openspec list --specs
openspec status --change second-reminder
openspec instructions apply --change second-reminder
openspec validate --all --strict
```

The four planning documents are complete. All eight implementation tasks
are open. Both examples leave one rollout decision to the team. Should
invoices that received their first reminder before launch qualify?
