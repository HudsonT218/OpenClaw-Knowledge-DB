# Nodes Reference

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes
- https://docs.openclaw.ai/gateway/remote

## Overview

A node is a companion device — macOS, iOS, Android, or a headless Linux/Windows host — that connects to the OpenClaw Gateway via WebSocket and operates as a peripheral. Nodes expose command surfaces (camera, canvas, exec, notifications, device data) to the model while the Gateway handles all inference. Nodes are distinct from the Gateway itself: the Gateway does the thinking; nodes give the model eyes, ears, and hands on remote machines or mobile devices.

The macOS companion app, iOS app, and Android app all connect as nodes automatically. You can also run headless nodes on any server with the `openclaw node` CLI.

---

## Node Types

| Node Type | Description |
|-----------|-------------|
| macOS app | Menubar companion; exposes `system.run`, canvas, and local exec via the macOS app process |
| iOS app | Mobile node; exposes camera, canvas, location, voice, screen recording |
| Android app | Mobile node; exposes camera, canvas, device info, contacts, SMS, notifications, device commands |
| Headless node host | `openclaw node run` on any Linux/Windows/macOS server; exec, file system, local tools |

---

## Command Surfaces

Nodes declare which command surfaces they support at connection time. The Gateway only routes commands to nodes that have the relevant surface in their descriptor.

### Canvas Operations

| Command | Output |
|---------|--------|
| `canvas.snapshot` | PNG or JPG screenshot of current canvas/screen |
| `canvas.navigate` | Navigate to a URL (iOS/Android/macOS) |
| `canvas.eval` | JavaScript evaluation in a WebView |
| `canvas.a2ui` | A2UI overlay integration (v0.8 JSONL protocol) |

**Constraint**: Canvas operations require the node to be foregrounded. Calls to a backgrounded node return `NODE_BACKGROUND_UNAVAILABLE`.

### Camera and Media

| Command | Notes |
|---------|-------|
| `camera.photo` | Capture still image (front or back camera, or unspecified) |
| `camera.video` | Record video clip (up to 60 seconds, MP4 format) |
| `screen.record` | Screen recording with configurable frame rate |

Video is capped at 60 seconds to prevent oversized payloads.

### Device Data (Android-specific)

| Command | Notes |
|---------|-------|
| `device.status` | Battery, connectivity, device info |
| `device.notifications` | Read notifications; handle notification actions |
| `device.photos` | Access photo library (with permission) |
| `device.contacts` | Read contacts (with permission) |
| `device.calendar` | Read calendar events (with permission) |
| `device.call_logs` | Read call logs (with permission) |
| `device.sms` | Read SMS (requires telephony + user grant; Wi-Fi-only devices unsupported) |
| `device.motion` | Motion sensor data |

Android permission prompts are required on-device for each data surface. Denied permissions trigger `*_PERMISSION_REQUIRED` errors.

### System Commands (exec surface)

| Command | Notes |
|---------|-------|
| `system.run` | Execute shell commands (gated by exec approvals allowlist) |
| `system.which` | Locate executables on PATH |
| `system.notify` | Send desktop/mobile notifications to the user |

For shell wrappers (`bash`, `sh`, `zsh`), the environment is restricted to an allowlist:
```
TERM, LANG, LC_*, COLORTERM, NO_COLOR, FORCE_COLOR
```

Dangerous keys (`DYLD_*`, `LD_*`, `NODE_OPTIONS`) are stripped automatically.

### Location (iOS/Android)

Location is gated by the user's privacy settings and requires explicit user grant. Returns latitude, longitude, accuracy in meters, and timestamp.

---

## Pairing and Device Management

Nodes must be approved before they can receive commands. The pairing flow:

1. Node connects to Gateway with `role: "node"` and presents a device identity
2. Gateway creates a pending pairing request
3. Admin approves via CLI or Control UI

```bash
# List pending device pairing requests
openclaw devices list --pending

# Approve a specific device
openclaw devices approve <requestId>

# List all approved devices
openclaw devices list
```

**Approval scope** is determined by which command surfaces the node declares:

