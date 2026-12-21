---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-20)
type: synthesis
created: 2026-12-20
updated: 2026-12-20
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, agents, multi-agent, search-agents, memory, rag, retrieval, ranking, embeddings, recommendation, advertising, ctr, sequential-modeling, online-learning, bandits, games, game-theory, reinforcement-learning, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-20)

**22 featured papers, all new to the wiki** — a **fresh-available leftovers** report from the 2026-12-17 submission wave, plus **five explicitly dated older supplements** (Dec-14–16) for the thin recommendation / advertising / sequential lanes.

**Visibility note up front:** the arXiv Export API was queried on **2026-12-20 ~02:10Z**. The freshest visible submission in the harvested categories is still **`2026-12-17T18:59:59Z`** (`2612.29450`); no Dec-18/19 submissions are API-visible yet. This is weekend/announcement-indexing lag, **not** evidence that nothing was submitted on Dec 18–19. The 2026-12-19 `arxiv-ai-search`, `arxiv-daily`, and `arxiv-paper-check` reports already covered much of the Dec-17 wave; same-day siblings `2026-12-20 arxiv-daily` (40 IDs: 24 in-window + 16 older) and `arxiv-paper-check` (36 picks) cover many more. This report dedupes against the whole `wiki/` tree (including both same-day siblings) and features **22 remaining new-to-wiki papers: 17 dated 2026-12-17 + 5 dated 2026-12-14–16**, with **zero ID overlap** with either same-day sibling's featured set.

| Lane | Papers | Sections |
|------|--------|----------|
| LLMs, agents, memory & reasoning | 10 | §1.1–§1.10 |
| Recommendation, retrieval, ranking & embeddings | 3 | §2.1–§2.3 |
| Advertising & CTR | 1 | §3.1 |
| Sequential modeling, online learning, bandits & RL | 5 | §4.1–§4.5 |
| Games, game theory & RL | 3 | §5.1–§5.3 |

Four honest notes up front:

- **CTR: still zero new dedicated papers (14th consecutive dry report).** Keyword lanes for click-through / CTR prediction returned **0 new Dec-14→17 hits**; the newest in-wiki CTR hits remain AIRA `2612.19625` (12 Dec), `2612.05056` (3 Dec), CURE `2612.04785` (3 Dec), and DNA `2611.25659` (19 Nov). The single §3 item here is ad-measurement adjacent, not a CTR model: **Bayesian marketing-mix ROI recovery** (§3.1, Dec-14 supplement). The Dec-17 LLM-persona study using **Google Ads click outcomes** (`2612.27857`) is featured by same-day sibling `arxiv-paper-check.md` and cross-referenced in §6 rather than duplicated.
- **No new dedicated ad-ranking, auction, auto-bidding, or pacing paper** in this slice. Auction/mechanism work from Dec-16 (`2612.26479` Stochastic GSP, `2612.16098` CUPA) and the same-day siblings' ads/auction items are already in the wiki and are cross-referenced in §6.
- **Recommendation / IR is mostly IR-adjacent, not classic RecSys.** The Dec-17 leftovers in §2 are a compact multimodal embedding model, enterprise ranking, and an LLM-built job-recommendation KG (Dec-14 supplement); grounded-resolution mediation and graph-grounded LMs appear in §1.8–§1.9. Dedicated generative-recommendation / CTR / ranking work from the same wave (Distinct Semantic IDs `2612.27569`, ROCC `2612.28417`, QMMR `2612.28510`) was already featured by the same-day siblings `arxiv-daily` / `arxiv-paper-check` (cross-ref §6).
- **Sequential / online learning is a mix of systems, theory, and sequential decision-making; games are theory/RL rather than commercial games.** Of the five §4 papers, three are fresh Dec-17 items (millisecond CPU hybrid next-token prediction, low-rank MDP PAC learning, LLM-guided Bayesian optimization restarts); hybrid-LM memory (Dec-15) and sequential calibration (Dec-16) are dated supplements. The three §5 items are prophet inequalities, stationary online matching, and hierarchical offline MARL (AAAI 2027) — no NPC / commercial-game paper in this slice (prior NPCBank / LLMCon / RoPlay coverage is cross-referenced).

## Summary table

| # | Lane | Paper | Institution | One-line |
|---|------|-------|-------------|----------|
| 1 | LLM agent / search | Training at the Capability Frontier (Cirrus-Search-35B) | Georgia Tech, Google Cloud AI, Google Research | Self-improving search agent via two policy-guided task-synthesis loops + local 645M-doc environment; SFT 46.8% → RL 69.6% → 73.1% internal, BrowseComp live 85.6% |
| 2 | LLM RL / reasoning | FORGE: Forging Obstacles into Reasoning via Guided Exploration | Fudan Univ., Tencent Youtu Lab, Shanghai Jiao Tong Univ. | Turns failed-prefix impasses into intermediate subproblems to recover GRPO's all-incorrect-group signal; +5.05 Pass@1 / +12.18 Pass@32 over post-trained Qwen3.5-4B |
| 3 | Agent world model | MosaicPFN: Behavioral Operator Tables for Agent World Modeling | Hong Kong Baptist University | Frozen PFN predicts missing rows of per-object behavioral lookup tables and object interactions in one forward pass; mean NLL 0.3749 vs 1.0070 baseline |
| 4 | LLM agent training | When Predicting the Environment Hurts Control | Peking Univ., HIT Shenzhen, CASIA, Beihang Univ., Dalian Univ. of Technology | Observation prediction can hurt closed-loop control via token-pooling loss imbalance and misaligned targets; decoupled token averages + aligned targets; pooled loss −14.05 pp ScienceWorld |
| 5 | Agent memory / provenance | Substrate Before Synthesis: Facts, Abstractions, Perspectives, and Goals as a Provenance-Typed Memory for Agent Continuity | Aquilo Solution.S GmbH | Typed FAP+G memory (Facts/Abstractions/Perspectives/Goals) with verbatim evidence links; judge shifts 2.0–8.4 pp, prompt 40,620→2,274 tokens, BEMULA retraction audit |
| 6 | Full-duplex voice agents | Project Alicization Technical Report: Building ALICE | Project Alicization Team (no institution printed) | Modular full-duplex voice companion with speculative speech, ACP delegation to Claude Code/Codex, CPU memory, expressive TTS; FDB interruption 90.5%, p50 first audio 0.589 s |
| 7 | Tool-use agents / efficiency | ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents | Seoul National University | Prompt-only CodeAct extension fuses observation-resolved operations and defers unresolved ones; 27–78% fewer steps, up to 50% lower per-task cost, 86% fewer over-fusions |
| 8 | Grounded agents / source inconsistency | Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution | Università della Svizzera italiana | Defines Source Inconsistency (SOIN) and documents recognition–behavior gap; training-free pre-action check raises conflict-case grounded success to 62.51–100% (ICLR 2027) |
| 9 | Graph-grounded LLMs | Graph Evidence Is Not Text Evidence | National University of Singapore | Formalizes serialization structural invariance; DeepSeek-V4-Flash 98.9% accuracy but isomorphism consistency drops .969→.701 under semantic relabeling, only 72.9% correct answers survive |
| 10 | LLM architecture | Loop-PNN: Recurrent Depth for Physics-Based Oscillator Networks | Nanjing Qimeng Xinghui Technology (DreamStarPaint) | Shared 8-operator complex-oscillator core looped K times with Kuramoto halting; 7.93M params, clean held-out poetry NLL 1.5160; exposes invalid 0.0941 memorization metric (Dec-16) |
| 11 | Multimodal embeddings | WorldSeek-Embedding-Mini | WorldSeek-AI Team (no institution printed) | 0.44B text–image embedding in 196.2 MB via grid-native 3/4-bit distillation; MMEB-V2 60.8 Hit@1 (+3.5 over bf16 source at 22% storage); Apache 2.0 |
| 12 | Job recommendation / KG | Automated Knowledge Graph Construction for Job Recommendation | Maastricht Univ., IT University of Copenhagen | LLM-generated KGs (3 LLMs × 3 prompts) for GNN job recommendation beat text-only ranking baselines; fairness varies by configuration (Dec-14) |
| 13 | Enterprise ranking / LLM | SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis | Zhejiang Univ., Ningbo Angel Investment Guidance Fund, Ningbo Qifu Network | Regional-scale enterprise ranking + SQL consultation agent; 150K+ firms scored; MVER 92.3% Recall@100 (+7.7 pp over LambdaMART), mean hidden-positive rank 72.4→59.3 (BESC 2026) |
| 14 | Advertising measurement | Spending patterns, panel size, and ROI recovery in Bayesian marketing mix models | Blend360, KU Leuven, Stellenbosch Univ. | Always-on MMM total ROI bias −9.7% vs mROI −2.0%; four-week blackout cuts ROI bias to −3.6% (~tripling regions) and reduces saturation-prior sensitivity (Dec-14, simulation) |
| 15 | Next-token prediction / memory | Accuracy within a Millisecond: Hybrid Memory-Based and Neural Next-Token Prediction on One CPU Core | Utrecht University | Decision-tree + 83.7M hidden-state nearest-neighbour memories restrict frozen 14M-param transformer output layer; 0.333 accuracy at 0.76 ms / 48 mJ per token on one CPU core |
| 16 | RL theory / PAC learning | Near-optimal PAC Learning for Low-rank MDPs | University of Kentucky | Uncertainty-marking algorithm with MLE-only oracle and polynomial computation; Õ(H³dA log|Θ|/ε²) homogeneous / Õ(H⁴dA log|Θ|/ε²) inhomogeneous episodes matching lower bounds (ICLR 2027) |
| 17 | Sequential decision / Bayesian optimization | Don't Put All Your Trust in One Bucket: Support-Preserving LLM-Guided Restarts for High-Dimensional Bayesian Optimization | Shanghai AI Laboratory, Zhejiang Univ., HIT, SJTU, China Univ. of Petroleum (Beijing) | Bucket-TRBO uses LLMs only to propose exploration buckets/restarts while surrogate/acquisition/trust-region stay observation-grounded; global exploration hitting-probability floor; five benchmarks (AAAI 2027) |
| 18 | Hybrid LMs / memory | Compute, Commit, Retrieve: How Recurrent Computation Reaches Attention Memory in Hybrid Language Models | Princeton University | Recurrent blocks compute → attention writes KV → query retrieves; KV-only counterfactuals preserve 70–93% of prefill shift; rewriting 4 tokens' KV recovers 84–93% of edited answers (Dec-15) |
| 19 | Sequential calibration | The Exponent of Sequential Calibration Against Adaptive and Oblivious Adversaries | Affiliation not printed (USTC email only) | Same minimax exponent for adaptive and oblivious adversaries; 0.5711468219 < E ≤ 3000/4703; Lean 4 formalization + rational certificates (Dec-16) |
| 20 | Prophet inequalities | Sharp 1/n Convergence Rates in Prophet Inequalities | The University of Hong Kong | Exact i.i.d. leading constant C_iid≈0.2435486590 + log/n² term; random-order R_n−ρ=Θ(1/n); order-selection limsup bound |
| 21 | Online matching | Beyond Maximum Entropy in Stationary Online Matching | University of Leeds, Southwest Jiaotong Univ. | First general-graph stationary online matching guarantee ≥0.3718 per active edge; proves max-entropy 0.3660 conjecture; upper bound 0.3742 |
| 22 | Offline MARL / hierarchy | Policy-Guided Latent Subgoal Learning (PGLS) | Zhejiang Univ., Zhejiang Lab | Fixes HIQL-CTDE's local-subgoal supervision gap with centralized advantage-weighted regression + low-level policy guidance; 45 MangoBench AntMaze/AntSoccer configs (AAAI 2027) |

