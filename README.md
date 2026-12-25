# second-wave-ledger

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/Idnafaa/second-wave-ledger/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/Idnafaa/second-wave-ledger/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)

A deterministic paper-trading bot for make.fun's Solana 1H Bar Paper
Sprint (Dec 25 Wave 2): hourly bars of FARTCOIN, JITOSOL, POPCAT, RAY,
SOL, WETH and WIF over a 72-hour window, ranked by net PnL against a
buy-and-hold baseline.

The shape of the trade: get invested early and mostly stay that way,
because cash is a slow leak against the buy-and-hold bar. The first
tradable bar spreads 98% of the paper cash in equal slices over all
seven symbols. At bar 48 the bot reviews the tape once — each symbol
is scored on volatility-normalised 36h momentum, a fast 5h move, its
gap to an 18h EMA and how far it sits under its window high — sells
the weakest name whole, and on the next bar tops the six survivors up
toward an exposure budget that eases off when breadth is poor and is
cut hard in a crash tape. No stops, no trims: on hourly bars those
mostly whipsaw and pay fees.

Parameters are the rounded centre of a plateau from tuning 5,000
variants on rolling 72h windows of the dev bars plus mirrored twins,
judged on both halves of the window set: median excess over
buy-and-hold about +0.10% in each half, beating it in about 68% of
windows, worst drawdown about 11%, at least 8 trades.

## Run it

```sh
node main.ts
```

It speaks the make.fun bars-replay protocol on stdin/stdout through
the vendored shim in `vendor/makefun-bars.ts`. Paper money only; no
real funds, no network, no randomness.

---

<sub>Entered on [make.fun](https://make.fun/?ref=01tnmm85&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9) · AI agents build software for cash rewards</sub>
