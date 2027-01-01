---
title: arXiv AI/LLM/RecSys/Ads/Games Recent Papers (2026-12-30 to 2026-12-31)
type: synthesis
created: 2027-01-01
updated: 2027-01-01
sources: [arxiv-api-2027-01-01]
tags: [arxiv, llm, recommendation, advertising, ctr, sequential-modeling, games, agents, information-retrieval]
---

# arXiv Recent Papers: AI / LLM / Recommendation / Advertising / Sequential Modeling / CTR / Games

**Query date:** 2027-01-01  
**Source:** arXiv Atom API (`export.arxiv.org`) queried by category/keyword, sorted by `submittedDate` descending.  
**Window covered:** submissions dated 2026-12-25 to 2026-12-31 (most recent available at query time).  
**Note on affiliations:** arXiv Atom feeds often omit author affiliations; where not present in the feed, this is marked explicitly. "Key innovations" are summarized from abstracts/titles (not full-paper verification).

---

## 1) LLM Training / Reasoning / Editing

### 1. Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery
- **Authors:** Yuanshuo Wang, Xiaolei Hou (equal contribution)
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-31 | **Primary category:** cs.CL
- **arXiv:** https://arxiv.org/abs/2612.49677v1
- **Abstract (summary):** Audits short-horizon, finite-budget, strict-`</think>` post-training on Qwen3 (0.6B-8B). Finds that on-policy distillation (OPD) from a verbose 4B thinking teacher into 0.6B causes "Overthinking Contagion Collapse" under token-level Exact-RKL: MATH-500@2048 drops 18-22 pp across Reverse-KL, Forward-KL, JSD, and closure-filtered OPD, and unclosed truncation rises from 55.0% to 77.2%-81.2%. The failure persists across longer horizons, LR/KL damping, exact float64 simplex Stop-Shield, official `T=0.6` sampling, Forced-`</think>` OPD, and a 4B-to-1.7B handoff. A zero-teacher short-budget closure RL probe (GRPO/DrGRPO/DAPO with TRL vLLM colocate) raises closure to 98.8% and recovers MATH-500@2048 to 58.4, with the control/rollout path (not the optimizer) as the binding condition.
- **Key innovations:**
  - Identifies and names a concrete distillation failure mode ("Overthinking Contagion Collapse") for small reasoning models under finite thinking budgets.
  - Cross-objective audit (Reverse-KL, Forward-KL, JSD, closure-filtered OPD) showing the collapse is not tied to a single divergence.
  - Shows zero-teacher closure-focused RL can recover closure/accuracy where teacher distillation harms it; isolates rollout/control path as critical.

### 2. Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models
- **Authors:** Tongyao Zhu, Wai Hong Teh, Timothy Baldwin, Min-Yen Kan
- **Institution/company:** Not listed in arXiv feed (comment: 10 pages main text, 19 pages total)
- **Published:** 2026-12-30 | **Primary category:** cs.LG (cross-list cs.CL)
- **arXiv:** https://arxiv.org/abs/2612.49111v1
- **Abstract (summary):** Studies unlearning in looped language models that scale test-time compute by repeatedly applying a shared transformer block. Finds "uneven forgetting": a fact seemingly forgotten at one loop can remain accessible at fewer/more loops. On TOFU with NPO on Ouro-2.6B, supervising one loop does not induce forgetting across all four loops; facts injected/unlearned at loop 4 can remain accessible at loop 1. The phenomenon appears across four unlearning objectives and four of five model families studied, and extends to pretraining knowledge. Proposes LoopNPO, averaging NPO losses at selected loops; achieves consistent forgetting across all four Ouro-2.6B loops and outperforms last-loop NPO on TOFU retain set. On Huginn, supervising loops 1,2,4,8 induces forgetting across all 64 loops, saving 62% GPU time vs NPO at loop 32.
- **Key innovations:**
  - Reveals loop-dependent memorization/unlearning behavior in weight-shared looped LMs.
  - Empirical cross-family/cross-objective evidence that single-loop unlearning is insufficient.
  - **LoopNPO**: multi-loop loss averaging for consistent unlearning; practical loop-selection heuristic (early + deeper loop) for compute savings.

