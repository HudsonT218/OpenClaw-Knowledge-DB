# Anthropic Provider

**Last Updated**: 2026-04-07 (Session 48 — fast mode: added explicit override note + usage.service_tier response field; 1M context: added beta header value + legacy token auth warning)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/anthropic.md

---

## Overview

Anthropic builds the **Claude** model family. In OpenClaw, Anthropic API keys and Claude CLI reuse are both supported.

**Current models (as of 2026-04):**
- `anthropic/claude-opus-4-6` — most capable
- `anthropic/claude-sonnet-4-6` — balanced speed/capability
- `anthropic/claude-haiku-4-5` — fastest, most economical

---

## Auth Option A: Anthropic API Key (Recommended for Production)

**Best for:** standard API access and usage-based billing.

### CLI setup

```bash
openclaw onboard
# choose: Anthropic API key

# or non-interactive
openclaw onboard --anthropic-api-key "$ANTHROPIC_API_KEY"
```

### Config snippet

```json5
{
  env: { ANTHROPIC_API_KEY: "sk-ant-..." },
  agents: { defaults: { model: { primary: "anthropic/claude-opus-4-6" } } },
}
```

---

## Auth Option B: Claude CLI Reuse

Anthropic staff confirmed OpenClaw-style Claude CLI usage is allowed. OpenClaw can reuse an existing `claude` CLI login on the host.

For long-lived gateway hosts, Anthropic API keys remain the clearest and most predictable production path.

See [CLI Backends Guide](../03-optimal-setups/cli-backends-guide.md) for setup and runtime details.

---

## Thinking Defaults (Claude 4.6)

Claude 4.6 models default to `adaptive` thinking in OpenClaw when no explicit thinking level is set.

Override per-message (`/think:<level>`) or in model params:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {
          params: { thinking: "extended" }
        }
      }
    }
  }
}
```

Levels: `off`, `adaptive`, `extended`

---

## Fast Mode

OpenClaw's `/fast` toggle supports direct Anthropic API traffic:
- `/fast on` → `service_tier: "auto"`
- `/fast off` → `service_tier: "standard_only"`

Config default:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { fastMode: true }
        }
      }
    }
  }
}
```

**Limits:**
- Only injects service tiers for direct `api.anthropic.com` requests. Proxy routes leave `service_tier` untouched.
- Explicit `serviceTier` or `service_tier` model params override the `/fast` default when both are set.
- Anthropic reports the effective tier on the response under `usage.service_tier`. On accounts without Priority Tier capacity, `service_tier: "auto"` may still resolve to `standard`.

---

## Prompt Caching (API Only)

OpenClaw supports Anthropic's prompt caching. **API-only** — legacy Anthropic token auth does not honor cache settings.

| Value | Cache Duration | Description |
|-------|---------------|-------------|
| `none` | No caching | Disable prompt caching |
| `short` | 5 minutes | Default for API Key auth |
| `long` | 1 hour | Extended cache |

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {
          params: { cacheRetention: "long" }
        }
      }
    }
  }
}
```

**Default:** API key auth automatically applies `cacheRetention: "short"` for all Anthropic models.

### Per-agent overrides

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-opus-4-6" },
      models: {
        "anthropic/claude-opus-4-6": {
          params: { cacheRetention: "long" }  // baseline
        }
      }
    },
    list: [
      { id: "research", default: true },
      { id: "alerts", params: { cacheRetention: "none" } }  // override
    ]
  }
}
```

Config merge order: `agents.defaults.models[].params` → `agents.list[].params`

### Bedrock Claude Notes

- `amazon-bedrock/*anthropic.claude*` models accept `cacheRetention` pass-through.
- Non-Anthropic Bedrock models forced to `cacheRetention: "none"` at runtime.

---

## 1M Context Window (Beta)

Anthropic's 1M context window is beta-gated. Enable per model with `params.context1m: true` for supported Opus/Sonnet models.

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {
          params: { context1m: true }
        }
      }
    }
  }
}
```

Maps to `anthropic-beta: context-1m-2025-08-07` on requests. Requires Anthropic to allow long-context on that credential.

**Note:** Anthropic rejects `context-1m-*` beta requests when using legacy token auth (`sk-ant-oat-*`). If `context1m: true` is set with legacy auth, OpenClaw logs a warning and falls back to the standard context window by skipping the `context1m` beta header while keeping the required OAuth betas.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 errors / token suddenly invalid | Anthropic token auth can expire. Migrate to an Anthropic API key. |
| "No API key found for provider 'anthropic'" | Auth is **per agent**. New agents don't inherit the main agent's keys. Re-run onboarding for that agent. |
| "No credentials found for profile `anthropic:default`" | Run `openclaw models status` to see active auth profile. Re-run onboarding or configure API key. |
| "No available auth profile (all in cooldown)" | Check `openclaw models status --json` for `auth.unusableProfiles`. Add another profile or wait for cooldown. |
