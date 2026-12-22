---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-22)
type: synthesis
created: 2026-12-22
updated: 2026-12-22
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, reasoning, scaling, inference-optimization, agents, agent-rl, agent-security, recommendation, sequential-recommendation, generative-retrieval, retrieval, ranking, advertising, auctions, mechanism-design, agentic-commerce, sequential-modeling, time-series, state-space, games, chess, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-22)

**24 featured papers, all new to the wiki** — the lane is now led by the **2026-12-19 wave** (55 submissions, every one new-to-wiki) plus the single **2026-12-20** item and the strongest **2026-12-18 leftovers** (418 new-to-wiki records not already absorbed by the 2026-12-21 reports).

**Visibility note up front:** the arXiv Export API was queried on **2026-12-22 ~02:10Z** (category sweeps: `cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.MA`, `cs.GT`; 300 entries each, `submittedDate` descending → **1,590 unique**). The **2026-12-19 wave is now visible in full** (55 submissions, all new-to-wiki), the **2026-12-20** batch contributes **1** record (`2612.31368`, `2026-12-20T11:42:11Z`, the freshest timestamp in the harvest), and **418 Dec-18 records remain new-to-wiki** after yesterday's reports. **Nothing dated 2026-12-21 is API-visible yet** (announcement/indexing lag — the query ran at 02:10Z, before the day's mailing; this is a visibility limit, **not** evidence of zero submissions). The 2026-12-21 siblings already covered the Dec-18 wave heavily (LLM4Bid, ReqSteer, CRISP, KNIT, TRIM, FIRE, GMAtari, etc.), which is why this report anchors on Dec-19/20 and treats Dec-18 as a fill-in pool.

| Lane | Papers | Sections |
|------|--------|----------|
| LLMs, reasoning & model internals | 5 | §1.1–§1.5 |
| Agents: RL, tooling & security | 4 | §2.1–§2.4 |
| Recommendation, retrieval & ranking | 5 | §3.1–§3.5 |
| Advertising, auctions & marketplaces | 4 | §4.1–§4.4 |
| Sequential modeling & time series | 4 | §5.1–§5.4 |
| Games & game AI | 2 | §6.1–§6.2 |

Four honest notes up front:

- **CTR: still zero dedicated papers (16th consecutive dry report).** A keyword sweep over the 1,098 new-to-wiki records for `click-through` / `click through` / `click prediction` / `conversion rate` / `cost-per-click` / `CPC` / `ad auction` / `pacing` returned **0 hits**. (A naive `CTR` substring match returns 48 records, but every one of them is a false positive inside words like *electron*, *spectral* or *spectrum* — verified on title+abstract.) The newest in-wiki CTR-related papers remain AIRA `2612.19625` (12 Dec), `2612.05056` (3 Dec), CURE `2612.04785` (3 Dec) and DNA `2611.25659` (19 Nov).
- **Advertising: one support-side deployment, plus auction/marketplace theory — no ad-ranking, CTR-model, auto-bidding or pacing paper.** **Remembering What Still Holds** (§4.1, `2612.30884`, Tencent) is a deployed versioned long-term memory system for *advertiser support* (a CS/CL paper, not an auction paper). The mechanism-design lane is filled by **near-optimal menus** (§4.2, `2612.30903`), **AI negotiators on eBay** (§4.3, `2612.31168`) and **graded delegation for agentic commerce** (§4.4, `2612.31368`). No paper in the new-to-wiki pool proposes an ad auction, a CTR/conversion model, a bidding agent or a budget pacing algorithm.
- **Sequential recommendation finally has a dedicated paper again.** **Scaling Sequential Recommendation to Large Catalogs** (§3.1, `2612.31943`, Amazon) is a sequential-recommender *training* paper (pool-and-resample importance-weighted negatives) on two public e-commerce catalogs; it is the only `sequential recommendation` hit in the whole new-to-wiki pool. The remaining rec/IR lane is generative retrieval (**DiffROS**, §3.2), policy-controlled vector search (§3.3), a recommendation-agent benchmark (**MosaicRec**, §3.4) and explainable recommendation (**SPA**, §3.5).
- **Games: two solid papers, both about evaluation/auditing rather than game-playing RL.** **Adversarial endgame chess positions** (§6.1, Purdue, KDD 2027) audits engine oracle errors with tablebases; **THIRD-ARC** (§6.2) diagnoses perception bottlenecks of LLM agents in ARC-AGI-3-style interactive games with unknown rules. One-liners add a Civilization VI policy-learning paper (`2612.30046`), an adversarial-agent conflict simulator (`2612.31562`) and convergence theory for regret matching in potential games (`2612.30801`).

## Summary table

| # | Lane | Paper | Institution | One-line |
|---|------|-------|-------------|----------|
| 1 | 1.1 | Identify Then Generate (ITG) | Hefei University of Technology; Institute of Dataspace, Hefei Comprehensive National Science Center | Curriculum RL teaching the LLM to identify useful preference units before generating; Preference Utility Gain signal; SOTA across LaMP personalization tasks (AAAI 2027) |
| 2 | 1.2 | Think Smarter, Focus Wisely (ARCA) | East China Normal University; Shanghai Jiao Tong University; Tongji University | Phase-structured reasoning with adaptive cognitive allocation and a Borda-aggregated direction selector; wins on accuracy or cost across six benchmarks |
| 3 | 1.3 | Where to Recompute (RAVEC) | Nankai University; NExT Research Centre, National University of Singapore; Stanford University; Technical University of Munich; The Chinese University of Hong Kong | Learns the post-selection repair/damage of each prefix intervention from randomized same-parent rollouts; +1.34 pts over PB-SMC at equal ops, −20.8%/−25.4% compute on MATH-500/LiveCodeBench at matched accuracy |
| 4 | 1.4 | Easy Scaling with Batched Transformers | Meta AI | Several narrow transformer lanes with separate weights mixed by a learned doubly stochastic matrix; lane count is a second scaling axis; pre-registered 4.5B loss forecast within 1.3 milli-nats at 2.4% of target compute |
| 5 | 1.5 | Assay | Trinity College Dublin | "Agents propose, code disposes": gate-guarded unsupervised evolutionary optimization of vLLM kernels/engine; 16,366 tok/s (1.92×) on Qwen3.5-4B / RTX 5090, loss +0.002 nats, MMLU/GSM8K within 0.25 pts (interim campaign) |
| 6 | 2.1 | Reinforcement Learning for AI Agents with Frozen LLMs | Societe Generale Global Solution Centre; Nielsen Media India; Friedrich-Alexander-Universität Erlangen-Nürnberg; RV College of Engineering | Book-chapter review of RL over *external* agent components (prompts, memory, retrieval, routing, tool policies, orchestration) instead of updating black-box weights |
| 7 | 2.2 | AgentCore RL Toolkit (ART) | AWS AgentCore (Amazon) | Open-source agentic RL on isolated serverless microVM sessions with a shared rollout gateway and token-level trajectory capture; 11.6–78.8% relative gains across six applications |
| 8 | 2.3 | Prompt Injection That Survives Recovery in LLM Agents | Not printed on PDF p.1 (author list only) | Recovery-aware prompt injection: scheduled effects, re-infection carriers, hijacked remediation; snapshot restore still leaves harm in 24–34% of successful attacks; persistence audit 47%→38% (AAAI 2027 workshop) |
| 9 | 2.4 | Don't Let the Agent Peek | Adobe; Independent Researcher | Plan-locked statistical guard for LLM agents that decide A/B tests; 630 simulated experiments; trap false-ships 45–100% → 0–0.6%, frontier true-ships 47–49% → 92–98%; three pre-registered criteria missed |
| 10 | 3.1 | Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives | Amazon | Pool-and-resample training with importance-resampled negatives + rank-band proposal; OTTO/MegaMarket Recall@20 +18%/+32% over tuned gBCE, +4–5% over full softmax at <¼ training time |
| 11 | 3.2 | Diffusion Generative Retrieval of Ordered Slates (DiffROS) | Meta | Transposes diffusion from identifier levels to a full-slate canvas with a slot per position; recovers more targets than an autoregressive slate decoder at constant 3–12 forward passes vs 300 |
| 12 | 3.3 | Query exposure and ranking fidelity in policy-controlled vector search | Unaffiliated (Moscow, Russia) | Lower bound on peak directional query load from query directions and minimum blocks visited; 75 replay combinations; 15.85% of visits retained vs 81.9–92.2% of the peak; clustering keeps more IDs and a higher peak in 61 cases |
| 13 | 3.4 | MosaicRec | Harvard University; University of Illinois at Urbana-Champaign; Rutgers University; TikTok Inc. | Benchmark that separates specification grounding from set construction in recommendation agents, with solver-certified feasible specifications and counterexample search for spec safety (ICLR 2027) |
| 14 | 3.5 | SPA | University of Science and Technology of China; Nanjing University of Aeronautics and Astronautics; State Key Laboratory of Cognitive Intelligence | Structured preference factors + factor-conditioned scorer + Shapley attribution, conditioned into an LLM for joint recommendation and decision-aligned explanations |
| 15 | 4.1 | Remembering What Still Holds | Tencent | Versioned long-term memory for advertiser support: keeps superseded records searchable and linked to successors; stale-as-current replies 11.4%→2.3%, satisfactory 64.2%→72.8%, read p50 38 ms / p95 92 ms |
| 16 | 4.2 | Computing Near-Optimal Auctions with Linear-Size Menus | Not printed on PDF p.1 (author list only) | Linear-size menu suffices for every fixed relative loss with one additive buyer; menu size (1−ε+o(1))m and polynomial-time construction, answering Babaioff–Gonczarowski–Nisan Open Problem 1.6 |
| 17 | 4.3 | AI Negotiators on eBay: Market Data versus General Intelligence | UC Berkeley; Yale University; eBay Inc. | Fine-tunes a market clone from millions of eBay Best Offers, then trains a 4B RL negotiator; it beats frontier LLMs and humans as a seller through market knowledge (firm opening, later concessions) |
| 18 | 4.4 | A Graded Delegation Architecture for Agentic Commerce | Not printed on PDF p.1 (author list only) | Three observable delegation axes (decision, execution, exception authority) + six canonical profiles; policy layer binds the human principal via delayed governance channel; token/log/injection-auditable level claims |
| 19 | 5.1 | Belief-Aware Decision Transformers for Geosteering | Not printed on PDF p.1 (author list only) | Decision Transformers on RL+particle-filter trajectories for drilling; 20-step context best, auxiliary boundary-distance prediction helps, belief correction fixes steering without retraining; top-quartile human reservoir contact in simulation |
| 20 | 5.2 | Beyond DeepLOB | Wells Fargo (New York) | PVSLOB / VGLOB / SAL architectures for LOB mid-price prediction; FI-2010 Macro-F1 92.41 vs 89.18 at the 100-event horizon |
| 21 | 5.3 | Native Sparse DeltaNet (NSD) | Not printed on PDF p.1 (author list only) | Recurrent memory in 4 KiB hardware-aligned pages with shared within-page update direction and block-sparse WY training; RULER 20.9%→53.0% at 64K, 10.56 GiB at 10M tokens, 5.9× faster training, up to −85% GPU memory |
| 22 | 5.4 | VQ-LLMTS | Meituan | Residual vector quantization temporal codes added to an LLM vocabulary; M4 weighted OWA 0.8685 (no future text) / 0.8485 with predicted context; TOTEM baseline still stronger overall (author-reported) |
| 23 | 6.1 | Discovery of Adversarial Endgame Chess Positions | Purdue University | Tablebase-grounded audit of chess-engine errors: adversarial positions form dense local clusters (13–46× base rate); AS-LE finds 1.65–4.1× more; fine-tuning on discoveries cuts attack rate 16–26% with no playing-strength loss (KDD 2027) |
| 24 | 6.2 | THIRD-ARC | Third Intelligence, Inc.; The University of Osaka; Hokkaido University; Aichi Sangyo University; SOKENDAI; The University of Tokyo | Evaluates LLM-agent perception via action-selection reports in ARC-AGI-3 interactive games with unknown rules; an LLM judge labels omissions/misdescriptions; resuming with a correction message raises level attainment for Qwen3.8-Max and Opus5 |

