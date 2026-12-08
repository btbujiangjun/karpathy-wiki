---
title: "arXiv Daily Report (2026-12-07) - AI, LLMs, Recommendation, Advertising, CTR, Sequential Modeling, Games"
type: synthesis
created: 2026-12-07
updated: 2026-12-07
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, post-training, attention, recommendation, advertising, ctr, sequential-modeling, time-series, games, daily-digest]
---

# arXiv Daily Report (2026-12-07)

> **Query time**: 2026-12-07 (Monday). `websearch` was unavailable ("Web search cancelled"), so this report was built from the live arXiv Export API (`https://export.arxiv.org/api/query`) plus PDF page 1 for affiliations.
>
> **Window**: arXiv has no submissions dated 2026-12-05, 2026-12-06 or 2026-12-07 (weekend: `submittedDate` day queries all return 0). The freshest batch is **2026-12-04** (freshest submission 2026-12-04T14:13:15Z, `2612.07530`); in the 2026-12-04 to 2026-12-07 range the API reports cs.AI 47, cs.LG 41, cs.CL 12 and cs.IR 3 (by primary listing). The sibling [[synthesis/2026-12-07/arxiv-paper-check|2026-12-07 ArXiv Paper Check]] independently notes that the 2026-12-04 batch became visible today (the 2026-12-05/06 checks saw none of it). The six selected papers dated 2026-12-03 are recent leftovers not yet in the wiki, added to fill the recommendation/advertising/CTR/games lanes.
>
> **Method**: 12 Export-API lanes (`cat:cs.AI`, `cs.CL`, `cs.IR`, `cs.LG`, `cs.GT`, `cs.MA` + keyword sweeps advertising, click-through rate, CTR prediction, sequential recommendation, recommender, large language model), newest-first, 100-200 results per lane, 5 s between calls after HTTP 429 retries -> **1,927 unique papers**. Deduplicated by base arXiv ID against **11,643 IDs** already present in `wiki/**/*.md` -> 1,331 new to the wiki; 25 curated below. **Affiliations** are from PDF page 1 (PyMuPDF), never inferred. **Abstracts are verbatim from arXiv**; **key innovations are my summary**, not the authors'. **Numbers are author-reported, not independently reproduced.** No full-text audit.


## Summary

- **AI / LLMs (12)**: MiniMax Sparse Attention 2; cost-aware LLM routing taxonomy; InterLat editable reasoning workspaces; CORE-MAS recoverable agent memory; critical batch size for GRPO; ReLPO for AR-diffusion RL; CASE competence-boundary post-training; CoEvo-RSI model-harness co-evolution; CED-Loop depth looping; GraphGram embedding compression; a refusal-suspicion circuit; RednoteMT technical report.
- **Recommendation (3)**: enterprise MCP tool ranking (PayPal); UADT uplift-aware marketing allocation (DiDi); EmojiCorpusAnalyzer retrieval workbench.
- **Advertising (1)**: matchdependent-valuation mechanism design (Google Research / Stanford), an auction-theory paper rather than ad serving.
- **CTR (0)**: no new dedicated CTR-prediction paper in the window - honest thin note in section D.
- **Sequential Modeling (4)**: UseCast TSFM deployment benchmark; LaCQF conformal quantile forecasting; DREP diffusion-state anomaly detection; Hybrid ACNs.
- **Games (5)**: JoyTwin real-time 3D game agent (Microsoft Research); StyleDT play-style Decision Transformer; EventGate live Counter-Strike win-probability scheduling; chess tandem training; decentralized Q-learning in Markov potential games.

## Coverage

| Lane | Papers here | Freshest in lane | Note |
|------|------------|------------------|------|
| AI / LLMs | 12 | 2026-12-04 | dense 2026-12-04 batch |
| Recommendation | 3 | 2026-12-04 | cs.IR thin (3 in window); 2 of 3 dated 2026-12-03 |
| Advertising | 1 | 2026-12-04 | mechanism design, no ad-serving paper |
| CTR | 0 | - | no new CTR paper; see section D |
| Sequential Modeling | 4 | 2026-12-04 | time series + architecture |
| Games | 5 | 2026-12-04 | 3 game-AI, 1 chess-reasoning, 1 game-theory |

Total: **25 papers**, all new to the wiki.


## A. AI / LLMs (12)

### 1. MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

