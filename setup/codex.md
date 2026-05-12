# Setup — Codex CLI

> If you're using OpenAI's Codex CLI. The integration uses the `AGENTS.md` convention, which is increasingly cross-vendor — several agents are converging on it as a shared project-context filename.

> **Honesty note**: Codex CLI is younger than Claude Code, and its conventions are evolving. If something here doesn't match your installed version, **trust your installed version's docs first**. Then open an issue on this repo so the doc gets updated.

---

## Verification (5 min)

Check that Codex CLI is installed:

```bash
codex --version
```

If that prints a version, you're set. If not, install from OpenAI's documentation and come back.

Find your user-level config directory:

```bash
ls ~/.codex/ 2>/dev/null || mkdir -p ~/.codex
ls ~/.codex/
```

Empty is fine. We're about to add files.

**Return to `BEGIN_HERE.md` Step 2.** When that step tells you to install a rule, come back here for the "Install" section below.

---

## How Codex CLI Loads Context (As Of Writing)

Codex CLI uses the `AGENTS.md` convention for project context. Locations matter in this order:

1. **User-level**: `~/.codex/AGENTS.md` — global instructions for all your Codex sessions
2. **Project-level**: `./AGENTS.md` in the directory you start the session from (or any ancestor directory)
3. **Project-local override**: `./AGENTS.local.md` if your version supports it (gitignored personal overrides)

For rule files (a directory of separate rule files like Claude Code's `~/.claude/rules/`), check whether your version supports `~/.codex/rules/*.md` auto-discovery. If not, you'll use `@`-imports or `include:` directives inside `~/.codex/AGENTS.md` to pull in separate rule files.

---

## Inspect What's Loaded

Codex CLI inspection commands vary by version. Try one of:

- `/memory` or `/context` inside a session
- `codex config` or `codex status` from the terminal

If neither works in your version, fall back to asking Codex directly inside a session: _"What context files are you currently loading?"_ — it will report from its actual loaded state.

---

## Install a Starter Rule

### If your version supports `~/.codex/rules/*.md` auto-discovery:

```bash
mkdir -p ~/.codex/rules
cp starter-pack/rules/<rule-filename>.md ~/.codex/rules/
```

### If your version uses a single `~/.codex/AGENTS.md` with imports:

```bash
mkdir -p ~/.codex/rules
cp starter-pack/rules/<rule-filename>.md ~/.codex/rules/

# Then edit ~/.codex/AGENTS.md and reference the rule (syntax varies by version):
# @~/.codex/rules/<rule-filename>.md
# or
# include: ~/.codex/rules/<rule-filename>.md
```

After installation, start a session and inspect to verify it's loaded.

---

## Project Context File

Create the `AGENTS.md` in your project's root:

```bash
cd path/to/your/project
touch AGENTS.md
```

Then paste the template from `BEGIN_HERE.md` Step 3 and fill in what you know. The content of the template is agent-agnostic — only the filename and load mechanism differ.

**A note on the `AGENTS.md` convention**: this filename is becoming cross-vendor. If you ever switch from Codex to another agent that also reads `AGENTS.md`, your project context file moves with you unchanged. That portability is the point.

---

## Codex CLI-Specific Gotchas

- **Project-context filename varies between Codex versions.** Earlier versions may use other filenames. Check your version's docs if `AGENTS.md` isn't being picked up.
- **Approval flows differ from Claude Code.** Codex has its own permission model for shell commands, file edits, etc. Your rules can reference behavior, but the runtime enforcement layer is Codex's, not your rule's.
- **Some Codex versions auto-include `README.md`** in their context regardless of `AGENTS.md`. Don't double-load — keep `AGENTS.md` for agent-directed content, `README.md` for human readers.

---

## If You Get Stuck

- Codex CLI docs: check OpenAI's official documentation for your version
- Fallback strategy: any context Codex doesn't auto-load can be sent as part of the initial prompt:

  ```bash
  cat ~/.codex/rules/*.md AGENTS.md | codex
  ```

  Workaround while you figure out the right paths.

**Back to `BEGIN_HERE.md`** when you're ready for Step 3.

---

## Help Improve This Doc

If something here is wrong for your version of Codex CLI, please open an issue on this repo with: your Codex version, the path/convention that actually worked, and the path/convention this doc claimed.
