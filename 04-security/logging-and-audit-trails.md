# Logging and Audit Trails

**Last Updated**: 2026-04-08
**Confidence**: Verified (log paths, config options) + Community-reported (GDPR patterns, SIEM integration)
**Sources**:
- https://openclawn.com/openclaw-selfhost-audit-logging-2/
- https://lumadock.com/tutorials/openclaw-privacy-compliance
- https://docs.getaxonflow.com/docs/integration/openclaw/
- https://www.clawctl.com/blog/openclaw-data-privacy-guide
- https://onyx.app/insights/openclaw-enterprise-evaluation-framework
- https://www.mintmcp.com/blog/secure-openclaw-enterprise

## Overview

OpenClaw logs all activity to structured log files under `/tmp/openclaw/`. For self-hosted deployments, you control where logs are stored, how long they are retained, and who can access them. This makes OpenClaw suitable for compliance workflows — but you must implement GDPR, HIPAA, and enterprise audit controls yourself, as OpenClaw does not provide a built-in compliance framework.

---

## Log Files and Locations

| Path | Contents | Default Retention |
|------|----------|------------------|
| `/tmp/openclaw/openclaw-<date>.log` | Main gateway log | Cleared on reboot (tmpfs) |
| `/tmp/openclaw/openclaw-gateway.log` | Gateway startup/shutdown events | Cleared on reboot |
| `~/.openclaw/agents/<id>/sessions/` | Conversation session files | Indefinite (must prune manually) |
| `~/.openclaw/workspace/` | Agent-created files, notes, memory | Indefinite |

**Important**: `/tmp/` is ephemeral — logs are lost on reboot. For persistent audit logs, configure log forwarding (see below).

---

## Log Configuration

```json5
{
  gateway: {
    log: {
      level: "info",          // "debug" | "info" | "warn" | "error"
      structured: true,       // JSON format for log aggregation (recommended)
      includeAgentId: true,   // include agent ID in every log entry
      path: "/var/log/openclaw/",  // persistent path (create with correct permissions)
    },
  },
}
```

### Log Levels

| Level | Volume | Use When |
|-------|--------|----------|
| `debug` | Very high | Troubleshooting specific issues |
| `info` | Medium | Normal operation with full audit trail |
| `warn` | Low | Production — only problems logged |
| `error` | Minimal | Quiet environments — only failures |

---

## What Gets Logged

At `info` level, OpenClaw logs:

| Event Category | Example Log Entry |
|---------------|------------------|
| Gateway lifecycle | `gateway:startup`, `gateway:shutdown` |
| Agent sessions | `session:start agent=main`, `session:end` |
| Incoming messages | `message:received channel=telegram sender=123456` |
| Outgoing messages | `message:sent channel=telegram` |
| Tool calls | `tool:exec command="git status"` |
| Model requests | `model:request provider=anthropic model=claude-sonnet-4-6` |
| Model responses | `model:response tokens=1234 latency=850ms` |
| Hook events | `hook:fired event=command:new` |
| Errors | `error:model provider=anthropic error="rate_limit"` |
| Security events | `auth:pairing sender=123456 result=approved` |

---

## Persistent Logging Setup

### Redirect to Persistent Directory

```bash
# Create log directory
sudo mkdir -p /var/log/openclaw
sudo chown $USER:$USER /var/log/openclaw

# Update config
# gateway.log.path: "/var/log/openclaw/"
```

### Systemd Journal Integration

When running as a systemd service, logs are automatically captured by journald:

```bash
# Follow logs in real time
journalctl -u openclaw -f

# View last 100 lines
journalctl -u openclaw -n 100

# View logs from a specific time range
journalctl -u openclaw --since "2026-04-08 09:00" --until "2026-04-08 17:00"

# Export to file for analysis
journalctl -u openclaw --since "2026-04-01" > /tmp/openclaw-april.log
```

---

## Log Rotation

Prevent logs from consuming disk space indefinitely:

```bash
# /etc/logrotate.d/openclaw
/var/log/openclaw/*.log {
    daily
    rotate 90          # keep 90 days (adjust for compliance requirements)
    compress
    delaycompress
    missingok
    notifempty
    create 644 ubuntu ubuntu
    postrotate
        # Signal OpenClaw to reopen log files (if supported)
        kill -HUP $(cat /var/run/openclaw.pid 2>/dev/null) 2>/dev/null || true
    endscript
}
```

---

## Compliance Considerations

### What OpenClaw Provides

- Per-request logging at `info` level
- Agent-scoped log tagging
- Self-hosted data residency (you choose jurisdiction)
- Manual audit via session history files
- Configurable retention via log rotation

### What OpenClaw Does NOT Provide (Build It Yourself)

- Centralized tamper-evident audit trail
- Native SIEM integration
- Automated GDPR data subject request handling
- Structured event taxonomy mapping to compliance frameworks (NIST, SOC 2, ISO 27001)
- Automatic PII detection or redaction in logs

---

## GDPR Compliance Implementation

For GDPR compliance on a self-hosted OpenClaw instance:

### Data Inventory

Identify where personal data lives:

