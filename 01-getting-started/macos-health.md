# macOS Health Checks

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/health.md

## Overview

The macOS app provides health monitoring surfaces in both the menu bar and Settings, including on-demand probes and a cached status dashboard. Health status reflects WhatsApp/Telegram connection state and overall gateway health.

---

## Menu Bar Health Indicators

The status dot in the menu bar reflects connection health:

| Color | Meaning |
|-------|---------|
| **Green** | Linked + socket opened recently |
| **Orange** | Connecting or retrying |
| **Red** | Logged out or probe failed |

The secondary line shows details such as `"linked · auth 12m"` or the current failure reason.

**"Run Health Check"** menu item triggers an on-demand probe.

---

## Settings → Health Card

The **General tab** in Settings includes a Health card showing:

| Field | Description |
|-------|-------------|
| Linked auth age | How long since last successful auth |
| Session-store path/count | Location and number of stored sessions |
| Last check time | When the last health probe ran |
| Last error/status code | Most recent failure details |
| Buttons | **Run Health Check** / **Reveal Logs** |

The UI uses a **cached snapshot** for instant loading and falls back gracefully when offline.

---

## Channels Tab

The **Channels tab** surfaces per-channel status and controls for:
- **WhatsApp** — login QR, logout, probe, last disconnect/error
- **Telegram** — connection status, probe, error details

---

## How the Probe Works

The macOS app runs `openclaw health --json` via `ShellExecutor`:
- Automatically every **~60 seconds**
- On-demand when "Run Health Check" is clicked

The probe loads credentials and reports gateway/channel status without sending messages. Results are cached separately for the last-good snapshot and last error to avoid UI flicker.

---

## CLI Health Commands

You can always use the CLI directly, independent of the macOS app:

```bash
# Quick status
openclaw status

# Deep probe (checks auth, channels, sessions)
openclaw status --deep

# JSON health output (same as app probe)
openclaw health --json

# Tail gateway logs
tail -f /tmp/openclaw/openclaw-*.log | grep -E "web-heartbeat|web-reconnect"
```

---

## Related

- [gateway-health-checks.md](../03-optimal-setups/gateway-health-checks.md) — Full gateway health reference
- [macos-overview.md](macos-overview.md) — macOS platform overview
- [macos-logging.md](macos-logging.md) — Diagnostics logging on macOS
- [gateway-troubleshooting.md](../03-optimal-setups/gateway-troubleshooting.md) — Gateway troubleshooting runbook
