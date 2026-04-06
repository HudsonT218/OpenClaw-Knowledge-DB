# Installation

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install
- https://github.com/openclaw/openclaw (README.md)

## Overview

OpenClaw supports multiple install methods. The recommended path is the installer script, which auto-detects your OS, installs Node if needed, and launches the onboarding wizard. All methods end with `openclaw onboard --install-daemon` to configure and start the Gateway.

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Node.js | 22.14+ | 24 (LTS) |
| OS | macOS, Linux, Windows (WSL2) | macOS or Linux |
| RAM | 512 MB | 2 GB+ |
| Disk | ~500 MB | 1 GB+ |

**Windows note**: Both native Windows and WSL2 are supported. WSL2 is more stable and recommended for the full feature set. See the Windows platform guide.

## Method 1: Installer Script (Recommended)

### macOS / Linux / WSL2

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Windows (PowerShell)

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### Install without running onboarding immediately

```bash
# macOS/Linux
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard

# Windows
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -NoOnboard
```

## Method 2: Local Prefix Installer

Keeps OpenClaw and Node under a local prefix (`~/.openclaw`) without a system-wide Node install:

```bash
curl -fsSL https://openclaw.ai/install-cli.sh | bash
```

## Method 3: npm / pnpm / bun

### npm

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

**Troubleshooting sharp build errors (npm)**:
```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest
```

### pnpm

```bash
pnpm add -g openclaw@latest
pnpm approve-builds -g    # Required — approve build scripts
openclaw onboard --install-daemon
```

> pnpm requires explicit approval for packages with build scripts. Run `pnpm approve-builds -g` after the first install.

### bun

```bash
bun add -g openclaw@latest
openclaw onboard --install-daemon
```

> Bun is supported for the CLI install. For the Gateway runtime, Node remains the recommended daemon runtime.

## Method 4: Install from GitHub Main (Bleeding Edge)

```bash
npm install -g github:openclaw/openclaw#main
```

## Method 5: From Source (Contributors)

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install && pnpm ui:build && pnpm build
pnpm link --global
openclaw onboard --install-daemon
```

Or use without linking:
```bash
pnpm openclaw ...
```

## Method 6: Git Checkout Install (for AI agents to debug)

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method git
```

This installs from a git checkout, allowing AI agents (Claude Code, Codex) to read source code and reason about the exact version you're running.

## Method 7: Containers and Package Managers

| Method | Notes |
|--------|-------|
| Docker | `docs.openclaw.ai/install/docker` — containerized/headless deployments |
| Podman | Rootless container alternative to Docker |
| Nix | `github.com/openclaw/nix-openclaw` — declarative flake install |
| Ansible | Automated fleet provisioning |

## Verify the Install

```bash
openclaw --version      # confirm CLI is available
openclaw doctor         # check for config issues
openclaw gateway status # verify Gateway is running
```

## Post-Install

After installing, run onboarding:
```bash
openclaw onboard --install-daemon
```

This configures:
1. Model provider and API key
2. Gateway as a launchd (macOS) / systemd (Linux) user service
3. Channels (WhatsApp, Telegram, Discord, etc.)
4. Workspace

## Update

```bash
openclaw update
# or
npm install -g openclaw@latest
```

See: [Updating docs](https://docs.openclaw.ai/install/updating)

## Uninstall

```bash
openclaw uninstall
```

This stops the Gateway service and removes the CLI. Config and state in `~/.openclaw` are preserved unless you pass `--purge`.

## Related Topics
- [initial-setup.md](initial-setup.md) — Running onboarding after install
- [first-run-guide.md](first-run-guide.md) — Complete beginner walkthrough
- [../02-error-fixes/installation-errors.md](../02-error-fixes/installation-errors.md) — Install error fixes
- [../03-optimal-setups/environment-variables.md](../03-optimal-setups/environment-variables.md) — Env var overrides
