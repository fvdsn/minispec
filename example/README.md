# Folio in three spec formats

[MiniSpec](minispec/) · [OpenSpec](openspec/) · [GitHub Spec Kit](speckit/)

All three projects document the same fictional invoicing app. Folio emails
a reminder seven days after an invoice is due. On day 14 it prompts the
studio to call. The proposed change replaces that prompt with a second email.

## Project layouts

Each folder is a separate project root. The trees show the main directories.

```text
minispec/                      openspec/                         speckit/
└── specs/                     └── openspec/                     ├── .specify/
    ├── architecture/              ├── specs/                    │   └── memory/
    ├── invoice-reminders/         │   ├── invoicing/            └── specs/
    ├── changes/                   │   ├── invoice-reminders/        ├── 001-invoice-reminders/
    │   └── second-reminder/       │   ├── outbound-messaging/       └── 002-second-reminder/
    └── plans/                     │   └── webhooks/
                                   └── changes/
                                       └── second-reminder/
```

- **MiniSpec** groups specs by subject. The current reminder spec links to separate design and UI files. The proposal fits in one file.
- **OpenSpec** groups current requirements by capability and puts proposed edits inside a change.
- **Spec Kit** gives each numbered feature its own specification, plan and tasks.

## Follow one invoice

Studio Lark invoices a customer for €600. After a €200 payment the first
reminder shows €400. If the customer pays another €150, the proposed second
reminder should show €250 while the first entry still shows €400.

| Question | MiniSpec | OpenSpec | Spec Kit |
| --- | --- | --- | --- |
| What happens today? | [Reminder spec](minispec/specs/invoice-reminders/spec.md#requirements) | [Capability spec](openspec/openspec/specs/invoice-reminders/spec.md) | [First feature](speckit/specs/001-invoice-reminders/spec.md) |
| What changes on day 14? | [Amended requirements](minispec/specs/changes/second-reminder/spec.md#requirements) | [Spec delta](openspec/openspec/changes/second-reminder/specs/invoice-reminders/spec.md) | [Second feature](speckit/specs/002-second-reminder/spec.md) |
| What if the customer pays €150 more? | [Scenario S6](minispec/specs/changes/second-reminder/spec.md#eligibility-on-17-march) | [Modified schedule](openspec/openspec/changes/second-reminder/specs/invoice-reminders/spec.md#modified-requirements) | [Story 2](speckit/specs/002-second-reminder/spec.md#user-story-2---reconcile-the-two-contacts-priority-p2) |
| How are retries handled? | [Messaging principles](minispec/specs/architecture/messaging.md) | [Outbound messaging](openspec/openspec/specs/outbound-messaging/spec.md) | [Constitution](speckit/.specify/memory/constitution.md) and [delivery records](speckit/specs/002-second-reminder/data-model.md) |
| What work remains? | [Delivery plan](minispec/specs/plans/second-reminder.md) | [Change tasks](openspec/openspec/changes/second-reminder/tasks.md) | [Technical plan](speckit/specs/002-second-reminder/plan.md) and [story tasks](speckit/specs/002-second-reminder/tasks.md) |
