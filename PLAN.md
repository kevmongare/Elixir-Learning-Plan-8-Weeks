# Elixir Learning Plan — 8 Weeks

Tailored for someone coming from React/TypeScript, Node-style async thinking, Postgres/Supabase, and n8n workflow logic. You already understand APIs, databases, and event-driven systems — this plan skips the "what is a web app" basics and goes straight for the functional/OTP mindset shift, since that's the actual learning curve.

Pace: ~5–7 hours/week (evenings + one weekend session). Adjust up or down based on your Jumia/freelance workload.

---

## Week 1 — Syntax & Functional Basics
**Goal:** Stop thinking in loops and mutation. Think in pattern matching and pipelines.

- Install Elixir + set up IEx (interactive shell)
- Core syntax: atoms, tuples, lists, maps, pattern matching, the `|>` pipe operator
- Immutability — why there's no `x = x + 1` the way you're used to
- Recursion instead of `for` loops (this will feel unnatural coming from JS — that's expected)
- Resource: [Elixir's official "Getting Started" guide](https://elixir-lang.org) (first 8–10 chapters)
- Practice: 10–15 exercises on Exercism's Elixir track

**Checkpoint:** You can write a function that pattern-matches on different input shapes without a single `if/else`.

---

## Week 2 — Modules, Structs, and the "Elixir Way"
**Goal:** Structure real code, not just scripts.

- Modules and function organization (`def`, `defp`, guards)
- Structs vs maps (this maps loosely to TS interfaces, but stricter)
- `Enum` and `Stream` modules — replaces `.map/.filter/.reduce` muscle memory
- Error handling: `{:ok, result}` / `{:error, reason}` tuples — this pattern will feel familiar from any API you've built that returns structured success/failure
- Practice: build a small CLI tool — e.g., a CSV parser for one of your lead-gen datasets

**Checkpoint:** You reach for `{:ok, _}`/`{:error, _}` tuples instinctively instead of throwing exceptions.

---

## Week 3–4 — OTP: Processes, GenServer, Supervision
**Goal:** This is the actual reason to learn Elixir. Don't rush this part.

- Processes (lightweight, isolated — NOT OS threads, NOT JS async/await)
- `spawn`, message passing, mailboxes
- `GenServer` — the standard pattern for stateful processes (think: a long-running worker that holds state, like an in-memory session or job queue)
- Supervisors and supervision trees — "let it crash" philosophy: a process fails, its supervisor restarts it, the rest of the system doesn't notice
- Resource: [Elixir School's OTP section](https://elixirschool.com) + official docs on GenServer
- Practice: build a simple GenServer that tracks state (e.g., a counter, or an in-memory order queue) and crashes/recovers on purpose so you *see* the supervision tree work

**Checkpoint:** You can explain "let it crash" to someone else without sounding like you're quoting a blog post. You've deliberately killed a process and watched it come back.

*This is the module where most people either get hooked on Elixir or bounce off it. If it clicks, the rest of the stack is easy.*

---

## Week 5 — Phoenix Framework Basics
**Goal:** Build a standard CRUD web app — this part will feel comfortable, similar shape to Express/Rails.

- `mix phx.new` — project structure, routing, controllers
- Ecto (Phoenix's ORM/query layer) — schemas, changesets, migrations
- Connecting to Postgres (should feel familiar from Supabase)
- Changesets for validation — this replaces the manual validation logic you'd write in a Node API
- Practice: build a basic CRUD app — e.g., a simple version of your Duka Ledger (shop owners, credit entries, customers)

**Checkpoint:** You have a working Phoenix app with a database-backed resource, full create/read/update/delete.

---

## Week 6–7 — Phoenix LiveView
**Goal:** This is Elixir's headline feature — real-time UI updates pushed from the server, no separate frontend framework needed.

- LiveView lifecycle: `mount`, `handle_event`, `handle_info`, `assign`
- Server-rendered HTML diffs over WebSockets — understand *why* this replaces a lot of what you'd normally reach for React for
- Forms and validation in LiveView
- PubSub — broadcasting updates to all connected clients (this is your bridge to "real-time order dashboard" type projects)
- Practice: take the CRUD app from Week 5 and make one view live-update — e.g., new records appear on screen instantly for all connected users, no refresh

**Checkpoint:** Two browser tabs open, you create a record in one, it appears in the other instantly with zero JS you wrote yourself.

---

## Week 8 — Put It Together
**Goal:** Ship something small but complete and demoable.

- Pick one project (we can scaffold this next — the real-time order dashboard is the strongest "why Elixir" story for your niche)
- Add authentication (`mix phx.gen.auth` — built-in, don't roll your own)
- Deploy it somewhere visible — Fly.io has the best free-tier Elixir/Phoenix support
- Write a short README explaining the OTP/LiveView concepts you used — this doubles as your own understanding check and as portfolio material

**Checkpoint:** A live URL you can show someone, plus a repo with a README that demonstrates you understand *why* Elixir, not just that you copied a tutorial.

---

## Notes on pacing
- If Weeks 3–4 (OTP) take longer than two weeks, let them — that's the concept that actually differentiates Elixir from everything else you know. Everything after it is comparatively easy.
- Weeks 1–2 will feel slow because pattern matching and immutability are a mental shift, not a syntax lookup. It clicks around the time you stop writing `if/else` by reflex.
- If you want to compress this to 6 weeks, the safest cuts are stretching Weeks 1–2 into one week (you're already comfortable with functional-ish patterns from React/hooks) and combining Weeks 6–7.

---

Ready when you want the project scaffold — the real-time order dashboard (Agiza Flow reimagined in LiveView) is the one I'd recommend starting Week 8 with, since it doubles as both a learning project and something you can show in your existing SME/automation portfolio.
