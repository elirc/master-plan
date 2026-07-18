# Project Ladder — Easier → Harder

High-level review of every codebase found on the Desktop and in `_Organized Desktop` (reviewed 2026-07-06). Difficulty is rated 1–5 **for you specifically**: 4 YOE on paper, rebuilding fundamentals. Work the tiers in order.

## Tier 0 — Warm-ups (difficulty 1–2)

| # | Project | Location | Stack | Why here |
|---|---------|----------|-------|----------|
| 1 | job track | 08 App And Product Projects | React/Vite + Express + SQLite + JWT | Classic full-stack CRUD with auth — the perfect fundamentals check |
| 2 | .netpastebin | 01 Net Workspaces | ASP.NET Core minimal API (no DB) | Simplest .NET project in the collection |
| 3 | buildgum | 02 Build Projects | React/Vite (frontend only) | UI practice with static data, no backend friction |
| 4 | recipegen-app | 08 App And Product Projects | Next.js 16 + Claude API | Small; one real integration (AI SDK) on boilerplate |
| 5 | AlanAndEliSoccer | Desktop root | Next.js + Tailwind | Trivial content app — skim only |
| 6 | buildsubbox | 02 Build Projects | React (plain JS) | Tiny storefront prototype — skim only |

## Tier 1 — Guided curricula (built to teach, work through in order)

| # | Project | Location | Stack | Why here |
|---|---------|----------|-------|----------|
| 7 | newcodexJS | Desktop root | React + Express/Knex/Postgres | 20 self-contained apps in ascending difficulty — pick ~6, don't do all 20 |
| 8 | grokbuildecommerceproject | Desktop root | Express/Prisma/Postgres + React | Learner-commented full-stack e-commerce |
| 9 | grokbuildsupportproject | Desktop root | Same stack | Ticketing + KB; workflow + RBAC |
| 10 | grokbuildhrproject | Desktop root | Same stack | Leave workflow, reviews, RBAC |
| 11 | grokbuildorderproject | Desktop root | Same stack | Transactions + status workflows |

