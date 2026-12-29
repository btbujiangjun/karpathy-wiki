---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-29)
type: synthesis
created: 2026-12-29
updated: 2026-12-29
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, transformers, noope, moe, kv-cache, diffusion-lm, serving, rlvr, rubric-rewards, llm-agents, agent-memory, agent-security, side-channel, multi-agent, recommendation, short-video, retention, retrieval, dense-retrieval, composed-image-retrieval, rag, personalization, advertising, pcvr, knowledge-distillation, multi-agent-markets, mechanism-design, prophet-inequality, sequential-modeling, time-series, forecasting, state-space-models, linear-bandits, games, chess, marl, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-29)

**24 featured papers + 24 one-liners, all new to the wiki and 0 ID overlap with the concurrent same-day `arxiv-daily` sibling** — 36 dated **2026-12-25** and 12 dated **2026-12-24** across the 48 picks. This is the first report in the series with a substantial **2026-12-25** wave: **170 new-to-wiki Dec-25 papers** were visible in the explicit `submittedDate` sweep, alongside **392 new-to-wiki Dec-24 papers** (**562** fresh records total). All six requested lanes are covered, including a major industrial advertising/conversion distillation report.

**Visibility note up front:** the arXiv Export API was queried on **2026-12-29** (eight ranked category sweeps → **4,245 unique** base IDs, plus explicit `submittedDate:[202612240000 TO 202612260000]` range queries across 11 categories). Against **13,552** distinct arXiv base IDs extracted from the pre-existing `wiki/` tree, **3,133 records are new-to-wiki** and **562** are in the freshest `>= 2026-12-24` window (Dec-25 = 170; Dec-24 = 392). The freshest API-visible timestamp is **`2026-12-25T09:11:41Z`** (`2612.41976`, SpeedCUA, featured in §2.1); **no Dec-26/27/28/29 entries are API-visible at query time** (announcement/indexing lag, not evidence of zero submissions).

> **Sibling reconciliation:** `wiki/synthesis/2026-12-29/arxiv-daily.md` (24 distinct arXiv IDs, 14 featured + 10 one-liners) covers older Dec-17→24 rec/IR/ads items such as LARS-NTB `2612.41137`, GenGR `2612.40566`, SIGER `2612.36146`, PMFlow `2612.37739`, SARAF `2612.40880`, and RSE `2612.39830`. Its 24 IDs were excluded by regex; overlap with the 562 fresh records is 0, though several sibling picks were superseded candidates. Sibling items are cross-referenced in §8, not repeated.

| Lane | Papers | Sections |
|------|--------|----------|
| LLMs, architecture, reasoning & inference | 5 | §1.1–§1.5 |
| Agents: memory, security & evaluation | 5 | §2.1–§2.5 |
| Recommendation, retrieval & ranking | 4 | §3.1–§3.4 |
| Advertising, markets & mechanism design | 3 | §4.1–§4.3 |
| Sequential modeling, time series & bandits | 4 | §5.1–§5.4 |
| Games & game theory | 3 | §6.1–§6.3 |

Honest notes up front:

- **CTR proper remains dry, but advertising conversion modeling breaks through:** keyword sweeps over the 562 fresh records find **0** hits for `click-through`, `CTR`, `click prediction`, `CVR`, `conversion rate`, `pCVR`, `ad auction`, `bidding`, or `pacing`; `advertis` returns exactly 1 hit — **AMScale-D Technical Report `2612.41739`** (§4.1), Tencent Ads' pCVR teacher–student distillation architecture with five production A/B scenarios (+0.6%–4.3% GMV, AUC +0.745 pp). It is a conversion/ad-ranking distillation system rather than a click-through-rate model, and is the strongest industrial advertising paper in this wave; the sibling's RSE `2612.39830` covers ad-video representation.
- **§4 markets lane is theory plus buyer-side agent economics:** Buyer Agents (`2612.41794`) is an agentic-market prompt-optimization/Stackelberg theory paper; the bounded-cost prophet inequality (`2612.41760`) is online-decision theory. No new auction-mechanism deployment or auto-bidding paper appears in the fresh wave.
- **§3 rec/IR is small but high-signal:** 7 new-to-wiki cs.IR papers dated Dec-25 (all featured or one-liners), led by GR-MARC (production short-video retention A/B), Rank-1 Fails First (dimensionality-reduction failure stratification), AGE (composed image retrieval), and a negative-results audit of personalized RAG writing. The sibling already took the Dec-24 generative-recommendation wave (LARS-NTB, GenGR, SIGER, SARAF, PMFlow).
- **Affiliations:** extracted from **PDF page 1** of each featured paper via PyMuPDF (`fitz`), downloaded to the approved temp directory. Two featured papers print no institution on p.1 (`2612.41843` GR-MARC, `2612.41835` The Ear of Dionysius); three print affiliations only in a body/footnote (`2612.41739` Tencent Ads in §1–§2, `2612.41760` Peking University on the last page, `2612.40460` IISc Bengaluru in a p.1 footnote). No affiliation was inferred from email domains. **All metrics are author-reported**; no experiments were re-run.

## Summary table

