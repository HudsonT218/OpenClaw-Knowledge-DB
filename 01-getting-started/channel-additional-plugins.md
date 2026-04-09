# Additional Channel Plugins: Feishu, LINE, Nostr, WeChat, QQ Bot

**Last Updated**: 2026-04-08 (Cycle 16 — QQ Bot added; introduced in v2026.3.31)
**Confidence**: Verified (channel names and pairing CLI) + Community-reported (config details, limitations)
**Sources**:
- https://docs.openclaw.ai/channels/feishu
- https://docs.openclaw.ai/channels/line
- https://docs.openclaw.ai/channels/nostr
- https://docs.openclaw.ai/channels/wechat
- https://github.com/openclaw/openclaw (channel plugin source)
- https://openclawai.io/blog/openclaw-task-brain-v2026-3-31-control-plane-security (QQ Bot announcement)

## Overview

Beyond the core channels (Telegram, WhatsApp, Discord, Slack, iMessage, Signal, Matrix), OpenClaw supports several additional messaging platforms as plugin-based channels. These channels — Feishu/Lark, LINE, Nostr, WeChat, and QQ Bot — are fully supported in the main distribution and available via the standard `channels:` config block.

All channels listed here support:
- DM pairing via `openclaw pairing` CLI
- `dmPolicy`: `pairing` | `allowlist` | `open` | `disabled`
- Standard skip/mute options
- Group/channel support (platform-dependent)

---

## Feishu (Lark)

Feishu (called Lark in international markets) is ByteDance's enterprise messaging platform. The OpenClaw Feishu channel integrates via Feishu's open platform bot API.

### Prerequisites

