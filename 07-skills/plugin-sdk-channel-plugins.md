# Plugin SDK: Channel Plugins

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-channel-plugins.md

---

## Overview

Channel plugins connect OpenClaw to messaging platforms. Read [Building Plugins](plugin-building-guide.md) first for basic package structure and manifest setup.

---

## How Channel Plugins Work

Channel plugins do **not** need their own send/edit/react tools. OpenClaw keeps one shared `message` tool in core. Your plugin owns:

| Responsibility | Description |
|---------------|-------------|
| **Config** | Account resolution and setup wizard |
| **Security** | DM policy and allowlists |
| **Pairing** | DM approval flow |
| **Session grammar** | How provider-specific conversation IDs map to base chats, thread IDs, and parent fallbacks |
| **Outbound** | Sending text, media, and polls to the platform |
| **Threading** | How replies are threaded |

Core owns: shared message tool, prompt wiring, outer session-key shape, generic `:thread:` bookkeeping, and dispatch.

### Session Conversation Resolution

If your platform stores extra scope inside conversation IDs, keep that parsing in the plugin with `messaging.resolveSessionConversation(...)`. This is the canonical hook for mapping `rawId` to:
- Base conversation ID
- Optional thread ID
- Explicit `baseConversationId`
- `parentConversationCandidates` (ordered from narrowest to broadest parent)

---

## Approvals and Channel Capabilities

Most channel plugins do not need approval-specific code. Core owns same-chat `/approve`, shared approval button payloads, and generic fallback delivery.

Key APIs:
- `approvalCapability.authorizeActorAction` — canonical approval-auth seam
- `approvalCapability.getActionAvailabilityState` — availability state (enabled vs disabled)
- `outbound.shouldSuppressLocalPayloadPrompt` — hide duplicate local approval prompts
- `outbound.beforeDeliverPayload` — channel-specific payload lifecycle (typing indicators, etc.)
- `approvalCapability.describeExecApprovalSetup` — describe config knobs needed to enable native exec approvals

For native approval delivery, use these helpers from `openclaw/plugin-sdk/approval-runtime`:
- `createChannelExecApprovalProfile`
- `createChannelNativeOriginTargetResolver`
- `createChannelApproverDmTargetResolver`
- `createApproverRestrictedNativeApprovalCapability`
- `createChannelNativeApprovalRuntime`

---

## Walkthrough

### Step 1: Package and Manifest

```json
// package.json
{
  "name": "@myorg/openclaw-acme-chat",
  "version": "1.0.0",
  "type": "module",
  "openclaw": {
    "extensions": ["./index.ts"],
    "setupEntry": "./setup-entry.ts",
    "channel": {
      "id": "acme-chat",
      "label": "Acme Chat",
      "blurb": "Connect OpenClaw to Acme Chat."
    }
  }
}
```

```json
// openclaw.plugin.json
{
  "id": "acme-chat",
  "kind": "channel",
  "channels": ["acme-chat"],
  "name": "Acme Chat",
  "description": "Acme Chat channel plugin",
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "acme-chat": {
        "type": "object",
        "properties": {
          "token": { "type": "string" },
          "allowFrom": {
            "type": "array",
            "items": { "type": "string" }
          }
        }
      }
    }
  }
}
```

The `channel` field in `package.json` is what makes this a channel plugin.

### Step 2: Create the setup entry

The `setup-entry.ts` is a lightweight file loaded when the channel is disabled or unconfigured:

```typescript
// setup-entry.ts
import { defineSetupPluginEntry } from "openclaw/plugin-sdk/channel-core";
import { acmeChatPlugin } from "./plugin.js";

export default defineSetupPluginEntry(acmeChatPlugin);
```

### Step 3: Implement the channel plugin

```typescript
// plugin.ts
import { createChannelPlugin } from "openclaw/plugin-sdk/channel-core";

export const acmeChatPlugin = createChannelPlugin({
  id: "acme-chat",
  label: "Acme Chat",

  // Config: how to resolve account credentials
  resolveAccount: async (config) => {
    const token = config.channels?.["acme-chat"]?.token;
    if (!token) return null;
    return { token };
  },

  // Security: DM policy
  dmPolicy: (config) =>
    config.channels?.["acme-chat"]?.dmPolicy ?? "pairing",

  // Outbound: send text to the platform
  outbound: {
    async sendText({ account, destination, text }) {
      await acmeApi.sendMessage(account.token, destination, text);
    }
  }
});
```

### Step 4: Create the full entry point

```typescript
// index.ts
import { defineChannelPluginEntry } from "openclaw/plugin-sdk/channel-core";
import { acmeChatPlugin } from "./plugin.js";

let runtime: any;
const setRuntime = (r: any) => { runtime = r; };

export default defineChannelPluginEntry({
  id: "acme-chat",
  name: "Acme Chat",
  description: "Acme Chat channel",
  plugin: acmeChatPlugin,
  setRuntime,
  registerFull(api) {
    // Runtime-only registrations (services, gateway methods, etc.)
  }
});
```

---

## Narrow SDK Subpaths

Prefer narrow runtime subpaths over broader umbrella surfaces:

| Purpose | Import |
|---------|--------|
| Multi-account config | `openclaw/plugin-sdk/account-core`, `account-id`, `account-resolution`, `account-helpers` |
| Inbound route/envelope | `openclaw/plugin-sdk/inbound-envelope` |
| Inbound dispatch | `openclaw/plugin-sdk/inbound-reply-dispatch` |
| Target parsing/matching | `openclaw/plugin-sdk/messaging-targets` |
| Media loading | `openclaw/plugin-sdk/outbound-media` |
| Outbound identity/send | `openclaw/plugin-sdk/outbound-runtime` |
| Thread binding lifecycle | `openclaw/plugin-sdk/thread-bindings-runtime` |
| Approval auth | `openclaw/plugin-sdk/approval-auth-runtime` |
| Approval client | `openclaw/plugin-sdk/approval-client-runtime` |
| Approval delivery | `openclaw/plugin-sdk/approval-delivery-runtime` |
| Approval native | `openclaw/plugin-sdk/approval-native-runtime` |
| Setup patch adapters | `openclaw/plugin-sdk/setup-runtime` |
| Optional-install setup | `openclaw/plugin-sdk/channel-setup` |
| Reply dispatch | `openclaw/plugin-sdk/reply-dispatch-runtime` |
| Reply chunking | `openclaw/plugin-sdk/reply-chunking` |

---

## Env Variables for Setup

If your channel supports env-driven setup/auth and generic startup/config flows should know those env names before runtime loads, declare them in the plugin manifest with `channelEnvVars`.
