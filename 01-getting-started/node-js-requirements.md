# Node.js Requirements

**Last Updated**: 2026-04-07 (Session 38)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/node.md (2026-04-07 — scraped directly)

## Overview

OpenClaw requires **Node 22.14 or newer**. **Node 24 is the default and recommended runtime** for installs, CI, and release workflows. Node 22 remains supported via the active LTS line.

The installer script detects and installs Node automatically. This page is for when you want to set up Node yourself.

---

## Check Your Version

```bash
node -v
```

- `v24.x.x` or higher → recommended default
- `v22.14.x` or higher → supported Node 22 LTS path (upgrade to Node 24 when convenient)
- Not installed or too old → follow the install steps below

---

## Install Node

### macOS

**Homebrew** (recommended):
```bash
brew install node
```

Or download the macOS installer from [nodejs.org](https://nodejs.org/).

### Linux

**Ubuntu / Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Fedora / RHEL:**
```bash
sudo dnf install nodejs
```

### Windows

**winget** (recommended):
```powershell
winget install OpenJS.NodeJS.LTS
```

**Chocolatey:**
```powershell
choco install nodejs-lts
```

Or download the Windows installer from [nodejs.org](https://nodejs.org/).

---

## Version Managers (nvm, fnm, mise, asdf)

Version managers let you switch between Node versions easily:

| Tool | Description |
|------|-------------|
| [fnm](https://github.com/Schniz/fnm) | Fast, cross-platform |
| [nvm](https://github.com/nvm-sh/nvm) | Widely used on macOS/Linux |
| [mise](https://mise.jdx.dev/) | Polyglot (Node, Python, Ruby, etc.) |
| [asdf](https://asdf-vm.com/) | Multi-runtime version manager |

Example with fnm:
```bash
fnm install 24
fnm use 24
```

> **Warning**: Make sure your version manager is initialized in your shell startup file (`~/.zshrc` or `~/.bashrc`). If it isn't, `openclaw` may not be found in new terminal sessions because the PATH won't include Node's bin directory.

---

## Troubleshooting

### `openclaw: command not found`

This almost always means npm's global bin directory isn't on your PATH.

**Step 1: Find your global npm prefix**
```bash
npm prefix -g
```

**Step 2: Check if it's on your PATH**
```bash
echo "$PATH"
```
Look for `<npm-prefix>/bin` (macOS/Linux) or `<npm-prefix>` (Windows).

**Step 3: Add it to your shell startup file**

macOS / Linux — add to `~/.zshrc` or `~/.bashrc`:
```bash
export PATH="$(npm prefix -g)/bin:$PATH"
```
Then open a new terminal (or run `rehash` in zsh / `hash -r` in bash).

Windows — add the output of `npm prefix -g` to your system PATH via Settings → System → Environment Variables.

### Permission errors on `npm install -g` (Linux)

If you see `EACCES` errors, switch npm's global prefix to a user-writable directory:
```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
export PATH="$HOME/.npm-global/bin:$PATH"
```
Add the `export PATH=...` line to your `~/.bashrc` or `~/.zshrc` to make it permanent.

---

## Related Topics
- [installation.md](installation.md) — All install methods including script installer
- [version-history.md](version-history.md) — Version requirements and update guide
- [windows-setup.md](windows-setup.md) — Windows-specific Node/WSL2 setup
