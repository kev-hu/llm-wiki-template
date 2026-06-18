---
type: concept
tags: [bitemporal, temporal-knowledge-graph, agent-memory, data-modeling, as-of-queries]
sources:
  - raw/2026-06-11-temporal-graphs-agent-memory.md
updated: 2026-06-11
---

**Bitemporal modeling** tracks two independent time axes for every fact, so a memory system can answer "what did we believe was true *as of* date X" without corrupting history:

- **Valid-time** — the period a fact was actually true in the world (e.g. a user's employment duration, a former home address).
- **Ingestion / transaction-time** — the precise moment the system *recorded* the fact.

This is the same split the [[temporal-intelligence-layer]] calls **valid-time vs. record-time**, surfacing here as the core requirement for temporal knowledge graphs in agent memory.

## The failure mode it prevents

Without separating the two axes, **"as-of" queries silently default to write-order**. Facts are returned in the order the system happened to learn them rather than the order they were true, which ruins historical accuracy whenever you retrieve a past state. A system can stay "confidently wrong" by surfacing an old, high-weighted fact long after the world moved on.

## The uncomfortable lesson: ranking rules, not learned time

The **V142 synthetic benchmark** showed that headline gains in "as-of" query performance are usually **not** evidence of a learned temporal mechanism. They come from **hand-designed bitemporal ranking rules** — using query-embedded dates to prioritize event-time ordering over write-order. The temporal "understanding" is engineered, not emergent (see [[memory-benchmark-trust-gap]]).

## Contradiction vs. evolution

Most systems still treat a changed fact as **data replacement** — overwrite old with new. True bitemporal memory enables **evolution**: representing that a user *used to* live in X but *now* lives in Y, with both intervals queryable. As of 2026 this remains non-standard, and is the substrate for the "supersede, never overwrite" discipline ([[temporal-intelligence-layer]], [[data-provenance]]).

## Related

- [[agent-memory-stack]] — the frameworks that depend on (or skip) this.
- [[temporal-intelligence-layer]] — the same two-axis split applied to enrichment claims.
- [[memory-benchmark-trust-gap]] — why "learned temporal windows" claims deserve scrutiny.
