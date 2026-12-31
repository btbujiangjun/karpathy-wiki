---
title: arXiv Daily - 2026-12-31
type: synthesis
created: 2026-12-31
updated: 2026-12-31
sources: []
tags: [arxiv, daily, llm, recommendation, advertising, ctr, sequential-modeling, agents, games, retrieval]
---

# arXiv Daily - 2026-12-31

Scope: recent arXiv submissions sampled from cs.IR / cs.AI / cs.LG / cs.CL listings (primarily 2026-12-25 to 2026-12-29 submissions visible on 2026-12-31), focused on AI, LLMs, recommendation, advertising, sequential modeling, CTR/bidding, and games. Affiliation/company is reported when visible in the arXiv Atom feed or abstract-page comment; otherwise marked as not listed on arXiv.

## 1. SGBC: A Stackelberg Game for Bidding and Charge Correction
- **Authors:** Luzhan Yuan, Jice Liu, Chao Mi, Linghui Meng, Yi Mao, Shengsheng Niu, Xin Zhu, Jie He, Zhangang Lin, Ching Law
- **Institution/Company:** Not listed on arXiv (industrial auto-bidding context implied by online A/B test)
- **arXiv:** https://arxiv.org/abs/2612.44833 (2026-12-28, cs.LG)

**Abstract (summary):** Auto-bidding systems translate campaign-level objectives into impression-level bids under cumulative delivery constraints. Because past delivery is irreversible, bid-only control must simultaneously value the current impression and correct accumulated constraint violations, creating dynamic entanglement that degrades allocation efficiency. The paper studies post-auction charge correction as a way to decouple valuation and constraint correction, and analyzes the joint optimization of bidding and correction.

**Key innovations:**
- **Trajectory-level dynamic liquid welfare framework** for bounded causal charge correction, with a finite-horizon performance guarantee.
- **SGBC (Stackelberg Game for Bidding and Charge correction):** models bidding as leader and correction as follower to capture strategic interaction.
- **BR-SGBC:** practical best-response policy optimization with supervised leader warm-start, follower optimization against a frozen leader, and trust-region leader updates.
- **Results:** offline gains over strong baselines in most dataset settings; online A/B test shows statistically significant gains in platform revenue and social welfare.

## 2. Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation
- **Authors:** Jie Li, Dudu Luo, Jiayang Niu, Ke Deng, Yongli Ren
- **Institution/Company:** Not listed on arXiv
- **arXiv:** https://arxiv.org/abs/2612.44000 (2026-12-27, cs.IR)

**Abstract (summary):** Generative recommenders decode semantic IDs digit-by-digit with beam search, but production catalogs change in real time (sold-out/closed/removed items). Existing systems block branches with no available item, yet surviving branches still carry probability mass from unavailable items, wasting beam budget. The paper shows a lightweight frequency table can repair much of the loss and proposes a codebook/training design that makes filtering-aware generation efficient.

**Key innovations:**
- **Failure-mode diagnosis:** explains why branch blocking is insufficient when unavailable-item ratios are high (up to 90%).
- **Training-free repair:** uses a global purchase-frequency table to rescale branch scores by the share of the best available item; improves Recall@10 by ~10-23% on average across 6 generative recommenders and brings TIGER close to near-exhaustive search.
- **BADGER:** builds a filter-friendly codebook (items grouped when wanted by same users), adds a second head on a frozen deployed encoder to emit first two ID digits, and reads the last digit from the table.
- **Serving properties:** supports arbitrary filters without retraining while preserving original-head serving for unfiltered traffic; +8-21% Recall@10 without filter and +17-33% at 90% unavailability across 3 large catalogs (>100k items) and 6 backbones; reduces decoding to 21 positions (vs 41-101).

## 3. DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation
- **Authors:** Rishabh Misra
- **Institution/Company:** Not listed on arXiv (independent researcher/project; dataset/code released)
- **arXiv:** https://arxiv.org/abs/2612.42339 (2026-12-25, cs.IR/cs.LG)

**Abstract (summary):** Generative recommenders use compact L-token Semantic IDs (SIDs) from residual quantization of content embeddings. Common offline evaluations fit tokenizers on full catalogs before leave-last-one-out splits, leaking future item distributions and hiding codebook drift. DriftSID-Bench is a strictly causal longitudinal benchmark for measuring drift, head-vs-cold tradeoffs, and serving latency.

