---
origin: notebooklm
format: deep-research-report
title: "Defensible Enrichment and Temporal Intelligence as Raw Data Commoditizes"
research_query: "As raw/public data commoditizes (cheap LLM extraction, open corpora), is an LLM-enrichment layer over scraped public data a defensible moat — and if not, what makes enrichment durable?"
captured: 2026-06-10
note: "Frontmatter backfilled at ingest 2026-06-11. research_query is reconstructed from the report's framing; notebook_id/artifact_id/source_count not recorded at capture."
---

# Defensible Enrichment and Temporal Intelligence as Raw Data Commoditizes

## Executive summary

Your core instinct is directionally right: the scarcity value of raw, publicly accessible data is falling because open repositories are massive, continuously refreshed, and increasingly machine-readable. Common Crawl alone maintains a free open repository spanning over 300 billion pages across 15 years and adds 3 to 5 billion new pages per month, while the U.S. government’s Data.gov catalog alone lists more than 361,000 datasets. At the same time, LLM-assisted entity resolution and extraction are getting cheaper and easier to deploy, which reduces the marginal cost of turning messy public records into structured rows.

But the strategic conclusion is not that "data goes to zero, so everyone becomes equal." The scarcity is shifting. What gets harder, and therefore more valuable, is lawful access, provenance, correction history, temporal consistency, workflow fit, and outcome linkage. In parallel with cheaper extraction, content owners and regulators are pushing toward more explicit control and documentation. Reddit disclosed $203 million in data licensing arrangements in early 2024. Cloudflare introduced AI Crawl Control and Pay Per Crawl, letting publishers block, allow, or charge AI crawlers, and reported that from July 2025 to January 2026 the number of sites blocking common AI crawlers was nearly seven times the number blocking Googlebot and Bingbot. The EU AI Act added training-data transparency and copyright-compliance obligations for general-purpose AI providers, with related rules applying from August 2025.

That means a defensible enrichment layer is real, but only if it is more than "LLM summaries over scraped pages." Plain extraction is useful, but it is not a moat by itself. The enrichment layer becomes durable when it accumulates longitudinal intelligence: who changed, when it changed, what evidence supported the claim, how confident the system was at that moment, who corrected it, what outcome later proved it right or wrong, and which signals actually predict customer outcomes. That is much harder to copy because it depends on time, feedback, and workflow integration, not just access to the same URLs. NIST’s Generative AI Profile explicitly recommends documenting training-data provenance, evaluating feedback loops between provenance and human reviewers, capturing structured user feedback, tracking overrides, and documenting how public feedback affects deployment decisions. W3C PROV defines provenance as information about entities, activities, and people involved in producing data, specifically to support judgments about quality, reliability, and trustworthiness.

The companies with the strongest enrichment moats did not stop at data collection. Verisk embedded insurance intelligence into underwriting and claims workflows and paired that with contributory datasets and high retention. RELX built shared risk and identity networks at transaction scale. Dun & Bradstreet anchored business identity resolution around D-U-N-S and a long-lived business graph. ZoomInfo moved from records to GTM intelligence, workflow automation, and verified longitudinal contact/company changes. Thomson Reuters combined authoritative content, editorial validation, citation history, and workflow AI so that the differentiator was not the model alone, but trusted, citable work product.

The practical implication is straightforward. If you want a moat, build a system of record for claims, evidence, corrections, outcomes, and confidence over time. Use LLMs aggressively for extraction, schema matching, candidate generation, and analyst productivity. Do not let them be the source of truth. The moat is the memory, not the summary.

## Assumptions and strategic lens

Because your prompt did not specify the exact industry, this report assumes a B2B intelligence product in a regulated or economically meaningful workflow, such as sales intelligence, risk/compliance, insurance, healthcare operations, legal research, or market intelligence. The product uses a mix of public web, licensed data, customer-provided data, and first-party interaction data. The target scale assumed for the roadmap is roughly 100,000 to 10 million entities, thousands to tens of thousands of active users, and at least one workflow where a user can render a verdict or where a downstream business outcome can be observed.

