# Location Command (Nodes)

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/location-command.md

---

## Overview

The `location.get` node command allows agents to query the current GPS/location of a paired node device. It is **disabled by default** and requires explicit user enablement on each device.

---

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| iOS | Full | "While Using" and "Always" modes; precise location requires separate grant (iOS 14+) |
| macOS | Full | "While Using" and "Always" modes |
| Android | Partial | Foreground-only; fine vs. coarse accuracy distinction; returns error if backgrounded |

---

## Enabling Location

Location must be enabled per device in app settings:
- **`location.enabledMode`**: `off` (default) or `whileUsing`
- **`location.preciseEnabled`**: boolean toggle for high-accuracy GPS

---

## Command: `location.get`

Invoked via `node.invoke` or the CLI:

```bash
openclaw nodes location get --node <id>
```

### Request Parameters

```json
{
  "timeoutMs": 10000,
  "maxAgeMs": 15000,
  "desiredAccuracy": "coarse|balanced|precise"
}
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `timeoutMs` | 10000 | Max wait for fix (ms) |
| `maxAgeMs` | 15000 | Accept cached fix if newer than this (ms) |
| `desiredAccuracy` | `"balanced"` | `coarse`, `balanced`, or `precise` |

### Response Payload

```json
{
  "latitude": 37.7749,
  "longitude": -122.4194,
  "accuracyMeters": 10.5,
  "altitudeMeters": 52.0,
  "speedMps": 0.0,
  "headingDeg": 270.0,
  "timestamp": "2026-04-07T12:00:00Z",
  "isPrecise": true,
  "source": "gps"
}
```

| Field | Description |
|-------|-------------|
| `latitude` / `longitude` | Decimal degrees |
| `accuracyMeters` | Horizontal accuracy radius |
| `altitudeMeters` | Optional altitude |
| `speedMps` | Optional speed in meters/second |
| `headingDeg` | Optional heading in degrees |
| `timestamp` | ISO 8601 UTC |
| `isPrecise` | Whether precise location was used |
| `source` | Provider: `gps`, `wifi`, `cellular`, or `unknown` |

---

## Error Codes

| Error Code | Cause |
|------------|-------|
| `LOCATION_DISABLED` | Setting is off on device |
| `LOCATION_PERMISSION_REQUIRED` | OS permission not granted |
| `LOCATION_BACKGROUND_UNAVAILABLE` | App is backgrounded (Android) |
| `LOCATION_TIMEOUT` | No position fix within `timeoutMs` |
| `LOCATION_UNAVAILABLE` | System location provider failed |

---

## Agent Tool Integration

The location command is available as the `location_get` action in the `nodes` tool:

```
nodes(action: "location_get", nodeId: "<id>", desiredAccuracy: "precise")
```

---

## Related

- [Nodes Guide](nodes-guide.md)
- [Camera Capture](nodes-camera.md)
- [iOS Companion](ios-companion.md)
- [Android Companion](android-companion.md)
