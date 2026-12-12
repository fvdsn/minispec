# PRD: product requirements

The *what* and *why*, never the *how*. A PRD is done when someone can judge any implementation against it without asking the author.

A PRD is for a change in what users get. A purely technical change (migration, hardening, refactoring) has no PRD: its requirements go in [design.md](design.md), which leads.

```markdown
# <Title>

<Summary: the problem, who has it, and the intended outcome.>

## Context
Why now: the current situation, its cost, evidence (tickets, feedback, numbers).

## Users
Who is affected and what they are trying to get done. One bullet per persona or role.

## Goals
- Outcomes that define success, measurable where possible.

## Non-goals
- Things a reader might expect in scope that are deliberately left out, with the reason. Includes what was considered and given up.

## Requirements
- **R1-<slug>** <The system must ...>
  - Acceptance: <observable condition that proves it, or a scenario ID>
- **R2-<slug>** ...

## Constraints
Hard limits: versions, compatibility, performance, legal, deadlines.

## Open questions
- [ ] ...
```

Notes:

- In reference, a PRD is cut down to summary, users, requirements, non-goals and constraints: the case for building it is history once it is built.
- A requirement states an observable behaviour, not a mechanism: "the user receives a reminder 3 days before the due date", not "a cron runs daily".
- Acceptance criteria may be a one-line condition, a Given/When/Then, or a pointer to a scenario (`S2-manual-reminder`): pick whichever is clearest.
- Group requirements under `###` subheadings when there are more than ten or so; numbers keep running across the groups.
