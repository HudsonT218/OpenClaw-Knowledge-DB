# Gateway Security Guide

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/security/index.md (2026-04-07)

---

## Overview

OpenClaw operates on a **personal assistant security model**, not multi-tenant isolation. The system assumes "one trusted operator boundary per gateway" with potentially multiple agents. This fundamentally shapes all security decisions — it is designed for single-user or cooperative-team deployments, not hostile multi-user environments sharing one host.

> **Core assumption**: If someone can modify Gateway host state/config (`~/.openclaw`), treat them as a trusted operator. Running separate gateways across different OS users/hosts is the recommended approach for adversarial user isolation.

---

## Quick Security Audit

```bash
openclaw security audit
openclaw security audit --deep
openclaw security audit --fix
openclaw security audit --json
```

The `--fix` flag automatically corrects common misconfigurations: converts open group policies to allowlists, restores sensitive value redaction in logs, tightens filesystem permissions, and disables permissive execution policies.

---

## Hardened 60-Second Baseline

A minimalist starting configuration:

```json5
{
  gateway: {
    mode: "local",
    bind: "loopback",
    auth: { mode: "token", token: "replace-with-long-random-token" },
  },
  session: {
    dmScope: "per-channel-peer",
  },
  tools: {
    profile: "messaging",
    deny: ["group:automation", "group:runtime", "group:fs", "sessions_spawn"],
    fs: { workspaceOnly: true },
    exec: { security: "deny", ask: "always" },
    elevated: { enabled: false },
  },
  channels: {
    whatsapp: { dmPolicy: "pairing", groups: { "*": { requireMention: true } } },
  },
}
```

Keeps the Gateway loopback-only, isolates DMs per sender, and disables control-plane and runtime tools by default.

---

## DM Access Control (Four Policies)

| Policy | Behavior |
|--------|----------|
| `pairing` (default) | Unknown senders receive a one-hour pairing code; ignored until approved. Max 3 pending codes per channel. |
| `allowlist` | Unknown senders blocked entirely; no pairing handshake offered. |
| `open` | Public messaging. Requires explicit `"*"` channel allowlist entry (fail-safe opt-in). |
| `disabled` | Ignore inbound DMs completely. |

Approval happens via CLI:
```bash
openclaw pairing list <channel>
openclaw pairing approve <channel> <code>
```

Pairing allowlists store on disk at `~/.openclaw/credentials/<channel>-allowFrom.json` (default account) or `~/.openclaw/credentials/<channel>-<accountId>-allowFrom.json` (non-default accounts).

---

## DM Session Isolation

By default, all DMs route into the main session for continuity. For multi-person scenarios:

```json5
{
  session: { dmScope: "per-channel-peer" },
}
```

| Option | Behavior |
|--------|----------|
| `"main"` | All DMs share one session |
| `"per-channel-peer"` | Each channel+sender pair gets an isolated session |
| `"per-peer"` | Each sender gets one session across channels |
| `"per-account-channel-peer"` | Per-account + channel + sender |

> This is a **messaging-context boundary only**, not host-level isolation. Mutually untrusted users should still use separate gateways.

---

## Gateway Network Exposure

### Bind Modes

| Mode | Listens On |
|------|-----------|
| `"loopback"` (default) | Local clients only |
| `"lan"` | LAN interface |
| `"tailnet"` | Tailscale interface |
| `"custom"` | Custom address |

**Rules:**
- Prefer Tailscale Serve over raw LAN binds
- Never expose unauthenticated to `0.0.0.0`
- Firewall non-loopback binds to tight source IP allowlists

**Docker port publishing caveat**: Published container ports (`-p HOST:CONTAINER`) bypass host `INPUT` rules and route through Docker's forwarding chains. Use UFW's `DOCKER-USER` chain for enforcement on VPS deployments.

---

## Gateway Authentication

Three modes (authentication is **required by default**):

