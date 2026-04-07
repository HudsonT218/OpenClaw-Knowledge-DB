# ClawDock: Docker Helper Layer

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/clawdock.md (2026-04-07)

---

## Overview

ClawDock is a shell utility layer that wraps `docker compose` commands into convenient short aliases for managing OpenClaw Docker deployments. Instead of typing lengthy `docker compose exec openclaw openclaw ...` commands, you use short functions like `claw status` or `claw logs`.

---

## Installation

```bash
# Download and install
curl -fsSL https://openclaw.ai/clawdock/install.sh | bash

# Source in your shell
echo 'source ~/.clawdock/clawdock.sh' >> ~/.bashrc
source ~/.bashrc
```

> **Note:** If you have an older installation from a different path, reinstall from the updated location.

---

## First-Time Workflow

```bash
claw start          # Start the gateway container
claw token set      # Configure the gateway auth token
claw dashboard      # Open Control UI in browser
```

If pairing is needed:

```bash
claw pairs          # List pending device pairings
claw approve        # Approve a pending pairing
```

---

## Command Reference

### Basic Operations

| Command | Description |
|---------|-------------|
| `claw start` | Start the gateway (docker compose up -d) |
| `claw stop` | Stop the gateway |
| `claw restart` | Restart the gateway |
| `claw status` | Show gateway running status |
| `claw logs` | Tail gateway logs |
| `claw logs -f` | Follow logs in real time |

### Container Access

| Command | Description |
|---------|-------------|
| `claw shell` | Open bash shell inside the container |
| `claw run <cmd>` | Run arbitrary command inside container |
| `claw cli <args>` | Run `openclaw <args>` inside container |

### Web UI & Pairing

| Command | Description |
|---------|-------------|
| `claw dashboard` | Open Control UI |
| `claw pairs` | List pending device pairings |
| `claw approve` | Approve a pending pairing |

### Setup & Maintenance

| Command | Description |
|---------|-------------|
| `claw token set` | Configure gateway auth token |
| `claw update` | Pull latest image and restart |
| `claw rebuild` | Rebuild container from source |
| `claw clean` | Remove containers and volumes |

### Utilities

| Command | Description |
|---------|-------------|
| `claw health` | Run health check |
| `claw token show` | Display current auth token |
| `claw config` | Open openclaw.json for editing |
| `claw cd` | Navigate to the OpenClaw directory |

---

## Configuration Locations

ClawDock manages configuration across multiple locations:

| Location | Purpose |
|----------|---------|
| Project `.env` | Docker-specific values (port, image tag) |
| `~/.openclaw/.env` | Provider API keys and secrets |
| `~/.openclaw/agents/<id>/agent/auth-profiles.json` | OAuth credentials |
| `~/.openclaw/openclaw.json` | Gateway behavior config |

---

## Notes

- ClawDock is optional — all operations can be performed with raw `docker compose` commands.
- The `claw cli` command is equivalent to `docker compose exec openclaw openclaw`.
- State persists in `~/.openclaw` regardless of container lifecycle — safe to `claw rebuild`.

---

## Related

- [Docker Deployment](docker-deployment.md)
- [Install Podman](install-podman.md)
- [Gateway Administration](../03-optimal-setups/gateway-administration.md)
