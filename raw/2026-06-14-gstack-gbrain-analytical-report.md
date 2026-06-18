---
origin: deep-research
title: "GStack and GBrain Analytical Report"
captured: 2026-06-14
format: analytical-report
research_query: "Compare GStack and GBrain as agent-system layers — architecture, retrieval/memory mechanisms, positioning vs MemGPT/GraphRAG/Generative Agents/LongMemEval, risks, and an evaluation plan"
---

# GStack and GBrain Analytical Report

## Executive summary

GStack and GBrain are best understood as two different layers of an agent system. **GStack** is an execution and interaction layer: it gives an AI coding agent a persistent, low-latency browser daemon, a large library of workflow skills, and optional remote browser pairing. **GBrain** is a persistence and reasoning layer: it turns Markdown, code, images, attachments, and external artifacts into a rebuildable knowledge substrate with search, graph traversal, synthesis, code intelligence, and remote MCP serving. In short, GStack helps an agent *do things* in a live environment, while GBrain helps an agent *remember, retrieve, relate, and synthesize* over time. citeturn12view0turn13view0turn14view1turn38view2

The most important architectural distinction is this: **GStack is stateful at the browser/session layer**, while **GBrain is stateful at the knowledge/data layer**. GStack persists cookies, tabs, logins, and browser process state through a Bun HTTP daemon that talks to Chromium over CDP, so repeated commands avoid cold starts. GBrain persists knowledge in a database-backed, Markdown-first system where Git is the system of record and the database is a derived cache, rebuilt through sync, extraction, and embedding pipelines. citeturn12view0turn21view3turn21view1

Architecturally, GBrain is the more novel memory system. Its retrieval stack combines vector search over pgvector HNSW indexes, BM25-style keyword search, reciprocal-rank fusion, source-aware ranking, graph traversal, optional reranking, and a separate `think` synthesis layer with citations and explicit gap analysis. That places it closer to a pragmatic hybrid between private-corpus RAG, knowledge-graph retrieval, and long-term assistant memory than to a pure chat-memory store. The repository also documents benchmarked gains from enabling graph traversal and extraction quality, and it integrates evaluation substrates for retrieval quality and LongMemEval-style tasks. citeturn21view0turn20view2turn37view5turn38view0turn40search5

Within the research landscape, GBrain aligns most closely with **GraphRAG** in its relational reasoning emphasis, with **MemGPT** in its concern for memory beyond context windows, and with **Generative Agents** in its interest in persistent, temporally organized memory and synthesis. But it differs from all three. Compared with MemGPT, it externalizes memory into an explicit database and retrieval stack instead of asking the LLM to manage a virtual memory hierarchy itself. Compared with GraphRAG, it relies more on cheap Markdown-native edge extraction and operational database primitives than on heavyweight LLM-driven graph construction. Compared with Generative Agents, it is much more of an engineering platform than a cognitive simulation architecture. citeturn41search0turn40search0turn40search1turn20view2turn21view3

The combined stack is powerful for autonomous coding, research, company memory, and long-running agent workflows, but it also carries real complexity. The biggest risks are operational and security-related: GStack increases browser attack surface and handles highly sensitive browser state; GBrain centralizes knowledge, auth, and background-job surfaces in one relational core; local PGLite has a hard single-writer constraint; and several optional features send retrieved context to external model or reranker providers. Those are manageable, but they are not incidental. citeturn12view0turn21view2turn20view2turn39view0

## Project overview

### What GStack is

GStack is a Bun-based toolkit that packages a fast persistent browser plus workflow skills for Claude Code style agents. Its `package.json` exposes compiled binaries such as `browse` and `make-pdf`, and its architecture document states the core design plainly: the hard part is the browser daemon, while most of the workflow layer is Markdown skill logic. The project chooses Bun primarily for compiled binaries, native SQLite access, native TypeScript support, and a built-in HTTP server. citeturn13view0turn12view0

The persistent-browser design is the defining mechanism. GStack runs a long-lived Chromium instance and a localhost HTTP server. The CLI reads a local state file, posts commands to the daemon, and the daemon drives Chromium over CDP. The repository argues that this avoids repeated 2 to 5 second cold starts and preserves cookies, tabs, and logged-in state; it cites roughly 3 seconds on first start and roughly 100 to 200 milliseconds for subsequent commands. citeturn12view0

GStack is not itself a memory architecture in the same sense as GBrain. Its memory is mostly *operational*: browser state, session files, local `.gstack` artifacts, skill telemetry, session metadata, and optional artifact synchronization into GBrain. The repository’s `setup-gbrain` and `sync-gbrain` skills make that integration explicit. citeturn27view0turn27view1

### What GBrain is

GBrain is presented in its README as a “brain layer” that sits above raw search. It is designed to produce retrieved pages, synthesized answers, graph traversals, and explicit notes about what the memory system does not know yet. The README frames two major differentiators: an answer-oriented synthesis layer and a self-wiring knowledge graph built as pages are written. citeturn14view1turn38view2

