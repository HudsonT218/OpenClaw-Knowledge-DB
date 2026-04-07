# Model Failover & Auth Rotation

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/model-failover.md

---

## Overview

OpenClaw implements a two-stage failure recovery system: auth-profile rotation within the current provider, followed by model fallback to candidates in `agents.defaults.model.fallbacks`. The runtime evaluates candidates sequentially — current session model → configured fallbacks → primary model (if override-initiated).

---

## Runtime Flow

1. Resolve active session model and auth-profile preference
2. Build model candidate chain
3. Attempt current provider with auth-profile rotation/cooldown rules
4. On failover-worthy errors, advance to next model candidate
5. Persist selected fallback override before retry (prevents race conditions)
6. Roll back only fallback-owned override fields on failure
7. Throw `FallbackSummaryError` with per-attempt details if all candidates fail

**Persisted override fields**: `providerOverride`, `modelOverride`, `authProfileOverride`, `authProfileOverrideSource`, `authProfileOverrideCompactionCount`

---

## Auth Profile Rotation

### Profile ID Format

- `provider:default` — single API key profile
- `provider:<email>` — OAuth account (e.g., `anthropic:alice@example.com`)

### Rotation Order Priority

1. Explicit config: `auth.order[provider]`
2. Configured profiles: `auth.profiles` filtered by provider
3. Stored profiles: `auth-profiles.json` entries

Default round-robin uses OAuth before API keys, then `usageStats.lastUsed` (oldest first). Cooldown/disabled profiles move to end by soonest expiry.

### Session Stickiness

Profiles pin per-session for cache optimization until session reset, compaction, or profile cooldown. Manual selection via `/model …@<profileId>` creates a user override (locked until new session). Auto-pinned profiles are preferences — OpenClaw rotates on rate limits but respects user pins.

---

## Cooldowns

### Triggering Errors

Auth failures, rate limits, timeouts resembling rate-limiting (including provider-specific messages like "Too many concurrent requests," "ThrottlingException," "quota limit exceeded"), and format/invalid-request errors all trigger cooldowns.

### Exponential Backoff Schedule

| Attempt | Cooldown Duration |
|---------|-------------------|
| 1st     | 1 minute          |
| 2nd     | 5 minutes         |
| 3rd     | 25 minutes        |
| 4th+    | 1 hour (cap)      |

### State Storage (`auth-state.json`)

```json
{
  "usageStats": {
    "provider:profile": {
      "lastUsed": 1736160000000,
      "cooldownUntil": 1736160600000,
      "errorCount": 2
    }
  }
}
```

Located at: `~/.openclaw/agents/<agentId>/agent/auth-state.json`

### Model-Scoped Rate Limits

OpenClaw records `cooldownModel` per failure, allowing sibling models on the same provider to retry when the cooldown targets a different model.

---

## Billing Disables

Billing failures (insufficient credits, balance too low) trigger failover with longer backoffs:

| Setting | Default |
|---------|---------|
| Initial backoff | 5 hours |
| Growth | Doubles per failure |
| Cap | 24 hours |
| Reset | If no failure in 24 hours (configurable) |

```json
{
  "usageStats": {
    "provider:profile": {
      "disabledUntil": 1736178000000,
      "disabledReason": "billing"
    }
  }
}
```

Temporary usage-window limits (weekly/daily resets, org spend limits) are classified as rate-limit, not billing disable.

---

## Fallback Eligibility

**Advances on**: auth failures, rate limits, overloaded/provider-busy errors, timeout-shaped failures, billing disables, `LiveSessionModelSwitchError`, unrecognized errors with remaining candidates.

**Does NOT advance on**: explicit aborts, context overflow errors (`request_too_large`, token-limit messages), final unknown errors without candidates.

---

## Candidate Chain Rules

- Requested model is always first
- Explicit configured fallbacks are deduplicated, not filtered by allowlist
- Same-provider runs preserve full configured chain
- Different-provider runs skip unrelated fallbacks unless override-initiated
- Override-initiated runs append configured primary at chain end

---

## Configuration Reference

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: [
          "openai/gpt-4.1",
          "google/gemini-2.5-pro"
        ]
      }
    }
  },
  auth: {
    order: {
      anthropic: ["anthropic:work@example.com", "anthropic:personal@example.com"]
    },
    cooldowns: {
      billingBackoffHours: 5,
      billingMaxHours: 24,
      failureWindowHours: 24,
      overloadedProfileRotations: 2,
      overloadedBackoffMs: 500,
      rateLimitedProfileRotations: 1
    }
  }
}
```

---

## Live Model Switching

User-driven changes (`/model`, `session_status(model=...)`, `sessions.patch`) mark a pending live switch. System-driven changes (fallback, heartbeat, compaction) do not mark live switches.

Before fallback retry, persisted override fields prevent race conditions. Failure rollback targets only override fields matching the failed candidate.

---

## Credential Storage

| File | Contents |
|------|----------|
| `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` | API keys and OAuth tokens |
| `~/.openclaw/agents/<agentId>/agent/auth-state.json` | Cooldown/usage tracking |
| `~/.openclaw/credentials/oauth.json` | Legacy OAuth (deprecated) |
