# Installation Errors

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install
- https://docs.openclaw.ai/help/faq

## Overview

Errors that occur during or immediately after the `npm install -g openclaw@latest` or installer script step.

---

## Error: `openclaw: command not found`

**Symptom**: After install, running `openclaw` returns "command not found."

**Cause**: The npm global bin directory is not in `$PATH`.

**Fix**:
```bash
# Check where npm installs global binaries
npm config get prefix

# Add to PATH in your shell profile (~/.zshrc or ~/.bashrc)
export PATH="$(npm config get prefix)/bin:$PATH"

# Reload shell
source ~/.zshrc   # or ~/.bashrc
```

**Alternative fix (macOS with Homebrew Node)**:
```bash
export PATH="/opt/homebrew/bin:$PATH"
source ~/.zshrc
```

**Prevention**: Use the installer script (`curl -fsSL https://openclaw.ai/install.sh | bash`) which auto-configures PATH.

---

## Error: `sharp` Build Failure

**Exact error**:
```
gyp ERR! build error
Error: Could not load the "sharp" module
```

**Cause**: Conflict between the sharp npm package and a globally installed libvips on the system.

**Fix**:
```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest
```

**Confidence**: Verified (documented in official install page)

---

## Error: pnpm Requires Build Script Approval

**Symptom**: After `pnpm add -g openclaw@latest`, the CLI doesn't work or throws build errors.

**Cause**: pnpm requires explicit approval for packages with build scripts.

**Fix**:
```bash
pnpm add -g openclaw@latest
pnpm approve-builds -g    # Run this after first install
```

---

## Error: Node Version Too Old

**Symptom**: Errors mentioning unsupported syntax, or `openclaw onboard` fails immediately.

**Cause**: Node version below 22.14.

**Fix**:
```bash
# Check current version
node --version

# Install Node 24 via nvm
nvm install 24
nvm use 24
nvm alias default 24

# Or via the OpenClaw installer (handles this automatically)
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Required**: Node 22.14+ (minimum), Node 24 (recommended)

---

## Error: Permission Denied During Install

**Symptom**:
```
npm ERR! code EACCES
npm ERR! syscall mkdir
```

**Cause**: npm global prefix is owned by root.

**Fix** (do NOT use sudo):
```bash
# Option 1: Change npm prefix to user directory
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
source ~/.zshrc
npm install -g openclaw@latest

# Option 2: Use nvm (avoids the permission issue entirely)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 24
npm install -g openclaw@latest
```

---

## Error: Windows Native Install Issues

**Symptom**: Various failures on native Windows (not WSL2).

**Cause**: Some features require Unix-like environment.

**Fix**: Use WSL2 (strongly recommended):
```powershell
# Enable WSL2
wsl --install

# Then in WSL2 terminal:
curl -fsSL https://openclaw.ai/install.sh | bash
```

---

## Error: Installer Script Hangs / Times Out

**Symptom**: `curl -fsSL https://openclaw.ai/install.sh | bash` hangs at download.

**Fix**:
```bash
# Try direct npm install instead
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

---

---

## ARM / Apple Silicon (M-series) Specific Errors

### Error: Native Bindings Crash on arm64

**Symptom**:
```
Error: The module '/path/to/native.node'
was compiled against a different Node.js version
```

**Cause**: Pre-built native binaries in the npm package were compiled for x86_64, not arm64. Occurs when mixing Rosetta 2 Node and native M-chip Node.

**Fix**:
```bash
# Confirm you are running native arm64 Node (not Rosetta)
node -p process.arch      # should print "arm64"
arch                      # should print "arm64"

# If you see "x86_64", your Node is running under Rosetta.
# Install arm64 Node via nvm:
arch -arm64 /bin/bash
nvm install 24
nvm use 24

# Reinstall OpenClaw after switching
npm install -g openclaw@latest
```

**Prevention**: Always install Node via nvm inside a native (non-Rosetta) shell on M-series Macs.

---

### Error: `sharp` Fails on arm64 — libvips Not Found

**Symptom**:
```
Error: Cannot find module './build/Release/sharp-linux-arm64v8.node'
```

**Fix**:
```bash
# Force rebuild of native bindings for arm64
npm_config_arch=arm64 npm install -g openclaw@latest

# Or use the ignore flag and let sharp download prebuilt arm64 binaries
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest
```

---

## NixOS-Specific Errors

### Error: `GLIBC_2.xx not found`

**Symptom**:
```
openclaw: /lib/x86_64-linux-gnu/libc.so.6: version 'GLIBC_2.38' not found
```

**Cause**: NixOS uses a different library layout. The prebuilt OpenClaw binary links against a glibc version that NixOS does not expose at the standard path.

**Fix** — Run inside a FHS environment:
```nix
# shell.nix
{ pkgs ? import <nixpkgs> {} }:
pkgs.buildFHSEnv {
  name = "openclaw-env";
  targetPkgs = pkgs: with pkgs; [
    nodejs_22
    nodePackages.npm
    vips          # for sharp
    python3       # for node-gyp
    gcc
  ];
  runScript = "bash";
}
```

```bash
nix-shell shell.nix
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