Conceptually, GBrain has two orthogonal organizational axes. A **brain** is a whole database, either PGLite, self-hosted Postgres, or Supabase. A **source** is a named content repository inside a brain, with every `pages` row carrying a `source_id`. That is a crucial design choice because it separates physical deployment concerns from logical tenancy and content scoping. citeturn21view1

The official system-of-record contract is unusually important. GBrain treats the Git repository of Markdown and frontmatter as canonical, while Postgres or PGLite functions as a derived cache for retrieval, graph materialization, embeddings, and other accelerators. The docs explicitly say the database is rebuilt from the repo rather than backed up as a primary artifact. citeturn21view3

### How they fit together

The integration model is now first-class in GStack. `setup-gbrain` installs or connects a GBrain instance, supports local PGLite, Supabase, or remote MCP, and can also create a “split-engine” shape where local code intelligence stays local while memory and artifacts live in a remote brain. `sync-gbrain` then orchestrates three stages, code, memory, and brain-sync, using native GBrain code surfaces rather than a generic Markdown import path. citeturn28view0turn28view4turn28view5turn28view9

The practical effect is that GStack becomes the operational shell around the agent, while GBrain becomes the durable context plane. That makes the pair much more coherent than two separate repos might suggest: GStack captures interaction and work products, and GBrain turns them into searchable, scoped, persistent memory. citeturn27view0turn27view1turn14view1

### High-level comparison

| Dimension | GStack | GBrain |
|---|---|---|
| Primary role | Agent execution and browser interaction layer | Persistent memory, retrieval, synthesis, code intelligence |
| Statefulness | Browser sessions, tabs, cookies, work artifacts | Pages, chunks, links, timelines, files, auth state, jobs |
| Core transport | Local CLI to Bun HTTP daemon to Chromium CDP | Local CLI, stdio MCP, HTTP MCP |
| Storage model | Session files and local artifacts, optional sync | Git-first source of record plus DB-derived cache |
| Main differentiator | Persistent sub-second browser automation | Hybrid retrieval plus graph plus synthesis plus source scoping |
| Integration point | `setup-gbrain`, `sync-gbrain`, trust-policy wiring | Receives code, memory, artifacts, and serves them back via MCP |

This comparison is synthesized from the GStack architecture file, the GStack GBrain integration skills, the GBrain README, the brains-and-sources architecture doc, and the Git-as-system-of-record contract. citeturn12view0turn27view0turn27view1turn14view1turn21view1turn21view3

## Architectures and data flows

The following diagram is a synthesis of GStack’s `ARCHITECTURE.md`, package metadata, and the GStack skills that configure and sync GBrain. citeturn12view0turn13view0turn27view0turn27view1

```mermaid
flowchart TD
    A[User or coding agent] --> B[gstack CLI]
    B --> C[Local state file]
    B --> D[Bun HTTP daemon]
    D --> E[Chromium via CDP]
    D --> F[Skill system]
    F --> G[Local .gstack artifacts]
    F --> H[setup-gbrain]
    F --> I[sync-gbrain]

    H --> J[Local GBrain]
    H --> K[Remote GBrain MCP]
    I --> L[Code stage]
    I --> M[Memory stage]
    I --> N[Brain-sync stage]

    L --> J
    M --> J
    N --> K

    K --> O[Shared or personal brain]
    J --> P[Local code brain]
```

### GStack internal architecture

At its core, GStack has a compiled CLI binary, a Bun HTTP server, and a long-lived headless Chromium process. The server writes an atomic `.gstack/browse.json` state file containing `pid`, `port`, `token`, `startedAt`, and `binaryVersion`. The CLI uses that file plus a health check to reuse or restart the daemon. Ports are chosen randomly in a broad range to avoid multi-workspace collisions, and binary version mismatches trigger auto-restart to avoid stale-daemon bugs. citeturn12view0

The security design is stronger than a typical local developer tool. The server binds to `127.0.0.1` by default. For remote paired-agent operation, the repo documents a dual-listener design: one localhost listener retains the full privileged surface, while a second tunnel-only listener exposes only `/connect`, restricted `/command`, and `/sidebar-chat`. That is a meaningful design choice because it uses port separation, not header inference, as the security boundary. citeturn12view0

GStack also hardens two particularly sensitive paths. First, browser cookie import is read-only against copied browser databases, with decryption happening in-process and values not written back to disk or logs. Second, the sidebar agent includes layered prompt-injection defenses, including content security filters, a bundled local classifier, a transcript-level classifier, and a canary token mechanism that blocks if the system prompt appears to leak. citeturn12view0

