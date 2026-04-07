# QQ Bot Channel

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/qqbot.md

---

## Overview

OpenClaw supports QQ Bot via the official QQ Open Platform API. The QQ Bot channel supports private/direct messages, group chats, and guild (channel) messages through separate target format types.

> **Note:** The official built-in QQ Bot support (`channels.qqbot`) was confirmed accessible at `/channels/qqbot.md`. A community plugin (`@tencent-connect/openclaw-qqbot`) also exists with additional capabilities.

---

## Prerequisites

1. Register on the [QQ Open Platform](https://q.qq.com/)
2. Create a bot application to obtain **AppID** and **AppSecret**
3. Note: "AppSecret is not stored in plaintext — if you leave the page without saving it, you'll have to regenerate a new one."

---

## Quick Setup

```bash
openclaw channels add --channel qqbot --token "AppID:AppSecret"
```

---

## Configuration

### Minimal Config

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecret: "YOUR_APP_SECRET"
    }
  }
}
```

### Using a Secret File

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecretFile: "/path/to/secret.txt"
    }
  }
}
```

### Environment Variables

```bash
QQBOT_APP_ID=your_app_id
QQBOT_CLIENT_SECRET=your_app_secret
```

### Voice Configuration

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecret: "YOUR_APP_SECRET",
      stt: {
        provider: "openai",
        model: "gpt-4o-mini-transcribe"
      },
      tts: {
        provider: "openai",
        model: "tts-1",
        voice: "alloy"
      },
      audioFormatPolicy: "auto"
    }
  }
}
```

---

## Message Target Formats

Three destination types are supported:

| Format | Type | Description |
|--------|------|-------------|
| `qqbot:c2c:OPENID` | Direct/Private | Message a specific user by their OpenID |
| `qqbot:group:GROUP_OPENID` | Group chat | Send to a QQ group |
| `qqbot:channel:CHANNEL_ID` | Guild channel | Send to a guild/channel |

> **Important:** Each bot maintains separate OpenIDs. Credentials from Bot A cannot target Bot B's users.

---

## Multi-Account Support

Run multiple QQ bots under one OpenClaw instance using nested `accounts` configuration:

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      accounts: {
        "bot-a": {
          appId: "APP_ID_A",
          clientSecret: "SECRET_A"
        },
        "bot-b": {
          appId: "APP_ID_B",
          clientSecret: "SECRET_B"
        }
      }
    }
  }
}
```

Each account gets an independent WebSocket connection.

---

## Built-in Commands

| Command | Description |
|---------|-------------|
| `/bot-ping` | Latency test |
| `/bot-version` | Framework version |
| `/bot-help` | Command listing |
| `/bot-upgrade` | Upgrade guide |
| `/bot-logs` | Export gateway logs |

---

## Community Plugin

A community-maintained plugin with additional capabilities is available:

```bash
openclaw plugins install @tencent-connect/openclaw-qqbot
```

The community plugin supports private chats, groups, channels, and rich media.

---

## Related

- [Channel Configuration](channel-configuration.md)
- [Channel Routing](channel-routing.md)
- [Security Hardening](../04-security/hardening-guide.md)
