---
name: minispec
description: >-
  Consult this skill when reading, writing or updating project specifications,
  including requirements, scenarios, interfaces, UI, technical designs,
  architecture decisions, glossaries and plans. When changing behaviour,
  check all applicable specs/ directories up to the workspace root.
---

# MiniSpec

MiniSpec defines how to organise and write specifications. The project
decides when to write them and how to plan, track, review and deliver work.

Choose the simplest representation that makes the intent clear.

## Applicability

Apply MiniSpec when the user requests it, project instructions specify it
or existing specs clearly follow it. Neither loading the skill nor finding
a `specs/` directory establishes that the project uses MiniSpec.

Preserve existing conventions unless asked to change them. For new specs,
use MiniSpec wherever the project has no established convention. A code
change alone does not require a new spec.

## Layout

- `current/` describes implemented behaviour.
- `future/` describes possible changes. Inclusion does not imply approval
  or readiness for implementation.
- `plans/` describes how to carry out work.

Create only the files needed. A single `specs/future/dark-mode.md` is enough.

```text
specs/
  current/
    main.md
    glossary.md
    invoice-reminders/
      main.md
      design.md
      ui.md
    webhooks.md
  future/
    second-invoice-reminder.md
  plans/
    second-reminder.md
```

### Scope

Look for `specs/` from each affected directory up to and including the
workspace root. Where MiniSpec applies, each `specs/` directory covers
its parent's entire subtree.

Scopes are cumulative. Local rules may extend or refine broader rules.
If applicable rules conflict, flag both. Neither takes precedence by location.

Use the narrowest established scope that covers the subject. Place shared
rules in a common ancestor. Links may cross scopes in either direction
without changing where a rule applies.

## Specifications

### Files

Organise `current/` and `future/` by subject. The same conventions apply
to both, even when their directory structures differ.

- Use `<subject>.md` for a single file and `<subject>/main.md` for a
  multi-file spec. Use kebab-case names. Nest subjects as needed.
- Each `main.md` holds the rules for its level. For example, `current/main.md`
  holds rules for the entire scope.
- Keep sections together or extract them into files named after the section,
  such as `design.md` or `ui.md`. Link them from `main.md`. A section may
  also become a subject in its own right, such as `webhooks.md`.

### Structure

State each fact once. Use the project's glossary and the names found in
the product and code.

Follow the title with a short summary linking to related specs. Status and
date are optional.

Omit inapplicable sections. Keep the remaining headings in the order shown.
Adjust heading depth and add sections as needed. Keep **Open questions** last.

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

- **Glossary** — List terms alphabetically, one heading per term. Distinguish
  related terms. A separate glossary uses `glossary.md`.
- **Requirements** — State verifiable rules, including constraints and
  technical guarantees.
- **Scenarios** — Place short cases under their rule in a labelled blockquote.
  Give walkthroughs their own headings and cite the requirements they cover.
  Variations may share a table with **Scenario**, **Expected** and an optional
  **ID** column.
- **Interfaces** — State guarantees for consumers. Use **Scope**, **Structure**,
  **Behaviour**, **Errors** and **Compatibility** as needed. Link to authoritative
  schemas.
- **UI** — Describe navigation, then each screen's layout, states and interactions.
- **Design** — Explain technical choices, rationale and exceptions. Include
  diagrams where useful.

```markdown
### Remind customers after seven days `R-overdue-reminder`

Email the customer when an invoice is seven days overdue and still unpaid.

> #### Scenario — Payment arrives just before sending `S-paid-before-send`
>
> The bookkeeper records the final payment at 08:59. No reminder goes out at 09:00.
```

## Future specifications

Describe one concrete outcome per spec. Record unresolved details under
**Open questions**. Give competing proposals separate specs and link them
as alternatives. Choices the product offers users belong in the same spec.

A proposal may affect several subjects. Link to each current spec it changes.

- **New subject** — Describe the intended behaviour directly.
- **Amendment** — Describe only the changes. Omitted rules remain in effect.
  Use **Added**, **Changed** and **Removed** where useful. Restate changed
  requirements in full and explain removals.
- **Replacement** — Identify the scope being replaced and describe the
  intended state in full within that scope.

## Plans

A plan may stand alone, cover several subjects or apply to multiple
environments. Use `plans/<slug>.md` for a single file or `plans/<slug>/plan.md`
for a plan with supporting files. Link to related specs and plans.

```markdown
# <Title>: plan

## Overview
## Dependencies
## Tasks
## Gates
```

- **Overview** — Summarise the delivery strategy.
- **Dependencies** — Identify what can proceed in parallel and what must wait.
- **Tasks** — State each task's scope. Add prerequisites and completion
  criteria where useful. Reuse existing issue IDs. List tasks in a checklist
  or under the project's own headings, which may replace **Tasks**.
- **Gates** — State each condition and what it blocks. Link to relevant
  procedures and trackers.

## Identifiers and references

### Format

IDs are optional. Place a stable, searchable ID after the human-readable
title. Preserve existing project and external IDs.

For new IDs, combine a type prefix with a descriptive kebab-case slug.
Use `R-` for requirements, `S-` for scenarios, `D-` for decisions, `T-` for tasks
and `G-` for gates. Resolve collisions with clearer slugs. Include numbers
only when meaningful, as in `T1-stop-workers` and `T2-drain-queue`.

### Identity

Each `specs/` directory has its own ID namespace. Check new IDs across
`current/`, `future/` and `plans/`. Each ID denotes one logical item.
Keep it through revisions, renames and moves, including when a proposal
amends a current rule.

### References

Use relative Markdown links to files without heading anchors. Cite IDs in
full in documents and agent responses. Within a file, use `R-overdue-reminder`.
Across files, link to the relevant version, as in
``[`R-overdue-reminder`](../current/invoice-reminders/main.md)``.
If an ID is ambiguous, give the workspace-relative file path alongside it.

## Consistency

- Verify `current/` against the implementation. Report discrepancies without
  assuming which is correct.
- As changes are implemented, update `current/` and remove the implemented
  parts from `future/`. Preserve relevant decisions and rationale. Drop
  obsolete material.
- When editing a spec, check affected scenarios, examples and related specs,
  including narrower scopes. Preserve terminology and repair references.
  Flag contradictions between rules intended to apply together.