## Method

- **Source:** arXiv Export API (`export.arxiv.org/api/query`) over HTTPS, queried **2026-12-20 ~02:10Z**. Category sweeps sorted by `submittedDate` descending (`cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.MA`, `cs.GT`; 500 entries each), plus targeted keyword lanes for CTR, recommendation, advertising/auctions, and games → **4,208 unique harvested entries**.
- **Visibility / window:** freshest API-visible submission is **`2026-12-17T18:59:59Z`** (`2612.29450`); **no Dec-18/19 submissions are visible** at query time (weekend/indexing lag, not a claim of zero submissions). Featured set = **17 fresh Dec-17 new-to-wiki leftovers + 5 older dated supplements (Dec-14–16)** for thin rec/ads/sequential lanes; older items carry explicit dates in their headings/notes.
- **Dedupe:** base ID (`YYMM.NNNNN`, including `vN`-suffixed citations) checked against the whole `wiki/` tree, including both same-day siblings `2026-12-20 arxiv-daily.md` (40 IDs) and `2026-12-20 arxiv-paper-check.md` (36 picks) and the 2026-12-19 digests; **0 overlap** with either same-day sibling's featured set for the 22 picks. Earlier overlap with `arxiv-paper-check` (7 papers: `2612.28175`, `2612.28833`, `2612.28510`, `2612.27857`, `2612.28113`, `2612.28430`, `2612.28764`) was resolved by replacing those entries with other new-to-wiki Dec-17 papers; they are now cross-referenced in §6. Counts at selection: **4,208** unique harvested; **3,004** new-to-wiki after the daily sibling, of which **347** dated 2026-12-17 and **1,046** dated 2026-12-14→17. Rejected in-wiki / sibling items are listed in §6–§7.
- **Affiliations:** taken from the **PDF first page** via PyMuPDF, checked individually; never inferred from author emails. **Not printed on arXiv** (recorded as such): `2612.28911` (only "Project Alicization Team" + project links), `2612.26869` (author email at USTC only), `2612.28382` (WorldSeek-AI Team, no institution). PDF-checked affiliations for the remaining picks: `2612.28614` Aquilo Solution.S GmbH; `2612.28010` Seoul National University; `2612.28658` Università della Svizzera italiana; `2612.28930` Utrecht University; `2612.28975` University of Kentucky; `2612.28041` Shanghai AI Laboratory / Zhejiang Univ. / HIT / SJTU / China Univ. of Petroleum (Beijing).
- **Abstracts** are quoted verbatim from the Export API (whitespace normalized, LaTeX preserved as returned). **All metrics are author-reported**; no experiments were re-run and only p.1 was inspected for affiliations.
- **Temporary caches:** PDFs and JSON caches were kept only in the pre-authorized session temp directory and deleted after use; **no `raw/` changes**, no temp files outside the approved directory.

---

## §1 LLMs, Agents, Memory & Reasoning

### 1.1 Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

