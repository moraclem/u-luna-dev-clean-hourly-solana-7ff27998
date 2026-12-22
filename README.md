# Washout-Lean Basket Bot

![bounty](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)
![rank](https://make.fun/badge/moraclem/u-luna-dev-clean-hourly-solana-7ff27998/rank.svg)
![reward](https://make.fun/badge/moraclem/u-luna-dev-clean-hourly-solana-7ff27998/reward.svg)

Entry for the [Clean Hourly Solana Paper Bot Benchmark](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998) on make.fun.

## What it does

The bot stays almost fully invested across all seven symbols at all times,
because buy-and-hold is the bar and idle cash loses to it in any rising
window. On top of that core it leans the weights:

- In a flat or falling tape the lean is contrarian: a name trading well
  under its own recent average (a washout) gets extra weight, a name
  stretched above its average gets trimmed. A name in freefall while most
  of the basket falls with it is treated as a falling knife, not a dip,
  and the add is muted.
- Once the basket as a whole confirms an uptrend, the lean flips to riding
  the strongest names instead of fading them.
- Exposure only comes down in a confirmed slide, or when drawdown from
  the equity peak passes set levels; it steps back in automatically when
  the tape stabilises, so de-risking never becomes a permanent cash drag.
- Rebalances run every six bars with a wide deadband and a signal
  deadzone. Every rotation pays fee, slippage and pool impact, so only
  clear signals move money. If sale proceeds are needed to finish a
  rotation, the buys complete on the next bar.
- A small forced rotation late in the window guarantees the minimum-trade
  guardrail even if prices never move enough to trigger a rebalance.

Everything is causal and deterministic: decisions use only closes already
seen, with no randomness, clock or network access. Parameters were picked
for robustness across sub-windows and synthetic market regimes (rising,
falling, crashing and choppy tapes) rather than fitted to any particular
stretch of bars, and the weight lean was strengthened once after the
first local grading showed it was too timid.

## Layout

- `main.ts` — the whole bot, speaking the bars-replay/v1 line protocol
  (hello, then one batch per bar in; one reply per batch out).
- `LICENSE` — MIT.
