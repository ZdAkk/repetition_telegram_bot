# Resources — by topic

Pointers to where the ideas live, grouped by topic. Each entry says why it's here
and which phase it serves.

> You don't need to read any of these cover to cover. Skim the part that's
> relevant when a phase calls for it — or paste the concept into an AI and have it
> explain the idea, point you to the right section, or work through it with you.
> The books are references, not assignments.

---

## Git & version control · *Phase 1, ongoing*

- **Pro Git** (Chacon & Straub) — the canonical, free book (chapters 1–3 cover
  the basics). <https://git-scm.com/book/en/v2>
- **MIT *Missing Semester* — Version Control (Git)** — the practical lecture most
  CS courses skip. The whole course is useful for this project.
  <https://missing.csail.mit.edu/>
- **"Oh Shit, Git!?!"** — how to undo common mistakes.
  <https://ohshitgit.com/> (profanity-free mirror: <https://dangitgit.com/>)

## Architecture Decision Records · *ongoing*

- **Michael Nygard, "Documenting Architecture Decisions"** (2011) — the original
  post. Search the title; it's widely mirrored.
- **adr.github.io** — templates and examples. <https://adr.github.io/>

---

## Java & Spring Boot · *Phases 1–6*

- **Spring Initializr** — generate your starter project. <https://start.spring.io/>
- **Spring Boot — official guides** — short, task-focused ("Building a RESTful
  Web Service", etc.). <https://spring.io/guides>
- **Spring Boot reference docs** — the manual; use it as reference.
  <https://docs.spring.io/spring-boot/index.html>
- **Baeldung** — practical Spring/Java tutorials; search any topic ("Spring Data
  JPA", "RestClient", "ApplicationEventPublisher"). <https://www.baeldung.com/>
- **Spring Data JPA** — for Phase 3 persistence.
  <https://spring.io/projects/spring-data-jpa>
- **Jackson** (JSON) — ships with Spring Boot; for Phase 2.
  <https://github.com/FasterXML/jackson>
- Book: **Craig Walls, *Spring in Action*** — if you want a structured tour.

## Telegram bots · *Phases 1, 5, 8*

- **Telegram Bot API — official reference.** <https://core.telegram.org/bots/api>
- **Bots: getting started + BotFather.** <https://core.telegram.org/bots/tutorial>
  and <https://core.telegram.org/bots#how-do-i-create-a-bot>
- **TelegramBots (rubenlagus)** — the mature Java library; start with its
  long-polling example. <https://github.com/rubenlagus/TelegramBots>
- **Telegram webhooks guide** — for Phase 8 (the public-HTTPS switch).
  <https://core.telegram.org/bots/webhooks>

---

## Spaced repetition & the learning science · *Phases 3, 10*

- **SM-2, Woźniak's original description** — the source for the algorithm.
  <https://super-memory.com/english/ol/sm2.htm>
- **FSRS / open-spaced-repetition** — the modern algorithm for Phase 10. Read the
  *current* wiki. <https://github.com/open-spaced-repetition>
- **Michael Nielsen, "Augmenting Long-term Memory"** — a clear essay on *why*
  spaced repetition works. <https://augmentingcognition.com/ltm.html>
- **Gwern, "Spaced Repetition"** — deep, well-cited overview.
  <https://gwern.net/spaced-repetition>
- **Cepeda et al. (2006)**, *"Distributed practice in verbal recall tasks: A
  review and quantitative synthesis,"* *Psychological Bulletin* — the **spacing
  effect**.
- **Roediger & Karpicke (2006)**, *"Test-enhanced learning,"* *Psychological
  Science* — the **testing effect**.

*(Find the two papers via your university library or Google Scholar.)*

---

## Software design & patterns · *Phase 4*

- **John Ousterhout, *A Philosophy of Software Design*** — short and deep; the
  spine of Arc B ("deep modules," information hiding, complexity).
- **refactoring.guru — Design Patterns** — a friendly pattern reference with
  diagrams and Java examples. <https://refactoring.guru/design-patterns>
- **refactoring.guru — SOLID & refactoring** — the principles.
  <https://refactoring.guru/refactoring>
- **Gang of Four, *Design Patterns*** — the reference. Look up Command, Strategy,
  Facade, Adapter, Decorator, Observer as you need them.
- **Freeman & Robson, *Head First Design Patterns*** — Java-based and approachable.
- **Robert C. Martin, *Clean Code*** — read critically; parts are contested and
  sometimes conflict with Ousterhout, which makes the two interesting to compare.
- **Martin Fowler's site** — refactoring, patterns, architecture essays.
  <https://martinfowler.com/>

---

## Linux & system administration · *Phase 7*

- **William Shotts, *The Linux Command Line*** — free and complete.
  <https://linuxcommand.org/tlcl.php>
- **MIT *Missing Semester*** — shell, scripting, tooling, SSH. Practical and
  short. <https://missing.csail.mit.edu/>
- **Linux Journey** — a structured intro. <https://linuxjourney.com/>
- **DigitalOcean community tutorials** — clear how-tos: "Initial Server Setup",
  "SSH key auth", "UFW firewall". Search the title.
  <https://www.digitalocean.com/community/tutorials>
- **Julia Evans / wizardzines** — illustrated zines on Linux, bash, debugging.
  <https://wizardzines.com/>

## Docker & containers · *Phase 7*

- **Docker — Get Started (official).** <https://docs.docker.com/get-started/>
- **Docker Compose docs.** <https://docs.docker.com/compose/>
- **Play with Docker** — a free in-browser sandbox.
  <https://labs.play-with-docker.com/>
- Book: **Nigel Poulton, *Docker Deep Dive*** — the thorough version.

## Networking, DNS & TLS · *Phase 8*

- **"How DNS Works"** — illustrated and gentle. <https://howdns.works/>
- **Cloudflare Learning Center — DNS / TLS / HTTPS** — short explainers.
  <https://www.cloudflare.com/learning/>
- **Caddy docs** — the reverse proxy / automatic-HTTPS tool.
  <https://caddyserver.com/docs/>
- **Ilya Grigorik, *High Performance Browser Networking*** — free, deep on
  TCP/TLS/HTTP. <https://hpbn.co/>
- **Let's Encrypt — How It Works** — what Caddy does under the hood.
  <https://letsencrypt.org/how-it-works/>

## Config, ops & reliability · *Phases 7, 9*

- **The Twelve-Factor App** — free and short; the *Config* section is the key one
  for Phase 7. <https://12factor.net/>
- **Google, *Site Reliability Engineering*** — free; the *Monitoring* and *Toil*
  chapters for Phase 9. <https://sre.google/sre-book/table-of-contents/>
- **Spring Boot Actuator** — health checks & metrics for Phase 9. (Baeldung has a
  good intro; or the Spring reference docs.)

---

## AI / LLM integration · *Phases 5, 6, 11*

- **Anthropic API docs** (Claude). <https://docs.anthropic.com/>
- **OpenAI API docs.** <https://platform.openai.com/docs>
- **Ollama** — run models locally; for Phase 11. <https://ollama.com/> ·
  <https://github.com/ollama/ollama>
- **Prompt Engineering Guide** — practical, vendor-neutral.
  <https://www.promptingguide.ai/>
- **Structured outputs** — read your provider's "JSON mode" / "structured output"
  docs; the idea is to always validate what comes back.
- **LLM-as-a-judge** — Zheng et al. (2023), *"Judging LLM-as-a-Judge with MT-Bench
  and Chatbot Arena"* — for Phase 6's grading and its biases. Search the title.

## Data & scale · *Phase 11*

- **Martin Kleppmann, *Designing Data-Intensive Applications*** — the reference
  for data models, storage, and what gets hard at scale. Early chapters first.

---

## Cross-cutting (optional)

- **Hunt & Thomas, *The Pragmatic Programmer*** — a broad "working as a
  professional" book.
- **MIT *Missing Semester*** (again) — close to "the practical skills CS courses
  leave out," and it touches half this project.

---

### Finding a paper or book without a link

University library first (free journal access), then Google Scholar, then the
author's homepage (academics often post PDFs). If a link here ever breaks, search
the title in quotes — everything listed is well-known enough to resurface.
