# Ways of working

Four habits that apply to every phase. They matter more than any single feature.

---

## 1. Version control from the start

This repo is already a Git repository on GitHub — clone it and work here.

- Commit often, in small logical chunks, with messages that say *what changed and
  why*.
- Push your work to the remote regularly. The repo is public, so never commit
  secrets (tokens, API keys).
- Keep everything in the repo — no zipped folders.

Why: it's how every project and team works, and it's a safety net when something
breaks.

📖 See *Git & version control* in [RESOURCES.md](RESOURCES.md).

---

## 2. Understand what you ship — including AI output

You can use AI freely; think of it as a fast junior you direct and review.

- Aim to understand every line you commit. If you can't explain one yet, that's a
  sign to read up before moving on.
- When an AI proposes an architectural change, record the decision in your own
  words (see ADRs below) rather than accepting it as-is.

The point isn't "don't use AI" — it's that you're the one who understands and
owns what ships.

---

## 3. Keep short decision notes (ADRs)

When you make a non-trivial choice — which database, which pattern, polling vs.
webhooks, which LLM provider — write a short note on it, before or as you decide.

- Keep them in [`docs/adr/`](adr/) as `NNNN-short-title.md`. There's a
  [template](adr/TEMPLATE.md), but any format is fine.
- Note the main options you considered and why you chose what you did.

It's a simple way to make your reasoning explicit, and it's good practice for the
kind of reasoning a thesis asks for (see [THESIS.md](THESIS.md)).

📖 See *Architecture Decision Records* in [RESOURCES.md](RESOURCES.md).

---

## 4. Build it simple first, then refactor

Don't apply design patterns up front; added before they're needed, they're just
another kind of clutter.

1. Get it working, even if it's rough.
2. Notice where the code becomes hard to change.
3. Then refactor with the right tool, and note why.

Arc B is built around this: you let a single command-handler class grow, then
break it up with the Command pattern once the awkwardness is real. (More in
[Arc B](phases/arc-b-well-built-and-thinking.md).)

---

## A habit that pays off: a short note per phase

At the end of each phase, write a paragraph (in a `JOURNAL.md` or the README) on
what you built and why. Writing clarifies understanding, and you build the habit
of writing about your own work — useful for interviews, and for your thesis.

---

## In short

> Use AI, build it simple, refactor when it gets awkward, keep short notes on
> real decisions, commit everything — and understand what you ship.