**Authors:** Siqi Miao, Xuehan Xiong, Youbao Tang, Bo Wu, Pan Li, Ting Yu
**Institution:** Georgia Institute of Technology; Google Cloud AI; Google Research
**arXiv:** [2612.28290](https://arxiv.org/abs/2612.28290) · cs.AI, cs.LG · 2026-12-17 · Fresh Dec-17

> Search lets agents investigate questions beyond their training data by combining evidence across pages. Post-training can teach agents to retain findings over long searches, judge when the evidence supports an answer, and choose tools and queries to fill gaps. Developing these skills, however, requires repeated, potentially costly searches and questions that remain challenging as the agent improves. We therefore train Cirrus-Search-35B from Qwen3.5-35B-A3B, using its own searches to refine the questions it trains on next. To reduce costs, we build a local environment that approximates live web search over 645 million documents so the agent can generalize to live search. During question synthesis, evidence graphs from hyperlinked Wikipedia articles supply clues, and local searches gauge question difficulty. We propose two synthesis loops for different training stages. A high-throughput loop screens drafts in batches, while a verification-guided loop checks each clue against its source. We use easier questions from the first loop for a cold start with SFT, then use asynchronous RL on harder questions. During RL, our outcome-gated reward credits only correct answers, based on how fully the final report covers graph-derived claims and how well context compression preserves those supported by evidence gathered so far. On our internal evaluation set, the first RL round raises accuracy from 46.8% after SFT to 69.6%. After the updated policy guides further synthesis, a second RL round brings it to 73.1%. Cirrus-Search-35B achieves 95.5% on fixed-corpus BrowseComp-Plus. With live search, it scores 85.6% on BrowseComp, 55.4% on text-only HLE with tools, and 88.0% on DeepSearchQA, placing it among the leading search agents with at most 35B parameters. Its multi-agent configuration, Cirrus-Search-35B-M, raises these scores to 89.1%, 59.4%, and 90.9%, respectively, rivaling many frontier models.

**Key innovations**
- **Policy-guided question synthesis from the agent's own searches:** hyperlinked Wikipedia evidence graphs supply clues, and local searches measure difficulty; a high-throughput batched loop produces easier cold-start questions while a verification-guided loop checks each clue against its source for harder RL questions.
- **Cheap local search environment over 645M documents** so the 35B model can train locally and transfer to live web search.
- **Outcome-gated RL reward** credits only correct answers, scaled by report coverage of graph-derived claims and by how well context compression preserves evidence gathered so far; SFT→async RL→updated-policy synthesis→second RL gives **46.8% → 69.6% → 73.1%** on the internal set.
- **Strong reported search scores:** BrowseComp-Plus 95.5%, live BrowseComp 85.6%, text-only HLE with tools 55.4%, DeepSearchQA 88.0% (multi-agent variant: 89.1 / 59.4 / 90.9).

### 1.2 FORGE: Forging Obstacles into Reasoning via Guided Exploration

**Authors:** Shuyang Jiang, Wei Liu, Peixian Chen, Weibo Gu, Xing Sun, Qiang Lin, Ya Zhang, Yanfeng Wang, Yu Wang
**Institution:** Fudan University; Tencent Youtu Lab; Shanghai Jiao Tong University
**arXiv:** [2612.27975](https://arxiv.org/abs/2612.27975) · cs.AI, cs.CL · 2026-12-17 · 53 pages

> Group Relative Policy Optimization (GRPO) loses its learning signal on all-incorrect groups because every attempt receives the same reward. Yet 89.1% of the failed prefixes we audited contain enough mathematical progress to identify a concrete intermediate subproblem. Building on this finding, we propose FORGE (Forging Obstacles into Reasoning via Guided Exploration), a self-guided reinforcement learning paradigm in which a single policy uses its own failed attempts to recover a learning signal on all-incorrect problems. The policy turns the impasses in its failed attempts into intermediate questions without access to reference solutions or target answers, then uses those questions to reattempt the original problem. Because several attempts can point to the same subproblem, semantic selection gives distinct subproblems priority over repeated formulations when choosing groups for solver training. When verification against the original answer identifies both correct and incorrect retries for a subgoal, the resulting reward contrast trains the solver and rewards the hinter for proposing that subgoal. In controlled 350-step comparisons from Qwen3.5-4B-Base, FORGE outperforms GRPO, DAPO, and reference-guided HATCH and SAGE in both Pass@1 and Pass@32. Using within 20K open-source problems and 500 training steps, FORGE surpasses the official post-trained Qwen3.5-4B by 5.05 percentage points in Pass@1 and 12.18 percentage points in Pass@32 across seven competition, Olympiad, and research-level mathematical benchmarks.

**Key innovations**
- **Diagnoses GRPO's zero-gradient all-incorrect groups** and audits failed prefixes: **89.1%** contain enough progress to identify a concrete intermediate subproblem.
- **Self-guided subgoal recovery:** the policy converts its own impasses into intermediate questions (no reference solution/answer), reattempts the original problem, and uses semantic selection to prioritize distinct subproblems over repeated formulations.
- **Contrastive hinter + solver reward:** when original-answer verification finds both correct and incorrect subgoal retries, the contrast trains the solver and rewards the hinter for proposing useful subgoals.
- **Reported gains from Qwen3.5-4B-Base:** beats GRPO, DAPO, and reference-guided HATCH and SAGE in 350-step comparisons; with ≤20K open-source problems and 500 steps beats official post-trained Qwen3.5-4B by **+5.05 Pass@1 / +12.18 Pass@32** across seven math benchmarks.

### 1.3 MosaicPFN: Behavioral Operator Tables for Agent World Modeling

**Authors:** Hongjun Xu, Jiaxin Bai
**Institution:** Department of Computer Science, Hong Kong Baptist University
**arXiv:** [2612.28765](https://arxiv.org/abs/2612.28765) · cs.AI, cs.LG · 2026-12-17 · 32 pages
**Note:** Project page: `hkbu-knowcomp.github.io/MosaicPFN/` · Code: `github.com/HKBU-KnowComp/MosaicPFN`

> Interactive agents need environment models that predict how actions change a partially observed world, infer the rule governing each object, and reuse those rules in new layouts. A program can explain interactions in one layout without separating each object's rule from its connections to other objects. When states, inputs, and outputs are finite, we can express the local rule as an equivalent lookup table indexed by the object's current state and input. Inferring the rule then amounts to predicting the missing rows of this behavioral operator table from a partial trace. We introduce MosaicPFN (Mechanism-Oriented System Analysis and In-Context Composition), a prior-data fitted network pretrained on synthetic systems of interacting objects. In one forward pass, the frozen network predicts missing observations and table rows while inferring which objects influence one another and which table each object follows. Across 16 forward benchmark cells, MosaicPFN-M far outperforms external baselines, with a mean negative log-likelihood of 0.3749 versus 1.0070 for the strongest external learned baseline. In a four-domain transfer test, filling a designated blank with a table inferred from another layout improves target-object prediction for MosaicPFN-M in every domain. The largest gains over a mismatched source occur in Aliased Physics and Synthetic Autumn.

**Key innovations**
- **Behavioral operator tables:** for finite states/inputs/outputs, represents each object's local rule as a lookup table and frames rule inference as predicting the table's missing rows from a partial trace.
- **One-pass frozen prior-data fitted network (PFN)** pretrained on synthetic interacting-object systems; simultaneously predicts missing observations/table rows and infers object influence and table assignment — no per-task retraining.
- **Transfer by table reuse:** filling a blank in one layout with a table inferred from another layout improves target-object prediction in all four domains; largest gains over mismatched sources in Aliased Physics and Synthetic Autumn.
- **Reported fit:** mean NLL **0.3749** vs **1.0070** for the strongest external learned baseline across 16 forward benchmark cells.

### 1.4 When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents

**Authors:** Zihang Yu, Ruitong Liu, Siyuan Li, Junyu Lin, Yuxuan Tian, Xiaocen Liu, Lai Wei
**Institution:** Peking University; Harbin Institute of Technology, Shenzhen; Institute of Automation, Chinese Academy of Sciences; Beihang University; Dalian University of Technology
**arXiv:** [2612.28456](https://arxiv.org/abs/2612.28456) · cs.AI, cs.CL · 2026-12-17 · 16 pages

> Predicting environment observations alongside actions lets multi-turn LLM agents internalize world dynamics without external simulators, yet it can sharply degrade closed-loop control. We show that whether observation supervision helps or hurts control depends on two factors: loss normalization across asymmetric token lengths and target alignment with executed actions. First, sequence-level token pooling weights observations over actions by their length ratio. When action cross-entropy stays unsaturated, inflated near-orthogonal observation gradients can crowd out action updates through AdamW's shared second moments. Second, independently of scalar weights, misaligned or high-surprisal observation targets degrade execution or action legality even after action fitting saturates. In development experiments across ScienceWorld, ALFWorld, and InterCode-SQL, we find that decoupling action and observation averages restores long-observation control and avoids severe reinforcement-learning drift and malformed syntax. Across 1,509 pre-registered sealed tasks, we confirm two key empirical predictions. Pooled loss lowers three-seed ScienceWorld success by 14.05 percentage points, while aligned targets beat same-database mismatches on unseen SQL databases by 4.48 percentage points; three remaining contrasts are non-significant. Our findings suggest that effective joint supervision should pair decoupled token averages with causally aligned observation targets.

**Key innovations**
- **Two mechanisms for why observation prediction can hurt control:** sequence-level token pooling overweights long observations over short actions (near-orthogonal observation gradients crowd action updates through AdamW's shared second moments), and misaligned/high-surprisal observation targets degrade action legality independently of loss scale.
- **Fix:** decouple action and observation token averages and use observation targets causally aligned with executed actions — restores long-observation control and avoids RL drift and malformed syntax in ScienceWorld, ALFWorld, InterCode-SQL.
- **Pre-registered sealed evaluation (1,509 tasks):** pooled loss lowers three-seed ScienceWorld success by **14.05 pp**; aligned targets beat same-database mismatches on unseen SQL databases by **+4.48 pp**; the authors note three remaining contrasts are non-significant.

### 1.5 Substrate Before Synthesis: Facts, Abstractions, Perspectives, and Goals as a Provenance-Typed Memory for Agent Continuity

**Authors:** Heinrich von Helmolt
**Institution:** Aquilo Solution.S GmbH, Germany
**arXiv:** [2612.28614](https://arxiv.org/abs/2612.28614) · cs.AI, cs.CL · 2026-12-17 · 23 pages
**Note:** Code, benchmark results and reproducibility package: `github.com/Aquilo-Solution-S/proxiima-bench/tree/v0.1.0`

> What should an agent keep when its context resets? We propose substrate before synthesis, a design principle that preserves observations verbatim and links each conclusion to its evidence. Proxiima implements this principle in a typed memory model (FAP+G) that distinguishes recorded Facts, derived Abstractions, attributed Perspectives, and Goals. We test how well agents retrieve Facts, whether Abstractions help locate them, and what agents still disclose after related records are removed. Across 15 pre-specified question-answering runs on LongMemEval-S and LoCoMo, changing the judge alone shifted accuracy by 2.0-8.4 percentage points. On LoCoMo, our primary judge (Codex) scored Haiku 5.5 at 83.57% with 20 retrieved turns and 75.06% with the full captioned transcript. Retrieval reduced the mean prompt length from 40,620 to 2,274 tokens. The two pipelines used different prompts, and lexical overlap metrics favored the full transcript. Switching to Sonnet 5.5 over the same stored Facts improved accuracy on both benchmarks without re-ingestion. At a limit of 26 retrieved items, using session summaries only to locate source turns yielded no reliable advantage over searching the Facts directly. On BEMULA lite, Proxiima retracted all 165 listed descendants of the targeted Facts. Among 69 eligible responses, the Haiku judge flagged 28 disclosures of forgotten information and the Sonnet judge flagged 23. These results support verbatim retrieval as a baseline for evaluating synthesis. Whether preserving Perspectives and Goals improves decisions across context resets remains an open question.

**Key innovations**
- **"Substrate before synthesis" design principle:** preserve observations verbatim and link every conclusion to its evidence; Proxiima implements a typed **FAP+G memory** distinguishing recorded Facts, derived Abstractions, attributed Perspectives, and Goals.
- **Tests retrieval vs synthesis:** 15 pre-specified QA runs on LongMemEval-S and LoCoMo; changing the judge alone shifts accuracy by **2.0–8.4 pp** (judge sensitivity is a first-class result); on LoCoMo (Codex judge) Haiku 5.5 scores 83.57% with 20 retrieved turns vs 75.06% with the full captioned transcript; retrieval cuts mean prompt from **40,620 → 2,274 tokens**.
- **Fact-store transfer + retrieval ablation:** switching to Sonnet 5.5 over the same stored Facts improves both benchmarks without re-ingestion; using session summaries only to locate source turns gives no reliable advantage over direct Fact search at 26 retrieved items; authors note the pipelines used different prompts and lexical overlap favored the full transcript.
- **Retraction / disclosure audit:** on BEMULA lite Proxiima retracts all 165 listed descendants of targeted Facts; across 69 eligible responses the Haiku judge flags 28 disclosures of forgotten information (Sonnet: 23); whether preserving Perspectives and Goals helps decisions across resets remains open.

### 1.6 Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech

**Authors:** Project Alicization Team, Xiangxiang Ji, Chang Zeng, Xuan Shi, Junqing Ma, Chuanbo Hua, Xuehao Yang, Jun Liu, Xiaolong Lin
**Institution:** Not printed on arXiv (only "Project Alicization Team" and project links; no institutional affiliation listed)
**arXiv:** [2612.28911](https://arxiv.org/abs/2612.28911) · cs.SD, cs.AI, cs.CL · 2026-12-17
**Note:** Code: `github.com/kkcc-1/Alicization` (Apache-2.0 runtime) · speech weights: `huggingface.co/kkcc-x/Alice-Live` (non-commercial)

> Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent Client Protocol (ACP). On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest reported scores on interruption response (90.5%), disfluent tool pass@1 (72.0%), and live dialogue (4.212/5, official Gemini-2.5-Flash judge), with 0.589 s p50 first audio on answered turns. With thinking on, it scores 96.4% on Big-Bench Audio. Swapping in the DeepSeek API for one submitted trial averages 83.4% across domains on all 278 $\tau$-Voice v1 tasks. Offline, adding a Qwen3-Omni-30B-A3B-Instruct branch (ALICE-Omni) averages 74.3% across MMAU, MMAR, and MMSU and reaches 52.2% on AudioMC. ALICE Memory Fast runs on CPU with zero online LLM calls (26.5 ms p50), reaching 77.08% on LoCoMo10 with GPT-4o-mini and 81.23% with GPT-4.1-mini. In live trials, ALICE passes all 40 proactive cases compared with 45.0% for a matched ablation. ALICE TTS raises trilingual emotion2vec+ accuracy from 5.0-17.9% to 68.1-82.1% and lifts Chinese and English CV3-Eval Omni emotion accuracy by 12.7 and 8.7 pp, keeping untagged cloning similarity within 0.005 of stock. The Apache-2.0 runtime is on GitHub (https://github.com/kkcc-1/Alicization) and non-commercial speech weights are on Hugging Face (https://huggingface.co/kkcc-x/Alice-Live).

**Key innovations**
- **Modular full-duplex voice runtime:** speculative speech drafting, external writes held until the user yields the floor, and delegation of long-running jobs to Claude Code/Codex via the Agent Client Protocol (ACP).
- **Full-Duplex-Bench v1–v3 scores reported:** interruption response 90.5%, disfluent tool pass@1 72.0%, live dialogue 4.212/5 (Gemini-2.5-Flash judge), p50 first audio 0.589 s; Big-Bench Audio 96.4% with thinking on; DeepSeek-API variant averages 83.4% across all 278 τ-Voice v1 tasks.
- **Companion memory and speech:** CPU-only ALICE Memory Fast (26.5 ms p50, zero online LLM calls) reaches 77.08%/81.23% on LoCoMo10 with GPT-4o-mini/GPT-4.1-mini; ALICE-Omni averages 74.3% across MMAU/MMAR/MMSU and 52.2% AudioMC; live trials pass 40/40 proactive cases vs 45.0% matched ablation; ALICE TTS raises trilingual emotion accuracy from 5.0–17.9% to 68.1–82.1% with cloning similarity within 0.005 of stock.

### 1.7 ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents

**Authors:** Hyunwoo Jung, Sieun Park, Minkyu Shim, Youngki Lee
**Institution:** Seoul National University, Seoul, South Korea
**arXiv:** [2612.28010](https://arxiv.org/abs/2612.28010) · cs.CL, cs.AI, cs.SE · 2026-12-17 · 25 pages

> A multi-step tool-use LLM agent must end a step before any operation with an observation dependency: it cannot determine how it uses an intermediate result until it observes that result. Existing agents such as vanilla CodeAct satisfy this dependency only implicitly: they stop after every short block of code and pay for a new round of model reasoning at every stop. Fusing regardless removes those stops, but the agent then acts on evidence it has not seen. We introduce ODFuse, a prompt-only extension of CodeAct agents that constructs each execution step according to observation dependency: it fuses observation-resolved operations and defers unresolved ones until their required evidence has been observed. On two popular tool-use benchmarks (AppWorld and MCP-Universe) with four backbones, ODFuse takes 27-78% fewer steps than vanilla CodeAct, which cuts per-task cost by up to 50% in most settings at a limited loss of accuracy. It also commits 86% fewer over-fusions on average than an agent that fuses regardless, on the benchmark where that agent errs most.

**Key innovations**
- **Formalizes observation dependency in tool-use agents:** an operation that consumes an intermediate result cannot run until that result is observed; vanilla CodeAct stops after every short code block and pays a fresh model-reasoning round, while fuse-regardless removes stops but acts on unseen evidence.
- **ODFuse prompt-only extension of CodeAct:** constructs each execution step by observation dependency — fuses observation-resolved operations and defers unresolved ones until required evidence has been observed; no training or model changes.
- **Reported efficiency:** on AppWorld and MCP-Universe with four backbones, **27–78% fewer steps** than vanilla CodeAct, cutting per-task cost by up to **50%** in most settings at limited accuracy loss, and committing **86% fewer over-fusions** on average than a fuse-regardless agent on its worst benchmark.

### 1.8 Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution

**Authors:** Mohan Li, Chengyu Yu, Martin Gjoreski, Marc Langheinrich
**Institution:** Università della Svizzera italiana, Switzerland
**arXiv:** [2612.28658](https://arxiv.org/abs/2612.28658) · cs.AI · 2026-12-17 · 39 pages
**Note:** Published as a conference paper at ICLR 2027

> Agents routinely combine heterogeneous information, including user instructions, external web observations, and agent-maintained state, to make decisions. These sources can disagree in ways that leave no principled basis for privileging one source from the available evidence. Existing work typically assumes a predefined correct source, an authority hierarchy, or an adversarially injected signal; less studied is the broader case where multiple plausible sources support incompatible decision-relevant claims and the conflict remains unresolved at decision time. We term this problem Source Inconsistency (SOIN) and study whether agents can recognize it, how they behave when it remains unresolved, and whether explicit SOIN checking can improve grounded resolution. Across five models and controlled web-agent settings, we find a pronounced recognition--behavior gap: explicit SOIN detection reaches up to 100.00%, yet spontaneous resolution remains low, with agents instead showing systematic, source-dependent commitment. We introduce a training-free, model-agnostic pre-action mechanism that explicitly checks for SOIN and makes the checking result available to downstream mediation. In conflict cases, providing the full checking result raises grounded task success to 62.51--100.00%, reaching 99.13--100.00% for four of the five models, while success on no-conflict cases remains 98.82--100.00% and performance approaches the oracle condition for most models. The same recognition--behavior gap and intervention benefit persist when DOM-derived and visual observations disagree. Taken together, these results establish unresolved source inconsistency as a distinct reliability problem for agents and show that explicit SOIN checking provides a practical bridge from conflict recognition to grounded resolution.

**Key innovations**
- **Defines Source Inconsistency (SOIN):** multiple plausible sources (user instructions, external web observations, agent-maintained state) support incompatible decision-relevant claims with no principled basis for privileging one; distinct from predefined-authority or adversarial-injection settings.
- **Documents a recognition–behavior gap** across five models and controlled web-agent settings: explicit SOIN detection reaches up to **100%**, but spontaneous resolution remains low and agents exhibit systematic source-dependent commitment.
- **Training-free, model-agnostic pre-action mediation:** explicitly checks for SOIN and exposes the check result to downstream mediation; in conflict cases full checking raises grounded task success to **62.51–100%**, reaching **99.13–100%** for four of five models, while no-conflict success stays **98.82–100%** and approaches oracle for most models; the same gap/benefit persists when DOM-derived and visual observations disagree.

### 1.9 Graph Evidence Is Not Text Evidence: Serialization Faithfulness as Structural Invariance in Graph-Grounded Language Models

**Authors:** Lifan Hu
**Institution:** Department of Computer Science, National University of Singapore
**arXiv:** [2612.28303](https://arxiv.org/abs/2612.28303) · cs.CL · 2026-12-17 · 5 pages
**Note:** Published at the 1st Workshop on Grounding Language Models (GroundLM 2026)

> Graph-grounded language models are usually evaluated by answer accuracy, yet a serialized prompt is a string representation of a graph rather than the graph itself. We argue that faithful graph-grounded reasoning requires the composed predictor $F_θ\circ z$ to be well-defined on graph-query equivalence classes: structurally equivalent graph-query pairs should induce the same prediction regardless of textual realization. We formalize this as a structural invariance property, decompose unfaithfulness into syntactic instability, semantic interference, and distractor susceptibility, and introduce corresponding diagnostics. On controlled graph reasoning tasks, DeepSeek-V4-Flash achieves 98.9% accuracy and near-perfect syntactic stability ($\mathrm{FS} = .975$), yet its isomorphism consistency drops from $.969$ to $.701$ under semantic-name relabeling ($Δ_{\mathrm{sem}} = .268$); only 72.9% of originally correct answers survive this transformation. Across four model families, we observe targeted semantic interference in high-accuracy models, broad unfaithfulness in weaker models, and near-perfect invariance as a capability ceiling. A graph-grounded LLM can be accurate without being structurally faithful: its predictions may fail to remain invariant under graph-equivalent textual relabelings.

**Key innovations**
- **Formalizes serialization faithfulness as structural invariance** on graph-query equivalence classes: structurally equivalent graph-query pairs should induce identical predictions regardless of textual realization; decomposes unfaithfulness into syntactic instability, semantic interference, and distractor susceptibility.
- **Diagnostics + controlled graph-reasoning tasks** reveal that high answer accuracy can mask structural unfaithfulness: DeepSeek-V4-Flash hits 98.9% accuracy with syntactic stability 0.975, but isomorphism consistency drops **0.969 → 0.701** under semantic-name relabeling (Δ_sem 0.268) and only **72.9%** of originally correct answers survive.
- **Cross-family pattern:** targeted semantic interference in high-accuracy models, broad unfaithfulness in weaker models, and near-perfect invariance as a capability ceiling across four model families.

### 1.10 Loop-PNN: Recurrent Depth for Physics-Based Oscillator Networks

**Authors:** Yue Zhang
**Institution:** Nanjing Qimeng Xinghui Technology Co., Ltd. (DreamStarPaint)
**arXiv:** [2612.26501](https://arxiv.org/abs/2612.26501) · cs.AI, cs.LG · 2026-12-16 · Dec-16 supplement
**Note:** Code & reproduction scripts: `github.com/xuanxixue/AetherPoem-PNN` (Apache-2.0; paper CC BY 4.0) · weights: `modelscope.cn/models/DreamStarPaint/AetherPoem-PNN`

> We introduce Loop-PNN, a recurrent-depth extension of physics-based neural networks (PNNs) that replaces stacked independent layers with a pre-projection + shared physical core looped K times + post-projection topology. Dynamics follow a unified state equation over a complex-valued oscillator field, realized by an eight-operator physics core: coherence kernel, Boltzmann occupancy, Lorentz resonance, soft causal mask, retarded phase, standing wave, resonance nonlinearity, and energy normalization. Causality is structural -- the causal kernel is merged into the softmax logits, so the loss gradient w.r.t. future inputs vanishes by construction. A Kuramoto order parameter serves as a physical halting signal, replacing learned gates. On a Chinese classical poetry benchmark (424,676 poems; 31.9M tokens), Loop-PNN has 7,928,124 parameters, zero Transformer components, and reaches NLL 1.5160 on a strictly held-out 200-poem set; from-scratch training for 20,000 steps reaches 4.4230. We show that the widely cited "val NLL 0.0941" was measured on a validation split drawn from the same corpus as training -- a memorisation artefact given about 4 tokens per parameter -- and is invalid as a generalisation metric; under a clean protocol the label-condition gap is -0.0222. We report three negative results (plain-language SFT, format distillation, and GRPO+RL all failed to beat pretraining), a four-way ablation separating cross-coupling from sequence length, and that deepening the loop from 4 to 8 rounds changes NLL by only 0.0005. Code and weights are released at github.com/xuanxixue/AetherPoem-PNN (Apache-2.0); the paper is under CC BY 4.0.

**Key innovations**
- **Recurrent-depth physics core:** pre-projection → shared 8-operator complex-oscillator core looped K times → post-projection (coherence kernel, Boltzmann occupancy, Lorentz resonance, soft causal mask, retarded phase, standing-wave superposition, resonance nonlinearity, energy normalization), with zero Transformer components.
- **Structural causality + physical halting:** causal kernel is merged into softmax logits so future-input gradients vanish by construction; the **Kuramoto order parameter** replaces learned KL/ACT-style halting gates.
- **Clean poetry benchmark + artifact correction:** 424,676 Chinese classical poems / 31.9M tokens; 7,928,124 parameters reaches held-out NLL **1.5160**; shows the cited "val NLL 0.0941" is a memorization artifact from a validation split drawn from training data (~4 tokens/parameter).
- **Reported negative results and ablations:** plain-language SFT, format distillation, and GRPO+RL fail to beat pretraining; deepening loop 4→8 changes NLL by only 0.0005; code/weights released under Apache-2.0/CC BY 4.0.

---

## §2 Recommendation, Retrieval, Ranking & Embeddings

### 2.1 WorldSeek-Embedding-Mini: 196 MB Multimodal Embeddings via Grid-Native Distillation

**Authors:** Dailiang Wen, Zhaocheng Lin, Yijun Liang, Zhaokai Liang
**Institution:** WorldSeek-AI Team (no institutional affiliation printed on arXiv)
**arXiv:** [2612.28382](https://arxiv.org/abs/2612.28382) · cs.CL · 2026-12-17 · 18 pages
**Note:** Released under Apache 2.0: `huggingface.co/WorldSeek-AI/WorldSeek-Embedding-Mini`, `modelscope.cn/models/WorldSeek-AI/WorldSeek-Embedding-Mini`, `github.com/WorldSeek-AI/WorldSeek-Embedding-Mini`

> We present WorldSeek-Embedding-Mini (MINI), a 0.44B-parameter text-image embedding model whose weights occupy 196.2 MB on disk. MINI is trained with grid-native distillation, which treats the low-bit deployment format as the training space rather than a post-hoc compression target: the student is optimized directly in its 3/4-bit storage format, learns the in-batch similarity rankings of much larger embedding teachers rather than their embeddings, and its training stages are combined by averaging their full-precision master weights without further training. Keeping the EmbeddingGemma 2 architecture unchanged with 99.7% of its parameters stored as 3- or 4-bit codes, MINI reaches, on the 36 image tasks of MMEB-V2, 60.8 mean Hit@1, +3.5 points above the published score of its bf16 source (57.3) at 22% of its storage, and the highest score among the open models below 2 GB that we compare. The gain comes from in-distribution tasks (+7.1), whose MMEB training splits we distill, while out-of-distribution tasks are on par (-1.0); at the stage that brings most of the gain, training on the same data without the teachers scores 6.8 points lower. On MMTEB (131 multilingual text tasks), MINI scores 57.8 Mean(Task), 2.7 points below its source evaluated with the same official recipe, while matching it on retrieval; the gap is already present after the stage that distills on MMEB-train, and the later stages narrow it by only about half a point (Sec. 9.1). The model is served by vLLM directly from its packed weights, and the same codes run on CPUs through ONNX Runtime; on the NPU of two recent Snapdragon phones we validate short English text queries (about 0.1 s each), while the NPU vision graph does not yet keep MINI's accuracy. Scores of our own runs are also reported on decontaminated test items, and the model is released under the Apache 2.0 license.

**Key innovations**
- **Grid-native distillation:** treats the 3/4-bit deployment format as the training space rather than post-hoc compression; student learns much larger teachers' in-batch similarity rankings (not embeddings), and stages are merged by averaging full-precision master weights without extra training.
- **Extreme storage efficiency:** 0.44B text–image model, **196.2 MB** on disk, EmbeddingGemma 2 architecture unchanged with 99.7% of parameters stored as 3/4-bit codes; MMEB-V2 (36 image tasks) **60.8 mean Hit@1**, +3.5 over its bf16 source (57.3) at 22% storage; best among compared open models under 2 GB.
- **Honest split/limitations:** MMEB gain is in-distribution (+7.1) while OOD is ≈flat (−1.0); without teachers the gain stage drops 6.8 points; MMTEB (131 multilingual text tasks) 57.8 Mean(Task), −2.7 vs source with same recipe while matching retrieval.
- **Deployment:** served directly from packed weights by vLLM, runs on CPU via ONNX Runtime; short English text queries ~0.1 s on two Snapdragon NPUs, though the NPU vision graph does not yet preserve accuracy; Apache 2.0 release.

### 2.2 Automated Knowledge Graph Construction for Job Recommendation

**Authors:** Roan Schellingerhout, Mesut Kaya, Toine Bogers, Francesco Barile, Nava Tintarev
**Institution:** Maastricht University; IT University of Copenhagen
**arXiv:** [2612.22270](https://arxiv.org/abs/2612.22270) · cs.AI · 2026-12-14 · Dec-14 supplement

> Graph neural networks (GNNs) have become increasingly popular for job recommendation in recent years, due to their strong ranking performance and ability to incorporate structured and unstructured data. However, these models require graphs as input, which can be costly to create. To alleviate this downside, we introduce a pipeline that makes use of large language models (LLMs) to automatically generate knowledge graphs from textual data. We then train and evaluate a GNN on the graphs generated by three different LLMs using three different prompting strategies and compare its performance to traditional text-based models. We also evaluate the user- and provider-side fairness of the GNN trained on the different model-prompt combinations and again compare to text-only baselines. Our results show that a GNN trained on automatically generated knowledge graphs strongly outperforms text-only baselines in terms of ranking performance, while showing varying levels of user- and provider-side fairness depending on the configuration.

**Key innovations**
- **LLM-automated KG construction pipeline** for job recommendation: replaces costly manually built graphs with LLM-generated knowledge graphs from textual job data, then trains a GNN on them.
- **Controlled 3 × 3 configuration study** across three LLMs and three prompting strategies, benchmarking ranking performance against traditional text-only baselines.
- **Fairness alongside accuracy:** evaluates both user-side and provider-side fairness across model–prompt configurations, finding ranking gains are strong while fairness varies by configuration; the abstract reports no numeric effect sizes.

### 2.3 SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis

**Authors:** Jinchang Zhang, Jian Fang, Xiaojian Sun, Gongsheng Yuan, Cheng Peng, Haobo Wang, Chaonan Lu, Ziquan Wang, Yibo Wang, Zhenxi Liu
**Institution:** Zhejiang University (School of Software Technology; Innovation and Management Center, Ningbo); Ningbo Angel Investment Guidance Fund Co., Ltd.; Ningbo Qifu Network Co., Ltd.
**arXiv:** [2612.28321](https://arxiv.org/abs/2612.28321) · cs.AI · 2026-12-17 · Published in BESC 2026

> Identifying promising investment targets from regional enterprise databases is difficult: company features are multi-source, incomplete, and too numerous for exhaustive manual review. We present SmartInvest, a practical enterprise investment discovery and analysis system. SmartInvest builds profiles from registration, innovation, recruitment, risk, news, and financing signals, ranks companies at regional scale, and provides an Enterprise Discovery Dashboard that combines statistical overview, high-potential lead charts, and ranked enterprise lists. It also provides an enterprise investment consultation agent that rewrites analyst questions, selects database tables, generates SQL, executes queries, and synthesizes grounded answers, and supports single-company assessment and batch portfolio analysis. SmartInvest has scored more than 150,000 recent-five-year Ningbo enterprises for professional investment review. We evaluate SmartInvest on a hidden-positive ranking task: 52 high-quality Ningbo enterprises that entered formal review in the past three years are hidden inside 10,263 candidate companies, and each method is judged by how early it ranks them. Among label-free methods, SmartInvest Score (SIS) achieves the best Recall@100 and mean rank, improving Recall@100 from 21.2% for the strongest heuristic baseline to 25.0%. Our supervised Multi-View Enterprise Ranker (MVER), which fuses a tabular tree ranker and a language-model ranker, achieves 92.3% Recall@100, outperforming LambdaMART by 7.7 percentage points and reducing mean hidden-positive rank from 72.4 to 59.3. These results demonstrate scalable enterprise screening, interpretable feature presentation, and LLM-assisted investment analysis in a practical discovery workflow.

**Key innovations**
- **Production regional enterprise discovery system:** multi-source profiles from registration, innovation, recruitment, risk, news, and financing signals; 150,000+ recent-five-year Ningbo enterprises scored with a dashboard and an LLM consultation agent that rewrites questions, selects tables, generates SQL, executes, and grounds answers.
- **Hidden-positive ranking evaluation:** 52 high-quality enterprises that entered formal review are hidden among 10,263 candidates; measures how early each method surfaces them.
- **Reported ranking results:** label-free SmartInvest Score improves Recall@100 from 21.2% (strongest heuristic) to **25.0%**; supervised Multi-View Enterprise Ranker (tabular tree ranker + LM ranker) reaches **92.3% Recall@100**, **+7.7 pp** over LambdaMART and reduces mean hidden-positive rank from **72.4 → 59.3**.

---

## §3 Advertising & CTR

> **CTR still dry (0 new dedicated papers).** The only fresh Dec-17 ad-adjacent study we found — `2612.27857` *When Can We Trust LLM Personas?* (real Google Ads segment click outcomes, cosmetic-advertising cold-start validation; NeurIPS 2026 SocialAgent workshop) — is featured by same-day sibling `synthesis/2026-12-20/arxiv-paper-check.md` and is **cross-referenced in §6, not duplicated here**. The single item below is a dated Dec-14 advertising-measurement supplement.

### 3.1 Spending patterns, panel size, and ROI recovery in Bayesian marketing mix models: A simulation study

**Authors:** Adrian Quintero, Emmanuel Lesaffre
**Institution:** Blend360, Bogotá, Colombia; I-BioStat, KU Leuven and Stellenbosch University
**arXiv:** [2612.22312](https://arxiv.org/abs/2612.22312) · stat.ME · 2026-12-14 · 30 pages · Dec-14 supplement
**Note:** Code and template: `github.com/BLEND360/bayesian-mmm-roi-recovery-paper`

> Bayesian marketing mix models (MMMs) are widely used to estimate advertising returns. Total return on investment (ROI) depends on how revenue responds as spending falls toward zero, a range that always-on channels never reach. Using a simulation study with a correctly specified model, we examine how well total and marginal ROI (mROI) can be recovered, and how this depends on spending schedules, saturation, carryover, signal strength and panel size. Under always-on spending, mROI was recovered well but total ROI was not, especially when media signals were weak. In our reference design, mean ROI bias was $-9.7\%$, against $-2.0\%$ for mROI, and the magnitude and direction of ROI bias depended on the saturation prior. With the same total budget, a four-week annual blackout reduced ROI bias to $-3.6\%$, about as much as tripling the number of regions, and made the estimate much less sensitive to this prior. In national aggregate data, synchronized dark weeks kept ROI recoverable where always-on spending did not. Dark weeks can, however, lower revenue per dollar. Analysts should assess the reliability of total ROI and mROI separately, check how close adstock-adjusted exposure comes to zero, and examine saturation priors in spending units.

**Key innovations**
- **Correctly specified simulation study** of Bayesian marketing-mix models isolating total ROI vs marginal ROI recovery as a function of spending schedule, saturation, carryover, signal strength, and panel size.
- **Identifies systematic total-ROI bias under always-on spending:** reference-design mean bias **−9.7%** for total ROI vs **−2.0%** for mROI, with magnitude/direction dependent on the saturation prior — always-on channels never reach zero spend where total ROI is identified.
- **Spending-design remedy:** a four-week annual blackout (same total budget) cuts ROI bias to **−3.6%**, roughly equivalent to tripling the number of regions, and reduces prior sensitivity; synchronized national "dark weeks" keep ROI recoverable in aggregate data, though dark weeks can lower revenue per dollar.
- **Practical checks:** evaluate total ROI and mROI reliability separately, check how close adstock-adjusted exposure gets to zero, and inspect saturation priors in spending units.

---

## §4 Sequential Modeling, Online Learning & Bandits

### 4.1 Accuracy within a Millisecond: Hybrid Memory-Based and Neural Next-Token Prediction on One CPU Core

**Authors:** Antal van den Bosch
**Institution:** Utrecht University
**arXiv:** [2612.28930](https://arxiv.org/abs/2612.28930) · cs.CL · 2026-12-17 · 13 pages

> We ask how accurate a next-token predictor can be when it may spend at most one millisecond per token on a single CPU core. Our answer is a hybrid of two memories and a very small neural network. The first memory is a decision tree over the four preceding tokens. The second is a nearest-neighbour search over 83.7 million hidden states of a frozen 14-million-parameter transformer, each stored with the token that followed it. The transformer's output layer is applied only to the few dozen candidate tokens that the memories propose. Timed end to end on one core, the hybrid predicts the next token with an accuracy of 0.333 at 0.76 ms and 48 mJ per token. The same transformer run as a plain language model reaches 0.251 at 1.19 ms and 74 mJ; a model five times its size reaches 0.295 at 7.8 ms. Restricting that transformer's output layer with a trained screening model is faster still, 0.42 ms, but cannot be more accurate than the plain model (0.247). Dropping the millisecond bar, hybrids around larger encoders reach 0.351 at 1.6 ms and 0.366 at 4.5 ms, each more accurate, faster and cheaper in energy than its own encoder. Accuracy grows steadily with the amount of text in the memories while time per token stays flat. The gain does not carry over to benchmarks of grammatical knowledge or text inference, where the hybrid follows its encoder; we report these limits alongside the gains.

**Key innovations**
- **Sub-millisecond hybrid next-token predictor on one CPU core:** decision-tree memory over the four preceding tokens + nearest-neighbour search over **83.7M hidden states** of a frozen 14M-parameter transformer (each stored with its following token); the neural output layer scores only the few dozen candidate tokens the memories propose.
- **Reported latency/accuracy trade-off:** **0.333 accuracy at 0.76 ms and 48 mJ per token** end-to-end on one core, vs the plain transformer's 0.251 at 1.19 ms / 74 mJ and a 5× larger model's 0.295 at 7.8 ms; screening-only output restriction is faster (0.42 ms) but capped at 0.247. With the 1 ms bar dropped, hybrids around larger encoders reach 0.351 at 1.6 ms and 0.366 at 4.5 ms, each better/faster/cheaper than its encoder; accuracy grows with memory text while time per token stays flat.
- **Honest limits:** gains do not transfer to grammatical-knowledge or text-inference benchmarks, where the hybrid follows its encoder.

### 4.2 Near-optimal PAC Learning for Low-rank MDPs

**Authors:** Ruiquan Huang, Jiawen Cheng
**Institution:** University of Kentucky
**arXiv:** [2612.28975](https://arxiv.org/abs/2612.28975) · cs.LG · 2026-12-17 · ICLR 2027

> Low-rank Markov decision processes (MDPs) provide a general framework for reinforcement learning in large or continuous state spaces with unknown representations. However, whether near-optimal sample complexity can be achieved using only a maximum-likelihood estimation (MLE) oracle and polynomial additional computation remains unclear. In this work, we resolve this question for probably approximately correct (PAC) learning with known per-step rewards in $[0,1]$. We propose an uncertainty marking algorithm for both time-homogeneous and time-inhomogeneous MDPs. Its exploration bonus controls the model error over a whole trajectory using the probability of at least one uncertainty mark. The algorithm uses MLE as its only optimization oracle, with bonus estimation and optimistic planning implemented in polynomial time using fitted-model evaluations and samples. We show that, with probability at least $1-δ$, our algorithm returns an $\varepsilon$-optimal policy using $\widetilde O(H^3dA\log|Θ|/\varepsilon^2)$ episodes in the homogeneous setting and $\widetilde O(H^4dA\log|Θ|/\varepsilon^2)$ episodes in the inhomogeneous setting, where $H$ is the horizon, $d$ is the rank, $A$ is the number of actions, and $Θ$ is the common finite realizable kernel class with $|Θ|\ge2$. Moreover, we establish lower bounds that match these rates up to logarithmic factors, showing that our algorithm achieves near-optimal PAC sample complexity in both settings. Finally, we evaluate a neural implementation on a synthetic continuous-state block MDP and on CartPole-v1.

**Key innovations**
- **Resolves PAC learnability of low-rank MDPs with only an MLE oracle + polynomial computation** (known per-step rewards in [0,1]): uncertainty-marking algorithm for both time-homogeneous and time-inhomogeneous MDPs; the exploration bonus controls model error over a whole trajectory via the probability of at least one uncertainty mark.
- **Matching upper and lower bounds:** with probability ≥1−δ returns an ε-optimal policy in **Õ(H³dA log|Θ|/ε²)** episodes (homogeneous) and **Õ(H⁴dA log|Θ|/ε²)** (inhomogeneous), with lower bounds matching up to log factors; bonus estimation and optimistic planning run in polynomial time using fitted-model evaluations and samples.
- **Empirical check:** neural implementation evaluated on a synthetic continuous-state block MDP and CartPole-v1 (ICLR 2027).

### 4.3 Don't Put All Your Trust in One Bucket: Support-Preserving LLM-Guided Restarts for High-Dimensional Bayesian Optimization

**Authors:** Yuxin Li, Xinzhe Yuan, Jianshu Zhang, Nanyang Ye, Tianhang Zhou, Qinying Gu
**Institution:** Shanghai Artificial Intelligence Laboratory; Zhejiang University; Harbin Institute of Technology; Shanghai Jiao Tong University; China University of Petroleum (Beijing)
**arXiv:** [2612.28041](https://arxiv.org/abs/2612.28041) · cs.LG, math.OC · 2026-12-17 · 15 pages · AAAI 2027

> High-dimensional scientific design is central to materials discovery and formulation optimization, but often permits only tens to hundreds of expensive evaluations, making it difficult to localize promising regions from sparse initial observations. Large language models (LLMs) can provide useful semantic guidance at this stage, but such guidance may be incomplete or misleading. We introduce Bucket-TRBO, a semantic-prior-guided restart framework that preserves support over the full search space while using LLMs to propose candidate regions rather than predict objective values or make direct optimization decisions. It combines LLM-guided bucket proposals, verified objective observations, and global exploration to adaptively select restart locations. LLM guidance is limited to selecting regions to explore at initialization and restart, while surrogate modeling, acquisition optimization, and trust-region adaptation remain grounded in objective observations. We show that global exploration guarantees a lower bound on hitting probability despite misleading guidance, while score-based reweighting can improve it under score-utility alignment. Experiments on five high-dimensional scientific composition-design benchmarks show that Bucket-TRBO improves both early-stage optimization efficiency and the final solution quality over the evaluated baselines. These results demonstrate that using LLM knowledge to guide regional exploration at initialization and restarts can improve the efficiency of high-dimensional Bayesian optimization.

**Key innovations**
- **Support-preserving LLM-guided restarts for high-dimensional BO:** Bucket-TRBO uses LLMs only to propose candidate exploration buckets/regions at initialization and restart, while surrogate modeling, acquisition optimization, and trust-region adaptation stay grounded in verified objective observations.
- **Theoretical guardrail:** global exploration guarantees a lower bound on hitting probability even under misleading LLM guidance; score-based reweighting can improve it when scores align with utility.
- **Reported results:** across five high-dimensional scientific composition-design benchmarks, improves early-stage optimization efficiency and final solution quality over evaluated baselines (AAAI 2027).

### 4.4 Compute, Commit, Retrieve: How Recurrent Computation Reaches Attention Memory in Hybrid Language Models

**Authors:** Yihao Liang, Niraj K. Jha
**Institution:** Princeton University
**arXiv:** [2612.23920](https://arxiv.org/abs/2612.23920) · cs.CL · 2026-12-15 · Dec-15 supplement

> Hybrid language models interleave recurrent and attention layers, writing a fixed-size recurrent state and a key-value (KV) cache in sequence. On exact retrieval across four hybrid models, swapping the final state flips none of the answers. However, replacing recurrent-block contributions during prefill flips all of them. A query-time swap measures only what the final state holds; it misses what earlier recurrence already wrote into the KV cache. These results support a compute-commit-retrieve pathway: Recurrent blocks compute, attention layers commit to the KV cache, and the query retrieves. We trace this pathway by replacing recurrent-block contributions during prefill with counterfactual ones, recomputing (KV*, S*), and keeping only one modified memory before the query. Keeping only KV* preserves 70-93% of the prefill shift in answer margin, whereas keeping only S* flips no answer. On exact retrieval, this KV-carried shift lies mainly at the evidence token, inside the value vectors of a few deep attention KV heads. Under competing facts, entity-label bindings lie at each name, or at the next token in the Mamba-2 model, and resolve at read time. The same pathway extends to 8k-token contexts and complete generated outputs across SQuAD, reasoning, dialogue, and biographies. Overwriting only the KV entries of an edited SQuAD name and its next token recovers 84-93% of edited answers while recomputing four tokens instead of about 100. Evaluating a memory in a multi-memory model, therefore, requires tracing what it writes during prefill, not only what it holds at query time.

**Key innovations**
- **Identifies a compute-commit-retrieve pathway in hybrid LMs:** query-time swapping of the final recurrent state flips no exact-retrieval answers, whereas counterfactual replacement of recurrent-block contributions during prefill flips all — earlier recurrence writes into the attention KV cache.
- **Counterfactual memory decomposition (KV*, S*):** keeping only the counterfactually modified KV cache preserves **70–93%** of the prefill answer-margin shift, while keeping only the modified recurrent state S* flips no answer; the shift localizes mainly at the evidence token in value vectors of a few deep attention KV heads.
- **Mechanistic findings & edit experiments:** entity-label bindings sit at each name (or next token in Mamba-2) and resolve at read time; same pathway holds for 8k-token contexts and full generated outputs across SQuAD, reasoning, dialogue, biographies; overwriting KV entries of an edited name + next token recovers **84–93%** of edited answers while recomputing 4 tokens instead of ~100.

### 4.5 The Exponent of Sequential Calibration Against Adaptive and Oblivious Adversaries

**Authors:** Zhen Zou
**Institution:** Not printed on arXiv (author email at USTC only; no institutional affiliation listed in the PDF)
**arXiv:** [2612.26869](https://arxiv.org/abs/2612.26869) · cs.LG, cs.DS · 2026-12-16 · 92 pages · Dec-16 supplement
**Note:** Lean 4 formalization (zero `sorry`, 3 standard axioms) and rational certificate verifiers: `github.com/aSleepyTree/sequential-calibration-exponent` (Zenodo DOI: `10.5281/zenodo.25298493`)

> Adaptive and oblivious adversaries give the same minimax exponent for exact binary calibration. It is $E = \max_{a \ge 0} (1 + b(a)) / (2 + a)$, where $b(a)$ is the growth exponent of sign preservation with reuse on $n$ cells with $\lfloor n^a \rfloor$ requests. At the same horizon $T$, the ratio of the two values is $O((1 + \log T)^8)$. We prove $0.5711468219 < E \le 3000/4703$ and give a polynomial-bit forecaster with exponent $500/779$. Between consecutive logarithmic scales $(\log n)^k$ and $(\log n)^{k+1}$, the fraction of signs preserved tends to $2^{-k}$. Adaptation strictly increases the value at $T = 3, \ldots, 8$. The Lean 4 formalization of the core equivalence and the rational certificate checkers accompany the paper at https://github.com/aSleepyTree/sequential-calibration-exponent .

**Key innovations**
- **Same minimax exponent for adaptive and oblivious adversaries** in exact binary calibration, characterized via sign preservation with reuse: **E = max_{a≥0} (1+b(a))/(2+a)**; same-horizon ratio O((1+log T)^8).
- **Quantitative bounds and forecaster:** proves **0.5711468219 < E ≤ 3000/4703** and gives a polynomial-bit forecaster with exponent **500/779**; between consecutive log scales the fraction of signs preserved tends to 2^{-k}; adaptation strictly raises the value at T = 3…8.
- **Formal verification artifact:** Lean 4 formalization of the core equivalence (zero `sorry`, 3 standard axioms) plus rational certificate verifiers released publicly.

---

## §5 Games, Game Theory & RL

### 5.1 Sharp 1/n Convergence Rates in Prophet Inequalities

**Authors:** Dongchen Li
**Institution:** School of Computing and Data Science, The University of Hong Kong
**arXiv:** [2612.28096](https://arxiv.org/abs/2612.28096) · cs.DS, cs.GT, math.PR · 2026-12-17 · 52 pages

> In single-choice prophet inequalities, a gambler observes $n$ independent nonnegative values with known distributions and irrevocably accepts at most one, competing against the expected maximum. Across fixed order, random order with visible identities ($\mathrm{ro}$, prophet secretary), order selection ($\mathrm{os}$), and i.i.d. ($\mathrm{iid}$), how fast do the worst-case competitive ratios $R_n^\bullet$ approach their limits? In fixed order, the classical $1/2$ ratio is tight for all $n\ge 2$. At the other end, the i.i.d. limit $Γ^\star=(1+α_\star)^{-1}\approx 0.74544$ ($\int_0^1(α_\star+x-x\log x)^{-1}\,dx=1$) comes from the Hill-Kertz recursion, and prior work proved that order selection shares $Γ^\star$ with a $Θ(1/n)$ gap for both. In random order, successive bounds narrow the unknown limit $ρ$ to $[0.7000149,0.7235)$, leaving open its convergence rate and the exact i.i.d. leading constant. We resolve both. Controlling the singular endpoint of the Hill-Kertz recursion yields $R_n^{\mathrm{iid}}-Γ^\star = C_{\mathrm{iid}}/n - (C_{\mathrm{iid}}/6)(\log n)/n^2 + O(n^{-2})$, where $C_{\mathrm{iid}}=(Γ^\star)^2/(2D_\star)\approx 0.2435486590$ and $D_\star=\int_0^1(α_\star+x-x\log x)^{-2}\,dx$. This gives the exact leading constant, a logarithmic second-order term, and $\limsup_n n(R_n^{\mathrm{os}}-Γ^\star)\le C_{\mathrm{iid}}$ for order selection. For random order, without knowing $ρ$, we prove $R_n^{\mathrm{ro}}-ρ=Θ(1/n)$ ($R_n^{\mathrm{ro}}\geρ$). The upper bound compresses large instances and controls continuation-value curvature; the lower bound pairs an observation of the remaining rare-item count near a threshold with a three-rate comparison. The existence and values of the leading constants for order selection and random order remain open.

**Key innovations**
- **Exact i.i.d. convergence rate and leading constant:** controls the singular endpoint of the Hill-Kertz recursion to get **R_n^iid − Γ* = C_iid/n − (C_iid/6)(log n)/n² + O(n⁻²)** with **C_iid = (Γ*)²/(2D*) ≈ 0.2435486590**; also bounds order selection: limsup n(R_n^os − Γ*) ≤ C_iid.
- **Random-order rate without knowing the limit:** proves **R_n^ro − ρ = Θ(1/n)** (R_n^ro ≥ ρ) even though the random-order limit ρ is only narrowed to [0.7000149, 0.7235); uses large-instance compression + continuation-value curvature for the upper bound and rare-item-count observation with a three-rate comparison for the lower bound.
- **Clarifies fixed-order and open constants:** fixed order 1/2 is tight for all n≥2; existence/values of leading constants for order selection and random order remain open.

### 5.2 Beyond Maximum Entropy in Stationary Online Matching

**Authors:** Hao Ru, Haofan Cao, Dikai Zhang, Qiancheng Zhao
**Institution:** University of Leeds; Southwest Jiaotong University
**arXiv:** [2612.28287](https://arxiv.org/abs/2612.28287) · cs.GT, cs.DS, math.CO · 2026-12-17

> A stationary online matching algorithm produces the same distribution over matchings in every arrival order. Edges are active independently, with activation probabilities summing to at most one at each vertex. We give the first known stationary algorithm for general graphs that accepts each edge with probability at least 0.3718 given that it is active. On bipartite graphs, maximizing entropy with edge marginals proportional to activation probabilities is optimal. We prove the conjecture of Aminian, Niazadeh, and Nuti that this method guarantees $(\sqrt{3}-1)/2\approx 0.3660$ on general graphs. The key is a sharp lower bound on the probability that two vertices are both free. Each matching has probability proportional to the product of its edge weights. A four-cycle with rarely active diagonals shows that no reweighting can do better. Our algorithm randomly chooses between two such distributions before the first arrival. On the four-cycle, one favors the sides and the other the diagonals. In general, the first targets a higher acceptance rate on every edge. We show that competition for common neighbors limits the shortfalls, so the second can cover them all. The algorithm runs in expected polynomial time for rational inputs. Even on simple graphs, no stationary algorithm can guarantee 0.3742.

**Key innovations**
- **First stationary general-graph online matching algorithm guaranteeing ≥0.3718 acceptance per active edge**, improving on the max-entropy guarantee; proves the Aminian–Niazadeh–Nuti conjecture that maximum entropy with marginals proportional to activation probabilities achieves **(√3−1)/2 ≈ 0.3660** on general graphs (optimal on bipartite graphs).
- **Two-distribution construction:** each matching has probability proportional to product of edge weights; algorithm randomly chooses before first arrival between two distributions — one targeting higher acceptance on every edge (favors sides) and one covering common-neighbor shortfalls (favors diagonals) — with a sharp lower bound on the probability both endpoints are free; expected polynomial time for rational inputs.
- **Matching upper bound:** a four-cycle with rarely active diagonals shows no reweighting of the first family does better, and even on simple graphs no stationary algorithm can guarantee **0.3742**.

### 5.3 Policy-Guided Latent Subgoal Learning for Hierarchical Offline Multi-Agent Goal-Conditioned Reinforcement Learning

**Authors:** Shiyi Yang, Rongpeng Li, Niannian Wu, Kechen Meng, Zhifeng Zhao
**Institution:** College of Information Science and Electronic Engineering, Zhejiang University; Zhejiang Lab
**arXiv:** [2612.28626](https://arxiv.org/abs/2612.28626) · cs.AI · 2026-12-17 · 17 pages
**Note:** Accepted at AAAI 2027

> Hierarchical goal-conditioned reinforcement learning (GCRL) methods such as HIQL address long horizons through high-level subgoal selection and low-level action execution. Nevertheless, HIQL-CTDE, a hierarchical extension to offline cooperative multi-agent learning under centralized training with decentralized execution (CTDE), encounters a representation supervision gap: centralized value learning does not supervise the separate local subgoal encoders, whose outputs are detached during hierarchical policy optimization. We propose Policy-Guided Latent Subgoal Learning (PGLS) to connect these components. PGLS combines centralized goal-conditioned advantage-weighted regression with bottom-up low-level policy guidance. During training, a reference policy learned from uncompressed local observation pairs guides the latent-subgoal-conditioned policy to retain action-relevant behavior; execution remains fully decentralized. Experiments across all 45 configurations of the AntMaze and AntSoccer suites in MangoBench show that PGLS substantially improves upon HIQL-CTDE and compares favorably with representative offline multi-agent GCRL baselines.

**Key innovations**
- **Identifies the representation supervision gap in HIQL-CTDE:** centralized value learning never supervises the separate local subgoal encoders, whose outputs are detached during hierarchical policy optimization in offline cooperative multi-agent GCRL (CTDE).
- **PGLS closes the gap** by combining centralized goal-conditioned advantage-weighted regression with bottom-up guidance from a reference policy learned on uncompressed local observation pairs, keeping latent-subgoal-conditioned behavior action-relevant while execution stays fully decentralized.
- **Broad MangoBench evaluation:** all **45 configurations** of AntMaze and AntSoccer suites; PGLS substantially improves over HIQL-CTDE and compares favorably with representative offline multi-agent GCRL baselines; abstract reports no numeric table.

---

## §6 Cross-references (already covered; not repeated)

- **Same-day sibling `synthesis/2026-12-20/arxiv-daily.md`** (40 IDs, disjoint from this report): among its picks relevant here are Distinct Semantic IDs DSCS+SAQR `2612.27569` (Amazon), ROCC `2612.28417`, LexBench-Web-Fetch `2612.28703`, Usersonas `2612.29034`, HCG-MoE `2612.29280`, plus auction/mechanism, architecture, scheduling, and time-series items.
- **Same-day sibling `synthesis/2026-12-20/arxiv-paper-check.md`** (16 detailed + 20 one-liners = 36 papers; 0 ID overlap with this report's 22 picks): covers the seven papers that were originally in an earlier draft of this report and were swapped out to avoid duplication — WeLA `2612.28175`, SkillZip Pro Max `2612.28833`, QMMR `2612.28510`, When Can We Trust LLM Personas? `2612.27857`, A Few Experts Suffice `2612.28113`, ARC-GO `2612.28430`, and Order-Invariant Online Learning `2612.28764` — plus other Dec-17 systems, memory, tool-contract, benchmark, and theory items.
- **Previous day `synthesis/2026-12-19/arxiv-ai-search.md`** (21 featured from the Dec-17 wave): Yuanbao Search `2612.29115`, J2List `2612.29110`, MemOPSD `2612.28748`, FaithProfile-Bench `2612.28814`, GeoPres `2612.29450`, AdMuse Video `2612.28881`, LLM advertising monetization `2612.28760`, STARec `2612.28530`, BLoCS-GDN `2612.27978`, NPCBank `2612.28679`, LLMCon `2612.26219`, RoPlay `2612.29176`, strategic video generators `2612.27842` — plus JoDD, SAE annotations, SAS-vs-MAS, DuplexKV, FrontierCutBench, PluribusBench, Negotiation-Based Attacks, MA-BPTT.
- **CTR remains dry:** newest in-wiki CTR-related hits are AIRA `2612.19625` (12 Dec), `2612.05056` (3 Dec), CURE `2612.04785` (3 Dec), and DNA `2611.25659` (19 Nov); no fresh CTR/click prediction paper appeared in this slice. See also `synthesis/2026-12-19/arxiv-daily.md` and `synthesis/2026-12-19/arxiv-paper-check.md` for other Dec-17 leftovers (e.g., NAVER satisfaction prediction `2612.28886`, AgreRank `2612.27849`, Already Compressed `2612.28349`, continuous user memory `2612.29118`, Kwen `2612.28848`, GDHC `2612.29156`).

## §7 Dedupe and rejected candidates

- **All 22 featured IDs** were verified absent from the whole `wiki/` tree after both same-day siblings (`arxiv-daily.md`, `arxiv-paper-check.md`) were written (base-ID regex `\d{4}\.\d{5}`); they are unique/new and have **0 overlap** with either sibling.
- **Relevant candidates rejected as already in wiki / covered by sibling (not re-reported):**
  - Sibling `2026-12-20 arxiv-daily.md` (5 relevant of 40 IDs): `2612.27569` (Distinct Semantic IDs), `2612.28417` (ROCC), `2612.28703` (LexBench-Web-Fetch), `2612.29034` (Usersonas), `2612.29280` (HCG-MoE coalition game).
  - Sibling `2026-12-20 arxiv-paper-check.md` (7 relevant of 36 picks, all new-to-wiki there): `2612.28175` (WeLA, on-device evidence ledger), `2612.28833` (SkillZip Pro Max, cache-aware skill compression), `2612.28510` (QMMR, quantum-inspired RAG reranking), `2612.27857` (When Can We Trust LLM Personas? — Google Ads click outcomes), `2612.28113` (A Few Experts Suffice, private online learning), `2612.28430` (ARC-GO, generative bandits), `2612.28764` (Order-Invariant Online Learning).
  - In-wiki Dec-17 items already covered by `2026-12-19 arxiv-ai-search.md`: rec/IR/ads/games batch `2612.29115`, `2612.29110`, `2612.28748`, `2612.28814`, `2612.29450`, `2612.28881`, `2612.28760`, `2612.28530`, `2612.27978`, `2612.28679`, `2612.26219`, `2612.29176`, `2612.27842`; LLM/agent items `2612.29437`, `2612.29416`, `2612.28759`, `2612.29415`, `2612.29424`, `2612.29306`, `2612.29325`, `2612.29267`; and earlier-wave cross-refs `2612.26479`, `2612.16098`, `2612.26243`, `2612.19766`, `2612.26106`, `2612.27628`, `2612.20909`, `2612.27439`, `2612.27648`, `2612.15876`.
- **Other fresh-but-unselected Dec-17 examples** seen in the pool (omitted due to scope/fit, not in-wiki conflicts): `2612.28768` Pine Voice 1.0 (real-time reasoning) remains new-to-wiki for a future digest; `2612.27947` Decision-Process Cards (RL claims reporting) is covered by sibling `arxiv-paper-check.md`.
- **No contradictions** with existing wiki pages were identified; metrics are author-reported and not independently audited.
