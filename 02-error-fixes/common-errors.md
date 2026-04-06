# Common Errors — Quick Reference

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/troubleshooting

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

## Error Quick Reference Table

| Error / Symptom | Likely Cause | Quick Fix |
|-----------------|-------------|-----------|
| `openclaw: command not found` | PATH not updated | Restart terminal; check `~/.bashrc`/`~/.zshrc` |
| Gateway not starting | Config validation failure | `openclaw doctor --fix` |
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

## Error Categories

For detailed per-category docs:
- [installation-errors.md](installation-errors.md)
- [runtime-errors.md](runtime-errors.md)
- [connection-errors.md](connection-errors.md)
- [model-errors.md](model-errors.md)
