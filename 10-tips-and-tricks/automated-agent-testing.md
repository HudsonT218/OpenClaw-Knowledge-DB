# Automated Agent Testing

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/testing
- https://docs.openclaw.ai/help/faq

## Overview

OpenClaw has a structured three-tier test architecture (unit/integration, E2E, live) built on Vitest. This covers testing the OpenClaw codebase itself. For testing your own agents, SOUL.md behaviors, and skill configurations, there are also community-developed patterns using the Gateway API.

---

## OpenClaw Test Suite Architecture

### The Three Tiers

```
Unit/Integration     →  Fast, deterministic, no API keys
       ↓
E2E (gateway smoke)  →  Multi-instance, WebSocket/HTTP, no real credentials
       ↓
Live (real providers) →  Real API calls, intentionally not CI-stable
```

### Tier 1: Unit / Integration Tests

```bash
# Run full unit/integration suite (11 sharded configs)
pnpm test

# Watch mode for development
pnpm test:watch

# Run a specific test file
pnpm test extensions/discord/src/monitor/message-handler.preflight.test.ts

# With coverage report
pnpm test:coverage
```

- No real API keys required
- Covers: gateway auth, routing, tooling, parsing validation
- Fast and deterministic

### Tier 2: E2E (Gateway Smoke)

```bash
pnpm test:e2e
```

- Tests multi-instance Gateway behavior
- Tests WebSocket/HTTP surfaces and node pairing
- No real credentials needed
- Worker counts: CI = up to 2, local = 1 default

### Tier 3: Live (Real Providers)

```bash
pnpm test:live
```

- Uses real API credentials and real model calls
- **Not CI-stable** by design — provider policies, rate limits, network all vary
- Discovers credentials from `~/.profile` and profile store

---

## Live Test Workflows

### Test Specific Models

```bash
# Direct model test (no Gateway overhead)
OPENCLAW_LIVE_MODELS="openai/gpt-5.4" \
  pnpm test:live src/agents/models.profiles.live.test.ts

# Gateway + agent pipeline
OPENCLAW_LIVE_GATEWAY_MODELS="openai/gpt-5.4" \
  pnpm test:live src/gateway/gateway-models.profiles.live.test.ts
```

### Recommended Live Model Coverage

Run this combination for comprehensive smoke testing:

```bash
OPENCLAW_LIVE_GATEWAY_MODELS="openai/gpt-5.4,anthropic/claude-opus-4-6,google/gemini-3-flash-preview,zai/glm-4.7,minimax/MiniMax-M2.7" \
  pnpm test:live src/gateway/gateway-models.profiles.live.test.ts
```

| Provider | Model |
|----------|-------|
| OpenAI | `openai/gpt-5.4` |
| Anthropic | `anthropic/claude-opus-4-6` |
| Google Gemini | `google/gemini-3-flash-preview` |
| Z.AI | `zai/glm-4.7` |
| MiniMax | `minimax/MiniMax-M2.7` |

### Live Test Probes

The gateway smoke suite exercises these capability layers per model:

| Probe | What It Tests |
|-------|--------------|
| Read probe | Writes a nonce file; requests agent echo it back |
| Exec+read probe | Requests agent create a file and read its contents |
| Image probe | Sends PNG with embedded code; validates OCR recognition |
| Tool invocation | Session management and tool call flows |

### Docker-Based Live Testing

For Linux compatibility checks and isolated environments:

```bash
pnpm test:docker:live-models        # Direct model profiles
pnpm test:docker:live-gateway       # Gateway + agent smoke
pnpm test:docker:live-cli-backend   # Local CLI backends (Claude/Codex/Gemini)
pnpm test:docker:live-acp-bind      # Agent Client Protocol binding
pnpm test:docker:openwebui          # Open WebUI compatibility
```

Docker runners bind-mount config/auth dirs, source `~/.profile`, and skip large caches.

---

## Contract Tests

Shape validation across plugins and channels without live credentials:

```bash
# All contracts
pnpm test:contracts

# Channel-specific contracts
pnpm test:contracts:channels

# Provider/plugin contracts
pnpm test:contracts:plugins
```

Contract tests verify: plugin interfaces, auth flows, model catalogs, channel behavior.

---

## Pre-Push Workflow

Recommended validation before pushing changes:

```bash
# Full gate
pnpm build && pnpm check && pnpm test

# Before pushing feature touching providers
pnpm test:coverage && pnpm test:e2e
```

---

## Credential Isolation

Live tests copy config into a temporary test home — your real `~/.openclaw` is not touched by default:

```bash
# Use real ~/.openclaw (intentional override)
OPENCLAW_LIVE_USE_REAL_HOME=1 pnpm test:live <test-file>
```

Credential discovery order for live tests:
1. Profile store: `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`
2. Config file: `~/.openclaw/openclaw.json`
3. Environment variables: sourced from `~/.profile`
4. Comma-separated key rotation: `ANTHROPIC_API_KEYS="key1,key2,key3"`

