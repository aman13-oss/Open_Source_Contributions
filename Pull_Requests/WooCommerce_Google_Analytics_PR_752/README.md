# woocommerce-google-analytics-integration PR #752 — Fix Rapid Repeated Add-to-Cart Events in Block Product Grids

## 1. Project Overview

**Project:** WooCommerce Google Analytics Integration

This WordPress plugin tracks WooCommerce e-commerce activity in Google Analytics, including GA4 `add_to_cart` events.

**Contribution Type:** Bug Fix

**Status:** Merged

## 2. Problem Statement

When a customer clicked **Add to cart** twice in quick succession on a WooCommerce block product grid, the cart contained two units but Google Analytics sometimes recorded only **one** `add_to_cart` event.

The existing 200 ms deduplication window treated the genuine second addition as a duplicate. This caused underreported add-to-cart activity.

## 3. How the Bug Was Found

I investigated an end-to-end test failure while working on [PR #748 — Classic cart variation removal tracking](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/748).

The failing Blocks test was a **separate issue**, so I created PR #752 instead of mixing unrelated changes into #748.

A new regression test reproduced the bug: it **failed before** the fix and **passed after** the fix.

## 4. Solution Implemented

Updated `assets/js/src/integrations/blocks.js` to distinguish notifications by their source:

- Track recent product additions with a source label: `hook` or `store-api`.
- Deduplicate matching notifications **from different sources** that represent the same add.
- Preserve legitimate repeated additions **from the same source**, even when they occur within 200 ms.
- Retain the 200 ms expiration window for the recently-added entries.
- Add a JavaScript regression test in `tests/js/block-grid-add-to-cart.test.js` for two rapid additions.
- Clarify the deduplication comment after maintainer feedback.

The change fixes missing events without introducing duplicate events when the hook and Store API both report one action.

## 5. Testing

**Local verification reported in PR #752:**

- JavaScript unit tests: **115 passed, 0 failed**.
- Targeted Playwright E2E scenarios for repeated additions and duplicate prevention: **2 passed**.
- ESLint and formatting checks: Passed.
- Regression test: failed on the original implementation and passed with the fix.

The full E2E suite was also run during investigation, with **99/99 tests passing** after the fix was applied.

**GitHub CI:** The PR checks passed prior to merge.

## 6. Code Review

Project maintainer [@triple0t](https://github.com/triple0t) reviewed, manually tested, and **approved** the pull request.

The maintainer confirmed:

- On `trunk`, two rapid adds produced two cart units but only one `add_to_cart` event.
- With PR #752, two adds produced two events.
- On the All Products block, one add still produced only one event despite both hook and Store API notifications.
- The regression test failed on `trunk` and passed with the fix.

The maintainer suggested clearer documentation of source-based deduplication. I updated the relevant comment in commit `554ae91`. The other review suggestions were explicitly non-blocking.

## 7. Merge Details

- **Pull Request:** [#752 — Fix rapid repeated add-to-cart events in block product grids](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/752)
- **Status:** Merged
- **Merged On:** December 4, 2026
- **Merged Into:** `woocommerce:trunk`
- **Merge Commit:** [`539a2bc`](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/539a2bc45f1f777e0958a5af2f51e11ea5a234d9)

### Proof of Contribution

- [View the merged pull request](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/752)
- [View the merge commit](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/539a2bc45f1f777e0958a5af2f51e11ea5a234d9)

## 8. Skills Practiced

- JavaScript and event tracking
- WooCommerce Blocks and Store API
- GA4 e-commerce event deduplication
- Asynchronous timing and race-condition debugging
- Node.js unit testing and Playwright E2E testing
- GitHub CI, pull requests, and maintainer code review

## 9. Key Learning

This contribution showed how time-window deduplication can accidentally suppress legitimate user actions. Distinguishing **event source** from **event timing** allowed genuine repeated adds to be tracked while suppressing duplicate notifications from separate tracking paths.

---

*This document records my merged open-source contribution. The implementation remains in the original WooCommerce repository.*
