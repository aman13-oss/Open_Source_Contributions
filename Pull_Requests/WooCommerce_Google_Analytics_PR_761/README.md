# WooCommerce Google Analytics Integration PR #761 — Fix GA4 Purchase Revenue Rounding

**Project:** WooCommerce Google Analytics Integration  
**Contribution type:** Bug fix  
**Status:** Merged  
**Pull request:** [#761](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/761)

## Problem

GA4 purchase revenue could differ from the actual discounted order total when coupon discounts and fractional per-unit rounding were involved. Calculating purchase value from rounded unit prices multiplied by quantities could introduce a minor-unit discrepancy.

## Implementation

- Reused line-level order totals when calculating purchase revenue.
- Kept discounted per-unit prices available for item-level reporting.
- Added formatted line totals to the order data passed to the tracker.
- Updated the purchase value calculation to use the shared item-value helper.
- Added regression coverage for discounted lines and fallback behavior when line totals are unavailable.

## Verification

The PR includes JavaScript and PHP regression tests for discounted revenue calculations and rounding behavior. See the original PR for the complete review and CI record.

## Outcome

Merged into the WooCommerce Google Analytics Integration repository.

[View PR #761](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/761)
