# Setting up a project

Brings a project under these conventions: a new one, or one whose existing spec documents predate them. Setup is done when the `CLAUDE.md` pointer is in place and every existing spec document sits in exactly one of reference, `changes/`, or the bin.

## The CLAUDE.md pointer

The skill loads when the work is about specs. This line makes code changes reach them too. Add it to the `CLAUDE.md` nearest each `specs/` folder:

```markdown
## Specs

`specs/` describes this software as it is; `specs/changes/` holds intended changes that are not implemented yet. Follow the `minispec` skill for both. Before changing behaviour, search `specs/` for the names you touch; when your work alters what a reference spec states, update that spec in the same commit, small fixes included.
```

## New project

Create `specs/changes/` and add the pointer. Create `glossary.md` when the first domain term needs defining, and the other folders as their first document arrives.

## Existing spec documents

Sort what exists, one document at a time, by checking each against the code. The code decides, never the document's own claims about its status.

1. **Inventory.** List every spec-like document in the project (specs, PRDs, plans, design notes, ADRs, TODO files with design content) and group them by feature.

2. **Classify each feature's content** by reading the code it describes:
   - *Implemented and still true* → reference.
   - *Not implemented* (ideas, pending revisions, "not done yet" notes, open questions) → a change.
   - *Implemented differently* → reference, rewritten to what the code does; the original intent becomes a change only if it is still wanted.
   - *Obsolete* (abandoned ideas, finished plans, superseded versions) → delete. Git keeps it.

   A document that mixes several of these is split along those lines.

3. **Write the reference** for each feature in `specs/<slug>/`, pruned as in step 3 of [promoting.md](promoting.md), in the type formats. Assign named IDs to the requirements, scenarios and screens that are kept.

4. **Write the changes** in `specs/changes/<slug>/`. One that alters an implemented feature states only the delta and links to the reference feature.

5. **Extract the glossary.** Collect the domain terms the documents define or use inconsistently into `specs/glossary.md`; where two documents disagree on a term, the code's usage settles it.

6. **Extract the principles.** Architectural decisions that span features, existing ADRs included, become principles in `specs/architecture/`, grouped by topic. Keep only what is in force: where a later decision replaced an earlier one, write the current rule and its reason, and drop the superseded one.

7. **Remove the originals** and add the pointer.

Ask the user before deleting content whose status the code cannot settle; park it under `changes/` meanwhile.
