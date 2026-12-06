# Commodity VaR and Expected Shortfall Toolkit

A Python toolkit that measures the market risk of a $2m crude oil and copper portfolio
using free futures price data (front-month WTI and Comex copper, from 2021).

## What it does
- Calculates 1-day 99% historical VaR and Expected Shortfall over the last 250 trading days.
- Backtests VaR against the previous day's estimate and applies the Basel traffic-light test.
- Explains each backtest exception by commodity and market event.
- Runs stress scenarios, including the actual November 2026 moves.

## Results (as of 4 December 2026)
- 1-day 99% VaR: $93,706; Expected Shortfall: $111,783.
- Backtest: 3 exceptions in 250 days (GREEN), all driven by crude oil falls in March and April 2026
  as the Iran war premium unwound.
- November 2026: crude -20.9% and copper -15.4% cost about $363k, around 3.9 times 1-day VaR,
  with no single-day VaR exception. Stress tests capture gradual, correlated moves that daily VaR misses.

## Extensions
- A long crude / short copper position had higher VaR ($121,200) than the long-only portfolio,
  because the two commodities often moved independently in 2026.
- 97.5% Expected Shortfall ($93,841) is almost identical to 99% VaR ($93,706), consistent with
  FRTB's move from 99% VaR to 97.5% ES.

Built as part of my return to market risk, using Python and an AI coding assistant.
