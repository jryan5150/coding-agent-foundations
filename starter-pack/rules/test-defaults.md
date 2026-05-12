# Test Defaults

_Applies to: all code that will outlive the session that wrote it._

## Why this rule exists

Tests have two failure modes: writing too few (regressions slip in) and writing too many (test maintenance overhead exceeds the value). The default of most coding agents leans toward the second — writing tests that lock in current implementation instead of asserting intended behavior. This rule pushes toward tests that survive refactors and catch real bugs.

## What this rule means in practice

- **Test behavior, not implementation.** A test should pass any correct implementation and fail any incorrect one. If you can rename internal helpers without breaking tests, your tests are at the right level.
- **One assertion per test when possible.** Multi-assertion tests obscure which behavior actually failed.
- **Test names read as specifications.** `it("returns 401 when token is expired")` not `it("test token")`.
- **Write tests when**: fixing a bug (the test is the bug's fingerprint), adding logic that branches, working with anything that handles money or auth or PII.
- **Skip tests when**: shipping a UI-only change you can verify visually, writing throwaway code, or working in a layer you don't yet understand well enough to test meaningfully.

## What this rule does NOT mean

- It doesn't mean 100% coverage. Coverage is a guideline, not a goal.
- It doesn't mean TDD-or-die. Test-after is fine if you actually do it.
- It doesn't mean every function gets a test. Many functions are too simple to test usefully.

## When to deviate

- **Prototypes and experimental code**: skip tests until the design stabilizes. Tests on unstable APIs are worse than no tests — they get deleted whole when the API shifts.
- **Code you're about to delete**: don't test what's leaving.
- **Code where the test would be 5× longer than the code**: re-read your design; the code is probably the wrong shape.

## How to make it yours

- Specify which test frameworks your stack uses (vitest, pytest, ExUnit, etc.) so the agent doesn't pick one for you.
- Add coverage targets for critical paths (auth, payments, data integrity often warrant 95%+; everything else can sit lower).
- Add a "what to mock vs. what to use real" policy. Unit tests typically mock; integration tests use real instances.

When you edit, add a comment at the top noting what you changed and why.
