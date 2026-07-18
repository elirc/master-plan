# Optimal Upskill Plan — Junior → Mid/Senior SWE (CRUD Web Dev)

Synthesized from all past planning sessions. The winner is the **merged master plan** (project-first spine + Socratic mobile hours + diagram discipline), run on the **project ladder**, with the best pieces of the .NET paths and interview prep folded in. The enterprise Net* specs and C1–C10 capstones are the post-plan senior track, not part of the core 16 weeks.

---

## Top priorities (in order)

1. **Shipping reps over reading.** Ticket → branch → code → tests → PR → review defense. This is the single activity that closes the gap; everything else supports it.
2. **You type the code.** Claude writes tickets and reviews like a strict senior, but your hands write the fix (except the one designated AI-delegation week).
3. **One stack deep first: TypeScript/React/Node + Postgres.** C# /.NET starts as a second track in Phase 3, not before.
4. **Testing and debugging by default** — every PR has tests; every bug gets root-caused, not patched.
5. **SQL before ORM; async correctness; auth/RBAC; tenant isolation** — the four recurring mid-level gaps across every discussion.
6. **Active recall everywhere** — daily log → Anki cards; Socratic sessions where you attempt answers first; Friday oral exams on weak areas.
7. **Diagrams or it didn't happen** — every feature starts with an ERD/sequence diagram, every PR keeps diagrams true.
8. **AI supervision as an explicit skill** — reviewing/interrogating AI diffs and catching planted bugs is trained deliberately, not absorbed.

## Daily structure (8 hrs, 6 days/wk)

- **6 hrs desk:** 2.5 hrs ticket work → 1 hr PR defense with Claude → 1.5 hrs second ticket → 30 min diagram updates → 30 min engineering log
- **2 hrs mobile (gig waiting time, interruptible):** 30 min Anki → 45 min reading (best-practices / worked-examples docs, JSTut/csharptut/antigravupskill) → 30 min Socratic quiz with Claude → 15 min read tomorrow's ticket
- Weekly: Friday 45-min viva on weak areas; one full rest day

## Order of study (16 weeks)

- **Phase 0 — Setup (Days 1–2)**
  - Free disk space (`npx npkill`), install .NET SDK, archive empty/duplicate folders
  - VS Code + Mermaid preview, Anki, Git host for PRs

- **Phase 1 — Honest baseline (Weeks 1–2) · Tier 0**
  - Projects: **job track, .netpastebin, buildgum, recipegen-app**
  - Per project: run it → trace one request end-to-end → write the trace doc from memory → 3–5 small tickets
  - Mobile reading targets whatever feels shaky: async/await, SQL joins, HTTP semantics
  - *Exit: clone → running → shipped PR on a small repo in under a day*

- **Phase 2 — Guided fundamentals (Weeks 3–6) · Tier 1**
  - Projects: **newcodexJS** (~6 of 20 apps, ascending) → **grokbuild ecommerce** → **grokbuild support**
  - Full ticket workflow; ERD/sequence diagram critiqued *before* coding each feature
  - *Exit: 8–10 reviewed PRs merged across 3+ codebases; ship an arbitrary ticket in a day*

- **Phase 3 — Ownership + C# on-ramp (Weeks 7–10) · Tier 2**
  - JS track: finish **buildCRMPYJS** (half-scaffolded — finishing others' work is job practice) → fix up **ankijs** until you study on it daily
  - C# track: **buildjira → .nethris → .netzen** (follow its `docs/upskill` curriculum) → **buildasana** (clean architecture)
  - C# fundamentals in parallel: freeCodeCamp Foundational C# cert as anchor; SQL-before-ORM and async modules first; "build it twice + refactor" on small pieces
  - Weekly cold-read: **masteridur** — write its onboarding doc yourself
  - *Exit: comfortable in both TS and C# stacks; can map an undocumented medium repo in ~2 days*

- **Phase 4 — The hard skills (Weeks 11–14) · Tier 3** — pick 4, one per theme
  - Multi-tenancy: **grokbuildmultitenantproject**
  - Background jobs/queues: **buildanalytics** or **buildScedulingPYJS**
  - Realtime: **buildwhiteboard** (CRDT) or **.netslack** (SignalR)
  - Deploy + operate: **grouphelpdesk** — Docker, real deploy (Fly.io/Railway), logging + Sentry, mock incident + postmortem
  - **AI-delegation week** (Week 13/14): Claude implements, you only review diffs and catch planted bugs
  - *Exit: shipped with queues, realtime, and multi-tenancy; deployed and monitored a real service*

- **Phase 5 — Capstone + packaging (Weeks 15–16) · Tier 4**
  - One capstone: **buildecom** (never been run — making it run is part of the test) or **vg**
  - Onboard → ship one vertical feature → Claude red-teams it → design-debate week → `DECISIONS.md`
  - Package: 2 polished public repos (README, CI, deployed demo, diagrams), "how I work with AI" one-pager
  - Interview prep: .NET/web interview reference doc → ★ items become first 50 Anki cards; 3 mock interviews (codebase walkthrough, live debugging, CRUD system design)
  - *Exit bar: given a strange repo and a vague ticket — scope it, ask the right questions, ship with tests, defend in review*

## After Week 16 — senior stretch track

- Build 2–3 of the **enterprise Net\* specs** (start order: NetAuth0 early, then NetLinear/NetShopifyLite), always pasting the Shared Engineering Standards section
- Then one **polyglot capstone** from C1–C10 (AtlasPay for correctness, Bazaar for scale, MissionControl for ops) — deliberately over-scoped; cutting scope with reasons is the senior lesson
- OSS reading track: one deep read/month (masterumami → masteridur → … → mastercal/mastersupa)
- Tier 4 .NET systems (netauth, netdrop, netintercom, netairag via netsnapshot) as monthly reading

## Standing rules

- One project at a time per track — the collection has ~90 projects; the plan uses ~20, the rest are reference
- Never explain-me-first: attempt every answer before Claude gives it; wrong answers are the curriculum
- The daily log is sacred — it feeds flashcards, Friday vivas, and interview stories
- Sustainable 48 hrs/wk beats heroic 60; burnout kills 16-week plans

## Key reference docs (mobile reading rotation)

- `claude docs\production-code-best-practices.md` + `worked-examples-junior-to-senior.md` (and the expanded `gptdocs` versions — use the workbook loop: cover the fix, write your own first)
- `.NET interview reference` (13 sections; ★ = near-guaranteed questions)
- `master plan\00-PROJECT-LADDER.md` for full tier tables and housekeeping flags
