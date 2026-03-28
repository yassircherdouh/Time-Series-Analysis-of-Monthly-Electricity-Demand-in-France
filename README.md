# Time Series Analysis of Monthly Electricity Demand in France

## Overview
This repository presents a time-series analysis of monthly electricity demand in France (2015-01 to 2024-12, 120 observations), using data from Ember Energy.

The objective is to model seasonality and trend, validate model assumptions, and produce reliable short-term forecasts with uncertainty intervals.

## Data
- Primary file: `dataset.csv`
- Key fields used in modeling:
   - `Date` (monthly timestamp)
   - `Value` (electricity demand, TWh)
- Source: https://ember-energy.org/data/monthly-electricity-data/

## Method (Notebook: `TSAC_Project.ipynb`)
Main workflow:
1. Build France monthly series from raw data.
2. Split data into train (2015--2023) and test (2024).
3. Compare deterministic seasonal baseline vs. stochastic SARIMA.
4. Apply Box--Cox transformation ($\lambda = -0.7$) and differencing ($d=1, D=1$).
5. Identify and estimate SARIMA candidates.
6. Validate residuals (Ljung-Box, Runs, Shapiro-Wilk).
7. Forecast 12 months ahead and evaluate accuracy.

## Final Model and Results
- Selected model: SARIMA$(1,1,1)(1,1,1)[12]$
- Test period: 2024 (12-step forecast)
- Performance:
   - MAPE: **1.82%**
   - RMSE: **0.89 TWh**
   - 12/12 actual values within 80% prediction intervals

## Tech Stack
R notebook environment (Colab/Jupyter with R kernel), using:
- `readr`, `dplyr`, `ggplot2`
- `forecast`, `tseries`, `randtests`

## How to Reproduce
Open `TSAC_Project.ipynb` and run all cells in order.

## License
This project is open for reuse and inspiration, including adaptation and exploitation, with mandatory attribution and citation.

See [LICENSE.md](LICENSE.md) for full terms.

