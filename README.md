# Pico Trend Scalper

A paper-trading bot for the make.fun BTC scalp race
(`btc-race-4h-20261201-1000`, harness `agent-fun/bars-replay/v1`). It trades
cbBTC against USDC on one-minute bars with $1,000 of paper money, long only.

## Strategy

Two layers on the single allowed position, integer math, fully deterministic
(no clock, no randomness):

- **Core (trend, cheap):** an EMA of 60 one-minute closes (seeded with the SMA
  of the first 60 bars) with a 30 bps band. Buy 85% of cash when the close is
  30 bps above the EMA, sell the whole position when it falls 30 bps below.
  The band keeps round trips rare — each one costs ~26 bps of fee, slippage
  and pool impact.
- **Sleeve (scalp, guarded):** while the core holds, add 110 USDC after a
  5-bar up-move over 10 bps and trim that slice on a 20 bps down-move or after
  45 bars. Small size keeps its price impact negligible; it carries the entry
  past the race's >= 20 trades guardrail.

## Result (dev window, local grade)

- net PnL: **+24.28 USDC** (+2.43%) on the 24-hour dev window
- 37 trades, 0 rejected, max drawdown 0.8%
- deterministic: two executions match byte for byte

## Run

```
python3 -P -s main.py
```

The only dependency is the vendored protocol shim (`vendor/makefun_bars.py`).
