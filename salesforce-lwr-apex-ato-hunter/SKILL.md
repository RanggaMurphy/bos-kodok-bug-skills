---
name: salesforce-lwr-apex-ato-hunter
description: 'Hunt Salesforce LWR and custom Apex account-takeover flaws in Experience Cloud communities.'
---

# Salesforce LWR Apex ATO Hunter

Provenance: house-written 11 Dec 2026 from the concept of a public
disclosed write-up (Salesforce Experience Cloud community, custom Apex
password-reset method reachable anonymously through the Lightning Web
Runtime bridge, mass account takeover, Critical). Concepts only,
nothing copied, no target-specific identifiers reused. Companions:
authorization-identity-hunter (primary for the authz claim), hunt-ato,
hunt-auth-bypass, hunt-shadow-api, hunt-spa-api, hunt-idor.
rigorous-hunt-method governs.

## Core shape

Salesforce Experience Cloud communities (LWR or Aura) run on platform
sharing rules that are usually correct — and on custom Apex controllers
written by the org, which are where the break lives. The recurring
defect: a custom controller exposes account-lifecycle methods
(set/reset password, check reset attempt, read settings, delete files,
create cases) through the client bridge, the compiled client bundle
names every imported method, and the bridge convention is derivable
from the community's own API version. If the Apex method trusts a
caller-supplied record ID (Contact Id, User Id) with no session, no
verification token, no ownership check, and no pending-reset
prerequisite, an anonymous caller who knows or can guess that ID sets
the victim's credential directly. Platform record sharing being
enforced proves nothing about the custom method: the two are separate
trust boundaries, and the report must show which one broke.

Identifier exposure is half the bug. Salesforce record IDs are
structured and often sequential within an org prefix, and community
email links (verification, registration, reset, login) frequently embed
the recipient's Contact/User Id as a query parameter. An ID that ships
in forwarded mail, screenshots, scanner logs, and support tickets is
not a secret; combined with a response oracle that distinguishes
valid from invalid IDs, the ID space becomes mappable. State both
halves with evidence; neither half alone is the Critical.

## GO / HOLD / CLOSE

- GO: program scope covers the community host / Experience Cloud asset
  (verify in policy text; a marketing-site asset does not imply the
  community); self-registration or another legitimate route gives two
  own lab accounts; the client bundle is readable as a normal visitor;
  account-lifecycle or record-mutating custom methods are plausible
  (warranty, support, partner, claims, member portals).
- HOLD: community out of scope or scope silent on it; registration
  needs KYC, a real customer record, a purchase, or an invite we do
  not have; only one lab account is obtainable (cross-account proof
  impossible — a single-account reset is a weaker claim); program
  bans the manual bridge probing this lane needs.
- CLOSE: every catalogued lifecycle method requires an authenticated
  session AND binds the target ID to that session (or a single-use,
  expiring verification token), with the controls below passing;
  anonymous calls are denied identically for valid, invalid, and
  malformed IDs (no oracle). Record the method catalog and matrix,
  stop. Do not keep fuzzing method names hoping for a sibling.

## Surface discovery (static first, no mutation yet)

1. Register one normal lab account through the legitimate guest flow
   if scope allows; map the post-auth surface and the network calls
   each page makes (UI-API record reads, related-list reads, GraphQL).
   Note the org API version visible in those calls.
2. Read the compiled client bundles as text. LWR/Aura bundles
   reference Apex controllers by invoker ID and list imported method
   names. Resolve invoker to controller class where the bundle allows,
   and catalogue every method: lifecycle (set/reset/check password),
   settings/config reads, file operations, case/record creation.
   The catalogue is the lane; methods the UI never calls from a guest
   context are the interesting ones.
3. Derive the bridge route from the community's own conventions
   (mount path, API-version segment, class/method segments) using
   routes the client itself uses. Confirm the mount non-destructively
   first: a read-only settings/config method, or the same call shape
   against a deliberately wrong mount, before any state-changing call.
4. Record the identity model before touching lifecycle methods: which
   ID type the methods take (Contact, User, Account), how own IDs look
   (prefix, sequence), where IDs leak (email links, URLs, API
   responses, page source), and whether any cookie/token/CSRF value
   is attached by the legitimate client at all.

## Experiment design (write the table before firing)

Actors: anon (no cookies/session), A (own lab account 1), B (own lab
account 2, the stand-in victim). One variable per cell. Safest order:
read-only method, then check/attempt method, then a no-op mutation
probe, then the real mutation — never start with the destructive call.

Matrix: method (settings read, check-attempt, reset/set password,
file/case siblings) x actor (anon, A-on-B, B-on-B) x ID (own valid,
other own valid, well-formed nonexistent, malformed).

Pre-register interpretation:

- Anon reset on B succeeds AND B's credential provably changed (see
  controls) = candidate, unauthenticated ATO. This is the core cell.
- Reset returns success but credential unchanged = no-op or silent
  ignore; not a finding. The state proof separates the two.
- Reset with the *current* password returns a password-history /
  reuse rejection = the call reached the credential policy ungated;
  strong non-destructive proof the gate is missing, usable before
  any fresh-password mutation.
- Check-attempt returns success with no reset ever requested = the
  pending-reset prerequisite does not exist server-side; supporting
  evidence, not a standalone finding.
- Valid ID, reused password, and nonexistent ID give three distinct
  responses = existence oracle. Severity scales with ID guessability
  and leak routes; record all three shapes verbatim.
- Auth required but any authenticated account can reset B = IDOR-ATO,
  one notch below unauthenticated, still usually Critical/High when
  the account holds PII, cases, or documents.
- Sibling methods (delete files, create case as another user) accept
  the same untrusted ID shape = design-risk surface. List them as
  untested unless each is proven on own records; never claim them
  from shape alone.

## Controls (paired, mandatory)

- Positive control: B resets its own password through the legitimate
  UI flow; new credential works, old one fails. Without this, a
  bridge success proves nothing about credential state.
- State proof, not status proof: after the anon/A-on-B reset, prove
  the mutation applied — password-history rejection on reuse, or
  login as B with the new credential on own account, or old
  credential rejected. One proof is enough; stop there. A bare
  "success" string is never the whole evidence.
- Negative controls: well-formed nonexistent ID (capture the
  not-found shape), malformed ID, wrong mount path, and the standard
  platform paths cross-account (UI-API record read and related-list
  read of B as A). The platform reads returning 404 while the custom
  bridge mutates is what confines the break to the custom Apex —
  triagers ask exactly this.
- Baseline: A and B fresh, record IDs, credential state, email-link
  shapes (redacted), and that no reset was pending for either before
  the first lifecycle call.
- Notification check: note whether B receives any password-change
  notification. Silence is a severity fact; do not claim it untested.

## Severity framing (honest, triager's view)

- Unauthenticated credential set on any account whose ID is known,
  leaked in email links, or guessable in a sequential space, with
  PII/cases/documents behind login = Critical territory. Each element
  needs its own evidence line: ID obtainability, oracle, mutation
  proof, data behind the account (own lab account's data shape, never
  another customer's).
- Downgrade honestly when: IDs are high-entropy with no leak route,
  reset requires a token bound to the account, login is additionally
  gated in a way that blocks use of the new credential, or the
  community account holds nothing sensitive. Say which applies.
- Separate Confirmed (own-account cells actually run), Attack
  scenario (ID harvesting at scale, mass reset — described, not
  performed), and Impact (privilege actually proven). A combined
  chain claim needs one continuous own-account run.
- Breadth (sibling communities, regions, controllers) is a severity
  argument only with one in-scope confirmation each; it is not a
  licence to probe out-of-scope orgs.

## Stop rules

- Own lab accounts only. Never reset, probe, or enumerate a real
  customer's ID; never sweep the sequential ID space against
  production; the single well-formed nonexistent control ID is the
  only non-own identifier allowed, used once for response shape.
- No reading another user's cases, documents, or PII to "prove
  impact" — impact is shown from own account B's data shape.
- Manual, low-rate, handful of requests. No brute force, no fuzzing
  loop over method names; the catalogue comes from the bundle read.
- Destructive siblings (delete files/records) are tested only on own
  records created for the purpose, or left as labelled design-risk.
  Prefer not testing them at all once ATO is proven.
- One proven cross-account credential change ends the active phase:
  capture, restore own accounts to a known state, write up. Do not
  chain into support impersonation or data access claims beyond what
  own-account login demonstrated.
- If registration itself is open by design (guest self-register),
  that is not the finding. The finding is acting on someone else's
  credential. Do not file the by-design half.

## Evidence package

- Method catalogue with bundle provenance (file, invoker, method
  list), bridge route derivation, and API version source.
- Raw request/response captures for: baseline, positive control,
  anon/A-on-B mutation, state proof, oracle three-state table,
  negative controls (nonexistent, malformed, wrong mount, platform
  cross-account reads). Redact own passwords, session values, and
  full IDs beyond what the program needs; keep ID prefix/shape.
- ID-exposure evidence: own email link shape with ID redacted to
  prefix, plus sequence observation from own two IDs only.
- Duplicate/known-issue check: program hacktivity and public corpus
  for the controller pattern (Experience Cloud guest Apex, LWR bridge
  reset) before filing; state the blind spot for undisclosed reports.
- Severity section short: proposed level, grid/policy basis, CVSS
  vector if asked. No self-downgrade argument; limits live in the
  evidence section.
