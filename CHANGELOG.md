# Changelog

All notable changes to this scaffold are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.1.0] — 2026-05-11

### Added

Initial public release.

- `README.md` — agent-agnostic introduction, mentor framing, four-layer model, multi-agent support note.
- `BEGIN_HERE.md` — 30-minute first-session walkthrough that routes to per-agent setup paths.
- `setup/claude.md`, `setup/gemini.md`, `setup/codex.md`, `setup/generic.md` — per-agent install specifics. Conceptual harness is shared; install mechanics differ per agent.
- `exercises/01-frustration-inventory.md`, `exercises/02-pattern-extraction.md`, `exercises/03-first-rule-and-identity.md` — three-exercise curriculum (first day → first week → first month milestones).
- `starter-pack/README.md` and seven default rule files:
  - `commit-discipline.md` — Conventional Commits + descriptive bodies
  - `test-defaults.md` — when to test, what to test, what tests are for
  - `security-defaults.md` — minimum-viable defaults to prevent common footguns
  - `documentation-defaults.md` — comments only when WHY isn't obvious
  - `dependency-discipline.md` — gate before adding a package
  - `error-handling-defaults.md` — fail loud, fail clear, no swallowing
  - `ai-trust-defaults.md` — when to verify your agent's output
    Every starter rule has explicit "When to deviate" and "How to make it yours" sections — the exits are the point.
- `personas/README.md` and five persona files:
  - `new-engineer.md` (Maya Okafor) — 4-yr engineer, product/SaaS, boring-tech + feature-flags axis
  - `side-project-builder.md` (Theo Marais) — day-job + hobby projects, cycle-time-over-perfection
  - `career-switcher.md` (Imani Quill) — 8 months in, axioms about _learning_ not yet about _building_
  - `domain-expert-coder.md` (Dr. Esi Brennan) — marine biologist, code-as-servant-to-domain
  - `ai-augmented.md` — NOT a persona; a copy-paste prompt for discovering your own shape when none of the four fit
- `memory-explainer.md` — what Layer 3 (agent memory) is, when to engage with it, when to leave it alone.
- `decision-log-template.md` — lightweight optional decision log for when you need to defend choices later.
- MIT `LICENSE`.

### Notes on this release

- Voice is **second person** (`"you'll find that..."`) throughout, deliberately.
- Tone is **mentor / parent**: pieces offered, formula sketched, individual parts useful alone, framework optional. The user picks what to internalize; deviation is the user's journey, not failure.
- Position relative to `claude-harness-starter`: foundations is the _before_ — for solo devs who don't yet have a portfolio of corrections to encode. The advanced starter assumes you do.
- Multi-agent support is **first-class**: Claude Code, Gemini CLI, Codex CLI, and a generic-agent path are all supported via `setup/<agent>.md`. The conceptual harness is portable; setup mechanics are vendor-specific.

### Known gaps (v0.1)

- No CI / linting setup yet. Will add markdownlint + link-check workflow in v0.1.1.
- No `CONTRIBUTING.md` yet. Will land alongside CI setup.
- Per-agent setup files for Gemini and Codex are best-effort against rapidly-evolving conventions; field corrections welcome via issues.
- No graduation-path doc yet (when to move from this scaffold to the advanced one). Will add once apprentice users have surfaced common graduation signals.
