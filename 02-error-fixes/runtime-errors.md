# Runtime Errors

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/configuration

## Overview

Errors that occur after OpenClaw is installed and during Gateway or agent operation.

---

## Error: Gateway Not Starting / Config Validation Failure

**Symptom**: Gateway refuses to start. Logs show schema validation errors.

**Cause**: OpenClaw only accepts configurations that fully match the JSON5 schema. Unknown keys, malformed types, or invalid values cause the Gateway to refuse to start.

**Fix**:
```bash
# Diagnose
openclaw doctor

# Auto-repair common issues
openclaw doctor --fix
# or
openclaw doctor --yes

# Check logs while Gateway is down
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"
```

**Note**: The only root-level key exception is `$schema` (string) for editor tooling.

**Prevention**: Edit config via `openclaw configure` or the Control UI form instead of direct JSON editing. Always run `openclaw doctor` after manual edits.

---

## Error: `openclaw doctor` Reports Issues

**Symptom**: `openclaw doctor` shows warnings or errors.

**Fix**: Follow the reported issues. Common repairs:
- Missing workspace directory — auto-created by doctor
- Invalid model reference — update to `provider/model` format
- Stale service registration — doctor re-registers the daemon

---

## Error: Gateway Port Already in Use

**Symptom**:
```
Error: listen EADDRINUSE :::18789
```

**Cause**: Another process is using port 18789, or a stale gateway process is running.

**Fix**:
```bash
# Check gateway status
openclaw gateway status

# If showing as running but broken:
openclaw gateway restart

# If a stale process exists:
lsof -ti:18789 | xargs kill -9
openclaw gateway start
```

**Alternative**: Change the port in config:
```json5
{
  gateway: { port: 18790 }
}
```

---

## Error: Heartbeat Keeps Skipping

**Symptom**: Heartbeat tasks never run; logs show `skip`.

**Common skip reasons**:
| Skip Reason | Meaning |
|-------------|---------|
| `quiet-hours` | Outside the configured active-hours window |
| `empty-heartbeat-file` | `HEARTBEAT.md` exists but only contains blank/header scaffolding |
| `no-tasks-due` | Task mode active but no task intervals are due yet |
| `alerts-disabled` | All heartbeat visibility is disabled (`showOk`, `showAlerts`, `useIndicator` all off) |

**Fix**:
```bash
# Check heartbeat config
openclaw config get agents.defaults.heartbeat

# Set heartbeat interval
openclaw config set agents.defaults.heartbeat.every "2h"

# Ensure HEARTBEAT.md has actual tasks (not just scaffolding)
cat ~/.openclaw/workspace/HEARTBEAT.md
```

**Note**: In task mode, due timestamps only advance after a real heartbeat run completes. Skipped runs do not mark tasks as completed.

---

## Error: Custom Control UI Not Loading

**Symptom**: Dashboard shows blank page or fails to connect after setting a custom `controlUi.root`.

**Fix**:
```bash
# Ensure the directory has index.html and static assets
ls -la ~/.openclaw/control-ui-custom/

# Restart gateway after config change
openclaw gateway restart

# Reopen dashboard
openclaw dashboard
```

Config to set a custom UI:
```json5
{
  gateway: {
    controlUi: {
      enabled: true,
      root: "$HOME/.openclaw/control-ui-custom"
    }
  }
}
```

---

## Error: Agent Run Stuck / Won't Stop

**Symptom**: Agent is running a task and won't respond or complete.

**Fix (in chat)**:
```
/abort      # abort the current run
/stop       # stop the agent
```

**Fix (CLI)**:
```bash
openclaw sessions list
openclaw sessions abort <session-id>
```

---

## Error: Config Hot Reload Not Working

**Symptom**: Changes to `~/.openclaw/openclaw.json` don't take effect.

**Cause**: Some config changes require a restart (not hot-reloadable).

**What hot-reloads vs requires restart**:
- Hot-applies: model settings, channel config, heartbeat, most agent defaults
- Requires restart: port changes, daemon/service config, plugin registration

**Fix**:
```bash
openclaw gateway restart
```

---

## Related Topics
- [common-errors.md](common-errors.md) — Quick reference
- [connection-errors.md](connection-errors.md) — Channel connectivity
- [model-errors.md](model-errors.md) — Model and auth errors
- [../03-optimal-setups/software-config.md](../03-optimal-setups/software-config.md) — Config best practices
