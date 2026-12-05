# Takao Hirosue

**Enterprise IT Architect (SAP Infrastructure) / AI Agent Workflow Builder**

## In one paragraph

I am an enterprise IT architect (SAP infrastructure) in Japan. For the past
year I have run my daily operations — family life management, residential
real estate leasing, and a digital-products business — on a multi-agent AI
setup built on Claude and Gemini Ultra, with scheduled monitoring, logged
decisions, and human review before anything is sent or bought. My
representative work is a rule-based condition-design toolkit for pet-friendly
detached rentals, built from a real lease case and commercially released in
Japan as a paid toolkit (the method is documented in English on GitHub). I want to bring the same production
workflows to Grok Build and Grok Bot, evaluate them against my current stack,
and give the team concrete, architecture-level feedback from real operational
use, including Japanese-language operations.

---

I design and lead SAP infrastructure (Basis, HANA, RISE with SAP, SAP BTP) for
enterprise systems by day. Outside of work, I run my daily operations — family
life management, residential real estate leasing, and a small digital-products
business — on a multi-agent AI setup, and I publish practical toolkits based on
that experience.

## What I do

- **Enterprise architecture** — SAP Basis / infrastructure design, S/4HANA
  migration planning, and operations design for large-scale enterprise systems.
  Team lead and manager.
- **AI agent operations** — I run a two-model AI stack (Claude + Gemini Ultra)
  as an always-on operations layer: agents handle scheduling, document work,
  research, monitoring, and content production under my review.
- **Digital products** — I design and sell practical toolkits for individual
  real estate owners in Japan, built from my own leasing cases.

## How my AI agent setup is organized

```mermaid
flowchart TD
    U[Me: decisions & final review] --> O[Orchestration layer<br/>Claude - command, drafting, execution]
    O --> G[Gemini Ultra<br/>strategy consultation & second opinion]
    O --> A[Life management<br/>family schedules, school & lesson logistics,<br/>health and household admin]
    O --> B[Real estate operations<br/>lease condition design, tenant case analysis,<br/>document drafting]
    O --> C[Digital products<br/>toolkit design, articles, sales operations]
    O --> M[Scheduled monitoring<br/>price watches, inbox & calendar checks,<br/>daily briefings]
    G -. cross-check .-> O
```

Key design principles of this setup:

- **Primary sources win.** Agent output is always cross-checked against source
  documents before it is used or sent.
- **Human decides, agents execute.** Anything that leaves the house (messages,
  purchases, applications) passes my review first.
- **Everything is logged.** Decisions, state, and handovers are kept in writing
  so any agent session can pick up where the last one stopped.

## Published work

- **pet-friendly-rental-toolkit (this GitHub)** — English documentation of a
  rule-based condition-design method for pet-friendly detached rentals:
  design method, parameters, and prompt design, plus a working browser
  simulator. (Link to repo once published.)
- The underlying method is also commercially released in Japan as a paid
  toolkit and book for individual landlords. In line with a strict
  separation between my real-name developer activity and that business,
  no product links or pen-name contacts are listed here.

## Why I am interested in Grok

I already run production-like personal workflows on two AI platforms. I want to
evaluate Grok Build and Grok Bot as a third execution layer for the same
workflows — and feed back concrete, architecture-level findings from real
operational use: where agent orchestration breaks, what context handling feels
like at scale, and how the tools behave in non-English (Japanese) operations.

## Contact

- Via GitHub only. (A developer X account, once created, will be linked
  here — no other accounts are listed, by design.)
