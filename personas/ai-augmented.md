# AI-Augmented Persona Discovery

> ⚠️ **This is not a persona. It's a prompt.** Copy the block below into your coding agent and answer honestly. The agent will help you find a shape that fits — including shapes none of the four named personas cover.

---

## When to Use This

The four named personas (`new-engineer`, `side-project-builder`, `career-switcher`, `domain-expert-coder`) cover common shapes but not all shapes. You should reach for this prompt instead when:

- None of the four feel close enough to start from.
- You straddle multiple shapes (e.g., career-switcher who's also a domain expert, full-time developer who also runs side projects under radically different rules).
- You're not sure what shape you have yet, and the named examples feel like guesses.
- You've drafted an identity already but it feels hollow, and you want a second pass.

If one of the four named personas is _close enough to start from_, do that first. This prompt is more work; only do the work when the shorter path doesn't fit.

---

## How to Use It

1. Open a session with your coding agent in any directory (your project, your home directory, doesn't matter — this is a conversation, not a code change).
2. Copy the prompt below.
3. Paste it into the agent. Answer the questions honestly. Resist the urge to give the answers you think _sound right_ — give the answers that _are_ right for you.
4. When the agent produces candidate axioms, evaluate them against the honesty markers in Step 5 of the prompt. **Reject the ones that don't pass.** An axiom you don't yet have conviction about is worse than an empty slot.

You can run this prompt with whichever agent you've set up — Claude, Gemini, Codex, or other. The questions don't depend on the agent.

---

## The Prompt

Copy from the line below the `---` to the line above the `(end of prompt)` marker. Paste into your agent.

---

I'm using `coding-agent-foundations` and I want to draft my `IDENTITY.md`. The four named personas in the repo don't fit me well. Help me find my shape.

**Your role**: act as a diagnostic mentor, not a validating helper. I'm calibrating _what I actually believe about building software_, not what sounds reasonable. Push back when my answers feel performative. Refuse to write axioms for me until you have evidence — direct or inferred — that I'd defend them in an argument.

**The process**, in five steps:

**Step 1 — Ground the conversation.** Ask me five questions about my actual situation:

- What's your relationship to code (full-time, hobbyist, domain expert, learning, other)?
- What kind of code do you write most often (web apps, data analysis, infrastructure, scripts, other)?
- How long has this been true?
- Who else is affected when your code breaks (you only, your team, customers, public users)?
- What's a recent moment when you said _"I really should have done X differently"_ — and what was X?

Wait for my answers. Don't proceed until I've answered all five honestly.

**Step 2 — Probe for friction.** Based on my answers, ask me three follow-up questions designed to surface what I _actually_ care about. Examples of the shape:

- _"You mentioned you write data analysis. When an analysis produces a number you can't fully trace, what do you do?"_
- _"You mentioned a recent regret about X. What was the cost of getting it wrong — measured in time, money, trust, or something else?"_
- _"When you correct your agent on something, what's the most common kind of correction you give?"_

Make the questions specific to _my_ answers from Step 1. Don't ask generic questions; ask the ones that would only make sense given what I just said.

**Step 3 — Look for the meta-pattern.** Based on Steps 1 and 2, tell me what you see as the _texture_ of how I think about software. Not axioms yet — just texture. Examples:

- _"You sound like someone who optimizes for being able to explain decisions to future-you, more than for elegance or speed."_
- _"Your frustrations cluster around 'code that pretends to do something but doesn't' — false confidence in error handling, in types, in documentation."_

Tell me your read. **Then ask me where you got it wrong.** I'll tell you. Adjust.

**Step 4 — Draft 3 candidate axioms.** Only after Steps 1-3 have produced real signal, draft three candidate axioms in this format:

```
[Candidate Axiom 1]: "[axiom statement]"
- Evidence from our conversation: [what I said that supports this]
- Confidence level: [how strongly I seem to believe this — high/medium/low]
- Honesty marker: [a specific situation where I'd notice if I were violating this]
```

**Step 5 — Test the candidates with the honesty markers.** For each candidate axiom:

- Ask me: _"In the last 30 days, was there a moment when this axiom would have changed your behavior? What would you have done differently?"_
- If I can name a specific moment: the axiom is real. Keep it.
- If I can't, but I can imagine a plausible moment: the axiom is plausible. Mark it `(provisional)` and let me sit with it.
- If I can neither name nor imagine such a moment: the axiom is aspirational. **Reject it.** An aspirational axiom is a lie I'll catch myself defending later.

End the conversation with: (a) the axioms that passed Step 5 (real or provisional), (b) the axioms you drafted that I rejected with the _why_, and (c) one specific suggestion for what to do in my next coding session that would reveal whether a provisional axiom is real for me.

**Constraints on you (the agent), while we do this**:

- Don't validate. If my answer to a question feels performative, say so.
- Don't soften criticism. If an axiom I'm drafting sounds borrowed from a tech blog post, name that.
- Don't be a cheerleader. The goal isn't to make me feel good about having an identity; it's to find one that's actually mine.
- Be willing to end the conversation with _fewer_ axioms than I came in hoping for. Two real axioms is worth more than five fake ones.

Begin Step 1 now.

_(end of prompt)_

---

## After the Conversation

When the agent finishes Step 5, you should have:

- **0–3 real axioms** to put in your `IDENTITY.md`.
- **0–2 provisional axioms** to sit with for a few weeks. Add a `(provisional)` tag next to each in your file. After a month, re-evaluate.
- **A specific suggestion** for what to do in your next session to test a provisional axiom.

That's the output. **It might be just one axiom.** That's fine — one honest axiom is the goal of the whole exercise. The number doesn't matter; the conviction does.

---

## When to Run This Again

Once a quarter, or after a significant change in your work (new job, new project type, end of a year, etc.). Identity isn't static; this prompt is the conversation you have with yourself, mediated by the agent, when you need to recalibrate.

The agent doesn't remember your earlier session unless you tell it to. **That's a feature, not a bug** — each run starts fresh, which prevents the agent from anchoring to old answers when you've moved on. Bring your existing axioms into the next conversation only if you want to _test_ them; otherwise, start clean.

---

## Why This Works (Briefly)

The four named personas show _shapes_. This prompt produces _evidence-backed candidates_. The shapes are useful when one fits; the candidates are useful when none do. Both are tools for the same job: writing axioms you'd actually defend, instead of copying ones that sound good.

The honesty markers in Step 5 are the load-bearing part. Most identity-writing fails because the writer can't tell which of their axioms are convictions vs. quotations. The honesty marker — _"can you name a specific moment in the last 30 days where this would have changed your behavior?"_ — is the test that separates them.
