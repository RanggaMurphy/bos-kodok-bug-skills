---
name: push-notification-idor-hunter
description: 'Hunt push-notification registration IDOR: unauthenticated device-token registration and cross-account notification abuse.'
---

# Push Notification Registration IDOR Hunter

Provenance: house-written 11 Dec 2026 from the concept of a public
disclosed write-up (unauthenticated mobile push-registration service,
ownership never checked on update/delete, Critical). Concepts only,
nothing copied. Companions: authorization-identity-hunter (primary for
the authz claim), hunt-idor, hunt-shadow-api, mobile-security-skill,
mobile-app-bug-hunter. rigorous-hunt-method governs.

## Core shape
Push registration is a mobile-backend surface the website never shows,
so it gets a fraction of the testing the web API gets. The recurring
defect: the service routes on an operation name (header, path segment,
or RPC method field), the shipped client only ever calls the create /
register verb, and the sibling verbs the client never calls — update,
delete, get, list, set-subscriptions — exist server-side with format
validation but no authentication and no ownership check. Whoever knows
or guesses a device/registration ID can then redirect that device's
notifications (orders, deliveries, sign-in alerts) to a token they
control, or silence them entirely. Strict input validation is not
authorization; a well-validated ID proves nothing about who may act
on it.

## GO / HOLD / CLOSE
- GO: program scope covers the mobile app or its backend API (verify
  in policy text, not assumed from the web asset); app package is
  obtainable legitimately; two own lab devices/accounts (or two own
  registrations) can be created; notifications carry account content
  (orders, security alerts, messages), not only marketing blasts.
- HOLD: mobile backend out of scope or scope silent on it; registration
  needs a real phone number / paid account / KYC fixture we cannot
  create; push provider token cannot be obtained for own device;
  program bans automated probing and the verb discovery would need it.
- CLOSE: every sibling verb requires auth AND ownership with controls
  below passing; unknown verbs and known verbs answer identically
  (no oracle); registration is bound to the authenticated account and
  cross-account update/delete are denied. Record the matrix, stop.

## Surface discovery (static first)
1. Read the app, not the website: obtain the APK/IPA through normal
   channels, decompile/unpack locally, and read request-building code
   as text. Grep for registration vocabulary: device, subscription,
   push token, provider names (FCM/APNs), operation/method constants.
   Do not run untrusted code from the package; static reading only
   until the lab plan is set.
2. Map the routing: how does the service pick the operation (header,
   URL suffix, body field)? Which verbs does the shipped client call?
   The uncalled CRUD siblings are the lane: get/list/read, update/
   modify, delete/remove/unregister, set-subscriptions/preferences.
3. Note the identity model before touching the network: what ID does
   registration return, is it sequential/guessable or high-entropy,
   is any cookie/token/signature attached by the client at all, and
   does the token field accept an arbitrary provider token?

## Experiment design (write the table before firing)
Actors: anon (no credentials), A (own registration 1), B (own
registration 2, the stand-in "victim"). One variable per cell.
Matrix: verb (register, get/list, update-token, update-subscriptions,
delete) x actor (anon, A-on-B, B-on-B) x ID (valid own, valid other,
malformed, well-formed-nonexistent).
Pre-register interpretation:
- Update/delete on B by anon or A returns success AND B's state
  provably changed (see controls) = candidate, ownership missing.
- Success status but B's state unchanged = no-op, not a finding;
  the state check is what separates the two.
- Malformed ID rejected with a format error while valid-format ID
  succeeds = validation oracle: proves the verb exists and processes
  the ID; pair it with the state change, never report it alone.
- Well-formed-nonexistent ID errors differently from existing ID =
  existence oracle; severity depends on ID guessability, record both.
- Auth required but any authenticated account can act on B = IDOR
  proper (one severity notch below unauthenticated, still reportable
  when notification content is sensitive).

## Controls (paired, mandatory)
- Positive control: B updates/deletes its own registration through
  the legitimate path; state change is observable. Without this, a
  cross-actor success proves nothing.
- State proof, not status proof: after a cross-actor update, trigger
  a notification to B through a legitimate own-account action (or
  read back B's registration if a read verb exists) and show it now
  lands on the attacker token / no longer lands on B. One proof is
  enough; stop there.
- Negative controls: malformed ID (format rejection expected),
  well-formed-nonexistent ID, and the same request with credentials
  stripped vs present, so "no auth at all" vs "auth ignored" is
  stated exactly, not blurred.
- Baseline: register A and B fresh, record IDs, tokens, timestamps,
  and that both receive their own notifications before any mutation.

## Severity framing (honest, triager's view)
- Unauthenticated redirect of another device's notifications =
  confidentiality + integrity of a live channel; Critical only when
  content is sensitive (security alerts, orders, private messages)
  and IDs are obtainable/guessable at scale. State the ID entropy
  evidence; do not claim scale from one lab pair.
- Delete-only (silencing) is usually one notch below redirect.
- Marketing-only notifications, unguessable IDs with no leak route,
  or registration already bound to account session = Low/Informative
  risk; say so in the report instead of inflating.
- Check sibling apps/regions of the same platform only within scope,
  one confirmation each; breadth is a severity argument, not a
  licence to enumerate.

## Stop rules
- Own devices, own accounts, own registrations only. Never update,
  delete, or probe a registration ID that is not ours; never send a
  push to another user; no ID enumeration against production beyond
  the malformed/nonexistent controls above.
- Verb discovery is a handful of manual requests, low-rate; if the
  program bans automated scanning, no fuzzing loop — hand-pick the
  CRUD siblings from the static read.
- One proven cross-actor state change ends the active phase: capture,
  clean up own registrations, write up. Do not chain into account
  takeover claims (e.g. intercepting sign-in alerts) beyond what was
  actually demonstrated on own accounts; label the rest attack
  scenario.
- If registration itself is unauthenticated by design (common for
  pre-login push), that alone is not the finding; the finding is
  acting on someone else's registration. Do not file the by-design
  half.
- Duplicate check before filing: disclosed reports and vendor
  changelog for the same service/verb; mobile backends get
  rediscovered, and an empty-200 claim without state proof is the
  classic duplicate/informative trap this skill exists to avoid.

## Evidence package
Static excerpts showing operation routing and the verbs the client
calls; request/response captures for baseline, positive control,
cross-actor mutation, malformed-ID control, and the state proof
(notification landing on the wrong token); ID format/entropy note;
scope citation for the mobile backend asset. Sanitize own tokens
partially (enough to match captures, not reusable), no third-party
data anywhere in the package.
