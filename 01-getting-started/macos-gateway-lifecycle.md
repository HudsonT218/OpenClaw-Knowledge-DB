# Gateway Lifecycle on macOS

The macOS app **manages the Gateway via launchd** by default. It does not spawn the Gateway as a direct child process. On startup it tries to attach to an already-running Gateway on the configured port; if none is reachable, it enables the launchd service via the external `openclaw` CLI.

---

## Default Behavior: launchd

- The app installs a per-user **LaunchAgent** labeled `ai.openclaw.gateway`
  - With named profiles (`--profile` / `OPENCLAW_PROFILE`): labeled `ai.openclaw.<profile>`
  - Legacy `com.openclaw.*` labels are supported for backward compatibility
- When Local mode is enabled, the app ensures the LaunchAgent is loaded and starts the Gateway if needed
- Logs written to the launchd gateway log path (visible in Debug Settings)

**Common launchd commands:**

```bash
launchctl kickstart -k gui/$UID/ai.openclaw.gateway
launchctl bootout gui/$UID/ai.openclaw.gateway
```

Replace the label with `ai.openclaw.<profile>` when running a named profile.

---

## Unsigned Dev Builds

`scripts/restart-mac.sh --no-sign` is for fast local builds without signing keys. It writes `~/.openclaw/disable-launchagent` to prevent launchd from pointing at an unsigned relay binary.

Signed runs of `scripts/restart-mac.sh` clear this override if the marker is present.

**Manual reset:**
```bash
rm ~/.openclaw/disable-launchagent
```

---

## Attach-Only Mode

To force the macOS app to **never install or manage launchd**, launch with `--attach-only` (or `--no-launchd`). This:
- Sets `~/.openclaw/disable-launchagent`
- App only attaches to an already-running Gateway

You can toggle the same behavior in **Debug Settings**.

---

## Remote Mode

Remote mode never starts a local Gateway. The app uses an SSH tunnel to the remote host and connects over that tunnel.

---

## Why launchd (Not Child Process)

| Benefit | Explanation |
|---------|-------------|
| Auto-start at login | launchd KeepAlive handles restarts |
| Predictable supervision | Crash restart semantics built in |
| Consistent logs | Named log path, visible in Debug Settings |

Child-process mode (Gateway spawned directly by the app) is **not in use** today. For tighter coupling to the UI during development, run the Gateway manually in a terminal.

---

## Related

- [macOS bundled gateway](macos-bundled-gateway.md) — external CLI requirement, LaunchAgent management
- [macOS overview](macos-overview.md) — local/remote modes, capabilities
