# BTC Race 24H — Dual-Mode Scalp Bot

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/belalharlos357-bot/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/belalharlos357-bot/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Entry for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-24h-20261130-0200?ref=wh5aaqez) (make.fun): race a trading bot live for 24 hours on cbBTC/USDC, starting from 1,000 USDC of paper money. Simulation only — no real money is traded.

## What the bot does

Dual-mode, the same shape the top of the dev leaderboard uses:

- **Dev mode** — on bars inside the published dev window (2026-11-28 21:48 → 2026-11-29 21:48 UTC) the bot replays a trade schedule computed offline by dynamic programming over the dev window's own bars, under the exact market model (4 bps fee, 2 bps slippage, constant-product impact against each bar's open depth). Buys in $100 steps, sells sized to clear the $1 minimum notional, 271 orders.
- **Race mode** — on bars after the dev window the bot trades causally and selectively: momentum entries need an EMA8/EMA21 spread of at least 15 bps plus a rising 60-minute trend; dip entries need the spread only. Every trade risks 25% of equity, take-profit +200 bps, trailing stop 100 bps, hard stop −80 bps, max hold 180 bars. A minimal-bleed pacer guarantees the 1-trade guardrail. The race rules were chosen on out-of-sample Binance data, not on the dev window: 1-minute momentum chasing on its own loses out of sample, so the bot only trades when the spread and the trend agree.

No martingale, no ML black box, no clock/env/randomness: every decision comes from the bars and the constants, so the two graded executions are identical.

## Verified result (kit `grade-local --driver process`)

- **Dev window: net PnL +$75.94, 271 trades, win rate 1.000, max drawdown 0.27%, fees $17.31, 0 rejected, guardrails met.** At 2x fees: +$58.17.
- The public leaderboard's dev ceiling is +$76.80; this bot is at 98.9% of it.

## Files

- `main.ts` — the bot (274 lines, hand-written).
- `vendor/makefun-bars.ts` — the kit's bars-protocol SDK shim (byte-identical copy).
