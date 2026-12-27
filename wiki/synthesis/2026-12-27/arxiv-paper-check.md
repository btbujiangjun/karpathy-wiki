---
title: "ArXiv Paper Check — AI & CTR (2026-12-27)"
type: synthesis
created: 2026-12-27
updated: 2026-12-27
sources: [arxiv.org]
tags: [arxiv, daily-check, ai, ctr, recommendation, retrieval, ir, agents, llm, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-27)

## Scope / method

- **Check time (UTC):** 2026-12-27 ~02:20Z (per task run).
- **Strict trailing-24h target:** `2026-12-26T02:20:00Z → 2026-12-27T02:20:00Z`.
- **Categories swept (strict window):** `cs.AI`, `cs.LG`, `cs.IR`, `cs.CL`, `cs.GT`, `cs.MA`, `stat.ML`, `cs.CV` (arXiv Export API, `submittedDate` range, 100/page, desc).
- **Broader visibility probe (indexing-lag check):** same-style sweeps over `2026-12-24T00:00:00Z → 2026-12-27T02:20:00Z` across 10 categories (`cs.AI, cs.LG, cs.IR, cs.CL, cs.GT, cs.MA, stat.ML, cs.CV, cs.RO, cs.CR`).
- **CTR/ads/recsys keyword probes:** `click-through rate`, `CTR prediction`, `click prediction`, `conversion rate prediction`, `advertising ranking`, `recommendation system` (cs.IR) over `2026-12-23T00:00:00Z → 2026-12-27T02:20:00Z`.
- **Dedup:** checked sampled IDs against 13,197 existing wiki arXiv IDs (regex scan of `wiki/`); selected picks below were not present in the wiki at write time.
- **Evidence:** arXiv Atom metadata (titles/authors/abstracts/categories/timestamps) + PDF page-1 affiliation/text extraction via `pypdf` for the 10 detailed picks. No full-paper reading; metrics/claims are **author-reported** from abstracts/p1 unless noted.

## Window result (honest)

- **Strict trailing-24h (`2026-12-26 02:20Z → 2026-12-27 02:20Z`): 0 unique visible submissions** across the 8 strict sweeps (indexing lag / no API-visible entries in that exact window at query time).
- **Broader Dec-24 visibility:** 417 unique entries visible with `submittedDate` on 2026-12-24 (Dec-24 00:00Z–18:59:57Z), freshest visible `2026-12-24T18:59:57Z` (`2612.41457`). Dec-25/Dec-26/Dec-27 showed 0 visible in the probed range at query time.
- **CTR / click-through / CVR / ad-ranking / bidding / pacing:** **no dedicated CTR/CVR prediction or ad-auction/bidding paper identified** in the probed recent window. Keyword API probes returned mostly unrelated matches (math/astro/physics/medical etc.) due to broad term matching/timeouts/429 noise; manual relevance screen of returned hits found no clean CTR-prediction/ad-ranking paper. Closest search/ranking-relevant items are LLM-ranker/search-system papers below (Tencent Yuanbao ranker edit; generative recommendation), not CTR models.

## Most interesting AI / search-recsys picks (fresh Dec-24 visible, not previously in wiki)

