# Troubleshooting FAQ

**Last Updated**: 2026-04-06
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

## Related Topics
- [general-faq.md](general-faq.md) — General questions
- [technical-faq.md](technical-faq.md) — Technical Q&A
- [../02-error-fixes/common-errors.md](../02-error-fixes/common-errors.md) — Error catalog
