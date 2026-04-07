# Xiaomi MiMo Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/xiaomi.md (2026-04-07)

---

## Overview

Xiaomi's **MiMo** model family offers reasoning-capable AI models via an OpenAI-compatible API. OpenClaw uses the `xiaomi` provider identifier. Access is through the Xiaomi MiMo console.

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice xiaomi-api-key

# Manual
export XIAOMI_API_KEY="..."
```

Uses Bearer token auth. API base: `https://api.xiaomimimo.com/v1`

### Manual Config

```json5
{
  env: { XIAOMI_API_KEY: "..." },
  agents: {
    defaults: {
      model: { primary: "xiaomi/mimo-v2-flash" },
    },
  },
}
```

---

## Models

| Model Ref | Context Window | Max Output | Capabilities |
|-----------|---------------|------------|-------------|
| `xiaomi/mimo-v2-flash` | 262,144 tokens | 8,192 tokens | Text — default, fastest |
| `xiaomi/mimo-v2-pro` | 1,048,576 tokens | 32,000 tokens | Text + reasoning |
| `xiaomi/mimo-v2-omni` | 262,144 tokens | 32,000 tokens | Text + image + reasoning |

### Key Differences

- **mimo-v2-pro**: 1M context window (largest of the three), reasoning enabled — best for complex multi-step tasks.
- **mimo-v2-omni**: Multimodal (text + image), reasoning enabled.
- **mimo-v2-flash**: Fastest and cheapest — good default for interactive use.

---

## Technical Notes

- API is OpenAI-compatible. The provider auto-injects when `XIAOMI_API_KEY` is set or an auth profile exists.
- Reasoning follows standard `/think` directive mapping.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / auth failed | Verify `XIAOMI_API_KEY` is correct. Key is obtained from Xiaomi MiMo console. |
| Daemon missing key | Add `XIAOMI_API_KEY` to `~/.openclaw/.env`. |
