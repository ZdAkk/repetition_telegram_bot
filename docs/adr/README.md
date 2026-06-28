# Architecture Decision Records (ADRs)

An ADR is a short note that captures one significant decision: the situation, the
options you weighed, what you chose, and what it commits you to. It's a common
practice on real teams — a simple way to make your reasoning explicit and keep a
record you can look back on.

## Why keep them

- Makes your reasoning explicit — writing the options down nudges you to consider
  alternatives.
- Gives you a record: weeks later, "why did I use webhooks?" has a written
  answer.
- Good practice for a thesis — the same kind of reasoning you'll document there
  (see [THESIS.md](../THESIS.md)).
- When you use an AI's suggestion, writing the note yourself is a quick check
  that you actually understand it.

## How to write one

1. Copy [`TEMPLATE.md`](TEMPLATE.md) to `docs/adr/NNNN-short-title.md`
   (e.g. `0003-postgres-vs-sqlite.md`), numbered in order. The template is just a
   starting point — any format is fine.
2. Keep it short — half a page is plenty. The thinking matters more than the
   length.
3. Commit it with the change it describes.
4. Decisions change. When a later note supersedes an earlier one, mark the old
   one as superseded and link forward rather than deleting it.

## What to aim for

Note the main options and a real reason for your choice. "It was the default" is
a fine reason — if you can say why it was the right default and what you gave up.

## Examples of decisions worth a note

Not a checklist — just the kinds of choices that tend to be worth recording as
you go:

- Why a Telegram bot, and why Spring Boot (Phase 1)
- How secrets / API keys are handled (Phase 2)
- Postgres vs. SQLite vs. a file; why SM-2 and its limits (Phase 3)
- Each design pattern you introduce (Phase 4)
- LLM provider, and how card-generation failures are handled (Phase 5)
- Grading approach and its failure modes (Phase 6)
- Deployment approach (Phase 7); webhooks vs. polling and proxy choice (Phase 8);
  backup strategy (Phase 9)

## Further reading

- Michael Nygard, *"Documenting Architecture Decisions"* (the original 2011
  post).
- [adr.github.io](https://adr.github.io/) — templates and examples.
