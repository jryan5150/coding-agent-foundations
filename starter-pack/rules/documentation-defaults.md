# Documentation Defaults

_Applies to: all documentation produced as part of writing code._

## Why this rule exists

Most coding agents write too much documentation (docstrings that paraphrase function names, comments that describe what the next line does) and too little of the kind that survives (the _why_ behind decisions). This rule pushes toward the documentation that compounds in value and away from the kind that rots.

## What this rule means in practice

- **Default to writing no comments.** A comment is only worth writing when the _why_ is non-obvious: a hidden constraint, a subtle invariant, a workaround for a specific bug, behavior that would surprise a reader.
- **Never explain WHAT the code does** when the code already does that. `// increment counter` above `counter++` is noise.
- **Put the why in commit messages**, not in code comments. Code shows what; commits show why; comments rot because nobody updates them.
- **README is for humans**, not for agents. If you have a project context file (`AGENTS.md` / `CLAUDE.md` / `GEMINI.md`), agent-directed content goes there, not in README.
- **One short docstring is fine.** A 5-paragraph docstring at the top of every function is noise that will drift from the implementation.

## What this rule does NOT mean

- It doesn't mean code can never have comments. Constraints, invariants, and surprises deserve them.
- It doesn't mean READMEs are optional. Public-facing code without a README is hostile.
- It doesn't mean skipping API documentation. If your function is part of a public API, document the contract — types, errors, edge cases.

## When to deviate

- **Library / framework code** where users depend on documented contracts: write more documentation, not less. Public APIs are different.
- **Regulated domains** (medical devices, aerospace, finance) with documentation-as-compliance requirements: follow the compliance standard, not this rule.
- **Pedagogical code** (tutorials, examples, learning material): comments are the point.

## How to make it yours

- Specify which doc format your stack expects (Google-style docstrings, JSDoc, etc.) so the agent doesn't pick one.
- Add a rule about what _must_ be documented (database schema decisions, retry behavior, rate limits, etc.) versus what should be skipped.
- If you maintain an architecture decision log, add a pointer.

When you edit, add a comment at the top noting what you changed and why.
