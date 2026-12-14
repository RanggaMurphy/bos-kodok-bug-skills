---
name: wallet-key-lifecycle-hunter
description: 'Hunt wallet key-lifecycle flaws: entropy, weak RNG, generation, storage, backup, and recovery.'
---

# Wallet Key Lifecycle Hunter

Provenance: house-written 11 Dec 2026 from public concepts (Milk Sad
entropy collapse, CryptoJS weak RNG reporting, wallet audit taxonomy
pointers, SDK supply-chain incident reporting). Concepts only.
Companions: wallet-signing-display-binding-hunter, crypto,
supply-chain lanes, desktop-extension-hunter, mobile-security-skill.
rigorous-hunt-method governs.

## Core shape
Keys fail at lifecycle edges, not at the curve: weak entropy at
generation, wrong derivation, plaintext or weakly-encrypted storage,
seed leaking into logs/analytics/clipboard/backup, import paths that
phone home, recovery flows weaker than the key itself, MPC shares or
policy that one party can bypass. Audit generation -> derivation ->
storage -> use -> backup/recovery -> destruction as one chain.

## GO / HOLD / CLOSE
- GO: wallet/SDK/key library in scope; own lab seeds/keys only;
  generation and storage inspectable locally; testnet/no-fund use.
- HOLD: generation only on hardware we lack; scope excludes key
  management; cannot create own wallet fixture.
- CLOSE: CSPRNG generation, standard derivation vectors pass,
  encrypted storage with strong KDF, no secret in logs/network,
  recovery bound to same strength, controls below pass.

## Lanes
1. Entropy: RNG source for seed/private key; Math.random, time-seeded,
   MT, truncated entropy, dependency RNG actually called (not merely
   present). Effective search space estimate, stated honestly.
2. Mnemonic/derivation: BIP-39 checksum/wordlist, passphrase handling,
   BIP-32/44 path correctness, hardened vs non-hardened, xpub leakage
   enabling child derivation, address derivation test vectors.
3. Storage: plaintext keys, weak KDF parameters, encryption key stored
   beside ciphertext, keystore format validation, locked vs unlocked
   state, auto-lock, memory zeroization claims vs reality.
4. Leakage surfaces: logs, crash reports, analytics, clipboard,
   screenshots, notifications, deep links, QR, export/share flows,
   browser extension storage accessible to web pages.
5. Import/export: seed import hooks, telemetry on fromMnemonic/
   fromHex equivalents, network calls during import, backup file
   encryption, cloud backup defaults.
6. Recovery/social: guardian signature binding to message/account,
   replay, dead-man switch proof, recovery weaker than password.
7. MPC/TSS/policy: share generation, threshold enforcement, one-party
   signing, policy bypass via amount=0/scope injection, auth on
   signing endpoints, spending-limit check-then-record races.
8. Supply chain: dependency that touches secrets, install scripts,
   maintainer/publish pipeline, version pinning. Observation only;
   never build or plant a stealer.

## Experiment design (table first)
Own seeds only, generated in lab. Cells: generate many seeds, check
entropy source in code + distribution sanity (not proof alone);
derivation vectors vs known standards; storage file inspection
locked/unlocked; import with network monitor on own traffic;
recovery with wrong/replayed guardian signature.
Interpretation:
- Predictable generation proven by code path + reproduction with own
  seeds = candidate; dependency present but unused = not a finding.
- Secret observed in log/network/clipboard from own wallet = candidate.
- Weak KDF with measured cost = candidate scaled by offline attack.
- xpub-only leakage = privacy/derivation candidate, not key theft.

## Controls (paired, mandatory)
- Positive: standard test vectors derive expected addresses; locked
  wallet cannot sign; correct password unlocks.
- Negative: wrong password, tampered keystore, replayed recovery
  signature, locked-state signing attempt all denied.
- Baseline: fresh wallet, no import, network silent during generation.

## Severity honesty
Critical: remote/other-party key or seed recovery, or generation
predictable at scale. High: local attacker with file access breaks
storage feasibly. State prerequisites exactly; do not claim other
users' keys from own-lab proof. Never enumerate or test real seeds.

## Stop rules
Own lab seeds/keys only. Never collect, guess, or check real users'
seeds/keys, never sweep funds, never phish. One proven lifecycle
break = stop active phase, write up.
