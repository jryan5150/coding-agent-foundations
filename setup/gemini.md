# Setup — Gemini CLI

> If you're using Google's Gemini CLI. The integration model is similar to Claude Code's at the conceptual level (per-project context + global config), but the file conventions and command names are different.

> **Honesty note**: Gemini CLI conventions are evolving faster than this doc. If something here doesn't match your installed version, **trust your installed version's docs first**. Then open an issue on this repo so the doc gets updated. The conceptual harness is portable; the install paths are vendor-specific and dated.

---

## Verification (5 min)

Check that Gemini CLI is installed:

```bash
gemini --version
```

If that prints a version, you're set. If not, install from Google's documentation and come back.

Find your config directory. As of writing, Gemini CLI looks for context at:

- **Project**: `GEMINI.md` in your project root
- **User**: `~/.gemini/GEMINI.md` (user-level instructions, similar to Claude's `~/.claude/CLAUDE.md`)
- **Rules / additional context**: convention varies; check `gemini --help` or `gemini config` output for current options. Some versions support `~/.gemini/rules/*.md`-style auto-discovery; others use a single user-level `GEMINI.md` with imports.

Verify the user-level directory exists:

```bash
mkdir -p ~/.gemini
ls ~/.gemini
```

**Return to `BEGIN_HERE.md` Step 2.** When that step tells you to install a rule, come back here for the "Install" section below.

---

## How Gemini CLI Loads Context (As Of Writing)

Two main locations matter:

1. **User-level**: `~/.gemini/GEMINI.md` — your global instructions, loaded into every session.
2. **Project-level**: `./GEMINI.md` in the directory you start the session from.

If your version supports `~/.gemini/rules/*.md`-style auto-discovery, treat it the same way Claude treats `~/.claude/rules/*.md` (one file per rule, auto-loaded). If it doesn't, use the import / @-reference syntax inside `~/.gemini/GEMINI.md` to pull in rule files from a directory you organize yourself.

---

## Inspect What's Loaded

Gemini CLI's inspection commands vary by version. Common patterns:

- `/memory` or `/context` inside a session (similar to Claude Code's `/memory`)
- `gemini config show` or `gemini status` from the terminal

If neither works in your version, the manual fallback is: **start a session, ask Gemini directly** — _"What context files are you currently loading? Where do they come from?"_ The agent will tell you, sourced from its actual loaded state.

---

## Install a Starter Rule

### If your version supports `~/.gemini/rules/*.md` auto-discovery:

```bash
mkdir -p ~/.gemini/rules
cp starter-pack/rules/<rule-filename>.md ~/.gemini/rules/
```

### If your version uses a single `~/.gemini/GEMINI.md` with imports:

```bash
mkdir -p ~/.gemini/rules
cp starter-pack/rules/<rule-filename>.md ~/.gemini/rules/

# Then edit ~/.gemini/GEMINI.md and add the import line (syntax varies — check your version):
# @~/.gemini/rules/<rule-filename>.md
# or
# include: ~/.gemini/rules/<rule-filename>.md
```

After installation, start a session and inspect (see above) to verify it's loaded.

---

## Project Context File

Gemini CLI looks for `GEMINI.md` in your project root:

```bash
cd path/to/your/project
touch GEMINI.md
```

Then paste the template from `BEGIN_HERE.md` Step 3 and fill in what you know. The content of the template is agent-agnostic — only the filename and load mechanism differ from Claude.

---

## Gemini CLI-Specific Gotchas

- **The file convention has changed between releases.** Older versions used different filenames. Check `gemini config show` and your version's release notes if a path doesn't behave as documented here.
- **Some versions require explicit project-root marking** (e.g., a `.gemini/` directory). If `GEMINI.md` isn't being picked up, check whether your version expects `.gemini/GEMINI.md` instead.
- **Model selection affects context budget.** Gemini's larger context windows are model-specific. If your rules + project context aren't all loading, check that your selected model supports the size you're sending.

---

## If You Get Stuck

- Gemini CLI docs: <https://github.com/google-gemini/gemini-cli> (and the official Google docs they link to)
- Fallback strategy: any context that Gemini CLI doesn't auto-load can be passed as part of the initial prompt by piping a concatenation:

  ```bash
  cat ~/.gemini/rules/*.md GEMINI.md | gemini
  ```

  This is a workaround, not a long-term solution, but it gets you running while you figure out the right paths for your version.

**Back to `BEGIN_HERE.md`** when you're ready for Step 3.

---

## Help Improve This Doc

If something here is wrong for your version of Gemini CLI, please open an issue on this repo with: your Gemini CLI version, the path/convention that actually worked, and the path/convention this doc claimed. The doc gets better with field data.
