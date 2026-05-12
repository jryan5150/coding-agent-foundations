# Commit Discipline

_Applies to: every commit to a branch you intend to keep._

## Why this rule exists

Commit messages are the only writing about your code that ships with the code. Six months later, `git log` is the only narrative you have. Bad commit messages cost you time exactly when you can least afford it — during incidents, audits, and handoffs.

## What this rule means in practice

- **Use Conventional Commits format** on the subject line: `<type>(<scope>): <subject>`. Allowed types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `revert`, `breaking`. The scope and the parens are optional.
- **Subject line under 72 characters, imperative mood, no period.** "Fix race condition in token refresh" — not "Fixed the race condition in token refresh."
- **Write a body when the change isn't self-explanatory.** Body explains _why_, not _what_. The diff shows what.
- **One logical change per commit.** If your commit message uses "and", that's two commits.
- **Never include credentials, secrets, or PII** in the message, even in body text.

## What this rule does NOT mean

- It doesn't mean every commit needs a long body. Many fixes (`fix: typo in setup script`) are complete in the subject line.
- It doesn't mean ceremony. A 1-line `fix:` is better than a 10-line `fix:` padded with boilerplate.
- It doesn't mean blocking work to perfect a message. A clear-enough subject and a brief body cover 95% of cases.

## When to deviate

- **Throwaway prototypes / spike branches**: full discipline isn't worth it. `wip: trying X` is fine on a branch that won't merge.
- **Personal learning repos**: if you're the only reader and the code's lifespan is days, optimize for speed.
- **Repos with established commit conventions that differ.** Match the existing repo's style — internal consistency beats this rule.

## How to make it yours

- Add domain-specific types if Conventional Commits doesn't cover what you need (`security:`, `data:`, `migration:` are common additions).
- Add a "velocity tag" pattern if you ship at high pace and want commit-time honesty about which commits are load-bearing vs experimental.
- Tighten the body convention if your team has structured-body templates (e.g., always-include "Why:" / "Tested:" lines).

When you edit, add a comment at the top:

```markdown
<!-- Edited YYYY-MM-DD: <what you changed and why> -->
```
