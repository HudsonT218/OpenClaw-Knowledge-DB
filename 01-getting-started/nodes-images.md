# Node Image and Media Handling

**Last Updated**: 2026-04-07 (Session 33)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/images.md (2026-04-07)

---

## Overview

OpenClaw handles inbound and outbound media (images, audio, video, documents) through nodes and channel integrations. Media is processed through a unified pipeline with provider-specific size limits, automatic format normalization, and optional vision/transcription before command parsing.

---

## Outbound Media (Sending)

Send media with the `--media` flag or via message send commands:

```bash
openclaw message send --channel whatsapp --target +1555... \
  --media ./photo.jpg --message "Check this out"
```

### Resize and Recompression

Images are automatically processed before sending:

| Type | Behavior |
|------|----------|
| Images | Resized to max 2048px, recompressed as JPEG |
| Images (max size) | Up to 50 MB default |
| Audio/Video | Capped at 16 MB |
| Documents | Up to 100 MB |

**GIF-style playback**: Send an MP4 with `gifPlayback: true` for animated GIF behavior in supported channels (e.g., WhatsApp).

---

## Inbound Media (Receiving)

When a user sends media to OpenClaw, the node/channel processes it automatically:

1. Media is downloaded to a temporary file
2. Context fields `{{MediaPath}}` and `{{MediaUrl}}` are populated
3. Media understanding (vision or transcription) runs **before** command parsing
4. For audio: `{{Transcript}}` is set and used for command parsing

### Auto-Reply Pipeline

The reply pipeline supports:
- Plain text response
- Single media URL
- Multiple media URLs (processed sequentially)

All output goes through the same validation pipeline as direct sends. Oversized or unreadable media generates clear error logs.

---

## Media Understanding Limits

Configure understanding limits in `agents.defaults`:

```json5
{
  agents: {
    defaults: {
      imageUnderstandingMaxBytes: 10485760,   // 10 MB default
      audioUnderstandingMaxBytes: 20971520,   // 20 MB default
      videoUnderstandingMaxBytes: 52428800    // 50 MB default
    }
  }
}
```

---

## Docker/Sandbox Media Isolation

When running in Docker sandbox mode, media can be isolated to workspace directories:

```json5
{
  sandbox: {
    mediaWorkspaceDir: "/workspace/media"
  }
}
```

This prevents media from leaking outside the sandboxed environment.

---

## Node `photos.latest` Command

macOS and iOS nodes expose a `photos.latest` command for retrieving recent photos from the device's photo library:

```bash
openclaw nodes invoke --node <idOrNameOrIp> \
  --command photos.latest \
  --params '{"limit": 1}'
```

This is separate from inbound WhatsApp/Telegram media — it accesses the device's local photo library directly.

---

## Context Variables Summary

| Variable | Set When |
|----------|---------|
| `{{MediaPath}}` | Inbound media received (local file path) |
| `{{MediaUrl}}` | Inbound media received (URL reference) |
| `{{Transcript}}` | Inbound audio transcribed (used for command parsing) |

---

## Related

- [Nodes Guide](nodes-guide.md)
- [Audio and Voice Notes](audio-voice-notes.md)
- [Media Understanding](nodes-media-understanding.md)
- [Channel Configuration](channel-configuration.md)
