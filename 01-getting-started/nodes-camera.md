# Camera Capture (Nodes)

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/camera.md

---

## Overview

OpenClaw enables camera capture across iOS, Android, and macOS nodes via `node.invoke`. Agents can capture still photos or video clips and receive the result as a base64-encoded payload.

All camera access is **gated behind user-controlled settings** — users must enable camera access before agents can use these commands.

---

## Platform Support

| Platform | Photos | Video | Default |
|----------|--------|-------|---------|
| iOS | Yes (jpg) | Yes (mp4) | Enabled |
| Android | Yes (jpg) | Yes (mp4) | Enabled |
| macOS app | Yes (jpg) | Yes (mp4) | **Disabled** |

**iOS/Android:** `camera.enabled` setting controls access (default: true)
**macOS:** `openclaw.cameraEnabled` in Settings → General (default: false)

All platforms require foreground operation — commands return `NODE_BACKGROUND_UNAVAILABLE` if the app is backgrounded.

---

## Commands

### `camera.list` — Enumerate Devices

Returns available camera devices with metadata:

```json
{
  "id": "device-id",
  "name": "Back Camera",
  "position": "back",
  "deviceType": "builtInWideAngleCamera"
}
```

### `camera.snap` — Capture Photo

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `facing` | `"front"` \| `"back"` | `"front"` | Camera selection |
| `maxWidth` | number | 1600 | Maximum width in pixels |
| `quality` | 0–1 | 0.9 | JPEG compression quality |
| `format` | `"jpg"` | `"jpg"` | Output format |
| `delayMs` | number | 0 (macOS: 2000) | Delay before capture |
| `deviceId` | string | — | Specific device override |

**Response:** Base64-encoded JPEG with `width` and `height` metadata. Payload is capped at **5 MB** (recompressed if needed).

### `camera.clip` — Record Video

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `facing` | `"front"` \| `"back"` | `"front"` | Camera selection |
| `durationMs` | number | 3000 | Duration (max: 60000ms) |
| `includeAudio` | boolean | true | Capture audio with video |
| `format` | `"mp4"` | `"mp4"` | Output format |
| `deviceId` | string | — | Specific device override |

**Response:** Base64-encoded MP4 with `durationMs` and `hasAudio` metadata.

---

## CLI Examples

```bash
# Capture a photo from the front camera
openclaw nodes camera snap --node <id> --facing front

# Capture a photo from the back camera with 2s delay
openclaw nodes camera snap --node <id> --facing back --delay 2000

# Record a 5-second clip without audio
openclaw nodes camera clip --node <id> --duration 5000 --no-audio

# Record a screen capture (macOS)
openclaw nodes screen record --node <id> --duration 10s --fps 15
```

---

## Platform-Specific Notes

### iOS
- Requires `NSCameraUsageDescription` permission
- Supports "While Using" and "Always" modes
- Runtime permission prompt on first use

### Android
- Requires `CAMERA` and `RECORD_AUDIO` runtime permissions
- Android will prompt users as needed
- Foreground-only: returns `NODE_BACKGROUND_UNAVAILABLE` if backgrounded

### macOS
- Uses CLI helpers for capture
- Additional `screen record` feature available via `openclaw nodes screen record`
- macOS default delay of 2000ms for `camera.snap` (to allow positioning)

---

## Security & Size Limits

- Photos are recompressed to keep base64 payload under 5 MB
- Video clips are capped at 60 seconds
- All OS permission prompts apply across platforms
- Camera access is user-controlled; agents cannot bypass settings

---

## Related

- [Nodes Guide](nodes-guide.md)
- [Location Command](nodes-location-command.md)
- [Voice Wake](voice-wake.md)
- [Talk Mode](talk-mode.md)