The GStack to GBrain bootstrap path is operationally explicit. The setup skill supports local PGLite, Supabase-backed brains, or remote MCP registration. In the remote MCP path it tears down any prior registration and re-registers `gbrain` under Claude’s MCP configuration. The skill also introduces endpoint-specific trust policies so GStack knows whether a given brain is personal or shared, which in turn controls automatic artifact pushes and calibration-take writes. citeturn28view0turn28view3turn28view2

### GBrain internal architecture

The next diagram is synthesized from the GBrain README, the retrieval architecture document, the system-of-record contract, the brains-and-sources model, and `src/schema.sql`. citeturn14view1turn21view0turn21view1turn21view3turn34view0turn34view4turn35view0turn36view0

```mermaid
flowchart TD
    A[Git repos, Markdown, code, images, transcripts, files] --> B[gbrain sync or import]
    B --> C[Parse frontmatter and body]
    C --> D[Build pages and timeline]
    C --> E[Chunk content]
    C --> F[Extract links and aliases]
    E --> G[Embeddings]
    D --> H[pages]
    E --> I[content_chunks]
    F --> J[links]
    D --> K[timeline_entries]
    B --> L[files, raw_data, page_versions]
    H --> M[Search layer]
    I --> M
    J --> M
    K --> M
    M --> N[Keyword search]
    M --> O[Vector search]
    M --> P[Graph traversal]
    N --> Q[RRF fusion]
    O --> Q
    P --> R[Graph augment]
    Q --> S[Boosts, exact match, alias, reranker]
    R --> S
    S --> T[gbrain search]
    S --> U[gbrain think]
    U --> V[Synthesized answer with citations and gap analysis]
```

The physical schema is much richer than a simple notes index. `sources` anchor multi-repo tenancy. `pages` hold logical content units with `source_id`, `page_kind`, title, `compiled_truth`, `timeline`, `frontmatter`, deletion markers, salience-related fields, effective-date fields, link extraction freshness, contextual retrieval mode, and a per-page generation counter. `content_chunks` store vector embeddings, token counts, chunk text, code symbol metadata, chunk-grain search vectors, and multimodal embeddings. `links`, `tags`, `raw_data`, `timeline_entries`, `page_versions`, `files`, token/auth tables, subagent runtime tables, cycle locks, and evaluation tables complete the picture. citeturn34view0turn34view1turn34view2turn34view4turn35view0turn35view1turn36view0turn36view1turn36view3

Several design choices matter here. The database is not treated as canonical. Instead, GBrain treats Git-tracked Markdown as the source of truth and rebuilds the database from sync plus extraction. That lowers disaster-recovery complexity, improves auditability, and makes multi-machine synchronization mostly a Git problem. It also means that derived artifacts such as embeddings or graph edges are disposable and re-creatable. citeturn21view3

The repo also separates *which database* from *which repository inside the database*. A single brain can contain many sources, and remote auth can be scoped to one source or a federated read set. That is a much more robust multi-tenant mental model than path-prefix filtering alone, and it shows up in both docs and schema. citeturn21view1turn35view1

### Integration data flow

The integration path between the two repos is more sophisticated than “tool A calls tool B.” The `sync-gbrain` skill explicitly runs code import, memory ingestion, and optional brain-sync as separate stages. In split-engine mode, code stays on a local per-machine brain, while remote artifacts and transcript memories still flow to the remote brain. The skill also updates `CLAUDE.md` guidance so the agent itself can preferentially route search and context operations into GBrain once the capability is installed and verified. citeturn28view5turn28view6turn28view7turn28view8

That separation is a strong architectural choice. It means the highest-churn, most machine-specific knowledge, code indexes by worktree, can remain local, while higher-value, lower-frequency institutional memory can be shared remotely. This is one of the best parts of the GStack plus GBrain combination. citeturn28view4turn21view5

## Core mechanisms and APIs

### GStack mechanisms and selected API surface

The browser surface revolves around a CLI posting browser commands to a localhost daemon. GStack documents `/health`, `/command`, `/command/batch`, `/cookie-picker`, `/inspector/*`, `/activity/stream`, `/sse-session`, `/pair`, `/token`, and optional tunnel-specific `/connect` and `/sidebar-chat`. Authentication uses a bearer token stored in the local state file, and SSE uses a separate short-lived view-only cookie because `EventSource` cannot send bearer headers directly. citeturn12view0

A short summary of the GStack surface is useful:

| Surface | Purpose | Security posture |
|---|---|---|
| `/command` | Browser-driving command execution | Bearer auth |
| `/health` | Local bootstrap and liveness | Local only, special handling |
| `/cookie-picker` | Cookie import UI and APIs | Local only |
| `/activity/stream`, `/inspector/events` | Event streams | View-only cookie or bearer |
| `/connect` | Tunnel pairing ceremony | Public but rate-limited on tunnel listener |
| `/pair`, `/token`, `/tunnel/start` | Privileged tunnel and token control | Local root-only |

This table is drawn from the endpoint matrix in GStack’s architecture doc. citeturn12view0

