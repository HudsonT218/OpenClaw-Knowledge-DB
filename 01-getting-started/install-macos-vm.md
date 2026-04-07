# macOS Virtual Machine Deployment

**Last Updated**: 2026-04-07 (Session 22)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/macos-vm.md (2026-04-07)

---

## Overview

Running OpenClaw inside a macOS virtual machine combines the power of a full macOS environment (iMessage via BlueBubbles, browser automation with native macOS APIs, residential IP behavior) with the isolation benefits of a VM. This is particularly useful for iMessage integration.

---

## When to Use a macOS VM

| Use Case | Why macOS VM? |
|----------|--------------|
| iMessage via BlueBubbles | Requires macOS — BlueBubbles server only runs on macOS |
| macOS-native browser automation | Native WebKit / Safari support |
| Residential IP behavior | Mac hardware or virtualized macOS for non-datacenter fingerprint |
| Isolated sandbox testing | Snapshots allow rapid resets |

The docs describe iMessage integration via BlueBubbles as **"the killer feature"** of macOS deployment.

---

## Recommended Deployment Options

| Option | Best For |
|--------|---------|
| Small Linux VPS | Economical always-on gateway (no macOS features) |
| Dedicated Mac mini or Linux box | Residential IP, browser automation, iMessage |
| Hybrid: VPS Gateway + Mac node | VPS handles availability; Mac connects as a node when needed |

---

## Lume-Based Local VM (Apple Silicon)

[**Lume**](https://github.com/trycourier/lume) is a lightweight macOS virtualization tool for Apple Silicon.

### Requirements

- Apple Silicon (M1/M2/M3/M4)
- macOS Sequoia or later on the host
- ~60 GB free disk space

### Setup Steps

**1. Create the VM:**

```bash
brew install lume
lume create macos --disk 60 --memory 8
lume start macos
```

**2. Complete macOS Setup:**
Run through the macOS OOBE inside the VM (language, account, etc.).

**3. Enable SSH:**
In VM System Preferences → Sharing → Remote Login: enable.

**4. Install OpenClaw:**

```bash
ssh user@<vm-ip>
npm install -g openclaw
openclaw onboard --install-daemon
```

---

## iMessage via BlueBubbles

Once the macOS VM is running:

1. Download **BlueBubbles** from bluebubbles.app
2. Enable the BlueBubbles **Web API** server on the Mac
3. Configure the webhook path in OpenClaw:

```json5
{
  channels: {
    bluebubbles: {
      serverUrl: "http://<vm-ip>:1234",
      password: "your-server-password",
    },
  },
}
```

See [channel-bluebubbles.md](channel-bluebubbles.md) for the full BlueBubbles channel setup guide.

---

## VM Operations

### Snapshots (for quick resets)

Most VM tools support snapshots for rapid rollback if something goes wrong.

### Cloning

Clone a configured VM image to create identical instances quickly — useful for testing different channel configurations.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| SSH connection refused | Confirm Remote Login is enabled in VM System Preferences → Sharing |
| BlueBubbles not reachable | Check VM's firewall; ensure port 1234 (or custom port) is open |
| iMessage not activating | Ensure Apple ID is signed in on the VM macOS; check Messages app |
| VM IP changes on restart | Assign a static IP via VM network settings or use hostname |

---

## Related Topics

- [channel-bluebubbles.md](channel-bluebubbles.md) — BlueBubbles iMessage channel setup
- [channel-imessage.md](channel-imessage.md) — Legacy iMessage (imsg) channel
- [nodes-guide.md](nodes-guide.md) — Connecting a Mac as a node to a remote gateway
- [macos-companion.md](macos-companion.md) — macOS menu bar companion app
