# Known GitHub Issues and Community Pain Points

**Last Updated**: 2026-04-08 (Cycle 3)
**Confidence**: Verified (GitHub issue numbers confirmed) + Community-reported (workarounds)
**Sources**:
- https://github.com/openclaw/openclaw/issues
- https://github.com/openclaw/openclaw/issues/52549 (Silent Failures)
- https://github.com/openclaw/openclaw/issues/34810 (Filesystem tools loss)
- https://github.com/openclaw/openclaw/issues/40931 (Plugin instability)
- https://github.com/openclaw/openclaw/issues/61733 (Gateway crash v2026.4.5)
- https://github.com/openclaw/openclaw/issues/43946 (Ollama cold-start timeout)
- https://github.com/openclaw/openclaw/issues/35957 (Config migration)
- https://www.betterclaw.io/blog/openclaw-not-working

## Overview

OpenClaw has 7,900+ open GitHub issues as of April 2026. This document catalogues the most impactful and frequently encountered issues, their root causes, and current workarounds. Issues are organized by component.

---

## Issue Categories at a Glance

| Component | High-Impact Issues |
|-----------|-------------------|
| Tool permissions | #34810 — filesystem tools lost after update |
| Silent failures | #52549 — success responses that aren't |
| Plugin system | #40931 — gateway unresponsive after plugin install |
| Gateway stability | #61733 — crash in v2026.4.5 |
| Ollama integration | #43946, #41871 — cold-start timeouts and model discovery |
| Config migration | #35957 — key renames not handled by doctor |

---

## Issue #34810: Filesystem Tools Lost After Update

**Status**: Closed — fix merged in PR #34949
**Severity**: High (common post-update regression)

**Symptom**: Agent reports it has no access to exec/read/write tools. Messages like:
```
I don't have access to execution tools (exec/write)
```
The agent works as a chatbot but cannot create files or run commands.

**Root Cause**: v2026.3.2 changed the default `tools.profile` from `"coding"` to `"messaging"` for new and updated installs. The `messaging` profile excludes all filesystem operations.

**Fix**:
```bash
# Verify the problem
openclaw config get tools
# Look for: "profile": "messaging"

# Fix
openclaw config set tools.profile "coding"
openclaw gateway restart
```

Or edit `~/.openclaw/openclaw.json` directly:
```json5
{
  tools: {
    profile: "coding",
  },
}
```

**Prevention**: After any major update, run `openclaw config get tools` to verify the profile hasn't been reset.

---

## Issue #52549: The Silent Failures Problem

**Status**: Open — systemic architectural issue
**Severity**: High (affects monitoring reliability)

**Description**: A class of failures where the system confirms completion but the operation did not actually execute. Documented by the community as: "Success responses that aren't."

**Documented failure modes**:

| Component | Failure | Issue/PR |
|-----------|---------|---------|
| Token handling | Zero usage reported on successful call | PR #51673 |
| Security templates | Vulnerability mitigation silently skipped | PR #52529 |
| API auth | HTTP 401 returned for valid credentials | Issue #51452 |
| Tool execution | XML tool calls processed incorrectly | PR #51514 |
| WebSocket | Reconnection fails silently | PR #29410 |

**Root cause**: No standardized mechanism for detecting silent failures across subsystems. Each component assumes "running means succeeding."

**Workarounds**:
- Use `openclaw logs --follow` during operations to spot anomalies
- For cron jobs: add a verification step that checks the result was actually written/acted upon
- Enable `heartbeat` monitoring to detect when expected outputs stop appearing
- Use `isolatedSession: true` for critical heartbeat runs to avoid state contamination

**Status as of April 2026**: Individual PRs address symptoms. No systemic fix merged yet. Follow issue #52549 for updates.

---

## Issues #43946, #41871, #30305: Ollama Timeout and Discovery Failures

**Status**: Multiple open issues — ongoing
**Severity**: Medium-High (affects all local-model users)

**Three distinct Ollama issues:**

### A. Cold-Start Timeout

First request after model load takes 13–46 seconds. Default LLM timeout is too short, causing fallback to the next provider chain without warning.

**Fix**: Increase the request timeout for Ollama:
```json5
{
  providers: {
    ollama: {
      baseUrl: "http://localhost:11434",
      requestTimeout: 120000,   // 120 seconds — adjust per model size
    },
  },
}
```

Pre-load the model before starting OpenClaw:
```bash
ollama run llama3.2 "hello"   # warm up the model
openclaw gateway start
```

### B. Timeout-Triggered Cooldown

When an Ollama request times out, OpenClaw enters provider cooldown as if it were an API rate limit. Subsequent requests won't reach Ollama until cooldown expires.

**Fix**: Clear the cooldown manually:
```bash
# Edit auth profiles to remove usage stats
# File: ~/.openclaw/agents/main/agent/auth-profiles.json
# Delete the "usageStats" section
openclaw gateway restart
```

### C. Model Discovery Failure (v2026.4.2, Issue #61017)

Models configured correctly do not appear in `openclaw models list` or `/models`. Models respond fine when called directly via curl.