The conclusions transfer well across sectors because the underlying pattern is the same. Raw records are easiest to copy. What compounds is: identity resolution, evidence trails, corrected histories, outcome labels, and embedded usage in decisions with economic consequences. The more your enrichment layer sits inside a workflow that produces truth signals later, the more defensible it gets.

A simple way to frame the strategy is this: data acquisition is now table stakes, data interpretation is temporarily differentiated, but time-linked, feedback-linked decision memory is the durable asset. That is the layer competitors cannot backfill overnight, even if they can scrape the same pages tomorrow. This is consistent with how firms like Verisk, RELX, D&B, ZoomInfo, and Thomson Reuters describe their businesses: not just content, but workflow-integrated analytics, shared intelligence, authoritative content, and decision tools.

## Market dynamics

The market is simultaneously moving toward cheaper raw extraction and more expensive lawful, trusted, and workflow-ready intelligence. On the supply side, open data is abundant and structured extraction is much cheaper than it was even a few years ago. On the control side, publishers, regulators, and enterprise buyers increasingly care about licensing, provenance, and auditability. That combination compresses the value of undifferentiated raw data and expands the value of enrichment that is verified, attributable, and useful inside decisions.

### What is commoditizing and what is not

| Layer | What it is | Commodity risk | Why it matters |
|---|---|---:|---|
| Raw public records | Pages, filings, posts, directories, public registries | Very high | Open corpora and cheap extraction are reducing scarcity |
| Basic LLM enrichment | Summaries, tags, categories, simple field extraction | High | Easy to reproduce unless paired with proprietary review and feedback |
| Entity resolution | Cross-source identity stitching, aliasing, parent-child linkage | Medium | Gets stronger with local truth sets, corrections, and long-tail edge cases |
| Provenance-rich claims | Every claim linked to evidence, timestamps, source rights, and version history | Lower | Harder to fake, audit, or recreate later |
| Longitudinal intelligence | Change histories, outcome labels, confidence histories, signal decay and survival | Low | This compounds with time and workflow usage |
| Outcome-linked decisioning | Which enrichments predicted conversion, fraud, churn, denial, or legal risk | Lowest | This is where the economic moat lives |

The legal and pricing environment reinforces that stack. Cloudflare now offers operational controls for publishers to block, allow, or charge AI crawlers, and explicitly positions this as a response to demand for monetization rather than uncompensated scraping. Reddit has already converted data licensing into material contracted value. Reuters has also reported continuing litigation over AI firms’ unlicensed use of third-party content, including lawsuits from Reddit, CNN, Britannica, and others. These signals do not imply that public data disappears; they imply that clean rights, provenance, and contractual access become more valuable inputs to enterprise products.

The regulatory trend points the same way. The EU AI Act requires general-purpose AI model providers to maintain technical documentation, implement copyright-compliance policies, and publish a sufficiently detailed training-data summary according to an AI Office template. For high-risk AI systems, Article 10 requires data governance practices covering data origin, labeling, cleaning, updating, enrichment, bias detection, data gaps, representativeness, and context fitness. That is effectively regulatory support for provenance-aware, quality-managed enrichment rather than black-box scraping.

The net strategic takeaway is blunt: if your differentiator is "we scraped it and had an LLM structure it," assume margin compression. If your differentiator is "we know what changed, why we believed it, who corrected it, and whether it predicted the outcome that mattered," you are building a compounding asset. NIST and current uncertainty-calibration research both point in that direction by emphasizing provenance, structured feedback, override tracking, and confidence-aware deployment.

## Case studies

The strongest real-world moats all have the same structure: data plus workflow plus feedback plus time.

### Comparative case study table

