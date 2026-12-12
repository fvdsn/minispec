# Architecture: principles

The rules the whole codebase follows, as they stand today: one file per topic, each stating the principles in force for its scope. It takes the place of an ADR log. A principles file is done when a newcomer could check any piece of code against it, and understand why each rule holds, without asking anyone.

Files live in `specs/architecture/<topic>.md` (`api.md`, `data-model.md`, `security.md`). They are reference like every other spec: they state only what is currently true. A decision that changes a principle is made by editing that principle in place; the record of the decision is the commit, whose message says what changed and why. When someone asks for "an ADR", this is what they get: a change to one of these files.

Each file owns a scope, and scopes do not overlap, so any question has exactly one file that answers it.

```markdown
# <Topic>: architecture

<Summary: the scope. Which code and which questions this file rules on, and what it leaves to a neighbouring file.>

## A1-<slug>: <Principle as a short imperative: "Send outgoing mail through queue jobs">

<The rule in one to three sentences, precise enough to check code against.>

- **Why**: the forces behind it: the problem it solves, the constraint it answers.
- **Rejected**: <alternative>, because <reason>.
- **Exceptions**: <where it does not apply, and what applies instead>.

## A2-<slug>: ...
```

Notes:

- Title each principle with the rule, not the topic: "Lock imports with PostgreSQL advisory locks", not "Import locking".
- **Why** is required: a rule without its reason gets broken or cargo-culted. **Rejected** lists only the alternatives someone would plausibly propose again; **Exceptions** only real ones.
- Before adding a principle, find the file whose scope covers it. Create a new file only for a scope no file owns, and state in both summaries where the border runs. When two files turn out to rule on the same point, move the rule to one of them.
- A principle that no longer applies is deleted, and one that changes is rewritten; neither is kept as history.
- A decision that binds a single feature stays in that feature's `design.md`. It becomes a principle when other features must respect it.
- A change that adds or alters principles carries `architecture/<topic>.md` holding only those principles, with the reasoning for the change in its summary. They are merged into `specs/architecture/` on promotion.
