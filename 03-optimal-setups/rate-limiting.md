# Rate Limiting Deep Dive

**Last Updated**: 2026-04-08
**Confidence**: Verified (provider rate limits, error codes) + Community-reported (gateway throttling, strategies)
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/providers
- https://github.com/openclaw/openclaw/issues

## Overview

Rate limiting in OpenClaw operates at three distinct levels:
1. **Provider rate limits** — Imposed by AI providers (Anthropic, OpenAI, etc.) on API calls
2. **Gateway rate limiting** — OpenClaw's own throttling of incoming requests to the Gateway
3. **Channel rate limits** — Platform limits on messaging channels (Telegram, WhatsApp, etc.)

Understanding all three is essential for reliable high-usage deployments.

---

## Level 1: Provider Rate Limits

### Common Provider Rate Limit Types

| Limit Type | Abbreviation | What It Controls |
|-----------|-------------|-----------------|
| Requests per minute | RPM | Number of API calls per minute |
| Tokens per minute | TPM | Total tokens (input + output) per minute |
| Tokens per day | TPD | Daily token budget |
| Requests per day | RPD | Daily request count |

### Provider-Specific Limits (as of Q1 2026)

| Provider | Free Tier RPM | Paid Tier RPM | Notes |
|---------|--------------|--------------|-------|
| Anthropic (API keys) | 50 RPM (Tier 1) | 2,000+ RPM (Tier 4+) | Tier based on spend history |
| OpenAI | 500 RPM (Tier 1) | 10,000+ RPM (Tier 5) | Tier based on prepayment |
| Google Gemini | 15 RPM (free) | 1,000+ RPM (paid) | Varies by model |
| Groq | 30 RPM (free) | 200+ RPM (paid) | Fastest inference but strict limits |
| Anthropic (OAuth) | Quota-based | Not applicable | Subscription quota, not RPM-based |
| Ollama (local) | Unlimited | N/A | Limited by hardware only |
| vLLM (local) | Unlimited | N/A | Limited by hardware and `--max-num-seqs` |

> Rate limits change frequently. Verify current limits in each provider's documentation.

### HTTP 429 Error Response

When a provider rate limit is hit, you receive:

```
HTTP 429 Too Many Requests
Retry-After: 30

{
  "error": {
    "type": "rate_limit_error",
    "message": "Rate limit exceeded. Please retry after 30 seconds."
  }
}
```

OpenClaw maps this to error code `PROVIDER_RATE_LIMITED`.

---

## Level 1: OpenClaw's Built-In Rate Limit Handling

### Automatic Backoff and Retry

OpenClaw handles provider 429 responses with exponential backoff by default:

```json5
{
  models: {
    providers: {
      anthropic: {
        rateLimitRetry: {
          enabled: true,
          maxRetries: 5,
          initialDelayMs: 1000,    // Start with 1s delay
          backoffMultiplier: 2,    // Double each time: 1s, 2s, 4s, 8s, 16s
          maxDelayMs: 60000,       // Cap at 60 seconds
        },
      },
    },
  },
}
```

This is the default behavior. You can disable it (not recommended) or tune the parameters.

### Failover on Rate Limit

Configure model failover to automatically switch providers when rate-limited:

```json5
{
  models: {
    // Primary model
    model: "anthropic/claude-opus-4-6",
    
    fallbacks: [
      // First fallback: same quality, different provider
      "openai/gpt-5.4",
      // Second fallback: faster, cheaper model
      "google/gemini-2.0-flash",
      // Emergency fallback: local model (no rate limits)
      "ollama/llama3.1:8b",
    ],
    
    fallbackTriggers: {
      rateLimited: true,    // Trigger failover on 429 (default: true)
      timeout: true,        // Trigger failover on timeout
      error: true,          // Trigger failover on 5xx errors
    },
  },
}
```

When `rateLimited: true`, a 429 response immediately triggers failover to the next model in the list, rather than waiting for the backoff period.

### Auth Profile Rotation for Rate Limit Avoidance

If you have multiple API keys for the same provider, OpenClaw rotates through them:

```json5
{
  models: {
    providers: {
      anthropic: {
        authProfiles: [
          { id: "key1", apiKey: "${env:ANTHROPIC_KEY_1}" },
          { id: "key2", apiKey: "${env:ANTHROPIC_KEY_2}" },
          { id: "key3", apiKey: "${env:ANTHROPIC_KEY_3}" },
        ],
        // Round-robin rotation with cooldown on rate-limited profiles
        rotationStrategy: "oldest-first",  // Default: oldest-used first
      },
    },
  },
}
```

**Rotation order**: OAuth tokens first → API keys; sorted by last-used (oldest first) within each type. Rate-limited profiles go to the end of the queue with a cooldown period.

