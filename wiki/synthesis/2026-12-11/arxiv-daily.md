---
title: arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-11)
type: synthesis
created: 2026-12-11
updated: 2026-12-11
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, recommendation, advertising, ctr, sequential-recommendation, sequential-modeling, games, marl, daily-digest]
---

# arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-11)

**12 papers new to the wiki** featured below (submitted 2026-12-08→09, announced in the Thu 10 Dec 2026 listings), plus 7 cross-referenced papers already reported in earlier digests (§7).

> **Method note:** The arXiv Export API returned `Rate exceeded` / connection resets this run, so the harvest used arXiv listing pages (`/list/cs.IR/recent`, `/list/cs.CL/recent`, `/list/cs.LG/recent`, `/list/cs.AI/recent` — latest visible block **Thu 10 Dec 2026**) plus per-paper `/abs` pages. All 19 candidates were grep-checked against the whole `wiki/`; the 7 already claimed by sibling digests (2026-12-09 `arxiv-ai-search`, 2026-12-09 `conference-digest`, 2026-12-10 `arxiv-ai-search`, 2026-10-22 `arxiv-paper-check`) are cross-referenced in §7 instead of duplicated. Affiliations are **not printed on the fetched abstract pages** → marked "Not listed on arXiv abstract page", never inferred from author names. Abstracts **verbatim**; Key innovations = my summary; metrics author-reported, not reproduced; no full-text audit. No files written outside the project tree.

**Honest lane notes (this window):**
- **CTR:** no new dedicated CTR-prediction architecture paper — closest are the two evaluation-methodology papers in §3 (delayed-feedback CVR evaluation; re-ranking λ accuracy-budget audit). The CTR drought continues.
- **Advertising:** GRAM-RR (§2.2) is e-commerce search-advertising retrieval/ranking; no standalone ad-auction / auto-bidding paper in this harvest.
- **Games:** single entry (§6, MARL training); no new game-AI-bot or game world-model paper in this harvest.

---

## §1 Sequential Recommendation

### 1.1 Geometric Signatures of Compounding Error in Sequential Recommendation
- **Authors:** Pervez Shaik
- **Institution/Company:** Not listed on arXiv abstract page
- **Submitted:** 9 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.14596
- **Abstract:** When sequential recommenders feed their predictions back into the input history, an initial ranking error can affect subsequent recommendations. We study how this error propagation changes the geometry of the model's hidden states. By replacing items in observed user sequences with counterfactual alternatives, we compare continuations that return to the observed sequence with those generated autoregressively. Across three Amazon Reviews categories, autoregressive continuations remain separated from the clean trajectories and show lower retrieval accuracy. Their hidden-state paths exhibit lower bending energy and greater straightness, while moving farther from clean reference states. Together with increased manifold detour ratios, these findings are consistent with trajectories that cut across the model's natural activation manifold. To measure how nearby contexts evolve, we extend Ollivier-Ricci curvature from static item neighbourhoods to distributions of counterfactual rollout endpoints, using optimal transport to compare these distributions. The resulting trajectory-level curvature is negative on average in all three categories, indicating that nearby contexts tend to produce more widely separated future distributions. Higher static curvature of recent-history items is associated with less expansive dynamics in two categories, with substantial variation across domains. These results characterize the geometry of compounding error and provide a framework for studying the stability of sequential recommendation.
- **Key innovations:**
  - Counterfactual-substitution probe: swap observed items for counterfactual alternatives, then contrast "return-to-observed-sequence" continuations vs autoregressive rollouts (3 Amazon Reviews categories).
  - Autoregressive continuations stay separated from clean trajectories with lower retrieval accuracy; hidden-state paths show lower bending energy / higher straightness / greater distance from clean references / higher manifold detour ratios — i.e., error compounding = cutting across the natural activation manifold.
  - Trajectory-level Ollivier-Ricci curvature: extends static item-neighborhood curvature to distributions of rollout endpoints via optimal transport; negative on average in all 3 categories (nearby contexts → widely separated futures).
  - Static curvature of recent-history items predicts less expansive dynamics (2 of 3 categories; domain-varying) — a stability diagnostic for sequential recommenders.

---

## §2 Recommendation — Systems, Privacy, Bias

