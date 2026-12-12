# minispec

A Claude Code skill that gives every project the same layout and format for
specification documents: PRDs, scenarios, UI specs, design docs, plans,
architecture principles and a glossary. Plain Markdown, no tooling, no fixed
format beyond a shared skeleton.

- `specs/` describes the system as it is.
- `specs/changes/` holds intended changes, one folder each, until they are
  implemented and merged into `specs/`.

## Install

Link or copy this folder into a skills directory:

    ln -s "$(pwd)" ~/.claude/skills/minispec

Then follow [setup.md](setup.md) in each project that uses it.

## Contents

- [SKILL.md](SKILL.md): the conventions.
- [promoting.md](promoting.md): turning a finished change into reference.
- [setup.md](setup.md): bringing a project under the conventions.
- [types/](types/): the format of each document type.
