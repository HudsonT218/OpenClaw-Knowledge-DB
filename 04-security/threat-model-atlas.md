# MITRE ATLAS Threat Model

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/security/THREAT-MODEL-ATLAS.md
- https://atlas.mitre.org/

---

## Overview

OpenClaw's threat model documents adversarial threats using the [MITRE ATLAS](https://atlas.mitre.org/) framework — the industry-standard framework for adversarial threats to AI/ML systems.

**Version:** 1.0-draft (Last updated: 2026-02-04)
**Methodology:** MITRE ATLAS + Data Flow Diagrams

> This is a **living document** maintained by the OpenClaw community. See [CONTRIBUTING-THREAT-MODEL.md](https://docs.openclaw.ai/security/CONTRIBUTING-THREAT-MODEL.md) for how to contribute.

---

## Scope

| Component | Included | Notes |
|-----------|----------|-------|
| OpenClaw Agent Runtime | Yes | Core agent execution, tool calls, sessions |
| Gateway | Yes | Authentication, routing, channel integration |
| ClawHub Skill Marketplace | Yes | Third-party skill distribution |
| Channel Integrations | Yes | Telegram, WhatsApp, Slack, Discord, etc. |
| Node Companion Apps | Yes | macOS/iOS/Android companion nodes |
| End-user Devices | No | Out of OpenClaw's control |
| Upstream Model Providers | No | Anthropic/OpenAI/Google security is their scope |

---

## Formal Model Repository

Formal security models (TLA+/TLC) are maintained in a separate repo:
[vignesh07/openclaw-formal-models](https://github.com/vignesh07/openclaw-formal-models)

These are **executable, attacker-driven security regression tests** — each claim has:
- A runnable model-check over a finite state space
- A paired **negative model** that produces a counterexample trace for a realistic bug class

> **Caveats:** These are models, not the full TypeScript implementation. Results are bounded by the TLC state space explored. "Green" does not imply security beyond the modeled assumptions.

### Running the models

```bash
git clone https://github.com/vignesh07/openclaw-formal-models
cd openclaw-formal-models
# Java 11+ required (TLC runs on the JVM)
# The repo vendors tla2tools.jar and provides bin/tlc + Make targets
make <target>
```

---

## Verified Security Claims

### 1. Gateway Exposure & Open Gateway Misconfiguration

**Claim:** Binding beyond loopback without auth makes remote compromise possible; token/password auth blocks unauthorized attackers.

```bash
make gateway-exposure-v2           # Green (protected)
make gateway-exposure-v2-protected # Green
make gateway-exposure-v2-negative  # Red (expected: shows attack path)
```

See `docs/gateway-exposure-matrix.md` in the models repo for full exposure matrix.

### 2. Node Exec Pipeline (Highest-Risk Capability)

**Claim:** `exec host=node` requires:
- (a) Node command allowlist + declared commands
- (b) Live approval when configured
- Approvals are tokenized to prevent replay

```bash
make nodes-pipeline          # Green
make approvals-token         # Green
make nodes-pipeline-negative # Red (expected)
make approvals-token-negative # Red (expected)
```

### 3. Pairing Store (DM Gating)

**Claim:** Pairing requests respect TTL and pending-request caps.

```bash
make pairing          # Green
make pairing-cap      # Green
make pairing-negative # Red (expected)
make pairing-cap-negative # Red (expected)
```

### 4. Ingress Gating (Mentions + Control-Command Bypass)

**Claim:** In group contexts requiring mention, an unauthorized "control command" cannot bypass mention gating.

```bash
make ingress-gating          # Green
make ingress-gating-negative # Red (expected)
```

### 5. Routing/Session-Key Isolation

**Claim:** DMs from distinct peers do not collapse into the same session unless explicitly linked/configured.

```bash
make routing-isolation          # Green
make routing-isolation-negative # Red (expected)
```

---

## v1++ Concurrency & Trace Models

### Pairing Store Concurrency / Idempotency

**Claim:** Pairing store enforces `MaxPending` and idempotency even under concurrent interleavings.

```bash
make pairing-race              # Green (atomic/locked cap check)
make pairing-idempotency       # Green
make pairing-refresh           # Green
make pairing-refresh-race      # Green
# Negatives (expected to show bugs):
make pairing-race-negative     # Red
make pairing-idempotency-negative  # Red
make pairing-refresh-negative  # Red
make pairing-refresh-race-negative # Red
```

### Ingress Trace Correlation / Idempotency

**Claim:** Ingestion preserves trace correlation across fan-out and is idempotent under provider retries.

```bash
make ingress-trace             # Green
make ingress-trace2            # Green
make ingress-idempotency       # Green
make ingress-dedupe-fallback   # Green
# Negatives:
make ingress-trace-negative    # Red (expected)
make ingress-idempotency-negative # Red (expected)
```

### Routing dmScope Precedence + identityLinks

**Claim:** Routing keeps DM sessions isolated by default; only collapses sessions when explicitly configured.

```bash
make routing-precedence           # Green
make routing-identitylinks        # Green
make routing-precedence-negative  # Red (expected)
make routing-identitylinks-negative # Red (expected)
```

---

## Key Threat Categories (MITRE ATLAS Mapping)

Based on the ATLAS framework, OpenClaw's primary threat categories are:

| ATLAS Tactic | OpenClaw-Specific Risk |
|-------------|----------------------|
| ML Model Access | Prompt injection via untrusted channel messages |
| ML Attack Staging | Malicious skills/plugins from ClawHub |
| ML Model Inference | Data exfiltration via crafted agent instructions |
| Persistence | SOUL.md/AGENTS.md modification via agent actions |
| Impact | Unauthorized tool execution (exec, shell) |
| Credential Access | API key exposure via memory tools |

For the full ATLAS technique mappings and mitigations, see the formal models repo and the [Prompt Injection Defense](prompt-injection-defense.md) and [Hardening Guide](hardening-guide.md) docs.

---

## Contributing to the Threat Model

To report new threats, update existing threats, propose attack chains, or suggest mitigations, follow the contribution guidelines at:
https://docs.openclaw.ai/security/CONTRIBUTING-THREAT-MODEL.md

---

## Related

- [Prompt Injection Defense](prompt-injection-defense.md) — attack vectors and defenses
- [Hardening Guide](hardening-guide.md) — security hardening checklist
- [Sandboxing](sandboxing.md) — exec isolation
- [Formal Verification](formal-verification.md) — TLA+/TLC model details