### 2.1 OPERA Technical Report
- **Authors:** Ge Fan, Chenyi Wang, Sitong Lu, Xinran Fan, Kai Meng, Cong Luo, Xinao Wang, Huabin Chen, Shuyan Liu, Huiping Chu, Jialin Liu, Minxuan Wu, Xuwen Wang, Weimin Li, Yuanxi Ma, Fangmei Zhu, Jinguo Gao, Nan Zhao, Yang Fu, Han Zhu, Bo Zheng
- **Institution/Company:** Industrial production feed (company not named on arXiv abstract page); deployed across a video feed in 2025–2026
- **Submitted:** 8 Dec 2026 (50 pages, 12 figures, 20 tables)
- **arXiv:** https://arxiv.org/abs/2612.12810
- **Abstract:** Industrial recommendation feeds serving tens of millions of daily active users interleave heterogeneous content (product videos, short dramas, live streams, and ads) on one page. Conventional cascades decouple fine ranking from cross-source blending, redundantly re-scoring retained candidates across isolated pipelines while limiting re-ranking to a few dozen items per request. We present OPERA (One-Pass Estimation for Ranking and Allocation of Heterogeneous Content), a production redesign that unifies pointwise prediction vertically across stages and horizontally across content types while decoupling shared estimation from business-specific allocation. OPERA (1) unifies event tracking, labels, and multi-task scoring in a shared model (Overture) with sample-type-aware feature masking; (2) validates cross-stage agreement via production replay before merging fine ranking and blending into one-pass serving, while relocating position-dependent policies to the served order; and (3) reinvests the reclaimed latency into business-specific delivery channels and type-based slot reservation for heuristic and generative sequence generation, scaling re-ranking roughly eightfold to hundreds of candidates with minimal net latency overhead. Deployed across our video feed in 2025-2026, a joint A/B test lifted effective consumption PV by 13.36% and item-page views (IPV) by 12.01%, alongside higher order and add-to-cart counts; on an evaluated traffic subset, page-level diversity satisfaction rose by 26.12 percentage points over the legacy baseline. Pool-size studies show that candidate-pool scaling depends on aligned allocation rules and fusion weights, while exposure guardrails govern the production operating point. Extending this design to a purchase-oriented feed via service colocation scaled re-ranking to roughly a thousand candidates, lifting attributed orders and transaction value.
- **Key innovations:**
  - One-pass serving: merges fine ranking + cross-source blending; one shared pointwise model (Overture — unified event tracking/labels/multi-task scoring, sample-type-aware feature masking) vertically across stages and horizontally across content types (video / short drama / live / ads), with estimation decoupled from business-specific allocation.
  - Cross-stage agreement validated by production replay before merging; position-dependent policies relocated to the served order.
  - Latency reclaimed from de-duplicated re-scoring reinvested in delivery channels + type-based slot reservation (heuristic + generative sequence generation) → re-ranking scaled ~8× to hundreds of candidates (purchase feed: ~1,000 via service colocation).
  - Author-reported joint A/B: effective consumption PV +13.36%, item-page views +12.01%, higher orders/add-to-cart; page-level diversity satisfaction +26.12pp on evaluated subset. Pool-size scaling depends on aligned allocation rules + fusion weights; exposure guardrails set the operating point.