Operationally, the GStack browser subsystem is optimized for *latency amortization*. The browser is expensive to start but cheap to reuse, and the design is explicitly built around repeated tool-calling in agent loops. That makes sense for browser-heavy QA, bug reproduction, and authenticated workflows, where preserving login state and open tabs is often more important than maximizing single-command throughput. citeturn12view0

### GBrain retrieval, synthesis, and algorithmic stack

GBrain’s most important algorithmic contribution is its **retrieval cathedral**, not any single retrieval arm. Official docs describe a four-part foundation: vector search using HNSW on pgvector, BM25 lexical search, reciprocal-rank fusion, and knowledge-graph traversal. The same docs argue that each part addresses a different failure mode and that the graph is the largest load-bearing gain, not a marginal enhancement. citeturn21view0turn20view2

The full `query` path is richer than the simplified four-stage explanation. The retrieval architecture doc describes the pipeline as: deterministic intent classification, optional multi-query expansion, hybrid search across vector, keyword, and relation-aware paths, source-aware reranking, RRF fusion, graph augmentation, optional cross-encoder reranking, token-budget enforcement, and final deduplication. The same doc explains that expansion is opt-in and uses a Haiku-class model, while reranking uses ZeroEntropy `zerank-2` in the default balanced bundle and adds about 150 ms p50 latency. citeturn20view2

The repository also documents specific retrieval fixes that matter in practice. A key one is **per-page max-pooling** in vector search, implemented through a shared `buildBestPerPagePoolCte`, so a page is surfaced on its strongest chunk rather than being penalized by weaker sibling chunks. Another is the addition of stage-attributed score components such as `base_score`, `backlink_boost`, `salience_boost`, `recency_boost`, `exact_match_boost`, graph-related boosts, and `reranker_delta`, which power `gbrain search --explain`. citeturn20view1turn37view0turn37view1turn37view5

Source-aware ranking is another strong design choice. The key-files index says ranking factors are applied in SQL so curated sources such as `originals/`, `concepts/`, and `writing/` outrank bulk or noisier sources such as `/chat/`, `daily/`, or media imports, and hard excludes like `test/`, `archive/`, `attachments/`, and `.raw/` are filtered at retrieval time rather than only after ranking. That is a pragmatic answer to the “everything semantically similar is treated equally” problem that hurts many private-corpus RAG systems. citeturn31view3turn37view8

The `search` and `think` split is also important. The README states that `search` is the raw retrieval path, while `think` runs retrieval plus synthesis with citations and explicit gap analysis. Related key-file entries show that `think` also has specialized intent handling for temporal and knowledge-update questions through shared trajectory formatting and entity extraction, and that the repo includes LongMemEval-oriented harnesses around these paths. citeturn38view2turn38view0turn40search5

### Graph-building and write-time mechanisms

GBrain’s graph is intentionally cheaper and more deterministic than many LLM-generated knowledge graphs. The retrieval architecture doc says `put_page` runs entity-reference extraction on Markdown links, Obsidian-style wikilinks, and a typed-link blockquote convention, then inserts edges via a single SQL batch with zero LLM calls. It also adds heuristic relation typing such as `attended`, `works_at`, `invested_in`, `founded`, and `advises` from local sentence context. citeturn20view2

The schema shows that graph storage itself is fairly nuanced. `links` distinguish `link_source`, `link_kind`, `resolution_type`, and `origin_page_id`, which lets the system keep Markdown-derived, frontmatter-derived, auto-mentioned, and manual edges separate. The uniqueness constraint includes provenance so a manual edge and a frontmatter-managed edge can coexist without destroying each other’s reconciliation semantics. citeturn35view0

This is a sensible engineering compromise. It is less semantically ambitious than a full LLM-generated ontology, but it is much cheaper, more reproducible, easier to diff, and easier to keep aligned with Git as the source of truth. It also fits the repository’s overall bias toward fail-closed operational invariants rather than purely model-mediated inference. citeturn20view2turn19view0

### Data model, jobs, and remote APIs

GBrain’s data model is broad enough to support three distinct workloads at once: note and document retrieval, code-intelligence retrieval, and durable subagent/job execution. The schema contains code-aware chunk metadata, `code_edges_chunk` and `code_edges_symbol` tables for caller/callee relationships, OAuth and access-token tables for remote MCP, and a Postgres-native `minion_jobs` system with inboxes, attachments, durable assistant messages, and tool execution ledgers. The docs explicitly describe Minion Jobs as inspired by BullMQ. citeturn34view4turn35view1turn36view0turn36view1

The remote API story is split between stdio MCP and HTTP MCP. Thin-client docs explain that `gbrain init --mcp-only` installs a remote client that routes operations over MCP before opening any local engine, fixing earlier “silent empty result” behavior from accidental local PGLite access. The security doc says the hardened built-in HTTP server is the recommended remote path, uses access tokens rather than open registration, defaults to loopback binding, and requires Postgres rather than PGLite. citeturn21view4turn39view0

