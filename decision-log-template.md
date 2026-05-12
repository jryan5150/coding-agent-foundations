# Decision Log Template

> A lightweight place to capture the _why_ behind decisions you might be asked to defend six months later. This is optional — many people don't need a decision log on day one. But once you're doing real work with real consequences, you'll want one.

---

## When You Need This

You don't need a decision log when:

- You're working alone and decisions are easy to reconstruct from `git log`.
- The decisions are technical and the code already explains itself.
- The project is short-lived (days, not months).

You'll want one when:

- You make a non-obvious technical choice you might have to explain later (_"why did we pick PostgreSQL over MongoDB?"_).
- You scope something OUT deliberately (_"why didn't we build feature X?"_ is often a more valuable answer than _"why did we build feature Y?"_).
- You accept a known risk to ship faster (_"we knew about the rate-limit gap; we shipped anyway because of deadline pressure"_).
- You override the standard answer in a way someone reading the code wouldn't intuit.

If none of those apply, skip this file. It exists to be ready when you need it.

---

## Where to Put It

Two reasonable options:

1. **Per-project**: a `DECISIONS.md` file at the root of each project that warrants one. Lives with the code. Good when decisions are project-local.
2. **Cross-project**: a single `~/decisions/` directory with one file per project (or per week). Good when you want a portfolio-wide record without polluting each repo.

The advanced [`claude-harness-starter`](https://github.com/jryan5150/claude-harness-starter) uses the cross-project pattern. For foundations, **per-project is simpler** and you can migrate later.

---

## The Template

Copy the block below into `DECISIONS.md` at the project root.

```markdown
# Decisions — [Project Name]

> Append-only. Newest at top. Don't edit old entries; correct them with a new entry.

---

## YYYY-MM-DD HH:MM — [Short decision title]

**Type**: architectural | commercial | strategic | risk | scope | override | context | methodological
**Commits**: `abc1234`, `def5678` (omit if no commits yet)

[1-3 sentences summarizing what was decided.]

**Why**: [The reason. The load-bearing part. Future-you will read this when defending the decision.]
**Trade-off accepted**: [What was given up, and why it was worth it.]

[Optional additional lines:]
**Alternatives considered**: [Briefly, what else was on the table.]
**Reversibility**: reversible | one-way-door | partially reversible
**Who was involved**: [If anyone besides you.]

---

## YYYY-MM-DD HH:MM — [Next decision]

...
```

---

## What Counts as a Decision (Quick Heuristic)

A decision belongs in this log if **the answer wouldn't be self-evident from the code alone six months from now.** That includes:

- ✓ Architectural choices with real trade-offs weighed (database, framework, deployment target).
- ✓ Things deliberately scoped OUT and why.
- ✓ Risks accepted to ship.
- ✓ Overrides — moments you went against the default, the team norm, or your own past judgment.
- ✓ External context that shapes future work (_"client said X, so we're doing Y"_).
- ✓ Methodology calls (test strategy, deployment approach).

A decision does NOT belong here if:

- ✗ The reason is already in the code (variable names, comments, types).
- ✗ The reason is already in a sufficient commit message.
- ✗ It's a routine implementation choice (which loop structure, which variable name).
- ✗ It's a typo / formatting / style fix.

The bar: _"if someone questioned this choice in 6 months, would the answer be self-evident from the code alone?"_ If yes, skip the log. If no, log it.

---

## Why Append-Only

You'll be tempted to edit old entries when you change your mind. Don't. **Add a new entry that supersedes the old one**, and keep the old one as a record of what you thought at the time. Past decisions you've abandoned are more revealing than current ones you still hold.

This isn't moralism. It's archaeology — a decision log is most valuable when it captures the _trajectory of thinking_, not just the current state. Editing erases the trajectory.

---

## Worked Example

```markdown
# Decisions — TripBuddy

---

## 2026-05-08 14:30 — Use SQLite over Postgres for v1

**Type**: architectural
**Commits**: `a07eafd`

For v1 (50-user limit, single-server deploy), SQLite is simpler to deploy, has no
separate service to manage, and the read/write patterns are well within its capacity.
Will migrate to Postgres if we cross 1,000 users or need replication.

**Why**: One less moving part during the period when we're still figuring out the
product. The cost of migrating to Postgres later is bounded (few weeks); the cost
of managing a Postgres server now is ongoing.
**Trade-off accepted**: Less robust under concurrent writes; no real replication;
backup strategy is "copy the file."
**Alternatives considered**: Postgres on Render ($7/mo), Postgres on managed Supabase
(free tier limits unclear).
**Reversibility**: Reversible — migration to Postgres is a known-cost engineering task
once we hit a real need.

---

## 2026-05-03 21:00 — No user accounts in v1

**Type**: scope
**Commits**: (none yet — scope decision)

V1 ships read-only with a single shareable link per trip. No accounts, no signup,
no auth. Recipients open the link, see the itinerary. Done.

**Why**: Auth is a 2-week distraction from the actual product question (does anyone
want a shareable trip itinerary). Friend-of-friend usage doesn't need accounts.
**Trade-off accepted**: No personalization, no "my trips" view, no privacy controls
beyond "don't share the link with people you don't want seeing it." If those become
real needs, accounts come in v2.
**Reversibility**: Reversible, but data-model decisions made now (no `user_id` on
anything) will need migration.
```

---

## How to Use This With Your Agent

Tell your agent the file exists. Most modern agents will, if you ask, append decisions to a designated file as you make them mid-session. A useful prompt pattern:

> _"Anything we decide in this session that meets the decision-log bar, append to `DECISIONS.md` before you finish."_

That makes the log a side-effect of working, not a separate practice you remember to keep up. The decisions get captured at the moment they're made, when the reasoning is still fresh.

---

## Graduation

When you have multiple projects with decision logs, you'll eventually want a cross-project pattern (`~/decisions/<project>/week-YYYY-MM-DD.md` is one structure that scales). When you get there, the advanced [`claude-harness-starter`](https://github.com/jryan5150/claude-harness-starter) has a more formal version of this rule. Migrate when the per-project pattern stops fitting.

Until then, per-project `DECISIONS.md` is plenty.
