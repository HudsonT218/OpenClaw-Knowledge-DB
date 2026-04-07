# macOS Companion App

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/macos
- https://docs.openclaw.ai/platforms

## Overview

The **OpenClaw macOS Companion** is a menu-bar app that owns macOS permissions, manages or attaches to the Gateway, and exposes macOS capabilities (Canvas, Camera, Screen Recording, `system.run`) to the agent as a node.

---

## What It Does

- Shows native notifications and status in the menu bar
- Owns TCC prompts (Notifications, Accessibility, Screen Recording, Microphone, Speech Recognition, Automation/AppleScript)
- Runs or connects to the Gateway (local or remote)
- Exposes macOS-only tools: Canvas, Camera, Screen Recording, `system.run`
- Starts the local node host service in **remote** mode (launchd), stops it in **local** mode
- Optionally hosts **PeekabooBridge** for UI automation
- Installs the global CLI (`openclaw`) on request via npm, pnpm, or bun (prefers npm → pnpm → bun)

---

## Local vs Remote Mode

| Mode | Behavior |
|------|----------|
| **Local** (default) | Attaches to a running local Gateway; enables the launchd service via `openclaw gateway install` if not running |
| **Remote** | Connects to a Gateway over SSH/Tailscale; starts the local **node host service** so the remote Gateway can reach this Mac |

Gateway discovery in remote mode prefers Tailscale MagicDNS names over raw tailnet IPs, so the Mac app recovers more reliably when tailnet IPs change.

---

## Launchd Control

The app manages a per-user LaunchAgent labeled `ai.openclaw.gateway` (or `ai.openclaw.<profile>` with `--profile`/`OPENCLAW_PROFILE`).

```bash
# Restart the service
launchctl kickstart -k gui/$UID/ai.openclaw.gateway

# Stop the service
launchctl bootout gui/$UID/ai.openclaw.gateway

# Install if not present
openclaw gateway install
```

Replace the label with `ai.openclaw.<profile>` when running a named profile.

---

## Node Capabilities (macOS)

The macOS app presents itself as a node with these command families:

| Command | Description |
|---------|-------------|
| `canvas.present` | Show a URL or file in the Canvas WebView |
| `canvas.navigate` | Navigate the Canvas to a URL |
| `canvas.eval` | Evaluate JavaScript in the Canvas |
| `canvas.snapshot` | Take a screenshot |
| `canvas.a2ui.*` | Push A2UI content to Canvas |
| `camera.snap` | Take a photo |
| `camera.clip` | Record a video clip |
| `screen.record` | Record the screen |
| `system.run` | Run shell commands (TCC gated) |
| `system.notify` | Show native notification |

The node reports a `permissions` map (e.g., `screenRecording`, `accessibility`) visible via `openclaw nodes describe --node <id> --json`.

### Node Service + App IPC (Remote Mode)

```
Gateway -> Node Service (WS)
                 |  IPC (UDS + token + HMAC + TTL)
                 v
             Mac App (UI + TCC + system.run)
```

---

## Exec Approvals (system.run)

`system.run` is controlled by **Exec approvals** in the macOS app (Settings → Exec approvals). Stored at `~/.openclaw/exec-approvals.json`:

```json
{
  "version": 1,
  "defaults": {
    "security": "deny",
    "ask": "on-miss"
  },
  "agents": {
    "main": {
      "security": "allowlist",
      "ask": "on-miss",
      "allowlist": [{ "pattern": "/opt/homebrew/bin/rg" }]
    }
  }
}
```

**Security rules:**
- Allowlist entries are glob patterns for resolved binary paths
- Shell control/expansion syntax (`&&`, `||`, `;`, `|`, backtick, `$`, `<`, `>`, `(`, `)`) is treated as an allowlist miss → requires explicit approval
- "Always Allow" in the prompt adds the command to the allowlist
- Environment overrides filter out `PATH`, `DYLD_*`, `LD_*`, `NODE_OPTIONS`, `PYTHON*`, `PERL*`, `RUBYOPT`, `SHELLOPTS`, `PS4`
- Shell wrappers (`bash|sh|zsh ... -c/-lc`) restrict `--env` to `TERM`, `LANG`, `LC_*`, `COLORTERM`, `NO_COLOR`, `FORCE_COLOR`

---

## Deep Links

The app registers the `openclaw://` URL scheme.

### `openclaw://agent`

Triggers a Gateway `agent` request:

```bash
open 'openclaw://agent?message=Hello%20from%20deep%20link'
open 'openclaw://agent?message=Run%20backup&key=YOUR_UNATTENDED_KEY'
```

**Query parameters:**
- `message` (required)
- `sessionKey` (optional)
- `thinking` (optional)
- `deliver` / `to` / `channel` (optional)
- `timeoutSeconds` (optional)
- `key` (optional — unattended mode key for personal automations)

**Safety:**
- Without `key`: app prompts for confirmation, enforces message length limit, ignores `deliver`/`to`/`channel`
- With a valid `key`: run is unattended (use for personal automations only)

---

## Onboarding Flow

1. Install and launch **OpenClaw.app**
2. Complete the permissions checklist (TCC prompts)
3. Ensure **Local** mode is active and the Gateway is running
4. Install the CLI if you want terminal access (app can do this via npm/pnpm/bun)

---

## State Dir Placement

**Avoid** putting OpenClaw state dir in iCloud or other cloud-synced folders (adds latency, file-lock/sync races for sessions and credentials).

```bash
# Recommended: local non-synced path
OPENCLAW_STATE_DIR=~/.openclaw
```

`openclaw doctor` warns if state is under `~/Library/Mobile Documents/com~apple~CloudDocs/...` or `~/Library/CloudStorage/...`.

---

## Remote Connection (SSH Tunnels)

In Remote mode, the app opens an SSH tunnel so local UI components talk to a remote Gateway as if it were on localhost.

**Control tunnel (Gateway WebSocket port):**
- Local port: Gateway port (default `18789`), always stable
- SSH shape: `ssh -N -L <local>:127.0.0.1:<remote>` with BatchMode + ExitOnForwardFailure + keepalive
- The gateway sees the node IP as `127.0.0.1` (use Direct ws/wss transport if you need the real client IP)

---

## Debug Gateway Connectivity

```bash
cd apps/macos
swift run openclaw-mac connect --json
swift run openclaw-mac discover --timeout 3000 --json
```

**Connect options:** `--url`, `--mode <local|remote>`, `--probe`, `--timeout`, `--json`
**Discovery options:** `--include-local`, `--timeout`, `--json`

Compare against `openclaw gateway discover --json` to see whether the macOS app's discovery differs from the Node CLI.

---

## Build Notes

```bash
cd apps/macos && swift build
swift run OpenClaw     # or open in Xcode
scripts/package-mac-app.sh   # package the .app
```
