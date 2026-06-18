---
type: synthesis
tags: [agent-memory, retrieval, knowledge-graph, curated-memory, decision-guide, architecture]
sources:
  - raw/2026-06-14-gstack-gbrain-analytical-report.md
  - raw/2026-06-11-temporal-graphs-agent-memory.md
  - raw/2026-06-12-sycophancy-bias-memory.pdf
  - raw/2026-06-09-greg-isenberg-become-ai-native.md
  - raw/2026-06-10-enrichment-data-moat.md
updated: 2026-06-14
---

# Choosing a Memory Architecture

*A frozen decision snapshot as of 2026-06-14. Supersedes [[2026-06-14-choosing-a-memory-architecture]] (v1), which omitted **curated file memory** — the most common pattern in practice. "Memory architecture" = **where an agent's durable state lives and how it's retrieved**. The choice is a precision / cost / complexity trade-off, not winner-take-all — and the two most common mistakes are (a) reaching for a graph or a platform before a plain retrieval layer has actually failed you, and (b) reaching for retrieval at all when a handful of curated files would do.*

## Start here: the decision tree

```
Do you need a persistent memory layer at all?
│
├─ Short / one-shot task, history fits the window?
│     → NO MEMORY LAYER. Use long-context. Stop here.
│
├─ Small set of high-value, durable, human-vouched knowledge
│  (preferences, conventions, hard-won lessons, brand voice, SOPs)?
│     → CURATED FILE MEMORY (CLAUDE.md / MEMORY.md / LESSONS.md).
│        Curation replaces retrieval. Keep this layer even after
│        adding anything below it.
│
├─ Need to recall from a large corpus, facts mostly static?
│     → VECTOR RAG. Cheapest retrieval that works.
│
├─ Facts change / contradict over time, or relations matter
│  (who-knows-whom, caused-by, reports-to)?
│     → GRAPH MEMORY (+ hybrid retrieval). Pay for precision.
│        └─ need "what was true *as of* date X"? add BITEMPORAL.
│
├─ Per-user assistant, many sessions, must manage its own
│  context budget across them?
│     → TIERED / OS-STYLE CONTEXT (Letta/MemGPT).
│
├─ Company- or repo-scale knowledge you must own, audit,
│  and recover — code + docs + transcripts in one substrate?
│     → GIT-FIRST SUBSTRATE (GBrain) or a DIY brain.
│
└─ Regulated vertical (legal, healthcare) needing custom
   ontologies, provenance, and data control?
        → ONTOLOGY-DRIVEN GRAPH (Cognee).
```

Each leaf maps to a pattern below. Patterns **compose** — most real systems are **curated files on top** (the always-on, trusted layer) over a **hybrid retrieval** backend (vector + keyword + graph) when the corpus is too big to curate by hand.

## The patterns

### 1. No memory layer (long-context)
- **What:** stuff the whole history/corpus into the prompt; let the model attend.
- **Good at:** zero infra, no staleness bugs, full fidelity, fast to ship.
- **Bad at:** cost scales with tokens (~26k to carry a long history); "lost in the middle" degrades recall; hard ceiling once history exceeds the window. [[memory-benchmark-trust-gap]] notes temporal *meaning* collapses as context grows (BEAM 64.1 @1M → 48.6 @10M tokens).
- **Use when:** the task is short-lived, or history reliably fits with margin. The honest default before you build anything.

### 2. Curated file memory
- **What:** hand-maintained Markdown/JSONL files loaded into context (`CLAUDE.md`, `MEMORY.md`, `LESSONS.md`, `PLAYBOOK.md`). **Curation replaces retrieval** — a human (or tight script) decides what's worth keeping and points to it *by name*, so recall is a deterministic file-open, not a similarity search. See [[curated-file-memory]].
- **Good at:** deterministic, debuggable recall (you can read the *entire* memory); shape-fit storage (narrative lesson vs terse rule vs structured gotcha each keep a fitting format); near-zero infra (files + grep + hooks); human trust (a person vouches for each fact; explicit rules never decay); cheap always-on breadth via one-line-pointer indexes.
- **Bad at:** the **curation tax** (every durable fact hand-touched/approved); **staleness** (files describe the world when written); **unreliable self-triggered recall** (pull depends on the agent remembering to search; push only covers enumerated triggers); **bloat** without a running prune/maintenance pass. Doesn't scale to large uncurated corpora.
- **Use when:** knowledge is small, high-value, durable, and human-vouched — preferences, conventions, hard-won gotchas, decisions, brand voice. Rule of thumb: if a human can keep the whole corpus mentally indexed and grep finds any item in seconds, you don't need vectors.
  - **Make it robust** with [[shape-based-memory-routing]] (one obvious home per fact, by *shape* not topic) and, when you run more than one store, the [[memory-store-role-split]] discipline (facts-about-you vs gotchas-about-the-work are complementary, not redundant — containment ≠ utility).

