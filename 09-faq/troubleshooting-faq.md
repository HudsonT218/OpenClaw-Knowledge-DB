# Troubleshooting FAQ

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/troubleshooting

## I'm stuck — fastest way to get unstuck?

Use a local AI agent that can see your machine:
- **Claude Code**: https://www.anthropic.com/claude-code/
- **OpenAI Codex**: https://openai.com/codex/

Install OpenClaw from git so the agent can read the source:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method git
```

Always share these outputs when asking for help:
```bash
openclaw status
openclaw models status
openclaw doctor
```

## Quick diagnostic ladder

```bash
openclaw status                   # 1. Quick snapshot
openclaw status --all             # 2. Safe shareable report (tokens redacted)
openclaw gateway status           # 3. Daemon + port state
openclaw status --deep            # 4. Deep probes
openclaw logs --follow            # 5. Tail latest log
openclaw doctor                   # 6. Repair + validation
openclaw health --json            # 7. Gateway snapshot
openclaw health --verbose         # 7b. With config path + target URL
```

If RPC is down and logs won't tail:
```bash
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"
```

---

## My bot isn't replying

**Check in this order**:
1. `openclaw gateway status` — is gateway running?
2. `openclaw channels status --probe` — is the channel connected?
3. `openclaw logs --follow` — what do logs say?
4. `openclaw pairing list <channel>` — is there a pending pairing request?

Common causes:
- Pairing required: `openclaw pairing approve <channel> <CODE>`
- `requireMention: true` in group — mention the bot first
- Channel token expired — re-configure the channel
- Gateway is down — `openclaw gateway start`

## My model stopped responding

```bash
openclaw models status      # check model auth
openclaw status             # check overall health
```

Common causes:
- Rate limit (429): Add fallback models
- Invalid API key: Re-run `openclaw onboard`
- "Model is not allowed": Add model to `agents.defaults.models`

## The gateway keeps crashing

```bash
openclaw doctor    # check for config issues
openclaw logs --follow   # see crash reason
```

Most common: invalid config JSON5. After manual edits, always run `openclaw doctor`.

## I can't access the dashboard

1. `openclaw gateway status` — check if running
2. Open http://127.0.0.1:18789 — confirm URL
3. Check for `origin not allowed` in logs — add origin to `allowedOrigins`
4. Check for `device identity required` — use localhost

## My changes to openclaw.json aren't taking effect

Most changes hot-reload. Some require restart:
```bash
openclaw gateway restart
```

For changes that definitely need restart: port, plugin registration.

## Heartbeat skipping

Check why:
```bash
openclaw config get agents.defaults.heartbeat
openclaw logs --follow   # look for "skip" messages
```

Fix based on reason:
- `quiet-hours`: Adjust `heartbeat.quiet` config window
- `empty-heartbeat-file`: Add actual tasks to `HEARTBEAT.md`
- `no-tasks-due`: Check task interval configuration
- `alerts-disabled`: Enable `showOk` or `showAlerts`

## After an upgrade, something broke

Check the troubleshooting page for upgrade-specific issues:
https://docs.openclaw.ai/gateway/troubleshooting#if-you-upgraded-and-something-suddenly-broke

Common upgrade issues:
1. Auth and URL override behavior changed
2. Bind and auth guardrails became stricter
3. Pairing and device identity state changed

Always run after upgrade:
```bash
openclaw doctor
openclaw status
```

## How do I report a bug?

```
https://github.com/openclaw/openclaw/issues
```

Include output of:
```bash
openclaw status --all    # tokens are auto-redacted
openclaw --version
```

## Gateway is running but messages take 30+ seconds

**Quick check**:
```bash
openclaw models test anthropic/claude-sonnet-4-6   # test model latency
openclaw sessions stats                             # check for huge sessions
/status                                             # in chat — token count
```

**Most likely causes**:
1. **Large session context**: Run `/compact` in chat or `openclaw sessions compact <id>`
2. **Wrong model**: You may be on Opus when Sonnet or Groq would be faster — check with `/model`
3. **Too many skills**: Run `openclaw skills list` — many skills add tokens to every prompt
4. **Rate limit failover**: Gateway is quietly retrying through fallbacks — check `openclaw auth cooldowns`

See [../02-error-fixes/performance-errors.md](../02-error-fixes/performance-errors.md) for full diagnosis.

---

## Model keeps switching between providers unexpectedly

This is usually session stickiness releasing due to a cooldown:

```bash
# Check cooldown status
openclaw auth cooldowns

# Clear a specific cooldown
openclaw auth cooldowns clear anthropic:default
```

If you have both OAuth and API key for a provider, the round-robin rotation can switch between them. Pin a specific profile:
```json5
{
  auth: {
    order: {
      anthropic: ["anthropic:my-oauth-profile"],  // only use OAuth
    },
  },
}
```

---

## "Model is not allowed" error

The model you're trying to use isn't in the allowlist. Add it to config:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {},   // add the model to allowed list
      },
    },
  },
}
```

Or use the CLI to scan available models:
```bash
openclaw models list
openclaw models list --scan-openrouter-free   # scan OpenRouter's free tier
```

---

## Webhook endpoint returning 401 / Unauthorized

Your `X-Webhook-Secret` header doesn't match the `secret` in config:

