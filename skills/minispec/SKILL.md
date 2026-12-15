---
name: minispec
description: >-
  Consult this skill when reading, writing or updating project specifications,
  including requirements, scenarios, interfaces, UI, technical designs,
  architecture decisions and glossaries. Use it to place plans alongside
  specs. When changing behaviour, check all applicable specs/ directories
  up to the workspace root.
---

# MiniSpec

MiniSpec gives specifications a familiar structure across projects.
Readers should be able to find a rule and tell whether it applies today.

The project decides when to write specs and how to plan, track, review
and deliver work. Use the simplest form that makes the intent clear.

## Applicability

Use MiniSpec when requested by the user, specified by the project or
evident from existing specs. Loading the skill or finding a `specs/`
directory alone doesn't establish that MiniSpec applies.

Preserve existing conventions unless asked to change them. When writing
new specs, use MiniSpec wherever the project has no established convention.
A code change alone doesn't require a new spec.

## Layout

| Directory | Question it answers | Example |
| --- | --- | --- |
| `current/` | What does the system do today? | Keep backups for 30 days. |
| `future/` | What could change? | Keep a monthly backup for one year. |
| `plans/` | How could we deliver it? | Roll out the new policy across environments. |

**One file is enough to start**, for example `specs/future/dark-mode.md`.

A larger project might look like this.

```text
specs/
  current/
    main.md
    glossary.md
    search/
      main.md
      design.md
      ui.md
    webhooks.md
  future/
    saved-searches.md
  plans/
    index-migration.md
```

### Scope

Each `specs/` directory covers its parent's subtree. Look for applicable
specs from each affected directory up to and including the workspace root.

**Scopes are cumulative.** For a change in `frontend/src/`, both
`frontend/specs/` and the workspace's top-level `specs/` apply. Linking
to a backend spec doesn't extend its scope to the frontend.

Use the narrowest established scope that covers the subject. Put shared
rules in a common ancestor. Local rules can extend or refine them.

For example, the frontend can display euros while a shared API requires
amounts in cents. If the frontend spec says to *send* euros to that API,
flag the conflict. Neither rule takes precedence by location. An exception
to a shared rule belongs in the shared rule itself.

## Specifications

### Files

Organise `current/` and `future/` by subject. Both follow the same
conventions, but their paths can differ. Use kebab-case names.

When `search.md` needs several files, move it to `search/main.md`.
Extract sections into files such as `ui.md` and `design.md` and link to
them from `main.md`. The same pattern works at any depth.

Each `main.md` holds the rules for its level. A project-wide rule belongs
in `current/main.md`. A rule specific to search belongs in
`current/search/main.md`. State each fact once and link to it elsewhere.

A section can become a subject of its own. An API described under
**Interfaces** can grow into a separate `api.md`.

### Structure

Follow the title with a short summary linking to related specs. Use the
terms people will find in the project's glossary, product and code.
Status and date are optional.

A small spec may need only one section.

```markdown
# Dark mode

Readers can choose a colour scheme for the app.

## Requirements

- Follow the device's colour scheme until the reader chooses one.
- Remember the reader's choice across sessions.
```

Use the headings you need in the order shown. Adjust heading depth and
add sections as needed. Put **Open questions** last.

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

**Requirements** state verifiable rules, including constraints and
technical guarantees. Separate rules that can reasonably change
independently, such as backup frequency and retention.

**Design** explains technical choices, rationale and exceptions, with
diagrams where useful. Preventing duplicate orders on retry is a
requirement. Reusing a request ID to recognise retries is a design choice.

**Scenarios** can sit directly under a rule in a labelled blockquote.

```markdown
### Release expired reservations `R-reservation-expiry`

Release a reserved seat after ten minutes unless payment has completed.

> #### Scenario — Payment just before expiry `S-last-minute-payment`
>
> A customer reserves a seat at 14:00 and pays at 14:09.
> At 14:10 the seat remains booked.
```

Give a walkthrough its own heading and cite the requirements it covers.
Variations can share a table with **Scenario**, **Expected** and an
optional **ID** column.

- **Glossary** — Give each term a heading in alphabetical order. Distinguish
  related terms. Use `glossary.md` for a separate glossary.
- **Interfaces** — Describe guarantees for consumers and link to authoritative
  schemas. Use **Scope**, **Structure**, **Behaviour**, **Errors** and
  **Compatibility** where relevant.
- **UI** — Describe navigation, then each screen's layout, states and interactions.

## Future specifications

A proposal in `future/` may still be under discussion. Implement or
design towards a future specification only when asked to.

**Describe one concrete outcome per spec.** A reader should be able to
tell what to implement even when some details remain under **Open questions**.

If the team is choosing between email and SMS, write two proposals and
link them as alternatives. If users will choose their preferred channel
in the product, describe that feature in one spec.

A proposal may affect several subjects. Link to each current spec it changes.

- **New subject** — Describe the intended behaviour directly.
- **Amendment** — Describe only the changes. Omitted rules remain in effect.
  Use **Added**, **Changed** and **Removed** where useful. Restate changed
  requirements in full and explain removals.
- **Replacement** — Identify the scope being replaced and describe the
  intended state in full within that scope.

## Plans

A plan describes how to achieve an outcome. It can stand alone, cover
several specifications or be reused across environments.

Use `specs/plans/<slug>.md` for a single file or `specs/plans/<slug>/main.md`
when the plan spans several files.

Keep delivery order, task dependencies and execution instructions in the plan.
Link to the relevant specifications instead of repeating their requirements.
The project decides how to structure plans, identify tasks and track progress.

## Identifiers and references

### Format

Spec IDs are optional. Use them for items people will search for or cite.
Put the human-readable title first and the ID alongside it. Preserve
existing project and external IDs.

For new IDs, combine a type prefix with a descriptive kebab-case slug.

| Item | Example |
| --- | --- |
| Requirement | `R-reservation-expiry` |
| Scenario | `S-last-minute-payment` |
| Decision | `D-cache-invalidation` |

Resolve collisions with clearer names. Use numbers only when they carry
meaning, such as the order of scenarios in a sequence.

### Identity

An ID denotes one logical item wherever scopes overlap. Keep it through
revisions, renames and moves. A proposal that amends a requirement uses
the same ID as the current rule.

Before assigning a new ID, search the workspace for the exact ID. Check
definitions in `current/` and `future/` in the same scope and in all
ancestor and descendant scopes.

Frontend and backend specs can each define `R-validation` independently.
A project-wide rule needs a different ID because it applies to both.

### References

Use relative Markdown links to files without heading anchors. Cite IDs
in full in documents and agent responses. Within a file, use
`R-reservation-expiry`. Across files, link to the relevant version, as in
``[`R-reservation-expiry`](../current/reservations.md)``.
If an ID is ambiguous, give the workspace-relative file path alongside it.

## Consistency

Verify `current/` against the implementation. A discrepancy could indicate
a bug or an outdated spec. Flag it without assuming which side to fix.

As changes are implemented, update `current/` and remove the implemented
parts from `future/`. Keep relevant decisions and rationale. Drop obsolete
material.

When editing a spec, check related rules, scenarios and examples, including
those in narrower scopes. Preserve terminology, repair references and flag
contradictions between rules meant to apply together.

- **When a requirement changes**, search for its ID or wording in related
  specs, including outstanding proposals and plans. Flag assumptions that
  may have gone stale. A proposal written to extend retention from 30 to
  60 days would shorten it if the current rule has since changed to 90.
- **When moving, renaming or deleting a spec**, search for its old filename,
  repair references and verify the links resolve.
