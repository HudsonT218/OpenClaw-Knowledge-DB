# Model Routing

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/concepts/multi-agent

## Overview

This page explains the exact logic OpenClaw uses to select and route between models and auth profiles.

## Model Selection Order

OpenClaw selects models in this priority:

1. **Current session model** (set by `/model` or session override)
2. **Configured fallbacks** — `agents.defaults.model.fallbacks` in order
3. **Configured primary** — `agents.defaults.model.primary` at end (when run started from an override)

Inside each candidate, OpenClaw attempts **auth profile rotation** before advancing to the next model.

## Auth Profile Rotation Order

Within a single provider/model candidate:

1. **Explicit config order** — `auth.order[provider]` (if set)
2. **Configured profiles** — `auth.profiles` filtered by provider
3. **Stored profiles** — entries in `auth-profiles.json` for the provider

**Within each group, ordering is**:
- OAuth profiles first (before API keys)
- Then sorted by `lastUsed` (oldest first = round-robin)
- Cooldown/disabled profiles moved to end (ordered by soonest expiry)

## Session Stickiness

OpenClaw **pins the chosen auth profile per session** for cache efficiency:

- Does NOT rotate on every request
- Pinned profile reused until:
  - Session reset (`/new` or `/reset`)
  - Compaction completes (compaction count increments)
  - Profile enters cooldown or is disabled

**Auto-pinned vs User-pinned**:
- Auto-pinned: treated as preference — can rotate to another profile on rate limits/timeouts
- User-pinned (via `/model ...@<profileId>`): locked to that profile; if it fails, OpenClaw moves to next model candidate instead of switching profiles

## Full Runtime Flow

For a normal text run:

```
Resolve session model
    ↓
Build candidate chain: [session model, ...fallbacks]
    ↓
Try current provider with auth profile rotation
    ↓ (if provider exhausted with failover-worthy error)
Persist fallback override to session
    ↓
Retry with next model candidate
    ↓ (if failed)
Roll back only fallback-owned session fields
    ↓
If ALL candidates fail:
    Throw FallbackSummaryError (per-attempt detail + soonest cooldown expiry)
```

## Failover-Worthy Errors

Errors that trigger model fallback (vs errors that halt):
- Rate limit errors (429)
- Auth failures (401)
- Provider timeouts
- Model unavailable

## Allowlist Routing

When `agents.defaults.models` is set, it becomes the **allowlist and catalog**:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "Sonnet" },
        "openai/gpt-5.4": { alias: "GPT", description: "Fast fallback" },
      },
    },
  },
}
```

- `/model list` shows only models in this allowlist
- Session overrides selecting an unlisted model are rejected with "Model is not allowed"
- Clear the allowlist to allow any model: `openclaw config unset agents.defaults.models`

## Per-Agent Routing

Each agent in `agents.list` can override the default model:

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-4-6" },
    },
    list: [
      {
        id: "fast-agent",
        model: {
          primary: "groq/llama-3.3-70b-versatile",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },
    ],
  },
}
```

## Model Bindings in Multi-Agent

Inbound messages are routed to agents via bindings. The agent that receives the message uses its configured model:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        bindings: [{ channel: "telegram", account: "work-bot" }],
        model: { primary: "anthropic/claude-opus-4-6" },
      },
      {
        id: "casual",
        bindings: [{ channel: "telegram", account: "personal-bot" }],
        model: { primary: "openai/gpt-5.4" },
      },
    ],
  },
}
```

## Switching Models in Chat

| Command | Effect |
|---------|--------|
| `/model` | Open model picker |
| `/model list` | List available models |
| `/model 3` | Select by number |
| `/model anthropic/claude-opus-4-6` | Select by full name |
| `/model status` | Show current model and auth profile |

**Switching behavior**:
- If agent is idle: next run uses new model immediately
- If run is active: switch is marked pending, takes effect at clean retry point
- If tool activity has already started: switch is pending until tool activity completes

## Related Topics
- [multi-model-setups.md](multi-model-setups.md) — Configuration examples
- [best-models-ranked.md](best-models-ranked.md) — Which models to use
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — Error fixes
