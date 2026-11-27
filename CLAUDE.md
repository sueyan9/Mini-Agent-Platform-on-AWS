# CLAUDE.md

Rules for Claude Code when working in this repository. See [proposal.md](proposal.md) for the full plan.

## Project Overview

Mini Agent Platform on AWS: a Terraform + Python monorepo.
- AI agents are declared in YAML and deployed to AWS Bedrock AgentCore Runtime.
- Tools are provided by MCP services (FastMCP) and called through AgentCore Gateway.
- Identity uses Cognito, secrets use Secrets Manager, CI/CD uses GitHub Actions.
- Environments: dev and prod. Region TBD (default ap-southeast-2; confirm Bedrock model availability before starting).

## Core Idea

**An agent is just a YAML file.** It has no separate Python code. Adding an agent or MCP service must not require Terraform variable changes.

## Directory Structure

```
packages/agents/<use-case>/<slug>.yaml   Agent definitions
packages/agents/prompts/_*.md            Reusable prompt fragments, referenced with {{fragment:x}}
packages/skills/                         Runtime domain skills baked into images
packages/runtimes/base/                  Agent runtime image (main.py)
packages/runtimes/mcp/<name>-mcp/        One container per MCP, with pyproject.toml
modules/_shared/                         Shared Terraform modules (high risk)
*.tf                                     Root files, split by function
values.{dev,prod}.tfvars                 Per-environment differences
scripts/                                 Build and sync scripts; _lib.sh is the shared library (high risk)
docs/                                    Documentation and ADRs
.agents/skills/                          Skills for AI coding assistants (not runtime skills)
```

Do not confuse `packages/skills/` (domain knowledge used by agents at runtime) with `.agents/skills/` (instructions for coding assistants).

## Rules

1. **Bump the version on every change.** Any change to an agent YAML, runtime or MCP directory requires bumping `version:` (YAML) or the `pyproject.toml` version. The version determines the image tag and whether a rebuild happens; CI blocks unbumped changes.
2. **Agent key length is 29 characters or fewer.** The key is `<directory>-<filename>`.
3. **Image tag format:** `<use_case>__<slug>__<version>`.
4. **Do not casually edit high-risk files:** `packages/runtimes/base/src/main.py`, `modules/_shared/` and `scripts/_lib.sh` affect every agent or pipeline. Explain the blast radius and get confirmation first.
5. **Never commit secrets.** Credentials live only in Secrets Manager; YAML holds paths only, per environment, e.g. `/mini/dev/<name>`.
6. **Least privilege.** One IAM role per MCP; agents restrict tools with `mcp_tool_allowlist`.
7. **Same image across environments.** Promote dev to prod without rebuilding; environment differences go only in tfvars and per-environment YAML fields.
8. **Guard dev-only resources in prod.** Prevent development features from reaching prod.
9. **Code is the source of truth.** If docs conflict with code, trust the code and fix the docs.

## Agent YAML Fields

| Field | Description |
|---|---|
| `version` | Semantic version; must be bumped on any change |
| `runtime` | Runtime image, default `base` |
| `model` / `temperature` | Model and parameters |
| `system_prompt` | May inject `prompts/_name.md` via `{{fragment:name}}` |
| `skills` | References to skills in `packages/skills/` |
| `mcp_tool_allowlist` | Tools the agent may call |
| `secrets` | Per-environment Secrets Manager paths |
| `enabled_envs` | Environments where the agent is enabled |

## Common Commands

> These take effect once the scaffolding exists. If they differ from reality, update this section.

```bash
# Python
uv sync
uv run ruff check . && uv run ruff format --check .
uv run mypy packages
uv run pytest

# Terraform
terraform fmt -recursive
terraform validate
terraform plan -var-file=values.dev.tfvars

# Run an agent or MCP locally
uv run python packages/runtimes/base/src/main.py
uv run python packages/runtimes/mcp/<name>-mcp/src/server.py
```

## Workflow

1. **New agent:** create a YAML under `packages/agents/<use-case>/`, set an initial `version`, add prompt fragments or skills if needed. Verify locally and commit; Terraform discovers it automatically.
2. **New MCP:** create a FastMCP service, Dockerfile and `pyproject.toml` under `packages/runtimes/mcp/<name>-mcp/`, then add its tool names to the agent's `mcp_tool_allowlist`.
3. **Changing existing code:** bump the version first, then edit.
4. **Before committing:** `terraform fmt`, `terraform validate`, ruff, mypy and pytest must all pass.

## Branches and Commits

- Branches: `main` maps to prod, `dev` maps to dev; feature branches only run plan, never apply.
- Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
- Apply requires manual confirmation.

## Code Style

- Python 3.12, ruff for formatting and linting, mypy for types, annotated function signatures.
- Terraform split by function (`agentcore.tf`, `gateway.tf`, `iam.tf`, ...); variables and outputs carry descriptions.
- Bash scripts reuse `scripts/_lib.sh` and start with `set -euo pipefail`.

## Working Agreements for Claude

- Read proposal.md and the relevant YAML and `.tf` files before acting; do not assume from memory.
- For changes touching high-risk files, IAM, networking or prod, present the plan and blast radius before executing.
- For AgentCore and Terraform provider resource names and arguments, check official docs or the provider version; mark anything uncertain as "to verify".
- Do not run `terraform apply` or `destroy`, push, or create cloud resources unless explicitly asked.
- Write replies, docs and code in English.
