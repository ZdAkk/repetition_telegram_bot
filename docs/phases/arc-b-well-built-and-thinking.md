# Arc B — Make it well-built and make it think

Goal: turn the working prototype into cleaner architecture, and add real AI. By
the end you have a clean, pattern-based, AI-native application.

> Order matters: **refactor first (Phase 4), then add AI (5–6).** A clean
> structure first makes the new capabilities easier to add.

---

## Phase 4 — The refactor (the design-patterns phase)

**Goal:** improve the structure now that the rough version has shown you where it
strains — each pattern introduced because a real problem calls for it, not for
its own sake.

By now the single command-handler class has grown into a large `switch`, with the
SM-2 logic tangled into it. That's the cue to refactor.

**Build (refactor — no new features):**
- **Command pattern** — each `/command` becomes its own class implementing a
  `BotCommand` interface, registered in a dispatcher. Removes the large central
  class. (This is the textbook case for Command.)
- **Strategy pattern** — put scheduling behind a `Scheduler` interface with an
  `Sm2Scheduler` implementation, so you can swap algorithms later without touching
  anything else. (This is the seam FSRS plugs into in Arc D.)
- **Facade** — a single `StudyService` the bot layer talks to, hiding the
  orchestration of scheduler + repository. Keep the bot layer thin.

**Hints:**
- In Spring, a clean way to register commands: make each `BotCommand` a
  `@Component`, inject `List<BotCommand>` (Spring collects them all), and build a
  `Map<String, BotCommand>` keyed by the command word. A new command is a new
  class with no edits to the dispatcher — the Open/Closed Principle in practice.
- Don't add abstractions you don't need yet. Three patterns, each with a reason.
- Refactor in small commits, and keep the bot runnable after each step —
  refactoring means behavior stays the same.

**Design focus:** where **SOLID** becomes concrete:
- *Single Responsibility* — splitting the large class.
- *Open/Closed* + *Dependency Inversion* — you now depend on the `Scheduler`
  interface, and Spring injects the implementation.

**Where AI helps / won't:** good for the mechanical parts of a refactor (moving
methods, generating the boilerplate classes). You decide the structure — adding
abstractions you can't justify is the opposite of the point here.

**Learn:** the Command, Strategy, and Facade patterns; SOLID; what "program to an
interface" buys you (testability, swappability).

**Read:**
- **John Ousterhout, *A Philosophy of Software Design*** — short, and the spine of
  this arc ("deep modules," information hiding).
- The relevant chapters of the **Gang of Four** *Design Patterns* as a reference
  (Command, Strategy, Facade — and, soon, Adapter, Decorator).
  [refactoring.guru](https://refactoring.guru/design-patterns) is a friendlier
  companion; *Head First Design Patterns* is Java-based.
- A few chapters of **Robert C. Martin's *Clean Code*** — read it critically;
  some of its advice is contested and parts conflict with Ousterhout.

**Worth recording:** a short note per pattern, naming what you considered instead.
If you read both Ousterhout and Martin, note where you agree or disagree with each
and why — they sometimes conflict, which makes the comparison useful.

**Done when:** adding a hypothetical new command needs a new class and no edits to
the dispatcher; swapping the scheduler touches one line of wiring; the bot behaves
exactly as before.

**Time:** ~1–2 weeks.

---

## Phase 5 — It writes your cards for you (AI enters)

**Goal:** real LLM integration, and the engineering around an unreliable
component.

**Build:** `/generate` — paste a paragraph of notes (later: a PDF), and the bot
calls an LLM to produce Q/A flashcards, which you approve before they're saved.

**Hints:**
- Define an `LlmClient` interface first, then write one implementation
  (`OpenAiAdapter` / `AnthropicAdapter` / `OllamaAdapter`). The rest of your code
  shouldn't know which model it's using — a clear use of the **Adapter pattern**.
- Ask the model for **structured output** (JSON), then parse it safely and
  validate it. Assume it will sometimes return garbage, prose around the JSON, or
  the wrong shape — handle that rather than crashing.
- Put a **human-approval gate** between generation and saving (inline buttons
  again). Good UX, and it keeps you in the loop on what gets saved.
- Keep the prompt in a file/constant you can iterate on, not buried in code.

**Design focus:** **Adapter pattern** — isolate the vendor behind your own
interface so providers are swappable (and so Arc D can drop in a local model with
little churn).

**Where AI helps / won't:** the API call itself is easy. The parts that take real
work start here: prompt design, getting reliable structured output, handling the
model misbehaving, and the approval flow.

**Learn:** LLM API basics (messages, tokens, temperature); structured/JSON output
and why you validate it; prompt design as an engineering task.

**Read:** your chosen provider's API docs; a prompt-engineering primer; the
concept of structured outputs. See [RESOURCES.md → AI / LLM](../RESOURCES.md).

**Worth recording:**
- Which LLM provider, and why (cost, quality, privacy, local vs. cloud).
- The card-generation prompt and how failures are handled.

**Done when:** you paste notes, get reasonable draft cards, approve/reject each,
and approved ones persist — and a malformed model response produces a graceful
message, not a stack trace.

**Time:** ~1–2 weeks.

---

## Phase 6 — It grades you, and it controls its costs

**Goal:** free-text grading by LLM, plus a first taste of measuring an AI's
quality and controlling its cost.

**Build:**
1. **Free-text answers.** Instead of self-rating, you type an answer; an LLM
   judges whether it's correct and explains what you missed. Feed that back into
   SM-2.
2. **A caching layer** so you don't pay to grade the same answer twice.

**Hints:**
- **Decorator pattern:** wrap your `LlmClient` in a `CachingLlmClient` (and maybe
  a `RateLimitingLlmClient`) that adds behavior without the rest of the code
  knowing — motivated by the actual cost.
- Cache key = a hash of (question + answer + model + prompt version). Think about
  invalidation now, not later.
- *Optional:* **Observer** — emit a "card reviewed" event that a stats updater
  listens for, decoupling analytics from the review flow. Spring provides this via
  `ApplicationEventPublisher`.

**The measurement bit:** semantic grading is genuinely tricky.
How do you grade fairly? When is the model too lenient or too harsh? Measure it:
grade ~20 answers yourself, have the model grade the same 20, and write up where
and why they differ. You're generating real data by using your own app.

**Design focus:** **Decorator** (and optionally **Observer**) — adding
cross-cutting behavior (caching, rate-limiting, analytics) without touching core
logic.

**Where AI helps / won't:** it can write the caching boilerplate. Deciding what
"correct grading" means and measuring the gap is the part that's yours.

**Learn:** the Decorator (and Observer) patterns; "LLM-as-a-judge" and its known
biases (verbosity bias, position bias, self-preference); caching strategies and
keys.

**Read:** "LLM-as-a-judge" overview + its biases (e.g. Zheng et al., 2023);
automated short-answer grading as a problem. See [RESOURCES.md](../RESOURCES.md).

**Worth recording:** the grading approach and its failure modes, with your small
20-answer evaluation attached (a table of human vs. model verdicts and your
analysis of the disagreements).

**Done when:** you answer in free text and get a fair, explained verdict that
updates the schedule; repeated identical gradings hit the cache (visible in logs
or cost); and your evaluation write-up exists.

**Time:** ~2 weeks.

---

## ◆ Stopping point #2

You now have a clean, pattern-based, AI-native application with a small evaluation
of its AI behavior — portfolio-grade, and good practice at the kind of evaluation
a thesis involves.

When you're ready to get it off your laptop: **[Arc C — Make it real
→](arc-c-make-it-real.md)**
