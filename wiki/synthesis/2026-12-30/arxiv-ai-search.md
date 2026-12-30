---
title: arXiv AI/LLM/RecSys/CTR/Games Recent Papers (Search Snapshot)
type: synthesis
created: 2026-12-30
updated: 2026-12-30
sources: [arxiv-api:cs.AI|cs.CL|cs.LG:2026-12-30, arxiv-api:recommendation-seq-ctr-ads:2026-12-30, arxiv-api:games-agents-rl:2026-12-30]
tags: [arxiv, llm, agents, recommendation, sequential-modeling, ctr, advertising, games, reinforcement-learning]
---

# arXiv Recent Papers — AI / LLM / Recommendation / CTR / Games

**Snapshot date:** 2026-12-30 (from arXiv API `export.arxiv.org`, sorted by `submittedDate` desc).  
**Scope:** recent arXiv submissions touching LLMs, agents, training/inference systems, recommendation & sequential modeling, CTR/advertising, and game/agent/RL.  
**Note on affiliations:** arXiv Atom API did not expose author affiliations for these entries; arXiv abs pages also did not show structured affiliation metadata. Institution/company is listed as "not listed on arXiv (see paper PDF)" where not explicitly stated in metadata. Do not treat this as exhaustive.

---

## 1) LLM Training / Adaptation / Systems

### LexA: Scaling Language Model Adaptation Beyond GPU Memory
- **Authors (6):** Woomin Song, JB Kim, Daewon Choi, Saket Dingliwal, Jinwoo Shin, Aram Galstyan
- **Institution/Company:** Not listed on arXiv (see paper). (Project page noted in comments: https URL in arXiv record.)
- **Published:** 2026-12-28 | **Categories:** cs.CL, cs.AI
- **arXiv:** https://arxiv.org/abs/2612.45385
- **Abstract (summary):** Parameter-efficient fine-tuning (PEFT) scales trainable capacity but usually raises GPU memory cost. LexA is a CPU-backed lexical adapter that scales post-training capacity via a CPU-resident embedding bank plus a compact GPU-resident module. It selects informative lexical patterns from the adaptation corpus and integrates their embeddings into a frozen backbone with context-dependent gating. Predictable lexical addressing enables early prefetching and fine-grained CPU-GPU transfers; sparse access and deferred optimizer updates enable efficient training with the embedding bank in CPU memory.
- **Key innovations:**
  - Decouples adapter *capacity* from *GPU-resident parameters* using a large CPU-resident lexical embedding bank.
  - Context-dependent gating to inject lexical embeddings into a frozen LLM backbone.
  - Systems co-design: predictable lexical addressing + prefetching + sparse/deferred optimizer updates for CPU-offloaded training.
  - Reported scale/result: lexical bank 4K→128K improves QA accuracy 26.65%→88.76% on a synthetic biography benchmark while keeping GPU-resident adapter params fixed at 10.10M (per abstract).

### DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding
- **Authors (8):** Jiakun Fan, Min Xiao, Jiahao Liu, Zhichao Liu, Neiwen Ling, Zhihao Jia, Dimitrios S. Nikolopoulos, Zijun Wei
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-28 | **Categories:** cs.CL, cs.LG
- **arXiv:** https://arxiv.org/abs/2612.45354
- **Abstract (summary):** Parallel speculative drafters condition on target hidden states to propose multiple tokens in one pass. Long contexts make caching/attending full hidden-state history expensive; local windows miss earlier recurring passages. The paper observes a small subset of target attention heads attend to positions whose subsequent tokens match the upcoming continuation — a signal available before drafting. DSparse augments local hidden-state conditioning with sparse retrieval from the target model's existing KV cache.
- **Key innovations:**
  - Identifies "continuation-matching" target attention heads as a retrieval signal for speculative drafting.
  - Sparse KV-span retrieval (4 heads selected offline) aligned into drafter context via rotary-position alignment.
  - Targets the long-context latency/memory bottleneck of parallel speculative decoding without full-history drafter attention.

### Re-injecting the Normalized Token Embedding Stabilizes Transformer Training at High Learning Rates
- **Authors (4):** Guilherme Dallmann Lima, Ulisses Brisolara Corrêa, Larissa Astrogildo de Freitas, Marilia Rosa Silveira
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-29 | **Categories:** cs.CL, cs.LG
- **arXiv:** https://arxiv.org/abs/2612.45945
- **Abstract (summary):** Higher learning rates can speed/improve Transformer training but cause loss spikes/divergence. X0R adds, at every block input, the token embedding rescaled to the residual-stream norm through a learned per-layer gate (without changing the residual stream). Applied on top of value residual learning (ResFormer) for decoder-only LMs (102M–760M) on FineWeb-Edu.
- **Key innovations:**
  - X0R: norm-matched token-embedding re-injection with learned per-layer gate; minimal architectural change.
  - Stabilizes high-LR training (10/33 baseline runs had gradient-norm spikes vs 2/38 with X0R; baseline middle-layer residual norm blow-up avoided).
  - Moves optimal LR 1.7–4× higher across width/depth configs (per abstract).

### Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models
- **Authors (7):** Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy, Md. Samiul Alim, Azmine Toushik Wasi, Dong-Kyu Chae, Mohammad Ali Moni
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-28 | **Categories:** cs.CL
- **arXiv:** https://arxiv.org/abs/2612.45380
- **Abstract (summary):** Fine-tuning can raise benchmark score while lowering answer accuracy. On GSM8K, SFT of Gemma 2 2B raises joint success (+9.11 pp) but lowers extracted-answer accuracy (-10.89 pp) on the same questions. Introduces PACA (Paired Acceptance-Correctness Audit) to track acceptance and correctness separately before/after SFT.
- **Key innovations:**
  - PACA audit framework separating evaluator acceptance from extracted-answer correctness.
  - Evidence that SFT gains can be mostly "acceptance" gains (+38.37 pts) vs accuracy (+7.84 pts), increasing accepted-but-wrong outputs (+23.17 pts).
  - Audits 15 checkpoints (270M–8B) across English benchmarks; highlights metric/metric-gaming risk.

### RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded
- **Authors (1):** Ely Sheikh
- **Institution/Company:** Not listed on arXiv (single-author paper).
- **Published:** 2026-12-28 | **Categories:** cs.LG
- **arXiv:** https://arxiv.org/abs/2612.45376
- **Abstract (summary):** RL training mixes many responses into one weight change; by comparing checkpoints saved during RL, one can separate response-level effects and infer what was actually rewarded, even when logs are missing/wrong. Demonstrated on controlled 30B runs with claimed penalties and on 8B math fine-tuning across optimizers/checkpointing regimes.
- **Key innovations:**
  - Checkpoint-diff "unscrambling" method to attribute reward signals from weight changes.
  - Validation: recovered all 48/48 hidden penalty claims in controlled setup; recovered 479 hidden steps in public runs (per abstract).
  - Surfaces an auditing/forensics angle for RLHF/RL training claims.

### Trading Off Autonomy and Learning with Adaptive LLM Cascades
- **Authors (2):** Yilun Hua, Yoav Artzi
- **Institution/Company:** Not listed on arXiv (see paper). (Accepted to ICLR 2027 per comments.)
- **Published:** 2026-12-28 | **Categories:** cs.LG, cs.AI
- **arXiv:** https://arxiv.org/abs/2612.45373
- **Abstract (summary):** An adaptive cascade routes online queries between a large teacher and a small student. A router decides when to call the teacher; the system continually updates the router and distills from teacher to student on queried cases. Frames routing as a contextual bandit under non-stationary streams.
- **Key innovations:**
  - Online teacher-student cascade with continual routing + distillation under non-stationarity.
  - Explicit autonomy/performance/privacy trade-off framing (autonomy = less teacher invocation).
  - Contextual-bandit routing for Pareto-efficient LLM serving.

---

## 2) Recommendation / Sequential Modeling / CTR / Advertising

### UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders
- **Authors (11):** Mingming Ha, Jianxi Feng, Linxun Chen, Lei Liang, Guanchen Wang, Zhaojie Liu, Baolin Ye, Xiao Liang, Yanan Niu, Han Li, Wenwu Ou
- **Institution/Company:** Not listed on arXiv (see paper); author list suggests industrial recommender-system affiliation (unconfirmed from metadata).
- **Published:** 2026-12-21 (v3) | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.34300
- **Abstract (summary):** Ranking models evolved along feature interaction and sequence modeling, but separately, making joint optimization/co-scaling hard. UniMixer-V2 builds on UniMixer's unified framework: normalized UniMixer (nUniMixer) relaxes global/local mixing constraints; nUniMixer-Seq co-scales feature interaction and sequence modeling in one module; UI-nUniMixer-Seq architecture extends this.
- **Key innovations:**
  - Unified module for feature interaction + sequence modeling (removes pre/post-module misalignment).
  - nUniMixer normalization/constraint relaxation for mixing matrices.
  - Co-scaling design for sequential behaviors and non-sequential features.

