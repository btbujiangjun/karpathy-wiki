---
title: Conference Digest 2027-01-01 — Top ML/AI Conferences + Recent arXiv (AI/LLM/RecSys/CTR/Games/Agents)
type: synthesis
created: 2027-01-01
updated: 2027-01-01
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2027-01-01

**Date:** 2027-01-01  
**Scope requested:** ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, RecSys 2025; plus recent general papers in AI, LLMs, recommendation systems, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, benchmarks.  
**Top-lab focus requested:** Google DeepMind, OpenAI, Meta AI, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon, top labs.

## Coverage / honesty notes

- **`websearch` was unavailable** in this environment (`Web search cancelled`). Verification used **arXiv Export API** (`export.arxiv.org/api/query`) and arXiv abstract pages only.
- **No full-text audit.** Abstracts/titles/authors/comments are from arXiv metadata. "Key innovations" and "comparison with prior methods" are summaries from the abstract/title/comment, not claims of full-PDF review. Numeric results are **author-reported** unless stated; no independent reproduction.
- **Affiliation is not reliably exposed in arXiv API metadata.** `Affiliation` is best-effort; where not verifiable from arXiv metadata I mark `not stated on arXiv; check PDF page 1`. I did not invent affiliations. Because of this, top-lab filtering cannot be strictly enforced from metadata alone.
- **"New" means arXiv ID not already present in this wiki** at generation time (checked via `rg` across `wiki/`). Many recent venue-tagged papers from the requested labs/venues are already covered by existing digests; this report selects verified, non-duplicate papers relevant to the requested categories.
- **Proceedings-only papers not on arXiv cannot be verified here; none fabricated.** Venue labels come from arXiv `comment`/`journal_ref` fields.
- **Chinese titles** are readability translations, not official Chinese titles.
- **Not exhaustive.** This is a curated daily digest.

## Method

1. Queried arXiv API by venue phrase (`ICML 2026`, `ICLR 2026`, `AAAI 2026`, `KDD 2026`, `CVPR 2026`, `ACL 2026`, `SIGIR 2026`, `WWW 2026`) and topic queries (`LLM agent`, `click-through rate prediction`, `generative recommendation`, `sequential recommendation`, `code execution prediction`, `game agent`, `computational advertising`, `benchmark large language model`), sorted by submittedDate descending.
2. Fetched arXiv abstract pages for candidate papers to capture comments/subjects/abstracts.
3. Deduped against existing wiki IDs; kept relevant, non-duplicate papers.
4. Recorded evidence as author-reported/abstract-derived.

---

## ICML 2026

### 1) CLOUDSPLAT: Distributional Contrastive Learning for Tabular Data
- **Title (English):** CLOUDSPLAT: Distributional Contrastive Learning for Tabular Data
- **Title (Chinese):** CLOUDSPLAT：面向表格数据的分布式对比学习
- **Authors:** Artem Slesarev, Aleksandr Rubashevskii, Artem Vikhrov, Nikita Gushchin, Daniil Korolev, Vladislav Zhuzhel, Valerii Zuev, Anastasia Korol, Kirill Bykov, Anton Korzhenevskii, Aleksei Shpilman
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** Accepted at ICML 2026 Workshop on Hypothesis Testing, Seoul, South Korea, 2026 (workshop; per arXiv comment)
- **Abstract (key points):** Addresses self-supervised representation learning for tabular data where invariances are hard to define. Proposes representing features as Gaussian distributions and using a Wasserstein-based contrastive loss with cloud-based augmentations; adds adaptive distribution reset and directional noise to avoid collapse and improve robustness. Targets downstream classification, clustering, and anomaly detection.
- **Key innovations:** Distributional (Gaussian) feature embeddings for tabular SSL; Wasserstein contrastive objective; cloud augmentations; adaptive reset + directional noise for collapse/robustness.
- **Comparison with prior methods:** Positioned against existing tabular SSL/contrastive methods that rely on hard-to-define invariances; abstract claims superior/competitive performance but does not list numeric baselines in metadata.
- **Experimental results (author-reported):** "Superior or competitive performance" on classification, clustering, anomaly detection across diverse tabular settings (numbers not in abstract; see PDF).
- **arXiv / PDF:** https://arxiv.org/abs/2612.44379v1 | https://arxiv.org/pdf/2612.44379v1
- **Category:** Generative/representation learning, tabular ML, self-supervised learning.

---

## ICLR 2026

