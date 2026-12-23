---
name: domain-modeling
description: Build and sharpen a repo's domain language and decision records. Challenge fuzzy terms, keep GLOSSARY.md, and write or supersede ADRs in docs/adr. Use when a term is new, fuzzy or contested, when editing GLOSSARY.md, or when a decision may deserve an ADR.
---

# Domain modeling

The active discipline of changing the model: challenging terms, inventing edge cases, and writing the language and
decisions down the moment they settle. Reading `GLOSSARY.md` for vocabulary is a habit every task has; this skill is
for when the model changes, for example while grilling a plan that introduces or bends domain words.

## Where each fact goes

| Fact                                          | Home                                         |
| --------------------------------------------- | -------------------------------------------- |
| What a domain word means                      | `GLOSSARY.md` at the repo root               |
| What the product does (observable behavior)   | tests, and the issue or PR that changed it   |
| A technical decision that outlives the change | `docs/adr/NNNN-slug.md`                      |
| Where code goes, conventions                  | the repo's `AGENTS.md` and the docs it links |

Nothing goes in two homes. A glossary entry never describes implementation.

## During the session

- **Challenge against the glossary.** When the user's word conflicts with `GLOSSARY.md`, say so at once: "The glossary
  defines _User_ as X, but you mean Y. Which is it?"
- **Sharpen fuzzy words.** Propose one canonical term for a vague or overloaded one: "Do you mean the person signed
  in, or the owner of the data? Those differ."
- **Test with scenarios.** Invent concrete cases that force the boundary between two concepts to be stated.
- **Cross-check the code.** When the user describes how something works, check the code and tests. Surface
  contradictions with the file.
- Ask through the interactive questions tool, following `grilling`.

## GLOSSARY.md

- One root file, created only when the first domain term is settled. No placeholder.
- Group terms under subheadings named after the product areas (for example `## Identity`).
- Be opinionated: pick one word, list the others under `_Avoid_`.
- One or two sentences per term. Define what it is, not what it does.
- Only words specific to this domain. General programming terms (timeout, error, layer) never go in.

## ADRs

- **Write one** for a one-way door: a table's shape, a public route, a persisted format, a dependency with lock-in, a
  hosting or storage choice. Design that matters only to the current change stays in its PR.
- **Shape:** the repo's `docs/adr/0000-template.md` if it has one; otherwise Context, Decision, Consequences, and a
  "Revisit if" line. A page at most.
- **Numbering:** the next free number; `ls docs/adr` is the index.
- **Superseding:** never edit an accepted decision. Write a new record that says what it replaces, and mark the old
  one `superseded by NNNN`.
- **Contradictions:** a change that contradicts an accepted record says so in its PR and carries the superseding ADR.
