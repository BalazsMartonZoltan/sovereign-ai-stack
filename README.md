
# Sovereign AI Stack

A modular, self-hosted and provider-agnostic AI infrastructure
for experimenting with large language models, AI agents,
Model Context Protocol (MCP), retrieval-augmented generation
(RAG), and knowledge management.

## Project Status

Early development. The infrastructure is being built
incrementally, with documented architectural decisions
and reproducible experiments.

## Goals

- Build a modular and reproducible AI infrastructure.
- Support both local and cloud-based language models.
- Centralize model and tool access through an AI gateway.
- Integrate AI coding agents and MCP servers.
- Build document-based knowledge bases using RAG.
- Support CPU-based and GPU-accelerated inference.
- Enable portable development across multiple machines.
- Explore observability, security and model fine-tuning.

## Planned Architecture

```mermaid
flowchart TD
    CC[Claude Code] --> GW[LiteLLM Gateway]
    UI[Open WebUI] --> GW
    APP[Spring AI Application] --> GW

    GW --> LLM[Local LLM Inference]
    GW --> CLOUD[Cloud Model Providers]
    GW --> DB[(PostgreSQL)]
    GW --> MCP[Remote MCP Servers]

    RAG[LightRAG] --> GW
    RAG --> EMB[Embedding Server]
    RAG --> STORAGE[(Knowledge Storage)]

    UD[Unsloth Desktop] --> MCP
```

## Planned Technology Stack

| Component | Technology |
|---|---|
| Container orchestration | Docker Compose |
| AI and MCP gateway | LiteLLM |
| Gateway persistence | PostgreSQL |
| Local inference | llama.cpp / Ollama |
| Embedding model | BGE-M3 |
| Coding agent | Claude Code |
| Desktop experimentation | Unsloth Desktop |
| Retrieval-augmented generation | LightRAG |
| Chat interface | Open WebUI |
| Application development | Spring Boot / Spring AI |
| Observability | Prometheus / Grafana |
| CI/CD | GitHub Actions |

## Deployment Modes

### Portable Mode

CPU-friendly development environment designed
for laptops and limited hardware resources.

### Local GPU Mode

GPU-accelerated inference and experimentation
on a dedicated workstation.

### Remote Inference Mode

Local infrastructure connected to a remote
inference server.

## Roadmap

- [x] Project initialization
- [ ] LiteLLM gateway and PostgreSQL
- [ ] Local model inference
- [ ] Containerized Claude Code
- [ ] GitHub MCP integration
- [ ] LightRAG and embedding integration
- [ ] Portable and remote inference configurations
- [ ] Open WebUI
- [ ] Knowledge management
- [ ] Observability
- [ ] Spring AI application
- [ ] Model fine-tuning experiments
- [ ] Automated testing and CI/CD

## Documentation

- `docs/architecture/` - Architecture documentation
- `docs/adr/` - Architecture Decision Records
- `docs/labs/` - Experiments and practical exercises

## Security

API keys, access tokens, private documents, model files
and runtime data must not be committed to this repository.

## Motivation

This project combines practical AI engineering,
software architecture and DevOps principles into
a reproducible personal learning environment.
