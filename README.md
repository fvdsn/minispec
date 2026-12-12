# MiniSpec

Shared conventions for software specifications in Claude Code, Codex and other
coding agents. One [skill](skills/minispec/SKILL.md), plain Markdown, no
runtime dependencies.

MiniSpec gives requirements, designs and plans predictable filenames, locations
and headings across repositories. Your team decides when to write specs and
how to plan, track and deliver the work.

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

## Usage

Ask your agent to use MiniSpec in an existing or new project.

> Use MiniSpec to document how invoice reminders work today. Write a separate
> proposal for a second reminder after 14 days.

```text
specs/
├── invoice-reminders/
│   └── prd.md                  # Current behaviour
└── changes/
    └── second-reminder/
        └── prd.md              # Proposed behaviour
```

The same requirement ID connects the proposal to the original rule.

**`specs/invoice-reminders/prd.md`**

```markdown
## Requirements

- **R2-overdue-reminder** Email the customer when an invoice is 7 days overdue.
```

**`specs/changes/second-reminder/prd.md`**

```markdown
## Requirements

### Changed

- **R2-overdue-reminder** Email the customer when an invoice is 7 days overdue
  and again at 14 days if it remains unpaid.
```

## Conventions

| Location | Contents |
| --- | --- |
| `specs/<subject>/` | Current requirements, scenarios, UI specs and technical designs |
| `specs/architecture/` | Shared architectural principles and their rationale |
| `specs/glossary.md` | Project terminology |
| `specs/changes/<change>/` | Proposals and work in progress |
| `specs/plans/` | Standalone or reusable plans that can span multiple changes |

Use only the documents you need. Existing project conventions take precedence,
so you can start with one spec without reorganising the repository.

MiniSpec uses stable IDs for cross-references and groups requirement amendments
under **Added**, **Changed** and **Removed**. It also prompts the agent to check
related specs when behaviour changes and flag discrepancies with the code.

See [SKILL.md](skills/minispec/SKILL.md) for all templates and conventions.

## License

[MIT](LICENSE) © 2026 Frédéric van der Essen
