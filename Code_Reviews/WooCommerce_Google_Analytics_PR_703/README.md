# Code Review — WooCommerce PR #703

## Overview

- Project: WooCommerce Google Analytics Integration
- [Pull request #703](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/703)
- Title: Report add_to_cart from block grid buttons only once the store accepts the add
- [Submitted review](https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/703#pullrequestreview-6119552480)
- Review type: Comment (testing-based review, not approval)
- Status: Review submitted (comment); PR merged into `trunk` on December 1, 2026

## Review scope

The PR moves block-grid add-to-cart tracking to successful Store API responses to avoid duplicate events and tracking unsuccessful adds. It also preserves product categories using page data.

## Testing environment

- WooCommerce 11.3.1
- Local WordPress environment using Docker and wp-env
- Chrome Incognito, logged-out customer
- Product Collection shop page
- Test GA measurement ID

## Testing results

| Test | Result |
| --- | --- |
| JavaScript automated tests | 106/106 passed |
| Development build | Passed |
| Single add to cart | One event, correct product ID, category, quantity 1 and unit price ₹15 |
| Repeated add to cart | Two separate events, each quantity 1 and unit price ₹15 |
| Sold individually restriction | Cart quantity and event count remained 1; UI-level check passed |
| Product page tracking | view_item event observed |

## Limitations

Server-side rejection was not manually verified; no additional request was observed during the sold-individually UI check. The automated rejection test passed. Product selection (select_content), other regression scenarios, and delivery to a real GA4 property were not independently verified. A WordPress deprecation warning was observed, but its relationship to the PR was not established.

## Outcome

No tracking defects were confirmed in the tested scenarios. A review comment documenting the results and limitations was submitted. The review was a testing-based comment, not an approval. The PR was subsequently approved by a maintainer and merged into `trunk` on December 1, 2026.
