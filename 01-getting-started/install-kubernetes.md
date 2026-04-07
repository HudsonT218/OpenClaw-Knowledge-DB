# Kubernetes Deployment

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/kubernetes.md

---

## Overview

A minimal starting point for running OpenClaw on Kubernetes. Not a production-ready deployment — covers the core resources and is meant to be adapted to your environment.

Uses **Kustomize** (not Helm) since OpenClaw is a single container whose customization is in agent content, not infrastructure templating.

---

## Prerequisites

- A running Kubernetes cluster (AKS, EKS, GKE, k3s, kind, OpenShift, etc.)
- `kubectl` connected to your cluster
- An API key for at least one model provider

---

## Quick Start

```bash
# Replace with your provider: ANTHROPIC, GEMINI, OPENAI, or OPENROUTER
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh

kubectl port-forward svc/openclaw 18789:18789 -n openclaw
open http://localhost:18789
```

Retrieve the configured shared secret:

```bash
kubectl get secret openclaw-secrets -n openclaw \
  -o jsonpath='{.data.OPENCLAW_GATEWAY_TOKEN}' | base64 -d
```

Or: `./scripts/k8s/deploy.sh --show-token` prints the token after deploy.

---

## Local Testing with Kind

If you don't have a cluster, create one locally:

```bash
./scripts/k8s/create-kind.sh           # auto-detects docker or podman
./scripts/k8s/create-kind.sh --delete  # tear down
```

Then deploy as usual with `./scripts/k8s/deploy.sh`.

---

## Step by Step

### 1. Deploy

**Option A — API key in environment (one step):**

```bash
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh
```

The script creates a Kubernetes Secret with the API key and an auto-generated gateway token, then deploys. If the Secret already exists, it preserves the current gateway token and any provider keys not being changed.

**Option B — Create the secret separately:**

```bash
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh --create-secret
./scripts/k8s/deploy.sh
```

### 2. Access the Gateway

```bash
kubectl port-forward svc/openclaw 18789:18789 -n openclaw
open http://localhost:18789
```

---

## What Gets Deployed

```
Namespace: openclaw (configurable via OPENCLAW_NAMESPACE)
├── Deployment/openclaw        # Single pod, init container + gateway
├── Service/openclaw           # ClusterIP on port 18789
├── PersistentVolumeClaim      # 10Gi for agent state and config
├── ConfigMap/openclaw-config  # openclaw.json + AGENTS.md
└── Secret/openclaw-secrets    # Gateway token + API keys
```

---

## Customization

### Customizing Agent Instructions

Edit the `AGENTS.md` in `scripts/k8s/manifests/configmap.yaml` and redeploy:

```bash
./scripts/k8s/deploy.sh
```

### Customizing Gateway Config

Edit `openclaw.json` in `scripts/k8s/manifests/configmap.yaml`. See [Gateway Configuration Examples](../03-optimal-setups/gateway-configuration-examples.md).

### Adding Providers

```bash
export ANTHROPIC_API_KEY="..."
export OPENAI_API_KEY="..."
./scripts/k8s/deploy.sh --create-secret
./scripts/k8s/deploy.sh
```

Or patch the Secret directly:

```bash
kubectl patch secret openclaw-secrets -n openclaw \
  -p '{"stringData":{"<PROVIDER>_API_KEY":"..."}}'
kubectl rollout restart deployment/openclaw -n openclaw
```

### Custom Namespace

```bash
OPENCLAW_NAMESPACE=my-namespace ./scripts/k8s/deploy.sh
```

### Custom Image

Edit the `image` field in `scripts/k8s/manifests/deployment.yaml`:

```yaml
image: ghcr.io/openclaw/openclaw:latest  # or pin to a specific version
```

### Expose Beyond Port-Forward

The default manifests bind to loopback inside the pod. To expose through an Ingress or load balancer:

1. Change the gateway bind in `configmap.yaml` from `loopback` to a non-loopback bind
2. Keep gateway auth enabled and use a TLS-terminated entrypoint
3. Configure the Control UI for remote access (HTTPS/Tailscale Serve, explicit allowed origins)

---

## Re-deploy and Teardown

```bash
# Re-deploy (applies all manifests + restarts pod)
./scripts/k8s/deploy.sh

# Teardown (deletes namespace + all resources including PVC)
./scripts/k8s/deploy.sh --delete
```

---

## Architecture Notes

- Gateway binds to loopback inside the pod by default — use `kubectl port-forward` for local access
- No cluster-scoped resources — everything in a single namespace
- Security hardening: `readOnlyRootFilesystem`, `drop: ALL` capabilities, non-root user (UID 1000)
- Secrets generated in a temp directory, applied directly to the cluster — no secret material written to the repo checkout

---

## File Structure

```
scripts/k8s/
├── deploy.sh                   # Creates namespace + secret, deploys via kustomize
├── create-kind.sh              # Local Kind cluster (auto-detects docker/podman)
└── manifests/
    ├── kustomization.yaml      # Kustomize base
    ├── configmap.yaml          # openclaw.json + AGENTS.md
    ├── deployment.yaml         # Pod spec with security hardening
    ├── pvc.yaml                # 10Gi persistent storage
    └── service.yaml            # ClusterIP on 18789
```

---

## Related Documents

- [Docker Deployment](docker-deployment.md)
- [Install Railway](install-railway.md)
- [Install DigitalOcean](install-digitalocean.md)
- [Gateway Configuration Examples](../03-optimal-setups/gateway-configuration-examples.md)
