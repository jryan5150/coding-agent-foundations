# Error Handling Defaults

_Applies to: any code that can fail, which is almost all code._

## Why this rule exists

Errors that get swallowed silently are the most expensive bugs — they accumulate undetected until someone notices the downstream symptom hours, days, or quarters later. The default behavior of coding agents trends toward "add a try/catch so this doesn't crash" — which is exactly the wrong instinct. Errors should be loud, clear, and either handled with intent or propagated.

## What this rule means in practice

- **Don't wrap code in try/catch unless you have a specific recovery plan.** Catching just to log and re-raise is theater — it adds noise without changing behavior.
- **Fail fast and loud at boundaries.** Validate external input (user input, API responses, webhook payloads) and reject early with a clear error message.
- **Use typed errors when the language supports them** (custom error classes in TypeScript, error enums in Rust, `Either`/`Result` types where idiomatic). Generic exception strings hide the failure mode.
- **Log with context.** What failed, what input caused it, what the expected outcome was. A log line of just "error" is a guess invitation.
- **Never swallow errors silently.** A catch block with no rethrow and no logging is a bug, full stop. The only exception is `// intentional — we don't care if X fails here because Y` with the _why_ documented.

## What this rule does NOT mean

- It doesn't mean exceptions everywhere. Result types and tuple returns are often better — match your language's idioms.
- It doesn't mean every function validates every input. Validate at _boundaries_ (external/internal), not between internal modules.
- It doesn't mean stack traces in user-facing errors. Production errors get sanitized messages; logs get the trace.

## When to deviate

- **Best-effort code** where partial failure is acceptable (analytics events, cache warmers, side-effecting backgrounds tasks). Log the failure, continue.
- **Code at the very top of the call stack** that's the legitimate place to convert exceptions to user-facing output (your web framework's error middleware, your CLI's main loop). That's a recovery plan.
- **Initialization code** where a failure means the program can't run — let it crash; supervisors will restart it (Erlang/Elixir patterns) or a runtime will report it.

## How to make it yours

- Specify error-handling patterns idiomatic to your stack (Elixir `with` chains, Rust `?` operator, Go error returns, Python custom exceptions).
- Add a logging schema if your team has one (structured JSON, request IDs, etc.).
- Add a circuit-breaker / retry policy if you work with flaky external services.

When you edit, add a comment at the top noting what you changed and why.
