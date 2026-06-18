---
type: concept
tags: [agent-memory, retrieval, knowledge-graph, vector-search, latency, cost]
sources:
  - raw/2026-06-11-temporal-graphs-agent-memory.md
  - raw/2026-06-14-gstack-gbrain-analytical-report.md
updated: 2026-06-14
---

The central architectural fork in agent memory is **vector retrieval (standard RAG) vs. graph-enhanced memory**. It is a precision/cost/complexity trade-off, not a winner-take-all choice.

| Dimension      | Vector retrieval (RAG)                          | Graph memory                                        |
| -------------- | ----------------------------------------------- | --------------------------------------------------- |
| **Accuracy**   | Nearest-neighbor; prone to "lost in the middle" | Semantic triples; exact fact reconciliation         |
| **Latency**    | Low, but high p95 on long context               | Claimed **~91% lower p95** than full-context        |
| **Token cost** | High (~26,000 tokens to carry history)          | ~**6,956 tokens/query** average                     |
| **Complexity** | Simple; ubiquitous managed stores               | High; requires specialized entity linking           |
| **Best for**   | Exploratory search, prototyping                 | High-precision facts, sustained multi-session loops |
|                |                                                 |                                                     |

## Multi-signal retrieval: the hybrid that wins

The practical advantage doesn't come from full graph traversal — it comes from **boosting vector results with graph-derived entities**. Systems like [[Mem0]] run, in parallel:

1. **Semantic similarity** (embeddings),
2. **BM25** keyword matching, and
3. **Entity matching** via a dedicated `{collection}_entities` parallel store.

This yields graph-like precision without paying the cost of traversing a full graph on every query — the reason "graph memory" numbers can beat both naive RAG and full-context approaches.

## The mature endpoint: a layered retrieval pipeline

Pushed to its production conclusion, "the hybrid that wins" stops being two or three parallel signals and becomes a **staged pipeline** — what [[GBrain]] calls its *retrieval cathedral*. The value is in the stack, not any single arm; each stage addresses a different miss class:

1. Deterministic **intent classification**
2. Optional **multi-query expansion** (a cheap Haiku-class model, opt-in)
3. **Hybrid search** — vector (HNSW over pgvector) + BM25 keyword + relation-aware paths
4. **Source-aware reranking** (see below)
5. **RRF fusion** of the arms
6. **Graph augmentation** — described as the largest load-bearing gain, not a marginal add
7. Optional **cross-encoder rerank** (e.g. ZeroEntropy `zerank-2`, ~+150ms p50)
8. **Token-budget enforcement** + dedup

Two fixes inside this stack generalize beyond GBrain:

- **Per-page max-pooling** — a page is surfaced on its *strongest* chunk rather than penalized by weaker sibling chunks. Without it, long pages with one great passage lose to short pages of uniform mediocrity.
- **Stage-attributed scoring** — exposing `base_score`, `backlink_boost`, `salience_boost`, `recency_boost`, `exact_match_boost`, graph boosts, and `reranker_delta` makes retrieval *debuggable* (`--explain`) instead of a black box.

## Source-aware ranking: not all matches are equal

A standard private-corpus RAG failure is treating everything semantically similar as equally trustworthy. Source-aware ranking fixes this by applying ranking factors **in SQL** so curated sources (e.g. `originals/`, `concepts/`, `writing/`) outrank noisy ones (`/chat/`, `daily/`, media imports), and hard excludes (`test/`, `archive/`, `attachments/`, `.raw/`) are filtered **at retrieval time**, not merely down-ranked after the fact. This is a pragmatic answer to "everything similar looks equally good" — but it's also **heuristic-heavy**: source-boost maps, intent classifiers, and boost stages embed policy that can shine on the maintainer's corpus yet need retuning on a very different one.

## The built-in-linking regression

Mem0's 2026 shift from **external graph stores → built-in entity linking** cuts operational complexity but is a **regression** for teams that need direct graph traversal or a queryable `relations` field for custom reasoning. The lesson: "graph memory" is a spectrum from full traversable graph to entity-boosted vectors, and moving toward simplicity sacrifices reasoning power.

## Related

- [[agent-memory-stack]] — which frameworks sit where on this fork.
- [[write-time-graph-extraction]] — the *write-time* complement: how the graph this pipeline traverses gets built in the first place.
- [[bitemporal-modeling]] — graph edges are where valid-time/ingestion-time get versioned.
- [[memory-benchmark-trust-gap]] — these latency/cost numbers are mostly self-reported.
