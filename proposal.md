# Proposal: Mini Agent Platform on AWS

> Goal: build a slim, affordable, demo-ready version of an enterprise-style "YAML-declared agents + Terraform auto-deploy + MCP tool backends + gateway/identity/governance" architecture, and learn each layer along the way.

## 1. Background and Goals

**Background.** The reference project is a multi-environment AI agent platform (Terraform + Python monorepo). Its core idea is "an agent is just a YAML file". Agents deploy to AWS Bedrock AgentCore, tools are served by MCP services, and a gateway, identity, observability and cost governance surround them.

**Goals**
1. Reproduce the core idea: adding an agent means adding one YAML file, with no extra Python and no Terraform variable changes.
2. Reproduce the core request path: Client → AgentCore Runtime (Strands) → Gateway → MCP service → external system.
3. Stay minimal but extensible, using low-cost substitutes for enterprise components.
4. Produce a portfolio-grade project: code, IaC, CI/CD, docs and a demo.

**Non-goals.** Multi-account governance, Entra Agent ID-level identity, MIP document encryption, a Fargate OAuth bridge and a full evaluation platform. These go in the backlog.

## 2. Mapping to the Reference Architecture

| Reference project | This project (slim) | Rationale |
|---|---|---|
| 3 environments (dev/qa/prod), 2 accounts | 2 environments (dev/prod), single account, separated by tfvars | Lower cost and complexity while keeping the multi-env idea |
| Terraform Enterprise | Terraform + S3/DynamoDB remote state + GitHub Actions | TFE is expensive; equivalent outcome |
| Azure DevOps | GitHub Actions (OIDC to AWS) | More natural for a personal project |
| 4 runtimes (base/luna/neptune/saturn) | 1 base runtime | Understand one first, evolve later |
| 20 MCP services | 2–3 MCP services (e.g. public API, GitHub or Notion, DynamoDB query) | Enough to demonstrate the tool chain |
| Entra ID / Agent ID | Amazon Cognito (inbound JWT) | Same OAuth/JWT concepts, lower learning cost |
| HashiCorp Vault | AWS Secrets Manager / SSM Parameter Store | Native, nothing to host |
| Cedar + WAF + Interceptor | AgentCore Gateway authorization + `mcp_tool_allowlist` + Bedrock Guardrails | Use managed capabilities first |
| AMP messaging platform | Optional: simple web chat UI or Slack bot | Gives an interaction entry point |
| Evaluation / cost / docs automation | CloudWatch + Budgets + a simple pytest eval set | Keep observability and cost awareness |

## 3. Overall Architecture

```
User / Web Chat
   │  (Cognito JWT)
   ▼
AgentCore Runtime (Strands agent container; reads YAML config + skills + system_prompt)
   │
   ▼
AgentCore Gateway (JWT validation / tool authorization)
   │
   ▼
MCP runtime container (FastMCP, one per external system; credentials from Secrets Manager)
   │
   ▼
External systems (public APIs / DynamoDB / GitHub ...)

Side channels: CloudWatch logs and traces, Budgets cost alerts, Bedrock Guardrails
```

## 4. Tech Stack

- **IaC:** Terraform (root files split by function, plus `modules/_shared/`)
- **Agent framework:** Strands Agents + `bedrock-agentcore` SDK
- **Models:** Claude on Bedrock (Application Inference Profiles for cost attribution)
- **Tool protocol:** MCP (FastMCP) through AgentCore Gateway
- **Language and tooling:** Python 3.12, uv workspace, ruff, mypy, pytest, Bash
- **CI/CD:** GitHub Actions (OIDC), images to ECR, Terraform plan/apply
- **Identity and secrets:** Cognito, Secrets Manager, least-privilege IAM
- **Observability:** CloudWatch Logs/Metrics, AgentCore Observability, AWS Budgets

## 5. Repository Layout

```
mini-agent-platform/
├── CLAUDE.md                    # Rules for AI coding assistants
├── docs/
│   ├── proposal.md              # This file
│   ├── ARCHITECTURE.md
│   └── adr/                     # Architecture decision records
├── packages/
│   ├── agents/<use-case>/<slug>.yaml   # Agent definitions (the core)
│   ├── agents/prompts/_*.md            # Reusable prompt fragments {{fragment:x}}
│   ├── skills/                         # Runtime domain skills baked into images
│   └── runtimes/
│       ├── base/                       # Agent runtime image (main.py)
│       └── mcp/<name>-mcp/             # One container + pyproject.toml per MCP
├── modules/_shared/             # runtime / gateway / lambda / guardrail TF modules
├── *.tf                         # agentcore.tf, gateway.tf, iam.tf, observability.tf, budgets.tf ...
├── values.dev.tfvars / values.prod.tfvars
├── scripts/                     # _lib.sh + build/sync scripts
└── .github/workflows/
```

