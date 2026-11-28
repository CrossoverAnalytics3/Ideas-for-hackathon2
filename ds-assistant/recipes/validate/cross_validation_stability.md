---
id: cross_validation_stability
title: Is the score stable or a lucky split?
stage: 5
category: validate
use_when: Before trusting any single validation score, and always on small data.
entry: cross_validation_stability
inputs:
  - estimator: unfitted model or Pipeline
  - X: training features
  - y: training target
  - scoring: sklearn scorer name
  - cv: number of folds
  - seed: random seed for the fold shuffle
  - std_flag: fold standard deviation above which the score is flagged unstable
returns: dict with mean, std, folds, unstable
prechecks:
  - X and y are train only
  - prep is inside the estimator Pipeline
requires: [numpy, scikit-learn]
source: [EasyVisa, ReneWind]
---
## Read it
Report the mean with its spread. If two models' means are closer than about one fold standard deviation, the data can't tell them apart; pick the simpler one.

## Report as
"{scoring} averages {mean:.3f} across {cv} folds (±{std:.3f})."

## Common mistakes
- Quoting the best fold.
- Plain KFold on a sorted classification dataset (folds with no positives). This recipe stratifies classifiers.

## Code
```python
import numpy as np
from sklearn.base import is_classifier
from sklearn.model_selection import KFold, StratifiedKFold, cross_val_score


def cross_validation_stability(estimator, X, y, scoring, cv=5, seed=1, std_flag=0.05):
    splitter = (StratifiedKFold if is_classifier(estimator) else KFold)(cv, shuffle=True,
                                                                        random_state=seed)
    scores = cross_val_score(estimator, X, y, scoring=scoring, cv=splitter, n_jobs=-1)
    return {"mean": float(scores.mean()), "std": float(scores.std()),
            "folds": scores.tolist(), "unstable": bool(scores.std() > std_flag)}
```
