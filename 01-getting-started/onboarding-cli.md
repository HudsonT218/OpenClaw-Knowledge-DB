# CLI Onboarding

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/wizard.md (CLI onboarding page)

---

## Overview

CLI onboarding is the **recommended** way to set up OpenClaw on macOS, Linux, or Windows (via WSL2).

```bash
openclaw onboard
```

**Fastest first chat:** Use the Control UI — no channel setup needed. Run `openclaw dashboard` and chat in the browser.

To reconfigure later:

```bash
openclaw configure
openclaw agents add <name>
```

---

## QuickStart vs Advanced

Onboarding starts with a choice:

| Mode | Behavior |
|------|----------|
| **QuickStart** | Uses sensible defaults — fastest path to a working assistant |
| **Advanced** | Full control over every step |

### QuickStart Defaults

- Local gateway (loopback)
- Workspace: `~/.openclaw/workspace`
- Gateway port: **18789**
- Gateway auth: **Token** (auto-generated, even on loopback)
- Tool policy: `tools.profile: "coding"` (existing explicit profile preserved)
- DM isolation: `session.dmScope: "per-channel-peer"` when unset
- Tailscale exposure: **Off**
- Telegram + WhatsApp DMs default to **allowlist** (prompted for phone number)

---

## What Onboarding Configures (Local Mode)

### 1. Model / Auth

Choose any supported provider/auth flow:
- API key (recommended for production)
- OAuth
- Provider-specific manual auth
- Custom Provider (OpenAI-compatible, Anthropic-compatible, or Unknown auto-detect)

Then pick a default model.

**Security note:** If the agent will run tools or process webhook/hooks content, prefer the strongest latest-generation model and keep tool policy strict. Weaker/older tiers are easier to prompt-inject.

**Non-interactive options:**
- `--secret-input-mode ref`: stores env-backed refs in auth profiles instead of plaintext API key values
- In `ref` mode, the provider env var must be set; passing inline key flags without env var fails fast

**Anthropic-specific:** Interactive onboarding offers **Anthropic Claude CLI** as the preferred local path and **Anthropic API key** as the recommended production path.

### 2. Workspace

Location for agent files (default `~/.openclaw/workspace`). Seeds bootstrap files.

### 3. Gateway

- Port, bind address, auth mode, Tailscale exposure
- In interactive token mode: choose default plaintext token storage or opt into SecretRef
- Non-interactive SecretRef path: `--gateway-token-ref-env <ENV_VAR>`

### 4. Channels

Built-in and bundled chat channels: BlueBubbles, Discord, Feishu, Google Chat, Mattermost, Microsoft Teams, QQ Bot, Signal, Slack, Telegram, WhatsApp, and more.

### 5. Daemon

Installs a:
- **macOS:** LaunchAgent
- **Linux/WSL2:** systemd user unit
- **Windows:** Native Windows Scheduled Task (with per-user Startup-folder fallback)

**Daemon install notes:**
- If token auth requires a token and `gateway.auth.token` is SecretRef-managed, daemon install validates it but does not persist the resolved token into supervisor service environment metadata.
- If the configured token SecretRef is unresolved, daemon install is blocked with actionable guidance.
- If both `gateway.auth.token` and `gateway.auth.password` are configured and `gateway.auth.mode` is unset, daemon install is blocked until mode is set explicitly.

### 6. Health Check

Starts the Gateway and verifies it's running.

### 7. Skills

Installs recommended skills and optional dependencies.

---

## Remote Mode

Remote mode only configures the local client to connect to a Gateway elsewhere. It does **not** install or change anything on the remote host.

---

## Re-running Onboarding

Re-running does **not** wipe anything unless you explicitly choose **Reset** (or pass `--reset`).

- `--reset`: resets config, credentials, and sessions
- `--reset-scope full`: also resets workspace

If the config is invalid or contains legacy keys, onboarding asks you to run `openclaw doctor` first.

---

## Adding Another Agent

```bash
openclaw agents add <name>
```

Creates a separate agent with its own workspace, sessions, and auth profiles. Running without `--workspace` launches onboarding.

---

## Key Non-Interactive Flags

```bash
openclaw onboard --anthropic-api-key "$ANTHROPIC_API_KEY"
openclaw onboard --openai-api-key "$OPENAI_API_KEY"
openclaw onboard --auth-choice openai-codex
openclaw onboard --install-daemon
openclaw onboard --non-interactive
openclaw onboard --secret-input-mode ref
openclaw onboard --gateway-token-ref-env OPENCLAW_GATEWAY_TOKEN
```

**Note:** `--json` does not imply non-interactive mode. For scripts, use `--non-interactive`.
