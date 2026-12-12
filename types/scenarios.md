# Scenarios: walkthroughs

Concrete walkthroughs of an actor going through the system, step by step: a user achieving a goal, and equally an operator, another system, an attacker, or a failure. They make requirements tangible, expose gaps, and double as acceptance and test scripts. A scenario set is done when every requirement of the lead document with observable behaviour is exercised by at least one scenario.

```markdown
# <Title>: scenarios

<Summary: which feature or change, which actors, link to the lead document (prd.md or design.md).>

## S1-<slug>: <Short goal-oriented name>

**Actor**: <role, system, or event>  ·  **Goal**: <what they want, or what must hold>  ·  **Covers**: R1-<slug>, R3-<slug>

**Starting point**: <relevant state of the world: data, configuration, where the user is>

1. <Actor does ...>
   → <System responds ...>
2. ...

**Outcome**: <state of the world at the end, what the actor has achieved>

**Variations**
- *At step 2, if <condition>*: <what happens instead>
- *Error*: <failure case and how the system reacts>

## S2-<slug>: ...

## Open questions
- [ ] ...
```

Notes:

- Scenarios are mostly a drafting tool. At promotion, keep only those that document a non-obvious journey or serve as acceptance scripts.
- The default shape is a numbered narrative: action, then `→` system response. It reads naturally and maps to a test step by step.
- Use Given/When/Then instead when a scenario is a single precise rule rather than a journey (a computation, a permission check). Mix both in the same file freely.
- For a technical change, the scenarios worth writing are the ones that go wrong: "a broker dies during cutover", "a client replays a request", "traffic triples". State the expected response with its measure ("no message lost, consumers resume within 1 min").
- Use real-looking data (names, amounts, dates) rather than placeholders: it surfaces edge cases.
- Keep each scenario on its happy path; branch off in **Variations** rather than writing near-duplicate scenarios.
