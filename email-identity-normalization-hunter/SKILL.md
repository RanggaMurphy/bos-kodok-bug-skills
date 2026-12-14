---
name: email-identity-normalization-hunter
description: 'Hunt email identity normalization flaws: unicode/homoglyph collisions, magic-link and account-linking bypasses.'
---

# Email Identity & Normalization Hunter

Provenance: house-written 11 Dec 2026 from public disclosed research on
unicode email collision, Auth.js magic-link homoglyph bypass, and email
syntax-abuse write-ups. Concepts only. Companions: hunt-ato,
hunt-forgot-password, identity-sso-bug-hunter, api-parser-differential-hunter.
rigorous-hunt-method governs.

## Core shape
Two components disagree on what an email address IS: DB collation folds
accents/case, validator splits before NFKC, mailer normalizes after lookup.
Lookup resolves to victim account; delivery goes to attacker-submitted
address. That split is zero-click account takeover.

## GO / HOLD / CLOSE
- GO: email is an identity key (login, magic link, reset, invite, SSO
  linking) and we own both lab mailboxes/domains needed for canary proof.
- HOLD: proof needs buying a look-alike domain (spend decision = the owner);
  program excludes email-collision class.
- CLOSE: variant rejected at signup AND login AND reset (all three checked);
  delivery always to stored canonical address (safe design, record it).

## Test matrix (own lab accounts A/B only)
For each flow — signup, login, magic link, password reset, email change,
invite acceptance, OAuth account linking — ask two questions:
1. Which form resolves the account? (raw, lowercased, NFKC, accent-folded,
   plus-tag stripped, dots stripped, quoted/comment parts dropped)
2. Which form receives the secret? (submitted raw vs stored canonical)
Mismatch between 1 and 2 is the candidate. Variants to try on lab identity:
- Case, whitespace, trailing dot in domain, plus-tag, dot variants
- Unicode homoglyphs: fullwidth ＠ (U+FF20), accented domain/local chars,
  IDN/punycode forms, zero-width and bidi controls
- Quoted local part, comments (parentheses), multiple @ forms, IP-literal
  domain, encoded-word forms where parsers accept them
- Pre-account takeover: register victim email unverified, then victim
  arrives via OAuth/magic link — accounts merged? Attacker password survives?
- Email-change confirmation: confirm link usable by a different session;
  change to address already registered; race between verify and change.

## Controls and stop rules
- Canary mailbox we control receives (or not) each secret; never trigger
  reset/magic-link for a real user's address. Lab A is the "victim".
- Positive control: canonical address flow works end to end. Negative:
  unrelated address gets no secret and no account resolution.
- One delivered canary secret proving the split is enough; stop, do not
  complete takeover of anything beyond lab A, and only in lab.
- Record exact codepoints used; triage needs bytes, not screenshots of
  look-alike text.