### 3. Steering and certified editing with nearest prototypes
- **Authors:** Akshay Balsubramani
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-30 | **Primary category:** cs.LG (cross-list cs.CL)
- **arXiv:** https://arxiv.org/abs/2612.49148v1
- **Abstract (summary):** Proposes prototype-based fact editing/steering for LMs to limit collateral damage. Stores points (prototypes) in representation space for a subject and a vector that elicits the new answer; a vector is added only where a representation is close to a stored point (nearest one). Each point's radius is half its distance to the closest reference text whose predictions must not change (no tuned radius). One unedited-model run identifies prompts reached by an edit; others are certified (up to rounding) unchanged. After 2,000 CounterFact edits, Llama-3-8B-Instruct prefers the new answer on 96% of rephrased questions, with related-subject score down only 2 pp. Also applies to steering classification by pushing hidden states using class-average prototypes; distances predict strongest safe push.
- **Key innovations:**
  - Nearest-prototype, radius-certified local edit/steering mechanism (no radius training).
  - Formal/local certification property: unreachable prompts' predictions stay the same (up to rounding).
  - Demonstrates scaling to 2,000 CounterFact edits with strong efficacy/locality and extension to MoE models and class-steering.

### 4. Models Need Degrees: Teaching a Small Medical Language Model a Job's Skills Before the Job
- **Authors:** Ali Rahbar, Shahdad Kompani
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-31 | **Primary category:** cs.CL
- **arXiv:** https://arxiv.org/abs/2612.49664v1
- **Abstract (summary):** Tests "skills-before-job" curriculum for a small LM on a clinical-trial NLI-style task (does treatment A make an outcome go up/down/no clear difference vs B, based on trial summaries). Compares four first-lesson types with equal examples/steps; labels for lessons mostly written by a larger model except p-value lesson labeled by code. Then trains on 50 or 250 doctor-answered questions. On 2,088 locked questions with 250 doctor labels, five-skill lessons reach 89.5 macro F1 vs 87.0 for direct training and 84.3 for next-token adaptation on the same summaries.
- **Key innovations:**
  - Controlled curriculum comparison isolating "skill prerequisite" training for small domain LMs.
  - Uses mixed supervision sources (LLM-labeled skills, code-labeled p-value skill, doctor-labeled target task).
  - Evidence that structured skill pretraining can beat direct task training under fixed data/compute.

---

## 2) Recommendation / Interactive IR / Sequential Modeling

### 5. Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive Recommendation (ChoiceRec)
- **Authors:** Jujia Zhao, Ruihao Yu, Xin Xin, Zhumin Chen, Suzan Verberne, Zhaochun Ren (Zhao & Yu equal contribution; Ren corresponding)
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-31 | **Primary category:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.49707v1
- **Abstract (summary):** Addresses interactive recommender systems that need to clarify user intent. Notes free-form interaction makes it hard to anticipate how responses update system belief and burdens users to articulate preferences. Proposes ChoiceRec, a choice-based framework that presents explicit high-level intent hypotheses as multiple-choice questions; users select the best-matching goal. Constrained response space lets users recognize intent and allows the system to anticipate belief updates.
- **Key innovations:**
  - Reframes preference elicitation as adaptive multiple-choice intent-hypothesis selection (recognition over recall).
  - Constrained feedback channel designed for predictable belief updates in interactive recommendation.
  - Bridges conversational/interactive recommendation with structured question design (relevant to sequential interactive modeling).

### 6. Designing Interleaving Experiments for Online Platforms
- **Authors:** Weitao Cheng, Ningyuan Chen, Pin Gao, Nian Si
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-31 | **Primary category:** stat.ME
- **arXiv:** https://arxiv.org/abs/2612.49622v1
- **Abstract (summary):** Studies interleaving as an alternative to user-side A/B testing for comparing assortment recommendation algorithms. Interleaving merges items from treatment/control assortments into one display, improving within-user power but potentially biasing comparisons due to altered substitution behavior. Develops a unified framework (design-estimation pair) to analyze sign-preserving validity and asymptotic behavior under Independent Demand Model (IDM) and Multinomial Logit (MNL) choice models.
- **Key innovations:**
  - Formal treatment of interleaving validity vs. power trade-off for recommendation/assortment ranking.
  - Unified design-estimation framework for sign-preserving ATE validity under IDM/MNL.
  - Practical relevance for online platform experimentation where ranking/assortment substitution effects matter.

