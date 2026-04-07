# Matrix Migration Guide

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/migrating-matrix.md

## Overview

This page covers upgrading from the previous public `matrix` plugin to the current implementation. For most users, the upgrade is in place with no manual steps required.

**What stays the same:**
- Plugin: `@openclaw/matrix`
- Channel key: `matrix`
- Config: `channels.matrix`
- Cached credentials: `~/.openclaw/credentials/matrix/`
- Runtime state: `~/.openclaw/matrix/`

---

## What the Migration Does Automatically

When the gateway starts, and when you run `openclaw doctor --fix`, OpenClaw tries to repair old Matrix state automatically. Before any actionable Matrix migration step mutates on-disk state, OpenClaw creates or reuses a focused recovery snapshot.

**Automatic migration covers:**
- Creating or reusing a pre-migration snapshot under `~/Backups/openclaw-migrations/`
- Reusing cached Matrix credentials
- Keeping the same account selection and `channels.matrix` config
- Moving the oldest flat Matrix sync store into the current account-scoped location
- Moving the oldest flat Matrix crypto store into the current account-scoped location when the target account can be resolved safely
- Extracting a previously saved Matrix room-key backup decryption key from the old rust crypto store, when that key exists locally
- Reusing the most complete existing token-hash storage root for the same Matrix account, homeserver, and user when the access token changes later
- Restoring backed-up room keys into the new crypto store on the next Matrix startup

**Snapshot details:**
- OpenClaw writes a marker file at `~/.openclaw/matrix/migration-snapshot.json` after a successful snapshot
- These automatic Matrix migration snapshots back up config + state only (`includeWorkspace: false`)
- If the snapshot step fails, OpenClaw skips Matrix migration for that run instead of mutating state without a recovery point

**About multi-account upgrades:**
- The oldest flat Matrix store came from a single-store layout, so OpenClaw can only migrate it into one resolved Matrix account target
- Already account-scoped legacy Matrix stores are detected and prepared per configured Matrix account

---

## What the Migration Cannot Do Automatically

The previous public Matrix plugin did **not** automatically create Matrix room-key backups. This means some encrypted installs can only be partially migrated.

**OpenClaw cannot automatically recover:**
- Local-only room keys that were never backed up
- Encrypted state when the target Matrix account cannot be resolved yet (missing `homeserver`, `userId`, or `accessToken`)
- Automatic migration of one shared flat Matrix store when multiple Matrix accounts are configured but `channels.matrix.defaultAccount` is not set
- Custom plugin path installs pinned to a repo path instead of the standard Matrix package
- A missing recovery key when the old store had backed-up keys but did not keep the decryption key locally

If your old installation had local-only encrypted history that was never backed up, some older encrypted messages may remain unreadable after the upgrade.

---

## Recommended Upgrade Flow

1. **Update OpenClaw** normally. Prefer plain `openclaw update` without `--no-restart` so startup can finish the Matrix migration immediately.

2. **Run doctor**:
   ```bash
   openclaw doctor --fix
   ```
   If Matrix has actionable migration work, doctor will create or reuse the pre-migration snapshot first and print the archive path.

3. **Start or restart the gateway**.

4. **Check current verification and backup state**:
   ```bash
   openclaw matrix verify status
   openclaw matrix verify backup status
   ```

5. **If a recovery key is needed**:
   ```bash
   openclaw matrix verify backup restore --recovery-key "<your-recovery-key>"
   ```

6. **If the device is still unverified**:
   ```bash
   openclaw matrix verify device "<your-recovery-key>"
   ```

7. **To start fresh (abandoning unrecoverable old history)**:
   ```bash
   openclaw matrix verify backup reset --yes
   ```

8. **Create a new backup for future recoveries**:
   ```bash
   openclaw matrix verify bootstrap
   ```

---

## How Encrypted Migration Works

