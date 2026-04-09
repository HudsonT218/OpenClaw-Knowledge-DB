# Per-Channel Model Routing

**Last Updated**: 2026-04-08
**Confidence**: Verified (config syntax, routing logic) + Community-reported (use case patterns)
**Sources**:
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/gateway/configuration-reference
- https://discord.gg/clawd (per-channel routing discussions)

## Overview

OpenClaw supports routing different channels to different models, either through **per-agent model binding** (the primary mechanism) or through **per-agent channel routing** (the pattern that achieves channel-level model differentiation). There is no single `channels.modelByChannel` key — instead, channel-level model routing is achieved by assigning different agents to different channels, with each agent configured for the appropriate model.

This document explains all approaches, from simple per-agent channel routing to advanced patterns using bindings, specialty models, and cost-aware routing.

---

## How Channel-Level Routing Works

OpenClaw's routing model has two layers:

1. **Channel → Agent** routing: which agent handles messages from a given channel
2. **Agent → Model** routing: which model that agent uses

To route different channels to different models, you configure step 1 to assign channels to agents, and step 2 to give each agent a different model. This gives you full per-channel model control.

```
Telegram message → [channel routing] → "work" agent → claude-opus-4-6
Discord message  → [channel routing] → "casual" agent → gpt-5.4
Webhook call     → [channel routing] → "fast" agent → groq/llama-3.3-70b
```

---

## Basic Pattern: `agents.routing` + Per-Agent Models

The cleanest approach for channel-level model routing:

```json5
{
  agents: {
    list: [
      // High-quality agent for professional channels
      {
        id: "professional",
        model: {
          primary: "anthropic/claude-opus-4-6",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },

      // Fast and cheap agent for casual/interactive channels
      {
        id: "casual",
        model: {
          primary: "groq/llama-3.3-70b-versatile",
          fallbacks: ["openai/gpt-5.4-mini"],
        },
      },

      // Local, private agent for sensitive channels
      {
        id: "private",
        model: {
          primary: "ollama/llama3.3:70b",
          // No cloud fallback — stays local
        },
      },
    ],

    // Route channels to their designated agents
    routing: [
      { channel: "slack",    agent: "professional" },
      { channel: "telegram", agent: "casual" },
      { channel: "discord",  agent: "casual" },
      { channel: "webhook",  agent: "professional" },   // webhook tasks need best model
    ],
  },
}
```

---

## Advanced Pattern: `bindings` for Multi-Account Channels

When you have multiple accounts on the same channel (e.g., two Telegram bots), use `bindings` to route by account as well as channel:

```json5
{
  agents: {
    list: [
      {
        id: "work-agent",
        model: { primary: "anthropic/claude-opus-4-6" },
        bindings: [
          { channel: "telegram", account: "work-bot" },
          { channel: "slack",    account: "work-workspace" },
        ],
      },
      {
        id: "personal-agent",
        model: { primary: "openai/gpt-5.4" },
        bindings: [
          { channel: "telegram", account: "personal-bot" },
          { channel: "discord",  account: "home-server" },
        ],
      },
      {
        id: "monitor-agent",
        model: { primary: "groq/llama-3.3-70b-versatile" },
        bindings: [
          { channel: "webhook", endpoint: "monitoring" },
          { channel: "webhook", endpoint: "alerts" },
        ],
      },
    ],
  },
}
```

`account` must match the account identifier configured for that channel.

---

## Cost-Aware Channel Routing

Route low-priority channels to cheaper models to control costs:

```json5
{
  agents: {
    list: [
      // Expensive model for channels where quality matters most
      {
        id: "premium",
        model: {
          primary: "anthropic/claude-opus-4-6",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
        bindings: [
          { channel: "slack" },      // work channel — quality critical
          { channel: "webhook", endpoint: "client-reports" },
        ],
      },

      // Mid-tier for everyday use
      {
        id: "standard",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["openai/gpt-5.4"],
        },
        bindings: [
          { channel: "telegram" },
          { channel: "whatsapp" },
        ],
      },

      // Cheapest model for high-volume, low-stakes channels
      {
        id: "economy",
        model: {
          primary: "groq/llama-3.3-70b-versatile",
          fallbacks: ["openai/gpt-5.4-mini"],
        },
        bindings: [
          { channel: "discord" },    // casual chat — cheap is fine
          { channel: "webhook", endpoint: "form-submissions" },
          { channel: "webhook", endpoint: "notifications" },
        ],
      },
    ],
  },
}
```

**Expected cost impact**: Using economy model for high-volume Discord/webhook channels can reduce costs by 80-95% vs always using Claude Opus, while maintaining quality where it matters.

---

## Latency-Aware Channel Routing

For channels where users expect immediate responses (Discord, voice), route to the fastest model:

```json5
{
  agents: {
    list: [
      // Fast model for interactive channels
      {
        id: "realtime",
        model: {
          // Groq is consistently the fastest provider (100+ tok/s)
          primary: "groq/llama-3.3-70b-versatile",
          fallbacks: [
            "openai/gpt-5.4-mini",   // fast fallback
            "anthropic/claude-sonnet-4-6",  // quality fallback
          ],
        },
        bindings: [
          { channel: "discord" },         // users expect near-instant
          { channel: "slack" },           // business users expect speed
          { channel: "telegram" },        // mobile = impatient users
        ],
      },

      // Quality model for async channels (no speed pressure)
      {
        id: "async",
        model: {
          primary: "anthropic/claude-opus-4-6",
        },
        bindings: [
          { channel: "webhook", endpoint: "reports" },
          { channel: "webhook", endpoint: "research" },
          { channel: "email" },    // no immediacy expectation
        ],
      },
    ],
  },
}
```

