# Implementation Plan: Second invoice reminder

**Branch**: `002-second-reminder` | **Date**: 2026-02-17 | **Spec**: [Feature specification](spec.md)

**Input** — [Reviewed requirements](checklists/requirements.md) and the [Folio constitution](../../.specify/memory/constitution.md).

## Summary

Extend the existing scheduler to day 14. Use the accepted day-7 delivery
to decide eligibility. Save a fresh balance for the new email and reuse the
existing acceptance and event path. Release the schedule and removal of
**Call customer** together.

## Technical Context

| | Choice |
| --- | --- |
| Language/Version | Python 3.13 |
| Primary Dependencies | Django 5.2, Python zoneinfo, email provider with idempotent sends |
| Storage | PostgreSQL 17 |
| Testing | pytest with a controllable clock, a fake email provider and a recording CRM |
| Target Platform | Linux web server and worker |
| Project Type | Server-rendered web application with scheduled jobs |
| Performance Goals | Select both days in the same 09:00 pass without waiting for provider acknowledgements |
| Constraints | Local calendar dates, immutable send amounts, safe retries |
| Scale/Scope | At most two accepted reminders per invoice, one existing screen, no new event type |

## Constitution Check

| Principle | Before research | After design |
| --- | --- | --- |
| Studio records | Recheck after selection | [Eligibility rules](data-model.md) use the latest payment and pause state |
| Message identity | Separate day 14 from retries | [Key choice](research.md) preserves the day-7 message |
| Evidence of contact | Keep both amounts | Each accepted delivery retains its own activity and event |
| Compatibility | Keep existing consumers working | [Two-event example](contracts/reminder-sent.md) uses the original fields |

The design passes both reviews. Activation still requires a decision on
the [launch window](research.md#launch-window).

## Project Structure

### Documentation (this feature)

```text
specs/002-second-reminder/
├── spec.md
├── checklists/requirements.md
├── plan.md
├── research.md
├── data-model.md
├── contracts/
│   ├── invoice-detail.md
│   └── reminder-sent.md
├── quickstart.md
└── tasks.md
```

### Source Code (repository root)

```text
folio/
├── invoices/templates/detail.html
├── reminders/
│   ├── rollout.py
│   ├── schedule.py
│   ├── worker.py
│   ├── management/commands/preview_reminders.py
│   └── templates/second_reminder.txt
└── messaging/webhooks.py
tests/
├── conftest.py
├── test_invoice_reminders.py
└── test_webhooks.py
```

**Structure Decision** — Keep eligibility in the reminders app. Share one
activation setting with the [invoice view](contracts/invoice-detail.md).
Keep the existing schema, worker queue and webhook dispatcher.
