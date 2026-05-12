# Exercise 01 — Frustration Inventory

> **First day milestone.** Run this after you've used your starter harness for a couple of Claude Code sessions. Fifteen minutes. The whole exercise happens in one session of your text editor; you don't need Claude open while you do it.

---

## What This Exercise Is For

You'll spend ten minutes listing things Claude did that bothered you in your recent sessions. That's it. The point of capturing the friction now is that it's the raw material for your `IDENTITY.md` and your future rules — but you can't use it until you've named it.

Resist the urge to write rules. We're inventorying friction, not solving it.

---

## The Exercise

Open a new file somewhere you'll find later. Name it something like `~/frustrations.md` or stick it in your personal notes app — it doesn't matter where, as long as you can find it again in a week.

Then answer these prompts. **Don't filter. Don't justify. Don't soften.** You'll filter later.

### 1. What did Claude do in your last few sessions that made you grimace, sigh, or hit Esc?

Aim for three. More is fine. Fewer is fine if that's honest. Examples of the _shape_ (not the content — write yours):

- "Claude wrote a comment block above every function explaining what the function does, and I hate that — I want the function name to do that work."
- "It added a `try/catch` that re-raised the error after logging. That's a no-op."
- "It imported lodash for one `_.merge` call when `Object.assign` would have worked."

Each entry should be one sentence, two at most. If you can't describe the frustration in two sentences, you haven't named it yet — sit with it longer.

### 2. For each entry — was it Claude's behavior, or your expectation?

Some friction is Claude doing something wrong. Some friction is Claude doing something normal that doesn't match what _you_ want. **Both are valid; they generate different rules.**

For each of your three (or more) entries, write one of:

- **`(C)`** — Claude's behavior is the issue. Most people would correct it too. (Example: re-raising after logging.)
- **`(M)`** — My expectation is the issue. Claude is doing the standard thing; I prefer something different. (Example: not wanting docstrings.)

You won't always know which is which. **When in doubt, mark it `(M)`** — preferences are more honest than projections.

### 3. For each entry — would you actually correct Claude on this if it happened tomorrow?

Be honest. Some friction is "annoying once, not worth a rule." Some friction is "I will correct this every time it happens." A rule is for the second kind.

For each entry, write one of:

- **`(once)`** — annoying once, you'd let it pass next time.
- **`(every)`** — you'd correct it every time. This is a rule candidate.

---

## What You'll Have When You're Done

A short list that looks something like:

```
1. Claude wrote a docstring above every function — (M) (every)
2. Claude added a try/catch that re-raised after logging — (C) (every)
3. Claude imported lodash for one merge call — (M) (once)
4. Claude suggested a microservices split for a 200-line project — (C) (every)
```

Four lines. Maybe five. Maybe two. Doesn't matter.

The `(every)` entries are your raw material for the next exercise. The `(once)` entries are noise — they'll fade or they'll come back; either way you don't act on them yet.

---

## What You're NOT Doing

- You're not writing rules. That's exercise 02.
- You're not generalizing your friction into philosophy. That's exercise 03.
- You're not deciding which starter rule to adopt next. That happens organically when you encounter friction your current rules don't cover.

---

## When to Do the Next Exercise

Don't do exercise 02 immediately. **Wait a week.** Use Claude Code in that week. Notice more friction. Add to your list when it shows up. The list grows; you'll know it's ready when you've stopped adding to it for a couple of days.

Then go to [`02-pattern-extraction.md`](02-pattern-extraction.md).

---

## If You Got Stuck

You might find one of these is true:

- **"Nothing has bothered me yet."** That's possible. It usually means one of: you haven't used Claude enough yet (use it more), you don't notice friction (the noticing is a learnable skill — start small, "did that response feel slightly off?"), or your starter rule is already covering the most likely friction (good — adopt a second starter rule and try again).
- **"Too many things bother me to list three."** Pick the three that you'd correct _every time_. The rest are noise for now.
- **"My frustrations aren't with Claude, they're with my own code."** That's a real signal. It means you're past needing this exercise and ready to think about your own building philosophy directly. Skip to [`03-first-rule-and-identity.md`](03-first-rule-and-identity.md) — but still come back to do exercise 02 once you have explicit Claude-friction items.
