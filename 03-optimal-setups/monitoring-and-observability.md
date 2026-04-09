# Monitoring and Observability

**Last Updated**: 2026-04-08
**Confidence**: Verified (CLI commands and health endpoint) + Community-reported (third-party integrations)
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/help/faq
- https://github.com/openclaw/openclaw

## Overview

Running OpenClaw reliably — especially on a server, home lab, or in a multi-agent setup — requires monitoring its health, alerting on failures, and understanding how resources are being used over time. This document covers everything from simple CLI checks to full observability stacks.

---

## Built-In Health Endpoints

### HTTP Health Endpoint

The OpenClaw gateway exposes a health endpoint on its HTTP port (default: 18789):

```bash
# Basic health check (returns 200 OK if gateway is running)
curl http://localhost:18789/health

# JSON health snapshot (detailed)
curl http://localhost:18789/health?format=json
```

The JSON response includes:
- Gateway version
- Uptime
- Active agent count
- Active session count
- Model status per agent
- Channel connectivity status

### CLI Health Check

```bash
# Quick health snapshot (JSON)
openclaw health --json

# Verbose health with config path and target URL
openclaw health --verbose

# Full status with all agents and channels
openclaw status --all
```

---

## Setting Up Uptime Monitoring

### Option 1: Simple Cron-Based Healthcheck

Add a cron job that pings the health endpoint and sends an alert on failure:

```bash
# Add to crontab: crontab -e
# Check every 5 minutes, alert if down
*/5 * * * * curl -sf http://localhost:18789/health > /dev/null || \
  echo "OpenClaw gateway is DOWN at $(date)" | \
  mail -s "OpenClaw Alert" your@email.com
```

Or use a Telegram message via the OpenClaw webhook channel itself:

```bash
*/5 * * * * curl -sf http://localhost:18789/health > /dev/null || \
  curl -X POST http://localhost:18789/webhooks/monitoring \
    -H "X-Webhook-Secret: ${MONITORING_SECRET}" \
    -H "Content-Type: application/json" \
    -d '{"message": "ALERT: OpenClaw gateway health check failed"}'
```

### Option 2: Systemd Service Health Check

If running OpenClaw as a systemd service, add health check directives:

```ini
# /etc/systemd/system/openclaw.service
[Service]
ExecStart=/usr/local/bin/openclaw gateway start
Restart=on-failure
RestartSec=10s

# Health check — runs every 30 seconds
ExecStartPost=/bin/sh -c 'for i in $(seq 1 30); do sleep 1; curl -sf http://localhost:18789/health && exit 0; done; exit 1'
```

### Option 3: Uptime Kuma / Uptime Robot

For users running Uptime Kuma (self-hosted) or Uptime Robot (cloud):
- Monitor type: HTTP(s)
- URL: `http://your-server:18789/health`
- Expected HTTP status: 200
- Check interval: 1-5 minutes
- Alert channels: your preferred notification channel

---

## Log Monitoring and Alerting

### Stream Logs with Filtering

```bash
# Watch for errors in real time
openclaw logs --follow | grep -E '"level":"(error|warn)"'

# Watch for model failover events
openclaw logs --follow | grep -i '"failover"\|"fallback"\|"cooldown"'

# Watch for pairing events (security)
openclaw logs --follow | grep -i '"pair"\|"approve"\|"deny"'
```

### Log Rotation

By default, OpenClaw writes logs to `/tmp/openclaw/`. These are cleaned on reboot. For persistent logs:

```json5
{
  gateway: {
    log: {
      dir: "/var/log/openclaw",   // persistent log directory
      maxSizeMb: 50,              // rotate at 50 MB
      maxFiles: 7,                // keep 7 rotated files
    },
  },
}
```

Set up logrotate for persistent logs:

```
# /etc/logrotate.d/openclaw
/var/log/openclaw/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        openclaw gateway signal --sighup 2>/dev/null || true
    endscript
}
```

### Log Shipping to External Systems

**Ship to Loki (Grafana)**:

```bash
# Using promtail to ship OpenClaw logs to Loki
# /etc/promtail/promtail.yml
scrape_configs:
  - job_name: openclaw
    static_configs:
      - targets:
          - localhost
        labels:
          job: openclaw
          __path__: /var/log/openclaw/*.log
```

**Ship to Elasticsearch**:

```bash
# Using Filebeat
filebeat.inputs:
  - type: log
    paths:
      - /var/log/openclaw/*.log
    json.keys_under_root: true
    json.add_error_key: true
output.elasticsearch:
  hosts: ["localhost:9200"]
  index: "openclaw-logs-%{+yyyy.MM.dd}"
```

---

## Metrics Collection

### Node.js Process Metrics

OpenClaw is a Node.js process. Use standard process monitoring tools:

```bash
# Process stats (one-time)
ps aux | grep openclaw
top -p $(pgrep -f "openclaw gateway")

# Continuous monitoring with pidstat (Linux)
pidstat -p $(pgrep -f "openclaw gateway") 5
```

### Prometheus Integration (Community-reported)

Some community members expose OpenClaw metrics via a small sidecar. The pattern:

1. Create a small Node.js or Python script that polls `openclaw health --json` and exposes Prometheus metrics
2. Add to your Prometheus scrape config

Example exporter script (conceptual):
```javascript
// openclaw-exporter.js
const express = require('express');
const { execSync } = require('child_process');
const app = express();

app.get('/metrics', (req, res) => {
  const health = JSON.parse(execSync('openclaw health --json'));
  const metrics = [
    `openclaw_up 1`,
    `openclaw_agents_active ${health.agents?.length ?? 0}`,
    `openclaw_sessions_active ${health.sessions?.active ?? 0}`,
    `openclaw_uptime_seconds ${health.uptimeSeconds ?? 0}`,
  ].join('\n');
  res.type('text/plain').send(metrics);
});

app.listen(9100, () => console.log('OpenClaw Prometheus exporter on :9100'));
```

---

## Resource Monitoring

### Watch Gateway Resource Usage

```bash
# Real-time process monitoring
watch -n 5 'ps aux | grep openclaw | grep -v grep'

# Memory usage over time (Linux)
while true; do
  echo "$(date): $(ps -o rss= -p $(pgrep -f 'openclaw gateway'))" >> /tmp/openclaw-mem.log
  sleep 60
done

# macOS equivalent
while true; do
  echo "$(date): $(ps -o rss= -p $(pgrep -f 'openclaw gateway'))" >> /tmp/openclaw-mem.log
  sleep 60
done
```

### Session Storage Size

```bash
# Check workspace disk usage
du -sh ~/.openclaw/workspace/

# Check sessions database size
du -sh ~/.openclaw/sessions/

# Check all OpenClaw data
du -sh ~/.openclaw/
```

### Disk Space Alerting

```bash
# Alert if OpenClaw data exceeds 5GB
OPENCLAW_SIZE=$(du -sm ~/.openclaw/ | cut -f1)
if [ "$OPENCLAW_SIZE" -gt 5000 ]; then
  echo "OpenClaw data is ${OPENCLAW_SIZE}MB -- may need pruning"
fi
```

---

## OpenClaw's Own Heartbeat as a Monitor

Use OpenClaw's own heartbeat system to monitor the health of external systems, with alerts routed back through OpenClaw channels:

```markdown
<!-- HEARTBEAT.md -->
# System Health Monitor

## Every 30 minutes: Server Health Check
Check disk usage with `df -h` and memory with `free -h`. If any filesystem is above 85% full or memory is above 90% used, send an alert via message tool to the monitoring channel.

## Every 5 minutes: Critical Service Monitor
Check if the following services are running: nginx, postgres, redis. Use `systemctl is-active <service>`. If any are not active, immediately alert the on-call channel.

## Daily at 8am: Weekly Summary
Provide a brief summary of: yesterday's resource usage trends, any errors from the last 24 hours in /var/log/openclaw/, and any pending system updates.
```