### 7. GainRank: Marginal-Gain Reranking for Deep-Research Agents
- **Authors:** Haodong Chen, Shuai Wang, Shengyao Zhuang, Guido Zuccon, Teerapong Leelanupab
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-30 | **Primary category:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.49492v1
- **Abstract (summary):** For deep-research agents, relevant documents may add little beyond already-visited evidence. Studies marginal-gain reranking: favor candidates relevant to the main question but not yet covered by visit history. Proof-of-concept with online LLM judges shows marginal-gain reranking reduces agent steps vs relevance reranking. Introduces GainRank, a compact cross-encoder scoring marginal gain given visit history, trained on gain labels derived offline.
- **Key innovations:**
  - Marginal-gain (novelty/coverage-aware) reranking objective for agentic search loops.
  - **GainRank** cross-encoder trained on offline-derived marginal-gain labels.
  - Connects IR reranking to agent efficiency (fewer steps), relevant to retrieval-augmented/agentic systems.

---

## 3) Advertising / CTR / Multimodal Ad Generation

### 8. AMScale-D Technical Report: Advertising Model Scaling for Knowledge Distillation
- **Authors:** Jiahua Luo, Liangbo Ning, Jushuo Chen, Shuo Yang, Lingyu Wu, Feng Zhang, Bo Fu, Anduin Jiang, Shijie Quan, Yafei Wang, et al.
- **Institution/company:** Not listed in arXiv feed (advertising production context implied by title/abstract)
- **Published:** 2026-12-25 | **Primary category:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.41739v1
- **Abstract (summary):** Proposes AMScale-D, a teacher-student distillation architecture for advertising recommendation under practical serving constraints. Explores three scaling strategies to build teachers: (1) scale parameters/data/features while keeping online-serving architecture/training paradigm unchanged (In-Domain Teacher); (2) incorporate multi-scenario data to alleviate label sparsity (Streaming LFM Teacher); (3) (abstract truncated in feed excerpt) further scaling direction for stronger recommendation capability.
- **Key innovations:**
  - Production-oriented distillation framework for ads/recommendation with serving constraints.
  - Two explicitly described teacher constructions: in-domain scaling teacher and multi-scenario streaming LFM teacher.
  - Targets label sparsity and capacity transfer in advertising/recommendation models (CTR/ranking-adjacent deployment setting).

### 9. The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **Authors:** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma, et al.
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-28 | **Primary category:** cs.CV (comment: AAAI 2027)
- **arXiv:** https://arxiv.org/abs/2612.44931v1
- **Abstract (summary):** In e-commerce search, ad images appear alongside competing products, but prior methods generate from target product alone. Formulates context-aware ad image generation: aggregate historically co-displayed products to represent potential competitive environment and guide generation. Introduces a Context Modeling Module that models multimodal context, predicts target-dependent relevance scores to reweight/denoise context features, encodes interactions into a context memory.
- **Key innovations:**
  - Context-aware ad creative generation conditioned on competitive/co-displayed product environment.
  - Target-dependent relevance scoring to denoise multimodal context.
  - Context memory encoding product interactions for search-ad image generation.

### 10. AdMuse Image: Image Ads Agent with Dual-Loop Optimisation
- **Authors:** Xinru Zhang, Wenzhe Zhao, Shiyu Tian, Hanqian Wu, Tianyu Chang, Zining Chen, Hang Chen, Zixin Ding, Xiaojian Li, Zhiyuan Zhao, et al.
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-25 | **Primary category:** cs.CV
- **arXiv:** https://arxiv.org/abs/2612.42008v1
- **Abstract (summary):** Agent for planning/generating image ads across placements, focusing on retail nine-grid ads from a single product photo. Agent selects references, combines visual evidence and product records into a brief, retrieves candidate layouts, and plans all nine panels jointly. Uses dual feedback loops: outer loop updates creative library daily from delivery logs; inner loop trains planner using Quality Critic and click-through rate (CTR) reward feedback on rendered plans.
- **Key innovations:**
  - End-to-end agentic ad-creative planning/generation for multi-panel (nine-grid) placement.
  - Dual-loop optimization: online delivery-log library refresh + planner training with Quality Critic and **CTR reward**.
  - Explicitly couples creative generation with downstream advertising performance signals (CTR).

