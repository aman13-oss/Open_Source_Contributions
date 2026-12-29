# WooCommerce Google Analytics Integration PR #780 — Preserve Checkout Cart JSON with HTML Entities

**Project:** WooCommerce Google Analytics Integration  
**Contribution type:** Bug fix  
**Status:** Merged on December 28, 2026  
**Pull request:** [#780](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/780)

## Problem

The enhanced checkout cart fragment embeds formatted cart data in a hidden HTML element. Escaping the JSON with the generic attribute escaper could alter existing HTML entities in product names when the browser reads the data attribute.

## Implementation

- Replaced the generic attribute escaping with WooCommerce's JSON-specific wc_esc_json() helper.
- Added a unit regression test using a product name containing an existing HTML entity.
- Verified that the JSON remains decodable and the original entity text is preserved after reading the HTML attribute.

## Verification

The original PR contains the implementation, regression test, review discussion, and CI results.

## Outcome

The pull request was merged into the WooCommerce Google Analytics Integration repository.

[View merged PR #780](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/780)
