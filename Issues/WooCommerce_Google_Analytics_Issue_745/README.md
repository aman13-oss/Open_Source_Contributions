# WooCommerce Issue #745 — Incorrect Variation Removal Tracking

**Project:** WooCommerce Google Analytics Integration

**Issue:** [#745 — Classic cart: Removing a product variation tracks the wrong variation in remove_from_cart event](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/745)

**Status:** Closed as completed — fixed by [merged PR #748](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/748) on **December 7, 2026**.

## Bug Discovery and Reproduction

The classic WooCommerce cart could incorrectly report the variation removed from the cart to GA4. I reproduced the issue in a local WooCommerce store, using a variable product with Red and Blue variants sharing a parent product ID.

1. Add one Red T-shirt (₹500) and two Blue T-shirts (₹700 each).
2. Open the classic cart using `[woocommerce_cart]`.
3. Remove the Blue variation.
4. Inspect the GA4 `remove_from_cart` event in `window.dataLayer`.

| Field | Incorrect event | Expected / verified after fix |
| --- | --- | --- |
| Variation | color: Red | color: Blue |
| Quantity | 1 | 2 |
| Unit price | ₹500 | ₹700 |

## Root Cause

`removeFromCartHandler` in `assets/js/src/integrations/classic.js` used the parent product ID to locate a removed product. Different variations can share the same parent ID, so this could select the wrong cart line.

## Fix and Review Outcome

The completed fix in PR #748:

- Identifies removals by classic cart-row/cart item key instead of relying solely on parent product ID.
- Handles mini-cart variation removals via `data-cart_item_key`.
- Preserves simple-product tracking, including items added after page load through AJAX.
- Supports sold-individually product variations with hidden quantity input fields.
- Adds regression coverage for cart and mini-cart removals, with shared test setup.

Maintainer **@triple0t** tested the fix, confirmed the correct variations are reported by both cart and mini-cart, and approved the PR. The original issue was closed on merge.

## Testing

**Final local checks after rebase:**
- JavaScript tests: **121/121 passed**.
- Cart removal regression tests: **6 passed**.
- ESLint and `git diff --check`: Passed.

**GitHub CI:** Required checks passed, including E2E, JS, PHP, static analysis, and build checks.

An unrelated Blocks add-to-cart CI regression was resolved in the separately merged [PR #752](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/752). PR #748 was then rebased onto updated `trunk` and passed CI.

## Original Development Notes

The initial local change was made on branch `fix/745-classic-cart-variation-removal`, with an early commit `d25deb4`. Initially, the test suite covered the main classic cart and simple-product removal; maintainer feedback prompted expanded mini-cart, AJAX, and sold-individually tests before the final merge.

## Merge Details and Proof

- [Original issue #745 — closed](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/745)
- [Merged PR #748](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/748)
- [Merge commit `587da4f`](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/587da4f9249f2441e10c97539bbbfaf063c543ec)
- [Detailed PR #748 documentation](../../Pull_Requests/WooCommerce_Google_Analytics_PR_748/README.md)

**Merged on:** December 7, 2026, into `woocommerce:trunk`, by [@triple0t](https://github.com/triple0t).
