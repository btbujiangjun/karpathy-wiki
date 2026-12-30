---
title: arXiv Daily - 2026-12-30
type: synthesis
created: 2026-12-30
updated: 2026-12-30
sources: []
tags: [arxiv, daily, llm, recommendation, advertising, ctr, sequential-modeling, agents, games]
---

# arXiv Daily - 2026-12-30

Scope: recent arXiv submissions (scanned 2026-12-25 to 2026-12-29 listings from cs.LG/cs.IR/cs.AI) focused on AI, LLMs, recommendation, advertising, sequential modeling, CTR, and games. Affiliations are reported when visible on the arXiv abstract page; otherwise marked as not listed on the abstract page.

## 1. SGBC: A Stackelberg Game for Bidding and Charge Correction
- **Authors:** Luzhan Yuan, Jice Liu, Chao Mi, Linghui Meng, Yi Mao, Shengsheng Niu, Xin Zhu, Jie He, Zhangang Lin, Ching Law
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.44833 (submitted 2026-12-28, cs.LG)
- **Abstract (summary):** In auto-bidding systems, campaign-level objectives must be translated into impression-level bids while satisfying cumulative delivery constraints. Because past delivery cannot be changed, a bid-only controller must both value the current impression and correct accumulated constraint violations, creating dynamic entanglement that can hurt allocation efficiency. The paper studies post-auction charge correction to decouple these roles and analyzes its welfare implications.
- **Key innovations:**
  - Proposes a trajectory-level dynamic liquid welfare framework for bounded causal correction, with a finite-horizon performance guarantee.
  - Formulates bidding-vs-correction interaction as **SGBC** (Stackelberg Game for Bidding and Charge correction), with bidding as leader and correction as follower.
  - Introduces **BR-SGBC**, a best-response policy optimization procedure (supervised leader warm-start, follower optimization against frozen leader, trust-region leader updates).
  - Reports offline gains over strong baselines in most dataset settings and statistically significant online A/B gains in platform revenue and social welfare.

## 2. Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation
- **Authors:** Jie Li, Dudu Luo, Jiayang Niu, Ke Deng, Yongli Ren
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.44000 (submitted 2026-12-27, cs.IR)
- **Abstract (summary):** Generative recommenders decode semantic IDs digit-by-digit with beam search, but production catalogs change in real time (items sell out/close/disappear). Simple blocking of unavailable branches leaves probability mass of unavailable items in surviving branches, wasting beam budget. The paper shows a lightweight frequency table can repair much of this loss and proposes a codebook/training approach for better filtering-aware generation.
- **Key innovations:**
  - Diagnoses why branch blocking is insufficient for generative recommenders under high unavailability (up to 90% unavailable).
  - Proposes a training-free popularity/transaction-frequency table to reweight branch scores by the share of best available item; improves Recall@10 by ~10-23% on average across six generative recommenders and brings TIGER close to near-exhaustive search performance.
  - Proposes **BADGER**, which builds a filter-friendly codebook (grouping items wanted by same users), adds a second head on a frozen deployed encoder to emit first two ID digits, and reads last digit from the table.
  - Supports applying any filter without retraining while preserving original-head serving for unfiltered traffic; achieves 8-21% Recall@10 gains without filter and 17-33% at 90% unavailability across 3 large catalogs (>100k items) and 6 backbones, with shorter decoding (21 positions vs 41-101).

## 3. DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation
- **Authors:** Rishabh Misra
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.42339 (submitted 2026-12-25, cs.IR/cs.LG)
- **Abstract (summary):** Generative recommenders use compact L-token Semantic IDs (SIDs) from residual quantization of content embeddings, but common offline evals fit tokenizers on full catalogs before leave-last-one-out splits, leaking future item distributions and hiding codebook drift. DriftSID-Bench provides a strictly causal longitudinal benchmark to measure drift, head-vs-cold tradeoffs, and serving latency.
- **Key innovations:**
  - Introduces **DriftSID-Bench**, a causal 12-window benchmark (396,166 interactions, 22,993 users, 12,259 items, 3 domains) where 57.3% of items arrive after tokenizer freeze, yielding 83,304 Day-0 cold-start events.
  - Compares 4 tokenizers and 6 sequential recommenders (3 seeds) with findings on drift/collision/serving.
  - **SRQ-VAE** (scale-aware orthogonal projection) reduces inter-level residual coupling by 1.9x-6.7x vs Euclidean RQ-VAE and lowers OOD collision rate in all domains.
  - Shows Dense-SASRec beats discrete SID models on zero-shot Day-0 cold recall (1.9x-6.7x), while discrete prefix-decoded SIDs improve Head-Repeat memorization (up to 2.1x) in compact footprints.
  - **MTP-Rank** (parallel multi-token prediction + joint listwise ranking loss) cuts single-query GPU P99 decode latency by 1.3x-2.3x vs 3-step Trie Beam Search while leading discrete SID models on Day-0 cold recall.
  - Quantifies reindexing risk: refitting codebook at T8 mutates >99% of historical tuples and collapses frozen-recommender accuracy by 34%-92%; retraining recommender weights over frozen SRQ-VAE recovers up to 97% of full joint re-index.

