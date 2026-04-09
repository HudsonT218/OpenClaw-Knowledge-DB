# Docker Compose Full-Stack Patterns

**Last Updated**: 2026-04-08
**Confidence**: Verified (OpenClaw Docker behavior) + Community-reported (multi-service composition patterns)
**Sources**:
- https://docs.openclaw.ai/install/docker
- https://docs.openclaw.ai/gateway/configuration
- https://github.com/openclaw/openclaw (community Docker examples)
- https://discord.gg/clawd (full-stack deployment discussions)

## Overview

This document provides production-ready Docker Compose configurations for running OpenClaw alongside its common companion services: **Ollama** (local LLM inference), **Redis** (caching/session store), **PostgreSQL** (persistent storage), and **Prometheus + Grafana** (monitoring stack).

Single-service Docker is covered in [docker-deployment.md](../01-getting-started/docker-deployment.md). This document focuses on **multi-service compositions** — from the minimal two-service setup to the full production stack.

---

## Stack Options at a Glance

| Stack | Services | Use Case |
|-------|---------|---------|
| Minimal | OpenClaw + Ollama | Local LLM, offline-capable |
| Standard | OpenClaw + Ollama + Redis | Local LLM + response caching |
| Production | OpenClaw + Ollama + Redis + PostgreSQL | Full persistence, multi-user |
| Full | All above + Prometheus + Grafana | Production with observability |

---

## Stack 1: OpenClaw + Ollama (Local LLM)

The most popular combination: run inference locally with zero cloud dependency.

```yaml
# docker-compose.yml
name: openclaw-local

services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama-models:/root/.ollama
    # GPU support (remove if no GPU):
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - openclaw-data:/root/.openclaw
    environment:
      - OPENCLAW_HOME=/root/.openclaw
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      ollama:
        condition: service_started
    healthcheck:
      test: ["CMD", "openclaw", "health", "--json"]
      interval: 60s
      timeout: 15s
      retries: 3
      start_period: 30s

volumes:
  ollama-models:
  openclaw-data:
```

**OpenClaw config** (`~/.openclaw/openclaw.json` inside the volume):
```json5
{
  models: {
    providers: {
      ollama: {
        baseUrl: "http://ollama:11434",   // container name = DNS hostname
        enabled: true,
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.3:70b",
        fallbacks: ["ollama/qwen2.5:32b", "ollama/mistral:latest"],
      },
    },
  },
}
```

**Pull models into Ollama** (run once after first start):
```bash
docker exec ollama ollama pull llama3.3:70b
docker exec ollama ollama pull qwen2.5:32b
```

**CPU-only setup** (remove the `deploy.resources` block and use smaller models):
```bash
docker exec ollama ollama pull qwen2.5:7b
docker exec ollama ollama pull phi4:latest
```

---

## Stack 2: OpenClaw + Ollama + Redis

Add Redis for response caching and session state (useful for multi-user setups and reducing repeated LLM calls).

```yaml
# docker-compose.yml
name: openclaw-standard

services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama-models:/root/.ollama

  redis:
    image: redis:7-alpine
    container_name: openclaw-redis
    restart: unless-stopped
    ports:
      - "127.0.0.1:6379:6379"    # bind to loopback only — do not expose publicly
    volumes:
      - redis-data:/data
    command: >
      redis-server
      --appendonly yes
      --appendfsync everysec
      --maxmemory 512mb
      --maxmemory-policy allkeys-lru
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - openclaw-data:/root/.openclaw
    environment:
      - OPENCLAW_HOME=/root/.openclaw
      - OLLAMA_BASE_URL=http://ollama:11434
      - REDIS_URL=redis://redis:6379
    depends_on:
      ollama:
        condition: service_started
      redis:
        condition: service_healthy

volumes:
  ollama-models:
  openclaw-data:
  redis-data:
```

**Note on Redis integration**: OpenClaw's memory backends and plugin system can use Redis for cross-session caching. The `REDIS_URL` environment variable is consumed by community plugins (e.g., `@openclaw/redis-cache`) — verify your installed plugins support it.

---

## Stack 3: OpenClaw + Ollama + Redis + PostgreSQL

Full production stack with PostgreSQL for durable storage of memory, sessions, and audit logs.

```yaml
# docker-compose.yml
name: openclaw-production

services:
  postgres:
    image: postgres:16-alpine
    container_name: openclaw-postgres
    restart: unless-stopped
    ports:
      - "127.0.0.1:5432:5432"    # loopback only
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    environment:
      POSTGRES_USER: openclaw
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: openclaw
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openclaw -d openclaw"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  redis:
    image: redis:7-alpine
    container_name: openclaw-redis
    restart: unless-stopped
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - redis-data:/data
    command: >
      redis-server
      --appendonly yes
      --requirepass ${REDIS_PASSWORD}
      --maxmemory 1gb
      --maxmemory-policy allkeys-lru
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    volumes:
      - ollama-models:/root/.ollama
    # Internal only — not exposed on host ports for security
    expose:
      - "11434"

  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - openclaw-data:/root/.openclaw
    environment:
      - OPENCLAW_HOME=/root/.openclaw
      - OLLAMA_BASE_URL=http://ollama:11434
      - REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379
      - DATABASE_URL=postgresql://openclaw:${POSTGRES_PASSWORD}@postgres:5432/openclaw
      - NODE_ENV=production
    env_file:
      - .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      ollama:
        condition: service_started
    healthcheck:
      test: ["CMD", "openclaw", "health", "--json"]
      interval: 60s
      timeout: 15s
      retries: 3
      start_period: 45s

volumes:
  postgres-data:
  redis-data:
  ollama-models:
  openclaw-data:
```

