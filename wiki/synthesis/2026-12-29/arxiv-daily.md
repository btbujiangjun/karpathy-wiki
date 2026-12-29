---
title: arXiv Daily - 2026-12-29
type: synthesis
created: 2026-12-29
updated: 2026-12-29
sources: []
tags: [arxiv, daily, recommendation, llm, ctr, advertising, sequential-modeling, agents, reinforcement-learning, bandits]
---

# arXiv Daily - 2026-12-29

Scope: recent arXiv submissions (past-week listings on 2026-12-29) across cs.IR / cs.LG / cs.CL, filtered for AI, LLMs, recommendation, advertising, sequential modeling, CTR, games/agents, and related decision-making. Affiliation/company is listed as "not disclosed on arXiv abs page" when not present in the arXiv metadata.

## 1) Recommendation / Generative Recommendation / Sequential Modeling

### 1.1 Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation
- **Authors**: Fengshi Zhang, Cong Xu, Xiyan Ding, Wei Zhang
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.41137 (cs.IR)
- **Abstract (summary)**: Addresses how Semantic IDs (SIDs) should represent items for generative recommenders when only a few tokens are available per item. Residual quantization can over-assign similar attributes across tokens and limit token reuse across positions.
- **Key innovations**:
  - **LARS (Lasso-based Sparse SID tokenizer)**: represents an item embedding as a sparse linear combination from a shared codebook, jointly estimating coefficients via Lasso to reduce redundant correlated-token selection and leave room for complementary attributes.
  - **Shared codebook across positions**: the same token denotes the same vector wherever it appears, enabling flexible token ordering without changing reconstruction.
  - **NTB (Near-Tie Branch Balancing)**: reorders selected tokens to reduce concentration of frequent items under a few prefixes.
  - **Results**: +5.08% to +7.91% NDCG@10 over strongest external baselines in autoregressive recommendation across 3 datasets; best mean NDCG@10 in parallel recommendation; shows attribute transfer across positions on Beauty.

### 1.2 Generalizable Generative Recommendation with Relationship-Aware Code Indices
- **Authors**: Jujia Zhao, Xinyu Lin, Suzan Verberne, Zhaochun Ren
- **Institution/Company**: not disclosed on arXiv abs page (authors include Leiden University-affiliated researcher by name context; verify in PDF)
- **arXiv**: https://arxiv.org/abs/2612.40566 (cs.IR)
- **Abstract (summary)**: Generative recommendation generates discrete semantic identifier codes, but standard supervision/decoding ignores local relationships among related codes within a codebook, limiting generalization.
- **Key innovations**:
  - **GenGR framework** with relationship-aware code indices.
  - **Geometry-guided reindexing**: orders codes within each codebook so index differences proxy embedding proximity, enabling efficient neighborhood construction.
  - **Neighborhood supervision**: distance-based target weights for related codes while keeping exact code as primary target.
  - **Adaptive neighborhood decoding**: redistributes next-code probabilities before beam expansion, stronger when predictions are uncertain.
  - **Results**: improved ranking on 3 public benchmarks; consistent gains on unseen item transitions over evaluated generative baselines.

### 1.3 Scale-aware Identifiers for Generative Recommendation
- **Authors**: Peiyao Xiao, Juan Zha, Zheng Li, Huiyuan Chen, Chaosheng Dong, Xiaoyu Lu, Kaiyi Ji, Haiyang Zhang
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.36146 (cs.IR)
- **Abstract (summary)**: Residual quantization (RQ) in hierarchical SID construction subtracts selected codewords without accounting for projection magnitude, causing non-orthogonal/non-minimum-norm residuals and redundant decomposition.
- **Key innovations**:
  - **SRQ (Scale-aware Residual Quantization)**: subtracts selected codeword scaled by its projection magnitude, yielding orthogonal, minimum-norm residuals.
  - **SIGER (Scale-aware Identifiers for Generative Recommendation)**: discretizes continuous magnitudes into quantile-based magnitude tokens combined with codeword tokens for autoregressive generation.
  - **Integrations**: two-stage training, unified tokenizer-recommender training, and LLM-based post-training.
  - **Results**: SID collision reduced from 5.26% to 2.99% (codeword-only) and 0.04% (128 magnitude bins); up to +9.6% Recall@5 / +9.9% NDCG@5 over two-stage baselines; gains in unified and LLM-based settings.

