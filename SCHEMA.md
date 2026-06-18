# Schema

The contract that ingest and query operations depend on. Change carefully — schema migrations across N pages are expensive.

## Page types

Every file in `wiki/` is exactly one of:

| Type | Purpose | Update rule | Cites |
|---|---|---|---|
| `concept` | Durable knowledge about X, merged across all sources | Merge-heavy. Every new source can update it. | Sources |
| `source` | Faithful summary of one specific input. A leaf. | Append-mostly. Re-ingest if source changes. | Nothing internal |
| `synthesis` | Frozen opinionated deliverable (comparison, decision, report) | Don't mutate. Supersede with a new file. | Concepts + sources |

**Drift warning:** if you find yourself *updating* a synthesis page over time, it was actually a `concept`. Move it. Synthesis is frozen by definition.

## Frontmatter

Every wiki page has at minimum:

```yaml
---
type: concept | source | synthesis
tags: [kebab-case, kebab-case]
sources:
  - raw/2026-05-21-karpathy-talk.md
updated: 2026-05-21
---
```

Optional fields (add only when needed):

- `superseded_by: wiki/concepts/new-page.md` — when a page is retired in favor of a successor
- `source_url: https://...` — on `source` pages, the canonical external URL

Deferred fields (do NOT add yet — no pain felt):

- `id` — the **filename is the stable ID**. See naming rules below.
- `aliases` — invites taxonomy gardening before real collision pressure exists.
- `status` — premature; everything is implicitly stable.

## `raw/` frontmatter (provenance)

`raw/` files are source captures — the audit trail that `wiki/` pages cite. They are **not** `wiki/` pages and do not use the three page types above. Each carries a small provenance block so `raw/` stays greppable and dedup-able by where a source came from.

**Universal core — every raw file has these four:**

```yaml
---
origin: notebooklm | youtube | article | pdf | ...
title: "Human-readable source title"
source_url: https://...   # omit the line if the source has no URL
captured: 2026-06-05       # date the source was pulled into raw/
---
```

**Origin-specific extras** are additive and optional — add only what that origin actually has:

- `notebooklm`: `format`, `research_query`, `notebook_id`, `task_id`
- `youtube`: `video_id`, `channel`, `channel_id`, `url`, `upload_date`, `duration_sec`, `capture_method`

Don't force one rigid schema across heterogeneous sources — the core four are the contract; everything below is free. Copy `raw/_TEMPLATE.md` rather than sampling a neighbor (neighbors drift).

## Naming

- **Filenames are kebab-case and immutable.** Once `context-engineering.md` exists, that's its name forever.
- To rename a concept, create a new file and add `superseded_by:` to the old one. **Never `mv`.** This is how stable IDs work without a separate `id:` field.
- **Raw filenames are also immutable once ingested.** They're the canonical source ID, referenced verbatim in `sources:` arrays. Name them carefully *before* ingesting.

## Links

- Use `[[wikilinks]]`, not `[markdown](paths)`. Folder-agnostic, survive moves, native to Obsidian graph.
- Unresolved wikilinks (e.g. `[[Andrej Karpathy]]` with no page) are intentional — they appear in the graph and become pages when they earn one.
- **Audit unresolved links periodically** to catch silent graph debt — links to nothing that look meaningful but lead nowhere.

## Citations

`sources:` in frontmatter is **page-level** (one wiki page → list of raw files it draws from). Coarse but sufficient until concept pages start merging many claims.

When a concept page is merging 5+ source claims and provenance gets mushy, upgrade to per-claim inline citations. Pick the syntax then, not now.

## `wiki/synthesis/` vs `docs/`

Both hold frozen markdown. Distinction:

- **`wiki/synthesis/`** = frozen opinion about the **domain** the wiki covers. Cites concepts and sources. A domain reader who never used this repo would care.
- **`docs/`** = frozen meta about the **repo itself**. Decisions, history, design rationale.

**Test:** *"Would a domain reader who never used this repo find value here?"* — yes → `wiki/synthesis/`, no → `docs/`.

## What this schema does not cover (yet)

- Source deduplication and reprocessing tracking → defer to `manifest.json` later
- Concept-name conflict resolution → defer to `topics.json` later
- Lint rules → defer until drift is visible

Add these only when the corresponding pain is real and recurring.
