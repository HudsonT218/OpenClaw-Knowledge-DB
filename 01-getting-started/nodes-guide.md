# Nodes Guide

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes
- https://docs.openclaw.ai/platforms/android
- https://docs.openclaw.ai/platforms/macos

## Overview

A **node** is a companion device (macOS/iOS/Android/headless) that connects to the Gateway WebSocket with `role: "node"` and exposes a command surface (canvas, camera, device, notifications, system) via `node.invoke`. Nodes are **peripherals** — they execute commands but don't host the Gateway.

**What connects as a node:**
- macOS: the menu bar companion app (node mode)
- iOS: the mobile companion app (when available)
- Android: the mobile app (build available in `apps/android`)
- Headless: any Linux/Windows/macOS machine running `openclaw node run`

---

## Pairing + Status

WS nodes use **device pairing**. Nodes present a device identity during `connect`; the Gateway creates a device pairing request for `role: node`. Approve via the devices CLI or Control UI.

```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw devices reject <requestId>
openclaw nodes status
openclaw nodes describe --node <idOrNameOrIp>
```

If a node retries with changed auth details, re-run `openclaw devices list` before approving — the prior pending request is superseded and a new `requestId` is created.

**Approval scope follows the pending request's declared commands:**
- Commandless request: `operator.pairing`
- Non-exec node commands: `operator.pairing` + `operator.write`
- `system.run` / `system.which` / `system.run.prepare`: `operator.pairing` + `operator.admin`

---

## Headless Node Host (Cross-Platform)

The headless node host runs on Linux/Windows/macOS with no UI. It connects to the Gateway WebSocket and exposes `system.run` + `system.which`.

### Start (foreground)

```bash
openclaw node run --host <gateway-host> --port 18789 --display-name "Build Node"
```

### Start (background service)

```bash
openclaw node install --host <gateway-host> --port 18789 --display-name "Build Node"
openclaw node restart
```

### SSH Tunnel (when Gateway binds to loopback)

If the Gateway binds to loopback (default in local mode), remote node hosts cannot connect directly. Use an SSH tunnel:

```bash
# Terminal A: forward local 18790 -> gateway 127.0.0.1:18789
ssh -N -L 18790:127.0.0.1:18789 user@gateway-host

# Terminal B: export token and connect through the tunnel
export OPENCLAW_GATEWAY_TOKEN="<gateway-token>"
openclaw node run --host 127.0.0.1 --port 18790 --display-name "Build Node"
```

### Auth Resolution

Node host auth reads from (in order):
- `OPENCLAW_GATEWAY_TOKEN` / `OPENCLAW_GATEWAY_PASSWORD` env vars
- `gateway.auth.token` / `gateway.auth.password` config
- Node-host auth ignores `gateway.remote.*` in local mode

### State Files

- Node id, token, display name, gateway connection info: `~/.openclaw/node.json`
- Exec approvals: `~/.openclaw/exec-approvals.json`

---

## Exec via Node

Once paired, you can route `exec` calls to the node host.

### Configure defaults

```bash
openclaw config set tools.exec.host node
openclaw config set tools.exec.security allowlist
openclaw config set tools.exec.node "<id-or-name>"
```

### Per-session override

```
/exec host=node security=allowlist node=<id-or-name>
```

### Exec Approvals (per node)

Allowlist entries are added from the **gateway**:

```bash
openclaw approvals allowlist add --node <id|name|ip> "/usr/bin/uname"
openclaw approvals allowlist add --node <id|name|ip> "/usr/bin/sw_vers"
```

Approvals live on the **node host** at `~/.openclaw/exec-approvals.json`.

### Exec Node Binding (multi-node)

```bash
# Global default
openclaw config set tools.exec.node "node-id-or-name"

# Per-agent override
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"

# Unset (allow any node)
openclaw config unset tools.exec.node
```

---

## Canvas Controls

Canvas commands require the node to be **foregrounded** (returns `NODE_BACKGROUND_UNAVAILABLE` if backgrounded).

### Screenshots

```bash
openclaw nodes canvas snapshot --node <idOrNameOrIp> --format png
openclaw nodes canvas snapshot --node <idOrNameOrIp> --format jpg --max-width 1200 --quality 0.9
```

Returns `{ format, base64 }`. CLI helper writes to a temp file and prints `MEDIA:<path>`.

### Navigation + Presentation

```bash
openclaw nodes canvas present --node <idOrNameOrIp> --target https://example.com
openclaw nodes canvas present --node <idOrNameOrIp> --target /path/to/file.html --x 100 --y 100 --width 1200 --height 800
openclaw nodes canvas hide --node <idOrNameOrIp>
openclaw nodes canvas navigate https://example.com --node <idOrNameOrIp>
```

### JavaScript Evaluation

```bash
openclaw nodes canvas eval --node <idOrNameOrIp> --js "document.title"
openclaw nodes canvas eval --node <idOrNameOrIp> --js "location.href"
```

### A2UI (Canvas Push)

```bash
openclaw nodes canvas a2ui push --node <idOrNameOrIp> --text "Hello"
openclaw nodes canvas a2ui push --node <idOrNameOrIp> --jsonl ./payload.jsonl
openclaw nodes canvas a2ui reset --node <idOrNameOrIp>
```

> **Note:** Only A2UI v0.8 JSONL is supported (v0.9/createSurface is rejected).

---

## Camera (Photos + Videos)

Camera commands also require the node to be **foregrounded**.

### Photos

```bash
openclaw nodes camera list --node <idOrNameOrIp>
openclaw nodes camera snap --node <idOrNameOrIp>              # both facings (2 MEDIA lines)
openclaw nodes camera snap --node <idOrNameOrIp> --facing front
openclaw nodes camera snap --node <idOrNameOrIp> --facing back --device-id <id> --max-width 1920 --quality 0.9
```

