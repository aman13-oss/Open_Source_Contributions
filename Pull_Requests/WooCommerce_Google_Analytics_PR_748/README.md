# woocommerce-google-analytics-integration PR #748 — Fix Classic Cart Variation Removal Tracking

## 1. Project Overview

**Project:** WooCommerce Google Analytics Integration

This WordPress plugin sends WooCommerce e-commerce events to Google Analytics 4, including `remove_from_cart`.

**Contribution Type:** Bug Fix

**Status:** Merged

## 2. Problem Statement

When multiple variations of the same variable product existed in a classic WooCommerce cart, removing one variation could send a GA4 `remove_from_cart` event describing a **different** variation. For example, removing two Blue T-shirts (₹700 each) could incorrectly report one Red T-shirt (₹500).

The event handler identified the removed item using its **parent product ID**. Because different variations share that ID, the lookup could select the wrong cart line.

## 3. Related Issue

- **Issue:** [#745 — Classic cart: Removing a product variation tracks the wrong variation in remove_from_cart event](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/745)
- **Issue status:** Closed as completed after the PR merged.

The original issue included reproduction steps and an incorrect-event example captured in a local WooCommerce test store.

## 4. Solution Implemented

Updated `assets/js/src/integrations/classic.js` and added regression tests in `tests/js/classic-cart-removal.test.js`.

- Identify the removed product through its **clicked classic-cart row**, using cart item keys to distinguish variations sharing a parent product ID.
- Handle **mini-cart** removal links through `data-cart_item_key` so the right variation is reported even outside the classic-cart form.
- Keep safe product-ID fallback behavior for simple products, including **items added through AJAX after page load**, when the cart snapshot has no matching item key.
- Support **sold-individually variations**, including hidden quantity inputs.
- Preserve ordinary simple-product tracking and avoid dispatching a misleading event when no product can be resolved.
- Add regression tests and share the `window`/`document` test setup through `beforeEach`.

## 5. Testing and Verification

**Manual scenario:** Red variation ×1 at ₹500 and Blue variation ×2 at ₹700 in a classic cart. Removing Blue must report the Blue variation, quantity 2, unit price ₹700, rather than Red.

**Local testing after incorporating the merged Blocks tracking fix:**

- JavaScript tests: **121 passed, 0 failed**.
- Classic cart-removal regression tests: **6 passed**.
- ESLint: Passed.
- `git diff --check`: Passed.

**GitHub CI:** All required checks passed on the rebased PR, including E2E tests, JavaScript tests and lint, PHP tests, PHPStan, build, and Plugin Check.

While investigating an unrelated Blocks E2E failure affecting the earlier CI run, I submitted [PR #752](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/752) as a separate fix. After #752 merged, I rebased #748 on updated `trunk` and the full CI passed.

## 6. Maintainer Review

Maintainer [@triple0t](https://github.com/triple0t) reviewed and tested the fix with a guest checkout environment.

The review identified additional mini-cart variation tracking behavior, plus test organization and documentation improvements. A later CodeRabbit review highlighted AJAX-added simple-product removal and sold-individually variation cases. These were addressed with code changes and regression tests.

On **December 7, 2026**, the maintainer approved the PR and confirmed:

> Thanks for the quick fixes, @aman13-oss! I tested again: the cart and the mini-cart now send the right variation, and items added after the page loads are still tracked.

The previously identified Undo/re-removal edge case was explicitly described as non-blocking during review.

## 7. Merge Details

- **Pull Request:** [#748 — Fix classic cart remove_from_cart tracking for product variations](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/748)
- **Related Issue:** [#745](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/745)
- **Status:** Merged
- **Merged On:** December 7, 2026
- **Merged Into:** `woocommerce:trunk`
- **Merged By:** [@triple0t](https://github.com/triple0t)
- **Merge Commit:** [`587da4f`](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/587da4f9249f2441e10c97539bbbfaf063c543ec)

### Proof of Contribution

- [View merged PR #748](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/748)
- [View merge commit and changes](https://github.com/woocommerce/woocommerce-google-analytics-integration/commit/587da4f9249f2441e10c97539bbbfaf063c543ec)

## 8. Skills Practiced

- JavaScript bug investigation and regression testing
- WooCommerce classic cart, mini-cart, and AJAX event handling
- GA4 e-commerce event correctness
- Product variations, cart item keys, and cart snapshots
- Git rebasing, resolving CI blockers, and open-source collaboration
- Working with maintainer review and automated code review feedback

## 9. Key Learning

Correct GA4 cart tracking depends on identifying **the specific cart line**, not just a shared parent product ID. Testing the mini-cart and AJAX-updated cart alongside the main cart helped make the fix robust and backward-compatible.

---

*This document records a merged contribution to the original WooCommerce repository; it does not duplicate its source code.*
