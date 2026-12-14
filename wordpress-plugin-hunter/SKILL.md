---
name: wordpress-plugin-hunter
description: 'Hunt WordPress plugin and theme vulnerabilities: authz, upload, AJAX/REST, and Patchstack/Wordfence eligibility.'
---

# WordPress Plugin/Theme Hunter

Provenance: house-written 11 Dec 2026 from public ecosystem sources
(Patchstack/Wordfence/WPScan reporting: ~91% of WP vulns are in plugins).
Companions: stack-specific-surfaces, authorization-identity-hunter,
injection-bug-hunter, sast-variant-hunter. rigorous-hunt-method governs.

## GO / HOLD / CLOSE
- GO: plugin/theme source available (wordpress.org SVN or vendor zip), local
  WP lab stands up, program covers the product (e.g. Automattic/Woo/Jetpack
  fence: unauth + Subscriber/Customer principals; admin-grant issues fenced).
- HOLD: premium plugin without lawful copy; program excludes plugin class.
- CLOSE: known CVE in installed version (duplicate corpus), admin-only stored
  XSS with unfiltered_html by design, settings-only CSRF with nonce present.

## Entry-point census first (the audit plan)
Enumerate every reachable entry, with its auth requirement:
- wp_ajax_ (logged-in) vs wp_ajax_nopriv_ (unauthenticated) actions
- register_rest_route: permission_callback present? __return_true?
- admin_post_ / admin_post_nopriv_, shortcodes, widgets, blocks render
- WooCommerce/store API, payment callbacks, webhooks, cron hooks
- File upload/download handlers, import/export, AJAX search/autocomplete

## Per-entry checks
- Capability check (current_user_can) AND nonce, in that order of importance;
  nonce without capability = any logged-in role can act.
- Object ownership: post/order/user id from request without author check
  (IDOR), especially Subscriber/Customer reaching others' orders/files.
- $wpdb queries: prepare() placeholders vs concatenation; %i identifier use;
  LIKE wildcard injection; orderby/column injection.
- Options/settings update from request (update_option with user-controlled
  key/value = privilege escalation via default_role / admin email).
- Upload: extension+MIME validation, double extension, SVG, path traversal,
  predictable upload URL + executable placement.
- Deserialization of user input (unserialize, maybe_unserialize on cookies),
  PHP object injection gadget chains in bundled libraries.
- SSRF via wp_remote_get on user URL; XXE in importers; SSTI in template
  features; stored XSS via settings/shortcode attrs escaping gaps
  (esc_attr/esc_html/wp_kses context mismatch).
- Auth: password-reset key handling, app passwords, REST cookie auth nonce,
  user enumeration via author archives/oEmbed/REST users (usually Low, note).

## Controls and stop rules
- Lab roles matrix: anon / subscriber / customer / shop_manager / admin,
  canary posts/orders per role. Positive control = owner action succeeds.
- Version-pin: record plugin slug+version, check Patchstack/Wordfence/WPScan
  corpus BEFORE claiming novelty. Diff against patched version for variants
  (sast-variant-hunter).
- No testing on production sites we do not own; local lab only.
