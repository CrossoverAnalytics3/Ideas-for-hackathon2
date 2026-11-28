---
id: stratified_split
title: Split into train, validation and test
stage: 4
category: prep
use_when: Any supervised model on data without a time order. Run this before any fitting, imputing or scaling.
entry: stratified_split
inputs:
  - df: the cleaned table, target included
  - target: target column name
  - val_size: share for validation
  - test_size: share for test
  - stratify: True for classification (keeps class shares equal across splits)
  - seed: random seed
returns: dict with train, val, test DataFrames and target_shares per split
prechecks:
  - no fitted step (imputer, scaler, encoder, resampler) has touched df yet
  - rows are independent; if one customer has many rows, split by customer instead
requires: [pandas, scikit-learn]
source: [INN Hotels, EasyVisa, ReneWind]
---
## Read it
Train fits. Validation picks models, hyperparameters and the threshold. Test is opened once, at the end (holdout_final_eval). `target_shares` should match across splits within a point or so.

## Report as
"Split {n_train}/{n_val}/{n_test} rows; the positive rate is {share:.1%} in every split."

## Common mistakes
- Imputing or scaling before the split.
- Tuning on test, which makes the reported score optimistic.
- Random splits when rows from one customer land on both sides.

## Code
```python
import pandas as pd
from sklearn.model_selection import train_test_split


def stratified_split(df, target, val_size=0.2, test_size=0.2, stratify=True, seed=42):
    strat = df[target] if stratify else None
    rest, test = train_test_split(df, test_size=test_size, stratify=strat, random_state=seed)
    strat = rest[target] if stratify else None
    train, val = train_test_split(rest, test_size=val_size / (1 - test_size),
                                  stratify=strat, random_state=seed)
    shares = {name: part[target].value_counts(normalize=True).round(4).to_dict()
              for name, part in [("train", train), ("val", val), ("test", test)]}
    return {"train": train, "val": val, "test": test, "target_shares": shares}
```
