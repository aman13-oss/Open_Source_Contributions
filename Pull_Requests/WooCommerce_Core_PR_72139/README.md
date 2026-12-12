# WooCommerce Core — PR #72139

**Pull Request:** https://github.com/woocommerce/woocommerce/pull/72139  
**Issue:** https://github.com/woocommerce/woocommerce/issues/72131  
**Status:** Merged on December 12, 2026  
**Title:** Fix fulfillment CSV mapping dropdowns on narrow screens

## Problem

On narrow screens, the fulfillment CSV importer mapping table overflowed horizontally, leaving the **Map to field** dropdowns clipped or outside the viewport. An earlier proposed scroll-wrapper approach also introduced unwanted horizontal scrolling around 600–660px.

## Solution

- Updated the importer stylesheet to stack mapping rows vertically below 600px.
- Kept the existing desktop table layout and column widths unchanged.
- Allowed long CSV values, such as tracking numbers and URLs, to wrap.
- Removed the unnecessary scroll wrapper and fixed table-width declarations after maintainer review.
- Included a patch changelog entry.

## Validation

- Local Prettier, Stylelint, and `git diff --check` passed.
- Existing mapping-step Jest tests passed during development.
- The maintainer confirmed full dropdown visibility from 375px through desktop widths in both LTR and RTL layouts, no sideways scrolling at 600–660px, and passing importer tests and CI.

## Outcome

Merged into `woocommerce/woocommerce` on December 12, 2026. The final PR changed the importer stylesheet and its changelog entry.

## Lessons

Responsive fixes should preserve existing desktop behavior. A focused CSS change can be more robust and maintainable than adding extra wrappers or forcing fixed table widths.
