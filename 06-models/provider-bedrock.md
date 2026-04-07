# Amazon Bedrock Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/bedrock.md (2026-04-07)

---

## Overview

OpenClaw integrates with **Amazon Bedrock** via the Bedrock Converse streaming API. Unlike most providers, Bedrock uses the **AWS SDK default credential chain** rather than a simple API key — making it ideal for EC2-hosted deployments and enterprise AWS environments.

The provider identifier is `amazon-bedrock`.

---

## Authentication

Bedrock uses standard AWS authentication. No single `BEDROCK_API_KEY` variable is used.

### Supported Credential Methods

| Method | Description |
|--------|-------------|
| Environment variables | `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` |
| AWS profiles | `~/.aws/credentials` with `AWS_PROFILE` |
| Instance roles (IMDS) | Automatic when running on EC2 — no config needed |
| Bearer tokens | `AWS_BEARER_TOKEN_BEDROCK` for Bedrock API access |

### Example with Environment Variables

```bash
export AWS_ACCESS_KEY_ID="AKIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="us-east-1"
```

---

## Configuration

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "amazon-bedrock/us.anthropic.claude-opus-4-5",
      },
    },
  },
}
```

### Discovery Configuration

When `models.providers["amazon-bedrock"].config.discovery.enabled` is true, OpenClaw auto-discovers available models:

```json5
{
  models: {
    providers: {
      "amazon-bedrock": {
        config: {
          discovery: {
            enabled: true,
            regions: ["us-east-1", "us-west-2"],
            filterProviders: ["anthropic", "meta"],
            defaultContextWindow: 200000,
            defaultMaxTokens: 8192,
            cacheTtlMinutes: 60,
          },
        },
      },
    },
  },
}
```

Discovery uses:
- `bedrock:ListFoundationModels` — base model listing
- `bedrock:ListInferenceProfiles` — regional + global inference profiles

**Inference profiles** automatically inherit capabilities from backing models — no manual override needed.

---

## IAM Permissions Required

Minimum IAM policy:

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock:InvokeModel",
    "bedrock:InvokeModelWithResponseStream",
    "bedrock:ListFoundationModels",
    "bedrock:ListInferenceProfiles"
  ],
  "Resource": "*"
}
```

Alternatively, attach the `AmazonBedrockFullAccess` managed policy.

---

## Guardrails (Content Filtering)

Apply Bedrock Guardrails for content filtering, topic denial, and PII protection:

```json5
{
  models: {
    providers: {
      "amazon-bedrock": {
        config: {
          guardrailId: "your-guardrail-id",
          guardrailVersion: "DRAFT",
        },
      },
    },
  },
}
```

---

## Memory Embeddings

Bedrock can power OpenClaw's semantic memory search without additional API keys:

```json5
{
  memory: {
    search: {
      provider: "amazon-bedrock",
      model: "amazon.titan-embed-text-v2:0",
    },
  },
}
```

Supported embedding models include Amazon Titan Embed and Cohere Embed variants available in Bedrock.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `UnrecognizedClientException` | AWS credentials not found or expired. Check `aws sts get-caller-identity`. |
| `AccessDeniedException` | Add `bedrock:InvokeModel` permission to the IAM role/user. |
| Model not available in region | Request model access in the AWS Bedrock console for your region. |
| High latency | Consider using an inference profile with global routing for better availability. |
| EC2 instance role not working | Confirm the instance has an attached IAM role with Bedrock permissions and IMDS is accessible. |
