---
id: domain_rules
title: Any values that can't be real?
stage: 2
category: eda
use_when: Always. Every business table has rules (prices are positive, check-out comes after check-in).
entry: domain_rules
inputs:
  - df: the raw table
  - rules: "dict of rule name -> pandas query string that selects the BAD rows, e.g. {'negative_price': 'price < 0'}"
returns: dict of rule name -> {violations, share, example_index}
prechecks:
  - each rule selects violations, not valid rows
requires: [pandas]
source: [ReCell, INN Hotels, FoodHub]
---
## Read it
Each violation needs a cause before a fix. A negative count is often a return or a sign flip; a date out of order is often a time zone or a typo. The fix goes in Stage 4 (fix_impossible_values), and the rule stays here so the next data pull gets the same check.

## Report as
"Rule '{name}': {violations} rows ({share:.1%}) break it."

## Common mistakes
- Writing the query for valid rows and reading the count backwards.
- Deleting violating rows without asking whether they mean something (returns, cancellations).

## Code
```python
import pandas as pd


def domain_rules(df, rules):
    out = {}
    for name, query in rules.items():
        bad = df.query(query, engine="python")
        out[name] = {
            "violations": int(len(bad)),
            "share": float(len(bad) / max(len(df), 1)),
            "example_index": bad.index[:5].tolist(),
        }
    return out
```