### 3. Vector RAG
- **What:** embed chunks, retrieve top-k by nearest-neighbor, stuff into prompt.
- **Good at:** cheap, ubiquitous managed stores, great for exploratory/fuzzy search and prototyping.
- **Bad at:** no notion of *relations* or *recency*; retrieves stale facts as confidently as fresh ones; "everything semantically similar looks equally good." High p95 on long context.
- **Use when:** large static-ish corpus, semantic lookup is the job, relational reasoning isn't. See [[graph-memory-vs-vector-retrieval]].

### 4. Graph memory (+ hybrid retrieval)
- **What:** entities + typed edges, traversed at query time. In practice the win comes from a **layered pipeline** — vector + BM25 + RRF fusion + graph augmentation + source-aware ranking + optional rerank — not pure traversal. See [[graph-memory-vs-vector-retrieval]].
- **Good at:** exact fact reconciliation, multi-hop/relational questions, sustained multi-session loops; claimed ~91% lower p95 and ~7k vs ~26k tokens/query vs full history.
- **Bad at:** complexity (entity linking, edge maintenance); graph **completeness depends on how the graph is built** — cheap deterministic extraction misses relations implicit in prose ([[write-time-graph-extraction]]), while LLM-built graphs (GraphRAG) are expensive and non-reproducible; heuristic-heavy ranking can need retuning per corpus.
- **Use when:** precision matters, facts evolve, or you need to answer over relationships. Frameworks: [[Zep]] / [[Graphiti]] (managed, production graph), [[GraphRAG]] (LLM-constructed graph + summaries), [[Mem0]] (entity-boosted vectors — "graph-lite").
  - **Bitemporal overlay:** if you need "what did we believe, and when was it true," version edges with valid-time vs ingestion-time. Without the split, "as-of" queries silently default to write-order. See [[bitemporal-modeling]] and [[temporal-intelligence-layer]].

### 5. Tiered / OS-style context (Letta / MemGPT)
- **What:** the agent manages an OS-like hierarchy — **core** (fixed) / **recall** (recent) / **archival** (deep search) — paging memory in and out itself.
- **Good at:** per-user assistants that must self-manage a context budget across many sessions; memory *policy* lives near the model.
- **Bad at:** more model-dependent and less auditable than externalized DB+retrieval; correctness rides on the agent's paging decisions.
- **Use when:** long-lived personal/assistant agents where the model should own its own context economy. Frameworks: [[Letta]] / [[MemGPT]].

