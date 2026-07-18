# Master Learning Plan

**Who this is for:** Eli — 4 years of SWE employment, but the real skills were carried by coworkers. That's not a character flaw; it just means the fundamentals were never forced. This plan forces them, honestly and fast.

**Goal:** Genuinely mid-level web developer in ~16 weeks. Ships features end-to-end in unfamiliar codebases, tests by default, debugs from symptoms, defends decisions, and supervises AI-written code instead of being carried by it.

**Time budget:** 8 hrs/day, 6 days/wk. Split into **6 hrs desk** (deep work at the computer) and **2 hrs mobile** (phone/tablet while waiting on deliveries/rides — interruptible 5–15 min chunks).

**Method:** This merges your three plans in `claude docs`: Plan 1 (project-first) is the spine, Plan 2 (Socratic) fills the mobile hours, Plan 3 (diagrams) bookends every ticket. Projects come from `00-PROJECT-LADDER.md` in this folder — work the tiers in order, never skip the exit criteria.

---

## The daily template

### Desk block — 6 hrs (at home, before/after gig shifts)

| Time | Activity |
|------|----------|
| 2.5 hrs | Ticket work in the current project: branch → code → tests → PR |
| 1 hr | PR defense with Claude: submit the diff, answer "why" questions until it merges (Plan 2 style) |
| 1.5 hrs | Second ticket or feature work continuation |
| 30 min | Update the diagrams your change touched (Plan 3 rule: PRs must keep diagrams true) |
| 30 min | Daily engineering log: what broke, what you learned, tomorrow's first move |

### Mobile block — 2 hrs (during gig waiting time)

Everything here must survive being interrupted mid-sentence. No coding, no setup, no flow-state work.

| ~Time | Activity |
|-------|----------|
| 30 min | Flashcards — spaced repetition on concepts from your log (use Anki; later, your own `ankijs` once you've fixed it up in Tier 2 — studying on the tool you built is the loop closing) |
| 45 min | Reading: `JSTut` / `antigravupskill` / `csharptut` topics tied to this week's project, or `worked-examples-junior-to-senior.md` one example at a time |
| 30 min | Socratic voice/chat session with Claude on your phone: "Interrogate me about the codebase I'm working in. Never explain before I attempt. Keep a scorecard." |
| 15 min | Read tomorrow's ticket; mentally place it on the architecture diagram (Plan 3's "point to the components before opening code") |

The mobile block is where theory sticks; the desk block is where skill forms. Don't swap them — reading at the desk wastes deep-work hours, and coding on your phone wastes both.

---

## Phases

### Phase 0 — Setup (Days 1–2, not a full week)

Free disk space first (the drive is nearly full — delete `node_modules` from inactive projects with `npx npkill`; likely recovers tens of GB). Install the .NET SDK (none of the .NET projects have ever been compiled). Delete/archive the empty and duplicate folders flagged in the ladder doc. Set up: VS Code + Mermaid preview, Anki, a Git host for your PRs.

### Phase 1 — Honest baseline (Weeks 1–2) · Tier 0 projects

Run and modify **job track**, **.netpastebin**, **buildgum**, **recipegen-app**. For each: get it running, trace one request end-to-end, write the trace doc from memory, have Claude grade it, then do 3–5 small tickets (add an endpoint, fix validation, write a missing test). No shame week: if `async/await`, SQL joins, or HTTP semantics feel shaky, that's exactly what the mobile reading hours target.

**Exit criteria:** You can take a small unfamiliar repo from clone → running → shipped PR in under a day, and verbally walk any endpoint without notes.

### Phase 2 — Guided fundamentals (Weeks 3–6) · Tier 1 projects

Work **newcodexJS** (pick ~6 of the 20 apps, ascending), then two **grokbuild** projects (start with ecommerce, then support). These were built to teach — heavy comments, learner-oriented structure. Ticket workflow from Plan 1: Claude writes Jira-style tickets, you ship on branches, Claude reviews like a strict senior. Every feature starts with a drawn ERD/sequence diagram that Claude critiques *before* you code.

**Exit criteria:** 8–10 reviewed PRs merged across 3+ codebases; you can pick up an arbitrary ticket in a learner-scale codebase and ship it in a day.

