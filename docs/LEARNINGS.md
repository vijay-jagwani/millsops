# 💡 Learnings

What the game teaches, how to run it well, and what building it taught us.
The numbers come from test games and simulations, not from real sessions.

[Play](https://millsops.netlify.app) · [Teaser 2](https://millsops.netlify.app/teaser-2.mp4) · [Playbook](PLAYBOOK.md) · [Back to overview](../README.md)

## What the game teaches about supply chains

**The same plan can win one month and lose the next.** We simulated 150 six-month
games on Medium difficulty. Average result per team, per month:

| Demand | Units ordered | Profit |
|---|---|---|
| High | 2,252 | +$11,088 |
| Normal | 1,503 | +$4,658 |
| Low | 908 | −$5,417 |

- **Unsold stock hurts.** In low months, teams still paid to build, ship and hold
  goods that nobody bought.
- **Full factories are a risk, not a goal.** In a six-month test game, both teams
  built as much as they could every month. After two low months, 2,404 units were
  left unsold.
- **Sell-outs feel good but cost sales.** In month 1 of that game, customers
  wanted 4,530 units and teams had 2,848. The other 1,682 sales were lost.
- **Shortages echo.** Some unmet demand carries into the next month, so a normal
  month after a high one can still run short.
- **One big customer changes everything.** In a low month, buying from the cheaper
  team first left the other about $21,000 down. The suggested split left both
  teams roughly $6,000–$8,000 down instead.
- **No role wins alone.** A good forecast is wasted if production, transport or
  price doesn't follow it.

## What we learned about running a session

- **Three months fit in an hour.** Six months need about 60–90 minutes for play alone.
- **Go slowly in month 1.** It's where people learn the screens.
- **Agree roles before the session,** so the first minutes go on playing.
- **The host needs clear limits.** An early version let the host buy any amount.
  Showing what the market needs made the host's job clearer and more realistic.
- **Show problems where the decision is made.** A red bar beside the order box is
  easier to act on than a separate stock figure.

## What we learned building it

- **People act at the same moment.** When two teams submitted together, a slower
  save could overwrite a newer one and leave every screen a step behind. The
  server now re-checks after each save. In 3,000 simulated overlaps, the old
  version left 1,607 behind and the new one left none.
- **One clean test isn't proof.** That fault appeared in one of three live test
  games. Repeating the tests, and explaining each failure, is what found it.
- **Keep the rules in one place.** One rules engine runs in the tests, in local
  play and on the live server, so they all give the same result.
- **Test the live site after every release,** with a full game from joining to the
  leaderboard.

## From real sessions

Add a line after each session: what surprised people, and what to change next time.

| Date | Players | What we learned | What we'll change |
|---|---|---|---|
| | | | |
