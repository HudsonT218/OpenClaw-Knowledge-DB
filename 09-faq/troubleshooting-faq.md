# Troubleshooting FAQ

**Last Updated**: 2026-04-07 (Session 41 — expanded: first-60-seconds diagnostic ladder, heartbeat skip reasons fixed, cron/subagent delivery debugging, dashboard auth guide)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq.md (scraped 2026-04-07)
- https://docs.openclaw.ai/gateway/troubleshooting

---

## First 60 Seconds If Something is Broken

### Quick diagnostic ladder

```bash
openclaw status                   # 1. Quick snapshot (OS + gateway + agents + provider)
openclaw status --all             # 2. Safe shareable report (tokens redacted)
openclaw gateway status           # 3. Daemon + port state
openclaw status --deep            # 4. Deep probes (live gateway health + channel probes)
openclaw logs --follow            # 5. Tail latest log
openclaw doctor                   # 6. Repair + validation
openclaw health --json            # 7. Gateway snapshot (WS only)
openclaw health --verbose         # 7b. With config path + target URL
```

If RPC is down and logs won't tail:
```bash
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"
```

### I'm stuck — fastest way to get unstuck?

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

---

## Bot Not Replying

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

---

## Model Stopped Responding

```bash
openclaw models status      # check model auth
openclaw status             # check overall health
```

Common causes:
- Rate limit (429): Add fallback models
- Invalid API key: Re-run `openclaw onboard`
- "Model is not allowed": Add model to `agents.defaults.models`

**Anthropic HTTP 429 "extra usage required for long context"**: disable `params.context1m`:
```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { context1m: false },
        },
      },
    },
  },
}
```

---

## Gateway Keeps Crashing

```bash
openclaw doctor    # check for config issues
openclaw logs --follow   # see crash reason
```

Most common: invalid config JSON5. After manual edits, always run `openclaw doctor`.

---

## Can't Access the Dashboard

1. `openclaw gateway status` — check if running
2. Open http://127.0.0.1:18789 — confirm URL
3. Check for `origin not allowed` in logs — add origin to `allowedOrigins`
4. Check for `device identity required` — use localhost

### "Unauthorized" in the Control UI

Fastest fix: `openclaw dashboard` (prints + copies the dashboard URL)

Other paths:
- **No token yet**: `openclaw doctor --generate-gateway-token`
- **Remote**: SSH tunnel first → `ssh -N -L 18789:127.0.0.1:18789 user@host` then open `http://127.0.0.1:18789/`
- **Shared-secret mode**: set `gateway.auth.token` / `OPENCLAW_GATEWAY_TOKEN` and paste it in Control UI settings
- **Tailscale Serve**: ensure `gateway.auth.allowTailscale` is enabled and open the Serve URL
- **Mismatch persists**: rotate paired device token: `openclaw devices rotate --device <id> --role operator`

---

## Config Changes Not Taking Effect

Most changes hot-reload. Some require restart:
```bash
openclaw gateway restart
```

Changes that always need restart: port, plugin registration/removal.

---

## Heartbeat Skipping

Check why:
```bash
openclaw config get agents.defaults.heartbeat
openclaw logs --follow   # look for "skip" messages
```

Common skip reasons and fixes:

| Skip reason | Meaning | Fix |
|-------------|---------|-----|
| `quiet-hours` | Outside the configured active-hours window | Adjust `heartbeat.activeHours` config (note: **not** `heartbeat.quiet`) |
| `empty-heartbeat-file` | `HEARTBEAT.md` exists but only has blank/header-only scaffolding | Add actual tasks to `HEARTBEAT.md` |
| `no-tasks-due` | `HEARTBEAT.md` task mode is active but no intervals are due yet | Check task interval configuration |
| `alerts-disabled` | All heartbeat visibility disabled (`showOk`, `showAlerts`, `useIndicator` all off) | Enable `showOk` or `showAlerts` |

> In task mode, due timestamps advance only after a real heartbeat run completes. Skipped runs do not mark tasks as completed.

---

## Cron Not Firing

Cron runs inside the Gateway process. If the Gateway isn't running continuously, scheduled jobs won't run.

Checklist:
- Confirm `cron.enabled` is true and `OPENCLAW_SKIP_CRON` is not set
- Check the Gateway is running 24/7 (no sleep/restarts)
- Verify timezone settings for the job (`--tz` vs host timezone)

Debug:
```bash
openclaw cron run <jobId>                     # manual trigger
openclaw cron runs --id <jobId> --limit 50   # run history
```

### Cron fired but nothing was sent to the channel

Delivery mode check:
- `--no-deliver` or `delivery.mode: "none"` → no external message expected
- Missing or invalid announce target → delivery skipped
- Channel auth failures → runner tried but credentials blocked it
- Silent result (`NO_REPLY` / `no_reply`) → intentionally non-deliverable

Debug:
```bash
openclaw cron runs --id <jobId> --limit 50
openclaw tasks show <runId-or-sessionKey>
```

---

## Subagent Completion Went to the Wrong Place

Check the resolved requester route:
- Completion-mode subagent delivery prefers bound thread/conversation route when one exists
- Falls back to requester session's `lastChannel`/`lastTo`/`lastAccountId`
- If neither exists, result may fall back to queued session delivery
- If child's last reply is `NO_REPLY` / `no_reply` or `ANNOUNCE_SKIP`, OpenClaw intentionally suppresses the announce

Debug:
```bash
openclaw tasks show <runId-or-sessionKey>
```

---

## After an Upgrade, Something Broke

Common upgrade issues:
1. Auth and URL override behavior changed
2. Bind and auth guardrails became stricter
3. Pairing and device identity state changed

Always run after upgrade:
```bash
openclaw doctor
openclaw status
```

See the troubleshooting page for upgrade-specific issues:
https://docs.openclaw.ai/gateway/troubleshooting#if-you-upgraded-and-something-suddenly-broke

---

## "It Will Not Stop" / Task Running Forever

Send any abort trigger as a standalone message:
```
stop
abort
esc
wait
interrupt
```

Or from CLI: `openclaw sessions interrupt`

For background processes: ask the agent to run `process action:kill sessionId:XXX`

To see what the Gateway is doing: send `/status` in chat.

---

## How Do I Report a Bug?

```
https://github.com/openclaw/openclaw/issues
```

Include output of:
```bash
openclaw status --all    # tokens are auto-redacted
openclaw --version
```

---

## Related Topics

- [general-faq.md](general-faq.md) — General questions
- [technical-faq.md](technical-faq.md) — Technical Q&A
- [../02-error-fixes/common-errors.md](../02-error-fixes/common-errors.md) — Error catalog
- [../03-optimal-setups/debugging-guide.md](../03-optimal-setups/debugging-guide.md) — Detailed debugging