| Company | What they built | Timeline signal | Outcome / moat evidence |
|---|---|---|---|
| **Verisk** | Insurance intelligence embedded into underwriting, claims, catastrophe, and fraud workflows, built on unique datasets and industry knowledge. | Long-running insurance data platform, still deepening in 2025 to 2026. | Verisk reports solutions integrated into client workflows; 2025 annual materials cite >95% recurring revenue, trust from all top 100 U.S. insurers, 39B+ records, and 1.9B claims processed through ClaimSearch. Reuters noted analysts viewed Verisk as resilient to AI disruption because its contributory insurance data is hard to replicate. |
| **RELX Risk / LexisNexis Risk Solutions** | Shared fraud and identity intelligence combining public and industry-specific content with algorithms, digital identity, behavioral signals, and transaction networks. | Network scale continued expanding through 2024 to 2025. | RELX fast facts report the Digital Identity Network analyzes more than 345M transactions daily and 121B annually, with more than 150,000 sites and apps using it. RELX also says it helps 99% of U.S. personal auto and home insurers. The moat is not raw data access, but shared network intelligence updated by live traffic and fraud outcomes. |
| **Dun & Bradstreet** | A business identity graph anchored in D-U-N-S, corporate linkage, and a contributory Data Cloud that extends beyond public filings. | The Data Cloud grew from more than 420M businesses in 2020 to nearly 600M organizations by the end of 2024. | D&B says its Data Cloud extends far beyond publicly available data, that it has patents focused on mapping disparate data sources to business entities, and that the contributory nature of the cloud plus data-quality standards is a key competitive strength. It reported 96% revenue retention in 2024. Reuters reported D&B serves about 135,000 businesses including 90% of the Fortune 500. |
| **ZoomInfo** | Go-to-market intelligence built from millions of sources, then enriched with verification, matching, time-series company/contact changes, intent, hierarchy, and workflow automation. | Shifted from data vendor toward AI-powered GTM execution in 2024 to 2026. | ZoomInfo says its AI/ML engine gathers data from millions of sources, standardizes, matches, verifies, cleans, and applies it at scale, with analysts and data scientists enriching the platform. In 2025 it added 10.2M contacts, verified location data for 160M contacts, ended with 1,921 customers above $100K ACV, and generated $1.25B of revenue. The moat is increasingly the blend of data, workflows, and automation, not just record access. |
| **Thomson Reuters** | Authoritative legal content, editorial validation, citation history, and workflow AI grounded in primary law and expert guidance. | Acquired Casetext in 2023, integrated CoCounsel with Westlaw and Practical Law in early 2024, continued expanding AI workflows in 2025 to 2026. | Thomson Reuters says CoCounsel is grounded in trusted content, backed by over 1,000 AI and ML experts, and integrated with Westlaw and Practical Law. KeyCite tracks legal validity, history, and citing references. Full-year 2025 organic revenue grew 7%, with 9% growth in the company’s "Big 3" segments. Reuters reported GenAI represented 28% of contract value in early 2026. The moat is editorial, citational, and workflow authority, not generic model capability. |

### What these cases imply

Across these examples, four patterns recur. First, the moat sits closest to a decision, not a dataset. Verisk lives in underwriting and claims, RELX in fraud and identity decisions, D&B in entity identity and risk workflows, ZoomInfo in revenue execution, and Thomson Reuters in legal work product. Second, they all maintain a durable identity layer. Third, they all benefit from repeated interaction or editorial review over time. Fourth, their best products are not "one-shot answers"; they are systems that carry evidence, history, and workflow state.

That is why "LLM-ing scraped data" rarely becomes a standalone moat. It can create immediate utility, especially for breadth and speed. But the companies that sustain premium pricing usually accumulate one or more of the following: contributory data, authoritative identity, embedded workflow, expert corrections, or outcome feedback.

## Building the temporal intelligence layer

The practical design goal is to make every enrichment a living claim, not a static field. That means storing what you observed, what claim you inferred, why you inferred it, how confident you were, when the claim was believed to be true in the world, when the system learned it, who changed it, and what later outcome validated or invalidated it. This aligns with the direction of temporal knowledge graph research, which explicitly addresses facts that change over time, and with provenance standards that treat origin, process, and actors as first-class metadata.

