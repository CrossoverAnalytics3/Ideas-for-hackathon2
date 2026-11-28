---
id: goal_from_forecast
title: What goal should we set for next quarter?
stage: 6
category: product
use_when: Setting a target for a product metric. A goal means something only next to what would happen without the team's work.
entry: goal_from_forecast
inputs:
  - series: daily (or weekly) metric with a DatetimeIndex at a regular frequency
  - horizon: periods in the goal window (e.g. 90 days)
  - season_length: seasonal cycle (7 for daily data with a weekly pattern)
  - target_lift: proposed lift over the baseline forecast, e.g. 0.05 for +5%
  - n_sims: simulated futures
  - seed: random seed
returns: dict with baseline total (P10, P50, P90 of the summed horizon), target, and prob_baseline_reaches_target
prechecks:
  - at least two full seasonal cycles of history
  - known one-off events (outages, promotions) marked or removed
requires: [numpy, pandas, statsmodels]
source: [general practice, not in your 9 projects]
---
## Read it
The baseline is a damped-trend, seasonal exponential smoothing forecast; simulating many futures gives a range instead of one number. If the baseline alone reaches the target in 40% of futures, a "+5%" goal is partly luck. Good goals sit well above the P50 baseline (the team must do something) but inside a range the levers can plausibly move.

## Report as
"Without new work we expect {p50:,.0f} next quarter (80% range {p10:,.0f} to {p90:,.0f}). A +{lift:.0%} goal means {target:,.0f}; the baseline gets there alone in {prob:.0%} of simulated futures."

## Common mistakes
- Setting a goal as "+X% over last quarter" when seasonality alone moves the metric that much.
- Reporting one forecast number without its range.

## Code
```python
import numpy as np
import pandas as pd
from statsmodels.tsa.holtwinters import ExponentialSmoothing


def goal_from_forecast(series, horizon, season_length=7, target_lift=0.05, n_sims=1000, seed=0):
    model = ExponentialSmoothing(series.astype(float), trend="add", damped_trend=True, seasonal="add",
                                 seasonal_periods=season_length, initialization_method="estimated").fit()
    try:  # newer statsmodels renamed random_state to rng
        sims = model.simulate(nsimulations=horizon, repetitions=n_sims, error="add",
                              rng=np.random.RandomState(seed))
    except TypeError:
        sims = model.simulate(nsimulations=horizon, repetitions=n_sims, error="add",
                              random_state=np.random.RandomState(seed))
    totals = np.asarray(sims).sum(axis=0)
    p10, p50, p90 = np.quantile(totals, [0.1, 0.5, 0.9])
    target = p50 * (1 + target_lift)
    return {"baseline_p10": float(p10), "baseline_p50": float(p50), "baseline_p90": float(p90),
            "target": float(target), "prob_baseline_reaches_target": float(np.mean(totals >= target)),
            "point_forecast_total": float(model.forecast(horizon).sum())}
```
