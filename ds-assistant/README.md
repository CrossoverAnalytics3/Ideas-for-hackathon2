# Data science assistant: the recipe library

The text library the assistant runs on. Each stage is written as a playbook, each technique as a recipe card with tested code, and the app's job is to match a question to a recipe, fill in its blanks, check it, run it and explain the result.

100 recipes across 9 stages in two tracks: modeling (stages 1 to 5) and product analytics (stages 6 to 9). Every recipe's code runs in the test suite on synthetic data with a known answer (116 tests), and the SQL versions of the core product metrics are run in SQLite and checked against the Python. The library has been run on two real cases, and each one fixed the library: INN Hotels (modeling track) found 2 bugs and 9 gaps, see [`cases/inn_hotels`](cases/inn_hotels/README.md); the product case (Online Retail II and Cookie Cats) found a forecasting failure and 2 missing diagnosis steps, see [`cases/product_case`](cases/product_case/README.md).

```
playbooks/   the process: questions in order, the measure, the rule, the gate
recipes/     one card per technique
  eda/ tests/ prep/ models/ forecast/ validate/ text/
cases/       decision contracts; inn_hotels/ holds a full solution and the library run on it
dsa/         loader, consistency checker, catalog generator, Claude adapter
tests/       every recipe exercised on data with a known answer
CATALOG.md   generated index of all recipes, by stage
```

## How the app uses it

For every question in a stage:

1. **Read** the playbook step: the question, the measure, the rule, the recipe.
2. **Match** the recipe card.
3. **Fill in** the blanks. The blanks are the entry function's parameters, and every one is listed under `inputs` on the card, so the LLM only fills arguments into code that's already tested.
4. **Check** the card's `prechecks` before running (split done, test untouched).
5. **Run** it in the sandbox and log the output with a run ID.
6. **Explain** it with the card's "Read it" and "Report as" sections.

```python
from dsa import load_library

lib = load_library()
lib.check()                          # [] means every card and playbook is consistent
fn = lib.load("threshold_from_cost") # the card's entry function
print(lib.signature("threshold_from_cost"))
# pick_threshold(y_val, p_val, cost_fn, cost_fp)
```

## What's in it

| Stage | Recipes | Covers |
|---|---|---|
| 1 Context | (case file) | decision, unit, costs, baseline policy; uses `power_sample_size` and `business_impact` |
| 2 EDA | 14 | overview, missing, duplicate groups, balance, domain rules, profiles, target links, correlation, leakage scan, time coverage, cohorts, RFM, tiered fees |
| 3 Tests | 11 | Welch t, paired t, two-proportion z, chi-square, ANOVA + Tukey, Mann-Whitney, assumptions, bootstrap CI, power, multiple testing, A/B readout with SRM |
| 4 Build | 36 | splits (plain or grouped), imputing, transforms, encoding, VIF, resampling; OLS, lasso/ridge, logistic odds with p-value elimination and a linearity check, pruned trees with rules, ensembles, tuning, stacking, Poisson, K-means, hierarchical, PCA, isolation forest, Kaplan-Meier, Cox, basket pairs; 3 forecasters; text baseline, LLM extraction, RAG, text-to-SQL |
| 5 Validate | 18 | metrics, cost or curve-based threshold, value captured, overfit gap, CV stability, business-unit error, calibration, lift and KS, permutation importance, segment fairness, cluster stability, drift (PSI), dummy baselines, locked test eval, money impact, forecast backtest, LLM eval |
| 6 Product metrics | 5 | DAU/WAU/MAU and stickiness, ordered funnels, day-N retention (all three with SQL), new vs returning with a fixed lookback, goals set against a year-over-year or simulated baseline |
| 7 Experiments | 8 | power for mean metrics, delta-method ratio metrics, CUPED, sequential boundaries, novelty check, segment effects with an interaction test, cluster-randomized readout, decision scorecard with guardrails |
| 8 Causal, no experiment | 3 | difference-in-differences with a pre-trend check, synthetic control with placebos, propensity matching with a balance check |
| 9 Diagnose a movement | 5 | anomaly flag against the same weekday, calendar adjustment, drill-down by segment, mix vs rate decomposition with a Simpson's check, metric tree contributions |

Stage 1 routes a product question (a metric, a launch, an experiment, a metric that moved) to stages 6 to 9 instead of the modeling track.

## Card format

```
---
id: threshold_from_cost          # matches the file name
title: Pick the threshold from business costs
stage: 5                         # its stage's playbook must reference it
category: validate               # matches the folder
use_when: ...
entry: pick_threshold            # function defined in the code block
inputs:                          # must equal the entry's parameters
  - y_val: true 0/1 labels on validation
returns: ...
prechecks: [...]
requires: [numpy, scikit-learn]
source: [ReneWind, INN Hotels]
---
## Read it
## Report as
## Common mistakes
## Code
(one python block; product metric cards also carry a ```sql block, tested against the Python)
```

`lib.check()` enforces all of that, and the test suite runs it.

## Where the source tags come from

The `source` field maps each card to the project in your list it came from. Your notebooks aren't in this repo, so I wrote the code from standard practice. Read the tags as a map of where you met each technique; the code itself may differ from what you wrote. Cards tagged "general practice, not in your 9 projects" are the ones I added because business work needs them: forecasting, survival, power analysis, calibration, drift, leakage, fairness by segment, and a few others.

If you paste in your notebook code for a card, keep the entry signature and the tests will tell you if anything broke.

## Known limits

- `cox_ph`'s proportional-hazards check is an approximation. In 200 simulations it raised false alarms about 8% of the time at alpha 0.05 (nominal 5%) and caught a clear violation every time. lifelines wouldn't install in this environment, so there's no cross-check against it.
- `dsa/llm_claude.py` is tested offline against a fake client. It hasn't been run against the live API.
- `market_basket_pairs` does pairs only; 3+ item sets need an association-rules library.
- Thresholds on the cards (20% imbalance, |skew| over 1, PSI 0.25, silhouette guides) are conventions or example rules. Set your own in the case file.

## Run the tests

```
pip install -r requirements.txt
python -m pytest tests -q
python -m dsa.catalog   # after adding or editing a card
```
