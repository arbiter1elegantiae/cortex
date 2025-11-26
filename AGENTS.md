# AGENTS.md

Context file for AI coding agents working on this project.

## Project Overview

**Cortex LLM** is an open-source, customizable LLM firewall framework - a programmable middleware that sits between applications and LLM providers, enforcing guardrails on every interaction.

### Target Users
- Financial services companies needing LLM compliance
- Any organization requiring PII protection, content filtering, or audit trails for LLM usage

### Business Model
- **Open source core** (this repo): Framework, base guards, SDK
- **Closed source** (separate repos): Customer policies, managed service, enterprise guards, IaC

## Naming Convention

| Context | Name |
|---------|------|
| PyPI package | `cortex-llm` |
| Python import | `import cortex_llm` |
| Product/brand | "Cortex LLM" |
| Folder | `src/cortex_llm/` |

## Tech Stack

- **Python**: 3.12+
- **Package manager**: uv
- **Build backend**: hatchling
- **Web framework**: FastAPI
- **HTTP client**: httpx
- **Config format**: YAML
- **License**: Apache 2.0

## Architecture

### Core Concept: The Pipeline

A pipeline orchestrates guards that process requests through their lifecycle:

```
Request → [Input Guard 1] → [Input Guard 2] → ... → LLM → [Output Guard 1] → [Output Guard 2] → ... → Response
```

Each guard can:
- **Pass**: Let content through unchanged
- **Modify**: Transform content (e.g., redact PII)
- **Block**: Stop processing, return fallback response
- **Flag**: Add metadata but continue

### Design Patterns to Use

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Strategy** | Guards | Each guard is a strategy with consistent interface |
| **Chain of Responsibility** | Pipeline | Guards form a processing chain |
| **Factory** | Guard creation | Create guards from YAML config |
| **Adapter** | LLM Providers | Abstract different LLM APIs |

### Key Abstractions

```python
# Guard: Base class for all guards
class Guard(ABC):
    async def check_input(self, ctx: GuardContext) -> GuardResult: ...
    async def check_output(self, ctx: GuardContext) -> GuardResult: ...

# Pipeline: Orchestrates guard execution
class Pipeline:
    def __init__(self, guards: list[Guard]): ...
    async def process_input(self, request: LLMRequest) -> LLMRequest | BlockedResponse: ...
    async def process_output(self, response: LLMResponse) -> LLMResponse | BlockedResponse: ...

# Provider: Abstracts LLM backends
class Provider(ABC):
    async def complete(self, request: LLMRequest) -> LLMResponse: ...
```

## Current State

### Completed
- [x] Project structure created
- [x] pyproject.toml with minimal dependencies
- [x] README.md with basic info

### In Progress
- [ ] FastAPI routes skeleton
- [ ] Core abstractions (guards.py, pipeline.py, providers.py)
- [ ] Docker local development setup

### Backlog
- [ ] PII guard implementation (will use Presidio)
- [ ] Example policy YAML
- [ ] Azure OpenAI provider adapter
- [ ] Audit logging
- [ ] Tests

## File Structure

```
cortex/
├── src/
│   └── cortex_llm/
│       ├── __init__.py
│       ├── main.py              # FastAPI app entrypoint
│       ├── core/
│       │   ├── guards.py        # Guard base class, GuardResult, GuardContext
│       │   ├── pipeline.py      # Pipeline orchestration
│       │   ├── policies.py      # Policy loader from YAML
│       │   └── providers.py     # LLM provider adapters
│       ├── guards/              # Built-in guard implementations
│       │   └── pii.py
│       └── api/                 # FastAPI routes
│           └── routes/
├── tests/
├── examples/
│   └── policies/                # Example YAML policies
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Development Guidelines

1. **Issue-first approach**: Create an issue before implementing features
2. **Incremental changes**: Small, focused PRs over large rewrites. Use TDD when possible.
3. **Keep it simple**: Don't over-engineer; add complexity only when needed
4. **Security-first**: Validate inputs, handle secrets properly, audit everything

## API Design

Target: OpenAI-compatible API so users can switch endpoints with minimal code changes.

Primary endpoint:
```
POST /v1/chat/completions
```

Additional endpoints:
```
GET  /health
GET  /v1/policies
POST /v1/policies/{name}/validate
```

## Environment Variables

```bash
CORTEX_LLM_PROVIDER=azure_openai    # or: openai, anthropic
CORTEX_POLICY_PATH=./policies       # Path to YAML policies
AZURE_OPENAI_ENDPOINT=https://...
AZURE_OPENAI_API_KEY=...
```

## Quick Commands

```bash
# Install dependencies
uv sync

# Run locally
uv run uvicorn cortex_llm.main:app --reload

# Run with Docker
docker compose up

# Run tests (when added)
uv run pytest
```
