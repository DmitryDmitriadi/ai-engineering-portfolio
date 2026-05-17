# AI Engineering Portfolio — Dmitry Dmitriadi

> Hub for five production-oriented AI engineering case studies covering multi-agent research with GraphRAG, real-time conversational AI consultants, retrieval and memory for live conversational AI, resilient browser automation against drift-prone targets, and a unified observability + evaluation stack for both categories of system.

## About Me

I'm an AI Engineer who builds LLM systems that have to stay alive against hostile, drift-prone environments — anti-bot detection, target UIs that change without notice, real-time cost constraints, prompt-injection probes, providers that fail silently. My work is shaped by one observation: the gap between an AI system that demos well and one that operates well is mostly observability, failure taxonomy, and the discipline to design for the edge cases that LLMs alone don't handle.

Each project below is a working answer to a specific class of "this doesn't stay alive in production" problem.

## Featured Projects

| Project | One-liner |
|---|---|
| [openclaw-multi-agent-research](https://github.com/DmitryDmitriadi/openclaw-multi-agent-research) | Six-agent research platform on OpenClaw — Playwright + MCP source ingestion, GraphRAG memory with source provenance, reviewer-gated synthesis, structured Obsidian reports. |
| [multi-agent-workflow-platform](https://github.com/DmitryDmitriadi/multi-agent-workflow-platform) | A live AI consultant — typed stage graph, source-grounded knowledge, reviewer-gated utterances, in-process cost guardian. Sub-second per-turn end-to-end. |
| [rag-memory-infrastructure](https://github.com/DmitryDmitriadi/rag-memory-infrastructure) | Five-layer retrieval + memory for live conversational AI. Hybrid BM25 + vector at sub-100 ms p95. Source-attributed responses. |
| [ai-browser-automation-framework](https://github.com/DmitryDmitriadi/ai-browser-automation-framework) | Multi-tenant browser automation: self-healing locators, CDP closed-shadow pierce, anti-detect Layer A + B. L3 reliability tier targets 12-month MTBF. |
| [llm-observability-evaluation](https://github.com/DmitryDmitriadi/llm-observability-evaluation) | Unified observability + evaluation for automation and conversational agents. Versioned error catalog with operator actions. Cost meters as active enforcement. |

The five projects cover both async multi-agent research (long-running, GraphRAG-grounded) and real-time conversational AI (sub-second per turn) — diametrically different design spaces, with a common substrate: the same retrieval layer, the same reviewer-gating pattern, and the same observability + evaluation contract wrapping them all. The browser automation framework shares the observability contract for operator-level visibility into long-running automation runs.

## Specialization

- Designing multi-agent workflows with explicit stage graphs, reviewer-gated outputs, and safety layers — not free-form ReAct loops.
- Building retrieval and memory infrastructure for agents that operate over weeks or months on the same problem, with source attribution as a first-class data model.
- Resilient browser automation: typed failure taxonomies, attribute-similarity self-healing locators, CDP-level shadow-DOM piercing, anti-detect across static and behavioural layers, state-machine resume after crash.
- LLM observability and evaluation: tracing across agent / tool / LLM-call layers, reviewer agents as quality gates, versioned error catalogs that turn opaque stack traces into operator actions.
- Structured outputs, MCP integrations, prompt-injection-resistant prompt design.

## Tech Stack

**LLM / Agents** — LangGraph, LangChain, OpenClaw, NemoClaw, MCP, agentic AI, structured outputs, prompt engineering
**Models / Providers** — OpenAI, Anthropic / Claude, model-agnostic LLM endpoint design, function calling, tool use
**Retrieval / Memory** — Qdrant, BM25, RAG, GraphRAG, knowledge graphs, entity extraction, vector search, embeddings, hybrid search, metadata filtering, cross-encoder rerank
**Observability / Evaluation** — Langfuse, Phoenix, LLM evaluation, evaluation harnesses, quality gates in CI, tracing
**Conversational AI** — real-time video / avatar APIs, OpenAI-compatible LLM endpoints, webhook reconciliation
**Automation** — Chromium browser drivers, Chrome DevTools Protocol, Playwright, residential proxies, ffmpeg pipelines
**Infrastructure** — Python, TypeScript, Next.js, Docker, Redis, PostgreSQL, Azure, REST APIs
**Other** — n8n, ComfyUI, Git

## Contact

[ddmitriadi@gmail.com](mailto:ddmitriadi@gmail.com)

---

Architecture, technical decisions, and trade-offs are documented publicly across the linked repositories. Implementation is private under NDA.
