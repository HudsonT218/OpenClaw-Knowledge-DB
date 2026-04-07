# Device Model Database

**Last Updated**: 2026-04-07 (Session 40)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/device-models.md

---

## Overview

The macOS companion app displays friendly Apple device model names in the **Instances** UI by mapping Apple model identifiers (e.g. `iPad16,6`, `Mac16,6`) to human-readable names. The mapping is vendored as JSON inside the macOS app bundle.

This is a developer reference for contributors maintaining or updating the device name database.

---

## Storage Location

```
apps/macos/Sources/OpenClaw/Resources/DeviceModels/
```

Files in this directory:
- `ios-device-identifiers.json` — iOS device model names
- `mac-device-identifiers.json` — macOS device model names
- `NOTICE.md` — pinned upstream commit hashes
- `LICENSE.apple-device-identifiers.txt` — upstream MIT license

---

## Data Source

The mapping is vendored from the MIT-licensed repository:

- **`kyle-seongwoo-jun/apple-device-identifiers`**

JSON files are pinned to specific upstream commits (recorded in `NOTICE.md`) to keep builds deterministic.

---

## Updating the Database

1. Pick the upstream commits to pin to (one for iOS, one for macOS).
2. Update the commit hashes in `NOTICE.md`.
3. Re-download the JSON files at the pinned commits:

```bash
IOS_COMMIT="<commit sha for ios-device-identifiers.json>"
MAC_COMMIT="<commit sha for mac-device-identifiers.json>"

curl -fsSL "https://raw.githubusercontent.com/kyle-seongwoo-jun/apple-device-identifiers/${IOS_COMMIT}/ios-device-identifiers.json" \
  -o apps/macos/Sources/OpenClaw/Resources/DeviceModels/ios-device-identifiers.json

curl -fsSL "https://raw.githubusercontent.com/kyle-seongwoo-jun/apple-device-identifiers/${MAC_COMMIT}/mac-device-identifiers.json" \
  -o apps/macos/Sources/OpenClaw/Resources/DeviceModels/mac-device-identifiers.json
```

4. Verify `LICENSE.apple-device-identifiers.txt` still matches upstream (replace if the upstream license changes).
5. Confirm the macOS app builds cleanly:

```bash
swift build --package-path apps/macos
```

---

## Notes

- This database only affects display names in the Instances UI — it has no impact on runtime behavior.
- End users do not need to interact with this database.
- Updates are typically bundled with macOS app releases as new Apple devices are announced.

---

## Related Docs

- [macOS App](macos-overview.md) — overview of the macOS companion app
- [macOS Health Checks](macos-health.md) — health check details