### 2.2 GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search
- **Authors:** Chunyuan Yuan, Chong Zhang, Wei Pan, Xiaoyu He, Ming Pang, Changping Peng, Law Ching
- **Institution/Company:** E-commerce search advertising platform (not named on arXiv abstract page); Accepted by WSDM 2027
- **Submitted:** 8 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.12974
- **Abstract:** E-commerce search commonly uses multi-stage cascades that optimize query understanding, retrieval, relevance, and ranking with stage-specific objectives, creating objective mismatches and information loss across stages. Generative retrieval offers a more unified alternative through discrete Semantic IDs, but quantizing continuous item embeddings into finite codes can discard fine-grained semantics. Retrieving candidate sets also incurs multi-step autoregressive decoding and beam expansion, while a limited set of decoding paths must cover diverse query facets. These limitations make semantic fidelity, candidate coverage, and efficient retrieval-ranking integration difficult to achieve together. To address these challenges, we propose GRAM-RR, a unified reasoning-aligned retrieval and ranking framework for search advertising. GRAM-RR replaces discrete ID decoding with continuous latent intent generation and jointly optimizes rationale learning, retrieval, and ranking within a unified student objective. Specifically, reward-aligned Chain-of-Thought (CoT) supervision distills behavior-grounded reasoning signals into continuous intent states during training. Fast-Thinking Inference bypasses explicit CoT and ID generation, directly generating multiple intent embeddings for parallel retrieval and downstream ranking. Extensive offline experiments and an online A/B test on live traffic demonstrate improvements in retrieval/ranking quality and statistically significant business gains.
- **Key innovations:**
  - Attacks three generative-retrieval failure modes at once: discrete Semantic-ID quantization loss, autoregressive beam-decoding cost, and few-path coverage of multi-facet queries.
  - Replaces discrete ID decoding with **continuous latent intent generation**; rationale learning + retrieval + ranking jointly optimized in one student objective (no stage-objective mismatch).
  - Reward-aligned CoT supervision distills behavior-grounded reasoning into continuous intent states during training; **Fast-Thinking Inference** skips explicit CoT/ID generation and emits multiple intent embeddings for parallel retrieval + ranking.
  - Offline gains + online A/B on live search-advertising traffic with statistically significant business gains (author-reported).

### 2.3 FUSE: From Discrete to Continuous Attribute Unlearning in Recommender Systems
- **Authors:** Yuyuan Li, Kaixiang Li, Xiaohua Feng, Junjie Fang, Jiaming Zhang, Bowen Li, Tianyu Du, Qiang Zhao
- **Institution/Company:** Not listed on arXiv abstract page; extended version of AAAI 2027 paper (15 pages, 5 figures, 12 tables)
- **Submitted:** 8 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.12929
- **Abstract:** Recommender systems learn user representations from historical interactions, but these representations may encode sensitive attributes and expose users to attribute inference attacks. Attribute unlearning offers a potential mitigation strategy, but existing methods mainly target discrete attributes and formulate leakage as categorical inference. Our empirical studies show that this discrete view is limited, as adversaries can infer continuous attributes from user representations. This motivates continuous attribute unlearning, where sensitive information manifests as continuous variation rather than class category. However, directly extending discrete unlearning methods faces two challenges: i) eliminating class separability is insufficient, since continuous attributes can be recovered through implicit functional mappings; and ii) disrupting these mappings severely distorts embedding structures and impairs recommendation performance. To address these challenges, we propose FUSE, a unified attribute unlearning framework for both discrete and continuous attributes. Specifically, we suppress attribute-induced local geometry, weakening exploitable functional mappings through a unified geometric formulation, thereby addressing CH1. By preserving the geometry underlying original recommendation ranking, we limit representation distortion to maintain recommendation performance, thereby addressing CH2. Experiments on four real-world datasets show that FUSE achieves effective continuous attribute unlearning, remains compatible with discrete attribute unlearning, and strikes a favorable trade-off between unlearning effectiveness and recommendation utility.
- **Key innovations:**
  - Empirical finding: adversaries can infer **continuous** attributes from user representations — the discrete/classification view of attribute leakage is insufficient (leakage survives as implicit functional mappings, not just class separability).
  - FUSE = unified geometric unlearning for discrete + continuous attributes: suppress attribute-induced **local geometry** (break exploitable functional mappings) while preserving ranking geometry (bound representation distortion → recommendation utility).
  - 4 real-world datasets: effective continuous unlearning, compatible with discrete unlearning, favorable effectiveness–utility trade-off (author-reported).

