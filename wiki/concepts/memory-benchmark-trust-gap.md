---
type: concept
tags: [agent-memory, benchmarks, evaluation, temporal-reasoning, skepticism]
sources:
  - raw/2026-06-11-temporal-graphs-agent-memory.md
  - raw/2026-06-12-sycophancy-bias-memory.pdf
updated: 2026-06-12
---

Headline agent-memory benchmark scores in 2026 are impressive and **mostly untrustworthy at face value**. Infrastructure architects should treat synthetic performance as a marketing artifact until validated on their own workload.

## The standard benchmarks

- **LoCoMo** — multi-session tracking, 1,540 questions across single-hop, multi-hop, and temporal reasoning.
- **LongMemEval** — extraction, reasoning, and knowledge-updates, 500 curated questions.
- **BEAM** — performance at **1M and 10M token** scale, focused on contradiction resolution.

Reported scores cluster high and contradict each other: [[Mem0]] claims 92.5 LoCoMo / 94.4 LongMemEval / +29.6 temporal-reasoning; [[Memori]] claims 81.95% LoCoMo while asserting it *beats* Mem0 head-to-head; ConvMemory claims 47.3× lower latency than BGE-large cross-encoders. The disagreement itself is the signal.

## Why the gap exists

- **Distillation, not understanding** — many reported gains in "learned temporal windows" are **cheap cross-encoder distillations**: efficiently mimicking an expensive model rather than exploiting temporal structure. The system looks like it reasons about time; it's pattern-matched recency.
- **Answer-key errors** — synthetic benchmarks suffer gold-definition flaws where the correct answer **collapses into a trivial baseline like simple recency**, letting weak systems appear sophisticated.
- **Engineered, not emergent** — echoes the [[bitemporal-modeling]] / V142 finding that "as-of" gains come from hand-designed ranking rules.

## Where scores break down in production

- **Temporal abstraction at scale** — BEAM drops from **64.1 @ 1M tokens to 48.6 @ 10M**: current architectures fail to preserve temporal *meaning* as histories expand.
- **High-stakes transfer** — general LoCoMo/LongMemEval scores frequently **fail to translate** to legal/healthcare reliability, where a "stale" or "confidently wrong" memory is costly, and automated application-level evaluation barely exists.
- **Identity assumptions** — benchmarks assume a stable `user_id`; cross-session / multi-device identity resolution is untested and unsolved.

## Benchmarks measure recall, not harms

The standard suites reward retrieving stored content; none penalize retrieving it *when it shouldn't apply*. Bensal et al. 2026 show [[Mem0]]/[[MemOS]]/[[Zep]] amplify sycophancy and inject irrelevant preferences ([[memory-amplified-sycophancy]], [[preference-over-alignment]]) — harms invisible to LoCoMo-style scoring. Worse, the trade-off is live: prompt mitigations that modestly reduce sycophancy also *lower* LOCOMO accuracy, so a vendor optimizing for the benchmark is optimizing against the fix. High recall scores and high bias amplification are currently the same behavior measured from two sides.

## Related

- [[agent-memory-stack]] — the vendors quoting these numbers.
- [[bitemporal-modeling]] — the specific "learned temporal" claim that doesn't hold up.
- [[graph-memory-vs-vector-retrieval]] — the latency/cost figures here are self-reported.
