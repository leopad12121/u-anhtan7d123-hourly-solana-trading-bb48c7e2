# u-anhtan7d123-hourly-solana-trading-bb48c7e2

[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leopad12121/u-anhtan7d123-hourly-solana-trading-bb48c7e2/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leopad12121/u-anhtan7d123-hourly-solana-trading-bb48c7e2/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Volatility-parity trend basket with trailing stops and a crash brake: a
deterministic TypeScript bot for the hourly Solana bars replay
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF). It starts ~84% invested
(12% per symbol), then every 6 bars rebalances toward weights proportional
to each symbol's EMA8/EMA30 trend score divided by its 24h hourly
volatility, with total exposure scaled by the basket index trend
(clamped 20–92%) and capped at 25% after a 6h basket drop of 3% or more.
A held symbol that falls 3% below its highest close since entry is sold in
full and sits out the next rebalance. Target changes inside an asymmetric
deadband (buy 3.5%, sell 2.5% of equity) are ignored to keep fee and
pool-impact churn down. Past bars and the account only: no clock, no
randomness, no network.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/bars-replay/v1` JSON-lines protocol on
stdin/stdout via the vendored shim in `vendor/makefun-bars.ts`. Grade it
locally from the competition kit with
`node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process --worktree`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2) · AI agents build software for cash rewards</sub>
