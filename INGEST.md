# Ingest

How to turn a file in `raw/` into wiki pages. This is the only defined operation right now.

## Before ingesting

**Name the raw file well.** Its path becomes the immutable source ID, cited verbatim by every wiki page that draws from it. See [SCHEMA.md#naming](SCHEMA.md#naming).

Prefer: `raw/<yyyy-mm-dd>-<slug>.md` (date is when the source was captured or generated; flat — no channel folders).

When author matters, include it: `raw/<yyyy-mm-dd>-<author>-<topic>.md`.

Examples:
- `raw/2026-05-21-karpathy-llm-wiki.md` ✓
- `raw/2026-05-21-notebooklm-scripting-frameworks-playbook.md` ✓
- `raw/video-1.md` ✗ (no date, no topic — won't survive a year)

## Procedure

Given a raw file at `raw/<yyyy-mm-dd>-<slug>.md`:

### 1. Read it fully
Don't skim. The ingester is the only step that sees the full source — everything downstream depends on the summary being faithful.

### 2. Create the source page
At `wiki/sources/<slug>.md`:

```yaml
---
type: source
tags: [...]
sources:
  - raw/<yyyy-mm-dd>-<slug>.md
source_url: https://...   # if applicable
updated: 2026-05-21
---
```

Body: a faithful summary of what the source actually says. No opinions, no merging with other knowledge. The job of a source page is to be a trustworthy compressed read of the original.

### 3. Identify durable concepts
Usually 2–6 per source. For each concept:

**If `wiki/concepts/<concept-slug>.md` already exists:**
- Read it in full.
- Merge new claims into the existing page (don't append a new section per source — integrate).
- Append the raw filepath to `sources:`.
- Bump `updated:`.

**If new:**
- Create `wiki/concepts/<concept-slug>.md` with `type: concept`.
- Write the *durable* claim, not the source's specific phrasing. The page should still make sense 6 months from now without the source's framing.
- Cite the raw filepath in `sources:`.

### 4. Use `[[wikilinks]]` freely
For people, tools, products, related concepts. Leave them unresolved — they'll appear in Obsidian's graph and earn dedicated pages when relevant. See [SCHEMA.md#links](SCHEMA.md#links).

### 5. Do NOT
- Create `synthesis` pages from ingest — those are human-authored.
- Rename existing wiki files — use `superseded_by:` instead.
- Rename the raw file after ingesting — its path is already cited.
- Drop the source page even if it feels redundant with the concept pages — it's the audit trail.

## What this skips intentionally

| Skipped | Why | When to revisit |
|---|---|---|
| `manifest.json` (reprocessing tracker) | No pain yet | When you've accidentally re-ingested the same source |
| Automated dedup detection | Relies on ingester reading existing concepts | When duplicate concepts appear under different slugs |
| Lint pass | Premature | When drift across pages is visible |
| Query operation | Manual grep+read is fine for <50 pages | When manual querying gets repetitive |
