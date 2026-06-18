---
type: concept
tags: [knowledge-graph, agent-memory, retrieval, extraction, markdown, cost]
sources:
  - raw/2026-06-14-gstack-gbrain-analytical-report.md
updated: 2026-06-14
---

**Write-time graph extraction** builds a knowledge graph *as pages are written*, using cheap deterministic parsing instead of expensive LLM-driven graph construction. This is the design axis **underneath** the query-time question of [[graph-memory-vs-vector-retrieval]] — not "graph vs. vector when answering," but "how do you build the graph in the first place."

[[GBrain]] is the worked example. On `put_page` it extracts entity references from Markdown links, Obsidian-style wikilinks, and a typed-link blockquote convention, then inserts edges in a **single SQL batch with zero LLM calls**. It adds heuristic relation typing (`attended`, `works_at`, `invested_in`, `founded`, `advises`) from local sentence context. The graph is **self-wiring**: writing well-linked Markdown *is* building the graph.

## Why cheap-and-deterministic beats LLM-generated graphs (here)

This is the **GraphRAG** contrast. GraphRAG runs LLM extraction to construct a graph + community summaries over a corpus — semantically ambitious but expensive, non-reproducible, and hard to keep aligned with a source of record. Convention-based extraction is the opposite trade:

- **Cheap & fast** — no per-page model calls; edge insertion is one SQL statement.
- **Reproducible & diffable** — same text always yields the same edges, so the graph rebuilds cleanly from the canonical repo ([[git-first-memory]]).
- **Provenance-preserving** — edges carry `link_source`, `link_kind`, `resolution_type`, `origin_page_id`, and uniqueness includes provenance, so Markdown-derived, frontmatter-derived, auto-mentioned, and manual edges coexist without clobbering each other's reconciliation.

## The cost: completeness depends on writing discipline

The catch is that regex/convention extraction only sees relations that were *explicitly linked*. It **misses relations implicit in prose**, so graph quality is hostage to disciplined page-writing conventions. That's a deliberate trade (cheap + reproducible over complete), but it caps recall versus heavier information-extraction pipelines — which is why a sensible roadmap adds an *optional* richer relation-extraction mode for selected sources, plus provenance-confidence and extractor-versioning fields on edges to make precision/recall measurable.

## Related

- [[graph-memory-vs-vector-retrieval]] — the query-time fork; this concept is the write-time complement.
- [[git-first-memory]] — reproducible edges are what let the derived graph be rebuilt from canonical text.
- [[data-provenance]] — per-edge provenance + confidence is the same "bind every claim to its lineage" instinct applied to graph edges.
- [[bitemporal-modeling]] — the harder, more expensive end of "evolving the graph as facts change over time."
