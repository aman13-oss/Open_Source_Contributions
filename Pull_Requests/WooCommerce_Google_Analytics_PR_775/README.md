# WooCommerce Google Analytics Integration PR #775 — Restore GA4 404 Event Tracking

**Project:** WooCommerce Google Analytics Integration  
**Contribution type:** Bug fix  
**Status:** Open — review in progress  
**Pull request:** [#775](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/775)  
**Related issue:** [#769](https://github.com/woocommerce/woocommerce-google-analytics-integration/issues/769)

## Problem

When the Track 404 (Not found) Errors setting is enabled, visits to non-existent pages should be visible in GA4. The existing integration did not send a dedicated event for those page views.

## Implementation

- Added the GA4 page_not_found event for 404 pages when tracking is enabled.
- Added a guard to avoid registering the event more than once.
- Updated the setting description to explain the GA4 event name.
- Kept the event free of a custom URL label; GA4 already receives page location and referrer, with sensitive order-key parameters redacted by the existing configuration.
- Re-evaluated 404 tracking after settings rehydration so script re-registration does not lose the event and disabled-to-enabled transitions are handled.

## Verification

Latest local verification reported in the contribution work:

- PHPUnit targeted suite: 21 tests passed, 66 assertions.
- PHPStan: passed with a 512 MB memory limit.
- PHPCS: passed.
- Targeted Playwright 404 event test: passed.
- git diff --check: passed.

The PR remains open; these local results do not imply maintainer approval or merge.

## Review status

Maintainer and automated review feedback has been incorporated through follow-up commits. Final review is still pending.

[View PR #775](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/775)
