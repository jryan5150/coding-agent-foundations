# Security Defaults

_Applies to: any code that handles secrets, user input, authentication, or runs in production._

## Why this rule exists

Most security incidents come from a small set of recurring mistakes. The defaults in this rule prevent ~80% of common footguns at near-zero cost — but they have to be defaults, because remembering them under deadline pressure is unreliable.

## What this rule means in practice

- **Never hardcode secrets.** API keys, tokens, passwords, connection strings, JWT secrets — all in environment variables, never in source.
- **Never log secrets, full tokens, or PII.** Log identifiers (last 4 of token, hashed email) when you need to correlate, not raw values.
- **Parameterized queries always.** No string concatenation into SQL, ever, even with "trusted" input.
- **Validate at boundaries** (external API responses, user input, webhook payloads). Don't over-validate between internal modules — that's noise.
- **Default to httpOnly + Secure cookies** for session tokens; default to short JWT expiry with refresh tokens. `localStorage` for auth tokens is the wrong answer for sensitive applications.
- **Read what you're installing.** Before adding a dependency, glance at recent issues and last-commit date. An unmaintained package with one user is a future incident.

## What this rule does NOT mean

- It doesn't mean you implement everything from OWASP Top 10 on day one. It means the _defaults_ are safe; deeper hardening is layered on top.
- It doesn't mean paranoia. Internal code paths don't need to validate each other.
- It doesn't mean rolling your own crypto. Use vetted libraries; the moment you write `crypto.createHash` for auth, stop.

## When to deviate

- **Throwaway code that never runs in production**: the defaults are still cheap, but you can relax (e.g., hardcoded test fixtures in test files are fine).
- **Greenfield exploration** where you don't yet know which data is sensitive: defer the auth-cookie / token-storage decision until the threat model is clear; don't pick wrong defaults early.
- **Inherited systems** where applying these defaults would require a rewrite. Document the gap, prioritize, fix as a separate effort.

## How to make it yours

- Add stack-specific rules. (Python + Django? Always use `get_object_or_404` over manual lookups. Node? Helmet defaults.)
- Add compliance-specific rules if you work in regulated domains (HIPAA, SOC 2, FedRAMP, CMMC). The starter is intentionally minimal; compliance work needs explicit constraints.
- Add a "secrets rotation" rule if you've been bitten by stale tokens before.

When you edit, add a comment at the top noting what you changed and why.
