---
name: baas-rls-hunter
description: 'Hunt BaaS row-level-security and rules flaws in Supabase, Firebase, PostgREST, and Hasura backends.'
---

# BaaS / RLS Hunter — Supabase, Firebase, PostgREST, Hasura

Provenance: house-written 11 Dec 2026 after quarantine vetting of public
Supabase-security skill listings and RLS checklists. Concepts only.
Companions: authorization-identity-hunter, hunt-idor, hunt-graphql,
cloud-saas-exposure. rigorous-hunt-method governs.

## Why this lane pays
Client-direct database access means the anon/public key in the JS bundle is
intentionally public; the ONLY boundary is row-level policy. Vibe-coded and
production apps repeat: RLS off, open policies, role from user-writable JWT
metadata, open Storage, SECURITY DEFINER RPCs without checks.

## GO / HOLD / CLOSE
- GO: target fingerprints BaaS (.supabase.co, firebaseio/firestore,
  /rest/v1, Hasura GraphQL) and project is in scope; two lab accounts possible.
- HOLD: BaaS project ref not in scope text (confirm before active tests);
  signup blocked and no lab accounts.
- CLOSE: anon key alone with correctly scoped policies (public by design);
  service_role/admin key found = report exposure, do NOT use it beyond
  program-allowed proof (house found-credential rule).

## Matrix (anon / user A / user B x table/bucket/RPC x CRUD)
- REST: anon SELECT rows? A reads B rows (weak USING)? INSERT as A with
  user_id of B (missing WITH CHECK)? PATCH role/is_admin/plan columns
  (mass assignment / column grants)? Anon INSERT/UPDATE/DELETE?
- RPC/functions: SECURITY DEFINER without auth.uid check; functions callable
  by anon that mutate or return other users' data.
- Auth/JWT: role claims from user_metadata (self-editable) vs app_metadata;
  email-confirm off + pre-account takeover shape; JWT alg/aud confusion is
  hunt-jwt-crypto's lane.
- Storage: public buckets listing private files, signed-URL scope/expiry,
  upload path traversal across tenant prefixes, bucket policy vs table RLS gap.
- Realtime: channel subscription authorization — subscribe to another
  tenant's changes; presence/broadcast leakage.
- Firebase: rules `allow read, write: if true`, auth != null without uid
  binding, recursive wildcard rules, Storage rules diverging from Firestore.
- Hasura: anonymous role permissions, session-variable spoofing via headers
  when admin secret absent, remote-schema/action authorization gaps.

## Controls and stop rules
- Prefer count=exact + limit=1..5. Evidence = canary rows we planted as A/B,
  never bulk PII. One row proving cross-tenant read/write is enough; stop.
- Positive control: owner reads own canary. Negative: anon/B denied same row.
- Never use a found service_role/admin key to dump; its existence in client
  code is the finding. Record key location, redact value in evidence.
