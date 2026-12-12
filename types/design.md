# Design doc: technical design

The *how*: the technical approach, and why it was chosen over the alternatives. A design doc is done when an implementer could write the plan from it without making an unrecorded design decision.

It plays one of two roles:

- **Beside a PRD** (product change): it shows how the PRD's requirements are met. **Requirements** appears only if the change also has technical requirements the PRD has no place for.
- **Lead document** (purely technical change: migration, hardening, refactoring, infrastructure): there is no PRD. It also states why the change is made and its **Requirements**, and the plan links to it.

Once promoted to reference, it describes the design as built: keep **Alternatives considered** (the why), drop **Risks** that no longer apply.

```markdown
# <Title>: design

<Summary: the approach in a few sentences. Link to prd.md, or when leading, the problem and the intended outcome.>

## Context
The relevant parts of the existing system: modules, models, flows the change touches.
When leading: why the change is needed now, and the current state it starts from.

## Requirements
Technical requirements; always present when leading. Goals in a line or two, then the requirements. Non-goals (what is deliberately left out or was given up, with the reason) follow as their own short list.
- **R1-<slug>** <Target the result must meet: "the WAF handles 20k requests/s with under 5 ms added latency">
  - Acceptance: <measurement, test, or scenario ID that proves it>
- **R2-<slug>** <Invariant, what must not change: "no message is lost or delivered twice during cutover">
- **R3-<slug>** <Constraint on the path: "no downtime", "each phase can be rolled back">

## Approach
The design, organised by whatever fits: components, data model, flows, APIs.
Mermaid for data models (erDiagram), sequences, state machines.

## Alternatives considered
- **<Option>**: <what it is>. Rejected because <reason>.

## Rollout
When the path is the hard part: the phases from current to target state, what runs in parallel during each, how to roll back, and where rolling back stops being possible. The steps themselves go in plan.md.

## Impacts
Only those that apply: migration and upgrade, performance, security and access rights, compatibility, configuration.

## Risks
- <What could go wrong> → <mitigation>.

## Open questions
- [ ] ...
```

Notes:

- Reference requirements by ID where a design choice exists to satisfy one ("batch sending, for `R4-bulk-send`").
- A technical requirement is measurable or checkable: a number, an invariant, a constraint. "Fast" and "secure" are goals, not requirements.
- A change that is both product and technical has both documents, and its `R` numbers run across them.
- At promotion, a leading design doc rarely survives as a file: its outcome is merged into the `design.md` of the components it changed and into `architecture/`, and **Rollout** is dropped. Requirements that still hold (a capacity target, an invariant) move with it.
- A decision here that other features must respect belongs in `architecture/` as a principle; link to it (`architecture/api.md#A2-idempotent-writes`) rather than restating it.
- Stay at the level of structure and contracts. Line-level detail belongs in the code and the plan.