---

## Specialty Model Routing by Channel Context

Use different specialty models (image, PDF, video generation) per agent — effective when some channels are used for creative work and others for text:

```json5
{
  agents: {
    list: [
      // Creative channel — image generation, canvas work
      {
        id: "creative",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
        },
        // Override specialty models for this agent
        imageGenerationModel: {
          primary: "fal/flux-1.1-pro",
        },
        videoGenerationModel: {
          primary: "runway/gen-4",
        },
        bindings: [
          { channel: "discord", account: "creative-server" },
        ],
      },

      // Technical channel — code execution, PDF analysis
      {
        id: "technical",
        model: {
          primary: "anthropic/claude-opus-4-6",
        },
        pdfModel: {
          primary: "google/gemini-2.5-pro",  // excellent PDF understanding
        },
        bindings: [
          { channel: "slack", account: "engineering-workspace" },
          { channel: "webhook", endpoint: "code-review" },
        ],
      },

      // Standard channel — no specialty overrides needed
      {
        id: "general",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
        },
        bindings: [
          { channel: "telegram" },
          { channel: "whatsapp" },
        ],
      },
    ],
  },
}
```

---

## Privacy-Sensitive Channel Routing

Route conversations with sensitive content to local models only:

```json5
{
  agents: {
    list: [
      // Medical / finance / legal channel — local only, no cloud
      {
        id: "private",
        model: {
          primary: "ollama/llama3.3:70b",
          // Intentionally no cloud fallbacks — data stays local
        },
        // Restrict tools to prevent data leakage
        tools: {
          allow: ["read", "write", "list_dir", "search_notes"],
          deny: ["web_search", "browser", "exec"],  // no network tools
        },
        bindings: [
          { channel: "signal" },           // E2EE channel for private use
          { channel: "matrix" },           // Self-hosted Matrix homeserver
          { channel: "webhook", endpoint: "medical" },
        ],
      },

      // Public-facing agent — can use cloud models
      {
        id: "public",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
        },
        bindings: [
          { channel: "discord" },
          { channel: "slack" },
          { channel: "telegram" },
        ],
      },
    ],
  },
}
```

---

## Per-Channel Heartbeat Model Override

You can also use different models for heartbeat sessions per agent (and therefore per channel group):

```json5
{
  agents: {
    list: [
      {
        id: "monitor",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        heartbeat: {
          every: "15m",
          // Use a cheap fast model for heartbeat checks — not the primary
          model: "groq/llama-3.3-70b-versatile",
          lightContext: true,
          showOk: false,
          showAlerts: true,
        },
        bindings: [{ channel: "webhook", endpoint: "monitor" }],
      },
    ],
  },
}
```

---

## Routing Precedence and Defaults

When a message arrives, OpenClaw resolves the agent in this order:

1. **Explicit `bindings`** on `agents.list[]` entries (most specific)
2. **`agents.routing[]`** rules (channel-level match)
3. **Default agent** (`agents.defaults` config, typically `main`)

If no routing rule matches, the message goes to the `main` agent using `agents.defaults.model`.

**Key rule**: The first matching binding/routing rule wins. Put more specific rules before catch-all rules.

```json5
{
  agents: {
    routing: [
      // Specific account match (wins over general channel match)
      { channel: "slack", account: "private-workspace", agent: "private" },
      // General channel match
      { channel: "slack", agent: "work" },
      // Catch-all (must be last)
      { agent: "main" },
    ],
  },
}
```

---

## Verifying Routing Configuration

```bash
# Check which agent handles a specific channel/sender combination
openclaw routing debug --channel telegram --sender "@user123"

# List all agents and their configured bindings
openclaw agents list --verbose

# Check a specific agent's current model
openclaw agent inspect work --field model

# See real-time routing decisions in logs
openclaw logs --follow | grep "routing\|agent\|model"

# Full status including all agents
openclaw status --all-agents
```

---

## Common Per-Channel Routing Setups

| Goal | Pattern |
|------|---------|
| Work vs personal channels | Two agents: work (Opus) + personal (Sonnet) |
| Speed on mobile (Telegram/WhatsApp) | Fast agent: Groq Llama-3.3 |
| Privacy on Signal/Matrix | Local agent: Ollama only, no cloud fallback |
| Cost control on Discord | Economy agent: Groq or GPT-5.4-mini |
| Best quality on Slack (business) | Premium agent: Claude Opus |
| Creative on Discord art server | Creative agent: Sonnet + Flux image generation |
| Monitoring via webhook | Lightweight agent: fast model, low token budget |

---

## Related Topics

- [model-routing.md](model-routing.md) — Complete model routing logic and failover details
- [multi-model-setups.md](multi-model-setups.md) — Failover chains and auth rotation
- [multi-agent-patterns.md](multi-agent-patterns.md) — Full multi-agent architecture patterns
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Cost reduction strategies
- [../06-models/local-vs-cloud.md](local-vs-cloud.md) — When to use local vs cloud models
