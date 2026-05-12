# Personas — Worked Examples of Filled Identity Files

> Four fictional developers, each with a different shape of building philosophy. Plus a fifth file (`ai-augmented.md`) that's a discovery prompt for when none of the four fit you.

---

## How to Use the Personas

- **As conversation starters, not templates.** Read them to see how _different shapes of identity_ look on the page. Your identity won't look like any of them.
- **Pick parts that resonate. Discard parts that don't.** A persona that feels 70% right is gold — keep the 70%, write the other 30% yourself.
- **Don't copy wholesale.** A copy-pasted persona is a lie you'll catch yourself defending in a code review six months from now. The point of the personas is to _show that identity can have shape_ — not to give you a shape to wear.

---

## The Five Files

| Persona                                              | Shape they have                                                                                                                   | Read this one if…                                                                                         |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [`new-engineer.md`](new-engineer.md)                 | Mid-experience (2-3 years), full-stack web, opinionated about _boring choices_ and feature flags                                  | You're building product software for users; "boring technology" sounds appealing                          |
| [`side-project-builder.md`](side-project-builder.md) | Day job + side projects; opinionated about _shipping vs. perfecting_ and reversible mistakes                                      | You build for fun on top of work; cycle time matters more than purity                                     |
| [`career-switcher.md`](career-switcher.md)           | Learning to code recently; opinionated about _what they don't know yet_ and asking better questions                               | You're early in the coding journey; some axioms above feel premature                                      |
| [`domain-expert-coder.md`](domain-expert-coder.md)   | Subject-matter expert who codes occasionally; opinionated about _domain truth over code elegance_                                 | You're not primarily a developer; your code serves a thing you know deeply                                |
| [`ai-augmented.md`](ai-augmented.md)                 | **Not a persona — a prompt.** Use this when none of the four shapes above fits you, and you want help discovering your own shape. | The four above feel wrong, off, or partial — and you'd rather find your shape by dialogue than by copying |

---

## What Each Persona File Contains

Each (other than `ai-augmented.md`) is structured like a real `IDENTITY.md`:

- **Foundational Axioms** — 3-4 convictions about building software
- **Patterns I See Across My Work** — recurring habits the persona has noticed in their own systems
- **The Design Validation Wall** — questions they bounce architecture against
- **When NOT to Apply This Framework** — scope limits (the most important section, usually)
- **What I've Changed My Mind About** — abandoned convictions

A "filled" identity file at this level of completeness usually takes someone _months_ to write honestly. The personas show what one _looks like_ when filled in — not what yours should look like on day one.

---

## A Warning About Jordan Chen (and Personas in General)

The advanced [`claude-harness-starter`](https://github.com/jryan5150/claude-harness-starter) ships a single fictional persona named Jordan Chen. People copy Jordan wholesale, get burned, then realize identity files can't be copy-pasted. This repo ships four personas plus one discovery prompt specifically to **break the impulse to copy**. Plurality is the point. No persona here is canonical.

If you find yourself thinking _"these are all close but none of them fit"_ — that's the right response. Use `ai-augmented.md` to find your shape.

---

## After You've Drafted Your Identity File

Bring it back to [`exercises/03-first-rule-and-identity.md`](../exercises/03-first-rule-and-identity.md) for the "Part 3 — The Identity Glimpse" walkthrough. The exercise expects you to write **one axiom**, not a full file. **The personas are not a target.** They show shape; one honest axiom is the goal.
