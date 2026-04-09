# Accessibility Guide

**Last Updated**: 2026-04-08
**Confidence**: Verified (Control UI features, localization list) + Unconfirmed (screen reader compatibility, RTL roadmap)
**Sources**:
- https://docs.openclaw.ai/web/control-ui
- https://openclaw-ai.com/en/docs/web/control-ui
- https://www.elegantsoftwaresolutions.com/blog/openclaw-v2026-3-13-control-ui-guide
- https://blog.kilo.ai/p/openclaws-ui-just-got-a-quiet-overhaul
- https://lobehub.com/skills/openclaw-skills-accessibility

## Overview

OpenClaw's Control UI (browser-based gateway dashboard) has seen significant accessibility improvements in 2026, particularly in the v2026.3.13 release. This guide covers current Control UI accessibility features, localization support, keyboard navigation, and known gaps.

---

## Control UI: Accessibility Features

The Control UI is accessible at `http://localhost:18789` (or port 18791 for Control-only mode).

### Current Accessibility Features

| Feature | Status | Notes |
|---------|--------|-------|
| Localization / i18n | Available | 12 languages (see below) |
| Mobile responsive | Available | Drawer navigation at ≤ 1100px width |
| Dark/Light mode | Available | Follows system preference |
| Keyboard navigation | Partial | Tab/Enter/Escape for basic navigation |
| Screen reader support | Partial | Semantic HTML; ARIA labels on key elements |
| RTL language support | Not available | Listed as future work |
| High contrast mode | Not available | Use browser/OS settings |

---

## Localization Support (v2026.4.5)

The Control UI automatically localizes based on your browser's locale setting. Supported languages:

| Code | Language |
|------|----------|
| `en` | English |
| `zh-CN` | Chinese (Simplified) |
| `zh-TW` | Chinese (Traditional) |
| `pt-BR` | Portuguese (Brazilian) |
| `de` | German |
| `es` | Spanish |
| `ja-JP` | Japanese |
| `ko` | Korean |
| `fr` | French |
| `tr` | Turkish |
| `uk` | Ukrainian |
| `id` | Indonesian |

### Forcing a Specific Locale

The Control UI detects locale from the browser. To force a specific language:

1. Change your browser's language settings, or
2. Access the Control UI URL with a `?lang=` parameter (if supported by your version):
   `http://localhost:18789?lang=de`

---

## Keyboard Navigation in Control UI

### Currently Supported

| Action | Keyboard Shortcut |
|--------|------------------|
| Navigate between panels | `Tab` / `Shift+Tab` |
| Activate buttons | `Enter` or `Space` |
| Close modals | `Escape` |
| Chat input focus | Click or `Tab` to input field |
| Submit message | `Enter` |
| Newline in message | `Shift+Enter` |

### Gaps (Known Issues)

- No keyboard shortcut to jump between major sections (Chat / Nodes / Config)
- No keyboard shortcut to start a new session (`/new`) — must type in chat
- Config editor requires mouse for tree navigation
- No skip-to-main-content link

---

## Screen Reader Compatibility

OpenClaw's Control UI uses semantic HTML with ARIA labels on interactive elements. Practical compatibility:

| Screen Reader | Status | Notes |
|--------------|--------|-------|
| macOS VoiceOver | Partial | Basic navigation works; live region updates may be missed |
| NVDA (Windows) | Partial | Similar to VoiceOver — basic navigation only |
| JAWS | Untested | No community reports |

**Practical limitation**: The chat interface uses dynamic updates (new messages appear as the agent responds). Screen readers may not announce these updates reliably without a correctly configured ARIA live region.

**Workaround**: Use OpenClaw via CLI or messaging channels (Telegram, etc.) instead of the Control UI if full screen reader support is needed. The CLI (`openclaw chat`) is fully accessible via terminal screen reader support.

---

## RTL Language Support

**Current status (April 2026)**: RTL (Arabic, Hebrew, Persian, Urdu) is NOT supported in the Control UI. Text direction is hard-coded left-to-right.

**Community workaround**: Use the RTL locale of your browser + a browser extension that forces RTL layout. Results are mixed — most text elements respect the direction, but layout panels do not.

**Roadmap note**: RTL support has been requested in GitHub issues and is listed as future work. No confirmed timeline.

---

## Accessibility for Messaging Channels

For users who prefer messaging interfaces over the web UI, all OpenClaw channels are naturally accessible:

| Channel | Accessibility Notes |
|---------|-------------------|
| Telegram | Full platform accessibility (TalkBack, VoiceOver) |
| Discord | Excellent screen reader support (Discord native) |
| Slack | Excellent screen reader support (Slack native) |
| iMessage | Full macOS/iOS accessibility |
| WhatsApp | Full mobile accessibility |

Using OpenClaw via a messaging channel rather than the Control UI provides the best accessibility experience for users who rely on assistive technology, since accessibility is handled by the platform (e.g., iOS, Android) rather than OpenClaw itself.

---

## Accessibility Skill

A community skill is available for WCAG 2.1 AA-compliant web development assistance:

```bash
openclaw skills install accessibility
```

This skill adds agent capabilities for:
- Auditing web UIs for WCAG compliance
- Suggesting ARIA roles and semantic HTML improvements
- Checking color contrast ratios
- Generating accessible form patterns

Primarily useful for developers building accessible web applications, not for end-user OpenClaw UI accessibility.

---

## CLI Accessibility

For users who find the web UI inaccessible, the OpenClaw CLI provides full functionality:

```bash
# Interactive chat via terminal
openclaw chat

# Send a single message (scriptable / non-interactive)
openclaw message "What tasks are due today?"

# Check agent status
openclaw status

# All config operations
openclaw config get/set/validate
```

Terminal interfaces are generally well-supported by screen readers and assistive technology.

---

## Reporting Accessibility Issues

The OpenClaw project accepts accessibility bug reports on GitHub:
- https://github.com/openclaw/openclaw/issues

When filing:
1. Specify the assistive technology (screen reader name and version)
2. Specify the browser and OS
3. Describe the expected vs actual behavior
4. Note which Control UI version you're using (`openclaw --version`)

---

## Related Topics
- [../01-getting-started/initial-setup.md](../01-getting-started/initial-setup.md) — Control UI access
- [../01-getting-started/internationalization.md](../01-getting-started/internationalization.md) — Full i18n documentation
- [../09-faq/general-faq.md](../09-faq/general-faq.md) — Common questions about Control UI