1. Startup or `openclaw doctor --fix` creates or reuses the pre-migration snapshot if encrypted migration is actionable
2. OpenClaw inspects the old Matrix crypto store through the active Matrix plugin install
3. If a backup decryption key is found, OpenClaw writes it into the new recovery-key flow and marks room-key restore as pending
4. On the next Matrix startup, OpenClaw restores backed-up room keys into the new crypto store automatically

If the old store reports room keys that were never backed up, OpenClaw warns instead of pretending recovery succeeded.

---

## Common Messages and What They Mean

### Upgrade and Detection Messages

**`Matrix plugin upgraded in place.`**
Nothing needed unless warnings also appear.

**`Matrix migration snapshot created before applying Matrix upgrades.`**
Keep the printed archive path until you confirm migration succeeded.

**`Matrix migration snapshot reused before applying Matrix upgrades.`**
OpenClaw found an existing snapshot and reused it instead of creating a duplicate backup.

**`Legacy Matrix state detected at ... but channels.matrix is not configured yet.`**
Configure `channels.matrix`, then rerun `openclaw doctor --fix` or restart the gateway.

**`Legacy Matrix state detected at ... but the new account-scoped target could not be resolved yet.`**
Start the gateway once with a working Matrix login, or rerun `openclaw doctor --fix` after cached credentials exist.

**`Legacy Matrix state detected at ... but multiple Matrix accounts are configured and channels.matrix.defaultAccount is not set.`**
Set `channels.matrix.defaultAccount` to the intended account, then rerun `openclaw doctor --fix`.

**`Matrix legacy sync store not migrated because the target already exists.`**
Verify the current account is correct before manually removing or moving the conflicting target.

**`Matrix migration warnings are present, but no on-disk Matrix mutation is actionable yet.`**
Finish Matrix login or config setup, then rerun `openclaw doctor --fix`.

**`Legacy Matrix encrypted state was detected, but the Matrix plugin helper is unavailable.`**
Reinstall or repair the Matrix plugin:
```bash
openclaw plugins install @openclaw/matrix
```

### Encrypted-State Recovery Messages

**`matrix: restored X/Y room key(s) from legacy encrypted-state backup`**
Backed-up room keys were restored successfully. Usually nothing to do.

**`matrix: N legacy local-only room key(s) were never backed up and could not be restored automatically`**
Some old room keys existed only in the old local store and were never uploaded to Matrix backup. Older encrypted history in those rooms will remain unavailable.

**`Legacy Matrix encrypted state for account "..." has backed-up room keys, but no local backup decryption key was found.`**
Run: `openclaw matrix verify backup restore --recovery-key "<your-recovery-key>"`

**`Legacy Matrix backup key was found for account "...", but .../recovery-key.json already contains a different recovery key.`**
Verify which recovery key is correct before retrying any restore command.

### Manual Recovery Messages

**`Backup key is not loaded on this device.`**
Run: `openclaw matrix verify backup restore`

**`Backup key mismatch on this device.`**
Rerun: `openclaw matrix verify device "<your-recovery-key>"`

**`Matrix recovery key is required`**
Supply your recovery key with the `--recovery-key` flag.

---

## Recovering Encrypted History

If encrypted history still does not come back, run these checks in order:

```bash
openclaw matrix verify status --verbose
openclaw matrix verify backup status --verbose
openclaw matrix verify backup restore --recovery-key "<your-recovery-key>" --verbose
```

If the backup restores successfully but some old rooms are still missing history, those missing keys were probably never backed up by the previous plugin.

---

## Starting Fresh

If you accept losing unrecoverable old encrypted history and only want a clean backup baseline:

```bash
openclaw matrix verify backup reset --yes
openclaw matrix verify backup status --verbose
openclaw matrix verify status
```

If the device is still unverified after that, finish verification from your Matrix client by comparing the SAS emoji or decimal codes.

---

## Related Docs

- [Matrix Channel](../01-getting-started/matrix.md) — Matrix channel setup
- [Migration and Backup](migration-and-backup.md) — general migration and backup guide
- [Gateway Doctor](../03-optimal-setups/gateway-doctor.md) — running `openclaw doctor`