```bash
# Check the configured secret
openclaw config get channels.webhook.endpoints

# Test with the correct secret
curl -X POST http://localhost:18789/webhooks/my-endpoint \
  -H "X-Webhook-Secret: correct-secret-value" \
  -H "Content-Type: application/json" \
  -d '{"message": "test"}'
```

If the secret contains special characters, ensure it's URL-safe or quoted properly in the shell.

---

## Discord bot not responding in server channels

**Check in order**:
1. Bot has the correct permissions in the Discord server (Send Messages, Read Message History, Use Slash Commands)
2. `requireMention: true` may be set — try mentioning the bot: `@BotName hello`
3. The channel isn't in an allowlist that excludes the server: check `groups.allowFrom`
4. Bot token has expired — regenerate in Discord Developer Portal and update config

```bash
openclaw channels test discord
openclaw logs --follow | grep -i "discord"
```

---

## Telegram bot ignoring messages from a user

```bash
# Check if there's a pending pairing request
openclaw pairing list telegram

# Check if they're in the allowlist
openclaw pairing allowlist telegram

# Check dmPolicy
openclaw config get channels.telegram.dmPolicy
```

Common causes:
- `dmPolicy: "pairing"` and the user hasn't been approved yet
- `dmPolicy: "allowlist"` and the user's ID isn't in `allowFrom`
- User is in `denyFrom` list

---

## Gateway crashes immediately on startup

```bash
openclaw doctor   # repairs common issues
openclaw logs --follow   # or check last log: ls -t /tmp/openclaw/*.log | head -1
```

Most common cause: invalid config JSON5. After manual edits to `openclaw.json`, always validate:
```bash
openclaw config validate
```

Other causes:
- Port 18789 already in use: `lsof -i :18789`
- Missing environment variables referenced in config: `${env:MISSING_VAR}`
- Plugin package not installed: run `npm install` in OpenClaw directory

---

## Skills loaded but agent behavior unchanged

```bash
# Confirm the skill is loaded for the right agent
openclaw agent inspect main | grep -A 20 "skills"

# Check skill precedence — a skill earlier in the chain may be shadowing yours
openclaw skills list --verbose
```

Common causes:
1. Skill placed in wrong directory — check [skill loading precedence](../07-skills/custom-skill-creation.md)
2. `agents.list[].skills` overrides don't include your skill (must be explicit)
3. "When to use" trigger is too narrow — the model doesn't think the skill applies
4. Skill has a syntax error in YAML frontmatter — check `openclaw skills validate`

---

## "FallbackSummaryError: all models exhausted"

All your configured models are in cooldown. This is an emergency — you have no working model:

```bash
# Check all cooldowns
openclaw auth cooldowns

# Clear cooldowns if they're stale (e.g., after a provider outage is resolved)
openclaw auth cooldowns clear --all

# Emergency: switch to a local model
/model local   # in chat, if Ollama is running
```

Long-term fix: add more fallback providers including at least one local model:
```json5
{
  model: {
    fallbacks: [
      "groq/llama-3.3-70b-versatile",
      "google/gemini-2.0-flash",
      "ollama/llama3.2",   // always available, no API key needed
    ],
  },
}
```

---

## "origin not allowed" error in browser / dashboard

The gateway is rejecting the request origin. Add your origin:

```json5
{
  gateway: {
    controlUi: {
      allowedOrigins: [
        "http://localhost:18789",
        "https://openclaw.yourdomain.com",   // your remote origin
      ],
    },
  },
}
```

---

## `openclaw doctor` shows "device identity required"

Connecting from a device that hasn't been paired with the gateway. Use `localhost` for initial setup, or pair the remote device first.

---

## Cron job running but nothing happens

```bash
# Check cron history
openclaw cron history

# Check cron job is enabled
openclaw cron list

# Test the cron command manually
openclaw cron run <id>

# Watch logs during cron execution
openclaw logs --follow | grep -i "cron\|heartbeat"
```

Common causes:
- HEARTBEAT.md exists but has no actual tasks (only placeholder text)
- Quiet hours are blocking the run (`heartbeat.quiet` window)
- Agent isn't running (`lazyStart: true` and no trigger has woken it)
- The scheduled command has a syntax error — check with `openclaw cron history`

---

## OpenClaw installed via script but `openclaw` command not found

```bash
# Add to PATH
export PATH="$PATH:$HOME/.local/bin"   # or wherever install.sh placed the binary

# Find where it was installed
which openclaw 2>/dev/null || find $HOME -name "openclaw" -type f 2>/dev/null | head -5

# Reload shell
exec $SHELL -l
```

---

## After upgrade, authentication errors appear

Config schema changes between versions may require re-running onboard:

```bash
# Check what changed
openclaw --version
openclaw doctor

# Re-run onboarding to fix auth issues
openclaw onboard
```

The troubleshooting doc at https://docs.openclaw.ai/gateway/troubleshooting has version-specific auth migration notes.

---

## Related Topics
- [general-faq.md](general-faq.md) — General questions
- [technical-faq.md](technical-faq.md) — Technical Q&A
- [../02-error-fixes/common-errors.md](../02-error-fixes/common-errors.md) — Error catalog
- [../02-error-fixes/debug-mode.md](../02-error-fixes/debug-mode.md) — Full diagnostic guide
