# WooCommerce Core — PR #72133

**Pull Request:** https://github.com/woocommerce/woocommerce/pull/72133  
**Issue:** https://github.com/woocommerce/woocommerce/issues/72130  
**Status:** Merged on December 11, 2026  
**Title:** Fix fulfillment drawer staying visible after closing quickly

## Problem

When the fulfillment drawer was closed quickly, focus management could scroll the off-screen drawer panel into view, leaving a blank panel visible over the WooCommerce orders page.

## Solution

- Applied `{ preventScroll: true }` when focusing the fulfillment drawer to avoid unintended scrolling.
- Added an accessibility regression test checking that focus does not scroll the drawer container.
- Included a WooCommerce changelog entry.

## Validation

The PR reported two passing Jest suites (14 tests). Its description also documented ESLint checks and a manual reproduction scenario for closing the drawer quickly.

## Outcome

Merged into `woocommerce/woocommerce` on December 11, 2026.

## Lessons

Focus management can have unexpected scrolling side effects in animated or off-screen interfaces. Accessibility tests can help prevent UI regressions.
