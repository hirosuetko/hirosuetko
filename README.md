# Takao Hirosue

**Enterprise IT Architect (SAP Infrastructure) / AI Agent Workflow Builder**

## In one paragraph

I am an enterprise IT infrastructure architect in Japan. For the past
several months I have run my real operations (family logistics for a
household of five, two rental houses, a small digital-products
business) on a multi-agent AI system with 145 scheduled jobs. In
November 2026 I put Grok Bot in the orchestrator seat of that system.
It worked as an orchestrator and failed on economics: the fleet
reached 97.6% of its weekly shared token pool within days, so I
paused it in a controlled handover, moved the role to Claude, and
kept the records. I am applying to Grok for
Builders to re-run the same architecture on Ultra and publish what
the larger pool changes.

---

I design and lead SAP infrastructure (Basis, HANA, RISE with SAP, SAP
BTP) for enterprise systems by day, as a team lead and manager.
Outside of work I operate the system described above, and I publish
the parts of it that other operators can inspect and reuse.

A note on dates: this GitHub account and my developer X account were
created on 2026-12-06, because I wanted a clean real-name home for
this work. My use of Grok products is older than both accounts and
older than this program: Grok Bot connected on 2026-11-17 and Grok
Build on 2026-11-18.

## What I do

- **Enterprise architecture**: SAP Basis and infrastructure design,
  S/4HANA migration planning, and operations design for large-scale
  enterprise systems.
- **AI agent operations**: a running multi-agent system (currently
  Claude orchestrating, Gemini consulting) with written state files,
  scheduled monitoring, and human approval on every outbound action.
  Aggregate shape: `docs/ops-overview.md` in the repository below.
- **Digital products**: practical toolkits for individual real estate
  owners in Japan, designed from my own leasing cases and sold
  commercially.

## How the operation is organized

```mermaid
flowchart TD
    U[Me: decisions & final review] --> O[Orchestration layer<br/>Claude - command, drafting, execution]
    O --> G[Gemini<br/>strategy consultation & second opinion]
    O --> A[Life management<br/>family schedules, school & lesson logistics,<br/>health and household admin]
    O --> B[Real estate operations<br/>lease condition design, tenant case analysis,<br/>document drafting]
    O --> C[Digital products<br/>toolkit design, articles, sales operations]
    O --> M[Scheduled monitoring<br/>price watches, inbox & calendar checks,<br/>daily briefings]
    G -. cross-check .-> O
```

From 2026-11-24 to 2026-11-27 the orchestration seat was held by
Grok Bot, with Claude restricted to reading and alerting. The
migration back is documented in the field report below.

Design principles, learned from failures (see the taxonomy in the
repository):

- **Primary sources win.** Any figure an agent proposes is checked
  against its source document before use.
- **Arithmetic is mechanized.** Models propose; deterministic code
  computes and verifies.
- **Human decides, agents execute.** Messages, purchases, and filings
  pass my review first.

## Published work

- **[pet-friendly-rental-toolkit](https://github.com/hirosuetko/pet-friendly-rental-toolkit)** —
  the inspectable parts of the operation: a primary-source
  verification harness with a worked trace, a field report on running
  Grok Bot as orchestrator, a failure taxonomy from real incidents, a
  scored Claude/Gemini/Grok benchmark on frozen Japanese business
  tasks, and a deterministic rental condition engine (live demo) that
  serves as the worked example and test dataset.
- The rental method is also commercially released in Japan as a paid
  toolkit and book for individual landlords.

## Why Grok

Context first: I am a Tesla owner (Model Y L) and a paying Grok user
from before this program existed. I follow xAI's product line as a
user, and when I consolidated my operation in November 2026, Grok
Bot was my first choice for the whole stack, not one candidate among
three.

The short version, with dates:

- **Nov 17–23, 2026 — consolidation.** I audited ~84 recurring jobs
  in my operation and compressed them into 15–20 Grok Bot routines,
  to give execution a single owner.
- **Nov 24–27, 2026 — live cutover.** Grok Bot ran as the sole
  execution hub; Claude was restricted to reading and alerting,
  Gemini to public research.
- **Nov 27, 2026 — failover.** At 97.6% of the weekly pool, shared
  across Grok Bot, the Grok app, and Cursor (Premium tier: 4× the
  base pool), I paused the fleet myself rather than let it stop
  mid-write: because the hub held all write authority, an
  uncontrolled stop would have taken every dependent routine down
  together. I failed the role over to Claude the same day and let
  the paid tier lapse at renewal; access
  continues through the current billing period, and I am still
  running Grok against my frozen benchmark on it.

Two honest qualifications. The run was short: reaching 97.6% of the
ceiling within days is the finding, because a production operation
cannot wait for a weekly reset. And the design error was partly mine: I centralized
execution without the quota-aware fallback the design required. Both
points are in the field report
(`docs/grok-bot-operations-report.md` in the repository), along with
the product feedback and the criteria under which Grok Bot returns
to the hub role.

What I am applying for is the re-run: the same architecture on
Ultra-tier headroom (50× the base pool), with consumption logged per
workload class, the results published either way, and Grok Build and
the API scored on the same frozen benchmark the other models run.

## Contact

- X: [@hirosuetko](https://x.com/hirosuetko)
- Or via GitHub.
