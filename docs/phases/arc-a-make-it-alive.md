# Arc A — Make it alive

Goal: get from nothing to a running, useful bot on your laptop. Keep it simple.
By the end of this arc you have a working, persistent study bot.

> Read [`../RULES.md`](../RULES.md) first; every phase assumes those habits.

Each phase follows the same shape: **Goal → Build → Hints → Design focus →
Where AI helps (and won't) → Learn → Read → Worth recording → Done when → Time.**

---

## Phase 1 — It responds

**Goal:** send your bot a message and get a reply.

**Build:** a Java bot (Spring Boot + a Telegram bot library) that replies to
`/ping` with `pong`, running on your laptop via **long-polling**.

**Hints:**
- The repo is already set up for you — Git, a `.gitignore`, and this guide are
  here, and it's on GitHub. Clone it, then commit as you go.
- Get your bot token from **@BotFather** (`/newbot`). Treat it like a password —
  don't put it in source; read it from an environment variable. The repo is
  public, so anything you commit is visible the moment you push.
- [start.spring.io](https://start.spring.io/) ("Spring Initializr") is the
  quickest way to a starter project. Pick Maven, Java 21, Spring Boot 3.
- The [TelegramBots](https://github.com/rubenlagus/TelegramBots) library has a
  long-polling example; wire it as a Spring bean.
- Long-polling means your program repeatedly asks Telegram for updates — no
  public server needed yet, which is why it's the easy starting mode.

**Design focus:** none yet — just close the loop.

**Where AI helps / won't:** fine to let it scaffold this; it's boilerplate. You
still want to be able to explain it.

**Learn:** the BotFather flow; what a bot token is; what long-polling is; how a
Spring Boot app starts (the `@SpringBootApplication` entry point, beans).

**Read:** Telegram "Bots: Getting Started" + BotFather; Spring Boot quickstart.
See [RESOURCES.md → Telegram, Java/Spring](../RESOURCES.md).

**Worth recording:** a short note on why a Telegram bot and why Spring Boot (vs.
plain Java, vs. a web app). A small one is fine — it's good practice for the
format.

**Done when:** you DM the bot `/ping`, it replies `pong`, the token isn't in your
source, and your work is committed and pushed.

**Time:** ~1 week.

---

## Phase 2 — It does one real thing

**Goal:** have the bot reach out to an external service.

**Build:** a `/define <word>` or `/weather <city>` command (pick something you'd
actually use) that calls a real external HTTP API, parses the JSON, and replies.

**Hints:**
- Free APIs that need little/no setup: a dictionary API, a weather API (some need
  a free key), your uni's Mensa/canteen API, a currency API. Pick one you care
  about.
- Java has `java.net.http.HttpClient` built in (no library needed). Spring also
  offers `RestClient`/`WebClient` — either is fine; note your choice.
- For JSON, **Jackson** ships with Spring Boot. Deserialize into a small
  record/class rather than reading raw strings.
- You now have two responsibilities: talking to Telegram and talking to the
  external API. Put them in different classes — a first step away from "everything
  in one place." Crude separation is fine.

**Design focus:** first separation of concerns. The bot-handling code and the
API-calling code shouldn't be the same class.

**Where AI helps / won't:** still fine to lean on it — HTTP + JSON is
surface-level. Make sure you can explain how the request is built and how errors
(timeouts, 404s, malformed JSON) are handled.

**Learn:** making HTTP requests in Java; JSON deserialization with Jackson; and
keeping an API key out of source (env vars / Spring config profiles).

**Read:** your chosen API's docs; Jackson basics; Spring "externalized
configuration." See [RESOURCES.md](../RESOURCES.md).

**Worth recording:** how secrets are handled (env var vs. config file vs. a
secrets manager; what you chose and why; what happens to the key when you later
deploy).

**Done when:** a real command returns live data from the internet, the API key
lives outside your code, and a sensible message appears when the external call
fails.

**Time:** ~1 week.

---

## Phase 3 — It has a brain and a memory

**Goal:** the core feature, and the math behind it.

**Build:** the study loop.
- `/add front | back` creates a flashcard.
- `/review` shows due cards one at a time; you rate recall with **Telegram inline
  buttons**: *Again / Hard / Good / Easy*.
- The bot uses **SM-2** to schedule the next review and persists everything in
  **PostgreSQL** so nothing is lost on restart.

**The math — SM-2.** Each card carries an *ease factor* `EF` (starts at `2.5`),
an *interval* `I` (days), and a *repetition count* `n`. You grade recall on a
`0..5` scale `q` (map your four buttons onto it). On a **passing** grade:

```
n = 1            -> I = 1
n = 2            -> I = 6
n >= 3           -> I = round(I_prev * EF)
then, always:    EF = EF + (0.1 - (5 - q) * (0.08 + (5 - q) * 0.02))
clamp:           EF = max(EF, 1.3)
```

On a **failing** grade (`q < 3`): reset `n = 0` and put the card back into
relearning (a short interval). Implementing SM-2 yourself is a good exercise if
it interests you, but using a library is fine — either way, the goal is to
understand what the formula is doing, not to memorize it.

**Hints:**
- Map buttons → `q`, e.g. Again≈2, Hard≈3, Good≈4, Easy≈5. Decide deliberately
  and note the mapping.
- "Due" = `nextReviewDate <= today`. Store the next date and query for it.
- Use **Spring Data JPA** for persistence. Running Postgres in Docker now is
  fine; so is installing it locally for this phase and Dockerizing in Arc C.
- Keep it minimal — one deck, one user (you). You'll refactor it on purpose in
  Phase 4, so it doesn't need to be pretty yet.

**Design focus:** a real **domain model** — `Card`, `Review`, `Deck` as
first-class types, not loose strings. A data-access layer via Spring Data JPA.

**Where AI helps / won't:** it can help wire JPA (entities, repositories, the
schema). Whether you hand-write SM-2 or use a library, aim to be able to explain
each term in the ease-factor formula.

**Learn:** relational schema design (tables, keys, the card↔review relationship);
a database migration; SQL basics; JPA entity mapping; the Repository concept.

**Read:** Woźniak's original **SM-2** description (super-memory wiki); a primer on
the **spacing effect** (Cepeda et al., 2006) and the **testing effect** (Roediger
& Karpicke, 2006) — these are the science behind why this app helps you learn,
and good practice at reading primary sources. See
[RESOURCES.md → Spaced repetition](../RESOURCES.md).

**Worth recording:**
- Postgres vs. SQLite vs. a flat file for storage.
- Why SM-2, and its known limitations (this sets up the FSRS upgrade in Arc D).

**Done when:** you can add cards, review due cards with buttons, the schedule
changes based on your ratings, and everything survives a full restart of the app
and the database.

**Time:** ~2–3 weeks.

---

## ◆ Stopping point #1

At the end of Arc A you have a working, persistent study bot — a complete,
demonstrable thing. A natural place to pause if you want to.

When you're ready for more: **[Arc B — Make it well-built and make it
think →](arc-b-well-built-and-thinking.md)**
