# Pi Development Workflow

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/pi-dev.md (2026-04-07)

---

## Overview

This document covers the development workflow for the Pi integration within OpenClaw — test commands, live provider setup, interactive development tools, and state directory structure.

---

## Quality Gates

| Gate | Command | When to Use |
|------|---------|------------|
| Quick check | `pnpm check` | Initial development checkpoint |
| Build stage | `pnpm build` | When change affects build output, packaging, or lazy-loading/module boundaries |
| Comprehensive | `pnpm check && pnpm test` | Significant Pi modifications |

---

## Running Pi Tests

### Standard Test Suite

```bash
# Run focused Pi test collection via Vitest
pnpm vitest run \
  src/agents/pi-*.test.ts \
  src/agents/pi-embedded-*.test.ts \
  src/agents/pi-tools*.test.ts
```

**Coverage areas:**
- Pi core functionality
- Embedded runners
- Tool integration
- Settings
- Definition adapters
- Custom hooks

### Live Provider Testing

```bash
OPENCLAW_LIVE_TEST=1 pnpm test:live src/agents/models.profiles.live.test.ts
```

---

## Interactive Development

### Gateway Development Server

```bash
pnpm gateway:dev
```

### Direct Agent Invocation

```bash
pnpm openclaw agent --message "Hello" --thinking low
```

### Terminal User Interface

```bash
pnpm tui
```

Enables interactive debugging and exploration of agent behavior.

---

## State Directory Structure

**Default location:** `~/.openclaw`

Override with `OPENCLAW_STATE_DIR` environment variable.

| Path | Contents |
|------|---------|
| `openclaw.json` | Main configuration file |
| `agents/<agentId>/agent/auth-profiles.json` | Authentication profiles |
| `credentials/` | Provider state and channel credentials |
| `agents/<agentId>/sessions/` | Session data and transcripts |

### Reset Options

```bash
# Targeted reset (sessions only)
rm -rf ~/.openclaw/agents/<agentId>/sessions/

# Complete fresh start
rm -rf ~/.openclaw/
```

---

## Related Docs

- [macOS Developer Setup](macos-dev-setup.md) — building the macOS app from source
- [Developer Testing Guide](../03-optimal-setups/developer-testing-guide.md) — full test suite reference
- [CI Integration](../03-optimal-setups/ci-integration.md) — CI pipeline and scope detection
