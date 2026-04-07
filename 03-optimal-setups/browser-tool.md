# Browser Tool (OpenClaw-managed)

**Last Updated**: 2026-04-07 (Session 9 — browser tool deep dive from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/browser

---

## Overview

OpenClaw can run a **dedicated Chrome/Brave/Edge/Chromium profile** that the agent controls. It is isolated from your personal browser and managed through a small local control service inside the Gateway (loopback only).

**Key points:**
- The `openclaw` profile does **not** touch your personal browser profile.
- The agent can **open tabs, read pages, click, and type** in a safe lane.
- The built-in `user` profile attaches to your real signed-in Chrome session via Chrome MCP.
- This browser is not your daily driver — it's a safe, isolated surface for agent automation.

---

## What You Get

- A separate browser profile named **openclaw** (orange accent by default).
- Deterministic tab control (list/open/focus/close).
- Agent actions (click/type/drag/select), snapshots, screenshots, PDFs.
- Optional multi-profile support (`openclaw`, `work`, `remote`, …).

---

## Quick Start

```bash
openclaw browser --browser-profile openclaw status
openclaw browser --browser-profile openclaw start
openclaw browser --browser-profile openclaw open https://example.com
openclaw browser --browser-profile openclaw snapshot
```

---

## Plugin Control

The browser tool is a bundled plugin, enabled by default. To disable:

```json5
{
  plugins: {
    entries: {
      browser: {
        enabled: false,
      },
    },
  },
}
```

### Missing Browser Command or Tool

If `openclaw browser` is an unknown command, the most common cause is a restrictive `plugins.allow` list that doesn't include `browser`:

```json5
// Broken config:
{ plugins: { allow: ["telegram"] } }

// Fix:
{ plugins: { allow: ["telegram", "browser"] } }
```

**Important:** `browser.enabled=true` or `plugins.entries.browser.enabled=true` alone is not enough when `plugins.allow` is set. And `tools.alsoAllow: ["browser"]` does not load the bundled plugin — it only adjusts tool policy after the plugin is already loaded.

---

## Profiles: `openclaw` vs `user`

| Profile | Description |
|---------|-------------|
| `openclaw` | Managed, isolated browser (no extension required) |
| `user` | Built-in Chrome MCP attach profile — connects to your real signed-in Chrome session |

For agent browser tool calls:
- **Default**: use the isolated `openclaw` browser.
- Use `profile="user"` when existing logged-in sessions matter and the user is at the computer.

---

## Configuration

```json5
{
  browser: {
    enabled: true,
    defaultProfile: "openclaw",
    color: "#FF4500",
    headless: false,
    noSandbox: false,
    attachOnly: false,
    executablePath: "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser",
    ssrfPolicy: {
      dangerouslyAllowPrivateNetwork: true, // default trusted-network mode
      // set false for strict public-only browsing
    },
    remoteCdpTimeoutMs: 1500,
    remoteCdpHandshakeTimeoutMs: 3000,
    profiles: {
      openclaw: { cdpPort: 18800, color: "#FF4500" },
      work: { cdpPort: 18801, color: "#0066CC" },
      user: {
        driver: "existing-session",
        attachOnly: true,
        color: "#00AA00",
      },
      remote: { cdpUrl: "http://10.0.0.42:9222", color: "#00AA00" },
    },
  },
}
```

**Key config notes:**
- Browser control service binds to loopback on a port derived from `gateway.port` (default: gateway+2, so `18791`).
- `cdpUrl` defaults to the managed local CDP port when unset.
- `attachOnly: true` — never launch a local browser; only attach if already running.
- `color` + per-profile `color` tint the browser UI so you can see which profile is active.
- SSRF policy: `dangerouslyAllowPrivateNetwork: true` (default trusted-network model). Set `false` for strict public-only browsing.
- Local CDP ports allocate from 18800–18899 by default.

---

## Using Brave or Another Chromium Browser

If your system default browser is Chromium-based (Chrome/Brave/Edge), OpenClaw uses it automatically. Override with `browser.executablePath`:

```bash
openclaw config set browser.executablePath "/usr/bin/google-chrome"
```

```json5
// macOS
{ browser: { executablePath: "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" } }

// Windows
{ browser: { executablePath: "C:\\Program Files\\BraveSoftware\\Brave-Browser\\Application\\brave.exe" } }

// Linux
{ browser: { executablePath: "/usr/bin/brave-browser" } }
```

Auto-detect order: system default browser if Chromium-based; otherwise Chrome → Brave → Edge → Chromium → Chrome Canary.

---

## Local vs Remote Control

| Mode | Description |
|------|-------------|
| **Local** (default) | Gateway starts loopback control service, can launch local browser |
| **Remote control (node host)** | Run a node host on the machine with the browser; Gateway proxies browser actions |
| **Remote CDP** | Set `browser.profiles.<name>.cdpUrl` to attach to a remote Chromium browser |

Stopping behavior:
- Local managed profiles: `openclaw browser stop` stops the browser process OpenClaw launched.
- Attach-only and remote CDP profiles: `openclaw browser stop` closes the active control session and releases Playwright/CDP state (viewport, color scheme, locale, timezone, etc.).

---

## Remote CDP Providers

### Browserless

```json5
{
  browser: {
    enabled: true,
    defaultProfile: "browserless",
    profiles: {
      browserless: {
        cdpUrl: "wss://production-sfo.browserless.io?token=<BROWSERLESS_API_KEY>",
        color: "#00AA00",
      },
    },
  },
}
```

### Browserbase (with CAPTCHA solving, stealth, residential proxies)

```json5
{
  browser: {
    enabled: true,
    defaultProfile: "browserbase",
    remoteCdpTimeoutMs: 3000,
    remoteCdpHandshakeTimeoutMs: 5000,
    profiles: {
      browserbase: {
        cdpUrl: "wss://connect.browserbase.com?apiKey=<BROWSERBASE_API_KEY>",
        color: "#F97316",
      },
    },
  },
}
```

Browserbase free tier: 1 concurrent session, 1 browser hour/month.

---

## Node Browser Proxy (Zero-Config Default)

If you run a **node host** on the machine with your browser, OpenClaw auto-routes browser tool calls to that node without extra config. This is the default path for remote gateways.

- The node host exposes its local browser control server via a **proxy command**.
- `nodeHost.browserProxy.allowProfiles` restricts which profiles are reachable (empty = all).
- Disable: `nodeHost.browserProxy.enabled=false` on the node, or `gateway.nodes.browser.mode="off"` on the gateway.

---

## Existing Session via Chrome DevTools MCP

OpenClaw can attach to a running Chromium-based browser profile via Chrome DevTools MCP — reusing tabs and login state.

Built-in: the `user` profile uses Chrome MCP auto-connect (targets the default local Google Chrome profile).

For Brave, Edge, or non-default Chrome profiles, set `userDataDir`:

```json5
{
  browser: {
    profiles: {
      brave: {
        driver: "existing-session",
        attachOnly: true,
        userDataDir: "~/Library/Application Support/BraveSoftware/Brave-Browser",
        color: "#FB542B",
      },
    },
  },
}
```

---

## Security

- Browser control is **loopback-only** — access flows through the Gateway's auth or node pairing.
- The standalone loopback browser HTTP API uses shared-secret auth only: gateway token bearer auth, `x-openclaw-password`, or HTTP Basic auth.
- **Tailscale Serve identity headers and `gateway.auth.mode: "trusted-proxy"` do NOT authenticate** the standalone loopback browser API.
- If no shared-secret auth is configured, OpenClaw auto-generates `gateway.auth.token` on startup.
- Keep the Gateway and node hosts on a private network (Tailscale); avoid public exposure.
- Treat remote CDP URLs/tokens as secrets — prefer env vars or a secrets manager, not config files.

---

## Isolation Guarantees

- Local `openclaw` profiles are isolated (own user data directory + CDP port).
- Managed profiles auto-assign `cdpPort`/`cdpUrl` — only set those for remote CDP.
- `driver: "existing-session"` uses Chrome DevTools MCP; do not set `cdpUrl` for that driver.
- Browser navigation/open-tab is SSRF-guarded before and after navigation.

---

## Playwright Requirement

`mode: "file"` or `mode: "both"` (for rendered screenshots) needs a Chromium browser. Install Playwright for Docker setups:

```dockerfile
RUN npx playwright install --with-deps chromium
```

---

## Related

- [Diffs Plugin](diffs-plugin.md) — uses browser for file-mode rendering
- [Tools Reference](tools-reference.md) — all built-in tools overview
- [Sandboxing](../04-security/sandboxing.md) — sandbox modes and browser isolation
