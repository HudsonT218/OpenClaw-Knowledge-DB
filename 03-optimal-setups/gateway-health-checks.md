# Gateway Health Checks

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/health.md

---

## Overview

OpenClaw provides several tools to verify gateway and channel connectivity. Use these commands to diagnose issues without guessing.

---

## Quick Check Commands

| Command | What It Does |
|---------|-------------|
| `openclaw status` | Local summary: gateway reachability/mode, update hint, linked channel auth age, sessions + recent activity |
| `openclaw status --all` | Full local diagnosis (read-only, color, safe to paste for debugging) |
| `openclaw status --deep` | Asks the running gateway for a live health probe, including per-account channel probes when supported |
| `openclaw health` | Asks the running gateway for its health snapshot (WS-only; no direct channel sockets from the CLI) |
| `openclaw health --verbose` | Forces a live health probe and prints gateway connection details |
| `openclaw health --json` | Machine-readable health snapshot output |
| `/status` (in-chat) | Send as a standalone message in WhatsApp/WebChat to get a status reply |

**Log tailing:**
```bash
tail -f /tmp/openclaw/openclaw-*.log | grep -E "web-heartbeat|web-reconnect|web-auto-reply|web-inbound"
```

---

## Deep Diagnostics

```bash
# Check credential files (mtime should be recent)
ls -l ~/.openclaw/credentials/whatsapp/<accountId>/creds.json

# Check session store
ls -l ~/.openclaw/agents/<agentId>/sessions/sessions.json
```

**Relink flow** (when status codes 409–515 or `loggedOut` appear in logs):
```bash
openclaw channels logout && openclaw channels login --verbose
```

Note: The QR login flow auto-restarts once for status 515 after pairing.

---

## `openclaw health` Options

| Flag | Description |
|------|-------------|
| `--json` | Machine-readable JSON output |
| `--timeout <ms>` | Override the default 10s probe timeout |
| `--verbose` | Force a live probe and print gateway connection details |
| `--debug` | Alias for `--verbose` |

**Health snapshot includes:**
- `ok` (boolean)
- `ts` (timestamp)
- `durationMs` (probe time)
- Per-channel status
- Agent availability
- Session-store summary

---

## Health Monitor Configuration

Control how the gateway monitors channel health:

```json5
{
  gateway: {
    // How often the gateway checks channel health (minutes). Default: 5. Set 0 to disable.
    channelHealthCheckMinutes: 5,

    // How long a connected channel can stay idle before health monitor restarts it.
    // Default: 30. Must be >= channelHealthCheckMinutes.
    channelStaleEventThresholdMinutes: 30,

    // Rolling one-hour cap for health-monitor restarts per channel/account. Default: 10.
    channelMaxRestartsPerHour: 10,
  },

  channels: {
    // Disable health-monitor restarts for a specific channel:
    whatsapp: {
      healthMonitor: { enabled: false },
    },

    // Multi-account override:
    telegram: {
      accounts: {
        work: {
          healthMonitor: { enabled: false },
        },
      },
    },
  },
}
```

**Channels that support per-channel health monitor overrides:**
Discord, Google Chat, iMessage, Microsoft Teams, Signal, Slack, Telegram, WhatsApp.

---

## Common Failure Scenarios

| Symptom | Fix |
|---------|-----|
| `logged out` or status 409–515 | Relink: `openclaw channels logout && openclaw channels login` |
| Gateway unreachable | Start it: `openclaw gateway --port 18789` (use `--force` if port busy) |
| No inbound messages | Confirm linked phone is online; check `allowFrom` and group mention rules |
| Port already in use | `lsof -i :18789` to find the process, then stop it |

---

## Related Documents

- [Gateway Administration](gateway-administration.md)
- [Gateway Lock](../04-security/gateway-lock.md)
- [Multiple Gateways](multiple-gateways.md)
- [Bonjour Discovery](bonjour-discovery.md)
