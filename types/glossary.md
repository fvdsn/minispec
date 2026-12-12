# Glossary: domain vocabulary

The single place where each domain concept is defined, in the sense of domain-driven design's *ubiquitous language*: one word per concept, one concept per word, the same in conversation, specs, and code. It records what the code cannot say: what a concept means, where it stops, and what it must not be confused with. A glossary is done when no domain term in the specs or the code needs to be explained by its author.

One `glossary.md` per `specs/` folder, covering the same code. It is reference: every term in it exists in the code. A change that introduces or alters a term carries its own `glossary.md` holding only those entries, merged on promotion.

```markdown
# Glossary

<Summary: the domain covered, in a sentence or two.>

## Contract
A signed agreement between the bank and one customer that fixes the terms of one product. <One to three sentences: what it is, in business terms.>

- **Not**: an *Offer* (unsigned), an *Account* (what a contract opens).
- **Rules**: belongs to exactly one customer; never deleted, only terminated.
- **In code**: `bank.contract`
- **Avoid**: agreement, deal

## Offer
...
```

Notes:

- Entries are `##` headings in alphabetical order, the term capitalised as it is written elsewhere. Only the definition is required; add **Not**, **Rules**, **In code**, **Avoid** when they say something.
- **Not** is the most valuable line: it draws the boundary with the neighbouring concepts a reader would confuse it with.
- **Rules** holds the invariants that are true by definition of the concept. Behaviour that could change with a feature belongs in that feature's PRD.
- Include a term when its meaning here is narrower than, or different from, the everyday word, or when two people could reasonably understand it differently. Skip generic technical vocabulary.
- A concept that needs a different meaning gets a different term (*Framework contract*), never a second meaning on the existing one. Changing a definition is a change to the system: it goes through `changes/` like any other.
