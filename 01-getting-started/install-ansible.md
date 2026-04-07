# Ansible Deployment

**Last Updated**: 2026-04-07 (Session 22)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/ansible.md (2026-04-07)

---

## Overview

The **[openclaw-ansible](https://github.com/openclaw/openclaw-ansible)** playbook automates a production-grade OpenClaw Gateway deployment on Debian/Ubuntu servers. It installs and configures Tailscale VPN, Docker, Node.js, and the OpenClaw gateway as a hardened systemd service.

---

## Requirements

- **OS**: Debian 11+ or Ubuntu 20.04+
- **Access**: Root or sudo access
- **Internet**: Required for package downloads
- **Ansible**: 2.14+ (the quick-start script installs it automatically if missing)

---

## Quick Start (One Command)

```bash
curl -fsSL https://openclaw.ai/ansible-install.sh | bash
```

This script:
1. Installs Ansible 2.14+ if not present
2. Clones `openclaw/openclaw-ansible`
3. Runs the provisioning playbook against localhost

---

## Manual Installation

### 1. Install Ansible

```bash
sudo apt-get update
sudo apt-get install -y ansible
ansible --version  # confirm 2.14+
```

### 2. Clone the Playbook

```bash
git clone https://github.com/openclaw/openclaw-ansible
cd openclaw-ansible
```

### 3. Run the Playbook

```bash
ansible-playbook -i inventory/localhost playbooks/install.yml
```

---

## What Gets Installed

| Component | Purpose |
|-----------|---------|
| UFW firewall | Restricts inbound to SSH (port 22) only |
| Tailscale VPN | Secure remote access mesh — all gateway traffic over VPN |
| Docker | Container isolation for the gateway process |
| Node.js | OpenClaw runtime dependency |
| OpenClaw gateway | Runs as a systemd service with auto-start |

**External exposure**: Only SSH (port 22) is exposed to the internet. All gateway access flows through the Tailscale VPN mesh — no public gateway ports.

---

## Post-Deployment

After the playbook completes:

```bash
# Switch to the openclaw user
sudo -i -u openclaw

# Add channels (e.g. Telegram)
openclaw channels add telegram --token "your-bot-token"

# Check status
openclaw status
openclaw health

# Monitor logs
journalctl -u openclaw -f
```

---

## Updates and Idempotency

The playbook is fully **idempotent** — safe to re-run for configuration updates or upgrades:

```bash
cd openclaw-ansible
git pull
ansible-playbook -i inventory/localhost playbooks/install.yml
```

For OpenClaw itself, use the standard update path:

```bash
npm i -g openclaw@latest
openclaw doctor
openclaw gateway restart
```

---

## Related Topics

- [installation.md](installation.md) — All install methods overview
- [linux-setup.md](linux-setup.md) — Manual Linux gateway setup
- [install-hetzner.md](install-hetzner.md) — Docker-based Hetzner deployment
