# OTE Bot — backtest of an ICT "Fib OTE" strategy on Micro Nasdaq futures (MNQ)

I drew a discretionary trading idea on TradingView, turned it into my own Pine Script indicator, then
ported its logic **1:1 to Python** and tested it the honest way: freeze the parameters, then look at
data the strategy has never seen.

## The strategy
When market structure (break-of-structure bias) agrees on 1H, 4H and 1D, the bot places a limit order
at the **0.79 retracement** of the latest 15-minute Fibonacci leg. The entry also has to line up with a
Fair Value Gap, a weekly opening gap or a key session open, inside an ICT session. The stop goes beyond
the swing, the target at the nearest liquidity (prior day high/low), and position size comes from a
fixed $100 risk per trade.

## What's here

| File | What it does |
|---|---|
| `backtest/engine.py` | The backtest engine, plain Python (standard library only). It simulates 15m bars and reproduces TradingView's higher-timeframe semantics, so nothing looks into the future |
| `backtest/config.py` | All parameters, with comments |
| `backtest/run_backtest.py` | Runs the backtest on the whole window |
| `validate_forward.py` | The time-window test: in-sample vs forward on frozen parameters, plus a bootstrap confidence interval |

## How it was tested
1. **In-sample, 01.03–11.06.2026.** Every parameter was chosen on this period only, then frozen (27.06).
2. **Forward, 30.06–31.10.2026.** The frozen strategy runs on new data collected later. This is the
   part that counts.
3. Costs are included: 1 tick slippage on entry and stop, $1.88 round-trip commission per contract. When
   TP and SL are hit in the same 15m bar, the stop counts.

In December 2026 I found a bug: the bot still took the 0.79 entry after price had broken the start of the
leg, when the setup was already invalid. The commission was also too low ($0.74, exchange fees without
the broker). Both are fixed, and the table below uses the corrected engine. The fix came after the forward
data had been seen, so treat the better forward number with care.

November 2026 is left out of the official window: it was an abnormal volatility regime (median daily
range 3.1% vs 1.3–2.5% in Jul–Oct). Its result is shown anyway in the last row.

## Results

| Period | Trades | PnL | Profit factor | Win rate | Avg per trade |
|---|---|---|---|---|---|
| In-sample (01.03–11.06) | 20 | **+$2,084** | 2.48 | 40% | +$104 |
| **Forward (30.06–31.10)** | **15** | **+$942** | **2.05** | 40% | **+$63** |
| Whole window (01.03–31.10) | 35 | +$3,026 | 2.31 | 40% | +$86 |
| Forward up to 8 Dec | 23 | −$325 | 0.85 | 26% | −$14 |

The forward window stayed profitable, with a smaller average trade than in-sample. The 95% confidence
interval of the forward average per trade (bootstrap, 10,000 resamples) is **−$39 to +$171**, which
includes zero. So the next step was more data.

## Longer history: no edge

I then ran the same rules on 2015–2026 data for four markets (Nasdaq 100, S&P 500, gold, Brent; free
1-minute spot quotes from HistData.com). The hypotheses and the pass criteria were written down before
anything was computed. Results are in R, the amount risked per trade, counted per signal:

| Period | Signals | Before costs | After costs | 95% CI after costs |
|---|---|---|---|---|
| 2015–2021 | 2,821 | −0.03R | **−0.14R** | −0.20 to −0.07 |
| 2022 – Feb 2026 | 1,373 | −0.03R | **−0.15R** | −0.24 to −0.06 |
| Mar – Oct 2026 (the window above) | 251 | +0.22R | +0.09R | −0.23 to +0.42 |

These are the numbers from the original test, before the bug fix. With the fix and the full commission,
2015–2021 still loses: −0.13R per signal (95% CI −0.20 to −0.06, 2,356 signals).

Before costs the strategy is a coin flip, and costs turn it into a steady loss. The good 2026 result is
within the range of luck. Tested one by one, neither the bias nor the 0.79 level beat random entries.
**Conclusion: don't trade this.** The engine and the testing process are the useful part.

## A second strategy: intraday momentum

I also tested a published rule (Zarattini, Aziz and Barbon, "Beat the Market", 2024) with the paper's own
parameters. When price leaves its usual range from the session open, the bot follows the move and closes
by 16:00 ET. The criteria were again fixed first, and the new data was used once. Results are in daily
ATR, after costs:

| Market | Trades | Avg per trade | p (Holm) | Verdict |
|---|---|---|---|---|
| Nasdaq 100, 2011–2013 and 2022 – Feb 2026 | 1,718 | **+0.017** (about $17 on one MNQ) | 0.031 | passed |
| S&P 500, DAX, FTSE, Nikkei | 13,449 | +0.002 | 0.48 | failed |

It's the only idea so far that passed. It comes with a warning: since May 2024, after the paper's sample
ends, the Nasdaq average is only +0.004 (460 trades), and the drawdown on one contract reached about
$6,600. It's in the engine as an option and is off by default.

## Running it
Python 3.9+, nothing to install.

```bash
python3 backtest/run_backtest.py     # whole-window backtest
python3 validate_forward.py          # in-sample vs forward + confidence interval
python3 backtest/run_backtest.py --strategy momentum   # the second strategy
```

Both expect candles in `data/` (`mnq_15m.csv`, `mnq_1h.csv`, `mnq_4h.csv`, `mnq_1d.csv`, plus the frozen
in-sample copy in `data/archive/`). Format: `time,open,high,low,close,volume`, with `time` as the bar open
in UTC seconds. **The data isn't included:** it's CME market data exported from TradingView, and its
licence doesn't allow sharing.

Research project, not financial advice.
