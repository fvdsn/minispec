# Plan: implementation steps

An ordered, checkable list of steps for one change, written to be executed (by an agent or a person) and ticked off as it goes. A plan is done when every step is checked and its verification passed, or the change is dropped.

Plans exist only under `changes/`. The checkboxes are the progress, and the only record of it: a plan with nothing ticked is a proposal, one with ticked steps is work in progress. The last step of every plan is promotion, which folds the plan into the reference and deletes it. A change that needs steps but no other document can be a folder holding a plan alone: its promotion updates whatever reference the change touched and deletes the folder.

```markdown
# <Title>: plan

<Summary: the change, link to its lead document (prd.md or design.md) if any.>

## Approach
A few lines on the overall strategy and the order of work, when it isn't obvious from the steps.

## Steps
- [ ] **1. <Imperative step name>**
  <What to do, which files or modules.>
  Verify: <command, test, or observable check that proves the step is done>
  Rollback: <how to undo it, where undoing is not just reverting the commit>
- [ ] **2. ...**
- [ ] **N. Promote the change**
  Follow `promoting.md` of the minispec skill.
  Verify: nothing that shipped remains in `specs/changes/<slug>/` (the folder is gone unless an unimplemented remainder stays); reference holds no open question and nothing unimplemented.

## Deviations
- Step 3: <what was done differently than planned, and why>

## Open questions
- [ ] ...
```

Notes:

- Each step leaves the code in a working state and is small enough to review on its own; one step is often one commit.
- Every step has a **Verify** line. A step whose completion cannot be checked is not yet a step.
- A step that changes running systems or data (a migration, a cutover) has a **Rollback** line, and the system works after each such step, usually with old and new side by side. Mark the step after which rolling back is no longer possible as **Point of no return**, and put before it every check that must pass first. Removing the old system is its own step, at the end.
- Reference the requirements or scenarios a step delivers (`R2-due-date-reminder`, `S1-manual-reminder`) so coverage can be traced.
- Tick each step in the same commit that completes it, and record any departure from the plan under **Deviations** instead of silently rewriting earlier steps: the plan stays a truthful log.
- Split a long plan into `plan-1-<slug>.md`, `plan-2-<slug>.md` when its parts can ship independently.