**Key innovations:**
- **Causal benchmark:** 12 windows, 396,166 chronological interactions, 22,993 users, 12,259 items across 3 domains; 57.3% of items arrive after tokenizer freeze, yielding 83,304 Day-0 cold-start events.
- **SRQ-VAE:** scale-aware orthogonal projection reduces inter-level residual coupling |cos(e_l, r_{l+1})| by 1.9x-6.7x vs Euclidean RQ-VAE and lowers OOD collision rate in all domains.
- **Head-vs-cold tradeoff finding:** Dense-SASRec beats discrete SID models on zero-shot Day-0 cold recall (1.9x-6.7x), while discrete prefix-decoded SIDs improve Head-Repeat memorization (up to 2.1x) in compact footprints.
- **MTP-Rank:** parallel multi-token prediction + joint listwise ranking cuts single-query GPU P99 decode latency by 1.3x-2.3x vs 3-step Trie Beam Search while leading discrete SID models on Day-0 cold recall.
- **Reindexing risk quantification:** refitting codebook at T8 mutates >99% of historical tuples and collapses frozen-recommender accuracy by 34%-92%; retraining recommender weights over frozen SRQ-VAE recovers up to 97% of full joint re-index.

## 4. GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation
- **Authors:** Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen
- **Institution/Company:** Not listed on arXiv (production short-video recommendation system indicated)
- **arXiv:** https://arxiv.org/abs/2612.41843 (2026-12-25, cs.IR)

**Abstract (summary):** Optimizing long-term user retention in short-video recommendation is difficult because users follow heterogeneous behavior pathways and retention labels are delayed relative to real-time interactions. GR-MARC unifies delayed offline supervision and online policy calibration to optimize long-term retention.

**Key innovations:**
- **Multi-attribution reward model:** trained on delayed-feedback offline data to capture complementary dimensions of long-term user value.
- **Behavior-based grouping + Meta adaptation:** group-specific personalization for reward estimation under behavioral heterogeneity.
- **Group-robust optimization:** group $\chi^2$-DRO emphasizes under-optimized populations; contrastive teacher-student transfer shares knowledge across related groups.
- **Online calibration:** calibrates online policy with offline long-term rewards and optimizes session-level objectives via a GRPO-based calibration mechanism.
- **Results:** improved offline chronological-replay performance; online A/B test yields +0.048% relative improvement in user retention in production.

## 5. AMScale-D Technical Report
- **Authors:** Jiahua Luo, Liangbo Ning, Jushuo Chen, Shuo Yang, Lingyu Wu, Feng Zhang, Bo Fu, Anduin Jiang, Shijie Quan, Yafei Wang, Linghan Zhang, Jieying Lin, Zhiyan Xiao, Tong Yu, Shudong Huang, Jie Jiang, Jiangwei Zeng, Ao Sun, Wenhao Zhang, Ze'en Xu, Zijin Yang, Henghuan Wang, Zhenzhen Chai, Yunbin Tu, Chuntao Hu, Jinming Wang, Biao Li, Zhen Zhang, Wenlin Dong, Fuhuai Liang, Anan Liu, Zhaoren Wu, Tingyu Jiang, Lifeng Wang, Chengguo Yin, Zhangbin Zhu, Lei Xiao, Haijie Gu, Wenqi Fan, Xiangyu Zhao, Xiuqiang He
- **Institution/Company:** Not listed on arXiv (industrial advertising recommendation / GMV A/B tests indicated)
- **arXiv:** https://arxiv.org/abs/2612.41739 (2026-12-25, cs.IR)

**Abstract (summary):** AMScale-D is a teacher-student distillation architecture for advertising recommendation that aims to improve recommendation capability under practical serving constraints. It scales teachers across parameters/data/features, scenarios, and training paradigms, then distills knowledge into an online-serving student with debiasing and richer transfer objectives.

**Key innovations:**
- **Three teacher scaling strategies:** In-Domain Teacher (scale params/data/features within same architecture/paradigm), Streaming LFM Teacher (multi-scenario data scaling), Stationary LFM Teacher (multi-epoch training for long-term preferences).
- **Decoupled distillation framework:** separates teacher/student training and uses multi-teacher auxiliary towers for robust transfer.
- **Bias/objective improvements:** teacher debiasing module to calibrate teacher logits; **A-JSD** (adaptive Jensen-Shannon divergence) distillation objective.
- **Hidden-state distillation:** transfers intermediate representations beyond logits.
- **Results:** online A/B tests across 5 advertising scenarios show +0.6% to +4.3% GMV; knowledge transfer rate improves 37% -> 73% and student AUC gain improves 0.344pp -> 0.745pp as components are added.

## 6. ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos
- **Authors:** Ling Li, Liu Chenxu, Chi Zhang, Yusi Zhang
- **Institution/Company:** Not listed on arXiv (deployed commerce-video system indicated)
- **arXiv:** https://arxiv.org/abs/2612.46318 (2026-12-29, cs.IR)

**Abstract (summary):** New commerce videos need an audience before feedback exists. ColdCast predicts audiences from video transcripts, product details, and early interactions. A language model generates audience codes for a requested behavior, and predictions are inverted hourly so requests can retrieve videos without running the model at query time.