### 2.4 When the Best Items Disappear First: Availability Bias in Recommender Systems
- **Authors:** Wenjun Zhou, Pan Li, D.J. Wu
- **Institution/Company:** Not listed on arXiv abstract page
- **Submitted:** 8 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.13427
- **Abstract:** Many digital platforms, such as crowdfunding, job, and housing marketplaces, are demand-depleted, in that the most attractive items draw the most demand and close first. Recommender systems learn by contrasting each chosen item with items sampled from the catalog (i.e., negative sampling), which treats the closed items as if they were rejected by later users. We argue that, when demand decides which items close, this practice penalizes the best items and misguides model training and selection. We term this phenomenon availability bias. We prove that, even with unlimited data, the naive estimator does not recover the true utility of each item. Its limit is offset by an item-specific shift determined by how often the item was open and by its competition. This shift varies across items and can distort the learned ranking. To remove this bias, we propose the active-set estimator, which contrasts each chosen item only with other items open at the interaction time, and we prove that it recovers the true utilities. To provide empirical evidence, we train and evaluate recommenders with and without the active set on the full log of an education-crowdfunding platform. Evaluation over the whole catalog would lead the platform to drop features such as funding progress from its most accurate model, so that the deployed model is 14% less accurate and captures 9% fewer donation dollars. On two further platforms, the direction and size of the bias largely follow how demand affects availability, consistent with our theory. A platform should first check whether demand decides when its items close and, if so, train, evaluate, and select its recommenders over the active set. State features raise accuracy substantially, and models with them depend most on the active set. Which items a recommender contrasts is therefore a design decision that can change the deployed model.
- **Key innovations:**
  - Names **availability bias**: in demand-depleted catalogs (crowdfunding / jobs / housing) the best items close first; full-catalog negative sampling treats closed items as rejected by later users → penalizes the best items.
  - Proof: naive estimator is inconsistent even with unlimited data; item-specific shift depends on openness duration + competition, distorting learned rankings.
  - **Active-set estimator** (contrast each chosen item only with items open at interaction time) provably recovers true utilities.
  - Empirical stakes: whole-catalog evaluation would drop the funding-progress feature from the best model → deployed model 14% less accurate, 9% fewer donation dollars; direction/size on two further platforms matches theory.

### 2.5 EvoUSR: Self-Evolving Expert Teachers for Low-Resource User Simulation in Recommender Systems
- **Authors:** Chenghao Yang, Junyi Bian, Haipang Wu, Qiang Wang, Jitao Sang
- **Institution/Company:** Not listed on arXiv abstract page
- **Submitted:** 8 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.13269
- **Abstract:** Simulated users let Web platforms test recommendation changes before real users see them, but only if their choices match real choices. Because labeled choices are scarce, a small simulator trained on them alone gets little supervision. A generic LLM can label more scenarios but passes on its behavioral bias, and filtering its labels against real choices needs one real label per checked example. We introduce EvoUSR, which instead spends limited behavior feedback on reusable decision rules for a frozen teacher LLM, whose labels on unlabeled scenarios then train a lightweight student. EvoUSR rewrites whole rule sets from the full prediction context and screens each rewrite by executing it and counting the errors it repairs and introduces. On UserMirrorer-eval, a public benchmark of 6,400 scenarios in 11 domains, the resulting expert teacher reaches 49.41% macro accuracy with 100 fit and 100 validation labels per domain, compared with 47.54% for the matched teacher without rules. A Qwen3.5-2B student trained on the expert teacher's labels for 10,000 unlabeled inputs, whose target choices the teacher never reads, reaches $42.13 \pm 0.49$% macro accuracy, against $41.36 \pm 0.09$% with labels from the matched teacher and $39.24 \pm 1.30$% for SFT on the same real labels.
- **Key innovations:**
  - Reframes scarce behavior feedback: spend it on **reusable decision rules** for a frozen teacher LLM (not per-example label filtering, not SFT on real labels alone); teacher labels unlabeled scenarios → train lightweight student.
  - EvoUSR rewrites whole rule sets from full prediction context; each rewrite screened by execution (errors repaired − errors introduced).
  - UserMirrorer-eval (6,400 scenarios, 11 domains): teacher 49.41% macro accuracy with 100 fit + 100 validation labels/domain (vs 47.54% same teacher without rules).
  - Qwen3.5-2B student on 10k teacher-labeled inputs: 42.13% macro accuracy vs 41.36% (plain teacher labels) vs 39.24% (SFT on real labels).

---

## §3 Advertising / CTR-Adjacent Evaluation

> Honest thin lane: no new dedicated CTR-architecture paper in this window. The two papers below are evaluation-methodology results directly on conversion/CTR-style offline evaluation.

