# Spaced-Repetition Telegram Bot — Staged Build Guide

A staged guide to building one project end to end: an AI study bot you actually
use, taken across the whole stack — from a local prototype to a deployed,
operated service. Java is the starting point; the project moves into other tools
(a database, Docker, a server, networking, AI) as it needs them.

> This repository is both the guide and the workspace: the guidance lives in
> [`docs/`](docs/), and your code grows alongside it (`src/`, `pom.xml`,
> `Dockerfile`, …) as you work through the phases. It's already a public Git repo
> on GitHub — clone it and work here; just keep secrets (tokens, API keys) out of
> it.

---

## The project

**An AI-powered spaced-repetition study bot on Telegram.**

You message it, it quizzes you on your own material, and it uses a memory-science
algorithm (SM-2) to decide *when* to show you each card again. Later it can
generate cards from your notes and grade free-text answers with an LLM.

Why this project:

- It's a chat bot, so it has to **stay running and be reachable** — which brings
  in Linux, networking, DNS, Docker, deployment, and day-two operations as the
  project needs them.
- It has **real math at its core** (SM-2, and later a fittable memory model).
- **AI is part of the core** — it generates and grades — not an add-on.
- It's **useful to you** as a student, and it builds habits that help with your
  **thesis** (see [`docs/THESIS.md`](docs/THESIS.md)).

Pick a name for it before you start — it's yours. This guide just calls it
*the bot*.

---

## How to use this guide

The work is grouped into four **arcs**. You can stop at the end of any arc and
have something complete. The first arc is small; complexity ramps up only if you
continue. Arc D is open-ended.

There's no deadline. Time estimates assume roughly 6–10 hours/week; adjust to
taste.

### Order

1. Read [`docs/RULES.md`](docs/RULES.md) — four habits that apply to every phase.
2. Skim [`docs/adr/README.md`](docs/adr/README.md) so you know what a decision
   note is before you start keeping them.
3. Start [Arc A, Phase 1](docs/phases/arc-a-make-it-alive.md).
4. Use [`docs/RESOURCES.md`](docs/RESOURCES.md) whenever a phase says "Read."

---

## The map

| Arc | Phases | You ship | Est. (part-time) |
|-----|--------|----------|------------------|
| **[A — Make it alive](docs/phases/arc-a-make-it-alive.md)** | 1–3 | A working, persistent study bot on your laptop | ~1 month |
| **[B — Make it well-built & make it think](docs/phases/arc-b-well-built-and-thinking.md)** | 4–6 | Clean, pattern-based, AI-native architecture | ~1–1.5 months |
| **[C — Make it real](docs/phases/arc-c-make-it-real.md)** | 7–9 | Deployed, reachable over HTTPS, and operated | ~1.5 months |
| **[D — Make it excellent](docs/phases/arc-d-make-it-excellent.md)** | 10–12 | FSRS, RAG, multi-tenancy, and depth | months, open-ended |

There are three natural stopping points (end of Arc A, B, C). Each leaves you
with something complete and demonstrable.

---

## Suggested stack (defaults)

Sensible defaults so you can start without deliberating over the stack. If you
choose differently, note why.

| Concern | Default | Notes |
|--------|---------|-------|
| Language / framework | **Java 21 + Spring Boot 3** | The starting point. |
| Build tool | **Maven** | Gradle is fine too; pick one and move on. |
| Telegram | **[TelegramBots](https://github.com/rubenlagus/TelegramBots) library** | Start here; you'll meet the raw HTTP API at the webhook phase. |
| Database | **PostgreSQL** (in Docker) | SQLite/H2 are fine locally — worth a short note on the choice. |
| Persistence | **Spring Data JPA** | |
| Containers | **Docker + docker-compose** | Arc C. |
| Host | **[Hetzner Cloud](https://www.hetzner.com/cloud)** (~€4/mo) | German, cheap, generous. |
| Reverse proxy / TLS | **[Caddy](https://caddyserver.com/)** | Automatic HTTPS with almost no config. |
| LLM | provider-agnostic via an Adapter | Start with one (Claude/OpenAI/Ollama), swap later. |

---

## Repo layout

```
.
├── README.md            ← you are here
├── .gitignore           ← ready for your future Java/Docker code
└── docs/
    ├── RULES.md         ← the four habits — read first
    ├── RESOURCES.md     ← reading, by topic
    ├── THESIS.md        ← how this helps with your thesis
    ├── adr/
    │   ├── README.md    ← what a decision note is
    │   └── TEMPLATE.md  ← a starting structure → docs/adr/NNNN-*.md
    └── phases/
        ├── arc-a-make-it-alive.md
        ├── arc-b-well-built-and-thinking.md
        ├── arc-c-make-it-real.md
        └── arc-d-make-it-excellent.md
```

Your code (`src/`, `pom.xml`, `Dockerfile`, `docker-compose.yml`, …) joins this
tree as you build.

---

## One habit matters most

You can use AI as much as you like. The one thing to hold onto: **be able to
explain everything you ship, including code an AI wrote.** Everything in
[`docs/RULES.md`](docs/RULES.md) supports that.

The repo is already set up for you — clone it and start with
[Phase 1](docs/phases/arc-a-make-it-alive.md).
