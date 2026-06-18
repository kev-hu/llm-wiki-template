---
type: source
tags: [ai-native, agents, agent-autonomy, skills, context-engineering, ai-services, startup-ideas]
sources:
  - raw/2026-06-09-greg-isenberg-become-ai-native.md
updated: 2026-06-11
source_url: https://www.youtube.com/watch?v=LztPaNmcWGU
---

A [[Greg Isenberg]] podcast episode (~57 min) with guest **[[Theo Taba]]**, co-founder of agency **[[LCA]]**, billed as a "become AI native in under 60 minutes" masterclass. Theo advises large companies on becoming AI-native; the episode walks his system, then demos two live workflows, then riffs on AI-services startup ideas.

## What it says

**Definition of an AI-native org** (three bullets): *people manage agents, agents can read and write to the company, and the company gets smarter over time.* Just using ChatGPT doesn't make you AI-native — "like having a website and calling yourself a tech company." The system has three layers — **people, agents, context** — and it produces **speed** (build anything in minutes) and **signal** (hear from the market fast), which feed back to make the system smarter — that loop is the **moat**. Frames it with Demis Hassabis's line: *"running 100 miles an hour in the wrong direction is worse than standing still"* — speed must serve customer signal. → [[ai-native-org]]

**People.** No AI-native org without AI-native people. The role of a person shifts: pre-AI, most effort went to the *middle* (execution), with small *bookends* (strategy at the start, review at the end). AI "eats the middle," freeing people to deploy judgment/taste at the bookends — "the bookends some might say *are* the work." The reframe: **everyone is a manager now**, responsible for setting agents up for success (cites Andy Grove — a manager is judged by their team's output). → [[ai-eats-the-middle]]

**Agents.** "Agents are models using tools in a loop" (cites Barry Zhang, Anthropic): give them an environment, tools, and goals. Three maturity levels: (1) chatting with ChatGPT/Claude; (2) agents running but you babysit ("approve, approve, approve"); (3) **agent autonomy** — runs for days/weeks like a trusted new hire. For autonomy an agent needs four things: **clear goal, skills, tools, context.** Analogy: dropped into a new company on day one with a fuzzy goal, no skills/tools/context, you'd fail — people get impatient with models for the same reason. **Evals** = visibility into an agent's output (what it did, how, scored vs. a desired output); the quality bar/SOP folds into a skill or context. → [[agent-autonomy]]

**Skills & skill chains.** Skills are **markdown files** (playbooks); a **skill chain** is a "macro skill" that fires skills sequentially (skill 1 → calls skill 2 → calls skill 3). LCA keeps a shared **skills library**. Metaphor: Neo uploading kung fu in The Matrix. Skill chains push agents toward autonomy vs. "managing on hard mode" treating every agent as an ultra-junior. → [[skill-chains]]

**Demo 1 — proposal skill chain.** Normally fires on a trigger (an RFP detected in a meeting transcript or inbox); triggered manually here for a fake "Spotify" prospect. Three skills: build a proposal microsite → a copy skill (sounds like him, not AI) → a QA skill (no overpromising, nothing not pulled from transcripts/data). Deploys a live link and pings Slack in ~5 min. Notably bakes in real remembered details from past-call notes stored in a GitHub "brain" (a vinyl/record-store line Maya said months ago; a marathon mile-8 reference) — "little moments of connection" a human would forget. Personalized proposals have driven millions in revenue; speed-to-close matters ("strike while the iron is hot").

**Demo 2 — prototype + test skill chain.** Voice-prompts a "daily blitz" 3-song retention feature for Spotify; built in Claude in minutes, in-brand, music playing live. Then a 5-skill test chain: hypothesis → build-prototype → usability-test → feedback-synthesis → V2. The prototype self-administers a research interview, collects signal, and one click synthesizes lessons + a plan for V2 buildable in the same session. **Speed impact:** proposal 3 days → minutes; functional prototype 1–2 weeks → minutes (including feedback + V2).

**Context / the "brain."** The foundational layer: make the company **agent-readable** ("20/20 vision" for agents). A brain is just folders of markdown files (with READMEs) that agents search, retrieve from, and write back to. Pipeline: **capture** (an hourly routine/cron pulls Slack, meetings, email, Linear into an inbox) → **curate** (a "librarian" cleans, files, decides what to ignore, flags triggers) → **store** (the memory layer) → **execute** (agents do work) → **signal** (customer/market reactions flow back). Human-in-the-loop gates what flows back so bad output doesn't poison capture. "Traces"/"exhaust" (decisions made along the way) are valuable to recapture. Mentions Glean / Notion AI as enterprise black-box alternatives. → [[agent-readable-context]]

**Bootstrapping context (if you're not a 55-person AI agency):** use the world's existing work — **[[Mobbin]]** (now has an MCP) for app design systems/flows; build a skill around a brand (e.g. Spotify), plug in the MCP, generate in minutes. Find which MCP exists for your output, scrape ideas, give the agent a clear goal + whatever context you have.

**Startup ideas (AI services).** Greg's **ACP framework** — audience, community, product (community ↔ product connection raises odds of success). Theo: AI-services is one of the hottest markets; **niche down** on three vectors — *industry × function × company size* (restaurants hot/fragmented; don't go so small there's no budget). Prioritize **niche + high-frequency** workflows first (easy to demo/sell), then expand to general, then high-value-but-low-frequency. Get extremely good at the target workflow. Closing CTA: free 15-min consults for companies doing >$10M/yr.
