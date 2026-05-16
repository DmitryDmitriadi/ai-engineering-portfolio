# AI Engineering Portfolio — Dmitry Dmitriadi

Central index for documentation-only case studies covering my work in LLM agents, retrieval infrastructure, AI-assisted browser automation, and LLM observability.

## About

I'm an AI Engineer focused on production-oriented LLM systems. My work spans multi-agent orchestration, retrieval and memory design for agents, automation frameworks with LLM-assisted recovery, and the observability/evaluation layers that keep these systems honest.

## Specialization

- Designing multi-agent workflows: orchestrator, workers, reviewers, safety layer
- Building retrieval and memory infrastructure (hybrid BM25 + vector, curated memory, failure memory)
- AI-assisted browser automation with deterministic flows, state detection, and LLM recovery
- LLM observability and evaluation pipelines (tracing, reviewer agents, structured-output validation)
- Working with structured outputs, MCP integrations, and prompt engineering

## Projects

| Project | Focus |
|---|---|
| [multi-agent-workflow-platform](https://github.com/DmitryDmitriadi/multi-agent-workflow-platform) | Orchestrator + worker + reviewer agents, shared memory, MCP, safety layer |
| [rag-memory-infrastructure](https://github.com/DmitryDmitriadi/rag-memory-infrastructure) | Hybrid retrieval (BM25 + Qdrant), curated/failure memory, metadata ranking |
| [ai-browser-automation-framework](https://github.com/DmitryDmitriadi/ai-browser-automation-framework) | Playwright flows with LLM watchdog and human escalation |
| [llm-observability-evaluation](https://github.com/DmitryDmitriadi/llm-observability-evaluation) | Tracing, reviewer agents, quality gates, output validation |

## Tech Stack

**LLM / Agents** — LangGraph, LangChain, OpenClaw, NemoClaw, MCP, structured outputs
**Retrieval / Memory** — Qdrant, BM25, metadata filtering, hybrid search
**Observability** — Langfuse, Phoenix, evaluation workflows, quality gates
**Automation** — Playwright, browser state detection, REST APIs
**Infrastructure** — Python, Docker, Redis, PostgreSQL, Azure
**Other** — n8n, ComfyUI, Git

## Source Code Notice

Source code is private due to security and confidentiality reasons. This repository contains a technical case study, architecture overview, and selected implementation notes.

## Contact

[ddmitriadi@gmail.com](mailto:ddmitriadi@gmail.com)
