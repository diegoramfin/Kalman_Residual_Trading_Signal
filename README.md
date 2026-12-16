# Kalman Filter Residual Trading Signal

A time-varying regression of SPY on bonds, volatility, the dollar, oil and gold, estimated with a Kalman filter. The residual's z-score drives a mean-reversion strategy, traded both unhedged and factor-hedged.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Kalman_Residual_Trading_Signal/blob/main/Kalman_Residual_Trading_Signal.ipynb)

## Data

Daily prices from Yahoo Finance, 2022 to 2024: SPY, TLT, ^VIX, the Dollar Index (DX-Y.NYB), WTI crude futures (CL=F) and gold futures (GC=F).

## What is inside

- A state-space regression whose betas follow a random walk, estimated with `pykalman`
- One-step-ahead residuals: each day's fitted return uses the betas known the day before
- A 60-day rolling z-score of the filter residual
- Entry beyond ±1.79σ and exit inside ±0.5σ, with positions lagged one day
- A hedged book that offsets exposure to the tradable factors (TLT, crude, gold) with the previous day's betas
- Growth of $1 for the hedged strategy, unhedged strategy and buy-and-hold SPY

## Results from the saved run

The filter runs forward through 2022 to 2024; thresholds were not tuned on a separate period.

| | Total return | Ann. vol | Sharpe | Max drawdown |
| --- | --- | --- | --- | --- |
| Hedged | 17.9% | 5.7% | 1.03 | −4.3% |
| Unhedged | 18.1% | 5.6% | 1.06 | −4.1% |
| Buy-and-hold SPY | 35.7% | 17.5% | 0.69 | −22.1% |

The strategy is in the market about 8% of days.

## Running it

Open the notebook in Colab and run all cells. It needs `yfinance`, `pykalman`, `statsmodels`, `pandas` and `matplotlib`.

## Known limitations

- Thresholds (±1.79σ entry, ±0.5σ exit) were picked by hand, and there are no transaction costs.
- The Kalman noise settings are fixed rather than estimated, so the betas move slowly.
- The VIX and Dollar Index exposures are not hedged, because those indices cannot be held directly.

### Fixed in this version

- Columns are now selected by ticker. Earlier, yfinance's alphabetical column order meant the series labeled SPY was the Dollar Index.
- Oil now uses WTI crude futures (`CL=F`); the ticker `WTI` is W&T Offshore, an oil company.
- Residuals use the previous day's betas, the hedge uses lagged betas, and P&L uses simple returns.

## License

MIT