**Key innovations:**
- **Generative audience indexing:** LLM-generated audience codes for cold-start commerce videos, inverted into a retrievable index.
- **Operational design:** hourly index refresh; supports retrieval without online LLM inference per request.
- **Cold-start evaluation:** replay of 7,235 videos with no feedback at entry; under immediate indexing, share of videos matching an audience that later clicked rose from 0.51% (two-tower) to 0.78% (ColdCast).
- **System-level measurement:** full-test click-recall lead (+0.443pp at equal storage; +0.210pp after matching list lengths); online two-sided 20-day experiment evaluated full channel (includes vector routes) with mixed business metrics (GMV/user +6.25% in initial distribution, -0.57% across recommended commerce videos).

## 7. After Cold Start: Why Post-Cutoff Items Still Miss the Candidate List
- **Authors:** Xiang Chen, Kong Wang
- **Institution/Company:** Tongji University; Hunan University (per arXiv comment/affiliation metadata)
- **arXiv:** https://arxiv.org/abs/2612.45997 (2026-12-29, cs.IR)

**Abstract (summary):** The paper replays 575,488 daily recommendation requests across six domains to diagnose why items first seen after training still miss candidate lists. It analyzes retrieval misses under a graph/two-hop candidate-generation setup and tests whether post-cutoff neighbors explain recoverable misses.

**Key innovations:**
- **Large-scale replay diagnosis:** 148,869 target events with >=20 prior interactions; 54.62% miss top-120 with 32 neighbors/anchor and two-hop retrieval; no stream proposes item in 97.49% of misses.
- **Domain-specific miss taxonomy:** Steam/MovieLens misses often have direct edges beyond rank 64; four Amazon categories often lack direct edges from recent anchors.
- **Selective expansion experiment:** adding only post-cutoff neighbors (ranks 33-64) raises user-averaged coverage by 0.393-4.127pp across six domains; adding pre-cutoff neighbors too costs 0.261-6.062pp relative to selective policy.
- **Retrieval-vs-popularity insight:** on Steam selective expansion recovers 4,281/4,330 hits lost under full expansion; personal paths beat matched donor paths in all six domains, but recent popularity still beats personal paths in the sole locally prespecified Industrial & Scientific comparison.

## 8. Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach
- **Authors:** Heyu Chen, Junkang Wu, Guoqing Hu, Kexin Huang, Xiang Wang, Jiancan Wu
- **Institution/Company:** Not listed on arXiv
- **arXiv:** https://arxiv.org/abs/2612.43339 (2026-12-27, cs.IR; ICML 2026 per comment)

**Abstract (summary):** Post-training adaptation is central for LLM-based recommendation, but preference optimization methods such as DPO can suffer reward hacking: models exploit reward-signal imperfections, improving training metrics without real recommendation gains. The paper analyzes this from a gradient perspective and proposes a pseudo-negative-based preference optimization method.

**Key innovations:**
- **Gradient-level diagnosis:** formalizes an **$\varepsilon$-insensitive region** where pairwise updates barely affect ordering between positives and unsampled negatives.
- **Theory under Bradley-Terry:** shows such regions can occupy a substantial fraction of preference space, causing misaligned rankings.
- **SIRIUS (Simulated Preference Optimization for Reward-hacking mitigation using Pseudo-negatives):** introduces pseudo-negative samples to enrich contrastive signals and shrink insensitive regions.
- **Results:** consistent ranking-quality improvements and reduced reward hacking across three public benchmarks; code released.

## 9. The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **Authors:** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang
- **Institution/Company:** Not listed on arXiv (e-commerce/search advertising deployment context implied)
- **arXiv:** https://arxiv.org/abs/2612.44931 (2026-12-28, cs.CV/cs.IR; AAAI 2027 per comment)

**Abstract (summary):** E-commerce search ad images are displayed alongside competing products, but existing generation methods ignore competitive context. The paper formulates context-aware ad image generation by modeling historically co-displayed products and optimizing generated images for CTR.

**Key innovations:**
- **Context-aware generation paradigm:** uses historically co-displayed products as competitive-environment context for ad image generation.
- **Context Modeling Module:** multimodal context encoding, target-dependent relevance reweighting/denoising, and context memory with target-query extraction of competitive features.
- **Context Comparative Strategist:** SFT-specialized module that decides semantic generation plan and predicts CTR ranking of generated rollouts.
- **CTR-oriented optimization:** diffusion decoder renders from semantic plan; ranking converted into relative rewards for GRPO to optimize expected CTR.
- **Dataset/results:** builds **ContextAd** (>7M target-context associations, 22M click records); offline+online evaluations validate effectiveness.