## 6. Core Design

### 6.1 Agent as YAML
```yaml
version: 1.0.0                    # bump on any change; determines image tag
runtime: base
model: au.anthropic.claude-sonnet-4-6
temperature: 0.2
system_prompt: |
  {{fragment:_base-rules}}
  You are a ...
skills: [weather-basics]
mcp_tool_allowlist: [weather__get_forecast]
secrets:
  dev: /mini/dev/weather
  prod: /mini/prod/weather
enabled_envs: [dev, prod]
```

### 6.2 Terraform Auto-Discovery
- `fileset("packages/agents", "*/*.yaml")` plus `yamldecode` extracts metadata.
- Agent key = `<directory>-<filename>`, length limited to 29 characters or fewer.
- Image tag = `<use_case>__<slug>__<version>`.
- MCP services are found by scanning `packages/runtimes/mcp/*/pyproject.toml` for the version.
- Adding an agent or MCP requires no Terraform variable changes.

### 6.3 Version as Change Detection
CI detects changes per directory and fails if files changed without a version bump. Images are promoted from dev to prod without rebuilding; environment differences live only in tfvars and per-environment YAML fields.

### 6.4 Layered Security
One container and one IAM role per MCP; per-agent tool allowlist; credentials from Secrets Manager; KMS encryption; VPC endpoints; Guardrails; prod guards that disable dev-only resources in prod.

## 7. Milestones

| Phase | Scope | Deliverable | Estimate |
|---|---|---|---|
| M0 Setup | AWS account, Bedrock model access, Budgets, Terraform remote state, GitHub OIDC | Empty repo that can `terraform plan` | 1–2 days |
| M1 Single agent | Base runtime + 1 YAML; run locally with Strands, then deploy to AgentCore Runtime | Invocable agent | 3–5 days |
| M2 Auto-discovery | `agentcore.tf` scans YAML; image tag and version rules; ECR build and push | New YAML creates a new agent | 3–4 days |
| M3 MCP + gateway | One FastMCP service behind AgentCore Gateway; tool allowlist | Agent calls a tool | 4–5 days |
| M4 Identity and secrets | Cognito inbound JWT; Secrets Manager credentials | Protected call chain | 2–3 days |
| M5 CI/CD | GitHub Actions: tests, change detection, version check, build, plan/apply | Automated pipeline | 3–4 days |
| M6 Governance | Observability, Budgets, Guardrails, Inference Profile cost attribution | Dashboards and alerts | 2–3 days |
| M7 Interface and docs | Web chat or Slack bot; README, diagrams, ADRs, demo video | Showcase-ready | 3–4 days |

## 8. Cost Estimate and Control

- Main costs: Bedrock model calls, AgentCore Runtime/Gateway, ECR, CloudWatch, and NAT (prefer VPC endpoints).
- Controls: AWS Budgets with a monthly cap and alerts; a small model (e.g. Haiku) in dev; destroy non-essential resources when idle; log retention limits.
- To verify: AgentCore regional availability and pricing. Check official docs before starting.

## 9. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| AgentCore is new; Terraform provider support may be incomplete | Confirm provider version first; bridge gaps with `aws_cloudformation_stack` or CLI scripts |
| Model unavailable in the target region | Verify in M0; use cross-region inference profiles if needed |
| Cost overrun | Budgets, alerts, small models, prompt teardown |
| Scope creep | Follow milestones strictly; park extras in the backlog |
| Credential leakage | Never commit secrets; secret scanning in pre-commit |

## 10. Acceptance Criteria

1. Adding a YAML and bumping its version triggers the pipeline to build and deploy a new agent, with no Terraform variable changes.
2. An agent can call at least one MCP tool through the Gateway, and tools outside the allowlist are rejected.
3. Requests without a valid JWT are rejected.
4. dev and prod use the same image, differing only in configuration.
5. Cost alerts and basic observability are in place.
6. Docs are complete: README, architecture diagram and at least 3 ADRs.

## 11. Backlog

- Multiple runtimes (Entra/OIDC inbound, streaming, pluggable turn engines)
- OBO (on-behalf-of) access to third-party systems
- Cedar fine-grained authorization and WAF
- Agent evaluation pipeline and regression set
- Docs automation with AUTO-GENERATED markers
- More MCP services, including an OAuth-compatible one on Fargate

## 12. Learning Path (aligned to milestones)

1. Strands agent basics → M1
2. Terraform `fileset` / `yamldecode` / `for_each` dynamic resources → M2
3. FastMCP, the MCP protocol and AgentCore Gateway → M3
4. OAuth/JWT, Cognito, Secrets Manager → M4
5. GitHub Actions OIDC and change-detection scripts → M5
6. CloudWatch, Budgets, Guardrails → M6