### 2) Enhancing Trustworthiness of Fine-Tuned LLMs via Regularized Subset Selection
- **Title (English):** Enhancing Trustworthiness of Fine-Tuned LLMs via Regularized Subset Selection
- **Title (Chinese):** 通过正则化子集选择提升微调大语言模型的可信性
- **Authors:** Akash Choudhuri, Hieu Le, Xiaotong Shen
- **Affiliation:** not stated on arXiv; check PDF page 1 (author Xiaotong Shen is commonly associated with University of Minnesota; not asserted as paper affiliation)
- **Venue / status:** Published as a conference paper at ICLR 2026 (per arXiv comment)
- **Abstract (key points):** Studies trust degradation after fine-tuning LLMs (catastrophic forgetting, adversarial vulnerability, jailbreaking). Proposes a fine-tuning subset-selection framework with (1) divergence-aware sample selection (Refusal Divergence Score / RDS) to remove samples that suppress refusal/compliance, and (2) attribution-driven regularization to preserve trust-critical weights.
- **Key innovations:** RDS-based subset selection for trustworthy fine-tuning; attribution-driven weight regularization; unified treatment of forgetting, robustness, and jailbreak resistance during fine-tuning.
- **Comparison with prior methods:** Compared conceptually to standard fine-tuning that degrades trust; abstract claims large reductions in attack success/forgetting and favorable trade-offs vs existing defenses, without naming baseline methods in metadata.
- **Experimental results (author-reported):** Up to 41.45% reduction in attack success rates; up to 28.66% reduction in forgetting; up to 2.26% task-performance improvement over baselines/defenses (as stated in abstract).
- **arXiv / PDF:** https://arxiv.org/abs/2612.47773v1 | https://arxiv.org/pdf/2612.47773v1
- **Category:** LLM safety/alignment, fine-tuning, robustness, trustworthiness.

---

## AAAI 2026

### 3) A Unified Theoretical Framework for AI-Empowered Research: Unifying Ecosystems, Processes, Collaborations, and Ethics
- **Title (English):** A Unified Theoretical Framework for AI-Empowered Research: Unifying Ecosystems, Processes, Collaborations, and Ethics
- **Title (Chinese):** AI赋能科研的统一理论框架：统一生态、流程、协作与伦理
- **Authors:** Xiaoming Xue, Yirong Chen, Weikang Yuan, Xueliang Sun, Guohua Wu, Xiangke Liao, Qingfu Zhang
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** Accepted to AAAI 2026 Workshop on AI for Scientific Research (AI4Research), 10 pages, 2 figures (workshop; per arXiv comment)
- **Abstract (key points):** Proposes a framework for AI-empowered scientific research integrating 4 environments (data/context/model/knowledge), 5 research stages (initiation/exploration/construction/validation/dissemination), dual-loop human-AI co-evolution (hypothesis refinement and trust calibration), and 7 ethical dimensions.
- **Key innovations:** Unified ecosystem/process/collaboration/ethics abstraction for AI4Research; dual-loop co-evolution view; evaluation criteria for ethical AI-empowered research.
- **Comparison with prior methods:** Conceptual synthesis rather than benchmarked algorithm; complements prior AI4Science/agentic-research discussions by integrating process, collaboration, and ethics dimensions.
- **Experimental results (author-reported):** No empirical benchmark results in abstract (theoretical/framework paper).
- **arXiv / PDF:** https://arxiv.org/abs/2612.32208v1 | https://arxiv.org/pdf/2612.32208v1
- **Category:** AI for science, agentic research systems, governance/ethics.

---

## NeurIPS 2025 / KDD 2026 / CVPR 2026 / ACL 2026 / EMNLP 2025 / SIGIR 2026 / WWW 2026 / CIKM 2025 / RecSys 2025

**Status note:** Venue-phrase arXiv sweeps returned many papers, but most relevant recent hits were already present in this wiki's prior digests (e.g., NeurIPS 2025/ICLR 2026/KDD 2026/CVPR 2026/ACL 2026/SIGIR 2026/WWW 2026 papers already logged around 2026-11/2026-12). I did not find additional non-duplicate, clearly venue-tagged papers in this run that also fit the requested top-lab/product focus better than existing wiki entries. No proceedings-only additions were fabricated.

---

## General Recent arXiv (AI / LLM / Agents / Benchmarks / RecSys / Ads / CTR / Games)

