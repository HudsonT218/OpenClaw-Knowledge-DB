# Security Hardening Guide

**Last Updated**: 2026-04-06
**Confidence**: Verified (official docs) + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/security (referenced)
- https://docs.openclaw.ai/channels/pairing
- https://docs.openclaw.ai/tools/skills (security notes section)
- https://openclaw.ai (community testimonials)

## Overview

OpenClaw runs on your own hardware with access to your files, browser, shell, and messaging accounts. Proper security configuration is critical. This guide covers the key hardening steps.

---

## Hardening Checklist

- [ ] Use `dmPolicy: "pairing"` (never `open`)
- [ ] Protect `~/.openclaw/credentials/` with `chmod 700`
- [ ] Use HTTPS / reverse proxy if exposing Gateway externally
- [ ] Require bot mention in group chats (`requireMention: true`)
- [ ] Review pending pairings regularly
- [ ] Keep `allowFrom` lists minimal
- [ ] Audit all installed skills before enabling
- [ ] Use sandboxed runs for untrusted inputs
- [ ] Set `gateway.controlUi.allowedOrigins` if accessing from non-localhost
- [ ] Rotate API keys periodically
- [ ] Disable skills you don't use

---

## 1. Channel Access Control

### Set Restrictive DM Policy

```json5
{
  channels: {
    telegram: { dmPolicy: "pairing" },
    whatsapp: { dmPolicy: "pairing" },
    discord: { dmPolicy: "pairing" },
  },
}
```

Never use `dmPolicy: "open"` on a production setup.

### Restrict Group Access

```json5
{
  channels: {
    discord: {
      requireMention: true,         // must be @mentioned
      groups: {
        allowFrom: ["discord:channel-id"]
      },
    },
  },
}
```

---

## 2. File System Permissions

```bash
# Protect credentials directory
chmod 700 ~/.openclaw/credentials/

# Protect config file
chmod 600 ~/.openclaw/openclaw.json

# Protect workspace
chmod 750 ~/.openclaw/workspace/
```

---

## 3. Network Security

### Local-only (default, most secure)

By default, the Gateway only listens on `127.0.0.1:18789`. Leave it this way if you only access it locally.

### If You Need Remote Access

**Use a reverse proxy with HTTPS**, not raw port exposure:

```nginx
# nginx example
server {
    listen 443 ssl;
    server_name openclaw.yourdomain.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

### Control UI Origin Allowlist

If accessing the dashboard from a non-localhost origin:
```json5
{
  gateway: {
    controlUi: {
      allowedOrigins: ["https://openclaw.yourdomain.com"],
    },
  },
}
```

---

## 4. Skill Security

From the official docs:
> "Treat third-party skills as **untrusted code**. Read them before enabling."

Best practices:
- Only install skills from ClawHub (`clawhub.ai`) or sources you trust
- Read the `SKILL.md` of any third-party skill before enabling
- Use sandboxed runs for risky tools or untrusted inputs
- Use agent skill allowlists to limit which skills each agent can access:

```json5
{
  agents: {
    list: [
      { id: "untrusted", skills: [] },        // no skills
      { id: "restricted", skills: ["weather", "web_search"] },
    ],
  },
}
```

See: `docs.openclaw.ai/gateway/sandboxing` for sandboxing configuration.

---

## 5. API Key Management

- Store API keys only in `~/.openclaw/credentials/` (managed by openclaw)
- Never commit API keys to git
- Use `openclaw config unset` to remove keys rather than manually editing
- Set minimum-permission API keys where providers allow it

```bash
# Remove a key properly
openclaw config unset providers.anthropic.apiKey

# Re-set a key via onboarding
openclaw onboard
```

---

## 6. Tool Restrictions

Limit which tools are available per agent:

```json5
{
  agents: {
    defaults: {
      tools: {
        deny: ["exec"],    // block shell execution for all agents
      },
    },
    list: [
      {
        id: "safe",
        tools: {
          allow: ["web_search", "message"],  // only these tools
        },
      },
    ],
  },
}
```

Tool allow/deny lists use the tool names from the built-in tools table (see Tools & Plugins docs).

---

## 7. Prompt Injection Defense

The official docs recommend:
> "For tool-enabled agents or untrusted inputs, avoid older/weaker model tiers."

Additional steps:
- Use the strongest available model (`agents.defaults.model.primary`)
- Avoid `open` DM policy to limit attack surface
- Monitor logs for unexpected tool invocations: `openclaw logs --follow`

---

## 8. VirusTotal Partnership

OpenClaw has partnered with VirusTotal for skill security scanning. Skills installed via ClawHub are automatically scanned.

Source: https://openclaw.ai/blog/virustotal-partnership

---

## Related Topics
- [access-control.md](access-control.md) — Pairing and allowlist details
- [api-key-management.md](api-key-management.md) — Key management
- [network-security.md](network-security.md) — Network hardening
- [vulnerability-notes.md](vulnerability-notes.md) — Known issues
- [../07-skills/skill-troubleshooting.md](../07-skills/skill-troubleshooting.md) — Skill security
