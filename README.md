# Nasdaq-100 Alpha/Beta Stock Selection with GMVP Weights

A monthly backtest (2012-2024) of 2 long-only, 5-stock portfolios, compared with QQQ.

Course project: RMBI3110, Assignment 2.

## Strategies

| | Basic | Clustering |
|---|---|---|
| Universe | Nasdaq-100 stocks with a full 3-month history | same |
| Signal | CAPM alpha and beta vs QQQ, 3 months of daily returns | same |
| Filter | 0 < beta < 1 | same |
| Selection | 5 stocks with the highest alpha | K-Means (5 clusters on return paths), best-alpha stock in each cluster |
| Weights | Long-only GMVP, 1-month covariance | same |
| Rebalance | Monthly, hold to next month end | same |

## Results

_To add after a full run with live data (see "How to run")._

## Bug fixes from the original notebook

The original notebook (`original/`) did not run. I fixed these problems:

1. **Wikipedia HTTP 403**: requests had no User-Agent. Added a header, and the code now finds the table by its `Ticker` column, not by a fixed index.
2. **Wrong data period**: one cell set the start date to 2020-01-01, but the backtest starts in 2012. 2012-2019 had no data.
3. **Look-ahead by 1 day**: the holding period started on the rebalance day, which was also the last day of the estimation window. Now it starts on the next trading day.
4. **Return calculation**: monthly return was the sum of daily returns. Now it is buy-and-hold compounding: `w · ((1+r).prod() - 1)`.
5. **Holding period**: "+30 days" did not match month ends, so periods overlapped or skipped days. Now each period is month end to next month end.
6. **Stocks not yet listed**: missing prices were set to 0% return, so new stocks looked like zero-beta stocks. Now the universe at each date has only stocks with a full 3-month history.
7. **Clustering fallback**: when a cluster had no stock with 0 < beta < 1, the fallback could add the same ticker 2 times. Now it adds the next best alpha stock that is not already selected.
8. **Empty selection**: if no stock passed the filter, the optimizer crashed. Now the month is skipped.
9. **Added**: QQQ benchmark, CAGR, volatility, hit rate vs QQQ, equity curve and drawdown chart, local price cache.

## Limits

- **Survivorship bias**: the universe is the current Nasdaq-100 list, applied back to 2012.
- No transaction costs. Risk-free rate = 0.
- 3-month alpha is a noisy signal.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook backtest.ipynb
```

Or open `backtest.ipynb` in Google Colab. The first run downloads prices from Yahoo Finance (via `yfinance`) and saves them to `data/prices.csv`. This file is not in the repo.

## Files

| File | Content |
|---|---|
| `backtest.ipynb` | Fixed and tested backtest |
| `original/RMBI3110_ASM2_original.ipynb` | Original assignment notebook |
| `requirements.txt` | Python packages |
