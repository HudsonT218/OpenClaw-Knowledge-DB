# Location Message Handling

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/location.md (2026-04-07)

---

## Overview

OpenClaw parses shared location messages from supported chat channels into human-readable text and structured context fields. Agents receive both a rendered text representation and typed coordinate/metadata fields.

---

## Supported Channels

| Channel | Location Types |
|---------|---------------|
| Telegram | Location pins, venues, live locations |
| WhatsApp | Location messages, live location shares |
| Matrix | `m.location` events with `geo_uri` format |

---

## Text Rendering Format

Locations are rendered to conversation text using emoji prefixes:

| Type | Format |
|------|--------|
| Pin (coordinates only) | `📍 48.858844, 2.294351 ±12m` |
| Named place | `📍 Eiffel Tower — Champ de Mars, Paris (48.858844, 2.294351 ±12m)` |
| Live location share | `🛰 Live location: 48.858844, 2.294351 ±12m` |

Optional caption text appears on the line after the location.

---

## Context Fields

When a location is detected, these fields are populated in the message context:

| Field | Type | Description |
|-------|------|-------------|
| `LocationLat` | number | Latitude coordinate |
| `LocationLon` | number | Longitude coordinate |
| `LocationAccuracy` | number (optional) | Accuracy radius in meters |
| `LocationName` | string (optional) | Place name |
| `LocationAddress` | string (optional) | Street address |
| `LocationSource` | string | `pin`, `place`, or `live` |
| `LocationIsLive` | boolean | Whether this is a live/moving location |

---

## Platform-Specific Details

### Telegram

- **Venue messages** → `LocationName` + `LocationAddress` populated
- **Live location** → `LocationIsLive: true`, updates as position changes
- **Standard location pin** → coordinates only

### WhatsApp

- Caption field included if user adds one
- Live location supported with continuous updates

### Matrix

- `m.location` events with `geo_uri:` format parsed
- Altitude data from `geo_uri` is discarded (not propagated)
- `LocationName` populated from optional description field

---

## Notes

- Location messages are not filterable via `dmPolicy` — they are treated as regular messages.
- Agent workspace tools (like `location.get`) are for requesting location **from** a node device. This document covers location messages **received from** chat channels.
- Live location updates generate new message events as the position changes.

---

## Related

- [Location Command (Nodes)](nodes-location-command.md)
- [Channel Configuration](channel-configuration.md)
- [Telegram Channel](channel-telegram.md)
- [WhatsApp Channel](channel-whatsapp.md)