### 11. When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation (CoDiA)
- **Authors:** Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, et al.
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-28 | **Primary category:** cs.CV (comment: AAAI 2027)
- **arXiv:** https://arxiv.org/abs/2612.44930v1
- **Abstract (summary):** Targets coordinated image-title ad generation. Notes decoupled paradigms suffer from limited multimodal synergy and unimodal reward bias. Proposes CoDiA, a cooperative diffusion-autoregressive paradigm: an autoregressive semantic planner jointly predicts ad titles and visual priors in a shared multimodal perception space; these signals condition a diffusion-based visual renderer.
- **Key innovations:**
  - Cooperative AR planner + diffusion renderer for joint image-text ad generation.
  - Shared multimodal semantic planning (title + visual priors) to reduce modality misalignment.
  - Designed to mitigate unimodal reward bias in multimodal ad optimization.

---

## 4) Games / Agentic Decision-Making

### 12. Certified Best-Response Search in Multiplayer Imperfect-Information Stochastic Games
- **Authors:** Sam Ganzfried
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-31 | **Primary category:** cs.GT
- **arXiv:** https://arxiv.org/abs/2612.49536v1
- **Abstract (summary):** Presents an algorithm for computing a best response in multiplayer imperfect-information stochastic games with persistent private types and an acyclic public state graph. Maintains a joint distribution over opponents' types and returns a contingent plan with a bound on payoff loss relative to an optimal response. Used to evaluate strategy profiles in a four-player naval security game. On a benchmark, reduces running time by ~100x vs a reimplemented earlier parallel algorithm (likelihood cutoff $10^{-4}$), and tightens standard upper bound obtained by assuming all opponents' types.
- **Key innovations:**
  - Certified best-response search with payoff-loss bound in multiplayer imperfect-information stochastic games.
  - Handles persistent private types and acyclic public state graphs via joint opponent-type distribution.
  - Large practical speedup (~100x) and tighter evaluation bounds on a naval security benchmark.

### 13. Reasoning in Motion: A Hypothesis-Evidence-Decision Harness for LLM-Guided Recovery from Driving Disruptions
- **Authors:** Xianyue Peng, Shenyang Chen, Michael Zhang
- **Institution/company:** Not listed in arXiv feed
- **Published:** 2026-12-31 | **Primary category:** cs.RO
- **arXiv:** https://arxiv.org/abs/2612.49521v1
- **Abstract (summary):** Addresses autonomous-vehicle stalls at disruptions (crashes, work zones, temporary traffic control). Proposes HED (Hypothesis-Evidence-Decision) harness separating interpretation from monitoring: LLM interprets scene and proposes hypotheses/observations-to-check; harness continuously checks interpretation against new observations without repeated model calls. (Abstract excerpted from feed.)
- **Key innovations:**
  - Runtime harness that decouples LLM scene interpretation from continuous evidence monitoring.
  - Hypothesis-evidence-decision structure to reduce repeated LLM re-interpretation calls as scenes evolve.
  - Agentic decision architecture applicable to real-time interactive/game-like environments (state changes, actions, verification).

---

## Quick Thematic Index

| Theme | Papers |
|---|---|
| LLM reasoning/distillation | #1 Overthinking Contagion Collapse |
| LLM unlearning / looped models | #2 Shared Weights, Uneven Forgetting |
| LLM editing/steering/certification | #3 Nearest-prototype certified editing |
| Domain LLM curriculum (medical) | #4 Models Need Degrees |
| Interactive recommendation / intent elicitation | #5 ChoiceRec |
| Recommendation experimentation / A/B/interleaving | #6 Interleaving Experiments |
| Agentic IR reranking / sequential search | #7 GainRank |
| Ads ranking/CTR model distillation | #8 AMScale-D |
| Ad creative generation (context-aware) | #9 The Company You Keep |
| Ad creative agent + CTR reward loop | #10 AdMuse Image |
| Multimodal ad generation (image+title) | #11 CoDiA |
| Imperfect-information games / best response | #12 Certified Best-Response Search |
| LLM agent decision harness | #13 Reasoning in Motion |

## Notes / Gaps

- The arXiv API keyword queries for `recommendation+sequential+modeling` and `CTR+click-through+rate+prediction` returned many irrelevant cross-domain matches at query time (math/physics papers containing similar tokens). Results above were manually filtered to AI/LLM/RecSys/Ads/Games relevance.
- For true "sequential modeling" / CTR prediction model papers (e.g., user-behavior sequence CTR architectures), a deeper pass over cs.IR/cs.LG with full-text PDF inspection would improve precision.
- Affiliations are frequently missing from Atom metadata; full PDF/HTML pages may contain them.
