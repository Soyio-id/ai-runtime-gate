# Soyio AI runtime gate

Self-hosted policy enforcement for AI agent actions. Your executor asks the gate before every protected operation
(accessing personal data, using it for a purpose, sharing it with a recipient, contacting a person) and dispatches it
only when the gate returns `allow`.

- The gate decides locally, with policies and permissions signed by Soyio. Decisions never wait on the network.
- Every decision is recorded in a tamper-evident local ledger that you can export as compliance evidence.
- It runs in your infrastructure as a distroless, non-root container for Linux `amd64` and `arm64`.

This repository holds the gate's public documentation. Images are built and published by Soyio's release pipeline.

## Image

```bash
docker pull ghcr.io/soyio-id/ai-runtime-gate:1.0.0
```

Pin the version or the digest when you deploy. Each release publishes a multi-architecture index with SBOM and build
provenance attestations.

## Get started

Follow the quickstart to enroll the gate with Soyio, prepare its secrets and start it:

- [Quickstart (English)](https://docs.soyio.id/en/docs/integration-guide/ai-agents/quickstart)
- [Guía de inicio (español)](https://docs.soyio.id/docs/integration-guide/ai-agents/quickstart)
- [How the AI runtime works](https://docs.soyio.id/en/docs/integration-guide/ai-agents/introduction)

## Clients

Your executor talks to the gate through one of these packages. Use the same major and minor version as your gate.

| Package | Registry |
| -- | -- |
| `@soyio/runtime-sdk` | npm |
| `@soyio/runtime-langchain` | npm |
| `@soyio/runtime-langgraph` | npm |
| `@soyio/runtime-mastra` | npm |
| `@soyio/runtime-openrouter` | npm |
| `@soyio/n8n-nodes-runtime-gate` | npm |
| `soyio-runtime` | PyPI |
| `soyio-runtime-langchain` | PyPI |
| `soyio-runtime-langgraph` | PyPI |

## Support

Contact your Soyio account team.
