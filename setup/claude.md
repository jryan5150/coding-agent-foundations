# Setup — Claude Code

> If you're using Anthropic's Claude Code CLI (the `claude` command). This is the most mature integration path — Claude Code has explicit conventions for the four-layer harness model.

---

## Verification (5 min)

In your terminal, run:

```bash
claude --version
```

If that prints a version, you're set. If not, install from [docs.claude.com](https://docs.claude.com/en/docs/claude-code) and come back.

Make sure your global rules directory exists:

```bash
mkdir -p ~/.claude/rules
ls ~/.claude/rules
```

Empty is fine. We're about to put one rule there.

**Return to `BEGIN_HERE.md` Step 2.** When that step tells you to install a rule, come back here for the "Install" section below.

---

## How Claude Code Loads Context

Claude Code auto-discovers context from multiple locations, in this order (later overrides earlier on conflict):

1. **User-level main file**: `~/.claude/CLAUDE.md`
2. **User-level rules**: `~/.claude/rules/*.md` (every `.md` in this directory, recursive)
3. **Project ancestors**: `../CLAUDE.md`, `../../CLAUDE.md`, walking up
4. **Project root**: `./CLAUDE.md` or `./.claude/CLAUDE.md`
5. **Project local**: `./CLAUDE.local.md` (gitignored personal overrides)
6. **Project rules**: `./.claude/rules/*.md`

**No configuration needed.** Just put files in the right directories.

You can also import files explicitly with `@` syntax inside any of those files:

```markdown
@~/.claude/rules/coding-style.md
@docs/architecture.md
```

---

## Inspect What's Loaded

In any Claude Code session, type:

```
/memory
```

It will show every file Claude is currently reading and the load order. **Use this every time you add a rule or change a `CLAUDE.md`** — you'll catch typos and path mistakes faster than by inferring from behavior.

---

## Install a Starter Rule

To copy a rule from this repo into Claude Code's global rules directory:

```bash
# From the coding-agent-foundations repo root:
cp starter-pack/rules/<rule-filename>.md ~/.claude/rules/
```

That's it. The rule is now loaded into every Claude Code session you start.

To verify it's loaded:

```bash
claude
```

Inside the session: `/memory` — your rule should appear.

---

## Project Context File

Claude Code expects project context at `CLAUDE.md` in your project's root (or `.claude/CLAUDE.md`).

```bash
cd path/to/your/project
touch CLAUDE.md
```

Then paste the template from `BEGIN_HERE.md` Step 3 and fill in what you know.

---

## Exclude Specific Files (Optional)

If you're working in a large monorepo and need to exclude some auto-discovered `CLAUDE.md` files (e.g., deprecated subdirectories), add to `~/.claude/settings.json`:

```json
{
  "claudeMdExcludes": ["**/deprecated/CLAUDE.md"]
}
```

---

## Claude Code-Specific Gotchas

- **Rules are loaded alphabetically** within `~/.claude/rules/`. If two rules conflict, the later filename wins. Name files deliberately if order matters (`01-foundational.md`, `99-overrides.md`).
- **`.md` files in nested directories under `~/.claude/rules/` are also loaded.** This is helpful for grouping (`~/.claude/rules/python/`, `~/.claude/rules/git/`) but can surprise you. If `/memory` shows files you didn't expect, you'll find them under `rules/`.
- **The `@import` syntax follows file paths at load time, not at edit time.** If you `@~/projects/private/foo.md` in a rule, that file gets sent to Claude — make sure nothing private leaks into context.

---

## If You Get Stuck

- `/memory` not showing your files? Double-check the path with `ls -la ~/.claude/rules/` (file might be in a subdir; might have a hidden extension).
- Rule seems loaded but Claude doesn't follow it? The rule itself might be vague. Re-read it as if you were the agent — would you know what to do? If not, sharpen the language.
- Claude Code docs: <https://docs.claude.com/en/docs/claude-code>

**Back to `BEGIN_HERE.md`** when you're ready for Step 3.