Reference-only (read, don't run): newcodecjs2 (5 SaaS clones, static), newcodex3 (14 reference apps), netsnapshot / netsnapshot1 (complex apps broken into ordered snapshots — save for Tier 3/4 reading).

## Tier 2 — Mid-tier ownership (difficulty 3)

| # | Project | Location | Stack | Why here |
|---|---------|----------|-------|----------|
| 12 | appmakertrack | 08 App And Product Projects | Next.js 15 + Prisma/SQLite | Kanban + time tracking; realistic mid-level scope |
| 13 | buildjira | 02 Build Projects | ASP.NET Core (JSON persistence) | CRUD + board UI; gentle C# on-ramp |
| 14 | buildCRMPYJS | 02 Build Projects | Express/Prisma/Postgres + React | Standard CRM patterns; partially scaffolded — finish it |
| 15 | ankijs | Desktop root | React + Dexie + Supabase | Your own flashcard app — offline-first sync; also a study tool |
| 16 | .nethris | 01 Net Workspaces | ASP.NET Core + EF/SQLite + React | HRIS with approval workflow; easy setup |
| 17 | .nettrello | 01 Net Workspaces | ASP.NET Core (in-memory) + React | Optimistic concurrency is the one hard idea |
| 18 | .netzen | 01 Net Workspaces (project is in `support-ticketing-app\` subfolder) | ASP.NET Core + SignalR + React | Has its own `docs/upskill` curriculum — best-documented .NET project |
| 19 | buildasana | 02 Build Projects | ASP.NET Core clean architecture (in-memory) + React | Clean-architecture practice without DB friction |
| 20 | .netgum | 01 Net Workspaces | .NET 8 clean architecture + EF/SQL Server | Checkout/licensing logic, fake payment adapters |
| 21 | eliapplybot | 08 App And Product Projects | TS Chrome extension (MV3) | Different architecture (extension + DOM detection) |
| 22 | masteridur (read) | 03 Master Projects | MERN | First real OSS codebase to study — well-organized, learnable size |

## Tier 3 — Advanced (difficulty 4)

| # | Project | Location | Stack | Why here |
|---|---------|----------|-------|----------|
| 23 | grokbuildmultitenantproject | Desktop root | Express/Prisma + React | Tenant isolation — the classic mid-level skill gap |
| 24 | grokbuildppmproject | Desktop root | Same | Deep domain hierarchy + audit logs + bulk ops |
| 25 | buildanalytics | 02 Build Projects | Express/Prisma + Redis/BullMQ + Playwright | Background jobs, RBAC, real test layers |
| 26 | buildScedulingPYJS | 02 Build Projects | Express/Prisma + Redis/BullMQ | Timezones, recurrence, slot generation — conceptually hard |
| 27 | buildwhiteboard | Desktop root | React + Yjs + WebSocket | CRDT real-time sync |
| 28 | .netslack | 01 Net Workspaces | ASP.NET Core + SignalR + EF/SQLite | Realtime chat in C# |
| 29 | netlinear | Desktop root | .NET 8 + MediatR + React | CQRS-lite, state machines, optimistic concurrency |
| 30 | netnotion | Desktop root | .NET 8 + EF (JSONB) + React | Recursive block tree, permission inheritance |
| 31 | grouphelpdesk / antihelpdesk | 08 App / 07 Anti Projects | TS monorepo + Prisma, Docker, CI | Monorepo + RBAC + CI/CD; anti- version adds multi-tenancy |
| 32 | skillforgejs | Desktop root | Next.js + Prisma + Auth.js + CodeMirror | SRS scheduler + code sandbox — your learning-platform build |
| 33 | buildaffiliate | 02 Build Projects | Turborepo: Next.js + Fastify + Redis | Multi-service coordination, attribution logic |
| 34 | buildevent | Desktop root | Monorepo: Next.js + Fastify + Prisma + Redis + Stripe | Concurrency + payments + QR check-in |
| 35 | netdocu / netshop | Desktop root | .NET 8 clean architecture + observability | E-signature workflows; e-commerce state machines |
| 36 | eliapplybot-python | 08 App And Product Projects | Python + Playwright + FastAPI | Browser automation + adapter pattern; your Python entry point |
| 37 | hnrandom ("AI Observer") | 08 App And Product Projects | Express + DuckDB + OpenTelemetry | Observability domain — niche but valuable |
| 38 | buildagenthelpdesk / buildagentteaching(+GEM) | 02 Build Projects | Next.js monorepo + Prisma | Very large domain surfaces; GEM variant uses SQLite (easier setup) |
| 39 | .netvg / buildantigVG | 01 Net Workspaces / 02 Build Projects | .NET layered / NestJS + Prisma | EOR domain: payroll, contracts, compliance |

## Tier 4 — Capstone tier (difficulty 5)

| # | Project | Location | Stack | Why here |
|---|---------|----------|-------|----------|
| 40 | buildecom | 02 Build Projects | Next.js RSC + Prisma + Redis + Stripe Connect | Most production-shaped JS project; never been run — getting it running is part of the exercise |
| 41 | vg (Velocity Grid) | 09 Grav And VG Projects | Next.js + Prisma + Redis/BullMQ | Broadest feature set in the collection; per-file explanation docs |
| 42 | HNJOBTRACK | 08 App And Product Projects | FastAPI + Next.js + Supabase + OpenAI | Two services, scheduled jobs, RLS, AI parsing |
| 43 | .netcalendy | 01 Net Workspaces | .NET 9 DDD/CQRS + Testcontainers | Heaviest architectural pattern load |
| 44 | netauth | Desktop root | .NET 8 OAuth2/OIDC provider | Protocol-level auth — read after using auth many times |
| 45 | netdrop | Desktop root | .NET 8 + MinIO + RabbitMQ | Chunked uploads, dedup, async pipelines |
| 46 | netintercom | Desktop root | .NET 8 + SignalR + Hangfire | Realtime + routing + SLA timers integrated |
| 47 | netairag | Desktop root | ASP.NET Core + RAG + agents | AI ops platform; use netsnapshot's 15 ordered snapshots to study it |

## OSS reading track (03 Master Projects — read, don't modify)

Study order: **masterumami → mastermorphic → masterrnative** (small) → **masteridur, masterlink, masternext, mastershadcn, MasterStore, mastertypebot, masterpostiz, masterpre** (moderate) → **masterdub, masterplane, masternovu, masterform, mastertea, mastertool, mastertwenty, masterflag, masterhop, masterpload, masterpaper, mastermayan, masterindicoPYJS** (hard) → **mastercal, masterdidy, masterfinisc, mastermatter, masteropenedxPYJS, mastersaleorPY, mastersupa, masterzulipPY** (very hard; read-only). Most already contain `docs/upskill`-style learning folders.

## Tutorial/reference material (mobile-friendly reading)

`JSTut`, `csharptut`, `antigravupskill` (150-topic curriculum), `claude docs\production-code-best-practices.md`, `claude docs\worked-examples-junior-to-senior.md`.

## Housekeeping flags

Empty or stub: `master555`, `recipegen`, `10 New Folders`, `Amasterplan`. Duplicates: `masterinfisical` ≈ `masterfinisc`; `recipegen-temp` ≈ `recipegen-app`. Not code: `resume`, `11 Loose Files`. Unreviewed (folder scans timed out): `04 JavaScript Training`, `05 Numbered Experiments`, `06 AI And Learning`, `12 Other Projects` — list them with `dir` in PowerShell when convenient. All .NET projects likely never compiled (`dotnet` wasn't on PATH when they were generated) — install the .NET SDK before Tier 2. Your disk is nearly full — deleting `node_modules` folders from projects you aren't actively running will free many GB (`npx npkill` makes this easy).
