# Implementation Plan: Invoice reminders

**Branch**: `001-invoice-reminders` | **Date**: 2026-01-07 | **Spec**: [Feature specification](spec.md)

**Input** — [Reviewed requirements](checklists/requirements.md) and the [Folio constitution](../../.specify/memory/constitution.md).

## Summary

A scheduler selects invoices on local day 7. A worker checks the latest
balance and pause state, saves the message and sends it. On acceptance it
writes the activity and event together. The invoice page derives the call
prompt from the due date and balance.

## Technical Context

| | Choice |
| --- | --- |
| Language/Version | Python 3.13 |
| Primary Dependencies | Django 5.2, Python zoneinfo, email provider with idempotent sends |
| Storage | PostgreSQL 17 |
| Testing | pytest with a controllable clock, a fake email provider and a recording CRM |
| Target Platform | Linux web server and worker |
| Project Type | Server-rendered web application with scheduled jobs |
| Performance Goals | Select due invoices in the studio's 09:00 scheduling pass without waiting for CRM responses |
| Constraints | Local calendar dates, immutable send amounts, safe retries |
| Scale/Scope | One invoice screen, one scheduled reminder per invoice and one outbound event type |

## Constitution Check

| Principle | Before research | After design |
| --- | --- | --- |
| Studio records | Check local dates and posted payments | [Calendar decision](research.md) covers the clock change |
| Message identity | Prevent duplicate contact | [Delivery key](data-model.md) survives concurrent jobs |
| Evidence of contact | Record acceptance once | One transaction writes activity and event |
| Compatibility | Define a stable consumer interface | [Event contract](contracts/reminder-sent.md) defines retries and evolution |

All checks pass at design time. The [quickstart](quickstart.md) describes the runtime checks.

## Project Structure

### Documentation (this feature)

```text
specs/001-invoice-reminders/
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
├── invoices/      # Payments, invoice view and templates
├── reminders/     # Scheduling, delivery and email templates
└── messaging/     # Provider and webhook dispatch
tests/
```

**Structure Decision** — Keep invoice calculations in one application.
The worker uses the same balance calculation as the [invoice page](contracts/invoice-detail.md).