## 4. GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation
- **Authors:** Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.41843 (submitted 2026-12-25, cs.IR)
- **Abstract (summary):** Optimizing long-term user retention in short-video recommendation is hard due to heterogeneous user behavior pathways and delayed retention labels versus real-time feedback. GR-MARC unifies delayed offline supervision and online policy calibration for long-term retention optimization.
- **Key innovations:**
  - Multi-attribution reward model trained on delayed-feedback offline data to capture complementary dimensions of long-term user value.
  - Behavior-based user grouping plus group-specific Meta adaptation for personalized reward estimation.
  - Group $\chi^2$-DRO for robustness across heterogeneous groups, emphasizing under-optimized populations; contrastive teacher-student transfer for knowledge sharing across related groups.
  - Calibrates online policy with offline long-term rewards and optimizes session-level objectives via a GRPO-based calibration mechanism.
  - Reports offline chronological-replay gains and online A/B test +0.048% relative improvement in user retention in a production short-video recommendation system.

## 5. AMScale-D Technical Report
- **Authors:** Jiahua Luo, Liangbo Ning, Jushuo Chen, Shuo Yang, Lingyu Wu, Feng Zhang, Bo Fu, Anduin Jiang, Shijie Quan, Yafei Wang, Linghan Zhang, Jieying Lin, Zhiyan Xiao, Tong Yu, Shudong Huang, Jie Jiang, Jiangwei Zeng, Ao Sun, Wenhao Zhang, Ze'en Xu, Zijin Yang, Henghuan Wang, Zhenzhen Chai, Yunbin Tu, Chuntao Hu, Jinming Wang, Biao Li, Zhen Zhang, Wenlin Dong, Fuhuai Liang, Anan Liu, Zhaoren Wu, Tingyu Jiang, Lifeng Wang, Chengguo Yin, Zhangbin Zhu, Lei Xiao, Haijie Gu, Wenqi Fan, Xiangyu Zhao, Xiuqiang He
- **Institution/Company:** Not listed on arXiv abstract page (production advertising scenarios / GMV AB tests indicate industrial deployment context)
- **arXiv:** https://arxiv.org/abs/2612.41739 (submitted 2026-12-25, cs.IR)
- **Abstract (summary):** AMScale-D is a teacher-student distillation architecture for advertising recommendation under practical serving constraints. It scales teachers across parameters/data/features, scenarios, and training paradigm, then distills knowledge into an online-serving student with robustness/debiasing mechanisms.
- **Key innovations:**
  - Three teacher scaling strategies: **In-Domain Teacher** (scale params/data/features within same architecture/paradigm), **Streaming LFM Teacher** (multi-scenario data scaling), **Stationary LFM Teacher** (multi-epoch training for long-term preference capture).
  - Practical distillation framework decoupling teacher/student training with multi-teacher auxiliary towers for robust transfer.
  - Teacher debiasing module to calibrate teacher logits; **A-JSD** (adaptive Jensen-Shannon divergence) as improved distillation objective.
  - Hidden-state distillation to transfer intermediate representations beyond logits.
  - Online A/B tests across 5 advertising scenarios show +0.6% to +4.3% GMV; knowledge transfer rate improves 37% -> 73% and student AUC gain improves 0.344pp -> 0.745pp as components are added.

## 6. The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **Authors:** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.44931 (submitted 2026-12-28, cs.CV/cs.IR; AAAI 2027)
- **Abstract (summary):** E-commerce search ad images are shown alongside competing products, but existing generation methods ignore this competitive context. The paper formulates context-aware ad image generation by modeling historically co-displayed products and optimizing generated images for CTR.
- **Key innovations:**
  - Context-aware ad image generation paradigm using historically co-displayed products as competitive environment context.
  - **Context Modeling Module**: multimodal context encoding, target-dependent relevance reweighting/denoising, context memory with target-query extraction of competitive features.
  - **Context Comparative Strategist** (SFT-specialized): decides semantic generation plan and predicts CTR ranking of generated rollouts.
  - Diffusion decoder renders image from semantic plan; ranking converted into relative rewards for GRPO to optimize expected CTR.
  - Builds **ContextAd** dataset: >7M target-context associations and 22M click records; offline+online evaluations validate effectiveness.

