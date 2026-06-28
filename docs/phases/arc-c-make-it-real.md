# Arc C — Make it real

Goal: get it off your laptop and keep it running in the world. This is the
sysadmin / networking / ops arc — the biggest step into unfamiliar territory, and
the part AI is least able to do for you.

> Note: the obstacles in this arc are the point. A 502 from your specific proxy,
> or a container that can't reach your database, is exactly the kind of thing AI
> can't reliably fix from a one-line description. Expect to spend real time
> debugging these yourself — that's a normal part of this arc.

---

## Phase 7 — It runs somewhere that isn't your laptop

**Goal:** containerize the app + database and deploy them to a server you rent.

**Build:**
- A `Dockerfile` for the app and a `docker-compose.yml` for **app + Postgres**.
- Deploy to a cheap **VPS** ([Hetzner Cloud](https://www.hetzner.com/cloud),
  ~€4/month, German).

**Hints:**
- **Same image, every environment.** The container on your laptop should be the
  one that runs in production, differing only by environment variables.
- Use a **multi-stage build**: one stage builds the JAR (Maven), a smaller final
  stage runs it on a slim JRE.
- **Use a named volume for Postgres data** so it survives the container being
  recreated. (Easy to forget, and forgetting it deletes your database on the next
  redeploy.)
- In `docker-compose`, the app reaches the DB by the **service name** as hostname
  (e.g. `db:5432`), not `localhost`. The "container can't reach the database"
  error usually starts here.
- Lock down the server early: SSH **key** auth (disable passwords), a firewall, a
  non-root user.

**Design focus:** **separation of config from code** — the Twelve-Factor "Config"
principle. Code is baked into the image; everything that varies is an env var.

**Where AI helps / won't:** it can write a serviceable `Dockerfile`. It's less
reliable at fixing your specific "permission denied on the volume" or "app starts
before Postgres is ready" issue — that part is hands-on.

**Learn:** SSH and key auth; basic Linux (users, permissions, the filesystem,
reading logs, `systemd`); image vs. container; why volumes exist; port mapping;
environment variables in Compose.

**Read:**
- **The Twelve-Factor App** (short — especially *Config*).
- Docker's *Get Started* + Compose docs.
- A "first 10 minutes on a server" / initial server hardening guide.
- *The Linux Command Line* for the shell fundamentals.
See [RESOURCES.md → Docker, Linux/sysadmin](../RESOURCES.md).

**Worth recording:**
- Deployment approach (Docker Compose vs. plain containers vs. bare metal).
- A `docs/runbook.md`: how to deploy, how to roll back, where the logs live.

**Done when:** you `ssh` to your VPS, the bot is running in containers, it
survives `docker compose down && up` with its data intact, and you can DM it from
your phone while your laptop is closed.

**Time:** ~2 weeks.

---

## Phase 8 — It's reachable the right way (the networking phase)

**Goal:** switch from polling to webhooks, which requires a real public HTTPS
endpoint — and with it, DNS, a reverse proxy, and TLS.

**Build:** switch Telegram from long-polling to **webhooks**. That change brings
in everything below it:
- Buy a cheap **domain**.
- Point **DNS** (an `A` record) at your VPS.
- Put a **reverse proxy** ([Caddy](https://caddyserver.com/) — automatic HTTPS
  with almost no config) in front of your app.
- Serve real **TLS**.

**Hints:**
- A **webhook** means Telegram calls you: you give it a public HTTPS URL and it
  POSTs updates to it. That's why it suddenly needs a domain, a certificate, and a
  public endpoint — none of which polling needed.
- Caddy gets a valid Let's Encrypt certificate automatically once you name your
  domain in its config. Worth understanding what it's doing (ACME challenge, cert
  renewal) even though it's automatic.
- **Draw the request path**: `Telegram → DNS → your VPS:443 → Caddy (TLS
  termination) → your app → back`. Put the diagram in the repo.
- DNS changes take time to propagate. When something doesn't work, check which
  layer: is DNS resolving? is the cert issued? is the proxy forwarding? is the app
  up? Change one thing at a time.

**Design focus:** the end-to-end request path, and TLS termination (the proxy
speaks HTTPS to the world, plain HTTP to your app on the private network).

**Where AI helps / won't:** good for Caddy/DNS config snippets; less helpful at
diagnosing your specific propagation delay or certificate failure.

**Learn:** what an `A` record is and how DNS resolution works; what a reverse
proxy does and why; what TLS termination means; why webhooks suit production
better than polling.

**Read:** a "how DNS works" explainer; Caddy's quick-start; Telegram's webhook
docs; the basics of how TLS/HTTPS works. See
[RESOURCES.md → Networking/DNS/TLS](../RESOURCES.md).

**Worth recording:**
- Webhooks vs. polling.
- Caddy vs. nginx (vs. Traefik).
- A diagram of the full request path, committed to the repo.

**Done when:** Telegram delivers updates to your HTTPS webhook on your own domain,
the certificate is valid (padlock, no warnings), polling is gone, and you can
explain every hop in your diagram.

**Time:** ~1–2 weeks.

---

## Phase 9 — It survives day two (the ops phase)

**Goal:** the operational side that theory courses skip — the gap between "it
works" and "it keeps working."

**Build:**
- **Structured logging** (searchable logs, not `println` output).
- A **`/health` endpoint** + basic uptime monitoring/alerting.
- **Automated database backups** — and actually test a restore, so you know the
  backups work.
- **Auto-restart on crash** (Docker restart policy / `systemd`).
- A small **public status/stats web page**.

**Hints:**
- The status page is where a little **HTML/CSS/JS** enters naturally. Keep it
  small; it doesn't need a framework.
- Spring Boot **Actuator** gives you `/health` and metrics with little setup —
  understand what it exposes and lock down what shouldn't be public.
- Back up Postgres with `pg_dump` on a schedule (cron), store copies off the box,
  and restore one into a throwaway container to confirm the backup is good.
- Decide what "healthy" means for your bot before you monitor it — can it reach
  Telegram? the DB? the LLM?

**Design focus:** the difference between "it works" and "it keeps working" — the
gap between a student project and software in use.

**Where AI helps / won't:** fine for the boilerplate (log config, a cron line, a
restart policy). You decide what to monitor and what a healthy system looks like.

**Learn:** structured vs. unstructured logging; health checks and uptime
monitoring; backup/restore; restart policies; just enough front-end for a status
page.

**Read:** Google's **SRE book** — the *monitoring* and *toil* chapters, for the
mindset rather than the scale. See [RESOURCES.md → Ops & reliability](../RESOURCES.md).

**Worth recording:**
- Backup strategy and your tested recovery.
- A one-line "what would I do if this is down at 3am" note in the runbook.

**Done when:** the app auto-restarts after a crash, you have backups you've
restored at least once, `/health` reflects real dependencies, and the status page
is reachable on your domain.

**Time:** ~1–2 weeks.

---

## ◆ Stopping point #3

You've now taken a real piece of software the whole distance: idea → design → AI
→ deployed → operated. Everything past here is optional depth.

If you want to keep going: **[Arc D — Make it excellent
→](arc-d-make-it-excellent.md)** · or read **[THESIS.md](../THESIS.md)**.