### Video Clips

```bash
openclaw nodes camera clip --node <idOrNameOrIp> --duration 10s
openclaw nodes camera clip --node <idOrNameOrIp> --duration 3000 --no-audio
```

> Duration is clamped to ≤ 60s. Android prompts for `CAMERA`/`RECORD_AUDIO` permissions — denied permissions fail with `*_PERMISSION_REQUIRED`.

---

## Screen Recording

```bash
openclaw nodes screen record --node <idOrNameOrIp> --duration 10s --fps 10
openclaw nodes screen record --node <idOrNameOrIp> --duration 10s --fps 10 --no-audio
openclaw nodes screen record --node <idOrNameOrIp> --duration 30s --screen 1    # second display
```

- Availability depends on node platform
- Clamped to ≤ 60s
- `--no-audio` disables microphone capture

---

## Location

```bash
openclaw nodes location get --node <idOrNameOrIp>
openclaw nodes location get --node <idOrNameOrIp> --accuracy precise --max-age 15000 --location-timeout 10000
```

- Off by default; "Always" requires system permission
- Response includes lat/lon, accuracy (meters), and timestamp
- Accuracy options: `coarse`, `balanced`, `precise`

---

## Android Device Features

Android nodes can expose additional capability families when permissions are granted.

### SMS

```bash
openclaw nodes invoke --node <idOrNameOrIp> --command sms.send --params '{"to":"+15555550123","message":"Hello from OpenClaw"}'
```

Requires SMS permission + device telephony support.

### Device & Personal Data Commands

| Command Family | Description |
|----------------|-------------|
| `device.status`, `device.info`, `device.permissions`, `device.health` | Device info + permission state |
| `notifications.list`, `notifications.actions` | Push notifications |
| `photos.latest` | Recent photos |
| `contacts.search`, `contacts.add` | Contact book |
| `calendar.events`, `calendar.add` | Calendar |
| `callLog.search` | Call history |
| `sms.search` | SMS inbox search |
| `motion.activity`, `motion.pedometer` | Sensor data |

```bash
openclaw nodes invoke --node <idOrNameOrIp> --command device.status --params '{}'
openclaw nodes invoke --node <idOrNameOrIp> --command notifications.list --params '{}'
openclaw nodes invoke --node <idOrNameOrIp> --command photos.latest --params '{"limit":1}'
```

---

## System Commands (Node Host / macOS Node)

| Command | Available On |
|---------|-------------|
| `system.run` | macOS companion, headless node host |
| `system.which` | Headless node host |
| `system.notify` | macOS companion |
| `system.execApprovals.get/set` | macOS companion, headless node host |

```bash
openclaw nodes notify --node <idOrNameOrIp> --title "Ping" --body "Gateway ready"
openclaw nodes notify --node <idOrNameOrIp> --title "Alert" --priority timeSensitive --delivery overlay
openclaw nodes invoke --node <idOrNameOrIp> --command system.which --params '{"name":"git"}'
```

**Security notes:**
- Node hosts ignore `PATH` overrides and strip `DYLD_*`, `LD_*`, `NODE_OPTIONS`, `PYTHON*`, `PERL*`, `RUBYOPT`, `SHELLOPTS`, `PS4`
- For shell wrappers, `--env` values are restricted to `TERM`, `LANG`, `LC_*`, `COLORTERM`, `NO_COLOR`, `FORCE_COLOR`
- On Windows in allowlist mode, `cmd.exe /c` shell-wrapper runs require explicit approval

---

## Android Connection Runbook

### Prerequisites

- Gateway running (macOS/Linux/Windows WSL2)
- Android device reachable via: same LAN (mDNS/NSD), Tailscale, or manual host/port
- For Tailscale/public endpoints: use `wss://` or Tailscale Serve (not raw `ws://` with tailnet IP)

### Setup Steps

```bash
# 1. Start Gateway (for LAN)
openclaw gateway --port 18789 --verbose

# Or for remote (Tailscale)
openclaw gateway --tailscale serve

# 2. Check discovery (optional)
dns-sd -B _openclaw-gw._tcp local.

# 3. In Android app: Connect tab → Setup Code or Manual mode

# 4. Approve pairing from gateway host
openclaw devices list
openclaw devices approve <requestId>
openclaw nodes status
```

### Android App Notes

- Keeps gateway connection via **foreground service** (persistent notification)
- Auto-reconnects on relaunch after first successful pairing
- Cleartext `ws://` works on LAN/localhost/emulator bridge (`10.0.2.2`)
- Build from source: `./gradlew :app:assemblePlayDebug` (Java 17 + Android SDK)

---

## macOS Node Mode

The macOS menubar app connects to the Gateway WS as a node automatically. All `openclaw nodes ...` commands work against the Mac. In **remote mode**, the app opens an SSH tunnel for the Gateway port and connects to localhost.

See [macOS Companion App](macos-companion.md) for full macOS app details.

---

## Permissions Map

Nodes may report a `permissions` map in `node.list` / `node.describe`:

```bash
openclaw nodes describe --node <idOrNameOrIp> --json
# Returns: { ..., permissions: { screenRecording: true, accessibility: false, ... } }
```

---

## Raw RPC

For direct low-level invocation:

```bash
openclaw nodes invoke --node <idOrNameOrIp> --command canvas.eval --params '{"javaScript":"location.href"}'
openclaw nodes invoke --node <idOrNameOrIp> --command sms.send --params '{"to":"+1555...","message":"Hi"}'
```
