# Promoting a change

Turns a change into reference, in the same commit or pull request that finishes its implementation. Promotion is the last step of every plan. It is done when nothing that shipped remains under `changes/` (the change folder is gone, or holds only an unimplemented remainder) and every statement that moved into reference is true of the code.

1. **Confirm it shipped.** Every plan step is ticked with its verification passed, and every open question is answered in the body. Anything not implemented stays behind: cut it from the documents being promoted and leave it in the change folder (renamed for what remains if needed), so only the implemented part moves on.

2. **Fold the plan.** Move each entry of the plan's **Deviations** into `design.md` where it changes the design, then delete `plan.md`. Git keeps it.

3. **Prune to what the code cannot say.** Every document kept in reference must stay true forever, so keep only what earns that:

   | Document | Keep | Drop |
   |---|---|---|
   | `prd.md` | summary, users, requirements, non-goals, constraints | the "why now" context and evidence, goals |
   | `design.md` | approach, alternatives considered, impacts that still constrain, requirements that still hold (when it led) | context describing the old system, rollout, risks that did not materialise |
   | `scenarios.md` | scenarios that document a non-obvious journey or serve as acceptance scripts | the file, when the tests and the UI already tell the story |
   | `ui.md` | navigation and behaviour rules the screens do not make evident | wireframes of screens that now exist; the file, when nothing else is left |
   | `glossary.md`, `architecture/` | (merged in step 5) | |

   Remove every `## Open questions` section.

4. **Reword as fact.** What remains describes the system as built: present tense, the behaviour actually implemented where it differs from what was planned.

5. **Move it.**
   - *New feature*: `git mv specs/changes/<slug> specs/<slug>`.
   - *New component*: the same, when a technical change created a part of the system that deserves its own folder.
   - *Technical change to existing parts* (migration, hardening, refactoring): an amendment, even when large. Its outcome goes into the `design.md` of the components it changed and into `architecture/`; no reference folder is named after the change.
   - *Amendment to a reference feature or component*: apply its delta headings to the reference documents, then delete the change folder. **Added**: append the item (next free number if its number is taken). **Changed**: rewrite the item in place under its ID, without the "(Was: …)" note. **Removed**: delete the item. The headings themselves do not reach reference.
   - Merge the change's `glossary.md` entries into `specs/glossary.md`, keeping alphabetical order, and delete the change's copy.
   - Merge the change's `architecture/` files into `specs/architecture/` the same way: rewrite changed principles in place, add new ones to the file that owns their scope, delete those that no longer apply. Put the reason for each change in the commit message.

6. **Repair references.** Search `specs/` for every ID that changed or was removed, and for paths into `changes/<slug>`, and update each hit. Every ID cited in reference resolves to an existing item.
