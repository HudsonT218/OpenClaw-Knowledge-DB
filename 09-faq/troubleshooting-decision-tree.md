# Troubleshooting Decision Tree

**Last Updated**: 2026-04-08
**Confidence**: Verified (diagnostic commands, error codes) + Community-reported (resolution patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/error-codes
- https://docs.openclaw.ai/help/faq
- https://github.com/openclaw/openclaw/issues
- https://discord.gg/clawd (community troubleshooting patterns)

## Overview

This is the master diagnostic guide for OpenClaw issues. Follow the decision tree from the top — most issues are resolved within the first two levels. For specific error codes, jump directly to the relevant section.

**Quick diagnostic command** (always start here):
```bash
openclaw doctor
```

`openclaw doctor` auto-detects the most common problems and suggests fixes. If it doesn't resolve your issue, continue with this guide.

---

## Level 1: Is OpenClaw Running?

```
openclaw status
```

**If command not found** → Go to [Installation Issues](#installation-issues)

**If "gateway not running"** or connection refused:
```bash
openclaw gateway start
# or
openclaw gateway restart
```

If the gateway fails to start → Go to [Gateway Won't Start](#gateway-wont-start)

**If "gateway running"** → Go to Level 2.

---

## Level 2: Can You Reach the Gateway?

```bash
curl -s http://localhost:18789/health | jq .
```

Expected output:
```json
{"status": "ok", "version": "..."}
```

**If connection refused on localhost**:
- Check port: `openclaw config get gateway.port` (default: 18789)
- Check if another process uses the port: `lsof -i :18789`
- Try: `openclaw gateway restart`

**If you can reach it locally but not from another device**:
→ Go to [Remote Access Issues](#remote-access-issues)

**If `/health` returns 401**:
→ Gateway password is set; your client needs to authenticate
→ Go to [Authentication Issues](#authentication-issues)

**If `/health` returns OK** → Go to Level 3.

---

## Level 3: What's the Symptom?

| Symptom | Jump To |
|---------|---------|
| No response to messages at all | [Message Not Received](#message-not-received) |
| Slow or timeout responses | [Slow Responses](#slow-responses) |
| Model error / "Failed to get response" | [Model Errors](#model-errors) |
| Channel not connecting (Telegram/Discord/etc) | [Channel Connection Errors](#channel-connection-errors) |
| Gateway keeps crashing / restarting | [Gateway Instability](#gateway-instability) |
| Skills not working | [Skill Issues](#skill-issues) |
| Memory / context problems | [Memory and Context Issues](#memory-and-context-issues) |
| Config changes not taking effect | [Configuration Issues](#configuration-issues) |
| High CPU / RAM usage | [Resource Usage Issues](#resource-usage-issues) |
| Error code in logs | [Error Code Reference](#error-code-quick-reference) |

---

## Installation Issues

**Symptom**: `openclaw: command not found`

```bash
# Check if installed
which openclaw
ls ~/.local/bin/openclaw

# Try direct path
~/.local/bin/openclaw --version

# If not in PATH, add it:
export PATH="$HOME/.local/bin:$PATH"
# Add to ~/.zshrc or ~/.bashrc for persistence
```

**Re-install if needed**:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Node.js version issues** (OpenClaw requires Node 18+):
```bash
node --version     # must be 18+
# If using nvm:
nvm install 20
nvm use 20
npm install -g openclaw
```

**Permissions errors during install**:
```bash
# Never use sudo with the OpenClaw install script
# If you did, fix permissions:
sudo chown -R $(whoami) ~/.openclaw
sudo chown -R $(whoami) ~/.local/bin/openclaw
```

---

## Gateway Won't Start

**Step 1**: Check error output directly:
```bash
openclaw gateway start 2>&1 | head -50
```

**Step 2**: Check port conflicts:
```bash
lsof -i :18789
# If something else is on port 18789, change OpenClaw's port:
openclaw config set gateway.port 18790
```

**Step 3**: Check config validity:
```bash
openclaw config validate
# If invalid: openclaw config edit to find and fix the problem
```

**Step 4**: Check for corrupted state:
```bash
openclaw doctor --fix
```

**Step 5**: Nuclear option — reset gateway state (keeps your config and workspace):
```bash
openclaw gateway stop
rm -f ~/.openclaw/gateway.pid
rm -f ~/.openclaw/state/gateway.lock
openclaw gateway start
```

**Common gateway startup errors**:

| Error | Cause | Fix |
|-------|-------|-----|
| `EADDRINUSE :18789` | Port in use | Change port or kill the process using it |
| `Config parse error` | Invalid JSON5 in openclaw.json | `openclaw config validate` to find the error |
| `Cannot find module` | Corrupted installation | Reinstall: `npm install -g openclaw` |
| `EACCES: permission denied` | Wrong file permissions | `chmod 700 ~/.openclaw; chmod 600 ~/.openclaw/openclaw.json` |

---

## Authentication Issues

**Symptom**: 401 errors, "pairing required", device not connecting

**Check your pairing status**:
```bash
openclaw nodes status
openclaw status --verbose
```

**Re-pair your device**:
```bash
openclaw onboard
```

**If using gateway password** (`OPENCLAW_GATEWAY_PASSWORD` or `gateway.auth.password`):
```bash
# Check if password auth is active
openclaw config get gateway.auth

# Verify your client is sending the password
# In Control UI: Settings > Gateway URL — include password in URL if needed
```

**AUTH_TOKEN_MISSING / AUTH_TOKEN_MISMATCH errors**:
```bash
# Generate a fresh gateway token
openclaw doctor --generate-gateway-token

# Re-pair all devices
openclaw nodes list
openclaw nodes unpair <node-id>
openclaw onboard
```

**AUTH_DEVICE_TOKEN_MISMATCH**: The device was paired to a different gateway (or gateway state was reset). Unpair and re-pair the device.

---

## Message Not Received

**The agent receives nothing when you send a message.**

**Step 1**: Check channel status:
```bash
openclaw channels status
openclaw channels status <channel-name> --probe
```

**Step 2**: Check channel-specific connectivity:
```bash
# Telegram
openclaw channels status telegram --verbose

# Discord
openclaw channels status discord --verbose

# Webhook — test with curl
curl -X POST http://localhost:18789/webhooks/YOUR-ENDPOINT \
  -H "X-Webhook-Secret: YOUR-SECRET" \
  -H "Content-Type: application/json" \
  -d '{"message": "test"}'
```

**Step 3**: Check logs for the message arriving:
```bash
openclaw logs --follow
# Send a test message — you should see it appear in the log
```

**If message appears in logs but no response**: → Go to [Model Errors](#model-errors)

**If message doesn't appear in logs at all**: The channel isn't receiving it.
- For Telegram: check BotFather token is correct; try `/start` in the bot
- For Discord: check bot intents include `MESSAGE_CONTENT`
- For Slack: check Socket Mode is enabled or HTTP endpoint is reachable
- For Webhook: check the secret header and path are correct

---

## Slow Responses

**Identify the bottleneck**:

```bash
# Check if it's a model issue
openclaw models status
openclaw logs --follow     # watch for model timing

# Check resource usage
openclaw health --json     # shows memory/CPU
top                        # system-level check
```

**Common causes and fixes**:

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Model provider slow | Logs show >5s to first token | Switch to faster provider (Groq fastest) |
| Local Ollama loading | Logs: "loading model" | Smaller model or keep Ollama warm |
| Context window too large | `/usage tokens` shows >100k | Enable compaction or context pruning |
| Rate limiting | Logs: 429 errors | Check `/usage`, configure failover |
| High system RAM usage | `openclaw health` shows >80% RAM | Reduce `maxConcurrent`, restart gateway |
| Cold start (first request after idle) | First request slow, then fast | Expected — model cache warming |

**Switch to a faster model temporarily**:
```bash
/model groq/llama-3.3-70b-versatile
```

---

## Model Errors

**"Failed to get response from model" / FallbackSummaryError**

```bash
# Check model and auth status
openclaw models status
openclaw health --json
```

**Diagnosis flow**:

1. **API key missing/invalid**:
   ```bash
   openclaw models status   # shows auth profile status
   # Fix: openclaw auth add  OR  openclaw config set auth.profiles[0].key "sk-..."
   ```

2. **Rate limit exhausted** (429):
   ```bash
   openclaw models status   # shows cooldown timer
   # Fix: add more API keys, add fallback models, or wait for cooldown
   ```

3. **Model not available** (model deprecated or wrong name):
   ```bash
   openclaw models list     # shows available models
   # Fix: openclaw config set agents.defaults.model.primary "correct/model-name"
   ```

4. **Context window exceeded**:
   ```bash
   /usage tokens            # check token count
   /new                     # start fresh session
   # Permanent fix: enable compaction in config
   ```

5. **All fallbacks exhausted**:
   ```
   FallbackSummaryError: All model candidates failed
   ```
   → Check each model in your fallback chain individually with `openclaw infer`
   → Verify API keys for each provider

**Test a model directly**:
```bash
openclaw infer --model anthropic/claude-sonnet-4-6 "Hello, are you working?"
```

---

## Channel Connection Errors

**General approach**:
```bash
openclaw channels status <channel> --probe
openclaw logs --follow   # watch for channel-specific errors
```

**Telegram**:
| Error | Fix |
|-------|-----|
| `401: Unauthorized` | BotFather token is wrong — regenerate with `/newbot` |
| `409: Conflict` | Two instances polling the same bot — use webhook mode or stop the other instance |
| Bot not responding | Check if bot was added to group and has message permissions |

**Discord**:
| Error | Fix |
|-------|-----|
| `Missing Access` | Bot not in server, or missing `MESSAGE_CONTENT` intent |
| `401: 50014` | Bot token invalid — regenerate in Developer Portal |
| Bot responds to slash commands but not DMs | Add DM intents to bot configuration |

**Slack**:
| Error | Fix |
|-------|-----|
| `invalid_auth` | App token or bot token is wrong |
| `not_in_channel` | Bot not invited to the channel — `/invite @bot-name` |
| Socket Mode disconnect | Check app is active in Slack App settings; restart OpenClaw |

**WhatsApp**:
| Error | Fix |
|-------|-----|
| QR code expired | Re-run `openclaw channels pair whatsapp` |
| `Connection Failure` | WhatsApp rate-limited this number; wait 24h |
| Messages work but then stop | Session expired — re-scan QR code |

**Matrix**:
| Error | Fix |
|-------|-----|
| `M_FORBIDDEN` | Bot account not invited to room |
| `M_UNKNOWN_TOKEN` | Access token expired — re-authenticate |
| Plugin not loading | Install matrix plugin: `openclaw plugins install @openclaw/matrix` |

---

## Gateway Instability

**Gateway crashes repeatedly**:

```bash
# Check crash logs
openclaw logs --level error
journalctl -u openclaw --since "1 hour ago"   # if using systemd

# Check for OOM (out of memory)
dmesg | grep -i "killed process"
```

**Common causes**:

1. **Out of memory** (OOM kill):
   - Reduce `agents.defaults.maxConcurrent` to 1 or 2
   - Switch to a lighter model (smaller context window)
   - Add swap space on low-RAM systems
   - `openclaw config set agents.defaults.contextTokens 100000`

2. **Corrupted sessions file**:
   ```bash
   # Sessions file corruption can crash the gateway on load
   mv ~/.openclaw/state/sessions.json ~/.openclaw/state/sessions.json.bak
   openclaw gateway start
   ```

3. **Plugin causing crash**:
   ```bash
   # Disable plugins one by one
   openclaw config set plugins.allow '[]'
   openclaw gateway restart
   # If stable, re-enable plugins one at a time
   ```

4. **Config race condition** (editing config while gateway is running):
   ```bash
   openclaw gateway stop
   # Edit config
   openclaw config validate
   openclaw gateway start
   ```

---

## Skill Issues

**Skill not loading**:
```bash
openclaw skills list           # shows loaded skills
openclaw skills status <name>  # shows a specific skill's status
openclaw logs --follow | grep -i "skill\|SKILL"
```

**Common skill problems**:

| Problem | Cause | Fix |
|---------|-------|-----|
| Skill not in list | Wrong directory name | Skill dir must be in workspace's `skills/` subdir with a `SKILL.md` file |
| Skill loaded but not triggered | Instructions too vague | Rewrite trigger conditions with specific keywords |
| Skill loaded but wrong tool called | Ambiguous SKILL.md | Add explicit `## When to use` with concrete trigger phrases |
| Skill causes agent to loop | Missing stop condition | Add explicit "After completing, reply with a summary and stop" |
| ClawHub skill install failed | Network or auth issue | `openclaw plugins install <skill>` from terminal, check error output |

**Test a skill is being used**:
```bash
openclaw logs --follow
# Then send a message that should trigger the skill
# Look for skill name appearing in logs
```

---

## Memory and Context Issues

**Symptoms**: Agent "forgets" things, context too large, compaction errors

```bash
/usage tokens           # check current token count
/usage full             # full session stats
openclaw health --json  # check memory usage
```

**Context too large**:
```bash
/new                    # start a fresh session (context cleared)
# Or configure automatic compaction:
# openclaw config set agents.defaults.compaction.mode "default"
```

**Memory backend not loading**:
```bash
openclaw health --json | grep memory
openclaw doctor         # checks memory backend health
```

**DREAMS.md not generating**:
- Verify dreaming is enabled: `openclaw config get agents.defaults.dreaming`
- Check that `DREAMS.md` file can be written (workspace permissions)
- Dreaming only triggers at idle time — agent must have been idle for the configured interval

**Context not persisting across restarts**:
- Expected behavior — context lives in sessions, not workspace files
- For true persistence, use the memory backend (MEMORY.md files in workspace)
- For session persistence: check `session.dmScope` config and `sessions.json` file

---

## Configuration Issues

**Config changes not taking effect**:

```bash
# Validate config syntax
openclaw config validate

# Check the live config
openclaw config get <path>

# Hot-reload (for most non-structural changes)
openclaw gateway reload

# Full restart (for structural changes like new agents)
openclaw gateway restart
```

**Find what changed**:
```bash
# View current config
openclaw config show

# View a specific section
openclaw config get agents.defaults.model
openclaw config get channels.telegram
```

**Config merge confusion** (when using OPENCLAW_CONFIG_PATH with multiple files):
```bash
# OpenClaw merges multiple config files in precedence order
# Check which config is actually loaded:
openclaw config show --source   # shows where each field came from
```

**JSON5 syntax error** (most common config problem):
```bash
openclaw config validate 2>&1
# Typical errors:
# - Trailing comma in last object property (fine in JSON5 but double-check)
# - Single quotes instead of double quotes for strings
# - Unquoted keys are fine in JSON5 — but make sure colons are present
```

---

## Resource Usage Issues

**High CPU**:
```bash
openclaw health --json      # shows CPU %
top -p $(pgrep -f openclaw) # system-level

# Common causes:
# 1. Rapid heartbeat polling - increase heartbeat.every
# 2. Many concurrent sessions - reduce maxConcurrent
# 3. Local Ollama inference (expected for large models)
```

**High RAM**:
```bash
openclaw health --json | grep memory

# Reduce context window
openclaw config set agents.defaults.contextTokens 100000

# Reduce max concurrent sessions
openclaw config set agents.defaults.maxConcurrent 2

# If using Ollama locally, RAM is dominated by the model:
# llama3.3:70b needs ~40+ GB RAM
# Use smaller model: qwen2.5:7b needs ~8 GB
```

**Disk space**:
```bash
du -sh ~/.openclaw/
du -sh ~/.openclaw/state/
du -sh ~/.openclaw/workspace/

# Large log files — rotate:
openclaw config set logging.maxFiles 7
openclaw config set logging.maxSize "50mb"

# Large session history — prune old sessions:
openclaw sessions list --format brief
openclaw sessions prune --older-than 30d
```

---

## Error Code Quick Reference

| Code | Meaning | Quick Fix |
|------|---------|-----------|
| `AUTH_TOKEN_MISSING` | No auth token in request | Re-pair device: `openclaw onboard` |
| `AUTH_TOKEN_MISMATCH` | Wrong auth token | Re-generate: `openclaw doctor --generate-gateway-token` |
| `AUTH_DEVICE_TOKEN_MISMATCH` | Device paired to different gateway | Unpair + re-pair device |
| `PAIRING_REQUIRED` | Device not paired | `openclaw onboard` |
| `NODE_BACKGROUND_UNAVAILABLE` | iOS/Android app in background | Open the app to foreground |
| `SYSTEM_RUN_DENIED` | Run blocked by access control | Check `dmPolicy` and allowlist config |
| `CONTEXT_TOO_LARGE` | Context window exceeded | `/new` to reset session; enable compaction |
| `TOOL_EXECUTION_DENIED` | Tool blocked by sandbox/policy | Check `tools.allow/deny` and sandbox config |
| `MODEL_NOT_ALLOWED` | Model not in `agents.defaults.models` | Add model to allowlist or clear allowlist |
| `STALE_TOOL_USE` | Tool call after session compaction | Retry the request |
| `RATE_LIMITED` (429) | Provider rate limit hit | Configure failover models; wait for cooldown |
| `PROVIDER_AUTH_FAILED` | Invalid/expired API key | `openclaw auth add` or update key in config |
| `FALLBACK_EXHAUSTED` | All models failed | Check each model/auth profile individually |

Full reference: [../02-error-fixes/error-codes-reference.md](../02-error-fixes/error-codes-reference.md)

---

## Escalation: When to File a GitHub Issue

File an issue at https://github.com/openclaw/openclaw/issues when:
- `openclaw doctor` reports an issue with no fix
- The gateway crashes on startup with a clean config
- You've ruled out API keys, config, and networking as causes
- You see a stack trace in the logs

**Include in your issue**:
```bash
# Generate a diagnostic bundle
openclaw doctor --json > doctor.json
openclaw --version >> doctor.json
openclaw health --json >> doctor.json
# Sanitize doctor.json before posting (remove API keys, personal info)
```

---

## Related Topics

- [../02-error-fixes/error-codes-reference.md](../02-error-fixes/error-codes-reference.md) — Complete error code catalog
- [../02-error-fixes/debug-mode.md](../02-error-fixes/debug-mode.md) — Enabling debug logging
- [../02-error-fixes/github-known-issues.md](../02-error-fixes/github-known-issues.md) — Known active bugs
- [../02-error-fixes/network-proxy-troubleshooting.md](../02-error-fixes/network-proxy-troubleshooting.md) — Network and proxy issues
- [general-faq.md](general-faq.md) — Common questions
- [technical-faq.md](technical-faq.md) — Technical Q&A
