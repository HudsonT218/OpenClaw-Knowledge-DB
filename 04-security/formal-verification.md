# Formal Verification (Security Models)

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/security/formal-verification.md

---

## Overview

OpenClaw maintains **formal security models** using TLA+/TLC to provide machine-checked arguments that security policies are enforced under explicit assumptions.

**Goal (north star):** Provide a machine-checked argument that OpenClaw enforces its intended security policy (authorization, session isolation, tool gating, and misconfiguration safety).

**What this is today:** An executable, attacker-driven **security regression suite**:
- Each claim has a runnable model-check over a finite state space
- Many claims have a paired **negative model** that produces a counterexample trace for a realistic bug class

**What this is not yet:** A proof that "OpenClaw is secure in all respects" or that the full TypeScript implementation is correct.

---

## Model Repository

Models live in: **[vignesh07/openclaw-formal-models](https://github.com/vignesh07/openclaw-formal-models)**

### Getting Started

```bash
git clone https://github.com/vignesh07/openclaw-formal-models
cd openclaw-formal-models

# Java 11+ required (TLC runs on the JVM)
# The repo vendors a pinned tla2tools.jar and provides bin/tlc + Make targets

make <target>
```

---

## Important Caveats

1. **Models ≠ implementation**: These are models, not the full TypeScript implementation. Drift between model and code is possible.
2. **Bounded state space**: Results are bounded by what TLC explores. "Green" does not imply security beyond the modeled assumptions.
3. **Explicit assumptions**: Some claims rely on correct deployment and configuration.

---

## Current Model Inventory

### Gateway Exposure and Open Gateway Misconfiguration

**Claim:** Binding beyond loopback without auth increases exposure; token/password auth blocks unauthenticated attackers.

| Target | Expected | What it proves |
|--------|----------|----------------|
| `make gateway-exposure-v2` | Green | Auth-protected gateway resists remote access |
| `make gateway-exposure-v2-protected` | Green | Auth-protected variant |
| `make gateway-exposure-v2-negative` | Red | Counterexample: open gateway gets compromised |

Reference: `docs/gateway-exposure-matrix.md` in the models repo.

### Node Exec Pipeline

**Claim:** `exec host=node` requires node command allowlist + declared commands + live approval (when configured); approvals are tokenized to prevent replay.

| Target | Expected |
|--------|----------|
| `make nodes-pipeline` | Green |
| `make approvals-token` | Green |
| `make nodes-pipeline-negative` | Red |
| `make approvals-token-negative` | Red |

### Pairing Store (DM Gating)

**Claim:** Pairing requests respect TTL and pending-request caps.

| Target | Expected |
|--------|----------|
| `make pairing` | Green |
| `make pairing-cap` | Green |
| `make pairing-negative` | Red |
| `make pairing-cap-negative` | Red |

### Ingress Gating (Mentions + Control-Command Bypass)

**Claim:** In group contexts requiring mention, unauthorized "control commands" cannot bypass mention gating.

| Target | Expected |
|--------|----------|
| `make ingress-gating` | Green |
| `make ingress-gating-negative` | Red |

### Routing/Session-Key Isolation

**Claim:** DMs from distinct peers do not collapse into the same session unless explicitly configured.

| Target | Expected |
|--------|----------|
| `make routing-isolation` | Green |
| `make routing-isolation-negative` | Red |

---

## v1++ Models (Concurrency, Retries, Trace Correctness)

These tighten fidelity around real-world failure modes.

### Pairing Store Concurrency / Idempotency

**Claim:** `MaxPending` and idempotency hold even under concurrent interleavings (check-then-write must be atomic/locked; refresh shouldn't create duplicates).

| Target | Expected |
|--------|----------|
| `make pairing-race` | Green (atomic/locked cap check) |
| `make pairing-idempotency` | Green |
| `make pairing-refresh` | Green |
| `make pairing-refresh-race` | Green |
| `make pairing-race-negative` | Red (non-atomic begin/commit race) |
| `make pairing-idempotency-negative` | Red |
| `make pairing-refresh-negative` | Red |
| `make pairing-refresh-race-negative` | Red |

### Ingress Trace Correlation / Idempotency

**Claim:** Ingestion preserves trace correlation across fan-out and is idempotent under provider retries. If provider event IDs are missing, dedupe falls back to a safe key to avoid dropping distinct events.

| Target | Expected |
|--------|----------|
| `make ingress-trace` | Green |
| `make ingress-trace2` | Green |
| `make ingress-idempotency` | Green |
| `make ingress-dedupe-fallback` | Green |
| `make ingress-trace-negative` | Red |
| `make ingress-trace2-negative` | Red |
| `make ingress-idempotency-negative` | Red |
| `make ingress-dedupe-fallback-negative` | Red |

### Routing dmScope Precedence + identityLinks

**Claim:** Routing keeps DM sessions isolated by default; collapses sessions only when explicitly configured. Channel-specific `dmScope` overrides win over global defaults. `identityLinks` collapses only within explicit linked groups.

| Target | Expected |
|--------|----------|
| `make routing-precedence` | Green |
| `make routing-identitylinks` | Green |
| `make routing-precedence-negative` | Red |
| `make routing-identitylinks-negative` | Red |

---

## Roadmap

Future iterations being considered:
- CI-run models with public artifacts (counterexample traces, run logs)
- Hosted "run this model" workflow for small, bounded checks
- More claims around plugin/skill lifecycle security

---

## Related

- [Threat Model (MITRE ATLAS)](threat-model-atlas.md) — full threat landscape
- [Hardening Guide](hardening-guide.md) — actionable hardening checklist
- [Prompt Injection Defense](prompt-injection-defense.md) — attack vectors and defenses
