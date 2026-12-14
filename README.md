# MiniSpec

**Write specs your team can find and recognise across projects.**

MiniSpec is a [single skill](skills/minispec/SKILL.md) for Claude Code, Codex
and other coding agents. It gives your project a shared vocabulary, a home
for specs and a few Markdown conventions. Your team decides when to write
specs, how to review them and where to track the work.

[Install](#installation) · [MiniSpec and OpenSpec](#minispec-and-openspec) · [Browse all three examples](example/)

## What a spec looks like

Suppose you maintain [Folio](example/minispec/), an invoicing app for small
studios. A customer owes €400. What happens if the bookkeeper records the
payment one minute before a reminder goes out?

The [reminder spec](example/minispec/specs/invoice-reminders/spec.md#r2-overdue-reminder)
puts that case right under the rule.

### R2-overdue-reminder

Email the customer when an invoice is 7 days overdue. Include the invoice
number and the [outstanding balance](example/minispec/specs/glossary.md#outstanding-balance)
at send time. Skip paused or paid invoices.

> #### Scenario S2-paid-before-send
>
> The bookkeeper records the final €400 at 08:59 on 10 March. Folio sends
> no reminder at 09:00 and shows no call prompt on 17 March.

## Proposing a change

Today, Folio suggests calling the customer on day 14. The studio wants
a second email instead. Ask your agent to use MiniSpec.

> Propose a second reminder on day 14. Only send it if the first went out.
> Show what happens if the customer pays another €150 between reminders.

The [proposal](example/minispec/specs/changes/second-reminder/spec.md)
adds a condition, changes `R2-overdue-reminder` and removes the call prompt.
In the [partial payment scenario](example/minispec/specs/changes/second-reminder/spec.md#eligibility-on-17-march),
the second email shows €250 while the first entry in the invoice history
still shows €400.

```text
specs/
├── prd.md                       # Product-wide requirements
├── glossary.md
├── contract.md                  # Webhook shared with the studio's CRM
├── architecture/
│   └── messaging.md             # Delivery guarantees across features
├── invoice-reminders/
│   ├── spec.md                  # Current requirements and scenarios
│   ├── design.md                # How retries avoid duplicate emails
│   └── ui.md                    # What the studio sees
├── changes/
│   └── second-reminder/
│       └── spec.md              # Proposed requirements, design and scenarios
└── plans/
    └── second-reminder.md       # Delivery plan
```

A single `spec.md` can hold the whole subject. The agent can split out
sections that are easier to maintain separately and link to them from
`spec.md`. The headings, terminology and IDs stay the same either way.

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
| Changing a rule | Keep its ID. Group amendments under **Added**, **Changed** and **Removed**. | Match the requirement heading. A modified block includes the full rule and its scenarios. |
| Planning | A plan can stand alone, span changes or be reused across environments. | Each change has a task list with trackable checkboxes. |
| Checking specs | The skill asks the agent to check related specs, verify current behaviour against the code and flag discrepancies. | The CLI checks the structure of specs and proposed changes. |
| After implementation | Your team decides when and how to update the reference, including any design decisions worth keeping. | The archive workflow can merge the proposed edits into the current specs and archive the change folder. |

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
set of conventions and templates.

## License

[MIT](LICENSE) © 2026 Frédéric van der Essen
