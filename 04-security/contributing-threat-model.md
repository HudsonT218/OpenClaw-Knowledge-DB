# Contributing to the OpenClaw Threat Model

**Last Updated**: 2026-04-07 (Session 38)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/security/CONTRIBUTING-THREAT-MODEL.md (2026-04-07)

---

## Overview

The OpenClaw threat model is a living document that the community can contribute to. You do not need to be a security expert — the maintainers handle ATLAS mapping, threat IDs, and risk assessment. Your job is to describe threats and scenarios in plain language.

> **Note**: This process is for *adding to the threat model*, not for reporting live vulnerabilities. For exploitable vulnerabilities, use the responsible disclosure path at https://trust.openclaw.ai.

---

## Ways to Contribute

### Add a Threat

Spotted an attack vector or risk that isn't covered? Open an issue on [openclaw/trust](https://github.com/openclaw/trust/issues) and describe it in plain language.

**Helpful to include (but not required):**

- The attack scenario and how it could be exploited
- Which parts of OpenClaw are affected (CLI, gateway, channels, ClawHub, MCP servers, etc.)
- Your estimated severity (low / medium / high / critical)
- Links to related research, CVEs, or real-world examples

Maintainers will handle the ATLAS mapping, threat IDs, and risk assessment during review.

### Suggest a Mitigation

Have an idea for addressing an existing threat? Open an issue or PR referencing the threat. Useful mitigations are specific and actionable.

**Example of a good mitigation suggestion:**
> "Per-sender rate limiting of 10 messages/minute at the gateway"

**Less useful:**
> "Implement rate limiting"

### Propose an Attack Chain

Attack chains show how multiple threats combine into a realistic attack scenario. Describe the steps an attacker would take and how threats chain together. A short narrative of how the attack unfolds in practice is more valuable than a formal template.

### Fix or Improve Existing Content

Typos, clarifications, outdated info, better examples — PRs welcome, no issue needed.

---

## Threat ID System

Each threat gets an ID like `T-EXEC-003`. The category codes are:

| Code | Category |
|------|----------|
| `RECON` | Reconnaissance — information gathering |
| `ACCESS` | Initial access — gaining entry |
| `EXEC` | Execution — running malicious actions |
| `PERSIST` | Persistence — maintaining access |
| `EVADE` | Defense evasion — avoiding detection |
| `DISC` | Discovery — learning about the environment |
| `EXFIL` | Exfiltration — stealing data |
| `IMPACT` | Impact — damage or disruption |

IDs are assigned by maintainers during review. You do not need to pick one.

---

## Risk Levels

| Level | Meaning |
|-------|---------|
| **Critical** | Full system compromise, or high likelihood + critical impact |
| **High** | Significant damage likely, or medium likelihood + critical impact |
| **Medium** | Moderate risk, or low likelihood + high impact |
| **Low** | Unlikely and limited impact |

If unsure about risk level, just describe the impact — maintainers will assess it.

---

## Framework: MITRE ATLAS

The threat model is built on [MITRE ATLAS](https://atlas.mitre.org/) (Adversarial Threat Landscape for AI Systems), a framework specifically designed for AI/ML threats like prompt injection, tool misuse, and agent exploitation.

You do not need to know ATLAS to contribute — maintainers map submissions to the framework during review.

**Resources:**
- [ATLAS Website](https://atlas.mitre.org/)
- [ATLAS Techniques](https://atlas.mitre.org/techniques/)
- [ATLAS Case Studies](https://atlas.mitre.org/studies/)

---

## Review Process

1. **Triage** — Maintainers review new submissions within 48 hours
2. **Assessment** — Verify feasibility, assign ATLAS mapping and threat ID, validate risk level
3. **Documentation** — Ensure everything is formatted and complete
4. **Merge** — Added to the threat model and visualization

---

## Contact

| Topic | Where to Go |
|-------|-------------|
| Security vulnerabilities | [trust.openclaw.ai](https://trust.openclaw.ai) (responsible disclosure) |
| Threat model questions | [openclaw/trust issues](https://github.com/openclaw/trust/issues) |
| General security chat | Discord `#security` channel |

---

## Recognition

Contributors to the threat model are recognized in:
- Threat model acknowledgments
- Release notes
- The OpenClaw security hall of fame (for significant contributions)

---

## Related

- [Threat Model (MITRE ATLAS)](threat-model-atlas.md) — the full threat model document
- [Formal Verification](formal-verification.md) — TLA+/TLC formal security models
- [Gateway Security Guide](gateway-security-guide.md) — operational security hardening