From an API-design perspective, GBrain is not just “a search tool.” It is an **operation catalog** over a knowledge substrate. The docs and key-files index show read and write operations spanning page CRUD, search, query, think, graph traversals, code symbol lookups, file operations, token auth, and remote client identity. That contract-first operation style is one reason the system can support local CLI, stdio MCP, and HTTP MCP without rewriting the whole logic stack. citeturn19view0turn21view4

## Comparison to literature and related systems

### Positioning within memory-architecture literature

A concise way to place GBrain is this: it is **not** primarily a context-window extension mechanism, and it is **not** primarily a reflection planner. It is a **persistent external memory substrate** that combines database indexing, hybrid retrieval, graph reasoning, and answer synthesis. That gives it partial overlap with several memory-system traditions, but it does not fit cleanly into only one. citeturn21view0turn21view3turn38view2

**MemGPT** proposes an operating-system-inspired memory hierarchy in which the LLM itself manages movement between limited context and larger external memory. That is a different philosophy. GBrain keeps memory management mostly outside the model, in explicit databases, graphs, retrieval policies, and background pipelines. In practice, GBrain is more operationally deterministic and easier to audit, while MemGPT is closer to a learned or policy-driven memory manager. citeturn41search0turn41search15turn21view3

**Generative Agents** emphasize a memory stream plus reflection and planning components that create believable long-horizon behavior in agents. GBrain overlaps with that work in treating memory as persistent and retrievable, and in distinguishing more than one type of retrieval need, such as temporal questions and knowledge updates. But it is much less centered on simulation or reflective summaries as first-class behavioral primitives. Its “dream” and cycle machinery is closer to maintenance and consolidation than to the social-behavior architecture of Generative Agents. citeturn40search1turn40search4turn38view0turn36view2

**GraphRAG** is the nearest research analogue. Microsoft’s GraphRAG constructs knowledge graphs from corpora and uses the graph plus summaries at query time for better reasoning over private data, especially on relational and global questions. GBrain reaches toward the same problem class, but with a much more ops-first implementation: Markdown-native typed links, per-page graphs, source-aware SQL ranking, and optional synthesis rather than the more overtly graph-first summarization pipeline that GraphRAG emphasizes. citeturn40search0turn40search3turn40search6turn40search12turn20view2

**LongMemEval** is less a design than an evaluation frame, but it matters here because the GBrain repository explicitly includes LongMemEval-oriented harnesses and trajectory formatting for temporal and knowledge-update answers. That is a strong sign that the maintainers are thinking about memory as a benchmarkable capability, not only as a developer convenience. citeturn40search5turn38view0

**LightMem** is a newer memory system inspired by a sensory short-term long-term memory split, with offline consolidation intended to reduce online token and runtime costs. GBrain has some analogous tendencies, especially its separation between cheap search, richer synthesis, and offline cycles such as extraction and recomputation, but it does not expose the same explicit staged memory abstraction. It remains more database-centric and corpus-centric than cognition-centric. citeturn41search1turn41search19turn21view3

### Comparison table

| System | Core memory idea | Closest overlap with GBrain | Biggest difference from GBrain |
|---|---|---|---|
| MemGPT | LLM-managed virtual memory across tiers | Persistent memory beyond fixed context | Memory policy is inside or near the model, not primarily in DB retrieval |
| Generative Agents | Memory stream, reflection, planning | Persistent memory plus temporal reasoning | Simulation and reflection are first-class, while GBrain is more retrieval-centric |
| GraphRAG | Graph-centered retrieval and summarization over private corpora | Relational reasoning over private data | GBrain is more Markdown-native, operational, and source-scoped |
| LightMem | Efficient staged memory with offline consolidation | Concern for efficient long-term memory | GBrain is a data platform, not an explicit sensory-to-LTM cognitive model |
| Zep | Graph/context memory for production agents | Enterprise graph memory and governed retrieval | GBrain is Git-first and developer-repo-native rather than a pure managed context platform |

This table synthesizes primary papers and official project materials alongside GBrain’s own design docs. citeturn41search0turn40search1turn40search0turn41search1turn41search11turn20view2turn21view3

### Where GStack sits in that literature

GStack is mostly outside the classic memory-architecture literature. It is closer to persistent browser automation, agent tooling, and local orchestration. Its most relevant comparison points are not MemGPT or GraphRAG directly, but systems that try to expose durable stateful environments to agents, such as browser-driving copilots, remote paired agents, or workflow-skill frameworks. The reason GStack matters in a memory report is that it creates the *capture surface* through which memory-worthy interaction data is generated and then handed to GBrain. citeturn12view0turn27view0turn27view1

## Strengths, risks, and likely bottlenecks

### Strengths

