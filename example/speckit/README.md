# Folio in GitHub Spec Kit

Studio Lark's customer owes €400 on invoice INV-042. On 10 March Folio
emails a reminder. A week later, should it suggest a phone call or send
a second email?

This version uses [GitHub Spec Kit 1.5.0](https://github.com/github/spec-kit/tree/v1.5.0/templates)
to tell the story in two numbered features.

- [001 · Invoice reminders](specs/001-invoice-reminders/spec.md) describes the existing day-7 email and day-14 call prompt. Its [completed tasks](specs/001-invoice-reminders/tasks.md) represent fictional history.
- [002 · Second reminder](specs/002-second-reminder/spec.md) proposes replacing the prompt with a second email. The [active feature](.specify/feature.json) points here. All [implementation tasks](specs/002-second-reminder/tasks.md) are open.

[Compare MiniSpec, OpenSpec and GitHub Spec Kit](../).

## Follow the €150 payment

In MiniSpec, the additional payment is a variation on a named scenario.
In OpenSpec, it sits inside the replacement scheduling requirement.
In Spec Kit, the bookkeeper's need to reconcile two contacts gets its
own story. Follow the story through the feature folder.

1. **Specify** — [Story 2](specs/002-second-reminder/spec.md) defines success. The [requirements checklist](specs/002-second-reminder/checklists/requirements.md) reviews the spec before planning.
2. **Plan** — The [plan](specs/002-second-reminder/plan.md) checks the design against project principles. The [research notes](specs/002-second-reminder/research.md) explain why each send keeps its own record. Compare the [invoice screen](specs/002-second-reminder/contracts/invoice-detail.md) with the [second CRM event](specs/002-second-reminder/contracts/reminder-sent.md).
3. **Break down the work** — Find `[US2]` in [tasks.md](specs/002-second-reminder/tasks.md). The [quickstart](specs/002-second-reminder/quickstart.md) shows how to verify that both €400 and €250 survive a retry.

One launch decision remains open across all three versions. Should a
first reminder sent before launch qualify? The [preview](specs/002-second-reminder/quickstart.md#launch-preview)
shows what each answer means for INV-042.

## Scope of the example

This directory contains the project documents only. The branches, dates,
Django application, PostgreSQL database and test commands are fictional.
The commands in the quickstarts illustrate verification in a Folio checkout.
This repository contains neither Folio's source code nor a Spec Kit installation.
