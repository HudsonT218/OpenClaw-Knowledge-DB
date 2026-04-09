# Common Errors — Quick Reference

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/troubleshooting
- https://github.com/openclaw/openclaw/issues/21986 (Bedrock `cacheRetention: "long"` bug)
- https://github.com/openclaw/openclaw/issues/17112 (cacheRetention config)

## Overview

This is the quick-reference catalog of the most common OpenClaw errors, organized by symptom. For deep runbooks, see the specific error category files.

## Diagnostic First Steps

Always run these first — in this order:

```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

Generate a safe-to-share pasteable report:
```bash
openclaw status --all   # tokens are auto-redacted
```

---

## Error Quick Reference Table — Core Errors

| Error / Symptom | Likely Cause | Quick Fix |
|-----------------|-------------|-----------|
| `openclaw: command not found` | PATH not updated | Restart terminal; check `~/.bashrc`/`~/.zshrc` |
| Gateway not starting | Config validation failure | `openclaw doctor --fix` |
| `listen EADDRINUSE :::18789` | Port in use or stale process | `lsof -ti:18789 \| xargs kill -9`, then `openclaw gateway start` |
| "Model is not allowed" | Model not in allowlist | Add model to `agents.defaults.models` |
| "All models failed" | All providers exhausted | Check `openclaw models status`, add fallbacks |
| HTTP 429 from Anthropic | Rate limit / long-context upgrade required | Disable `context1m` or upgrade plan |
| No replies from bot | Pairing pending / allowlist mismatch | `openclaw pairing list <channel>` |
| Dashboard won't load | Gateway down or auth mismatch | `openclaw gateway status` |
| `device identity required` | Non-secure context / device auth missing | Use localhost or configure HTTPS |
| `sharp` build error | Global libvips conflict (npm install) | `SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest` |
| `drop guild message (mention required)` | Group mention gating active | Mention the bot in group, or disable `requireMention` |
| Config won't load / gateway won't boot | Invalid JSON5 or unknown config key | `openclaw doctor`, fix reported issues |
| Heartbeat keeps skipping | Quiet hours, empty HEARTBEAT.md, or tasks not due | Check `heartbeat.every` config and HEARTBEAT.md content |
| `origin not allowed` | Control UI origin not in allowedOrigins | Add origin to `gateway.controlUi.allowedOrigins` |
| Agent run stuck / won't stop | Long-running tool or hung LLM call | `/abort` in chat, or `openclaw sessions abort <id>` |
| Config changes not taking effect | Some settings require restart, not hot-reload | `openclaw gateway restart` |

---

## Amazon Bedrock-Specific Errors

Bedrock has unique error patterns because it proxies Anthropic models through AWS infrastructure. These errors look different from direct Anthropic API errors.

| Error / Symptom | Cause | Fix |
|-----------------|-------|-----|
| `Extra inputs are not permitted` (AWS) | `cacheRetention: "long"` on pre-Claude-4.5 Bedrock model | Set `cacheRetention: "short"` or upgrade to Claude 4.5+ on Bedrock; fixed in PR #47121 for OpenClaw v2026.3+ |
| `ValidationException: The model is not supported in this region` | Selected Claude model not available in your AWS region | Switch to `us-east-1` or `us-west-2`; check the Bedrock model availability matrix |
| `AccessDeniedException: User is not authorized to perform: bedrock:InvokeModel` | IAM role/user missing Bedrock invoke permission | Add `bedrock:InvokeModel` to your IAM policy |
| `ThrottlingException: Too many requests` | Bedrock inference throttle (separate from Anthropic rate limits) | Add fallback models; consider requesting quota increase in AWS console |
| `ModelNotReadyException` | Model still loading or warming up | Retry after 30–60 seconds; add retry logic via fallbacks |
| Auth failing silently on Bedrock | `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` not set or wrong region | Run `aws bedrock list-foundation-models --region us-east-1` to test credentials |
| `cacheRetention: "long"` silently downgrades | OpenClaw auto-downgrades `"long"` to `"short"` on unsupported Bedrock models | Expected behavior post-PR #47121 — no action needed |

### Bedrock Setup Checklist

```bash
# Verify AWS credentials
aws sts get-caller-identity

# Test Bedrock access
aws bedrock list-foundation-models --region us-east-1

# Verify model availability in your region
aws bedrock list-foundation-models --region us-east-1 \
  --query "modelSummaries[?modelId contains 'claude'].[modelId,inferenceTypesSupported]"
```

OpenClaw config for Bedrock:
```json5
{
  providers: {
    bedrock: {
      region: "us-east-1",   // must match where you've requested model access
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "bedrock/anthropic.claude-sonnet-4-5-v1:0",
        fallbacks: [
          "bedrock/anthropic.claude-haiku-3-5-v1:0",
          "anthropic/claude-sonnet-4-6",  // direct Anthropic fallback
        ],
      },
    },
  },
}
```

---

## Real-World Scenario Runbooks

These go beyond single-error fixes — they're end-to-end diagnostic flows for the messiest situations.

### Scenario 1: "Bot stopped responding suddenly mid-session"

The most common scenario after everything was working.

```bash
# Step 1 — Is the gateway alive?
openclaw gateway status
# If not running: openclaw gateway start

# Step 2 — Are models healthy?
openclaw models status
# Look for: rate limit cooldown, auth failure, provider outage

# Step 3 — Check recent logs for the trigger
openclaw logs | tail -100 | grep -E "error|fail|429|401"

# Step 4 — Check the channel
openclaw channels status --probe

