# DAYAONE TERMINAL — Professional Market Intelligence

A single-file, Bloomberg-style market intelligence terminal (`index.html`). Open it in any
modern browser — no build, no server, no dependencies. All market data is a **simulated live
feed** for education and demo only; it is **not real-time exchange data and not investment advice**.

## Run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Type a mnemonic in the command bar and press `<GO>` (Enter), e.g. `RELIANCE GP`,
`BANKNIFTY OMON`, `EQS`, `STRAT`, `VAR`. Function keys F1–F12 switch core screens.

## Modules

Core: **WEI** (world indices + breadth), **MOST** (most active), **GP** (price chart),
**DES** (security profile), **FA** (financials/DuPont), **OMON** (option chain + Black–Scholes
Greeks), **FUT** (futures/basis), **EQS** (screener), **HEAT** (heatmap), **FX** (forex/commodities/crypto),
**TOP** (news + macro), **CALC** (ICAI FM/SFM formula lab), **PORT** (portfolio P&L),
**ANR** (analyst consensus), **RV** (relative valuation), **WB** (world bonds/yield curves),
**CORR** (correlation matrix), **WL** (watchlist + alerts), **AI** (Claude-powered Hinglish analyst),
**TRADE** (paper trading + margin/charges), **BT** (backtest engine).

### Advanced modules

- **STRAT — Options Strategy Builder:** multi-leg payoff diagram with presets (spreads,
  straddle, strangle, iron condor, butterfly), live breakevens, max profit/loss, and net
  Greeks scaled to lot size.
- **VAR — Portfolio Risk Lab:** Historical & Parametric Value-at-Risk, CVaR / Expected
  Shortfall, Monte Carlo P&L distribution over a chosen horizon, and per-holding risk
  contribution.
- **SEAS — Seasonality & Breadth:** monthly returns heatmap, cumulative advance/decline
  line, 52-week high/low breadth, and an RRG-style sector rotation scatter.
- **GP technical levels:** Bollinger Bands, classic pivot points, Fibonacci retracements,
  and candlestick pattern recognition.

> Educational simulation only — not investment advice.
