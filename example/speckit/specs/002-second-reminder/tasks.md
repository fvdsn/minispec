# Tasks: Second invoice reminder

**Input** — [Feature specification](spec.md), [plan](plan.md), [research](research.md),
[data model](data-model.md) and [contracts](contracts/).

## Phase 1: Setup

- [ ] T001 Prepare the INV-042 fixture with a controllable studio date, recorded payments and a provider acceptance in `tests/conftest.py`.

## Phase 2: Foundational

- [ ] T002 Define a shared activation flag and required first-send cutoff in `folio/reminders/rollout.py`. Default to the existing schedule.
- [ ] T003 Add the shared day-14 eligibility check to `folio/reminders/schedule.py` using the accepted first delivery, cutoff, pause state and balance.

**Checkpoint** — Selection and preview can use the same rule with the feature disabled for customers.

## Phase 3: User Story 1 - Follow up once more (Priority: P1)

**Goal** — Send only eligible follow-ups and retire the call prompt together.

**Independent Test** — Run the [five invoice cases](quickstart.md#day-14-acceptance-cases).
Expect two follow-ups and no call prompts.

- [ ] T004 [P] [US1] Write the second email with the invoice number and latest balance in `folio/reminders/templates/second_reminder.txt`.
- [ ] T005 [P] [US1] Hide the call prompt on activation while retaining customer navigation in `folio/invoices/templates/detail.html`.
- [ ] T006 [P] [US1] Implement the read-only launch preview using the shared eligibility rule in `folio/reminders/management/commands/preview_reminders.py`.
- [ ] T007 [P] [US1] Select local day 14 at 09:00 alongside the existing day-7 schedule in `folio/reminders/schedule.py`.
- [ ] T008 [US1] Recheck eligibility just before reserving the day-14 message and reuse its saved payload on retries in `folio/reminders/worker.py`.

## Phase 4: User Story 2 - Reconcile the two contacts (Priority: P2)

**Goal** — Keep both amounts visible and make each contact identifiable in the CRM.

**Independent Test** — Start with two accepted deliveries. Replay the second
event and verify two contacts with the original amounts.

- [ ] T009 [US2] Render each accepted delivery in chronological order using its saved amount in `folio/invoices/templates/detail.html`.
- [ ] T010 [US2] Exercise the existing dispatcher with events for both sends and a duplicate using the [event example](contracts/reminder-sent.md) and `tests/test_webhooks.py`. Verify two contacts and no extra email.

## Phase 5: Polish & Cross-Cutting Concerns

- [ ] T011 Run the full validation in `specs/002-second-reminder/quickstart.md` including late payment, a lost response and the original day-7 cases.
- [ ] T012 Compare both previews, confirm the first eligible date and enable the schedule and invoice screen together using `folio/reminders/rollout.py`.

## Dependencies & Execution Order

T001–T003 establish the fixture and shared rules. T004–T007 can proceed in
parallel. T008 needs the schedule and email. Story 2 can use saved delivery
fixtures independently, but T009 edits the same template as T005. Complete
both stories before T011. T012 requires a confirmed cutoff.

## Parallel Example: User Story 1

One developer can work on T004 (email) while another works on T005
(invoice screen). Both can use the same seeded invoice.

## Implementation Strategy

Demonstrate the first story with the feature enabled only in the test
environment. Review both histories with the bookkeeper before rollout.
