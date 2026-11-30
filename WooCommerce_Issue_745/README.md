# WooCommerce Issue #745 — Incorrect variation removal tracking

**Project:** WooCommerce Google Analytics Integration

**Issue:** [#745 — Classic cart: Removing a product variation tracks the wrong variation in remove_from_cart event](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/745)

**Status:** Bug reported; local fix committed; awaiting maintainer feedback before PR submission.

## Bug discovery and reproduction

I investigated the classic cart removal tracking code, configured a local WooCommerce test store, and created a variable product with Red and Blue variations sharing parent product ID 17. I used the classic cart shortcode and tested as a guest in Chrome Incognito.

1. Add one Red T-shirt (₹500) and two Blue T-shirts (₹700 each).
2. Open the classic cart and remove the Blue variation.
3. Inspect the GA4 `remove_from_cart` event in `window.dataLayer`.

| Field | Incorrect event | Expected and verified after fix |
| --- | --- | --- |
| Product ID | 17 | 17 |
| Variation | color: Red | color: Blue |
| Quantity | 1 | 2 |
| Unit price | 500 | 700 |

## Root cause

`removeFromCartHandler` in `assets/js/src/integrations/classic.js` looked up products by parent product ID. Multiple variations can share that ID, so the lookup could return the first variation instead of the removed cart item.

## Local implementation

- Created branch `fix/745-classic-cart-variation-removal`.
- Reused the existing cart-row lookup helper `getProductFromCartItemRow` to identify the item using its cart item key.
- Retained the existing product-ID lookup for removals outside the classic cart row, including the mini-cart.
- Added a guard to avoid dispatching an event without a resolved product.
- Resolved variable-shadowing and formatting lint errors.

## Testing and validation

- Added `tests/js/classic-cart-removal.test.js`.
- Confirmed the variation regression test failed before the fix and passed afterward.
- Added classic-cart and mini-cart simple-product regression tests.
- Baseline: 109 JavaScript tests passed. After changes: 112/112 passed.
- Development webpack build succeeded.
- Manually verified the corrected Blue variation payload in the browser.
- ESLint, whitespace checks and pre-commit lint-staged checks passed. A non-blocking React detection warning remained.

## Local commit

- Commit: `d25deb4`
- Message: `Fix classic cart removal tracking for product variations`
- Two files changed; 174 insertions and 3 deletions.
- Working tree clean after commit.

## Environment

WooCommerce Google Analytics Integration 2.4.5, WooCommerce 11.3.1, Docker/wp-env, Chrome guest session, local trunk baseline `e5b1bd1`.

## Next steps

- Await maintainer feedback.
- Check remaining edge cases, including multiple variations in the mini-cart.
- Push the fix branch and submit a linked pull request when ready.
- Update this record with review and merge outcomes.

The fix is currently local; no pull request or merge is claimed.
