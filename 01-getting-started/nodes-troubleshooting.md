# Node Troubleshooting

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/troubleshooting.md

## Overview

This guide covers diagnosing issues when nodes appear in status but node tools fail to function. Node failures usually fall into one of three layers: device pairing, gateway command policies, or exec approvals.

---

## Diagnostic Command Ladder

Run these commands in order, from basic to specific:

```bash
# 1. Basic status
openclaw status
openclaw gateway status

# 2. Comprehensive diagnostics
openclaw doctor

# 3. Channel and node status
openclaw channels status
openclaw nodes list

# 4. Node-specific details
openclaw nodes describe <node-id>

# 5. Approval configuration
openclaw approvals list
```

---

## Three-Layer Authorization System

Node functionality requires passing three independent gates:

| Layer | What It Controls | How to Inspect |
|-------|-----------------|---------------|
| **Device pairing** | Whether the node is authorized to connect | `openclaw nodes list` — check approved/pending status |
| **Gateway command policies** | Which commands the node is allowed to invoke | `openclaw nodes describe <id>` — check allowed capabilities |
| **Exec approvals** | Whether shell commands can run without prompting | `~/.openclaw/exec-approvals.json` or `openclaw approvals list` |

---

## Foreground Requirements

Some capabilities require the node app to be in the foreground:

| Capability | Platform | Behavior When Backgrounded |
|-----------|---------|--------------------------|
| Canvas operations | iOS/Android | `NODE_BACKGROUND_UNAVAILABLE` error |
| Camera snap | iOS/Android | `NODE_BACKGROUND_UNAVAILABLE` |
| Screen recording | iOS/Android | `NODE_BACKGROUND_UNAVAILABLE` |

**Fix**: Bring the companion app to the foreground on the device.

---

## Permissions Matrix

| Capability | iOS | Android | macOS | Common Failure Code |
|-----------|-----|---------|-------|-------------------|
| Camera snap | ✅ | ✅ | ✅ | `PERMISSION_DENIED` |
| Screen recording | ✅ | ✅ | ✅ | `SCREEN_CAPTURE_PERMISSION_DENIED` |
| Location access | ✅ | ✅ | ✅ | `LOCATION_PERMISSION_DENIED` |
| System execution | ❌ | ❌ | ✅ | `EXEC_APPROVAL_DENIED` |

---

## Common Error Codes

| Code | Meaning | Fix |
|------|---------|-----|
| `NODE_BACKGROUND_UNAVAILABLE` | App needs to be in foreground | Open the companion app |
| `A2UI_HOST_NOT_CONFIGURED` | Canvas/UI host not set up | Check canvas configuration |
| `PERMISSION_DENIED` | OS permission not granted | Grant permission in system settings |
| `EXEC_APPROVAL_DENIED` | Exec approval rejected or no policy | Check `~/.openclaw/exec-approvals.json` |
| `NODE_NOT_FOUND` | Node not found in registry | Re-pair the device |
| `NODE_APPROVAL_PENDING` | Node awaiting approval | `openclaw nodes approve <node-id>` |
| `CAPABILITY_NOT_SUPPORTED` | Platform doesn't support this capability | Check the capability platform matrix |

---

## Fast Recovery Loop

1. `openclaw nodes list` — is the node visible and approved?
2. `openclaw nodes describe <id>` — are the needed capabilities listed?
3. `openclaw approvals list` — are exec approvals configured?
4. Check gateway logs for detailed error context
5. If needed:
   - Re-approve pairing: `openclaw nodes approve <node-id>`
   - Re-open the companion app on the device
   - Re-grant OS permissions in system settings
   - Adjust exec approval policies in `~/.openclaw/exec-approvals.json`

---

## Related

- [nodes-guide.md](nodes-guide.md) — Full nodes reference (iOS/Android/macOS/headless)
- [exec-tool-and-approvals.md](../04-security/exec-tool-and-approvals.md) — Exec approvals system
- [channel-troubleshooting.md](channel-troubleshooting.md) — Channel-specific troubleshooting
- [gateway-troubleshooting.md](../03-optimal-setups/gateway-troubleshooting.md) — Gateway troubleshooting runbook
- [ios-companion.md](ios-companion.md) — iOS-specific errors and configuration
- [android-companion.md](android-companion.md) — Android-specific configuration