## 10. When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- **Authors:** Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, Yuhao Luo, Jinyuan Zhao, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang
- **Institution/Company:** Not listed on arXiv (advertising platform deployment context implied)
- **arXiv:** https://arxiv.org/abs/2612.44930 (2026-12-28, cs.CV/cs.IR; AAAI 2027 per comment)

**Abstract (summary):** Multimodal ad generation needs coordinated image-title pairs; decoupled pipelines suffer from weak multimodal synergy and unimodal reward bias. CoDiA jointly plans text+visual priors and renders images, optimizing both with CTR-oriented multimodal RL.

**Key innovations:**
- **CoDiA (Cooperative Diffusion-Autoregressive) paradigm:** AR semantic planner jointly predicts ad titles and visual priors; diffusion visual renderer synthesizes aligned images conditioned on those signals.
- **Self-Evaluation Coordination (SEC):** planner self-assesses coordination quality of title+visual priors and revises suboptimal plans before costly rendering.
- **MGRPO:** Multimodal Group Relative Policy Optimization jointly optimizes AR planner and DM renderer using reduced-bias CTR feedback from image-title pairs.
- **Dataset/results:** builds **MAd** (>3.27M ad image-title pairs, 351M real user interactions); offline/online results show improved multimodal generation quality and real-world ad effectiveness.

## 11. GameLoop: Recurrent Decision Model for Real-Time Visual Game Control
- **Authors:** Jiacheng Sui, Zhongxu Sun, Zhicheng Liu, Wenlin Liu, Ting-Bing Xu, Huilin Deng, Kangning Niu, Junjun Hu, Zhongliang Zhang, Hongyu Pan, Fan Jiang, Mu Xu
- **Institution/Company:** Not listed on arXiv
- **arXiv:** https://arxiv.org/abs/2612.44595 (2026-12-28, cs.AI)

**Abstract (summary):** Real-time visual game control requires balancing deliberation and strict reaction latency. Existing VLA policies face a tradeoff between serial decoding latency and fixed-compute parallelism. GameLoop is a recurrent VLA controller that predicts multi-step action chunks in parallel and refines uncertain actions.

**Key innovations:**
- **Recurrent VLA architecture:** 1B model combining a weight-shared **Loop Transformer** with schema-portable non-autoregressive grouped pointer readout for parallel multi-step action-chunk prediction.
- **Confidence-guided two-loop refinement:** high-confidence Loop-1 actions lock individually and guide Loop-2 refinement on uncertain actions via typed cross-loop feedback attention under a decoupled two-update objective.
- **Performance/latency:** across 20 GameDojo games (120 bosses), eliminates format errors, runs 141.9 ms/step on a single GPU, achieves 41.7% Easy Real-time win rate and 62.8% boss progress; outperforms 4B GameDojo-4B across real-time tiers and fixed-depth inference.
- **Generalization probe:** extends to **GameLoop-Bench** in GTA V for open-world instruction following (31.0% vs 16.0% task completion vs Qwen3.8-Max, preliminary).

## 12. Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention
- **Authors:** Rohun Agrawal, Hongfei Zhang, Venkata Anoop Suhas Kumar Morisetty, Kuan Heng Lin, Mihir Agarwal, Aleksander Holynski, Davis Wertheimer, Naigang Wang, Pavel Izmailov, Micah Goldblum
- **Institution/Company:** Not listed on arXiv
- **arXiv:** https://arxiv.org/abs/2612.44477 (2026-12-28, cs.CL/cs.AI/cs.IR/cs.LG)

**Abstract (summary):** RAG is a common way to ground LMs in external information, but it is a post-hoc scaffold with brittle lookup and high prefill cost. Retrieval Layers are end-to-end learnable sparse cross-attention layers that perform fast latent-space lookup over external text instead of prefilling retrieved text into context.

**Key innovations:**
- **Retrieval Layers:** trainable sparse cross-attention module for latent-space external-text lookup, integrable into existing LMs with minor post-training cost.
- **ReLay-LM:** inserts a Retrieval Layer into off-the-shelf Qwen3-4B and fine-tunes with custom SFT+RL datasets.
- **Efficiency/quality:** on challenging multi-hop QA benchmarks, higher accuracy than vanilla and post-trained RAG while reducing per-query time-to-first-token by >3x.
- **Long-context retrieval:** strong long-conversation recall and needle-in-a-haystack retrieval extended to 32M tokens.

## Notes
- Data source: arXiv Atom API / arXiv recent listings sampled on 2026-12-31. Some targeted API queries were rate-limited during collection; this report prioritizes relevant recent papers with complete metadata available.
- Affiliations are often missing from arXiv Atom metadata; where not visible, they are marked as not listed on arXiv.