## 7. When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- **Authors:** Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, Yuhao Luo, Jinyuan Zhao, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.44930 (submitted 2026-12-28, cs.CV/cs.IR; AAAI 2027)
- **Abstract (summary):** Multimodal ad generation requires coordinated image-title pairs; decoupled pipelines suffer from weak multimodal synergy and unimodal reward bias. CoDiA jointly plans text+visual priors and renders images, optimizing both with CTR-oriented multimodal RL.
- **Key innovations:**
  - **CoDiA**: cooperative Diffusion-Autoregressive paradigm; AR semantic planner jointly predicts ad titles and visual priors; diffusion visual renderer synthesizes aligned images conditioned on those signals.
  - **Self-Evaluation Coordination (SEC)**: planner self-assesses coordination quality of title+visual priors and revises suboptimal plans before costly rendering.
  - **MGRPO** (Multimodal Group Relative Policy Optimization): optimizes AR planner and DM renderer jointly using reduced-bias CTR feedback from image-title pairs.
  - Builds **MAd** dataset: >3.27M ad image-title pairs and 351M real user interactions.
  - Offline/online results show improved multimodal generation quality and real-world ad effectiveness.

## 8. GameLoop: Recurrent Decision Model for Real-Time Visual Game Control
- **Authors:** Jiacheng Sui, Zhongxu Sun, Zhicheng Liu, Wenlin Liu, Ting-Bing Xu, Huilin Deng, Kangning Niu, Junjun Hu, Zhongliang Zhang, Hongyu Pan, Fan Jiang, Mu Xu
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.44595 (submitted 2026-12-28, cs.AI)
- **Abstract (summary):** Real-time visual game control requires balancing deliberation and strict reaction latency. Existing VLA policies trade off serial decoding latency vs fixed-compute parallelism. GameLoop is a recurrent VLA controller that predicts multi-step action chunks in parallel and refines uncertain actions.
- **Key innovations:**
  - 1B recurrent VLA controller combining a weight-shared **Loop Transformer** with schema-portable, non-autoregressive grouped pointer readout for parallel multi-step action-chunk prediction.
  - Confidence-based mechanism: high-confidence Loop-1 actions lock individually and guide Loop-2 refinement on remaining uncertain actions via typed cross-loop feedback attention under a decoupled two-update objective.
  - Across 20 GameDojo games (120 bosses): eliminates format errors, runs 141.9 ms/step on a single GPU, achieves 41.7% Easy Real-time win rate and 62.8% boss progress, outperforming 4B GameDojo-4B across real-time tiers and fixed-depth inference.
  - Extends to **GameLoop-Bench** in GTA V for open-world instruction following (31.0% vs 16.0% task completion vs Qwen3.8-Max, preliminary).

## 9. Trading Off Autonomy and Learning with Adaptive LLM Cascades
- **Authors:** Yilun Hua, Yoav Artzi
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.45373 (submitted 2026-12-29, cs.LG/cs.AI; accepted to ICLR 2027 per listing)
- **Abstract (from listing context):** Studies adaptive LLM cascades to balance autonomy and learning (details on abstract page; selected for LLM systems relevance).
- **Key innovations (from listing/metadata):**
  - Frames LLM cascade routing as a tradeoff between autonomous execution and opportunities to learn/improve.
  - Proposes an adaptive cascade mechanism for deciding when to escalate/defer across models. (See abstract page for full method details.)

## 10. Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment
- **Authors:** Yijia Fan, Jing Yang, Mingyu Liu, Kaitong Cai, Jian Wang, Keze Wang, Jusheng Zhang
- **Institution/Company:** Not listed on arXiv abstract page
- **arXiv:** https://arxiv.org/abs/2612.45238 (submitted 2026-12-29, cs.LG/cs.AI; ACL 2026 comment)
- **Abstract (from listing context):** Applies RL alignment to diffusion LLMs using an energy-based Gibbs alignment formulation.
- **Key innovations (from listing/metadata):**
  - Targets alignment/RL fine-tuning for diffusion LLMs (a non-autoregressive LLM paradigm).
  - Uses energy-based Gibbs alignment objective for RL training. (Code/logs referenced in arXiv comments.)

## Quick Takeaways (for this scan)
- **Ads/CTR/Recommendation systems:** Strong industrial focus on *end-to-end business objectives* (retention, GMV, CTR, revenue/social welfare) with causal/robust evaluation (GR-MARC, AMScale-D, SGBC, CoDiA/ContextAd).
- **Generative recommendation:** Practical serving constraints are central - real-time item availability filtering (BADGER) and codebook drift/cold-start/latency tradeoffs (DriftSID-Bench) expose gaps missed by leaky offline evals.
- **LLM/Agentic & control:** Real-time control favors recurrent/parallel action decoding over pure autoregressive generation (GameLoop); LLM systems work explores cascade autonomy/learning tradeoffs and RL for diffusion LLMs.
- **Evaluation caveat:** Several papers highlight leakage/measurement pitfalls (catalog-leakage in SID evals, unimodal reward bias, delayed-feedback mismatch), suggesting benchmark/protocol design is as important as model design.