### From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation
- **Authors (9):** Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao, Wenlin Zhang, Xialong Liu, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Institution/Company:** Not listed on arXiv (see paper). (Accepted at KDD 2027 per comments; code URL in arXiv record.)
- **Published:** 2026-12-21 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.35210
- **Abstract (summary):** Generative recommenders decide token-by-token but effects unfold over a session; uniform credit misattributes good/bad token decisions. S2T-PO traces each token in an item's semantic ID (SID) contribution to estimated long-term page value, enabling pathwise credit assignment.
- **Key innovations:**
  - Session-to-token pathwise credit assignment for generative recommendation RL/post-training.
  - Connects session-level long-term engagement feedback to SID-token decisions.
  - Preserves page-level advantage while redistributing credit within item SIDs.

### DNA: Unlocking Depth Scaling in CTR Models
- **Authors (17):** Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, Hanmo Xu, Chaoqun Song, et al.
- **Institution/Company:** Not listed on arXiv (see paper); Taobao search context mentioned in abstract.
- **Published:** 2026-11-19 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2611.25659
- **Abstract (summary):** Cross-attention makes long user behavior sequences practical for CTR (linear in sequence length), but deeper stacks plateau (Taobao search: 16→28 layers gives only +0.02 pt AUC). Bottleneck is KV side: each layer projects same sequence. DNA lets the behavior sequence evolve with depth.
- **Key innovations:**
  - Diagnoses depth-scaling plateau as fixed KV/sequence representation bottleneck.
  - Dual-stream Nexus Attention: request reads sequence, then behavior tokens attend to updated request and update themselves.
  - Targets industrial long-sequence CTR depth scaling.

### X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction
- **Authors (5):** Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-11-18 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2611.24283
- **Abstract (summary):** CTR needs persistent preferences + recent intent, but processing full histories per request is expensive. X-split ARGUS trains history compressor and online ranker end-to-end: compressor encodes past interactions into compact tokens computed offline and reused across candidates; online ranker cross-attends to compressed tokens and recent events.
- **Key innovations:**
  - Reusable offline-computed history tokens amortize long-history cost across candidate scoring.
  - End-to-end training with autoregressive click loss + distillation from teacher using uncompressed history.
  - Tunable trade-off: number of compressed tokens vs recent-history length.

### When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- **Authors (16):** Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, Yuhao Luo, Jinyuan Zhao, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang
- **Institution/Company:** Not listed on arXiv (see paper). (AAAI 2027 per comments.)
- **Published:** 2026-12-28 | **Categories:** cs.CV, cs.IR
- **arXiv:** https://arxiv.org/abs/2612.44930
- **Abstract (summary):** Multimodal ad generation needs coordinated image-title pairs; decoupled pipelines suffer weak synergy and unimodal reward bias. CoDiA jointly predicts ad titles and visual priors with an autoregressive planner, then conditions a diffusion renderer. Self-Evaluation Coordination (SEC) reuses the planner for self-evaluation.
- **Key innovations:**
  - Cooperative AR-planner + diffusion-renderer paradigm for image-title ad generation.
  - Shared multimodal semantic planning (title + visual priors) before rendering.
  - SEC self-evaluation to improve multimodal coordination / reduce unimodal bias.

### The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **Authors (14):** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma, et al.
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-28 | **Categories:** cs.CV, cs.IR
- **arXiv:** https://arxiv.org/abs/2612.44931
- **Abstract (summary):** Ad images in e-commerce search appear beside competing products, but existing generation ignores this context. Proposes context-aware ad image generation using historically co-displayed products as competitive context. A Context Modeling Module predicts target-dependent relevance, denoises/reweights context, builds a context memory, and extracts target-specific competitive features; a Context Comparative Strategist uses them.
- **Key innovations:**
  - Formulates "competitive context" as a first-class input for ad image generation.
  - Context memory + target-conditioned retrieval of competitive features.
  - Relevance-weighted multimodal context denoising.

### Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising
- **Authors (5):** Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Institution/Company:** Not listed on arXiv (see paper); deployed web-scale e-commerce ads system (AIRA).
- **Published:** 2026-12-12 | **Categories:** cs.AI
- **arXiv:** https://arxiv.org/abs/2612.19625
- **Abstract (summary):** LLMs can tailor PLA titles to query-relevant catalog attributes, but online LLM inference is too slow/costly for ad auctions. AIRA generates candidate titles offline, validates factual/brand integrity, indexes compact query-cohort shortlists (PASS), and selects final title online against exact query; original merchant title competes.
- **Key innovations:**
  - Offline-generate / online-select architecture for LLM title optimization under auction latency constraints.
  - PASS (PLA Asset-Centric Storage and Selection) for compact query-cohort shortlist indexing.
  - Safety/quality gates (factual + brand integrity) and baseline-competitive serving; reported significant click/long-click gains in A/B deployment (magnitudes withheld).

---

## 3) Agents / Games / RL

