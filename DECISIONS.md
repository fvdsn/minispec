# MiniSpec design decisions

Updated 15 December 2026

**Someone opening a project for the first time should be able to find a rule,
tell whether it applies today and understand a proposed change without
reading the skill.** Someone adding their first spec should need only one file.

These are the choices behind the [skill](skills/minispec/SKILL.md) and the
trade-offs we accepted.

## What should MiniSpec standardise?

**Set expectations for the documents. Leave the workflow to the team.**
“Implemented changes belong in `current/`” describes what readers can rely on.
“Update the spec in the same commit as the code” dictates how people work.
We kept the first and dropped the second. Teams decide when to write specs,
how to review them and where to track progress.

**Let projects adopt one convention at a time.** Existing project conventions
take precedence. We dropped the setup and migration procedures because
writing one useful spec shouldn't require reorganising an existing repository.

**Recognise MiniSpec from intent and existing practice.** A user request,
project instructions or specs that clearly follow MiniSpec establish where
it applies. An agent can load the skill automatically, and both our
[MiniSpec](example/minispec/specs/) and [Spec Kit](example/speckit/specs/)
examples use a directory called `specs/`. Neither signal alone establishes
adoption. We chose to default to MiniSpec for new specs where conventions
are absent. Requiring a marker file or project instruction would add setup
to the first spec. A code change alone creates no obligation to write one.

**Keep the skill in one file.** Agents already know how
to write requirements and design documents. We kept the choices they would
otherwise make differently across projects. This leaves room for better
writing practices as models improve. Claude Code, Codex and standalone
installations share the same MIT-licensed Markdown skill.

**Compare formats using the same problem.** The [Folio examples](example/)
give MiniSpec, OpenSpec and Spec Kit the same fictional invoice, partial
payment and proposed second reminder. Holding the behaviour constant makes
the differences in how each approach expresses a change easier to see.
We left out application code. The comparison tells us about the documents,
and the effect on implementation quality remains untested.

## What should the directory tree tell a reader?

**Make the distinction between today and the future visible at the root.**
Our first layout mixed implemented features, architecture, a glossary and
`changes/`. Colleagues had to know which entries described working software.
`current/` and `future/` answer that question before anyone opens a file.

**Keep approval independent of location.** We considered `proposed/`, but
an agreed change waiting for implementation belongs alongside a proposal
still under discussion. `future/` covers both. A mandatory status field
could drift from the team's actual decision in an issue or pull request.

**Give plans an independent home.** A migration plan can serve several
environments, span multiple changes or stand alone. Putting it inside one
change tied its lifetime to that change. We kept `plans/` and a light
structure for dependencies, tasks and gates. Teams choose how to group
work, track progress and retain plans.

**Organise by subject.** We tried separate homes for features, components
and shared material. An API can be a feature, an interface used by several
components and an architectural constraint all at once. A named subject
such as `webhooks.md` avoids forcing that classification. A glossary,
contract or architecture decision can stay beside the rules it explains
or grow into a subject of its own.

**Start with a file and grow into a directory.** A first proposal can be
just `specs/future/dark-mode.md`. If it grows, `dark-mode/main.md` becomes
the entry point. The same convention works recursively. We chose `main.md`
because readers unfamiliar with “PRD” still need to know where to start,
and “overview” suggested a summary that would duplicate the details.

**Give each rule one home.** We initially questioned the need for a
project-wide spec. Real projects kept turning up rules shared by several
features. Folio defines how to calculate a balance once in its
[main spec](example/minispec/specs/current/main.md). Each narrower spec
can refer to that rule without maintaining its own copy.

## How much structure earns its place?

**Standardise vocabulary and heading order. Keep sections optional.**
Removing the templates entirely lost the consistency we wanted. Requiring
a file for every aspect made a small feature cumbersome. We restored a
common outline and let authors combine or split sections as needed.
Terms follow the product, code and glossary so readers can search across them.

**Separate guarantees from design choices.** Product and technical rules
both belong under Requirements. We folded Constraints into Requirements
because sending at 09:00 is just as testable as sending on day seven.
Preventing duplicate emails is a guarantee. Reusing the same message ID
on retry is a design decision whose rationale is worth preserving.