| Declared Commands | Required Permissions |
|-------------------|---------------------|
| None (observer only) | `operator.pairing` |
| Non-exec commands (camera, canvas, device) | `operator.pairing` + `operator.write` |
| System execution (`system.run`) | `operator.pairing` + `operator.write` + `operator.admin` |

**Important constraint**: "The device pairing record is the durable approved-role contract." Token rotation is permitted but cannot upgrade a node beyond its originally-granted capabilities without a new pairing.

---

## Exec Approvals Allowlist

Shell command execution on node hosts is controlled by an allowlist stored at `~/.openclaw/exec-approvals.json`. This prevents arbitrary code execution even for approved nodes.

```bash
# Add a command globally (any node can execute it)
openclaw approvals allowlist add "/usr/bin/uname"

# Add a command for a specific node only
openclaw approvals allowlist add --node <id|name|ip> "/usr/bin/git"

# View current allowlist
openclaw approvals allowlist list

# Remove an entry
openclaw approvals allowlist remove "/usr/bin/uname"
```

The system attempts to bind "exact request context" and associate one concrete local file with each interpreter/runtime command. Execution is denied if this cannot be guaranteed (for example, dynamically constructed command paths).

---

## Running a Headless Node Host

A headless node exposes exec and file system operations on a remote machine without a UI.

### Start a Node (Interactive)

```bash
openclaw node run \
  --host <gateway-host> \
  --port 18789 \
  --display-name "Build Node"
```

When the Gateway binds to loopback, tunnel first then point the node at the tunnel endpoint:

```bash
# On the node machine: SSH tunnel to gateway
ssh -N -L 18789:127.0.0.1:18789 user@gateway-host

# Then run the node locally
openclaw node run --host 127.0.0.1 --port 18789 --display-name "Build Node"
```

### Install as System Service

```bash
openclaw node install \
  --host <gateway-host> \
  --port 18789 \
  --display-name "Build Node"
```

This installs the node as a systemd service (Linux) or LaunchDaemon (macOS), enabling automatic startup and crash recovery.

---

## Routing Exec Calls to a Specific Node

By default, exec calls run on the Gateway host. To route them to a node host:

```bash
# Set globally (all agents)
openclaw config set tools.exec.node "build-node"

# Or by node ID
openclaw config set tools.exec.node "abc123-device-id"
```

Per-agent overrides are also supported in `agents.defaults.tools.exec.node`.

To verify which node will handle exec calls:

```bash
openclaw status --deep
# Look for: "exec host: build-node (node)"
```

---

## Error Reference

| Error Code | Cause | Fix |
|------------|-------|-----|
| `NODE_BACKGROUND_UNAVAILABLE` | Canvas/camera called while node is backgrounded | Foreground the node app, retry |
| `NODE_NOT_CONNECTED` | Target node is offline | Check node process; verify gateway connectivity |
| `*_PERMISSION_REQUIRED` (e.g., `CAMERA_PERMISSION_REQUIRED`) | OS permission not granted | Grant permission in device settings |
| `EXEC_NOT_ALLOWED` | Command not in exec approvals allowlist | Add to allowlist with `openclaw approvals allowlist add` |
| `NODE_ROLE_INSUFFICIENT` | Node lacks required operator scope | Re-pair node with higher capabilities |
| `DEVICE_NO_TELEPHONY` | SMS requested on Wi-Fi-only Android device | SMS unavailable on this hardware |

---

## macOS App as Node

The macOS menubar companion automatically connects as a node when running. It exposes `system.run` (gated by local exec approvals), canvas operations, and notification delivery.

The app uses the `OPENCLAW_NODE_EXEC_HOST` environment variable to identify which exec approval profile to load when acting as an exec host.

---

## Related Topics

- [mobile-apps.md](mobile-apps.md) — iOS and Android node app setup and pairing
- [macos-companion-app.md](macos-companion-app.md) — macOS node: menu bar, Voice Wake, Spotlight
- [sandboxing.md](../04-security/sandboxing.md) — Sandboxing exec calls on nodes
- [error-codes-reference.md](../02-error-fixes/error-codes-reference.md) — Full error code catalog
