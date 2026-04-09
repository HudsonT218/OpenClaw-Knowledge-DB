# Testing and CI/CD Integration

**Last Updated**: 2026-04-08 (Cycle 3)
**Confidence**: Community-reported + Verified (config validate command)
**Sources**:
- https://github.com/openclaw/skills/blob/main/skills/gitgoodordietrying/cicd-pipeline/SKILL.md
- https://apidog.com/blog/openclaw-development-workflow/
- https://blink.new/blog/openclaw-for-developers-github-code-automation-2026
- https://lobehub.com/skills/openclaw-skills-ci-gen
- https://github.com/prompt-security/clawsec

## Overview

Testing and CI/CD integration for OpenClaw covers three areas:
1. **Config validation** — ensuring your `openclaw.json` and skill files are valid before deployment
2. **Skill testing** — testing SKILL.md behavior and skill integrity
3. **CI/CD pipeline integration** — using OpenClaw itself to assist with CI/CD workflows

---

## Config Validation

### Validate Before Restart

```bash
# Validate the full config schema
openclaw config validate

# Run the doctor to detect and optionally fix deprecated keys
openclaw doctor
openclaw doctor --fix

# Check specific config sections
openclaw config get agents
openclaw config get tools
openclaw config get providers
```

`openclaw config validate` exits non-zero if the config is invalid, making it usable in CI scripts.

### Validate in a CI Pipeline

```yaml
# GitHub Actions example — validate config on every PR
name: OpenClaw Config Validation

on:
  pull_request:
    paths:
      - '.openclaw/**'
      - 'openclaw.json'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install OpenClaw
        run: npm install -g openclaw@latest

      - name: Validate Config
        run: |
          cp openclaw.json ~/.openclaw/openclaw.json
          openclaw config validate
```

---

## Skill Testing

### Manual Skill Testing

```bash
# Install the skill locally
openclaw skills install ./my-skill/

# Test in an isolated session
openclaw chat --session test-skill --agent test-agent

# Or trigger via API
curl -X POST http://localhost:18789/api/sessions/skill-test/messages \
  -H "Authorization: Bearer $OPENCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "test my-skill with a sample input"}'
```

### Skill Validation with ClawHub CLI

```bash
# Install clawhub CLI
npm install -g clawhub

# Validate SKILL.md structure before publishing
clawhub validate ./my-skill/

# Check skill integrity (hash verification)
clawhub verify ./my-skill/
```

`clawhub validate` checks:
- Required frontmatter fields (`name`, `version`, `description`, `author`, `slug`)
- Valid YAML syntax in frontmatter
- No forbidden patterns in skill body
- Declared tool requirements match skill content

### ClawSec: Automated Skill Security Testing

