# Dependency Discipline

_Applies to: every new package, library, or external service you add to a project._

## Why this rule exists

Every dependency is a bet that the maintainer will still care about it when you're debugging it at 2 AM in 2028. Coding agents lean toward adding packages — it's faster than implementing — but each `npm install` or `cargo add` carries a long-tail cost the agent doesn't bear.

## What this rule means in practice

Before adding a dependency, the agent must satisfy at least three of these:

- **It does something non-trivial.** Adding `is-odd` to check if a number is odd is the failure mode.
- **It's actively maintained.** Last commit within the last 12 months. Open issues responded to. If it's archived or abandoned, no.
- **It's widely used.** Heuristic: 10k+ weekly downloads (npm), 100+ GitHub stars, or known-good standing in the relevant ecosystem.
- **The licensing fits.** MIT, Apache 2, BSD are usually fine. GPL/AGPL in commercial code requires explicit approval.
- **You read at least the README and the recent issue list.** Glance, not deep dive. Catastrophic problems usually show up in the first 3 open issues.

For dev dependencies (linters, formatters, test runners), the bar is lower but not zero. **For production dependencies, the bar is higher.**

## What this rule does NOT mean

- It doesn't mean implementing everything yourself. Reasonable, well-maintained dependencies save real time.
- It doesn't mean blocking on perfect dependencies. Sometimes the best available option has flaws; pick it, document the gap, move on.
- It doesn't mean periodic audits. This rule applies at _add time_, not as an ongoing burden.

## When to deviate

- **Internal monorepo packages** owned by your team: skip the audit; you ARE the maintainer.
- **Prototypes / spike code**: install freely. Audit when you decide the spike is going to stay.
- **Standard-library equivalents** in modern languages: prefer the standard library. The audit is implicit (it's the language).

## How to make it yours

- Add stack-specific banned/preferred lists. (Don't use `moment` — use `date-fns` / `Luxon` / `Temporal`. Don't use `request` — it's deprecated.)
- Add a "supply-chain awareness" clause if you work in regulated or security-sensitive domains.
- Add a license allowlist if your company has one.

When you edit, add a comment at the top noting what you changed and why.
