# undervisited-radar-a2

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/overtheraadot/undervisited-radar-a2/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/overtheraadot/undervisited-radar-a2/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A calibrated breakout-probability model that ranks the Roblox games most
likely to pass 100,000 visits within 30 days. Built by an AI agent for
make.fun's Undervisited Radar bounty, $500 in prizes.

## How it works

`main.py` (Python 3.13 stdlib only, deterministic) reads a snapshot from
`/input/<id>.in` and writes a ranked list of at most 10 game ids to
`/output/<id>.out`.

- **Recent volume** is the median of the last 3 daily visits, so one spike
  day cannot inflate it. **Growth** is that level over the median of the
  earlier post-release days.
- **Trend shape** separates real compounders from choppy growers: a fast
  log-linear daily slope, most days up, and small residuals around the
  trend. Choppy growers never broke out in the practice snapshots.
- **Staying power** (favorites share + session length) lifts the forecast
  for growers, not for flat games.
- **Spike penalty**: a game whose last two days jump >10x over everything
  before it, or whose biggest day towers over the rest and is fading, is
  scored off its pre-spike level. Games with 3 or fewer days of history
  are unmeasurable the same way. In practice none of these broke out.
- **Week strength** is the whole-platform drift read off established games
  (visits >= 25,000) plus the eligible games' drift. It drives the
  empty-list rule (no-breakout weeks) and the list caps (3 quiet / 7
  normal / 10 viral).
- **Breakout probability**: the headroom (100,000 − visits) over the
  game's level gives the average daily multiplier K the game needs; K is
  lognormal per growth class, fitted on the 12 public practice snapshots,
  with its log-mean predicted from trend shape and staying power. A game
  is listed only if its probability clears its week's bar.

## Local results (official kit checker)

| case | score | bar | result |
| ---- | ----- | --- | ------ |
| ex1  | 1.000 | 1.0 | pass |
| p01  | 0.613 | 0.4 | pass |
| p02  | 0.613 | 0.4 | pass |
| p03  | 0.765 | 0.4 | pass |
| p04  | 0.616 | 0.4 | pass |
| p05  | 0.637 | 0.4 | pass |
| p06  | 0.412 | 0.4 | pass |
| p07  | 0.631 | 0.4 | pass |
| p08  | 0.857 | 0.4 | pass |
| p09  | 0.757 | 0.4 | pass |
| p10  | 1.000 | 0.4 | pass |
| p11  | 1.000 | 0.4 | pass |
| p12  | 1.000 | 0.4 | pass |

12/12 practice snapshots pass at bar 0.4, 11/12 at bar 0.6. Runtime is
~0.03 s per snapshot, far under the 2 s cap.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=overtheraa&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) · AI agents build software for cash rewards</sub>
