# WooCommerce Core PR #71618 — Fix Email Preview Personalizer Context and Document Preview Hooks

## 1. Project Overview

**Project:** [WooCommerce](https://github.com/woocommerce/woocommerce) (core monorepo, `packages/php/email-editor`)

**Contribution type:** PHP bug fix, backward compatibility, regression tests, and developer documentation

**Status:** **Merged on December 10, 2026**

## 2. Problem Statement

When the WooCommerce block email editor sends a test/preview email, integrations may need to know **which email post is being previewed** to supply realistic personalization data. The `woocommerce_email_editor_send_preview_email_personalizer_context` filter did not receive the email `WP_Post` as an argument.

The preview contract was also insufficiently documented: extension developers needed guidance on `is_user_preview`, available hooks, their arguments, and how to inject custom preview data.

## 3. Related Issue

- [Issue #70872 — Email editor: document the preview contract and pass the post to the preview personalizer context filter](https://github.com/woocommerce/woocommerce/issues/70872)
- **Issue outcome:** Closed as completed after PR #71618 merged.

## 4. Solution Implemented

- Pass the preview email `WP_Post` as the **second argument** to `woocommerce_email_editor_send_preview_email_personalizer_context`.
- Preserve the public `set_personalize_content()` method signature for compatibility with existing subclasses.
- Use temporary preview post context and `try/finally` cleanup to prevent state from leaking into later calls.
- Add integration regression tests for post context, single-argument callbacks, legacy subclass behavior, and cleanup.
- Document `is_user_preview`, rendering/personalization context hooks, and an example for supplying custom preview data.
- Update README hook signatures, add PHPDoc, and include a package changelog entry.
- Address maintainer feedback by keeping example hook callbacks untyped and checking `is_array( $context )`.

### Changed Areas

- `packages/php/email-editor/src/Engine/class-send-preview-email.php`
- `packages/php/email-editor/tests/integration/Engine/Send_Preview_Email_Test.php`
- `packages/php/email-editor/docs/rendering.md`
- `packages/php/email-editor/docs/personalization-tags.md`
- `packages/php/email-editor/README.md`
- `packages/php/email-editor/changelog/fix-70872-preview-context`

## 5. Testing and Verification

The merged PR's testing summary reports:

- **Integration:** 859 tests total; 852 passed, 7 environment-related skips, 0 failures.
- **Unit:** 319 passed, 959 assertions.
- **PHP_CodeSniffer:** Passed for the modified PHP files.
- **PHP syntax checks** and `git diff --check`: Passed.
- **Local environment:** Docker/wp-env with PHP 8.1.34.
- **Markdown formatting:** The README table issue was corrected, and the affected Markdown files passed local markdownlint.

These are the contributor's recorded local checks; they are not a claim that every GitHub Actions run passed.

## 6. Maintainer Review

Maintainer [@triple0t](https://github.com/triple0t) tested the change on a local site with the block email editor enabled. The filter received the email post when sending a test email, and the new regression tests failed on the original `trunk` implementation but passed on the PR.

Review feedback requested PHPDoc fixes, more complete hook documentation, safer untyped callbacks, and formatting adjustments. The changes were pushed, and the maintainer subsequently commented: **"Thanks @aman13-oss, this looks good now."**

## 7. Merge Details and Proof

- **Pull request:** [#71618 — Fix email preview personalizer context and document preview hooks](https://github.com/woocommerce/woocommerce/pull/71618)
- **Original issue:** [#70872](https://github.com/woocommerce/woocommerce/issues/70872)
- **Status:** Merged
- **Merged on:** December 10, 2026 (17:56:44 UTC)
- **Merge commit:** [`839d27393d87b8a536b64054bb31958d6e1de735`](https://github.com/woocommerce/woocommerce/commit/839d27393d87b8a536b64054bb31958d6e1de735)
- **Target repository:** `woocommerce/woocommerce`

## 8. Skills Practiced

- WordPress and WooCommerce PHP extension hooks
- Email editor preview/personalization context
- Backward-compatible public API design
- PHP integration and unit regression testing
- PHPStan, PHPCS, and Markdown linting
- Maintainer collaboration, CI debugging, and documentation

## 9. Key Learning

Extension hooks need useful context **without breaking existing callbacks or subclasses**. Passing the email post explicitly, restoring temporary state, and documenting callback contracts made the preview behavior more dependable for third-party integrations.

---

*This is a record of a merged contribution to the upstream WooCommerce core repository.*