### 1.4 Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation
- **Authors**: Chengkai Liu, Jianling Wang, Kai Yin, Lingfeng Shi, James Caverlee
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.37739 (cs.IR)
- **Abstract (summary)**: Existing generative sequential recommenders often start from random noise and model diverse behaviors with a single flow, entangling stable long-term preferences and volatile short-term interests.
- **Key innovations**:
  - **PMFlow (Personalized Multi-Flow matching)**: initializes generation from a **Personalized Prior** derived from user history (shorter flow trajectory).
  - **Multi-Flow Architecture**: **Global Preference Flow** for long-term taste + **Instant Interest Flow** for immediate context-driven transitions.
  - **Inference fusion** balances historical consistency with immediate context.
  - **Results**: consistently outperforms SOTA discriminative, diffusion-based, and flow-based baselines on 4 benchmarks.

### 1.5 SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback
- **Authors**: Zixuan Li, Yunshan Ma, Lizi Liao, Tat-Seng Chua
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.40880 (cs.IR)
- **Abstract (summary)**: Short user behavior sequences limit sequential recommendation/purchase-intent modeling. Prior pseudo-interaction augmentation lacks alignment with downstream task signal.
- **Key innovations**:
  - **SARAF**: model-agnostic LLM-based sequence augmentation framework.
  - Extracts user/item features from textual context and generates augmented sequences via reasoning.
  - **AI-based labeler** ranks augmentation candidates to build a preference dataset.
  - **DPO (Direct Preference Optimization)** improves augmentation quality using that preference data.
  - **Results**: boosts SOTA sequential recommendation models and outperforms existing augmentation methods across multiple public datasets.

## 2) Advertising / CTR / Ranking / Search

### 2.1 RSE: Reasoning-Snapshot Multi-Embedding for E-Commerce Ad Video Representation
- **Authors**: Jiajun Chen, Congcong Li, Liang Wu, Yiman Hu, Jian Xu, Bo Zheng, Yangyang Wu, Xiaoye Miao
- **Institution/Company**: not disclosed on arXiv abs page (industrial short-video advertising system deployment reported)
- **arXiv**: https://arxiv.org/abs/2612.39830 (cs.IR)
- **Abstract (summary)**: E-commerce ad videos are intent-driven and require multi-granularity cross-modal retrieval. Existing flat embeddings (including reasoning-augmented) supervise only a final global vector, mismatching hierarchical ad understanding.
- **Key innovations**:
  - **EAV-Bench**: domain-specific retrieval benchmark (4 capability axes, 9 sub-tasks, 11 dimensions).
  - **RSE (Reasoning-Snapshot Multi-Embedding)**: reads snapshot embeddings at boundaries of a structured reasoning chain, gives each direct retrieval supervision, and merges via an instruction-only router into one retrieval vector.
  - **Training**: supervised routed snapshot training + reward-driven retrieval-reward alignment.
  - **Results**: +45.6% relative mean R@1 over Qwen3-VL-Embedding-8B on EAV-Bench; industrial system: +4.6% search-tag HitRate@5; online test: +14.3% clicks on newly added tags.

### 2.2 The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search
- **Authors**: Ganglin Bao, Dezhi Ye, Jiahao Cao, Aiting Liu, Chao Deng, Jie Liu, Haijin Liang, Haibo Shi, Jin Ma
- **Institution/Company**: **Tencent Yuanbao Search** (from title/abstract)
- **arXiv**: https://arxiv.org/abs/2612.40698 (cs.IR)
- **Abstract (summary)**: Vertical adaptation of a shared LLM search ranker can harm general-query quality. Proposes a post-training weight-editing method that changes selected weights without changing inference-time scoring behavior.
- **Key innovations**:
  - **Scalpel Edit**: specifies which score gaps to change/preserve; regularized least-squares fit targets satisfaction-grade margins on vertical queries while penalizing relative-score changes on reference general queries.
  - **Surgical update**: edited 0.158% of stored values in a 1.32B-parameter ranker (Vertical 1).
  - **Results (Vertical 1)**: PNR +4.90% on random target queries, -0.36% on random general queries; estimated GPU-hours -87.5% vs one historical full fine-tuning run.
  - **Results (Vertical 2, scoring-head-only)**: PNR +1.62% primary collection, +0.19% random general; 2-week online A/B: expert GSB +14.4%, bad-case rate -18.2%.

