# Debug Mode and Diagnostic Techniques

**Last Updated**: 2026-04-08
**Confidence**: Verified (diagnostic commands) + Community-reported (log parsing patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/help/faq
- https://github.com/openclaw/openclaw

## Overview

When OpenClaw behaves unexpectedly — wrong model responses, silent failures, channel misfires, tool errors — you need a systematic way to trace exactly what the gateway is doing. This document covers every diagnostic tool and technique available.

---

## The Diagnostic Ladder

Work through these commands in order. Start at level 1; go deeper only if the issue isn't clear yet:

```bash
# Level 1 — Quick snapshot (always start here)
openclaw status

# Level 2 — Safe shareable report (tokens auto-redacted)
openclaw status --all

# Level 3 — Daemon and port state
openclaw gateway status

# Level 4 — Deep probes (tests live connections)
openclaw status --deep

# Level 5 — Tail the live log
openclaw logs --follow

# Level 6 — Repair and validate config
openclaw doctor

# Level 7a — Gateway health snapshot (JSON)
openclaw health --json

# Level 7b — Health with config path + target URL
openclaw health --verbose
```

If the RPC socket is down and `openclaw logs --follow` fails:
```bash
# Directly tail the log file
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"
```

---

## Enabling Verbose / Debug Logging

### Method 1: Environment Variable

Set `DEBUG` before starting the gateway:

```bash
# Full debug output
DEBUG="openclaw:*" openclaw gateway start

# Just model/provider debug output
DEBUG="openclaw:model,openclaw:provider" openclaw gateway start

# Channel debugging
DEBUG="openclaw:channel:*" openclaw gateway start

# Tool execution debugging
DEBUG="openclaw:tools:*" openclaw gateway start
```

### Method 2: Log Level in Config

```json5
{
  gateway: {
    log: {
      level: "debug",   // error | warn | info | debug | trace
    },
  },
}
```

### Method 3: Per-Session Debug

In chat, type:
```
/debug    # enables debug view for current session
/verbose  # more verbose output (where supported)
```

> **Note**: Debug log levels generate large volumes of output. Use `debug` for targeted investigations; don't leave it on permanently. The `trace` level is extremely verbose and typically only useful for contributor-level debugging.

---

## Log Files and Locations

### Log File Location

```bash
# Find the most recent log file
ls -t /tmp/openclaw/openclaw-*.log | head -5

# Default log directory
ls /tmp/openclaw/

# On systems with persistent logs
ls ~/.openclaw/logs/
```

### Structured Log Streaming

```bash
# Follow all log output
openclaw logs --follow

# Filter to a specific agent
openclaw logs --agent main --follow

# Filter with grep
openclaw logs --follow | grep -i "error\|warn\|fail"

# Export logs to file
openclaw logs --export /tmp/openclaw-debug-$(date +%Y%m%d).log
```

### Log Format

OpenClaw uses structured JSON logs. Each line is a JSON object:

```json
{
  "level": "info",
  "time": "2026-04-08T14:22:31.142Z",
  "agent": "main",
  "session": "ses_abc123",
  "msg": "model response received",
  "model": "anthropic/claude-sonnet-4-6",
  "tokens": {"input": 1204, "output": 312},
  "latencyMs": 1847
}
```

Useful fields to grep for:
```bash
# All errors
openclaw logs --follow | grep '"level":"error"'

# All model calls (see latency and token counts)
openclaw logs --follow | grep '"model":'

# Tool executions
openclaw logs --follow | grep '"tool":'

# Skill loading events
openclaw logs --follow | grep '"skill":'

# Pairing events
openclaw logs --follow | grep -i '"pair"'
```

---

## Inspecting Running State

### Gateway and Agent Status

```bash
# Full status with all agents
openclaw status --all

# Inspect a specific agent
openclaw agent inspect main
openclaw agent inspect work

# Current model + auth status
openclaw models status

# Channel connection status
openclaw channels status
openclaw channels status --probe   # actively tests connectivity
```

### Session State

```bash
# List all active sessions
openclaw sessions list

# Get details on a specific session
openclaw sessions show <session-id>

# Session token counts (find large sessions)
openclaw sessions stats

# Session history (recent messages)
openclaw sessions history <session-id>
```

### Skill State

```bash
# List all loaded skills
openclaw skills list

# Show details of a specific skill
openclaw skills show <skill-name>

# Show which skills are active for an agent
openclaw agent inspect <agent-id> | grep -A 10 "skills"
```

### Tool State

```bash
# List available tools
openclaw tools list

# Check if a specific tool is enabled
openclaw tools list | grep exec
```

---

## Testing Individual Components

### Test Model Connectivity

```bash
# Test a specific model (sends a short test message)
openclaw models test anthropic/claude-sonnet-4-6
openclaw models test groq/llama-3.3-70b-versatile
openclaw models test ollama/llama3.2

# Test all configured models
openclaw models test --all
```

### Test Channel Connectivity

```bash
# Test a specific channel
openclaw channels test telegram
openclaw channels test discord

# Probe all channels for connectivity
openclaw channels status --probe
```

### Test Skill Loading

```bash
# Dry-run skill loading (checks for syntax errors without sending to model)
openclaw skills validate ~/.openclaw/skills/my-skill/SKILL.md

# Check skill token cost
openclaw skills show my-skill --tokens
```

### Send a Test Message via CLI

```bash
# Send a message to an agent and see the response in terminal
openclaw agent send --agent main "Hello, can you confirm you are working?"

# Send with a specific model
openclaw agent send --agent main --model groq/llama-3.3-70b-versatile "Quick test"
```

---

## Config Debugging

### Validate Config

```bash
# Check for syntax errors and schema violations
openclaw config validate

# See the fully merged config (defaults + agent overrides applied)
openclaw config show --merged

# Trace where a specific value comes from
openclaw config trace agents.defaults.model.primary
openclaw config trace channels.telegram.dmPolicy

# Schema lookup for any config key
openclaw config schema lookup agents.defaults.heartbeat
openclaw config schema lookup channels.telegram
```

### Check What's Running

```bash
# See which config file is loaded
openclaw gateway status --config

# Compare running config to file
openclaw config show --running   # what the daemon is using
openclaw config show             # what's on disk
```

### Dry-Run Config Changes

```bash
# Preview what would change
openclaw config set --dry-run agents.defaults.model.primary "openai/gpt-5.4"
```

---

## Auth and Credential Debugging

```bash
# Check all auth profile status
openclaw auth list

# Test a specific auth profile
openclaw auth test anthropic:default

# Check cooldowns
openclaw auth cooldowns

# Clear a specific cooldown
openclaw auth cooldowns clear anthropic:default

# Re-validate all credentials
openclaw auth validate --all
```

---

## Debugging Specific Problem Types

### Problem: Agent not replying at all

```bash
# 1. Is gateway running?
openclaw gateway status

# 2. Is the channel connected?
openclaw channels status telegram
openclaw channels status --probe

# 3. Check for pending pairing
openclaw pairing list telegram

# 4. Check logs for incoming message receipt
openclaw logs --follow | grep -i "receive\|incoming\|telegram"
```

### Problem: Wrong model being used

```bash
# 1. Check current model config
openclaw config trace agents.defaults.model.primary

# 2. Check cooldown status (may have failed over)
openclaw auth cooldowns
openclaw models status

# 3. Check session-pinned model
openclaw sessions show <session-id>
```

### Problem: Tool call failing silently

```bash
# 1. Enable debug logging
DEBUG="openclaw:tools:*" openclaw gateway restart

# 2. Send a message that triggers the tool

# 3. Watch for tool error in logs
openclaw logs --follow | grep -i '"tool"\|"error"\|"exec"'

# 4. Test the tool directly (where supported)
openclaw tools test exec --args '{"command": "echo hello"}'
```

### Problem: Skill not activating

```bash
# 1. Verify skill is loaded
openclaw skills list | grep <skill-name>

# 2. Check skill syntax
openclaw skills validate ~/.openclaw/skills/<skill-name>/SKILL.md

# 3. Check if skill is in scope for the agent
openclaw agent inspect main | grep -A 20 "skills"

# 4. Test with a message that closely matches "When to use"
openclaw agent send --agent main "exact trigger phrase from SKILL.md"

# 5. Enable debug to see system prompt construction
DEBUG="openclaw:prompt" openclaw gateway restart
openclaw logs --follow | grep '"prompt"\|"skill"'
```

### Problem: Session history not being used

```bash
# 1. Check session is active and has history
openclaw sessions list
openclaw sessions stats
openclaw sessions history <session-id>

# 2. Check if compaction removed context
openclaw sessions show <session-id>

# 3. Verify cross-agent memory if using QMD
openclaw config trace agents.defaults.memory
```

---

## Doctor: The Auto-Repair Tool

`openclaw doctor` is the primary self-healing command. Run it when things are broken:

```bash
openclaw doctor
```

It checks and repairs:
- Config file syntax and schema validity
- Missing directories
- Credential file permissions
- Gateway process state
- Node.js version compatibility
- Port availability
- Workspace directory structure
- Skill file validity

**Run doctor after**:
- Any manual config edit
- An upgrade
- Any unexpected gateway crash
- After restoring from backup

---

## Sharing Diagnostic Output (Bug Reports)

When filing an issue at https://github.com/openclaw/openclaw/issues, always include:

```bash
# Safe output — tokens are auto-redacted
openclaw status --all
openclaw --version
openclaw doctor 2>&1
```

The `--all` flag ensures all sensitive values are redacted before you share.

---

## Related Topics

- [runtime-errors.md](runtime-errors.md) — Specific runtime error fixes
- [performance-errors.md](performance-errors.md) — Performance diagnostics
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — Quick FAQ
- [../03-optimal-setups/gateway-administration.md](../03-optimal-setups/gateway-administration.md) — Gateway admin CLI
- [../10-tips-and-tricks/power-user-tips.md](../10-tips-and-tricks/power-user-tips.md) — Power user tips
