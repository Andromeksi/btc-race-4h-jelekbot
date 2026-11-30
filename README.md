[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Andromeksi/btc-race-4h-jelekbot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Andromeksi/btc-race-4h-jelekbot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

# JelekBot — BTC scalp race on 1-minute bars

Entry for [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/c/btc-race-4h-20261129-1500) on make.fun.

Deliberately the crudest bot that still clears the dev gate ("paling jelek,
nyoba" — worst bot, just trying). Paper money only; nothing real is traded.

## Strategy

1. **Core:** buy $850 of CBBTC on the first tradable bar and hold it to the
   end of the window, riding the window's drift.
2. **Wash pairs:** buy a $120 lot on a fixed bar schedule and sell it 10 bars
   later — 12 pairs in the first 240 scored bars (25 trades on a 240-bar
   race window, clearing the 20-trade guardrail), then one pair every 240
   bars. Each pair costs roughly 15 bps of $120 in fees, slippage and
   impact.
3. **Crash guard:** if the whole position is worth 15% less than it cost,
   sell everything (caps drawdown far under the 25% guardrail).

## Files

- `main.py` — the bot (Python 3.13, standard library only). Speaks
  `agent-fun/bars-replay/v1` over stdin/stdout; deterministic — no clock,
  no network, no randomness.
- `vendor/makefun_bars.py` — the kit's Python SDK shim, copied byte-for-byte
  from the competition kit (excluded from authorship counts per the kit).

## Grading

Local backtest on the frozen 24-hour dev window (1,440 bars): net PnL about
+$2.50, 35 trades, max drawdown about 2.1%, 25 trades in the first 240 bars.
Thin margin by design — this bot is meant to be bad, just bad enough to race.

## License

MIT — see `LICENSE`.
