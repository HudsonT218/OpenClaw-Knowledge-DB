# Kubernetes Deployment Guide

**Last Updated**: 2026-04-08 (Cycle 3)
**Confidence**: Verified (Kustomize structure, deploy script, Kind setup) + Community-reported (ingress patterns)
**Sources**:
- https://docs.openclaw.ai/install/kubernetes
- https://github.com/openclaw/openclaw/tree/main/scripts/k8s

## Overview

OpenClaw supports Kubernetes deployment via **Kustomize-based manifests** (not Helm). The deployment is suited for teams, server environments, and cloud-hosted setups. A deployment script handles secret injection without writing credentials to the repo checkout.

---

## Deployment Architecture

The Kubernetes deployment includes the following resources:

| Resource | Details |
|----------|---------|
| Namespace | `openclaw` (configurable) |
| Deployment | Single pod: init container + gateway container |
| Service | ClusterIP on port 18789 |
| PersistentVolumeClaim | 10Gi for agent state |
| ConfigMap | Gateway config (`openclaw.json`) and agent instructions (`AGENTS.md`) |
| Secret | Auth token and API keys (not stored in repo) |

---

## Quick Start

```bash
# 1. Set your provider API key
export ANTHROPIC_API_KEY="sk-ant-..."
# Or for other providers:
# export OPENAI_API_KEY="sk-..."
# export GROQ_API_KEY="gsk_..."

# 2. Deploy
./scripts/k8s/deploy.sh

# 3. Port-forward to access locally
kubectl port-forward svc/openclaw 18789:18789 -n openclaw
```

---

## Retrieving the Auth Token

The deployment script generates a secure random token and stores it as a Kubernetes secret:

```bash
kubectl get secret openclaw-secrets -n openclaw \
  -o jsonpath='{.data.OPENCLAW_GATEWAY_TOKEN}' | base64 -d
```

Use this token as the Bearer token for all API requests to the gateway.

---

## Configuration Management

### Modify Agent Instructions (AGENTS.md)

Edit `AGENTS.md` in the ConfigMap file at `scripts/k8s/manifests/configmap.yaml`, then redeploy:

```bash
./scripts/k8s/deploy.sh
```

### Modify Gateway Config (openclaw.json)

Edit the `openclaw.json` entry in the ConfigMap. The full JSON5 config is supported. After editing, redeploy:

```bash
kubectl apply -k scripts/k8s/manifests/
```

### Multiple Providers

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
./scripts/k8s/deploy.sh --create-secret
```

### Custom Namespace

```bash
OPENCLAW_NAMESPACE=my-namespace ./scripts/k8s/deploy.sh
```

---

## Secrets Management

The deployment script:
1. Creates secrets in a temporary directory
2. Applies them directly to the cluster
3. Does **not** write secret material to the repo checkout

To update existing secrets without a full redeploy:

```bash
kubectl patch secret openclaw-secrets -n openclaw \
  -p '{"stringData": {"ANTHROPIC_API_KEY": "new-key"}}'
kubectl rollout restart deployment/openclaw -n openclaw
```

---

## Ingress and Network Access

The default setup binds the gateway to loopback for local `kubectl port-forward` access only.

For production external access:

1. **Modify the gateway bind configuration** in `openclaw.json`:
   ```json5
   {
     gateway: {
       host: "0.0.0.0",   // listen on all interfaces inside the pod
       port: 18789,
     },
   }
   ```

2. **Configure an Ingress** (example with nginx-ingress):
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: openclaw
     namespace: openclaw
     annotations:
       nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
       nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
       nginx.ingress.kubernetes.io/upgrade: "websocket"
       nginx.ingress.kubernetes.io/connection-upgrade: "Upgrade"
   spec:
     rules:
       - host: openclaw.yourdomain.com
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: openclaw
                   port:
                     number: 18789
     tls:
       - hosts:
           - openclaw.yourdomain.com
         secretName: openclaw-tls
   ```

3. **Set allowed CORS origins** for the Control UI in `openclaw.json`:
   ```json5
   {
     gateway: {
       controlUi: {
         allowedOrigins: ["https://openclaw.yourdomain.com"],
       },
     },
   }
   ```

WebSocket connections (used by both the Control UI and the Node protocol) require the Ingress to pass `Upgrade` and `Connection` headers. The annotations above handle this for nginx-ingress.

---

## Security Hardening

The default Kubernetes manifests apply the following hardening:

- **Read-only filesystem** inside the pod (agent workspace is mounted as a volume, not part of the image filesystem)
- **Dropped capabilities** — no Linux capabilities granted beyond the defaults
- **Non-root user** — pods run as UID 1000
- **Secrets isolation** — API keys are never embedded in ConfigMaps or image layers

---

## Local Testing with Kind

For local development and testing before production deployment:

```bash
# Create a local Kind cluster
./scripts/k8s/create-kind.sh

# Deploy and test
./scripts/k8s/deploy.sh
kubectl port-forward svc/openclaw 18789:18789 -n openclaw

# Tear down
./scripts/k8s/create-kind.sh --delete
```

---

## Scaling Considerations

The default deployment is a single pod. OpenClaw's Gateway is not designed for horizontal scaling (multiple replicas share state via `~/.openclaw/`, which is not multi-writer safe). For high-availability setups:

- Use a **ReadWriteOnce** PVC (single pod only)
- Use Kubernetes `Deployment` with `replicas: 1`
- For redundancy, use pod restart policies rather than multiple replicas

If you need to serve multiple users or workloads, deploy **multiple separate OpenClaw instances** in separate namespaces, each with its own PVC and config.

---

## Upgrading

```bash
# Pull the latest image
kubectl set image deployment/openclaw \
  openclaw=openclaw/openclaw:latest \
  -n openclaw

# Or update via the deploy script (also handles config migration)
./scripts/k8s/deploy.sh
```

Run `openclaw doctor` inside the pod after upgrading to migrate config:

```bash
kubectl exec -it deployment/openclaw -n openclaw -- openclaw doctor
```

---

## Troubleshooting

| Problem | Command | Fix |
|---------|---------|-----|
| Pod not starting | `kubectl describe pod -n openclaw` | Check events for image pull or config errors |
| Gateway unreachable | `kubectl logs -n openclaw -l app=openclaw` | Check for startup errors |
| Auth errors | Check `openclaw-secrets` secret contents | Verify API key is correctly base64-encoded |
| Config not applied | `kubectl get configmap -n openclaw` | Confirm ConfigMap was updated and pod restarted |
| PVC full | `kubectl get pvc -n openclaw` | Resize or clean up workspace |

---

## Related Topics

- [docker-deployment.md](docker-deployment.md) — Docker Compose production setup
- [../04-security/network-security.md](../04-security/network-security.md) — TLS and reverse proxy
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — Gateway API
- [migration-guide.md](migration-guide.md) — Upgrading between versions
