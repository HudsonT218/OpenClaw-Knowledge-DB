# Matrix Plugin Migration Guide

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/migrating-matrix.md

## Overview

This guide covers upgrading from the previous Matrix plugin to the current implementation. For most users the upgrade is in-place — the plugin, channel ID, config keys, and credentials all remain the same.

---

## What Stays the Same

| Item | No change needed |
|------|-----------------|
| Plugin package | `@openclaw/matrix` |
| Channel ID | `matrix` |
| Config section | `channels.matrix` |
| Cached credentials | `~/.openclaw/credentials/matrix/` |
| Runtime state | `~/.openclaw/matrix/` |

You do **not** need to rename config keys or reinstall under a new name.

---

## Recommended Upgrade Flow

```bash
# 1. Update OpenClaw (prefer without --no-restart)
openclaw update

# 2. Run doctor to finish migration
openclaw doctor --fix

# 3. Restart the gateway if needed, then check status
openclaw matrix verify status
openclaw matrix verify backup status

# 4. If recovery key is needed
openclaw matrix verify backup restore --recovery-key "<your-recovery-key>"

# 5. If device is still unverified
openclaw matrix verify device "<your-recovery-key>"

# 6. To reset backup baseline (accepts losing old unrecoverable history)
openclaw matrix verify backup reset --yes

# 7. If no server-side key backup exists yet
openclaw matrix verify bootstrap
```

---

## What Migration Does Automatically

When the gateway starts (or when you run `openclaw doctor --fix`), automatic migration handles:

- Creating a pre-migration recovery snapshot in `~/Backups/openclaw-migrations/`
- Reusing cached Matrix credentials
- Keeping the same account selection and `channels.matrix` config
- Moving legacy flat Matrix sync/crypto stores into account-scoped locations
- Extracting room-key backup decryption keys from old Rust crypto stores
- Restoring backed-up room keys into the new crypto store on next Matrix startup

---

## What Migration Cannot Do Automatically

| Limitation | Detail |
|-----------|--------|
| Local-only room keys | Keys that were never backed up to the homeserver cannot be recovered |
| Missing account identity | Migration defers until `homeserver`, `userId`, and `accessToken` are available |
| Multiple accounts without default | Set `channels.matrix.defaultAccount` when multiple accounts are configured |
| Custom plugin path installs | Pinned local path installs must be manually updated |
| Missing recovery key | Backed-up keys without a local decryption key require manual restore |

---

## Common Migration Messages

| Message | Meaning | Action |
|---------|---------|--------|
| `Matrix plugin upgraded in place.` | Migration succeeded | Nothing needed |
| `Matrix migration snapshot created...` | Recovery archive created | Keep archive path until confirmed |
| `Legacy Matrix state detected at ... but channels.matrix is not configured yet.` | Matrix not yet configured | Configure Matrix, then re-run `openclaw doctor --fix` |
| `Failed creating a Matrix migration snapshot before repair` | Snapshot failed | Resolve backup error, re-run doctor |
| `matrix: restored X/Y room key(s) from legacy encrypted-state backup` | Encrypted history restored | Usually nothing |
| `matrix: N legacy local-only room key(s) were never backed up...` | Some history unrecoverable | Accept loss or recover manually |

---

## Encrypted State Recovery

If old encrypted history is missing after migration:

```bash
# Check status (verbose)
openclaw matrix verify status --verbose
openclaw matrix verify backup status --verbose

# Restore with recovery key
openclaw matrix verify backup restore --recovery-key "<your-recovery-key>" --verbose
```

If keys were never backed up by the previous plugin, those encrypted messages remain unreadable.

---

## Starting Fresh (Discarding Old History)

If you accept losing unrecoverable old encrypted history:

```bash
openclaw matrix verify backup reset --yes
openclaw matrix verify backup status --verbose
openclaw matrix verify status
```

---

## Related

- [channel-matrix.md](channel-matrix.md) — Matrix channel configuration and features
- [migration-and-backup.md](migration-and-backup.md) — General migration and backup guide
- [gateway-doctor.md](../03-optimal-setups/gateway-doctor.md) — Doctor command reference