1. Feishu/Lark developer account at [open.feishu.cn](https://open.feishu.cn) or [open.larksuite.com](https://open.larksuite.com) (international)
2. Create a **custom app** (not a marketplace app)
3. Enable the bot feature for the app
4. Set the **bot event subscription URL** (or use long-polling mode)

### Configuration

```json5
{
  channels: {
    feishu: {
      enabled: true,
      appId: "${env:FEISHU_APP_ID}",
      appSecret: "${env:FEISHU_APP_SECRET}",
      verificationToken: "${env:FEISHU_VERIFICATION_TOKEN}",
      encryptKey: "${env:FEISHU_ENCRYPT_KEY}",   // Optional: message encryption
      dmPolicy: "pairing",
      // Transport: webhook (default) or polling
      transport: "webhook",                        // "webhook" | "polling"
      webhookPath: "/channel/feishu",             // Used if transport: "webhook"
    },
  },
}
```

### Required Bot Scopes

In the Feishu developer console, grant these permissions:
- `im:message:receive_v1` — Receive messages
- `im:message` — Send messages
- `im:chat` — Read chat info
- `contact:user.base:readonly` — Read user profiles for sender identification

### Webhook vs. Polling

- **Webhook** (recommended): Feishu POSTs new messages to your gateway. Requires a public HTTPS URL or tunnel.
- **Polling**: Gateway polls Feishu's API every few seconds. Higher latency but works behind NAT.

```bash
# If using webhook transport, expose your gateway:
# Option 1: Tailscale Serve
tailscale serve https:443 /channel/feishu http://127.0.0.1:18789/channel/feishu

# Option 2: cloudflared tunnel
cloudflared tunnel route dns <tunnel-name> feishu-bot.yourdomain.com
```

### Message Encryption

Feishu supports end-to-end message encryption for compliance environments:

```json5
{
  channels: {
    feishu: {
      encryptKey: "${env:FEISHU_ENCRYPT_KEY}",
      // Feishu signs payloads — verification is automatic with this key
    },
  },
}
```

### Enterprise (Feishu for Business)

For enterprise deployments with Feishu SSO, user IDs are tied to organization accounts. The `allowFrom` list should use Feishu Open IDs (format: `ou_XXXXX`):

```json5
{
  channels: {
    feishu: {
      dmPolicy: "allowlist",
      allowFrom: ["feishu:ou_abc123def456"],
    },
  },
}
```

### Pairing

```bash
openclaw pairing list feishu
openclaw pairing approve feishu <CODE>
```

---

## LINE

LINE is the dominant messaging platform in Japan, Taiwan, and Southeast Asia, with 90M+ active users. OpenClaw's LINE channel uses the LINE Messaging API.

### Prerequisites

1. LINE Developers console at [developers.line.biz](https://developers.line.biz)
2. Create a **provider** and a **Messaging API channel** (not LINE Official Account without API)
3. Note your **Channel Access Token** (long-lived) and **Channel Secret**

### Configuration

```json5
{
  channels: {
    line: {
      enabled: true,
      channelAccessToken: "${env:LINE_CHANNEL_ACCESS_TOKEN}",
      channelSecret: "${env:LINE_CHANNEL_SECRET}",
      dmPolicy: "pairing",
      // LINE always uses webhook delivery — no polling option
    },
  },
}
```

### Webhook Setup

LINE requires a public HTTPS webhook URL. In the LINE Developer console:
- Webhook URL: `https://your-gateway.domain/channel/line`
- Enable **Use Webhook**
- Disable **Auto-reply messages** (or it will double-respond)

### LINE vs. Other Channels: Key Differences

| Feature | LINE | Telegram | WhatsApp |
|---------|------|----------|---------|
| Webhook required | Yes (always) | Optional (can poll) | Yes |
| Group chat support | Yes | Yes | Yes |
| Reply token required | Yes (24hr expiry) | No | No |
| Rich message types | Cards, carousels, flex | Inline keyboards | Buttons only |
| Bot discovery | Via LINE ID search | Via username | QR code |

### Reply Tokens

LINE uses reply tokens for responding to messages. Each incoming message carries a `replyToken` valid for 24 hours. OpenClaw handles this transparently, but be aware:
- If the gateway is offline when a message arrives, the reply token may expire
- For delayed responses (e.g., long background tasks), use the **Push API** instead:

```json5
{
  channels: {
    line: {
      preferPushApi: true,   // Use push instead of reply tokens (requires paid plan)
    },
  },
}
```

### Group and Room Support

```json5
{
  channels: {
    line: {
      groups: {
        enabled: true,
        requireMention: true,   // Bot must be @mentioned in group
        allowFrom: ["line_group:C123abc456"],  // Allowed group IDs
      },
    },
  },
}
```

### Pairing

```bash
openclaw pairing list line
openclaw pairing approve line <CODE>
```

---

## Nostr

Nostr (Notes and Other Stuff Transmitted by Relays) is a decentralized, cryptographic messaging protocol. OpenClaw's Nostr channel allows your agent to receive and respond to direct messages on the Nostr network.

### Prerequisites

1. A Nostr keypair for your bot (private key = nsec, public key = npub)
2. One or more relay URLs (public relays available at [nostr.watch](https://nostr.watch))

### Configuration

```json5
{
  channels: {
    nostr: {
      enabled: true,
      privateKey: "${env:NOSTR_PRIVATE_KEY}",   // nsec or hex private key
      relays: [
        "wss://relay.damus.io",
        "wss://nos.lol",
        "wss://relay.nostr.band",
      ],
      dmPolicy: "pairing",
      // Nostr DMs use NIP-04 encrypted direct messages
      kind: 4,     // NIP-04 DM (default) — alternative: NIP-17 (kind: 14, draft)
    },
  },
}
```

### Keypair Generation

If you don't have a Nostr keypair:

```bash
# Using nostr-tools (npm)
npx nostr-tools keygen

# Or use any Nostr client (Damus, Amethyst, Snort) to generate a new identity
# Export the nsec (private key) for bot use
```

**Security**: Store the bot's nsec in an environment variable, never in `openclaw.json` directly. The nsec grants full control of the bot's Nostr identity.

### Relay Selection

For reliable operation, connect to 2–4 relays. More relays = better message delivery but higher network overhead:

```json5
{
  channels: {
    nostr: {
      relays: [
        "wss://relay.damus.io",      // High uptime
        "wss://relay.nostr.band",    // Good global coverage
        "wss://nos.lol",             // Fast, reliable
      ],
      reconnectDelay: 5000,          // ms to wait before reconnecting a dropped relay
    },
  },
}
```

### Nostr Identity (npub)

Your bot's npub is its public Nostr address. Share this with users who want to DM the bot. You can optionally publish a NIP-01 metadata event (kind: 0) to set a name and avatar for the bot identity.

### NIP-04 vs NIP-17

- **NIP-04** (kind: 4): Older DM standard, widely supported, some metadata leakage
- **NIP-17** (kind: 14): Gift-wrapped DMs, better privacy, less widely supported

Default is NIP-04 for compatibility.

### Pairing

```bash
openclaw pairing list nostr
openclaw pairing approve nostr <CODE>
```

### Community Note

Nostr's decentralized nature means the bot may receive messages from anonymous senders with no persistent identity beyond their keypair. Use `dmPolicy: "pairing"` to require approval before responding to unknown npubs.

---

## WeChat

WeChat (Weixin) support in OpenClaw is available but has significant limitations due to WeChat's platform policies.

### Important Limitations

> **Confidence**: Community-reported. WeChat's API constraints make this the most restricted channel.

WeChat has two bot integration pathways, and OpenClaw supports the **Official Account (OA)** pathway only:

| Pathway | Supported | Notes |
|---------|-----------|-------|
| Official Account (Subscription/Service) | Yes | Requires WeChat OA approval |
| Work WeChat (Weixin for Enterprise) | Yes (separate) | Easier approval, enterprise only |
| Personal WeChat (personal accounts) | No | Not possible via official API |
| Mini Program messaging | No | Different API, not integrated |

### WeChat Official Account Configuration

```json5
{
  channels: {
    wechat: {
      enabled: true,
      appId: "${env:WECHAT_APP_ID}",
      appSecret: "${env:WECHAT_APP_SECRET}",
      token: "${env:WECHAT_TOKEN}",           // Verification token from OA console
      encodingAesKey: "${env:WECHAT_AES_KEY}", // For encrypted messages
      dmPolicy: "pairing",
      // WeChat requires webhook delivery only
    },
  },
}
```

### Work WeChat (企业微信 / WeCom)

For enterprise deployments using Work WeChat:

```json5
{
  channels: {
    wechat: {
      mode: "work",   // "official" (default) | "work"
      corpId: "${env:WECOM_CORP_ID}",
      agentId: "${env:WECOM_AGENT_ID}",
      secret: "${env:WECOM_SECRET}",
      token: "${env:WECOM_TOKEN}",
      encodingAesKey: "${env:WECOM_AES_KEY}",
    },
  },
}
```

### Approval Requirements

To deploy a WeChat Official Account bot in production:
1. Register a WeChat Official Account (personal or enterprise)
2. Apply for **Service Account** status (Subscription Accounts have 1 message/day limit)
3. WeChat requires a real business entity for verified Service Accounts
4. Your gateway server IP must be whitelisted in the WeChat OA console

This approval process typically takes 2–4 weeks and requires Chinese business registration or a local partner. Community workaround: use Subscription Account (unverified) for testing — 1 outbound message per day.

### Pairing

```bash
openclaw pairing list wechat
openclaw pairing approve wechat <CODE>
```

---

## Channel Comparison: Platform Notes

| Channel | Region | Auth Type | Webhook Required | Group Support | Approval Required |
|---------|--------|-----------|-----------------|---------------|------------------|
| Feishu/Lark | China / Asia | App ID + Secret | Optional | Yes | No (standard bot) |
| LINE | Japan / SEA | Channel Token | Yes | Yes | No (free tier) |
| Nostr | Global | Keypair (nsec) | No (relay-based) | No (DM only) | No |
| WeChat | China | App ID + Secret | Yes | Limited | Yes (Service Account) |
| QQ Bot | China / Gaming | App ID + Secret | Yes | Yes | Yes |

---

## QQ Bot

**Introduced in**: v2026.3.31

QQ (by Tencent) is one of China's largest messaging platforms with a strong presence in gaming and younger demographics. OpenClaw's QQ Bot channel supports multi-account configurations — useful if you operate separate bots for different groups or communities.

### Prerequisites

1. A QQ developer account at [q.qq.com](https://q.qq.com) (QQ Bot platform)
2. Create a **QQ Bot application** and obtain App ID and App Secret
3. Configure your bot's allowed scopes (message receive, send, group access)
4. Optionally enable webhook mode for push delivery

### Configuration

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "${env:QQ_BOT_APP_ID}",
      appSecret: "${env:QQ_BOT_APP_SECRET}",
      dmPolicy: "pairing",
      // Multi-account: define additional accounts
      accounts: [
        { id: "gaming-bot", appId: "${env:QQ_BOT_GAMING_APP_ID}", appSecret: "${env:QQ_BOT_GAMING_SECRET}" },
      ],
      // Transport mode: webhook (default) or polling
      transport: "webhook",
      webhookPath: "/channel/qqbot",
    },
  },
}
```

### Multi-Account Support

QQ Bot was introduced with explicit multi-account support. Each account entry pairs to a separate QQ Bot application, allowing:
- One account per community or guild
- Separate personas per account (via `bindings` in `agents.list`)
- Independent pairing allowlists per account

```json5
{
  agents: {
    list: [
      {
        id: "gaming-agent",
        bindings: [{ channel: "qqbot", account: "gaming-bot" }],
      },
      {
        id: "general-agent",
        bindings: [{ channel: "qqbot" }],  // default account
      },
    ],
  },
}
```

### Limitations

- QQ Bot API is restricted to QQ's approved use cases; certain message types may require additional platform permissions
- Group invites must be accepted by a QQ user (not automatable via API)
- The QQ Bot platform has regional restrictions outside China — VPN or relay may be needed for non-CN deployments
- Community-reported: QQ Bot is new as of v2026.3.31 and documentation may lag behind the implementation

---

## Troubleshooting

### Feishu: "Invalid verification token"
The `verificationToken` in config doesn't match the Feishu console. Re-copy from App → Event Subscriptions → Verification Token.

### LINE: "The reply token has expired"
The gateway was offline or slow when the message arrived. Enable `preferPushApi: true` or ensure the gateway starts within 24 hours of receiving a message.

### Nostr: Bot not receiving messages
- Check relay connectivity: `openclaw logs --follow | grep "nostr:"`
- Verify at least one relay is online at [nostr.watch](https://nostr.watch)
- Try adding a 4th relay for redundancy

### WeChat: "ip whitelist" error
Your gateway's egress IP is not in the WeChat OA console whitelist. Add it under: Official Account Platform → Basic Configuration → IP Whitelist.

---

## Related Topics

- [channel-configuration.md](channel-configuration.md) — All channels overview
- [access-control.md](../04-security/access-control.md) — Pairing and allowlist configuration
- [channel-discord.md](channel-discord.md) — Full Discord channel guide
- [channel-telegram.md](channel-telegram.md) — Full Telegram channel guide
