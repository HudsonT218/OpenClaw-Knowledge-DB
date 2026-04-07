# Browser Login & Profile Management

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/browser-login.md (2026-04-07)

---

## Overview

OpenClaw uses an isolated Chrome profile for browser-based tasks. For services with strong bot-detection (like X/Twitter), the recommended approach is to sign in manually within the OpenClaw browser rather than providing credentials to the agent.

---

## Chrome Profile Architecture

OpenClaw operates a separate, isolated Chrome profile named **`openclaw`** with distinctive orange-tinted UI.

### Profile Selection Rules

| Scenario | Profile to Use |
|----------|---------------|
| Default agent browsing | `openclaw` isolated profile |
| Access existing sessions | User profile (when agent can request approval) |
| Multiple profiles | Specify explicitly with `--browser-profile <name>` |

> Do not use your personal daily-driver browser profile for agent tasks. This exposes your personal session cookies and stored credentials.

---

## Manual Login Workflow

The recommended method for authenticated services:

1. Request the agent launch the browser for manual authentication — or use CLI:
   ```bash
   openclaw browser start
   openclaw browser open https://x.com
   ```

2. Log in manually in the browser window that appears

3. Confirm login is complete

4. The agent can then use the browser while session is active

For non-default profiles:
```bash
openclaw browser open https://x.com --browser-profile <name>
```

---

## X/Twitter Workflow

For reading, searching, and posting on X/Twitter, use the **host browser with manual login**:

```bash
openclaw browser open https://x.com --browser-profile openclaw
```

**Reason:** X/Twitter's bot-detection is aggressive. Signing in manually within the OpenClaw browser avoids triggering anti-bot protections that could flag the account.

---

## Sandboxed Environment Configuration

Sandboxed agents increase bot-detection risks because the browser runs in a container context. To enable host browser access from within a sandboxed agent:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",
        browser: { allowHostControl: true }
      }
    }
  }
}
```

Then target the host browser explicitly:
```bash
openclaw browser open https://x.com --browser-profile openclaw --target host
```

---

## Security Considerations

- The `openclaw` browser profile is isolated from your personal profile by default
- Treat "browser control" as equivalent to "operator access" to whatever that profile can reach
- Avoid enabling browser sync or password managers in the agent profile
- Keep browser control disabled for sandboxed agents unless explicitly trusted
- See [Browser Control Risks](../04-security/gateway-security-guide.md#browser-control-risks) for full security guidance

---

## Related Docs

- [Browser Tool](browser-tool.md) — full browser tool reference
- [Browser Linux Troubleshooting](browser-linux-troubleshooting.md) — snap Chromium conflicts
- [Browser WSL2 Troubleshooting](browser-wsl2-troubleshooting.md) — Windows/WSL2 remote CDP setup
- [Gateway Security Guide](../04-security/gateway-security-guide.md) — browser SSRF policy
