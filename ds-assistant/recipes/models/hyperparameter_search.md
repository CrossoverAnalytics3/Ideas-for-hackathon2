---
id: hyperparameter_search
title: Tune a model with cross-validated search
stage: 4
category: models
use_when: After tree_ensembles_compare picks 1 to 3 candidates.
entry: hyperparameter_search
inputs:
  - estimator: unfitted model or Pipeline (prep inside, so each fold refits it)
  - param_grid: "dict of parameter -> list of values (use model__param names for a Pipeline)"
  - X_train: training features
  - y_train: training target
  - scoring: sklearn scorer name
  - search: grid (try every combo) or random (sample n_iter combos)
  - n_iter: combos to try for random search
  - cv: number of folds
  - seed: random seed
returns: dict with best_params, best_cv_score, best_cv_std, best_train_score, top (top 5 combos), best_estimator (refit on all of train)
prechecks:
  - search runs on train only; validation and test stay out
requires: [pandas, scikit-learn]
source: [EasyVisa, ReneWind]
---
## Read it
`best_cv_std` tells you whether the winner is really better: if the top 5 sit within one standard deviation of each other, pick the simplest. A train score far above the CV score means the grid allowed too much complexity.

Random search with 30 to 60 draws usually finds a combo close to the grid's best at a fraction of the cost.

## Report as
"Tuned {model}: CV {scoring} {best_cv_score:.3f} ± {best_cv_std:.3f} with {best_params}."

## Common mistakes
- Searching with validation or test data inside the CV.
- Preprocessing outside the pipeline, so each fold sees statistics from the others.

## Code
```python
import pandas as pd
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV


def hyperparameter_search(estimator, param_grid, X_train, y_train, scoring,
                          search="random", n_iter=30, cv=5, seed=1):
    common = dict(scoring=scoring, cv=cv, n_jobs=-1, return_train_score=True, refit=True)
    if search == "grid":
        s = GridSearchCV(estimator, param_grid, **common)
    else:
        s = RandomizedSearchCV(estimator, param_grid, n_iter=n_iter, random_state=seed, **common)
    s.fit(X_train, y_train)
    r = pd.DataFrame(s.cv_results_)
    i = s.best_index_
    top = r.sort_values("rank_test_score")[["params", "mean_test_score", "std_test_score",
                                            "mean_train_score"]].head(5)
    return {"best_params": s.best_params_, "best_cv_score": float(r.loc[i, "mean_test_score"]),
            "best_cv_std": float(r.loc[i, "std_test_score"]),
            "best_train_score": float(r.loc[i, "mean_train_score"]), "top": top,
            "best_estimator": s.best_estimator_}
```
