---
type: source
tags: [agent-memory, temporal-knowledge-graph, bitemporal, retrieval, benchmarks]
sources:
  - raw/2026-06-11-temporal-graphs-agent-memory.md
source_url: null
updated: 2026-06-11
---

A NotebookLM "Create Your Own" deep-research report over 41 audited sources on temporal knowledge graphs and the agent-memory stack in 2026. The prompt deliberately carried a horizontal-primitive-vs-vertical-moat lens. Covers the four-framework landscape, the mechanics of temporal modeling, the graph-vs-vector fork, benchmark skepticism, and unsolved production gaps.

## What it says

- **Four framework archetypes:**
  - **[[Zep]] / [[Graphiti]]** — consolidated under Graphiti, a graph-native memory model targeting fact-consistency across high-volume interactions; managed, production-grade, low-latency.
  - **[[Cognee]]** — open-source agent-memory platform; a Capture → Model → Recall pipeline turning relational data/docs into graph memory with strict provenance and cited sources; `pip install` to multi-tenant cloud; aimed at data/platform teams needing custom ontologies (healthcare, legal).
  - **[[Mem0]]** — a "semantic memory layer" extracting facts into concise phrases; 2026 architecture shifted *away from* external graph stores to **built-in entity linking**; multi-signal retrieval (semantic + BM25 + entity); Multi-Scope API (user/agent/session/org).
  - **[[Letta]] (formerly [[MemGPT]])** — OS-inspired tiered context: **core** (fixed), **recall** (recent), **archival** (deep search); agent actively manages its own context.
- **Bitemporal modeling:** distinguishes **valid-time** (when a fact was true in the world) from **ingestion/transaction-time** (when the system recorded it). Without the split, "as-of" queries silently default to write-order and ruin historical accuracy.
- **Fact invalidation:** Zep/Graphiti prunes/updates stale edges; Mem0 uses an LLM logic gate choosing **ADD / UPDATE / DELETE / NONE** to avoid being "confidently wrong" with a stale high-weight fact.
- **The V142 synthetic benchmark lesson:** "as-of" query gains are usually **hand-designed bitemporal ranking rules** (query-embedded dates prioritizing event-time over write-order), *not* a learned temporal mechanism.
- **Mem0's built-in-linking "regression":** dropping external graph DBs cuts ops complexity but removes direct graph traversal / a queryable `relations` field — a regression for custom reasoning.
- **Graph vs vector:** graph memory claims **91% lower p95 latency** and ~**6,956 tokens/query** (vs ~26,000 for full history), at the cost of higher complexity (entity linking). Mem0's edge comes from multi-signal retrieval boosting vector hits with graph-derived entities via a `{collection}_entities` store — precision without full traversal.
- **Benchmarks & the trust gap:** **LoCoMo** (1,540 Qs, multi-session), **LongMemEval** (500 Qs, updates/reasoning), **BEAM** (1M–10M tokens, contradiction resolution). Mem0 reports 92.5 LoCoMo / 94.4 LongMemEval / +29.6 temporal; Memori claims 81.95% LoCoMo (beating Mem0); ConvMemory claims 47.3× lower latency vs BGE-large cross-encoders. But many "learned temporal" gains are **cheap cross-encoder distillations**, and synthetic benchmarks suffer **answer-key errors** where gold collapses to trivial recency.
- **Strategy lens:** Mem0 and Zep/Graphiti play **horizontal** ("default infrastructure," 21 frameworks / 20 vector stores, managed-API pricing); Cognee plays the **vertical** enterprise moat (custom ontologies, healthcare/legal). The **voice loop** (ElevenLabs/LiveKit) is a high-friction moat using async `addMemories`/`retrieveMemories` so writes don't break sub-100ms latency.
- **Unsolved gaps:** temporal abstraction collapses at scale (BEAM **64.1 @1M → 48.6 @10M**); cross-session identity resolution assumes a stable `user_id`; most systems do data *replacement* not true *evolution* ("used to live in X, now Y"); and general-benchmark scores don't translate to high-stakes (legal/healthcare) reliability.

Durable claims extracted to [[agent-memory-stack]], [[bitemporal-modeling]], [[graph-memory-vs-vector-retrieval]], and [[memory-benchmark-trust-gap]]. The bitemporal valid-time/ingestion-time split connects directly to [[temporal-intelligence-layer]]'s valid-time/record-time model and [[data-provenance]].
