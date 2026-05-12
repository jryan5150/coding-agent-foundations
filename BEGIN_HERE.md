# Begin Here

> A first session. Thirty minutes. You'll end with a working two-layer harness — one global-ish rule and one project context file — and you'll know how to extend it. Works with whatever coding agent you actually have access to.

This file is the one place in the repo that gives you instructions in order. Everything else is reference. Read this top to bottom once, do what it says, then come back to the exercises and starter pack.

---

## What You'll Need

- A coding agent installed and working: **Claude Code**, **Gemini CLI**, **Codex CLI**, or any other LLM-based coding agent you already use.
- One real project you're working on, or willing to work on, in the next week. Doesn't have to be polished. A learning project counts.
- Thirty minutes you can give to this without interruption.

You don't need to have used your agent extensively. You just need it to start.

---

## Step 1 (5 min) — Verify Your Setup and Pick Your Path

The mechanics of installing rules and project context differ by agent. Pick the path that matches what you have. If you have more than one agent installed, pick the one you use most — you can add the others later.

| You have…                                   | Follow this setup path                 |
| ------------------------------------------- | -------------------------------------- |
| **Claude Code** (`claude` on your terminal) | [`setup/claude.md`](setup/claude.md)   |
| **Gemini CLI**                              | [`setup/gemini.md`](setup/gemini.md)   |
| **Codex CLI**                               | [`setup/codex.md`](setup/codex.md)     |
| Something else, or unsure                   | [`setup/generic.md`](setup/generic.md) |

Open the setup file for your agent. The first section of every setup file is a 5-minute verification — that your agent is installed, that you know where it loads context from, and that you can inspect what it loads. **Do that section now**, then come back here.

When the setup file says you're verified, return.

---

## Step 2 (5 min) — Adopt Your First Rule

The starter pack ships seven rule files. **You don't adopt all seven on day one.** Pick the one that matches the kind of friction you've already noticed with your agent.

| If you've noticed your agent…                                   | Adopt this rule first                                                                            |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| writes commit messages you'd never write yourself               | [`starter-pack/rules/commit-discipline.md`](starter-pack/rules/commit-discipline.md)             |
| skips tests, or writes useless tests                            | [`starter-pack/rules/test-defaults.md`](starter-pack/rules/test-defaults.md)                     |
| does something with auth, secrets, or env vars that worries you | [`starter-pack/rules/security-defaults.md`](starter-pack/rules/security-defaults.md)             |
| writes too much (or too little) documentation                   | [`starter-pack/rules/documentation-defaults.md`](starter-pack/rules/documentation-defaults.md)   |
| installs dependencies you didn't ask for                        | [`starter-pack/rules/dependency-discipline.md`](starter-pack/rules/dependency-discipline.md)     |
| handles errors in ways that hide problems                       | [`starter-pack/rules/error-handling-defaults.md`](starter-pack/rules/error-handling-defaults.md) |
| sounds too confident about things you can't verify              | [`starter-pack/rules/ai-trust-defaults.md`](starter-pack/rules/ai-trust-defaults.md)             |
| none of the above — nothing has bothered you yet                | pick the one that _sounds most interesting_; you'll learn what you actually need by trying it    |

Open the file you picked. Read it once. **Then follow the "Install" section in your agent's setup file** (`setup/<agent>.md`) — it tells you exactly where to copy the rule so your agent loads it.

That rule is now live in every session you start with that agent.

---

## Step 3 (10 min) — Write Your First Project Context File

Pick the one real project from above. In its root directory, create a project context file. **The filename depends on your agent** — your setup file tells you which:

- **Claude Code** → `CLAUDE.md`
- **Gemini CLI** → `GEMINI.md`
- **Codex CLI** → `AGENTS.md`
- **Generic** → check your agent's docs; if unsure, `AGENTS.md` is becoming a cross-vendor convention

Open the file in your editor and paste this template. Fill in the bracketed parts. **Skip what doesn't apply yet. Empty sections are fine — better empty than aspirational.**

```markdown
# [Project Name] — Agent Context

## What this project is

[One paragraph. What does this code do, who is it for, what stage is it at?]

## What this project is NOT

[The most useful section. What scope creep would you reject? What's explicitly out of bounds?]

## Stack

[Languages, frameworks, dependencies the agent needs to know about.]

## Commands

[How to run tests, build, deploy. Even one line each is enough.]

## Gotchas

[Things that have surprised you. Don't worry if there are none yet — you'll add them as you encounter them.]
```

Save it. Quit your editor.

Now start your agent in that directory. Your setup file shows you how to **verify both your rule AND your project context are loaded** — usually a single command like `/memory` (Claude) or equivalent. If both show as loaded, you have a two-layer harness.

That's a real thing. Most people who use a coding agent never get this far.

---

## Step 4 (5 min) — Use the Harness Once

Stay in the session you just started. Ask the agent to do something real on your project. Something small. A bug fix, a small feature, a refactor — whatever's actually on your mind.

While the agent works, **notice one thing**: did it follow your rule? Did it respect your project context file?

- If yes, you'll feel it. The output will match how you wanted it to behave. Note that — that's the harness working.
- If no, you'll feel that too. The agent did something your rule said not to, or ignored a constraint from your project context. **That's information.** Either your rule is too vague, the agent needs a stronger prompt, or you need a new rule. We'll get to all three in the exercises.

Don't fix anything tonight. Just notice.

---

## Step 5 (5 min) — Schedule the First Exercise

Look at your calendar. Pick a slot in the next 48 hours — fifteen minutes is plenty. Put it on your calendar with the title:

> _"Foundations: frustration inventory (exercise 01)"_

Link the calendar entry to: `coding-agent-foundations/exercises/01-frustration-inventory.md`.

Don't try to do the exercises right now. The whole point of doing them later is that you'll have used your agent with your rule and project context between now and then, and the answers will come from that experience — not from the moment you read this file.

---

## What You've Done

In thirty minutes you've:

1. Verified your agent setup.
2. Adopted one global rule.
3. Written one project context file.
4. Used the harness on a real task once.
5. Scheduled the next step.

That's a working harness. Use it for a few sessions before you do anything else with this repo. **Resist the temptation to adopt more rules tonight.** You won't have data on what you actually need yet.

When you've used your one rule for a couple of sessions and have at least one moment where you noticed _"that's a thing I want to correct"_ — go to [`exercises/01-frustration-inventory.md`](exercises/01-frustration-inventory.md).

---

## A Note on Switching Agents Later

If you adopt a second agent down the road (or switch agents), most of your harness comes with you. The rule files are agent-agnostic markdown — copy them to the new agent's rules location. The project context content is portable — paste it into the new agent's project context file. Only the **install paths** change; the **content** doesn't.

That portability is the whole point of separating the conceptual harness from the setup mechanics.