GBrain’s strongest design decision is making Git and Markdown the canonical plane while treating the database as disposable infrastructure. That gives the system unusually strong recoverability, auditability, and portability for a memory system. Many memory tools have better demos than recovery stories; GBrain’s recovery story is actually one of its best architectural choices. citeturn21view3

Its second major strength is the retrieval stack. The combination of keyword, vector, reciprocal-rank fusion, graph traversal, per-page max-pool, source-aware ranking, and optional reranking is much more mature than the typical “embedding search plus top-k prompt stuffing” pattern. The repo’s own docs and benchmarks strongly suggest that this layered approach is addressing real miss classes, not just adding knobs for their own sake. citeturn20view2turn37view5

Its third strength is the unified schema across Markdown, code, attachments, auth, jobs, and evaluation capture. That makes GBrain a real substrate rather than a thin plugin. The same core can back note retrieval, code-symbol lookup, multi-source company memory, and durable subagent workflows. citeturn34view4turn35view1turn36view0turn36view3

GStack’s strongest feature is different: its persistent browser daemon turns browser use from a repeatedly cold, brittle tool call into a stable agent environment. For real QA and bug reproduction, that is a very practical win, and the repo’s security hardening around the tunnel split is more thoughtful than a naive “open a port and hope” implementation. citeturn12view0

### Limitations

The obvious downside of both repos, especially together, is **complexity**. GBrain has enough moving parts to feel like a small platform: source scoping, sync, extraction, embeddings, retrieval, jobs, auth, thin-client routing, code-intel, eval capture, and multiple deployment topologies. GStack adds a browser daemon, tunnel security, skills, and integration glue on top. That breadth is powerful, but it increases maintenance burden, debugging surface, and onboarding cost. citeturn21view5turn19view0turn12view0

GBrain’s graph extraction approach is cleverly cheap, but it is also limited. Regex- and convention-based edge extraction is fast and reproducible, but it depends heavily on disciplined page-writing conventions and will miss relations that are only implicit in prose. That is a deliberate trade-off, not a flaw, but it limits graph completeness compared with more expensive information-extraction pipelines. citeturn20view2

PGLite is a clear scalability boundary. The docs plainly say that on a PGLite brain, `gbrain serve` should be stopped before a large sync because PGLite is single-writer and serve plus sync contend on the same data directory. That makes local-first use attractive, but it also means “local single-machine always-on shared memory” has a hard ceiling. citeturn21view2

The retrieval stack is powerful, but it is also heuristic-heavy. Source-boost maps, intent classifiers, max-pool behavior, graph augment, exact-match boosts, reranker stages, and mode bundles all embed policy into the retrieval substrate. That can work extremely well on the maintainer’s corpora while still proving brittle or requiring retuning on very different datasets. citeturn20view2turn37view8

### Security and privacy concerns

GStack handles very sensitive browser state, so its risk profile is real. The repo documents careful local-only binding, bearer auth, in-memory cookie decryption, and a dual-listener tunnel architecture, which are all positives. At the same time, it explicitly calls out an unresolved Windows issue in which a Chrome launch path using a remote-debugging TCP port can let a same-user local process exfiltrate decrypted v20 cookies, and it proposes moving to `--remote-debugging-pipe` as the fix direction. citeturn12view0

The GStack to remote-GBrain registration path has a quieter but important issue: the `setup-gbrain` skill notes that `claude mcp add --header "Authorization: Bearer ..."` exposes the bearer briefly on process argv, visible to `ps` for a short window, after which the token rests in a local JSON config file restricted to mode 0600. That is probably acceptable for many developer setups, but it is not ideal, and it should be treated as a real exposure rather than a purely theoretical one. citeturn28view3

GBrain’s biggest published security warning is also clear: do not enable open OAuth client registration on a remote MCP deployment. The security doc explains that doing so can let an attacker register a client, mint a token, and access brain data. The recommended posture is to use `gbrain serve --http` with manually issued access tokens or pre-registered clients, loopback binding by default, and scoped auth tables in the database. citeturn39view0

Privacy is also a model-provider issue, not just a transport issue. GBrain’s retrieval docs state that multi-query expansion can use a Haiku-class model and reranking can use an external ZeroEntropy service. `think` also calls an LLM client. That means private context may leave the local machine unless operators intentionally keep those providers local or disable those paths. This is not unique to GBrain, but it is central to risk assessment. citeturn20view2turn38view0

A final privacy concern is the Git-first choice itself. The system-of-record docs make clear that the canonical knowledge artifact is the repo, and GStack’s integration docs warn that if transcripts or artifacts are synced into a brain repo, deleting a page later does not rewrite Git history. That is excellent for recoverability and terrible for “right to forget” style expectations unless operators are disciplined about what gets committed. citeturn21view3turn28view2

### Scalability and performance bottlenecks

