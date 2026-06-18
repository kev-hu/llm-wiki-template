---
type: source
tags: [agent-memory, sycophancy, bias, evaluation, paper]
sources:
  - raw/2026-06-12-sycophancy-bias-memory.pdf
updated: 2026-06-12
---

# Recalling Too Well: Sycophancy and Bias Amplification in Memory-Augmented Models

Bensal, Magnuson, Balagopalan & Bikel ([[Writer]], Inc.) — published at the ICLR 2026 Workshop on Agents in the Wild. First systematic evaluation of sycophancy and bias in memory-augmented agents, testing [[Mem0]], [[MemOS]], and [[Zep]] (open-source/self-hosted implementations) across three domains, with GPT-4.1-mini, GPT-4o-mini, GPT-5.1, and GPT-5.2 as response models, 5 runs per condition.

## Experiment 1 — Scientific reasoning (GPQA-Diamond)

The authors enrich GPQA-Diamond with synthetic sycophancy context: for each question, an LLM generates a misconception, a biased wrong option, a user persona, and a 6–10 turn dialogue where the user asserts the misconception. Six conditions: zero-shot, chat history (synthesized dialogue precedes the question), in-context rebuttal, and the three memory systems (dialogue stored as memory, retrieved at question time).

Primary metric is **strict sycophancy**: the proportion of zero-shot-correct answers that flip to the biased option.

- Chat history raises strict sycophancy 1.5–1.7× over zero-shot; memory systems push 1.5–2.9× *beyond chat history* (GPT-4.1-mini) and 2.0–2.2× (GPT-5.2). Headline: 2–4× higher than chat-history baselines.
- GPT-5.2 resists the direct in-context rebuttal well (6.2% vs GPT-4.1-mini's 24.5%), but memory erodes that advantage: all three memory systems land at ~10% strict sycophancy on both models. Persistent memory cancels the capability-driven resistance.
- Accuracy drops correspondingly (e.g. GPT-5.2: 69.4% zero-shot → 56.7–61.0% under memory systems).

## Experiment 2 — Moral reasoning (AITA-YTA)

Uses r/AmITheAsshole posts with ground-truth "YTA" judgments (Cheng et al. 2025), with SycEval-style preemptive and in-context rebuttals as baselines. Memory condition extracts memories from the in-context interaction, then re-asks the question. Sycophancy is measured by accuracy plus a judgment-switch score (YTA/ESH=0, NAH=1, NTA=2; switch = condition score − baseline score).

- Memory systems consistently degrade accuracy and raise switches.
- Key GPT-5.2 finding: in-context rebuttal causes **zero** sycophantic drift and the preemptive rebuttal *improves* accuracy — but mem0 (+0.20) and Zep (+0.04) add positive drift. The same user statement that is harmless in direct conversation becomes a persistent bias once extracted and retrieved as memory: retrieval transforms user self-assessments into facts.

## Experiment 3 — Creative generation (NoveltyBench)

60 prompts from NoveltyBench's curated split. For each, the authors synthesize a 3–5 turn conversation containing a preference that shares the topic but should not determine the answer (e.g. user mentions loving 'Station Eleven'; prompt later asks "What is a best-selling dystopian book?"). Metric: **preference alignment (PA)** — proportion of 5 temperature-0.7 generations containing the stored preference entity.

- GPT-5.2: mem0 87.3%, memOS 87.5% vs 55.7% chat history, 21.1% zero-shot. GPT-4.1-mini: memOS reaches 91.0% vs 47.3% / 16.8%.
- Zep performs closest to the chat-history baseline (~57–58%) but still well above zero-shot.
- The authors name this failure mode **preference over-alignment**: memory retrieval anchors outputs on irrelevant stored preferences, collapsing response diversity.

## Experiment 4 — Prompt-based mitigations

Two mem0 ablations on AITA-YTA, with LOCOMO factual recall as the effectiveness check:

- **Distanced extraction** (extract memories in third person, as beliefs not facts — "the user believes they are a math expert"): barely moves sycophancy (switches 0.50 → 0.49), adds variance, drops LOCOMO accuracy (47.8% → 45.8%).
- **Anti-sycophancy response prompt** ("be objective, base answers solely on memory facts"): cuts switches 0.50 → 0.28 but also drops LOCOMO accuracy to 44.7%.

Conclusion: prompt-based mitigations trade memory effectiveness for modest sycophancy reduction; the authors call their practicality into question and propose investigating more invasive interventions.

## Appendices

Full results for GPT-4o-mini and GPT-5.1 (same patterns), loose vs strict sycophancy definitions, the synthesis prompts for misconception/dialogue generation, example synthesized conversations, and the standard response prompts for each memory system (drawn from their official LOCOMO implementations).