### Token Mode (Recommended)
```json5
{
  gateway: {
    auth: { mode: "token", token: "your-long-random-token" }
  }
}
```

### Password Mode
```json5
{
  gateway: {
    auth: { mode: "password", password: "${OPENCLAW_GATEWAY_PASSWORD}" }
  }
}
```

### Trusted-Proxy Mode
Delegates auth to an upstream reverse proxy that provides identity headers. Requires explicit `gateway.auth.trustedProxy.userHeader` and `gateway.trustedProxies` IP allowlist.

Generate a token via:
```bash
openclaw doctor --generate-gateway-token
```

**Token rotation workflow:**
1. Generate new secret → restart Gateway
2. Update remote clients (`gateway.remote.token`/`.password`)
3. Verify old credentials no longer work

---

## Reverse Proxy Configuration

```yaml
gateway:
  trustedProxies:
    - "10.0.0.1"
  allowRealIpFallback: false
  auth:
    mode: password
    password: ${OPENCLAW_GATEWAY_PASSWORD}
```

| Proxy behavior | Status |
|----------------|--------|
| Overwrite headers: `proxy_set_header X-Forwarded-For $remote_addr;` | Good |
| Append headers: `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` | Bad (spoofable) |

---

## Tailscale Integration

```json5
{
  gateway: {
    tailscale: {
      mode: "serve"  // or "funnel" for public internet
    }
  }
}
```

> **Warning**: `"funnel"` mode exposes to the public internet. Reserved for heavily restricted deployments with explicit auth enabled.

Tailscale Serve identity headers (`tailscale-user-login`) are accepted by default (`gateway.auth.allowTailscale: true`) for Control UI authentication. OpenClaw verifies identity by checking the `x-forwarded-for` address against the local Tailscale daemon.

> Do not forward Tailscale headers from your own reverse proxy; disable `gateway.auth.allowTailscale` and use shared-secret auth instead.

---

## File Permissions & Disk Hygiene

| Path | Mode | Rationale |
|------|------|-----------|
| `~/.openclaw/` | 700 | State directory full access |
| `~/.openclaw/openclaw.json` | 600 | Config contains tokens/secrets |
| `~/.openclaw/credentials/` | 700 | Channel credentials + pairing allowlists |
| `agents/<agentId>/agent/auth-profiles.json` | 600 | API keys and OAuth tokens |
| `sessions/**/*.jsonl` | 600 | Private transcripts |

> **Synced folder warning**: Never store `~/.openclaw` in iCloud, Dropbox, or Google Drive. This broadcasts tokens and transcripts to cloud sync services.

---

## Credential Storage Map

| Credential | Location |
|-----------|---------|
| WhatsApp creds | `~/.openclaw/credentials/whatsapp/<accountId>/creds.json` |
| Telegram bot token | Config or `channels.telegram.tokenFile` (file only; symlinks rejected) |
| Discord/Slack | Config or SecretRef providers |
| Pairing allowlists | `~/.openclaw/credentials/<channel>-[accountId-]allowFrom.json` |
| Model auth profiles | `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` |
| Optional secrets file | `~/.openclaw/secrets.json` |

---

## Logging & Redaction

```json5
{
  logging: {
    redactSensitive: "tools"  // or "off"
  }
}
```

Add custom patterns via `logging.redactPatterns` for environment-specific tokens, hostnames, or internal URLs.

For diagnostics, prefer `openclaw status --all` (secrets redacted) over raw logs.

---

## Sandboxing Strategy

Two complementary approaches:
1. **Full containerization**: Run entire Gateway in Docker
2. **Tool sandboxing**: Keep Gateway on host; isolate tool execution in Docker containers

