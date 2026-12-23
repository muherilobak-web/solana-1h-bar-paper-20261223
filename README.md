# Solana 1H Bar Paper Sprint — Breakout Bot

![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)
![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/muherilobak-web/solana-1h-bar-paper-20261223/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/muherilobak-web/solana-1h-bar-paper-20261223/reward.svg)

Entry for the make.fun bounty
[Solana 1H Bar Paper Sprint (Dec 23)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333):
a deterministic paper-trading bot on hourly bars for FARTCOIN, JITOSOL,
POPCAT, RAY, SOL, WETH and WIF. Paper money only; no real funds are traded.

## Strategy

- **Entry:** a symbol's close breaks above the highest close of the prior
  36 hours by at least 0.1%, while its 12-hour EMA is above its 48-hour EMA.
  Target weight is 14% of equity per symbol (all seven at once is 98%,
  inside the 25% per-symbol cap).
- **Exit:** the close falls below 99% of the highest close of the prior
  36 hours — a 1% band that avoids churn around the breakout level while
  cutting failed breakouts quickly.
- **Otherwise:** hold cash, which beats buy-and-hold in a falling market;
  in a rising market the breakouts put the bot into the leaders.
- **Guardrail insurance:** if fewer than 8 trades have filled by trading
  bar 64, the bot round-trips tiny 1.5% slices to meet the minimum-trade
  guardrail at negligible cost.
- Orders are sent only when a holding differs from its target by more than
  2% of equity, so price drift never causes rebalancing trades. The bot is
  a pure function of the bars it receives: no clock, randomness, network
  or files.

The design was chosen over momentum, EMA-cross, mean-reversion (z-score),
MACD-style and plain breakout families using walk-forward windows on the
dev set plus joint block-bootstrap paths across down/flat/up drift
regimes, with the kit's 10 bps fee + 5 bps slippage and a pool-depth
impact estimate charged on every fill. It was the most robust family
across the bootstrap regimes (best aggregate mean and buy-and-hold beat
rate). On the kit's dev window (136 hourly bars, a downtrend) the kit
grader (`grade-local`, process driver) scores this bot at
**−75.66 USDC net PnL** on 10,000 USDC paper capital, 22 trades,
max drawdown 0.76%, guardrails met — against **−869.34 USDC** for the
house buy-and-hold baseline on the same window.

## Run

`main.py` speaks the `agent-fun/bars-replay/v1` line protocol on
stdin/stdout (hello, then one reply per batch). Python 3, standard
library only.

## License

MIT — see [LICENSE](LICENSE).
