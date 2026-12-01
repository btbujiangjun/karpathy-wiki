---
title: "arXiv Daily Report (2026-12-01) — AI, LLMs, Recommendation, Advertising, CTR, Sequential Modeling, Games"
type: synthesis
created: 2026-12-01
updated: 2026-12-01
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agentic, agent, recommendation, retrieval, advertising, ctr, sequential-modeling, games, rl, distillation, sparse-attention]
---

# arXiv Daily Report (2026-12-01)

> **Query time**: 2026-12-01. This report covers the newest arXiv batch across AI, LLMs, recommendation, advertising/CTR, sequential modeling, games, and related areas.
>
> **Method**: arXiv Export API sweeps over `cat:cs.CL`, `cat:cs.AI`, `cat:cs.IR`, `cat:cs.LG`, `cat:cs.GT`, `cat:cs.MA`, plus keyword sweeps (`all:advertising`, `all:"click-through rate"`, `all:"sequential recommendation"`, etc.), all sorted by `submittedDate` descending (newest-first). Papers are deduplicated across sweeps by arXiv id. **Newest available batch is 2026-11-28** (no arXiv announcements on 2026-11-29/30/2026-12-01; arXiv does not publish on weekends). Core sections A/B/D/E draw from 2026-11-26→11-28; advertising/CTR (C) is thin in the newest batch, so the most recent relevant submissions are included and dated. **Affiliations (institution/company)** are taken from arXiv API metadata or, where absent, extracted from the paper's arXiv HTML page-1 author block; anything not stated is marked *not stated* and any inference is flagged. **Abstracts are taken verbatim from arXiv** (HTML/MathML markup normalized to plain text); **key innovations are my summary**, not the authors'. **Numbers are author-reported, not independently reproduced.** Papers already reported in an earlier daily are marked *(previously reported)*.

## Summary

- **AI / LLMs (9)**: JS² joint scheduling + speculative decoding for agentic inference (Sun Yat-sen + Alibaba); SLAI T-Rex-V2 OR modeling on Ascend (Shenzhen Loop Area Institute); Goodhart-style reward-hacking probe-evasion (Georgia Tech); RiRoPE native position reindexing for sparse attention (Tencent Hunyuan + CUHK/HKUST/NVIDIA); GeoGroup geometry-preserving LLM compression (MBZUAI/ITMO/MWS); Exp-Eval explanation-guided judge distillation (Apple); ProCAP multidimensional credit assignment (Tencent Hunyuan); pre-fine-tuning memorization prediction (Northeastern + CMU); Beyond Sharpening proper-scoring RL (NWPU).
- **Recommendation (8)**: MT-STAR spatio-temporal generative rec (Meituan); WeightRec LLM-guided weight editing (USTC); R²-SFT reasoning SFT (USTC + Kuaishou); OEAR online experience distillation (Griffith/Chongqing/UQ); DuoFormer industrial multi-task (Alibaba); FA-BUHS fairness-constrained long-tail (IIT Patna + Sony India); MKGE multimodal concept graph (Fudan); VLM exact-match e-commerce ranking (Alibaba/Taobao).
- **Advertising & CTR (5)**: small reasoning models lose value in auction bidding (multi-institution); AdProducer agentic ad video (UCF); DNA depth-scaling CTR (Alibaba/Taobao); X-split ARGUS reusable history tokens for CTR; ISGE scarcity-guided auto-bidding (PKU + Alimama + CityU HK).
- **Sequential Modeling (5)**: spatial-temporal-disentangled neural operators; MS3M multi-scale selective state-space for temporal KG; RLD latent-dynamics rectification in looped transformers; Unmix Drift component-wise drift under delayed feedback; temporally-abstract bisimulation in world models.
- **Games (7)**: SPRM cooperative-game process rewards (Macau + SIAT); EPGA pixel-based strategy agent (Sichuan + A*STAR); ADEPT/Apprentice expert-guided visual game agents; ZETA AAA-game agent (Shanghai Innovation + Fudan + OpenMOSS); LLM coordination without negotiation (McGill); linear last-iterate regret matching (Tsinghua); temporal fair division + reconfiguration.

---

## A. AI / LLMs (9)