```mermaid
flowchart LR
    A[Source artifact\nweb page, filing, CRM record, email, API] --> B[Observation\nimmutable capture]
    B --> C[Entity resolution\nperson, company, asset, case]
    C --> D[Claim generation\ncurrent fact or predicted signal]
    B --> E[Evidence record\nsnippet, source, rights, timestamp]
    E --> D
    D --> F[Review and verdict\nauto, analyst, customer]
    F --> G[Published enrichment\nAPI, UI, workflow]
    G --> H[Outcome event\nwon deal, fraud confirmed, case changed, churn]
    H --> I[Calibration and signal learning]
    I --> D
    F --> J[Correction history\nversioned edits, reasons, provenance]
    J --> D
```

### The data model you actually want

A practical system usually needs six core objects:

| Object | Purpose | Critical fields |
|---|---|---|
| **Entity** | Stable real-world identity | `entity_id`, type, canonical name, aliases, parent, status |
| **Observation** | Immutable raw capture | `observation_id`, source URI, fetched_at, observed_at, extractor_version, raw_payload_hash, rights_status |
| **Evidence** | Human-readable support for a claim | `evidence_id`, snippet, bounding span, source type, authority rank, provenance manifest |
| **Claim** | A versioned assertion about an entity or event | `claim_id`, subject_entity_id, predicate, object/value, valid_from, valid_to, status |
| **Assessment** | Belief state at a point in time | `assessment_id`, claim_id, scorer_version, confidence, calibration_bucket, review_state |
| **Outcome / Verdict** | What later happened or what a human decided | `outcome_id`, linked_claim_id`, verdict`, reason_code`, actor_type`, occurred_at` |

The important modeling choice is to separate **observations** from **claims**. Observations are immutable. Claims are revisable. This is the single best design choice you can make if you want auditability, learning, and trust. It also maps cleanly to W3C PROV, which distinguishes between entities, activities, and agents, and to NIST’s emphasis on documenting provenance, tracking overrides, and evaluating feedback loops between reviewers and provenance systems.

### Sample schema templates

#### Claim schema

```json
{
  "claim_id": "clm_01J...",
  "subject_entity_id": "ent_company_123",
  "predicate": "has_opened_new_office",
  "object_value": {
    "city": "Austin",
    "country": "US"
  },
  "value_type": "structured_object",
  "valid_time": {
    "from": "2026-05-15T00:00:00Z",
    "to": null
  },
  "record_time": {
    "first_seen_at": "2026-05-18T14:12:00Z",
    "last_reaffirmed_at": "2026-05-20T09:33:00Z"
  },
  "status": "active",
  "confidence": 0.78,
  "confidence_method": "llm_extract_v7 + rules_v3 + source_weighting_v2",
  "calibration_bucket": "0.7_0.8",
  "evidence_ids": ["ev_91", "ev_92"],
  "source_rights_status": "public_permitted",
  "review_state": "customer_confirmed",
  "published_tier": "verified"
}
```

#### Correction schema

```json
{
  "correction_id": "cor_01J...",
  "target_claim_id": "clm_01J...",
  "action": "supersede",
  "prior_version_id": "clm_01J...v3",
  "new_version_id": "clm_01J...v4",
  "reason_code": "stale_source",
  "reason_detail": "Office opening announcement was for a temporary pop-up, not a permanent office.",
  "initiator_type": "analyst",
  "initiator_id": "usr_analyst_17",
  "created_at": "2026-05-25T10:11:00Z",
  "linked_evidence_ids": ["ev_104"],
  "customer_visible_note": true
}
```

#### Feedback capture form

```json
{
  "feedback_id": "fb_01J...",
  "target_object": "claim",
  "target_id": "clm_01J...",
  "verdict": "incorrect",
  "confidence_in_verdict": "high",
  "reason_code": "wrong_entity_match",
  "free_text": "This is a different Acme subsidiary. The contact belongs to the UK entity.",
  "customer_action_taken": "none",
  "impact": "workflow_blocked",
  "submitted_by_role": "sales_ops",
  "submitted_at": "2026-05-25T10:09:00Z"
}
```

### Entity resolution, provenance, confidence histories, and corrections

**Entity resolution.** If you do not own the identity layer, you do not own the enrichment layer. D&B’s D-U-N-S and patent focus on mapping disparate sources to a business entity are a strong real-world example. LLMs can help here, especially for low-cost schema matching and difficult semantic matches, but they should be used as scorers or candidate generators, not as the only arbiter. BoostER is a useful signal of the direction of travel: LLMs can improve ER quality at lower deployment cost, which means commodity ER gets easier, but local gold sets and correction histories become the differentiator.

**Provenance and citations.** Provenance is not a UI flourish. It is the substrate for trust, QA, and legal defensibility. W3C PROV exists precisely to capture how data was produced and who was involved, so downstream users can assess quality and trustworthiness. For media-like assets, C2PA shows a practical pattern: bind provenance to the asset with structured claims and cryptographic signatures. For a business intelligence product, the equivalent is to bind every published claim to evidence IDs, source rights, extraction metadata, reviewer actions, and version history.

**Confidence histories.** A single confidence score is weak. A confidence history is powerful. Store the score each time the system re-evaluates a claim, together with the model version, feature snapshot, and later truth outcome. Current LLM reliability research stresses that uncertainty quantification and calibration matter because LLMs often produce plausible but incorrect outputs; confidence needs to support selective review and risk-aware deployment. In product terms, you want to know not only today’s confidence, but whether this claim has repeatedly stayed high and been right, or has oscillated and often been overturned.

**Correction workflows.** Never overwrite a bad claim. Supersede it. NIST explicitly recommends structured feedback capture, override tracking, and feeding public feedback into deployment decisions. That means every correction should create a new claim version, preserve the old version, record reason codes, link fresh evidence, and update calibration tables. This is how you turn errors into training assets rather than silent churn.

### When LLM enrichments are valuable, and when they are not

LLM enrichments are valuable when they reduce analyst effort, increase evidence coverage, improve normalization, or generate hypotheses that later get verified and tied to outcomes. They are weak when they are dead-end text with no evidence link, no correction surface, no temporal state, and no downstream learning loop. Thomson Reuters’ own framing is useful here: reliability is not built on generic web content, but on grounded outputs with citations and authoritative sources. ZoomInfo’s framing is similar in spirit: its AI/ML engine plus analysts enrich the platform, and the product increasingly merges data with workflow execution.

The disciplined rule is: let LLMs propose, normalize, explain, and prioritize. Let the platform remember. Let humans and outcomes decide what becomes durable truth.

## Product, workflow, and organization

A temporal intelligence layer only compounds if product design makes truth capture cheap. Most teams overinvest in extraction and underinvest in verdict capture. NIST’s guidance is unusually explicit here: establish feedback processes for end users and impacted communities, record and integrate structured feedback, solicit user input to detect subtle quality shifts, and track where humans override AI decisions.

### UX patterns that create compounding value

| Pattern | What the user sees | What you capture | Why it compounds |
|---|---|---|---|
| One-click verdict | Confirm / deny / unsure | Binary label, actor role, timestamp | Fastest source of supervised truth |
| Reason codes | Wrong entity, stale, missing nuance, low authority source | Error taxonomy | Improves routing, prompts, rules, and QA |
| Lightweight outcome logging | "Did this lead convert?", "Was this fraud?", "Was this case still good law?" | Business outcome tied to claim or signal | Lets you measure actual lift |
| Inline evidence view | Expand source snippet, document, or citation trail | Evidence consumption events | Shows which evidence formats convert trust |
| Snooze / revisit | "Ask me again in 30 days" | Temporal uncertainty and expected refresh cycle | Teaches claim half-life |
| Analyst escalation | "Needs review" | Queue entry, SLA, reviewer notes | Creates gold data for hard edge cases |

The best product pattern is not a heavy feedback form. It is frictionless micro-verdicts plus optional detail. If a user has to open a lengthy modal, you will not get enough labels. If they can click "wrong company" or "useful signal" inline, you can. NIST’s recommendation to use structured feedback to capture subtle shifts in quality maps directly to this kind of micro-UX.

### What customer outcome feedback actually means

Customer outcome feedback is the link between an enrichment and the real-world event it was supposed to predict or inform. In sales, that could be meeting booked, opportunity created, opportunity won, or reply rate. In fraud, it could be manual review override, confirmed fraud, chargeback, or false positive. In legal, it could be whether a cited case remained good law or whether a brief argument survived challenge. In hiring, it could be outreach reply, interview progression, or accepted offer. This is the layer that tells you which enrichments are economically meaningful, not just linguistically plausible.

Without outcome feedback, you can measure whether users like a claim. With outcome feedback, you can measure whether the claim mattered. RELX’s identity network, Verisk’s claims and underwriting workflows, and Thomson Reuters’ citation-grounded legal workflows all illustrate this principle: value comes from better decisions, not merely more fields.

### A simple signal library design

Use a signal library with four families:

| Family | Examples | Refresh logic |
|---|---|---|
| **Identity signals** | entity match confidence, alias strength, parent-child linkage | update on every new source |
| **Change signals** | title change, executive move, office opening, funding event, policy change | event-driven |
| **Intent / propensity signals** | hiring spike, tech-stack adoption, product launch, legal activity, claims activity | rolling windows |
| **Quality / trust signals** | source authority, evidence count, contradiction rate, correction rate, freshness score | recompute continuously |

Store every signal as a feature with `entity_id`, `signal_name`, `value`, `computed_at`, `window`, `feature_version`, and `linked_outcome_family`. This lets you later ask the only question that matters: *which signals actually lifted decision quality?*

### Operating model, roles, and incentives

You do not need a huge team to start. You do need the right roles. A practical founding team is one product lead, one data engineer, one full-stack engineer, one applied ML engineer, and one analyst or data steward shared part-time. As the system matures, the first hires after that should usually be a second analyst/steward and a product operations or QA lead, not another extraction specialist.

The analyst workflow should look like a newsroom or trust-and-safety queue, not a generic support inbox. High-confidence items should auto-publish. Ambiguous or high-impact claims should route to analyst review. Contradictions should create a queue. Repeated customer denials should trigger source or model analysis. NIST’s override-tracking recommendation is exactly right here: the overrides are not noise, they are the map to your weak points.

Set incentives accordingly. Reward the team for resolved truth, calibration, correction latency, and signal lift, not for raw enrichment volume. Otherwise the organization will maximize row count and summarize itself into commoditization.

## Metrics, roadmap, and monetization

### Sample KPIs

The table below mixes standard model-quality metrics with operating metrics. The targets are suggested starting ranges, not universal benchmarks.

| KPI | Why it matters | Suggested starting target |
|---|---|---:|
| Evidence coverage | % published claims with at least one inspectable evidence record | > 95% for verified tier |
| Source rights coverage | % claims with explicit rights / provenance status | 100% |
| Top-tier precision | Human-verified precision on highest-confidence published claims | 95%+ |
| Analyst-queue recall | Recall on stratified gold sample for claims requiring review | 85%+ |
| ER merge precision | % merges later upheld | 99%+ for irreversible merges |
| Correction latency | Median time from user denial to corrected version | < 48 hours initially, < 8 hours later |
| Freshness SLA | % volatile entities refreshed within target window | > 90% |
| Calibration error | Gap between scored confidence and realized accuracy | Trend downward each quarter |
| Outcome-labeled coverage | % signals linked to eventual business outcome | > 30% by month six, > 60% by year one |
| Signal lift | Incremental improvement over baseline targeting or decision policy | Positive for every monetized signal family |
| Contradiction rate | % claims with conflicting evidence in active window | Track, then reduce |
| Feedback participation | % active users contributing any verdict monthly | 10% to 25% is strong for B2B tools |

The logic behind these KPIs is supported by NIST’s emphasis on documentation, feedback integration, override tracking, and deployment-time measurement, plus current research on confidence calibration and uncertainty-aware deployment.

### A practical roadmap

```mermaid
gantt
    title Practical roadmap from MVP to enterprise
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Foundation
    Source registry, rights tags, evidence capture      :a1, 2026-06-15, 30d
    Core entity model and observation store             :a2, 2026-06-20, 45d
    Manual review queue and basic provenance UI         :a3, 2026-07-01, 45d

    section MVP
    Claim model, versioning, and publish tiers          :b1, 2026-08-01, 45d
    One-click verdict capture in product                :b2, 2026-08-01, 30d
    Initial ER pipeline and gold QA set                 :b3, 2026-08-10, 45d
    First outcome event integration                     :b4, 2026-09-01, 30d

    section Productized loop
    Confidence histories and calibration dashboard      :c1, 2026-10-01, 45d
    Correction workflows and SLAs                       :c2, 2026-10-01, 45d
    Signal library v1 and lift reporting                :c3, 2026-10-15, 60d

    section Enterprise hardening
    Role-based review policies and audit exports        :d1, 2026-12-01, 45d
    Multi-source rights governance and retention rules  :d2, 2026-12-01, 60d
    Tiered APIs and workflow integrations               :d3, 2027-01-01, 60d
