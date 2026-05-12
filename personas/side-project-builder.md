# Identity — Theo Marais (example persona)

> ⚠️ **Fictional persona.** This is one _shape_ of identity, not a template to copy. Theo doesn't exist. His opinions are not yours unless you've earned them. Read for the texture, write your own.

---

## About This Persona

Theo works full-time as a backend engineer at a mid-sized SaaS company, and ships small projects on the side most weekends — a Pelican-style static-site generator he uses for his own blog, a CLI tool for managing his fantasy basketball roster, a Discord bot for the running club he organizes. None of his side projects will ever have more than 20 users. They're for him, primarily, and for whoever shows up.

His day-job philosophy is conservative (the codebase is 8 years old and the on-call rotation is real). His side-project philosophy is the opposite. **He's careful to never confuse the two.**

---

## Foundational Axioms

- **Cycle time is more important than correctness on side projects.** A messy thing I can ship tonight teaches me more than a clean thing I'll ship in three months. The lesson is in the shipping.

- **Reversible mistakes are not mistakes — they're tuition.** If I can revert it, redeploy it, or rewrite it in under an hour, the cost of being wrong is bounded. Make the bet; collect the data.

- **Side projects don't need users to be worth it.** I'm not optimizing for traction. I'm optimizing for the version of me who's better at building because I built this.

- **The day-job rules don't apply here — but knowing they don't is also a discipline.** Discipline isn't always "follow rules." Sometimes it's "know exactly which rules you're choosing to drop, and why."

---

## Patterns I See Across My Work

- I default to SQLite + a single-file Go binary or a single-file Python script for side projects. Database servers and orchestration are friction taxes I'm not paying for a 20-user tool.
- I deploy to a $5/month VPS or to Cloudflare Workers, not to AWS. The complexity of "real" infrastructure isn't worth it for 20 users; the simplicity of `scp` and `systemctl restart` is.
- I write a README before I write code. Not for documentation — to clarify what I'm actually building. If I can't write a README, I don't know what I'm making yet.
- I don't write tests on side projects, with one exception: parsing functions. Parsing is the only place where the cost of being silently wrong is high enough to test.

---

## The Design Validation Wall

| Challenge     | Question                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------- |
| Cycle time    | Can I get this in front of myself tonight?                                                  |
| Reversibility | If this is wrong, can I rewrite it in an evening?                                           |
| Joy           | Does building this still feel like the reason I started programming?                        |
| Scope         | What's the smallest version that's worth shipping at all?                                   |
| Honesty       | Am I building this because I want to use it, or because I think other people should use it? |

---

## When NOT to Apply This Framework

- **At the day job.** The 8-year-old codebase with real users has a different risk profile. Day-job rules apply at the day job, full stop. Confusing the contexts is the failure mode.
- **For projects I intend to share publicly with the expectation of contributors.** Once a side project crosses into "I want others to use this and contribute," it becomes a different kind of project. Tests come back. Docs come back. CI comes back.
- **When the project starts handling money, auth, or someone else's data.** The 20-user bar holds only when the stakes are 20-user-stakes. Anything that could hurt someone needs the day-job rules.

---

## What I've Changed My Mind About

- **I used to think side projects had to be "useful" to be worth it.** Now I think they have to be _fun to build_ to be worth starting and _worth showing yourself when done_ to be worth finishing. Usefulness to others is a bonus, not a goal.

- **I used to think "ship quickly" meant "skip discipline."** Now I think it means "be honest about which discipline applies." Skipping tests on a CLI for myself is fine. Skipping tests on a Discord bot that takes user input from a public server is reckless. The discipline is the same; the context determines which subset applies.

- **I used to think starting was the hard part.** Now I think _finishing the version I intended to ship_ is the hard part. Scope drift is the side-project killer.

---

## What I'm Still Figuring Out

- When a side project that's grown 50 users in 6 months crosses the "this is now a product" line and earns the day-job rules.
- How much engineering taste from the day job should bleed into side projects vs. how much of _that_ is the failure mode.

---

_Theo's `IDENTITY.md` is illustrative. Yours will look different — your day-job axioms and your hobby axioms might be the same, or radically different. Identity is yours to draw the lines._
