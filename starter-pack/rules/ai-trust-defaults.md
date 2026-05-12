# AI Trust Defaults

_Applies to: every output from a coding agent that you act on._

## Why this rule exists

Coding agents hallucinate — they generate fluent, confident output that's sometimes wrong in ways that look right at a glance. The wrongness is easiest to miss when the agent sounds most certain. This rule pushes verification toward the moments where it pays off and away from over-skepticism that would slow everything down.

## What this rule means in practice

- **Trust the agent more on patterns it has seen many times** (idiomatic React, standard SQL queries, common Python idioms) — and less on novel territory (your specific business logic, recent library APIs, unusual configuration).
- **Always verify imports.** A fluent-sounding import line is a common hallucination shape — the package may not exist, or may not export what the agent thinks it exports. `npm info <pkg>` (or equivalent) takes 5 seconds and catches it.
- **Verify any specific number, URL, or fact the agent cites.** Function signatures, configuration values, library options, deprecation dates. The model's training data is bounded in time and incomplete.
- **Treat "Simply…" and "Just…" as red flags.** When the agent says "you can just do X" for something that sounds non-trivial, double-check. Oversimplification is one of the more common error shapes.
- **For security-adjacent code, never trust the first output.** Auth flows, secret handling, input validation — verify against official docs even if the code looks correct.
- **Tier your verification by risk.** Tier 1 (auth, payments, data integrity): full human review. Tier 2 (business logic, API integrations): spot-check + run tests. Tier 3 (formatting, docs, boilerplate): tests pass + quick scan.

## What this rule does NOT mean

- It doesn't mean second-guessing every line. That's slower than not using the agent at all.
- It doesn't mean treating the agent as adversarial. Most of its output is correct; the rule is about catching the _kind_ of errors it makes, not bulk skepticism.
- It doesn't mean Tier 3 outputs get _no_ discipline. They still need test-passing and quick scanning — they just don't need security review.

## When to deviate

- **Throwaway code where being wrong costs nothing**: skip the verification, ship, learn.
- **Code in a domain you know cold**: your own judgment is the verification.
- **Pair-programming-style sessions** where you're directing line by line and reviewing as the agent writes: the live review IS the verification.

## How to make it yours

- Add domain-specific verification rules. (Your codebase has a specific way to do X — the agent often gets it wrong; document the right pattern here.)
- Add a "claim vs reality" practice if you've been bitten by hallucinated facts: when the agent claims something exists, the first action is `grep`/`find` for it.
- Add a "tone" rule if you're tired of softening. (Examples: "Don't preface answers with 'Great question!' / Don't end answers with 'Let me know if you'd like…' / Be direct.")

When you edit, add a comment at the top noting what you changed and why.

---

## A Note on Confidence

The agent's confidence is not evidence. Some of the most wrong outputs are also the most confident-sounding. **Calibrate your trust to the underlying material, not to the agent's tone.** If you can't independently verify a claim and the cost of being wrong is non-trivial, the right move is to ask the agent for its source, then check the source — not to trust the agent's confidence as a substitute.