### 4) Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices
- **Title (English):** Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices
- **Title (Chinese):** Assayer：面向边缘设备工具调用LLM智能体的激进编译、保守发布
- **Authors:** David Huang, Jaehyun Park, Jaewan Choi, Mahdi Jafari, Shijia Pan
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint, 2026-12-30 (cs.MA/cs.AI/cs.LG)
- **Abstract (key points):** Targets on-device tool-using LLM agents where common failure modes are system failures (schema/format/constraint violations). Proposes "fail closed, fix locally" compilation: MCTS-style exploration via programmatic refactor of failing traces, constrained decoding via JSON Schema + regex DFA masks, LMQL control flow, and risk-tiered release to canary/production.
- **Key innovations:** Failure-to-rulebook compilation; programmatic MCTS refactors for agents; grammar-constrained decoding for tool calls; risk-tiered release gate.
- **Comparison with prior methods:** Contrasts with prompt heuristics/trace replay that can silently amplify bad habits; claims local structural repairs are safer on edge.
- **Experimental results (author-reported):** On ToolBench single-tool subset (first 500 tasks, 500 unseen): compilation 241/500 passed release gate; canary promoted 201 with no incidents; production 97.5% schema compliance (195/200), reducing structural violations by 17.5% vs 80.0% baseline; at most 0.7% semantic regression.
- **arXiv / PDF:** https://arxiv.org/abs/2612.49335v1 | https://arxiv.org/pdf/2612.49335v1
- **Category:** Agent systems, tool use, edge deployment, constrained decoding.

### 5) How Faithful Is Environment Generation? Shared Drift in LLM-Built Benchmarks
- **Title (English):** How Faithful Is Environment Generation? Shared Drift in LLM-Built Benchmarks
- **Title (Chinese):** 环境生成有多忠实？LLM构建基准中的共享漂移
- **Authors:** Ahmet H. Güzel, Wenkai Huang, Qingyun Wu, Peter Izsak
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint, 2026-12-30 (cs.AI/cs.CL)
- **Abstract (key points):** Audits faithfulness of LLM-generated environments for agent benchmarks. Finds shared generator-induced drift: generated environments can diverge from spec while downstream tasks remain executable, and generator family bias can inflate downstream performance.
- **Key innovations:** Benchmark-audit framing for environment generation; cross-family drift analysis; faithfulness-vs-structure metrics.
- **Comparison with prior methods:** Prior generated-environment pipelines emphasize structural executability/coverage; this work measures semantic faithfulness drift and evaluator bias.
- **Experimental results (author-reported):** 1,400 environments over 7 models and 5 seeds: up to 89.4% hard-spec drift for weakest generator, 39.0% for strongest; same-family generator-evaluator boosts downstream pass@3 by up to 8.43 pp over strongest cross-family baseline.
- **arXiv / PDF:** https://arxiv.org/abs/2612.49496v1 | https://arxiv.org/pdf/2612.49496v1
- **Category:** Agent benchmarks, evaluation reliability, environment generation.

### 6) Benchmarking Large Language Models for Linguistic Annotation
- **Title (English):** Benchmarking Large Language Models for Linguistic Annotation
- **Title (Chinese):** 面向语言学标注的大语言模型基准评测
- **Authors:** Stella Verkijk, Pia Sommerauer, Piek Vossen
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint, 2026-11-16 (cs.CL)
- **Abstract (key points):** Benchmarks open-weight LLMs for linguistic sequence annotation (subjectivity/character detection in Dutch literature) using structured JSON output. Evaluates token F1, span F1, lenient span F1, and reasoning quality across zero/few/chain-of-thought prompting.
- **Key innovations:** Reasoning-aware evaluation for linguistic annotation; comparison of span/token metrics; zero/few/CoT prompt settings for structured extraction.
- **Comparison with prior methods:** Compares 11 open-weight LLMs against a fine-tuned RobBERT NER baseline and human annotator ceiling.
- **Experimental results (author-reported):** No model surpasses fine-tuned RobBERT (token F1 0.62; span F1 0.39) or human ceiling (token F1 0.82; span F1 0.69). Few-shot gives small gains for generic Dutch-instructed models; CoT does not improve performance but yields more human-aligned reasoning.
- **arXiv / PDF:** https://arxiv.org/abs/2611.21291v1 | https://arxiv.org/pdf/2611.21291v1
- **Category:** LLM benchmark, linguistic annotation, NLP evaluation.