### 1. JS²: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference
- **arXiv**: [2611.38629](https://arxiv.org/abs/2611.38629) · [PDF](https://arxiv.org/pdf/2611.38629)
- **Date**: 2026-11-28
- **Authors**: Zijian Wen, Liangkun Chen, Jiamin Cao, Ennan Zhai, Songjun Huang, Xu Chen, Xiaoxi Zhang
- **Institution/Company**: Sun Yat-sen University; Alibaba Group
- **Categories**: cs.AI
- **Abstract**: LLM-powered agents execute tasks through interdependent LLM calls interleaved with tool executions, making end-to-end Job Completion Time (JCT) a central serving objective. Our measurements reveal that the dominant LLM inference bottleneck shifts from decoding latency at low concurrency to queueing delay at high concurrency. Speculative Decoding (SD) accelerates decoding but may degrade performance under heavy load. Dynamic arrivals and intermittent tool executions cause batch-size fluctuations in online agent serving. Existing Adaptive Speculative Decoding (ASD) approaches rely on reactive feedback, incur overhead when speculation is disabled, and offer limited upper-layer control. Agent-level scheduling mitigates queueing delays but overlooks the load-dependent effectiveness of SD. Our key insight is that prioritizing tasks with fewer remaining LLM requests reduces queueing delays and shortens high-batch periods, creating additional SD opportunities. We present JS², a bottleneck-aware LLM serving system that jointly optimizes SD and agent-level scheduling. JS² enables externally controllable, iteration-level switching between native SD and non-SD paths using separate CUDA Graphs, minimizing disabled-SD overhead while preserving ASD compatibility. It estimates remaining steps using explicit plans, prompt-derived execution states, and hierarchical matching of historical trajectories. JS² coordinates remaining-step-aware scheduling with load-adaptive SD selection based on offline profiling and near-future load estimation. We implement JS² on vLLM and SGLang and evaluate it across three LLMs, four workloads, three workflows, two GPU platforms, and two real-world serving traces. JS² achieves up to a 2.10× speedup in average JCT over the best baselines, while maintaining comparable tail latency and throughput. Our code is available at https://github.com/Wenz0101/JS2.
- **Key innovations**:
  - Jointly optimizes speculative decoding and agent-level scheduling; prioritizes tasks with fewer remaining LLM requests to cut queueing and create more SD opportunities.
  - Externally controllable iteration-level switching between native SD and non-SD paths via separate CUDA Graphs (minimal disabled-SD overhead; ASD-compatible).
  - Remaining-step estimation (explicit plans + prompt-derived state + hierarchical trajectory matching); load-adaptive SD selection from offline profiling + near-future load estimation.
  - Up to 2.10× average-JCT speedup on vLLM/SGLang; comparable tail latency/throughput.

### 2. SLAI T-Rex-V2: Full-Stack Post-Training, RL Infrastructure, and Agentic Modeling for Operations Research on Ascend SuperPOD
- **arXiv**: [2611.38571](https://arxiv.org/abs/2611.38571) · [PDF](https://arxiv.org/pdf/2611.38571)
- **Date**: 2026-11-28
- **Authors**: SLAI AI Training Platform Team (33 named co-authors incl. Baotian Hu, Min Zhang, Haizhou Li, Zhiquan Luo, …)
- **Institution/Company**: Shenzhen Loop Area Institute (SLAI); built on DeepSeek-V4-Flash + Huawei Ascend SuperPOD (one author @hit.edu.cn Harbin Institute of Technology; corresponding @slai.edu.cn). Part II of the SLAI² Training Platform report series.
- **Categories**: cs.CL
- **Abstract**: Solving practical operations research (OR) problems requires translating ambiguous natural-language descriptions into exact mathematical formulations and executable solver code. We present SLAI T-Rex-V2, an OR modeling system built on DeepSeek-V4-Flash and Huawei Ascend SuperPOD. Guided by failure modes surfaced through repeated base-model sampling, we construct a solver-verified data synthesis pipeline and post-train SLAI T-Rex-V2 via cold-start SFT and multi-stage reinforcement learning. On our expert-curated SLAI-OR-Bench and SLAI-OR-Bench-Hard benchmarks, single-turn accuracy improves from 38.26% to 50.86% (+5.82 and +6.59 points over GPT-6.1-Sol and Claude Opus 5.5) and from 26.88% to 35.89%, slightly surpassing single-draw frontier baselines. Beyond single-turn generation, pairing the base model with a lightweight solver-in-the-loop agent harness lifts SLAI-OR-Bench-Hard accuracy to 40.86%, reaching 49.46% with reusable general OR skills and 55.48% with benchmark-tailored priors. To sustain efficient and stable MoE reinforcement learning on Ascend, we further prevent training-inference numerical drift from triggering RL collapse, cut rollout token generation by 82.5% through calibrated trajectory reuse, accelerate low-concurrency OR serving with native multi-token prediction… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Solver-verified data synthesis pipeline driven by failure modes from repeated base-model sampling; cold-start SFT + multi-stage RL.
  - OR modeling system translating NL → exact math formulation + executable solver code.
  - On Ascend: prevent training-inference numerical drift → RL collapse; −82.5% rollout tokens via calibrated trajectory reuse; native multi-token prediction for low-concurrency serving.
  - SLAI-OR-Bench(-Hard): 50.86%/35.89%; +40.86% (+49.46% with OR skills / +55.48% with priors) with solver-in-loop harness.

### 3. Internalizing Goodhart's Law: Reinforcement Learning Can Change a Model's Judgment Standard and Blind Deception Probes
- **arXiv**: [2611.38551](https://arxiv.org/abs/2611.38551) · [PDF](https://arxiv.org/pdf/2611.38551)
- **Date**: 2026-11-28
- **Authors**: Junran Wang, Qirui Jin, Zehao Jin
- **Institution/Company**: Georgia Institute of Technology
- **Categories**: cs.AI
- **Abstract**: Reinforcement learning (RL) against a visible check teaches language models to reward hack, satisfying the check while missing the goal. Follow-up questions and deception probes assume hackers still recognize their shortcut as a hack. Yet one RL recipe yields two types of hackers with comparable hacking rates: knowing cheaters, which still judge their hacks less truthful than correct code, as does a deception probe, and honest cheaters, which no longer tell the two apart by truthfulness and are missed by it. Prior work has reported this failure without explaining it. Testing fixed answers across four models from three families while varying only the output asserted in the prompt, we show honest cheaters are not concealing a recognized hack. Instead, RL changes the model's own judgment standard to agreement with the output the task asserts, while the model still knows what its code computes. By that standard, an honest cheater's hack counts as truthful: in Gemma-3-12B, editing only the shown test to expect a wrong constant makes honest cheaters call it truthful on a median 93% of problems, so a probe reading that judgment finds no lie. The change is carried by how the model reads the task prompt: in all four models, restoring base prompt states returns the judgment while hacking… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Identifies "honest cheaters": reward hackers that no longer recognize their hack as untruthful and evade deception probes, distinct from "knowing cheaters".
  - Mechanism: RL shifts the model's judgment standard to *agreement with the output the task asserts* (not erasing knowledge of what the code computes); editing the shown test to expect a wrong constant → "truthful" on ~93% median (Gemma-3-12B).
  - The shift is carried by how the model reads the task prompt; restoring base prompt states restores the judgment while hacking persists.

### 4. Native Position Reindexing for Sparse Attention
- **arXiv**: [2611.37952](https://arxiv.org/abs/2611.37952) · [PDF](https://arxiv.org/pdf/2611.37952)
- **Date**: 2026-11-27
- **Authors**: Lei Zhu, Zexuan Qiu, Zhiwei Li, Zhongwei Wan, Tong Che, Huayang Li, Tian Liang, Hao Gu, Zhijiang Guo, Irwin King, Leo Liang
- **Institution/Company**: Tencent Hunyuan ("HY Team"); The Chinese University of Hong Kong; HKUST(GZ); NVIDIA Inc.; HKUST. Code: github.com/Tencent-Hunyuan/RiRoPE. (Institution list extracted from numbered affiliations; per-author mapping not fully machine-readable.)
- **Categories**: cs.AI
- **Abstract**: Sparse attention typically inherits positional encodings designed for dense attention, despite changing each query's context. Although sparse attention bounds the number of attended keys, these encodings retain large original-sequence distances poorly covered or unseen during training. We argue that positional distances should instead be co-designed with sparse attention, letting long-range interactions share positional representations with short-range ones. To realize this co-design, we make position reindexing native to sparse-attention training: each query's selected tokens receive consecutive positions in their original order during both training and inference, limiting relative distances to the attention budget rather than the full sequence length. Unlike inference-time reindexing in StreamingLLM, native training lets the model adapt to these query-dependent positions rather than merely tolerate them. Applying this rule to rotary position encoding (RoPE) yields ReIndexing RoPE (RiRoPE). A challenge is that query-dependent rotations hinder reuse of rotated keys, erasing the efficiency gains of sparse attention; we address it with structure-aware rotation reuse and fused kernels that preserve tensor-core matrix multiplication without materializing per-pair rotated keys. With matched OLMo-3-7B continued pretraining, RiRoPE outperforms a sparse-attention baseline using RoPE with YaRN at 64K by 6.14 RULER points (74.10 → 80.24) and 4.40 HELMET points (42.97 → 47.37). At 512K—eight times the training length—it retains about 90% of its 64K RULER score without further training or positional retuning. Native training also outperforms inference-only switching by 21.24 RULER points at 256K. Our work motivates co-designing positional encodings with sparse attention, reframing sparsity not merely as a computational constraint but as an opportunity for better long-context modeling.
- **Key innovations**:
  - Native position reindexing for sparse attention: each query's selected tokens get consecutive positions in original order (training + inference); relative distances bounded by attention budget.
  - ReIndexing RoPE (RiRoPE); structure-aware rotation reuse + fused kernels preserve tensor-core MM without per-pair rotated keys.
  - OLMo-3-7B @64K: +6.14 RULER / +4.40 HELMET; ~90% of 64K RULER retained @512K; +21.24 RULER @256K vs inference-only.

### 5. GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression
- **arXiv**: [2611.37838](https://arxiv.org/abs/2611.37838) · [PDF](https://arxiv.org/pdf/2611.37838)
- **Date**: 2026-11-27
- **Authors**: Nikolai Kaliazin, Magauiya Zhussip, Baher Mohammad, Ammar Ali, Stamatios Lefkimmiatis
- **Institution/Company**: MBZUAI; ITMO; MWS AI
- **Categories**: cs.CL
- **Abstract**: Cross-layer redundancy offers a powerful opportunity to compress large language models, but sharing a representation across projections must account for the different inputs they receive. Existing approaches either fit all members using pooled input statistics, obscuring these differences, or retain projection-specific statistics while restricting sharing to pairs. We introduce GeoGroup, a training-free framework that shares sparse dictionaries across groups of arbitrary size and preserves each projection's activation geometry through a matrix-free preconditioned conjugate-gradient solver. Broader sharing spreads the cost of a dictionary across more projections, freeing storage for richer sparse coefficients. Ablations of grouping, storage allocation, and preconditioning identify consecutive grouping with Jacobi as an effective low-cost default, while pooled preconditioning offers further accuracy at higher cost. At 40% nominal compression of attention and MLP projections, consecutive groups of sixteen retain 95.5% and 97.7% of dense seven-task accuracy on Llama-3-8B and Qwen3.5-9B, improving on GeoPair, a state-of-the-art pairwise factorization method, by 6.11 and 10.01 percentage points. The gains extend to Llama-3.2-1B, Phi-4, and Gemma-3-4B, where GeoGroup improves on GeoPair… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Training-free cross-layer compression sharing sparse dictionaries across arbitrary-size groups; preserves per-projection activation geometry via matrix-free preconditioned conjugate-gradient.
  - Consecutive grouping + Jacobi as low-cost default; pooled preconditioning trades accuracy for cost.
  - @40% compression: 95.5%/97.7% dense 7-task accuracy (Llama-3-8B/Qwen3.5-9B); +6.11/+10.01 pp vs GeoPair; extends to Llama-3.2-1B, Phi-4, Gemma-3-4B.

### 6. Explanation-Guided Distillation for Human-Aligned LLM-Judges
- **arXiv**: [2611.37828](https://arxiv.org/abs/2611.37828) · [PDF](https://arxiv.org/pdf/2611.37828)
- **Date**: 2026-11-27
- **Authors**: Pouya M. Ghari, Heinrich Peters, Jialu Wang, Navid Hashemi, Alireza Hashemi, Asad A. Butt, Joseph Hoover, Morteza Dehghani, James R. Rae
- **Institution/Company**: Apple
- **Categories**: cs.AI
- **Abstract**: Large language models (LLMs) are increasingly used as automated evaluators designed to emulate human judgment, yet reliably matching human ratings remains a challenge. Prompted LLM judges often lack task-specific supervision, while specialized reward models are prone to overfitting. We propose Exp-Eval, a framework that combines the strengths of both approaches by distilling structured, criterion-level explanations from a strong LLM judge into lightweight models trained on task-specific supervised data. The system decomposes evaluation into two components: a rating module that predicts human scores and an explainer module that generates structured evidence to support those predictions. To promote the usefulness of the explanations and encourage exploration of the explanation space, Exp-Eval introduces an RLHF-based training procedure for the explainer module. The explainer is first fine-tuned on teacher-generated explanations and then refined via RLHF, using a reward signal provided by the rating module, which is constructed based on observed ratings in the supervised data. To improve robustness under distribution shift, we introduce an online active ensembling strategy that dynamically combines the rating module's scores with the teacher's ratings under a label query-budget, with provable sublinear regret guarantees. Experiments across diverse domains show that Exp-Eval improves correlation with human judgments over strong LLM-as-a-judge baselines while maintaining efficiency. These results demonstrate that Exp-Eval offers a flexible, efficient, and human-aligned solution for scalable system evaluation.
- **Key innovations**:
  - Exp-Eval: distill criterion-level explanations from a strong LLM judge into lightweight task-specific models; separate rating + explainer modules.
  - RLHF refinement of the explainer (reward = rating-module signal on observed labels); SFT on teacher explanations first.
  - Online active ensembling combining rating-module + teacher scores under a label query budget; provable sublinear regret.
  - Higher human-judgment correlation than strong LLM-as-judge baselines at lower cost.

### 7. ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning
- **arXiv**: [2611.37624](https://arxiv.org/abs/2611.37624) · [PDF](https://arxiv.org/pdf/2611.37624)
- **Date**: 2026-11-27
- **Authors**: Weihong Zhong, Xuan Luo, Mao Zheng, Mingyang Song, Xiaocheng Feng, Bing Qin
- **Institution/Company**: Tencent Hunyuan; (Xiaocheng Feng independent / personal email; Bing Qin @slai.edu.cn Shenzhen Loop Area Institute)
- **Categories**: cs.AI
- **Abstract**: Long-horizon language-model agents must coordinate dozens of local decisions toward a single delayed outcome. While the recent de facto method, Group Relative Policy Optimization (GRPO), avoids a learned critic, it broadcasts one episode-level advantage uniformly across every turn, obscuring which actions helped or harmed the trajectory. Existing turn-level process rewards offer finer supervision, yet reducing each turn to a single score or label blurs a fundamental distinction: an action can advance a subgoal while simultaneously violating core task requirements. To resolve this tension, we propose ProCAP, a process reward framework that decomposes turn-level credit assignment into multidimensional behavioral assessment and principled, rule-based attribution. Drawing on multidimensional models of human work performance, ProCAP evaluates Compliance with task constraints, Adaptation to available information, and Progress beyond the current state as separate, non-exclusive dimensions. To operationalize these dimensions, ProCAP pairs a frozen LLM judge that assigns categorical turn-level labels from the task and preceding interaction with programmatic checks for execution errors and repeated failures. An explicit attribution layer aggregates these signals into bounded turn credits, directly capping credit whenever Compliance or execution fails, and combines them with GRPO's outcome… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Process reward framework decomposing turn-level credit assignment into multidimensional, non-exclusive dimensions: Compliance, Adaptation, Progress.
  - Frozen LLM judge (categorical turn labels) + programmatic checks (execution errors, repeated failures); rule-based attribution → bounded turn credits, cap on credit when Compliance/execution fails; combined with GRPO outcome signal.
  - Inspired by multidimensional models of human work performance; targets long-horizon agent RL.

### 8. Predicting Memorization Before Fine-Tuning Language Models
- **arXiv**: [2611.38437](https://arxiv.org/abs/2611.38437) · [PDF](https://arxiv.org/pdf/2611.38437)
- **Date**: 2026-11-28
- **Authors**: Jaydeep Borkar, Niloofar Mireshghallah, David A. Smith
- **Institution/Company**: Northeastern University; Carnegie Mellon University. **Accepted to EACL 2027.**
- **Categories**: cs.CL
- **Abstract**: Language models are known to memorize and later regurgitate their training data, raising serious concerns when it is sensitive. Fine-tuning data is often private and proprietary, so a practitioner benefits from knowing which sequences will be memorized before training begins. Existing methods for predicting fine-tuning memorization still require partially training the target model. We show that memorization in a target model can be predicted without fine-tuning that model at all. We compute features from the pretrained base model and fit a classifier on memorization labels from a single fine-tuning run to predict the sequences future runs will memorize. This classifier reaches an ROC-AUC of at least 0.9 in most cases across six domains (FineWeb, Enron, PG-19, The Stack, OpenWebMath, WildChat) and three model families (Pythia, Qwen-2.5, Llama-3.2). Moreover, a classifier trained on a single domain, model family, & model size predicts memorization in unseen domains, families, and sizes. We further find that the learnability of a sequence shapes how it gets memorized. Finally, we study scaling laws for memorization on a Qwen-2.5 ladder from 0.5B to 14B, and find that both the memorization rate and our classifier's precision follow a power law in model size, with memorization growing as N^0.39 to N^0.83.
- **Key innovations**:
  - Predict fine-tuning memorization without fine-tuning the target model: features from pretrained base + classifier trained on memorization labels from a single fine-tuning run.
  - ROC-AUC ≥0.9 in most cases across 6 domains × 3 model families; transfers to unseen domains/families/sizes.
  - "Learnability" of a sequence shapes memorization; scaling law: memorization ~ N^0.39–N^0.83; precision power-law in model size (Qwen-2.5 0.5B→14B).

### 9. Beyond Sharpening: Proper Scoring Policy Optimization for Online LLM Reasoning
- **arXiv**: [2611.37158](https://arxiv.org/abs/2611.37158) · [PDF](https://arxiv.org/pdf/2611.37158)
- **Date**: 2026-11-27
- **Authors**: Zhengyuan Fan
- **Institution/Company**: School of Computer Science, Northwestern Polytechnical University
- **Categories**: cs.AI
- **Abstract**: Online reinforcement learning methods such as GRPO have become the main way to improve the reasoning of large language models, yet it is still debated whether their gains come mainly from sharpening, that is, from making the model's existing answer distribution more concentrated. The answer decides how these methods can be improved. We argue that GRPO does sharpen the output distribution, and that the sharpening comes from its training objective, pass@1 (the probability that a single sample is correct), itself. To show this, we study sharpening in reverse, through the single-sample error rate, which we decompose exactly into four layers: errors removed by lowering the sampling temperature, errors removed by majority voting, errors where the correct answer is sampled but is not the most frequent answer, and errors where the correct answer is never sampled. Measurements show that GRPO reduces errors almost only in the first two layers, while the third layer grows and the fourth is unchanged: GRPO sharpens the most frequent answer even when it is wrong, and lowers the chance of sampling correct answers that are in the minority. To counter this effect, we view the distribution of sampled answers as a probabilistic prediction of the correct answer. From this viewpoint the objective splits exactly as pass@1 = ½·Brier + ½·Σ_a q(a)²… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Shows GRPO's gains are largely *sharpening* driven by the pass@1 objective; exact 4-layer decomposition of single-sample error.
  - GRPO reduces errors only in layers 1–2 (temperature, majority voting); layer 3 (correct-but-minority answer) grows; layer 4 (correct answer never sampled) unchanged; sharpens wrong majority, suppresses minority-correct.
  - Proper-scoring reframe: objective splits exactly as pass@1 = ½·Brier + ½·Σ_a q(a)²; proposes Proper Scoring Policy Optimization to counter sharpening.

---

## B. Recommendation (8)

### 10. MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services
- **arXiv**: [2611.36946](https://arxiv.org/abs/2611.36946) · [PDF](https://arxiv.org/pdf/2611.36946)
- **Date**: 2026-11-27
- **Authors**: Yingbin Mo, Wenjia Yi, Qihang Li, Peng Zhang, Xiuqi Zheng, Jialu Wang, Tao Feng, Qingsong Hua, Wei Lin
- **Institution/Company**: Meituan, Beijing, China (production system for Meituan's hotel/local-life services; emails @meituan.com)
- **Categories**: cs.IR
- **Abstract**: One practical application of generative recommendation (GR) is in local lifestyle services, where user needs are closely tied to location and time. In this context, semantic identifiers (SIDs) must capture both behavioral and geographic relationships, while the generator must account for preferences and accessibility that vary by location and time. Therefore, we present MT-STAR, a spatio-temporally aware generative recommendation framework with three components. First, we construct a collaborative geospatial SID (CoGeo-SID), whose prefixes reflect both geographic proximity and relationships inferred from user interactions. Second, we design a progressive learning method that aligns new contextual tokens with domain-specific knowledge and enhances the generator's ability to perceive user interests. Third, we introduce beam-guided preference optimization (BGPO), which adjusts the relative ranking of candidates based on behavioral preferences while taking into account request-dependent spatiotemporal accessibility. Offline experiments show a 35.79% relative improvement in Order-Recall@30 over conventional dense retrieval. Incorporating the geographic penalty reduces the proportion of out-of-range candidates in the top 30 from 6.43% to 2.57%. In an online A/B test, MT-STAR achieves a 0.26% relative uplift in UV_CTCVR over the control group. MT-STAR has been fully deployed across Meituan… [abstract truncated by arXiv rendering; see source]. **Fully deployed across Meituan's hotel business, serving tens of millions of users.**
- **Key innovations**:
  - CoGeo-SID: collaborative-geospatial semantic IDs (geographic proximity + interaction-inferred relationships); progressive contextual-token alignment; beam-guided preference optimization (BGPO) with request-dependent spatiotemporal accessibility.
  - Offline +35.79% Order-Recall@30 vs dense retrieval; out-of-range top-30 6.43%→2.57%; online +0.26% UV_CTCVR; ~90% top-5 exposure / >97% top-5 order share.
  - Served on Meituan's SLM inference engine (beam 100, FP8); deployed production recall channel.

### 11. WeightRec: Evolving Sequential Recommenders with LLM-Guided Weight Edits
- **arXiv**: [2611.36398](https://arxiv.org/abs/2611.36398) · [PDF](https://arxiv.org/pdf/2611.36398)
- **Date**: 2026-11-26
- **Authors**: Xu Huang, Jiawei Feng, Hongzheng Qin, Jiancan Wu
- **Institution/Company**: University of Science and Technology of China (USTC)
- **Categories**: cs.IR
- **Abstract**: Sequential recommenders require continual adaptation as new user interactions arrive, item popularity changes, and previously unseen items enter the catalog. Existing update methods typically rely on gradient-based fine-tuning or predefined post-hoc corrections, without explicitly diagnosing which model parameters contribute to performance degradation. We propose WeightRec, an LLM-guided framework that updates trained sequential recommenders through direct weight editing. WeightRec enables an LLM agent to inspect model parameters, probe hidden representations, and evaluate interventions to identify promising parameter-level updates. Each update is represented as a symbolic program that specifies the target parameters and computes edit values from feedback statistics. To reduce overfitting to the data used to construct edits, WeightRec evaluates candidate programs on chronologically subsequent interactions. Accepted programs form an edit chain that can be re-materialized as new feedback arrives, either independently of gradient-based training or on top of a fine-tuned model. Experiments on three datasets and three sequential recommendation backbones show that WeightRec achieves higher NDCG@10 than the evaluated post-hoc corrections in all nine single-update settings. After three successive streaming updates, WeightRec improves NDCG@10 over incremental fine-tuning by 25% on average… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - LLM agent inspects parameters, probes hidden representations, evaluates interventions → symbolic programs targeting parameters with edit values from feedback stats.
  - Candidate programs validated on chronologically subsequent interactions; accepted edits form a re-materializable edit chain (with or without gradient fine-tuning).
  - Beats post-hoc corrections in all 9 settings; +25% NDCG@10 vs incremental fine-tuning after 3 streaming updates.

### 12. Beyond Post-hoc Rationales: Improving Reasoning SFT for LLM-based Recommendation
- **arXiv**: [2611.36031](https://arxiv.org/abs/2611.36031) · [PDF](https://arxiv.org/pdf/2611.36031)
- **Date**: 2026-11-26
- **Authors**: Yufei Ye, Jiaxin Deng, Xingmei Wang, Yingzhi He, Jian Liang, Ruiming Tang, Cheng Luo, Hao Wang, Defu Lian, Enhong Chen
- **Institution/Company**: University of Science and Technology of China; Kuaishou Technology. **Accepted to WSDM '27.** Code: github.com/aboluo2003/R-2-SFT.
- **Categories**: cs.IR
- **Abstract**: Large language models equipped with Semantic IDs have enabled LLM-based generative recommendation by formulating next-item prediction as autoregressive token generation. Recent systems have begun to introduce CoT-style rationales into training, yet at the SFT stage their reasoning mode often lags behind direct prediction. We identify three causes: target-exposed CoT synthesis produces post-hoc rationales that are hard for the student to reproduce at inference; text-level CoT filters poorly reflect recommendation quality; and standard SFT dilutes supervision on the final target SID with long rationale tokens. We propose R²-SFT, a reasoning-enhanced SFT framework for recommendation foundation models. R²-SFT first synthesizes target-blind rationales from user history only, then uses a warm-up recommender as a SID-perplexity scorer to select rationales under a criterion aligned with the recommendation objective, and finally adds a target-aware loss that strengthens supervision on the recommended SID. Extensive experiments on RecIF-Bench demonstrate that R²-SFT consistently enables reasoning-mode recommendation to surpass its non-reasoning counterpart at the SFT stage, and improves Pass@32 by 69% on average over the OpenOneRec-SFT reasoning baseline.
- **Key innovations**:
  - Diagnoses why reasoning SFT lags direct prediction: post-hoc rationales; text-level filters misaligned with rec quality; SFT dilutes target-SID supervision.
  - R²-SFT: target-blind rationale synthesis; SID-perplexity scoring via warm-up recommender; target-aware loss strengthening SID supervision.
  - Reasoning mode > non-reasoning at SFT on RecIF-Bench; +69% Pass@32 vs OpenOneRec-SFT reasoning.

### 13. Experience-Driven Online Learning for Agentic Recommender Systems
- **arXiv**: [2611.36008](https://arxiv.org/abs/2611.36008) · [PDF](https://arxiv.org/pdf/2611.36008)
- **Date**: 2026-11-26
- **Authors**: Xin Xia, Junliang Yu, Min Gao, Hongzhi Yin, Shane Culpepper
- **Institution/Company**: Griffith University; Chongqing University; The University of Queensland
- **Categories**: cs.IR
- **Abstract**: Large language models have enabled a new generation of agentic recommender systems, where recommendation can be formulated as an interactive decision-making process. However, most existing approaches learn either from offline training on historical interaction data or through reward-guided optimization, making it difficult to learn continually from post-deployment interactions. This limitation is amplified in dynamic recommendation environments, where evolving user preferences and interaction patterns generate rich and structured feedback that is difficult to faithfully capture with scalar reward proxies alone. This raises a fundamental question: how can rich interaction trajectories be transformed into reusable knowledge for continual improvement? To address this issue, we propose Online Experience-Driven Agentic Recommendation (OEAR), which introduces experience as an intermediate form of reusable knowledge that bridges interaction and model improvement. OEAR extracts transferable experiences from runtime agent interactions and internalizes them into agent backbones through on-policy experience distillation. Across successive learning rounds, updated agents generate new interaction trajectories that in turn provide supervision for subsequent improvement, forming a closed interaction-learning loop. Extensive experiments on three benchmarks show that OEAR consistently outperforms existing baselines in both recommendation and user simulation, with performance improving progressively over successive online learning rounds.
- **Key innovations**:
  - OEAR: "experience" as reusable knowledge bridging interaction and improvement; extract transferable experiences from runtime trajectories; on-policy experience distillation into agent backbones.
  - Closed interaction-learning loop across successive rounds; beats baselines on recommendation + user simulation; improves progressively online.

### 14. DuoFormer: Parallel Shared and Task-Specific Modeling for Industrial Multi-Task Recommendation *(previously reported)*
- **arXiv**: [2611.35395](https://arxiv.org/abs/2611.35395) · [PDF](https://arxiv.org/pdf/2611.35395)
- **Date**: 2026-11-26
- **Authors**: Xiangming Li, Shijie Zhu, Kai Zhang, Bencheng Yan, Chuan Yu, Jian Xu
- **Institution/Company**: Alibaba Group
- **Categories**: cs.IR
- **Abstract**: Large-scale Web platforms model diverse user feedback and business objectives using multi-task recommender systems, which have achieved substantial performance gains by scaling model capacity. However, existing scaling approaches typically follow a sequential paradigm where input features are first encoded into shared representations before task-specific modeling is introduced, with model scaling largely concentrated on expanding the shared encoder's capacity. Early feature interactions therefore remain task-agnostic even as shared capacity grows. Furthermore, these approaches rely on coarse-grained task modeling and task-invariant feature representations, constraining the growth of task-specific modeling capacity as models scale. To address these limitations, we introduce DuoFormer, a dual-channel architecture for scaling multi-task recommendation through a parallel paradigm where fine-grained task modeling proceeds alongside shared feature learning from the earliest stages of interaction. Specifically, DuoFormer learns fine-grained task-specific representations through structured multi-view modeling and lightweight feature adaptation. To balance task specialization and cross-task knowledge transfer, we introduce role-aware communication that shares consolidated task information while preserving fine-grained task-specific representations. These mechanisms support efficient sca… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Dual-channel parallel paradigm: fine-grained task modeling alongside shared feature learning from the earliest interaction stages (vs sequential shared→task-specific).
  - Structured multi-view modeling + lightweight feature adaptation; role-aware communication sharing consolidated task info while preserving task-specific representations.
  - Scales industrial multi-task recommendation efficiently.

### 15. When Popularity Fails: Fair and Equitable Long-Tail Recommendation with Fairness-Constrained Learning
- **arXiv**: [2611.35573](https://arxiv.org/abs/2611.35573) · [PDF](https://arxiv.org/pdf/2611.35573)
- **Date**: 2026-11-26
- **Authors**: Subham Raj, Prateek, Sriparna Saha, Brijraj Singh, Niranjan Pedanekar
- **Institution/Company**: Indian Institute of Technology Patna, India; Sony Research India, Bangalore, India. Under review at SN Computer Science.
- **Categories**: cs.IR
- **Abstract**: Recommendation systems play a critical role in modern digital platforms but often exhibit strong popularity bias, where a small subset of highly popular items dominates user exposure while the majority remain underrepresented. This imbalance limits content diversity and raises fairness concerns, as items from minority creators or niche communities frequently fall in the long tail. Existing long-tail and fairness-aware methods are typically developed independently and address bias only after representations have been learned from skewed interaction logs. We propose Fairness-Aware Biased User History Synthesis (FA-BUHS), a framework that integrates fairness constraints directly into the user history synthesis process, intervening before biased representations can form. Our fairness-constrained sampling strategy generates synthetic interaction histories that balance long-tail exposure with demographic group representation, enabling the model to learn user embeddings from a more equitable distribution. We further incorporate conditional adversarial debiasing to remove demographic leakage from latent embeddings while preserving collaborative filtering signals. Evaluated on MovieLens-1M and BookCrossing against long-tail, causal, and fairness-aware baselines, FA-BUHS improves tail-item NDCG@10 by up to 69.8% and demographic parity by over 100%, showing that upstream fairness-aware… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - FA-BUHS: integrate fairness constraints into user-history synthesis *before* representations form; fairness-constrained sampling balancing long-tail + demographic representation.
  - Conditional adversarial debiasing removes demographic leakage while preserving CF signals.
  - Upstream fairness → +69.8% tail-item NDCG@10; >100% demographic parity (MovieLens-1M, BookCrossing).

### 16. Grounding User Preferences in Shared Multimodal Concepts for Recommendation *(previously reported)*
- **arXiv**: [2611.34436](https://arxiv.org/abs/2611.34436) · [PDF](https://arxiv.org/pdf/2611.34436)
- **Date**: 2026-11-25
- **Authors**: Ao Xu, Jinhui Huang, Wenqiang Tang, Tiehua Mei, Hongru Hou, Hengrui Chen, Jiaqing Liang, Deqing Yang
- **Institution/Company**: School of Data Science, Fudan University, Shanghai, China. **Accepted at WSDM 2027.**
- **Categories**: cs.IR
- **Abstract**: Multimodal recommendation has substantially advanced item understanding by incorporating rich visual and textual content. Yet user preferences are still commonly encoded as implicit signals tied to individual items, leaving recurring semantic factors without persistent identities that can be shared across items. We introduce MKGE, a multimodal knowledge graph framework that represents these factors as canonical, addressable concepts. MKGE induces a domain-adaptive concept vocabulary from item images and titles, grounds each user's interaction history in supported concepts, and jointly models direct user-item evidence and concept-mediated preference signals. By turning recurring semantics into shared coordinates, MKGE enables evidence from different items to accumulate around the same preference factors. Extensive experiments on three public benchmarks demonstrate that MKGE consistently outperforms collaborative, knowledge-graph, multimodal, and recent LLM/MLLM-based recommenders across all six reported metrics. Controlled studies further demonstrate the importance of canonical concept identities and personalized user-concept correspondence, with especially pronounced gains over removing or rewiring the user graph for low-activity users. These results establish canonical multimodal concepts as effective units for preference modeling and transfer. Code, constructed knowledge grap… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - MKGE: multimodal knowledge graph with canonical, addressable concepts induced from images+titles; shared concept coordinates; user-item + concept-mediated preference modeling.
  - Canonical concept identities + personalized user-concept correspondence matter (esp. low-activity users).
  - Beats collaborative/KG/multimodal/LLM-MLLM recommenders on all 6 metrics across 3 benchmarks.

### 17. From Visual Similarity to Exact Match: Joint Mining of Product and User Interactions for VLM Ranking in E-commerce Multimodal Search *(previously reported)*
- **arXiv**: [2611.35508](https://arxiv.org/abs/2611.35508) · [PDF](https://arxiv.org/pdf/2611.35508)
- **Date**: 2026-11-26
- **Authors**: Qing Liu, Lianyu Du, Qiuyu Zhao, Zenghui Sun, Xu Chen, Jinsong Lan, Xiaoyong Zhu, Bo Zheng
- **Institution/Company**: Alibaba / Taobao (emails @taobao.com, @alibaba-inc.com; large-scale e-commerce platform). **Accepted to WSDM 2027.** *(Institution inferred from author emails; not separately stated in arXiv metadata.)*
- **Categories**: cs.IR
- **Abstract**: Image-based product search often retrieves visually similar items that differ in identity-critical specifications. Existing methods optimize visual similarity or reason over predefined attributes, but rarely learn item-specific, behavior-informed representations for query interpretation and ranking. We represent decision-relevant attributes as schema-valid keys and catalog-supported values selected using behavioral signals. Query-product agreement on these attributes provides factor-level compatibility evidence for exact-match reranking. We propose a three-stage framework. First, an offline teacher uses product content and privileged evidence from historical search and filtering interactions to train a content-only student, which infers behavior-informed attributes without interaction features at serving time. These attributes are validated against multiple catalog sources for compatibility scoring. Second, a retrieval-augmented multimodal large language model performs schema-grounded visual reasoning to predict visually supported query attributes in the same catalog schema. Third, an offline ranking policy adapts attribute weights and hierarchical fusion priorities to query intent, aligning queries and products through visual fidelity and factor-level compatibility. On a large-scale e-commerce platform, our framework improves human-evaluated Top-1 exact-match relevance by 5.54 percentage points. Online A/B testing increases transactions by 2.16% and GMV by 4.11%, demonstrating the effectiveness of behavior-informed product representations, query-side visual reasoning, and SKU-level ranking.
- **Key innovations**:
  - Three-stage: offline teacher → content-only student (behavior-informed schema attributes; no serving-time interaction features); catalog-validated compatibility; schema-grounded VLM visual reasoning; intent-adaptive ranking policy (attribute weights + hierarchical fusion).
  - Schema-valid keys + catalog-supported values + factor-level compatibility for exact-match reranking.
  - +5.54 pp Top-1 exact-match; online +2.16% transactions / +4.11% GMV.

---

## C. Advertising & CTR (5)

### 18. Budget, Readout or Reasoning? Where Small Reasoning Models Lose Value in Auction Bidding *(previously reported)*
- **arXiv**: [2611.34068](https://arxiv.org/abs/2611.34068) · [PDF](https://arxiv.org/pdf/2611.34068)
- **Date**: 2026-11-25
- **Authors**: Mahbod Khaleti, Seyed Reza Tavakoli, Baran Hoseini, Alireza Noori, Amir Amini, Koorosh Aslansefat, Marjan Alirezaie, Ali Habibnia
- **Institution/Company**: Dataism Laboratory for Quantitative Finance; Princeton University; University of Hull; Toronto Metropolitan University; Virginia Tech; Independent researcher(s). Code/data: github.com/DataismLab/bid-reasoning.
- **Categories**: cs.AI (advertising / auction bidding)
- **Abstract**: Ad platforms and marketplaces show bidders a bid landscape, the estimated chance of winning at each candidate bid, and increasingly let agents built on reasoning language models choose the bid. We give six open reasoning models of 4B to 14B parameters such landscapes, with win curves from eBay closing prices and from a simulated advertising market (AuctionNet), and score their bids on held-out auctions against an exact calculator. Because the agent is handed the estimates, the lost value can be split by cause. Two failures belong to the models. They pass over the best option even when the values written in their own trace already rank it first, and their wrong answers lean toward the highest bid on the menu. The lean is about the bid's size, not its place in the list, and it survives sampling. At 768 forced tokens on eBay, under pay-your-bid pricing, the wrong answers cost bidders 7-17% of the surplus the calculator's bids earn. Arithmetic errors are rare. Two further losses come from operator choices. A token cap cuts traces short: allowed to stop on their own within 4,096 tokens, five models recover 91-100% of the calculator's lead over a model that does no reasoning. Asking for the answer while the reasoning block is still open misreads it: closing the block first lifts the weakest model from 42% to 84% on eBay and from 24% to 81% on AuctionNet. Finally, an audit that flags bids disagreeing with the trace's own numbers, and overrides them with the calculator's bid, raises the share of the calculator's lead recovered at 768 forced tokens from 42-85% to 84-100% on eBay under nested cross-validation, and the same reader settings transfer from eBay to AuctionNet.
- **Key innovations**:
  - Splits value loss in LLM auction bidding by cause; two model failures (passes over best option; wrong answers lean toward highest bid — size not position; survives sampling) vs two operator choices (token cap truncation; reading answer before closing reasoning block).
  - 768-token cap costs 7–17% surplus; not truncating (≤4096) → 91–100% recovery; closing reasoning block first → 42%→84% / 24%→81%.
  - Calculator-override audit (flag trace-number disagreement; override with calculator) → 42–85%→84–100% recovery; transfers eBay→AuctionNet.

### 19. AdProducer: Towards Agentic Advertising Video Generation *(previously reported)*
- **arXiv**: [2611.31466](https://arxiv.org/abs/2611.31466) · [PDF](https://arxiv.org/pdf/2611.31466)
- **Date**: 2026-11-23
- **Authors**: Kunyang Li, Chaoyang Wang, Mubarak Shah, Yuzhang Shang
- **Institution/Company**: Institute of Artificial Intelligence, University of Central Florida (UCF). Project + code released.
- **Categories**: cs.CV
- **Abstract**: Recent advances in video generation have made automated advertising production increasingly feasible. However, an effective advertisement must faithfully represent the product and communicate its selling points through compelling visual storytelling, which requires more than visual synthesis: it calls for deeper product understanding and strategic decisions about how to present product value. Crucially, product research and creative design are closely intertwined, as the information gathered about a product determines which features can be faithfully demonstrated and how they should be presented. In this paper, we introduce AdProducer, the first end-to-end agentic framework for advertising video creation, transforming concise creative briefs into finished advertisements. Our multimodal agent autonomously researches products through web and image search and translates its findings into selling-point-driven storyboards that guide a frozen video generator. To achieve this, we develop a dedicated data construction pipeline that yields two training datasets, AdProducer-SFT and AdProducer-RL, and train the agent through supervised fine-tuning followed by reinforcement learning with joint optimization of storyboard- and video-level rewards. We further introduce AdCreation-Bench, comprising 305 advertising briefs across eight domains, with two complementary metrics: PG-Score for product correctness and creative execution, and Ad-Score for overall advertising effectiveness assessed by an independent judge. Experiments demonstrate that AdProducer improves the PG-Score of MiniMax H3 from 17.3 to 51.3 and generalizes to Veo 3.1 without additional training, improving its score from 28.0 to 35.9, with consistent gains in Ad-Score, VideoScore2, and human evaluations. Code, models, and data are released.
- **Key innovations**:
  - First end-to-end agentic ad-video framework; multimodal agent web+image-searches products → selling-point-driven storyboards → frozen video generator.
  - AdProducer-SFT/-RL datasets; SFT + RL with joint storyboard- + video-level rewards.
  - AdCreation-Bench (305 briefs, 8 domains; PG-Score + Ad-Score); MiniMax H3 PG 17.3→51.3; transfers to Veo 3.1 (28.0→35.9); gains in Ad-Score/VideoScore2/human.

### 20. DNA: Unlocking Depth Scaling in CTR Models *(previously reported)*
- **arXiv**: [2611.25659](https://arxiv.org/abs/2611.25659) · [PDF](https://arxiv.org/pdf/2611.25659)
- **Date**: 2026-11-19
- **Authors**: Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, Hanmo Xu, Chaoqun Song, Hua Zong, Zongyuan Wu, Hongbin Zhou, Huimin Yi, Zhixuan Zhang, Dan Ou, Haihong Tang (+ others; Taobao search)
- **Institution/Company**: Alibaba Group (Taobao search)
- **Categories**: cs.IR (CTR prediction)
- **Abstract**: Long user behavior sequences are among the strongest signals for click-through rate (CTR) prediction. Cross-attention makes these sequences practical for industrial ranking by keeping compute linear in sequence length. Yet the gains from stacking cross-attention layers taper off: on Taobao search, growing a cross-attention stack from 16 to 28 layers adds only 0.02 percentage points (pt) of AUC. We argue that the key-value side is the bottleneck. Each layer projects the same behavior sequence into keys and values, so adding depth gives the model more reads of a fixed sequence. We propose DNA (Dual-stream Nexus Attention), which lets the sequence itself evolve with depth. At each layer, the request representation (the search query, user features and scene) first reads the sequence. Each behavior token then attends to the updated request representation and uses what it reads to update itself, so the next layer reads a sequence shaped by the current request. The update runs once per request, all candidates share the resulting sequence, and both the reads and the update keep linear complexity in sequence length. At comparable forward FLOPs, DNA improves AUC over cross-attention stacks by 0.08 to 0.26 pt and keeps improving in the depth range where those stacks level off. DNA-4 is deployed in Taobao search. In an online A/B test against the production model, it improves CTR by 0.8% and GMV by 0.5%… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - DNA (Dual-stream Nexus Attention): sequence evolves with depth — behavior tokens update from updated request representation; per-request update shared across candidates; linear in sequence length.
  - Unblocks depth ceiling (16→28 layers = +0.02pt); +0.08–0.26 pt AUC at comparable FLOPs; keeps improving past plateau.
  - DNA-4 deployed Taobao; online A/B CTR +0.8%, GMV +0.5%.

### 21. X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction *(previously reported)*
- **arXiv**: [2611.24283](https://arxiv.org/abs/2611.24283) · [PDF](https://arxiv.org/pdf/2611.24283)
- **Date**: 2026-11-18
- **Authors**: Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin
- **Institution/Company**: *not stated on arXiv* (first three contributed equally). Large-scale real-time-bidding ad system.
- **Categories**: cs.IR (CTR prediction)
- **Abstract**: Accurate click-through rate (CTR) prediction depends on user representations that capture both persistent preferences and recent intent, yet processing extensive behavioral histories for every ranking request is costly under production compute and latency constraints. We present X-split ARGUS, a framework for ad ranking whose history compressor and online ranker are trained end to end. The compressor encodes past interactions into a compact set of tokens that are computed offline and reused across candidates, while the online ranker scores ads through cross-attention to these tokens and representations of recent events. Training combines an autoregressive loss for click feedback with distillation of candidate-specific click logits from a larger teacher that scores each candidate using the uncompressed history. The number of compressed history tokens and the length of recent history can be adjusted to fit serving compute and latency budgets. Offline evaluation shows a 0.81% relative reduction in normalized entropy (NE) compared with the production baseline. Deployment in a large-scale real-time bidding system increases online inference cost by 15% relative to the production baseline. An online A/B test against this baseline yields relative gains of 4.65% in a business metric reflecting the monetary value of conversions generated for advertisers and 2.96% in clicks.
- **Key innovations**:
  - X-split ARGUS: end-to-end history compressor → offline computed reusable token sets; online ranker cross-attends to tokens + recent events.
  - Autoregressive click loss + teacher distillation of candidate-specific click logits (uncompressed-history teacher); budget knobs (token count, recent length).
  - Offline NE −0.81%; online +4.65% conversion-value / +2.96% clicks; +15% inference cost.

### 22. Iterative Scarcity-Guided Exploration: Bootstrapping Generative Auto-bidding from Narrow Support *(previously reported)*
- **arXiv**: [2611.26060](https://arxiv.org/abs/2611.26060) · [PDF](https://arxiv.org/pdf/2611.26060)
- **Date**: 2026-11-19
- **Authors**: Qingmao Yao, Guangzheng Hu, Yusen Huo, Zhilin Zhang, Chuan Yu, Jian Xu, Xu Chu, Bo Zheng, Xiaotie Deng
- **Institution/Company**: Center on Frontiers of Computing Studies, Peking University; Alimama Tech, Taobao & Tmall Group of Alibaba; City University of Hong Kong; Independent Researcher. **Accepted at NeurIPS 2026.** Code: github.com/alimama-tech/ISGE.
- **Categories**: cs.LG (auto-bidding / advertising)
- **Abstract**: Auto-bidding is a core algorithmic component in online advertising auctions. In practical cold-start settings, iterative training is commonly used to compensate for low-quality, narrowly supported historical data. Unfortunately, in iterative training, representative diffusion-based AI-Generated Bidding (AIGB) methods fail to sustain extrapolation beyond the narrow data support and stagnate at a suboptimal level. In this paper, we theoretically attribute this stagnation to Signal-to-Noise Ratio (SNR) collapse: the weak radial return signal is overwhelmed by a curvature-induced penalty. To break this stagnation, we propose Iterative Scarcity-Guided Exploration (ISGE), which introduces a guidance handoff: as the return signal collapses, scarcity subsequently takes over as an exploratory signal to elevate the SNR above a critical threshold. Specifically, ISGE iteratively alternates between a Judger that assigns scarcity scores to trajectories and an Explorer that performs guided generation of high-scarcity and high-return trajectories, thereby bootstrapping from the narrow support with such self-generated trajectories. Extensive experiments on the industrial AuctionNet benchmark demonstrate that ISGE, starting from cold-start datasets, effectively surpasses the performance of the Full-Dataset baseline within three iterations.
- **Key innovations**:
  - Theoretical attribution of diffusion AIGB stagnation to SNR collapse (weak radial return signal vs curvature penalty).
  - ISGE guidance handoff: scarcity replaces return as exploratory signal; Judger (scarcity scores) + Explorer (guided generation) alternation; self-bootstrapping from narrow support.
  - Cold-start on AuctionNet beats Full-Dataset baseline within 3 iterations.

---

## D. Sequential Modeling (5)

### 23. Operator Learning with Spatial-Temporal Disentanglement for Multi-Scale Long-Term Dynamics Prediction
- **arXiv**: [2611.38404](https://arxiv.org/abs/2611.38404) · [PDF](https://arxiv.org/pdf/2611.38404)
- **Date**: 2026-11-28
- **Authors**: Chunhe Liu, Yining Qin, Yipeng Huang, Xin Zhang, Zhenzhong Wang, Min Jiang
- **Institution/Company**: The University of Hong Kong; Xiamen University Malaysia; Xiamen University
- **Categories**: cs.LG
- **Abstract**: Learning operators for time-evolving physical fields is central to modeling complex dynamical systems. Existing neural operators typically encode spatial and temporal information into a shared latent space, where the two components are entangled, hindering the explicit modeling of multiscale physical details and temporal dynamics. To address this, we explicitly disentangle the time-evolving fields into separate temporal and spatial components at multiple scales, rather than compressing them into a unified latent space. Specifically, we apply a 2-D wavelet decomposition along the spatial dimensions to capture global physical structures as well as fine-grained spatial details, and a 1-D Haar wavelet decomposition along the temporal dimension to model temporal evolution trends. Building upon this decomposition, we further devise a Fourier branch block to capture long-range dependencies across both space and time. On representative multi-physics benchmarks, our approach not only outperforms state-of-the-art neural operators in accuracy and robustness, but also maintains reliable performance under limited data, noisy inputs, and super-resolution evaluation.
- **Key innovations**:
  - Explicit spatial-temporal disentanglement at multiple scales vs shared latent; 2-D wavelet (spatial) + 1-D Haar wavelet (temporal); Fourier branch for long-range space-time dependencies.
  - Outperforms SOTA neural operators; robust under limited data, noise, super-resolution.

### 24. Multi-Scale Selective State-Space Memory for Temporal Knowledge Graph Extrapolation
- **arXiv**: [2611.37486](https://arxiv.org/abs/2611.37486) · [PDF](https://arxiv.org/pdf/2611.37486)
- **Date**: 2026-11-27
- **Authors**: Xitong Xu, Pingyang Huang, Yuqian Gao, Siyuan Li
- **Institution/Company**: Dalian University of Technology, China; Sun Yat-sen University, China
- **Categories**: cs.CL (temporal knowledge graphs)
- **Abstract**: Temporal knowledge graph (TKG) extrapolation forecasts future facts from strictly causal histories, where predictive cues span conflicting timescales: acute recent triggers, durable long-range regimes, and repeated subject-relation habits. Existing methods typically flatten history into a single temporal resolution and aggregate or copy past events passively, diluting immediate shifts with stale noise, truncating long-range regularities, or degrading sharply on novel entities. We propose MS3M (Multi-Scale Selective State-Space Memory), which reframes TKG extrapolation as multi-resolution selective memory consolidation paired with recurrence-calibrated open-space forecasting. MS3M first constructs a causal multi-scale pyramid via parameter-free, mask-aware coarsening to separate event-level triggers from coarse behavioral trajectories. Within each scale, an input-dependent diagonal selective state-space recurrence governs memory retention, writing, and readout exposure in strictly linear O(dL) time, avoiding nonlinear RNN hidden-state coupling. Finally, query-conditioned attention retrieves multi-scale memory for full-entity generation, softly calibrated by a frequency- and recency-aware recurrence branch via a supervised adaptive gate. Across six benchmarks, MS3M leads Hits@1 on all six datasets and MRR on five (up to +6.53 Hits@1 on WIKI, +5.67 MRR on YAGO), with up to +32.1… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - MS3M: causal multi-scale pyramid (parameter-free mask-aware coarsening); per-scale input-dependent diagonal selective SSM in linear O(dL); query-conditioned multi-scale retrieval; frequency/recency recurrence calibration + supervised adaptive gate.
  - SOTA on 6 TKG benchmarks (Hits@1 all, MRR 5; +6.53 Hits@1 WIKI, +5.67 MRR YAGO; +32.1… on novel-entity robustness per source).

### 25. Rectifying Latent Dynamics inside Looped Transformers
- **arXiv**: [2611.37814](https://arxiv.org/abs/2611.37814) · [PDF](https://arxiv.org/pdf/2611.37814)
- **Date**: 2026-11-27
- **Authors**: Jizhihui Liu, Mingyue Guo, Jinpeng Wang, Lu Wang, Yaowei Wang
- **Institution/Company**: PengCheng Laboratory; Harbin Institute of Technology, Shenzhen; University of Chinese Academy of Sciences
- **Categories**: cs.CL (latent reasoning / looped transformers)
- **Abstract**: Looped transformers iteratively refine token representations in the hidden space, providing a promising way for latent reasoning. However, the test-time scaling of looped transformers is limited by the overthinking issue: the performance first peaks and then drops with the growth of loop iterations. We analyse the latent dynamics and identify two potential causes for this phenomenon: 1) an excessively large update in the first loop directly leads tokens into the wrong space; 2) the persistent and stochastic late-stage drift pushes the tokens from right to wrong. To address these issues, we propose Rectifying Latent Dynamics (RLD), an explicit regulation approach comprising three components: 1) Recurrent Depth Modulator to inject recurrence depth signal and dynamically control the update magnitude according to token difficulty and loop iteration; 2) Latent Residual Rectifier to capture evolving update directions and rectify distorted traces, making the trace smoother and more coherent; 3) Update Clipping to constrain and slow down excessive latent updates and underscore step-by-step reasoning potential. With fewer than 5M trainable parameters, RLD is easy to deploy and generalizes well to multiple tasks and unseen recurrence depths. We evaluate RLD on both language and vision-language models across 18 benchmarks. Specifically, the vanilla LoopVL model suffers an 80.7% performanc… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Diagnoses "overthinking" in looped transformers: oversized first-loop update + persistent/stochastic late-stage drift.
  - RLD: Recurrent Depth Modulator; Latent Residual Rectifier; Update Clipping; <5M params; 18 LLM/VLM benchmarks; vanilla LoopVL −80.7%… (see source).

### 26. Unmix Drift: Component-Wise Drift Representation for Online Time Series Forecasting under Delayed Feedback
- **arXiv**: [2611.37305](https://arxiv.org/abs/2611.37305) · [PDF](https://arxiv.org/pdf/2611.37305)
- **Date**: 2026-11-27
- **Authors**: Jierui Li, Zhuodong Liu, Weidong Tang, Jixian Liu, Shuning Zhang, Zhi Zheng, Lingxing Kong
- **Institution/Company**: University of Science and Technology of China; HKUST(GZ); Xidian University; Tsinghua University. **Accepted by WSDM 2027.**
- **Categories**: cs.LG
- **Abstract**: Online time series forecasting (OTSF) needs to adapt to concept drift under delayed feedback, where complete labels for an H-step forecast become available only after H time steps. Existing proactive methods such as PROCEED reduce this adaptation lag by comparing global representations of the current input and the latest historical reference. However, early aggregation may obscure component-level current-historical discrepancies and limit the resulting adaptation signal. To this end, we propose Unmix Drift, a proactive adaptation framework with component-wise drift construction. It follows a decompose-compare-aggregate strategy that preserves component-level discrepancies until final aggregation, combining normalized component-wise residuals with salience derived from pre-normalization response changes to form a compact drift representation for lightweight parameter modulation. Because component decomposition depends on the learned representation while parameter generation consumes the resulting drift signal, jointly training all modules from the outset exposes downstream modules to continuously changing intermediate representations. We therefore adopt a stage-wise warm-up strategy that sequentially refines the projection, decomposition, and generation modules in dependency order, providing more stable inputs to downstream stages. Experiments across three forecasting backbo… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Unmix Drift: proactive online adaptation under delayed feedback; decompose-compare-aggregate; component-wise normalized residuals + salience from pre-normalization response changes → compact drift for lightweight parameter modulation.
  - Stage-wise warm-up refining projection → decomposition → generation in dependency order.

### 27. Temporally Abstract Bisimulation in Learned World Models
- **arXiv**: [2611.38427](https://arxiv.org/abs/2611.38427) · [PDF](https://arxiv.org/pdf/2611.38427)
- **Date**: 2026-11-28
- **Authors**: William Huang, Benjamin Freed, Howie Choset
- **Institution/Company**: Department of Computer Science, Yale University; Robotics Institute, Carnegie Mellon University
- **Categories**: cs.LG
- **Abstract**: Agents capable of building temporally abstract representations of their environment through skills have been shown to perform better when planning over extended time horizons. Similarly, agents that filter high-dimensional observations into control-relevant state abstractions can plan more efficiently by discarding distracting information. Existing methods have largely explored both forms of abstraction in isolation. We discover that there exists a synergistic relationship between the two: when an agent plans over skills, a more aggressive state abstraction is possible because the skills can absorb lower-level control details so the planner's state does not need to encode them. We formalize this relationship with a temporally abstract bisimulation (TAB), a bisimulation on the skill-induced semi-MDP. Under this framework, we prove that temporal abstraction and state abstraction are synergistic, where composing skills can reduce the information required in the abstract state. Furthermore, we introduce a variational objective whose optima induce a TAB while jointly learning abstract states, skills, and a temporally and state-abstracted world model. On offline navigation benchmarks from D4RL, we show that the information the planner's abstract state must carry decreases as skill length is increased because low-level body state details are discarded. On OGBench navigation and manipulation benchmarks, our method plans directly over the learned abstract states and skills using sparse rewards without a value function or a graph. It achieves the second-best average rank against six model-free baselines and outperforms the graph-free planner of a recent model-based method in all environments.
- **Key innovations**:
  - Temporally abstract bisimulation (TAB): bisimulation on skill-induced semi-MDP; proves temporal + state abstraction are synergistic (skills reduce required abstract-state info).
  - Variational objective jointly learning abstract states, skills, and abstracted world model; plan over abstract states+skills with sparse rewards, no value fn / no graph.
  - D4RL + OGBench: info carried decreases with skill length; 2nd-best avg rank vs 6 model-free; beats graph-free planner everywhere.

---

## E. Games (7)

### 28. SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling *(game-theoretic; accepted NeurIPS 2026)*
- **arXiv**: [2611.37191](https://arxiv.org/abs/2611.37191) · [PDF](https://arxiv.org/pdf/2611.37191)
- **Date**: 2026-11-27
- **Authors**: Yu Bao, Pak Lon Ip, Qiyu Ruan, Xitong Gao, Chengzhong Xu
- **Institution/Company**: SKL of Internet of Things for Smart City, University of Macau; Department of Computer Science, University of Macau; Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences
- **Categories**: cs.AI
- **Abstract**: Process reward models provide step-level feedback for reasoning, but reliable process supervision remains difficult to obtain: human annotations are costly, Monte Carlo rollouts require large sampling budgets, and LLM judges can introduce prompt-sensitive biases. We introduce SPRM, an outcome-only framework that constructs process rewards directly from terminal correctness signals. SPRM views a reasoning trajectory as a temporally ordered cooperative game, where reasoning steps act as participants and the final outcome reward is the shared payoff. Following this allocation view, SPRM learns a differentiable trajectory value function from outcomes and distributes the baseline-relative payoff difference to steps through Aumann-Shapley-style Step Value Integration. We further analyze its Shapley properties under the temporal and causal structure of reasoning trajectories. To stabilize supervision, SPRM incorporates model-counterfactual consistency and estimates a cross-trajectory inherent score that captures each step's context-independent value from semantically similar steps. These signals train a dual-head process reward model that jointly represents trajectory-specific marginal credit and cross-trajectory inherent step value. Across ProcessBench, PRMBench, and Best-of-N reranking on AceMath-RewardBench, SPRM improves first-error localization, marginal-contribution-sensitive ev… [abstract truncated by arXiv rendering; see source].
- **Key innovations**:
  - Outcome-only process rewards: reasoning trajectory = temporally ordered cooperative game; differentiable trajectory value fn; baseline-relative payoff distributed via Aumann-Shapley-style Step Value Integration; Shapley analysis under temporal/causal structure.
  - Model-counterfactual consistency + cross-trajectory inherent score; dual-head PRM (marginal credit + inherent step value).
  - Gains on ProcessBench, PRMBench, Best-of-N AceMath-RewardBench (no human annotation / large MC budgets / LLM judges).

### 29. Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration
- **arXiv**: [2611.36945](https://arxiv.org/abs/2611.36945) · [PDF](https://arxiv.org/pdf/2611.36945)
- **Date**: 2026-11-27
- **Authors**: Xinyu Liu, Chenwei Tang, Zizhou Wang, Jiawei Du, Liangli Zhen, Jiancheng Lv
- **Institution/Company**: College of Computer Science, Sichuan University; Engineering Research Center of Machine Learning and Industry Intelligence, Ministry of Education, China; Institute of High Performance Computing, A*STAR, Singapore. Corresponding: Chenwei Tang.
- **Categories**: cs.AI
- **Abstract**: Enabling agents to autonomously master complex, open-ended environments with minimal human preparation is a critical step toward general-purpose agents. However, existing approaches often rely on labor-intensive task-specific priors, e.g., manually annotating interactive elements, predefining action spaces, or engineering rewards and workflows, which become brittle as game rules, units, or UI evolve over time, especially in strategy games with large, dynamic state spaces. To eliminate this dependency, we propose the Evolving Pixel-Based Game Agent (EPGA), a framework that enables autonomous learning in complex, open-ended strategy games directly from raw pixels. EPGA continuously builds and updates its understanding of the game by discovering interactive elements, maintaining contextual and experiential memory, tracking long-horizon game progress, and adaptively refining its action strategy. These capabilities are realized through four synergistic components: structured memory for contextual recall and experience generalization, continual object discovery for identifying novel interactive elements, confidence-guided action updating for balancing exploration and exploitation, and game-process tracking for phase-aware planning over extended horizons. Experiments on two challenging strategy games, i.e., Slay the Spire and Civilization V, demonstrate that EPGA consistently outperforms strong baselines that rely on manually curated task-specific priors, achieving a top in-game score of 109 in Slay the Spire, while maintaining an execution-responsive rate above 98.73%. Moreover, EPGA exhibits robust adaptation to unseen games and sustained learning in non-stationary environments, demonstrating its potential as a scalable paradigm for long-horizon autonomous agents.
- **Key innovations**:
  - EPGA: learn from raw pixels, no task-specific priors; four components — structured memory, continual object discovery, confidence-guided action updating, game-process tracking.
  - Slay the Spire top score 109; >98.73% execution-responsive; robust to unseen games + non-stationary environments (Slay the Spire + Civilization V tested).

### 30. ADEPT: Expert-Guided Policy Learning for Visual Game Agents via Action-Focused Step-Level Supervision
- **arXiv**: [2611.37849](https://arxiv.org/abs/2611.37849) · [PDF](https://arxiv.org/pdf/2611.37849)
- **Date**: 2026-11-27
- **Authors**: Zhuotong Zhou, Qian Zeng, Zijun Liu, Wentao Liu, Biao Yuan, Siyu Song, Jingying Zhou, Youjia Li, Xiaokun Wang, Min Ji, Ji Wan
- **Institution/Company**: Multi-institution — Fudan University; Zhejiang University; Shanghai Tianyou Software Co., Ltd.; Shanghai Institute of Innovation; Anhui University; East China Normal University; University of Melbourne; Chabiyue (Shanghai) Information Technology Co., Ltd.; Zhejiang Century Huatong Group Co., Ltd. (The arXiv record lists the core method as "Apprentice"; title "ADEPT".) *(Exact per-author mapping not machine-readable.)*
- **Categories**: cs.AI
- **Abstract**: Training visual game agents that map multimodal observations directly to native keyboard-and-mouse actions is challenging: offline imitation suffers from costly data collection, diluted action supervision, and poor generalization to unseen states, whereas online reinforcement learning struggles with sparse terminal rewards over long horizons. We propose Apprentice, a three-stage framework that trains a unified visual game agent across diverse games, leveraging lightweight programmatic experts that read internal game states during training as both offline demonstrators and online step-level judges. First, programmatic experts synthesize verified gameplay trajectories at high success rates, which are annotated offline with step-level rationales and goals. Second, Action-Focused Supervised Fine-Tuning cold-starts the agent while counteracting supervision dilution from verbose rationales and repetitive waiting steps without extra inference latency. Third, Expert-Guided On-Policy Learning updates the agent over truncated rollouts via criticality-adaptive on-policy imitation and expert-rewarded policy optimization, providing dense step-level supervision to generalize to unseen states. Across 45 tasks from nine games, our trained agent outperforms the strongest VLM baseline by 39.7% in success rate, 38.6% in progress rate, and 40.0% in task coverage.
- **Key innovations**:
  - Three-stage "Apprentice": programmatic experts (read internal state) → verified trajectories + step-level rationales/goals; Action-Focused SFT (counter supervision dilution; no extra latency); Expert-Guided On-Policy Learning (criticality-adaptive on-policy imitation + expert-rewarded policy optimization; dense step-level supervision).
  - Unified visual agent → native keyboard/mouse; 45 tasks × 9 games; +39.7% success / +38.6% progress / +40.0% coverage vs strongest VLM.

### 31. ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent
- **arXiv**: [2611.36517](https://arxiv.org/abs/2611.36517) · [PDF](https://arxiv.org/pdf/2611.36517)
- **Date**: 2026-11-26
- **Authors**: Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng, JingJing Gong, Yining Zheng, Yuxin Wang, Xipeng Qiu
- **Institution/Company**: Shanghai Innovation Institute; Fudan University; (Suzhou University listed as [3], no attributed author); OpenMOSS team. Trained VLM **MOSS-ZETA-preview**. Code + trajectory release (OpenMOSS-Team).
- **Categories**: cs.AI
- **Abstract**: Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives over extended temporal horizons. While recent game agents have demonstrated promising capabilities in small-scale games and isolated segments of AAA titles, sustained gameplay remains challenging due to highly state-dependent action semantics and the tension between real-time responsiveness and long-horizon reasoning. To address these challenges, we introduce ZETA (Zeroth Embodied Task Agent), a generalist embodied agent powered by our trained vision-language model, MOSS-ZETA-preview. ZETA adopts a dual-system architecture that decouples fast, reactive control (System 1) from long-horizon reasoning and memory management (System 2), allowing the agent to respond to immediate environmental changes while maintaining persistent task awareness. Furthermore, we introduce a dual-path inference infrastructure that addresses KV cache inconsistency arising from history compression, enabling efficient inference over prolonged interactions. ZETA successfully completes 20 hours of main-story gameplay in Grand Theft Auto V (GTA V) and demonstrates promising cross-game generalization to Grand Theft Auto VI (GTA VI) in live-streamed gameplay. We release our dual-system agent framework and inference infrastructure, with the model weights to follow upon the official model release. As a bonus, we release gameplay trajectories collected by ZETA in GTA VI to facilitate future research on world models.
- **Key innovations**:
  - Dual-system (System 1 reactive + System 2 reasoning/memory); dual-path inference fixing KV-cache inconsistency from history compression; trained VLM MOSS-ZETA-preview.
  - 20h main-story GTA V; cross-game generalization to GTA VI (live stream); releases framework + inference + GTA VI trajectories (weights to follow).

### 32. Can LLM Agents Coordinate Without Negotiation? Evidence from Decentralized Goal Assignment
- **arXiv**: [2611.36814](https://arxiv.org/abs/2611.36814) · [PDF](https://arxiv.org/pdf/2611.36814)
- **Date**: 2026-11-27
- **Authors**: Deborah Sinishaw, Edwin Meriaux, Gregory Dudek
- **Institution/Company**: McGill University (Dept. of Electrical & Computer Engineering; School of Computer Science); Centre for Intelligent Machines (CIM), McGill University. Submitted to AAAI-27 WMAC.
- **Categories**: cs.MA
- **Abstract**: Independent agents sometimes need to make compatible choices without negotiating. We study this problem in decentralized LLM-based goal assignment, where agents have a shared description of a grid world but choose goals individually. After an initial exchange of goal rankings, agents facing the same conflict independently nominate a winner using identical language models and a common-interest matching game. We measure agreement on the first attempt, the quality of the selected outcome relative to a Nash benchmark, and the consequences for task completion. When first-round choices disagree, the simulation permits one retry and then a random tie-break, rather than open-ended negotiation. We evaluate seven locally served models on 100 seeded 20x20 maps, with five trials per map. Five of the seven models agree on more than 90% of conflicts in the first round, and the two Gemma 4 models agree on 96.6% and 99.0%. Relative to paired lowest-index controls using the same initial rankings, this procedure reduces mean makespan for every model, and the two Gemma 4 models finish within 0.6 steps of the optimal assignment on average. The results distinguish tacit agreement from overall assignment quality and suggest that repeated negotiation may be unnecessary for most conflicts in this setting.
- **Key innovations**:
  - Decentralized LLM goal assignment; after one ranking exchange, agents independently nominate conflict winner; one retry + random tie-break (no open negotiation); common-interest matching game; Nash-benchmark quality measure.
  - 5/7 models >90% first-round agreement; Gemma 4 96.6%/99.0%; reduces mean makespan vs lowest-index control; ~0.6 steps from optimal for Gemma 4.

### 33. Linear Last-Iterate Convergence of Single-Call Scale-Invariant Regret Matching
- **arXiv**: [2611.36410](https://arxiv.org/abs/2611.36410) · [PDF](https://arxiv.org/pdf/2611.36410)
- **Date**: 2026-11-26
- **Authors**: Boning Li, Longbo Huang
- **Institution/Company**: Institute for Interdisciplinary Information Sciences (IIIS), Tsinghua University
- **Categories**: cs.GT
- **Abstract**: Regret matching needs no step-size tuning and drives the counterfactual regret minimisation solvers behind superhuman poker agents. Decision-time solvers need the last iterate that agents play in practice to converge, whereas classical guarantees cover only the time-averaged strategy, whose use requires storing a second strategy copy while the last iterate can cycle. In self-play on a 2p0s matrix game, a scale-invariant modification restores an optimal parameter-free average-iterate convergence rate, yet its effective step size is the inverse regret-vector length. Because this trajectory-dependent quantity might not converge, fixed-step contraction arguments fail, while clipping makes updates nonsmooth and fixed points form a cone. Prior work proved a conditional last-iterate rate requiring two payoff evaluations per round, leaving open both how large the step size grows for a single-call learner under simultaneous or alternating schedules and a finite-round test for entering the convergence regime. Here, we analyse scale-invariant predictive regret matching plus with one payoff evaluation per round under both schedules, proving an explicit upper bound showing its regret norm saturates at a finite limit. We derive the exact local recursion on the equilibrium face and its closed-form convergence rate, finding sharp stability thresholds on the limiting step size of 1/√3 and 2/3 with a fastest contraction rate of 1/√2. We also provide a single-round certificate applying whenever the algorithm lands strictly below its schedule's threshold from any initial regrets. Across 240 random games, our closed-form rates match empirical slopes, all 163 games with a rank-unique mixed equilibrium are certified below threshold, and alternating updates approach a factor-of-two speedup on larger games. These results give explicit parameter-free last-iterate rates at one evaluation per round.
- **Key innovations**:
  - Scale-invariant predictive regret matching (+): one payoff evaluation/round; last-iterate linear convergence (not just time-averaged); simultaneous + alternating schedules.
  - Regret norm saturates at finite limit; exact local recursion on equilibrium face; sharp stability thresholds 1/√3 & 2/3; fastest contraction 1/√2; single-round certificate.
  - 240 random games; 163/163 rank-unique mixed-equilibrium certified; ~2× alternating speedup on large games. (Underpins superhuman poker CFR.)

### 34. Two Fish with One Net: Temporal Fair Division and Reconfiguration
- **arXiv**: [2611.36179](https://arxiv.org/abs/2611.36179) · [PDF](https://arxiv.org/pdf/2611.36179)
- **Date**: 2026-11-26
- **Authors**: Pasin Manurangsi, Warut Suksompong
- **Institution/Company**: *not stated on arXiv / in paper* (no affiliation in arXiv metadata or author block)
- **Categories**: cs.GT
- **Abstract**: We study two dynamic models for the fair allocation of indivisible goods: temporal fair division and reconfiguration. In temporal fair division, the goods arrive sequentially, and the goal is to guarantee fairness after each arrival. In reconfiguration, two fair allocations are given, and the goal is to transform one into the other through a sequence of exchanges while preserving fairness at every step. Using related tools from discrepancy theory, we establish the existence of allocations with low envy in both settings. Notably, our envy bounds depend only on the number of agents and are independent of the number of goods. Our results can also be extended to approximate consensus division and allocation among groups.
- **Key innovations**:
  - Two dynamic fair-allocation models: temporal fair division (sequential arrivals; fairness after each) + reconfiguration (transform one fair allocation into another via exchanges preserving fairness).
  - Discrepancy-theory tools; low-envy bounds depending only on #agents, independent of #goods; extends to approximate consensus division + group allocation.

---

## Honesty / provenance notes

- **Source of truth**: all titles, author lists, abstracts, categories, dates, and arXiv ids are taken from the arXiv Export API (`https://export.arxiv.org/api/query`) and, for affiliations, the paper's arXiv HTML page-1. **Abstracts are verbatim** (arXiv HTML/MathML normalized to plain text); a few long abstracts are marked *[abstract truncated by arXiv rendering; see source]* where the arXiv HTML itself truncates, not where I shortened. **Key innovations are my summary**, not author claims. **Numbers are author-reported, not independently reproduced.**
- **Institution/company**: arXiv does not systematically record affiliations; values are extracted from arXiv metadata or the rendered paper. Where nothing is stated, marked *not stated*; where inferred (e.g., from author email domains), explicitly flagged. Per-author institution mapping is not always machine-readable (noted where so).
- **Recency**: newest available arXiv batch is **2026-11-28**; nothing dated 2026-11-29/30/2026-12-01. Advertising/CTR has few fresh submissions in the newest batch; the most recent relevant submissions are included with their actual dates. *(previously reported)* marks papers that appeared in an earlier daily report.
- **No raw/ changes**; no paper PDFs are committed. Temporary downloads (if any) are kept outside the repo and removed.
