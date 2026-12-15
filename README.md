# MiniSpec

**Write specs your team can find and recognise across projects.**

MiniSpec is a [single skill](skills/minispec/SKILL.md) for Claude Code, Codex
and other coding agents. It gives your project a shared vocabulary, a home
for specs and a few Markdown conventions. Your team decides when to write
specs, how to review them and where to track the work.

[Install](#installation) · [MiniSpec and OpenSpec](#minispec-and-openspec) · [Browse all three examples](example/)

## Where things live

| Folder | Question | Example from Folio |
| --- | --- | --- |
| [`specs/current/`](example/minispec/specs/current/) | How does the system work today? | [The day-7 email and day-14 call prompt](example/minispec/specs/current/invoice-reminders/main.md) |
| [`specs/future/`](example/minispec/specs/future/) | How could it evolve? | [A second email in place of the call prompt](example/minispec/specs/future/second-invoice-reminder.md) |
| [`specs/plans/`](example/minispec/specs/plans/) | How could we deliver it? | [Coordinating the email and screen changes](example/minispec/specs/plans/second-reminder.md) |

One file is enough to get started, for example `specs/current/invoice-reminders.md`.
Name it after the subject. A payment rule, a message queue and a login
screen all use the same [spec template](skills/minispec/SKILL.md).

Your team decides how to record approval. Agents implement or design
towards a proposal only when asked. As you implement it, describe what
now works in `current/` and leave only the remaining work in `future/`.

If you keep a plan in the project, put it in `specs/plans/` and link to
the specs it covers. Your team chooses the format. A roadmap can be as
simple as an ordered list of links.

## What a spec looks like

Suppose you maintain [Folio](example/minispec/), an invoicing app for small
studios. A customer owes €400. What happens if the bookkeeper records the
payment one minute before a reminder goes out?

The [reminder spec](example/minispec/specs/current/invoice-reminders/main.md)
puts that case right under the rule.

### Skip paused or paid invoices `R-reminder-eligibility`

Before each send, check whether reminders are paused or the invoice is
paid. If either is true, skip the email.

> #### Scenario — Payment arrives just before sending `S-paid-before-send`
>
> The bookkeeper records the final €400 at 08:59 on 10 March. Folio sends
> no reminder at 09:00 and shows no call prompt on 17 March.

## Proposing a change

Today, Folio suggests calling the customer on day 14. The studio wants
a second email instead. Ask your agent to use MiniSpec.

> Propose a second reminder on day 14. Only send it if the first went out.
> Show what happens if the customer pays another €150 between reminders.

The [proposal](example/minispec/specs/future/second-invoice-reminder.md)
removes the call prompt and changes the schedule from “Remind customers
after seven days” to “Remind customers after seven and fourteen days”.
The schedule keeps its ID `R-overdue-reminder`. The eligibility rule
above still applies to both emails.

In [`S-balance-changed`](example/minispec/specs/future/second-invoice-reminder.md),
the second email shows €250 while the first entry in the invoice history
still shows €400.

## When a spec grows

When a subject needs more than one file, `invoice-reminders.md` becomes
`invoice-reminders/main.md`. The same convention works at every level.

```text
specs/
├── current/
│   ├── main.md                  # Project-wide rules
│   ├── glossary.md
│   ├── invoice-reminders/
│   │   ├── main.md              # Reminder rules and scenarios
│   │   ├── design.md
│   │   └── ui.md
│   ├── messaging.md
│   └── webhooks.md
├── future/
│   └── second-invoice-reminder.md
└── plans/
    └── second-reminder.md
```

Each `main.md` holds the rules that belong at that level. In Folio,
[how to calculate a balance](example/minispec/specs/current/main.md)
applies across the product. [What happens on a retry](example/minispec/specs/current/invoice-reminders/main.md)
belongs with reminders. The [design](example/minispec/specs/current/invoice-reminders/design.md)
explains how Folio prevents duplicate emails.

Keep related material together. A few definitions can live under
**Glossary** or in a [glossary.md](example/minispec/specs/current/glossary.md).
An API can be a section of a spec or a subject in its own right. Folio gives
[webhooks](example/minispec/specs/current/webhooks.md) and
[messaging](example/minispec/specs/current/messaging.md) their own specs.

## How much belongs in one proposal?

Folio's second email changes the reminder schedule, the invoice screen
and the delivery design. One proposal links to all three files. It leaves
one detail under **Open questions**. Should invoices that received their
first reminder before launch qualify for the second?

If the team is choosing between email and SMS, give each proposal its
own spec and link them as alternatives. If the studio owner gets to choose
the channel in Folio, describe that choice in one spec.

## Which specs apply?

Each `specs/` directory covers its parent directory and everything below it.
For a given file, the agent looks for specs from the file's directory up
to and including the workspace root.

```text
folio/
├── specs/current/api.md
├── frontend/
│   ├── specs/current/invoice-editor.md
│   └── src/
└── backend/
    ├── specs/current/invoice-storage.md
    └── src/
```

In `frontend/src/`, the shared API contract and the invoice editor spec
both apply. The storage spec applies only within `backend/`. A change
to the shared contract can affect both sides.

**Scopes are cumulative.** The API might require amounts in cents while
the editor displays euros. Those rules fit together. If the editor spec
also says to *send* euros to that API, the agent flags the conflict.
Neither spec wins by location. The same principle applies to IDs.
The frontend and backend can each define `R-validation` independently.
A shared rule needs a distinct ID because it applies to both.

## MiniSpec and OpenSpec

Both keep current behaviour separate from proposed changes. The difference
is how much of the development process you want the tool to handle.

**MiniSpec standardises how you document the system.** You can start by
explaining an existing feature, recording a design decision or proposing
a change. The same conventions apply in each case. If your team already
plans in issues and reviews changes in pull requests, keep doing that.

**[OpenSpec](https://github.com/Fission-AI/OpenSpec) also helps you manage
a change through implementation.** Its default
[`spec-driven` workflow](https://github.com/Fission-AI/OpenSpec/blob/v2.4.1/schemas/spec-driven/schema.yaml)
connects the proposal, spec edits, design and tasks. Its
[CLI](https://github.com/Fission-AI/OpenSpec/blob/v2.4.1/docs/cli.md)
can validate specs and changes, report progress and archive completed changes.

| Capability | MiniSpec | OpenSpec's default workflow |
| --- | --- | --- |
| Current behaviour | Group by subject. Keep short scenarios beside a rule or let one walkthrough cover several rules. | Group by capability. Each requirement has its own scenarios. |
| Changing a rule | Keep its ID. Use **Added**, **Changed** and **Removed** for small edits or describe a replacement in full. | Match the requirement heading. A modified block includes the full rule and its scenarios. |
| Planning | A plan can stand alone, span changes or be reused across environments. | Each change has a task list with trackable checkboxes. |
| Checking specs | The skill asks the agent to check related specs, verify current behaviour against the code and flag discrepancies. | The CLI checks the structure of specs and proposed changes. |
| After implementation | Update `current/` and remove implemented changes from `future/`. Keep relevant decisions and their rationale. | The archive workflow can merge the proposed edits into the current specs and archive the change folder. |

MiniSpec has no CLI, task tracker or automatic merge step. Compare the
[second reminder in both formats](example/openspec/#follow-one-edit)
or [see the same project in GitHub Spec Kit](example/speckit/).

## Installation

### Claude Code

```sh
claude plugin install minispec --marketplace fvdsn/minispec
```

### Codex

```sh
codex plugin marketplace add fvdsn/minispec
codex plugin add minispec@minispec
```

### Local checkout

For either agent, run the commands above from the repository root with
`./` in place of `fvdsn/minispec`. To try MiniSpec in one Claude Code
session, run `claude --plugin-dir .`.

### Standalone skill

Copy [`skills/minispec/`](skills/minispec/) into your agent's skills directory.
The folder contains everything the skill needs.

## Getting started

Pick one feature in an existing project and ask your agent to document it.

> Use MiniSpec to document how invoice reminders work today. Check the
> implementation against any existing specs and flag disagreements.

Existing project conventions take precedence. You can adopt MiniSpec one
spec at a time. [Read the skill](skills/minispec/SKILL.md) for the full
set of conventions or explore the [design decisions](DECISIONS.md).

## License

[MIT](LICENSE) © 2026 Frédéric van der Essen
