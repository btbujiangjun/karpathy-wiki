---
title: "ArXiv Paper Check — AI & CTR (2026-12-28)"
type: synthesis
created: 2026-12-28
updated: 2026-12-28
sources: [arxiv.org]
tags: [arxiv, daily-check, ai, ctr, recommendation, retrieval, ir, agents, llm, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-28)

## Scope / method

- **Check time (UTC):** 2026-12-28 02:27:53Z.
- **Strict trailing-24h target:** `2026-12-27T02:27:53Z → 2026-12-28T02:27:53Z`.
- **Categories swept (strict window):** `cs.AI`, `cs.LG`, `cs.IR`, `cs.CL`, `cs.GT`, `cs.MA`, `stat.ML`, `cs.CV` (arXiv Export API, `submittedDate` range, desc, max 200/cat).
- **Broader visibility probe:** `2026-12-24T00:00:00Z → 2026-12-28T02:27:53Z` across `cs.AI, cs.LG, cs.IR, cs.CL, cs.GT, cs.MA, stat.ML, cs.CV, cs.RO, cs.CR`.
- **CTR/ads/recsys keyword probes (attempted):** `click-through rate`, `CTR prediction`, `conversion rate prediction`, `recommendation system` (cs.IR), `ranking model` (cs.IR) over the same Dec-24→now window.
- **Dedup:** spot-checked selected IDs against existing wiki synthesis pages; the 10 Dec-24 picks already detailed in [[synthesis/2026-12-27/arxiv-paper-check]] are not repeated.
- **Evidence:** arXiv Atom metadata (title/authors/abstract/categories/timestamp) only. No PDF/full-paper read this run; all metrics/claims are **author-reported from abstracts**.

## Window result (honest)

- **Strict trailing-24h (`2026-12-27 02:27:53Z → 2026-12-28 02:27:53Z`): 0 unique visible submissions** across the 8 strict sweeps (indexing lag / no API-visible entries in that exact window at query time).
- **Broader probe (partial):** 266 unique entries visible, all dated `2026-12-24` (freshest `2026-12-24T18:59:54Z`, `2612.41454`). `cs.AI` (173) and `cs.LG` (129) completed; `cs.IR/cs.CL/cs.CV/cs.GT/cs.MA/stat.ML/cs.RO/cs.CR` returned HTTP 429 on repeated retries, so coverage is **incomplete** for IR/CL/CV/security/robotics in this run.
- **CTR / click-through / CVR / ad-ranking / bidding / pacing:** **no clean dedicated CTR/CVR prediction or ad-auction/bidding/pacing paper confirmed**. Keyword probes for CTR/CVR/recsys/ranking were also 429-rate-limited; combined with yesterday's screened-negative result ([[synthesis/2026-12-27/arxiv-paper-check]]), there is still no visible dedicated CTR-model paper in the Dec-24→28 window, but this is a **weak negative** because the IR/category sweeps were incomplete.

## Most interesting AI picks (fresh Dec-24 visible, not repeated from 2026-12-27)

| # | arXiv | Primary | Title | Why it matters (author-reported, abstract) |
|---|---|---|---|---|
| 1 | [2612.40712](https://arxiv.org/abs/2612.40712) | cs.CV | Beyond Ranking: How Score Spacing Shapes Visual Token Pruning | Argues token-pruning score *spacing* matters, not just ranking; two plug-in modules (TPS/SMR) improve 7 visual token pruners across 4 LVLMs/6 benchmarks, with gains on a no-ranking case. |
| 2 | [2612.40984](https://arxiv.org/abs/2612.40984) | cs.AI | OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL | Unified video critic for generation/editing across six dimensions; self-evolving harness pipeline + verifiable RL; +14.5%/+6.8%/+11.2% gains on three video-editing benchmarks over Qwen3-VL-235B-A22B-Thinking. |
| 3 | [2612.40502](https://arxiv.org/abs/2612.40502) | cs.LG | The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache | Shares bottom-half cross-layer KV cache, moves tokens by direct K/V rewrites, and attends directly to cache at ~2KB/token (Flash/SDPA-compatible); 8.5B model matches Llama3.2-1B quality with 1.88x higher throughput and 49% lower KV memory. |
| 4 | [2612.41428](https://arxiv.org/abs/2612.41428) | cs.AI | MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution | Multi-objective extension of GEPA reflective prompt evolution; Pareto-aware candidate selection preserves trade-off solutions instead of scalarized collapse. |
| 5 | [2612.40763](https://arxiv.org/abs/2612.40763) | cs.AI | A$^{4}$: Tree-Based Adaptive Action Anticipation and Allocation for LLM Agent Evolution | Tree-based agent action space with anticipation/allocation; reports faster/cheaper convergence than prior agent-evolution methods on AgentBench/GAIA (numbers in paper). |
| 6 | [2612.41276](https://arxiv.org/abs/2612.41276) | cs.AI | Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It | Studies oversight allocation when audit budget is limited; identifies "audit starvation" of rare violation types and proposes fixes for coverage/fairness under constraints. |
| 7 | [2612.40324](https://arxiv.org/abs/2612.40324) | cs.LG | SIEVE: Estimate-Aware Clustering in the Query-Induced Space for Sparse Attention | Sparse-attention candidate clustering in query-induced space; estimates block relevance to reduce attention-score evaluation cost while preserving quality. |
| 8 | [2612.40671](https://arxiv.org/abs/2612.40671) | cs.AI | Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory | Self-programming agent framework with scoped procedural memory for reusable skills/programs; targets long-horizon agent capability accumulation. |
| 9 | [2612.41198](https://arxiv.org/abs/2612.41198) | cs.LG | Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints | Pure-exploration bandits with unknown linear safety constraints; gives algorithms for identifying safely optimal arms under feasibility uncertainty. |
| 10 | [2612.41057](https://arxiv.org/abs/2612.41057) | cs.LG | Nesterov Policy Optimization | Policy-optimization method importing Nesterov-style acceleration ideas into RL/policy-gradient updates (theory + empirical evaluation per abstract). |

## Quick notes

- **Closest to recsys/CTR:** none in this partial sweep. Yesterday's Dec-24 recsys/ranking-adjacent picks remain the relevant nearby items: Tencent Yuanbao ranker weight editing `2612.40698`, LARS-NTB generative rec `2612.41137`, GenGR `2612.40566`, REFORGE GR serving `2612.40988` (all already logged in [[synthesis/2026-12-27/arxiv-paper-check]]).
- **Agent/security thread continues:** cross-carrier composition attacks (`2612.41397`, yesterday) plus today's adjacent agent-audit/safety/oversight papers (`2612.41276`, `2612.40671`, `2612.40396`, `2612.40708` seen in the probe) suggest a dense Dec-24 agent-harness/security batch.
- **Efficiency thread:** sparse attention / KV / serving papers (`2612.40502`, `2612.40324`, plus yesterday's `2612.41318` PCLI and `2612.40988` REFORGE) are the clearest practical systems cluster.

## Caveats

- Strict 24h window was empty on arXiv API at check time; this is likely announcement/indexing lag, not absence of submissions.
- This run's broader probe was partially rate-limited (429) for IR/CL/CV/GT/MA/stat.ML/RO/CR, so IR/recsys/CTR coverage is incomplete.
- Abstract-only triage; no claim reproduced. Author lists/numbers are copied from abstracts and may be abbreviated.
- Do not treat the CTR negative as definitive; re-check when arXiv IR/rec categories are reachable.
