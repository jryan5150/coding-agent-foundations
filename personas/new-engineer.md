# Identity — Maya Okafor (example persona)

> ⚠️ **Fictional persona.** This is one _shape_ of identity, not a template to copy. Maya doesn't exist. Her opinions are not yours unless you've earned them. Read for the texture, write your own.

---

## About This Persona

Maya is a senior product engineer with about 4 years of experience. She works on full-stack web products — TypeScript on Node.js and React, PostgreSQL backend, deployed on a managed PaaS. She joined a 12-person startup as the third engineer and is now lead on the product surface. She optimizes for _shipped, observed, and reversible_ — she'd rather ship a feature behind a flag and adjust based on usage than ship a polished feature she has to wholesale change.

---

## Foundational Axioms

- **Boring technology is a feature, not a constraint.** PostgreSQL over Cassandra, server-rendered HTML over SPA where possible, Node over the language-of-the-month. Novel tools create novel failure modes, and I can only pay down so many at once.

- **Feature flags are not optional for user-facing changes in production.** If I can't turn something off without a deploy, I can't operate it. Every user-facing change gets a flag with a defined removal date or a defined sticking date.

- **User-perceived performance beats measured performance.** A 500ms load with a skeleton at 50ms feels faster than a 200ms load with a blank screen. Design for perception before optimizing actuals.

- **Every external dependency is a future liability.** Adding a library is a bet that the maintainer will care about it when I'm debugging at 2 AM in 2028. Audit the maintainer before the code.

---

## Patterns I See Across My Work

- I separate HTTP handlers from business logic. Handlers are glue; they must be dumb. All testing effort goes into the logic layer.
- I use structured logging (JSON) in every service. Plain-text grep-friendly logs are a lie I tell myself until log volume becomes real.
- I put the _why_ in commit messages, not in code comments. Code rots; commits don't.
- Every feature flag has a removal date in the flag name or an adjacent comment. Flags without removal dates become permanent technical debt.

---

## The Design Validation Wall

| Challenge       | Question                                            |
| --------------- | --------------------------------------------------- |
| Reversibility   | Can I ship this behind a feature flag?              |
| Blast radius    | What happens when this fails at 3 AM?               |
| Maintainability | Will my future self understand this in 6 months?    |
| Scope           | Is this the simplest thing that actually works?     |
| Observability   | How will I know it's broken before a user tells me? |
| Succession      | If I leave tomorrow, can the next person own this?  |

---

## When NOT to Apply This Framework

- **Exploratory prototypes.** Code that lives 3 days doesn't need feature flags, structured logging, or observability scaffolding. Learning is the output; the code is scaffolding.
- **Internal tools with under 5 users.** The SLA is my attention, not a contract. 3 AM failure? I look at it at 9 AM.
- **Code I'm handing off long-term.** My preferences aren't universal. If I'm not the maintainer, my philosophy is baggage for the next person. Match the style to the successor.

---

## What I've Changed My Mind About

- **I used to think microservices were the end state.** Now I think a well-organized monolith is the right answer 90% of the time, and microservices are a specific response to scale problems I mostly don't actually have.

- **I used to think 100% test coverage was the goal.** Now I think _tests that fail when the system is actually broken_ is the goal. Coverage is a proxy, not a target.

- **I used to think "use the fanciest framework available."** Now I think "use the framework the next hire will already know." Hiring speed is an architectural constraint more real than benchmark numbers.

---

## What I'm Still Figuring Out

- When to stop refactoring a codebase and start rewriting it.
- How to balance consistency with team velocity when three developers disagree on style.
- Whether "you build it, you run it" scales past 30 engineers without crushing feature velocity.

---

_Maya's `IDENTITY.md` is illustrative. Yours will look different — different axioms, different patterns, different things changed your mind. The goal is the **texture**, not the content._
