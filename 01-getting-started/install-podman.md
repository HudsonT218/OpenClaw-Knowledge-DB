# Podman Deployment

Run OpenClaw Gateway in a rootless Podman container managed by a non-root user.

## Architecture

```
Podman container (gateway)
  ↕ bind-mounts
~/.openclaw/          ← persistent state (survives container replacement)
  openclaw.json
  .env                ← OPENCLAW_GATEWAY_TOKEN
  workspace/

openclaw CLI (host)   ← control plane
  openclaw --container openclaw <command>
```

The host `openclaw` CLI is the control plane. All day-to-day operations (status, config, sessions, devices) run from the host, targeting the container via `--container`.

## Prerequisites

**Required:**
- Podman in rootless mode
- OpenClaw CLI installed on the host

**Optional:**
- `systemd --user` (for Quadlet auto-start on Linux)
- `sudo` access (for `loginctl enable-linger` on headless hosts)

## Quick start

**Step 1 — One-time setup:**

```bash
./scripts/podman/setup.sh
```

The setup script:
- Builds or pulls the OpenClaw image (controlled by `OPENCLAW_IMAGE` / `OPENCLAW_PODMAN_IMAGE`)
- Creates `~/.openclaw/openclaw.json` with `gateway.mode: "local"`
- Generates `~/.openclaw/.env` with `OPENCLAW_GATEWAY_TOKEN`

**Step 2 — Launch container:**

```bash
./scripts/podman/run.sh
# or: OPENCLAW_CONTAINER=openclaw ./scripts/podman/run.sh
```

**Step 3 — Onboard (first run only):**

Open `http://127.0.0.1:18789/` in a browser to run the onboarding wizard, or use the CLI:

```bash
openclaw onboard
```

**Step 4 — Manage via host CLI:**

```bash
export OPENCLAW_CONTAINER=openclaw
openclaw gateway status --deep
openclaw dashboard --no-open
```

## Quadlet (Linux — systemd user service)

Quadlet wraps the container as a systemd user service with auto-restart.

**Enable Quadlet during setup:**
```bash
./scripts/podman/setup.sh --quadlet
# or: OPENCLAW_PODMAN_QUADLET=1 ./scripts/podman/setup.sh
```

Service file: `~/.config/containers/systemd/openclaw.container`

**Manage the service:**
```bash
systemctl --user start openclaw.service
systemctl --user stop openclaw.service
systemctl --user status openclaw.service
journalctl --user -u openclaw.service -f
```

After editing the service file: `systemctl --user daemon-reload` then restart.

**Headless hosts** — enable linger so the service runs without an active login session:
```bash
sudo loginctl enable-linger "$(whoami)"
```

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENCLAW_PODMAN_CONTAINER` | `openclaw` | Container name |
| `OPENCLAW_PODMAN_IMAGE` / `OPENCLAW_IMAGE` | — | Image to use |
| `OPENCLAW_PODMAN_GATEWAY_HOST_PORT` | `18789` | Gateway port on host |
| `OPENCLAW_PODMAN_BRIDGE_HOST_PORT` | `18790` | Bridge port on host |
| `OPENCLAW_PODMAN_PUBLISH_HOST` | `127.0.0.1` | Published host address |
| `OPENCLAW_GATEWAY_BIND` | `lan` | Gateway bind mode |
| `OPENCLAW_PODMAN_USERNS` | — | User namespace (`keep-id`, `auto`, or `host`) |

**Build-time variables:**
- `OPENCLAW_DOCKER_APT_PACKAGES` — extra APT packages to install in image
- `OPENCLAW_EXTENSIONS` — pre-install dependencies

## Persistent state

State directories are bind-mounted into the container:

| Host path | Container path |
|-----------|---------------|
| `~/.openclaw` | `/home/node/.openclaw` |
| `~/.openclaw/workspace` | `/home/node/.openclaw/workspace` |

`openclaw.json`, `auth-profiles.json`, channel/provider state, sessions, and workspace all survive container replacement.

## Security model

- Containers run with `--userns=keep-id` — UID/GID matches host user
- SELinux: `:Z` mount suffix auto-applied on enforcing/permissive systems
- Published ports default to `127.0.0.1` only (no public exposure)
- Quadlet defaults: `OPENCLAW_NO_RESPAWN=1`, `Restart=on-failure`, `TimeoutStartSec=300`

## Tailscale integration

For HTTPS or remote access:
- Keep `OPENCLAW_PODMAN_PUBLISH_HOST=127.0.0.1`
- Use host-managed `tailscale serve` (preferred over gateway-managed)
- macOS: prefer Tailscale access over localhost for device auth

## Operational commands

```bash
# Container logs
podman logs -f openclaw

# Stop / remove
podman stop openclaw
podman rm -f openclaw

# Host CLI targeting container
openclaw --container openclaw gateway status --deep
openclaw --container openclaw dashboard --no-open
```

Updates require rebuilding/pulling the image and restarting the container (update commands with `--container` flag will fail — this is expected).

## Troubleshooting

| Problem | Cause / Fix |
|---------|-------------|
| Permission denied on bind mounts | `--userns=keep-id` requires host paths owned by current user — `chown -R $(id -u):$(id -g) ~/.openclaw` |
| Gateway won't start | Missing `gateway.mode=local` in config; setup script creates this automatically |
| CLI not targeting container | Export `OPENCLAW_CONTAINER=openclaw` or use `--container openclaw` explicitly |
| Update command fails | Expected — rebuild image, then restart container/service |
| Quadlet service not starting | Run `systemctl --user daemon-reload` and restart; headless: run `loginctl enable-linger` |

## See also

- [Docker deployment](docker-deployment.md) — alternative container approach
- [Linux setup](linux-setup.md)
- [Gateway troubleshooting](../03-optimal-setups/gateway-troubleshooting.md)