### Phase 3 — Ownership + C# on-ramp (Weeks 7–10) · Tier 2 projects

Two tracks in parallel. **JS track:** finish **buildCRMPYJS** (it's half-scaffolded — completing someone's unfinished work is real job practice), then fix up **ankijs** until you'd actually study on it daily. **C# track:** **buildjira → .nethris → .netzen** (it ships its own `docs/upskill` curriculum — follow it) → **buildasana** for clean architecture. Add one weekly **cold-read**: open a Tier 2 OSS clone (**masteridur**) and write its onboarding doc yourself — reading unfamiliar code is the single most job-like skill.

**Exit criteria:** Comfortable shipping in both TS and C# stacks; ankijs is your live study tool; you can map an undocumented medium repo in ~2 days.

### Phase 4 — The hard skills (Weeks 11–14) · Tier 3 projects

Pick **4 projects, one per theme** — depth beats coverage:

1. Multi-tenancy: **grokbuildmultitenantproject** (tenant-isolation bugs are the classic interview story)
2. Background jobs/queues: **buildanalytics** or **buildScedulingPYJS** (BullMQ, timezones, recurrence)
3. Realtime: **buildwhiteboard** (CRDT) or **.netslack** (SignalR)
4. Monorepo + CI/CD: **grouphelpdesk** — Dockerize, deploy it somewhere real (Fly.io/Railway), add logging + Sentry, run a mock incident + postmortem (Plan 1, Week 11)

Add the **AI-delegation week** here (Week 13 or 14): for one full week Claude implements your tickets and your only job is reviewing its diffs, catching planted bugs, and interrogating it — that's the on-the-job AI skill trained explicitly.

**Exit criteria:** You've shipped in a codebase with queues, one with realtime, one multi-tenant; you deployed and monitored a real service; you caught planted bugs in AI diffs.

### Phase 5 — Capstone + packaging (Weeks 15–16) · Tier 4

Choose **one** capstone: **buildecom** (Stripe Connect marketplace — has never been run; making it run is part of the test) or **vg** (payroll/EOR platform with per-file explanation docs). Onboard, ship one vertical feature, then have Claude red-team it (security, load, edge cases) and run the design-debate week from Plan 1/2 (six decisions, argued in writing → `DECISIONS.md`).

Then package: polish 2 repos for public GitHub (README, CI badge, deployed demo, diagram set), write the one-page "how I work with AI" doc, and run three mock interviews with Claude: codebase walkthrough, live debugging on an unseen repo, CRUD systems design.

**Exit criteria — the bar:** Given a strange repo and a vague ticket, you scope it, ask the right questions, ship it with tests, and defend your choices in review.

### Ongoing after Week 16 (stretch)

The Tier 4 .NET systems (**netauth**, **netdrop**, **netintercom**, **netairag** via its **netsnapshot** step-by-step snapshots) and the big OSS clones (**mastercal**, **mastersupa**, **masterzulipPY**...) become your senior-track reading. One deep read per month is plenty.

---

## Weekly rhythm

Six workdays: five full 8-hr days + one lighter day (4 hrs: Friday-style retro, viva, and flashcard backlog). Every Friday: Claude runs a 45-min oral exam from your scorecard's weak areas, lists recurring weaknesses, and adjusts next week's tickets to target them. Every Sunday (or your day off): rest. Burnout kills 16-week plans; a sustainable 48 hrs/wk beats a heroic 60.

## Rules that make this work

1. **You type the fix.** Claude builds codebases, writes tickets, and reviews — but during ticket work, your hands write the code (until the designated AI-delegation week).
2. **Never explain-me-first.** In every Socratic session, you attempt the explanation before Claude gives it. Wrong answers are the curriculum.
3. **Diagrams or it didn't happen.** Every feature starts with a drawing and every PR updates one.
4. **One project at a time per track.** The collection has ~90 projects; this plan deliberately uses ~20. The rest are reference material, not obligations.
5. **The log is sacred.** 30 min daily. It feeds your flashcards, your Friday viva, and eventually your interview stories.

## Progress tracker

Copy this into a new file each week:

```
Week N — Phase X — Project(s): ______
PRs merged: __  |  Tickets shipped: __  |  Cold-read hours: __
Viva score / weak areas: ______
Next week's targeted weakness: ______
```
