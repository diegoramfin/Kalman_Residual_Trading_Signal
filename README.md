# Kalman Filter Residual Trading Signal

A time-varying regression of SPY on bonds, volatility, the dollar, oil and gold, estimated with a Kalman filter. The residual's z-score drives a mean-reversion strategy, traded both unhedged and factor-hedged.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Kalman_Residual_Trading_Signal/blob/main/Kalman_Residual_Trading_Signal.ipynb)

## Data

Daily prices from Yahoo Finance, 2022 to 2024: SPY, TLT, ^VIX, DX-Y.NYB, WTI and GC=F.

## What is inside

- A state-space regression whose betas follow a random walk, estimated with `pykalman`
- A 60-day rolling z-score of the filter residual
- Entry beyond ±1.79σ and exit inside ±0.5σ, with positions lagged one day
- A hedged book that offsets the position's exposure to each factor using the current betas
- Growth of $1 for the hedged strategy, unhedged strategy and buy-and-hold SPY

## Running it

Open the notebook in Colab and run all cells. It needs `yfinance`, `pykalman`, `statsmodels`, `pandas` and `matplotlib`.

## Known limitations

- **The column labels are wrong.** `yfinance` returns tickers in alphabetical order, but the notebook renames them in download order. The series labeled SPY is the Dollar Index, so the model and the backtest are not trading SPY. Selecting columns by ticker would fix it.
- `WTI` is the ticker for W&T Offshore, an oil company, not WTI crude (`CL=F`).
- Residuals use the filtered state that already includes the same day's return, so they are smaller than a true one-step-ahead forecast error.
- The hedge book takes positions in ^VIX, which is an index and cannot be traded directly.
- Log returns are compounded as simple returns in the equity curves.

## License

MIT