### 3.1 When Early Offline Evaluation Rejects Better Conversion Models
- **Authors:** Zhe Dong
- **Institution/Company:** Not listed on arXiv abstract page
- **Submitted:** 8 Dec 2026 (36 pages, 6 figures, 16 tables)
- **arXiv:** https://arxiv.org/abs/2612.13650
- **Abstract:** Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions. On Criteo data with 30-day labels, a network trained with a delayed-feedback loss had the lower mature log loss in all 8 development and holdout windows, yet a comparison one day after each window rejected it every time. Inverse probability of censoring weighting and label imputation remove most of this bias, but each fails under conditions found in real data, and their residual error matters more as traffic grows. Using only information available at each decision, a rule that declares a winner only when both corrections agree beyond a bias margin chose wrongly in 2.5% of Criteo comparisons with 7-day labels, and only between nearly tied models, against 25.0% for direct comparison. In a 21-week e-commerce replay with 30-day labels, it never chose wrongly and decided 1.4 days sooner on average than an equally safe test on imputed labels after three days. Opposite shifts in conversion rate and delays can still mislead both corrections. Delayed feedback thus changes how such models should be evaluated, not just trained.
- **Key innovations:**
  - Diagnosis: early offline comparison on partially-converted clicks systematically favors the lower-logit model — on Criteo (30-day labels) the delayed-feedback-trained net won mature logloss in all 8 windows yet was rejected by the 1-day comparison every time.
  - IPCW and label imputation each remove most bias but fail under identifiable real-data conditions (residual error grows with traffic); opposite CVR/delay shifts can still mislead both.
  - Decision rule (declare winner only when both corrections agree beyond a bias margin, using only decision-time information): wrong in 2.5% of Criteo comparisons (7-day labels, only near-ties) vs 25.0% for direct comparison; 21-week e-commerce replay: never wrong, decided 1.4 days sooner than an equally safe 3-day imputed-label test.

