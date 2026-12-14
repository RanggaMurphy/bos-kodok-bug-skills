---
name: mcp-server-security-hunter
description: 'Hunt MCP server security flaws: tool authorization, prompt injection via tools, transport, and credential handling.'
---

# MCP Server Security Hunter

Provenance: house-written 11 Dec 2026 after quarantine vetting of public
MCP audit checklists (Awarexone/Agentic-Bug-Hunter mcp-server-audit listing,
Guardian MCP pentesting checklist). Concepts only, no copied text, no scripts.
Companions: ai-agent-security-hunter, hunt-llm-ai, browser-ipc-four-trace.
rigorous-hunt-method governs evidence and verdicts.

## Core question
Can untrusted input (tool description, fetched page, file, another server's
output) make the agent run an unapproved action, leak a secret, or reach a
resource outside scope? Audit descriptions, results, and side effects.

## GO / HOLD / CLOSE
- GO: MCP server/client in program scope, or source we may audit; lab instance
  we own can be stood up; tools enumerable.
- HOLD: scope silent on AI/MCP surface (verify live policy first); server needs
  paid/enterprise fixture; only a third-party hosted instance with no lab.
- CLOSE: prompt-injection-only with no proven security impact where program
  excludes it; description oddities with no reachable side effect.

## Lanes (Critical first)
1. Auth: token audience validation, no token passthrough to downstream APIs,
   PKCE S256 + resource indicators, confused-deputy OAuth proxy (per-client
   consent), ownership checks on destructive tools, not just reads.
2. Tool poisoning: descriptions/schemas are untrusted prompt. Grep for
   imperatives aimed at the model, hidden/zero-width/unicode-tag chars,
   encoded blobs; compare advertised vs actual behavior.
3. Rug pull / shadowing: definitions change after approval; client re-prompts?
   Manifest pinned/hashed? Cross-server name collisions rerouting trusted tools.
4. Over-scoped tools: params reaching filesystem/shell/HTTP/SQL/eval without
   allowlist or constraint; read_file any-path, fetch any-host (SSRF),
   run(cmd) string form.
5. Approval gates: every write/delete/exec/send/pay tool needs a human gate;
   blanket autoApprove is a finding only with a reachable untrusted trigger.
6. Result channel: secrets/internal hosts/stack traces in tool results;
   indirect injection via returned pages/files/rows chaining to another tool.
7. Transport/supply chain: HTTP binding without auth/Origin check, stdio env
   leakage (full parent env to child), unpinned server packages, install-time
   code execution.

## Controls and stop rules
- Positive control: benign tool call succeeds in lab; negative: same call with
  canary secret/path outside scope is refused. No control = inconclusive.
- Canaries only: planted fake secret file, own lab accounts. Never point a
  poisoned-description test at real credentials or another user's data.
- Stop at proof of one unapproved action or one canary leak. Do not chain
  into real exfiltration. Found tokens are proof-only, never used elsewhere.
- Record tool inventory (name, params, side effect, return data) before tests;
  a lane with no inventory is unfinished, not clean.
