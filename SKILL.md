---
name: minispec
description: "Minispec — shared layout and format for specification documents: PRD, scenarios, UI specs, design docs (including purely technical changes such as migrations, hardening, refactoring), plans, architecture principles (ADRs), glossary. Use when writing, updating, or reading any of them."
---

# Minispec

House conventions for specification documents, so every project organises them the same way. The goal is coherence, not ceremony: the templates give a shared **skeleton** (where things live, what comes first, how documents link), and the content inside each section stays free-form. Drop a section that has nothing to say; add one the subject needs.

If the project already has its own spec conventions (an existing `docs/adr/`, a template in the repo), follow those and use this skill only to fill the gaps.

## Document types

| Type | Answers | File | Format |
|---|---|---|---|
| PRD | What problem, for whom, what must be true when done (product changes) | `prd.md` | [types/prd.md](types/prd.md) |
| Scenarios | How a user, an operator or another system goes through it, step by step | `scenarios.md` | [types/scenarios.md](types/scenarios.md) |
| UI spec | What the screens look like and how they behave | `ui.md` | [types/ui.md](types/ui.md) |
| Design doc | How it is built technically, and why this way; leads a purely technical change | `design.md` | [types/design.md](types/design.md) |
| Plan | The ordered steps to make one change | `plan.md` | [types/plan.md](types/plan.md) |
| Architecture | The principles all features respect, by topic (replaces an ADR log) | `architecture/<topic>.md` | [types/architecture.md](types/architecture.md) |
| Glossary | What each domain concept means, and what it does not | `glossary.md` | [types/glossary.md](types/glossary.md) |

Read the format file of a type before writing or restructuring that type of document. A change rarely needs all of them: a small one may be a plan alone; a large product change is PRD → scenarios/UI → design → plan.

Every change has one **lead document**, which states its goals and requirements and which the others link to:

- **Product change** (users see different behaviour): `prd.md` leads.
- **Purely technical change** (migration, hardening, refactoring, infrastructure): `design.md` leads and carries the technical requirements itself. No PRD is written for it.
- A change that is both has both: the PRD holds what users see, the design doc the technical requirements.

A project with no `specs/` folder yet, or with spec documents that predate this layout, is set up first: see [setup.md](setup.md).

## Layout

```
specs/
  glossary.md                    domain vocabulary, shared by all features
  invoice-reminders/             reference: a feature, implemented, true to the code
    prd.md
    scenarios.md
    ui.md
    design.md
  event-bus/                     reference: a technical component
    design.md
  architecture/                  principles in force, one file per topic
    api.md
    data-model.md
  changes/
    reminder-escalation/         a change: intended, not (fully) implemented yet
      prd.md
      plan.md
      glossary.md                only the terms this change adds or alters
      architecture/
        api.md                   only the principles this change adds or alters
    pubsub-to-kafka/             a purely technical change, led by its design doc
      design.md
      plan.md
```

- A `specs/` folder covers the directory that contains it: the repository root for a single piece of software, each package or addon root when a repository holds several. For a given file, the nearest `specs/` going up the tree applies. A feature or change spanning several packages goes in the `specs/` of their closest common parent.
- One folder per subject, named with a kebab-case slug. In reference the subject is a part of the system: a feature, or a technical component (the event bus, the deployment, the edge layer). Under `changes/` it is a change, named for the feature it adds or for what it does (`pubsub-to-kafka`). `architecture` and `changes` are reserved names.
- Decisions scoped to one feature stay in its `design.md`; one that other features must respect becomes a principle in `architecture/`.

## Reference and changes

The folder says whether something is implemented. There is no status field to keep in sync.

- **Reference** (`specs/<feature>/`, `specs/architecture/`, `specs/glossary.md`) describes the system **as it is**. Everything in it is implemented and can be trusted when reading the code. It holds no ideas, no TODOs, no "not implemented yet" notes, no open questions.
- **Changes** (`specs/changes/`) describe what is **intended**: proposals, features under revision, work in progress. Nothing in a change folder can be assumed to exist in the code.

How far along a change is shows in its plan's checkboxes, because ticking them is part of the work:

| State | How it shows |
|---|---|
| Proposed | no `plan.md`, or one with no step ticked |
| In progress | `plan.md` with some steps ticked |
| Done | promoted: the folder is gone from `changes/` |

`grep -rl -- '- \[x\]' specs/changes` lists the changes in progress. Whether a proposal is agreed is settled where it is reviewed (the pull request that adds it, a ticket), not recorded in the files.