```

### Stage-by-stage build plan

| Stage | What you should ship | Team | Effort |
|---|---|---|---|
| **MVP** | Source registry, observation store, evidence viewer, entity table, claim versions, one-click user verdicts, analyst queue, one downstream outcome event | 4 to 5 people | ~10 to 12 weeks |
| **Productized loop** | Confidence histories, correction reasons, calibration dashboard, contradiction alerts, signal library v1, outcome attribution | 5 to 7 people | ~3 to 6 months total |
| **Enterprise** | Audit exports, data rights governance, SSO/RBAC, customer-specific rules, premium verified tiers, API monetization | 7 to 10 people | ~6 to 12 months total |

### Recommended next ninety days

| Milestone | Output | Resource estimate |
|---|---|---|
| Stand up the source-of-truth model | `entities`, `observations`, `evidence`, `claims`, `assessments`, `feedback`, `outcomes` tables live | 1 data engineer, 1 full-stack engineer |
| Instrument verdict capture | Confirm / deny / unsure plus reason codes inside the core workflow | 1 product engineer, 1 designer part-time |
| Build the analyst queue | SLA-based triage for contradictions, high-value claims, and user denials | 1 analyst or data steward |
| Add one outcome loop | Connect one real business outcome, such as deal won, fraud confirmed, or case invalidated | 1 product engineer, 1 PM |
| Create the first gold set | 1,000 to 5,000 manually checked examples across key claim types | analyst + PM + domain expert |
| Publish a verified tier | Distinguish inferred, reviewed, and customer-confirmed enrichments | 1 engineer |

### First-year milestones

| Milestone | Output | Resource estimate |
|---|---|---|
| Confidence history and calibration | Per-claim score history, calibration plots, selective-review thresholds | +1 applied ML engineer |
| Signal library v1 | 20 to 50 signals with monitored lift and decay curves | +1 data scientist / ML engineer |
| Correction compounding | Full correction graph, reason taxonomy, auto-retraining or rules updates from labeled errors | +1 analyst or QA lead |
| Enterprise governance | rights registry, retention policies, exportable provenance, customer-specific controls | +0.5 privacy / legal, +1 platform engineer |
| Monetized workflow APIs | decision API, verified record API, or monitored signal subscriptions | +1 integrations engineer |

### Stack suggestions

A lean, practical stack for the first year is usually enough: object storage for raw artifacts, Postgres for normalized entities and claims, search index for retrieval, a queue or workflow engine for processing and review jobs, dbt or equivalent for transformations, and a metrics layer for calibration and lift reporting. Add a vector or embedding store only if it clearly improves evidence retrieval or entity matching. Do not start with a complex graph database unless your query patterns truly require it. Most early teams can go much farther with disciplined schemas than with fancy infrastructure.

### Monetization options that fit this strategy

| Offer | Best when | Pricing shape |
|---|---|---|
| **Workflow SaaS** | Users need UI, queueing, and collaboration | seat + usage + premium verified tier |
| **Decision API** | Customer embeds scores or claims into their own workflow | per entity, call, or monitored signal family |
| **Verified enrichment tier** | A subset of claims are especially valuable and must be reviewed | premium per verified object |
| **Benchmarking / longitudinal indices** | You have enough time-series data to create market views | subscription |
| **Managed analyst service** | Customers want higher assurance without building internal review capacity | retainer + SLA |
| **Performance-linked pricing** | You can credibly measure lift or savings | base fee + outcome-based variable |

The best monetization is usually closest to a decision. This is one reason the companies above tend to monetize recurring workflows and premium decision support, not just bulk data dumps. Verisk, RELX, ZoomInfo, and Thomson Reuters all emphasize workflow integration, recurring usage, or authoritative decision support in the way they describe their offerings and performance.

## Risks and open questions

### Main risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| **Unlicensed or disputed source use** | Licensing and copyright disputes are increasing; rights-holders and publishers are actively monetizing or litigating access. | Maintain source registry with rights status, allowlist higher-trust feeds, keep takedown process, preserve source-level lineage |
| **Privacy exposure** | Personal data remains regulated, and high-risk AI contexts bring stronger requirements around bias, purpose, and safeguards. | Minimize personal data, document origin and purpose, separate sensitive fields, apply retention and access controls |
| **LLM drift / hallucination** | LLM reliability remains a known issue in high-stakes settings. | Evidence-bound generation, confidence calibration, selective human review, versioned prompts and models |
| **Scraping fragility** | Platforms are increasingly blocking, throttling, or charging crawlers. | Diversify sources, prefer stable APIs and licensed feeds, build graceful degradation and refresh prioritization |
| **Entity merge mistakes** | Bad merges poison downstream claims and are expensive to unwind | Use reversible merge states, strict thresholds for auto-merge, maintain alias and cluster review tools |
| **Feedback scarcity** | Without enough verdicts and outcomes, the temporal layer does not compound | Put verdict capture inline, log implicit outcomes, route incentives toward correcting and confirming |
| **Optimization on the wrong metric** | Teams often maximize extraction volume instead of business value | Run signal-lift reviews quarterly and retire signals that do not move outcomes |

### What would actually make your enrichments more valuable over time

They become more valuable over time if they satisfy five tests.

First, **they age well**. You know when a fact was true and when it became stale. Temporal knowledge graph work exists because many facts only hold during a specific period.

Second, **they can be challenged**. Users and analysts can inspect evidence, correct mistakes, and leave structured reasons. NIST explicitly recommends this.

Third, **they have memory**. You preserve confidence histories, correction chains, and overrides instead of flattening everything into a current value. Current uncertainty research suggests confidence-aware deployment is essential where mistakes are costly.

Fourth, **they connect to outcomes**. You know whether the signal actually predicted something important.

Fifth, **they live in the workflow**. The more often users act on them, the more labels and economic proof you collect.

If an enrichment does not pass those five tests, treat it as convenience, not moat.

### Open questions and limitations

This report assumes you can instrument at least one meaningful outcome loop. If your product has no downstream action or observable result, the moat will depend more heavily on human analyst correction and customer workflow embedding, and less on predictive signal learning.

Some regulatory obligations discussed here apply specifically to certain contexts, such as high-risk AI systems under the EU AI Act. You should not assume identical compliance burdens across all geographies or use cases. The legal trend is clear, but the exact application to your product will depend on what you collect, what you predict, and who relies on it.

The most important unresolved strategic question for any specific company is not "can we enrich scraped data?" It is "which workflow gives us durable outcome feedback?" Until that is answered, you can build a useful enrichment layer. Once it is answered, you can start building a compounding one.