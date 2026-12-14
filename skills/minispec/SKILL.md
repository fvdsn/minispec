---
name: minispec
description: >-
  Use MiniSpec when reading, writing or updating project specs, including requirements,
  scenarios, UI specs, interface contracts, technical designs, plans, architecture decisions and glossaries.
  When changing behaviour, check all applicable specs/ directories up to
  the workspace root.
---

# MiniSpec

MiniSpec defines how to organise and write specifications. The project decides when to write them and how to plan, track, review and deliver work.

Use the simplest representation that makes the intent clear. Follow the project's existing conventions and use MiniSpec to fill the gaps.

## Scope

A `specs/` directory covers its parent directory and the entire subtree. Look for `specs/` from each affected directory up to and including the workspace root.

Scopes are cumulative. Local specs may extend or refine broader rules. If two applicable specs contradict each other, flag both rules. Neither takes precedence by location.

Write a spec in the narrowest established scope that covers its subject. Put shared rules and interfaces in a common ancestor and link to them from narrower scopes.

## Layout

- **`current/`** — How does the system work today? Describe implemented behaviour.
- **`future/`** — How could it evolve? Proposals here may still be under discussion. Don't infer approval or readiness from their location.
- **`plans/`** — How could the work be carried out? Plans can stand alone, span subjects or be reused across environments.

Use the same conventions in `current/` and `future/`. Name each spec after what it describes. Paths needn't match. A single file such as `specs/future/dark-mode.md` is enough to start.

```text
specs/
  current/
    main.md
    glossary.md
    invoice-reminders/
      main.md
      design.md
      ui.md
    messaging.md
    webhooks.md
  future/
    second-invoice-reminder.md
  plans/
    second-reminder.md
```

## Organising a spec

- Put subjects directly under `current/` or `future/` using kebab-case names. Nest narrower subjects under their parent when useful.
- When a subject needs several files, move `<subject>.md` to `<subject>/main.md`. This works at any depth. The file and folder forms can differ between `current/` and `future/`.
- `main.md` holds the rules that belong at its level. Use `current/main.md` for rules across that scope and `current/invoice-reminders/main.md` for reminder rules. Avoid repeating child specs.
- Keep sections together or extract them into files named after the section, such as `design.md`, `scenarios.md` or `ui.md`. Link them from `main.md`. Preserve terminology and IDs when moving content and update links.
- A section can become a subject in its own right. For example, describe webhooks under **Interfaces** or give them a `webhooks.md` spec and link to it from the subjects that use it.

## Describing the future

Describe one concrete outcome per spec. A reader should be able to tell what to implement even when some details remain under **Open questions**.

One spec can change several subjects. Link to each current spec it amends or replaces and make clear what still applies.

Give competing proposals separate specs and link them as alternatives. Options the product itself offers users belong together.

- **Amendment** — Describe only what changes. Everything else still applies. Use **Added**, **Changed** and **Removed** where useful. Restate changed requirements in full and explain removals.
- **Replacement** — State what the new spec replaces and describe the intended state in full within that scope.
- **New subject** — Describe it directly.

## Writing conventions

- Follow the title with a short summary linking to related specs. Status and date metadata are optional. Put unresolved questions last under `## Open questions`.
- Use the project's glossary and the names people will find in the product and code.
- State each fact once. Link to files using relative paths without heading anchors. Links can cross scopes in any direction without extending the scope of a rule.

## Identifiers

IDs are optional. Use them when an item benefits from a stable, searchable reference. Put the human-readable title first and the ID alongside it.

```markdown
### Remind customers after seven days `R-overdue-reminder`

Email the customer when an invoice is seven days overdue and still unpaid.

> #### Scenario — Payment arrives just before sending `S-paid-before-send`
>
> The bookkeeper records the final payment at 08:59. No reminder goes out at 09:00.
```

- For new IDs, use a type prefix and a descriptive kebab-case slug. Use `R-` for requirements, `S-` for scenarios, `D-` for decisions, `T-` for tasks and `G-` for gates. Respect existing project and external IDs.
- Add a number after the prefix letter only when it conveys meaning, such as execution order (`T1-stop-workers`, `T2-drain-queue`). Resolve collisions with clearer slugs.
- Each `specs/` directory is an independent namespace. Check new IDs across its `current/`, `future/` and `plans/`. An ID always denotes one logical item. Keep it when the item is revised, renamed or moved, including when a future spec amends a current rule.
- Use the full ID in documents and agent responses. Within a file, write `R-overdue-reminder`. Across files, link to the relevant version, e.g. ``[`R-overdue-reminder`](../current/invoice-reminders/main.md)``. Where a bare ID is ambiguous, give its workspace-relative file path alongside it.

## Consistency

- As changes are implemented, update `current/` and remove the implemented parts from `future/`. Keep relevant decisions and their rationale. Drop obsolete material.
- Verify `current/` against the implementation. If they disagree, surface the discrepancy without assuming which is correct.
- When editing a spec, check affected scenarios, examples and related specs, including narrower scopes. Keep references accurate and flag contradictions between rules meant to apply together.

## Specification template

Choose only the headings you need, in this relative order. Adjust heading depth and add sections as needed.

```markdown
# <Subject>

## Context
## Users
## Goals
## Non-goals
## Glossary
## Requirements
## Scenarios
## Interfaces
## UI
## Design
## Alternatives considered
## Risks
## Open questions
```

- **Glossary** defines terms where they apply. Give each term a heading in alphabetical order and distinguish similar terms. Extract it to `glossary.md` when useful.
- **Requirements** describe what must hold in verifiable terms, including constraints and technical guarantees. **Design** explains the choices, rationale and exceptions, with diagrams where useful. Preventing duplicate emails is a requirement. Reusing a message ID on retry is a design choice.
- **Scenarios** can sit beside a rule or cover several rules. Put a short inline scenario in a blockquote with a labelled heading. Give a walkthrough its own heading and cite the requirements it covers. Related cases can use a table with `Scenario`, `Expected` and an optional `ID` column.
- **Interfaces** describe guarantees for consumers. Use **Scope**, **Structure**, **Behaviour**, **Errors** and **Compatibility** as needed. Link to authoritative schemas.
- **UI** covers navigation, then each screen's layout, states and interactions.

## Plans

Use `plans/<slug>.md` or `plans/<slug>/plan.md` for a plan with supporting files. Link to related specs and plans.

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