**`.env` file** (never commit this):
```bash
POSTGRES_PASSWORD=change-me-use-openssl-rand-hex-32
REDIS_PASSWORD=change-me-use-openssl-rand-hex-32
OPENCLAW_GATEWAY_PASSWORD=change-me-use-openssl-rand-hex-32
WEBHOOK_SECRET=change-me-use-openssl-rand-hex-32
```

**`init-db.sql`** (database schema initialization):
```sql
-- OpenClaw will manage its own tables. This file adds application tables.
CREATE TABLE IF NOT EXISTS webhook_log (
  id SERIAL PRIMARY KEY,
  received_at TIMESTAMPTZ DEFAULT NOW(),
  endpoint_id TEXT,
  payload JSONB,
  processed BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_webhook_log_received ON webhook_log(received_at DESC);
CREATE INDEX idx_webhook_log_processed ON webhook_log(processed);
```

---

## Stack 4: Full Stack with Prometheus + Grafana

The complete production observability stack.

```yaml
# docker-compose.yml
name: openclaw-full

services:
  postgres:
    image: postgres:16-alpine
    container_name: openclaw-postgres
    restart: unless-stopped
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: openclaw
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: openclaw
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openclaw -d openclaw"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: openclaw-redis
    restart: unless-stopped
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    volumes:
      - ollama-models:/root/.ollama
    expose:
      - "11434"

  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - openclaw-data:/root/.openclaw
    environment:
      - OPENCLAW_HOME=/root/.openclaw
      - OLLAMA_BASE_URL=http://ollama:11434
      - REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379
      - DATABASE_URL=postgresql://openclaw:${POSTGRES_PASSWORD}@postgres:5432/openclaw
      - NODE_ENV=production
    env_file: .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      ollama:
        condition: service_started

  # Prometheus: metrics collection
  prometheus:
    image: prom/prometheus:latest
    container_name: openclaw-prometheus
    restart: unless-stopped
    ports:
      - "127.0.0.1:9090:9090"    # loopback only
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-admin-api'

  # Grafana: dashboards
  grafana:
    image: grafana/grafana:latest
    container_name: openclaw-grafana
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"    # loopback only
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana-provisioning:/etc/grafana/provisioning:ro
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_SERVER_ROOT_URL=http://localhost:3000
    depends_on:
      - prometheus

  # Redis Exporter: exposes Redis metrics to Prometheus
  redis-exporter:
    image: oliver006/redis_exporter:latest
    container_name: openclaw-redis-exporter
    restart: unless-stopped
    environment:
      - REDIS_ADDR=redis://redis:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    depends_on:
      - redis

  # Postgres Exporter: exposes Postgres metrics
  postgres-exporter:
    image: prometheuscommunity/postgres-exporter:latest
    container_name: openclaw-pg-exporter
    restart: unless-stopped
    environment:
      - DATA_SOURCE_NAME=postgresql://openclaw:${POSTGRES_PASSWORD}@postgres:5432/openclaw?sslmode=disable
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres-data:
  redis-data:
  ollama-models:
  openclaw-data:
  prometheus-data:
  grafana-data:
```

**`prometheus.yml`**:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'openclaw'
    static_configs:
      - targets: ['openclaw:18789']
    metrics_path: '/metrics'     # verify endpoint exists in your version
    scrape_interval: 30s

  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  - job_name: 'ollama'
    static_configs:
      - targets: ['ollama:11434']
    metrics_path: '/metrics'
```

**Grafana provisioning** — `grafana-provisioning/datasources/prometheus.yml`:
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

---

## Networking Best Practices

### Internal vs External Services

```yaml
# Networks: separate internal (service-to-service) from external (user-facing)
networks:
  internal:          # no external access
    driver: bridge
    internal: true
  external:          # internet-facing
    driver: bridge

services:
  postgres:
    networks: [internal]      # DB never exposed
  redis:
    networks: [internal]      # Cache never exposed
  ollama:
    networks: [internal]      # Inference never exposed
  openclaw:
    networks: [internal, external]   # Gateway bridges both
    ports:
      - "18789:18789"
  prometheus:
    networks: [internal]      # Metrics never exposed
  grafana:
    networks: [internal, external]   # Dashboard exposed (behind auth)
