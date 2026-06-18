<div align="center">

# 🧠 LLM Wiki

**A knowledge base your LLM builds and maintains for you — not a pile of files it re-reads on every question.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built for coding agents](https://img.shields.io/badge/built%20for-coding%20agents-8A2BE2.svg)](WHITEPAPER.md)
[![Obsidian vault](https://img.shields.io/badge/browse%20in-Obsidian-7C3AED.svg)](https://obsidian.md)

</div>

---

## Why

Most LLM-plus-documents setups are RAG: you dump files in, the model retrieves chunks at query time, and answers them from scratch. Nothing accumulates. Ask a question that needs five documents and the model re-finds and re-stitches the same fragments **every single time**.

An LLM Wiki flips that. Instead of retrieving from raw documents at query time, the LLM **incrementally compiles a persistent wiki** — interlinked markdown pages that sit between you and your sources. Add a source and the LLM doesn't just index it; it reads it, integrates it, updates the concept pages it touches, and flags where it contradicts what you already knew.

> The knowledge is **compiled once and kept current**, not re-derived on every query. The cross-references are already there. The synthesis already reflects everything you've read.

**You curate sources and ask questions. The LLM does the reading, summarizing, cross-referencing, and bookkeeping** — the maintenance work that makes humans abandon wikis. Obsidian is the IDE, the LLM is the programmer, the wiki is the codebase.

## Mental model

```
   raw sources            the wiki                  you
  (immutable)         (LLM-maintained)          (curator)
 ┌────────────┐  ingest  ┌──────────────┐  query  ┌──────────┐
 │ transcripts│ ───────► │  concepts/   │ ──────► │  ask     │
 │ articles   │          │  sources/    │         │  browse  │
 │ PDFs       │ ◄─────── │  synthesis/  │ ◄────── │  in      │
 │ posts      │   cite   └──────────────┘  file   │  Obsidian│
 └────────────┘                 ▲      back        └──────────┘
                                 │  lint
                                 └──────── health-check the graph
```

Three layers: **raw sources** (your source of truth, never edited) → **the wiki** (the LLM owns it entirely) → **the schema** (`CLAUDE.md` / `SCHEMA.md`, the config that makes the LLM a disciplined maintainer instead of a generic chatbot). The full rationale is in **[WHITEPAPER.md](WHITEPAPER.md)**.

## What's in the box

```
llm-wiki/
├── WHITEPAPER.md     the pattern, explained in full (start here for the "why")
├── SCHEMA.md         the contract: 3 page types, frontmatter, naming rules
├── INGEST.md         the core operation, step by step (raw → wiki)
├── CLAUDE.md         agent config — the file that disciplines your LLM
├── raw/              source captures, flat, date-prefixed. Never edited.
│   └── _TEMPLATE.md  copy this when adding a source
└── wiki/             the compiled knowledge — the LLM writes all of this
    ├── concepts/     durable ideas, merged across sources
    ├── sources/      one faithful summary per raw source (leaf nodes)
    └── synthesis/    frozen opinionated deliverables (reports, decisions)
```

This repo ships with a **complete worked example**: 14 wiki pages on *agent memory architecture* (7 concepts, 5 source summaries, and a frozen decision guide that supersedes an earlier version), compiled from 5 real sources in `raw/`. Open it in Obsidian and explore the graph to see the pattern in action — including intentionally unresolved `[[wikilinks]]` (e.g. `[[Zep]]`, `[[Mem0]]`) that mark pages not yet written.

## Quickstart

This isn't a tool you install — it's a pattern you instantiate with your own agent.

1. **Clone it and open the folder as an [Obsidian](https://obsidian.md) vault.** Browse `wiki/synthesis/` and follow the links to see what a maintained wiki looks like.
2. **Point your coding agent at it.** Open the folder in Claude Code, Codex, or Cursor — `CLAUDE.md` tells the agent the rules automatically.
3. **Add a source.** Drop a file into `raw/` named `<yyyy-mm-dd>-<slug>.md`, with provenance frontmatter copied from `raw/_TEMPLATE.md`.
4. **Ingest it.** Tell the agent: *"Ingest `raw/<your-file>.md` following INGEST.md."* It writes a source summary, updates or creates the concept pages it touches, and links everything.
5. **Query it.** Ask questions against the wiki. Good answers — comparisons, analyses — get **filed back as new pages**, so your explorations compound just like ingested sources do.

Make it yours: the structure here is a starting point. Read the WHITEPAPER, then co-evolve the schema with your agent to fit your domain.

## The three page types

Every file in `wiki/` is exactly one of these (see [SCHEMA.md](SCHEMA.md)):

| Type | Purpose | Update rule |
|---|---|---|
| `concept` | Durable knowledge about X, merged across all sources | Merge-heavy — every new source can update it |
| `source` | Faithful summary of one specific input. A leaf. | Append-mostly — re-ingest if the source changes |
| `synthesis` | Frozen opinionated deliverable (comparison, decision, report) | Don't mutate — supersede with a new file |

## Operations

| Operation | What you do | What the LLM does |
|---|---|---|
| **Ingest** | Drop a source in `raw/`, say "ingest it" | Reads it, writes a `source` page, updates `concept` pages, links the graph |
| **Query** | Ask a question | Finds relevant pages, answers with citations, offers to file the answer back |
| **Lint** | Ask for a health check | Flags contradictions, stale claims, orphan pages, missing cross-references |

## The rules (load-bearing invariants)

These are what keep the wiki coherent as it grows. Full detail in [SCHEMA.md](SCHEMA.md) and [CLAUDE.md](CLAUDE.md).

- **Filenames are immutable.** The filename *is* the stable ID. To rename a concept, create a new file and mark the old one `superseded_by:`. Never `mv`.
- **Three page types only** — `concept`, `source`, `synthesis`. People, tools, and products live as unresolved `[[wikilinks]]` until they earn a page.
- **`[[wikilinks]]`, not markdown links**, between wiki pages. Unresolved links are intentional — they show the graph's growing edge.
- **`raw/` is immutable and cited verbatim.** Name raw files carefully *before* ingesting.
- **Synthesis pages are frozen.** If you're updating one, it was actually a `concept`.

## Credit

The core "LLM Wiki" idea was articulated by [Andrej Karpathy](https://x.com/karpathy). This repo expands that framing into a concrete, reusable pattern with a schema, an ingest procedure, and a worked example. It's also kin to Vannevar Bush's 1945 **Memex** — a private, curated knowledge store with associative trails between documents. The part Bush couldn't solve was who does the maintenance. The LLM handles that.

## License

[MIT](LICENSE) © Kevin Hu
