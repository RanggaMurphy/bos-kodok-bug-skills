---
name: sast-variant-hunter
description: 'SAST and variant hunting with Semgrep/CodeQL: custom rules, patch-bypass and sibling-variant analysis.'
---

# SAST & Variant Hunter — Semgrep/CodeQL, Patch Bypass

Provenance: house-written 11 Dec 2026 from public SAST-workflow articles;
narrowed to the piece missing from the arsenal (custom rules + variant
analysis). Companions: code-audit, defect-discovery-fixing-loop,
stack-specific-surfaces, hunt-tools. rigorous-hunt-method governs.

## Core shape
Scanners are ground truth candidates; the agent is triage. Generic rules
find generic bugs (duplicate heat). Value = project-specific rules derived
from the target's own architecture, and variant analysis around known fixes.

## GO / HOLD / CLOSE
- GO: source lawfully available (open source, vendor zip, program-provided),
  builds or at least parses locally.
- HOLD: source only via leak (never use), build impossible and language
  needs compiled DB (try Semgrep-only path first).
- CLOSE: findings only in test/example/dead code with no reachable path;
  generic-rule hits already in public corpus for that version.

## Workflow
1. Baseline: Semgrep community/security rulesets, CodeQL security-extended
   where feasible. Record exact rulesets/queries run and versions. SARIF out.
2. Architecture pass: name the project's trust boundaries, auth helpers,
   tenant scoping, custom parsers/RPC. Write custom Semgrep rules for
   project sinks (e.g. route handler without auth helper, query without
   tenant filter, permission_callback __return_true) — each rule gets a
   true-positive and true-negative test snippet before trusting output.
3. Variant analysis: for each known CVE/patch in the product, diff the fix,
   then search siblings: same helper misused elsewhere, same pattern in
   other modules, incomplete fix (one call site patched, twin not).
   Patch-bypass: re-test the fixed behavior at boundary values the patch
   may miss (encoding, null, array-vs-string, second-order path).
4. Triage every hit: reachable from attacker input? Trace source->sink with
   file:line hops. Not reachable = kill with reason recorded.
5. Confirm dynamically in local lab before candidate status. Static-only
   suspicion is UNVALIDATED SURFACE, never a finding.

## Controls and stop rules
- Rule quality gate: custom rule must fire on planted canary snippet and
  stay silent on fixed snippet; otherwise its results are noise, discard.
- Count and disposition every baseline hit (confirmed / killed-reason /
  unreachable); cherry-picking one hit from an uncounted pile is banned.
- Tools run locally on our copy only; no scanner traffic at production
  unless program explicitly allows and the owner approves.
