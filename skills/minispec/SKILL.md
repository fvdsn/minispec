---
name: minispec
description: >-
  Use MiniSpec when reading, writing or updating project specs, including PRDs,
  scenarios, UI specs, interface contracts, technical designs, plans, architecture decisions and glossaries.
  When changing behaviour in a project with a specs/ directory, use MiniSpec
  to check which existing specs the change affects.
---

# MiniSpec

MiniSpec defines how to organise and write specifications. The project decides when to write them and how to plan, track, review and deliver work.

Follow the project's existing conventions and use MiniSpec to fill the gaps. Create only the documents the work needs.

## Layout

```text
specs/
  prd.md                      # product-wide requirements
  contract.md                 # shared interfaces
  glossary.md
  architecture/
    api.md
  invoice-reminders/          # feature
    prd.md
    scenarios.md
    ui.md
    design.md
  event-bus/                  # technical component
    design.md
  changes/
    reminder-escalation/      # proposed change to invoice reminders
      prd.md
    pubsub-to-kafka/          # proposed technical change
      design.md
  plans/
    reminder-escalation.md    # plan for one change
    messaging-migration/      # plan with supporting documents
      plan.md
      cutover-runbook.md
      procedures/
```

Use kebab-case slugs. Reserve `architecture/`, `changes/` and `plans/` at the root of `specs/`.

Place `specs/` at the project or package root. The nearest enclosing project or package with a `specs/` folder applies. For work spanning packages, use their closest common parent.

- **Reference** describes the system as implemented. Put product-wide specs directly in `specs/`. Use `specs/<slug>/` per feature or component, `specs/architecture/` for shared principles and `specs/glossary.md` for domain terms.
- **Changes** describe intended modifications, one per `specs/changes/<slug>/`. They may be only partially implemented.
- **Plans** describe how to carry out work. Use `specs/plans/<slug>.md`, or `specs/plans/<slug>/plan.md` when the plan needs supporting files. Match the change slug when the plan covers a single change.

For large specs, keep the standard file as the entry point and link to details in a matching subfolder, e.g. `design.md` and `design/database.md`. Keep supporting material alongside the relevant document or link to it where it already lives. Follow project conventions for specialised documents such as runbooks.

## Shared format

- Follow the title with a short summary linking to related specs. Status and date metadata are optional. In changes and plans, put unresolved questions last under `## Open questions`.
- Make requirements verifiable, with acceptance criteria or a scenario reference where useful.
- Use the project's glossary and the names people will find in the product and code.
- State each fact in one place. Link to the owning document elsewhere and use the full ID when citing an item.
- Give requirements (`R2-overdue-reminder`), scenarios (`S1-manual-reminder`), screens (`U1-invoice-form`) and principles (`A3-queue-mail`) stable IDs. Number each kind within its folder, or within its topic file for principles. Keep the ID when revising an item.

## Consistency

- When editing a spec, check related specs for inconsistencies introduced by the change.
- When updating reference documents, verify them against the implementation.
- If a spec's description of current behaviour conflicts with the implementation, flag the discrepancy without assuming which is correct.

## Document templates

Use the heading names and order below. Replace placeholders, omit sections that don't apply and add others as needed. The content and subheadings within each section are free-form.

### `prd.md`

Put product requirements here. Goals describe success, non-goals clarify scope and constraints capture hard limits.

```markdown
# <Title>

## Context
## Users
## Goals
## Non-goals
## Requirements
## Constraints
```

### `design.md`

Keep technical requirements and feature-specific decisions here. A purely technical change needs no PRD.

```markdown
# <Title>: design

## Context
## Requirements
## Approach
## Alternatives considered
## Impacts
## Rollout
## Risks
```

### `scenarios.md`

Give each walkthrough its own section. For short cases, group related rows under a topic heading with columns `ID`, `Scenario` and `Expected`. Link the requirements covered.

```markdown
# <Title>: scenarios

## S<n>-<slug>: <Goal>
```

### `ui.md`

Describe how users move between screens, then give each screen its own section for layout, states and interactions.

```markdown
# <Title>: UI

## Navigation
## U<n>-<slug>: <Screen name>
```

### `contract.md`

Describe the interface and guarantees consumers rely on. Link to authoritative schemas or interface documentation instead of duplicating them.

```markdown
# <Interface>: contract

## Scope
## Structure
## Behaviour
## Constraints
## Errors
## Compatibility
```

### `plans/<slug>.md` or `plans/<slug>/plan.md`

Plans are independent of changes. A plan can stand alone, coordinate several changes or be reused across environments. Link to the specs and other plans it depends on.

```markdown
# <Title>: plan

## Overview
## Dependencies
## Tasks
## Gates
```

- Summarise the delivery strategy in **Overview**. Use **Dependencies** to show what can start in parallel and what must wait.
- **Tasks** can be a checklist or a set of named groups. If the project groups work by phase, component or workstream, those headings may replace `## Tasks`.
- Describe each task's scope, adding prerequisites and completion criteria where useful. Reuse existing issue IDs when available.
- For each gate, state the condition that must hold and what it blocks. Link to procedures and trackers where relevant.

### `architecture/<topic>.md`

Give each current principle that other features must respect its own section. Include the rationale and any exceptions.

```markdown
# <Topic>: architecture

## A<n>-<slug>: <Rule>
```

### `glossary.md`

Give each term its own section in alphabetical order. Define it and distinguish it from similar terms.

```markdown
# Glossary

## <Term>
```

## Amending existing specs

Link to the reference being amended and describe only what changes. For amendments to product or technical requirements, group entries under **Added**, **Changed** and **Removed**. Omit empty groups. For a new feature or component, list requirements directly.

```markdown
## Requirements

### Added
- **R5-collector-task** Create a task for the collector when an invoice is 30 days overdue.

### Changed
- **R2-overdue-reminder** Email the customer 7 days after the due date and again at 14 days if the invoice remains unpaid.

### Removed
- **R1-due-date-reminder** Customers found the due-date email intrusive.
```

Give additions IDs unused in the reference being amended. For changes, restate the complete requirement under its existing ID. For removals, give the ID and reason.

If a change affects shared terms or principles, put the affected entries in `glossary.md` or `architecture/<topic>.md` inside the change folder.

## Reference documents

State current behaviour directly, without amendment headings, change history or pending work. Preserve lasting requirements, decisions and rationale, especially what the code cannot explain. Keep links and ID references valid when revising documents.