## Method

- **Source:** arXiv Export API (`export.arxiv.org/api/query`) fetched **2026-12-22 ~02:10Z** into the pre-authorized session temp directory. Category sweeps sorted by `submittedDate` descending: `cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.MA`, `cs.GT` (300 entries each) → **1,590 unique** base IDs. Coverage: `cs.AI` and `cs.MA` reach 2026-12-20; `cs.CL`, `cs.GT`, `cs.IR`, `cs.LG` reach 2026-12-19.
- **Visibility / window:** freshest API-visible timestamp **`2026-12-20T11:42:11Z`** (`2612.31368`, Graded Delegation for Agentic Commerce). **Dec-19 batch: 55 submissions, 55 new-to-wiki. Dec-20 batch: 1 submission, 1 new-to-wiki. Dec-18: 492 visible, 418 still new-to-wiki** (the other 74 were absorbed by the 2026-12-21 reports). **Dec-21: 0 visible** — announcement/indexing lag at the 02:10Z query time, not a claim of zero submissions. Total new-to-wiki in the harvest: **1,098**.
- **Selection:** **24 papers** = 17 from Dec-19/20 (16 Dec-19 + 1 Dec-20) + 7 strongest Dec-18 wiki-absent leftovers across the requested lanes (LLMs: `2612.31065`, `2612.30824`, `2612.31170`; agents: `2612.31743`; rec/IR: `2612.31581`, `2612.31020`, `2612.30909`; ads: `2612.30884`, `2612.30903`; sequential: `2612.31148`, `2612.30355`, `2612.30433`; games: `2612.31237`, `2612.30616`).
- **Dedupe:** base ID (`YYMM.NNNNN`) checked against the whole `wiki/` tree (**12,581 distinct arXiv IDs** extracted from `wiki/**/*.md`); **0 of the 24 featured IDs appear anywhere in the wiki** before this report. One-liner IDs (§7) were checked the same way. No same-day (2026-12-22) sibling report existed on disk at write time.
- **Affiliations:** extracted from **PDF page 1** of each featured paper via PyMuPDF (`fitz`), downloaded to the approved temp directory; recorded as printed (laboratory/company names where the PDF prints them). Five papers print **no affiliation** on page 1 and are recorded as "Not printed on PDF p.1 (author list only)": `2612.31782`, `2612.30903`, `2612.31368`, `2612.31710`, `2612.30355`. No affiliation was inferred from email domains.
- **Abstracts** are quoted verbatim from the Export API (whitespace normalized, LaTeX preserved as returned). **All metrics are author-reported**; no experiments were re-run.
- **Temporary files:** feeds, JSON caches, scripts and PDFs were kept only under `/var/folders/.../T/opencode/arxiv-2026-12-22/` and deleted after use; **no `raw/` changes**, no files written outside the wiki and the pre-authorized temp directory.

---

## §1 LLMs, Reasoning & Model Internals

### 1.1 Identify Then Generate: Curriculum Reinforcement Learning with Preference Utility Gain for Personalized Text Generation

