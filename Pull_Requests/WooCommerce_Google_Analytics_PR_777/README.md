# WooCommerce Google Analytics Integration PR #777 — Include Coupons in Purchase Events

**Project:** WooCommerce Google Analytics Integration  
**Contribution type:** Bug fix / analytics enhancement  
**Status:** Open  
**Pull request:** [#777](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/777)

## Problem

Coupon codes applied to an order should be included in the GA4 purchase event so merchants can analyze purchase activity associated with discounts.

## Implementation

- Added order coupon codes to the formatted order data.
- Included the first applied coupon in the GA4 purchase event payload.
- Made coupon access safe when the cart/order data has no coupons collection.
- Added JavaScript and PHP regression tests for orders with coupons and orders without coupons.
- Added an end-to-end assertion for the purchase event coupon parameter.

## Verification

The original pull request contains the complete implementation, tests, CI status, and review discussion. This PR is currently open, so its final acceptance and merge status are not yet established.

[View PR #777](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/777)
