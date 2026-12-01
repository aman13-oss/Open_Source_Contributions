# Code Review — Feature-engine PR #1138

## Overview

- Project: Feature-engine (Machine Learning / Feature Engineering)
- [Pull request #1138](https://github.com/feature-engine/feature_engine/pull/1138)
- Title: Do not re-add replace_with if already in categorical categories
- [Related issue #1095](https://github.com/feature-engine/feature_engine/issues/1095)
- Review type: Comment (testing-based review, not approval)
- Status: Review submitted; PR open at time of review

## Review scope

RareLabelEncoder.transform previously added the replacement category unconditionally, causing a ValueError when the category already existed. The PR checks category membership before adding it.

## Testing environment

- macOS, Python 3.14.6, pytest 9.2.0
- Baseline commit: `d866312` (separate Git worktree)
- Reviewed commit: `532a518`

## Testing results

| Test | Result |
| --- | --- |
| Baseline RareLabelEncoder tests | 29/29 passed |
| PR RareLabelEncoder tests | 31/31 passed |
| Complete encoding module | 345/345 passed (includes the 31 tests) |
| Original bug reproduction | ValueError: new categories must not include old categories: {'Rare'} |
| Default replacement label | Passed; Pune mapped to Rare without duplicate-category error |
| Custom replacement label | Passed with Other |
| Repeated transformations | Three successive transformations produced equal DataFrames in the tested case |
| Black and Flake8 | Passed |

## Limitations

The RareLabelEncoder Pandas deprecation warning was present on both baseline and PR. The full encoding suite emitted 155 warnings; not all were compared against baseline. Python 3.9 and 3.10 CI failures were not independently verified. Testing was limited to the stated environment and scenarios, not the entire project suite.

## Outcome

The original bug was independently reproduced and the fix verified. No functional issues were found in the tested scenarios. A review comment documenting results and limitations was submitted on the PR. No approval or merge is claimed.