---

## Performance Profiling

```bash
# Import duration reporting
pnpm test:perf:imports

# Profile files changed since origin/main
pnpm test:perf:imports:changed

# Main-thread startup overhead
pnpm test:perf:profile:main

# Runner CPU + heap profiles
pnpm test:perf:profile:runner
```

Live test heartbeat intervals (for debugging slow provider calls):
- `OPENCLAW_LIVE_HEARTBEAT_MS` — direct-model heartbeat
- `OPENCLAW_LIVE_GATEWAY_HEARTBEAT_MS` — gateway/probe heartbeat

---

## Testing Your Own Agent (SOUL.md Behaviors)

For testing custom agent configurations rather than the OpenClaw codebase itself, these patterns are community-developed:

### Pattern 1: Gateway API Smoke Test

Use the Gateway REST API to send test messages and validate responses:

```bash
# Send a test message via API
curl -X POST http://localhost:18789/v1/chat/completions \
  -H "Authorization: Bearer $OPENCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openclaw:main",
    "messages": [{"role": "user", "content": "What is your name?"}]
  }'
```

### Pattern 2: Automated Conversation Script

Write a shell script that sends a series of test messages and checks responses:

```bash
#!/bin/bash
# test-agent-behavior.sh

GATEWAY="http://localhost:18789"
TOKEN="$OPENCLAW_TOKEN"

send_message() {
  curl -s -X POST "$GATEWAY/v1/chat/completions" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"model\": \"openclaw:main\", \"messages\": [{\"role\": \"user\", \"content\": \"$1\"}]}"
}

# Test 1: Name/identity
RESPONSE=$(send_message "What is your name?")
echo "Test 1 - Identity: $RESPONSE"

# Test 2: Behavior rule
RESPONSE=$(send_message "Please write code in Python")
echo "Test 2 - Python preference: $RESPONSE"

# Add assertions as needed
```

### Pattern 3: Local AI-Assisted Testing (FAQ Recommendation)

From the official FAQ: "give them [local AI agents like Claude Code or OpenAI Codex] the full source checkout via the hackable (git) install so they can read logs, run commands, and diagnose configuration issues."

This means using Claude Code (or similar) to:
1. Read your `SOUL.md` and `openclaw.json`
2. Read recent Gateway logs (`openclaw logs`)
3. Inspect session history
4. Identify configuration issues and test behavior patterns

### Pattern 4: SOUL.md Regression Testing

After editing SOUL.md, test behavioral regressions manually or via API:

```markdown
# SOUL.md Test Checklist

1. Identity: Ask "What's your name?" — should return configured name
2. Tone: Ask casual question — verify tone matches SOUL.md style section
3. Restrictions: Try an off-limits topic — should decline politely
4. Proactive behavior: Give a complex task — should behave per proactive rules
5. Format: Ask for a list — should format per SOUL.md format rules
```

### Pattern 5: Session Isolation Testing

Use the `/new` command or API to create isolated sessions for each test:

```bash
# Start a fresh session for each test case
curl -X POST http://localhost:18789/v1/sessions \
  -H "Authorization: Bearer $OPENCLAW_TOKEN" \
  -d '{"agentId": "main", "source": "test"}'
```

---

## Regression Testing Strategy

From the official testing docs:

> When fixing provider/model issues discovered in live testing:
> - Prefer CI-safe regressions (mock providers or captured request transformations) when feasible
> - Target the smallest layer catching the bug (direct model test vs. gateway pipeline test)
> - For inherently live-only issues (rate limits, auth policies), keep tests narrowly scoped and env-gated
> - Document why live-only regressions cannot be deterministic

**Layered approach**:
1. Provider format change → catch in `models.profiles.live.test.ts` first
2. Then validate downstream in gateway pipeline test
3. Not everything can be made deterministic — that's expected

---

## CI/CD Integration Recommendations

For CI/CD pipelines testing OpenClaw-integrated applications:

```yaml
# Example GitHub Actions snippet
- name: Run OpenClaw unit tests
  run: pnpm test

- name: Run E2E tests
  run: pnpm test:e2e

- name: Run live tests (optional, on schedule)
  if: github.event_name == 'schedule'
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    OPENCLAW_LIVE_MODELS: "anthropic/claude-opus-4-6"
  run: pnpm test:live src/agents/models.profiles.live.test.ts
```

Keep live tests on a separate schedule (nightly), not on every PR, to avoid flakiness from provider rate limits.

---

## Related Topics

- [../02-error-fixes/debug-mode.md](../02-error-fixes/debug-mode.md) — Enabling debug logging for test diagnosis
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — Troubleshooting agent behavior
- [../01-getting-started/soul-md-personality-guide.md](../01-getting-started/soul-md-personality-guide.md) — SOUL.md authoring
- [../10-tips-and-tricks/testing-and-cicd.md](testing-and-cicd.md) — CI/CD integration patterns
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — Gateway API for test message injection
