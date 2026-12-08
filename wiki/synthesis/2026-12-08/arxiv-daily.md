---
title: "arXiv Daily Report (2026-12-08) - AI, LLMs, Recommendation, Advertising, CTR, Sequential Modeling, Games"
type: synthesis
created: 2026-12-08
updated: 2026-12-08
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, post-training, attention, recommendation, advertising, ctr, sequential-modeling, time-series, games, daily-digest]
---

# arXiv Daily Report (2026-12-08)

> **Query time**: 2026-12-08 (Tuesday). Built from the live arXiv Export API (`https://export.arxiv.org/api/query`) plus PDF page 1 for affiliations.
>
> **Window**: No submissions dated 2026-12-06, 2026-12-07 or 2026-12-08 are visible yet (`submittedDate` day queries return 0; the API's newest entry is still dated 2026-12-05). The freshest visible submission is **2612.08653** (2026-12-05T07:30:59Z), followed by the dense **2026-12-04** batch; 24 entries dated 2026-12-05 and 270 dated 2026-12-04 remain new to the wiki. The 2026-12-07 report already covered the first slice of the 12-04 batch, hence the difference here is dedup against the wiki, not a different batch.
>
> **Method**: 12 Export-API lanes (`cat:cs.AI`, `cs.CL`, `cs.IR`, `cs.LG`, `cs.GT`, `cs.MA` + keyword sweeps advertising, click-through rate, CTR prediction, sequential recommendation, recommender, large language model), newest-first, 100 results per lane, 4 s between calls after HTTP 429 retries -> **992 unique papers**. Deduplicated by base arXiv ID against **10,241 IDs** already present in `wiki/**/*.md` -> 643 new to the wiki; 26 curated below. **Affiliations** are from PDF page 1 (PyMuPDF), never inferred. **Abstracts are verbatim from arXiv**; **key innovations are my summary**, not the authors'. **Numbers are author-reported, not independently reproduced.** No full-text audit.


## Summary

- **AI / LLMs (8)**: NOVA self-evolving swarm of AI researchers; Loop2Vec depth-recurrent retrievers; StateTier recurrent-state caching; VISTA multi-teacher on-policy distillation; SN-Bridge off-policy RL stabilization; DAPC prompt compression; KANRoute adaptive MoE routing; Fast-Slow Thinking controlled MoE study.
- **Recommendation (4)**: BPBC boundary calibration for LLM-enhanced sequential rec; BAD backtracking decoding for generative rec; familiarity-aware score adjustment; an economics paper on the limits of recommender systems.
- **Advertising (3)**: AdKnob ad-intensity control and labeling for LLM-native ads; AdMuse skill-guided creative ad generation; capacity-constrained position auctions (no new ad paper in the window, see the honest note).
- **CTR (2)**: DPIFrame parallel CTR inference; RQ-GMM semantic discretization for multimodal CTR (no new dedicated CTR paper in the window, see the honest note).
- **Sequential Modeling (4)**: Flow-SSM flow-equivariant state space; STORM simplicial recurrent models; ProtoFlowTS retrieval-grounded TS generation; PRISM latent-state imputation for irregular MTS.
- **Games (5)**: human chess-move prediction in Chess960; PokéWorld hours-long game world model; FrugalCube Rubik's-cube solver; the Competitive Knapsack Game; complexity of discrete Colonel Blotto.

## Coverage

| Lane | Papers here | Freshest in lane | Note |
|------|------------|------------------|------|
| AI / LLMs | 8 | 2026-12-05 | dense 12-04/05 batch |
| Recommendation | 4 | 2026-12-05 | 3 from 12-04/05 + 1 economics theory (12-01) |
| Advertising | 3 | 2026-10-31 | no new ad paper in window; backlog fills |
| CTR | 2 | 2026-06-19 | no new CTR paper in window; backlog fills |
| Sequential Modeling | 4 | 2026-12-04 | time series + architecture |
| Games | 5 | 2026-12-04 | 3 game-AI, 2 game-theory (one dated 11-30) |

Total: **26 papers**, all new to the wiki.


## A. AI / LLMs (8)


### 1. A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization

- **arXiv**: [2612.08441](https://arxiv.org/abs/2612.08441) . [PDF](https://arxiv.org/pdf/2612.08441)
- **Date**: 2026-12-05
- **Authors**: Jiawei Sun; Ruijie Ye; Zhennan Pang; Yihao Song; Zijun Chen; Chaoyang Ouyang; Siru Chen; Xianting Huang; Xiyu Wang; Yuling Xiong; Jiahe Yu; Kaihui Wu; Chao Zhou; Junwei Pan; Chengguo Yin; Haijie Gu; Irwin King; Shaohua Liu; Shudong Huang; Qingsong Luo; Shaoxin Liu; Changyuan Cui; Hanbin Wang; Zhigang Jiang; Xi Chen; Lingling Li; Xing Zhou; Liang Fang; Yilong Sun; Liwen Xiao; Ze'en Xu; Zhenzhen Chai; Henghuan Wang; Shijie Quan; Bo Fu; Zhangbin Zhu; Lei Xiao; Qin Xie; Anduin Jiang
- **Institution/Company**: Not stated on page 1 ("NOVA Team"; the paper reports results in the Tencent Advertising Algorithm Competition and Weixin Moments A/B tests)
- **Categories**: cs.AI, cs.IR, cs.LG, cs.MA . **Comment**: Technical report. 56 pages, including references and appendices
- **Abstract**: As AI systems evolve into tool-using agents, open-ended optimization can proceed through repeated intervention and reliable evaluation. Yet many existing systems remain workflow-centric, with predefined stages and roles, and follow a single lineage or rely on hand-designed exploration mechanisms. We present NOVA, a self-evolving, agent-centric swarm of AI researchers for tasks with well-defined evaluation metrics. Agents coordinate through shared experimental state, observing one another as part of their evolving environment while maintaining distinct research preferences. Under a fixed budget, agent concurrency governs the breadth-depth trade-off, and budget-mediated selection determines which agents remain active. Role Evolution distills successful and failed trajectories into updated agent policies. The knowledge loop integrates external literature, business knowledge, and experimental evidence through on-demand research and an agent-facing LLM Wiki, while a Reflector maintains an external Wiki for humans. We evaluate NOVA across recommendation model optimization, learning-algorithm optimization, low-level performance engineering, and constrained mathematical optimization, and further validate it through competition against human teams and production deployment. NOVA ranks 1st among 630 teams in the preliminary round and 4th among 20 finalist teams in the Tencent Advertising Algorithm Competition, and delivers GMV lifts of 2.2% and 1.3% in two human-approved online A/B tests on Weixin Moments. These results show that NOVA has shifted optimization from AI-in-the-human-loop to human-in-the-AI-loop, where humans define objectives and boundaries and intervene only when needed.
- **Key innovations**:
  - Agent-centric, self-evolving swarm of AI researchers for open-ended optimization: agents share experimental state, observe one another as part of their evolving environment, and keep distinct research preferences instead of following a fixed workflow of stages and roles.
  - Under a fixed budget, agent concurrency governs the breadth-depth trade-off and budget-mediated selection decides which agents stay active; Role Evolution distills successful and failed trajectories into updated agent policies.
  - A knowledge loop integrates external literature, business knowledge and experimental evidence through on-demand research and an agent-facing LLM Wiki, while a Reflector maintains a wiki for humans. Validated on four task families (recommendation model optimization, learning-algorithm optimization, low-level performance engineering, constrained math optimization), by ranking 1st of 630 teams in the Tencent Advertising Algorithm Competition preliminary round (4th of 20 finalists) and by +2.2%/+1.3% GMV in two human-approved Weixin Moments online A/B tests (author-reported).

### 2. Loop2Vec: Depth-Recurrent LLMs as Reasoning Retrievers

- **arXiv**: [2612.07682](https://arxiv.org/abs/2612.07682) . [PDF](https://arxiv.org/pdf/2612.07682)
- **Date**: 2026-12-04
- **Authors**: Jakob Sturm; Altin Azizi; Andre Luckow; Georg Groh
- **Institution/Company**: Technical University of Munich; BMW Group; LMU Munich (Germany)
- **Categories**: cs.CL . **Comment**: Under review at ECIR 2027
- **Abstract**: LLM-based retrievers still struggle with reasoning-intensive retrieval. Recent embedders address this by generating a few continuous thinking tokens before forming the embedding, laying the reasoning out along the sequence. Depth-recurrent, or looped, LLMs add computation in depth: they apply a shared block of layers several times, refining the hidden state of every token with each pass. We ask whether this loop can serve as the reasoning computation of an embedding model. To answer it, we introduce Loop2Vec, which converts looped LLMs into retrievers with two recipes: contrastive training alone, and with added trace distillation, which distills reasoning traces into the loop passes following LaSER. Under contrastive conversion, all four looped LLMs become retrievers in the range of conventional LLM-based ones, and on the three pretrained to recur, the loop survives conversion and contributes a large share of the score. On two of them (Ouro and HRM), trace distillation adds a gain, as it does for thinking tokens. Tested within one model (Ouro), loop passes and thinking tokens perform on par, and combining them adds nothing. Unlike thinking tokens, however, loop passes no longer benefit from reasoning-expanded queries. On BRIGHT, Ouro-1.4B converted with Loop2Vec performs on par with the state-of-the-art LaSER at 4B and 8B parameters with 3.70-5.34x less GPU memory, at 8-33% lower throughput. Pretrained loops thus show the potential to carry the reasoning computation of retrievers.
- **Key innovations**:
  - Asks whether the loop of depth-recurrent (looped) LLMs can carry the reasoning computation of an embedding/retriever model, and converts looped LLMs into retrievers with two recipes: contrastive training alone, or contrastive training plus trace distillation (LaSER-style).
  - Under contrastive conversion all four looped LLMs become retrievers in the range of conventional LLM-based ones; on the three pretrained to recur, the loop survives conversion and contributes a large share of the score, and trace distillation adds a gain on Ouro and HRM.
  - Within one model (Ouro), loop passes and thinking tokens perform on par and combining them adds nothing, unlike thinking tokens, loop passes no longer benefit from reasoning-expanded queries. On BRIGHT, Ouro-1.4B matches state-of-the-art LaSER at 4B and 8B parameters with 3.70-5.34x less GPU memory, at 8-33% lower throughput (author-reported).

### 3. Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving

- **arXiv**: [2612.07603](https://arxiv.org/abs/2612.07603) . [PDF](https://arxiv.org/pdf/2612.07603)
- **Date**: 2026-12-04
- **Authors**: Runguo Li; Dezhen Lu; Lingxiang Gao
- **Institution/Company**: University of Illinois Urbana-Champaign; University of Tübingen; Swan College, Central South University of Forestry and Technology (China)
- **Categories**: cs.LG, cs.CL, cs.DC . **Comment**: 15 pages, 7 figures, 5 tables. Runguo Li is the corresponding author
- **Abstract**: Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state. In serving, this state is the scarce resource: prefix caching needs copies of it, and engines either reserve several full-precision state slots per request, which caps concurrency while memory sits idle, or compress the running state, which costs up to 11 points of reasoning accuracy. We show that this dilemma comes from giving one precision to two different uses of the state. A running state is rewritten at every token, so its rounding errors accumulate in proportion to a head's memory length; a resting state, held as a snapshot or a cached prefix, is rounded once, and we prove that the recurrence contracts this error and bounds it per output channel when the state is quantized along its value axis. StateTier therefore runs exact and rests compressed: each request owns a single fp32 running state, every resting copy is an int8 checkpoint allocated on demand, and one elastic memory pool is shared by running states, checkpoints and the KV cache. On production hybrid models from two architecture families, StateTier preserves fp32 accuracy and delivers up to 2.2x the serving throughput of the best exact configuration of SGLang, with no calibration data and no memory split to tune.
- **Key innovations**:
  - Separates two uses of the recurrent state in hybrid LLM serving: a running state rewritten at every token, whose rounding errors accumulate with a head's memory length, versus resting copies (snapshots or cached prefixes) rounded once; proves the recurrence contracts this error and bounds it per output channel when the state is quantized along its value axis.
  - StateTier runs one fp32 running state per request, stores every resting copy as an on-demand int8 checkpoint, and shares one elastic memory pool across running states, checkpoints and the KV cache.
  - On production hybrid models from two architecture families, preserves fp32 accuracy while delivering up to 2.2x the serving throughput of the best exact SGLang configuration, with no calibration data and no memory split to tune (author-reported).

### 4. VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling

- **arXiv**: [2612.07534](https://arxiv.org/abs/2612.07534) . [PDF](https://arxiv.org/pdf/2612.07534)
- **Date**: 2026-12-04
- **Authors**: Lingyuan Liu; Mengxiang Zhang
- **Institution/Company**: Independent researcher; The University of Hong Kong
- **Categories**: cs.LG, cs.CL . **Comment**: 27 pages, 3 figures
- **Abstract**: Multi-teacher on-policy distillation transfers complementary capabilities from domain-specialized large language model teachers into a single student. However, existing hard-routing methods supervise each trajectory with only one teacher, while exact teacher-pool aggregation requires inference cost that grows linearly with the pool size. We introduce VISTA, a routing-preserving importance-sampling framework for scalable multi-teacher on-policy distillation of large language models. VISTA formulates a domain-conditioned teacher-pool objective that retains the routed specialist as the primary supervisor while assigning a small aggregation mass to counterfactual teachers. To optimize this objective efficiently, VISTA always evaluates the routed teacher and estimates the remaining pool correction through an importance-weighted auxiliary-teacher query. By using the routed teacher as a control variate, VISTA yields a conditionally unbiased estimator of the detached exact-pool update while requiring only $(1+p)$ teacher evaluations in expectation, independent of the teacher-pool size. We further introduce a variance-adaptive proposal that allocates auxiliary-teacher queries according to historical teacher-score residuals, and establish a theoretical connection between these residuals and the directional discrepancy induced by hard routing. Experiments with three-specialist pools across three capability domains, three model families, five query probabilities, and four domain mixtures show that VISTA improves multi-domain capability integration, attaining 97.3% of exact-pool average recovery on Qwen2.5 with 1.50 versus 3 teacher evaluations per rollout.
- **Key innovations**:
  - Formulates a domain-conditioned multi-teacher on-policy distillation objective that keeps the routed specialist as primary supervisor while assigning a small aggregation mass to counterfactual teachers, instead of supervising each trajectory with one teacher.
  - Uses the routed teacher as a control variate to obtain a conditionally unbiased estimator of the detached exact-pool update with only (1+p) teacher evaluations in expectation, independent of teacher-pool size; a variance-adaptive proposal allocates auxiliary queries according to historical teacher-score residuals.
  - Establishes a theoretical connection between those residuals and the directional discrepancy induced by hard routing. Across three-specialist pools, three capability domains, three model families, five query probabilities and four domain mixtures, attains 97.3% of exact-pool average recovery on Qwen2.5 with 1.50 versus 3 teacher evaluations per rollout (author-reported).

### 5. SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization

- **arXiv**: [2612.08480](https://arxiv.org/abs/2612.08480) . [PDF](https://arxiv.org/pdf/2612.08480)
- **Date**: 2026-12-05
- **Authors**: Zehua Liu
- **Institution/Company**: Not stated on page 1 (single author, Zehua Liu; correspondence at connect.hku.hk)
- **Categories**: cs.LG, cs.AI
- **Abstract**: Decoupled asynchronous reinforcement learning for large language models separates rollout engines from distributed learners, introducing policy staleness, training--inference mismatch from differing engines and low-bit quantization, and discrete expert routing divergence in Mixture-of-Experts (MoE) models. Existing off-policy stabilizers trade stability against target alignment: importance sampling targets the learner policy but produces heavy-tailed ratios requiring proximal recomputation and clipping, whereas additive score centering preserves unit weights and baseline-shift invariance but anchors updates to the stale rollout policy. Analyzing weighted-and-centered logit updates, we show that exact baseline-shift invariance holds if and only if the multiplicative weight and additive baseline are locked by one nonnegative measure---explaining clipped-IS drift and why scale-normalized bounded weights require rollout information beyond a single scalar probability. We introduce Self-Normalized Shadow Bridge (\texttt{SN-Bridge}), which draws $M$ i.i.d.\ shadow tokens alongside each emitted token and jointly self-normalizes bridge weights and the empirical baseline over the resulting exchangeable set. For every finite $M$, \texttt{SN-Bridge} is the exact logit gradient of a sampled-selection objective, simultaneously yielding zero baseline-shift drift, bounded per-token logit updates, and loss-path log-partition cancellation without full-vocabulary softmax or loss-side backward TP collectives.
- **Key innovations**:
  - Analyzes weighted-and-centered logit updates in asynchronous off-policy LLM RL and shows exact baseline-shift invariance holds if and only if the multiplicative weight and additive baseline are locked by one nonnegative measure, explaining clipped-importance-sampling drift and why scale-normalized bounded weights need rollout information beyond a single scalar probability.
  - Introduces Self-Normalized Shadow Bridge (SN-Bridge): M i.i.d. shadow tokens are drawn alongside each emitted token, and bridge weights plus the empirical baseline are jointly self-normalized over the resulting exchangeable set.
  - For every finite M, SN-Bridge is the exact logit gradient of a sampled-selection objective, simultaneously yielding zero baseline-shift drift, bounded per-token logit updates and loss-path log-partition cancellation without a full-vocabulary softmax or loss-side backward TP collectives (theoretical claims; no benchmark results in the abstract).

### 6. DAPC: Efficient Prompt Compression with Debiased Attention for Long-Context Transformer Inference

- **arXiv**: [2612.08622](https://arxiv.org/abs/2612.08622) . [PDF](https://arxiv.org/pdf/2612.08622)
- **Date**: 2026-12-05
- **Authors**: Xiaolong Meng; Junping Du; Zhe Xue; Yingxia Shao; Zeli Guan; Tong Zhao; Di Wang; Ming Weng
- **Institution/Company**: Beijing University of Posts and Telecommunications; Guangxi University of Finance and Economics
- **Categories**: cs.CL, cs.AI
- **Abstract**: Long-context inference with large language models (LLMs) incurs substantial latency and memory costs. Attention-based prompt compression offers a training-free solution by retaining tokens with high attention scores. However, it implicitly assumes that attention scores faithfully reflect token importance. Through controlled experiments, we identify two failure modes that violate this assumption. First, attention scores are strongly biased toward tokens favored by position or local structure. Second, tokens in the same phrase are not treated equally, which causes phrase fragmentation. Further analysis reveals substantial query-agnostic attention variation associated with position and intrinsic token properties. Based on these observations, we propose \textbf{D}ebiased \textbf{A}ttention-based \textbf{P}rompt \textbf{C}ompression (\textbf{DAPC}), a training-free framework that addresses both failure modes. The first component, Contrast-based Attention Debiasing (CAD), constructs a task-agnostic negative query to suppress shared background attention and emphasize task-relevant signal. The second component, Anchor2Span (A2S), treats high-scoring tokens as approximate phrase boundaries and expands them into candidate spans, lifting the extraction granularity from individual tokens to coherent phrases. Together, CAD and A2S mitigate attention bias and the associated phrase fragmentation. Experiments on LongBench, InfiniteBench, and DenseNeedle demonstrate consistent improvements over attention-based compression. Further analyses and ablations validate our bias diagnosis and both design choices. Our code and appendix are available at https://github.com/xiaoloongmeng/DAPC
- **Key innovations**:
  - Identifies two failure modes of attention-based prompt compression: attention is strongly biased toward tokens favored by position or local structure, and tokens in the same phrase are treated unequally, causing phrase fragmentation; analysis finds substantial query-agnostic attention variation tied to position and intrinsic token properties.
  - Contrast-based Attention Debiasing (CAD) builds a task-agnostic negative query to suppress shared background attention and emphasize task-relevant signal; Anchor2Span (A2S) treats high-scoring tokens as approximate phrase boundaries and expands them into candidate spans.
  - Training-free. On LongBench, InfiniteBench and DenseNeedle it consistently improves over attention-based compression, and ablations validate both the bias diagnosis and both components (author-reported).

### 7. KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models

- **arXiv**: [2612.06719](https://arxiv.org/abs/2612.06719) . [PDF](https://arxiv.org/pdf/2612.06719)
- **Date**: 2026-12-04
- **Authors**: Walaa Amer; Fadi Kurdahi
- **Institution/Company**: University of California, Irvine (Center for Embedded & Cyber-Physical Systems)
- **Categories**: cs.LG, cs.CL
- **Abstract**: Mixture-of-Experts language models run a fixed number of experts for every token, although many tokens need fewer. We present KANRoute, a retrofit that adds a small Kolmogorov-Arnold Network layer to the frozen router of a pretrained model. The layer learns a correction to the router scores so that top-p routing stops earlier on easy tokens, while the selected experts keep their original weights and a single threshold sets the quality and computation trade-off at inference time. On Qwen3-30B-A3B, interpolated to a matched five percent perplexity increase, KANRoute runs 6.15 of 8 experts per token, against 7.24 for the best training-free baseline, and it saves the most decoding energy of all methods tested. On an NVIDIA Jetson AGX Orin embedded platform, at about a two percent perplexity increase, it saves 12.0% and 11.3% of the energy per token on Qwen1.5-MoE-A2.7B and OLMoE-1B-7B at batch size 1, and 23.1% and 13.4% at batch size 8, more than every baseline. On an NVIDIA A100 GPU, it removes up to 23%, 36% and 50% of the experts on Qwen3-30B-A3B, Gemma-4-26B-A4B and ERNIE-4.5-21B-A3B at a five percent perplexity increase, and saves up to 13.6%, 19.6% and 32.0% of the decoding energy per token.
- **Key innovations**:
  - Retrofit that adds a small Kolmogorov-Arnold Network layer to the frozen router of a pretrained MoE, learning a correction so top-p routing stops earlier on easy tokens while selected experts keep their original weights; a single threshold sets the quality-computation trade-off at inference.
  - On Qwen3-30B-A3B at a matched 5% perplexity increase, runs 6.15 of 8 experts per token versus 7.24 for the best training-free baseline, and saves the most decoding energy of all methods tested.
  - On an NVIDIA Jetson AGX Orin embedded platform saves 12.0%/11.3% energy per token on Qwen1.5-MoE-A2.7B and OLMoE-1B-7B at batch size 1 (23.1%/13.4% at batch 8); on an A100 removes up to 23%/36%/50% of experts on Qwen3-30B-A3B, Gemma-4-26B-A4B and ERNIE-4.5-21B-A3B at a 5% perplexity increase, saving up to 13.6%/19.6%/32.0% decoding energy per token (author-reported).

### 8. Fast and Slow Thinking in AI

- **arXiv**: [2612.06928](https://arxiv.org/abs/2612.06928) . [PDF](https://arxiv.org/pdf/2612.06928)
- **Date**: 2026-12-04
- **Authors**: GuangYang Wu
- **Institution/Company**: Independent Researcher
- **Categories**: cs.LG, cs.CL . **Comment**: 11 pages, 5 figures, 7 tables. Code and benchmark data available at https://github.com/JoeyMonki/Fast-and-Slow-Thinking-in-AI
- **Abstract**: Adaptive-compute Mixture-of-Experts (MoE) language models aim to skip computation on easy tokens and spend the saved FLOPs on harder tokens. We compare 19 architectures across 50 full training runs (about 4.07B bilingual tokens), controlling for parameter count and measuring realized FLOPs and GPU throughput. The study covers heterogeneous expert depth, learned depth, early exit, Adaptive Computation Time, and dynamic width. In a scaling benchmark with 12 models and 3 seeds at 12.97 PF, we find that (1) all adaptive reallocation designs beat Vanilla MoE in short single-seed runs at 2.6 PF, but the advantage reverses between 20M and 30M tokens, and none wins at 100M tokens across three seeds. (2) Whole-block early exit is the only reallocation scheme that consistently correlates token difficulty with compute across domains (Spearman $ρ$ from 0.17 to 0.29), yet its negative log-likelihood is 0.044 nats higher than that of uniform Block-Loop MoE. (3) Fast-Slow Loop-MoE combines whole-block looping with zero-compute skip routing. It turns about 18% per-token FFN savings into 22.4% more training tokens and optimizer updates at the same compute budget. Across three seeds it outperforms all 11 alternatives, with the lowest validation loss ($2.9916 \pm 0.0010$), the highest multi-step reasoning accuracy ($79.6 \pm 3.0$%, including 70.5% on compositional arithmetic versus 54.0%), and the lowest peak VRAM (6,401 MB).
- **Key innovations**:
  - Controlled head-to-head study of 19 adaptive-compute MoE architectures over 50 full training runs (~4.07B bilingual tokens), holding parameter count fixed and measuring realized FLOPs and GPU throughput; covers heterogeneous expert depth, learned depth, early exit, ACT, whole-block early exit with hybrid KV caching, and dynamic width.
  - Finds under-trained single-seed runs produce severe false positives: all adaptive designs beat Vanilla MoE at 2.6 PF, but the advantage reverses past a 20M-to-30M-token crossover and none wins at 100M tokens across three seeds.
  - Whole-block early exit is the only scheme that consistently learns a difficulty-compute correlation (Spearman 0.17-0.29) yet loses 0.044 nats NLL to uniform Block-Loop MoE; Fast-Slow Loop-MoE converts ~18% per-token FFN savings into +22.4% training tokens and optimizer updates at matched 12.97 PF, sweeping all 11 rivals across 3 seeds with validation loss 2.9916±0.0010, multi-step reasoning 79.6±3.0% and 6,401 MB peak VRAM (author-reported).


## B. Recommendation (4)


### 9. Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation

- **arXiv**: [2612.08653](https://arxiv.org/abs/2612.08653) . [PDF](https://arxiv.org/pdf/2612.08653)
- **Date**: 2026-12-05
- **Authors**: Jinfeng Xu; Zheyu Chen; Ziyue Peng; Zheng Lin; Jing Yang; Zhengru Fang; Shuo Yang; Jinze Li; Wenhao Yuan; Jian Chen; Victor Leung
- **Institution/Company**: The University of British Columbia; Hong Kong Polytechnic University; Hong Kong University of Science and Technology; University of Luxembourg; Universiti Malaya; The University of Hong Kong
- **Categories**: cs.IR . **Comment**: Accepted by AAAI 2027
- **Abstract**: LLM-derived item embeddings have become an important tool for sequential recommendation by injecting semantic knowledge that interaction logs alone cannot provide. A remaining bottleneck is not only whether language models produce useful item representations, but also how such semantic evidence should be allowed to affect the final top-$K$ decision. We show that direct auxiliary ranking losses and unrestricted semantic residuals often improve one frequency region while damaging another, because they alter a base ranker that is already well calibrated for many users. This paper proposes Base-Preserving Boundary Calibration (BPBC), a backbone-agnostic layer that calibrates only uncertain candidate orders while preserving the original LLM-enhanced recommender. BPBC learns a detached candidate utility under a bounded score budget, activates it through validation-selected frequency and margin gates, and leaves large-margin base orders unchanged by construction. The framework turns semantic adaptation into a controlled decision-boundary problem rather than another representation-learning objective. Across recurrent, bidirectional, and self-attentive sequential backbones, BPBC improves strong LLM-enhanced recommenders under a unified evaluation protocol. Diagnostics show that the gains come from boundary-local calibration and automatic risk control, not from increasing the weight of auxiliary semantic losses. Appendix can be found in code repository.
- **Key innovations**:
  - Shows that direct auxiliary ranking losses and unrestricted semantic residuals can improve one frequency region while damaging another, because they alter a base ranker already well calibrated for many users; reframes LLM-semantic adaptation as a controlled decision-boundary problem rather than another representation-learning objective.
  - BPBC is a backbone-agnostic layer that learns a detached candidate utility under a bounded score budget, activates it through validation-selected frequency and margin gates, and by construction leaves large-margin base orders unchanged.
  - Across recurrent, bidirectional and self-attentive sequential backbones it improves strong LLM-enhanced recommenders under a unified evaluation protocol; diagnostics attribute the gains to boundary-local calibration and automatic risk control, not to increasing auxiliary semantic-loss weight (author-reported).

### 10. BAD: Backtracking Autoregressive Decoding in Generative Recommendation

- **arXiv**: [2612.07775](https://arxiv.org/abs/2612.07775) . [PDF](https://arxiv.org/pdf/2612.07775)
- **Date**: 2026-12-04
- **Authors**: Zhe Li; Weiqin Yang; Bohao Wang; Haibo Xing; Tongya Zheng; Zulong Chen; Can Wang; Jiawei Chen
- **Institution/Company**: Zhejiang University; Alibaba International Digital Commerce Group; Hangzhou City University
- **Categories**: cs.IR
- **Abstract**: Generative recommendation (GR) represents each item as a sequence of discrete tokens and autoregressively generates the target item token by token. However, because standard autoregressive decoding is strictly forward-only, once an incorrect token is selected, the generation is irreversibly trapped in an erroneous branch, rendering the target item permanently unreachable. Notably, our empirical analysis reveals that over 80\% of samples already go astray at the first token. While equipping decoding with a backtracking mechanism to step back from erroneous tokens is an intuitive remedy, realizing it in GR faces two primary challenges: backtracking probabilities are non-trivial to estimate, and explicit trial-and-error simulation incurs prohibitive latency while being incompatible with existing decoding strategies. To overcome these challenges, we propose \textbf{BAD} (\underline{\textbf{B}}acktracking \underline{\textbf{A}}utoregressive \underline{\textbf{D}}ecoding), a plug-and-play and inference-efficient decoding framework. First, BAD freezes the pretrained backbone and attaches a lightweight backtracking head with $p$-aware reweighting to accurately estimate backtracking probabilities for high-forward-probability erroneous tokens. Second, BAD introduces implicit backtracking by modeling the step-wise backtracking process as a Markov chain and deriving a backtracking-aware forward probability from its closed-form stationary distribution, thereby avoiding sequential simulation while remaining fully compatible with standard decoding strategies such as beam search. Extensive offline evaluations across four datasets and three GR backbones demonstrate that BAD outperforms state-of-the-art baselines by an average of 4.44\% with marginal overhead, and online A/B tests on a large-scale industrial platform confirm significant gains in key business metrics.
- **Key innovations**:
  - Empirical analysis shows generative recommendation is irreversibly trapped by early token errors: over 80% of samples go astray at the first token, while backtracking is hard because backtracking probabilities are non-trivial to estimate and explicit trial-and-error is too slow and incompatible with standard decoding.
  - BAD freezes the pretrained backbone and attaches a lightweight backtracking head with p-aware reweighting; it models step-wise backtracking as a Markov chain and derives a backtracking-aware forward probability from the closed-form stationary distribution, giving implicit backtracking fully compatible with beam search.
  - Average +4.44% over state-of-the-art baselines across four datasets and three GR backbones with marginal overhead, and online A/B tests on a large industrial platform confirm significant gains in key business metrics (author-reported).

### 11. Familiarity-Aware Score Adjustment for Recommendation: An Empirical Study Across Five Tasks

- **arXiv**: [2612.07549](https://arxiv.org/abs/2612.07549) . [PDF](https://arxiv.org/pdf/2612.07549)
- **Date**: 2026-12-04
- **Authors**: Liang Chen
- **Institution/Company**: Tsinghua University
- **Categories**: cs.IR . **Comment**: Reproduction code: https://github.com/LiangChen-SJTU/familiarity-aware-recommendation Trained model weights: https://huggingface.co/LiangChen121212/familiarity-aware-recommendation
- **Abstract**: Sequential recommenders already learn from interaction histories. We study how much their rankings improve when candidates familiar to a user and candidates new to that user receive an explicit score adjustment, and when each group benefits from its own scorer. We compare the same baseline architecture with and without one validation-selected adjustment on KuaiLive, Twitch, Yambda, VTuber, and KuaiRec. Each KuaiRec scoring rule also selects its training epoch. Across the five tasks, mean relative gains in test normalized discounted cumulative gain (NDCG) range from 0.9% to 30.7%, with gains at all three seeds on every task. The value of separate scorers depends on the task and the model. On KuaiLive, a shared encoder with a history-aware output layer achieves nearly the same NDCG@20 as two separate scorers with about one quarter of their trainable parameters. On Twitch a different scorer for new streamers improves their ranks, while splitting LiveRec into two models lowers overall NDCG. These comparisons identify a low-cost baseline and show where modeling one group separately pays off.
- **Key innovations**:
  - Isolates a second ranking decision in sequential recommendation: how familiar candidates (already in a user's history) and new candidates should be scored relative to each other, on top of models that already learn from interaction histories.
  - Compares the same baseline with and without one validation-selected score adjustment across KuaiLive, Twitch, Yambda, VTuber and KuaiRec, and tests when group-specific scorers pay off (shared encoder vs two scorers, parameter counts).
  - Mean relative test NDCG gains range from 0.9% to 30.7% across the five tasks, with gains at all three seeds on every task; on KuaiLive a shared encoder with a history-aware output layer nearly matches two separate scorers with about one quarter of the parameters, while on Twitch a different scorer helps new streamers but splitting LiveRec lowers overall NDCG (author-reported).

### 12. The Limits of Recommender Systems

- **arXiv**: [2612.00886](https://arxiv.org/abs/2612.00886) . [PDF](https://arxiv.org/pdf/2612.00886)
- **Date**: 2026-12-01
- **Authors**: Mingsheng Zhang
- **Institution/Company**: Renmin University of China (School of Economics)
- **Categories**: econ.TH
- **Abstract**: Recommender systems affect welfare through product discovery and sellers' pricing incentives. In a market with costly sequential search, an increasing match-value hazard, and a concave inverse hazard, we characterize the full set of consumer-surplus and industry-profit pairs generated by quality-price softmax recommendations. Pure-quality and pure-price rules generate its finite boundary arcs; efficient high-quality search and zero-price search generate its limiting segments. Every payoff attained by a finite rule has a unique finite implementation. Consumer surplus is maximized at the efficient zero-profit endpoint, social welfare along the entire efficient segment, and industry profit on the pure-quality boundary. A positive temperature floor caps total responsiveness and replaces the limiting segments with a boundary curve of finite rules. Raising the floor contracts the welfare set. Maximal consumer surplus and maximal social welfare decrease continuously and strictly, while maximal industry profit decreases continuously and weakly. Consumer and social optima exhaust the response cap; an industry optimum can remain feasible with a slack cap, leaving maximal profit unchanged. Among consumer-optimal rules at a given floor, the largest quality weight yields the highest industry profit and social welfare.
- **Key innovations**:
  - Models a market with costly sequential search, increasing match-value hazard and concave inverse hazard, and characterizes the full set of consumer-surplus/industry-profit pairs generated by quality-price softmax recommendations.
  - Shows pure-quality and pure-price rules generate the finite boundary arcs while efficient high-quality search and zero-price search generate limiting segments, and every payoff attained by a finite rule has a unique finite implementation.
  - Consumer surplus is maximized at the efficient zero-profit endpoint, social welfare along the entire efficient segment and industry profit on the pure-quality boundary; a positive temperature floor caps total responsiveness, contracts the welfare set, and among consumer-optimal rules the largest quality weight yields the highest industry profit and social welfare.

> Honest note: cs.IR supplied 93 lane entries, but most were already in the wiki. Only three new recommender papers appeared in the 12-04/05 batch; the fourth entry is a welfare-theory paper on recommender systems from 2026-12-01. No new CTR/ads paper was hiding in the IR lane.


## C. Advertising (3)


### 13. AdKnob: Ad Intensity Control and Labeling for LLM-Native Advertising

- **arXiv**: [2611.00822](https://arxiv.org/abs/2611.00822) . [PDF](https://arxiv.org/pdf/2611.00822)
- **Date**: 2026-10-31
- **Authors**: Woo Jae Kim; Seongho Keum; Joonsung Jeon; Suhyeon Ha; Sooel Son; Sung-eui Yoon
- **Institution/Company**: KAIST (School of Computing)
- **Categories**: cs.AI, cs.CY, cs.LG . **Comment**: NeurIPS 2026
- **Abstract**: Large language model (LLM)-native advertising has emerged as a viable monetization channel as LLM service providers seek sustainable revenue streams. However, integrating native ads into LLM responses introduces two largely understudied challenges: (1) controlling ad intensity -- how prominently advertising content appears -- and (2) ad labeling -- identifying which segments of the generated text constitute advertising. We propose AdKnob, a framework jointly addressing both challenges. For ad intensity control, we introduce new ad control tokens without pretrained semantic associations and align the model via direct preference optimization to generate ads at each desired level. For ad labeling, we propose an attention rollout-based attribution mechanism that identifies ad segments by tracing their attribution to input ad-related tokens, requiring no additional inference cost. We further construct MI-KnobSet, the first multi-level ad intensity preference dataset for LLM-native ads. Experiments across six LLMs and human evaluations show that AdKnob achieves uniformly spaced ad intensities where baselines collapse to a narrow range, achieves the highest ad labeling accuracy while being over 500x faster than the strongest baseline, and is preferred over baselines by human evaluators up to 89.6% of the time.
- **Key innovations**:
  - Jointly addresses ad intensity control and ad labeling for LLM-native advertising: introduces new ad control tokens without pretrained semantic associations and aligns the model with DPO to generate ads at each desired intensity level.
  - For labeling, an attention-rollout attribution mechanism identifies ad segments by tracing their attribution to input ad-related tokens, requiring no additional inference cost; constructs MI-KnobSet, the first multi-level ad-intensity preference dataset for LLM-native ads.
  - Across six LLMs and human evaluation: uniformly spaced ad intensities where baselines collapse to a narrow range, the highest labeling accuracy while being over 500x faster than the strongest baseline, and preferred by human evaluators up to 89.6% of the time (author-reported; NeurIPS 2026).

### 14. AdMuse: Skill-Guided Creative Advertising Image Generation

- **arXiv**: [2610.40190](https://arxiv.org/abs/2610.40190) . [PDF](https://arxiv.org/pdf/2610.40190)
- **Date**: 2026-10-29
- **Authors**: Minyan Luo; Yuxin Zhang; Meng Zhao; Xincan Wang; Fuzhang Wu; Tong-Yee Lee; Oliver Deussen; Fan Tang; Weiming Dong
- **Institution/Company**: Institute of Automation, Chinese Academy of Sciences; UCAS; Shanghai Theatre Academy; Institute of Software, CAS; National Cheng Kung University; University of Konstanz; ICT, CAS
- **Categories**: cs.CV
- **Abstract**: An outstanding creative advertising image should both attract attention and communicate a product's positioning. How to choose a persuasive conceptual bridge before rendering begins is challenging for advertising generation. We present AdMuse, a skill-guided multi-agent framework that distills high-quality advertisements into reusable creative skills for cross-domain advertising strategy. Rather than retrieving isolated exemplars, AdMuse abstracts recurring bridge patterns into a skill library that can guide new product briefs. At generation time, AdMuse coordinates skill routing, multi-candidate ideation and selection, and VLM-guided visual refinement: diverse skills propose alternative concepts, relative judgment selects the most promising direction, and vision-language feedback helps realize the selected intent in the final image. This design treats advertising creativity as a structured decision process rather than a single prompt-writing step. Experiments across diverse product and brand positionings show that AdMuse produces visually compelling advertisements that faithfully communicate product positioning.
- **Key innovations**:
  - Treats advertising creativity as a structured decision process: distills high-quality advertisements into reusable "bridge" creative skills (eight types such as form analogy, function transfer, culture symbol, scale contrast) for cross-domain strategy, instead of retrieving isolated exemplars.
  - A multi-agent generation loop coordinates skill routing, multi-candidate ideation and selection, and VLM-guided visual refinement: diverse skills propose concepts, relative judgment selects the most promising, and vision-language feedback realizes the intent in the final image.
  - Experiments across diverse product and brand positionings report visually compelling ads that faithfully communicate product positioning (author-reported, qualitative evaluation; SA Technical Communications 2026).

### 15. Position Auctions with a Capacity Constraint

- **arXiv**: [2605.12040](https://arxiv.org/abs/2605.12040) . [PDF](https://arxiv.org/pdf/2605.12040)
- **Date**: 2026-05-12
- **Authors**: Eleni Batziou; Georgios Birmpas; Georgios Chionas; Piotr Krysta
- **Institution/Company**: Archimedes/Athena RC (Greece); University of Liverpool (UK); Augusta University (USA)
- **Categories**: cs.GT
- **Abstract**: Sponsored search auctions are commonly modeled as an assignment of a fixed set of positions to a set of advertisers, with welfare maximization reducible to a standard matching problem. Motivated by modern advertising environments, we study a richer variant of the classical position auctions model, in which ads may have heterogeneous sizes and the platform must jointly select a subset of ads and assign them to positions subject to a global capacity constraint. The size of an ad can capture the physical space it occupies on a page or its consumption of a scarce platform resource, such as communication bandwidth or computational capacity. Thus, size measures the resource cost imposed by an ad on the platform, which need not be related to the value generated by displaying it. We begin by studying a general formulation of the matching with a capacity constraint problem and propose an algorithmic technique that goes beyond known greedy methods while achieving constant-factor approximation guarantees for social welfare. Our allocation rule augments density-based ordering with capacity-aware local improvements, which allow for re-allocations that improve welfare, while respecting the capacity constraint. Applied in the context of position auctions, we analyze this algorithm under the standard assumptions of single-parameter agents, publicly known ad sizes, and position-dependent click-through rates (CTRs). In this setting, the size of an ad determines the amount of capacity it consumes, while the CTR depends only on the position to which it is assigned. We show that a minor modification to our algorithmic approach yields a universally truthful mechanism that achieves a 4-approximation of the optimal social welfare, and we show that this guarantee is tight. To the best of our knowledge, this is the first such mechanism for this variant of the capacity-constrained matching.
- **Key innovations**:
  - Studies a richer position-auction model where ads have heterogeneous sizes and the platform jointly selects a subset of ads and assigns them to positions under a global capacity constraint; an ad's size is the resource cost it imposes (page space, bandwidth, compute), unrelated to its value.
  - For the underlying matching-with-capacity problem, goes beyond known greedy methods with density-based ordering plus capacity-aware local improvements, achieving constant-factor approximation of social welfare.
  - Under single-parameter agents, publicly known ad sizes and position-dependent CTRs, a minor modification yields a universally truthful mechanism with a tight 4-approximation of optimal social welfare, the first such mechanism for this variant (author-reported, theory).

> Honest note: no new advertising paper in the 2026-12-04/05 batch. The two ad-specific entries are recent leftovers not yet in the wiki (AdKnob, NeurIPS 2026, 2026-10-31; AdMuse, SA Technical Communications 2026, 2026-10-29), and the position-auction paper is the freshest sponsored-search auction theory paper not yet in the wiki (2026-05-12, v2 2026-10-26). Dates are given per entry so they are not mistaken for this week's batch.


## D. CTR (2)


### 16. DPIFrame: A Dual-Level Parallelism Acceleration Framework for CTR Model Inference

- **arXiv**: [2606.21101](https://arxiv.org/abs/2606.21101) . [PDF](https://arxiv.org/pdf/2606.21101)
- **Date**: 2026-06-19
- **Authors**: Dezhi Yi; Huifeng Guo; Kunpeng Xie; Zhaolong Jian; Haochi Yu; Wenxuan He; Zhenhua Dong; Ruiming Tang; Ye Lu
- **Institution/Company**: Nankai University; Huawei Technologies; Kuaishou Technology (work done while at Huawei)
- **Categories**: cs.DC
- **Abstract**: Deep learning technology has enhanced the ability of Click-through rate (CTR) prediction models to learn features and improve prediction accuracy. However, it is challenging to deploy CTR models on GPU smoothly and perform inference efficiently, because there is a huge mismatch between the serial computational pattern and the parallel model structure. In this paper, we propose DPIFrame, the first dual parallelizable framework to accelerate CTR model inference. In DPIFrame, a) a dual parallelizable architecture is proposed to perform parallel CTR model inference in both intra-module and inter-module; b) an efficient multi-table lookup algorithm is presented for embedding operations through anticipating the whole workload in advance; c) a breadth-first stream scheduling strategy is designed for fine-grained management of parallel computation on GPU to further supporting the dual parallel execution. Extensive experiments are conducted on two real-world datasets, and the results highlight that DPIFrame can reduce the embedding latency efficiently by \textbf{23.0$\times$} compared to PyTorch. Compared with PyTorch, TorchRec, HugeCTR, and OneFlow, DPIFrame can achieve state-of-the-art inference performance on GPU with speedups of \textbf{5.83$\times$}, \textbf{4.29$\times$}, \textbf{2.15$\times$}, and \textbf{2.0$\times$}, respectively.
- **Key innovations**:
  - Proposes the first dual-parallelizable framework for CTR model inference, parallelizing both intra-module and inter-module computation, to address the mismatch between serial CTR computation patterns and parallel model structure on GPUs.
  - Adds a multi-table lookup algorithm that anticipates the whole embedding workload in advance, plus a breadth-first stream-scheduling strategy for fine-grained GPU parallelism management.
  - On two real-world datasets, reduces embedding latency 23.0x versus PyTorch and achieves speedups of 5.83x/4.29x/2.15x/2.0x over PyTorch, TorchRec, HugeCTR and OneFlow, respectively (author-reported).

### 17. RQ-GMM: Residual Quantized Gaussian Mixture Model for Multimodal Semantic Discretization in CTR Prediction

- **arXiv**: [2602.12593](https://arxiv.org/abs/2602.12593) . [PDF](https://arxiv.org/pdf/2602.12593)
- **Date**: 2026-02-13
- **Authors**: Ziye Tong; Jiahao Liu; Weimin Zhang; Hongji Ruan; Derick Tang; Zhanpeng Zeng; Qinsong Zeng; Peng Zhang; Tun Lu; Ning Gu
- **Institution/Company**: Tencent; Fudan University; Beijing Jiaotong University
- **Categories**: cs.IR, cs.AI . **Comment**: Under review
- **Abstract**: Multimodal content is crucial for click-through rate (CTR) prediction. However, directly incorporating continuous embeddings from pre-trained models into CTR models yields suboptimal results due to misaligned optimization objectives and convergence speed inconsistency during joint training. Discretizing embeddings into semantic IDs before feeding them into CTR models offers a more effective solution, yet existing methods suffer from limited codebook utilization, reconstruction accuracy, and semantic discriminability. We propose RQ-GMM (Residual Quantized Gaussian Mixture Model), which introduces probabilistic modeling to better capture the statistical structure of multimodal embedding spaces. Through Gaussian Mixture Models combined with residual quantization, RQ-GMM achieves superior codebook utilization and reconstruction accuracy. Experiments on public datasets and online A/B tests on a large-scale short-video platform serving hundreds of millions of users demonstrate substantial improvements: RQ-GMM yields a 1.502% gain in Advertiser Value over strong baselines. The method has been fully deployed, serving daily recommendations for hundreds of millions of users.
- **Key innovations**:
  - Targets the objective and convergence-speed mismatch of injecting continuous multimodal embeddings into CTR models by discretizing them into semantic IDs, and improves on prior quantizers' limited codebook utilization, reconstruction accuracy and semantic discriminability.
  - Introduces probabilistic modeling to semantic discretization: Gaussian mixture models combined with residual quantization capture the statistical structure of multimodal embedding spaces for better codebook utilization and reconstruction.
  - Public datasets plus online A/B tests on a large short-video platform serving hundreds of millions of users: +1.502% Advertiser Value over strong baselines, and the method is fully deployed (author-reported).

> Honest note: no new dedicated CTR-prediction paper in the 2026-12-04/05 batch (the CTR keyword lane's newest wiki-new hits are older leftovers). DPIFrame (2026-06-19) and RQ-GMM (2026-02-13) are the freshest dedicated CTR papers not yet in the wiki and are included as backlog fills with their real dates. The freshest CTR-adjacent item in the current batch is the Tencent ad-competition result inside NOVA (section A).


## E. Sequential Modeling (4)


### 18. Flow Equivariant State Space Model

- **arXiv**: [2612.07622](https://arxiv.org/abs/2612.07622) . [PDF](https://arxiv.org/pdf/2612.07622)
- **Date**: 2026-12-04
- **Authors**: Chengrong Ye; Xinyan Gong; Lingwei Zhang; Yue Song
- **Institution/Company**: Tsinghua University; Shanghai Jiao Tong University; University of Michigan
- **Categories**: cs.CV, cs.LG . **Comment**: 28 pages. Accepted at NeurIPS 2026. Code: https://github.com/ycr-sjtu05/Flow-Equivariant-State-Space-Model
- **Abstract**: Selective state space models such as Mamba process data efficiently, but their recurrent state is updated at fixed spatial coordinates. As a result, evidence from a moving object can be accumulated across inconsistent locations rather than in the object's moving reference frame. To address this problem, we introduce Flow-SSM, a flow-equivariant selective state space model that lifts recurrent memory to candidate motion branches and transports each branch along its corresponding flow before applying the selective update. To handle real-world sequences where broad motion and local deformation often occur at different scales, we further introduce Hierarchical Flow-SSM, which organizes flow-aligned memory in a coarse-to-fine hierarchy rather than a single flat representation. We validate our architecture progressively: demonstrating exact transformation capture on Moving and Rotating MNIST, interpretable flow structures on KTH action videos, improved prediction on UCF-101 natural videos with unconstrained motion, and the necessity of our multi-scale design for complex forecasting on the SEVIR weather dataset. Beyond merely improving predictive accuracy, our analyses confirm that the explicit flow alignment and hierarchical communication contribute measurably to the observed gains. These results support transported recurrence as an effective inductive bias for spatiotemporal sequence modeling. Code of this paper is available at https://github.com/ycr-sjtu05/Flow-Equivariant-State-Space-Model
- **Key innovations**:
  - Observes that selective SSMs such as Mamba update their recurrent state at fixed spatial coordinates, so evidence from a moving object accumulates at inconsistent locations instead of in the object's moving reference frame; Flow-SSM lifts recurrent memory to candidate motion branches and transports each branch along its flow before the selective update.
  - Hierarchical Flow-SSM organizes flow-aligned memory coarse-to-fine to handle broad motion and local deformation at different scales.
  - Validated progressively: exact transformation capture on Moving and Rotating MNIST, interpretable flow structures on KTH action videos, improved prediction on UCF-101 with unconstrained motion, and a demonstrated need for the multi-scale design on SEVIR weather forecasting (author-reported).

### 19. STORM: Simplicial Topological Recurrent Models

- **arXiv**: [2612.07701](https://arxiv.org/abs/2612.07701) . [PDF](https://arxiv.org/pdf/2612.07701)
- **Date**: 2026-12-04
- **Authors**: Mohamed Salah Jebali; Claudio Battiloro; Elvin Isufi
- **Institution/Company**: Delft University of Technology; Brown University; Harvard University
- **Categories**: cs.LG, cs.AI
- **Abstract**: Many dynamical systems, from traffic networks to water infrastructure, involve signals and interactions across nodes, edges, and higher-order groups. Existing temporal models often ignore this structure or use it only as preprocessing, while graph-based approaches remain limited to pairwise relations. We introduce Simplicial Topological Recurrent Models (STORM), recurrent architectures on simplicial complexes that embed simplicial operators into memory gates, allowing topology to shape hidden-state dynamics over time. We prove permutation equivariance, finite-horizon stability to bounded admissible topology perturbations, and a Rademacher-complexity generalization bound with explicit temporal dependence. Experiments on four datasets spanning traffic, hydraulic, and power systems show that STORM outperforms the strongest baselines at long forecasting horizons, with error reductions of up to 50%. For node-only forecasting, STORM and LightSTORM are highly competitive with strong graph models, with LightSTORM using up to roughly two orders of magnitude fewer parameters. Ablations further support the role of cross-order coupling and topology-aware hidden-state dynamics, even without observed edge inputs. Code available at: https://github.com/salahjebali/STORM.
- **Key innovations**:
  - Introduces recurrent architectures on simplicial complexes that embed simplicial operators into memory gates, so higher-order topology shapes hidden-state dynamics over time instead of being used only as preprocessing; includes a lightweight LightSTORM variant.
  - Proves permutation equivariance, finite-horizon stability under bounded admissible topology perturbations, and a Rademacher-complexity generalization bound with explicit temporal dependence.
  - On four datasets spanning traffic, hydraulic and power systems, outperforms the strongest baselines at long forecasting horizons with error reductions up to 50%; for node-only forecasting LightSTORM is competitive while using up to roughly two orders of magnitude fewer parameters (author-reported).

### 20. ProtoFlowTS: Retrieval-Grounded Residual Flow for Text-Conditioned Time Series Generation

- **arXiv**: [2612.07725](https://arxiv.org/abs/2612.07725) . [PDF](https://arxiv.org/pdf/2612.07725)
- **Date**: 2026-12-04
- **Authors**: Wei Li; Jingge Xiao; Xiaofan Li; Li Sheng; Meng Li; Haipeng Dai; Guihai Chen
- **Institution/Company**: Nanjing University; Shanghai University; L3S Research Center, Leibniz University Hannover; Drexel University
- **Categories**: cs.LG, cs.AI . **Comment**: Accepted at AAAI 2027
- **Abstract**: Generating time series from textual descriptions requires a model to synthesize a realistic signal that follows an underspecified natural-language condition. Existing methods usually learn a direct text-conditioned mapping, which places semantic grounding, multimodal uncertainty, and waveform synthesis inside a single conditional generator. This design offers no explicit mechanism for localizing where generation should start in the empirical distribution of time series, leaving text alignment and distributional fidelity to be balanced implicitly. We propose ProtoFlowTS, a three-stage route-retrieve-refine framework to address these issues. The framework first learns a VQ-VAE latent space from time series alone, then constructs a frozen training-only prototype repository, and finally routes each query to semantic prototype families, retrieves a family-aware latent start state, and refines it through residual latent flow. The retrieved prototype is therefore an initialization rather than the final answer, while the learnable flow models the remaining query-specific correction. Experiments on six benchmarks show that ProtoFlowTS improves the alignment-fidelity trade-off over recent text-conditioned generators of time series. Embedding-space, transfer, and anti-copy analyses further indicate that routing-guided retrieval improves latent-space localization while preserving generation beyond direct memorization.
- **Key innovations**:
  - Splits text-conditioned time-series generation into route-retrieve-refine: learn a VQ-VAE latent space from time series alone, keep a frozen training-only prototype repository, then route each query to semantic prototype families and retrieve a family-aware latent start state.
  - Refines the retrieved state with residual latent flow, so the prototype is an initialization rather than the final answer and the learnable flow models only the query-specific correction, explicitly separating distributional localization from synthesis.
  - On six benchmarks improves the alignment-fidelity trade-off over recent text-conditioned time-series generators; embedding-space, transfer and anti-copy analyses indicate routing-guided retrieval improves latent-space localization while preserving generation beyond direct memorization (author-reported).

### 21. PRISM: Rethinking the Imputation Pipeline for Irregular Multivariate Time Series Forecasting

- **arXiv**: [2612.07577](https://arxiv.org/abs/2612.07577) . [PDF](https://arxiv.org/pdf/2612.07577)
- **Date**: 2026-12-04
- **Authors**: Longjun Qian; Yulong Wang; Danda Pani Paudel; Kai Wang
- **Institution/Company**: Nankai University; INSAIT, Sofia University
- **Categories**: cs.LG . **Comment**: Accepted to AAAI 2027 (Main Technical Track). Extended version with supplementary material
- **Abstract**: Irregular multivariate time series are characterized by observations at non-uniform intervals and pervasive variable-wise missingness, limiting the direct application of standard models that assume regularly sampled and fully observed inputs. Many imputation models are trained with heuristic masking strategies, often adopting random masks consistent with Missing Completely At Random (MCAR), which may inadequately capture structured real-world missingness. Moreover, they operate in value space, imposing a decode-then-re-encode pipeline on downstream models, which introduces a potential information bottleneck. To address these issues, we propose PRISM, a two-stage framework that combines learned observation-process modeling with direct latent state inference. First, a Temporal Point Process (TPP)-based Missingness Sampler treats each irregular observation as an event governed by learnable conditional intensity functions with cross-variable interactions, thereby generating structured training views that better match real-world observation patterns. Second, a Multi-Scale Latent-State Imputer aggregates irregular evidence at multiple temporal scales through locality-aware cross-attention with adaptive gating. Crucially, rather than decoding imputed values that downstream models must re-encode, PRISM directly outputs regular-grid latent states, bypassing the potential \(d{\to}V{\to}d\) information bottleneck. Dual-view consistency and temporal coherence constraints further regularize these latent representations to enhance robustness. Extensive experiments on four real-world datasets demonstrate that PRISM consistently improves downstream forecasting performance over the evaluated imputation methods.
- **Key innovations**:
  - Argues heuristic (MCAR-style) masking mismatches structured real-world missingness, and that decode-then-re-encode imputation imposes an information bottleneck on downstream forecasting.
  - PRISM is a two-stage framework: a Temporal Point Process-based Missingness Sampler with learnable cross-variable conditional intensities generates structured training views, and a Multi-Scale Latent-State Imputer aggregates irregular evidence through locality-aware cross-attention with adaptive gating and outputs regular-grid latent states directly, bypassing the d->V->d bottleneck.
  - Dual-view consistency and temporal-coherence constraints regularize the latent representations; on four real-world datasets it consistently improves downstream forecasting over evaluated imputation methods (author-reported).


## F. Games (5)


### 22. Out of Book: Predicting Human Chess Moves When Opening Theory Disappears

- **arXiv**: [2612.07598](https://arxiv.org/abs/2612.07598) . [PDF](https://arxiv.org/pdf/2612.07598)
- **Date**: 2026-12-04
- **Authors**: Maria Rigaki; Sebastian Garcia
- **Institution/Company**: Czech Technical University in Prague
- **Categories**: cs.LG, cs.AI . **Comment**: 10 pages, 4 figures, appendices. Under review
- **Abstract**: Models trained on millions of online chess games can predict which move a human player of a given rating will choose. Standard chess, however, rewards memorization of opening theory, making it unclear how well these models generalize beyond familiar openings. We study this question in Chess960, a variant that randomizes the starting position of the pieces behind the pawns, reducing the usefulness of memorized opening lines. This setting allows us to examine whether better in-distribution prediction translates into better zero-shot transfer and adaptation. Comparing the same Lichess players in both variants, we find that Maia-3 predicts Chess960 moves markedly worse, with perplexity 1.6 to 1.9 times as high. Larger versions of the model predict standard chess better but Chess960 worse. This reversal is concentrated in the first 10 plies (five moves by each player), which standard evaluations exclude. Despite poorer zero-shot transfer, larger models adapt better: the largest model, fine-tuned on 256 Chess960 training games, outperforms the smallest model, fine-tuned on 65,536 games. Improvements extend to new players and previously unseen starting positions, with little loss in standard chess prediction. We introduce held-out test sets as a benchmark for human-move prediction beyond familiar openings.
- **Key innovations**:
  - Uses Chess960 (randomized back ranks) to test whether human-move models that predict standard chess better actually transfer better: Maia-3 predicts Chess960 moves markedly worse, with 1.6-1.9x higher perplexity, and larger models predict standard chess better but Chess960 worse.
  - The reversal is concentrated in the first 10 plies, which standard evaluations exclude; despite poorer zero-shot transfer, larger models adapt better, with the largest model fine-tuned on 256 Chess960 games beating the smallest fine-tuned on 65,536.
  - Introduces held-out test sets as a benchmark for human-move prediction beyond familiar openings; improvements extend to new players and unseen starting positions with little loss in standard chess prediction (author-reported).

### 23. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

- **arXiv**: [2612.07628](https://arxiv.org/abs/2612.07628) . [PDF](https://arxiv.org/pdf/2612.07628)
- **Date**: 2026-12-04
- **Authors**: Minhyuk Hwang; Joonghyuk Shin; Jaesik Park
- **Institution/Company**: Seoul National University
- **Categories**: cs.CV, cs.CL, cs.LG . **Comment**: 33 pages. Project page: https://sisyphm.com/pokeworld-page/
- **Abstract**: Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program state, testing input effects, persistence and history-dependent events, including whether the model recalls the Pokémon chosen at the start (the partner) and starts story events consistent with past gameplay. Using this benchmark, we find that standard training fails on long-context game logic and propose PokéWorld, a three-stage training recipe: (1) pretraining on short clips, (2) stateful training and (3) paired rollout training. Stateful training carries the model's state through whole playthroughs to train recall of past facts, and paired rollout training teaches their use in story events by letting it continue from its own frames after two histories that require different outcomes. In closed-loop tests initialized from recorded history, our recipe improves partner recall from 31% to 91% and the history score from 1% to 86%, compared with standard training of the same backbone on the same data and training ticks. We also provide extensive analyses, probing how game logic evolves inside the model.
- **Key innovations**:
  - Studies whether video world models stay consistent with distant history over hours of play in Pokémon Emerald, where choices made minutes to hours earlier determine what appears on screen or whether a story event occurs; builds PokéLogic, a benchmark annotated with program state that tests input effects, persistence and history-dependent events (partner recall, story events).
  - Finds standard training fails on long-context game logic, and proposes a three-stage recipe: short-clip pretraining, stateful training that carries the model state through whole playthroughs to learn recall of past facts, and paired rollout training that teaches their use by continuing from the model's own frames after two histories requiring different outcomes.
  - In closed-loop tests initialized from recorded history, improves partner recall from 31% to 91% and the history score from 1% to 86% versus standard training of the same backbone on the same data and training ticks; includes analyses of how game logic evolves inside the model (author-reported).

### 24. FrugalCube: Compute-Efficient Learned Search from the Rubik's Cube to CNOT Synthesis

- **arXiv**: [2612.07292](https://arxiv.org/abs/2612.07292) . [PDF](https://arxiv.org/pdf/2612.07292)
- **Date**: 2026-12-04
- **Authors**: Romain Goldenchtein
- **Institution/Company**: Université de Technologie de Troyes
- **Categories**: cs.AI, cs.LG . **Comment**: 21 pages, 8 figures. Code: https://github.com/Kiyogen24/FrugalCube
- **Abstract**: Existing learned solvers for the Rubik's cube often require about ten seconds or more per cube to find optimal solutions for most random scrambles. This work introduces FrugalCube, a compute-efficient deep learning method for solving the Rubik's cube. We demonstrate that a 3.9-million-parameter network trained using self-supervised learning on random scrambles from the goal can guide a wide beam with one network evaluation per expanded state. The beam also stops at an exact table of the states within eight moves of the goal. When tested on the 1000 cubes of the DeepCubeA benchmark, FrugalCube found optimal solutions for 84.1% of the cubes in an average of 0.89 s per cube on one GPU, and for 92.5% in 4.5 s. On 200 of these cubes, FrugalCube found more optimal solutions than the state-of-the-art method CayleyPy, whose released network was run on the same GPU (84.5 against 77.5%), in about one eighteenth of the time. Using the same method, FrugalCube synthesized circuits with fewer CNOT gates than IBM's reinforcement-learning models and AlphaCNOT at comparable runtimes, starting at about one third of a second per circuit on a single CPU core. Furthermore, we analyze performance by exact distance to the goal, which suggests why increasing beam width helps more than increasing model size or training time.
- **Key innovations**:
  - A 3.9M-parameter network, trained self-supervised in 100 minutes on random scrambles without exact-distance labels, guides a wide beam with one network evaluation per expanded state, explores the cube and its inverse together, and stops at an exact table of states within eight moves of the goal.
  - On the 1000-cube DeepCubeA benchmark finds optimal solutions for 84.1% of cubes in 0.89 s/cube on one GPU (92.5% in 4.5 s); on 200 cubes it beats CayleyPy's released network on optimal rate (84.5% vs 77.5%) in about one eighteenth of the time.
  - The same method synthesizes CNOT circuits with fewer gates than IBM's RL models and AlphaCNOT at comparable runtimes, from about one third of a second per circuit on a single CPU core; analysis by exact distance to the goal suggests why increasing beam width helps more than model size or training time (author-reported).

### 25. The Competitive Knapsack Game

- **arXiv**: [2612.07629](https://arxiv.org/abs/2612.07629) . [PDF](https://arxiv.org/pdf/2612.07629)
- **Date**: 2026-12-04
- **Authors**: Ulrich Pferschy; Rosario Scatamacchia
- **Institution/Company**: University of Graz; Politecnico di Torino
- **Categories**: cs.GT, cs.CC, cs.DS, math.OC
- **Abstract**: Competition for a shared resource of limited capacity arises in many allocation problems, where a central mechanism decides which requests are satisfied. We study the Competitive Knapsack Game, a two-player game in which, in every round, each player submits one of its items and a neutral mechanism packs the more efficient one into a common knapsack, while the losing item can be submitted again. We analyze the game from the perspective of one player. If the strategy of the opponent is unknown, no strategy can avoid an arbitrarily bad payoff, whereas against a submission list of the opponent there is a best response in which all submitted items are packed. The bilevel problem in which the opponent chooses its list anticipating this best response is $Σ_2^p$-complete; moreover, pure Nash equilibria in list strategies may not exist, and both the price of anarchy and the price of stability are unbounded. Against an arbitrary but fixed list, computing a best response is strongly NP-hard and inapproximable, and we propose an integer programming formulation for it. Against selective greedy lists, in which a subset of the items is submitted by non-increasing efficiency, a best response is again a selective greedy list and can be computed by a pseudopolynomial dynamic program or by a more concise integer programming model. Computational experiments show that best responses against selective greedy lists are computed within seconds for instances with up to 10000 items, whereas against arbitrary lists the integer programming formulation solves most instances with 1000 items.
- **Key innovations**:
  - Formulates the Competitive Knapsack Game: in each round two players submit one item and a neutral mechanism packs the more efficient one into a shared knapsack, while the losing item can be resubmitted.
  - Against an unknown opponent strategy no strategy avoids arbitrarily bad payoff, whereas against a submission list there is a best response that packs all submitted items; the bilevel problem where the opponent anticipates this response is Sigma_2^p-complete, pure Nash equilibria in list strategies may not exist, and both price of anarchy and price of stability are unbounded.
  - Best response against an arbitrary fixed list is strongly NP-hard and inapproximable (with an integer-programming formulation), while selective greedy lists admit selective-greedy best responses computable by pseudopolynomial DP or a concise IP; experiments compute them in seconds for 10,000 items and solve most 1,000-item arbitrary-list instances.

### 26. The Complexity of Discrete Colonel Blotto Games

- **arXiv**: [2612.00487](https://arxiv.org/abs/2612.00487) . [PDF](https://arxiv.org/pdf/2612.00487)
- **Date**: 2026-11-30
- **Authors**: Martin Bichler; Abheek Ghosh
- **Institution/Company**: Technical University of Munich
- **Categories**: cs.GT, cs.CC, cs.DS, econ.TH . **Comment**: Working paper, 53 pages, 3 figures
- **Abstract**: In a discrete Colonel Blotto game, players allocate budgets of indivisible troops across $m$ battlefields. On each battlefield, the player who sends the most troops earns her value for it, with ties broken uniformly at random. In the two-player case with common battlefield values, prior work gave a polynomial-time algorithm for computing an exact mixed Nash equilibrium. In the multiplayer case with player-specific values, later work established PPAD-hardness at inverse-polynomial accuracy. It remained open whether hardness already holds (i) for two players with player-specific values or (ii) for more than two players with common values. We prove that computing an $m^{-γ}$-Nash equilibrium is PPAD-complete in both cases for every fixed rational $γ>0$. In the two-player case, hardness holds even with equal budgets. With common values, three players with unequal budgets suffice. We give a deterministic polynomial-time approximation scheme for well-supported Nash equilibrium whenever the number of players is fixed or the battlefield values are common. Combining these bounds with further results, we classify the complexity of computing an $\varepsilon$-Nash equilibrium for all combinations of four parameters: the number of players (two, any larger constant, or unrestricted), battlefield values (common or player-specific), budgets (equal or allowed to differ), and the error $\varepsilon$ (constant, inverse-polynomial, or inverse-exponential).
- **Key innovations**:
  - Resolves two open hardness questions for discrete Colonel Blotto: computing an m^-gamma-Nash equilibrium is PPAD-complete for two players with player-specific values (even equal budgets) and for three players with common values and unequal budgets.
  - Gives a deterministic PTAS for well-supported Nash equilibrium when the number of players is fixed or battlefield values are common; with many players, PCP-for-PPAD yields PPAD-completeness of epsilon_0-Nash even when every player has three troops.
  - Classifies the complexity of computing an epsilon-Nash equilibrium across all combinations of four parameters: number of players (two, larger constant, unrestricted), battlefield values (common vs player-specific), budgets (equal vs differing) and error (constant, inverse-polynomial, inverse-exponential).
