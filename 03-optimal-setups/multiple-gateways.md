# Multiple Gateways

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/multiple-gateways.md

## Overview

Most setups should use **one Gateway** — a single Gateway can handle multiple messaging connections and agents. Run separate Gateways only when you need stronger isolation or redundancy (e.g., a rescue bot).

---

## Isolation Requirements

These **must** be unique per instance to avoid config races and port conflicts:

| Setting | Description |
|---------|-------------|
| `OPENCLAW_CONFIG_PATH` | Per-instance config file |
| `OPENCLAW_STATE_DIR` | Per-instance sessions, creds, caches |
| `agents.defaults.workspace` | Per-instance workspace root |
| `gateway.port` (or `--port`) | Unique port per instance |
| Derived ports | Browser/canvas ports must not overlap |

---

## Recommended: Profiles (`--profile`)

Profiles auto-scope `OPENCLAW_STATE_DIR` + `OPENCLAW_CONFIG_PATH` and suffix service names:

```bash
# Main instance
openclaw --profile main setup
openclaw --profile main gateway --port 18789

# Rescue/secondary instance
openclaw --profile rescue setup
openclaw --profile rescue gateway --port 19001
```

Install as persistent services:

```bash
openclaw --profile main gateway install
openclaw --profile rescue gateway install
```

---

## Rescue-Bot Guide

Run a second Gateway on the same host for debugging the primary bot when it's down.

**Port spacing:** Leave at least 20 ports between base ports so browser/canvas/CDP derived ports never collide (e.g., 18789 and 19789).

### Setup

```bash
# Main bot (existing or fresh)
openclaw onboard
openclaw gateway install

# Rescue bot
openclaw --profile rescue onboard
# Notes:
# - workspace name will be suffixed with -rescue by default
# - Port: choose 19789 or similar (at least 20 away from main)
# - Rest of onboarding is the same

# Install as service
openclaw --profile rescue gateway install
```

---

## Port Mapping (Derived Ports)

Base port = `gateway.port` (or `OPENCLAW_GATEWAY_PORT` / `--port`)

| Service | Derived Port |
|---------|-------------|
| Browser control service | base + 2 (loopback only) |
| Canvas host | Same port as `gateway.port` (Gateway HTTP server) |
| Browser profile CDP | Auto-allocate from `browser.controlPort + 9 .. + 108` |

If you override any of these in config or env, keep them unique per instance.

---

## Browser/CDP Notes

Common footgun with multiple instances:

- **Do not** pin `browser.cdpUrl` to the same value on multiple instances
- Each instance needs its own browser control port and CDP range (derived from its gateway port)
- For explicit CDP ports: set `browser.profiles.<name>.cdpPort` per instance
- For remote Chrome: use `browser.profiles.<name>.cdpUrl` (per profile, per instance)

---

## Manual Environment Variables

```bash
# Instance 1
OPENCLAW_CONFIG_PATH=~/.openclaw/main.json \
OPENCLAW_STATE_DIR=~/.openclaw-main \
openclaw gateway --port 18789

# Instance 2
OPENCLAW_CONFIG_PATH=~/.openclaw/rescue.json \
OPENCLAW_STATE_DIR=~/.openclaw-rescue \
openclaw gateway --port 19001
```

---

## Status and Health Checks

```bash
# Check each instance
openclaw --profile main gateway status --deep
openclaw --profile rescue gateway status --deep
openclaw --profile rescue gateway probe
openclaw --profile main status
openclaw --profile rescue status
openclaw --profile rescue browser status
```

**Notes:**
- `gateway status --deep` catches stale launchd/systemd/schtasks services from older installs
- `gateway probe` warning "multiple reachable gateways detected" is expected when running multiple intentional instances

---

## Related Topics
- [gateway-administration.md](gateway-administration.md) — Gateway CLI reference
- [linux-setup.md](../01-getting-started/linux-setup.md) — Linux service install
- [docker-deployment.md](../01-getting-started/docker-deployment.md) — Docker-based isolation
