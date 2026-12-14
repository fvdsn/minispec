# MiniSpec design decisions

Updated 15 December 2026

**Someone opening a project for the first time should be able to find a rule,
tell whether it applies today and understand a proposed change without
reading the skill.** Someone adding their first spec should need only one file.

MiniSpec began on 11 December 2026 as a local Claude Code skill called
`specs`. An agent could write a good spec every time and still make readers
learn a new layout with every project. On 12 December we moved the
[original skill](https://github.com/fvdsn/minispec/tree/924b8b1b1f377a42836d8fd9b4188c55bf32e6ba)
into its own repository to share it across projects. We named the
[skill](skills/minispec/SKILL.md) `minispec` and kept `specs/` as the
directory name in each project.

## What should MiniSpec standardise?

**Set expectations for the documents. Leave the workflow to the team.**
“Implemented changes belong in `current/`” describes what readers can rely on.
“Update the spec in the same commit as the code” dictates how people work.
We kept the first and dropped the second. Teams decide when to write specs,
how to review them and where to track progress.

**Let projects adopt one convention at a time.** Existing project conventions
take precedence. We dropped the setup and migration procedures because
writing one useful spec shouldn't require reorganising an existing repository.

**Keep small edits small.** We first exempted fixes that fit in a single
commit or pull request from the proposal and promotion process. Even that
exception tied the documentation to how a team divides its work. A team
can correct a rule directly in `current/` when the behaviour changes,
without first creating a proposal or a plan.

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
We kept implemented rules and proposals under version control together.
Over time, planned behaviour crept into reference documents and implemented
rules stayed in drafts. Giving pending changes their own directory helped,
but colleagues still had to know which other entries described working
software. Naming both sides `current/` and `future/` made the distinction
visible before anyone opened a file.

**Keep approval and progress independent of location.** An approved migration
already under way made `drafts/` misleading. We renamed it `changes/` and
later chose `future/` over `proposed/` for the same reason. We rejected
`in-progress/` because starting or pausing work would require moving files
just to keep their status accurate. We also dropped the convention that
plan checkboxes determine status. Teams can keep decisions and progress
where they already review and track work.

**Give plans an independent home.** A migration plan can serve several
environments, span multiple changes or stand alone. The original template
ended every plan with a step that merged the change into the reference
docs and deleted the plan. That would discard the runbook after the first
environment. We gave plans their own `plans/` directory and a light structure
for dependencies, tasks and gates. Teams choose how to group work, track
progress and retain plans.

**Organise by subject.** Grouping files by document type would scatter a
feature's requirements, scenarios and screen layouts. Numbering feature
folders by creation order added little once old features changed, and two
branches could claim the same number. We kept descriptive names.

We also tried separate homes for features, components and shared material.
An API can be a feature, an interface used by several components and an
architectural constraint all at once. A named subject
such as `webhooks.md` avoids forcing that classification. A glossary,
contract or architecture decision can stay beside the rules it explains
or grow into a subject of its own.

**Start with a file and grow into a directory.** A first proposal can be
just `specs/future/dark-mode.md`. If it grows, `dark-mode/main.md` becomes
the entry point. The same convention works recursively. We chose `main.md`
because readers unfamiliar with “PRD” still need to know where to start.

**Give each rule one home.** We dropped an early proposal for `overview.md`
because its contents overlapped the README and individual specs. It was
unclear which edits would require updating it. The case for a project-wide
`main.md` came later, when real projects kept turning up rules shared by several
features. Folio defines how to calculate a balance once in its
[main spec](example/minispec/specs/current/main.md). Each narrower spec
can refer to that rule without maintaining its own copy.

## How much structure earns its place?

**Standardise vocabulary and heading order. Keep sections optional.**
Removing the templates entirely lost the consistency we wanted. Requiring
a file for every aspect made a small feature cumbersome. We restored a
common outline and let authors combine or split sections as needed.
Terms follow the product, code and glossary so readers can search across them.

**Keep metadata optional.** An early draft required `title`, `status`,
`updated` and `related` in every spec's frontmatter. The heading and summary
already carry the title and links. Version control records edits. A separate
status field could drift from the decision in a ticket or pull request.

**Define where a domain term stops.** A model named `Contract` tells you
little about whether an unsigned offer counts as one. A glossary earns its
place when it settles that kind of ambiguity. In Folio, a queued email
doesn't count as a [sent reminder](example/minispec/specs/current/glossary.md).
That distinction determines whether the customer can receive a second email.

**Make room for purely technical work.** A message broker migration can
require uninterrupted service and zero message loss without changing a
single screen. We first let a design document lead such changes in place
of a product requirements document. A common spec outline removed the
need to pick a lead document, especially when a change affects both the
infrastructure and the user experience.

**Separate guarantees from design choices.** Product and technical rules
both belong under Requirements. We folded Constraints into Requirements
because sending at 09:00 is just as testable as sending on day seven.
Preventing duplicate emails is a guarantee. Reusing the same message ID
on retry is a design decision whose rationale is worth preserving.

**Let the case determine the scenario format.** Given/When/Then works for
a single condition. A numbered walkthrough can be easier to follow across
several days and actors. A broker failing during a migration is as useful a
starting point as a person clicking a button. We left the wording open.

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

**Distinguish a removal from an idea we dropped.** In an early reminder
example, two crossed-out lines meant different things. The team wanted to
stop sending an existing email and had decided against building SMS.
Only the email required a change to the running system. That example
convinced us to borrow explicit change headings from OpenSpec. **Removed**
identifies behaviour to retire. **Non-goals** can explain why SMS is out
of scope if the reason is still useful.

## Which rules apply when scopes overlap?

**Let scopes accumulate up to the workspace root.** A `specs/` directory
covers its parent and that parent's descendants. The original nearest-folder
rule could hide a project-wide API contract as soon as the frontend added
local specs. Shared rules belong at a common ancestor, local details in
the narrowest relevant scope. Links can cross scopes without extending them.

**Use placement and shared names to find the relevant specs.** Directory
scope narrows the search. Names from the code and product, such as a
module name or a menu label, help locate the rule. We considered a mapping
from source files to specs and citations from requirements to individual
tests. Both would need maintenance whenever files or tests move, and a
passing test might cover only part of the rule. Projects can add those
links where they help.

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

**Rewrite the current rule in place.** Our first example was a button
changing from blue to red. Appending a second instruction is easy for the
author, but every reader then has to reconstruct which colour applies.
Once the button is red, the current spec says red. Version control keeps
the old rule.

**Keep current specs accurate through partial delivery.** An early check
required the proposal directory to disappear at the end of a plan. That
would lose any work still outstanding. We dropped the formal promotion
procedure and kept the useful check. Implemented behaviour belongs in
`current/` and only the remainder belongs in `future/`.

**Update architectural principles in place too.** We initially made an
exception for architecture decision records. A numbered log would keep
old entries and point readers to later decisions that superseded them.
Anyone reading just one entry could follow an obsolete rule. We chose to
state the principle in force, its scope and the reasoning that still
matters. The commit that changes the principle records the transition.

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

One risk surfaced in review when we allowed several proposals to amend the
same rule. If one changes the send time and another restates the old time
while adding a second email, implementing the latter could undo the first.
Stable IDs make the overlap searchable. They give no guarantee that anyone
will catch it.
