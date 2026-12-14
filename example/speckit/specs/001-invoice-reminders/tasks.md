# Tasks: Invoice reminders

**Input** — [Specification](spec.md) and [implementation plan](plan.md).

This is the fictional project's historical record. Checked items describe
the existing behaviour assumed by the second feature.

## Phase 1: Setup

- [x] T001 Configure the studio clock and fake destinations in `tests/conftest.py`.

## Phase 2: Foundational

- [x] T002 Implement recorded balances and local overdue days in `folio/invoices/models.py`.
- [x] T003 Define delivery uniqueness and acceptance state in `folio/reminders/models.py`.

## Phase 3: User Story 1 - Follow up on a balance (Priority: P1)

**Independent Test** — Follow INV-042 through day 14 with €400 outstanding.

- [x] T004 [P] [US1] Select local day-7 invoices at 09:00 in `folio/reminders/schedule.py`.
- [x] T005 [P] [US1] Show the day-14 call action until settlement in `folio/invoices/templates/detail.html`.
- [x] T006 [US1] Recheck eligibility, reserve a delivery and retry the saved email in `folio/reminders/worker.py`.

## Phase 4: User Story 2 - Pause contact (Priority: P2)

**Independent Test** — Pause across day 7 and resume without a catch-up.

- [x] T007 [US2] Save the invoice pause state in `folio/invoices/views.py` and add the toggle in `folio/invoices/templates/detail.html`.

## Phase 5: User Story 3 - See who was contacted (Priority: P3)

**Independent Test** — Repeat an acceptance and compare the two histories.

- [x] T008 [US3] Record activity and its event together on acceptance in `folio/reminders/worker.py`.
- [x] T009 [P] [US3] List accepted reminders on `folio/invoices/templates/detail.html`.
- [x] T010 [P] [US3] Dispatch committed events and handle acknowledgements in `folio/messaging/webhooks.py`.

## Phase 6: Polish & Cross-Cutting Concerns

- [x] T011 Check the clock change and delivery retries with `specs/001-invoice-reminders/quickstart.md`.

## Dependencies & Execution Order

T001–T003 establish the shared records. T004 and T005 can run in parallel.
Land the email path first. Pause controls and history share the invoice
template, so merge the controls before adding the activity list.

## Implementation Strategy

Demonstrate the reminder and call prompt first. Add pause controls, then
verify that recorded contacts survive retries across both systems.
