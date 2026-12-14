---
name: l1-protocol-consensus-hunter
description: 'Hunt L1 protocol and consensus flaws: determinism, validator, finality, and state-transition security.'
---

# L1 Protocol / Consensus Hunter

Provenance: house-written 11 Dec 2026 from public L1 security
concepts (HackenProof L1 guide, consensus determinism material).
Concepts only, nothing copied. Companions: non-evm-l1-audit,
realtime-protocol-hunter, evm-fuzzing-economic-attacks,
sast-variant-hunter, hunt-rce. rigorous-hunt-method governs.

## Core shape
L1 bugs halt, split, or inflate the chain: consensus safety/liveness,
client divergence, mempool admission vs block validity gaps, P2P
eclipse/DoS, execution non-determinism, issuance/reward accounting.
Elite lane: static hypothesis is cheap, proof needs local devnet/
simulator with paired controls. Never test on mainnet or others' nodes.

## GO / HOLD / CLOSE
- GO: protocol/client in scope; local devnet/simulator/testnet lab
  feasible in VM; spec or reference implementation to diff against.
- HOLD: lab needs hardware/validator stake/peers we cannot run;
  scope is contracts only; proof would need mainnet interaction.
- CLOSE: invariant holds across controls; admission and block
  validity agree; clients converge on same state for test inputs.

## Lanes
1. Determinism: map iteration order, wall-clock, float math, locale,
   filesystem order entering consensus state; sort before hashing.
2. Canonical encoding: non-canonical serialization accepted in
   mempool but re-serialized in block (dedup/identity breaks),
   duplicate inputs/accounts, malleable tx identity.
3. Admission vs validity: mempool accepts what block rejects (or
   reverse); fee/nonce/sequence gaps; replay across forks/chains.
4. Fork choice/finality: conflicting finalized blocks, cheap reorg,
   timestamp tolerance/time-warp, difficulty/weight manipulation.
5. Issuance/accounting: duplicate-input inflation, reward/fee
   double-count, slashing evasion or misfire, supply invariant.
6. Execution: gas metering undercharge, precompile/native module
   verification gaps, state transition incompleteness.
7. P2P: eclipse via peer selection, message flood/resource exhaustion
   on own node, peer scoring abuse, sync stall. Own nodes only,
   low-rate, no validator targeting.
8. RPC/node API: unauthenticated debug/admin surfaces on own node
   contrasted with authenticated equivalents; config defaults binding.

## Experiment design (table first)
Local devnet/simulator, own nodes/keys. Pre-register invariant,
input A (canonical/honest), B (variant), C (negative control), and
expected accept/reject at admission AND in block/state.
Interpretation:
- B admitted and changes state contrary to invariant = candidate.
- B admitted but normalized harmlessly = record exact boundary;
  severity only from proven downstream effect (dedup, fee, identity).
- Divergence between two own clients/versions on same input =
  candidate if state roots/finality differ.
- Crash of own node from single message = DoS candidate scaled by
  reachability; sustained flood testing is out.

## Controls (paired, mandatory)
- Positive: honest tx/block flows end-to-end, state root as expected.
- Negative: invalid signature, overspend, wrong chain/fork rejected.
- Determinism: same input replayed fresh process gives same root.
- Version pin: exact commit/tag, ancestry of suspect code proven.

## Severity honesty
Critical: safety/finality break, inflation, unauthorized fund move,
chain halt reachable by unprivileged actor. Mempool-only oddity
without state effect is Low/informative until downstream proven.
Duplicate heat in public clients is extreme; check known issues,
CVEs, recent fix commits before claiming novelty.

## Stop rules
Local/testnet own nodes only. No mainnet tx, no peer flooding, no
validator/eclipse attempt against real network, no fund movement.
One proven invariant break = stop, preserve lab state and logs.
