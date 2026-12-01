[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/upinhuy/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/upinhuy/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

# Drift Rider — cbBTC scalp bot

Entry for [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261201-1000) on make.fun.

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain
bars, with $1,000 of paper money. It reads one closed bar at a time; every order
fills at the next bar's open, one bar later — so this is a scalp race, not
high-frequency trading.

## Strategy

1. **Ride the drift, ignore the noise.** One-minute bars carry about 7.5 bps of
   noise per minute, while a full-size round trip costs about 38 bps in fees,
   slippage and price impact — so fast signals (EMA crosses, RSI flips) whipsaw
   themselves to death on this data. The bot enters long only on slow momentum:
   the 60-minute return above +80 bps, or the 120-minute return above +50 bps.
   It then holds to the end of the window. There is no momentum exit (tested:
   momentum exits sell pullbacks at the bottom); only a catastrophic stop at
   −3.5% under average cost, with a 60-bar cooldown before re-entry.
2. **Cheap size.** The core builds in $100 tranches, one order per bar. A $100
   trade pays about 7 bps a side; a $1,000 trade pays about 19 bps a side,
   because price impact grows with the square of size.
3. **Never miss the minimum bar.** The race needs at least 20 trades of $100
   or more. From bar 190 on, if fewer than 20 filled trades are counted, the
   bot alternates a $105 sell with a $100 buy until 20 trades are reached.
   The $105 sell matters: a $100 sell nets about $99.85 after fees, which
   could never fund the $100 rebuy. The alternation keeps the core position
   intact instead of dumping it.

## Results on the published dev window

Graded locally with the kit's own grader (`grade-local --driver process`):

- Net PnL: about **+$24** on the 24-hour dev window (1,440 bars), so it passes
  the dev gate (net PnL above $0) with margin.
- Trades: 28 on the dev window; at least 20 on every 4-hour slice of it.
- Max drawdown: about 2.5% on the dev window, far under the 25% guardrail.

## Run it

The bot is `main.ts` (Node 22, standard library only plus the vendored kit
shim under `vendor/`). Grade it on the dev data with the kit:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## Referral

Try make.fun: https://make.fun/r/hv9zk8y5
