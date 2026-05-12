# Exercise 03 — Your First Rule, and an Identity Glimpse

> **First month milestone.** Run this after you've sat with the seeds from exercise 02 for a week or two. Thirty minutes. You'll end with one rule you wrote yourself plus the first sentence of your identity file.

---

## What This Exercise Is For

You've inventoried friction (01) and extracted patterns (02). Now you'll:

1. Pick one seed rule from exercise 02 and turn it into a real rule file your agent will use.
2. Test it. See if the rule actually changes agent behavior.
3. Look at the rule and ask: _who is the person who wrote this?_ That's the first sentence of your identity.

This is the most important exercise in the repo. The earlier two prepare you for it.

---

## Part 1 (10 min) — Turn One Seed Into a Real Rule

Pick **one** seed rule from exercise 02. Just one. If you have three, the other two wait.

Open a new file: `~/.<your-agent>/rules/your-rule-name.md` (the setup file for your agent has the exact path). Use a name like `no-theater.md`, `yagni-default.md`, or whatever your group name was — kebab-case is conventional.

Write the rule in this shape:

```markdown
# [Rule name]

_Applies to: [scope — "all dev work" / "Python code" / "frontend changes" / etc.]_

## Why this rule exists

[1-2 sentences. The friction this came from. Why you'd defend this in an argument.]

## What this rule means in practice

- [Concrete behavior 1]
- [Concrete behavior 2]
- [Concrete behavior 3]

## What this rule does NOT mean

- [Common misreading 1]
- [Common misreading 2]

## When to deviate

- [Situation 1 where this rule shouldn't apply]
- [Situation 2 where this rule shouldn't apply]
```

The last two sections are load-bearing. **A rule with no "when to deviate" section is a rule you don't fully understand yet.** Force yourself to find at least one situation where the rule would be wrong to apply. If you can't, the rule is too universal — narrow its scope.

Example (the _shape_, not the content — write your own):

```markdown
# No Theater

_Applies to: all dev work_

## Why this rule exists

Code that performs an action without producing an effect is worse than no code — it
gives a false sense that something is being handled when nothing is. I'd rather have
an unhandled error than a try/catch that re-raises after logging.

## What this rule means in practice

- Don't write a try/catch that only logs and re-raises. Either handle the error or let it propagate.
- Don't add a type annotation using `any` to silence the compiler. Either find the real type or leave it unannotated.
- Don't write a comment that paraphrases the function name. Comments explain WHY, not WHAT.

## What this rule does NOT mean

- Catching errors with intent to recover is fine — that's not theater.
- Type annotations that document intent (even if loose) are fine — they're communication.
- Comments that capture historical context are fine — they're knowledge.

## When to deviate

- Tracing / observability scaffolding where the catch IS the side effect (logging IS the point).
- Migration boundaries where a placeholder type is intentional and noted as such.
- Prototype / spike code where docstrings are placeholders for "will replace before merge."
```

Save the file. **Don't worry if it's not perfect.** Rules sharpen with use; they don't get finalized in advance.

---

## Part 2 (5 min) — Test the Rule

Start a session in any project. Inspect (`/memory` or equivalent) and verify the new rule shows up as loaded.

Now ask your agent to do something that _should_ trigger the rule. If your rule is "no theater," ask the agent to add error handling to a function. See what it does.

Three possible outcomes:

| Outcome                  | What it means                                                              | What to do                                                                                                                                    |
| ------------------------ | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Agent followed the rule  | The rule is working.                                                       | Note it. Keep using the rule for a couple of weeks before refining.                                                                           |
| Agent partially followed | Rule is too vague, or it conflicts with a built-in tendency the agent has. | Sharpen the "What this rule means in practice" section with more concrete behaviors.                                                          |
| Agent ignored the rule   | Rule didn't load, or rule is too abstract to act on.                       | Verify it's in the right directory. If yes, rewrite the rule's "in practice" section as commands ("Do X" / "Don't Y") rather than principles. |

**Don't conclude the rule failed after one test.** Try it across 3-5 sessions over a week before deciding the rule is wrong vs. the agent is wrong vs. the trigger was wrong.

---

## Part 3 (15 min) — The Identity Glimpse

Now look at the rule you just wrote. Read it carefully, especially the "Why this rule exists" section.

Ask yourself: **what kind of person writes this rule?**

Not in the abstract. Specifically. What does this person believe about software? What have they been burned by? What do they care about?

Write one sentence answering: _"I'm the kind of developer who [...]"_

Examples (the _shape_, not the content — write your own):

- _"I'm the kind of developer who'd rather see an honest error than a lie that the system is handling something."_
- _"I'm the kind of developer who treats simplicity as a feature, not a virtue."_
- _"I'm the kind of developer who would rather ship one well-considered thing than three half-considered things."_
- _"I'm the kind of developer who cares more about the next person reading this code than the one writing it."_

That sentence is the **seed of your `IDENTITY.md`**.

Create a new file: `~/IDENTITY.md` (or wherever you want it — somewhere permanent, outside any single project). Use this scaffold:

```markdown
# Identity — [Your Name]

## Foundational Axioms

> Convictions about building software. Things you'd defend in an argument.
> 3-5 entries, max. Refuse to fill in a slot until you have real conviction.

- [The sentence you just wrote, in axiom form]

## How These Show Up

[For each axiom: which rule files in ~/.<agent>/rules/ express it.]

- [Your axiom] → expressed in: `your-rule-name.md`
```

That's it. **One axiom. One rule reference. Don't write more.**

Most people fill in 3-5 axioms over months, not in one sitting. The whole point of `IDENTITY.md` being the slowest-moving layer is that it earns its content slowly. An aspirational axiom is worse than an empty slot — it sets up a lie you'll catch yourself defending later.

---

## What You'll Have When You're Done

- One rule file you wrote yourself, in your agent's rules directory.
- One axiom in `IDENTITY.md`, with the rule cross-referenced.
- A working three-layer harness: starter rule + your rule + project context file.

**That's a foundations harness in working order.** Everything from here is sharpening, not bootstrapping.

---

## What's Next

The remaining starter-pack rules are still available. Adopt them as friction shows up. **Resist adopting more than one new starter rule per month.** Each adoption is a forced reading of the rule, and you can only meaningfully read about 10-15 lines of rule-policy at a time without it becoming background noise.

For ongoing maintenance:

- **Quarterly**: re-read your `IDENTITY.md`. Does the axiom still describe you? Add one if you've earned it.
- **Monthly**: re-read your rule files. Are you still enforcing them, or have you drifted? If drifted, either fix your behavior or remove the rule — drifting on a rule you ostensibly follow is worse than not having the rule.
- **Continuously**: when you correct your agent twice on the same thing, write a new rule. The seed rules from exercise 02 are pre-noticed friction; the rules you write moving forward come from new friction.

When you find yourself:

- Editing more than half of the starter-pack rules to match your preferences
- Writing rules of your own without prompting from this repo
- Having axioms you'd defend in an argument

…you've outgrown this repo. Move to the agent-specific advanced scaffold ([`claude-harness-starter`](https://github.com/jryan5150/claude-harness-starter) for Claude users), or stay. Both are valid.

The harness is yours.
