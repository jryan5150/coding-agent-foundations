# Setup — Generic / Other Agent

> If you're using a coding agent that isn't Claude Code, Gemini CLI, or Codex CLI — or you're not sure which integration model applies. The conceptual harness is portable; the question is how your specific agent loads context.

---

## Verification (5 min)

Figure out three things about your agent:

1. **Does it have a global / user-level config?** Most modern agents do. Look for a directory like `~/.<agent-name>/`, a config file like `~/.config/<agent-name>/`, or a CLI command like `<agent> config`.

2. **Does it have a project-level context file?** Look for any of these conventions:
   - `AGENTS.md` (cross-vendor — Codex, some others)
   - `<AGENT-NAME>.md` (Claude uses `CLAUDE.md`, Gemini uses `GEMINI.md`)
   - `.<agent-name>rc` or `.<agent-name>/config`
   - A flag like `--context <file>` passed at session start

3. **How does it load that file at session start?** Auto-discovery (the agent finds the file in your project root automatically) or explicit (you pass the file path each time).

If you can answer those three questions, you have enough to proceed. If not, **ask your agent directly** in a session: _"What context files do you auto-load? Where do you look for them? Is there a global / user-level config directory?"_ The agent will tell you, sourced from how it's actually configured.

---

## The Three Mechanics That Have To Work

Regardless of agent, your harness needs three mechanics:

| Mechanic                    | What it does                                                                                        | How to achieve it                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Rule loading**            | Your global rules (e.g., commit discipline, test defaults) get loaded into every session.           | Either auto-discovery from a user-level directory, OR explicit loading via your agent's config.                                           |
| **Project context loading** | The project-specific context file gets loaded when you start a session in that project's directory. | Either auto-discovery from project root, OR explicit `--context` flag.                                                                    |
| **Inspection**              | You can verify what's loaded without guessing from behavior.                                        | Either a session command (`/memory`, `/context`), OR an external command (`<agent> config`, `<agent> status`), OR ask the agent directly. |

If your agent supports all three: follow the install pattern below.

If your agent only supports loading via initial-prompt piping (not auto-discovery): use the "Manual concatenation" fallback further down.

---

## Install a Starter Rule (Auto-Discovery Path)

If your agent supports a user-level rules directory:

```bash
# Replace <CONFIG-DIR> with your agent's user-level config directory
mkdir -p ~/<CONFIG-DIR>/rules
cp starter-pack/rules/<rule-filename>.md ~/<CONFIG-DIR>/rules/
```

Then check your agent's docs for whether the rules directory is auto-loaded or needs to be referenced from a main config file. If you have to reference it explicitly:

```bash
# Open the main config file (e.g., ~/<CONFIG-DIR>/config.md) and add an import line
# Syntax varies — @import, include:, or just paste the file's content
```

Verify by starting a session and inspecting.

---

## Install a Starter Rule (Manual Concatenation Fallback)

If your agent doesn't auto-load anything from a directory, you can still use this harness. Concatenate the rules you want plus your project context into a single prompt prefix:

```bash
# From your project directory:
cat ~/path/to/your/rules/*.md ./PROJECT_CONTEXT.md > /tmp/agent-context.md

# Then start your agent with the context prepended:
<your-agent> --context /tmp/agent-context.md
# or, if no --context flag:
cat /tmp/agent-context.md - | <your-agent>
```

This is a workaround. It works. The cost is that you have to remember to do it each time. **Once you're using this harness for real, the friction of manual concatenation will motivate you to figure out whether your agent has a proper auto-load convention you missed.** That's a healthy progression — start with manual, graduate to auto.

---

## Project Context File

Create a project context file in your project root. Filename depends on your agent:

- `AGENTS.md` if your agent follows the cross-vendor convention
- `<AGENT-NAME>.md` if your agent uses a vendor-named file
- Whatever your agent's docs specify

If you can't determine the right filename: **`AGENTS.md`** is becoming the safest default. Many newer agents are converging on it.

Paste the template from `BEGIN_HERE.md` Step 3 and fill in what you know.

---

## Inspection (How To Verify It's Loaded)

In order of how clean each option is:

1. **Built-in session command** — `/memory`, `/context`, `/show-context`, or similar. Check your agent's `/help`.
2. **External CLI command** — `<agent> config`, `<agent> status`, `<agent> debug`. Check `--help` flags.
3. **Direct query** — start a session and ask: _"What files are currently loaded into your context? Where did they come from?"_ Most agents will tell you, sourced from their actual loaded state. Less reliable than the first two but always available.

**Verify after every change.** Don't infer from behavior — check directly.

---

## What If My Agent Is Custom or Self-Hosted?

If you've built or self-hosted your own LLM coding agent, the harness model still applies:

- **Rules** = part of your system prompt, ideally loaded from a configurable directory at startup
- **Project context** = file loaded based on working directory at session start
- **Inspection** = expose an endpoint or session command that prints the active system prompt

The starter-pack rules in this repo are markdown — you can pass them to any LLM that takes a system prompt. The conceptual model is portable; you'll just need to wire the auto-loading yourself.

---

## If You Get Stuck

- Start with the manual concatenation path. It always works.
- Once you have one working session, ask your agent: _"What's the cleanest way for me to keep this context loaded across sessions?"_ — the agent often knows its own conventions and will give you the right path.
- If your agent's docs don't match anything here, this doc is the one that's wrong — **please open an issue on this repo** with your agent's name, version, and the convention that actually worked.

**Back to `BEGIN_HERE.md`** when you're ready for Step 3.