| Location | Data Type | GDPR Relevance |
|----------|-----------|----------------|
| `/tmp/openclaw/*.log` | Message content, sender IDs, IP addresses | High — may contain PII |
| `~/.openclaw/agents/*/sessions/` | Full conversation transcripts | High — personal communications |
| `~/.openclaw/workspace/` | Notes, user profile (USER.md) | Medium — user-created content |
| `~/.openclaw/credentials/` | API keys, OAuth tokens | Low PII — high sensitivity |

### Implementing Storage Limitation

GDPR Article 5(1)(e): keep personal data only as long as necessary.

```bash
# Purge session files older than 90 days
find ~/.openclaw/agents/*/sessions/ -name "*.json" -mtime +90 -delete

# Purge log files older than 90 days
find /var/log/openclaw/ -name "*.log*" -mtime +90 -delete

# Add to crontab for automated retention
crontab -e
# Add: 0 2 * * * find ~/.openclaw/agents/*/sessions/ -name "*.json" -mtime +90 -delete
```

### Data Subject Access Request (DSAR) Procedure

When a user requests their data:

```bash
# Export all session data for a specific user (by sender ID)
grep -r "sender=123456789" /var/log/openclaw/ > /tmp/user-audit-export.txt
grep -r "sender=123456789" ~/.openclaw/agents/*/sessions/*.json >> /tmp/user-audit-export.txt

# Export memory files (if user is mentioned)
grep -r "123456789" ~/.openclaw/workspace/memory/ >> /tmp/user-audit-export.txt
```

### Right to Erasure (Article 17)

```bash
# Remove a specific user's session data
grep -rl "sender=123456789" ~/.openclaw/agents/*/sessions/ | xargs rm -f

# Remove from memory files (manual review required)
# Review: ~/.openclaw/workspace/memory/
# Review: ~/.openclaw/workspace/MEMORY.md
```

---

## HIPAA Considerations

For healthcare use cases (HIPAA), additional requirements apply:

| HIPAA Requirement | Implementation |
|------------------|----------------|
| Access logging | Enable `info`-level structured logging; log all access to ePHI |
| Encryption at rest | Encrypt `~/.openclaw/` partition; use full-disk encryption |
| Encryption in transit | All model API calls use TLS; use HTTPS for gateway |
| Audit controls | Configure log retention ≥ 6 years |
| Automatic logoff | Set session timeout in gateway config |
| Backup and DR | Implement encrypted backup procedure |

> **Important**: OpenClaw is not HIPAA-certified. Using it for ePHI requires a Business Associate Agreement (BAA) with any cloud model provider you use (Anthropic, OpenAI, etc.), if they offer one.

---

## SIEM Integration

While OpenClaw has no native SIEM connector, structured JSON logs can be forwarded to any log aggregator:

### Forwarding to Elasticsearch / OpenSearch

```bash
# Using Filebeat
# /etc/filebeat/filebeat.yml
filebeat.inputs:
  - type: log
    paths:
      - /var/log/openclaw/*.log
    json.keys_under_root: true
    json.add_error_key: true

output.elasticsearch:
  hosts: ["https://your-elasticsearch:9200"]
  index: "openclaw-logs-%{+yyyy.MM.dd}"
```

### Forwarding to Splunk

```bash
# Using Splunk Universal Forwarder
# inputs.conf
[monitor:///var/log/openclaw/*.log]
index = openclaw
sourcetype = openclaw_json
```

### Forwarding to Loki (Grafana Stack)

```yaml
# promtail config
scrape_configs:
  - job_name: openclaw
    static_configs:
      - targets: [localhost]
        labels:
          job: openclaw
          __path__: /var/log/openclaw/*.log
```

---

## Conversation Audit: Session History Files

Session history is stored as JSON in `~/.openclaw/agents/<agentId>/sessions/`:

```bash
# List sessions (most recent first)
ls -lt ~/.openclaw/agents/main/sessions/

# View a session
cat ~/.openclaw/agents/main/sessions/session-2026-04-08T09-00-00.json | jq .

# Search for a specific topic across all sessions
grep -l "password" ~/.openclaw/agents/main/sessions/*.json

# Count messages per session
for f in ~/.openclaw/agents/main/sessions/*.json; do
  echo "$f: $(jq '.messages | length' $f) messages"
done
```

---

## AxonFlow Policy Enforcement Integration

For enterprise deployments with policy enforcement, AxonFlow provides an OpenClaw integration layer that adds:
- Centralized policy audit trails
- Per-request approval workflows
- Automated compliance reporting

See [docs.getaxonflow.com/docs/integration/openclaw/](https://docs.getaxonflow.com/docs/integration/openclaw/) for integration details.

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Security hardening
- [access-control.md](access-control.md) — Pairing and allowlisting
- [vulnerability-notes.md](vulnerability-notes.md) — CVE tracking
- [../03-optimal-setups/monitoring-and-observability.md](../03-optimal-setups/monitoring-and-observability.md) — Metrics and dashboards
- [../05-memory-optimization/session-history-management.md](../05-memory-optimization/session-history-management.md) — Session pruning