### 6. Git-first substrate (GBrain / DIY brain)
- **What:** canonical store is a **Git repo of Markdown**; the database is a disposable derived cache rebuilt by sync. One substrate spans docs, code-intelligence, and durable jobs. See [[git-first-memory]] and [[GBrain]].
- **Good at:** recoverability, auditability, diffable history, multi-machine sync, legibility / no lock-in; a real *platform* not a plugin. Pairs with a DIY [[agent-readable-context]] "brain."
- **Bad at:** heavy — lots of moving parts (sync, embeddings, jobs, auth, topologies); local single-writer ceilings (PGLite); **no right-to-forget** (deleting a page doesn't rewrite Git history); optional external providers for expansion/rerank/synthesis can leak private context.
- **Use when:** company memory or a long-running coding agent where ownership, recovery, and audit beat turnkey convenience. (Note: this is just curated file memory scaled up with a DB cache once "load the file" stops fitting — same philosophy, heavier tier.)

### 7. Ontology-driven graph (vertical)
- **What:** graph memory plus **custom ontologies, domain rules, and cited provenance** (Capture → Model → Recall).
- **Good at:** regulated/high-stakes verticals where data control and specialized "working memory" outweigh general recall; provenance is first-class ([[data-provenance]]).
- **Bad at:** heaviest to set up; overkill outside domains that need the rigor.
- **Use when:** legal, healthcare, finance — defensibility and lineage are the product. Framework: [[Cognee]].

## Quick reference

| Pattern | Best for | Avoid when | Cost / latency | Complexity | Examples |
|---|---|---|---|---|---|
| Long-context | Short tasks, history fits | History outgrows window | High token cost | None | — |
| Curated files | Small, durable, human-vouched rules | Large uncurated corpus | Very cheap | Low (+ curation labor) | CLAUDE.md / LESSONS.md / MEMORY.md |
| Vector RAG | Fuzzy search, static corpus | Relations / recency matter | Cheap | Low | most RAG stacks, [[Mem0]] |
| Graph (+ hybrid) | Precision, multi-hop, evolving facts | Tiny corpus, prototyping | Higher; lower p95 | High | [[Zep]]/[[Graphiti]], [[GraphRAG]] |
| Tiered / OS | Per-user multi-session assistants | Need external auditability | Medium | Medium | [[Letta]]/[[MemGPT]] |
| Git-first | Company / dev-repo memory | Need turnkey + right-to-forget | Medium; ops-heavy | High | [[GBrain]], DIY brain |
| Ontology graph | Regulated verticals | General-purpose recall | High | Highest | [[Cognee]] |

(Full framework landscape and the horizontal-primitive-vs-vertical-moat lens: [[agent-memory-stack]].)

## Cross-cutting cautions (what the tree won't tell you)

Whatever you pick, these failure modes are orthogonal to the architecture choice:

- **Staleness is the hard part, not persistence.** Retrieval systems past vector RAG need a fact-invalidation story — edge pruning (Zep) or an explicit ADD/UPDATE/DELETE/NONE gate (Mem0). Curated files have the *same* disease in a different form: a file describes the world *when written*, and decay can score ranking but never content — so verify a named file/flag still exists before trusting it. A confidently-wrong old fact is worse than a miss.
- **Curation is a real, recurring cost.** The flip side of "curation replaces retrieval" is that someone (or a scheduled agent pass) must keep curated files load-bearing — prune *skills* are not a running prune *pass*. Budget for it, or watch the files bloat into noise.
- **Don't trust the headline benchmarks.** LoCoMo/LongMemEval/BEAM scores cluster high, contradict each other, and often reward distilled recency over real temporal reasoning. Validate on *your* workload. And **structural metrics mislead** — one store containing another doesn't make it redundant ([[memory-store-role-split]]: a 47%→100% eval gap proved a "subset" store carried the majority of real utility). See [[memory-benchmark-trust-gap]].
- **Memory can make models worse, not just smarter.** Extraction strips epistemic status, turning user assertions into retrievable "facts" — measurably amplifying sycophancy (2–4×) and injecting irrelevant stored preferences. Benchmarks reward recall and are blind to this harm. See [[memory-amplified-sycophancy]] and [[preference-over-alignment]].
- **Privacy travels with retrieval.** Query expansion, rerankers, and synthesis often call external providers; git-first means committed content persists. Decide what may leave the machine *before* wiring it up.
- **Identity is unsolved.** Most systems assume a stable `user_id`; cross-session / multi-device resolution is largely untested.

## Bottom line

1. **Start with long-context, then curated files.** Don't stand up *any* retrieval until a handful of curated, human-vouched files have proven insufficient — for durable rules and preferences they beat an embedding lookup on trust, debuggability, and shape-fit.
2. **Add vector RAG** when the corpus grows past what a human can curate and grep, and semantic lookup is the job.
3. **Add graph + hybrid retrieval** the moment relational reasoning or evolving-fact precision is the actual job — and budget for fact-invalidation and ranking-tuning, not just the edges.
4. **Go git-first** for knowledge you must *own, audit, and recover* (company/dev memory); go **ontology-driven** only when a regulated vertical forces the rigor.
5. **Keep the curated layer on top the whole way.** These are layers, not competitors: curation handles what must be *reliably present*; retrieval handles what must be *findable when needed*.
6. **Treat the cross-cutting cautions as non-optional.** The architecture decides what you *can* retrieve; staleness, curation cost, bias amplification, and benchmark honesty decide whether you *should*.