- **arXiv**: [2612.07395](https://arxiv.org/abs/2612.07395) . [PDF](https://arxiv.org/pdf/2612.07395)
- **Date**: 2026-12-04
- **Authors**: Xunhao Lai; Vito Zhang; Yufeng Yang; Weiqi Xu; Xiaoyu He; Xiaolong Li; Yanxi Wu; Haichao Zhu; Qingliang Zhang; Da Chen; Zihang Ma; Xingyi Han; Yulong Ao; Songquan Zhu; Jinkai Hu; Zhaowu Pan; Zekun Li; Jiayao Li; Ziyao Ren; Simin Xiong; Jingkai Zhou; Haohai Sun; Pengyu Zhao
- **Institution/Company**: MiniMax; Peking University; Zhejiang University; Tsinghua University; Hangzhou Dianzi University
- **Categories**: cs.LG, cs.AI, cs.CL . **Comment**: 52 pages, 29 figures
- **Abstract**: Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is co-designed with these hardware constraints. The Main Branch introduces a shared-KV MQA with expanded query heads and larger head dimensions, which elevates arithmetic intensity, amortizes softmax exponential costs, and enables fine-grained block selection. The Index Branch scores blocks by a simple maximum over multi-head logits using only low-precision matrix multiplications and max reductions, and compresses its keys with a learned softmax pooling. A 2-layer lookahead further feeds each indexer from earlier hidden states, moving index scoring and KV loading off the critical path and enabling full KV-cache offloading during decoding. On the systems side, we develop highly efficient kernels for sparse attention, Top-k selection, and the KL loss that achieve high hardware utilization. For training, our context-parallel system, MagiSparse, balances causal workloads and overlaps mask-aware, hierarchical KV communication with computation at low compute-unit cost. Deployed in every attention layer of MiniMax-M4, MSA2 reduces the per-token, per-layer KV cache by 4 times over MiniMax-M3 and achieves 4.48 times and 8.00 times the sparse attention TFLOP/s of MSA in FP8 prefill and decoding.
- **Key innovations**:
  - Co-designs sparse attention with GPU hardware constraints: shared-KV MQA with expanded query heads and larger head dimensions raises arithmetic intensity, amortizes softmax-exponential cost and enables fine-grained block selection.
  - The Index Branch scores blocks by a max over multi-head logits using only low-precision matmuls and max reductions, compresses keys with learned softmax pooling, and a 2-layer lookahead feeds each indexer from earlier hidden states, moving index scoring and KV loading off the critical path and enabling full KV-cache offloading during decoding.
  - Efficient kernels for sparse attention, Top-k selection and KL loss; MagiSparse context-parallel training overlaps mask-aware hierarchical KV communication with compute. Deployed in every attention layer of MiniMax-M4: 4x per-token per-layer KV cache reduction vs MiniMax-M3 and 4.48x/8.00x the sparse-attention TFLOP/s of MSA in FP8 prefill/decoding (author-reported).

### 2. Three Types of Cost-Aware LLM Routing

- **arXiv**: [2612.07500](https://arxiv.org/abs/2612.07500) . [PDF](https://arxiv.org/pdf/2612.07500)
- **Date**: 2026-12-04
- **Authors**: Guannan Lai; Gelin Bian; Jun-Peng Jiang; Han-Jia Ye
- **Institution/Company**: Nanjing University (School of Artificial Intelligence; National Key Laboratory for Novel Software Technology)
- **Categories**: cs.AI
- **Abstract**: Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilities and inference costs without modifying model parameters. However, existing cost-aware routing methods often address different economic needs but are described in similar terms and evaluated using similar metrics, making fair comparisons between methods difficult. Here, from an economic perspective, we identify three fundamental types of cost-aware LLM routing according to how inference resources are valued, constrained, and allocated: marginal-cost routing (MCR), individual-cost routing (ICR), and aggregate-cost routing (ACR). MCR weighs quality gains against additional costs, ICR seeks the best response quality within individual budgets, and ACR allocates a shared budget across queries to achieve the best overall response quality. We establish a unified evaluation framework that considers prediction accuracy, quality--cost trade-offs, and metrics tailored to each routing type. Through systematic experiments with eight routing methods using financial costs and estimated energy consumption, we show that methods with similar quality--cost frontiers can differ considerably in how well they meet specific cost objectives. We further characterize the mathematical properties and relationships of the three routing types, identify their conditions of equivalence, and analyze how prediction errors affect routing decisions. Our work aims to restructure the field of cost-aware LLM routing by clarifying its fundamental problems and guiding the design, selection, and evaluation of routing methods according to real-world needs.
- **Key innovations**:
  - Gives an economic taxonomy of cost-aware LLM routing by how inference resources are valued, constrained and allocated: marginal-cost routing (MCR), individual-cost routing (ICR) and aggregate-cost routing (ACR).
  - Builds a unified evaluation framework covering prediction accuracy, quality-cost trade-offs and type-specific metrics, and runs systematic experiments with eight routing methods using financial costs and estimated energy consumption.
  - Characterizes mathematical properties and equivalence conditions of the three routing types and how prediction errors affect routing decisions; shows methods with similar quality-cost frontiers can differ considerably in meeting a specific cost objective.

### 3. InterLat: Editable and Composable Reasoning Workspaces with Dependency-Driven Local Re-execution

- **arXiv**: [2612.07510](https://arxiv.org/abs/2612.07510) . [PDF](https://arxiv.org/pdf/2612.07510)
- **Date**: 2026-12-04
- **Authors**: Qun Xu; Wenhao Liu
- **Institution/Company**: Shanghai DianJi University (School of Business)
- **Categories**: cs.AI . **Comment**: 22 pages, 7 figures, 9 tables
- **Abstract**: Editing a completed reasoning state is hard because a compressed trace has no addressable field: a change forces regeneration or stale values. InterLat represents reasoning as an editable node-level workspace $W=(G,Z)$. A dependency graph binds variable identity and computation order, each node stores an explicit value, and an edit re-executes only the descendants of the edited node. Values come from canonicalized text via a calibrated digit readout; operators are fitted on node truth from 300 graphs. The arithmetic layer is representation-agnostic: Qwen features, raw token embeddings, one-hot digits, and a fixed random vector all answer all 10,800 edits exactly, so the model is not required for arithmetic. On 5,400 branch graphs the edits are exact for three seeds, both edit orders, and 500 twenty-edit trajectories. Local execution pays off after the second cached edit and the fifth uncached GPU edit; private-edit speedup grows from 3.74$\times$ at 20 branches to 8.19$\times$ at 100. On Belief-R a neural instantiation reaches BREU 0.362 (copying: 0.314; rule solver: 0.506); fusion reaches 0.514 without a significant gain. On hotel bills from independent MultiWOZ utterances, with a rule front-end, learned and symbolic workspaces return identical bills and 34/48 trajectories are exact; pairing a Qwen3-1.7B field-extraction front-end with the workspace raises full-trajectory accuracy from 16/48 to 29/48 (McNemar p=0.007) and matches an 8B chain-of-thought baseline (28/48), although single-step accuracy is 158/192 versus 164/192. The symbolic executor is an oracle; the contribution is a representation-agnostic workspace with exact, width-scaling local re-execution.
- **Key innovations**:
  - Represents a completed reasoning trace as an editable node-level workspace W=(G,Z): a dependency graph binds variable identity and computation order, each node stores an explicit value, and an edit re-executes only the descendants of the edited node.
  - Values are read from canonicalized text by a calibrated digit readout and operators are fitted on node truth from 300 graphs; the arithmetic layer is representation-agnostic (Qwen features, raw token embeddings, one-hot digits and a fixed random vector all answer all 10,800 edits exactly).
  - Local execution pays off after the 2nd cached edit / 5th uncached GPU edit, with private-edit speedup growing from 3.74x at 20 branches to 8.19x at 100; on MultiWOZ hotel bills, a Qwen3-1.7B extraction front-end plus the workspace raises full-trajectory accuracy from 16/48 to 29/48 (McNemar p=0.007), matching an 8B chain-of-thought baseline.

### 4. CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents

- **arXiv**: [2612.07503](https://arxiv.org/abs/2612.07503) . [PDF](https://arxiv.org/pdf/2612.07503)
- **Date**: 2026-12-04
- **Authors**: Qun Xu; Wenhao Liu
- **Institution/Company**: Shanghai DianJi University (School of Business)
- **Categories**: cs.AI . **Comment**: 27 pages, 8 figures, 17 tables
- **Abstract**: Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), which evaluates memory placement by the survival of sufficient evidence paths under storage budgets and access permissions. CORE-MAS implements this objective through three coordinated mechanisms: TW-Hyper represents task evidence as provenance-annotated AND/OR structures; CWRA allocates records and evidence bundles by their fault-weighted coverage gain; ECCR verifies retrieved records and performs one targeted retrieval round to recover stored evidence omitted from the initial responses. On a controlled procurement benchmark, CORE-MAS improves fault-weighted task accuracy over replication-based and task-aware baselines by 12.9--23.5 percentage points with Qwen3-4B and 13.0--28.8 points with deepseek-chat across the two evaluated budgets (no-fault plus the three amnesia conditions averaged); excluding the near-no-op compliance loss, the gain over frequency replication at the 80% budget is 21.8 / 26.0 points. At the 80% budget its estimated gains over traditional single-copy placement are 5.2 and 2.8 points; at the 100% budget its accuracy is within one point of the oracle-informed reference. Ablations identify the combined bundle and local search procedure and cross-agent recovery as the main contributors; scalability, permission controls, and two adapted real benchmarks examine how these gains depend on the storage setting and evidence representation.
- **Key innovations**:
  - Formulates task-capability-recoverable collective memory (TCRM): memory placement is judged by whether sufficient evidence paths survive under storage budgets and access permissions.
  - Three mechanisms: TW-Hyper represents task evidence as provenance-annotated AND/OR structures; CWRA allocates records and evidence bundles by fault-weighted coverage gain; ECCR verifies retrieved records and performs one targeted retrieval round to recover evidence omitted from initial responses.
  - On a controlled procurement benchmark, +12.9-23.5 points over replication-based and task-aware baselines with Qwen3-4B and +13.0-28.8 points with deepseek-chat (averaged across no-fault plus three amnesia conditions and two budgets); at the 80% budget, +21.8/26.0 points over frequency replication excluding the near-no-op compliance loss, and within one point of the oracle-informed reference at 100% (author-reported).

### 5. Critical Batch Size for LLM Policy Optimization

- **arXiv**: [2612.07110](https://arxiv.org/abs/2612.07110) . [PDF](https://arxiv.org/pdf/2612.07110)
- **Date**: 2026-12-04
- **Authors**: Rachit Bansal; Clara Mohri; Natalie Abreu; David Alvarez-Melis; Sham Kakade
- **Institution/Company**: Kempner Institute at Harvard University
- **Categories**: cs.LG . **Comment**: 26 pages, 12 figures, 9 tables
- **Abstract**: Policy optimization has become the dominant post-training technique for large language models, but it is computationally expensive. In pretraining, the critical batch size (CBS) characterizes the limit of efficient batch scaling: below this scale, increasing the batch size yields approximately proportional reductions in the training steps needed to reach a target performance. However, CBS remains poorly understood in LLM policy optimization, where batch size depends on both the number of prompts and the number of generations per prompt, and the objective changes with the policy. We provide theoretical and empirical insights into the CBS for LLM policy optimization, specifically for on-policy GRPO. Our theoretical framework decomposes gradient noise into between-prompt and within-prompt components, suggesting that increasing the number of prompts reduces both sources of noise, whereas increasing the number of generations per prompt reduces only the latter. Empirically, we find that, as in pretraining, the number of training steps needed to reach a target performance scales approximately inversely with batch size below the CBS. Scaling prompts sustains this relationship to substantially larger batch sizes than scaling generations per prompt. We further characterize learning-rate scaling, how CBS evolves over training, the effects of advantage estimation noise and KL regularization.
- **Key innovations**:
  - Decomposes GRPO gradient noise into between-prompt and within-prompt components: adding prompts reduces both, while adding generations per prompt reduces only the within-prompt part.
  - Empirically reproduces the pretraining-style regime where steps-to-target scales approximately inversely with batch size below the critical batch size (CBS), and shows scaling prompts sustains this to substantially larger batches than scaling generations per prompt.
  - Characterizes learning-rate scaling, how CBS evolves over training, and the effects of advantage-estimation noise and KL regularization.

### 6. ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models

- **arXiv**: [2612.06768](https://arxiv.org/abs/2612.06768) . [PDF](https://arxiv.org/pdf/2612.06768)
- **Date**: 2026-12-04
- **Authors**: Junde Wu; Jiayuan Zhu; Minhao Hu; Weixiang Shen; Fenglin Liu; Jiazhen Pan; Qirong Ho; Min Xu
- **Institution/Company**: University of Oxford; Technical University of Munich; Stanford University; Mohamed bin Zayed University of Artificial Intelligence (MBZUAI); Carnegie Mellon University
- **Categories**: cs.AI
- **Abstract**: Autoregressive (AR)--diffusion hybrid language models combine revisable latent refinement with irreversible token realization, creating a distinct challenge for reinforcement learning (RL) post-training in assigning outcome credit across both forms of decision making. We observe that hybrid generation naturally induces a \emph{native relaxation hierarchy}. Each partially resolved state defines a completion fiber containing all terminal sequences consistent with its committed tokens, while its unresolved latent state determines a continuation distribution over this fiber. Latent refinement reshapes this distribution while preserving possible completions, whereas autoregressive realization progressively contracts the fiber toward a single discrete output. Building on this structure, we introduce \textsc{ReLPO} (\textbf{Resolution-Lifted Policy Optimization}), which propagates terminal outcome information through the hierarchy using a \emph{Resolution-Lifted Outcome Value} (RLOV). RLOV defines a soft potential over partially resolved states and is learned from completed rollouts and terminal verifier rewards through a consistency relation spanning both refinement and resolution transitions. The resulting shared potential guides continuous latent refinement and autoregressive realization through a coupled policy improvement operator, allowing terminal outcomes to coordinate refinement, deferral, and token commitment throughout generation. Across eight mathematical reasoning and code-generation benchmarks, \textsc{ReLPO} improves the shared Evo backbone. Using separate potentials for the two branches reaches 57.7 under matched capacity, demonstrating the benefit of coupling refinement and realization through a shared potential. Under a unified protocol across six diffusion and AR--diffusion backbones, \textsc{ReLPO} improves every model.
- **Key innovations**:
  - Observes that AR-diffusion hybrid generation induces a native relaxation hierarchy: a partially resolved state defines a completion fiber, latent refinement reshapes the distribution over the fiber while autoregressive realization contracts it toward a single discrete output.
  - Introduces a Resolution-Lifted Outcome Value (RLOV), a soft potential over partially resolved states learned from completed rollouts and terminal verifier rewards through a consistency relation spanning both refinement and resolution transitions.
  - The shared potential drives a coupled policy improvement operator coordinating refinement, deferral and token commitment; improves the shared Evo backbone across eight math/code benchmarks (separate branch potentials reach 57.7) and improves every model under a unified protocol across six diffusion and AR-diffusion backbones (author-reported).

### 7. Learning at and Beyond the Competence Boundary for On-Policy Post-Training

- **arXiv**: [2612.06757](https://arxiv.org/abs/2612.06757) . [PDF](https://arxiv.org/pdf/2612.06757)
- **Date**: 2026-12-04
- **Authors**: Yilei Zhao; Wentao Zhang; Xuan Wang; Lei Xiao; Wei Yang Bryan Lim
- **Institution/Company**: Nanyang Technological University (College of Computing and Data Science); Alibaba Group
- **Categories**: cs.LG, cs.AI
- **Abstract**: On-policy post-training adapts learning to a model's current behavior, while adaptive curriculum learning adjusts task selection to its evolving competence. Yet adapting responses and selecting from existing tasks still leaves a critical gap: persistent failures reveal capability deficits but do not by themselves create the new practice needed to overcome them. To address this gap, we propose CASE, a Competence-Aware Selection with Error-targeted generation framework for adaptive on-policy post-training. CASE adapts both the response and task distributions: at each round, it retains tasks near the student's current competence boundary and uses a teacher agent to diagnose recurring failures and generate verified intermediate problems targeting the underlying weaknesses. The student then learns from freshly sampled responses on the selected and generated tasks using group relative policy optimization with executable rewards. We evaluate CASE with Qwen-3.5-9B across code, math, and finance, including analyses of task selection, error-targeted generation, and teacher choice. The results show complementary gains from selection and generation, with an average pass@1 improvement of 7.69 percentage points over the base model on out-of-domain benchmarks.
- **Key innovations**:
  - Competence-Aware Selection with Error-targeted generation: each round keeps tasks near the student's competence boundary and uses a teacher agent to diagnose recurring failures and generate verified intermediate problems targeting the underlying weaknesses.
  - Adapts both the response and task distributions (not just selecting from existing tasks); the student learns from freshly sampled responses on selected and generated tasks with GRPO and executable rewards.
  - Evaluated with Qwen-3.5-9B on code, math and finance: selection and generation give complementary gains, with an average +7.69 pass@1 points over the base model on out-of-domain benchmarks (author-reported).

### 8. CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution

- **arXiv**: [2612.06756](https://arxiv.org/abs/2612.06756) . [PDF](https://arxiv.org/pdf/2612.06756)
- **Date**: 2026-12-04
- **Authors**: Junde Wu; Jiayuan Zhu; Minhao Hu; Weixiang Shen; Fenglin Liu; Jiazhen Pan; Qirong Ho; Min Xu
- **Institution/Company**: University of Oxford; Technical University of Munich; Stanford University; Mohamed bin Zayed University of Artificial Intelligence (MBZUAI); Carnegie Mellon University
- **Categories**: cs.AI
- **Abstract**: LLM-based agents now often couple a foundation model with an execution harness that determines what the model observes and how its actions are carried out. Recent work has begun enabling agents to self-improve their own harnesses. However, evolving the harness alone can create a growing mismatch between the model and its execution interface. Recursive co-evolution addresses this asymmetry by updating both components iteratively, yet existing approaches struggle over long horizons in that feeding every trajectory to both updates introduces excessive noise and can cause collapse, while hand-crafted attribution rules become misaligned as the system evolves and cause performance to saturate. We introduce CoEvo-RSI, a Recursive Self-Improvement framework proposed for long-horizon model--harness co-evolution. CoEvo-RSI scores each task for a receiving component based on the measured effect of the counterpart's latest update and a failure attribution weighted by the outcomes of prior interventions. Across 40 rounds on four benchmarks, CoEvo-RSI continues to improve as several published allocation strategies plateau or decline, and consistently outperforms existing co-evolution and RSI methods, achieving state-of-the-art performance in recursive model--harness co-evolution.
- **Key innovations**:
  - Scores each task for a receiving component from the measured effect of the counterpart's latest update plus a failure attribution weighted by the outcomes of prior interventions, instead of feeding every trajectory to both updates.
  - Targets long-horizon model-harness co-evolution, where shared trajectory updates add noise and can collapse, while hand-crafted attribution rules become misaligned and saturate.
  - Across 40 rounds on four benchmarks, continues improving where several published allocation strategies plateau or decline, and consistently outperforms existing co-evolution and RSI methods (author-reported SOTA claim).

### 9. CED-Loop: Depth Looping for Memory-Bound Decoder Inference

- **arXiv**: [2612.07005](https://arxiv.org/abs/2612.07005) . [PDF](https://arxiv.org/pdf/2612.07005)
- **Date**: 2026-12-04
- **Authors**: Xinyu Nan; Zinan Wang; He Huang; Zhiyuan Lin; Zhenzhe Sun; Peng Geng
- **Institution/Company**: ZTE Corporation, Shenzhen, China
- **Categories**: cs.AI
- **Abstract**: Long-context agentic inference increasingly relies on prefill-decode (PD) disaggregation to separate compute-bound prefill from memory-bound decode. While the Causal Encoder-Decoder (CED) architecture halves prefill computation by splitting the model into an encoder and a decoder that reuses the encoder's global KV cache, it introduces a bandwidth-bound prefill tail where full model weights are read for very few tokens. Conversely, Looped Transformers compress parameter storage by a factor of r via in-place weight reuse without changing logical FLOPs, shrinking the resident weight footprint and easing memory-movement bottlenecks. Together, looping and CED naturally complement each other to boost overall serving throughput. To overcome this memory-movement bottleneck, we propose CED-Loop, a hybrid architecture that trades decoder parameters for recurrent iterations. Specifically, CED-Loop consolidates independent decoder layers into fewer physical blocks executed r times in place, cutting distinct decoder parameters by roughly r-fold while preserving logical depth and per-token FLOPs. To prevent iterative collapse into uniform repetition, each step integrates dedicated normalizations, residual scalers, and a shared loop embedding. Furthermore, a single global KV projection computed at the encoder-decoder boundary is reused across all blocks and iterations. This collapses the KV cache from a dense, layer-proportional state into a single global cache plus bounded local windows, rendering KV memory invariant to r. Despite achieving significant reductions in KV cache and memory footprint compared to non-looped and dense models, CED-Loop maintains on-par training behavior and evaluation results, exhibiting no noticeable degradation in either model quality or convergence.
- **Key innovations**:
  - Trades decoder parameters for recurrent iterations: independent decoder layers are consolidated into fewer physical blocks executed r times in place, cutting distinct decoder parameters roughly r-fold while preserving logical depth and per-token FLOPs.
  - Prevents iterative collapse with dedicated normalizations, residual scalers and a shared loop embedding; a single global KV projection computed at the encoder-decoder boundary is reused across all blocks and iterations, making KV memory invariant to r.
  - Reports significant KV-cache and memory-footprint reductions versus non-looped and dense models while maintaining on-par training behavior and evaluation results (author-reported).

### 10. GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs

- **arXiv**: [2612.07240](https://arxiv.org/abs/2612.07240) . [PDF](https://arxiv.org/pdf/2612.07240)
- **Date**: 2026-12-04
- **Authors**: Chenyang Zhao
- **Institution/Company**: Computer Network Information Center, Chinese Academy of Sciences
- **Categories**: cs.CL, cs.AI
- **Abstract**: A pretrained language model stores a separate input vector for each token, including tokens that share much of their spelling. We present GraphGram, which reconstructs selected input rows from exact token spellings while keeping the tokenizer and decoder fixed. When two token spellings share a constituent built from the same ordered parts, their graphs reuse its hidden representation. On Qwen3.8-27B, the selected dense ASCII/Latin rows occupy 35.5 times as many bytes as the complete GraphGram export when a graph isomorphism network composes the byte-pair encoding graph. With this replacement, mean perplexity on held-out WikiText-103 rises by 7.0% over the unchanged model across 5 independently trained fits. CARVQ, which uses residual quantization and a learned correction, achieves higher mean row cosine similarity than GraphGram on the same rows. The ranking reverses on held-out text: the frozen decoder has higher mean perplexity with CARVQ (11.58) than with GraphGram (10.96).
- **Key innovations**:
  - Reconstructs selected input-embedding rows from exact token spellings while keeping the tokenizer and decoder fixed; spellings sharing an ordered constituent reuse its hidden representation via a graph isomorphism network over the BPE graph.
  - On Qwen3.8-27B, the selected dense ASCII/Latin rows occupy 35.5x the bytes of the complete GraphGram export; with the replacement, mean held-out WikiText-103 perplexity rises 7.0% over the unchanged model across five independently trained fits.
  - Compares with CARVQ (residual quantization plus a learned correction): CARVQ has higher mean row cosine similarity but worse held-out perplexity (11.58 vs 10.96), showing row-similarity rankings can reverse on held-out text.

### 11. Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models

- **arXiv**: [2612.07331](https://arxiv.org/abs/2612.07331) . [PDF](https://arxiv.org/pdf/2612.07331)
- **Date**: 2026-12-04
- **Authors**: Keuntae Kim; Yong Suk Choi
- **Institution/Company**: Hanyang University, Seoul, Republic of Korea (Department of Computer Science)
- **Categories**: cs.AI
- **Abstract**: That a refused attack colours later answers is expected of a model that reads the whole conversation; what carries it forward inside the model, and whether its cost can be removed without losing its protection, is unknown. Here we trace this carry-over to a compact neural circuit in eight open-weight models. After a harmful request or jailbreak attempt is refused, the same user's later harmless requests are refused more often, in real and in controlled conversations. The cause is a suspicion of the user, inferred from the user's actions rather than from their statements about themselves, that leaves the representation of the new request unchanged. A few attention heads that read past user turns drive late-layer neurons that shift every request towards refusal where the answer is produced, and excess refusals after real jailbreak attempts pass through the same site. The suspicion is also a defence: in Llama models it lies along the direction that refuses jailbreaks which split a harmful goal into harmless-looking steps. Resetting only the subspace that holds it restores harmless answers where the defence lies elsewhere, and checking the model's own output restores the defence where it does not. Over-refusal and protection against decomposed attacks can thus be one internal quantity, and locating it is what allows the cost to be removed without giving up the protection.
- **Key innovations**:
  - Traces post-refusal carry-over to a compact circuit in eight open-weight models: after a refused harmful request or jailbreak, the same user's later harmless requests are refused more often, driven by suspicion inferred from the user's actions rather than statements, without changing the new request's representation.
  - A few attention heads that read past user turns drive late-layer neurons shifting every request toward refusal at the point of answer production; excess refusals after real jailbreak attempts pass through the same site.
  - Suspicion is also a defence: in Llama models it lies along the direction that refuses jailbreaks split into harmless-looking steps; resetting only that subspace restores harmless answers where the defence lies elsewhere, while checking the model's own output restores the defence where it does not.

### 12. RednoteMT:Technical Report

- **arXiv**: [2612.06874](https://arxiv.org/abs/2612.06874) . [PDF](https://arxiv.org/pdf/2612.06874)
- **Date**: 2026-12-04
- **Authors**: Linjuan Wu; Yiwen Qiu; Ye Guo; Xinze Lyu; Dingming Li; Zhongyi Sang; Hui Yao; Xing Yue; Zhe Xue; Fei Zhao; Mu Chuan; Yao Hu; Xiaobo Wang; Weiming Lu; Jun Xiao; Yongliang Shen
- **Institution/Company**: Xiaohongshu Inc; Zhejiang University
- **Categories**: cs.CL
- **Abstract**: Social media translation requires preserving cultural meaning, emotional tone, and communicative intent under incomplete context and continually evolving language, making both translation and its evaluation challenging.We present RednoteMT, a model family and development framework that uses cultural effectiveness as a shared objective for evaluation, data construction, post-training, and inference.The framework combines Agent Judger, a domain-specific evaluator augmented with adaptive cultural knowledge retrieval, and Agent Translation, a pluggable workflow in which models decide whether to retrieve external evidence before producing a translation.Building on this framework, we train RednoteMT-pro from GLM-5 (744B-A40B) through supervised fine-tuning and group relative policy optimization, and RednoteMT from Qwen3.6-27B through agentic supervised fine-tuning on refined trajectories covering retrieval decisions, tool use, and evidence-informed translation.On CUE-MT, a human-evaluated set of 980 social media translation examples, RednoteMT-pro achieves state-of-the-art performance among the large models evaluated, with a culturally ineffective translation rate of 4.49%, tied with Kimi-K3.The 27B RednoteMT model achieves a 5.82% culturally ineffective translation rate in non-thinking mode. Together, the two models target a balance between cultural effectiveness and inference efficiency through complementary model scales and training strategies.
- **Key innovations**:
  - Makes cultural effectiveness a shared objective for evaluation, data construction, post-training and inference: Agent Judger is a domain-specific evaluator with adaptive cultural knowledge retrieval, and Agent Translation is a pluggable workflow that decides whether to retrieve external evidence before translating.
  - RednoteMT-pro is trained from GLM-5 (744B-A40B) via SFT + GRPO; the 27B RednoteMT is trained from Qwen3.6-27B via agentic SFT on refined trajectories covering retrieval decisions, tool use and evidence-informed translation.
  - On CUE-MT (980 human-evaluated social-media translation examples), RednoteMT-pro reports a 4.49% culturally ineffective translation rate, SOTA among the evaluated large models and tied with Kimi-K3; the 27B model reports 5.82% in non-thinking mode (author-reported).


## B. Recommendation (3)

### 13. Ranking Beyond Retrieval: Bounded Personalization, LLM Reranking and Exact-Name Resolution for Enterprise MCP Tool Discovery

- **arXiv**: [2612.06553](https://arxiv.org/abs/2612.06553) . [PDF](https://arxiv.org/pdf/2612.06553)
- **Date**: 2026-12-03
- **Authors**: Olympia Saha; Suraj Arulmozhi; Srinivasan Manoharan
- **Institution/Company**: PayPal, Inc.
- **Categories**: cs.IR
- **Abstract**: Enterprise gateways for the Model Context Protocol (MCP) expose thousands of tools behind one endpoint, so LLM agents must find tools by search. Our earlier work, SCOUT, showed that hybrid sparse and dense retrieval cuts tool-schema tokens by about 99%, but the right tool is often in the candidate list without being first. This paper describes what we added after retrieval in a production gateway fronting 255 MCP servers (205 active, 3,021 tools), evaluated on a 50-query benchmark over a 2,264-tool registry snapshot. First, bounded personalization: an earlier usage boost, on a scale far larger than the gaps between fused ranks, pushed habitual tools above the correct one. Restricting the boost to the retrieval top 20 and capping it at 6% of the best fused score raised Hit@1 from 36% to 74% (20 queries gained, 1 lost; exact McNemar p < 1e-4). Second, an LLM predicate reranker answers one yes/no relevance question per candidate, and its order is fused with the retrieval order by reciprocal rank fusion. It raised Hit@1 from 74% to 86% with no query ranked lower (p = 0.031) at a median added latency of 324 ms. Fusion kept the gain stable across instruction wordings, while the reranker alone varied between 50% and 88%. The same model scanning all 2,264 tools without retrieval reached only 57% expected Hit@1 at about 100 times the tokens. Third, exact-name resolution lets an agent that already knows a tool skip search. Fourth, tool descriptions must stay byte-identical across calls, because clients key permission grants and prompt caches on that text. Fifth, discovery does not depend on sign-in; execute_tool returns a user-scoped sign-in link when needed. Logs of about 29,000 executions by 1,424 people show agents ran the first search result in 52% of executions after a search, and 64% of executions in the overlapping period used exact names rather than search.
- **Key innovations**:
  - Post-retrieval layers for a production MCP gateway (255 servers, 205 active, 3,021 tools; 50-query benchmark over a 2,264-tool snapshot): bounded personalization restricted to the retrieval top 20 and capped at 6% of the best fused score raises Hit@1 from 36% to 74% (McNemar p<1e-4).
  - An LLM predicate reranker (one yes/no relevance question per candidate) fused with retrieval order by reciprocal rank fusion raises Hit@1 from 74% to 86% with no query ranked lower (p=0.031) at 324 ms median added latency; fusion stays stable across instruction wordings while the reranker alone varies between 50% and 88%.
  - Scanning all 2,264 tools without retrieval reaches only 57% expected Hit@1 at ~100x the tokens; adds exact-name resolution, byte-identical descriptions (permission grants and prompt caches key on them) and sign-in-independent discovery; logs of ~29,000 executions by 1,424 people show agents ran the first search result in 52% of post-search executions and used exact names in 64% of executions in the overlapping period.

### 14. UADT: Uplift-Aware Decision Transformer for Budget-Constrained Sequential Marketing Incentive Allocation

- **arXiv**: [2612.05359](https://arxiv.org/abs/2612.05359) . [PDF](https://arxiv.org/pdf/2612.05359)
- **Date**: 2026-12-03
- **Authors**: Zixing Shi; Yilei Zhao; Hua Wei; Shijiao Yu; Peng Li; Tianzhu Wei; Junjun Zhang
- **Institution/Company**: DiDi Chuxing, Beijing, China; Inner Mongolia University, Hohhot, China
- **Categories**: cs.LG
- **Abstract**: Budget-constrained marketing incentive allocation on financial platforms requires repeated decisions under limited resources while accurately distinguishing users' inherent value from intervention-induced incremental gains. Existing causal marketing methods typically treat each marketing opportunity independently and cannot capture the long-term effects of historical interactions. Sequence-based methods often rely on observed returns as policy-learning signals, which may conflate inherent value with intervention-induced gains. To address these limitations, we propose an innovative framework, Uplift-Aware Decision Transformer (UADT), which is designed for budget-constrained sequential marketing incentive allocation. UADT first constructs a Sequential Causal Uplift model to estimate action-specific potential revenues and historical action propensities. It then computes incremental revenues relative to no intervention and accumulates them into uplift-to-go as a long-term incremental-value conditioning signal. UADT employs Decision Transformer as the policy backbone and uses multiple training objectives to learn an uplift-aware sequential policy from observational logs subject to selection bias while balancing long-term incremental value against intervention costs. UADT further introduces long-term value guidance to improve multi-round decision quality. During inference, budget-constrained policy search selects a high-revenue policy satisfying the given budget. Experiments on public, synthetic, and real-world industrial datasets demonstrate that UADT achieves higher average revenue than state-of-the-art baselines across different budget levels.
- **Key innovations**:
  - Builds a Sequential Causal Uplift model that estimates action-specific potential revenues and historical action propensities, computes incremental revenue over no intervention, and accumulates it into an uplift-to-go conditioning signal for long-horizon decisions.
  - Uses a Decision Transformer policy backbone with multiple training objectives to learn an uplift-aware sequential policy from observational logs under selection bias, balancing long-term incremental value against intervention costs, plus long-term value guidance.
  - At inference, budget-constrained policy search selects a high-revenue policy satisfying the budget; reports higher average revenue than state-of-the-art baselines across budget levels on public, synthetic and industrial datasets (author-reported).

### 15. EmojiCorpusAnalyzer (ECA): An Index and Retrieval Workbench for Emoji in Chinese Social-Media Corpora

- **arXiv**: [2612.07075](https://arxiv.org/abs/2612.07075) . [PDF](https://arxiv.org/pdf/2612.07075)
- **Date**: 2026-12-04
- **Authors**: Chuyue Zheng; Xiaodong Yang; Bingkun Yu
- **Institution/Company**: Zhejiang University of Technology
- **Categories**: cs.IR, cs.CL . **Comment**: 7 pages, 3 figures, 3 tables
- **Abstract**: EmojiCorpusAnalyzer (ECA) is a local workbench for indexing and retrieving Unicode and platform-native emoji in Chinese social-media corpora. ECA indexes each detected form by its exact surface string, class, and code-point span in the display text. The walkthrough uses two cleaned and masked demonstration corpora of 5,000 Weibo posts and 5,000 RedNote notes. The texts are paired on their counts of formal emoji, which include recognized Unicode sequences and profile-declared platform-native labels. Each corpus contains 3,439 texts with at least one formal emoji and 26,265 formal emoji occurrences. An exact-form query for U+2728 (SPARKLES) returns 766 occurrences in 264 Weibo texts and 527 in 245 RedNote texts. Matching-text counts agree across frequency and concordance, and the collocation anchors preserve the indexed spans. The verification scripts reproduce these checks with the documented corpora, profiles, and query settings.
- **Key innovations**:
  - Local workbench that indexes and retrieves Unicode and platform-native emoji in Chinese social-media corpora by exact surface string, class and code-point span in the display text.
  - Demonstrates on two cleaned/masked 5,000-post corpora (Weibo and RedNote): each contains 3,439 texts with at least one formal emoji and 26,265 formal emoji occurrences; an exact-form query for U+2728 (SPARKLES) returns 766 occurrences in 264 Weibo texts and 527 in 245 RedNote texts.
  - Matching-text counts agree across frequency and concordance views, collocation anchors preserve the indexed spans, and verification scripts reproduce the checks with documented corpora, profiles and query settings.


> Honest note: no dedicated recommender-system paper in the 2026-12-04 batch (`cs.IR` had only 3 entries in the whole 12-04 to 12-07 range). Two of the three entries above are dated 2026-12-03 and are included because they were not yet in the wiki.


## C. Advertising (1)

### 16. Beyond IDV: Mechanism Design for Matchdependent Valuations

- **arXiv**: [2612.06678](https://arxiv.org/abs/2612.06678) . [PDF](https://arxiv.org/pdf/2612.06678)
- **Date**: 2026-12-04
- **Authors**: Gagan Aggarwal; Aviad Rubinstein
- **Institution/Company**: Google Research; Stanford University
- **Categories**: cs.GT . **Comment**: Full version of ITCS'27 paper
- **Abstract**: Standard models of interdependent values assume that an agent's valuation depends on the private signals of all other agents globally. However, in many modern bilateral markets, interdependence is inherently local: an agent's value depends specifically on the hidden signal of the partner they are allocated with. This paper introduces a new model called Matchdependent Valuations (MDV) to address these settings. We study mechanism design in this new model, and explore the landscape of what is (im)possible for exact and approximate welfare-maximization. We also analyze the Price of Anarchy for First-Price Auctions in this setting. Our results provide a theoretical foundation for markets where your partner is as important as whether you are allocated.
- **Key innovations**:
  - Introduces Matchdependent Valuations (MDV), where an agent's value depends on the hidden signal of the partner it is allocated with (local interdependence), rather than on all agents' private signals globally as in standard interdependent-value models.
  - Studies exact and approximate welfare-maximizing mechanism design in MDV and maps what is (im)possible; also analyzes the Price of Anarchy of first-price auctions in this setting.
  - Provides a theoretical foundation for bilateral markets where the partner matters as much as whether one is allocated (full version of the ITCS'27 paper).


> Honest note: only one advertising-adjacent paper in the newest batch, and it is auction/mechanism-design theory. UADT (section B) is cross-listed here as marketing-incentive allocation. No ad-serving, ad-ranking or creative-generation paper appeared in the 2026-12-04 batch.


## E. Sequential Modeling (4)

### 17. Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events

- **arXiv**: [2612.07139](https://arxiv.org/abs/2612.07139) . [PDF](https://arxiv.org/pdf/2612.07139)
- **Date**: 2026-12-04
- **Authors**: Xihao Piao; Zheng Chen; Yasuko Matsubara; Yasushi Sakurai
- **Institution/Company**: SANKEN, The University of Osaka, Japan
- **Categories**: cs.AI, cs.LG . **Comment**: 29 pages, 12 figures, 26 tables. Code, task cards and scored results will be released
- **Abstract**: Time series foundation models (TSFMs) halve the per-step error of seasonal naive, measured by the weighted quantile loss (WQL), on today's leaderboards. Are their forecasts more usable? We present UseCast, a zero-shot benchmark that asks each forecast three kinds of question, fixed in advance. Does it keep the laws the data's publisher documents, such as "a rain total never falls"? Are its sample paths as realistic as the series? Does it get events right, such as "will demand exceed its recent peak"? A forecast succeeds on a window only if every answer is right and its error is not much worse than that of seasonal naive. UseCast has 55 tasks from public data whose evaluation windows all lie in 2026, after the release of every model we test, plus the 100 fev-bench tasks and 32 synthetic tasks. On the 2026 tasks, five quantile-only TSFMs have about half the WQL of seasonal naive, yet as delivered they succeed on 15-21% of windows, against 21% for seasonal naive. Three gaps explain the difference. Laws: a broken documented law is the first failure in 54% of windows; a law fix that only rounds, clips and reconciles the delivered values doubles success to 33-41%. Paths: TSFMs that output their own sample paths pass the realism check on only 13-31% of tasks. Events: even after the fix, a wrong threshold decision is the most common first failure. WQL and deployment success pick different winners on a third of system pairs. Finally, pricing ten actions taken from the forecasts (post hoc) shows that the value of TSFMs is real, but which measure ranks systems by cost depends on the use: WQL for amounts, the threshold call for alarms, and the realism check for the largest jump.
- **Key innovations**:
  - Zero-shot benchmark judging each forecast on three pre-registered questions: does it keep the data publisher's documented laws, are sample paths realistic, and are events (e.g. threshold crossings) right; a window succeeds only if all answers are right and error is not much worse than seasonal naive.
  - 55 public-data tasks with evaluation windows in 2026 (after every tested model's release) plus 100 fev-bench and 32 synthetic tasks; five quantile-only TSFMs have about half the WQL of seasonal naive yet succeed on only 15-21% of windows, against 21% for seasonal naive.
  - Diagnoses three gaps: a broken documented law is the first failure in 54% of windows (a rounding/clipping/reconciling fix doubles success to 33-41%), sample-path realism passes on only 13-31% of tasks, and wrong threshold decisions remain the most common first failure; WQL and deployment success pick different winners on a third of system pairs.

### 18. Coverage as a Constraint: Learning Dual-Ascent Calibration for Conformal Quantile Forecasting

- **arXiv**: [2612.07369](https://arxiv.org/abs/2612.07369) . [PDF](https://arxiv.org/pdf/2612.07369)
- **Date**: 2026-12-04
- **Authors**: Zhijin Wang; Senzhen Wu; Jing Cao; Ruyu Liu; Xiufeng Liu
- **Institution/Company**: Jimei University, Xiamen, China; Technical University of Denmark
- **Categories**: cs.LG, cs.AI . **Comment**: Accepted at AAAI-27 (Main Technical Track). Extended version with technical appendix. 15 pages, 9 figures, 13 tables
- **Abstract**: Probabilistic time-series forecasting needs prediction intervals with distribution-free coverage guarantees. Split conformal prediction provides them through a frozen calibration constant that cannot adapt to forecast horizons, variables, or drift, while Adaptive Conformal Inference (ACI) adapts a single symmetric scale online. We introduce LaCQF (Lagrangian Conformal Quantile Forecaster), which casts the two one-sided coverage requirements as explicit constraints of a stochastic program whose exact penalties are per-side pinball objectives. From this one program LaCQF derives three components: a calibration-aware Lagrangian training loss for the quantile backbone, asymmetric margins warm-started per (horizon, variable) cell by split conformal on the validation set, and an online update that shifts each side's margin tensor by a pooled, multiplier-type step, so that an over-covered side can tighten on its own. We prove (i) that the training loss is minimized exactly at the nominal per-side quantiles and that its miss weight $2/α$ is the unique weight with this property; (ii) that the online margin update coincides exactly with gradient descent on that loss after an explicit step-size rescaling; and (iii) an ACI-type coverage-tracking bound of order $O(1/(γT))$ under arbitrary shift, which for the deployed projected update guards against under-coverage. Across eight benchmarks, and in a backbone-controlled comparison over three seeds, LaCQF reaches near-nominal coverage (0.897 vs. 0.855-0.879 for no calibration, split conformal and ACI on identical weights) with the best Winkler score. Its intervals are not narrower at unequal coverage, but they are narrower at matched coverage, and the Winkler advantage grows with the horizon and the number of variables.
- **Key innovations**:
  - Casts the two one-sided coverage requirements as explicit constraints of a stochastic program whose exact penalties are per-side pinball objectives, deriving a calibration-aware Lagrangian training loss, asymmetric margins warm-started per (horizon, variable) cell by split conformal, and a pooled multiplier-type online margin update.
  - Proves the training loss is minimized exactly at the nominal per-side quantiles (miss weight 2/alpha is the unique weight with this property), that the online update equals gradient descent on that loss after step-size rescaling, and an ACI-type O(1/(gamma T)) coverage-tracking bound under arbitrary shift.
  - Across eight benchmarks, reaches near-nominal coverage (0.897 vs 0.855-0.879 for no calibration, split conformal and ACI on identical weights) with the best Winkler score; intervals are narrower at matched coverage, and the Winkler advantage grows with horizon and number of variables (AAAI-27).

### 19. DREP: Diffusion Response and Evolution Profiles for Multivariate Time Series Anomaly Detection

- **arXiv**: [2612.05681](https://arxiv.org/abs/2612.05681) . [PDF](https://arxiv.org/pdf/2612.05681)
- **Date**: 2026-12-03
- **Authors**: Xu Su; Tao Jin; Guohao Wang; Zhengwei Gu; Shanqing Yu; Qi Xuan; Songtao Peng
- **Institution/Company**: Zhejiang University of Technology, Hangzhou, China
- **Categories**: cs.LG . **Comment**: Accepted at AAAI 2027. 9 pages, 4 figures
- **Abstract**: Multivariate time series anomaly detection (MTSAD) is essential for the reliable monitoring of complex systems. Although diffusion models have shown strong potential in modeling complex temporal patterns, existing diffusion-based methods still derive anomaly scores mainly from final or aggregated reconstruction and imputation errors. Such endpoint-oriented criteria compress the diffusion process into output discrepancies and may overlook discriminative response evolution across intermediate states. To address this limitation, we propose DREP, a Diffusion Response and Evolution Profiling framework for MTSAD. DREP uses DDIM inversion to construct deterministic trajectories from data to noise and retains predicted noise responses from multiple diffusion states. It further introduces timestamp-preserving Trajectory Response Profiles and Trajectory Evolution Profiles to characterize response patterns across diffusion states and changes between adjacent states, thereby preserving temporally localized trajectory evidence. The resulting representations are modeled against normal diffusion behavior to produce anomaly scores. Extensive experiments on five real-world datasets show that DREP achieves the best average F1 performance among the compared methods, demonstrating the effectiveness of diffusion-state evolution as anomaly evidence for MTSAD.
- **Key innovations**:
  - Uses DDIM inversion to construct deterministic data-to-noise trajectories and retains predicted noise responses from multiple diffusion states, instead of scoring only final or aggregated reconstruction/imputation error.
  - Introduces timestamp-preserving Trajectory Response Profiles and Trajectory Evolution Profiles to characterize response patterns across diffusion states and changes between adjacent states, keeping temporally localized trajectory evidence.
  - Models the resulting representations against normal diffusion behavior to produce anomaly scores; reports the best average F1 among compared methods on five real-world datasets (author-reported; AAAI 2027).

### 20. Hybrid ACNs: Unifying Auto-Compressing and Residual Architectures

- **arXiv**: [2612.06527](https://arxiv.org/abs/2612.06527) . [PDF](https://arxiv.org/pdf/2612.06527)
- **Date**: 2026-12-03
- **Authors**: Vaggelis Dorovatas; Alexandros Potamianos
- **Institution/Company**: National Technical University of Athens
- **Categories**: cs.LG
- **Abstract**: We propose Hybrid Auto-Compressing Networks (H-ACNs), unifying ACNs and ResNets under a single mathematical formulation controlled by trainable scalar residual weighting parameters per layer. Through theoretical analysis, we show that both architectures represent points on a continuous spectrum, with traditional ACNs and ResNets as special cases. Our key contribution is demonstrating that H-ACNs, when initialized close to ACNs, match ResNets training efficiency while preserving ACN-like robustness and compression capabilities. Experiments across vision transformers, MLP-mixers, and GPT-2 architectures show that H-ACNs achieve training convergence on par with ResNets, while maintaining ACNs superior noise robustness and generalization. Furthermore, we discover that learned residual weights exhibit distinct connectivity patterns across tasks, namely, vision tasks favor local connectivity patterns resembling early visual cortex processing, while language tasks converge to modular hierarchical inter-layer structures similar to hierarchical language processing regions. We also examine how initialization impacts performance and connectivity, challenging the universality of the common ResNet-like initialization of residual weights. Overall, our results establish Hybrid ACNs as a practical framework for efficiently balancing training speed and representation quality, while revealing principles of how functional connectivity patterns should vary across domains, modalities, and tasks.
- **Key innovations**:
  - Unifies Auto-Compressing Networks and ResNets under one mathematical formulation controlled by trainable per-layer scalar residual weights, with ACNs and ResNets as special cases of a continuous spectrum.
  - Initialized close to ACNs, H-ACNs match ResNet training efficiency while retaining ACN-like robustness and compression on vision transformers, MLP-mixers and GPT-2.
  - Finds learned residual weights exhibit domain-specific connectivity: vision tasks favor local connectivity resembling early visual cortex processing, while language tasks converge to modular hierarchical inter-layer structures; also challenges the universality of the common ResNet-like residual initialization.


## F. Games (5)

### 21. JoyTwin: Acting While Thinking in Real-Time 3D Games

- **arXiv**: [2612.07498](https://arxiv.org/abs/2612.07498) . [PDF](https://arxiv.org/pdf/2612.07498)
- **Date**: 2026-12-04
- **Authors**: Xunlan Zhou; Chang Xu; Kaixin Wang; Xianliang Yang; Ling Zhang; Li Zhao
- **Institution/Company**: Microsoft Research
- **Categories**: cs.AI
- **Abstract**: Vision-language models (VLMs) have demonstrated strong reasoning capabilities in turn-based interactive settings, but struggle to act in real time. In dynamic 3D games, the game state continues to evolve while the agent deliberates, often rendering its decisions outdated. We introduce JOYTWIN, an asynchronous dual-system agent that separates high-level reasoning from reactive visuomotor control. A deliberative Planner reasons about the task and formulates subgoals, while a fast multimodal Executor continuously observes and acts in the game during deliberation. The Planner can also directly interact with the game when necessary, allowing the two systems to handle complementary aspects of complex tasks. Without game-specific training, JOYTWIN outperforms the current state-of-the-art game agent VISTA, winning 20 out of 28 matchups across 20 real-time 3D games under the same deliberative backbone. Despite introducing an additional control loop, JOYTWIN reduces overall inference costs by 32.7% across the benchmark (30.8% in single-agent games and 34.6% in competitive matches).
- **Key innovations**:
  - Asynchronous dual-system agent for real-time 3D games: a deliberative Planner reasons and sets subgoals while a fast multimodal Executor keeps observing and acting during deliberation; the Planner can also interact directly when needed.
  - Without game-specific training, beats the prior SOTA game agent VISTA in 20 of 28 matchups across 20 real-time 3D games under the same deliberative backbone (author-reported).
  - Despite an extra control loop, reduces overall inference cost by 32.7% across the benchmark (30.8% in single-agent games, 34.6% in competitive matches).

### 22. Not Your Average Agent: Play-style Conditioned Decision Transformers

- **arXiv**: [2612.07179](https://arxiv.org/abs/2612.07179) . [PDF](https://arxiv.org/pdf/2612.07179)
- **Date**: 2026-12-04
- **Authors**: Sara Karimi; Sahar Asadi; Amir H. Payberah
- **Institution/Company**: King AI Labs - Microsoft Gaming; KTH Royal Institute of Technology
- **Categories**: cs.AI . **Comment**: Published in the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment (AIIDE), 2026 - Best Student Paper Award
- **Abstract**: Automated playtesting agents can help game designers evaluate balance, difficulty, and player experience by simulating diverse player behaviors. However, many existing reinforcement learning approaches collapse these behaviors into a single policy, limiting their ability to expose how different playstyles interact with game mechanics and level design. In this work, we introduce StyleDT, a style-conditioned Decision Transformer designed to generate controllable, diverse gameplay behaviors. StyleDT models player strategies as a continuous latent style representation learned from full gameplay trajectories. A conditional prior maps designer-specified behavioral controls to distributions over latent styles, which are injected as prompt tokens into a Decision Transformer policy. This architecture enables inference-time control over agent behavior without requiring reference trajectories. We evaluate StyleDT in two MiniGrid-based playtesting environments of increasing complexity featuring multiple viable strategies, including combat, stealth, adventure, and avoidance behaviors. Experimental results show that StyleDT accurately reproduces different strategic behaviors and achieves strong style adherence, matching or exceeding specialized single-style policies while operating as a single unified model. Furthermore, the learned latent style representation enables reliable behavioral steering and generalizes to interpolated control configurations not present during training.
- **Key innovations**:
  - Style-conditioned Decision Transformer modeling player strategies as a continuous latent style learned from full gameplay trajectories; a conditional prior maps designer-specified controls to style distributions injected as prompt tokens, enabling inference-time control without reference trajectories.
  - Evaluated in two MiniGrid playtesting environments with multiple viable strategies (combat, stealth, adventure, avoidance): reproduces distinct behaviors with strong style adherence, matching or exceeding specialized single-style policies while being one unified model.
  - The learned latent style enables reliable behavioral steering and generalizes to interpolated control configurations not seen in training (AIIDE 2026 Best Student Paper).

### 23. EventGate: Event-Triggered Refresh Scheduling for Live Counter-Strike Round-Win Probability Displays

- **arXiv**: [2612.07298](https://arxiv.org/abs/2612.07298) . [PDF](https://arxiv.org/pdf/2612.07298)
- **Date**: 2026-12-04
- **Authors**: Zhilei Qu; Yunchang Jiang; Beichen Ming; Enyi Yao
- **Institution/Company**: South China University of Technology
- **Categories**: cs.AI . **Comment**: 10 pages main text, 8 pages supplementary appendix
- **Abstract**: Live esports overlays hold round-win probabilities under a last-observation-carried-forward (LOCF) rule between model calls. Fixed-period polling either wastes compute with noisy quiet-play updates or leaves stale odds after kills and bomb plants. We present EventGate, a causal refresh scheduler for live Counter-Strike overlays that keeps the predictor fixed and triggers updates when a scoreboard change is observed. Pairing event gating with a uniform quiet-period timeout and a cumulative team-health trigger reaches the empirical cost-accuracy Pareto frontier without a secondary cascade model. We derive the latency budget ($Δ\lesssim T/2$) where event gating beats period-$T$ polling, show that coalescing and fixed trailing deferral beat cooldowns during multi-kill bursts, and score policies continuously on the LOCF clock to avoid refresh-tick selection bias. Across over 2.3 million live Counter-Strike 2 and CS:GO states, EventGate cuts model calls by 43.4% versus 10-second polling and improves displayed log loss by 0.00893 nats (nearly $5\times$ the architecture-upgrade gain; up to 80.5% less timer staleness error with timeout and health triggers). On 2 Hz feeds, it cuts 95.3% of always-fresh calls ($21.4\times$ serving capacity) within +0.0032 nats while lowering micro-jitter from 88.8% to 10.4%.
- **Key innovations**:
  - Causal refresh scheduler for live Counter-Strike round-win overlays that keeps the predictor fixed and triggers updates when a scoreboard change is observed, paired with a quiet-period timeout and a cumulative team-health trigger.
  - Derives the latency budget delta <~ T/2 where event gating beats period-T polling, shows coalescing and fixed trailing deferral beat cooldowns during multi-kill bursts, and scores policies on the LOCF clock to avoid refresh-tick selection bias.
  - Across >2.3M live CS2/CS:GO states, cuts model calls 43.4% versus 10-second polling while improving displayed log loss by 0.00893 nats (nearly 5x the architecture-upgrade gain; up to 80.5% less timer staleness); on 2 Hz feeds, cuts 95.3% of always-fresh calls (21.4x serving capacity) within +0.0032 nats and lowers micro-jitter from 88.8% to 10.4% (author-reported).

### 24. Enhancing Reasoning Reliability in LLMs with Tandem Training: Chess as a Model System

- **arXiv**: [2612.06546](https://arxiv.org/abs/2612.06546) . [PDF](https://arxiv.org/pdf/2612.06546)
- **Date**: 2026-12-03
- **Authors**: Zhixiao Fu; Difan Jiao; Ashton Anderson
- **Institution/Company**: University of Toronto
- **Categories**: cs.AI . **Comment**: 12 pages, 4 figures. Accepted at the NeurIPS 2026 Workshop on Transitioning from Pre-Training to Post-Training
- **Abstract**: Reinforcement learning with verifiable rewards (RLVR) can improve downstream performance, yet prior work has reported inconsistencies between models' reasoning and their final answers. Such inconsistencies can mislead humans or weaker models that rely on explanations to learn from or verify a model's conclusions. We investigate whether post-training can improve reasoning reliability in chess while preserving task accuracy. We extend standard RLVR with tandem training, a recent post-training method in which the model co-generates rollouts with a weaker partner: a frozen copy of its checkpoint before reinforcement learning. We compare the resulting model with a standard RLVR baseline across reasoning factuality, confidence and compatibility with this partner. Our model improves reasoning claim factuality by 7.25 percentage points and reduces the negative log-likelihood of correct move notation by 40.8%, while preserving chess move accuracy. When paired with the same weaker partner, the tandem-trained model achieves accuracy 2.72 percentage points higher than the standard RLVR baseline.
- **Key innovations**:
  - Extends RLVR with tandem training: the model co-generates rollouts with a weaker partner, a frozen copy of its own pre-RL checkpoint, and is compared against standard RLVR on reasoning factuality, confidence and partner compatibility.
  - Improves reasoning-claim factuality by 7.25 percentage points and reduces the negative log-likelihood of correct move notation by 40.8%, while preserving chess move accuracy.
  - When paired with the same weaker partner, the tandem-trained model achieves 2.72 points higher accuracy than the RLVR baseline (author-reported; NeurIPS 2026 workshop).

### 25. Decentralized Q-Learning in Markov Potential Games

- **arXiv**: [2612.06568](https://arxiv.org/abs/2612.06568) . [PDF](https://arxiv.org/pdf/2612.06568)
- **Date**: 2026-12-03
- **Authors**: Onur Unlu; Eilyan Bitar; Francesca Parise
- **Institution/Company**: Cornell University (School of Electrical and Computer Engineering)
- **Categories**: cs.GT, cs.LG, eess.SY, math.OC
- **Abstract**: We propose a fully decentralized $Q$-learning dynamic for infinite-horizon discounted Markov potential games in which agents observe the global state and their own realized payoffs, but do not know the reward functions, the transition probabilities, the potential function, or the policies and the actions of the other players. In the proposed dynamic, each player maintains a local estimate of its continuation payoff for each state and action and updates its policy through a smoothed best response. Importantly, the smoothing parameter is adjusted by using an online estimate of the aggregate discounted state-visitation mass across initial states, so that players explore more in rarely visited states while exploitation is encouraged in states that are frequently visited. We prove that the induced policy sequence converges almost surely to a set of approximate Nash equilibria of the Markov potential game, with an approximation guarantee that depends only on easily computable parameters. We illustrate the performance of the proposed learning dynamic via numerical experiments on a routing game and compare it with existing independent learning schemes based on persistent $θ$-greedy exploration.
- **Key innovations**:
  - Fully decentralized Q-learning for infinite-horizon discounted Markov potential games where players see the global state and their own realized payoffs only, without knowing reward functions, transitions, the potential function, or other players' policies/actions.
  - Each player maintains a local continuation-payoff estimate per state-action and updates via smoothed best response; the smoothing parameter is adapted from an online estimate of aggregate discounted state-visitation mass, so exploration rises in rarely visited states.
  - Proves almost-sure convergence to a set of approximate Nash equilibria with an approximation guarantee depending only on easily computable parameters; illustrates on a routing game against persistent theta-greedy independent learners.


## D. CTR (0) - honest note

- **No new dedicated CTR-prediction paper** in the 2026-12-04 batch or in the 2026-12-03 to 2026-12-07 window. The CTR keyword lanes (`all:"click-through rate"`, `all:"CTR prediction"`) return nothing newer than `2612.05056` (2026-12-03, ad-auction calibration), which is already summarized in [[synthesis/2026-12-05/arxiv-paper-check|2026-12-05 ArXiv Paper Check]].
- Nearest fresh adjacent work: **UADT** (`2612.05359`, uplift-aware sequential marketing allocation; section B) and **Beyond IDV** (`2612.06678`, auction mechanism design; section C).
- The freshest dedicated CTR model tracked by this wiki remains **DNA: Unlocking Depth Scaling in CTR Models** (`2611.25659`, 2026-11-19; Taobao online A/B CTR +0.8%, GMV +0.5%).

## Interpretation

- **The 2026-12-04 batch is AI-heavy**: 47 cs.AI / 41 cs.LG / 12 cs.CL vs only 3 cs.IR by primary listing. The recommendation/advertising/CTR lanes are therefore thin, and the games papers are mostly AI-for-games rather than new game-playing algorithms.
- **Post-training remains the dominant theme**: critical batch size for GRPO, ReLPO for AR-diffusion hybrids, competence-boundary task generation, and model-harness co-evolution all target how to spend RL compute better rather than new base architectures.
- **Efficiency shows up at every layer**: sparse attention (MSA2), depth looping (CED-Loop), embedding compression (GraphGram), routing (three cost types) and speculative/serving work.
- **Evaluation scepticism is a recurring signal**: UseCast shows TSFMs with half the WQL of seasonal naive still succeed on only 15-21% of deployment windows; GraphGram shows row-similarity rankings can reverse on held-out text.
- No contradiction with prior wiki content. The earlier 2026-12-06 paper-check's "0 for 2026-12-04 to 06" is superseded by today's query, which sees the 2026-12-04 batch; this report is consistent with the sibling 2026-12-07 check on that point.

## Method / provenance

- Export API at 2026-12-07: window checks `submittedDate` per day (2026-12-04 -> 5, 2026-12-05/06/07 -> 0) and per category over 2026-12-04 to 07 (cs.AI 47, cs.LG 41, cs.CL 12, cs.IR 3); 12 broad lanes merged to 1,927 unique; dedup by base ID regex over `wiki/**/*.md` (11,643 IDs); 25 curated.
- Affiliations from PDF page 1 via PyMuPDF for all 25 papers; every selected paper's affiliation block was explicit on page 1 (none marked "not stated").
- Temp files only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/arxiv-2026-12-07/` (deleted after use); no `raw/` changes; no files outside the project and the approved temp directory.

## Related

- [[synthesis/2026-12-07/arxiv-paper-check|2026-12-07 ArXiv Paper Check]]
- [[synthesis/2026-12-05/arxiv-daily|2026-12-05 arXiv Daily]] (previous daily digest; 2026-12-03 batch)
- [[synthesis/2026-12-06/conference-digest|2026-12-06 Conference Digest]]
- [[synthesis/2026-12-06/arxiv-paper-check|2026-12-06 ArXiv Paper Check]] (superseded window note)