**Workaround**:
- Ensure Ollama is running before starting OpenClaw (`ollama serve`)
- On Docker: set `OLLAMA_HOST=http://host.docker.internal:11434`
- Set `OLLAMA_DISABLE_STREAMING=true` if tool calling is broken

### D. Streaming Bug Breaking Tool Calling

All Ollama models fail with tool calls due to a streaming protocol bug.

**Fix**:
```bash
export OLLAMA_DISABLE_STREAMING=true
```

Or in config:
```json5
{
  providers: {
    ollama: {
      streaming: false,
    },
  },
}
```

---

## Issue #40931: Gateway Unresponsive After Plugin Install

**Status**: Open
**Severity**: Medium

**Symptom**: After installing or updating plugins, the gateway becomes unresponsive. Running `openclaw doctor --fix` temporarily restores it, but the problem recurs.

**Root causes**:
- Plugin ID mismatches between manifest and registered ID
- Async registration warnings causing race conditions at startup
- Invalid plugin config keys rejected by strict schema validation

**Diagnostic steps**:
```bash
# Check gateway logs for plugin errors
openclaw logs --tail 50 | grep -i "plugin"

# List installed plugins
openclaw plugins list

# Remove a suspect plugin
openclaw plugins remove <plugin-id>

# Validate config after plugin changes
openclaw config validate
```

**Fix**:
1. Remove the problematic plugin
2. Check the plugin's manifest for ID mismatches
3. Verify the plugin uses `registerHttpRoute()` not the deprecated `registerHttpHandler()`
4. Reinstall the plugin

---

## Issue #61733: Gateway Crash in v2026.4.5

**Status**: Resolved in patch release
**Severity**: High (gateway crash within 10 minutes of start)

**Error**:
```
Unhandled Promise Rejection: Agent listener invoked outside active run
```

**Cause**: A race condition in agent listener registration introduced in v2026.4.5.

**Fix**: Upgrade to v2026.4.6 or later (patch release). If you cannot upgrade immediately, downgrade:
```bash
npm install -g openclaw@2026.4.4
openclaw gateway restart
```

---

## Issue #35957: Config Migration Failure (v2026.3.2 → v2026.3.3)

**Status**: Closed — resolved in v2026.3.4
**Severity**: Medium (gateway startup failure after upgrade)

**Symptom**: After upgrading from v2026.3.2 to v2026.3.3, gateway fails to start with errors about invalid keys: `autoApproveDevices`, `requirePairing`.

**Root cause**: v2026.3.3 renamed these config keys, but `openclaw doctor --fix` did not handle the renames automatically.

**Manual fix**:
```json5
// Remove or rename these keys in openclaw.json:
// autoApproveDevices  →  remove or check new name in release notes
// requirePairing      →  check new config path

// Also: TTS provider config moved from top-level to providers block
// talk: { voiceId, apiKey }  →  providers.tts.voiceId / providers.tts.apiKey
```

---

## Issue #32828: False "API Rate Limit Reached"

**Status**: Open — intermittent
**Severity**: Medium

**Symptom**: All models report `API rate limit reached` despite APIs being fully functional (verified via direct curl).

**Root cause**: A stale usage stats entry in the auth profiles JSON causes OpenClaw to believe a provider is in cooldown when it is not.

**Fix**:
```bash
# Clear all usage stats
cat ~/.openclaw/agents/main/agent/auth-profiles.json \
  | jq 'del(.[] | .usageStats)' \
  > /tmp/auth-profiles-clean.json
cp /tmp/auth-profiles-clean.json ~/.openclaw/agents/main/agent/auth-profiles.json
openclaw gateway restart
```

Or wipe and re-onboard the affected provider:
```bash
openclaw onboard --provider anthropic --reset
```

---

## npm Install Issue: Missing `@buape/carbon` (v2026.4.5)

**Status**: Resolved in v2026.4.6
**Severity**: High (CLI fails to start)

**Symptom**: After `npm install -g openclaw@2026.4.5`, the CLI fails on startup with a missing module error for `@buape/carbon`.

**Fix**:
```bash
npm install -g @buape/carbon
# Or upgrade to v2026.4.6+
npm install -g openclaw@latest
```

---

## General Debugging Checklist

When something breaks after an update:

```bash
# 1. Check version
openclaw --version

# 2. Validate config
openclaw config validate
openclaw doctor

# 3. Check tool profile
openclaw config get tools

# 4. Check gateway logs
openclaw logs --tail 100

# 5. Check agent status
openclaw status

# 6. Try full reset if all else fails
openclaw gateway stop
openclaw gateway start
```

---

## Where to Report Issues

- GitHub Issues: https://github.com/openclaw/openclaw/issues
- Discord #bugs channel: https://discord.gg/clawd
- Check existing issues before opening new ones — many have 100+ duplicates

---

## Related Topics

- [runtime-errors.md](runtime-errors.md) — General runtime error reference
- [common-errors.md](common-errors.md) — Frequently encountered errors
- [../01-getting-started/migration-guide.md](../01-getting-started/migration-guide.md) — Breaking changes by version
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — FAQ-format troubleshooting
