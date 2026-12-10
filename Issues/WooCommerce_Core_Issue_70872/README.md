# WooCommerce Core Issue #70872 — Email Preview Contract and Post Context

**Project:** [WooCommerce](https://github.com/woocommerce/woocommerce) — PHP Email Editor

**Original issue:** [#70872 — Email editor: document the preview contract and pass the post to the preview personalizer context filter](https://github.com/woocommerce/woocommerce/issues/70872)

**Status:** **Closed as completed** on December 10, 2026, through [merged PR #71618](https://github.com/woocommerce/woocommerce/pull/71618).

## Problem

The WooCommerce email editor supports sending test emails using preview/sample data. Developers extending personalization need to distinguish previews from real sends and identify the email post being previewed.

The preview personalizer context filter lacked the email `WP_Post` argument. The preview-specific `is_user_preview` flag and hook contracts were not fully explained in developer documentation.

## Resolution

PR #71618:

1. Supplies the email post as the second filter argument, while retaining support for existing single-argument callbacks.
2. Preserves the public personalization method signature and compatibility with legacy subclass overrides.
3. Uses `try/finally` to clean up temporary preview context.
4. Adds regression coverage for the filter, legacy behavior, and state cleanup.
5. Updates rendering/personalization documentation, hook argument details, and safe extension examples.
6. Adds a package changelog entry.

## Validation and Review

The PR reports **852 passing integration tests** (7 skips), **319 passing unit tests**, and successful local PHPCS and PHP syntax checks. Maintainer [@triple0t](https://github.com/triple0t) independently tested sending a preview email with the block email editor enabled and confirmed the filter received the email post. The maintainer reviewed the follow-up documentation and lint fixes before merge.

## Links and Proof

- [Original issue #70872 — closed](https://github.com/woocommerce/woocommerce/issues/70872)
- [Merged PR #71618](https://github.com/woocommerce/woocommerce/pull/71618)
- [Merge commit `839d2739`](https://github.com/woocommerce/woocommerce/commit/839d27393d87b8a536b64054bb31958d6e1de735)
- [Detailed PR documentation](../../Pull_Requests/WooCommerce_Core_PR_71618/README.md)

**Merged:** December 10, 2026 (17:56:44 UTC).
