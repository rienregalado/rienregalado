<p align="center">
  <img src="https://raw.githubusercontent.com/rienregalado/rienregalado/main/assets/hero-rienregalado-profile.svg" alt="Rien Regalado, Founder and Principal Builder, Nexarion Technologies" width="100%">
</p>

# Rien Regalado

**Founder & Principal Builder at [Nexarion Technologies](https://www.nexariontechnologies.com/)**
Practical IT operations, workflow automation, and systems engineering for operators in Midland, Odessa, and the Permian Basin, Texas.

![Synthetic Data Only](https://img.shields.io/badge/-Synthetic%20Data%20Only-009B00?style=flat-square) ![Public-Safe](https://img.shields.io/badge/-Public--Safe%20Engineering-009B00?style=flat-square)

*Stabilize. Secure. Automate.*

I build systems that connect business operations, applications, APIs, automation, data, observability, and AI, without giving up control of security, evidence, or supportability. Nexarion is where that work happens: owner-led, built for operators, and focused on technology that behaves like a system instead of a pile of emergencies.

## What I build

- **IT operations that hold up:** endpoint and server operations, Microsoft 365 and Azure administration, patch cadence, identity, backup and restore planning, and living documentation.
- **Workflow automation:** n8n orchestration with input validation, retries, fail-closed exception paths, evidence records, and runbooks someone else can support.
- **MCP and operational AI:** bounded context, source provenance, read-only defaults, structured outputs, evaluation, and human approval around consequential actions.
- **API and service integration:** REST/JSON bridges, authentication boundaries, health and readiness endpoints, metrics, trace IDs, and durable state.
- **Resilient systems:** least privilege, credential custody, approval gates, observability, incident readiness, and documented change control.

## Featured public demos

Four public repositories under [Nexarion-Technologies](https://github.com/Nexarion-Technologies). Each uses synthetic data and sanitized architecture.

| Demo | What it shows | Stack |
|---|---|---|
| [**mcp-operations-context-demo**](https://github.com/Nexarion-Technologies/mcp-operations-context-demo) | Read-only MCP server with bounded search, revision-bound fetch, source identifiers, content hashes, and conservative publication controls. | Python 3.11+ · MCP |
| [**n8n-ai-workflow-demo**](https://github.com/Nexarion-Technologies/n8n-ai-workflow-demo) | Webhook intake, input validation, a synthetic read-only service call, response validation, fail-closed branches, and evidence output. | Python 3.11+ · n8n · Docker Compose |
| [**api-bridge-health-demo**](https://github.com/Nexarion-Technologies/api-bridge-health-demo) | FastAPI bridge with health, readiness, version, schema, metrics, bounded upstream reads, provenance, and tests. | Python 3.11+ · FastAPI |
| [**ai-prompt-eval-harness**](https://github.com/Nexarion-Technologies/ai-prompt-eval-harness) | Deterministic evaluation of source grounding, abstention, read-only posture, forbidden action claims, structured-output contracts, and regression gates. | Python 3.11+ |

I also maintain a sanitized case study on [enterprise applications, integration, and governance](portfolio/enterprise-applications-integration-governance.md).

## How I work

```mermaid
flowchart LR
    I[Operational intent] --> P[Policy and boundaries]
    P --> C[Bounded context and services]
    C --> O[Workflow orchestration]
    O --> A[AI or deterministic processing]
    A --> V[Validation and approval]
    V --> E[Evidence and observability]
    E --> R[Review and improvement]
```

1. Define the boundary before building the automation.
2. Keep source and execution authority separate.
3. Validate inputs and outputs explicitly.
4. Preserve provenance and evidence.
5. Make failure visible and recoverable.
6. Leave enough documentation for someone else to support the result.

My operating background is distributed IT operations: 25 locations, roughly 300 users, and about 1,000 endpoints, with internal technicians and contractor groups. I am most useful where software, infrastructure, and real operating constraints collide.

## Public and private work

The repositories linked here are public proofs of engineering patterns. They are not mirrors of private repositories, client environments, credentials, internal topology, or production exports.

## Connect

- **Website:** [nexariontechnologies.com](https://www.nexariontechnologies.com/)
- **Email:** [info@nexarion.tech](mailto:info@nexarion.tech)
- **LinkedIn:** [Nexarion Technologies](https://www.linkedin.com/company/nexariontechnologies/)
- **GitHub organization:** [Nexarion-Technologies](https://github.com/Nexarion-Technologies)

*Technical partnerships and collaboration are welcome where practical systems engineering matters more than decorative AI claims.*
