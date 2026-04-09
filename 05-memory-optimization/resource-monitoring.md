# Resource Monitoring

**Last Updated**: 2026-04-08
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

---

## Prometheus Metrics Integration

OpenClaw exposes a Prometheus-compatible metrics endpoint that can feed into standard observability stacks.

### Enable Prometheus Endpoint

Add to `openclaw.json`:

```json5
{
  gateway: {
    metrics: {
      enabled: true,
      port: 9191,
      path: "/metrics",
    },
  },
}
```

Then scrape from Prometheus:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: "openclaw"
    static_configs:
      - targets: ["localhost:9191"]
    scrape_interval: 15s
```

### Key Exposed Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `openclaw_gateway_requests_total` | Counter | Total requests processed |
| `openclaw_gateway_response_time_seconds` | Histogram | Response latency distribution |
| `openclaw_agent_sessions_active` | Gauge | Currently active sessions |
| `openclaw_model_tokens_total` | Counter | Tokens consumed by model |
| `openclaw_model_failovers_total` | Counter | Number of model failover events |
| `openclaw_cache_hits_total` | Counter | Prompt cache hits |
| `openclaw_cache_misses_total` | Counter | Prompt cache misses |

### Community Tool: openclaw-metrics

**GitHub**: https://github.com/SeanZoR/openclaw-metrics

Zero-dependency Prometheus metrics endpoint for OpenClaw gateway servers. Useful if the built-in metrics endpoint is not yet available in your OpenClaw version.

---

## Full Observability Stack (OpenTelemetry + Prometheus + Grafana)

For production deployments with multiple agents:

### Architecture

```
OpenClaw Gateway
    │
    ├── OTLP export (traces + metrics)
    │       │
    │       ▼
    │   OpenTelemetry Collector
    │       │
    │       ├── Prometheus exporter endpoint
    │       │       │
    │       │       ▼
    │       │   Prometheus (stores metrics)
    │       │       │
    │       │       ▼
    │       │   Grafana (dashboards + alerts)
    │       │
    │       └── Jaeger / Tempo (traces)
    │
    └── /metrics endpoint (direct Prometheus scrape)
```

### OpenTelemetry Config

```json5
{
  gateway: {
    telemetry: {
      enabled: true,
      endpoint: "http://localhost:4318/v1/traces",  // OTLP HTTP
      serviceName: "openclaw-gateway",
    },
  },
}
```

---

## Skills for Monitoring

### logging-observability skill

Available on playbooks.com: `openclaw/skills/logging-observability`

Adds structured log parsing, error pattern detection, and alerting rules to OpenClaw.

```bash
openclaw skills install logging-observability
```

### monitor-gen skill

Available on playbooks.com: `openclaw/skills/monitor-gen`

Generates production-ready Prometheus alerting rules and Grafana dashboard JSON from a plain-language description. Example:

```
# In chat:
"Generate alerting rules for: high CPU on gateway, model failover rate > 5/min,
session count drops to zero"
```

Output: ready-to-use `alerts.yml` and Grafana dashboard JSON.

---

## VPS Monitoring (External)

For VPS-hosted OpenClaw instances, pair with external uptime monitoring:

### LumaDock / UptimeRobot Pattern

```bash
# Health endpoint for external monitors
curl http://your-vps:18789/health

# Expected healthy response:
# {"status":"ok","gateway":"running","rpc":"ok"}
```

Configure external monitors to:
1. HTTP check `http://your-vps:18789/health` every 60 seconds
2. Alert on non-200 response or response time > 5 seconds

### pm2 for Process Monitoring

```bash
# Run OpenClaw gateway under pm2
pm2 start openclaw --name "openclaw-gateway" -- gateway start
pm2 save
pm2 startup

# pm2 monitoring commands
pm2 status
pm2 logs openclaw-gateway
pm2 monit  # live CPU/memory dashboard
```

pm2 provides automatic restarts, log rotation, and a basic live dashboard without requiring a full Prometheus stack.

---

## Alerting via Heartbeat (Advanced Pattern)

Build self-monitoring directly into the OpenClaw heartbeat for lightweight alerting without external tools:

```markdown
# HEARTBEAT.md

## Every 5 minutes
- Run `openclaw gateway status` and verify runtime is "running"
- Check active model auth: `openclaw models status`
- If any model is in cooldown, send me a Telegram alert with the model name and cooldown expiry time
- If gateway RPC probe fails, attempt `openclaw gateway restart` and alert me

## Every hour
- Report total token usage since last report
- Report cache hit rate (target: >60%)
- If cache hit rate drops below 40%, alert me — context management may need attention

## Every day at 9am
- Summarize: sessions run, errors encountered, models used, estimated API costs
- Flag any model providers that failed more than 5 times
```

---

## Related Topics
- [context-window-optimization.md](context-window-optimization.md) — Token monitoring
- [caching-strategies.md](caching-strategies.md) — Caching for performance
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Runtime errors
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — Diagnostic commands
- [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md) — Security monitoring
