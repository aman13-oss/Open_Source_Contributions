# woocommerce-google-analytics-integration PR #743 — Fix Stale Coupon Data in Classic Checkout Tracking

## 1. Project Overview

**Project:** WooCommerce Google Analytics Integration

This WordPress plugin integrates Google Analytics with WooCommerce and tracks e-commerce events, including checkout shipping and payment interactions.

**Contribution Type:** Bug Fix

**Status:** Merged

## 2. Problem Statement

On the classic WooCommerce checkout, coupons can be applied or removed through AJAX without a full page reload. The Google Analytics `add_shipping_info` and `add_payment_info` events were still using cart data captured on page load.

As a result, these events could report outdated coupon information, order values, and product prices, leading to inaccurate checkout analytics.

## 3. Issue

**Issue:** [#740 — Classic checkout: a coupon applied on the checkout page is missing from add_shipping_info and add_payment_info](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/740)

The goal was to ensure that checkout tracking reflects the current cart after AJAX coupon updates.

## 4. Solution Implemented

I updated classic checkout tracking to use refreshed cart data:

- Added a hidden `#ga4w-checkout-cart` element containing cart data as JSON.
- Refreshed that element via WooCommerce checkout AJAX fragments when coupons or totals changed.
- Used the latest cart data for `add_shipping_info` and `add_payment_info` events.
- Retained the original page-load cart data as a fallback when the updated element is unavailable or invalid.
- Only rendered and refreshed the hidden element when checkout tracking is enabled.
- Added JavaScript regression tests and PHPUnit coverage for enabled and disabled tracking.

The changes were rebased on `trunk` after PR #738 was merged, and maintainer review feedback was incorporated.

## 5. Testing

**Manual testing:** I tested classic checkout with a product costing 15, a 10% coupon named `save10`, and two units in the cart.

- With the coupon applied, checkout events reflected `save10`, a cart value of **27**, and unit price of **13.5**.
- After removing the coupon through AJAX without reloading, the events reflected **no coupon**, value **30**, and unit price **15**.
- With checkout tracking disabled, the hidden cart element and its AJAX fragment were absent.

**Automated testing results reported in PR #743:**

- PHPUnit: **164 tests passed**, 446 assertions.
- JavaScript: **109 tests passed**.
- PHP coding standards: Passed.
- ESLint: Passed.
- PHPStan: No errors.
- PHP deprecation check: Passed.
- JavaScript build: Successful.

## 6. Code Review

The pull request was reviewed, manually tested, and approved by the project maintainer **@triple0t**.

- The maintainer confirmed that the coupon application and removal scenarios produced the correct analytics values.
- Review feedback included limiting the new hidden element to enabled tracking and adding PHPUnit tests.
- I addressed a formatting suggestion and clarified the impact of two new public hook callbacks in the PR description.
- The changes were approved and merged.

## 7. Merge Details

- **Pull Request:** [#743 — Fix stale coupon data in classic checkout tracking](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/743)
- **Related Issue:** [#740](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/740)
- **Status:** Merged
- **Merged On:** November 30, 2026
- **Merged Into:** `woocommerce:trunk`
- **Merged By:** [@triple0t](https://github.com/triple0t)
- **Merge Commit:** [`e5b1bd1`](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/e5b1bd11e8761948fe5e0dab1a0da8d6f9aa7bd1)

### Proof of Contribution

The pull request was approved by a maintainer and merged into the original WooCommerce Google Analytics Integration repository.

- [View the merged Pull Request](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/743)
- [View the merge commit and code changes](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/e5b1bd11e8761948fe5e0dab1a0da8d6f9aa7bd1)

These public links document the contribution and its merge.

## 8. Skills Practiced

- PHP and JavaScript
- WooCommerce classic checkout and AJAX fragments
- Google Analytics 4 e-commerce event tracking
- Debugging stale data
- PHPUnit and JavaScript regression testing
- Git, GitHub, rebasing, and code review
- Open-source collaboration

## 9. Key Learning

This contribution showed me how to keep analytics data consistent in an AJAX-driven checkout without requiring a full page refresh. I also gained experience writing regression tests, addressing maintainer feedback, rebasing a PR, and completing the open-source review and merge process.

---

*This document records my contribution and links to the original pull request. The actual source code remains in the original project repository.*