**Note**: Multiple API keys from the same organization share the organization-level rate limit. Rotating keys only helps if keys are from different accounts/organizations.

---

## Level 2: Gateway Rate Limiting

OpenClaw's Gateway can rate-limit incoming requests from channels and connected clients. This protects against:
- Accidental message loops
- Chatty users overwhelming the agent
- Bot spam in group channels

### Gateway-Level Rate Limits

```json5
{
  gateway: {
    rateLimiting: {
      enabled: true,
      
      // Per-sender rate limits (applies to each unique user/sender)
      perSender: {
        requestsPerMinute: 10,     // Max 10 messages per minute per sender
        requestsPerHour: 100,      // Max 100 per hour
        burstAllowance: 3,         // Allow up to 3 messages instantly before throttling
      },
      
      // Per-channel rate limits
      perChannel: {
        requestsPerMinute: 50,     // Max 50 requests/minute across all senders on a channel
      },
      
      // Global gateway rate limit
      global: {
        requestsPerMinute: 200,    // Hard cap for all incoming requests
      },
      
      // What to do when rate limited
      behavior: "drop",  // "drop" (silently discard) | "queue" (hold and replay) | "notify" (reject with message)
      notifyMessage: "You're sending messages too quickly. Please slow down.",
    },
  },
}
```

> **Confidence**: The specific `gateway.rateLimiting` config block is community-reported. The schema may differ — verify with `openclaw config schema lookup gateway.rateLimiting`.

### Per-Agent Rate Limiting

Rate limits can be set differently per agent:

```json5
{
  agents: {
    list: [
      {
        id: "public-bot",
        rateLimiting: {
          perSender: {
            requestsPerMinute: 5,   // Stricter limit for public-facing bots
          },
        },
      },
      {
        id: "main",
        rateLimiting: {
          perSender: {
            requestsPerMinute: 60,  // More generous for personal use
          },
        },
      },
    ],
  },
}
```

### Hook-Based Rate Limiting (Flexible Pattern)

For more sophisticated rate limiting (per-user plans, per-topic limits), implement via hooks:

```typescript
// Example: Tiered rate limits by user group
import { defineHookEntry } from "openclaw/plugin-sdk/hooks";

interface RateLimitState {
  timestamps: number[];
  tier: "admin" | "trusted" | "standard";
}

const state = new Map<string, RateLimitState>();

const LIMITS = {
  admin: { rpm: 60, rph: 500 },
  trusted: { rpm: 20, rph: 200 },
  standard: { rpm: 10, rph: 50 },
};

export default defineHookEntry({
  event: "message:received",
  handler: async (ctx) => {
    const sender = ctx.message.sender;
    const now = Date.now();
    
    // Determine tier (simplified — in practice, check against config/allowlist)
    const tier = ctx.config?.admins?.includes(sender)
      ? "admin"
      : ctx.config?.trusted?.includes(sender)
        ? "trusted"
        : "standard";
    
    const limits = LIMITS[tier];
    const current = state.get(sender) || { timestamps: [], tier };
    
    const inLastMinute = current.timestamps.filter((t) => now - t < 60_000).length;
    const inLastHour = current.timestamps.filter((t) => now - t < 3_600_000).length;
    
    if (inLastMinute >= limits.rpm || inLastHour >= limits.rph) {
      const resetIn = tier === "standard" ? "1 minute" : "a moment";
      return {
        block: true,
        // Optionally send a message back:
        // reply: `Rate limit reached (${tier} tier). Try again in ${resetIn}.`,
      };
    }
    
    current.timestamps.push(now);
    state.set(sender, current);
    return { block: false };
  },
});
```

---

## Level 3: Channel Rate Limits

Messaging platforms impose their own rate limits on bot messages:

### Channel Outbound Rate Limits

| Channel | Outbound Limit | Notes |
|---------|---------------|-------|
| Telegram | 30 messages/second to different chats; 1 message/second to same chat | Official API limit |
| WhatsApp (Baileys) | ~1 message/3-5s recommended | Unofficial client — too fast triggers bans |
| Slack | 1 message/second per channel | Block Kit messages count as 1 message |
| Discord | 5 messages/second per channel | Global rate limit from Discord |
| LINE | 500 messages/second (push API, paid) | Reply API: 1 reply per webhook event |
| Matrix | Varies by homeserver config | Synapse default: 50 req/5s per user |

### Handling WhatsApp Rate Limits

WhatsApp (via the Baileys library) is the most sensitive to rate limits. Sending too fast can trigger temporary or permanent bans:

```json5
{
  channels: {
    whatsapp: {
      messageDelay: 3000,          // Minimum 3 seconds between outbound messages
      typingIndicator: true,       // Show typing indicator (buys time, feels human)
      rateLimitBackoff: {
        enabled: true,
        onBan: "pause-1h",         // If account gets soft-banned: pause 1 hour
      },
    },
  },
}
```

