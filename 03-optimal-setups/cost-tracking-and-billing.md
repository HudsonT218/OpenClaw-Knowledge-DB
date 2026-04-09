# Cost Tracking and Billing Analytics

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/usage-tracking
- https://docs.openclaw.ai/reference/api-usage-costs
- https://docs.openclaw.ai/reference/token-use

## Overview

OpenClaw retrieves live usage data directly from provider APIs and provides session-level cost tracking through in-chat commands and CLI tools. This page covers how to monitor token usage, estimate costs, track provider quotas, and set up external budget alerting.

> **Scope note:** OpenClaw has session-level cost visibility but lacks built-in budget limits, spending caps, or multi-period billing analytics. These must be handled externally or via provider dashboards.

---

## In-Chat Usage Commands

### `/status`

Displays an emoji-enriched card with:
- Current session model
- Context window usage (used / total tokens)
- Last response token count
- Estimated cost (API-key auth only — not available for OAuth subscriptions)

```
/status
```

### `/usage`

Configures the per-response footer shown after each agent reply:

| Command | Behavior |
|---------|---------|
| `/usage off` | No footer (default) |
| `/usage tokens` | Show token counts per response (works for all auth types) |
| `/usage full` | Full breakdown including estimated cost (API key only) |
| `/usage cost` | Summary of costs aggregated from session logs |

Setting persists for the current session as `responseUsage`.

### Example `/usage full` footer:

```
── Usage ──────────────────────────────
  In:  2,341 tokens  (cache hit: 1,890)
  Out: 156 tokens
  Est: $0.0018
───────────────────────────────────────
```

> **OAuth limitation:** When using subscription-based auth (ChatGPT Plus, Claude Pro, GitHub Copilot), dollar costs are hidden — token counts only are shown because provider OAuth tokens don't expose billing data.

---

## CLI Usage Commands

### `openclaw status --usage`

Outputs a comprehensive per-provider breakdown covering:
- Active session tokens and model
- Provider quota windows (normalized as "X% left")
- Cache metrics (read hits, write costs)

```bash
openclaw status --usage
```

Example output:
```
Providers:
  anthropic        ████████░░ 78% left  (Claude Pro OAuth)
  github-copilot   ██████████ 98% left
  gemini           ████░░░░░░ 42% left

Session (main agent):
  Model:    claude-sonnet-4-6
  Tokens:   3,241 in / 412 out
  Cache:    2,890 read / 150 write
```

### `openclaw channels list`

Shows per-channel status with provider usage snapshots alongside configuration.

---

## Quota Window Providers

These providers expose quota window data (percentage remaining in their billing period):

| Provider | Auth Type | Data Available |
|---------|-----------|----------------|
| Anthropic (Claude) | OAuth or API key | Quota % + cost (API key only) |
| GitHub Copilot | OAuth | Quota % |
| Gemini CLI | OAuth | Quota % + token counts |
| OpenAI Codex | OAuth | Quota % |
| MiniMax | API key | Token counts |
| Xiaomi MiMo | OAuth | Quota % |
| z.ai | API key | Token counts |

For pure API-key providers without quota windows (most providers), only per-session token counts are shown.

---

## Cost Estimation Configuration

Costs are derived from the `models.providers.<provider>.models[].cost` configuration (USD per 1M tokens):

```json5
{
  models: {
    providers: {
      mycompany: {
        baseUrl: "https://api.mycompany.com/v1",
        apiKey: "$MY_API_KEY",
        api: "openai-completions",
        models: [
          {
            id: "mymodel-7b",
            cost: {
              input: 0.25,         // $0.25 per 1M input tokens
              output: 0.75,        // $0.75 per 1M output tokens
              cacheRead: 0.025,    // $0.025 per 1M cache read tokens
              cacheWrite: 0.125,   // $0.125 per 1M cache write tokens
            },
          },
        ],
      },
    },
  },
}
```

All four fields are optional — omit fields the provider does not charge for.

---

## Cache Cost Optimization

OpenClaw tracks cache hit/miss to help you minimize re-caching costs.

### Cache-TTL Pruning

When a provider uses a 5-minute or 1-hour cache TTL, configure heartbeat intervals to keep context warm and avoid paying re-caching costs:

