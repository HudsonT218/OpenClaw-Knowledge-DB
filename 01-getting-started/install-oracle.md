# Oracle Cloud Deployment

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/oracle.md (2026-04-07)

---

## Overview

Deploy OpenClaw Gateway on Oracle Cloud's Always Free ARM tier — up to 4 OCPUs and 24 GB RAM at no cost. Tailscale provides secure access without exposing ports publicly.

**Estimated setup time:** ~30 minutes

---

## Prerequisites

- Oracle Cloud account with Ampere ARM quota
- Tailscale account
- SSH key pair
- Model API credentials (at least one provider key)

---

## Steps

### 1. Create the VM Instance

In the Oracle Cloud Console:
- **Image:** Ubuntu 24.04 (ARM)
- **Shape:** VM.Standard.A1.Flex
- **Resources:** 2–4 OCPUs, 12–24 GB RAM, up to 200 GB boot volume
- **SSH key:** Upload your public key

### 2. Connect and Prepare

```bash
ssh ubuntu@YOUR_INSTANCE_IP
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y build-essential git curl
```

Set hostname and enable user lingering:

```bash
sudo hostnamectl set-hostname openclaw-oracle
loginctl enable-linger ubuntu
```

### 3. Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
```

Tailscale SSH replaces direct SSH — after this step, remove the Oracle VCN SSH rule. Connect via `ssh ubuntu@<tailscale-hostname>` from your other devices.

### 4. Install Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version  # should be v24.x
```

### 5. Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Or via npm:

```bash
npm install -g openclaw
```

### 6. Configure Authentication

```bash
cat > ~/.openclaw/.env << 'EOF'
ANTHROPIC_API_KEY=sk-ant-...
# OPENAI_API_KEY=sk-...
# TELEGRAM_BOT_TOKEN=...
OPENCLAW_GATEWAY_TOKEN=your-strong-secret-token
EOF
chmod 600 ~/.openclaw/.env
```

### 7. Run Onboarding

```bash
openclaw onboard --install-daemon
```

This installs a systemd user service and runs the wizard.

### 8. Harden Network Security

In Oracle Cloud Console → Networking → VCN → Security List, remove all ingress rules **except** UDP 41641 (Tailscale). This eliminates the public SSH and web port exposure entirely:

| Direction | Protocol | Port | Source |
|-----------|----------|------|--------|
| Ingress | UDP | 41641 | 0.0.0.0/0 |

All gateway access goes via Tailscale from now on.

---

## Accessing the Control UI

From any device on your Tailscale network:

```
http://<oracle-tailscale-hostname>:18789
```

Or use SSH tunnel as fallback:

```bash
ssh -N -L 18789:localhost:18789 ubuntu@<tailscale-hostname>
```

Then open `http://localhost:18789`.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| "Out of host capacity" on instance create | Try a different region or AD |
| ARM binary compatibility error | Ensure Node.js 24 ARM64 installed, not x86 |
| Gateway stuck at "Starting..." | Check `openclaw gateway status` and `lsof -nP -iTCP:18789` |
| Tailscale SSH fails | Run `sudo tailscale up` to refresh auth |

---

## Related

- [Docker Deployment](docker-deployment.md)
- [Linux Setup](linux-setup.md)
- [Tailscale Integration](../03-optimal-setups/tailscale-integration.md)
- [Remote Access](../03-optimal-setups/remote-access.md)