---

## Model and Provider Monitoring

### Check Model Health

```bash
# Current model + auth status per agent
openclaw models status

# Test specific model connectivity
openclaw models test anthropic/claude-sonnet-4-6
openclaw models test --all

# Check current cooldowns
openclaw auth cooldowns
```

### Alert on Model Failover

Watch for failover events in the log:

```bash
# Watch for failover events
openclaw logs --follow | grep -E '"(failover|fallback|FallbackSummaryError)"'
```

When a `FallbackSummaryError` appears, all configured models have been exhausted. Set up an alert:

```bash
# Add to a monitoring script
if openclaw logs --tail 100 | grep -q "FallbackSummaryError"; then
  echo "CRITICAL: All models in cooldown!" | \
    curl -X POST http://localhost:18789/webhooks/alerts \
      -H "X-Webhook-Secret: ${ALERT_SECRET}" \
      -H "Content-Type: application/json" \
      -d "{\"message\": \"CRITICAL: All OpenClaw models are in cooldown. Check auth status.\"}"
fi
```

---

## Dashboard and Visualization

### Built-In Control UI

The gateway's web dashboard (http://localhost:18789) shows:
- Active sessions and their status
- Message history
- Agent and skill configuration
- Real-time log output

Access it from a remote machine via Tailscale:
```bash
tailscale serve https:443 / http://127.0.0.1:18789
```

### Grafana Dashboard (Community)

For advanced users running a full observability stack:
1. Set up Loki for log aggregation
2. Use Grafana's LogQL to query OpenClaw logs
3. Build panels for: error rate over time, model latency, failover frequency, session growth

Key LogQL queries:
```logql
# Error rate
rate({job="openclaw"} |= "error" [5m])

# Model latency (from JSON logs)
{job="openclaw"} | json | latencyMs > 5000

# Failover events
{job="openclaw"} |= "failover"
```

---

## Alerting Recipes

### Alert on Gateway Down

```bash
#!/usr/bin/env bash
# check-openclaw.sh — run via cron every 5 minutes
if ! curl -sf http://localhost:18789/health > /dev/null 2>&1; then
  # Try to restart
  openclaw gateway start

  # Wait 10 seconds
  sleep 10

  # Check again
  if ! curl -sf http://localhost:18789/health > /dev/null 2>&1; then
    # Send alert via any available channel
    echo "OpenClaw gateway is DOWN and restart failed at $(date)" | \
      mail -s "OpenClaw CRITICAL" admin@example.com
  fi
fi
```

### Alert on High Session Token Usage

```bash
#!/usr/bin/env bash
# check-sessions.sh
openclaw sessions stats --json | jq -r '.[] | select(.tokens > 50000) | .id' | while read session; do
  echo "Session $session has high token count — consider compacting"
done
```

---

## Summary: Monitoring Checklist

| Check | Frequency | Command |
|-------|-----------|---------|
| Gateway health | Every 5 min | `curl http://localhost:18789/health` |
| Model status | Every hour | `openclaw models status` |
| Auth cooldowns | Every hour | `openclaw auth cooldowns` |
| Session sizes | Daily | `openclaw sessions stats` |
| Disk usage | Daily | `du -sh ~/.openclaw/` |
| Log errors | Continuous | `openclaw logs --follow \| grep error` |
| Full health report | Weekly | `openclaw status --all` |

---

## Related Topics

- [../02-error-fixes/debug-mode.md](../02-error-fixes/debug-mode.md) — Debug logging and diagnostics
- [../02-error-fixes/performance-errors.md](../02-error-fixes/performance-errors.md) — Performance issue diagnosis
- [../05-memory-optimization/resource-monitoring.md](../05-memory-optimization/resource-monitoring.md) — Resource monitoring detail
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Using heartbeat for monitoring tasks
- [../03-optimal-setups/backup-and-recovery.md](../03-optimal-setups/backup-and-recovery.md) — Backup strategies