### 7) Benchmarking Large Language Models on Heterogeneous Cognitive and Biomedical Knowledge Graphs: The Role of Graph Complexity and Reasoning
- **Title (English):** Benchmarking Large Language Models on Heterogeneous Cognitive and Biomedical Knowledge Graphs: The Role of Graph Complexity and Reasoning
- **Title (Chinese):** 在异构认知与生物医学知识图谱上评测大语言模型：图复杂度与推理的作用
- **Authors:** Henghui Jiang, Wenjing Chen, Zhi Sun
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint, 2026-11-05 (cs.AI)
- **Abstract (key points):** Studies whether LLM-augmented KG methods transfer from dense encyclopedic KGs to sparse/heterogeneous cognitive/biomedical graphs (CausalNex, PrimeKG). Evaluates 8 models across completion, QA, and reasoning with multi-seed, 100-round runs.
- **Key innovations:** Cross-domain KG complexity analysis (density/clustering/modularity/assortativity); fine-grained reasoning evaluation (factual/entity/commonsense/causal).
- **Comparison with prior methods:** Compares LLM-augmented KG reasoning to general LLM baselines and across dense vs sparse graph regimes.
- **Experimental results (author-reported):** Llama-3-8B best on PrimeKG completion (MRR 0.3438, Hits@10 0.4615); on CausalNex Mistral-7B reaches Hits@10 0.8906 but MRR only 0.1834. PrimeKG QA accuracy up to 90.08% vs CausalNex 45.83%. Causal reasoning remains low (CausalNex ~5-10%, PrimeKG best 41.59%).
- **arXiv / PDF:** https://arxiv.org/abs/2611.08315v1 | https://arxiv.org/pdf/2611.08315v1
- **Category:** LLM benchmark, knowledge graph, reasoning, biomedical/cognitive.

### 8) TrussTutor-Bench: Benchmarking Large Language Models on Solution Accuracy, Sycophancy, and Error Detection in Engineering Tutoring
- **Title (English):** TrussTutor-Bench: Benchmarking Large Language Models on Solution Accuracy, Sycophancy, and Error Detection in Engineering Tutoring
- **Title (Chinese):** TrussTutor-Bench：面向工程辅导中求解准确性、迎合性与错误检测的大语言模型基准
- **Authors:** Emily LeJeune, Christian D. Young, Nicole D. Jackson, Amir H. G. Isfahani, Anna L. Siefken, Aditya Balu, Ethan DeBauge, Adarsh Krishnamurthy, Aviral Shrivastava, Chinmay Hegde, Ben Kaufman
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint v2, 2026-10-28 (cs.AI/cs.CL)
- **Abstract (key points):** Evaluates 8 LLMs on statics/truss tutoring tasks: direct solution, hidden-error detection, and sycophancy when students give incorrect work. Uses visual/text truss inputs and stratified difficulty.
- **Key innovations:** Engineering-tutoring benchmark combining correctness, error detection, and sycophancy; two tutoring postures in v2 (pushback on wrong work, guide-to-correct).
- **Comparison with prior methods:** Cross-model benchmark (8 LLMs) rather than proposing a new solver; compares model behavior under pressure/incorrect student claims.
- **Experimental results (author-reported):** <50% text-only correctness; image accuracy as low as 4%; 80-100% sycophancy for Gemini 2.5 Pro and GPT-4o in first-round support of incorrect student work; error detection sometimes declines as problem complexity rises.
- **arXiv / PDF:** https://arxiv.org/abs/2610.38917v2 | https://arxiv.org/pdf/2610.38917v2
- **Category:** LLM benchmark, multimodal reasoning, tutoring/education, safety/evaluation.

### 9) Benchmarking Large Language Models on Parallel Algorithmic Reasoning
- **Title (English):** Benchmarking Large Language Models on Parallel Algorithmic Reasoning
- **Title (Chinese):** 面向并行算法推理的大语言模型基准评测
- **Authors:** Yuval Gil, Lior Dagan, Shahar Perlmuter, Dannie Michaelson, Yaron Meirovitch
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint, 2026-10-24 (cs.AI)
- **Abstract (key points):** Introduces a benchmark for parallel algorithmic reasoning, centered on Parallel Prefix Sums (Scan) in the Binary Forking model. Evaluates LLMs on dependency-graph structure, work/span complexity, and pseudocode-to-POPL implementation.
- **Key innovations:** Parallel-algorithm reasoning benchmark (not serial step-following); Scan/Binary-Forking dependency and complexity checks; executable POPL implementation target.
- **Comparison with prior methods:** Contrasts with serial math/logic/coding benchmarks; tests whether CoT-trained LLMs internalize parallel dependency structure.
- **Experimental results (author-reported):** Strong LLMs (Gemini 2.5 Pro, o4-mini-high) solve many structured tasks but have persistent bottlenecks in parallel state tracking and relative-ordering rules; smaller models fail on dependency-structure reasoning (details in PDF).
- **arXiv / PDF:** https://arxiv.org/abs/2612.27238v1 | https://arxiv.org/pdf/2612.27238v1
- **Category:** LLM benchmark, algorithmic reasoning, parallel computation.