> **Note**: WhatsApp uses the Baileys library (unofficial Web protocol). Rate limit details are community-discovered, not official API documentation. WhatsApp banning is a real risk for high-volume bots.

---

## Monitoring Rate Limits

### Log-Based Detection

```bash
# Watch for rate limit events in real time
openclaw logs --follow | grep -i "429\|rate.limit\|rate_limited\|too.many"

# Count rate limit events in the last hour
openclaw logs --since 1h | grep -c "PROVIDER_RATE_LIMITED"
```

### Status Command for Quota Visibility

```bash
openclaw status --usage
```

For providers that expose quota information, this shows:
- Anthropic: X% of monthly quota remaining
- Copilot: subscription quota
- Gemini: RPM remaining
- OpenAI Codex: context window quota

### Rate Limit Alerts via Heartbeat

```markdown
# In HEARTBEAT.md

## Rate Limit Monitor (every 10 minutes)

Check the logs for rate limit events in the last 10 minutes:
- If more than 5 PROVIDER_RATE_LIMITED events: send me a Telegram alert
  "⚠️ Rate limit alert: [N] rate-limited requests in last 10 min. Consider adding fallback model or upgrading tier."
- Otherwise: HEARTBEAT_OK
```

---

## Throttling Strategies by Use Case

### Strategy 1: Personal Use (Low Volume)

For personal single-user setups, default behavior is usually sufficient:
- Default exponential backoff handles occasional 429s
- One API key, one provider
- No gateway rate limiting needed

### Strategy 2: Shared Family/Team (Medium Volume)

```json5
{
  gateway: {
    rateLimiting: {
      enabled: true,
      perSender: { requestsPerMinute: 10 },
    },
  },
  models: {
    model: "anthropic/claude-opus-4-6",
    fallbacks: ["openai/gpt-5.4", "google/gemini-2.0-flash"],
    fallbackTriggers: { rateLimited: true },
  },
}
```

### Strategy 3: Public Bot (High Volume)

```json5
{
  gateway: {
    rateLimiting: {
      enabled: true,
      perSender: { requestsPerMinute: 3, requestsPerHour: 20 },
      global: { requestsPerMinute: 100 },
      behavior: "notify",
      notifyMessage: "I'm handling many requests right now. Please try again in a minute.",
    },
  },
  models: {
    // Route most requests to a cheaper, faster model
    model: "google/gemini-2.0-flash",
    fallbacks: ["groq/llama-3.3-70b-versatile", "ollama/llama3.1:8b"],
    fallbackTriggers: { rateLimited: true, timeout: true },
  },
}
```

### Strategy 4: Data Pipeline (Batch Processing)

For pipelines that process large batches:

```bash
#!/usr/bin/env bash
# Rate-aware batch processing

RATE_LIMIT=10   # Requests per minute
DELAY=$((60 / RATE_LIMIT))  # Seconds between requests = 6s

for file in ./records/*.json; do
  openclaw infer \
    --model "google/gemini-2.0-flash" \
    --message "$(cat "$file")" \
    --output json >> ./output.jsonl
  
  sleep "$DELAY"   # Respect rate limit
done
```

### Strategy 5: Enterprise Multi-Instance

For deployments needing high throughput with multiple gateway instances:

```bash
# Instance 1: anthropic keys
openclaw --profile enterprise-a gateway start

# Instance 2: openai keys
openclaw --profile enterprise-b gateway start

# Load balance at the application layer
```

See [production-deployment.md](production-deployment.md) for multi-instance configuration.

---

## Rate Limit Error Reference

| Error Code | Meaning | Recommended Action |
|-----------|---------|-------------------|
| `PROVIDER_RATE_LIMITED` | Provider returned 429 | Backoff + retry; trigger failover |
| `PROVIDER_QUOTA_EXCEEDED` | Daily/monthly quota exhausted | Switch to fallback model; replenish quota |
| `GATEWAY_RATE_LIMITED` | Gateway rate limit hit (sender) | Slow down client; implement backoff |
| `CHANNEL_RATE_LIMITED` | Channel platform limit hit | Add `messageDelay` in channel config |
| `AUTH_COOLDOWN` | Auth profile in cooldown | Wait for cooldown; add more auth profiles |

---

## Related Topics

- [model-routing.md](../06-models/model-routing.md) — Model failover configuration
- [multi-model-setups.md](../06-models/multi-model-setups.md) — Auth profile rotation
- [performance-tuning.md](performance-tuning.md) — Broader performance optimization
- [error-codes-reference.md](../02-error-fixes/error-codes-reference.md) — Full error code reference
- [api-client-libraries.md](../09-faq/api-client-libraries.md) — Client-side rate limit handling
- [data-pipelines.md](../08-creative-use-cases/data-pipelines.md) — Batch processing patterns