**Make scenarios visually distinct.** A requirement and its example looked
too similar as consecutive headings with IDs. A labelled blockquote keeps
a short case beside its rule. A walkthrough can connect several rules, and
a table makes variations easy to compare without repeating the setup.

## What makes a future spec useful?

**Describe one concrete outcome.** A reader should be able to point to a
spec and say what they want implemented. Giving three choices for each of
three decisions leaves 27 possible outcomes. Competing proposals get
separate specs linked as alternatives. Unresolved details go under
**Open questions**. If the product lets customers choose between email
and SMS, that choice is itself one concrete outcome.

**Connect specs through links.** We initially required matching subject
names in `current/` and `future/`. That made competing proposals awkward
and scattered one change across files. The [second reminder](example/minispec/specs/future/second-invoice-reminder.md)
amends the schedule, screen and delivery design in one document. Several
proposals can also refer to the same current rule. The cost is that finding
every proposal affecting a rule may require a search.

**Choose the simplest way to express the change.** The same writing
conventions apply to current and future specs. For a small amendment,
**Added**, **Changed** and **Removed** make the differences easy to spot.
Restating a changed rule in full and explaining a removal helps readers
understand the result. For a redesign, a complete replacement with an
explicit scope can be clearer. A new subject needs no comparison at all.

## Which rules apply when scopes overlap?

**Let scopes accumulate up to the workspace root.** A `specs/` directory
covers its parent and that parent's descendants. The original nearest-folder
rule could hide a project-wide API contract as soon as the frontend added
local specs. Shared rules belong at a common ancestor, local details in
the narrowest relevant scope. Links can cross scopes without extending them.

**Surface conflicts regardless of folder depth.** Displaying euros in the
frontend and sending cents to an API are compatible. Requiring that same
API request to use both euros and cents is a conflict worth surfacing.
Picking a winner by folder depth could hide an error. Explicitly competing
future proposals are allowed to disagree because they describe alternatives.

## How should references survive edits?

**Make IDs optional, readable and searchable.** Agents tended to invent
codes like `K22` that meant little outside the original file. We put a
human title first and a single searchable token such as `R-reminder-time`
alongside it when useful. Existing project and issue IDs keep their form.
The prefixes cover requirements (`R-`), scenarios (`S-`), decisions (`D-`),
tasks (`T-`) and gates (`G-`). We dropped special IDs for screens and
architecture principles. Numbers can convey order, but uniqueness comes
from descriptive names.

**Give each `specs/` directory its own ID namespace.** Per-file IDs
become ambiguous as soon as a spec splits. Repository-wide numbering
requires coordination across unrelated packages. One ID identifies the
same item across `current/`, `future/` and `plans/`. Keep it through edits
and moves. A separate path can identify the scope or version without
embedding a location like `frontend` in the ID.

**Link to files and cite the full ID.** Folio keeps `R-overdue-reminder`
when the proposal adds day 14 to the schedule and changes the title.
Heading anchors change with the title and clutter raw Markdown. We gave up
direct jumps to headings in exchange for shorter links that also work for
table rows. Moving a file still requires updating its links.

## How much protection against drift is enough?

**Keep current specs accurate as work lands.** Move implemented behaviour
into `current/` and leave only the remainder in `future/`. Preserve decisions
that still explain the system and remove obsolete material. This also covers
partial delivery. We dropped the formal promotion procedure and left the
history of replaced rules to version control.

**Surface discrepancies before deciding what to fix.** A mismatch can
mean a bug or an outdated spec. Automatically rewriting either side could
erase intent. The skill prompts agents to check applicable specs when
behaviour changes and to review related rules, scenarios, examples and
links after edits. The team decides how to resolve discrepancies and
where to track bugs.

**Accept some recoverable drift.** The reminder to check specs lives in the
skill description. Projects can adopt it without editing `AGENTS.md` or
`CLAUDE.md`, adding IDs to code, tests or commits, or installing a validator.
Agent judgement can miss things. We want experience on real projects before
adding more rules or bundling examples with the skill.