# Step 5 — If a run is stuck
# In chat: /abort
# Or:
openclaw sessions list
openclaw sessions abort <session-id>
```

**Most common causes in order**: rate limit (429) → provider outage → session got corrupted → channel issue.

---

### Scenario 2: "Everything installed fine but nothing works"

Fresh install, gateway running, but bot doesn't respond to messages.

```bash
# Step 1 — Is the gateway actually running on the right port?
openclaw health --verbose
# Should show: target URL, config path, runtime status

# Step 2 — Is the channel actually connected?
openclaw channels status --probe
# Look for: "connected" vs "error" per channel

# Step 3 — Is the sender approved?
openclaw pairing list telegram    # or whatsapp, discord, etc.
# If there's a pending code, approve it:
openclaw pairing approve telegram <CODE>

# Step 4 — Are models configured?
openclaw models status
# Should show at least one model with auth status = ok

# Step 5 — Are there validation errors?
openclaw doctor
```

**Most common causes**: pairing not completed → channel bot token wrong → no model configured.

---

### Scenario 3: "High costs / unexpected API bill"

Agent is running more expensive models or more requests than expected.

```bash
# Step 1 — Check what model is actually being used
# In chat: /status
# Look at "Model:" field

# Step 2 — Check if fallbacks have been activated
openclaw logs | grep -i "fallback\|switching model\|trying"

# Step 3 — Check session token counts
# In chat: /status
# Look at input/output token counts

# Step 4 — Review model config
openclaw config get agents.defaults.model
```

**Typical culprit**: fallback chain escalated to an expensive model due to rate limits on cheaper primary. Fix: add more intermediate fallbacks, or set `cacheRetention: "long"` to reduce re-tokenization.

---

### Scenario 4: "Config change broke the gateway and I can't start it"

Edited the config manually and now the gateway won't start.

```bash
# Step 1 — Check what's wrong
openclaw doctor

# Step 2 — Try auto-fix
openclaw doctor --fix

# Step 3 — If auto-fix doesn't work, read the error
# Error will say which key is invalid and why
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"

# Step 4 — Common manual fixes
# a) Remove unknown keys (only $schema is allowed at root level as extra key)
# b) Fix model refs — must be in "provider/model" format
# c) Fix malformed JSON5 (trailing commas are OK; unquoted keys are OK; // comments are OK)

# Step 5 — Validate before starting
openclaw config validate

# Step 6 — Last resort: temporarily rename config to start with defaults
mv ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak
openclaw gateway start   # starts with defaults
# Then re-add your settings incrementally
```

---

### Scenario 5: "Agent sends a message to someone it shouldn't have"

Unwanted access — a stranger messaged the bot and got a response.

```bash
# Step 1 — Check current DM policy (should be "pairing", not "open")
openclaw config get channels

# Step 2 — Check who has been approved
openclaw pairing allowlist telegram   # or relevant channel

# Step 3 — Remove an unwanted approval
# Edit ~/.openclaw/credentials/<channel>-allowFrom.json
# Remove the unwanted sender's ID from the array

# Step 4 — Set DM policy to pairing to prevent recurrence
openclaw config set channels.telegram.dmPolicy pairing

# Step 5 — Restart gateway to apply
openclaw gateway restart
```

> **Prevention**: Always use `dmPolicy: "pairing"` — never `"open"`. The pairing system is the primary access control layer.

---

### Scenario 6: "Bedrock models stopped working after upgrading OpenClaw"

Provider API contract changes between OpenClaw versions and AWS Bedrock.

```bash
# Step 1 — Check current Bedrock model IDs (AWS changes these periodically)
aws bedrock list-foundation-models --region us-east-1 \
  --query "modelSummaries[?modelId contains 'claude'].[modelId]"

# Step 2 — Update your config to use current Bedrock model IDs
# Old format (may not work): bedrock/claude-sonnet-4-5
# New format (current):       bedrock/anthropic.claude-sonnet-4-5-v1:0

# Step 3 — Test the specific model
openclaw models status

# Step 4 — Verify cacheRetention
# If you have cacheRetention: "long", ensure you're on Claude 4.5+
# Pre-4.5 Bedrock models do not support "long" TTL
openclaw config get agents.defaults.params.cacheRetention
```

---

## Errors by Category — Navigation

| Category | File | Common Issues |
|----------|------|---------------|
| Installation | [installation-errors.md](installation-errors.md) | npm failures, PATH issues, `sharp` build errors |
| Runtime | [runtime-errors.md](runtime-errors.md) | Gateway won't start, port conflicts, heartbeat skipping |
| Connection | [connection-errors.md](connection-errors.md) | Bot not responding, dashboard failures, device pairing |
| Models | [model-errors.md](model-errors.md) | Rate limits, auth failures, model not allowed |
| Bedrock | (this doc, above) | IAM permissions, region errors, cache TTL rejections |

---

## The Diagnostic Command Ladder

From the official troubleshooting runbook:

```bash
# Step 1 — Quick status
openclaw status

# Step 2 — Safe shareable report
openclaw status --all

# Step 3 — Daemon and port state
openclaw gateway status

# Step 4 — Deep probes
openclaw status --deep

# Step 5 — Tail the latest log
openclaw logs --follow
# If RPC is down, fall back to:
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"

# Step 6 — Doctor (repairs)
openclaw doctor

# Step 7 — Gateway snapshot
openclaw health --json
openclaw health --verbose
```

## Related Topics
- [installation-errors.md](installation-errors.md)
- [runtime-errors.md](runtime-errors.md)
- [connection-errors.md](connection-errors.md)
- [model-errors.md](model-errors.md)
- [../05-memory-optimization/caching-strategies.md](../05-memory-optimization/caching-strategies.md) — Bedrock cacheRetention details
- [../06-models/model-comparison.md](../06-models/model-comparison.md) — Provider comparison including Bedrock
