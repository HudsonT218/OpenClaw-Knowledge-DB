# Migration and Backup

**Last Updated**: 2026-04-06 (Session 4 — created from official docs)
**Confidence**: Verified (official docs scraped 2026-04-06)
**Sources**:
- https://docs.openclaw.ai/install/migrating (primary — scraped directly)
- https://docs.openclaw.ai/install/updating
- https://docs.openclaw.ai/gateway/doctor

## Overview

This guide covers how to move an OpenClaw gateway to a new machine without redoing onboarding, how to back up your state, and how to restore it.

---

## What Gets Migrated

When you copy the **state directory** (`~/.openclaw/` by default) and your **workspace**, you preserve everything:

| What | Where |
|------|-------|
| Config | `openclaw.json` and all gateway settings |
| Auth | Per-agent `auth-profiles.json` (API keys + OAuth tokens) |
| Channel state | WhatsApp login, Telegram session, Discord state, etc. |
| Sessions | Conversation history and agent state |
| Workspace files | `MEMORY.md`, `USER.md`, skills, and persona prompts |
| Credentials | Provider state under `credentials/` |

> Run `openclaw status` on the old machine to confirm your state directory path. Custom profiles use `~/.openclaw-<profile>/` or a path set via `OPENCLAW_STATE_DIR`.

---

## Migration Steps

### Step 1: Stop the Gateway and Back Up

On the **old** machine, stop the gateway so files are not changing mid-copy, then archive:

```bash
openclaw gateway stop
cd ~
tar -czf openclaw-state.tgz .openclaw
```

If you use multiple profiles (e.g. `~/.openclaw-work`), archive each separately:

```bash
tar -czf openclaw-work-state.tgz .openclaw-work
```

### Step 2: Install OpenClaw on the New Machine

[Install](installation.md) the CLI (and Node if needed) on the new machine. If onboarding creates a fresh `~/.openclaw/` — that's fine, you'll overwrite it next.

```bash
curl -fsSL https://openclaw.ai/install.sh | bash --no-onboard
```

### Step 3: Copy State Directory

Transfer the archive via `scp`, `rsync -a`, or an external drive, then extract:

```bash
cd ~
tar -xzf openclaw-state.tgz
```

Ensure hidden directories were included and file ownership matches the user that will run the gateway.

### Step 4: Run Doctor and Verify

On the new machine, run Doctor to apply config migrations and repair services:

```bash
openclaw doctor
openclaw gateway restart
openclaw status
```

### Verification Checklist

After migration, confirm:
- `openclaw status` shows the gateway running
- Channels are still connected (no re-pairing needed)
- The dashboard opens and shows existing sessions
- Workspace files (memory, configs, skills) are present

---

## Common Migration Pitfalls

### Profile or State-Dir Mismatch

If the old gateway used `--profile` or `OPENCLAW_STATE_DIR` and the new one does not, channels will appear logged out and sessions will be empty.

**Fix**: Launch the gateway with the **same** profile or state-dir you migrated, then rerun `openclaw doctor`:

```bash
OPENCLAW_STATE_DIR=~/.openclaw-work openclaw gateway restart
openclaw doctor
```

### Copying Only openclaw.json

The config file alone is **not enough**. Model auth profiles live under `agents/<agentId>/agent/auth-profiles.json`, and channel/provider state lives under `credentials/`. Always migrate the **entire** state directory.

### Permissions and Ownership

If you copied as root or switched users, the gateway may fail to read credentials.

```bash
# Fix ownership (replace <user> with your username)
sudo chown -R <user>:<user> ~/.openclaw
```

### Remote Mode

If your UI points at a **remote** gateway, the remote host owns sessions and workspace. Migrate the gateway host itself, not your local laptop.

---

## Backup Strategy

### Manual Backup

```bash
# Stop gateway first to ensure consistent state
openclaw gateway stop

# Create timestamped backup
cd ~
tar -czf "openclaw-backup-$(date +%Y%m%d).tgz" .openclaw

# Restart gateway
openclaw gateway start
```

### Automated Backup (Cron)

Add to your crontab for nightly backups:

```bash
# Nightly backup at 2am (keeps last 7 days)
0 2 * * * tar -czf ~/backups/openclaw-$(date +\%Y\%m\%d).tgz ~/.openclaw && find ~/backups -name "openclaw-*.tgz" -mtime +7 -delete
```

### What to Include in Backups

Always back up:
- `~/.openclaw/` — the entire state directory
- Any custom workspace outside `~/.openclaw/` (check `agents.defaults.workspace` in your config)

**Security note**: The state directory contains API keys, OAuth tokens, and channel credentials. Encrypt backups and avoid insecure transfer channels. Rotate keys if you suspect a backup was exposed.

---

## Moving to a Different Profile

OpenClaw supports multiple profiles for isolation (e.g., work vs. personal):

```bash
# Run with a specific profile
OPENCLAW_PROFILE=work openclaw gateway restart

# State directory for profile: ~/.openclaw-work/
```

To migrate a profile to a new profile name:

```bash
cp -r ~/.openclaw-work ~/.openclaw-personal
OPENCLAW_PROFILE=personal openclaw doctor
```

---

## Multiple Gateways on One Host

If you need separate gateways on one machine (e.g., rescue profile, test environment), each needs its own unique set:

```bash
# Example: two isolated gateways
OPENCLAW_CONFIG_PATH=~/.openclaw/a.json OPENCLAW_STATE_DIR=~/.openclaw-a openclaw gateway --port 19001
OPENCLAW_CONFIG_PATH=~/.openclaw/b.json OPENCLAW_STATE_DIR=~/.openclaw-b openclaw gateway --port 19002
```

Checklist per instance:
- Unique `gateway.port`
- Unique `OPENCLAW_CONFIG_PATH`
- Unique `OPENCLAW_STATE_DIR`
- Unique `agents.defaults.workspace`

---

## Related Topics
- [installation.md](installation.md) — Install guide
- [version-history.md](version-history.md) — Update and rollback instructions
- [../03-optimal-setups/gateway-administration.md](../03-optimal-setups/gateway-administration.md) — Gateway CLI reference
- [../03-optimal-setups/environment-variables.md](../03-optimal-setups/environment-variables.md) — Profile and state-dir env vars
- [../04-security/api-key-management.md](../04-security/api-key-management.md) — Protecting API keys in backups