### RelShield: Maximally Permissive Shields for Tool-Using Agents over Relational Data
- **Authors (2):** Alejandro J. Mercado, Alessio Lomuscio
- **Institution/Company:** Not listed on arXiv (see paper). (Accepted to ICLR 2027 per comments.)
- **Published:** 2026-12-29 | **Categories:** cs.AI
- **arXiv:** https://arxiv.org/abs/2612.45692
- **Abstract (summary):** Tool-using agents can automate business processes but must satisfy requirements over relational data. Existing guardrails use simplified state views and may permit unsafe or block safe calls. RelShield synthesizes restrictions from first-order safety requirements over relational state, tool specs, legal initial states, and uncontrollable environment actions.
- **Key innovations:**
  - Shield synthesis over *relational* application state (not flattened state views).
  - Safety-game fixed-point characterization of a maximally permissive shield.
  - Handles uncontrollable environment actions and first-order safety specs.

### LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends
- **Authors (3):** Grigor Grigoryan, Cesar O. Diaz, Jordi Sanchez-Riera
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-28 | **Categories:** cs.CV
- **arXiv:** https://arxiv.org/abs/2612.45128
- **Abstract (summary):** Teamfights are central in League of Legends; general MLLMs lack domain knowledge for tactical esports analysis. LoL-GPT injects structured LoL knowledge into MLLMs via incremental training: entity detection, then semantic alignment for teamfight grounding with curated textual annotations, then downstream analysis (outcome prediction etc.).
- **Key innovations:**
  - Domain-knowledge injection for MLLM video/game understanding.
  - Incremental curriculum: entity detection -> teamfight semantic grounding -> tactical analysis.
  - Targets structured event detection + outcome/tactical reasoning in esports video.

### GATOR: What Makes Conversations Successful in Collaborative Navigation?
- **Authors (3):** Kourosh T. Baghaei, Dieter Pfoser, Antonis Anastasopoulos
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-28 | **Categories:** cs.CL
- **arXiv:** https://arxiv.org/abs/2612.45603
- **Abstract (summary):** Studies collaborative outdoor navigation where neither party knows the other's location. GATOR is a 2-player virtual Manhattan street-level game (guide sees route, tourist doesn't; text-only chat). 475 rounds/154 participants; chat annotations + logistic regression/SHAP relate early conversation features to success.
- **Key innovations:**
  - New collaborative navigation benchmark/dataset with asymmetric information and text-only coordination.
  - Early-conversation predictive features for task success (first 90s predictive).
  - Human communication analysis relevant to agent collaboration/navigation.

### Reelvolve: Recursively Self-Evolving Code-Video Agents
- **Authors (8):** Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- **Institution/Company:** Not listed on arXiv (see paper).
- **Published:** 2026-12-28 | **Categories:** cs.AI
- **arXiv:** https://arxiv.org/abs/2612.45391
- **Abstract (summary):** Code-video agents use 3D programs to stage scenes and render proxy videos guiding video foundation models, but face under-/over-following (timing vs appearance). Reelvolve recursively self-evolves code-video agents by using code not just for scene intent but to run controlled experiments and encode evolvable production strategies shared across tasks.
- **Key innovations:**
  - Self-evolving agent loop where code mediates controlled experiments between code/video models.
  - Treats production strategy (what code controls, how constraints conveyed) as evolvable/shared artifact.
  - Addresses code-to-video control allocation problem.

---

## Quick cross-cutting observations (tentative)

- **Systems-aware LLM adaptation:** LexA and DSparse both move bottlenecks by co-designing model behavior with memory/compute hierarchy (CPU-resident capacity; KV-cache retrieval for drafting). (single-source per paper)
- **RecSys convergence on "long context, but cheaper":** DNA, X-split Argus, and UniMixer-V2 all attack the cost/representation bottleneck of long behavior sequences from different angles (evolving KV stream, reusable compressed tokens, unified interaction+sequence module).
- **Generative/LLM-for-ads is deployment-constrained:** AIRA emphasizes offline generation + online safe selection; CoDiA/context-image papers emphasize multimodal coordination and competitive context. (different problem layers)
- **Evaluation/auditing theme:** PACA and "RL Can Be Unscrambled" both argue benchmark/log claims can misrepresent what training actually optimized.

## Sources / provenance
- arXiv API queries (2026-12-30): `cat:cs.CL OR cat:cs.AI OR cat:cs.LG` (recent); `all:recommendation AND (all:sequential OR all:CTR OR all:advertising)`; `all:game AND (all:agent OR all:reinforcement learning OR all:LLM)`; `all:"click-through rate" AND all:prediction`.
- Raw API XML/parsed JSON were fetched to `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/` during this run (temporary; may be deleted).
