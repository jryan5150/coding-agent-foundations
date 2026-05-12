# Starter Pack

> Seven rule files you can adopt as defaults while you build your own opinions. Each one is opinionated. Each one has an explicit "when to deviate" section. You are expected to override what doesn't fit you — that's how you make a rule yours.

---

## How to Use the Starter Pack

1. **Don't adopt all seven on day one.** Read `BEGIN_HERE.md` — it walks you through picking exactly one based on friction you've already noticed.
2. **Adopt rules one at a time, with weeks between.** Each rule is policy your agent has to thread into every relevant decision. Too many at once becomes background noise.
3. **Edit in place when something doesn't fit.** When you change a starter rule, add a comment at the top of your copy: _"[Edited YYYY-MM-DD: changed X because Y]"_. That comment is the first piece of your own philosophy you wrote. Keep it.
4. **Delete what's wrong for you.** A starter rule isn't sacred. If after using it you decide the rule is wrong, remove it from your rules directory entirely. Document the deletion in your `IDENTITY.md` under "What I've Changed My Mind About."

---

## The Gift Framing

Every rule in this directory is a gift, not a commandment. It came from someone (a senior engineer, a maintainer, an opinionated colleague) who learned the rule the hard way and offers it to save you the same lesson.

When you adopt a gift rule:

- **Try it first.** Don't immediately edit — see how it behaves for a couple of weeks.
- **Notice when it helps.** That's how you learn whether the gift fits.
- **Notice when it doesn't.** Those moments are where your own rule lives. Override in place; don't suffer in silence.

When you replace a gift rule with your own version: **you've made the rule yours.** That's success, not deviation.

---

## The Seven Rules

| File                         | What it captures                                                 | Friction signal that means adopt this                            |
| ---------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `commit-discipline.md`       | Conventional Commits + descriptive bodies                        | Commit messages you'd never write yourself                       |
| `test-defaults.md`           | When to test, when to skip, what tests are _for_                 | Skipped tests, useless tests, or testing-as-theater              |
| `security-defaults.md`       | The smallest set of security defaults that prevent most footguns | Anything with auth, secrets, env vars, or input that worries you |
| `documentation-defaults.md`  | What to write, what NOT to write                                 | Too much documentation (or too little)                           |
| `dependency-discipline.md`   | Before adding a dependency, ask…                                 | Dependencies installed you didn't ask for                        |
| `error-handling-defaults.md` | Fail loud, fail clearly, fail safe                               | Errors that get swallowed or hidden                              |
| `ai-trust-defaults.md`       | When to trust your agent's output, when to verify                | Outputs that sound too confident about things you can't verify   |

---

## What These Rules Are NOT

- **A complete operating manual.** Seven rules can't cover everything. They cover _common starting points_, not _everything you'll need_.
- **A test of your discipline.** You won't be graded on adoption rate. The repo doesn't track which you adopted, edited, or deleted. Your harness is yours.
- **Replacements for thinking.** A rule is a _cached decision_. When the situation no longer matches what the rule was made for, the rule is wrong — and replacing-the-rule-with-thinking is the correct response, not following-the-rule-anyway.

---

## Reading a Starter Rule

Every starter rule has this structure:

```
# [Rule Name]
*Applies to: [scope]*

## Why this rule exists
[The friction it addresses]

## What this rule means in practice
[Concrete behaviors]

## What this rule does NOT mean
[Common misreadings]

## When to deviate
[Situations where this rule is wrong]

## How to make it yours
[Suggestions for where to start customizing]
```

The "When to deviate" and "How to make it yours" sections are required. A rule without explicit exits would be a commandment, not a gift. **The exits are the point.**