**Alternative**: Use the official Docker image on NixOS:
```bash
docker run -it --rm -v ~/.openclaw:/root/.openclaw ghcr.io/openclaw/openclaw:latest
```

**Confidence**: Community-reported

---

### Error: Node-gyp Python Not Found on NixOS

**Symptom**:
```
gyp ERR! find Python
gyp ERR! Python is not set from command line or npm configuration
```

**Fix**:
```nix
# Add to your nix-shell or nix-env
python311
```

```bash
npm config set python python3
npm install -g openclaw@latest
```

---

## FreeBSD-Specific Errors

### Error: `ENOENT` — Missing `libvips` on FreeBSD

**Symptom**: `sharp` module fails to build; `libvips` not found.

**Fix**:
```bash
# Install vips via pkg
sudo pkg install -y vips

# Then install OpenClaw
npm install -g openclaw@latest
```

### Error: `exec format error` on FreeBSD

**Symptom**: The installer script fails with `exec format error`.

**Cause**: The prebuilt binary bundled with the installer is Linux ELF, not FreeBSD ELF.

**Fix**: Build from source or use the npm package directly:
```bash
npm install -g openclaw@latest
```

**Note**: FreeBSD support is unofficial/community-maintained. Core functionality works; some features (Canvas, daemon service) require manual setup.

**Confidence**: Community-reported

---

## Node.js Version Conflicts

### Error: `ERR_REQUIRE_ESM` After Install

**Symptom**:
```
Error [ERR_REQUIRE_ESM]: require() of ES Module not supported
```

**Cause**: OpenClaw uses ESM (ES Modules). Versions of Node below 18 have incomplete ESM support; v22.14+ is required.

**Fix**:
```bash
node --version   # Must be 22.14+

# Upgrade via nvm
nvm install 24
nvm use 24
nvm alias default 24

# Re-install
npm install -g openclaw@latest
```

---

### Error: Multiple Node Versions Conflict

**Symptom**: `openclaw` resolves to the wrong node interpreter (version mismatch after nvm change).

**Fix**:
```bash
# Check which node openclaw is using
which openclaw
head -1 $(which openclaw)   # should show node shebang pointing to correct version

# If it points to wrong version, reinstall after switching
nvm use 24
npm install -g openclaw@latest

# Confirm
openclaw --version
```

---

### Error: `corepack` Intercepts npm

**Symptom**: On Node 22+ with corepack enabled, `npm install -g openclaw@latest` fails with unexpected package manager errors.

**Fix**:
```bash
# Disable corepack for global installs
corepack disable

# Then install normally
npm install -g openclaw@latest
```

---

## Dependency Conflicts

### Error: `npm ERR! peer dep missing`

**Symptom**:
```
npm ERR! peer dep missing: some-package@^x.y.z, required by openclaw@latest
```

**Fix**:
```bash
# Use legacy peer deps flag
npm install -g openclaw@latest --legacy-peer-deps

# If that fails, try force
npm install -g openclaw@latest --force
```

**Note**: `--force` is a last resort. If you still see errors, check that your npm is current:
```bash
npm install -g npm@latest
```

---

### Error: `EEXIST` — Conflicting Symlinks

**Symptom**:
```
npm ERR! code EEXIST
npm ERR! path /usr/local/bin/openclaw
npm ERR! dest /usr/local/lib/node_modules/openclaw/bin/openclaw.js
npm ERR! EEXIST: file already exists
```

**Cause**: A previous partial install left a broken symlink.

**Fix**:
```bash
# Remove the stale link manually
rm /usr/local/bin/openclaw   # adjust path to match your prefix

# Reinstall
npm install -g openclaw@latest
```

---

### Error: Yarn / Bun Global Install Failures

**Symptom**: Installing via `yarn global add openclaw` or `bun add -g openclaw` silently fails or produces broken CLI.

**Root cause**: Yarn and Bun global installs do not run lifecycle scripts (postinstall) in the same way as npm/pnpm. The daemon installer script relies on postinstall.

**Fix**: Use npm or pnpm for the global install:
```bash
npm install -g openclaw@latest
# or
pnpm add -g openclaw@latest && pnpm approve-builds -g
```

---

## Related Topics
- [common-errors.md](common-errors.md) — Quick reference
- [runtime-errors.md](runtime-errors.md) — Post-install gateway errors
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — All install methods