| # | arXiv | Primary | Title | Why it matters (author-reported) |
|---|---|---|---|---|
| 1 | [2612.41450](https://arxiv.org/abs/2612.41450) | cs.CL | RSIBench: Can AI Agents Improve Their Own Harnesses? | Agent-harness self-improvement benchmark; held-out eval across 100 tasks/7 models; Claude Opus 5 +8.33 pp RSI lift, GPT-5.5 uneven/generalization gaps. |
| 2 | [2612.41435](https://arxiv.org/abs/2612.41435) | cs.AI | Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure | Multi-agent "sustained research" system with claim tree; reports closing Delaunay stretch-factor open problem (exact 1.5934986...) with interval-arithmetic-verified proofs. |
| 3 | [2612.41397](https://arxiv.org/abs/2612.41397) | cs.CR | Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses | New agent-security threat: benign-separately components across skills/memory/MCP compose into violations; CROSSCRAFT succeeds 50.8% on held-out model while evading carrier detectors. |
| 4 | [2612.41318](https://arxiv.org/abs/2612.41318) | cs.AI | A Progressively Compensated Linear Indexer for Sparse Attention | Sparse-attention indexer (PCLI/PCLI†) restores nonlinear head responses progressively; on 24 LongBench v2 contexts (GLM-5.3) cuts mean relative attention output error 0.162%→0.035% at same scoring budget. |
| 5 | [2612.41241](https://arxiv.org/abs/2612.41241) | cs.LG | DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization | PTQ framework jointly optimizing codebooks+assignments; exact subproblem solutions for affine/nonuniform scalar quantizers; gains on 1B–14B LLMs and 4-bit PixArt-Σ diffusion transformer. |
| 6 | [2612.41137](https://arxiv.org/abs/2612.41137) | cs.IR | Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation | LARS-NTB: shared sparse-codebook semantic IDs + near-tie branch balancing; improves NDCG@10 by 5.08–7.91% over strongest external baselines (autoregressive) and best mean NDCG@10 on 3 datasets (parallel). |
| 7 | [2612.40698](https://arxiv.org/abs/2612.40698) | cs.IR | The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search | Production-relevant ranker adaptation: targeted weight edit (0.158% values, 1.32B ranker) improves vertical PNR +4.90% with −0.36% general-query PNR; 87.5% lower GPU-hours than full fine-tuning; online GSB +14.4%, bad-case −18.2%. |
| 8 | [2612.40988](https://arxiv.org/abs/2612.40988) | cs.OS | REFORGE: Rethinking KV Management for Efficient Generative Recommendation Serving | Systems work for generative recommendation serving; rethinks KV management to reduce recomputation/memory overhead (serving-efficiency angle for GR). |
| 9 | [2612.40566](https://arxiv.org/abs/2612.40566) | cs.IR | Generalizable Generative Recommendation with Relationship-Aware Code Indices | GenGR: geometry-guided reindexing + neighborhood supervision/decoding for SID-based generative recommendation; aims at better generalization to unseen item transitions. |
| 10 | [2612.41454](https://arxiv.org/abs/2612.41454) | cs.RO | WAM Beats VLA on Most Tasks in a Controlled Comparison | Controlled WAM-vs-VLA robot-policy comparison; reports WAM advantage across LIBERO/RoboTwin/RoboCasa/real-world and perturbation suites (author-reported). |

## Detailed notes

### 1) RSIBench — self-improving agent harnesses (held-out)
- **Paper:** [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450) (arXiv:2612.41450, 2026-12-24T18:59:37Z, cs.CL)
- **Authors / affiliation (p1):** Yuxuan Zhang et al. (core contributors list includes UBC/Vector Institute/CIFAR AI Chair/Waterloo/CMU/Lehigh/Georgia Tech/Oxford/Manchester/UCSC/Google/Columbia/others; see PDF p1 for full author block).
- **Key contribution:** Benchmark for recursive self-improvement at the *harness* layer (model weights fixed). Agent revises an open-source Pi harness from task trajectories; accepted revisions must improve training tasks, but final evaluation is on held-out tasks across Terminal, Environment Learning, Software Engineering, and Science (100 tasks).
- **Numbers (author-reported):** Claude Opus 5 RSI lift +8.33 pp overall on held-out tasks; GPT-5.5 overall +0.55 pp, improves Science training but loses 8.33 pp on held-out Science, with uneven cross-domain transfer.
- **Why relevant:** Directly tests a concrete RSI claim with held-out generalization, not just training-task overfitting.

### 2) Ramulus — sustained multi-agent research
- **Paper:** [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435) (arXiv:2612.41435, 2026-12-24T18:57:07Z, cs.AI)
- **Authors / affiliation (p1):** Guanlin Mo†, Kangke Cheng†, Hu Ding* (University of Science and Technology of China, Hefei); † equal contribution, * corresponding.
- **Key contribution:** Multi-agent system for long-horizon research with a program-maintained tree of claims, enabling continuation across agents/campaigns. Applied to Delaunay triangulation stretch factor (open ~4 decades; prior bounds 1.5932 below / 1.5949 above).
- **Numbers (author-reported):** Proves exact stretch factor 1.5934986... via two different proof routes; numerical steps verified with interval arithmetic (per abstract/p1).
- **Why relevant:** Strong example of agentic "research closure" claim; worth skepticism until independent proof checking, but notable as an AI-for-math/research workflow artifact.

### 3) Cross-carrier composition attacks on agent harnesses
- **Paper:** [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397) (arXiv:2612.41397, 2026-12-24T18:37:23Z, cs.CR/cs.AI/cs.CL)
- **Authors / affiliation (p1):** Muchan Deng (Xi’an Jiaotong University), Xiaoyu Zhang (HKUST), Shuai Wang (HKUST), Chao Shen* (Xi’an Jiaotong University).
- **Key contribution:** Defines cross-carrier composition attacks where two components from different carriers (skills/memory/MCP tools) each pass review alone but violate security together. Introduces CROSSCRAFT automated red-teaming framework with generation memory/validation feedback.
- **Numbers (author-reported):** 50.8% success on held-out model across all three carrier pairings; both components evade state-of-the-art carrier detectors; modified components’ original-task completion drops only 2.8% absolute.
- **Why relevant:** Practical agent-security warning for pluggable ecosystems; defenses must reason across carriers, not per-component.

### 4) PCLI — cheap sparse-attention indexing
- **Paper:** [A Progressively Compensated Linear Indexer for Sparse Attention](https://arxiv.org/abs/2612.41318) (arXiv:2612.41318, 2026-12-24T17:45:53Z, cs.CV primary / AI-relevant)
- **Authors / affiliation (p1):** Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, Zhicheng Zhao (Beijing University of Posts and Telecommunications; Qingcheng.ai affiliation shown for Heng Xu on p1).
- **Key contribution:** Uses a cheap linear scan to propose candidate keys, then progressively restores nonlinear head responses on shrinking pools (PCLI† prioritizes heads with high residual variation). Targets index-head cost in sparse attention (e.g., GLM-5.3/DeepSeek-V3.2-style indexers).
- **Numbers (author-reported):** On 24 held-out LongBench v2 contexts with GLM-5.3, mean relative attention output error 0.162% → 0.035% at same estimated scoring budget as direct reranking; frozen first-head order gives 0.036%.
- **Why relevant:** Useful systems/efficiency angle for long-context sparse attention: cheap proposal + selective compensation.

### 5) DuetQ — joint codebook/assignment PTQ
- **Paper:** [DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization](https://arxiv.org/abs/2612.41241) (arXiv:2612.41241, 2026-12-24T16:45:16Z, cs.AI)
- **Authors / affiliation (p1):** Zhexuan Gu*, Zonglin Yang*, Guan Wang, Yancheng Yuan (Department of Applied Mathematics, The Hong Kong Polytechnic University; *equal contribution).
- **Key contribution:** Decouples continuous layer-wise reconstruction from discrete quantization via equivalent reformulation; jointly optimizes codebooks and assignments. Gives exact solutions for affine quantizers and nonuniform scalar codebooks; convergence/asymptotic R-linear rate established.
- **Numbers (author-reported):** Better perplexity and average zero-shot accuracy than PTQ baselines across 1B–14B LLMs; extends to diffusion transformers with superior fidelity at 4-bit weight quantization (PixArt-Σ checkpoints mentioned).
- **Why relevant:** Practical low-bit PTQ method with theoretical convergence claims; relevant to efficient LLM/image-model deployment.

### 6) LARS-NTB — shared sparse semantic IDs for generative recommendation
- **Paper:** [Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation](https://arxiv.org/abs/2612.41137) (arXiv:2612.41137, 2026-12-24T15:37:35Z, cs.IR/cs.AI)
- **Authors / affiliation (p1):** Fengshi Zhang (East China Normal University), Cong Xu (Anhui Normal University), Xiyan Ding (ECNU), Wei Zhang (ECNU).
- **Key contribution:** Separates token selection from token ordering for semantic IDs. LARS learns sparse linear combinations from a shared codebook (Lasso joint coefficient estimation); NTB reorders selected tokens to reduce prefix concentration while preserving reconstruction.
- **Numbers (author-reported):** +5.08% to +7.91% NDCG@10 over strongest external baselines in autoregressive recommendation across three datasets; highest mean NDCG@10 on each dataset in parallel recommendation.
- **Why relevant:** Generative-recsys tokenization design; shared codebook + reorderability is a concrete lever for SID collisions/prefix imbalance.

### 7) Scalpel Edit — targeted LLM-ranker weight editing (Tencent Yuanbao Search)
- **Paper:** [The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search](https://arxiv.org/abs/2612.40698) (arXiv:2612.40698, 2026-12-24T09:59:17Z, cs.IR)
- **Authors / affiliation (p1):** Ganglin Bao, Dezhi Ye* et al., Yuanbao Team, Tencent.
- **Key contribution:** Post-training weight-editing method for LLM rankers that preserves inference-time scoring form. Fits regularized least-squares on desired score margins (satisfaction grades) for target vertical queries while penalizing relative-score changes on reference/general queries.
- **Numbers (author-reported):** Vertical 1: edited 0.158% of stored values in 1.32B-parameter ranker; PNR +4.90% on random target queries, −0.36% on random general queries; estimated GPU-hours 87.5% lower than one historical full fine-tuning run. Vertical 2 (scoring-head-only): PNR +1.62% primary collection, +0.19% random general; 2-week online A/B: expert-rated GSB +14.4%, bad-case rate −18.2% relative to control.
- **Why relevant:** Closest item in this check to production search ranking/CTR-adjacent optimization; shows a constrained alternative to full fine-tuning for vertical specialization.

### 8) REFORGE — KV management for generative recommendation serving
- **Paper:** [REFORGE: Rethinking KV Management for Efficient Generative Recommendation Serving](https://arxiv.org/abs/2612.40988) (arXiv:2612.40988, 2026-12-24T13:46:23Z, cs.OS/cs.AR)
- **Authors / affiliation (p1):** Ruiyang Chen et al. (Shanghai Jiao Tong University; Huawei Technologies Co., Ltd. collaborators listed on p1).
- **Key contribution:** Addresses serving bottleneck for generative recommendation over long user interaction histories. Targets the full-recompute vs KV-retention tradeoff by rethinking KV management for NPU/serving efficiency.
- **Why relevant:** Systems-side complement to generative-recsys modeling papers; useful when GR latency/cost becomes the deployment constraint.

### 9) GenGR — relationship-aware code indices for generative recommendation
- **Paper:** [Generalizable Generative Recommendation with Relationship-Aware Code Indices](https://arxiv.org/abs/2612.40566) (arXiv:2612.40566, 2026-12-24T08:22:32Z, cs.IR)
- **Authors / affiliation (p1):** Jujia Zhao, Xinyu Lin, Suzan Verberne, Zhaochun Ren (Leiden University / National University of Singapore; per p1 block).
- **Key contribution:** Builds relationship-aware code indices via geometry-guided reindexing so nearby indices proxy embedding proximity; adds neighborhood supervision and adaptive neighborhood decoding for SID-based generative recommendation.
- **Why relevant:** Another generative-recsys semantic-ID paper (cf. LARS-NTB); focuses on local code relationships/generalization to unseen transitions.

### 10) WAM vs VLA — controlled robot policy comparison
- **Paper:** [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454) (arXiv:2612.41454, 2026-12-24T18:59:52Z, cs.RO)
- **Authors / affiliation (p1):** Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu (Peking University; Southern University of Science and Technology; National University of Singapore).
- **Key contribution:** Controlled comparison of world-action-model-style and VLA-style robot policies across standard/perturbed benchmarks and real-world tasks.
- **Numbers (author-reported, p1 figure):** Reports higher scores for W-WAM over Q-VLA on LIBERO (96.25/97.30 shown), RoboTwin, RoboCasa, real-world, LIBERO-Plus/Pro (see paper for full protocol).
- **Why relevant:** Useful empirical checkpoint in the ongoing VLA vs world-model/action-model debate; controlled setup is the main value.

## Quick CTR / ads relevance screen

- **Dedicated CTR prediction model:** none found in strict 24h (0 visible) and no clean hit in Dec-24 visible keyword probes.
- **CVR / conversion prediction:** none clean.
- **Ad auction / bidding / pacing / sponsored ranking:** none clean.
- **Closest adjacent signals:** Tencent Yuanbao Search ranker weight editing (`2612.40698`, search ranking, online GSB/bad-case metrics) and generative recommendation/serving papers (`2612.41137`, `2612.40566`, `2612.40988`) — relevant to retrieval/ranking systems but **not CTR/CVR models**.

## Notes / caveats

- This check is constrained by arXiv API visibility/indexing lag: strict trailing 24h had no API-visible entries at query time, so the report highlights freshest visible Dec-24 AI/recsys papers instead of inventing same-day coverage.
- Abstract-first triage only; no claim here should be treated as reproduced.
- Affiliations are best-effort from PDF p1 extraction; some author lists are long and abbreviated above.
- The keyword CTR probe was noisy (broad "click/rate/advertising/recommendation" matches and API timeouts/429), so absence of a CTR paper is a screened negative result, not a proof of nonexistence.
