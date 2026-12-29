# Momentum-Based Asset Allocation Backtest

## Overview
This project tests a momentum strategy on four ETFs, SPY, IEF, GLD and DBC (US equities, Treasuries, gold and commodities), from June 2007 to October 2026. Each ETF has a fixed 25% weight. A position moves to cash when the ETF's 12-month return is negative and back to the ETF when the return is positive. I compare the strategy with a 60% stocks, 40% bonds portfolio to see whether it beats a typical portfolio, and with an equal-weight portfolio of the same ETFs to see whether the signal itself adds return or reduces risk. After costs, the strategy had a lower annual return than the 60/40 portfolio (6.6% vs. 7.9%) but a much smaller maximum drawdown (-17.2% vs. -29.5%). The drawdown advantage held in all sensitivity tests, and the Sharpe ratio was similar.

## Data
Daily prices come from Yahoo Finance via `yfinance` with `auto_adjust=True`. The prices are adjusted for splits and distributions, so returns are total returns. Daily closes are resampled to month-end.

| Asset class | ETF | Data from |
|---|---|---|
| US equities | SPY | 2000-05 (fetch start) |
| US Treasuries, 7 to 10 years | IEF | 2002-07 |
| Gold | GLD | 2004-11 |
| Commodities | DBC | 2006-02 |
| Cash (1 to 3 month T-Bills) | BIL | 2007-05 |
| US Treasuries, 20+ years (robustness only) | TLT | 2002-07 |

BIL is the cash asset. Its history starts in May 2007, so the first full portfolio is formed at the end of May 2007. The test period runs from June 2007 to October 2026 (233 months).

## Rules
- Signal: an asset is "on" if its 12-month total return is above 0, and "off" otherwise.
- Lag: the signal is computed at month-end *t* and held during month *t+1*.
- Weights: each "on" asset gets 25%. The weight of every "off" asset goes to BIL.
- Rebalancing: monthly, back to target weights. The benchmarks (60/40 SPY/IEF and 25% equal weight) are rebalanced the same way.
- Costs: 10 bps × turnover. Turnover is two-sided (purchases + sales): the sum of |target weight − drifted weight|. The cost is deducted in the following month, and the initial purchase is not charged. All portfolios use the same cost model.

Sharpe is computed on returns in excess of BIL.

## Results
June 2007 to October 2026, after 10 bps costs (`results/metrics.csv`):

| | Strategy | 60/40 | Equal weight |
|---|---|---|---|
| CAGR | 6.56% | 7.92% | 7.05% |
| Volatility | 7.23% | 9.49% | 9.56% |
| Sharpe | 0.72 | 0.71 | 0.62 |
| Max drawdown | -17.2% | -29.5% | -25.9% |
| Calmar | 0.38 | 0.27 | 0.27 |
| Turnover / year | 2.40 | 0.22 | 0.33 |

Share of months the strategy was invested: SPY 83%, GLD 68%, IEF 68%, DBC 52%.

Compared with 60/40, the strategy gave up about 1.4 percentage points of annual return and cut the maximum drawdown by roughly 40%. Its Sharpe ratio was about the same.

## Robustness
| Test | Strategy result | Conclusion |
|---|---|---|
| Costs 0 / 10 / 25 bps | CAGR 6.8 / 6.6 / 6.2%, Sharpe 0.76 / 0.72 / 0.67 | At 25 bps the Sharpe falls below 60/40 (0.70). |
| Lookback 6 / 9 / 12 months | Sharpe 0.80 / 0.66 / 0.72, MDD -7.4 / -17.3 / -17.2% | Results are sensitive to the lookback, with no clear trend across windows. |
| Threshold 0 vs. BIL 12m return (from 6/2008) | Sharpe 0.64 vs. 0.60, MDD -17.2% in both | The threshold choice barely matters. In this subperiod 60/40 had a higher Sharpe (0.75). |
| IEF replaced by TLT (in all portfolios) | Sharpe 0.70, MDD -17.1% (60/40: -28.5%) | Same conclusions as with IEF. |

In every test the strategy's maximum drawdown was never deeper than -17.3%, while 60/40 ranged from -25% to -29.5%. The strategy's Sharpe ratio was not consistently higher than 60/40.

I checked the return calculation by hand in Excel for February 2008 (`results/kasinlasku_2008-02.xlsx`): gross return, cost, net return and turnover matched the Python output to six decimal places. A forced "always on" signal also reproduces the equal-weight portfolio exactly.

## Charts
Cumulative growth after costs (log scale):

![Cumulative growth](results/kumulatiivinen.png)

Drawdown from the previous peak:

![Drawdown](results/drawdown.png)

Strategy allocation over time (positions held each month):

![Allocation](results/allokaatio.png)

## Limitations
- Most of the drawdown advantage comes from 2008-09 and 2022. About 19 years of monthly data contain few independent episodes, and there is no significance test.
- The ETF universe, the 12-month lookback and the 25% weights were chosen with knowledge of past research. The good 6-month result is in-sample and should not be used to pick the parameter.
- With monthly data, drawdowns and trade timing within a month are not visible.
- A flat 10 bps covers spreads and commissions. Taxes, slippage on signal days and execution at the month-end close are not modelled. ETF expense ratios are already included in the prices.
- BIL is both the cash asset and the risk-free rate, so its yield affects both the strategy and the Sharpe ratio.
- All returns are in USD, so a euro-based investor would also carry currency risk.
- Turnover counts both purchases and sales, so it is roughly twice the one-sided figure usually reported for funds.
- Adjusted prices from yfinance can be revised. The fetched data is cached, and the fetch date is logged in `data/hakutiedot.txt`.

## How to run
1. Install Python 3 and the required packages: `pip install yfinance pandas numpy matplotlib jupyter`
2. Create the folders `data/` and `results/` if they do not exist.
3. Run `Backtest.ipynb` from top to bottom.
   - On the first run, prices are downloaded from Yahoo Finance and cached to `data/prices.csv`. The results in this README use data fetched on 2026-11-26 (`data/hakutiedot.txt`). If you delete the file and download again, the results may differ slightly, because yfinance can revise adjusted historical prices.
   - Metrics, sensitivity tables and charts are written to `results/`.

## Use of AI
I used AI (Claude) to support writing code and finding errors. The signal logic, test design and interpretation are my own.
