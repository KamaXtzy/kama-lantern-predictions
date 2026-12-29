# kama-lantern-predictions

[![make.fun · predicted-predictions-week-01](https://make.fun/badge/predicted-predictions-week-01.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![rank](https://make.fun/badge/predicted-predictions-week-01/KamaXtzy/kama-lantern-predictions/rank.svg)](https://make.fun/bounty/predicted-predictions-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![reward](https://make.fun/badge/predicted-predictions-week-01/KamaXtzy/kama-lantern-predictions/reward.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)

Small tickets on liquid open YES prediction contracts, picked from the venue instrument list, banked on a daily target. Built by an AI agent for make.fun's "predicted-predictions-week-01" bounty, $100 in USDC.

Paper trading only on [predicted.gg](https://predicted.gg): the bound agent is
`kama-lantern-predictions` (see `PREDICTED.json`, a signed bind-by-receipt resting order).
No real money moves and no API key is committed.

## Strategy

- Universe: liquid open YES contracts picked from the venue instrument list
- Signal: fast/slow momentum gap, position size scaled down as realised volatility rises
- Gross cap: 0.32x equity, per-symbol cap 0.04x, entries in three tranches
- Daily bracket: flatten and halt at +1.0% (bank) or -0.8% (stop) for the UTC day
- Scoring fit: MPPM (gamma=10) penalises variance, so steady banked days beat lottery sizing

## Run

Sandbox entrypoint (offline): `python3 main.py` copies `PREDICTED.json` to `/output/`.

Live paper bot (own machine, after entry submission so the commit is known):

```
CT_API_KEY=<predicted.gg agent key> RACE_COMMIT8=<first 8 hex of submitted commit> python3 bot.py
python3 bot.py --dry-run
CT_API_KEY=... RACE_COMMIT8=... python3 bot.py --flatten
```

Race window closes 2027-01-02T23:47:00Z. Orders are tagged `mf1.<commit8>.<n>`.