### 3.2 Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec
- **Authors:** Zhe Dong
- **Institution/Company:** Not listed on arXiv abstract page
- **Submitted:** 8 Dec 2026 (34 pages, 5 figures, 20 tables)
- **arXiv:** https://arxiv.org/abs/2612.13864
- **Abstract:** Teams often tune the weight $\lambda$ of a diversity or calibration re-ranker on offline logs within a small accuracy budget. We check whether such choices keep the budget on KuaiRec's nearly fully observed matrix (1,411 users $\times$ 3,327 videos). For 14 recommenders combined with MMR or calibrated re-ranking, a predefined rule picks the $\lambda$ that maximizes diversity among liked items within a 2% loss of NDCG@10, and each choice is checked on held-out users (100 random splits). Weights chosen on other users' logs exceed the budget in 38% of checks and twice it in 23%, against 20% and 5% when chosen on fully observed feedback. Twofold excesses concentrate on calibrated re-ranking of the seven models trained on positive plays (56% against none). There the logs understate the accuracy cost, especially when re-ranking shifts lists toward longer videos; a duration-adjusted label lowers it only to 37% (against 4%). Uniform 1% subsamples show no median understatement but much noise: they rank base models well (Kendall's $\tau$ = 0.79 for NDCG; logs 0.36), yet misjudge the sign of a re-ranker's NDCG effect in 28% of comparisons. Ranking models rests on large differences; tuning $\lambda$ rests on far smaller ones.
- **Key innovations:**
  - Audit on KuaiRec's near-fully-observed matrix (1,411 users × 3,327 videos): λ chosen on other users' logs for a 2% NDCG@10-loss budget exceeded it in 38% of checks (2× budget in 23%) vs 20%/5% when chosen on fully observed feedback (14 recommenders × MMR/calibrated re-ranking, 100 splits).
  - Twofold excesses concentrate on calibrated re-ranking of positive-play-trained models (56%): logs understate accuracy cost, especially when lists shift toward longer videos; duration-adjusted labels only reduce it to 37%.
  - Uniform 1% subsamples rank base models well (Kendall τ = 0.79 NDCG vs logs 0.36) yet misjudge the **sign** of the re-ranker effect in 28% of comparisons — small-difference tuning decisions are far noisier than model-ranking decisions.

---

## §4 User Behavior Modeling

### 4.1 Objective vs. Subjective Content Understanding: Quantifying the Gap Between World Knowledge in Foundation Models And User Behavior For Short-Video Engagement Forecast
- **Authors:** Hao Yu, Yuanfeng Li, Zhenheng Yang, Yang Gao, Chenghui Yu, Robert Jing, Matt Neal, Jianyu Wang, Rui Luo, Jagadish Ramamurthy, Hongyu Xiong, Xiangjun Fan, Yang Song, Lars Backstrom, Fei Sha
- **Institution/Company:** Not listed on arXiv abstract page (author team includes Lars Backstrom and Fei Sha; affiliation not printed, not inferred further); Accepted to WSDM 2027
- **Submitted:** 9 Dec 2026 (v1), revised 10 Dec 2026 (v2)
- **arXiv:** https://arxiv.org/abs/2612.14174
- **Abstract:** Foundation models encode objective, largely static world knowledge, formalized in language and, increasingly, in pixels and other modalities. But how well do they capture the knowledge embedded in user behavior - signals that are noisy, context-dependent, and irreducibly subjective? Much of modern recommendation implicitly assumes the two coincide: cold-start leans on multi-modal embedding similarity, and generative retrieval derives semantic IDs from frozen multi-modal encoders. We make this assumption explicit and measure its cost. Using large-scale short-video data, we quantify the gap between objective content understanding (frozen foundation model embeddings) and subjective content understanding (models tuned end-to-end to interaction data) through two tasks. First, we predict a content item's lifetime engagement rates along a graded ladder of subjective signal - a learned head over frozen embeddings versus end-to-end fine-tuning. End-to-end adaptation wins consistently over the strongest frozen embedding alternative; notably, the gap is largest for the smallest backbone and narrows as the encoder scales from 2B to 8B, suggesting scale partially - but far from fully - substitutes for behavioral supervision. Second, we autoregressively forecast engagement-intensity trajectories over a content's first 24 hours to locate the crossover at which observed behavior renders content understanding uninformative. Objective knowledge carries real but narrow value: it is worth at most about one hour of early engagement traffic, after which observed behavior dominates. Beyond quantifying practitioner folklore, we contribute strong machine learning models for engagement forecasting, and argue that the gap is governed by the platform's distribution policy, making the alignment of semantic and behavioral similarity a central obstacle for foundation model powered recommenders.
- **Key innovations:**
  - Formalizes the implicit assumption (frozen foundation-model embeddings ≈ behavioral understanding, used by cold-start similarity and generative-retrieval semantic IDs) and prices it on large-scale short-video data: objective (frozen embeddings) vs subjective (end-to-end interaction-tuned) understanding.
  - Task 1 (lifetime engagement-rate prediction): end-to-end adaptation beats the strongest frozen-embedding alternative consistently; gap largest at 2B, narrows toward 8B — scale partially but far from fully substitutes for behavioral supervision.
  - Task 2 (autoregressive 24h engagement-intensity forecasting): objective knowledge is worth at most ~1 hour of early engagement traffic; after the crossover, observed behavior dominates.
  - Claim: the gap is governed by the platform's distribution policy; aligning semantic and behavioral similarity is the central obstacle for foundation-model-powered recommenders.

---

## §5 LLMs & Agents

### 5.1 Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups
- **Authors:** Di Zhu, Zihan Chen, Lei Nico Zheng
- **Institution/Company:** Not listed on arXiv abstract page; working paper (37 pages, 5 figures, 43 tables)
- **Submitted:** 9 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.15369
- **Abstract:** Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent with every fact available is right 0.84 to 0.89 of the time in every generation, and one curve per lineage reproduces the accuracy of all eight trained models within 0.03. With that curve fixed, accuracy under RCI is bounded by 0.86 to 0.87, below the 0.92 of one agent given every fact. (3) One generation of RCI is worth two extra copies of every fact, and a model of transmission and integration predicts accuracy at each level of redundancy: training makes facts arrive, and an arrived fact is used about four times in five. (4) Recursion needs the group's latest output: continuing on the untrained model's output loses sharing and costs 0.10 to 0.14 in accuracy at the third generation. On hidden-profile tasks, RCI removes a communication failure and leaves the reasoning of the members where it was: the recursion compounds the behaviour that its check rewards, and the base model's reasoning caps accuracy.
- **Key innovations:**
  - Rebuilt RCI chain (He et al. 2026) at 4B + LoRA on one consumer GPU; 4 generations × 2 lineages; 7,326 runs decompose group accuracy over #private-facts-available → **sharing** (fact-availability distribution) vs **reasoning** (accuracy given k facts).
  - Sharing improves every generation (all-facts-stated share 0 → ~0.86; accuracy 0.80 after gen 1, +0.03 over next 3); reasoning is flat (0.84–0.89 with all facts, every generation; one curve per lineage reproduces all 8 models within 0.03).
  - RCI accuracy bounded at 0.86–0.87 < 0.92 (single agent given every fact); 1 RCI generation ≈ 2 extra copies of every fact; arrived facts used ~4/5 of the time.
  - Recursion must consume the group's latest output (continuing on untrained output: −0.10–0.14 by gen 3). Self-improvement compounds whatever its check rewards — communication, here, not reasoning.

### 5.2 Direct Mixture Optimization: Your Looped Language Model is Secretly a Finite Mixture Model
- **Authors:** Ziqi Wei, Kexin Huang, Leheng Sheng, Junkang Wu, Jiancan Wu, Xiang Wang
- **Institution/Company:** Not listed on arXiv abstract page
- **Submitted:** 9 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.14712
- **Abstract:** Looped language models offer a natural way to allocate computation across tokens: one token can exit after a few recurrent steps while another continues looping. A learned exit head implicitly defines a distribution over depths, and each depth provides its own next-token distribution; together, they define the model's next-token distribution as a finite mixture. However, the commonly used expected-CE objectives under the exit distribution can be misaligned with this mixture's negative log-likelihood. We introduce Direct Mixture Optimization (DMO), which directly minimizes this mixture's negative log-likelihood. Across 80M-parameter models trained on WikiText-103 and 135M-parameter models trained on FineWeb-Edu, DMO alone improves language-modeling and downstream benchmark performance over expected-CE training with and without exit-distribution entropy regularization. DMO-trained models also exhibit more adaptive depth allocation and sometimes look ahead: after a correct next-token prediction at exit, additional loops can shift their top prediction to the second future token. Finally, we accelerate adaptive decoding through asynchronous exact KV cache completion, preserving the sampling distribution. With exit-depth KV cache reuse, models trained with DMO retain high fidelity to their generations with exact KV caches across both architectures, whereas this robustness is not consistently observed under entropy-regularized expected CE.
- **Key innovations:**
  - Reframes looped LMs: learned exit head = distribution over depths × per-depth next-token distributions = a finite mixture; standard expected-CE objectives are misaligned with the mixture's true NLL.
  - **Direct Mixture Optimization (DMO)** minimizes the mixture NLL directly; at 80M (WikiText-103) and 135M (FineWeb-Edu) it beats expected-CE with and without exit-entropy regularization on LM + downstream benchmarks.
  - Emergent behavior: more adaptive depth allocation, and "look-ahead" — extra loops after a correct exit prediction can shift top-1 to the second-future token.
  - Serving: asynchronous exact KV-cache completion preserves the sampling distribution while accelerating adaptive decoding; DMO models stay faithful under exit-depth KV reuse where entropy-regularized expected-CE does not.

---

## §6 Multi-Agent RL / Games

### 6.1 A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning
- **Authors:** Qi Xiang, Mingsheng Fu, Liwei Huang, Naizhuo Zeng, Hong Qu
- **Institution/Company:** Not listed on arXiv abstract page; extended version of AAAI-27 paper
- **Submitted:** 9 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.15094
- **Abstract:** Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL). However, PS couples different agent-wise optimization processes by forcing heterogeneous gradients to update the same parameters, which can induce conflicting optimization interference and suboptimal learning. In this paper, we analyze gradient conflicts in MARL and reveal key structural patterns: conflicts are localized across layers and tensors, conflict-prone regions dynamically change during training, and full-network aggregation can obscure fine-grained interference. Motivated by these observations, we propose AL-GCM-MARL, a general structure-aware gradient conflict mitigation framework that exploits conflict structures through adaptive layer localization and tensor-level conflict resolution. The framework is compatible with different conflict resolution operators, and applicable to both value-decomposition and policy-gradient MARL methods. Extensive experiments demonstrate that AL-GCM-MARL consistently improves cooperative performance across diverse MARL backbones, while preserving PS parameter efficiency without additional agent-specific parameters.
- **Key innovations:**
  - Diagnosis of PS gradient conflicts in MARL: conflicts localize per layer/tensor, conflict-prone regions drift during training, and full-network aggregation hides fine-grained interference.
  - **AL-GCM-MARL**: structure-aware mitigation via adaptive layer localization + tensor-level conflict resolution; operator-agnostic (compatible with different conflict-resolution operators) and applicable to both value-decomposition and policy-gradient MARL.
  - Consistent cooperative-performance gains across diverse MARL backbones while preserving PS parameter efficiency (no additional agent-specific parameters).

