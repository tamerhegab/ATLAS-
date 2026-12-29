# ATLAS

**A local-first AI coordination system I designed and run for my own day-to-day work** — a coordinator agent, a persistent knowledge base, a human approval gate, and a growing set of small apps it builds and operates on my behalf.

![ATLAS command center concept](media/dashboard-command-center.png)

## What it is

ATLAS is a coordinator agent that sits in front of a local LLM runtime, a searchable knowledge base, and a set of tools. It plans and executes day-to-day work — research, drafting, monitoring, building small internal apps — and routes anything consequential (spending money, messaging someone externally, submitting a job application) to me for explicit approval before it runs.

It runs on my own hardware, reachable from my phone via a Telegram bot and over a private Tailscale network, with a dashboard for status and approvals.

## Why I built it

I wanted an assistant that:

- **Runs mostly on local inference** — control over my own data, no per-token cost for routine work
- **Has durable memory** — decisions and project context persist across sessions instead of resetting every chat
- **Is honest about state** — a draft is a draft, not a completion, and it says so
- **Actually ships things** — the test I care about isn't "can it talk about it," it's "did it build it and is it running"

## What it's actually shipped

ATLAS doesn't just answer questions — it builds and operates the small apps I use day to day:

| Project | What it does |
| --- | --- |
| **GymBro** | A workout/nutrition PWA — baseline strength testing, logging, progress tracking — installed on my phone |
| **Resume builder** | Tailors and formats resumes per job application |
| **Job-search pipeline** | Tracks and automates parts of a Bay Area job search |
| **ATLAS Voice** | A voice-driven front end for the same coordinator |
| **Telegram bot** | Lets me direct and check in on ATLAS from my phone, outside the dashboard |

Each app is packaged as an installable PWA and served over a private network, not a public cloud deployment.

## Architecture

```mermaid
flowchart TD
    U[Me] --> C[ATLAS coordinator]
    C --> K[Knowledge base — Obsidian vault]
    C --> M[Local model runtime]
    C --> T[Tools / sub-apps]
    C --> D[Dashboard]
    T --> G[Approval gate]
    G --> U
```

| Component | Role |
| --- | --- |
| Coordinator | Interprets goals, plans, delegates, reports back in plain language |
| Knowledge base | An Obsidian vault — SOPs, decisions, project state, all searchable |
| Model runtime | Local inference, split across a couple of local serving stacks depending on the model |
| Tools / sub-apps | Scoped, single-purpose task apps (see table above) |
| Dashboard | Status, task queue, and approval surface |
| Approval gate | By design, anything that spends money, messages someone externally, or applies to a job needs my explicit okay first |

More detail on how this is designed and why:

- [`docs/architecture.md`](docs/architecture.md) — component responsibilities and design tradeoffs
- [`docs/governance.md`](docs/governance.md) — approval tiers and what requires human sign-off
- [`docs/documentation-standards.md`](docs/documentation-standards.md) — how I keep the system honest about what it has/hasn't actually done
- [`examples/agent-handoff.md`](examples/agent-handoff.md) — a worked example of a task contract between the coordinator and a sub-task

## What this repo is (and isn't)

This is a **documentation and design showcase**, written for anyone who wants the real story of how ATLAS is built and why — not a distribution of the running application. It intentionally contains no source code, no credentials, and no private configuration.
