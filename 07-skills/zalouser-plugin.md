# Zalo Personal (Zalouser) Plugin

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/zalouser.md (2026-04-07)
- https://docs.openclaw.ai/channels/zalouser.md (2026-04-07)

---

## Overview

The `zalouser` plugin enables OpenClaw to automate **personal Zalo user accounts** via the unofficial `zca-js` library. The channel ID is `zalouser` to distinguish it from any future official Zalo Business API integration (which would be `zalo`).

> **Warning:** "Unofficial automation may lead to account suspension/ban. Use at your own risk."

---

## Installation

From npm:

```bash
openclaw plugins install @openclaw/zalouser
```

From local development directory:

```bash
PLUGIN_SRC=./path/to/local/zalouser-plugin
openclaw plugins install "$PLUGIN_SRC"
cd "$PLUGIN_SRC" && pnpm install
```

Always restart the Gateway after installation:

```bash
openclaw restart
```

---

## Configuration

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      dmPolicy: "pairing",  // "open" | "pairing" | "disabled"
    },
  },
}
```

---

## Login / Auth

```bash
openclaw channels add --channel zalouser
```

This triggers a QR code login flow for the Zalo account.

---

## Available Agent Tool Capabilities

The `zalouser` tool supports:

| Capability | Description |
|-----------|-------------|
| Send messages | Text messages to threads |
| Send images | Image attachments |
| Send links | URL previews |
| Manage friends | Friend list operations |
| Manage groups | Group membership operations |
| Query user profiles | Look up Zalo user info |
| Check connection status | Verify Zalo connection state |
| Message reactions | React to messages via channel actions |

---

## CLI Operations

```bash
# Login / logout
openclaw channels add --channel zalouser       # Login
openclaw channels remove --channel zalouser    # Logout

# Status
openclaw channels status --channel zalouser

# Send a message
openclaw message send \
  --channel zalouser \
  --target "THREAD_ID" \
  --text "Hello from OpenClaw"
```

---

## Notes

- This plugin uses `zca-js`, an **unofficial** Zalo client library. Zalo may change their protocol without notice, breaking the integration.
- For the official Zalo Business API integration, see [Zalo Channel](../01-getting-started/channel-zalo.md).
- Session persistence is handled by the plugin; credentials are stored per agent workspace.

---

## Related

- [Zalo Channel (Official API)](../01-getting-started/channel-zalo.md)
- [Community Plugins](community-plugins.md)
- [Plugin Architecture](plugin-architecture.md)
