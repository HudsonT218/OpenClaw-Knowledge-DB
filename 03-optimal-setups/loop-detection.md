# Tool-Loop Detection

**Last Updated**: 2026-04-07 (Session 43 — config path corrected)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/loop-detection.md

---

## Overview

Loop detection identifies when agents become trapped in repetitive tool-call patterns without making progress, safeguarding against "runaway token spend and lockups."

---

## Detection Mechanisms

Three detectors run concurrently against recent tool-call history:

| Detector | What It Catches |
|----------|----------------|
| **Generic Repeat** | Identical tool calls with matching parameters |
| **Known Poll No Progress** | Polling-like patterns where state remains unchanged |
| **Ping-Pong** | Alternating back-and-forth tool sequences |

---

## Threshold Architecture

Three escalating severity levels (defaults):

| Level | Default Threshold | Action |
|-------|-------------------|--------|
| **Warning** | 10 calls | Alert classification only |
| **Critical** | 20 calls | Blocks repetitive pattern |
| **Global Circuit Breaker** | 30 calls | System-wide no-progress breaker |

> Keep thresholds ordered: `warningThreshold < criticalThreshold < globalCircuitBreakerThreshold`

---

## Configuration

Loop detection is **disabled by default** to avoid blocking legitimate repeated calls (e.g., polling for async task completion).

Global defaults (note: config lives under `tools.loopDetection`, not `agents.defaults`):

```json5
{
  tools: {
    loopDetection: {
      enabled: false,
      historySize: 30,
      warningThreshold: 10,
      criticalThreshold: 20,
      globalCircuitBreakerThreshold: 30,
      detectors: {
        genericRepeat: true,
        knownPollNoProgress: true,
        pingPong: true
      }
    }
  }
}
```

### Per-Agent Override

Per-agent config lives under `agents.list[].tools.loopDetection`:

```json5
{
  agents: {
    list: [
      {
        id: "safe-runner",
        tools: {
          loopDetection: {
            enabled: true,
            warningThreshold: 8,
            criticalThreshold: 16
          }
        }
      }
    ]
  }
}
```

---

## Recommended Approach

1. Start with detection enabled using default thresholds
2. If false positives occur, first raise specific thresholds
3. If a particular detector causes issues, disable it independently
4. Only disable the entire system as a last resort

---

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | boolean | `false` | Master switch |
| `historySize` | number | `30` | Recent calls analyzed |
| `warningThreshold` | number | `10` | Warning trigger count |
| `criticalThreshold` | number | `20` | Block trigger count |
| `globalCircuitBreakerThreshold` | number | `30` | Global stop trigger |
| `detectors.genericRepeat` | boolean | `true` | Enable generic detector |
| `detectors.knownPollNoProgress` | boolean | `true` | Enable poll detector |
| `detectors.pingPong` | boolean | `true` | Enable ping-pong detector |

---

## Related Docs

- [agent-loop.md](agent-loop.md) — Agent loop internals
- [tools-reference.md](tools-reference.md) — All tools overview
- [performance-tuning.md](performance-tuning.md) — Performance optimization
