# Multi-Model Setups

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/concepts/multi-agent

## Overview

OpenClaw supports sophisticated multi-model setups including fallback chains, per-agent models, auth profile rotation, and specialty models for different media types.

---

## Failover Chain Configuration

The most important multi-model pattern: always have fallbacks.

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-5.4",
          "google/gemini-2.5-pro",
          "groq/llama-3.3-70b-versatile",  // fast/cheap last resort
        ],
      },
    },
  },
}
```

**Failover logic**:
1. Primary model (+ auth profile rotation within that provider)
2. Fallback 1 (+ auth profile rotation)
3. Fallback 2 (+ auth profile rotation)
4. ...continues until all candidates exhausted

---

## Auth Profile Rotation

Multiple API keys per provider for failover within a provider:

```json5
{
  auth: {
    profiles: [
      { provider: "anthropic", id: "key1", type: "api_key", key: "sk-ant-key1..." },
      { provider: "anthropic", id: "key2", type: "api_key", key: "sk-ant-key2..." },
    ],
    order: {
      anthropic: ["anthropic:key1", "anthropic:key2"],
    },
  },
}
```

**Rotation behavior**:
- OAuth profiles are tried before API keys within a provider
- Profiles are ordered by last-used (oldest first) within each type
- On rate limit or auth failure, OpenClaw rotates to next profile
- Profiles in cooldown are moved to end of rotation order
- Sessions are "sticky" per profile (cache-friendly) — OpenClaw pins the chosen profile per session

**Session stickiness note**: OpenClaw does NOT rotate on every request. It pins the profile until the session resets, a compaction completes, or the profile enters cooldown.

---

## Per-Agent Model Configuration

In multi-agent setups, each agent can have its own model:

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-4-6" },
    },
    list: [
      {
        id: "coding",
        model: {
          primary: "openai/codex",         // coding-optimized
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },
      {
        id: "research",
        model: {
          primary: "google/gemini-2.5-pro", // long context
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },
      {
        id: "quick",
        model: {
          primary: "groq/llama-3.3-70b-versatile",  // fastest responses
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },
    ],
  },
}
```

---

## Specialty Model Configuration

Configure different models for different media types:

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-4-6" },
      
      // Used when primary can't accept images
      imageModel: {
        primary: "anthropic/claude-sonnet-4-6",
      },
      
      // Used by the pdf tool
      pdfModel: {
        primary: "google/gemini-2.5-pro",  // great for PDFs
      },
      
      // Image generation
      imageGenerationModel: {
        primary: "fal/flux-1.1-pro",
      },
      
      // Music generation
      musicGenerationModel: {
        primary: "google/lyria-2",
      },
      
      // Video generation
      videoGenerationModel: {
        primary: "runway/gen-4",
      },
      
      // Cap image downscaling (reduces vision token usage)
      imageMaxDimensionPx: 1200,
    },
  },
}
```

---

## Cooldown Behavior

When a model or auth profile enters a cooldown state:
- It's moved to the end of the rotation order
- The cooldown expiry time is tracked
- `openclaw models status` shows cooldown state
- On complete fallback chain exhaustion: throws `FallbackSummaryError` with per-attempt detail and soonest cooldown expiry

---

## Observability

```bash
# Check model + auth status
openclaw models status

# Live log of model routing decisions
openclaw logs --follow

# Full health snapshot
openclaw health --json
openclaw health --verbose
```

---

## Related Topics
- [model-routing.md](model-routing.md) — Routing logic details
- [best-models-ranked.md](best-models-ranked.md) — Which models to use
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — Error fixes
- [../06-models/local-vs-cloud.md](local-vs-cloud.md) — Local + cloud hybrid setups
