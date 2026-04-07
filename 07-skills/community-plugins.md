# Community Plugins

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/community.md

---

## Overview

Community plugins are third-party packages that extend OpenClaw with new channels, tools, providers, or other capabilities. They are discovered via **ClawHub** or npm and installed via the `openclaw plugins install` command.

---

## Installing Community Plugins

```bash
openclaw plugins install <package-name>
```

Restart the Gateway after installing new plugins.

---

## Official & Featured Community Plugins

### Codex App Server Bridge
**Package:** `openclaw-codex-app-server`

Independent bridge for Codex App Server conversations with chat-native commands. Enables integration with the Codex App Server workflow.

---

### DingTalk
**Package:** `@largezhou/ddingtalk`

Enterprise robot integration for DingTalk (Alibaba's enterprise messaging platform). Supports text messages, images, and file messages.

---

### Lossless Claw (LCM)
**Package:** `@martian-engineering/lossless-claw`

"DAG-based conversation summarization with incremental compaction" for advanced context management. An alternative compaction strategy that uses directed acyclic graph-based summarization to preserve more information than standard compaction.

---

### Opik
**Package:** `@opik/opik-openclaw`

Official monitoring plugin by Comet ML. Exports agent traces for behavior, cost, and token analysis. Useful for:
- Debugging agent behavior
- Tracking API costs
- Analyzing token usage patterns
- Monitoring response quality

---

### QQbot
**Package:** `@tencent-connect/openclaw-qqbot`

Community QQ integration (distinct from the built-in `channels.qqbot`). Supports:
- Private/direct messages
- Group chats
- Guild channels
- Rich media (images, files)

---

### wecom
**Package:** `@wecom/wecom-openclaw-plugin`

WeCom channel plugin by Tencent (WeCom = Enterprise WeChat). Features:
- Persistent WebSocket connections
- Streaming responses
- Enterprise skills integration

---

## Quality Requirements for ClawHub Listing

To be listed on ClawHub or included in the official community catalog:
- Published on ClawHub or npm
- Public GitHub repository
- Setup documentation
- Active maintenance

---

## Finding More Plugins

```bash
# Search ClawHub registry
openclaw plugins search <term>

# List installed plugins
openclaw plugins list

# Get plugin details
openclaw plugins info <package-name>
```

Browse the full catalog at [clawhub.ai](https://clawhub.ai).

---

## Related

- [Clawhub Catalog](clawhub-catalog.md)
- [Plugin Building Guide](plugin-building-guide.md)
- [Custom Skill Creation](custom-skill-creation.md)
- [Plugin Architecture](plugin-architecture.md)
