---
type: concept
tags: [agent-memory, infrastructure, system-of-record, recoverability, markdown]
sources:
  - raw/2026-06-14-gstack-gbrain-analytical-report.md
updated: 2026-06-14
---

**Git-first memory** treats a Git repository of Markdown + frontmatter as the **canonical system of record**, and the database (Postgres, PGLite, etc.) as a **disposable derived cache** — rebuilt from the repo via sync, extraction, and embedding pipelines rather than backed up as a primary artifact. Embeddings, graph edges, and search indexes are all re-creatable; losing them is a re-sync, not a data-loss event.

This inverts the usual assumption that the DB *is* the memory. Here the DB is an accelerator. [[GBrain]] is the worked example: it separates *which database* (a **brain**: PGLite / Postgres / Supabase) from *which repository inside it* (a **source**, with every page row carrying a `source_id`) — so physical deployment is decoupled from logical tenancy, and the canonical content stays in plain files.

## Why it's a strong design choice

- **Recoverability** — disaster recovery is a Git problem, not a backup-restore problem. Many memory tools have better demos than recovery stories; git-first flips that.
- **Auditability & diffability** — every knowledge change is a commit; the graph and chunks are reproducible from text you can read and review.
- **Multi-machine sync** — keeping N machines consistent reduces to `git pull`, with derived caches rebuilt locally.
- **Legibility / no lock-in** — the same instinct as a DIY [[agent-readable-context]] "brain" (folders of Markdown) over enterprise black-boxes.

## The lightweight end: a grep-able index, no database

The same bet scales *down* as well as up. At small scale you don't need [[GBrain]]'s Postgres/pgvector/graph stack to get the benefits — a **queryable projection over curated Markdown** (e.g. an append-only JSONL ledger searched with keyword match + decay) gives you "files = truth, index = disposable" with nothing but files, grep, and shell hooks. The index is rebuilt or re-derived from the canonical files; losing it costs a re-sync, not data.

The threshold for *graduating* to the heavy machinery is concrete: stay grep-over-Markdown while a human can keep the corpus mentally indexed and keyword match finds any item in seconds; adopt embeddings/graph only when the corpus becomes large, unbounded, and *search-not-curate* (full transcripts, thousands of uncurated entries, synonym misses). This is the explicit boundary between [[curated-file-memory]] (canonical text + a cheap disposable index) and a full retrieval engine — same philosophy, different cost tier.

## The cost: no right-to-forget

The flip side is a real privacy liability. Because Git is canonical, **deleting a page does not rewrite history** — a synced transcript or artifact persists in the commit log. Git-first is excellent for recoverability and terrible for "right to forget" expectations unless operators are disciplined about what ever gets committed.

## Related

- [[agent-memory-stack]] — git-first/developer-repo-native is a distinct archetype from the managed-API memory vendors.
- [[agent-readable-context]] — the "brain as a tree of Markdown files agents read and write" pattern, same legibility bet at the org layer.
- [[write-time-graph-extraction]] — cheap, reproducible edges are what make rebuilding the derived graph from text feasible.
- [[curated-file-memory]] — the same canonical-text bet at the smallest scale, where curation replaces retrieval entirely.
- [[data-provenance]] — provenance is easier when the source of record is plain, versioned text.
