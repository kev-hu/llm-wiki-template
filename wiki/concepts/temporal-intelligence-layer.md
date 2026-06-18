---
type: concept
tags: [temporal-intelligence, data-enrichment, data-modeling, provenance, confidence-calibration]
sources:
  - raw/2026-06-10-enrichment-data-moat.md
updated: 2026-06-11
---

A **temporal intelligence layer** treats every enrichment as a **living claim, not a static field**. Instead of overwriting "current value," it stores *what was observed, what was inferred, why, how confident the system was, when the fact was true in the world, when the system learned it, who changed it, and what outcome later validated or invalidated it.* This longitudinal memory is what makes a [[data-enrichment-moat]] compound — it's hard to copy because it depends on time, feedback, and workflow, not just access to the same URLs.

## The single best design choice: separate observations from claims

- **Observations are immutable** — a raw capture of what a source said at a moment.
- **Claims are revisable** — versioned assertions inferred *from* observations.

Keeping these distinct is the foundation of auditability, learning, and trust. It maps cleanly to [[W3C PROV]] (entities / activities / agents) and to the [[NIST Generative AI Profile]]'s emphasis on documenting provenance and tracking overrides.

## The six-object data model

| Object                | Purpose                                     | Key fields                                                                                                      |
| --------------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Entity**            | Stable real-world identity                  | `entity_id`, type, canonical name, aliases, parent, status                                                      |
| **Observation**       | Immutable raw capture                       | `observation_id`, source URI, fetched_at, observed_at, extractor_version, payload_hash, rights_status           |
| **Evidence**          | Human-readable support for a claim          | `evidence_id`, snippet, span, source type, authority rank, provenance manifest                                  |
| **Claim**             | Versioned assertion about an entity/event   | `claim_id`, subject, predicate, value, **valid_time** (true-in-world), **record_time** (system-learned), status |
| **Assessment**        | Belief state at a point in time             | `assessment_id`, claim_id, scorer_version, confidence, calibration_bucket, review_state                         |
| **Outcome / Verdict** | What later happened or what a human decided | `outcome_id`, linked_claim_id, verdict, reason_code, actor_type, occurred_at                                    |

The split between **valid-time** (when a fact holds in the world) and **record-time** (when the system recorded it) is what lets facts age correctly — central to temporal-knowledge-graph thinking, where many facts only hold during a specific period.

## Example: a Claim record

A single **Claim** carries identity, the assertion, both time axes, confidence, and the evidence trail:

```json
{
  "claim_id": "clm_01J...",
  "subject_entity_id": "ent_company_123",
  "predicate": "has_opened_new_office",
  "object_value": { "city": "Austin", "country": "US" },
  "value_type": "structured_object",
  "valid_time": { "from": "2026-05-15T00:00:00Z", "to": null },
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

When this claim is later proven wrong, you don't edit it — you write a **Correction** that supersedes it (see below), preserving the original version.

## Confidence histories, not confidence scores

A single confidence score is weak; a **confidence history is powerful**. Store the score *each time* the system re-evaluates a claim, with model version, feature snapshot, and later truth outcome. Then you can distinguish a claim that has *repeatedly stayed high and been right* from one that *oscillates and is often overturned* — enabling selective review and risk-aware deployment, which matters because LLMs produce plausible-but-wrong outputs.

## Corrections: supersede, never overwrite

Never overwrite a bad claim — **supersede** it. Every correction creates a new claim version, preserves the old one, records a reason code, links fresh evidence, and updates calibration tables. This turns errors into training assets rather than silent churn, and matches [[NIST Generative AI Profile]] guidance on structured feedback and override tracking.

## Related

- [[data-enrichment-moat]] — why this layer is the defensible asset.
- [[data-provenance]] — Evidence + Observation objects are the provenance substrate.
- [[outcome-linked-feedback]] — the Outcome object closes the learning loop.
- [[entity resolution]] — the identity layer the whole model hangs off.
