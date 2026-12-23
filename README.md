# 📦 MillsOps: the Supply Chain Game

**Could your team run a supply chain without losing money?**

MillsOps is a live, team-based supply chain game that you play in the browser.
Teams run rival companies for a season. Each month they decide how much to
make, how to ship it and what to charge, and then find out what those decisions
cost. Nobody needs an account, and there is nothing to install. Players join
with a six-character game code.

It is built for people who work in planning, operations, logistics or
procurement, for classrooms, and for any team that wants to see why supply chain
decisions are hard. You don't need supply chain experience to play.

| I want to… | Go here |
|---|---|
| ▶️ **Play or host a game** | **[millsops.netlify.app](https://millsops.netlify.app)** |
| 🎬 **Watch the teaser** (71 seconds) | [Teaser video](https://millsops.netlify.app/teaser.mp4) |
| 📘 **Host a session** | [Playbook](docs/PLAYBOOK.md), with a 60-minute plan |
| 🖨 **Print the host reference** | [Facilitator guide](https://millsops.netlify.app/facilitator-guide.html) |
| 💡 **See what it teaches** | [Learnings](docs/LEARNINGS.md) |
| 🛠 **Run or change the code** | [Run it](#run-it) · [Setup](SETUP.md) · [Architecture](ARCHITECTURE.md) |

[![Watch the MillsOps teaser](docs/images/teaser.jpg)](https://millsops.netlify.app/teaser.mp4)

## About the game

### Why it exists

Supply chain trade-offs are easy to explain on a slide and much harder to manage
in practice. A forecast can be sensible and still be wrong. A full factory looks
efficient until demand drops. The cheapest route can deliver stock a month too
late. MillsOps lets people make those decisions together, see the result in
profit and loss, and talk about what they would do differently.

### How it works

Each team has up to five people and runs one company, with a starting budget of
$100,000 by default. Every month, the team works through the same steps:

1. **Forecast** how much customers will want of each product.
2. **Plan production** on factory lines with limited capacity.
3. **Choose transport.** Truckload costs more, but the stock can be sold this
   month. Interplant is cheaper, but the stock arrives next month.
4. **Set prices** for each product.
5. **Trade with rival teams** to cover a shortage or sell spare stock.

The host then plays the customers and decides how much to buy from each team.
Finally, everyone sees what they sold, what they missed and what it cost. After
the last month, the most profitable team wins.

### What makes it interesting

- **Every role matters.** Each person owns one part of the plan, but the whole
  team shares one profit figure. A good forecast is wasted if production,
  transport or pricing doesn't follow it.
- **Demand keeps moving.** In high months, teams sell out and lose sales. In low
  months, they pay to store stock that nobody bought. The host can shuffle the
  order or run High → Normal → Low.
- **Rivals can also be suppliers.** CEOs negotiate make-or-buy deals with other
  teams while the game is running.
- **The host can see the whole market.** Each product shows how much the market
  needs, and a bar turns red when an order is larger than a team's stock.

![The host's order screen, with red bars where orders are more than a team has](docs/images/host-orders-over.png)

### What you need to run it

You need a host, at least two teams, and about an hour for a three-month game.
Laptops work best. If you'd like to try it alone first, solo practice mode lets
you play against automated rival teams.

## The five roles

| Role | Decides |
|---|---|
| **Demand Planner** | Monthly forecast per SKU, guided by history and past actuals |
| **Production Planner** | Which lines make what — capacity depends on difficulty, from roomy (Easy) to scarce (Hard) |
| **Transport Manager** | Truckload (fast, expensive, sellable this month) vs interplant (slow, cheap, arrives next month) |
| **Customer Ops Manager** | Selling prices, floored at landed cost |
| **CEO** | The make-vs-buy call: buy SKUs from other teams on the trading desk, watch the budget |

A player may hold several roles, so short-handed teams still work.

## Two ways to play

- **Multiplayer** — the classic game: teams of up to five people, with a
  facilitator running the market.
- **Solo practice** — one person picks the roles they want to play, the game
  plays the rest, and 1–5 automated rival teams compete for the same market.
  There is no facilitator step: each month resolves once you lock your
  decisions. Rival trading is not available in solo mode yet.

## A month in the game

1. **Forecast** → 2. **Production** → 3. **Transport** → 4. **Pricing** →
5. **Price reveal + CEO trading** → 6. **Customer orders** (facilitators
split simulation-proposed market demand — baseline × number of teams —
across teams; sharper prices can win more volume) →
7. **Resolution** (sales, lost sales, aging, expiry, holding costs, overdraft
interest) → 8. **Results**.

After the final month: profit leaderboard and a per-team debrief with
auto-generated learnings (stockout losses, forecast misses, trade activity).

Design choices that keep it fair and instructive:

- **One market pool**: total demand = baseline × number of teams, so the
  market can absorb every team's output. Facilitators allocate it across
  teams — split evenly it's a pure fair test, or let price win volume.
- **Capacity scales with difficulty**: Easy has *more* capacity than demand
  (the overstock/age-loss lesson), Medium sits at 95–100% of demand, and
  Hard is scarce — specialization and trading emerge naturally.
- **Age loss = build cost spread over shelf life**: a unit that sits out its
  full shelf life loses its entire manufacturing cost, then expires.
- **Lost sales, shelf life, and overdraft**: stockouts hurt, stock ages out,
  and struggling teams keep playing (with interest pain) instead of dying.
- **Anti-collusion**: trade prices are capped and every trade is visible to
  facilitators.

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

See **[SETUP.md](SETUP.md)** — three steps, ~15 minutes.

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

**New here?** [`ARCHITECTURE.md`](ARCHITECTURE.md) explains how the backend
works and why Supabase + Netlify, in plain English — good to share with
non-developers and technical reviewers alike.

## Facilitator quick guide

The full version, with timings and a debrief, is in the [playbook](docs/PLAYBOOK.md).

1. Host a game, share the 6-character code; promote co-facilitators (admins
   can't be on teams).
2. Players join, form teams, claim roles. Start the game.
3. Each phase: wait for the ✓ marks, then advance. Unsubmitted decisions get
   safe defaults.
4. In the Orders phase you are the market: confirm or tweak the proposed
   orders, buying from any team up to what the market needs. Demand moves
   between high, normal and low months.
5. Advance through Results each month; after the last month the leaderboard
   and debrief appear. Budget ~10–15 minutes per month for discussion — the
   arguing is the point.
