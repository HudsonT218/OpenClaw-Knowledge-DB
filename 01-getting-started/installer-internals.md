# Installer Internals

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/installer.md

## Overview

OpenClaw ships three installer scripts, all served from `openclaw.ai`. This reference covers each script's flow, flags, and environment variables.

| Script | Platform | What It Does |
|--------|----------|--------------|
| `install.sh` | macOS / Linux / WSL | Installs Node if needed, installs OpenClaw via npm (default) or git, and can run onboarding |
| `install-cli.sh` | macOS / Linux / WSL | Installs Node + OpenClaw into a local prefix (`~/.openclaw`) with npm or git checkout modes. No root required |
| `install.ps1` | Windows (PowerShell) | Installs Node if needed, installs OpenClaw via npm (default) or git, and can run onboarding |

---

## install.sh

Recommended for most interactive installs on macOS/Linux/WSL.

### Quick Command

```bash
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash
```

### Flow

1. **Detect OS** — Supports macOS and Linux (including WSL). Installs Homebrew if missing on macOS.
2. **Ensure Node.js 24 by default** — Checks Node version and installs Node 24 if needed (Homebrew on macOS, NodeSource setup scripts on Linux). Node 22 LTS (`22.14+`) remains supported.
3. **Ensure Git** — Installs Git if missing.
4. **Install OpenClaw**:
   - `npm` method (default): global npm install
   - `git` method: clone/update repo, install deps with pnpm, build, then install wrapper at `~/.local/bin/openclaw`
5. **Post-install tasks**:
   - Refreshes a loaded gateway service (`openclaw gateway install --force`, then restart)
   - Runs `openclaw doctor --non-interactive` on upgrades and git installs
   - Attempts onboarding when appropriate (TTY available, onboarding not disabled)
   - Defaults `SHARP_IGNORE_GLOBAL_LIBVIPS=1`

### Source Checkout Detection

If run inside an OpenClaw checkout (`package.json` + `pnpm-workspace.yaml`), the script offers:
- use checkout (`git`), or
- use global install (`npm`)

If no TTY is available and no install method is set, it defaults to `npm` and warns. The script exits with code `2` for invalid method selection.

### Examples

```bash
# Default
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash

# Skip onboarding
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash -s -- --no-onboard

# Git install
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash -s -- --install-method git

# GitHub main via npm
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash -s -- --version main

# Dry run
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash -s -- --dry-run
```

### Flags Reference

| Flag | Description |
|------|-------------|
| `--install-method npm\|git` | Choose install method (default: `npm`). Alias: `--method` |
| `--npm` | Shortcut for npm method |
| `--git` | Shortcut for git method. Alias: `--github` |
| `--version <version\|dist-tag\|spec>` | npm version, dist-tag, or package spec (default: `latest`) |
| `--beta` | Use beta dist-tag if available, else fallback to `latest` |
| `--git-dir <path>` | Checkout directory (default: `~/openclaw`). Alias: `--dir` |
| `--no-git-update` | Skip `git pull` for existing checkout |
| `--no-prompt` | Disable prompts |
| `--no-onboard` | Skip onboarding |
| `--onboard` | Enable onboarding |
| `--dry-run` | Print actions without applying changes |
| `--verbose` | Enable debug output (`set -x`, npm notice-level logs) |
| `--help` | Show usage (`-h`) |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENCLAW_INSTALL_METHOD=git\|npm` | Install method |
| `OPENCLAW_VERSION=latest\|next\|main\|<semver>\|<spec>` | npm version, dist-tag, or package spec |
| `OPENCLAW_BETA=0\|1` | Use beta if available |
| `OPENCLAW_GIT_DIR=<path>` | Checkout directory |
| `OPENCLAW_GIT_UPDATE=0\|1` | Toggle git updates |
| `OPENCLAW_NO_PROMPT=1` | Disable prompts |
| `OPENCLAW_NO_ONBOARD=1` | Skip onboarding |
| `OPENCLAW_DRY_RUN=1` | Dry run mode |
| `OPENCLAW_VERBOSE=1` | Debug mode |
| `OPENCLAW_NPM_LOGLEVEL=error\|warn\|notice` | npm log level |
| `SHARP_IGNORE_GLOBAL_LIBVIPS=0\|1` | Control sharp/libvips behavior (default: `1`) |

---

## install-cli.sh

Designed for environments where you want everything under a local prefix (default `~/.openclaw`) with no system Node dependency.

### Quick Command

```bash
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash
```

### Flow

1. **Install local Node runtime** — Downloads a pinned supported Node LTS tarball to `<prefix>/tools/node-v<version>` and verifies SHA-256.
2. **Ensure Git** — Installs via apt/dnf/yum on Linux or Homebrew on macOS if missing.
3. **Install OpenClaw under prefix**:
   - `npm` method (default): installs under the prefix, writes wrapper to `<prefix>/bin/openclaw`
   - `git` method: clones/updates a checkout, writes wrapper to same location
4. **Refresh loaded gateway service** — If a gateway service is already loaded, runs `openclaw gateway install --force`, then restart, and probes gateway health.

### Examples

```bash
# Default
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash

