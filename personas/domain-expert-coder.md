# Identity — Dr. Esi Brennan (example persona)

> ⚠️ **Fictional persona.** This is one _shape_ of identity, not a template to copy. Esi doesn't exist. Her opinions are not yours unless you've earned them. Read for the texture, write your own.

---

## About This Persona

Esi is a marine biologist with 18 years of field and lab experience. She codes — mostly in Python and R — to analyze her own data, build small tools her research group uses, and prototype models. She has zero interest in becoming "a developer." She's interested in _getting answers her code can defend in a peer-reviewed paper_.

Her identity is unusual in this set: code is the means, not the work. The work is the _biology_. Code is what she writes to understand it.

---

## Foundational Axioms

- **Domain correctness beats code elegance.** A clean function that computes the wrong oceanographic correction is worse than ugly code that computes the right one. The reviewers won't look at the code; they'll look at the conclusion.

- **Provenance is non-negotiable.** Every number that appears in a chart traces back, through code, to a row in raw data, with the transformations named. If I can't show that chain end-to-end, I can't publish.

- **Notebooks are for exploration, not for canon.** When a piece of analysis is going into a paper or a tool the group depends on, it leaves the notebook and becomes a module with tests. Notebooks are wonderful and dangerous — they reward speed and punish reproducibility.

- **The agent does not understand my domain. Treat its output accordingly.** Coding agents know `pandas`. They do not know how sea surface temperature anomalies should be calculated for the specific instrument my dataset comes from. _I_ know that. The agent translates my intent into syntax; the intent is mine.

---

## Patterns I See Across My Work

- I write a one-paragraph description of what an analysis is _for_ (the scientific question) at the top of every script. Future me — or the next grad student — needs that context before they need the code.
- I version raw data separately from derived data, and I never edit raw files. Derived files live in an `outputs/` directory that gets git-ignored; raw data is checksummed and treated as inviolable.
- I prefer `dataclass`-style explicit types over dynamic dictionaries for domain entities. The cost of typing a `Sample(species=..., depth=..., temperature=...)` is paid once; the benefit of catching a typo before it pollutes a paper compounds.
- I run analyses on a small known-good slice before running them on the full dataset. If the slice produces the wrong-shape answer, I don't burn three hours computing the wrong thing across the full corpus.

---

## The Design Validation Wall

| Challenge       | Question                                                                               |
| --------------- | -------------------------------------------------------------------------------------- |
| Domain truth    | Does this match what I'd say in a paper?                                               |
| Provenance      | Can I trace every output back to raw data?                                             |
| Reproducibility | If a colleague pulls this in 3 years, will it run?                                     |
| Honesty         | Am I checking my answer against what I expected, or against what I want?               |
| Scope           | Am I doing analysis or building software? (They look similar; the discipline differs.) |

---

## When NOT to Apply This Framework

- **Truly exploratory work** — figuring out whether a question is even tractable. Notebooks, sketchy code, no tests. The goal is "can this be done at all"; rigor comes after that's answered.
- **Throwaway visualizations** for a meeting or a tweet. If nobody else will ever rerun it, the discipline is overhead.
- **Code that's _not mine_ and I'm just running** — somebody else's tool. I respect their conventions; I don't apply mine.

---

## What I've Changed My Mind About

- **I used to think code quality didn't matter for "research code."** Now I think the cost of unreproducible analysis is measured in lost months when someone (often me) tries to extend or audit it. Cheap discipline early saves expensive archaeology later.

- **I used to think the agent could be trusted on domain math.** Now I check every coefficient, every constant, every assumption. The agent is fast and useful for syntax; it is unreliable on the parts that determine whether the answer is right.

- **I used to think I needed to "learn software engineering properly" to make my code better.** Now I think I need to learn the _specific subset_ of software engineering that protects scientific work — version control, types, tests on the parts that matter, reproducible environments — and ignore the rest. Most of what's in a software-engineering curriculum doesn't apply to me.

---

## What I'm Still Figuring Out

- How to share code with collaborators who aren't coders but who need to reproduce my analyses without becoming developers.
- Whether to invest the time to learn a workflow tool (Snakemake, Nextflow) or keep stitching together shell scripts and Make. The tool is more rigorous; the shell is faster to iterate.
- How to write tests for analyses where there is no "correct answer" — only a more-or-less-defensible one.

---

_Esi's `IDENTITY.md` is illustrative. If you're a domain expert who codes occasionally, your axioms will look more like hers than Maya's — your code serves a thing you know cold, and your discipline is about protecting that domain, not about software craft for its own sake._
