# Backup and Recovery

**Last Updated**: 2026-04-08
**Confidence**: Verified (file paths, CLI commands) + Community-reported (scheduling patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/install

## Overview

OpenClaw stores all its state — config, credentials, workspaces, and session history — under `~/.openclaw/`. A complete backup of this directory lets you fully restore or migrate your OpenClaw instance to another machine with no re-configuration.

This document covers what to back up, how to do it, scheduling, and recovery procedures.

---

## What to Back Up

| Path | Contents | Sensitivity | Priority |
|------|----------|-------------|----------|
| `~/.openclaw/openclaw.json` | Main config | Medium (no secrets if using env vars) | Critical |
| `~/.openclaw/credentials/` | API keys, OAuth tokens, pairing state | High | Critical |
| `~/.openclaw/workspace/` | Notes, SOUL.md, HEARTBEAT.md, files | Low-Medium | High |
| `~/.openclaw/workspace-*/` | Additional agent workspaces | Low-Medium | High |
| `~/.openclaw/agents/` | Per-agent session history | Low | Medium |
| `~/.openclaw/skills/` | Locally installed custom skills | Low | Medium |

**What you do NOT need to back up**:
- The OpenClaw binary itself (re-install with `curl -fsSL https://openclaw.ai/install.sh | bash`)
- The `node_modules/` cache
- Log files in `/tmp/openclaw/`

---

## Quick Backup (Full)

```bash
# Full backup -- all state including credentials
tar -czf openclaw-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/

# Verify the archive
tar -tzf openclaw-backup-$(date +%Y%m%d).tar.gz | head -20
```

Store this file in a secure, encrypted location. It contains API keys.

---

## Modular Backup

### Config only (no secrets)

```bash
cp ~/.openclaw/openclaw.json ~/backups/openclaw-config-$(date +%Y%m%d).json
```

If you use environment variables for all secrets (recommended), this file contains no sensitive data and can be committed to a git repo.

### Credentials only

```bash
tar -czf openclaw-credentials-$(date +%Y%m%d).tar.gz ~/.openclaw/credentials/
```

Store this encrypted (e.g., in 1Password, Bitwarden, or an encrypted disk image). Never commit to git.

### Workspace only

```bash
tar -czf openclaw-workspace-$(date +%Y%m%d).tar.gz ~/.openclaw/workspace/
```

This is typically low-sensitivity (notes and files) and can be backed up to cloud storage or git.

### Per-Agent Workspace Backup

```bash
# Backup all agent workspaces
for dir in ~/.openclaw/workspace*/; do
  name=$(basename "$dir")
  tar -czf "${name}-backup-$(date +%Y%m%d).tar.gz" "$dir"
done
```

---

## Scheduling Automated Backups

### Via OpenClaw Cron Jobs

Add a daily backup job to `openclaw.json`:

```json5
{
  cron: {
    jobs: [
      {
        id: "daily-backup",
        schedule: "0 2 * * *",   // 2am daily
        agent: "main",
        message: "Create a backup of the OpenClaw workspace to ~/backups/openclaw-$(date +%Y%m%d).tar.gz and confirm when done.",
      },
    ],
  },
}
```

### Via System Cron (Recommended for Credentials)

For credential backups, use OS-level cron rather than an OpenClaw job (avoids a chicken-and-egg dependency):

```bash
# Add to crontab (crontab -e)
0 3 * * * tar -czf ~/backups/openclaw-backup-$(date +\%Y\%m\%d).tar.gz ~/.openclaw/ 2>/dev/null
```

### Retaining Only Recent Backups

```bash
# Keep only last 7 daily backups
find ~/backups/ -name "openclaw-backup-*.tar.gz" -mtime +7 -delete
```

---

## Git-Based Workspace Versioning

For non-sensitive workspace content, git provides versioned backups:

```bash
cd ~/.openclaw/workspace/
git init
echo "*.key" >> .gitignore
echo "*.token" >> .gitignore
git add SOUL.md USER.md HEARTBEAT.md notes/
git commit -m "Initial workspace snapshot"
```

Push to a private remote (GitHub, GitLab, Gitea) for off-site backup:
```bash
git remote add origin git@github.com:yourname/openclaw-workspace.git
git push -u origin main
```

**Never commit**: `credentials/`, `.env` files, any file containing API keys.

---

## Restore Procedures

### Full Restore (Same Machine)

```bash
# Stop the gateway
openclaw gateway stop

# Restore from backup
tar -xzf openclaw-backup-20260408.tar.gz -C ~/

# Fix permissions on credentials
chmod 700 ~/.openclaw/credentials/
chmod 600 ~/.openclaw/credentials/*

# Restart
openclaw gateway start
openclaw doctor
openclaw status
```

### Migrate to a New Machine

1. Install OpenClaw on the new machine:
   ```bash
   curl -fsSL https://openclaw.ai/install.sh | bash
   ```

2. Copy the backup to the new machine:
   ```bash
   scp openclaw-backup-20260408.tar.gz newmachine:~/
   ```

3. On the new machine, stop the freshly-created gateway and restore:
   ```bash
   openclaw gateway stop
   tar -xzf openclaw-backup-20260408.tar.gz -C ~/
   chmod 700 ~/.openclaw/credentials/
   chmod 600 ~/.openclaw/credentials/*
   ```

4. Restart and verify:
   ```bash
   openclaw gateway start
   openclaw doctor
   openclaw status
   ```

5. Re-run channel onboarding if needed (some channels require re-linking after machine change):
   ```bash
   openclaw onboard
   ```

---

## Restore from Config-Only Backup

If you only backed up `openclaw.json` (no credentials):

```bash
cp openclaw-config-20260408.json ~/.openclaw/openclaw.json
openclaw gateway start
```

You will need to re-enter API keys and re-pair channels. Run:
```bash
openclaw onboard   # re-run onboarding to re-add keys and re-pair
```

---

## Backup Verification

Always verify a backup is restorable before you need it:

```bash
# Test extraction to a temp directory
mkdir /tmp/openclaw-restore-test
tar -xzf openclaw-backup-20260408.tar.gz -C /tmp/openclaw-restore-test/

# Check that key files are present
ls /tmp/openclaw-restore-test/.openclaw/
# Expected: openclaw.json  credentials/  workspace/  agents/

# Clean up test
rm -rf /tmp/openclaw-restore-test
```

---

## Security Notes

- `~/.openclaw/credentials/` contains your API keys and OAuth tokens. Treat backups containing this directory with the same care as a password manager export.
- If a backup is compromised, immediately rotate all API keys via provider dashboards and re-run `openclaw onboard`.
- Consider encrypting backups at rest:
  ```bash
  # Encrypt with GPG
  gpg --symmetric --cipher-algo AES256 openclaw-backup-20260408.tar.gz
  ```

---

## Related Topics

- [gateway-administration.md](gateway-administration.md) — Backup/restore CLI commands
- [../04-security/api-key-management.md](../04-security/api-key-management.md) — API key rotation
- [multi-tenant-deployments.md](multi-tenant-deployments.md) — Per-tenant backup strategies
- [../05-memory-optimization/workspace-management.md](../05-memory-optimization/workspace-management.md) — Workspace organization