# Custom prefix + version
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash -s -- --prefix /opt/openclaw --version latest

# Git install
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash -s -- --install-method git --git-dir ~/openclaw

# Automation JSON output
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash -s -- --json --prefix /opt/openclaw

# Run onboarding
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash -s -- --onboard
```

### Flags Reference

| Flag | Description |
|------|-------------|
| `--prefix <path>` | Install prefix (default: `~/.openclaw`) |
| `--install-method npm\|git` | Choose install method (default: `npm`) |
| `--npm` | Shortcut for npm method |
| `--git`, `--github` | Shortcut for git method |
| `--git-dir <path>` | Git checkout directory (default: `~/openclaw`) |
| `--version <ver>` | OpenClaw version or dist-tag (default: `latest`) |
| `--node-version <ver>` | Node version (default: `22.22.0`) |
| `--json` | Emit NDJSON events |
| `--onboard` | Run `openclaw onboard` after install |
| `--no-onboard` | Skip onboarding (default) |
| `--set-npm-prefix` | On Linux, force npm prefix to `~/.npm-global` if current prefix is not writable |
| `--help` | Show usage (`-h`) |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENCLAW_PREFIX=<path>` | Install prefix |
| `OPENCLAW_INSTALL_METHOD=git\|npm` | Install method |
| `OPENCLAW_VERSION=<ver>` | OpenClaw version or dist-tag |
| `OPENCLAW_NODE_VERSION=<ver>` | Node version |
| `OPENCLAW_GIT_DIR=<path>` | Git checkout directory |
| `OPENCLAW_GIT_UPDATE=0\|1` | Toggle git updates |
| `OPENCLAW_NO_ONBOARD=1` | Skip onboarding |
| `OPENCLAW_NPM_LOGLEVEL=error\|warn\|notice` | npm log level |
| `SHARP_IGNORE_GLOBAL_LIBVIPS=0\|1` | Control sharp/libvips behavior (default: `1`) |

---

## install.ps1

### Quick Command

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### Flow

1. **Ensure PowerShell + Windows environment** — Requires PowerShell 5+.
2. **Ensure Node.js 24 by default** — Attempts install via winget, then Chocolatey, then Scoop. Node 22 LTS (`22.14+`) remains supported.
3. **Install OpenClaw**:
   - `npm` method (default): global npm install using selected `-Tag`
   - `git` method: clone/update repo, install/build with pnpm, install wrapper at `%USERPROFILE%\.local\bin\openclaw.cmd`
4. **Post-install tasks**:
   - Adds needed bin directory to user PATH when possible
   - Refreshes a loaded gateway service
   - Runs `openclaw doctor --non-interactive` on upgrades and git installs

### Examples

```powershell
# Default
iwr -useb https://openclaw.ai/install.ps1 | iex

# Git install
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -InstallMethod git

# GitHub main via npm
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -Tag main

# Custom git directory
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -InstallMethod git -GitDir "C:\openclaw"

# Dry run
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -DryRun
```

### Flags Reference

| Flag | Description |
|------|-------------|
| `-InstallMethod npm\|git` | Install method (default: `npm`) |
| `-Tag <tag\|version\|spec>` | npm dist-tag, version, or package spec (default: `latest`) |
| `-GitDir <path>` | Checkout directory (default: `%USERPROFILE%\openclaw`) |
| `-NoOnboard` | Skip onboarding |
| `-NoGitUpdate` | Skip `git pull` |
| `-DryRun` | Print actions only |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENCLAW_INSTALL_METHOD=git\|npm` | Install method |
| `OPENCLAW_GIT_DIR=<path>` | Checkout directory |
| `OPENCLAW_NO_ONBOARD=1` | Skip onboarding |
| `OPENCLAW_GIT_UPDATE=0` | Disable git pull |
| `OPENCLAW_DRY_RUN=1` | Dry run mode |

---

## CI and Automation

Use non-interactive flags/env vars for predictable CI runs.

```bash
# install.sh (non-interactive npm)
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash -s -- --no-prompt --no-onboard

# install-cli.sh (JSON output for automation)
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install-cli.sh | bash -s -- --json --prefix /opt/openclaw
```

---

## Troubleshooting

**`openclaw` not found after install** — Usually a PATH issue. See [Node.js install guide](install-nodejs.md#troubleshooting).

**npm EACCES on Linux** — Some Linux setups point npm global prefix to root-owned paths. `install.sh` can switch prefix to `~/.npm-global` and append PATH exports to shell rc files.

**sharp/libvips issues** — The scripts default `SHARP_IGNORE_GLOBAL_LIBVIPS=1` to avoid sharp building against system libvips. Override: `SHARP_IGNORE_GLOBAL_LIBVIPS=0 curl ... | bash`

**Windows: "npm error spawn git / ENOENT"** — Install Git for Windows, reopen PowerShell, rerun installer.

**Windows: "openclaw is not recognized"** — Run `npm config get prefix` and add that directory to user PATH, then reopen PowerShell.

---

## Related Docs

- [Installation Overview](installation.md) — all installation methods
- [Updating Guide](updating-guide.md) — keeping OpenClaw up to date
- [Windows Setup](windows-setup.md) — WSL2 and native Windows setup
