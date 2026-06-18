---
type: concept
tags: [agent-memory, temporal-knowledge-graph, infrastructure, frameworks, moat]
sources:
  - raw/2026-06-11-temporal-graphs-agent-memory.md
  - raw/2026-06-12-sycophancy-bias-memory.pdf
  - raw/2026-06-14-gstack-gbrain-analytical-report.md
updated: 2026-06-14
---

By 2026, agent memory has moved past raw chat history toward **persistent, evolving cognitive architectures**. The landscape consolidates into a few recurring archetypes, distinguished less by features than by *where they put the durable state* (graph vs. phrase vs. tiered context) and *who they sell to* (horizontal primitive vs. vertical moat).

## The four archetypes

| Framework                           | Memory model                                                                                                        | Distinctive bet                                                        |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **[[Zep]] / [[Graphiti]]**          | Graph-native, consolidated under Graphiti; fact-consistency across high-volume interactions                         | Managed, low-latency, production-grade graph foundation                |
| **[[Cognee]]**                      | Open-source; Capture → Model → Recall pipeline turning relational data/docs into graph memory with cited provenance | Custom **ontologies** + domain rules for verticals (healthcare, legal) |
| **[[Mem0]]**                        | "Semantic memory layer" — facts as concise phrases; multi-signal retrieval; **built-in entity linking**             | Drop-in infra with broad framework integrations                        |
| **[[Letta]]** (formerly [[MemGPT]]) | OS-inspired tiers: **core** (fixed) / **recall** (recent) / **archival** (deep search)                              | Agent actively manages its own context budget                          |

## Horizontal primitive vs. vertical moat

The defining strategic question is whether memory is a **commodity layer** or a **defensible asset**:

- **Horizontal** — Mem0 and Zep/Graphiti chase "default infrastructure" status via an expansive integration ecosystem (~21 frameworks, ~20 vector stores) and managed-API pricing. The risk: memory-as-primitive commoditizes.
- **Vertical** — Cognee bets the moat is in **custom ontologies and domain rules** for sectors where data control and specialized "working memory" outweigh general-purpose recall.
- **Application-loop moats** — defensibility is sharpest in high-friction loops like **voice** ([[ElevenLabs]] / [[LiveKit]]), where memory uses **asynchronous tool-calling** (`addMemories` / `retrieveMemories`) so writes never block the sub-100ms latency budget of real-time interaction. This mirrors the [[temporal-intelligence-layer]] thesis: a memory moat compounds on time, feedback, and workflow — not access.

## A fifth archetype: git-first, developer-repo-native

The four above are largely **managed-API or library** memory layers selling to app builders. [[GBrain]] represents a different bet entirely: the canonical store is a **Git repo of Markdown** ([[git-first-memory]]), the database is a disposable derived cache, and the whole thing is a *developer-repo-native substrate* rather than a hosted service. It folds in capabilities the others mostly don't ship together — code-intelligence retrieval (caller/callee symbol graphs), durable subagent job execution, and a `think` synthesis layer with citations + gap analysis — over one schema. Versus the comparison vendors: more operationally deterministic and auditable than **[[MemGPT]]/[[Letta]]** (memory lives in DB + retrieval policy, not managed by the model); cheaper and more reproducible graph-building than **[[GraphRAG]]** ([[write-time-graph-extraction]]); and Git-first/legible vs **[[Zep]]**'s managed graph-context platform. It's less "drop-in primitive," more "platform you run" — which is its strength and its complexity cost.

## Fact invalidation is the hard part

Persistence is easy; *staying current* is the differentiator. Two patterns:

- **Edge pruning** — Zep/Graphiti expires or updates stale graph edges directly.
- **LLM logic gate** — Mem0 forces a choice of **ADD / UPDATE / DELETE / NONE** on each new fact, so the system isn't left "confidently wrong" by retrieving an old high-weight fact (e.g. a former address) after the world changed.

## The extraction layer is a bias amplifier

Beyond staleness, the extraction step itself introduces a failure mode: distilling chat turns into memories **strips epistemic status**, turning user assertions into retrievable facts. Benchmarked head-to-head (Bensal et al. 2026), [[Mem0]], [[MemOS]], and [[Zep]] all made models *more* sycophantic than keeping the raw chat history — 2–4× on scientific QA — and anchored creative outputs on irrelevant stored preferences 87–91% of the time ([[Mem0]]/[[MemOS]]; [[Zep]]'s graph approach fared notably better at ~57%). See [[memory-amplified-sycophancy]] and [[preference-over-alignment]].

## Related

- [[bitemporal-modeling]] — the temporal substrate these systems need to age facts correctly.
- [[graph-memory-vs-vector-retrieval]] — the architectural fork underneath every framework here.
- [[git-first-memory]] — the GBrain archetype's defining bet: Git as system of record, DB as cache.
- [[agent-readable-context]] — the same "memory as a brain of Markdown files" idea at the org layer.
- [[memory-benchmark-trust-gap]] — why their headline scores deserve skepticism.
- [[temporal-intelligence-layer]] — the same "living claim, not static field" idea applied to data enrichment.
