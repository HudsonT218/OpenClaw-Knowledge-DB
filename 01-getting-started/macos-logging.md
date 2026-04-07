# macOS Diagnostics Logging

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/logging.md

## Overview

The macOS app provides two logging mechanisms: a **rolling diagnostics file log** for structured JSONL output, and **macOS Unified Logging** with optional unredaction for capturing private data during debugging.

---

## Rolling Diagnostics File Log

| Property | Value |
|---------|-------|
| **Default state** | Off |
| **Location** | `~/Library/Logs/OpenClaw/diagnostics.jsonl` |
| **Format** | JSONL (one JSON object per line) |
| **Access** | Debug pane in the macOS app |

Enable in the **Debug pane** in Settings. Adjust verbosity and clear logs from the same location.

> **Security note**: Treat these log files as sensitive. They may contain message content, phone numbers, and credentials. Only enable during active debugging sessions.

---

## macOS Unified Logging (Private Data)

macOS Unified Logging **redacts sensitive information by default** (phone numbers, message bodies, credentials appear as `<private>`).

To capture unredacted log data:

### Step 1: Create the Configuration Plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Enable-Private-Data</key>
    <true/>
</dict>
</plist>
```

### Step 2: Install as Root

```bash
sudo mkdir -p /Library/Preferences/Logging/Subsystems
sudo cp ai.openclaw.plist /Library/Preferences/Logging/Subsystems/ai.openclaw.plist
```

No reboot is required. New log entries after installation will capture unredacted data.

### Step 3: Stream Logs

```bash
# All OpenClaw subsystem logs
log stream --predicate 'subsystem == "ai.openclaw"'

# Specific category (e.g., voice wake)
log stream --predicate 'subsystem == "ai.openclaw" AND category CONTAINS "voicewake"'

# WebChat Swift UI
log stream --predicate 'subsystem == "ai.openclaw" AND category CONTAINS "WebChatSwiftUI"'
```

### Step 4: Clean Up After Debugging

```bash
sudo rm /Library/Preferences/Logging/Subsystems/ai.openclaw.plist
```

> **Important**: Remove the override file after debugging to prevent continued exposure of phone numbers and message bodies.

---

## Log Locations Summary

| Log Type | Path |
|---------|------|
| Gateway log | `/tmp/openclaw/openclaw-gateway.log` |
| Daily gateway logs | `/tmp/openclaw/YYYY-MM-DD.log` |
| macOS app diagnostics | `~/Library/Logs/OpenClaw/diagnostics.jsonl` |
| Unified logging | `log stream --predicate 'subsystem == "ai.openclaw"'` |

---

## Related

- [macos-health.md](macos-health.md) — Health check surfaces and probes
- [macos-overview.md](macos-overview.md) — macOS platform overview
- [logging-guide.md](../03-optimal-setups/logging-guide.md) — Gateway logging configuration
- [debugging-guide.md](../03-optimal-setups/debugging-guide.md) — Full debugging reference