Rules that keep the two apart:

- **Small changes skip `changes/`.** A bug fix, a tweak, anything that fits one commit or pull request and needs no decision agreed beforehand is made directly: change the code, and in the same commit update whatever reference it makes untrue. No folder, no plan, no promotion.
- **Everything else starts in `changes/`**, including a change to an already implemented feature or component. Open a folder when the work spans several commits, needs a plan, or holds a decision someone should review before it is built. Such a change is its own folder describing the delta, and links to the reference folders it amends in its summary.
- **Promote on completion.** In the same commit or pull request that finishes the implementation, the change leaves `changes/`: a new feature or component becomes its own reference folder; an amendment is merged into the reference documents it changes and the change folder is deleted. A technical change is usually an amendment: reference describes the system, never the change that produced it. Promotion prunes the documents down to what the code cannot say. Follow [promoting.md](promoting.md) every time.
- **Merge by rewriting, not appending.** When an amendment changes an existing item, edit that item in place so the reference states only the current rule; it keeps its ID when the subject is the same. Search the feature's documents for each changed ID and update whatever depends on it. The previous rule lives in git; a reason worth remembering goes in `design.md` (alternatives considered) or beside the principle in `architecture/`.
- **Split a partial delivery.** When only part of a change ships, promote that part and leave the rest in `changes/`. A document is never half reference, half intention.
- **Reference changes only with the code.** Edit a reference document in the same commit that alters the behaviour it describes (a bug fix, a promotion). A thought about its future is a new folder in `changes/`.
- A reference feature or component that is removed from the code has its folder deleted in the same commit.

## Shared structure

- **Title and summary first.** An H1, then two to four sentences that let a reader decide whether to read on: what this is, why it exists, and links to the documents it depends on or amends. No frontmatter: status is the folder, dates are in git.
- **Open questions last**, under `changes/` only: `## Open questions`, a checklist of what is undecided. Resolve an item by moving the answer into the body and deleting the line.
- **Delta headings** in a change that amends reference. Its documents hold only what differs, sorted under three headings wherever items are listed (requirements, scenarios, screens, principles, glossary terms):

  ```markdown
  ## Requirements

  ### Added
  - **R5-collector-activity** 30 days after the due date, a task is created for the collector.

  ### Changed
  - **R2-overdue-reminder** The customer receives a reminder 7 and 14 days after the due date.
    (Was: one reminder, at 7 days.)

  ### Removed
  - **R1-due-date-reminder** Customers find it pushy.
  ```

  **Changed** restates the whole item under its existing ID; **Removed** gives the ID and the reason. Omit an empty heading. A change that creates a new feature or component has nothing to differ from and lists its items flat.
- **Named IDs** for items other documents point at: a type letter, a number, and a short slug that says what the item is about.

  | Item | ID | Example |
  |---|---|---|
  | Requirement | `R<n>-<slug>` | `R12-database-constraints` |
  | Scenario | `S<n>-<slug>` | `S2-manual-reminder` |
  | Screen | `U<n>-<slug>` | `U1-invoice-form` |
  | Principle | `A<n>-<slug>` | `A3-queue-outgoing-mail` |

  The slug is one to three words. Always write the ID in full, slug included, so a reference is readable without looking it up. Numbers run per folder, and per file for principles. An ID is fixed once written. An item considered and then given up while the change is being written is deleted, and every reference to it repaired; when the decision is worth keeping, it becomes a line under **Non-goals** ("No SMS reminders: no provider"). A freed number may be used again: the slug is what tells an old reference from a new item. From another feature, reference it as `invoice-reminders/prd.md#R12-database-constraints`.

## Writing

- Written for both a human reviewer and an agent implementing it: lists and tables over prose, one idea per bullet, concrete examples over abstractions.
- **Link, don't restate.** Each fact lives in one document (requirements in the lead document, rationale in the design doc or the architecture principles); others reference it by ID.
- Diagrams as text so they diff: Mermaid for flows, sequences, state machines and data models; ASCII in a code block for wireframes.
- **Use glossary terms exactly.** Read `glossary.md` before writing a spec or naming a concept in code. Use each term with its defined meaning and no synonym; a new concept gets a new term, defined in the change's `glossary.md`.
- Name things with the vocabulary of the codebase and the product (model names, module paths, menu labels): searching `specs/` for a name from the code is how the spec behind that code is found. Tests and commit messages may cite an ID (`S2-manual-reminder`) where it helps; the code itself carries no spec references.
