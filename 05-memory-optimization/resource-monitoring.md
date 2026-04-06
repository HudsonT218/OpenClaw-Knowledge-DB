# Resource Monitoring

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/health
- https://docs.openclaw.ai/help/faq

## Overview

Tools and methods for monitoring OpenClaw's resource usage, health, and performance.

## Built-in Monitoring Commands

```bash
# Quick overall health
openclaw status

# Safe shareable report with full detail
openclaw status --all

# Deep probes (includes channel health checks)
openclaw status --deep

# Gateway-specific health snapshot (JSON)
openclaw health --json

# Verbose gateway health (shows config path, target URL)
openclaw health --verbose

# Live log tail
openclaw logs --follow

# Model auth and availability status
openclaw models status

# Channel connectivity check
openclaw channels status --probe
```

## In-Chat Monitoring

```
/status   — session state, token usage, current model, cache stats
```

## Token Usage Tracking

```bash
# Live token monitoring
openclaw logs --follow | grep -i "token\|usage\|cache"

# Status shows per-session token breakdown
/status

# openclaw status --all includes aggregated metrics
```

Key metrics to watch:
- Input tokens per session
- Cache hit tokens vs uncached
- Output tokens
- Session compaction frequency

## Gateway Health Endpoint

The running gateway exposes a health endpoint:
```bash
# WebSocket health snapshot
openclaw health --json

# HTTP (if gateway exposes it)
curl http://127.0.0.1:18789/health
```

## Service/Daemon Monitoring

```bash
# Check if daemon is running
openclaw gateway status

# Shows:
# Runtime: running/stopped
# RPC probe: ok/failed
# Port: 18789
# Config path: ~/.openclaw/openclaw.json
```

For macOS (launchd):
```bash
launchctl list | grep openclaw
```

For Linux (systemd):
```bash
systemctl --user status openclaw
```

## Log Files

```bash
# Location
ls -lt /tmp/openclaw/openclaw-*.log

# Tail the latest
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"

# Filter for errors only
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)" | grep -i error
```

## Resource Usage (System Level)

```bash
# Find the Gateway process
ps aux | grep openclaw

# Memory usage
top -pid $(pgrep -f "openclaw gateway")

# Node.js heap stats (if running from source)
node --expose-gc
```

For production deployments, consider:
- `pm2` for process monitoring with restart policies
- `htop` or `btop` for live system monitoring
- Prometheus + Grafana if you have many agents

## Alerts via Heartbeat

Set up monitoring alerts through the heartbeat:

```markdown
# HEARTBEAT.md

## Every 15 minutes
- Check openclaw gateway status
- If gateway is down, attempt restart and send me an alert on Telegram
- Check if any model providers are in cooldown status
- If error rate exceeds threshold, alert me
```

## Related Topics
- [context-window-optimization.md](context-window-optimization.md) — Token monitoring
- [caching-strategies.md](caching-strategies.md) — Caching for performance
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Runtime errors
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — Diagnostic commands