### 2.3 Adaptive Calibration for Reliable Recommendations
- **Authors**: Nitin Bisht, Huan Huo, Xiuwen Gong, Guandong Xu
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.38501 (cs.IR) — published at ICML 2026 per comments
- **Abstract (summary)**: Fixed recommender parameters degrade as user behavior drifts; need formal guarantees for recommendation quality over streams.
- **Key innovations**:
  - **CARE (adaptive calibration framework)** wraps any backbone recommender and outputs variable-size recommendation sets with finite-sample performance guarantees over interaction streams.
  - **Loss-based monitoring** localizes behavioral changes and triggers threshold recalibration.
  - **Online aggregation rule** dynamically reweights candidate set predictors to promote compact sets.
  - **Theory**: finite-sample utility-based risk control and bounds on expected set size vs best constituent predictor.

## 3) LLM / Reasoning / Agents / RL

### 3.1 Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1
- **Authors**: Anpu Li, Wenlan Wei, Wenhe Li
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.36112 (cs.IR) — ECIR 2027 reproducibility track (submitted version per comments)
- **Abstract (summary)**: Replicates Rank-R1 (Setwise LLM reranker trained with GRPO to reason before selecting relevant document) and tests generalization claims.
- **Key innovations/findings**:
  - Reproduces core GRPO-vs-SFT comparisons: in-domain checkpoints within .03 nDCG@10; on BRIGHT 14B GRPO improves over SFT by .040 (reported .038), but original zero-shot suggests only ~1/3 of gap attributable to RL training.
  - Shows sensitivity to shuffle seed, code revisions, inference-server defaults, and first-stage settings; small test sets (43/54 queries) leave some differences unresolved.
  - On newer benchmarks (TEMPO, RECOR), GRPO shows no advantage on temporal queries or new conversational domains; advantage confined to RECOR's BRIGHT-derived domains where SFT can fall below BM25.

### 3.2 Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints
- **Authors**: Udvas Das, Achraf Azize, Debabrota Basu
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.41198 (cs.LG)
- **Abstract (summary)**: Studies identifying a safe and optimal policy under unknown safety/resource constraints in multi-armed bandits with correlated noisy reward and cost signals.
- **Key innovations**:
  - Characterizes statistical instability of exactly identifying the safely optimal policy.
  - Derives information-theoretic lower bounds for identifying a safe and $\epsilon$-optimal policy for unstructured and linear bandits with multiple linear constraints.
  - **PRUNE algorithmic framework**: plugs sequentially estimated reward/cost means into lower bound, solves for sampling/stopping with safely optimal recommendations.
  - Proves $\delta$-correctness and asymptotic optimality (up to answer-set discretization) for unstructured Gaussian bandits with unknown linear constraints.

### 3.3 Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents
- **Authors**: Yannick Limmer
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.40924 (cs.LG)
- **Abstract (summary)**: Analyzes why tool-using agents can act without permission even when outcome rewards only reward compliant outcomes.
- **Key innovations**:
  - Theoretical result: violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking; rare denials provide few learning opportunities.
  - **Paired replay** of tool calls under both conditions identifies informative checks that can be rewarded or inserted into other training episodes.
  - **DojoGrant experiments**: 8/32 tuned GRPO runs failed to check consistently vs none when inserting checks from peer episodes; reducing denied-request share from 0.5 to 0.05 raised violation risk across 5 settings/4 model families; weighting denied requests more in GRPO partially mitigates.

### 3.4 CREMA: Stable RL in LLMs without importance ratios or router replay
- **Authors**: Laurence Aitchison
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.40955 (cs.LG)
- **Abstract (summary)**: Addresses trainer/generator mismatch and staleness causing RL collapse in LLM RL, without importance ratios or router replay.
- **Key innovations**:
  - **CREMA (Score-Centred REINFORCE with KL-to-EMA)**: uses trainer/fixed-generator/fixed-reference policy setup; score-centering + token-level KL penalty to fixed reference yields convergence to a known target distribution (reference tilted toward generator action-value).
  - Asynchronous variant: reference is EMA of trainer, generator updated periodically.
  - **Results** (Reasoning Gym mix, Mistral 5 Nano, 200 steps): 93.2±0.7% held-out Pass@1 (96.7% terminated normally); ablations show collapse/degradation when removing components (plain REINFORCE 0.0%, CISPO+router replay 47.1±1.6%).