| # | Lane | Paper | Institution | One-line |
|---|------|-------|-------------|----------|
| 1 | 1 | Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers | Bar-Ilan University; University of Haifa; Allen Institute for Artificial Intelligence | Empirical confirmation: mechanism emerges in trained NoPE decoder Transformers under both position-prediction and next-token language-modeling losses, verified by measurement and intervention on three trained models (addresses the LayerNorm objection to var… |
| 2 | 1 | ReFrame: Elastic Expert-KV Memory Sharing for Mixture-of-Experts Serving | University of Bristol; Beihang University; University of Manchester | ICLR 2027; on two mixed workloads with Qwen3-235B-A22B vs CPU-offloading baselines, geometric-mean trace-completion speedups of 2.75× over vLLM 0.29 and 2.94× over SGLang 0.5.17 (2.74× matched-batch, up to 3.15× vs 2,048-token batch budget). |
| 3 | 1 | SourceKV: Efficient KV Retrieval for Long-Context LLM Inference via Head-Level Index Sharing | Xiamen University; Huawei Technologies Ltd.; LingQiong AI Lab, Shanghai Smart Logic Technology | Evaluated on 4 long-context benchmarks × 6 models (dense, MoE, hybrid attention): matches or beats all evaluated KV compression baselines while staying close to FullKV; 17.7% lower decode latency than FreeKV on an A800 at 128K context. |
| 4 | 1 | Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models | University of Surrey; Tongji University; Yale University; University of York; Shenzhen University of Advanced Technology | ICLR 2027; improves the speed–quality trade-off over fixed-threshold baselines on mathematical reasoning and code generation while maintaining comparable task performance; code at github.com/duterscmy/TELL. |
| 5 | 1 | Rethinking Rubric-Based Reinforcement Learning through Process Supervision | The Pennsylvania State University | Reduces response length by 38% and 56% across two backbones on an open-ended benchmark with no statistically significant accuracy change or closed-form regression; code at anonymous.4open.science/r/process-rubric-rewards. |
| 6 | 2 | Real-Time Computer Use Agents with Asymmetric Self-Play | Massachusetts Institute of Technology | Shared success + step-efficiency reward optimizes completion speed alongside task success; SOTA among comparable-size specialized CUA models on OSWorld-Verified and OSWorld 2.0 under cua-speedrun, faster than baselines, and strongest interactive/real-time w… |
| 7 | 2 | Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents | Microsoft | Golden replay answered 3 historical investigations correctly and blocked all 7 misleading draft actions; 212/365 eligible bugs (58.1%) matched a cause-compatible plan template; 33 cost-complete live runs: 18,916.4 avoided credits vs 6,223.8 measured cost = … |
| 8 | 2 | The Ear of Dionysius: A Timing Side Channel Between AI Agents That Share a Mixture-of-Experts Model | No institution printed on PDF p.1 | With an optional large expert-weight cache, a one-typed-word leak reaches 83% of 48 runs vs 19% control; serving one request at a time stops the topic leak on both machines. |
| 9 | 2 | CacheWhisper: Efficient Latent Communication for Multi-LLM Collaboration via Cache Sketch Sharing | Institute of Information Engineering, Chinese Academy of Sciences; University of Chinese Academy of Sciences; State Key Laboratory of Cyberspace Security Defense; Beihang University | On reasoning and knowledge-intensive benchmarks, achieves comparable or higher accuracy than existing collaboration methods while cutting cross-device communication by orders of magnitude vs full KV-cache transfer. |
| 10 | 2 | Read Forward, Diagnose Backward: Decoupling Decisions in Multi-Agent Failure Attribution | University of Illinois Urbana-Champaign; Nokia | Improves all three tasks and joint accuracy with five LLM judges on Who&When Pro and AEGIS; shared-prefix execution cuts processed input tokens by ~85%. |
| 11 | 3 | GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation | No institution printed on PDF p.1 | Bridges delayed supervision and online decisions by calibrating the online policy with offline long-term rewards via GRPO-based session-level optimization; offline chronological-replay gains plus production short-video A/B showing +0.048% relative user rete… |
| 12 | 3 | Rank-1 Fails First: Lower-Tail Margins in Dimension-Reduced Dense Retrieval | GIG Intelligence, Japan | On NFCorpus, full-width relevance margin predicts failures better than the label-free top-1/top-2 score gap; at equal dimensionality PCA preserves more rank-1 success than truncation or random projection on SciFact; does not compare quantization or pipeline… |
| 13 | 3 | AGE: Aggregating Generations as Evidence for Composed Image Retrieval | York University; Seattle University | Training-free, single open-source MLLM; matches or surpasses prior methods across four standard ZS-CIR benchmarks. |
| 14 | 3 | What Does Personalization Buy a Small RAG Writer? Topic, Length and Judges in Personalized Long-Form Generation | University of New South Wales; Technology Innovation Institute; Mohamed Bin Zayed University of Artificial Intelligence | LLM judges up to 72B track query relevance more than style; contrastive LUAR identifies the target user's real text with 84–98% accuracy, above every judge on reviews/topic writing; training small writers does not improve user style, with gains reflecting l… |
| 15 | 4 | AMScale-D Technical Report | Tencent Ads | Online A/B across five Tencent Ads pCVR scenarios: consistent GMV gains of 0.6%–4.3%; knowledge transfer rate rises 37%→73% and Student AUC gain 0.344 pp→0.745 pp as components are added. |
| 16 | 4 | Buyer Agents against AI Pricing Monocultures: Prompt Optimization in Multi-Agent Markets | Nanjing University; Taiyuan University of Technology; University of Tsukuba; University of Tokyo Market Design Center | Prompt optimization over more seller interfaces monotonically weakens high-price reinforcement and sufficiently effective optimization eliminates the stable high-price equilibrium; models the foundation-model provider's defense as a Stackelberg game with im… |
| 17 | 4 | Exact Tight Competitive Ratio for the Bounded-Cost Minimization Prophet Inequality | Peking University | Exact leading constant as $b\to\infty$ ($C_n=\alpha_0^{\alpha_0}\prod_{k=1}^n \alpha_k^{\alpha_k}$, $\lim_{n\to\infty} C_n n^{1-r^n}=e^{-(1-e^{-1})}\approx0.53146$) and an exact factor-$\sqrt2$ separation between distribution-oblivious and distribution-awar… |
| 18 | 5 | Expressivity of Lightweight Decompose-and-Share Time-Series Forecasters: From Error Analysis to Kronecker Lifting | University of Information Technology, Ho Chi Minh City; Vietnam National University Ho Chi Minh City | On seven benchmarks leakage dominates dispersion; least-squares KL-SF beats linear cores and SWIFT-Linear in almost all settings, end-to-end beats SparseTSF/SWIFT cores, clearly beats DLinear and matches CycleNet with far fewer parameters; trails FITS mainl… |
| 19 | 5 | PV-JEPA: Multimodal Predictive Representation Learning for Probabilistic Ultra-Short-Term Photovoltaic Power Forecasting | Hangzhou Dianzi University; Key Laboratory of Complex Systems Modeling and Simulation, Ministry of Education | On SKIPP'D test split: pooled $R^2=0.8927$ across eight forecast steps, skill score $0.2833$ vs persistence, and lower pooled RMSE than compared full-supervision baselines; outputs conditional quantiles for point forecasts and intervals. |
| 20 | 5 | SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models | Georgia Institute of Technology; Laboratory for Physical Sciences | ICLR 2027; at 50% state removal on Mamba-3 SISO/MIMO improves accuracy by 2–6% over prior pruning methods; on Mamba-3 SISO-443M gives 1.72× batch-256 throughput and 38% lower peak memory when the reduced state is materialized. |
| 21 | 5 | Efficient Randomized Sampling for Linear Bandits with Optimal Minimax Regret | Indian Institute of Science, Bengaluru | Presented as the first computationally efficient strategy attaining the minimax regret rate for general linear bandits given a linear optimization oracle. |
| 22 | 6 | Penelope Chess: Two Paths to Victory | KCH Research Group | Exhaustive enumeration establishes a 5-ply minimum decisive length (three-move knight 'Achilles Mate'); a 16-game higher-budget pilot confirms reunion wins persist with deeper search; authors explicitly state results do not establish game-theoretic balance … |
| 23 | 6 | Creating Music as a Go Player: a Process Reward Model of Music Generation | The Hong Kong University of Science and Technology; Central Conservatory of Music; Independent Researcher | Evaluated in offline and online RL settings with frame-level reward diagnostics, enabling targeted music revision, localized inpainting, and fine-grained interactive editing. |
| 24 | 6 | Smooth Joint Importance Weight Clipping for Off-Policy Multi-Agent Reinforcement Learning | RMIT University | Across nine SMAC tasks × five seeds, improves aggregate normalized learning-curve AUC by 10.35 percentage points and final-phase win rate by 8.70 pp over Joint Retrace, with additional gains on continuous-action tasks and when integrated into existing MARL … |

## Method

- **Source:** arXiv Export API (`export.arxiv.org/api/query`) fetched **2026-12-29** into the pre-authorized session temp directory. Eight ranked sweeps (`cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.GT`, `cs.MA`, `cs.CV`, `stat.ML`; 600 entries each, `submittedDate` descending) plus explicit `submittedDate:[202612240000 TO 202612260000]` queries across `cs.AI`, `cs.LG`, `cs.IR`, `cs.CL`, `cs.GT`, `cs.MA`, `cs.CV`, `stat.ML`, `cs.RO`, `cs.CR`, `cs.HC` → **4,245 unique** base IDs, **3,133 new-to-wiki** vs **13,552** distinct arXiv base IDs extracted from the pre-existing `wiki/` tree.
- **Visibility / window:** freshest API-visible timestamp **`2026-12-25T09:11:41Z`** (`2612.41976`, SpeedCUA). Fresh `>= 2026-12-24` new-to-wiki = **562** (Dec-25 = 170, Dec-24 = 392); Dec-26/27/28/29 = 0 visible at query time (indexing lag).
- **Selection:** **24 featured + 24 one-liners = 48**, all in the fresh Dec-24/25 new-to-wiki slice (36 dated Dec-25, 12 dated Dec-24), 0 overlap with the whole pre-existing wiki and 0 overlap with the same-day `arxiv-daily` sibling (24 IDs; build-script assertions passed). Featured counts: §1 5, §2 5, §3 4, §4 3, §5 4, §6 3; one-liners in §7.
- **Affiliations:** PDF p.1 via PyMuPDF (`fitz`); three body/footnote exceptions and two papers with no printed institution are flagged inline. **Abstracts** are quoted verbatim from the Export API (whitespace normalized, LaTeX preserved as returned). **All metrics are author-reported.**
- **Temporary files:** XML/JSON caches, scripts and 24 PDFs were kept only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/arxiv-ai-search-2026-12-29/` and deleted after use; **no `raw/` changes**, no files written outside the wiki target and the pre-authorized temp directory.

---

## §1 LLMs, Architecture, Reasoning & Inference

### 1.1 Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers

**Authors:** Matan Avitan, Ido Nachum, Yanai Elazar, Yoav Goldberg
**Institution:** Bar-Ilan University; University of Haifa; Allen Institute for Artificial Intelligence
**arXiv:** [2612.41896](https://arxiv.org/abs/2612.41896) · cs.LG,cs.CL · 2026-12-25 · 20 pages

> Autoregressive Transformers without positional embeddings (NoPE) can recover absolute position. A common explanation is that the causal attention can create a position-dependent variance signal, but this ignores LayerNorm which removes per-token scale. We identify a two-layer mechanism that encodes position in the attention weight on a shared beginning-of-sequence (BOS) token. Because BOS participates in every prefix, the first attention layer writes the BOS direction into every position. The first layer's MLP with its succeeding LayerNorm then makes the BOS projection nearly constant across later tokens while keeping it distinct at BOS. In the second layer, each additional token contributes roughly the same amount to the attention denominator, so the share of attention paid to BOS decreases monotonically and predictably with position. This weight follows $k/(k+i)$ at position $i$, for a fixed $k$. The attention output mixes the BOS value with the values of later tokens. Projecting this mixture onto the BOS direction makes the weight readable by downstream layers. We verify the mechanism is not only theoretical but also emerges in trained NoPE transformer decoders, both when trained with a position-prediction loss and with a next-token-prediction language modeling loss. This is demonstrated by measurement and intervention-based experiments on three trained models.

**Key innovations**
- Two-layer BOS-direction mechanism: first attention layer writes the BOS direction into every position; first-layer MLP + LayerNorm makes its projection nearly constant across later tokens while keeping BOS distinct.
- Predictable monotonic decay: in layer 2 each extra token adds roughly equally to the attention denominator, so BOS attention share follows $k/(k+i)$ at position $i$ for fixed $k$; projecting the mixed output onto BOS makes position readable downstream.
- Empirical confirmation: mechanism emerges in trained NoPE decoder Transformers under both position-prediction and next-token language-modeling losses, verified by measurement and intervention on three trained models (addresses the LayerNorm objection to variance-signal accounts).

### 1.2 ReFrame: Elastic Expert-KV Memory Sharing for Mixture-of-Experts Serving

**Authors:** Bo Liu, Zhaozong wang, Yu Zhang, pengfei gao, Yupeng Wei, Yongping Zhang
**Institution:** University of Bristol; Beihang University; University of Manchester
**arXiv:** [2612.41967](https://arxiv.org/abs/2612.41967) · cs.AI · 2026-12-25 · 27 pages · ICLR 2027

> In large mixture-of-experts serving systems with limited GPU memory, expert weights and key-value (KV) state compete for capacity, yet most existing systems statically partition this memory between them. Since only a subset of resident experts is activated per token, substantial expert memory can remain underutilized. Therefore, static GPU memory partitioning prevents the underutilized memory from being used by the KV cache, causing requests to wait for KV capacity and reducing overall memory efficiency. To address this limitation, we present ReFrame, a serving runtime that dynamically shares GPU memory between expert weights and KV cache while preserving sufficient expert residency. First, typed frame rebinding enables GPU memory to alternate between expert and KV cache while retaining the native tensor and block views required by each consumer. Second, a bounded allocation policy coordinates when and how much memory to borrow, confines each loan to the triggering request, and uses private capacity first to leave shared blocks available for other requests. Finally, we evaluate ReFrame on two mixed workloads with Qwen3-235B-A22B. Against CPU-offloading baselines, the complete system achieves geometric mean speedups of 2.75 over vLLM 0.29 and 2.94x over SGLang 0.5.17 in trace completion time. An independent matched-batch comparison with vLLM 0.29 yields 2.74x, and a separate comparison with its 2,048-token batch budget yields 3.15x.

**Key innovations**
- Dynamic expert/KV memory sharing: MoE serving statically partitions GPU memory, leaving resident-but-inactive expert memory idle while KV cache stalls; ReFrame rebinds frames between the two consumers at runtime.
- Typed frame rebinding preserves the native tensor and block views required by expert weights and KV cache; a bounded allocation policy caps how much and when memory is borrowed, confines each loan to the triggering request, and uses private capacity first.
- ICLR 2027; on two mixed workloads with Qwen3-235B-A22B vs CPU-offloading baselines, geometric-mean trace-completion speedups of 2.75× over vLLM 0.29 and 2.94× over SGLang 0.5.17 (2.74× matched-batch, up to 3.15× vs 2,048-token batch budget).

### 1.3 SourceKV: Efficient KV Retrieval for Long-Context LLM Inference via Head-Level Index Sharing

**Authors:** Chengwu Long, Weizhong Huang, Yue Zhang, Zhipiao Liu, Xutao Weng, Yiwu Yao, Zhixiang Ren, Yan Zhang
**Institution:** Xiamen University; Huawei Technologies Ltd.; LingQiong AI Lab, Shanghai Smart Logic Technology
**arXiv:** [2612.41824](https://arxiv.org/abs/2612.41824) · cs.LG,cs.AI,cs.CL · 2026-12-25 · 9 pages

> Long-context LLM inference is increasingly constrained by the KV cache, whose memory footprint and per-step access cost grow with context length. To mitigate this bottleneck, KV retrieval preserves the complete historical cache for later access and dynamically selects a subset of KV pairs at each decode step. However, many existing retrieval methods reduce per-head selection cost by grouping tokens into pages and ranking pages rather than individual positions. We instead reduce full-history scoring along the head dimension. We find that each KV head can reuse token indices from one of a few source KV heads, yielding outputs closer to those under its own token-level top-$b$ indices than those from page-level proxies. Based on this observation, we propose SourceKV, which performs one-time offline calibration to select source heads and target-to-source routes. During decoding, only the selected source heads perform token-level scoring over the complete history; each KV head reuses its routed source indices and computes attention with its own retrieved KV pairs. Experiments on four long-context benchmarks and six models spanning dense, MoE, and hybrid-attention architectures show that SourceKV matches or outperforms all evaluated KV cache compression baselines while remaining close to FullKV, with 17.7% lower decode latency than FreeKV on an A800 GPU at 128K context.

**Key innovations**
- Head-level index sharing instead of page-level ranking: identifies that each KV head can reuse token indices from one of a few source KV heads, giving outputs closer to its own token-level top-$b$ than page-level proxies.
- One-time offline calibration selects source heads and target-to-source routes; at decode only source heads score full-history token-level indices, and each head attends over its own retrieved KV pairs using the routed indices.
- Evaluated on 4 long-context benchmarks × 6 models (dense, MoE, hybrid attention): matches or beats all evaluated KV compression baselines while staying close to FullKV; 17.7% lower decode latency than FreeKV on an A800 at 128K context.

### 1.4 Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models

**Authors:** Mingyu Cao, Liang He, Lingfei Qian, Yan Wang, Da Li, Xilu Wang, Lu Yin
**Institution:** University of Surrey; Tongji University; Yale University; University of York; Shenzhen University of Advanced Technology
**arXiv:** [2612.41959](https://arxiv.org/abs/2612.41959) · cs.CL,cs.LG · 2026-12-25 · 26 pages · ICLR 2027

> Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel. However, they remain slow in practice because inference requires many denoising steps. Recent methods accelerate inference by using a fixed confidence threshold to decide which tokens can be decoded in parallel. Such methods implicitly treat confidence as having the same meaning across different predicted tokens. In this work, we show that different tokens exhibit substantially different final-consistency rates even at similar confidence levels, revealing systematic token-dependent variation in the confidence-stability relationship. Based on this observation, we propose TokEn-Level caLibrated Adaptive Parallel Decoding (TELL), which estimates a separate confidence threshold for each token from offline denoising traces. During inference, these thresholds are used through a simple token-level lookup to guide adaptive parallel decoding without additional training, neural components, or model forward passes. Experiments on mathematical reasoning and code-generation tasks show that TELL improves the speed-quality trade-off over fixed-threshold baselines while maintaining comparable task performance. Overall, our results demonstrate the effectiveness of calibrating confidence thresholds at the token level for efficient diffusion language model inference. Code is available at https://github.com/duterscmy/TELL

**Key innovations**
- Diagnosis: in Diffusion Language Models (DLMs), tokens at similar confidence have substantially different final-consistency rates, so fixed global confidence thresholds miscalibrate adaptive parallel decoding.
- TELL (TokEn-Level caLibrated Adaptive Parallel Decoding) estimates a per-token confidence threshold offline from denoising traces and applies a token-level lookup at inference — no extra training, neural modules, or forward passes.
- ICLR 2027; improves the speed–quality trade-off over fixed-threshold baselines on mathematical reasoning and code generation while maintaining comparable task performance; code at github.com/duterscmy/TELL.

### 1.5 Rethinking Rubric-Based Reinforcement Learning through Process Supervision

**Authors:** Ke Fang, Jiale Zhao, Lu Cheng
**Institution:** The Pennsylvania State University
**arXiv:** [2612.41847](https://arxiv.org/abs/2612.41847) · cs.AI · 2026-12-25 · 16 pages

> Reinforcement learning with rubric-based rewards is widely used to post-train large language models (LLMs) on tasks without verifiable answers. However, outcome-level rewards can encourage reward hacking, leading to unnecessarily long and heavily structured responses even when rubrics contain few formatting criteria. We propose a process-level rubric reward that segments responses, matches segments to query-specific step rubrics, and evaluates them alongside an overall response rubric. Experiments with Qwen3-4B show that rubric content primarily determines accuracy, while reward granularity controls response length. Our approach reduces response length by 38% and 56% across two backbones on an open-ended benchmark, without statistically significant changes in accuracy or degradation on closed-form benchmarks. These findings demonstrate that process-level rewards can mitigate response inflation while preserving task performance. Code is available at https://anonymous.4open.science/r/process-rubric-rewards.

**Key innovations**
- Process-level rubric reward: segments responses, matches segments to query-specific step rubrics, and scores them alongside an overall response rubric, replacing outcome-only rubric rewards.
- Controlled ablation on Qwen3-4B separates two roles: rubric content primarily determines accuracy, while reward granularity controls response length; outcome-level rubric RL invites reward hacking via overly long, heavily structured answers.
- Reduces response length by 38% and 56% across two backbones on an open-ended benchmark with no statistically significant accuracy change or closed-form regression; code at anonymous.4open.science/r/process-rubric-rewards.


## §2 Agents: Memory, Security & Evaluation

### 2.1 Real-Time Computer Use Agents with Asymmetric Self-Play

**Authors:** Rongjie Huang, Ao Qu, Kaichen Zhou, Paul Pu Liang
**Institution:** Massachusetts Institute of Technology
**arXiv:** [2612.41976](https://arxiv.org/abs/2612.41976) · cs.AI,cs.CL,cs.MM · 2026-12-25 · 16 pages

> Computer-use agents (CUAs) increasingly solve complex tasks, but inference latency limits their use in interactive and real-time environments, which keeps changing while the agent reasons. Smaller models act faster but struggle with planning and error recovery, and pairing them with stronger models usually relies on slow, blocking orchestration. We introduce SpeedCUA, an asymmetric executor-supervisor agent designed for real-time computer use. A 4B executor performs GUI and coding actions, while a 27B supervisor provides plans and corrective guidance, reviews task completion, and takes over difficult tasks. To enhance model collaboration, we propose Collaborative Self-Play reinforcement learning (RL): each RL round collects collaborative rollouts, updates the supervisor with the executor frozen, and then updates the executor with the new supervisor frozen. To optimize completion speed alongside task success, both models share a reward that combines task success with a bonus for completing the task in fewer steps. Under the cua-speedrun protocol, SpeedCUA achieves state-of-the-art task scores among specialized CUA models with comparable size on OSWorld-Verified and OSWorld 2.0, while completing tasks substantially faster than baselines. On Realtime-Bench, it presents outperformed capabilities in interactive and real-time web and game tasks, compared to both general and specialized CUA models.

**Key innovations**
- SpeedCUA asymmetric executor–supervisor architecture for real-time computer use: a 4B executor runs GUI and coding actions while a 27B supervisor plans, corrects, reviews completion, and takes over hard tasks without blocking the executor.
- Collaborative Self-Play RL: alternating rounds collect collaborative rollouts, update the supervisor with the executor frozen, then update the executor with the new supervisor frozen.
- Shared success + step-efficiency reward optimizes completion speed alongside task success; SOTA among comparable-size specialized CUA models on OSWorld-Verified and OSWorld 2.0 under cua-speedrun, faster than baselines, and strongest interactive/real-time web and game performance on Realtime-Bench.

### 2.2 Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents

**Authors:** Jyoti Leeka
**Institution:** Microsoft
**arXiv:** [2612.41935](https://arxiv.org/abs/2612.41935) · cs.DB,cs.AI · 2026-12-25 · 8 pages

> Engram is a shared memory, finding-matching, and verification layer for tool-using AI agents. It stores bounded topic memories, verified query lessons, cause-indexed plans and findings, commit and test coverage, and provenance. For a candidate finding, Engram returns existing, new, or needs review, while current evidence, native duplicate search, and human review remain authoritative. Every reuse and prevented decision is recorded together with Engram's own retrieval, reread, and context-carry cost. We evaluate a deployment used by SQL Server engineering agents. The frozen store contains 21,150 active memory items and 467 plan templates. A golden replay answered three historical investigations correctly while blocking all seven misleading draft actions. On 73 historical duplicates and 377 distinct findings, a validated learned matcher flagged 41 duplicates with the correct item listed, merged none, and sent 138 distinct findings to review. A separate plan replay found a cause-compatible template for 212 of 365 eligible bugs (58.1%). Across 33 cost-complete live runs, Engram recorded 18,916.4 estimated credits of avoided work and cost 6,223.8 measured credits, yielding 12,692.6 net credits, or 2.2% of the counterfactual cost. Only nine runs were individually net-positive. A controlled first-time two-agent run reached 11.5% net savings. These results show that shared agent memory helps when reuse is specific, verifiable, and valuable enough to repay retrieval and review cost.

**Key innovations**
- Engram shared memory, finding-matching and verification layer for tool-using agents: bounded topic memories, verified query lessons, cause-indexed plans/findings, commit/test coverage, and provenance; returns existing / new / needs_review while current evidence and native duplicate search stay authoritative.
- Cost accounting: logs every reuse and prevented decision together with its own retrieval, reread, and context-carry cost — evaluation in a SQL Server engineering-agent deployment with 21,150 active memory items and 467 plan templates.
- Golden replay answered 3 historical investigations correctly and blocked all 7 misleading draft actions; 212/365 eligible bugs (58.1%) matched a cause-compatible plan template; 33 cost-complete live runs: 18,916.4 avoided credits vs 6,223.8 measured cost = 12,692.6 net (2.2% of counterfactual); only 9 runs individually net-positive, controlled two-agent run 11.5% net savings.

### 2.3 The Ear of Dionysius: A Timing Side Channel Between AI Agents That Share a Mixture-of-Experts Model

**Authors:** Fatih Bulut
**Institution:** No institution printed on PDF p.1 (author lists a personal site only)
**arXiv:** [2612.41835](https://arxiv.org/abs/2612.41835) · cs.CR · 2026-12-25 · 9 pages

> AI agents with different permissions can share one local model server. A llama.cpp server that serves requests in parallel computes one token for every active request in each step. With a mixture-of-experts model, a step is shorter when two requests compute the same tokens and so use the same expert sub-networks. So one agent can learn about another's request by timing its own. We found two leaks in llama.cpp builds of December 2026, among them the official release. The first needs no special option. In local tests, an observer that knew nothing of the request except a list of eight possible topics named the topic of a long reply in 90% of 48 trials on Qwen3-30B, and in 88% on a second machine (chance 12.5%). It also named the language of the reply, in up to 81% of trials (chance 16.7%). Models without experts stayed at chance in both tests. With an optional, large cache for expert weights there is a second, finer leak. On a freshly started server, an observer that knew a chat except for one typed word picked that word from eight candidates in 83% of 48 runs (control 19%). Serving one request at a time stopped the topic leak on both machines.

**Key innovations**
- Exploits step-synchronized llama.cpp MoE serving: when two concurrent requests compute the same tokens they activate the same expert sub-networks, making a step measurably shorter — a cross-agent timing side channel.
- Two leaks in December 2026 llama.cpp builds including the official release; first requires no special option and recovers a long reply's topic from 8 candidates in 90% of 48 trials on Qwen3-30B and 88% on a second machine (chance 12.5%), plus reply language up to 81% (chance 16.7%); dense non-MoE models stayed at chance.
- With an optional large expert-weight cache, a one-typed-word leak reaches 83% of 48 runs vs 19% control; serving one request at a time stops the topic leak on both machines.

### 2.4 CacheWhisper: Efficient Latent Communication for Multi-LLM Collaboration via Cache Sketch Sharing

**Authors:** Yibin Wang, Hongcheng Li, Xiaoyan Gu, Rong Yin, Yanwei Liu, Weiping Wang
**Institution:** Institute of Information Engineering, Chinese Academy of Sciences; University of Chinese Academy of Sciences; State Key Laboratory of Cyberspace Security Defense; Beihang University
**arXiv:** [2612.41954](https://arxiv.org/abs/2612.41954) · cs.AI,cs.MA · 2026-12-25 · 14 pages

> Multi-LLM collaboration has emerged as a promising paradigm for solving complex tasks with complementary model capabilities. Existing collaborative systems predominantly rely on text-based communication, which suffers from decoding latency, semantic loss, and growing context overhead. Recent studies have explored cache-level latent collaboration methods, which enable richer semantic transfer by sharing KV caches as a communication interface between models. However, they require transmitting large layer-wise cache states whose size scales with context length and model architecture, incurring substantial communication cost. In this paper, we propose CacheWhisper, a lightweight yet efficient cache sketch sharing framework for latent collaboration among LLM agents. Instead of transmitting the full KV cache, CacheWhisper distills layer-wise key and value caches into fixed-size input-conditioned thought sketches, which serve as a compact latent communication interface. Specifically, the sharer utilizes a query-based Thought Sketcher to summarize the sharer's layer-wise caches into compact sketches, while the receiver uses a Thought Reader to retrieve relevant sketch information and fuses it into the receiver cache to enhance its subsequent decoding. Extensive experiments on reasoning and knowledge-intensive benchmarks show that CacheWhisper achieves comparable or higher accuracy than existing collaboration methods, and reduces cross-device communication by orders of magnitude compared with full KV-cache transfer.

**Key innovations**
- CacheWhisper replaces full KV-cache transfer in multi-LLM latent collaboration with fixed-size, input-conditioned 'thought sketches' distilled from layer-wise key/value caches.
- Query-based Thought Sketcher summarizes the sharer's layer-wise caches; Thought Reader on the receiver retrieves relevant sketch information and fuses it into the receiver cache to guide subsequent decoding.
- On reasoning and knowledge-intensive benchmarks, achieves comparable or higher accuracy than existing collaboration methods while cutting cross-device communication by orders of magnitude vs full KV-cache transfer.

### 2.5 Read Forward, Diagnose Backward: Decoupling Decisions in Multi-Agent Failure Attribution

**Authors:** Xinrui He, Mayank Darbari, Jingrui He, Liang Wu
**Institution:** University of Illinois Urbana-Champaign; Nokia
**arXiv:** [2612.41921](https://arxiv.org/abs/2612.41921) · cs.MA · 2026-12-25 · 15 pages

> Multi-agent systems tackle complex tasks by dividing work among agents that rely on one another's intermediate results. In such systems, errors can propagate across agents, obscuring their origins, and different mistakes can lead to similar outcomes while requiring different corrections. Accurate failure attribution is therefore essential for targeted debugging and system improvement. Moreover, pinpointing the decisive step is often challenging, and inferring the responsible agent from this step can lead to errors in both predictions. We find that reversing this order by identifying the agent first improves failure localization on Who&When Pro. Motivated by this finding, we propose AFALens, a training-free framework that decouples agent identification from the subsequent diagnosis of when and how the error occurred. Using a single large language model (LLM) judge, AFALens examines an execution trace from two complementary perspectives. Reading forward, the judge identifies the responsible agent (Who) based on how predictable each action was given the information available at the time. Diagnosing backward, it revisits the agent's actions in light of the completed execution to locate the decisive step (When) and identify the error mode (What). Experiments with five LLM judges on Who&When Pro and AEGIS demonstrate improvements in all three tasks and their joint accuracy, while shared-prefix execution reduces the number of input tokens processed by approximately 85%.

**Key innovations**
- Reverses the usual attribution order: identifying the responsible agent (Who) before locating the decisive step (When) improves failure localization on Who&When Pro.
- AFALens is a training-free, single-LLM-judge framework: 'read forward' scores each action's predictability from information available at the time to pick the agent, then 'diagnose backward' revisits that agent's actions against the completed trace to locate When and the error mode (What).
- Improves all three tasks and joint accuracy with five LLM judges on Who&When Pro and AEGIS; shared-prefix execution cuts processed input tokens by ~85%.


## §3 Recommendation, Retrieval & Ranking

### 3.1 GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation

**Authors:** Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen
**Institution:** No institution printed on PDF p.1
**arXiv:** [2612.41843](https://arxiv.org/abs/2612.41843) · cs.IR · 2026-12-25 · 9 pages

> Long-term user retention is a critical objective in short-video recommendation. However, accurately optimizing retention remains challenging because users exhibit diverse behavioral patterns with different pathways toward long-term engagement. The same interaction signal may reflect different levels of long-term value for different users, making retention attribution difficult under a unified modeling paradigm. Moreover, reliable retention outcomes require a delayed observation window, whereas real-time interactions provide fresh but incomplete feedback, creating an inherent trade-off between label completeness and model responsiveness. To address these challenges, we propose GR-MARC (Group-Robust Multi-Attribution Reward Calibration), a unified framework for long-term retention optimization. GR-MARC leverages a delayed-feedback offline data stream with mature revisit labels to train a multi-attribution reward model, capturing complementary dimensions of long-term user value. To model behavioral heterogeneity, we introduce behavior-based user grouping and group-specific Meta adaptation for personalized reward estimation. Furthermore, group $χ^2$-DRO improves robustness across heterogeneous groups by emphasizing under-optimized populations, while contrastive teacher-student transfer enables knowledge sharing across related groups. To bridge delayed supervision and real-time decision making, GR-MARC calibrates the online policy with offline long-term rewards and optimizes session-level objectives through a GRPO-based calibration mechanism. Offline evaluations on a public benchmark dataset demonstrate improved model performance under chronological replay. Online A/B testing in a production short-video recommendation system further achieves a 0.048% relative improvement in user retention, validating the effectiveness of GR-MARC for real-world long-term value optimization.

**Key innovations**
- Targets long-term user retention in short-video recommendation under heterogeneous user pathways and the delayed-label vs real-time-feedback trade-off; uses a 7-day delayed-feedback offline stream with mature revisit labels to train a multi-attribution reward model.
- Behavior-based user grouping with group-specific Meta adaptation; group $\chi^2$-DRO emphasizes under-optimized groups and contrastive teacher–student transfer shares knowledge across related groups.
- Bridges delayed supervision and online decisions by calibrating the online policy with offline long-term rewards via GRPO-based session-level optimization; offline chronological-replay gains plus production short-video A/B showing +0.048% relative user retention.

### 3.2 Rank-1 Fails First: Lower-Tail Margins in Dimension-Reduced Dense Retrieval

**Authors:** Noriyuki Yamamoto
**Institution:** GIG Intelligence, Japan
**arXiv:** [2612.41879](https://arxiv.org/abs/2612.41879) · cs.IR · 2026-12-25 · 15 pages

> Reducing embedding dimensionality can preserve candidate retrieval while changing which document ranks first. We examine this difference in three embedding models using prefix truncation, document-fit principal component analysis (PCA), and Gaussian random projection. On the BEIR SciFact and NFCorpus collections, truncation from full width to 32 dimensions reduces Success@1 by 50-66% relative to its original value, compared with 13-27% for Success@100. Among queries with positive full-width relevance margins, smaller margins are associated with more frequent failures after truncation. On NFCorpus, where multiple documents can be relevant, the relevance margin predicts these failures better than the label-free top-1/top-2 score gap. At equal dimensionality, PCA retains more rank-1 success than truncation or random projection on SciFact. A separate synthetic stress test illustrates how designated-target ordering varies with dimensionality and competitor count. These results provide a query-level account of aggressive dimensionality reduction on two small collections. They support evaluating rank-1 success separately from candidate coverage and using full-width relevance margins to stratify that evaluation. The study does not compare quantization or retrieval pipelines at equal memory budgets.

**Key innovations**
- Separates candidate coverage from rank-1 success under aggressive embedding dimensionality reduction; compares prefix truncation, document-fit PCA, and Gaussian random projection on BEIR SciFact and NFCorpus across three embedding models.
- Truncation from full width to 32 dimensions cuts Success@1 by 50–66% relative while Success@100 falls only 13–27%; among queries with positive full-width relevance margins, smaller margins predict more rank-1 failures after truncation.
- On NFCorpus, full-width relevance margin predicts failures better than the label-free top-1/top-2 score gap; at equal dimensionality PCA preserves more rank-1 success than truncation or random projection on SciFact; does not compare quantization or pipelines at equal memory budgets.

### 3.3 AGE: Aggregating Generations as Evidence for Composed Image Retrieval

**Authors:** Yizheng Huang, Yueting Chen, Jimmy X. Huang
**Institution:** York University; Seattle University
**arXiv:** [2612.41543](https://arxiv.org/abs/2612.41543) · cs.CV,cs.IR · 2026-12-24 · 13 pages

> Zero-shot composed image retrieval (ZS-CIR) retrieves a target image from a reference image and modification text without task-specific training. A common training-free pipeline asks a multimodal large language model (MLLM) to generate a target description and then retrieves images by CLIP similarity. This pipeline has two sources of error. A single stochastic description may omit or misinterpret details required by the modification. Global CLIP similarity may also misorder retrieved candidates because it does not directly verify the requested change. We propose AGE (Aggregating Generations as Evidence) for Composed Image Retrieval, a training-free sample-and-aggregate MLLM inference pipeline. AGE treats each MLLM generation as partial evidence rather than a final decision. At the query stage, it samples target descriptions and pools their embeddings to retrieve a candidate set. At the candidate stage, the same MLLM produces repeated relevance grades for small candidate groups. Graded Evidence Aggregation (GEA) accumulates these grades with a bounded Beta pseudo-count representation. Adaptive Challenger Sampling (ACS) directs later assessments toward candidates that could still become top-ranked. AGE then fuses the candidate-stage relevance estimate with query-stage CLIP similarity. Across four standard ZS-CIR benchmarks, AGE delivers consistently strong retrieval performance, matching or surpassing prior methods while using a single open-source MLLM without task-specific training.

**Key innovations**
- AGE treats each zero-shot MLLM target description as partial evidence rather than a final decision; query-stage sampling pools description embeddings to retrieve a candidate set.
- Candidate-stage Graded Evidence Aggregation (GEA) accumulates repeated MLLM relevance grades in a bounded Beta pseudo-count representation, while Adaptive Challenger Sampling (ACS) targets candidates that could still become top-ranked; fuses this with query-stage CLIP similarity.
- Training-free, single open-source MLLM; matches or surpasses prior methods across four standard ZS-CIR benchmarks.

### 3.4 What Does Personalization Buy a Small RAG Writer? Topic, Length and Judges in Personalized Long-Form Generation

**Authors:** Ghadir Alselwi, Basem Suleiman, Hakim Hacid, Flora D. Salim, Imran Razzak
**Institution:** University of New South Wales; Technology Innovation Institute; Mohamed Bin Zayed University of Artificial Intelligence
**arXiv:** [2612.41820](https://arxiv.org/abs/2612.41820) · cs.IR · 2026-12-25 · 22 pages

> Personalized generation often places a user's retrieved past writing in the prompt. We study what this context contributes to small open language models and whether agentic inference or training improves user-specific generation. Across LongLaMP and LaMP, we compare target-user profiles, topic-matched other-user profiles and no-profile conditions, and we evaluate LLM judges and authorship models on real texts. First, critique-and-refine, evidence planning and draft selection do not reliably beat a retrieval draft. Second, on long-form LongLaMP a topic-matched other user's profile appears to retain 56-98% of the target user's METEOR gain at 7B, but this share is largely a length effect: no-profile drafts are much shorter, and once drafts are length-matched, or scored with BERTScore or authorship models, most of the gain comes from the target user's own texts, as on short-form LaMP-4/5/7. Third, LLM judges up to 72B track query relevance more than style; contrastive LUAR identifies the target user's real text with 84-98% accuracy, above every judge on reviews and topic writing. Finally, training small (1.5B-7B) writers does not improve user style: apparent gains reflect output length or profile copying. We will release the protocol, code and authorship pairs.

**Key innovations**
- Audits what retrieved user-writing context actually buys small (1.5B–7B) RAG writers across LongLaMP and LaMP under target-user, topic-matched other-user, and no-profile conditions.
- Critique-and-refine, evidence planning, and draft selection do not reliably beat a simple retrieval draft; the apparent 56–98% METEOR retention from another user's topic-matched profile on LongLaMP is largely a length effect — it shrinks under length matching, BERTScore, or authorship models.
- LLM judges up to 72B track query relevance more than style; contrastive LUAR identifies the target user's real text with 84–98% accuracy, above every judge on reviews/topic writing; training small writers does not improve user style, with gains reflecting length or profile copying.


## §4 Advertising, Markets & Mechanism Design

### 4.1 AMScale-D Technical Report

**Authors:** Jiahua Luo, Liangbo Ning, Jushuo Chen, Shuo Yang, Lingyu Wu, Feng Zhang, Bo Fu, Anduin Jiang, Shijie Quan, et al.
**Institution:** Tencent Ads (paper prints author credit 'AMScale Team'; Tencent Ads affiliation stated in §1–§2, not p.1)
**arXiv:** [2612.41739](https://arxiv.org/abs/2612.41739) · cs.IR · 2026-12-25 · 38 pages

> In this paper, we propose Advertising Model Scaling for Knowledge Distillation (AMScale-D), a comprehensive teacher-student distillation architecture that explores how to obtain stronger recommendation capability within practical serving constraints. We investigate three complementary scaling strategies to construct three distinct teachers. Specifically, we first explore model scaling in parameters, data, and features while keeping the architecture and training paradigm of the online-serving model unchanged, resulting in In-Domain Teacher. To alleviate label sparsity, we then incorporate data from multiple scenarios and investigate scenario scaling, resulting in Streaming LFM Teacher. To better capture users' long-term preferences, we replace the conventional streaming training paradigm with multi-epoch training, yielding Stationary LFM Teacher. We then develop a practical knowledge distillation framework that decouples teacher and student training and introduces multi-teacher auxiliary towers to ensure robust knowledge transfer. To further mitigate potential biases in teacher supervision, we incorporate a teacher debiasing module to calibrate teacher logits and introduce the adaptive Jensen-Shannon divergence (A-JSD) to improve the distillation objective. Finally, to facilitate more comprehensive knowledge transfer from teachers, we further introduce hidden-state distillation to exploit teachers' intermediate representations beyond logits-level supervision. Online AB tests across five advertising scenarios demonstrate consistent GMV improvements ranging from 0.6% to 4.3%. Furthermore, progressively incorporating multi-teacher supervision, teacher debiasing, A-JSD, and hidden-state distillation increases the knowledge transfer rate from 37% to 73%, while improving the Student's AUC gain from 0.344 percentage points (pp) to 0.745 pp.

**Key innovations**
- AMScale-D (Advertising Model Scaling for Knowledge Distillation) builds three complementary teachers under online-serving constraints: an In-Domain Teacher (parameter/data/feature scaling at fixed architecture), a Streaming LFM Teacher (multi-scenario data to ease label sparsity), and a Stationary LFM Teacher (multi-epoch training for long-term preferences).
- Decoupled teacher–student training with multi-teacher auxiliary towers, a teacher-debiasing module to calibrate logits, adaptive Jensen–Shannon divergence (A-JSD), and hidden-state distillation beyond logits-level supervision.
- Online A/B across five Tencent Ads pCVR scenarios: consistent GMV gains of 0.6%–4.3%; knowledge transfer rate rises 37%→73% and Student AUC gain 0.344 pp→0.745 pp as components are added.

### 4.2 Buyer Agents against AI Pricing Monocultures: Prompt Optimization in Multi-Agent Markets

**Authors:** Xiaoli Han, Jianxin Wang, Xiaolin Xu, Donghao Zhu
**Institution:** Nanjing University; Taiyuan University of Technology; University of Tsukuba; University of Tokyo Market Design Center
**arXiv:** [2612.41794](https://arxiv.org/abs/2612.41794) · econ.TH,cs.GT,cs.MA · 2026-12-25 · 14 pages

> Autonomous AI agents are increasingly participating in market transactions, yet research on algorithmic pricing has largely focused on seller-side agents, with comparatively limited attention to autonomous buyers. We study how autonomous buyer agents reshape market dynamics when multiple seller agents rely on a shared foundation model. Because seller agents share a model state that evolves through performance-driven learning, their pricing decisions can become correlated and reinforce high-price behavior. We introduce an autonomous procurement agent that strategically searches over prompts to sellers' language interfaces before requesting binding quotes, increasing the likelihood of lower-price quotes without altering verified transaction information. We characterize how buyer-side prompt optimization, under different levels of buyer adoption, changes the long-run learning dynamics of the shared seller model. We show that optimizing prompts on a larger number of seller interfaces monotonically weakens the tendency of the model to reinforce high prices and that sufficiently effective prompt optimization eliminates the stable high price equilibrium. We further model the foundation-model provider's defense decision as a Stackelberg game and study the impact of imperfect transfer when buyer agents optimize surrogate models. The results show that the same language interface that can facilitate coordination between seller agents can also provide autonomous buyers with a mechanism to counteract algorithmically reinforced pricing dynamics.

**Key innovations**
- Studies autonomous buyer agents facing multiple seller agents that share one evolving foundation model — shared-model state correlates seller pricing and reinforces high-price behavior ('AI pricing monocultures').
- Buyer agent searches over prompts to sellers' language interfaces before requesting binding quotes, lowering prices without altering verified transaction information; characterizes long-run shared seller-model learning dynamics as buyer adoption grows.
- Prompt optimization over more seller interfaces monotonically weakens high-price reinforcement and sufficiently effective optimization eliminates the stable high-price equilibrium; models the foundation-model provider's defense as a Stackelberg game with imperfect surrogate transfer.

### 4.3 Exact Tight Competitive Ratio for the Bounded-Cost Minimization Prophet Inequality

**Authors:** Tianxing Yu
**Institution:** Peking University (affiliation in last-page footnote)
**arXiv:** [2612.41760](https://arxiv.org/abs/2612.41760) · cs.DS,cs.GT,math.PR · 2026-12-25 · 12 pages

> We determine the tight competitive ratio of the cost-minimization i.i.d. prophet inequality when costs are supported on $[1,b]$ ($b>1$), closing the $(1+\ln b)$ gap left open by Li and Wu (arXiv:2609.06464). For all integers $n\ge 2$ and all real $b>1$, writing $r=1-1/n$, we prove that the optimal distribution-aware competitive ratio $ρ^*(n,b)$ satisfies $(1/8) \cdot b^{r^n} / (\min\{n, 1+\ln b\})^{1-r^n} \le ρ^*(n,b) \le 28 \cdot b^{r^n} / (\min\{n, 1+\ln b\})^{1-r^n}$. Thus neither the upper bound $b^{r^n}$ nor the lower bound $b^{r^n}/(1+\ln b)$ of Li and Wu is tight across the full $(n,b)$ plane: in the large-$b$ regime ($1+\ln b \ge n$) the sub-polynomial factor saturates at $n^{-(1-r^n)}$ independently of $b$, whereas in the moderate-$b$ regime ($1+\ln b \le n$) it scales as $(1+\ln b)^{-(1-r^n)}$ with exponent $1-r^n \to 1-e^{-1}$. For every fixed $n\ge 2$, we further determine the exact leading constant as $b\to\infty$: $\lim_{b\to\infty} ρ^*(n,b)/b^{r^n} = C_n := α_0^{α_0}\prod_{k=1}^n α_k^{α_k}$ with $α_0 = r^n$ and $α_k = \frac{1}{n}r^{n-k}$, and prove $\lim_{n\to\infty} C_n n^{1-r^n} = e^{-(1-e^{-1})} \approx 0.53146$. Finally, for $n=2$ we establish an exact factor-$\sqrt{2}$ separation between distribution-oblivious and distribution-aware algorithms: the optimal deterministic distribution-oblivious threshold algorithm achieves competitive ratio $\frac{1}{2}b^{1/4}+O(1)$, whereas $ρ^*(2,b) = \frac{1}{2\sqrt{2}}b^{1/4}+O(1)$.

**Key innovations**
- Determines the tight competitive ratio of the cost-minimization i.i.d. prophet inequality with costs on $[1,b]$, closing the $(1+\ln b)$ gap of Li & Wu (arXiv:2609.06464).
- For $n\ge2$, $b>1$, $r=1-1/n$, proves $\frac18 b^{r^n}/(\min\{n,1+\ln b\})^{1-r^n} \le \rho^*(n,b) \le 28 b^{r^n}/(\min\{n,1+\ln b\})^{1-r^n}$: neither prior bound is tight across the full $(n,b)$ plane; large-$b$ saturates at $n^{-(1-r^n)}$ while moderate-$b$ scales as $(1+\ln b)^{-(1-r^n)}$.
- Exact leading constant as $b\to\infty$ ($C_n=\alpha_0^{\alpha_0}\prod_{k=1}^n \alpha_k^{\alpha_k}$, $\lim_{n\to\infty} C_n n^{1-r^n}=e^{-(1-e^{-1})}\approx0.53146$) and an exact factor-$\sqrt2$ separation between distribution-oblivious and distribution-aware algorithms for $n=2$.


## §5 Sequential Modeling, Time Series & Bandits

### 5.1 Expressivity of Lightweight Decompose-and-Share Time-Series Forecasters: From Error Analysis to Kronecker Lifting

**Authors:** Hoang-Thang Ta
**Institution:** University of Information Technology, Ho Chi Minh City; Vietnam National University Ho Chi Minh City
**arXiv:** [2612.41920](https://arxiv.org/abs/2612.41920) · cs.LG · 2026-12-25 · 35 pages

> Decompose-and-share forecasters such as SparseTSF and SWIFT split the look-back window into components, forecast each with one shared linear predictor, and recombine them. This paper asks whether their accuracy depends on the decomposition or on how components exchange information. All such linear models share one structured matrix form, which shows that changing the decomposition does not increase expressivity: a transform followed by its inverse, such as the DCT or SWIFT's Haar wavelet, gives the SparseTSF class. The approximation error splits into two parts: cross-phase leakage, the information from other phases that a shared predictor cannot use, and phase dispersion, the cost of sharing. $K$ Kronecker terms remove a known share of the leakage. We propose the Kronecker-lifted shared forecaster (KL-SF), which keeps one shared predictor and learns to combine phases, with variants matched to the budgets of SparseTSF and SWIFT-Linear. On seven benchmarks, leakage dominates dispersion. Fitted by least squares, KL-SF beats the linear cores and SWIFT-Linear in almost all settings. Trained end-to-end, it improves on the SparseTSF and SWIFT cores, is on par with SparseTSF at equal size, matches SWIFT-Linear on three of six datasets, and trails it slightly on the rest. It clearly beats DLinear, matches CycleNet with several times fewer parameters, and trails FITS, mainly on Weather. Gains are largest where leakage is high and at short horizons, and come mostly from a small coupling that links all phases. At a larger budget, several Kronecker terms work better than a single term with a full coupling matrix.

**Key innovations**
- Shows all linear decompose-and-share forecasters (SparseTSF, SWIFT-Linear) share one structured matrix form, so changing the decomposition (DCT, Haar) does not increase expressivity; error splits into cross-phase leakage and phase dispersion.
- Kronecker-lifted shared forecaster (KL-SF) keeps one shared linear predictor and learns phase combination with $K$ Kronecker terms that remove a known share of leakage; includes variants matched to SparseTSF and SWIFT-Linear budgets.
- On seven benchmarks leakage dominates dispersion; least-squares KL-SF beats linear cores and SWIFT-Linear in almost all settings, end-to-end beats SparseTSF/SWIFT cores, clearly beats DLinear and matches CycleNet with far fewer parameters; trails FITS mainly on Weather.

### 5.2 PV-JEPA: Multimodal Predictive Representation Learning for Probabilistic Ultra-Short-Term Photovoltaic Power Forecasting

**Authors:** Liang Pan, Xixi Sun, Yuyu Yin
**Institution:** Hangzhou Dianzi University; Key Laboratory of Complex Systems Modeling and Simulation, Ministry of Education
**arXiv:** [2612.41937](https://arxiv.org/abs/2612.41937) · cs.LG,cs.AI · 2026-12-25 · 25 pages

> Rapid fluctuations in photovoltaic (PV) power complicate grid dispatch, making accurate ultra-short-term forecasts important for safe grid operation. Generative forecasting methods model cloud evolution by synthesizing future sky images, but pixel-level reconstruction adds computational cost. We propose PV-JEPA, a multimodal joint-embedding predictive architecture for PV power forecasting. During self-supervised pretraining, the Cross-modal Masking Mixture (CoMIX) creates different patterns of missing inputs. Independent encoders extract image and power representations. Horizon-queried Cross-modal Aggregation (HoCA) uses learnable position queries and parallel cross-attention to retrieve and adaptively fuse information from both modalities. The representation predictor then infers latent representations at masked positions from the fused context. During supervised fine-tuning, the model receives only historical sky images and power sequences, while future positions are masked. The encoders and HoCA remain frozen, and only the representation predictor and the multi-quantile head are fine-tuned. The pretrained inference process is thereby adapted to predict future representations. The multi-quantile head maps future representations to conditional quantiles of PV power to produce point forecasts and prediction intervals. On the SKIPP'D test split, PV-JEPA achieved a pooled $R^2$ of $0.8927$ across eight forecast steps and a skill score of $0.2833$ relative to persistence. Its pooled RMSE was lower than that of the compared full-supervision baselines. PV-JEPA provides a reusable representation learning framework for ultra-short-term PV power and uncertainty forecasting without the need to synthesize future sky images.

**Key innovations**
- PV-JEPA applies a multimodal joint-embedding predictive architecture to probabilistic ultra-short-term PV power forecasting, avoiding pixel-level synthesis of future sky images.
- Self-supervised pretraining uses Cross-modal Masking Mixture (CoMIX), independent image/power encoders, and Horizon-queried Cross-modal Aggregation (HoCA) with learnable position queries + parallel cross-attention; supervised fine-tuning freezes encoders and HoCA and trains only the representation predictor and multi-quantile head.
- On SKIPP'D test split: pooled $R^2=0.8927$ across eight forecast steps, skill score $0.2833$ vs persistence, and lower pooled RMSE than compared full-supervision baselines; outputs conditional quantiles for point forecasts and intervals.

### 5.3 SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models

**Authors:** Apurba Prasad Padhy, Fernando Camacho, Saibal Mukhopadhyay
**Institution:** Georgia Institute of Technology; Laboratory for Physical Sciences
**arXiv:** [2612.40980](https://arxiv.org/abs/2612.40980) · cs.AI,cs.CL · 2026-12-24 · 21 pages · ICLR 2027

> State-space language models replace a growing KV cache with a fixed-size recurrent state, but this state can still become a substantial inference cost at scale. Recent state-pruning methods show that the recurrent state dimension can be reduced considerably while retaining useful model quality, making state pruning a direct lever for reducing inference cost. We study an orthogonal question: once a pruning mask and state budget are fixed, can the surviving states be re-optimized to im- prove accuracy? We introduce SURCO, a training-free framework that augments recurrent-state pruning with survivor compensation and layer-wise state allocation. Using the exact additive decomposition of Mamba-3 outputs, SURCO constructs an output-space Gram matrix from realized state responses, ranks pruning units by conditional necessity, and, after the complete pruning mask is fixed, solves a closed- form least-squares problem that reweights the surviving readouts to reconstruct the dense layer response. The resulting scalar gains are folded into the existing readout parameters and add no decode-time operation. At 50% state removal on Mamba-3 SISO/MIMO, SURCO outperforms by 2-6% accuracy (varying model sizes) im- provement from prior pruning methods. We further evaluate the complete method across Mamba-3 MIMO/SISO and Mamba 2 on long context. When the reduced state is physically materialized, 50% state removal on Mamba-3 SISO-443M yields 1.72 x higher batch-256 throughput and 38% lower peak memory. improves the quality retained at a fixed recurrent-state budget without giving up the systems benefits of state pruning.

**Key innovations**
- Asks whether surviving recurrent states can be re-optimized after a pruning mask and state budget are fixed in state-space language models; training-free SURCO adds survivor compensation and layer-wise state allocation.
- Uses exact additive decomposition of Mamba-3 outputs to build an output-space Gram matrix from realized state responses, ranks pruning units by conditional necessity, then solves a closed-form least-squares problem to reweight surviving readouts and reconstruct dense layer responses; scalar gains fold into readout parameters with zero extra decode-time op.
- ICLR 2027; at 50% state removal on Mamba-3 SISO/MIMO improves accuracy by 2–6% over prior pruning methods; on Mamba-3 SISO-443M gives 1.72× batch-256 throughput and 38% lower peak memory when the reduced state is materialized.

### 5.4 Efficient Randomized Sampling for Linear Bandits with Optimal Minimax Regret

**Authors:** Aditya Gopalan
**Institution:** Indian Institute of Science, Bengaluru (p.1 footnote)
**arXiv:** [2612.40460](https://arxiv.org/abs/2612.40460) · cs.LG,stat.ML · 2026-12-24 · 32 pages

> We give algorithms inspired by Thompson sampling that achieve $O(d\sqrt{n})$ regret over $n$ rounds for stochastic linear bandits with arbitrary compact action sets in $\mathbb{R}^d$. This matches the minimax lower bound and closes a longstanding gap between the best known frequentist expected regret guarantees for linear Thompson sampling with inflated perturbations, of order $\widetilde{O}(d^{3/2}\sqrt{n})$, and the minimax rate. Our algorithms retain the computational simplicity of Thompson sampling, requiring just one call to a linear optimization oracle per round. To our knowledge, this gives the first computationally efficient algorithmic strategy attaining the minimax regret rate for general linear bandits given access to a linear optimization oracle.

**Key innovations**
- Thompson-sampling-inspired algorithms achieve $O(d\sqrt{n})$ regret over $n$ rounds for stochastic linear bandits with arbitrary compact action sets in $\mathbb{R}^d$, matching the minimax lower bound.
- Closes the gap from the prior best frequentist expected regret $\widetilde{O}(d^{3/2}\sqrt{n})$ for linear Thompson sampling with inflated perturbations, while requiring only one linear-optimization-oracle call per round.
- Presented as the first computationally efficient strategy attaining the minimax regret rate for general linear bandits given a linear optimization oracle.


## §6 Games & Game Theory

### 6.1 Penelope Chess: Two Paths to Victory

**Authors:** Kostas Chalkias, Georgios Kryptos Chalkias, Philippos Chalkias
**Institution:** KCH Research Group
**arXiv:** [2612.41516](https://arxiv.org/abs/2612.41516) · cs.AI · 2026-12-24 · 13 pages

> Penelope Chess, originally introduced as Kiss Chess on 14 February 2013, is a chess variant in which the initial positions of the queens are exchanged, the queens are non-capturing and invulnerable, and a queen's mobility depends on its distance from the opposing king. In addition to ordinary checkmate, a player wins by legally reuniting their own king and queen on adjacent squares, an outcome called Kissmate. This paper specifies the original rules and a relaxed alternative for entry into captivity, and reports a preliminary computational study of 4,300 games (2,150 matched pairs) using a fixed-depth alpha-beta engine. Under the original rules, 80.33% of games ended in Kissmate, 6.47% in checkmate, and 13.21% in draws; White scored 48.93%, counting a draw as half a point. The relaxed rule produced 79.58% Kissmates, 6.05% checkmates, and 14.37% draws. We position the game relative to Chivalry, Kiss the Queen, and other related variants, and discuss its strategic mechanisms in light of published game-balance research. An additional 16-game higher-budget pilot confirms that reunion victories remain possible with deeper search. Exhaustive enumeration establishes a minimum decisive game length of five plies, achieved by a three-move knight checkmate (Achilles Mate). The self-play results do not establish game-theoretic balance or superiority over classical chess.

**Key innovations**
- Specifies the original rules of Penelope Chess (introduced as Kiss Chess on 14 Feb 2013): queens swapped, non-capturing and invulnerable, mobility tied to distance from opposing king; wins by checkmate or by legally reuniting king and queen on adjacent squares ('Kissmate'); also defines a relaxed captivity-entry rule.
- Preliminary 4,300-game (2,150 matched pairs) fixed-depth alpha-beta self-play study: original rules give 80.33% Kissmate, 6.47% checkmate, 13.21% draws, White 48.93%; relaxed rules give 79.58% / 6.05% / 14.37%.
- Exhaustive enumeration establishes a 5-ply minimum decisive length (three-move knight 'Achilles Mate'); a 16-game higher-budget pilot confirms reunion wins persist with deeper search; authors explicitly state results do not establish game-theoretic balance or superiority over classical chess.

### 6.2 Creating Music as a Go Player: a Process Reward Model of Music Generation

**Authors:** Ziya Zhou, Hongrui Wang, Haotian Zhou, Jiahao Pan, Bei Liu, Zecheng Li, Jing Li, Jiaxin Yang, Wei Xue, et al.
**Institution:** The Hong Kong University of Science and Technology; Central Conservatory of Music; Independent Researcher
**arXiv:** [2612.41009](https://arxiv.org/abs/2612.41009) · cs.SD,cs.CL · 2026-12-24 · 16 pages

> Evaluating and aligning music generation systems remains challenged by the gap between static, outcome-level labels and the intrinsically dynamic, process-dependent nature of musical quality. Existing post-training methods rely primarily on coarse global rewards, restricting fine-grained policy optimization and leaving models incapable of localized error correction. Inspired by value function temporal difference (TD) learning in computer Go (e.g., AlphaGo)--where dense intermediate values are derived from sparse outcomes--we introduce MusicGo, a process reward model that assigns dense temporal rewards to partial musical sequences. By framing process reward estimation as predicting the likelihood that a prefix leads to a high-quality completion within a TD framework, MusicGo converts sparse track-level preferences into fine-grained process supervision with minimal human process annotations. Correspondingly, we release MusPR, the first dataset for training and validating process reward models in music generation. Furthermore, we evaluate MusicGo in offline and online reinforcement learning settings and present PassGRPO (Passage-level Group Relative Policy Optimization), an enhanced GRPO variant that executes policy updates at passage granularity to produce structurally coherent generations. By establishing frame-level reward diagnostics and passage-wise gradient updating, our framework lays a precedent for targeted music revision, localized inpainting, and fine-grained interactive editing.

**Key innovations**
- MusicGo adapts AlphaGo-style value-function TD learning to music generation: a process reward model estimating the likelihood that a partial musical prefix leads to a high-quality completion, turning sparse track-level preferences into dense temporal rewards with minimal human process annotations.
- Releases MusPR, the first dataset for training/validating process reward models in music generation; introduces PassGRPO (Passage-level GRPO) updating policy at passage granularity for structurally coherent generations.
- Evaluated in offline and online RL settings with frame-level reward diagnostics, enabling targeted music revision, localized inpainting, and fine-grained interactive editing.

### 6.3 Smooth Joint Importance Weight Clipping for Off-Policy Multi-Agent Reinforcement Learning

**Authors:** Yan Wang, Ke Deng, Yongli Ren
**Institution:** RMIT University
**arXiv:** [2612.40390](https://arxiv.org/abs/2612.40390) · cs.LG,cs.AI · 2026-12-24 · 15 pages

> Off-policy multi-agent reinforcement learning requires joint importance ratios that multiply individual agents' ratios. As team size grows, small typical joint ratios can cause Joint Retrace to strongly attenuate multi-step corrections. We propose Smooth Joint Importance Weight Clipping (SJIWC), a bounded, monotone transformation with tunable coefficient strength. An adaptive rule controls coefficient increases relative to Joint Retrace. We establish the target-policy fixed point, derive a sufficient condition for contraction, and analyze evaluation and policy-improvement error propagation. Across nine SMAC tasks and five seeds, SJIWC improves aggregate normalized learning-curve AUC by $10.35\%$ points and final-phase win rate by $8.70\%$ points over Joint Retrace. Additional evaluations show benefits on continuous-action tasks and when integrated into existing MARL methods.

**Key innovations**
- Addresses Joint Retrace attenuation in off-policy MARL: multiplying per-agent importance ratios yields tiny joint ratios that suppress multi-step corrections as team size grows.
- Smooth Joint Importance Weight Clipping (SJIWC) applies a bounded, monotone transform with tunable coefficient strength and an adaptive rule controlling increases relative to Joint Retrace; proves the target-policy fixed point and a sufficient contraction condition, plus evaluation/policy-improvement error propagation.
- Across nine SMAC tasks × five seeds, improves aggregate normalized learning-curve AUC by 10.35 percentage points and final-phase win rate by 8.70 pp over Joint Retrace, with additional gains on continuous-action tasks and when integrated into existing MARL methods.


## §7 One-liners (24, fresh & new to wiki)

### §1 LLMs, Architecture, Reasoning & Inference

- **Hierarchical Causal Distillation: Selecting Sufficient Causal Supervision** ([2612.41933](https://arxiv.org/abs/2612.41933), 2026-12-25) — Hierarchical Causal Distillation (HCD) + UCMDL selects minimal causal supervision (answers, reasoning programs, circuits, internal states) preserving teacher interventions; BPC beats DIITO/Circuit Distillation on 7 tasks with 27B→2B.
- **Partition-and-Merge Attention: Sequence-Axis Obfuscation for Private LLM Inference** ([2612.41973](https://arxiv.org/abs/2612.41973), 2026-12-25) — Partition-and-Merge Attention adds sequence-axis obfuscation to private LLM inference; cuts completed-window ROUGE-L F1 reconstruction from 0.9813–1.0000 to 0.2419 on Qwen1.5-MoE-A2.7B with near-ordinary WikiText-2 PPL.
- **Same Math, Different Paths? How Training Data Shapes Reasoning** ([2612.41943](https://arxiv.org/abs/2612.41943), 2026-12-25) — Two-stage SFT + GRPO on field-atomic math data: cross-domain SFT can outperform domain-aligned SFT; ThinkARM's 8 behavior categories reveal domain-dependent correct-answer reasoning transitions.
- **APUS-Reflex4-10M: A Unified Foundation Architecture for Zero-CoT Multimodal Decision Modeling at 10M-Token Scale** ([2612.41873](https://arxiv.org/abs/2612.41873), 2026-12-25) — APUS-Reflex4-10M: frozen Qwen4-35B-A3B MoE spine + surgical decision head, one-pass zero-CoT 6-slot LatentLoop, and tiered NVMe sparse memory verified at 10,485,760 tokens on one H200; 59.63% T3 (+8.00 pp) at 109–171 ms P50.
- **Kanon: Infrastructure-Level Recursive Self-Improvement for LLM Accelerator Kernels** ([2612.41831](https://arxiv.org/abs/2612.41831), 2026-12-25) — Kanon recursive self-improving Ascend C kernel optimizer + KanonBench (48 operators, 694 cases, 136 verified kernels); 2.35×/2.39×/1.56× harmonic speedups over stock CANN on 910B2C/910C/950PR and 2.22× geomean end-to-end inference.
- **Writing Features, Struggling to Classify: Inside Zero-Shot Weight-Space Programming** ([2612.41919](https://arxiv.org/abs/2612.41919), 2026-12-25) — Zero-shot weight-space programming: GPT-6.3 Astra writes numerical weights as text for compact vision classifiers but trails supervised training; frozen first layers form interpretable task filters while label-fitted heads inflate apparent quality.

### §2 Agents: Memory, Security & Evaluation

- **Who Verifies the Agent? Agent Work Recorded as Human Inflates the Measured Effects of Coding-Agent Adoption** ([2612.41889](https://arxiv.org/abs/2612.41889), 2026-12-25) — Coding-agent PRs opened from human accounts inflate measured adoption effects: 3.1 pp apparent rise drops to 1.8 pp after removing agent work; registered new-project test shows 1.5 pp = 57% of the apparent rise; proposes FOUR-EYES verification decomposition.
- **Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents** ([2612.41890](https://arxiv.org/abs/2612.41890), 2026-12-25) — Chronicle + WavAgentBench: 1,007 live sandbox instances for dual-brain full-duplex voice agents; closed-loop speech data synthesis plus mixed SFT/online RL with Predicate Graph process rewards and Sibling Branching counterfactual replay.
- **AutoSE: A Local-First Software Engineering Agent for Small Open-Weight Models** ([2612.41927](https://arxiv.org/abs/2612.41927), 2026-12-25) — AutoSE local-first coding agent for small open-weight models: runtime context budgeting, depth-routed workflows, external requirements ledger; 29% target-test pass on 20 DeepSWE tasks vs ≤1.9% for mini-swe-agent/OpenHands (none resolved).
- **Scaling Physical Intelligence through Verifiable Experience** ([2612.41881](https://arxiv.org/abs/2612.41881), 2026-12-25) — Frontier-model exploration front-loaded into physics-calibrated parallel simulation via closed-loop Recursive Self-Improvement: 100.0% LIBERO, 80.08% RoboLab-120, 94.80% RoboTwin 2.0, 95.84 PDMS on NAVSIM v1 with zero cloud inference at deployment.
- **Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents** ([2612.41960](https://arxiv.org/abs/2612.41960), 2026-12-25) — Latency-aware plan prefetching + re-grounding for hierarchical VLA agents without retraining; adapts to post-selection latency/deadline shifts where frozen rules fail in 15/18 transfers, raising on-time success 2.9%→9.7% with a 17.6 s reasoning planner.

### §3 Recommendation, Retrieval & Ranking

- **Geo-Scenic Affect Coding: A Music Recommendation Method That Estimates the Atmosphere of a Scene from Location and Time** ([2612.41899](https://arxiv.org/abs/2612.41899), 2026-12-25) — Geo-Scenic Affect Coding maps location, weather, time and season onto the pleasure–arousal plane and Hevner's eight adjective clusters for music recommendation; 61% fit vs 29% reversed scene direction in 12-participant study, not significant vs random (51%).
- **Sharp Bounds on Entity Counts from B-Cubed Scores** ([2612.41778](https://arxiv.org/abs/2612.41778), 2026-12-25) — Sharp B-cubed-to-entity-count bounds: 46/128 high-F1 (≥.90) benchmark settings miscount entities by >5%; a 14-number reporting rule proves 141 miscounts vs 149 for the full histogram.
- **Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms** ([2612.41901](https://arxiv.org/abs/2612.41901), 2026-12-25) — Survey of multimodal LLM personalization organized around personalization targets, capabilities, and mechanisms, distinguishing assistant-level personalization from single-task user-info utilization.

### §4 Advertising, Markets & Mechanism Design

- **Acquisitions and Firm Selection under the Herfindahl-Hirschman Index: Algorithms and Complexity** ([2612.41572](https://arxiv.org/abs/2612.41572), 2026-12-24) — HHI-constrained acquisitions and firm selection: maximizing active acquirers is polynomial, maximizing acquired firms strongly NP-complete even with ≤2 targets per acquirer; under matroid constraints HHI minimization stays poly while maximization is NP-complete.
- **Harmfulness-Aware Vehicle-Based Relay for Collaborative Autonomous Driving** ([2612.41616](https://arxiv.org/abs/2612.41616), 2026-12-25) — Harmfulness-aware vehicle-based relay for collaborative autonomous driving: selects source models, fusion weights and split carriers under byte/energy checks; BDD100K worst-group harmfulness −31.5%, KITTI road/car IoU +2.62/+5.21 pp.
- **Generalist Policy for the k-Server Problem on Graphs using Deep Reinforcement Learning with Action-Value Decomposition** ([2612.41712](https://arxiv.org/abs/2612.41712), 2026-12-25) — Generalist deep-RL k-server policy with global/local action-value decomposition over a shared graph-convolution backbone; trained once and transfers across graph sizes, edge lengths, directionality, and server counts without retraining.
- **When Do Stronger Representation Axioms Reject More Committees? Complete Characterization of Rejection Equivalence and Evidence from Real Elections** ([2612.40360](https://arxiv.org/abs/2612.40360), 2026-12-24) — Complete relative rejection-equivalence characterization of 10 approval-based multi-winner representation axioms across all 45 pairs under homogeneous impartial culture, plus empirical validation on 523 real elections.

### §5 Sequential Modeling, Time Series & Bandits

- **Simulation-Free Variational Inference for Latent Continuous-Time Markov Chains** ([2612.41583](https://arxiv.org/abs/2612.41583), 2026-12-24) — CTMC Matching: simulation-free variational inference for latent continuous-time Markov chains via concave-dual exponential tilt of prior rates; exact at smoothing marginals and scalable for interacting particle systems and chemical reaction networks.
- **Information-Preserving Subgraph Learning with Mamba for Scalable Traffic Speed Prediction** ([2612.40837](https://arxiv.org/abs/2612.40837), 2026-12-24) — Correlation-driven subgraphs + GraphSAGE + bidirectional Mamba for scalable traffic speed prediction; compresses redundant spatial information while attention-fusing weekday/holiday context; improves accuracy on four benchmarks.
- **PhyloBandits: Contextual Bandits with Action-Dependent Support for Evidence-Adaptive Phylogenetic Inference** ([2612.41627](https://arxiv.org/abs/2612.41627), 2026-12-25) — PhyloBandits formalizes contextual bandits with action-dependent support (CB-ADS): factorizes route value into supported-claim fraction × accuracy with optimistic exponent-product selection; best Tree F1/triplet agreement across all three cost strata on GTDB r226.

### §6 Games & Game Theory

- **Training Deep Networks as Teams of Reinforcement Learning Agents** ([2612.41475](https://arxiv.org/abs/2612.41475), 2026-12-24) — Adaptive Noise Control stabilizes backward-free Weight Maximization (neuron-as-RL-agent) in 8-layer networks: 100.8% of backprop return on MinAtar, 97.4% across five raw-pixel Atari games, 99.4% on supervised tasks.
- **CARGO: Capacity-Aligned Routing via Generated Orders for the k-Delivery Traveling Salesman Problem** ([2612.40635](https://arxiv.org/abs/2612.40635), 2026-12-24) — CARGO first NCO framework for k-dTSP: Explore (unconstrained cyclic orders) → Compile (provably feasible capacity routes) → Refine (load/position-conditioned transitions); transfers from N≤50 to N=100/200 without retraining.
- **Large-Scale Combinatorial Optimizations Using Reinforcement Learning: GPU-based Massively Parallel Environments and Benchmark** ([2612.41642](https://arxiv.org/abs/2612.41642), 2026-12-25) — GPU-based massively parallel environments for large-scale combinatorial optimization (e.g. graph maxcut) to accelerate distribution-wise RL sampling and benchmark RL algorithms on synthetic and real instances.

## §8 Cross-references & coverage context

- **Same-day sibling `[[synthesis/2026-12-29/arxiv-daily]]`:** 14 featured + 10 one-liners covering the Dec-24/older rec/ads wave — LARS-NTB `2612.41137` (shared sparse semantic IDs for generative rec; +5.08–7.91% NDCG@10), GenGR `2612.40566` (relationship-aware code indices), SIGER `2612.36146` (scale-aware residual quantization), PMFlow `2612.37739` (personalized dual-flow sequential rec), SARAF `2612.40880` (LLM sequence augmentation with DPO), RSE `2612.39830` (e-commerce ad-video multi-embedding). Those IDs are excluded here to keep the two reports disjoint.
- **Recent adjacent reports:** `[[synthesis/2026-12-28/arxiv-daily]]` and `[[synthesis/2026-12-28/arxiv-paper-check]]` covered the Dec-24 wave (The 2KB Token `2612.40502`, SARAF `2612.40880`, Audit Starvation `2612.41276`, Beyond Ranking `2612.40712`, OneCritic `2612.40984`); `[[synthesis/2026-12-27/arxiv-paper-check]]` covered Scalpel Edit `2612.40698` (Tencent Yuanbao LLM-ranker weight edit) and DuetQ `2612.41241`.
- **Continuous CTR dry streak:** this is the 20th consecutive arXiv report with **0** dedicated click-through-rate (`CTR`/`pCTR`) modeling papers in its screened window; the closest industrial conversion/ad-ranking hit is AMScale-D `2612.41739` (Tencent Ads pCVR distillation).