```

### Reverse Proxy with Traefik

Add Traefik as a TLS-terminating reverse proxy:

```yaml
  traefik:
    image: traefik:v3
    container_name: traefik
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./traefik.yml:/etc/traefik/traefik.yml:ro
      - traefik-certs:/certs
    networks: [external]

  openclaw:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.openclaw.rule=Host(`openclaw.yourdomain.com`)"
      - "traefik.http.routers.openclaw.tls.certresolver=le"
      - "traefik.http.services.openclaw.loadbalancer.server.port=18789"
```

---

## Operations Reference

### Starting the Stack

```bash
# First-time setup
cp .env.example .env
# Edit .env — set all passwords

# Start all services
docker compose up -d

# Verify all healthy
docker compose ps

# Pull Ollama models (run once)
docker exec ollama ollama pull llama3.3:70b
docker exec ollama ollama pull nomic-embed-text    # for embeddings

# Pair your device
docker exec -it openclaw openclaw onboard
```

### Upgrading OpenClaw

```bash
# Pull new image
docker compose pull openclaw

# Rolling restart (minimal downtime)
docker compose up -d --no-deps openclaw

# Verify upgrade
docker exec openclaw openclaw --version
docker compose ps
```

### Upgrading Ollama Models

```bash
# Pull new model version
docker exec ollama ollama pull llama3.3:70b

# Remove old version
docker exec ollama ollama rm llama3.3:70b:previous-tag

# Check installed models
docker exec ollama ollama list
```

### Backup

```bash
#!/bin/bash
# backup-openclaw.sh
set -e

BACKUP_DIR=/backups/openclaw/$(date +%Y%m%d-%H%M%S)
mkdir -p "$BACKUP_DIR"

# Stop OpenClaw (optional — for consistency)
docker compose stop openclaw

# Backup volumes
docker run --rm \
  -v openclaw-full_openclaw-data:/data:ro \
  -v "$BACKUP_DIR":/backup \
  alpine tar czf /backup/openclaw-data.tar.gz -C /data .

# Backup PostgreSQL
docker exec openclaw-postgres pg_dump -U openclaw openclaw | gzip > "$BACKUP_DIR/postgres.sql.gz"

# Backup Redis
docker exec openclaw-redis redis-cli -a "$REDIS_PASSWORD" BGSAVE
docker cp openclaw-redis:/data/dump.rdb "$BACKUP_DIR/redis.rdb"

# Restart
docker compose start openclaw

echo "Backup complete: $BACKUP_DIR"
```

### Logs

```bash
# All services
docker compose logs -f

# Just OpenClaw
docker compose logs -f openclaw

# Just Ollama (model loading/inference)
docker compose logs -f ollama

# OpenClaw structured logs
docker exec openclaw openclaw logs --follow

# Health check all services
docker compose ps
docker exec openclaw openclaw health --json
```

---

## Troubleshooting Multi-Service Stacks

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| OpenClaw can't reach Ollama | Service not ready or wrong URL | Check `OLLAMA_BASE_URL=http://ollama:11434`; wait for Ollama to finish model loading |
| Postgres connection refused | DB not healthy yet | Add `condition: service_healthy` to `depends_on` |
| Redis auth failure | Wrong password in URL | Verify `REDIS_PASSWORD` in `.env` matches Redis `requirepass` |
| Ollama model not found | Model not pulled | `docker exec ollama ollama pull MODEL_NAME` |
| Container starts then exits | OOM — not enough RAM | Reduce Ollama model size or increase Docker memory limit |
| Grafana can't reach Prometheus | Network isolation | Ensure both are on same Docker network |
| OpenClaw data lost after upgrade | Volume not named | Use named volumes (as shown above), never anonymous `- /root/.openclaw` |

---

## Resource Requirements

| Stack | Min RAM | Recommended RAM | Storage |
|-------|---------|----------------|---------|
| OpenClaw only | 512 MB | 1 GB | 1 GB |
| + Ollama (7B model) | 8 GB | 12 GB | 10 GB |
| + Ollama (70B model) | 48 GB | 64 GB | 50 GB |
| + Redis | +256 MB | +512 MB | +2 GB |
| + PostgreSQL | +512 MB | +1 GB | +5 GB |
| + Prometheus + Grafana | +512 MB | +1 GB | +10 GB |

For GPU-accelerated Ollama, a 24 GB VRAM GPU (e.g., RTX 3090/4090) runs 70B models comfortably.

---

## Related Topics

- [../01-getting-started/docker-deployment.md](../01-getting-started/docker-deployment.md) — Single-container Docker setup
- [../01-getting-started/kubernetes-deployment.md](../01-getting-started/kubernetes-deployment.md) — Kubernetes deployment
- [../03-optimal-setups/monitoring-and-observability.md](../03-optimal-setups/monitoring-and-observability.md) — Prometheus/Grafana configuration
- [../03-optimal-setups/backup-and-recovery.md](../03-optimal-setups/backup-and-recovery.md) — Backup strategies
- [../03-optimal-setups/production-deployment.md](../03-optimal-setups/production-deployment.md) — Production hardening
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Ollama local model guidance