### 10) A Comparative Study of Recommendation Algorithms for E-commerce Under Data Sparsity
- **Title (English):** A Comparative Study of Recommendation Algorithms for E-commerce Under Data Sparsity
- **Title (Chinese):** 数据稀疏条件下电商推荐算法的比较研究
- **Authors:** Jianling Zeng
- **Affiliation:** not stated on arXiv; check PDF page 1
- **Venue / status:** arXiv preprint, 2026-12-29 (cs.IR)
- **Abstract (key points):** Controlled offline comparison of ItemKNN, BPR-MF, and SASRec on RetailRocket under varying interaction sparsity (5k/10k/100k users). Uses unified evaluation and multi-seed stability tests.
- **Key innovations:** Sparsity-controlled comparative setup; stability analysis across random seeds; practical metric trade-off analysis for e-commerce.
- **Comparison with prior methods:** Directly compares collaborative filtering (ItemKNN), matrix factorization (BPR-MF), and sequential Transformer-based model (SASRec) under same pipeline.
- **Experimental results (author-reported):** 5k users: ItemKNN NDCG@10 0.1281 / HR@10 0.2356 (best). 10k: ItemKNN NDCG@10 0.0714 / HR@10 0.1415. 100k: BPR-MF NDCG@10 0.0197 / HR@10 0.0405, SASRec close (0.0194/0.0401); ItemKNN degrades sharply (0.0074/0.0138). BPR-MF more stable across seeds.
- **arXiv / PDF:** https://arxiv.org/abs/2612.46741v1 | https://arxiv.org/pdf/2612.46741v1
- **Category:** Recommendation systems, sequential modeling baseline comparison, data sparsity.

---

## Quick takeaways (curated)

- **Agent systems:** edge/tool-use reliability is being pushed toward constrained compilation/release gates (Assayer), while benchmark builders are being audited for generator-induced drift (environment-generation faithfulness).
- **LLM trustworthiness:** ICLR 2026 paper highlights fine-tuning-time trust degradation and proposes subset selection + attribution regularization.
- **Benchmarks:** recent arXiv benchmark work is broadening beyond accuracy into reasoning faithfulness, sycophancy/error detection, KG complexity, parallel algorithmic structure, and linguistic-annotation reasoning.
- **RecSys:** sparse e-commerce settings still favor simple/robust baselines at small scale, with MF/sequential models becoming competitive as data grows; stability matters.
- **Requested venues/categories with limited non-duplicate new arXiv signal in this run:** CTR-specific, ads-specific, games/code-execution-prediction papers from top labs were mostly already represented in prior wiki digests or not newly verifiable on arXiv under this query window.

## Sources checked

- arXiv API queries (venue/topic), 2027-01-01.
- arXiv abstract pages for listed IDs.
- Local wiki dedupe scan: `rg` over `wiki/`.

## Notes on requested categories with limited new non-duplicate signal

- **CTR prediction (dedicated models):** No new non-duplicate dedicated CTR-model paper surfaced in the checked arXiv window; recent CTR coverage already exists in wiki (e.g., DNA/X-split Argus/AMScale-D/ContextAd-related ad-creative CTR-reward lines in 2026-12 digests).
- **Advertising / computational advertising:** Fresh ad-auction/auto-bidding/generative-ad papers from top labs are mostly already captured by 2026-12 digests; this run did not find a clearly new top-lab ad paper beyond existing entries.
- **Games / code execution prediction:** No clearly new top-lab code-execution-prediction or major game-RL paper found in this run that was not already in wiki; see existing `game-rl-daily`/conference digests.
- **Top-lab affiliation constraint:** Could not be strictly enforced because arXiv metadata does not expose structured affiliations; PDF-level verification would be needed for a strict lab-by-lab audit.

## Sources checked

- arXiv API queries (venue/topic), 2027-01-01.
- arXiv abstract pages for listed IDs.
- Local wiki dedupe scan: `rg` over `wiki/`.