```json5
{
  // For Anthropic 1-hour cache: heartbeat at 55 minutes keeps it warm
  heartbeat: {
    interval: "55m",
  },
  plugins: {
    entries: {
      "memory-core": {
        cacheRetentionPruneAfterTtl: true,  // reset window after TTL expires
      },
    },
  },
}
```

Cache write costs are charged on first injection; reads cost ~10% of write cost. Minimizing re-writes directly reduces costs.

---

## Provider Dashboard Links

For multi-period billing analysis, export, and spending alerts, use provider dashboards directly:

| Provider | Dashboard URL |
|---------|--------------|
| Anthropic | https://console.anthropic.com/usage |
| OpenAI | https://platform.openai.com/usage |
| Google (Gemini) | https://console.cloud.google.com/billing |
| Groq | https://console.groq.com/usage |
| OpenRouter | https://openrouter.ai/activity |
| Together AI | https://api.together.xyz/settings/billing |
| Fireworks AI | https://fireworks.ai/account/billing |
| DeepSeek | https://platform.deepseek.com/usage |

---

## Budget Alerting (External)

OpenClaw has no built-in budget alerts or spending caps. Use these external approaches:

### Option 1: Anthropic Console Spending Limits

Set monthly spending limits in the Anthropic console at https://console.anthropic.com/settings/limits. Requests fail with `402 Payment Required` when the limit is reached — OpenClaw will failover to the next model in your fallback list.

```json5
// Configure a cheap fallback for when budget limit triggers:
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "groq/llama-3.3-70b-versatile",  // cheap fallback if Anthropic budget hit
        ],
      },
    },
  },
}
```

### Option 2: OpenRouter Budget Limits

OpenRouter supports per-key monthly credit limits at https://openrouter.ai/keys. When exhausted, requests get `429` → OpenClaw failovers.

### Option 3: Local Log-Based Alerting

Parse OpenClaw logs for cost data and alert via heartbeat:

```bash
# Script to sum estimated costs from session logs
grep "Est:" /tmp/openclaw/*.log | \
  awk '{sum += $2} END {print "Daily cost: $" sum}'
```

Add as a cron task in HEARTBEAT.md to alert when over threshold:

```markdown
## Daily cost check
interval: 24h
Check my daily API spend from logs. If over $5, send me an alert.
```

### Option 4: Provider Billing Alerts

Most providers support email/webhook billing alerts when spend crosses thresholds:

- Anthropic: Settings → Billing → Alert settings
- OpenAI: Settings → Limits → Email alerts
- Google Cloud: Billing → Budgets & alerts

---

## Data Fallback Logic

When live session snapshots lack complete data (e.g., after Gateway restart), OpenClaw automatically falls back to the latest transcript usage entry in `~/.openclaw/agents/<id>/sessions/<sessionId>.jsonl`, recovering:

- Token counts (input, output, cache)
- Active model label
- Cache metrics

---

## Token Budget Config Reference

Settings that most affect token consumption and cost:

| Config Key | Default | Effect |
|-----------|---------|--------|
| `agents.defaults.bootstrapMaxChars` | 20,000 | Truncates large workspace files before injection |
| `agents.defaults.bootstrapTotalMaxChars` | 150,000 | Caps total bootstrap injection across all files |
| `agents.defaults.imageMaxDimensionPx` | 1,200 | Downscales images before sending to vision models |
| `session.reset.idleMinutes` | (none) | Auto-start fresh sessions to reduce context length |

Reducing `bootstrapTotalMaxChars` and `imageMaxDimensionPx` are the fastest wins for token cost reduction.

---

## Summary: What OpenClaw Can and Cannot Do

| Capability | Available | Notes |
|-----------|---------|-------|
| Per-response token count | Yes | `/usage tokens` |
| Per-response cost estimate | Yes (API key auth) | `/usage full` |
| Provider quota % | Yes | `/status --usage` |
| Session total cost summary | Yes | `/usage cost` |
| Historical cost trends | No | Use provider dashboards |
| Budget alerts/limits | No | External — provider dashboards or log scripting |
| Cross-provider cost rollup | No | Sum across provider dashboards manually |
| CSV/JSON cost export | No | Parse transcripts (`.jsonl`) manually |

---

## Related Topics

- [cost-optimization.md](cost-optimization.md) — Strategies to reduce API spend
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Cost/quality model comparison
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Reducing token usage
- [../03-optimal-setups/heartbeat-configuration.md](heartbeat-configuration.md) — Heartbeat token costs