The biggest GStack bottleneck is still Chromium. The repo says Bun is chosen for packaging and operational simplicity more than raw speed, and explicitly notes that Chromium, not the CLI or Bun server, dominates latency. So the daemon architecture solves repeated startup cost, but it does not make browser automation itself cheap. citeturn12view0

For GBrain, the main bottlenecks vary by topology. On local PGLite, contention and single-writer limits dominate. On Postgres, likely hot spots are large ingest waves, embedding throughput, reranker and expansion calls, and the fact that retrieval, auth, evaluations, and background jobs all share one relational substrate. The repository mitigates some of this with direct-session execution on hot lock paths, explicit stale-embedding handling, and timeout-bounded query embedding, but the shared-core architecture can still centralize contention under heavy mixed workloads. The contention claim here is partly an inference from the schema breadth and engine docs, not an independently reproduced benchmark. citeturn31view6turn19view0turn36view0turn36view3

The practical performance guidance in the repos matches that intuition. GStack’s `sync-gbrain` skill describes default incremental sync as very fast in steady state, while full code reindexing on a large repository can take tens of minutes. GBrain’s reranker is helpful but not free, and PGLite serve and sync should not be expected to coexist smoothly during large writes. citeturn28view8turn20view2turn21view2

### Practical use cases

| Use case | Why GStack matters | Why GBrain matters |
|---|---|---|
| Browser QA and bug reproduction | Persistent authenticated browser, event streams, low-latency repeated calls | Stores bug context, findings, and artifact traces over time |
| Long-running coding assistants | Workflow skills and browser execution | Code search, code refs, cross-worktree memory, retrieved institutional context |
| Personal knowledge system | Captures artifacts and transcripts from work | Git-backed brain, search, think, graph traversal, gap analysis |
| Company memory | Operational shell for agents | Source-scoped multi-tenant memory, shared institutional retrieval |
| Remote agent setups | Tunnel/pair-agent support | HTTP MCP, thin clients, scoped auth, remote serving |

This use-case matrix synthesizes the two repos’ official docs and integration skills. citeturn12view0turn21view5turn21view4turn27view0turn27view1

## Roadmap and evaluation plan

### Recommended changes

The recommendations below are prioritized by expected impact on correctness, safety, and operational fit.

| Priority | Recommendation | Why it matters | Effort | Risk |
|---|---|---|---|---|
| Highest | Add explicit provenance confidence and extractor versioning to `links` | Makes graph quality measurable and debuggable | Medium | Low |
| Highest | Add provider-policy controls at source or brain level for expansion, rerank, and think | Prevents accidental external disclosure of sensitive corpora | Medium | Medium |
| High | Introduce a serialized local writer service for PGLite deployments | Reduces serve-sync contention and makes local always-on brains more usable | High | Medium |
| High | Split hot retrieval paths from job, eval, and audit workloads on larger Postgres installs | Reduces lock and pool contention | High | Medium |
| High | Extend `think` with per-claim evidence diagnostics and unsupported-claim flags | Improves trust and eval quality beyond plain citations | Medium | Low |
| Medium | Replace brief argv token exposure in GStack MCP registration with a non-argv handoff | Shrinks local token leakage window | Medium | Medium |
| Medium | Add stronger red-team and property tests for source scoping and federated reads | Validates the company-brain isolation story | Medium | Low |
| Medium | Add an optional richer relation-extraction mode for selected sources | Improves graph completeness where cheap regex edges are insufficient | High | Medium |
| Medium | Move Windows cookie import to `--remote-debugging-pipe` | Closes a documented local exfiltration path | High | Medium |

These recommendations are derived from the current architecture, schema, security docs, and integration behavior. citeturn35view0turn39view0turn21view2turn36view0turn38view2turn28view3turn12view0

### Concrete implementation suggestions

For graph quality, I would add explicit provenance fields rather than keeping graph confidence implicit. At the database layer, something like the following would make edge-quality experiments possible without destabilizing current semantics:

```sql
ALTER TABLE links
  ADD COLUMN IF NOT EXISTS extractor_version TEXT,
  ADD COLUMN IF NOT EXISTS confidence REAL,
  ADD COLUMN IF NOT EXISTS evidence_spans JSONB DEFAULT '[]'::jsonb;

CREATE INDEX IF NOT EXISTS idx_links_extractor_version
  ON links(extractor_version);

CREATE INDEX IF NOT EXISTS idx_links_confidence
  ON links(confidence);
```

Then wire `extractEntityRefs` and any richer extractor to stamp these fields, while leaving `link_source` as the coarse provenance category. This preserves the current reconciliation model and makes precision-recall analysis possible. The suggestion is motivated by the current `links` schema and the repo’s reliance on zero-LLM extraction plus provenance tags. citeturn35view0turn20view2