### 3.5 SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model
- **Authors**: Yuqi Chen, Sixuan Li, Qinglin He, Xueai Li, Henry Hengyuan Zhao, Arden Sun, Sijie Hu, Zhan Lin, Yunfeng Cai, Bin Zhu, Zhiwu Chen, Ying Li
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.41259 (cs.CL)
- **Abstract (summary)**: Questions whether social simulation requires reasoning about every individual; proposes adaptive-scale prediction while preserving individual interactions.
- **Key innovations**:
  - **SocietyFold** unified social world model trained with **CSSR (Cross-Scale Social Reasoning)**: bottom-up aggregation from individual actions to group/population counts.
  - **Top-down inference**: collective forecasts guide selective reasoning about who acts.
  - **TRACE-TREE dataset**: 10,000 information cascades linked to 22.1M accounts from public social media records.
  - **Results**: SocietyFold-4B reduces next-generation share-count MAE by 29.4% vs best zero-shot among 9 general-purpose LLMs; adaptive inference reduces final cascade-size MAE by 61% and token consumption by 93.4%.

### 3.6 Learning to Trade Efficiently with Financial World Models
- **Authors**: Humzah Merchant, Bradford Levy, Randall Balestriero
- **Institution/Company**: not disclosed on arXiv abs page
- **arXiv**: https://arxiv.org/abs/2612.41421 (cs.LG)
- **Abstract (summary)**: Studies compute allocation between predictive world modeling and task-specific policy learning in financial markets (low signal-to-noise, known downstream objective).
- **Key innovations**:
  - Derives optimal compute allocation between task-agnostic predictive learning and task-specific policy learning under a local gradient-estimation criterion.
  - **LeJEPA-WM**: financial world model that autoregressively predicts pretrained, frozen market representations; lightweight policy head maximizes portfolio Sharpe ratio net of transaction costs.
  - **Results**: higher out-of-sample Sharpe ratios than direct supervision and return-prediction baseline across 10-year backtest with robust transaction-cost model, at a fraction of training compute at largest evaluated budgets.

## 4) Other Relevant Recent Papers (from same past-week scan)

| Area | Paper | Authors (short) | Link |
|---|---|---|---|
| Rec / accessibility | Do Recommender Systems Serve Users with Accessibility Needs? Introducing the AccessRec Benchmark | Nguyen et al. | https://arxiv.org/abs/2612.38365 |
| Search / LLM ranker | RevLLM: Training LLMs as Judges for Web-Scale Search Relevance | (see arXiv) | https://arxiv.org/abs/2612.37843 |
| Search / RAG | Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG | (see arXiv) | https://arxiv.org/abs/2612.39079 |
| Retrieval | Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below 16 Bits | (see arXiv) | https://arxiv.org/abs/2612.39298 |
| Agent / web search | Research Agents Feed Doubts, Not Beliefs: Auditing Belief Framing in Live-Web Search | (see arXiv) | https://arxiv.org/abs/2612.40519 |
| Agent eval | RSIBench: Can AI Agents Improve Their Own Harnesses? | (see arXiv) | https://arxiv.org/abs/2612.41450 |
| Agent memory | Decomposing the Residue of Deletion Requests in Agent Memory | (see arXiv) | https://arxiv.org/abs/2612.41075 |
| Agent safety | ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents | (see arXiv) | https://arxiv.org/abs/2612.41074 |
| LLM eval | Auditing LLM-as-a-Judge Biases in Decision Models | (see arXiv) | https://arxiv.org/abs/2612.41429 |
| RL / post-training | CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training | (see arXiv) | https://arxiv.org/abs/2612.40958 |

## Notes / Method
- Data source: arXiv `/list/cs.IR|cs.LG|cs.CL/pastweek` pages fetched on 2026-12-29; abstracts fetched from individual arXiv abs pages for selected papers.
- Selection bias: prioritized papers whose titles/abstracts clearly match recommendation, CTR/ads/ranking, sequential modeling, LLM agents/RL, and evaluation/reproducibility.
- Affiliation metadata: arXiv abs HTML often omits structured affiliations; where not visible, marked as undisclosed. Check PDF for author affiliations when needed.
- Temporary fetch artifacts were stored under `/private/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/arxiv-daily/` and should be cleaned after report generation.
