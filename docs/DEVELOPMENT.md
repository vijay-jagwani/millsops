# 🛠 Developer guide

How to run, test and deploy MillsOps. You don't need any of this to play or host
a game: just open [millsops.netlify.app](https://millsops.netlify.app).

[Back to overview](../README.md) · [Setup](../SETUP.md) · [Architecture](../ARCHITECTURE.md)

## Run it

```bash
npm install
npm run dev        # http://localhost:5173 — local in-memory backend, no setup
```

Open several browser tabs to play all seats — each tab is its own player
(identity is per tab, so one window can host the admin and a whole team).
State survives restarts (`data/local-games.json`).

```bash
npm test           # engine unit tests (deterministic economics)
npm run typecheck
npm run e2e        # Playwright: full 3-month game with 1 admin + 2 teams
npm run e2e:solo   # Playwright: solo practice game with automated rivals
```

## Deploy (Supabase + Netlify)

The production setup is serverless: React on Netlify, game state in Supabase
Postgres, all rules enforced by a single edge function, live sync via
Supabase Realtime, anonymous auth (name + game code, no accounts).

See **[SETUP.md](../SETUP.md)** — three steps, ~15 minutes.

## Repo layout

```
shared/     pure deterministic game engine + types (the rules live here)
client/     React + Vite frontend (all screens)
supabase/   SQL migration + apply-action edge function
scripts/    local dev backend, e2e test, engine->function sync
```

The engine is a pure reducer `(state, action) → state` with a seeded RNG:
the same inputs always produce the same game, it runs identically in tests,
the local harness, and the Deno edge function, and clients only ever receive
a redacted per-team view — you can't peek at rivals in dev tools.

**New here?** [`ARCHITECTURE.md`](../ARCHITECTURE.md) explains how the backend
works and why Supabase + Netlify, in plain English — good to share with
non-developers and technical reviewers alike.