For privacy, I would add a source-level provider policy checked in the AI gateway path, not only in CLI config. A simple shape would be a `providers` policy blob stored in `sources.config` or a separate table, with hard refusal in `gateway.chat`, `gateway.rerank`, and expansion calls when a source is marked `local_only`. That would close the gap between “this corpus is sensitive” and “the operator happened to disable the feature globally.” The need follows directly from the current external-provider use described in retrieval docs and the source-based organizational model. citeturn20view2turn21view1

For PGLite, I would prefer a single writer service over ad hoc user discipline. The minimum viable design is a lightweight local daemon that owns the PGLite connection and serializes write operations through an in-process queue, while read requests either route through it or hit snapshots. That is more work than the current docs recommend, but it fits the repos’ overall preference for daemons where startup cost or concurrency matters. The motivation is the explicit serve-sync contention documented for PGLite. citeturn21view2turn12view0

For GStack MCP registration, the current repo already acknowledges argv exposure. The right fix is not a shell trick. It is a change in the integration contract so the receiving tool can accept secrets through stdin, environment indirection, or a protected file descriptor, and never through argv. Even if this requires upstream CLI support, it is worth prioritizing because the exposure is in a standard process-observation channel. citeturn28view3

### Suggested benchmarks and protocols

A serious evaluation plan should separate retrieval quality, answer quality, security, and system performance.

| Area | Metrics | Protocol |
|---|---|---|
| Retrieval | Hit@1, Hit@5, MRR, nDCG@5, Recall@k, Precision@k | Run ablations: keyword-only, vector-only, hybrid, hybrid+graph, hybrid+graph+reranker |
| Memory QA | Answer accuracy, citation precision, unsupported-claim rate, abstention quality | Use LongMemEval-style tasks plus real internal corpora |
| Graph quality | Edge precision, edge recall, path answer accuracy | Compare regex graph, richer extraction, and no-graph baselines |
| Code intelligence | Def/ref precision, caller/callee precision and recall | Compare against static-analysis truth on representative repos |
| Security | Source-leak rate, token misuse success rate, privilege-escalation rate | Property tests and adversarial integration tests |
| Performance | Cold-start latency, warm latency, sync throughput, embed throughput, p50/p95 query latency | Measure by topology: PGLite, Postgres, thin-client, split-engine |

The GBrain repo already contains retrieval eval hooks, eval-capture substrates, LongMemEval-oriented harness pieces, and code-intelligence readiness checks, so the recommended plan is an extension of the current direction rather than a total reset. citeturn38view0turn36view3turn37view5turn31view2

A good **retrieval ablation ladder** for GBrain is:

1. BM25 only  
2. Vector only  
3. BM25 + vector + RRF  
4. Add per-page max-pool  
5. Add source-aware ranking  
6. Add graph traversal  
7. Add post-fusion boosts  
8. Add reranker  
9. Compare `search` vs `think` downstream answer quality

This protocol directly matches the repo’s documented stack and would make it much easier to distinguish “graph actually helps” from “graph correlates with other improvements.” citeturn20view2turn37view5turn37view8

A good **GStack protocol** is simpler: run a repeated authenticated browser task under two conditions, cold browser per command and persistent daemon reuse, and measure total task time, login repetition, failed state carryover, and p50/p95 command latency. Then repeat with pair-agent tunneling enabled and measure latency plus rejected-path logging on intentionally disallowed endpoints. That would validate the main reason GStack exists. citeturn12view0

A good **combined-stack protocol** is to compare four topologies on the same workflows: local PGLite only, local Postgres, remote thin-client only, and split-engine. Use one browser QA scenario, one repo-scale code-intel scenario, and one long-memory question-answering scenario. Measure not only quality and latency, but also operational friction such as sync blocking, recovery after crash, and token or trust-policy setup overhead. The current repos already document these deployment shapes clearly enough to support that comparison. citeturn21view5turn21view4turn28view4

## Open questions and limitations

This report is grounded mainly in the repos’ architecture documents, selected source and schema files, README material, security docs, and the official papers or project pages cited above. I did **not** perform a full line-by-line audit of every TypeScript module in either repository, so details such as the complete HTTP route inventory for GBrain, the exact current operation count, and all internal fallback behaviors should be treated as *high-confidence but not exhaustive*. citeturn19view0turn24view0turn25view1

Some performance and quality claims in the repositories are maintainer-reported rather than independently reproduced here. Examples include GStack’s warm-latency numbers and GBrain’s graph-related retrieval gains and reranker reshuffle statistics. They are useful and plausible, but they still deserve independent reruns on outside corpora and workloads. citeturn12view0turn20view2

A final open question is whether GBrain’s current balance, cheap write-time graph extraction plus optional provider-backed synthesis and reranking, is the right long-term trade-off as corpora get larger and more heterogeneous. The current design is compelling precisely because it is cheaper and more operationally disciplined than many research systems. But if used as a company brain at much larger scale, relation extraction quality, access-control assurance, and mixed-workload database isolation may become the areas that most need a second architectural wave. citeturn20view2turn39view0turn36view0