# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) — and any other coding agent — when working in this repository. (Codex reads `AGENTS.md`; if you use Codex, copy or symlink this file to that name.)

## What this repo is

An LLM Wiki — a compiled context layer of durable knowledge, not a code project. There is no build, test, or lint command. All "work" is reading and writing markdown files under `raw/` and `wiki/`.

## Read these first, in this order

1. [README.md](README.md) — orientation and folder layout
2. [SCHEMA.md](SCHEMA.md) — the contract: 3 page types, frontmatter, naming rules
3. [INGEST.md](INGEST.md) — the core operation (raw → wiki)
4. [WHITEPAPER.md](WHITEPAPER.md) — the design rationale and the broader pattern

These four files are the source of truth. If something here disagrees with them, they win — fix this file.

## Load-bearing invariants (don't violate without explicit discussion)

- **Filenames are immutable.** Never `mv` a file in `wiki/` or `raw/`. To rename a concept, create a new file and add `superseded_by:` to the old one. The filename IS the stable ID — there is no separate `id:` field by design.
- **Three page types only:** `concept`, `source`, `synthesis`. Do not invent a fourth (no `entity`, `tool`, `person`, etc. — those are concept-flavored and live as unresolved `[[wikilinks]]` until they earn a page).
- **Use `[[wikilinks]]`, not markdown links** between wiki pages. Unresolved wikilinks are intentional, not bugs.
- **`raw/` filenames are cited verbatim** in `sources:` arrays. Never rename a raw file after it's been ingested.
- **Synthesis pages are frozen.** If you're updating one, it was actually a `concept` — move it.

## Deliberately absent (do not add back without justification)

The structure is intentionally minimal. These were considered and deferred until a specific pain shows up:

- `manifest.json` (reprocessing dedup)
- `topics.json` (concept-name conflict resolution)
- `aliases:` frontmatter field
- `id:` frontmatter field
- `wiki/index.md`, `wiki/log.md` (empty stubs pollute the Obsidian graph)
- Sub-buckets under `wiki/concepts/` etc. (folders mirror `type:` only; deeper taxonomy is earned, not designed)

If you find yourself wanting one of these, the bar is: "I have hit this specific pain at least 3 times" — not "this seems like it would be nice."

## How to do useful work here

- **Capturing a source into `raw/`:** sources are **multi-origin and human-curated** — you decide what's worth capturing (`origin: notebooklm | youtube | article | pdf | …`). Stamp the provenance frontmatter — copy `raw/_TEMPLATE.md`, don't sample a neighbor (they drift). Contract: `SCHEMA.md` § "raw/ frontmatter".
- **Ingesting a source (`raw/` → `wiki/`):** follow `INGEST.md` exactly. The procedure is the contract.
- **Writing/editing a wiki page:** check `SCHEMA.md` frontmatter before touching the page.
- **Proposing a structural change** (new type, new folder, new field): update `SCHEMA.md` first, explain the pain that justifies it, then migrate pages.
- **Browsing:** this folder is meant to be opened as an Obsidian vault. The graph view and wikilink resolution are part of the UX.
