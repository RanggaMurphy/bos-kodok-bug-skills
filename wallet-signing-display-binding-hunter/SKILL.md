---
name: wallet-signing-display-binding-hunter
description: 'Hunt wallet signing display-binding flaws: what the user sees vs what actually gets signed, parser differentials.'
---

# Wallet Signing / Display-Binding Hunter

Provenance: house-written 11 Dec 2026 from public disclosed concepts
(Trust Wallet Tron display-vs-sign; Trail of Bits Turnkey parser-vs-
signer review). Concepts only, nothing copied. Companions:
wallet-key-lifecycle-hunter, authorization-identity-hunter,
api-parser-differential-hunter, erc4337-account-abstraction-audit,
safe-module-audit, web3-bug-classes. rigorous-hunt-method governs.

## Core shape
What the user sees must be what gets signed (WYSIWYS). The recurring
critical defect: display path and signing path read different fields
of the same caller-supplied payload. Display parses raw transaction
bytes; signer trusts a derived field (txID/hash/digest) supplied by
the dApp/caller without recomputing it. Or: intent parser, policy
engine, and signer each parse the transaction differently (ABI/IDL
collisions, repeated accounts, lookup tables, PSBT variants), so
policy approves one meaning and signer signs another. Derived data
is untrusted data.

## GO / HOLD / CLOSE
- GO: wallet/SDK/signing library in scope; own lab keys only; signing
  can be exercised locally/testnet without real funds; caller-supplied
  transaction path exists (dApp, SDK API, raw_json, PSBT, typed data).
- HOLD: only production signing reachable; no testnet/local harness;
  scope excludes signing library; hardware device required and absent.
- CLOSE: signer recomputes digest from displayed bytes, rejects
  mismatched derived fields, parser/policy/signer agree on controls.

## Lanes
1. Derived-field trust: txID/hash/digest/preimage supplied separately
   from body. Does signer recompute? Mismatch cell is the candidate.
2. Display decoding gaps: fields signed but not shown (approvals,
   delegate, fee payer, change outputs, memo, chain id, expiry,
   additional signers, instructions after the first).
3. Parser differentials: JSON vs protobuf vs hex encodings of same
   tx; duplicate keys/accounts; unknown fields ignored by display,
   honoured by signer (or reverse); ABI/IDL function collisions.
4. Typed-data / permit binding: domain separator, chain id, verifying
   contract, nonce, deadline, spender shown vs signed.
5. PSBT/UTXO: version validation, fee overpayment, change address
   ownership, sighash flags, input/output substitution after display.
6. Replay/domain: cross-chain, cross-app, cross-environment reuse of
   signature; missing chain-id/domain binding.
7. Policy/intent (MPC/KMS): policy checks intent fields, signer signs
   context fields; allowlist desync; auth-method enforcement gaps.
8. Blind signing fallback: opaque hash signing offered when decode
   fails, without clear warning/gate.

## Experiment design (table first)
Own keys, own transactions, testnet/local only. Cells: honest tx
(positive control, display==signed, signature verifies against
displayed bytes); derived-field mismatch (display A, digest of B);
extra hidden field; encoding variant; replay on other chain/domain.
Interpretation pre-registered:
- Signature verifies for B while display showed A = candidate,
  severity by asset movement B enables.
- Mismatch rejected = denied-clean for that cell.
- Display omits material field but signature is for displayed tx =
  display-integrity candidate, one notch below substitution.
- Blind-sign only with explicit user warning = by-design, record.

## Controls (paired, mandatory)
- Positive: honest signing path works, signature verifies, decoded
  display matches signed bytes field-by-field.
- State proof: verify signature cryptographically against both A and
  B; status/UI text alone proves nothing.
- Negative: malformed digest, wrong chain, expired, unknown field.
- Baseline: normal (non-dApp) path usually recomputes correctly;
  contrast it with caller-supplied path, that contrast is the report.

## Severity honesty
Critical only when attacker-controlled caller can obtain signature
moving victim assets without victim seeing material terms. Needs
victim interaction/prerequisite stated plainly. Display omission
alone, or signing own tx only, is lower. Separate Confirmed /
Attack scenario / Impact.

## Stop rules
Own lab keys/accounts only. Never sign with real funds, never broadcast
to mainnet, never obtain another user's signature. One proven
substitution cell = active phase done. No dApp phishing kit building.