---

## §7 Cross-References — Already Reported in This Wiki (not duplicated)

| arXiv | Title (short) | Already in |
|---|---|---|
| [2612.14249](https://arxiv.org/abs/2612.14249) | Auditing Title-Style Exposure Shifts in LLM Recommenders (AAAI 2027) | `wiki/synthesis/2026-12-10/arxiv-ai-search.md` |
| [2612.12107](https://arxiv.org/abs/2612.12107) | RecScale: Stack Less, Loop More for Parameter-Efficient Scaling in Sequential Recommendation (UIC/Amazon/Stanford) | `wiki/synthesis/2026-12-09/arxiv-ai-search.md`, `wiki/synthesis/2026-12-09/conference-digest.md` |
| [2612.11029](https://arxiv.org/abs/2612.11029) | DRAFT: Recursive Self-Improvement in Sequential Recommendation | `wiki/synthesis/2026-12-09/arxiv-ai-search.md` |
| [2612.11107](https://arxiv.org/abs/2612.11107) | LiveCast: Probabilistic Future-State Forecasting for Watch-Time Prediction (Kuaishou) | `wiki/synthesis/2026-12-09/arxiv-ai-search.md` |
| [2612.11153](https://arxiv.org/abs/2612.11153) | LTV-GPT: Generative Any-Horizon Customer Lifetime Value (MBZUAI/Alibaba, WSDM 2027) | `wiki/synthesis/2026-12-09/arxiv-ai-search.md` |
| [2612.10396](https://arxiv.org/abs/2612.10396) | Learning Semantic and Co-engagement Aware Embedding for I2I Recommendation (Meta, KDD 2027 ADS) | `wiki/synthesis/2026-12-09/arxiv-ai-search.md`, `wiki/synthesis/2026-12-09/conference-digest.md` |
| [2610.30128](https://arxiv.org/abs/2610.30128) | LoopRec: Think Harder Where It Matters — Item-Level Adaptive Recursion (submitted 21 Oct 2026) | `wiki/synthesis/2026-10-22/arxiv-paper-check.md` |

---

## §8 Method & Limitations

- **Harvest:** arXiv Export API was rate-limited this run (`Rate exceeded`, connection resets) → `/list/cs.IR/recent` + `/list/cs.CL/recent` + `/list/cs.LG/recent` + `/list/cs.AI/recent` (Thu 10 Dec 2026 block) for titles/authors, then `/abs` pages for verbatim abstracts. No downloads/caches written outside the project tree; no `raw/` changes.
- **Dedup:** all 19 screened candidates grep-checked against the whole `wiki/` (base-ID match). 12 new featured above; 7 already-claimed cross-referenced in §7 rather than re-summarized. One near-miss caught by the check: LoopRec `2610.30128` (21 Oct) was already featured on 2026-10-22.
- **Affiliations:** not printed on the fetched abstract pages → "Not listed on arXiv abstract page" throughout; deployment context (e.g., OPERA's production feed, GRAM-RR's live A/B) is quoted from the abstracts themselves, company names not guessed. §7 affiliations are as stated by the sibling reports that claimed those papers.
- **Evidence level:** abstract/metadata screening only; no full-text audit. All numeric claims are author-reported.
- **Honest thin lanes:** CTR — zero new dedicated CTR-architecture papers (the two §3 papers are evaluation methodology); Advertising — search-ad retrieval/ranking only (GRAM-RR), no auction/bidding paper; Games — one MARL training paper (§6), no game-AI-bot/world-model paper in this harvest.