[ClawSec](https://github.com/prompt-security/clawsec) is a community security skill suite that includes automated integrity verification:

```bash
openclaw skills install clawsec/clawsec

# Scan installed skills for tampering
/security audit-skills

# Check for prompt injection patterns in skill bodies
/security scan-prompts

# Verify skill hashes against ClawHub registry
/security verify-hashes
```

ClawSec uses automated CI pipelines with workflows triggered by PR/push for lint, type, build, and skill test suites.

---

## CI/CD Pipeline Integration

### Using OpenClaw in CI/CD

OpenClaw can participate in CI/CD workflows in two ways:
1. **As a reviewer/assistant** — connected via API to analyze PRs, check code quality
2. **As an automation agent** — running workflows triggered by CI events

### ci-gen Skill

The `ci-gen` skill generates production-ready GitHub Actions CI/CD workflows:

```bash
openclaw skills install lobehub/ci-gen
```

Features:
- Detects language, package manager, test commands, build tools
- Handles monorepo layouts and Dockerfiles
- Outputs YAML for PR checks, build/test matrices, caching, linting, security scans, artifact publishing, and release automation

Usage:
```
/ci-gen analyze this repo and create a CI pipeline
```

### cicd-pipeline Skill

```bash
openclaw skills install gitgoodordietrying/cicd-pipeline
```

Covers GitHub Actions workflow syntax, common patterns, secrets management, caching, matrix builds, and troubleshooting.

### Triggering OpenClaw from CI

Use the Gateway REST API to have CI events trigger agent actions:

```yaml
# GitHub Actions: notify OpenClaw when tests fail
- name: Notify OpenClaw on failure
  if: failure()
  run: |
    curl -X POST http://$OPENCLAW_HOST:18789/api/sessions/main/messages \
      -H "Authorization: Bearer $OPENCLAW_TOKEN" \
      -H "Content-Type: application/json" \
      -d '{
        "message": "CI pipeline failed for PR #${{ github.event.pull_request.number }}. Analyze the failure and suggest fixes."
      }'
  env:
    OPENCLAW_HOST: ${{ secrets.OPENCLAW_HOST }}
    OPENCLAW_TOKEN: ${{ secrets.OPENCLAW_TOKEN }}
```

### Webhook-Driven Automation

Register a webhook to trigger agent actions on CI events:

```bash
curl -X POST http://localhost:18789/api/hooks \
  -H "Authorization: Bearer your-token" \
  -H "Content-Type: application/json" \
  -d '{
    "event": "github.push",
    "session": "ci-agent",
    "prompt": "A push to main was detected. Check for any issues."
  }'
```

---

## Testing OpenClaw Configs in Isolation

### Using Docker for Safe Config Testing

Test config changes without affecting your production setup:

```bash
docker run --rm \
  -v /path/to/test-config:/root/.openclaw/openclaw.json:ro \
  openclaw/openclaw:latest \
  openclaw config validate
```

### Kind Cluster for Kubernetes Config Testing

```bash
# Spin up a local Kind cluster
./scripts/k8s/create-kind.sh

# Deploy with test config
OPENCLAW_NAMESPACE=test ./scripts/k8s/deploy.sh

# Run validation inside the pod
kubectl exec -it deployment/openclaw -n test -- openclaw config validate

# Clean up
./scripts/k8s/create-kind.sh --delete
```

---

## Automated Skill Update Testing

When using `openclaw skills update --all`, test before applying to production:

```bash
# Test updates in a separate agent
openclaw skills update --all --dry-run    # [unconfirmed: --dry-run flag]

# Or: update in a test profile
OPENCLAW_HOME=/tmp/openclaw-test openclaw skills update --all
OPENCLAW_HOME=/tmp/openclaw-test openclaw config validate
```

---

## Integration Testing Patterns

### Test Heartbeat Runs

```bash
# Force a heartbeat run and verify output
openclaw heartbeat run --agent test-agent

# Check logs for the run
openclaw logs --tail 20 | grep heartbeat
```

### Test Model Failover

```bash
# Verify failover chain is working
openclaw models test --chain

# Test a specific fallback
openclaw models status
```

### Test Skill Loading

```bash
# List skills and their load status
openclaw skills list --status

# Check for loading errors
openclaw logs | grep -i "skill.*error"
```

---

## CI/CD Best Practices for OpenClaw Deployments

1. **Always validate config** before deploying (`openclaw config validate` in CI)
2. **Pin skill versions** in production (`openclaw skills install github@1.2.0`)
3. **Back up state** before upgrades (`openclaw backup create --verify`)
4. **Test in staging** first — use a separate `OPENCLAW_HOME` or Docker container
5. **Lock your gateway token** — rotate it if a CI secret is compromised
6. **Monitor post-deploy** — check logs for startup errors after deployment
7. **Use `openclaw doctor` as a CI step** after version upgrades

---

## Related Topics

- [../01-getting-started/migration-guide.md](../01-getting-started/migration-guide.md) — Safe upgrade procedure
- [../01-getting-started/kubernetes-deployment.md](../01-getting-started/kubernetes-deployment.md) — K8s deployment
- [../07-skills/custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Writing skills
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — REST API for automation
- [../08-creative-use-cases/development-workflows.md](../08-creative-use-cases/development-workflows.md) — Dev workflow use cases