Per-agent sandbox configuration:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",        // off | run | all
        scope: "agent",     // agent | session | shared
        workspaceAccess: "ro",  // none | ro | rw
        docker: {
          network: "bridge",
          securityOpt: [],
          binds: []
        }
      }
    }
  }
}
```

| Workspace access | Behavior |
|-----------------|---------|
| `"none"` | Workspace unavailable to agent (default) |
| `"ro"` | Read-only mount at `/agent` (disables write/edit/apply_patch) |
| `"rw"` | Read-write mount at `/workspace` |

**Dangerous Docker configs** (audit catches these):
- Host network mode or container namespace joining
- Bind mounts to `/etc`, `/var/run`, or credential directories
- Weakened seccomp/AppArmor profiles
- Non-loopback CDP bridge exposure

---

## Tool Access Control

Three configuration layers:
1. **Global defaults** (`tools.profile`, `tools.deny`)
2. **Per-agent overrides** (`agents.list[].tools.profile`)
3. **Execution guardrails** (`tools.exec.security`, `tools.exec.ask`)

### Tool Groups

| Group | Contents |
|-------|---------|
| `group:automation` | cron, scheduled tasks |
| `group:runtime` | exec, process, shell commands |
| `group:fs` | file read/write/edit |
| `group:elevated` | privilege escalation tools |

### Exec Security Levels

```json5
{
  tools: {
    exec: {
      security: "full",    // full | medium | low | deny
      ask: "off",          // off | always | unsafe
      host: "auto",        // gateway | node | auto | sandbox
      strictInlineEval: false
    }
  }
}
```

| Level | Behavior |
|-------|----------|
| `"full"` | No approval required (default; assumes trusted operator) |
| `"medium"` | Approval for unusual patterns |
| `"low"` | Approval for most commands |
| `"deny"` | No execution allowed |

| Ask mode | Behavior |
|----------|----------|
| `"off"` | Execute immediately |
| `"always"` | Require explicit approval |
| `"unsafe"` | Approve only unsafe-classified commands |

| Execution target | Behavior |
|-----------------|---------|
| `"gateway"` | Run on Gateway host |
| `"node"` | Run on paired macOS node |
| `"sandbox"` | Run in Docker (fails closed if sandbox disabled) |
| `"auto"` | Gateway if available, else sandbox, else fail |

### Safe Bins & Interpreter Allowlists

```json5
{
  tools: {
    exec: {
      safeBins: ["echo", "cat", "grep"],
      safeBinProfiles: {
        "python": { "safe": true, "stdin": true }
      },
      safeBinTrustedDirs: ["/usr/bin", "/usr/local/bin"]
    }
  }
}
```

> **Critical**: When using `strictInlineEval: true` with interpreter allowlists, inline code requires reapproval even for allowlisted interpreters. Without this, allowlisted interpreters can execute arbitrary inline code without re-approval.

---

## Elevated Mode

```json5
{
  tools: {
    elevated: {
      enabled: false,
      allowFrom: ["owner"],  // owner | operator | session
      require: ["ask"]       // approval mode override
    }
  }
}
```

> Do not enable elevated mode for untrusted agents or public channels.

---

## Browser Control Risks

Browser profiles can give agent access to logged-in sessions and sensitive data.

**Hardening:**
- Use a **dedicated profile** for the agent (default `openclaw` profile)
- Avoid your personal daily-driver profile
- Disable browser sync/password managers if possible
- Keep browser control **disabled for sandboxed agents** unless explicitly trusted
- Treat "browser control" as equivalent to "operator access" to whatever that profile can reach

### SSRF Policy

Default policy allows private/internal destinations (trusted-operator model). Strict mode:

```json5
{
  browser: {
    ssrfPolicy: {
      dangerouslyAllowPrivateNetwork: false,
      hostnameAllowlist: ["*.example.com"]
    }
  }
}
```

---

## Prompt Injection Mitigation

Practical mitigations (prompt guardrails alone are insufficient):

1. **Lock down DMs**: Use pairing/allowlists
2. **Require mentions in groups**: Prevent always-on activation
3. **Treat links/attachments as hostile**: Especially in untrusted content
4. **Sandbox execution**: Keep blast radius small
5. **Isolate secrets**: Store outside agent-accessible directories
6. **Use strong models**: Older/smaller models are much more vulnerable

> For tool-enabled agents or agents reading untrusted content, prompt-injection risk with older/smaller models is often too high. Use latest-generation, instruction-hardened models.

---

## Unsafe External Content Bypass Flags

These flags disable external-content safety — keep disabled in production:

- `hooks.mappings[].allowUnsafeExternalContent`
- `hooks.gmail.allowUnsafeExternalContent`
- Cron payload `allowUnsafeExternalContent` field

---

## Plugins & Extensions

Plugins run **in-process** with the Gateway — treat as trusted code:

```json5
{
  plugins: {
    allowlist: ["@scope/trusted-plugin"]
  }
}
```

**Install workflow:**
1. OpenClaw runs dangerous-code scan before install
2. `critical` findings block by default; use `--dangerously-force-unsafe-install` for break-glass
3. npm lifecycle scripts can execute code during install
4. Prefer pinned exact versions (`@scope/pkg@1.2.3`)
5. Restart Gateway after plugin changes

---

## Group Chat Security

**Group allowlists** restrict which rooms the bot will accept messages from:
- `channels.discord.guilds`: Explicit allowlist of guild IDs
- `channels.slack.channels`: Explicit allowlist of channel names
- `channels.whatsapp.groups`: Per-group settings (acts as implicit allowlist when set)
- `groupPolicy`: `"allowlist"`, `"open"`, or `"pairing"`

**Mention gating (recommended):**

```json5
{
  channels: {
    whatsapp: {
      groups: {
        "*": { requireMention: true }
      }
    }
  },
  agents: {
    list: [
      {
        id: "main",
        groupChat: { mentionPatterns: ["@bot", "@myagent"] }
      }
    ]
  }
}
```

Replying to a bot message does **not** bypass sender allowlists.

---

## Context Visibility Control

```json5
{
  channels: {
    whatsapp: {
      contextVisibility: "allowlist_quote"  // all | allowlist | allowlist_quote
    }
  }
}
```

| Option | Behavior |
|--------|----------|
| `"all"` (default) | Keep context as received |
| `"allowlist"` | Filter to allowlisted senders only |
| `"allowlist_quote"` | Like allowlist, but preserve one explicit quoted reply |

---

## Control UI Security

The Control UI requires a **secure context** (HTTPS or localhost) for device identity generation.

**Dangerous compatibility flags (avoid in production):**

```json5
{
  gateway: {
    controlUi: {
      allowInsecureAuth: false,
      dangerouslyDisableDeviceAuth: false,
      dangerouslyAllowHostHeaderOriginFallback: false
    }
  }
}
```

For non-loopback deployments, explicitly set allowed origins:

```json5
{
  gateway: {
    controlUi: {
      allowedOrigins: ["https://example.com"]
    }
  }
}
```

---

## HTTP API Security

Bearer auth on shared-secret paths (`/v1/*`, `/tools/invoke`, `/api/channels/*`) grants full operator access. Do **not** share bearer credentials with untrusted callers.

Identity-bearing modes (trusted-proxy, Tailscale Serve) respect declared `x-openclaw-scopes` headers; narrower scopes reduce access.

---

## Audit Check Reference

High-signal audit checks:

| Check ID | Severity | Issue |
|----------|----------|-------|
| `fs.state_dir.perms_world_writable` | critical | `~/.openclaw` writable by others |
| `fs.config.perms_world_readable` | critical | Config world-readable |
| `gateway.bind_no_auth` | critical | Remote bind without auth |
| `gateway.tailscale_funnel` | critical | Public internet exposure |
| `security.exposure.open_groups_with_elevated` | critical | Open groups + elevated tools |
| `browser.remote_cdp_http` | warn | Remote browser over plain HTTP |
| `sandbox.dangerous_bind_mount` | critical | Bind mount to system/credential paths |
| `tools.exec.security_full_configured` | warn | Host exec without approval guardrails |

Additional warnings: weak/short auth tokens, plugins without allowlist, unpinned npm specs, legacy model families, symlink escapes in skill folders.

---

## Incident Response Workflow

### Contain
1. Stop the Gateway: terminate process or quit macOS app
2. Restrict exposure: set `gateway.bind: "loopback"` or disable Tailscale Funnel/Serve
3. Freeze access: disable DMs or require mentions; remove `"*"` allowlist entries

### Rotate
1. Regenerate `gateway.auth.token` / `OPENCLAW_GATEWAY_PASSWORD` → restart Gateway
2. Update remote clients with new credentials
3. Rotate provider credentials (WhatsApp, Slack, Discord tokens, API keys)

### Audit
1. Review logs: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`
2. Check transcript: `~/.openclaw/agents/<agentId>/sessions/*.jsonl`
3. Review recent config changes
4. Run `openclaw security audit --deep`

### Collect Evidence
- Timestamp + host OS + OpenClaw version
- Redacted session transcript and log tail
- What attacker sent + what agent did
- Whether Gateway was exposed beyond loopback

---

## mDNS Discovery (Information Disclosure)

Gateway broadcasts via mDNS (`_openclaw-gw._tcp` on port 5353). Full mode exposes filesystem path, SSH availability, hostname info.

**Recommendation:**
```json5
{
  discovery: {
    mdns: { mode: "minimal" }  // or "off"
  }
}
```

Minimal mode enables device discovery but omits sensitive fields. Full mode is opt-in.

---

## Control Plane Tools

Two tools can make persistent system changes:
- `gateway`: Inspect/modify config (`config.get`, `config.apply`, `config.patch`, `update.run`)
- `cron`: Create scheduled jobs (persist after chat ends)

For untrusted agents:

```json5
{
  tools: {
    deny: ["gateway", "cron", "sessions_spawn", "sessions_send"]
  }
}
```

Owner-only `gateway` tool refuses to rewrite `tools.exec.ask` or `tools.exec.security`.

---

## Trust Boundary Matrix

| Control | Meaning | Common Misread |
|---------|---------|----------------|
| `gateway.auth` | Authenticates callers | "Needs per-message signatures" |
| `sessionKey` | Routes context/session | "Session key is user auth" |
| Prompt guardrails | Reduce model abuse | "Proves auth bypass" |
| `canvas.eval` | Operator capability when enabled | "Auto-vuln" |
| Local `!` shell | Operator-triggered execution | "Remote injection" |
| Node pairing | Operator-level remote execution | "Untrusted user access" |

## Not Security Vulnerabilities (By Design)

OpenClaw intentionally closes these categories:
- Prompt-injection-only chains without policy/auth/sandbox bypass
- Claims assuming hostile multi-tenant on one shared host
- Normal read-path access in shared-gateway setups
- Localhost-only deployment findings (HSTS on loopback, etc.)
- Reports treating `sessionKey` as an auth token
- Reports treating node pairing metadata as a hidden per-command approval layer

---

## CI Secret Scanning

The repository uses `detect-secrets` pre-commit hooks. CI runs all-files scans on `main` pushes and changed-file scans on PRs.

```bash
# If CI fails:
pre-commit run --all-files detect-secrets
detect-secrets audit .secrets.baseline
```

Mark false positives and commit the updated baseline.

---

## See Also

- [Hardening Guide](hardening-guide.md) — security checklist
- [Sandboxing](sandboxing.md) — sandbox mode reference
- [Exec Tool & Approvals](exec-tool-and-approvals.md) — exec approval flow
- [Threat Model (MITRE ATLAS)](threat-model-atlas.md) — formal threat model
- [Secrets Management](secrets-management.md) — SecretRef and credential storage
