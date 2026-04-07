# Microsoft Teams Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/msteams.md

---

## Status

Text + DM attachments are supported. Channel/group file sending requires `sharePointSiteId` + Graph permissions (see [Sending files in group chats](#sending-files-in-group-chats)). Polls are sent via Adaptive Cards. Message actions expose explicit `upload-file` for file-first sends.

> "Abandon all hope, ye who enter here." — Official docs warning

*Last confirmed: 2026-01-21*

---

## Bundled Plugin

Microsoft Teams ships as a bundled plugin in current OpenClaw releases — no separate install required.

For older builds or custom installs:

```bash
# Install via CLI
openclaw plugins install @openclaw/msteams

# Install from local checkout
openclaw plugins install ./path/to/local/msteams-plugin
```

---

## Quick Setup (Beginner)

1. Ensure the Microsoft Teams plugin is available (bundled in current releases)
2. Create an **Azure Bot** (App ID + client secret + tenant ID)
3. Configure OpenClaw with those credentials
4. Expose `/api/messages` (port 3978 by default) via a public URL or tunnel
5. Install the Teams app package and start the gateway

### Minimal Config

```json5
{
  channels: {
    msteams: {
      enabled: true,
      appId: "<APP_ID>",
      appPassword: "<APP_PASSWORD>",
      tenantId: "<TENANT_ID>",
      webhook: { port: 3978, path: "/api/messages" },
    },
  },
}
```

---

## Azure Bot Setup

1. Create an app registration in Azure Active Directory
2. Create a Bot Channel Registration (or Azure Bot resource) in Azure Portal
3. Note your **App ID** (Application/Client ID) and generate a **client secret**
4. Note your **Tenant ID**
5. Set the Messaging Endpoint to: `https://your-gateway-url/api/messages`
6. Enable the Microsoft Teams channel in the Azure Bot configuration
7. Package and install the Teams app (use the Teams Developer Portal)

---

## Environment Variables (Default Account)

| Variable | Description |
|----------|-------------|
| `MSTEAMS_APP_ID` | Azure Bot App ID |
| `MSTEAMS_APP_PASSWORD` | Azure Bot App Password (client secret) |
| `MSTEAMS_TENANT_ID` | Azure Tenant ID |

Env vars apply only to the **default** account.

---

## Access Control

### DM Access

| Setting | Behavior |
|---------|---------|
| `dmPolicy: "pairing"` | **Default.** Unknown senders get a pairing code |
| `dmPolicy: "allowlist"` | Only senders in `allowFrom` (Teams user IDs) |
| `dmPolicy: "open"` | Allow all DMs (requires `allowFrom: ["*"]`) |

### Group/Channel Access

```json5
{
  channels: {
    msteams: {
      groupPolicy: "allowlist",
      groups: {
        "<teamId>/<channelId>": {
          requireMention: true,
          allowFrom: ["<userId>"],
        },
      },
    },
  },
}
```

---

## Chat Modes

| Mode | Behavior |
|------|---------|
| `oncall` | **Default.** Respond only when @mentioned |
| `onmessage` | Respond to every message |

---

## Sending Files in Group Chats

File sending in group chats (channels/teams) requires additional Azure permissions:

1. Grant the bot `Files.ReadWrite.All` or `Sites.ReadWrite.All` on the Microsoft Graph API
2. Set `sharePointSiteId` in your config:

```json5
{
  channels: {
    msteams: {
      sharePointSiteId: "<sharepoint-site-id>",
    },
  },
}
```

**Note:** DM file attachments work without SharePoint permissions.

---

## Polls (Adaptive Cards)

Polls are sent as Teams Adaptive Cards. No additional configuration is needed for basic poll support.

---

## Threading and Sessions

Teams channel messages support thread-based sessions. The bot can reply in the same thread context or create new threads depending on configuration:

```json5
{
  channels: {
    msteams: {
      replyToMode: "thread",  // or "channel"
    },
  },
}
```

---

## Outbound Delivery Targets

Use these target formats with `openclaw message send` or cron/webhooks:

| Target Format | Delivers To |
|--------------|------------|
| `channel:<teamId>/<channelId>` | A Teams channel |
| `user:<userId>` | A DM to a specific user |
| `thread:<teamId>/<channelId>/<threadId>` | A specific thread |

---

## Multi-Account

```json5
{
  channels: {
    msteams: {
      accounts: {
        default: {
          appId: "<APP_ID_1>",
          appPassword: "<PASSWORD_1>",
          tenantId: "<TENANT_ID>",
        },
        work: {
          appId: "<APP_ID_2>",
          appPassword: "<PASSWORD_2>",
          tenantId: "<TENANT_ID_2>",
        },
      },
    },
  },
}
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Bot not receiving messages | Verify the Messaging Endpoint is correctly set in Azure Bot config and the gateway is accessible |
| Auth errors | Check App ID, App Password (client secret), and Tenant ID |
| "Unauthorized" errors | Verify the Teams channel is enabled in the Azure Bot configuration |
| File upload fails in group chats | Enable `Files.ReadWrite.All` on the Graph API and set `sharePointSiteId` |
| Bot not responding in channels | Check `groupPolicy` and `requireMention` settings; verify the bot is added to the team |
| Webhook endpoint not reachable | The gateway must be publicly accessible; use `openclaw gateway tailscale` or SSH tunnel + reverse proxy |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Mattermost](channel-mattermost.md)
- [Channel Matrix](channel-matrix.md)
- [Access Control](../04-security/access-control.md)
- [Remote Access](../03-optimal-setups/remote-access.md)