**Authors:** Hao Liu, Min Hou, Le Wu, Yuxin Liao, Yangyang Dong, Han Wu, Qiuyu Li
**Institution:** Hefei University of Technology; Institute of Dataspace, Hefei Comprehensive National Science Center
**arXiv:** [2612.31934](https://arxiv.org/abs/2612.31934) · cs.CL · 2026-12-19 · Accepted at AAAI-27. 9 pages, 5 figures

> Personalized text generation requires large language models (LLMs) to produce responses that reflect individual users' preferences, which are typically inferred from their historical interactions. Prevailing approaches retrieve records that are semantically relevant to the query and condition generation on them, implicitly assuming that relevance implies usefulness. However, our empirical analysis reveals that this assumption often does not hold: records that closely match the query may contribute little to, or even degrade, the generated response, while less similar ones can be highly informative. Moreover, usefulness is not additive, as records that are individually helpful may become redundant or even conflicting when combined. These phenomena highlight the need to learn preference identification from generation quality, rather than delegating it to similarity matching. To this end, we propose Identify-Then-Generate (ITG), a curriculum reinforcement learning framework that teaches the LLM itself to identify useful preferences before generating. ITG organizes user history into coherent preference units and introduces Preference Utility Gain, which measures how much a combination of units moves the response toward what the user expects. Guided by this signal, ITG first learns to identify useful preferences and then learns to generate conditioned on them. Extensive experiments on the LaMP benchmark show that ITG consistently achieves state-of-the-art performance across diverse personalization tasks.

**Key innovations**
- **Relevance ≠ usefulness:** empirical analysis shows query-similar history records can hurt generation, and useful records are non-additive (individually helpful units can become redundant or conflicting when combined).
- **Identify-Then-Generate (ITG):** a curriculum RL framework that teaches the LLM to identify useful preference units *before* generating, instead of delegating preference selection to similarity matching.
- **Preference Utility Gain:** reward signal measuring how much a combination of preference units moves the response toward what the user expects.
- **Reported results:** state-of-the-art across LaMP personalization tasks (AAAI-27).

### 1.2 Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning

**Authors:** Haosheng Chen, Yun Hua, Xiangfeng Xu, Wenhao Li, Xiangfeng Wang
**Institution:** East China Normal University; Shanghai Jiao Tong University; Tongji University
**arXiv:** [2612.31065](https://arxiv.org/abs/2612.31065) · cs.AI · 2026-12-18

> Encouraging longer chains of thought is a common design practice for improving LLM reasoning. However, recent studies show that thinking more can backfire. In response, prior studies have typically employed augmented reasoning strategies to enhance performance. While these approaches often improve reasoning robustness and yield higher accuracy, they may also generate excessively long chains, which introduce redundant checks, demand disproportionate reasoning effort, and ultimately lead to inefficient consumption of cognitive resources. This paper introduces Adaptive Reasoning via Cognitive Allocation (ARCA), a structured reasoning framework that adaptively allocates cognitive resources across reasoning phases based on their reasoning state, thereby mitigating the efficiency-accuracy trade-off. The core idea of ARCA is to structure the reasoning procedure into classified phases, while grounding the process and suppressing incoherent drift. Within each phase, ARCA generates candidate directions and employs a Borda-Aggregated selector to identify the most promising ones, while steering inference along phase-aware directions and pruning redundant exploration. Through the dynamic allocation of cognitive resources, the proposed ARCA framework can achieve a balance between accuracy and efficiency. Across six reasoning benchmarks, ARCA consistently outperforms strong baselines, either in terms of enhanced accuracy or reduced reasoning cost.

**Key innovations**
- **"Thinking more can backfire":** targets the efficiency–accuracy trade-off of augmented reasoning strategies that produce excessively long chains and redundant checks.
- **Phase-structured reasoning:** splits the reasoning procedure into classified phases, grounds the process and suppresses incoherent drift.
- **Per-phase candidate directions + Borda-Aggregated selector:** selects the most promising directions per phase, steers inference along phase-aware directions and prunes redundant exploration.
- **Reported results:** across six reasoning benchmarks, ARCA outperforms strong baselines on either accuracy or reasoning cost.

### 1.3 Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning

**Authors:** Haoyu Wang, Guangyuan Dong, Xiaoguang Zhu, Jiachen Luo, Haoran Liu, Liang He
**Institution:** Nankai University; NExT Research Centre, National University of Singapore; Stanford University; Technical University of Munich; The Chinese University of Hong Kong
**arXiv:** [2612.30824](https://arxiv.org/abs/2612.30824) · cs.AI, cs.CL · 2026-12-18 · 59 pages, including appendices

> Test-time computation strengthens large language model reasoning only when the additional work changes the answer that the system ultimately returns, so deciding where and how much to recompute is central to compute-efficient inference. Existing methods face two challenges in making this decision. First, they target candidate correctness, continuation progress, or search coverage, yet a frozen selector can reject a repair or let a higher-scoring error replace a correct answer, so better generation does not by itself yield a better returned answer. Second, question-level allocation does not directly estimate the post-selection value of retaining a particular prefix and assigning it a continuation budget. To address the first challenge, we propose Recoverability-Aware Value of Computation (RAVEC), which learns the post-selection repair and damage of each prefix intervention from randomized same-parent interventions with a frozen generator and selector, and we prove a selector-gating identity under which changing only the selector can reverse the optimal intervention. To address the second challenge, we develop finite-horizon control over reopening positions, suffix budgets, and stopping, prove that path information improves on the best coarser policy exactly when its decision value exceeds estimation regret, and sharpen within-parent action ordering through parent-centered fitting without additional rollouts. Across 14 open models and 12 benchmarks, RAVEC improves core macro accuracy over adapted persistent-pool search (PB-SMC) by 1.34 points on average at equal expected operations, and at matched accuracy it reduces computation by 20.8% on MATH-500 and 25.4% on LiveCodeBench, and by 8.9% and 10.2% relative to a tuned full-pool PB-SMC variant with broader historical-prefix access.

**Key innovations**
- **Post-selection view of test-time compute:** better generation does not automatically yield a better *returned* answer because a frozen selector can reject a repair or promote a higher-scoring error.
- **RAVEC:** learns the post-selection repair and damage of each prefix intervention from randomized same-parent interventions with a frozen generator and selector; proves a **selector-gating identity** where changing only the selector can reverse the optimal intervention.
- **Finite-horizon control:** jointly decides reopening positions, suffix budgets and stopping; proves path information beats the best coarser policy exactly when its decision value exceeds estimation regret; parent-centered fitting sharpens within-parent action ordering without extra rollouts.
- **Reported results:** 14 open models, 12 benchmarks; +1.34 pts macro accuracy over adapted PB-SMC at equal expected operations; at matched accuracy −20.8% compute on MATH-500 and −25.4% on LiveCodeBench (−8.9% / −10.2% vs a tuned full-pool variant).

### 1.4 Easy Scaling with Batched Transformers

**Authors:** Yuhang Zhou, Jianyu Wang, Xiangjun Fan, Chong Wang
**Institution:** Meta AI
**arXiv:** [2612.31170](https://arxiv.org/abs/2612.31170) · cs.LG, cs.CL · 2026-12-18 · 28 pages, 6 figures

> Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane shape, measuring loss at the target lane size so only a cross-lane ratio is extrapolated. We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run. In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration. At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B.

**Key innovations**
- **Batched transformers:** several narrow transformer lanes with separate weights whose residual streams are mixed after every sublayer by a **learned doubly stochastic matrix**.
- **Lane count as a second scaling axis:** cutting lanes gives a cheap slice with the target's lane shape, so only a cross-lane ratio has to be extrapolated; loss is predictable along both axes and learning rates transfer across lane counts.
- **Pre-registered forecast test:** at 4.5B non-embedding parameters, a two-lane slice forecasts final loss within **1.3 milli-nats** (68% band) using **2.4%** of target training compute after 14% reusable calibration.
- **Reported results:** at matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M–4.5B.

### 1.5 Assay: Agents Propose, Code Disposes — Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput

**Authors:** Sicheng Zhao
**Institution:** School of Computer Science and Statistics, Trinity College Dublin, Ireland
**arXiv:** [2612.31832](https://arxiv.org/abs/2612.31832) · cs.AI, cs.AR · 2026-12-19 · 39 pages, 2 figures, 15 tables. Interim results from an ongoing optimization campaign; final results will be added in a later version

> Large language model (LLM) agents can now write GPU kernels that beat vendor libraries on isolated benchmarks, but a kernel that is faster in its harness is not necessarily faster inside a serving engine. While building this system, we saw kernels that were 1.10 times faster in the harness cut end-to-end throughput by 55%, because one instruction form made the driver reserve 3 GiB of memory that would otherwise have held the KV cache. We present Assay, a system that raises the offline generation throughput of a model served by vLLM on one GPU and is designed to run unsupervised for weeks. Assay follows one rule: agents propose, code disposes. LLM agents choose what to try and produce candidates, kernels through an agentic evolutionary search and engine changes through a sandboxed optimizer agent, while deterministic code makes every measurement and every acceptance decision. Assay translates an end-to-end target into a time-weighted kernel speedup objective and validates candidates in a cheapest-first pipeline whose gates each answer an observed failure mode, from lost compiler fusion and hidden memory reservations to numerical drift and speedups produced by the candidate's own code. A sequential paired A/B test with a bar of 0.25% accepts small gains, and a crash-safe, quota-aware loop ranks work by expected gain per hour. Users can change the objectives and state new requirements while the loop runs, and roll back any accepted item. In a campaign that is still running, on Qwen3.5-4B served by vLLM on one RTX 5090, throughput reached 16,366 tokens/s, 1.92 times the original configuration, with text loss up by 0.002 nats per token and MMLU and GSM8K accuracy within 0.25 points of the original. Most of the gain came from two changes the user entered through the same gates; in its first 7.9 hours, the loop itself added a confirmed 13.3%.

**Key innovations**
- **"Agents propose, code disposes":** LLM agents (evolutionary kernel search + sandboxed engine optimizer) only propose; deterministic code makes every measurement and acceptance decision.
- **Harness ≠ serving engine:** documents kernels 1.10× faster in a harness that cut end-to-end throughput by 55% (one instruction form reserved 3 GiB that would have held the KV cache).
- **Gate-guarded cheapest-first validation pipeline:** gates target observed failure modes (lost compiler fusion, hidden memory reservations, numerical drift, self-produced speedups); sequential paired A/B test with a 0.25% bar; crash-safe, quota-aware loop ranking work by expected gain per hour; live objective edits and rollback.
- **Reported (interim) results:** Qwen3.5-4B on vLLM, one RTX 5090 — 16,366 tok/s (1.92× original), text loss +0.002 nats/token, MMLU/GSM8K within 0.25 pts; loop itself added a confirmed 13.3% in its first 7.9 hours.

---

## §2 Agents: RL, Tooling & Security

### 2.1 Reinforcement Learning for AI Agents with Frozen LLMs

**Authors:** Pranshu Chaurasia, Bhupati Bhupen Singh Mohanta, Rohan Antony Viji, Praveen Kumar Gupta, Nilanjan Adhikari
**Institution:** Societe Generale Global Solution Centre, Bengaluru; Nielsen Media India, Bengaluru; Friedrich-Alexander-Universität Erlangen-Nürnberg; RV College of Engineering, Bengaluru
**arXiv:** [2612.31743](https://arxiv.org/abs/2612.31743) · cs.AI, cs.CL, cs.LG, cs.MA · 2026-12-18 · 53 pages, 8 figures, 8 tables. Accepted book chapter (Section I, Chapter 5) in *Agentic AI Predictive Analytics for Industry 5.0* (Scrivener Publishing / Wiley)

> The growing use of large language model (LLM) based agents in practical applications has created a need for optimization methods that improve performance without expensive finetuning or access to model weights. Although reinforcement learning from human feedback (RLHF) has been effective for preference alignment, it typically requires substantial compute, high cost, and internal weight access, making it difficult to apply when models are accessed through closed-source APIs or under resource constraints. This work focuses on applying reinforcement learning to external agent components, including prompts, memory, retrieval, routing, tool policies, and orchestration logic, rather than updating base model weights. We review three related domains that improve frozen black-box LLM agents through reinforcement learning. First, black-box optimization and non-parametric techniques that refine prompts and contexts without updating model weights. Second, reward-driven adapters for Retrieval Augmented Generation (RAG) pipelines that optimize what to retrieve, when to retrieve, and how to refine queries or context selection to improve task success. Third, enhancing multi-agent frameworks with reinforcement learning for coordination and credit assignment. Recent market conditions further support these methods, as AI infrastructure demand is tightening global memory and storage supply with constraints expected to persist. These conditions make full model training increasingly expensive, strengthening the case for methods that raise success rates at low cost. Overall, this work provides a practical foundation for building AI agents that improve through experience as foundation models become simultaneously more capable and less accessible.

**Key innovations**
- **Frozen-LLM RL framing:** optimize *external* agent components — prompts, memory, retrieval, routing, tool policies, orchestration logic — instead of base weights, for closed-source APIs or resource-constrained deployments.
- **Three-domain review:** (1) black-box optimization / non-parametric prompt & context refinement; (2) reward-driven RAG adapters (what to retrieve, when, how to refine queries/context); (3) RL for multi-agent coordination and credit assignment.
- **Economic argument:** tightening memory/storage supply makes full model training increasingly expensive, strengthening the case for low-cost frozen-LLM agent optimization.
- **Type:** book chapter / survey (53 pages), not a new empirical method.

### 2.2 AgentCore RL Toolkit: Scalable and Portable Reinforcement Learning for Long-Horizon LLM Agents

**Authors:** Yuzhe Lu, Like Hui, Youzhi Luo, Linbo Liu, Siheng Xiong, Yawei Wang, Qing Ping, Danylo Vashchilenko, Panpan Xu, Jun Huan
**Institution:** AWS AgentCore (Amazon)
**arXiv:** [2612.31645](https://arxiv.org/abs/2612.31645) · cs.LG, cs.CL · 2026-12-18

> Long-horizon large language model (LLM) agents need environments that preserve state during long I/O waits and provide strong isolation to prevent their actions from affecting other workloads. Amazon Bedrock AgentCore Runtime meets these needs through isolated, serverless microVM sessions, while scaling CPU to zero during I/O-only waits and reclaiming idle memory. To enable model customization for agents running on this execution foundation, we present AgentCore RL Toolkit (ART), an open-source toolkit for scalable and portable agentic reinforcement learning (RL). ART's server and rollout SDK coordinate long-running agent executions, while a shared rollout gateway captures token-level training trajectories and connects the same agent to different training frameworks and APIs. Users can therefore train existing agents on their chosen infrastructure while retaining their prompts, tools, and control flow. Across six industry and research applications, including code migration, automotive assistance, and biomedical evidence retrieval, RL training with ART yields relative performance gains of 11.6% to 78.8%.

**Key innovations**
- **Execution foundation:** Amazon Bedrock AgentCore Runtime — isolated serverless microVM sessions that preserve state across long I/O waits, scale CPU to zero during I/O-only waits and reclaim idle memory.
- **ART (open-source):** server + rollout SDK coordinating long-running agent executions; a **shared rollout gateway** captures token-level training trajectories and connects the same agent to different training frameworks and APIs.
- **Portability:** users train existing agents on their own infrastructure while retaining prompts, tools and control flow.
- **Reported results:** six industry/research applications (code migration, automotive assistance, biomedical evidence retrieval, …) with **11.6%–78.8%** relative performance gains from RL training.

### 2.3 Prompt Injection That Survives Recovery in LLM Agents

**Authors:** S M Asif Hossain, Ruksat Khan Shayoni
**Institution:** Not printed on PDF p.1 (author list only)
**arXiv:** [2612.31782](https://arxiv.org/abs/2612.31782) · cs.AI, cs.CR · 2026-12-19 · Accepted at AAAI 2027 Workshop *LLM Agents Under Threat in Cyberspace*

> Prompt injection is unlikely to be fully prevented, so agent deployments increasingly rely on detecting a compromise and then recovering from it, by clearing the conversation, asking the agent to repair its own actions, undoing logged tool calls, or restoring a snapshot. Existing evaluations of recovery assume an attacker who does not plan for cleanup. We study recovery-aware prompt injection, in which the attacker places harm where a given recovery strategy cannot reach, such as dormant scheduled effects, re-infection carriers, hijacked remediation, and effects outside the user's own state. We extend AgentDojo with 40 recovery-aware injection tasks, each paired with a naive twin, three persistent-state tools, and a clock advance that lets latent effects fire after recovery. Across three models, even full snapshot restore leaves harm in place for 24% to 34% of successful attacks, and recovery-aware attacks keep 5 to 13 percentage points more harm than their naive twins on average under every strategy. Most of the harm that survives trace-based undo is compensable or irreversible. A persistence audit that diffs user state, traces each change to its origin, and quarantines re-infection carriers lowers residual harm from 47% to 38% while undoing fewer legitimate changes.

**Key innovations**
- **Recovery-aware prompt injection:** attacker plans for cleanup — dormant scheduled effects, re-infection carriers, hijacked remediation, effects outside the user's own state.
- **Benchmark:** extends AgentDojo with **40 recovery-aware tasks**, each paired with a naive twin, three persistent-state tools, and a clock advance so latent effects fire after recovery.
- **Reported results:** across three models, even full snapshot restore leaves harm in place for **24%–34%** of successful attacks; recovery-aware attacks keep **5–13 pp** more harm than naive twins under every strategy; most harm surviving trace-based undo is compensable or irreversible.
- **Persistence audit:** diffs user state, traces each change to its origin, quarantines re-infection carriers — residual harm **47% → 38%** while undoing fewer legitimate changes.

### 2.4 Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests

**Authors:** Venkata Muttineni, Maureen Gager
**Institution:** Adobe (Austin, Texas); Independent Researcher (Dallas, Texas)
**arXiv:** [2612.31884](https://arxiv.org/abs/2612.31884) · cs.AI, cs.CL, cs.LG, stat.ME · 2026-12-19 · 16 pages, 3 figures, 6 tables. Pre-registered acceptance criteria; three not met and reported

> LLM agents are starting to decide from experiment dashboards whether to ship the treatment of an A/B test. We simulate 630 online experiments day by day with known ground truth, in seven categories, four of them classic traps: stopping at a significant interim look, a sample ratio mismatch, a secondary metric significant by chance, and Simpson's paradox. With a plain prompt, four open LLMs (1.5-7B) shipped 45-100% of the traps, and a best-practice checklist did not fix this reliably. Three frontier models (Claude Opus 5.5, GPT-6.1, DeepSeek V4 Pro) failed differently: Opus and GPT-6.1 shipped no traps but fewer than half of the real improvements, and DeepSeek shipped 23% of the traps. We propose an experiment guard: the LLM extracts the analysis plan from the brief before seeing any numbers, and deterministic checks test the dashboard against that locked plan (sample-ratio test, segment-mix test with a stratified estimate, an O'Brien-Fleming-type boundary for daily looks, primary-metric-only shipping). Enforced, it cut false ships on traps to 0-0.6% for every model; its report raised true ships, for the frontier models from 47-49% to 92-98%. When a stakeholder told the agent to ignore the checks, small models that were only informed shipped up to 99% of traps; the enforced guard let through at most 0.6%. A two-sided rule that also certifies cleared wins for one-click confirmation brought all frontier models to 99.5% accuracy and provably ties the agent's error to the guard's. The cheapest model with the guard was as accurate as any configuration and the least expensive; a code-writing agent cost 2.7-5.6 times as much and did worse. Of the pre-registered criteria, three were not met, and we report them.

**Key innovations**
- **Trap taxonomy for experiment-deciding agents:** four classic traps embedded in **630 simulated day-by-day online experiments** with known ground truth — peeking at interim looks, sample-ratio mismatch, chance-significant secondary metric, Simpson's paradox.
- **Failure modes across model tiers:** plain-prompt 1.5–7B models shipped 45–100% of traps (checklist did not fix it); frontier models failed differently (no traps but <half of real wins, or 23% trap ships).
- **Plan-locked experiment guard:** the LLM extracts the analysis plan *before seeing numbers*, then deterministic checks test the dashboard against it (sample-ratio test, segment-mix test with stratified estimate, O'Brien-Fleming-type daily-look boundary, primary-metric-only shipping).
- **Reported results:** enforced guard cut trap false-ships to **0–0.6%** for every model and raised frontier true-ships from 47–49% to **92–98%**; resisted stakeholder pressure to ignore checks (≤0.6% vs up to 99% when merely informed); two-sided rule reached 99.5% accuracy for frontier models; cheapest guarded model matched the best; code-writing agent cost 2.7–5.6× and did worse. **Three pre-registered criteria were not met** (reported honestly).

---

## §3 Recommendation, Retrieval & Ranking

### 3.1 Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives

**Authors:** Gezheng Wen, Michael Cancino, Raviteja Anantha, Melissa Cha, Layne C. Price
**Institution:** Amazon (Seattle, WA)
**arXiv:** [2612.31943](https://arxiv.org/abs/2612.31943) · cs.IR · 2026-12-19

> Sequential recommender systems use a user's interaction history, such as clicks, views or purchases, to predict what the user will interact with next. They are commonly trained with a softmax that scores the observed next item against every other item in the catalog. For large catalogs containing millions of items, computing this full softmax is very expensive, so these models are usually trained against a small sample of negative items, i.e., other catalog items that the model learns to rank below the true next item. However, negatives drawn from a fixed distribution are usually too easy: the model already ranks them far below the target item, while informative hard negatives, which the model ranks near the top, are rarely sampled. In this paper, we present pool-and-resample training, where at each step, the model scores a large candidate pool without backpropagating through it, then samples the training negatives from that pool using importance resampling. The resulting loss is an importance-weighted approximation to the full softmax. We also propose rank-band, a resampling proposal that combines broad coverage of the pool with a small number of hard negatives. On two public e-commerce datasets, OTTO (1.86M items) and MegaMarket (1.66M items), pool-and-resample improves test Recall@20 over tuned gBCE by 18% and 32%, respectively. When given the same matrix-multiplication cost per training step, it also outperforms top-k selection from the same pool. Compared with full softmax, it improves Recall@20 by 4--5% while using less than a quarter of its training time, with MRR@20 comparable on OTTO and up to 5.4% lower on MegaMarket. Rank-band matches the Recall@20 of the classical score-proportional proposal while remaining stable in performance across various learning rates.

**Key innovations**
- **Diagnoses fixed-distribution negative sampling:** easy negatives are ranked far below the target, informative hard negatives are rarely sampled.
- **Pool-and-resample training:** scores a large candidate pool with no backward pass, then samples training negatives from it via **importance resampling**; the loss is an importance-weighted approximation to the full softmax.
- **Rank-band proposal:** combines broad coverage of the pool with a small number of hard negatives, matching the classical score-proportional proposal's Recall@20 while staying stable across learning rates.
- **Reported results:** OTTO (1.86M items) and MegaMarket (1.66M items) — test Recall@20 **+18% / +32%** over tuned gBCE; same matmul cost as top-k selection from the same pool and better; vs full softmax **+4–5%** Recall@20 at **<¼ training time** (MRR@20 comparable on OTTO, up to 5.4% lower on MegaMarket).

### 3.2 Diffusion Generative Retrieval of Ordered Slates

**Authors:** Saeid Allahdadian
**Institution:** Meta
**arXiv:** [2612.31790](https://arxiv.org/abs/2612.31790) · cs.LG · 2026-12-19 · 19 pages, 3 figures, 8 tables

> In generative retrieval, the model memorizes the index in its own parameters. In this setting, the recommender stores the catalog in its weights and emits each item directly as a tuple of semantic ID tokens, without an inference time candidate pool. Diffusion is a natural decoder when the entries of a list are chosen jointly. Most earlier diffusion approaches in generative retrieval operate along the identifier levels of a single item and assemble the slate from separate decodes. Diffusion Generative Retrieval of Ordered Slates (DiffROS) transposes this axis. It denoises a canvas that holds the full slate, with a slot for every position. At each identifier level, DiffROS predicts every slot in parallel, conditioned on the request and on the lower levels of all slots. The standard offline objectives, however, are modular in expectation. They score each item separately and add those scores across the slate. Ranking items by their marginals, or separate contributions, therefore already maximizes these objectives. On shared first-level codes, DiffROS orders the two halves of the target better than a next item decoder read out by beam search, which recovers more of the target items. With duplicate handling in both decoders and a slate of one hundred, DiffROS with three repair rounds recovers more targets than the autoregressive decoder with a no-repeat mask, the strongest of four autoregressive decodings, at twelve forward passes rather than three hundred, while that decoder leads in the top ten. At matched capacity and with a slate of one hundred, when neither decoder prevents duplicates, we found that DiffROS recovers close to three times as many targets as an autoregressive slate decoder while its decoding depth remains constant in slate size, with three forward passes rather than three hundred.

**Key innovations**
- **Transposes diffusion axis:** instead of denoising a single item's identifier levels and assembling the slate from separate decodes, DiffROS denoises a **full-slate canvas** with a slot per position, predicting all slots in parallel at each identifier level conditioned on lower levels of all slots.
- **Objective critique:** standard offline objectives are modular in expectation (per-item scores summed), so ranking by marginals already maximizes them — motivating joint slate decoding.
- **Reported results:** with shared first-level codes, DiffROS orders the two halves of the target better than a next-item decoder read out by beam search; with duplicates handled and a slate of 100, three repair rounds recover more targets than the strongest autoregressive decoding at **12 forward passes vs 300** (autoregressive still leads top-10); with neither decoder preventing duplicates, DiffROS recovers **~3× as many targets** at **3 forward passes vs 300**, with decoding depth constant in slate size.

### 3.3 Query exposure and ranking fidelity in policy-controlled vector search

**Authors:** Sergei Kurilenko
**Institution:** Unaffiliated (Moscow, Russia)
**arXiv:** [2612.31581](https://arxiv.org/abs/2612.31581) · cs.IR · 2026-12-18 · 20 pages, 1 figure, 13 tables including supplementary material; ancillary files contain aggregate results and verification code

> Does visiting fewer storage blocks reduce peak directional query load in proportion to total visits? When each query has one authorized policy, we derive a lower bound on the peak from the query directions within policies and the minimum number of blocks visited. We replayed routes on exhaustive scores in 75 fixed combinations of collection, access policy, encoder and seed. At eight probes the bound exceeded the fraction of visits retained in every case. Median fractions relative to exhaustive search were 15.85% for visits, 34.36% for the bound and 81.90% and 92.20% for observed peaks under random placement and balanced clustering, respectively. Both peaks strictly exceeded the bound in all 45 cases where every query skipped at least one block. At equal total visits, clustering retained more reference identifiers in every case and left a higher peak in 61. Workload concentration does not quantify disclosure. For a store observing exact scores and token inner products, we characterize the document geometry determined on the query span. For a separate recipient of noisy scores alone, we derive a necessary condition for independent Gaussian noise to limit distinguishability while preserving the retrieved set.

**Key innovations**
- **Question:** does visiting fewer storage blocks reduce *peak* directional query load in proportion to total visits? (Answer: no — peak stays close to exhaustive.)
- **Lower bound:** derived from query directions within policies and the minimum number of blocks visited, when each query has one authorized policy.
- **Replay evidence:** 75 fixed combinations of collection, access policy, encoder and seed — median fractions of exhaustive: **15.85%** visits, **34.36%** bound, **81.90%** (random placement) and **92.20%** (balanced clustering) observed peaks; both peaks strictly exceeded the bound in all 45 cases where every query skipped ≥1 block.
- **Clustering trade-off & disclosure theory:** at equal total visits, clustering retained more reference identifiers in every case and a higher peak in 61; for a store seeing exact scores/inner products, characterizes the document geometry on the query span; for a recipient of noisy scores alone, gives a necessary condition for independent Gaussian noise to limit distinguishability while preserving the retrieved set.

### 3.4 MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation Agents

**Authors:** Zhiyi Shi, Xi Zhu, Kwan Kin Chan, Weijing Cheng, Ze Chen, Colin Zhuge-Mao, Bingxuan Li, Yuyang Ye, Shichao Zhu, Jimeng Sun, Quanzheng Li
**Institution:** Harvard University; University of Illinois at Urbana-Champaign; Rutgers University; TikTok Inc.
**arXiv:** [2612.31020](https://arxiv.org/abs/2612.31020) · cs.IR · 2026-12-18 · Accepted by ICLR 2027. Code and data: https://github.com/zhiyiscs/MosaicRec

> Recommendation agents can draw on user histories, item catalogs, and external tools to satisfy complex user requests. Their task is not merely to rank plausible items, but to construct recommendation sets that jointly satisfy constraints grounded in distributed evidence. End-to-end success alone cannot reveal whether an agent correctly grounded these constraints, successfully constructed a compliant set, or recovered from an earlier error. We introduce MosaicRec, a benchmark that separates the post-retrieval recommendation pipeline into specification grounding and set construction, enabling separate evaluation of each stage and diagnosis of their interaction. It targets explicit requests that have a single executable reading, and it measures compliance with the request rather than preference alignment. MosaicRec contains held-out tasks from Goodreads and an independently constructed Amazon split, each paired with a solver-certified feasible specification. Its constraints include personalized predicates that require joining user histories with catalog metadata. The evaluation crosses predicted and gold specifications with language-model and exact constructors, checks specification safety through counterexample search, and compares model-generated recommendations with exact execution of the same cached specifications. This design reveals stage-specific weaknesses and cross-stage interaction. Under identical common gold specifications, Gemma 4 31B substantially outperforms a similar-sized Qwen3-32B model, revealing a gap in constrained set construction. Separately evaluating intermediate specifications and final recommendations shows that a model constructor that retains the original request and tools can return valid recommendations even when its written specification is unsafe; for GPT-5.6-sol, replacing this stage with exact execution of its predicted specifications reduces end-to-end success.

**Key innovations**
- **Stage decomposition:** separates the post-retrieval recommendation pipeline into **specification grounding** and **set construction**, evaluating each stage and their interaction instead of only end-to-end success.
- **Compliance rather than preference:** targets explicit requests with a single executable reading; tasks from Goodreads and an independently constructed Amazon split, each paired with a **solver-certified feasible specification**; constraints include personalized predicates joining user histories with catalog metadata.
- **Crossed evaluation + spec-safety check:** predicted × gold specifications crossed with language-model and exact constructors; counterexample search checks specification safety; model recommendations compared with exact execution of the same cached specifications.
- **Findings:** under common gold specifications Gemma 4 31B substantially outperforms similar-sized Qwen3-32B on constrained set construction; a model constructor retaining the request and tools can return valid recommendations even when its written specification is unsafe; for GPT-5.6-sol, exact execution of predicted specifications *reduces* end-to-end success (ICLR 2027).

### 3.5 SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation

**Authors:** Yuxiang Li, Yixin Song, Dazhong Shen, Chao Wang
**Institution:** University of Science and Technology of China; Nanjing University of Aeronautics and Astronautics; State Key Laboratory of Cognitive Intelligence
**arXiv:** [2612.30909](https://arxiv.org/abs/2612.30909) · cs.IR, cs.LG · 2026-12-18

> Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation. SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information. It then employs a lightweight factor-conditioned scorer and Shapley attribution to quantify the interaction-specific support of each factor for the current prediction. Finally, SPA incorporates selected factors, signed attribution signals, and scorer-derived interaction representations into an LLM through continuous and textual conditioning, enabling joint recommendation and decision-aligned explanation generation. Experiments on two review-based datasets demonstrate that SPA improves both recommendation performance and explanation quality. Further ablation studies and attribution analyses validate the effectiveness of its main components and show that the generated explanations better capture interaction-relevant fine-grained preferences.

**Key innovations**
- **Problem:** fluent LLM explanations need not reflect the preference evidence most relevant to a specific user–item interaction; prior methods select cues by semantic relevance without measuring support.
- **Structured preference factors:** preserve fine-grained aspect, opinion, polarity and contextual information.
- **Factor-conditioned scorer + Shapley attribution:** quantifies each factor's interaction-specific support for the current prediction; signed attribution signals and scorer-derived representations are fed to the LLM via continuous and textual conditioning for joint recommendation + decision-aligned explanations.
- **Reported results:** two review-based datasets — improves recommendation performance and explanation quality; ablations and attribution analyses support the components.

---

## §4 Advertising, Auctions & Marketplaces

### 4.1 Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support

**Authors:** Ming Xu, Yiding Sun, Linfang Shang, Lingxiang Hu, Ning Zheng, Wei Xu
**Institution:** Tencent
**arXiv:** [2612.30884](https://arxiv.org/abs/2612.30884) · cs.CL · 2026-12-18 · 8 pages, 2 figures, 5 tables. Code available at https://github.com/shibing624/memhub

> Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the current account and dated excerpts from the conversation. In a two-week A/B test, a service expert reviewed replies for 200 returning accounts per arm. The share of reviewed replies that treated outdated information as current fell from 11.4% to 2.3%, while the share rated satisfactory rose from 64.2% to 72.8%. The new system processed updates in the background. Memory reads took 38 ms at the median and 92 ms at the 95th percentile.

**Key innovations**
- **Advertiser-support deployment (Tencent):** advertisers refer to campaigns by accounts they no longer use; the assistant needs the old ID to find the campaign but must not recommend the old account.
- **Versioned long-term memory:** distinguishes **additions from replacements at write time**, keeps superseded records searchable and links them to successors, so an old-ID query retrieves the current account plus dated conversation excerpts.
- **Reported A/B results (two weeks, 200 returning accounts per arm, expert-reviewed):** replies treating outdated info as current **11.4% → 2.3%**; satisfactory **64.2% → 72.8%**; background updates; memory reads **38 ms** median, **92 ms** p95. Code released.

### 4.2 Computing Near-Optimal Auctions with Linear-Size Menus

**Authors:** Tingyi Lin, Yichen Shi, Hongrui Xie
**Institution:** Not printed on PDF p.1 (author list only)
**arXiv:** [2612.30903](https://arxiv.org/abs/2612.30903) · cs.GT, cs.DS, econ.TH · 2026-12-18

> How many options does a seller need to earn nearly optimal revenue from one additive buyer, and how long does it take to find them? We show that a linear number of options suffices for every fixed relative loss. Given a finite list of rational values and probabilities for each item, we can find the menu in polynomial time for any fixed loss. The degree of the polynomial is independent of the loss. The buyer values a set at the sum of its item values. Each option specifies a price and a delivery probability for each item. The \(m\) item values are independent and may have different distributions with unbounded support. We assume positive finite optimal revenue. At fixed relative loss \(0<\varepsilon<1\), the worst-case minimum menu size is \((1-\varepsilon+o(1))m\). This improves the exponential upper bound of Babaioff, Gonczarowski, and Nisan [BGN17] and answers both parts of their Open Problem 1.6.

**Key innovations**
- **Menu complexity of multi-item auctions:** one additive buyer, \(m\) independent items, each option = price + delivery probability per item; at fixed relative loss \(0<\varepsilon<1\), worst-case minimum menu size is **\((1-\varepsilon+o(1))m\)** — linear, improving the exponential upper bound of Babaioff–Gonczarowski–Nisan (BGN17).
- **Polynomial-time construction:** for a finite rational value/probability list, the menu is found in polynomial time for any fixed loss, with polynomial degree **independent of the loss**.
- **Answers both parts of BGN17 Open Problem 1.6** (menu size and computability), under positive finite optimal revenue and independent item values with possibly different unbounded-support distributions.

### 4.3 AI Negotiators on eBay: Market Data versus General Intelligence

**Authors:** Matt Backus, Dirk Bergemann, Soheil Ghili, Jianliang He, Xinyang Hu, Ralvi Isufaj, Nitzan Mekel-Bobrov, Alex Nus, Bruce Wen, Zhuoran Yang
**Institution:** UC Berkeley; Yale University; eBay Inc.
**arXiv:** [2612.31168](https://arxiv.org/abs/2612.31168) · econ.GN, cs.AI, cs.GT, cs.MA · 2026-12-18 · 53 pages, 8 figures

> We build AI negotiators for a real market, eBay's Best Offer platform, and measure them against the humans who trade there. Using millions of negotiations, we first fine-tune a language model to reproduce how buyers and sellers bargain and what they write. This clone of the market matches held-out negotiations closely and serves as our laboratory: in it we bound traders' unobserved reservation prices, put frontier large language models (LLMs) in the place of human traders, and train a small negotiator of our own by reinforcement learning. Frontier LLMs out-negotiate the human traders they face. Yet a four-billion-parameter model trained against the clone improves, as a seller, on both frontier play and the human sellers. Its edge is knowledge of the market, which it turns into better prices, not more deals: it opens firm and concedes later, a strategy human sellers do not follow and the real negotiations show to pay. Good AI negotiation is thus likely to be cheap and widespread, and a market's private data are likely to earn rents in the agentic economy that general intelligence does not compete away.

**Key innovations**
- **Real-market testbed:** eBay Best Offer — fine-tunes a language-model **clone of the market** from millions of negotiations that reproduces bargaining behavior and text and matches held-out negotiations.
- **Laboratory uses:** bounds traders' unobserved reservation prices, evaluates frontier LLMs as stand-ins for human traders, and trains a **4B RL negotiator** against the clone.
- **Reported findings:** frontier LLMs out-negotiate the humans they face; the 4B market-trained seller beats both frontier play and human sellers. Its edge is **market knowledge turned into better prices, not more deals** — it opens firm and concedes later, a strategy human sellers do not follow and real negotiations show to pay.
- **Implication:** good AI negotiation is likely cheap and widespread; a market's private data earn rents in the agentic economy that general intelligence does not compete away.

### 4.4 A Graded Delegation Architecture for Agentic Commerce

**Authors:** Chi-Jen Wu, Yun-Chien Lin, Ying-Hsin Lu, Yi-Hsuan Wang
**Institution:** Not printed on PDF p.1 (author list only)
**arXiv:** [2612.31368](https://arxiv.org/abs/2612.31368) · cs.MA, cs.AI · 2026-12-20 · 22 pages, 2 figures, 7 tables; for IEEE Transactions on Dependable and Secure Computing

> Consumer agentic commerce places an autonomous agent between a person and an irreversible payment. Deployments that differ widely in financial exposure are described with one word, although the difference that matters lies in what the surrounding system will let the model commit. We derive an architecture for graded delegation. A deployment is located by three observable axes: decision authority, execution autonomy, and exception authority. The axes order deployments only partially, so two configurations that delegate more control on different axes remain incomparable; six canonical profiles mark recognizable points in that space. We develop three results over this model. First, a policy layer can be built that binds the human principal as well as the agent: widening is allowed only on a governance channel with a deliberate delay and an out-of-band authenticator, which bounds what an adversary obtains by deceiving the principal for less than that delay. Second, a delegation level can be stated as a conjunction of predicates over an issued token and a decision record, so that an auditor decides a level claim by issuing requests, reading logs, and injecting a deviation, against an operator that runs the code it publishes. Third, exception authority bounds the remedies admissible after an irreversible commitment independently of the bound on ordinary action; no single autonomy parameter orders the two. The design is derived one constraint at a time, each stated with the requirement it satisfies and the quality attribute it degrades. A testbed implementing the design certifies level claims, injects outages and deviations, measures the cost of enforcement, and compares four agent arms under live models.

**Key innovations**
- **Graded delegation for agentic commerce:** replaces the single word "autonomous" with **three observable axes** — decision authority, execution autonomy, exception authority — partially ordered, with **six canonical profiles**.
- **Policy layer that binds the human principal too:** widening delegation is allowed only on a governance channel with a deliberate delay and an out-of-band authenticator, bounding what an adversary gains by deceiving the principal for less than that delay.
- **Auditable delegation levels:** a level is a conjunction of predicates over an issued token and a decision record; an auditor decides a claim by issuing requests, reading logs and injecting a deviation against an operator running published code.
- **Exception authority is separate:** it bounds admissible remedies after an irreversible commitment independently of the bound on ordinary action; testbed certifies claims, injects outages/deviations, measures enforcement cost and compares four agent arms under live models.

---

## §5 Sequential Modeling & Time Series

### 5.1 Belief-Aware Decision Transformers for Geosteering: Sequence Modeling under Geological Uncertainty and Offline-to-Online Adaptation

**Authors:** Hibat Errahmen Djecta, Sergey Alyaev, Kristian Fossum, Reidar B. Bratvold, Dan Sui
**Institution:** Not printed on PDF p.1 (author list only)
**arXiv:** [2612.31710](https://arxiv.org/abs/2612.31710) · cs.LG, cs.AI · 2026-12-18 · 32 pages, 9 figures. Submitted to Computers & Geosciences. Code and datasets publicly available

> Some decisions cannot wait for complete information, and their consequences cannot be undone. Drilling a well through uncertain geology is one such challenge: each steering action fixes part of the path while the surrounding rock layers are still being inferred from noisy measurements. We evaluate Decision Transformers trained on simulated trajectories generated by a reinforcement-learning agent coupled with a particle filter. Each policy drills unseen simulated wells in closed loop. The standard Decision Transformer achieves greater reservoir contact than its demonstrator, and predicting reservoir-boundary distances as an auxiliary task further improves steering. A context-length evaluation shows that using the full drilling history does not necessarily improve outcomes, supporting model selection based on executed trajectories. We compare architectures that predict boundary distances, use them alongside latent features, or restrict steering to those distances alone. The distance-only model produces less accurate physical estimates and does not reliably benefit from correction. Under degraded sensor conditions, particle-filter updates to estimates used alongside latent features improve steering without policy retraining. Using base distance and layer dip, together with training that exposes the action head to corrected estimates, also makes the strict bottleneck responsive to accurate correction. In a simulator analog of a competition well, the policies achieve reservoir-contact outcomes comparable to the top quarter of human participants. The geoscientific insight is that improved reservoir-boundary estimates do not automatically improve reservoir contact: their value depends on the geological representation and how the steering policy uses updated information. Validation across geological settings and field conditions remains necessary.

**Key innovations**
- **Sequence modeling for irreversible decisions:** Decision Transformers trained on simulated trajectories from an RL agent coupled with a particle filter, evaluated closed-loop on unseen simulated wells.
- **Auxiliary belief prediction:** adding reservoir-boundary-distance prediction as an auxiliary task improves steering; a **20-step context** gives the highest reservoir contact (full history does not necessarily help; select on executed trajectories).
- **Architecture comparison:** distance-only models give less accurate physical estimates and do not reliably benefit from correction; keeping boundary-distance estimates **alongside latent features** lets particle-filter updates improve steering under degraded sensors **without retraining**.
- **Reported results:** policies reach reservoir contact comparable to the **top quarter of human participants** in a simulator analog of a competition well; insight — better boundary estimates do not automatically improve contact, it depends on representation and how the policy uses updated information.

### 5.2 Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book

**Authors:** Sreraman Muralidharan
**Institution:** Wells Fargo (New York, NY)
**arXiv:** [2612.31148](https://arxiv.org/abs/2612.31148) · cs.LG, q-fin.CP, q-fin.TR · 2026-12-18

> The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure. DeepLOB, a widely used reference architecture, processes LOB features through a shared convolutional pathway, without separate normalization of price and volume information, explicit conditioning on the instantaneous market state, or attention-based temporal aggregation. This paper investigates three novel architectures, each targeting one of these characteristics. Price volume separated LOB (PVSLOB) separates price, volume and derived features into independent streams with stream-specific normalization. Volatility gated LOB (VGLOB) conditions the learned representation on bid--ask spread and order book imbalance through feature-wise linear modulation. Sparse attention LOB (SAL) introduces sparse self-attention between the DeepLOB backbone and its recurrent layer. All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. We identify the models that perform the best across the three horizons. PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon.

**Key innovations**
- **Three targeted fixes to DeepLOB's shared convolutional pathway:** **PVSLOB** splits price, volume and derived features into independent streams with stream-specific normalization; **VGLOB** conditions the learned representation on bid–ask spread and order-book imbalance via feature-wise linear modulation; **SAL** inserts sparse self-attention between the DeepLOB backbone and its recurrent layer.
- **Common protocol:** FI-2010, seven training days, three-day test set, horizons 10/50/100 events, three seeds.
- **Reported results:** PVSLOB best at the 100-event horizon, Macro-F1 **92.41 ± 0.12** vs **89.18 ± 0.94** baseline; VGLOB largest improvement at 10 events.

### 5.3 Native Sparse DeltaNet: Scaling Recurrent State via Hardware-Aligned Paging

**Authors:** Lele Yang, Muxi Diao, Zhonghao Yan, Jiankang Chen, Bin Wen, Tingting Gao, Wentao Zhang, Kongming Liang, Zhanyu Ma, Weiran Xu
**Institution:** Not printed on PDF p.1 (author list only)
**arXiv:** [2612.30355](https://arxiv.org/abs/2612.30355) · cs.CL · 2026-12-18

> Linear attention compresses sequence history into a fixed-size recurrent state, enabling linear-time processing yet bounding long-context recall. Sparse recurrent memory expands state capacity without increasing per-token computation, but row-wise addressing introduces scattered memory accesses that limit hardware efficiency. We introduce Native Sparse DeltaNet (NSD), a purely recurrent, linear-time architecture that organizes recurrent memory into hardware-aligned 4 KiB matrix pages and shares a learned within-page update direction across selected pages. To mitigate associative interference, NSD separates read-only pretrained memory from zero-decay, copy-on-write session memory and gates session updates with local prediction residuals. We derive an exact block-sparse WY algorithm for parallel training. Our analysis predicts that doubling the number of memory rows or halving the write rate doubles the memory horizon at fixed mean write strength. At 0.13B and 0.4B, NSD achieves the highest mean zero-shot accuracy across ten benchmarks. At 64K, our 1.3B model pretrained on 4K-token sequences raises mean RULER answer-token accuracy from 20.9% to 53.0% and lowers PG19 perplexity from 44.99 to 40.52 relative to 3:1 KDA + Full GQA. In single-needle retrieval, peak GPU memory stays at 10.56 GiB as the sequence grows from 128K to 10M tokens. Finally, 4 KiB-aligned paging accelerates block-sparse WY training by 5.9x and enables host-resident session decoding, cutting GPU memory by up to 85% while retaining over 96% of GPU throughput.

**Key innovations**
- **Problem:** linear attention's fixed-size recurrent state bounds long-context recall; sparse recurrent memory expands state but row-wise addressing causes scattered memory access.
- **NSD:** purely recurrent, linear-time architecture organizing recurrent memory into **hardware-aligned 4 KiB matrix pages** with a shared learned within-page update direction across selected pages; separates read-only pretrained memory from **zero-decay copy-on-write session memory**, gating session updates with local prediction residuals; exact **block-sparse WY** algorithm for parallel training.
- **Theory:** doubling memory rows or halving the write rate doubles the memory horizon at fixed mean write strength.
- **Reported results:** best mean zero-shot accuracy across ten benchmarks at 0.13B/0.4B; 1.3B model (pretrained on 4K sequences) at 64K raises RULER answer-token accuracy **20.9% → 53.0%** and lowers PG19 perplexity **44.99 → 40.52** vs 3:1 KDA + Full GQA; single-needle peak GPU memory **10.56 GiB** from 128K to 10M tokens; 4 KiB paging gives **5.9×** faster block-sparse WY training and up to **−85%** GPU memory with >96% throughput retained.

### 5.4 VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding

**Authors:** Zha Zhongyi, Jiawen Wei, Guangrui Ma, Yanbo Chen, Yuanbo Peng
**Institution:** Meituan
**arXiv:** [2612.30433](https://arxiv.org/abs/2612.30433) · cs.CL, cs.LG · 2026-12-18

> Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The generative model produces text and temporal tokens through a shared head; a separately adapted regression variant provides numerical forecasts. Evaluation distinguishes history-only, history-predicted text, and target-derived oracle text. On M4, the regression variant achieves weighted OWA 0.8685 without future text and 0.8485 with PatchTST-predicted L2 context, although gains vary across datasets and the added TOTEM baseline remains stronger overall. The model also leads five held-out synthetic understanding metrics and achieves the lowest context-conditioned RCRPS among the compared CiK methods. Reconstruction, continuous-latent, and text-perturbation studies support the complete temporal-vocabulary framework without isolating RVQ's incremental downstream contribution.

**Key innovations**
- **Discrete temporal vocabulary:** residual vector quantization (RVQ) learns hierarchical temporal codes that are added to an LLM's input **and** output vocabulary.
- **Two-stage training:** hybrid synthetic generator trains the temporal codebooks, then joint next-token alignment on synthetic tasks and real-world univariate series; shared head emits text and temporal tokens, with a separately adapted regression variant for numerical forecasts.
- **Clean evaluation protocol:** distinguishes history-only, history-predicted text and target-derived oracle text.
- **Reported (honest) results:** M4 weighted OWA **0.8685** without future text and **0.8485** with PatchTST-predicted L2 context, but gains vary across datasets and **TOTEM remains stronger overall**; leads five held-out synthetic understanding metrics and lowest context-conditioned RCRPS among compared CiK methods; studies support the framework without isolating RVQ's incremental downstream contribution.

---

## §6 Games & Game AI

### 6.1 Discovery of Adversarial Endgame Chess Positions

**Authors:** Jonathan Rosenthal, Ananth Shreekumar, Ruoyu Song, Raymond Muller, Zengxiang Lei, Z. Berkay Celik
**Institution:** Purdue University (West Lafayette, Indiana)
**arXiv:** [2612.31237](https://arxiv.org/abs/2612.31237) · cs.AI, cs.LG · 2026-12-18 · Extended version of the KDD 2027 paper; 22 pages, 14 figures, 14 tables

> Modern chess engines are widely treated as ground-truth oracles, yet in specific adversarial positions they choose moves that change the game-theoretic outcome. Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth. Our core contribution is a data-driven characterization of the error landscape: adversarial positions are not uniformly distributed but instead form dense local clusters. For Stockfish, the probability of finding an adversarial position in the neighborhood of a known error is 13x to 46x the base rate. The effect is not an artifact of one engine, one search paradigm, or one game: it persists under Monte Carlo tree search and in other games (International Draughts and Xiangqi). Guided by this structure, we introduce Adversarial Search via Local Exploration (AS-LE), a hybrid sampling algorithm that combines global exploration with targeted local search. AS-LE discovers 1.65x to 4.1x as many unique adversarial positions as the strongest of the combinatorial search and learned baselines we adapt from other domains. Transferability separates shared errors from engine-specific ones: adversarial positions transfer readily between the engines Winter and Floyd, while the errors of the top-rated engine Stockfish are idiosyncratic. We further show that discovery does not require a tablebase, or any engine stronger than the one under audit: a proxy oracle built from the target engine's own per-move win/draw/loss labels, computed with a larger search budget, retains most true errors at usable precision. Finally, we close the loop from audit to repair: finetuning Winter's evaluation network on AS-LE's own discoveries leaves it measurably harder to attack, with AS-LE finding 16-26% fewer positions against the repaired engine at no measurable cost in playing strength.

**Key innovations**
- **Error landscape of chess engines:** using endgame tablebases as ground truth, adversarial positions are **not uniformly distributed** but form dense local clusters — for Stockfish, the probability of finding one near a known error is **13×–46×** the base rate; persists under MCTS and in International Draughts and Xiangqi.
- **AS-LE (Adversarial Search via Local Exploration):** hybrid sampling combining global exploration with targeted local search; discovers **1.65×–4.1×** as many unique adversarial positions as adapted combinatorial and learned baselines.
- **Transferability:** Winter↔Floyd errors transfer readily; Stockfish's errors are idiosyncratic. Discovery needs no tablebase or stronger engine — a **proxy oracle** from the engine's own win/draw/loss labels with larger search budget retains most true errors.
- **Audit→repair loop:** fine-tuning Winter's evaluation network on AS-LE discoveries makes it measurably harder to attack (16–26% fewer positions found) at no measurable playing-strength cost (KDD 2027).

### 6.2 THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules

**Authors:** Jin Nakamura, Naoki Takahashi, Yoshihide Sawada, Fumiya Uchiyama, Shota Takashiro, Masanori Koyama, Kohei Hayashi
**Institution:** Third Intelligence, Inc.; The University of Osaka; Hokkaido University; Aichi Sangyo University; The Graduate University for Advanced Studies (SOKENDAI); The University of Tokyo
**arXiv:** [2612.30616](https://arxiv.org/abs/2612.30616) · cs.AI, cs.CL, cs.LG · 2026-12-18

> We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims; it evaluates what agents write, not their internal states. Across four models, errors vary by model and change type; even explicitly reported changes are sometimes misdescribed. To test whether detected errors hinder progress, we resume execution from identical states and histories, with and without a message describing a selected unreported or misreported change. The intervention improves reporting accuracy for the selected changes and increases aggregate level attainment in both Qwen3.8-Max and Opus5, consistent with the diagnosed errors having limited progress at some of the tested points. Code and data are available at https://github.com/third-intelligence/THIRD-ARC.

**Key innovations**
- **Perception audit from action-selection reports:** in ARC-AGI-3 interactive games with unknown rules, controls and goals, automatically labels screen changes and uses an LLM judge to compare them with what agents report — flagging omissions, inaccurate descriptions and unsupported claims (evaluates what agents write, not their internal states).
- **Error taxonomy across four models:** errors vary by model and change type; even explicitly reported changes are sometimes misdescribed.
- **Causal intervention:** resumes execution from identical states/histories with or without a message describing a selected unreported/misreported change — improves reporting accuracy and raises aggregate level attainment in both **Qwen3.8-Max** and **Opus5**.
- **Code/data released:** https://github.com/third-intelligence/THIRD-ARC.

---

## §7 More new-to-wiki papers (one-liners)

Recommendation / IR (all Dec-18 unless noted):

- **Search-Budget Parity Auditing for AutoResearch in Recommender Systems** — `2612.31572` (cs.CL, cs.IR; Zhimei Chen, Mu Chen; WSDM 2027 AutoR2 Oral) — trust in AutoResearch agents' reported gains requires that baselines received the same search effort as the proposed method; builds a search-budget parity audit for RecSys research loops.
- **GReCF: Generative Recommendation via Continuous-Space Collaborative Filtering** — `2612.30575` (cs.IR) — generative recommendation that extrapolates beyond fixed catalogs by aligning generated content with historical preferences in continuous collaborative-filtering space.
- **Degree-Corrected Motif Closure for Graph Contrastive Recommendation** — `2612.30399` (cs.IR) — attacks sparse-interaction sensitivity and popularity bias in graph collaborative filtering via degree-corrected motif closure.
- **Design Debt in Neural Retrieval: Encoders Should Read Like BM25** — `2612.31336` (cs.IR; Erbacher, Formal, Moura Junior, Rulli, Bruch) — argues general-purpose encoders bring generative design choices into retrieval; retrieval relies on coarse-grained matching, so encoders should "read like BM25".
- **Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research** — `2612.30146` (cs.IR; 14 authors) — evaluates RecSys changes on a large-scale regional traffic sandbox instead of random subsampling, since verification in production takes weeks to months.
- **IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory** — `2612.30095` (cs.IR; Zhang, Wei, Chen) — argues cosine-ranked dense embeddings, not memory structure, are the bottleneck for personal recall of rare user-specific identifiers.
- **PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG** — `2612.31845` (cs.IR, Dec-19; Işık, Mishra, Nagesh, Saberi, Wagner) — builds GraphRAG knowledge graphs just-in-time rather than upfront, before observing a query.
- **Exact, Batch-Invariant and Fast Test-Time Query Optimization for Late-Interaction Retrieval** — `2612.31005` (cs.AI) — shows TF32/batch-shape change test-time query-optimization outcomes for late-interaction retrievers, and gives an exact batch-invariant version.
- **Beyond Codebook Uniformity: Triplet-Level Metrics and Triplet-Driven Semantic IDs for Generative Retrieval** — `2612.30455` (cs.AI; EMNLP 2026) — replaces global code-usage uniformity metrics with triplet-level SID metrics and triplet-driven semantic IDs.
- **Personalized Content Generation as Preference Distribution Completion** — `2612.30034` (cs.LG) — frames direct personalized content generation from user behavior as completing a preference distribution from limited observations.
- **Multi-Relational Dependency Recovery via Dual-Level Graph Expansion for Federated Bundle Recommendation** — `2612.30311` (cs.IR) — recovers cross-relation dependencies in federated bundle recommendation where user interactions are distributed across clients.

Sequential / theory / games / LLM one-liners:

- **Latent-R1: Learning Efficient Hybrid Reasoning with Discrete Latent Codes** — `2612.31836` (cs.CL, Dec-19; Wang, Yang, Bai, Vu, Shareghi, Haffari) — hybrid reasoning that uses discrete latent codes to cut chain-of-thought generation cost without specialized mechanisms.
- **A Steel Torrent in the Renaissance: Learning Empire Development in Balanced Civilization VI** — `2612.30046` (cs.AI; Chen, Li) — trained policy and human baseline for *Civilization VI* under community balance mods, rather than LM agents under original rules.
- **Does Regret Matching Converge in Potential Games?** — `2612.30801` (cs.GT, cs.LG; Lin, Qian, Shi, Li) — regret matching / RM+ in finite exact potential games: alternating updates converge to a single Nash equilibrium; simultaneous updates analyzed via squared Nash gap.
- **Obviously Strategyproof Binary Allocation: the Power of Two Directions** — `2612.30975` (cs.GT; Hanrui Zhang) — power and limits of obviously strategyproof mechanisms for binary allocation (who is served and how much each pays).
- **Constant-MMS allocations with subadditive valuations** — `2612.31277` (cs.GT; Feige, Fine) — improves Ω(1/log* n)-MMS to Ω(1)-MMS (specifically 1/8-MMS) for indivisible items with equal entitlements and subadditive valuations.
- **Optimal Sequential Calibration** — `2612.31356` (cs.LG; Georgy Noarov) — exact minimax exponent for sequential binary calibration via the sign-preservation-with-reuse (SPR) game, plus an efficient anytime forecaster attaining it without knowing the exponent.
- **State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions** — `2612.31051` (cs.LG; ICLR 2027) — asks whether the sequence mixer (SSM vs attention vs hybrid) matters for protein-interaction language models and at what scale.
- **TinyCycle: Time-Series Forecasting in 30 Parameters with Closed-Form Fitting** — `2612.30439` (cs.LG) — 30-parameter closed-form long-term forecaster decomposed into structural/cyclic components; 50 pages of analysis.
- **Pirates of America: A Simulated Environment for Evaluating Agentic Systems in Conflict Scenarios** — `2612.31562` (cs.AI; Killian, Ait Alama, Bunescu, Strzalkowski) — adversarial imperfect-information simulator for LLM agents + harnesses in conflict settings; code released.
- **DispatchEvolve: Autonomous Policy Evolution for Industrial Ride-Hailing Dispatch Engines with Multi-Objective Constraints** — `2612.31313` (cs.AI; KDD 2027 Applied Data Science Track) — evolves dispatch policies for scenario-specific gains under coupled business objectives in industrial ride-hailing.
- **Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs** — `2612.30197` (cs.AI) — adaptive runtime supervision for tool-using agents where the same action can be benign in one context and policy-violating in another.

## §8 Cross-references (already in wiki; not repeated)

- **Newest in-wiki CTR/advertising items (unchanged this report):** AIRA / Debate-Distill-Deploy `2612.19625` (12 Dec; LLM-generated PLA titles), Beyond Pointwise Calibration `2612.05056` (3 Dec), CURE `2612.04785` (3 Dec), DNA `2611.25659` (19 Nov); industrial ranking backbones RecFormer `2612.26106` (Tencent Weixin Video Accounts Ads, 16 Dec), GCR `2612.25623` (Meta AI), CaVE `2612.25649` (Walmart Global Tech), STOP `2612.27439` (Walmart Global Tech), GameHook `2612.23903` (USTC/Kuaishou/NUS), FacetRec `2612.19766` (UCAS/XJTLU), RecScale `2612.12107` (UIC/Amazon/Stanford), Geometric Signatures of Compounding Error `2612.14596`.
- **2026-12-21 siblings (`arxiv-ai-search`, `arxiv-daily`, `arxiv-paper-check`)**: covered the Dec-18 wave — LLM4Bid auto-bidding `2612.29837` (PKU/Alibaba Taobao & Tmall/CityU HK/RUC; Taobao A/B +14.92% GMV, +5.75% ROI), ReqSteer `2612.29876`, DEGET `2612.29601`, CRISP `2612.29693`, KNIT `2612.30020`, TRIM `2612.29933`, VJI `2612.29983`, FIRE `2612.29995`, GMAtari `2612.29626`, plus `2610.40403` (bilevel non-truthful auctions), `2611.03386` (procurement FPA) and `2612.06883` (production programmatic-ads assistant), and 100+ further Dec-18/catch-up items — not repeated here.
- **Prior-window auction/mechanism theory already in wiki:** Stochastic GSP `2612.26479` (Booking.com), Ex-Post Clock Auction `2611.39070`, revenue-optimal two-bidder auctions `2611.38727`, AI delegation markets `2612.11839` (Amazon), procurement FPA PoA `2611.03386` (EPFL), AI shoppers `2611.09399`, and earlier prophet-inequality / online-matching papers. This report adds only the three ads/auction/marketplace items in §4.2–§4.4 plus the advertiser-support deployment §4.1.
- **Game-AI items already in wiki:** NPCBank `2612.28679`, RoPlay `2612.29176`, GameEvoBench `2612.28293`, Xatu `2612.20094`, SnookerBench `2612.28594`, Kalah PSPACE `2611.17252`, quantum-assisted CFR `2611.14182`, multiplayer approximate Nash `2611.06076`.

## §9 Dedupe, rejected candidates & flags

- **Dedupe:** all 24 featured IDs and all 22 one-liner IDs are absent from the 12,581 unique arXiv IDs extracted from `wiki/**/*.md` before this report; validated by base-ID (`YYMM.NNNNN`) intersection.
- **Same-day siblings:** none existed on disk at write time (2026-12-22); if a concurrent sibling appears later, reconcile by base-ID intersection as with the 2026-12-21 triple.
- **Rejected-but-strong Dec-19/20 candidates** (not featured for space; all new-to-wiki): `2612.31936` Skill2Env, `2612.31933` verification-stopping asymmetry in coding agents, `2612.31914` mobile traffic spatial-heterogeneity benchmark, `2612.31842` one-step generalization in continuous flows, `2612.31837` layerwise calibration lower bounds for weight quantization, `2612.31834` asynchronous recursive LMs, `2612.31826` what LMs forget when training on themselves, `2612.31822` recursive self-deterioration, `2612.31820` self-distillation initialization, `2612.31817` post-hoc LoRA drift repair, `2612.31812` data ordering in encoder pre-training, `2612.31803` AsOf-θ (compiling time into LM weights), `2612.31800` Stiefel-constrained continual robot learning, `2612.31797` ORAS runahead agent serving, `2612.31772` PICLAlign, `2612.31769` token-budget gating abstention, `2612.31906` GLIM for MILP.
- **Flags:** **CTR dry 16th consecutive report** (see top notes). Metrics are author-reported and not reproduced; abstracts verbatim from the Export API. Five featured papers print no affiliation on PDF p.1 (recorded, not invented). `2612.31168` is primarily `econ.GN` (cross-listed cs.AI/cs.GT/cs.MA) — its 53-page scope includes field data from eBay; `2612.30433` reports its own baseline TOTEM as stronger overall; `2612.30616` evaluates reports, not internal states; `2612.31943`'s MRR@20 is up to 5.4% lower than full softmax on MegaMarket.
