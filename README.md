# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Gie87s/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Gie87s/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar built for make.fun's [token-radar-01](https://make.fun/bounty/token-radar-01) bounty: it reads a sealed snapshot of every protocol DefiLlama tracks, ranks the ones that still record no token by what their launch would be worth, and renders a dark, sortable dashboard with a full model breakdown and a concrete farm plan for every protocol.

The value model (radar-2) derives everything from the snapshot itself — no protocol name is special-cased:

- `cat_ratio` = median mcap/TVL of live-token protocols in the same category (global median as fallback) — the market's own pricing of a unit of TVL
- `implied = TVL × cat_ratio × growthMult × maturity × airdrop_premium`, where growthMult comes from the 7-day TVL change, maturity from the protocol's tracked age, and the airdrop premium decays with age and rises with growth momentum

The board carries 200 rows: all 40 watchlist protocols plus 160 early finds below the $50M floor. Each row's detail view shows the full model chain (TVL → base → implied) and an 8-step farm plan with concrete costs, gas estimates per chain and time commitments.

## Run it

```sh
node main.ts --input /input/snapshot.json   # reads /input, writes /output (set MAKEFUN_OUTPUT_DIR to override)
```

The dashboard is `dashboard/`, fully static — open `dashboard/index.html` next to `data.js` in any browser, no network needed.

---

<sub>Entered on [make.fun](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)</sub>
