---
name: token-lifecycle-revocation-hunter
description: 'Hunt token lifecycle and revocation flaws: share links, OAuth codes, sessions, and access surviving removal or reset.'
---

# Token Lifecycle & Revocation Hunter

Provenance: house-written 11 Dec 2026 from public disclosed reports
(share-link access surviving member removal, OAuth codes surviving app
disconnect, reset tokens surviving reissue, locks surviving share revoke).
Concepts only. Companions: authorization-identity-hunter, hunt-session,
hunt-oauth, hunt-forgot-password. rigorous-hunt-method governs.

## Core shape
Issuance is tested by everyone; revocation is where products lie. A token,
link, grant, or lock that outlives the event that should kill it converts a
revoked user into a permanent one. Favorite-class adjacent: privacy and
authorization boundaries.

## GO / HOLD / CLOSE
- GO: product has share links, invites, API keys, OAuth grants, sessions,
  reset/magic links, or collaborator roles; two lab accounts available.
- HOLD: lifecycle event needs paid/admin fixture we cannot create.
- CLOSE: token dies on every tested event with controls (record matrix);
  bearer link working as documented while still valid (by design).

## Revocation matrix (token type x killing event)
Token types: share/anyone link, invite link, API key/token, OAuth access +
refresh + authorization code, session cookie, password-reset token,
magic-link token, download/signed URL, app password, webhook secret.
Killing events: explicit revoke/delete, password change, email change,
role downgrade, member removal from org/folder/circle, share unshare,
account deletion/disable, new token issued (predecessor dies?), expiry,
logout / logout-all, 2FA enable, plan downgrade.
For each cell: issue as A, confirm works (positive control), fire killing
event, retest as B/anon (negative expected). Still works = candidate.
Also test: lower-privilege actor reading/revoking others' links; link
password bypass via alternate route; recipient-specific vs bearer links;
locks/objects orphaned after owner/share deletion with no recovery path.

## Controls and stop rules
- Own lab objects and canary content only; one post-revocation access proof
  is enough, stop there. Never test revocation on real users' tokens.
- Distinguish cache lag from true survival: retest after a bounded wait and
  record timestamps; short propagation delay is an observation, not a bug.
- Record token entropy/length and guessability separately; unguessable
  bearer link by design is not a finding without a lifecycle failure.
- Race variant: concurrent redemption of one-time code/refresh token
  yielding multiple valid pairs belongs here + race-state-machine-hunter;
  lab accounts only, minimal attempts.
