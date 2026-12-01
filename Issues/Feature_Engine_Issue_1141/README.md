# Feature-engine Issue #1141 — RandomSampleImputer duplicate indexes

- Project: [Feature-engine](https://github.com/feature-engine/feature_engine)
- Issue: [#1141](https://github.com/feature-engine/feature_engine/issues/1141)
- Status: Reported; local fix committed; maintainer feedback pending.
- Baseline: `d866312`
- Local branch: `fix/1141-random-sample-duplicate-index`
- Local commit: `eaf3238` (not pushed)

## Bug discovery

While investigating imputation edge cases, I reproduced a TypeError when observation-based random sampling encounters duplicate DataFrame index labels. The same input with unique labels succeeds. A search of existing issues and PRs found no exact match, although the search was not exhaustive.

## Reproduction

```python
import numpy as np
import pandas as pd
from feature_engine.imputation import RandomSampleImputer

train = pd.DataFrame({
    "income": [100.0, 200.0, 300.0, 400.0],
    "seed_col": [1, 2, 3, 4],
})
test = pd.DataFrame({
    "income": [np.nan, 999.0, 300.0],
    "seed_col": [1, 2, 3],
}, index=[0, 0, 1])

imputer = RandomSampleImputer(
    variables=["income"],
    random_state=["seed_col"],
    seed="observation",
)
imputer.fit(train).transform(test)
```

Actual: `TypeError: int() argument must be a string, a bytes-like object or a real number, not 'Series'`.

Expected: impute the missing value using its observation's seed, preserving the index and existing values. The unique-index control produced 200.0, 999.0 and 300.0.

## Root cause and local fix

In `feature_engine/imputation/random_sample.py`, `_define_seed()` uses label-based lookup with `X.loc[index, seed_variables]`. Duplicate labels select multiple rows, so the reduction returns a Series rather than a scalar. Label-based assignment also risks updating multiple rows (a suspected consequence, not independently reproduced before the fix).

The proposed fix temporarily resets the index in the observation-seeding branch and restores the original index after imputation. The seed helper and general-seed branch remain unchanged. Black also added two import trailing commas.

## Validation

| Check | Result |
| --- | --- |
| Original regression test before fix | Failed with expected TypeError |
| New automated regression cases | 7 passed |
| Manual edge cases | 6 passed |
| Imputation suite baseline | 102 passed, 84 warnings |
| Imputation suite after fix | 109 passed, 84 warnings |
| Full repository suite | 2,124 passed, 2,275 warnings, 70.90 seconds |
| Black, Flake8 and git diff --check | Passed |

Tests cover duplicate integer and string indexes, duplicate MultiIndex labels, addition and multiplication seeding, numerical and categorical data, missing rows, index preservation and input immutability. The original regression test verifies preservation of the non-missing value.

The full repository warning count was not compared against baseline. Validation was local, not across the full CI version matrix.

## Environment

- macOS
- Python 3.14.6
- Feature-engine 1.9.4
- pandas 3.1.2
- scikit-learn 1.9.1

## Changed files

- `feature_engine/imputation/random_sample.py`
- `tests/test_imputation/test_random_sample_imputer.py`

Local commit: 86 insertions, 2 deletions; working tree clean.

## Next steps

- Await maintainer feedback on the proposed approach.
- Push the branch and submit a PR when appropriate.
- Address review feedback and CI results.

No upstream PR or merge is claimed.
