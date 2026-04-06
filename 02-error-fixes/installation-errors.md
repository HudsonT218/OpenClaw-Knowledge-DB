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

## Related Topics
- [common-errors.md](common-errors.md) — Quick reference
- [runtime-errors.md](runtime-errors.md) — Post-install gateway errors
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — All install methods
