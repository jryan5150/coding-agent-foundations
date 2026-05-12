# Exercise 02 — Pattern Extraction

> **First week milestone.** Run this after exercise 01 and at least a few days of using your agent with your starter rule. Twenty minutes. You'll start spotting the shapes behind your frustrations.

---

## What This Exercise Is For

In exercise 01 you inventoried specific frustrations. Now you'll look at the inventory and ask: **what do these have in common?** That's where rules come from — not from any single annoyance, but from the pattern several annoyances share.

If exercise 01 was _what bothered you_, exercise 02 is _why it bothered you_.

---

## The Exercise

Open your frustrations file from exercise 01. Read the list end to end without filtering, judging, or editing.

Now answer these prompts.

### 1. Group your `(every)` entries — which ones rhyme?

Look at the entries you marked `(every)`. Some will sound related — same shape, different surface. Group them.

Example (your shape, not your content):

```
GROUP A — "Code that pretends to do something but doesn't"
- try/catch that re-raises after logging
- TypeScript types using `any` to silence the compiler
- comments that describe what the function does instead of why

GROUP B — "Adding complexity for hypothetical needs"
- imports lodash for one merge call
- creates an abstraction for a one-time operation
- suggests microservices for a 200-line project
```

A group with 1 entry is fine. A group with 4+ entries means there's a strong pattern. Most people end up with 2-4 groups.

### 2. Name each group

Give each group a name. The name should be a _principle_, not a list:

- _"Code that pretends to do something but doesn't"_ → **"No theater"** or **"Honest code only"**
- _"Adding complexity for hypothetical needs"_ → **"YAGNI by default"**
- _"Glossing over things I can't verify"_ → **"Cite or don't claim"**

Don't worry if the name sounds borrowed from somewhere (DRY, YAGNI, KISS — those exist for a reason). What matters is whether the name _captures what bothers you specifically_.

### 3. For each named group — write one sentence that would prevent the friction

This is the seed of a rule, not the rule itself. One sentence each. Imperative.

Examples (your shape, not your content):

- **No theater** → _"Don't write code that performs an action without producing an effect. If a try/catch only logs and re-raises, delete it."_
- **YAGNI by default** → _"Don't add a dependency, abstraction, or layer that wouldn't be missed if it weren't there. Three similar lines beats a premature abstraction."_
- **Cite or don't claim** → _"If you can't point to documentation, code, or a verified source, say so explicitly. Hedging is worse than admitting uncertainty."_

You should now have 2-4 sentences. Save them. **These sentences are not yet rules** — they're the seeds. Rules need testing.

### 4. Spot the meta-pattern

Look at all your one-sentence seeds together. Is there a _meta-pattern_ — something they all have in common?

Common meta-patterns people discover:

- _"All my frustrations are about Claude being too polite / hedging / softening."_
- _"All my frustrations are about premature abstraction or over-engineering."_
- _"All my frustrations are about Claude not respecting context I gave it."_
- _"All my frustrations are about scope drift — Claude doing more than I asked."_

Or there's no meta-pattern, and you have 3 distinct concerns. **Either answer is honest.** The meta-pattern, if it exists, hints at what your `IDENTITY.md` axioms might be. The absence of a meta-pattern just means your identity layer is more multidimensional, which is fine.

---

## What You'll Have When You're Done

Something like:

```
GROUP A — "No theater"
- Seed rule: "Don't write code that performs an action without producing an effect."

GROUP B — "YAGNI by default"
- Seed rule: "Don't add a dependency, abstraction, or layer that wouldn't be missed."

GROUP C — "Respect the context I gave you"
- Seed rule: "Before suggesting an approach, scan the project context file and the active rules. If your suggestion violates either, name the violation."

META-PATTERN: I want code that is honest about what it does and doesn't do.
```

Three groups. Three seed rules. One meta-pattern. **This is the raw material for your first real rule and your identity glimpse.** Don't write either yet — exercise 03 walks you through that.

---

## What You're NOT Doing

- You're not adopting more starter rules from this repo. The starter pack is for friction your inventory hasn't surfaced yet; the seed rules you just wrote are for friction your inventory **did** surface.
- You're not converting seeds to rules. That requires testing them against real sessions — exercise 03.
- You're not writing `IDENTITY.md` yet. The meta-pattern is a glimpse, not a draft. Sit with it.

---

## When to Do the Next Exercise

Wait another week. Use your agent with the starter rule you adopted in `BEGIN_HERE.md`. **Notice whether your new seed rules feel like they would help.** If you find yourself thinking _"I wish my agent followed Group A's seed already"_ — that's strong evidence the seed is real, and you're ready for exercise 03.

If your seeds feel speculative after a week (you can't think of moments they'd have helped), that's evidence the inventory wasn't deep enough yet. Spend more time with the agent and come back to exercise 02 to refine.

When seeds feel concrete, go to [`03-first-rule-and-identity.md`](03-first-rule-and-identity.md).

---

## If You Got Stuck

- **"My entries don't group into anything."** That's possible. It usually means you have 1-3 _specific_ annoyances, not a _pattern_. Adopt or modify a starter rule to cover the specific ones, and come back to exercise 02 after another month of usage.
- **"All my entries are one big group."** You have a strong meta-pattern. Skip the multi-group structure and write one big seed rule. Move on.
- **"I'm not sure my groups are right."** They don't have to be right; they have to be _honest about what you actually noticed_. Group A this week can become Group A+B next month if the pattern splits as you accumulate more entries.
