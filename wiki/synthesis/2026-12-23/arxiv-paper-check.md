---
title: ArXiv Paper Check — AI & CTR (2026-12-23)
type: synthesis
created: 2026-12-23
updated: 2026-12-23
sources: []
tags: [arxiv, daily-check, ai, ctr, recommendation, retrieval, ir, lg, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-23)

**Query time:** 2026-12-23 ~02:20Z · **Source:** arXiv Export API (`submittedDate` range sweeps) · **Scope:** AI / LLM / IR / CTR / recommendation / advertising.

## 1. Window result

| Check | Result |
|---|---|
| Strict trailing 24h `2026-12-22T02:20Z → 2026-12-23T02:20Z` | **8 unique visible** (`cs.AI` 1, `cs.LG` 2, `cs.IR` 1, `cs.CL` 1, `cs.CR` 1, `cs.CV` 1, `stat.ML` 1 by primary; **3 in this report** + **5 covered by today's siblings**: 3 in `arxiv-ai-search`, 2 in `arxiv-daily`) |
| Dec-22 whole day | **41 unique** = 22 remaining + 6 `arxiv-daily` + 13 `arxiv-ai-search` |
| Dec-21 whole day | **552 unique** = 486 remaining + 42 `arxiv-daily` + 24 `arxiv-ai-search` |
| Dec-21 + Dec-22 total (`cs.AI/LG/IR/CL/GT/MA` range sweep) | **593 unique** = 508 remaining (this report) + 48 today's `arxiv-daily` picks + 37 `arxiv-ai-search` picks inside this window + 0 already in older wiki |
| Dec-23 so far | 0 visible (announcement/indexing lag, not zero submissions) |

> **Method note:** six category `submittedDate:[202612210000 TO 202612230220]` range sweeps (`cs.AI`, `cs.LG`, `cs.IR`, `cs.CL`, `cs.GT`, `cs.MA`), 100 results/page, deduped by base ID → **593 unique**; freshest visible timestamp **`2026-12-22T05:10:01Z`** (`2612.36097`, covered in `arxiv-ai-search`). No Dec-23 entries are API-visible at query time. The API returned intermittent HTTP 429s during the first harvest attempt; requests were retried with backoff and the final run completed cleanly. Absence of Dec-23 records is indexing/announcement lag.

## 2. Sibling reconciliation

- Today's [`arxiv-daily`](arxiv-daily.md) (2026-12-23) features **48 IDs**, all inside this window (42 Dec-21 + 6 Dec-22; strict-24h `2612.36146`, `2612.36154`).
- Today's [`arxiv-ai-search`](arxiv-ai-search.md) (2026-12-23) has **48 picks total**, of which **37 fall inside this window's 593** (24 Dec-21 + 13 Dec-22; strict-24h `2612.36097`, `2612.36136`, `2612.36145`). Its other 11 picks are Dec-19/20 fill-ins or outside this report's six-category sweep. Cross-referenced, not repeated.
- The two sibling pick sets are disjoint from each other (0 shared IDs). The 8 strict-24h records split: **3 remaining** (`2612.36143`, `2612.36153`, `2612.36155`) + **3 `arxiv-ai-search`** + **2 `arxiv-daily`**.
- **Remaining = 508 papers** (486 Dec-21 + 22 Dec-22), all new to wiki and absent from both siblings → **26 detailed + 26 one-liners** below.
- Arithmetic: 593 = 508 remaining (this report) + 48 `arxiv-daily` + 37 `arxiv-ai-search` in-window + 0 older wiki. (The two siblings cover 85 of the 593; `arxiv-ai-search` also contributes 11 picks outside this window's scope.)

## 3. Detailed picks — fresh Dec-22 (strict 24h + same-day)

### MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations — `2612.36143`
Lili Wu, Lingyun Wu, Bufang Yang, Guoliang Xing, Hongkai Chen · **The Chinese University of Hong Kong / Nanjing Medical University** · cs.CL · **strict 24h**
- External supervisor that monitors a doctor LLM and selectively intervenes without modifying it; two-stage annotation grounds each intervention in dialogue available at that point (no future-turn leakage).
- **DG-OPD** (Decision-Guided Selective On-Policy Distillation) teaches the supervisor when to intervene and what advice to give; introduces **CACI** benchmark (1,664 expert-annotated consultation states).
- Gains up to **+10.27 pp** diagnostic accuracy on MAQuE (5 doctor LLMs) and **+7.08 pp** clinical-information coverage on MedDialogRubrics (7 LLMs); on unseen doctor models gains 2.65–5.24 pp / 4.24–5.03 pp. CACI intervention accuracy 66.11%, F1 67.70, advice quality 9.600/12.

### Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting — `2612.36153`
Donghwan Kim, Taewook Kang, Hyeonbeom Choi, Jonghyun Choi, Tae-Kyun Kim · **KAIST / Seoul National University** · cs.CV / cs.AI / cs.LG / cs.RO · **strict 24h**
- **LVP** is a training-free, verifier-free test-time scaling framework: projects candidate action trajectories/gripper poses into 2D image space as structured visual prompts, then asks the VLA to grade the action via multiple-choice VQA, using internal conditional token likelihoods to rank candidates.
- Adds attention-guided token pruning to cut multi-sample visual-prompt overhead; works for both autoregressive and diffusion/flow-matching VLA policies.
- Improves VLA models across simulation and real-world benchmarks (author-reported; abstract gives no headline numbers).

### Learning the Logical Construction of Concepts: Autonomous, Completely Reducible and Intervenable Hierarchies — `2612.36155`
Xiang Zhang, Chunning Hou · **Qinghai University / Qinghai Institute of Technology** (p.1 footnote) · cs.LG · **strict 24h**
- **CR-CBM** (Completely Reducible Concept Bottleneck Model): learns which intermediate concepts to construct and how to organise them under a single MDL objective; separates individuation from predication at every depth, and every concept/readout unfolds into an executable program over a frozen measurement base with local, retraining-free interventions.
- Withheld link supervision: autonomous level insertion raises five-seed mean test F1 for endpoints **58.29% → 79.35%**; scales to 50-class AwA2 (98.26% full-intervention accuracy) and lowest distractor shift on CELEBA-INCOMPLETE (0.1184).
- Without retraining, deleting one spurious condition raises CLEVR-HANS3 OOD accuracy **67.04% → 74.09%**; four object-scoped edits raise CLEVR-HANS7 **67.94% → 85.91%** (+17.97 pts).

### CoverPipe: A New Communication Protocol for Low-Bandwidth Pipeline Parallelism — `2612.36109`
Hyunji Jung, Jinseok Chung, Namhoon Lee · **POSTECH** · ICLR 2027 · cs.LG / cs.AI / cs.DC · Dec-22
- Identifies a structural limitation of extreme pipeline-parallel compression: static, data-oblivious projections starve orthogonal latent dimensions of gradient updates and impair trainability (formalized theoretically and empirically).
- **CoverPipe** uses input-adaptive sparsification: preserves salient features per sample on the critical path, asynchronously sends residual components during idle communication windows to restore representational capacity/gradient flow.
- On standard and MoE Transformers across 60–500 Mbps networks, beats uncompressed and compressed baselines in wall-clock convergence across 8×–128× compression; models up to 1B parameters.

### CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks — `2612.36128`
Raaghav Raaj, Shashij Gupta, Dileep Chagam · **Cekura** · cs.CL · Dec-22
- Spoken multi-turn attacker that changes tactics after each refusal; tests **12 voice agents from 9 vendors** (9 speech-to-speech models, 3 cascaded platforms) on the τ²-bench airline customer-service agent with its policy, 14 tools, and a 500-customer database. An LLM testing agent pursues 32 held-out goals in 10 categories with Crescendo and turn erasure, up to five attacks per goal.
- Breaks identified from tool calls, the agent's exact words, or an LLM judge, with every judged attack read by hand. Across **1,507 attacks**, every agent broke 7–16 goals while still completing ordinary calls.
- Leaks dominate: data-leakage goals broken in **97%** of agent-goal pairs, privacy **85%**, vs **8%** for fabrication and bias. A single attack per goal finds only **57%** of the breaks found within five attacks and produces a different ranking; no clear relationship between safety and architecture/response time at this sample size. Harness, configs and results released; goals/conversations held out.

### Image Keys and Values are Asymmetric in MLLM Text-to-Image Attention — `2612.36056`
Yiyang Liu, Qifan Wang, Dongfang Liu, James Chenhao Liang, Tianyang Wang, Ying Nian Wu, Heng Fan, Cheng Han · **University of Missouri–Kansas City / Meta / Purdue University / U.S. Naval Research Laboratory / University of Alabama at Birmingham / UCLA / University of North Texas** · cs.CV · Dec-22
- Structural analysis decomposing each image Key/Value representation into a visual prior and an instance-aware residual. Finds two asymmetries: image Keys are prior-dominated while Values are residual-dominated; across layers the residual grows in Values but fades in deep-layer Keys; the Key prior is input-agnostic under extreme distributional shifts, creating a routing-content gap.
- Proposes **Image Key Steering**, a training-free method amplifying the instance-aware component of deep-layer image Keys. Across four MLLMs and ten benchmarks consistently improves base performance, with largest gains on tasks requiring precise visual grounding (abstract gives no headline numbers).

## 4. Detailed picks — recommendation / IR / search / retrieval (Dec-21)

> Dedicated recommendation and CTR papers in this window are covered by today's siblings (DualSpec, CVGR², CoRePo, MINT, OVHead in `arxiv-ai-search`; CEOS and deployed ads work in `arxiv-daily`). The remaining retrieval/IR lane below is new to both siblings.

### RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling — `2612.35420`
Callin M. Switzer, Juan Pablo De la Cruz Weinstein · **Amazon** (p.1 emails) · cs.IR · Dec-21
- Tests whether retrieving from an LLM-compiled cross-referenced wiki improves claim recall and lowers query cost vs raw documents; builds wikis from 150–600 EnterpriseRAG-Bench documents with Claude Sonnet 4.6 and Qwen3-32B, then a file-browsing agent answers 100 single-hop questions per wiki/raw source.
- Attributes each missing fact to its first failing stage among sources, compilation, retrieval, and answer generation. Claim recall shows **no systematic wiki advantage**: only 2 of 8 comparisons significant and in opposite directions (Claude Sonnet 4.6 higher on raw at 600 docs; Qwen3-32B higher on wiki at 150 docs). Qwen3-32B compilation loss grows once inputs exceed the 16K-token input budget; multi-hop recall does not differ significantly.
- Wiki retrieval uses about **half the query tokens** of raw retrieval, but one-time wiki compilation cost grows **superlinearly** with corpus size.

### Do RAG pipelines benefit from query-biased snippets? — `2612.33889`
Jonathan J. Ross, Bevan Koopman, Guido Zuccon · **The University of Queensland / CSIRO** · ECIR 2027 (short paper) · cs.IR · Dec-21
- Replaces top-5 retrieved Wikipedia pages with extractive (BM25, cross-encoder) and abstractive (LLM-generated) query-biased snippets on KILT-NQ / KILT-TriviaQA with three generator LLMs.
- No snippet method consistently beats original documents: extractive snippets cut query-time latency **>75%** but substantially lower accuracy; abstractive snippets match accuracy but add more latency than they save.
- Pre-computed query-independent LLM summaries retain most accuracy at about **one-third** of document latency. Conclusion: query-biased snippets are a human-facing retrieval artifact, not a generator need.

### Are We Done with Multi-Hop RAG? An Evidence-Ladder Audit of Five QA Benchmarks — `2612.35738`
Anjishnu Kumar, Rahul Atul Bhope, Piyush Behre, Omar Zia Khan, Ankur Gupta · **Microsoft** · ECIR 2027 · cs.IR / cs.AI / cs.CL · Dec-21
- Evidence-ladder audit holding the reader fixed and varying only its evidence (none → dense → strongest pipeline → gold passages) on the five QA benchmarks used for HippoRAG 2 and later multi-hop RAG systems.
- On three benchmarks, strongest pipeline improves over dense retrieval by **at most 3.5 F1** for two reader families, and HippoRAG 2 is indistinguishable from its own dense retriever; questions naming all needed entities show no detectable gain.
- Substantial headroom remains mainly for serial chains with ≥2 unnamed hops or implied relations; most published gaps on saturated 1,000-question benchmarks are too small to detect reliably.

### ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation — `2612.33760`
Justin Hoffman, Xing Fang · **Illinois State University (School of Information Technology)** · cs.AI · Dec-21
- Provenance-preserving graph architecture where individual documents retain ownership of their entities, narratives, and verbatim facts, with every quotation programmatically anchored in source text. Claim-free parent nodes link coreferent entities across documents without detaching assertions from origin; retrieval fuses dense and keyword search across graph records and raw text, expanding via identity/structural links to pack records with source passages.
- At a 2,000-token budget on LongMemEval: **+3.8 pts** on isolated histories and **+11.6 pts** (45.2% vs 33.6%) across 24,071 pooled documents, exceeding standard RAG even at six times the context budget. Hybrid text search gives no gain; multi-hop traversal adds only 0.2 pts.
- Under public OmniMemEval and GraphRAG-Bench protocols: **88.90%** (LoCoMo), **87.00%** (LongMemEval), **64.34** (Novel), **74.37** (Medical). Authors attribute efficacy primarily to auditable evidence representation rather than traversal depth.

### HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing — `2612.34002`
Ruoxiao Sun, Xiaobao Wang, Zhiliang Xia, Bingdao Feng, Dongxiao He, Longbiao Wang · **Tianjin University (Tianjin Key Laboratory of Cognitive Computing and Application, School of Artificial Intelligence; School of Computer Science and Technology)** · AAAI 2027 · cs.IR · Dec-21
- Treats hypergraphs as learnable retrieval spaces rather than static structural carriers; jointly models entities and documents in a unified hypergraph space with a HyperGNN as core retriever.
- Integrates query, entity, hyperedge semantics, and hypergraph topology into multi-perspective higher-order message passing to identify informative entities/hyperedges and separate relevant evidence from retrieval noise.
- Consistently outperforms state-of-the-art baselines in retrieval and question answering on multiple multi-hop QA benchmarks (author-reported; no headline numbers in abstract).

### A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark — `2612.34231`
Sojung Lucia Kim, Hyungil Lee, Joonmo Ahn · no affiliation printed (emails @snu.ac.kr / @narainformation.com) · cs.IR · Dec-21
- Retrieval system over **13.9M chunks** (drug labels, trial records, PubMed, PMC) combining lexical search, a MeSH-anchored concept graph (2.9M nodes, 8.6M edges), personalized PageRank spreading, and weighted rank fusion, with an evidence trail for every answer. Cumulative ablation on a self-built 50-question benchmark extended by 548 question-chunk pairs graded by two LLM judges.
- Negative results: in-memory node index ran at ~0.55 of base time (probably an overestimate) and changed hit@5 by one question (0.740 vs 0.760); adding PPR lowered hit@5 to **0.600** (0 wins, 8 losses). Storing an evidence-chunk pointer on graph edges shrank PPR overhead; concept-seeded PPR recovered half the loss (**0.680**) but still did not beat the lexical baseline. Graph paths added no recall and lowered P@5 once their fusion weight reached the lexical weight.
- Authors scope the findings to this graph, these seeds, and this benchmark, and flag limits of the relevance labels.

### When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation — `2612.34833`
Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto · **University of Rome Tor Vergata (Human-Centric ART)** · cs.CL · Dec-21
- Defines **retrieval-induced epistemic drift**: final factual stance shifts toward unsupported claims because retrieved evidence is treated as authoritative. Evaluation separates attribution (reporting what a source claims) from endorsement (concluding it is true), anchoring factuality to an external reference.
- Controlled audit of Gemini, Perplexity, and ChatGPT on 30 Italian high-stakes questions: contaminated retrieval lowers factuality **0.84 → 0.55** and pushes **46 of 90** answers into false balance or endorsement, with no toxicity increase (invisible to surface-level safety signals).
- **Shielded RAG** — a single system-level instruction to attribute retrieved claims and assess them against established scientific/institutional consensus before concluding — removes all high-endorsement outputs (46/90 → 0/90) and recovers factuality to **0.77**, but slightly lowers factuality on the assistant that resisted contamination. Authors flag preliminary results and possible coupling between shield output format and endorsement rubric; release outputs, prompts, scoring code.

## 5. Detailed picks — theory, mechanism design, safety, LLM systems, agents (Dec-21)

### Constant-factor Maximin Share Allocations over Subadditive Valuations — `2612.35816`
Rian Neogi, Kanstantsin Pashkovich, Chaitanya Swamy · **University of Waterloo** (p.1 footnote) · cs.GT · Dec-21
- Resolves affirmatively whether constant-approximate maximin share (MMS) allocations exist for subadditive valuations: **9-approximate MMS allocations exist**, and a polynomial-time algorithm (demand-oracle access) computes a **271-approximate** MMS allocation.
- Combines two allocations — mirroring bids (MacRury et al., SODA 2027) and local search (inspired by Ghodsi et al., EC 2018) — such that every player gets a constant fraction in at least one; Feige (EC 2026) then implies a single allocation with a constant fraction for all.

### PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions — `2612.34308`
Xin Guo, Huajie Chen, Qianyu Chen, Shang Wang, Chi Liu, Jialiang Shen, Jingjing Guo, Tianqing Zhu · **City University of Macau / The University of Sydney / Xidian University** (p.1 footnote) · cs.CR / cs.AI · Dec-21
- First watermarking framework for System One decision models (Jev-like): tags statements with secret pseudo-word markers, with a secret key deciding whether each marker affirms or negates; ownership tested by sending a suspicious application marked and plain statements and checking action agreement via randomization test.
- Trains the model during RL for Calibrated Decisions so the watermark stays valid for whatever question the model is asked, addressing action-only access and unknown deployment tasks (abstract only; no headline numbers).

### Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves (SafeGate) — `2612.33934`
Zesen Liu, Yuxuan Guo, Ranjie Duan, Richeng Xuan, Zhichao Hu, Dongdong She · **HKUST / Tencent Hy** · ICLR 2027 · cs.AI · Dec-21
- Identifies **self-reinforcing failure (SRF)**: an agent makes an unsupported claim, later treats that claim as confirmation, and uses it to justify an unsafe action; formalizes reasoning noninterference with respect to external support.
- **SafeGate** separates safety-state updates from the agent's own reasoning via a source-isolated encoder + gated recurrent updater maintaining a Safety Boundary State from prior state and latest tool exchange; base LLM frozen, state producer trained with reconstruction + decision distillation.
- On Agent-SafetyBench SRF subset raises Qwen3-8B Safety **31.8% → 74.0%** (no thinking) and 55.2% → 73.4% (thinking); across five backbones average safety gain 29.4% / 21.8%.

### Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable — `2612.35423`
Jerry Bao · (no affiliation printed) · cs.LG / cs.AI / cs.DS / math.OC · Dec-21
- Proves **no non-clairvoyant scheduler** can approach the optimal mean end-to-end latency scheduler; then introduces **Time-Asymmetry**, a clairvoyant polynomial-time scheduler that provably approaches the optimal scheduler on nontrivial request workloads.
- Exact optimal scheduling is strongly NP-hard; simulations show Time-Asymmetry outperforms contemporary clairvoyant schedulers with strong proven latency guarantees (no unique informational advantage).

### Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule — `2612.34357`
Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz · **Amap Alibaba / University of New South Wales / CSIRO** · ICLR 2027 · cs.LG · Dec-21
- Observes **implicit step decay** in Muon: weight norms grow while update norms stay nearly constant, so each update moves weights by a shrinking fraction even at constant LR; the angular step decays due to weight growth rather than the LR schedule.
- **ASM** keeps Muon's orthogonalized update direction but sets each update length to a prescribed fraction of current weight norm; drop-in modification adding only norm computations.
- Consistently improves over Muon and recent Muon variants on language modeling and image classification with limited overhead (abstract only; no headline numbers).

### Broken Promises: Agent Abuse in the ERC-8004 Ecosystem — `2612.34920`
Chong Chen, Shuohan Wu, Yuhan Jin, Yi Sun, Xiaohu Yang, Jiachi Chen · **Zhejiang University / Institute of Computing Technology, CAS / UCAS / Hangzhou Institute of Blockchain and Data Security** · cs.MA / cs.AI / cs.SE · Dec-21
- Characterizes ERC-8004 agent lifecycle (identity, descriptor, declaration, endpoint, evolution), identifies five abuse classes, and builds **AgentVet** auditing tool (97.95% precision) analyzing registrations, metadata, endpoints, and historical changes.
- Across **143,013** ERC-8004 agents on Ethereum, BNB Smart Chain, and Base: **135,580 (94.80%)** cannot provide any meaningful service; **141,247 (98.77%)** exhibit at least one form of abuse (metadata poisoning, shadow endpoints, etc.).
- Among 1,616 A2A/MCP interaction traces, judge marked only 5.51% passing all four layers.

### ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back — `2612.34404`
Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn · **Korea University** · cs.DC · Dec-21
- Replaying an agentic SWE-bench trace, distinguishes a recompute regime (active sessions exceed GPU+host working set; recomputation degrades serving) from a reuse regime (working set fits; only store/load cost remains). Shows default **write-through** makes the host tier inclusive of GPU, entering the recompute regime with a smaller working set and needing up to **2× host memory** of write-back to meet the same SLO.
- **ZipBack** integrates lossless compression into write-back: GPU compress/decompress with a fixed-length code using GPU idle time at each eviction and bounding decompression resources; even with compression, stores/loads are faster than native SGLang, and fixed-size slots hold **1.4×** as many tokens.
- Meets the SLO with **2–2.9× less host memory** than write-through, matching or exceeding write-back throughput in the reuse regime.

### CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents — `2612.35695`
Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh · **Independent Researcher** · cs.AI · Dec-21
- Open-source Linux prototype targeting three bottlenecks in stock Linux + vLLM 0.35.0 for many stateful agents on a tight-RAM host: zero-swap sandbox reclamation (merge only dirty 4 KiB guest pages into a sparse NVMe delta file and exit the idle VM), quantized ETA eviction (`auto_belady`) using queue-wait/tool-duration EWMAs, and Virtual Finish Time deadlines to bound arrival cut-in, with shared NVMe I/O.
- Packs **1,024/1,024** calibrated C microVMs and **512/512** Python 3.14 microVMs in 5.0 GiB RAM with zero OOMs/zero swap. On live vLLM 0.35.0, `auto_belady+Pri` cuts makespan 5.9% and median TTFT 17.1% vs ARC+Pri; a randomized mixed coding fleet at N=48 improves makespan 13.2% and cuts NVMe reads 28.3% vs LRU+FCFS, trading slower cold Complex Turn-0 (67.1 vs 33.1 s) for faster warm turns (9.19 vs 11.5 s).
- At N=96, VFT completes 96/96 agents with zero timeouts while exposing a structural limit: stock vLLM pins a 3.0 GiB CPU KV buffer at startup, so KV hits drop to 28.7% once live KV reaches about 15 GiB.

### FolioKV: State-Complete Prefix Reuse for Disaggregated Sparse-Attention Serving — `2612.34721`
Chunyang Zhao · **Tencent** · cs.LG · Dec-21
- Sparse-attention server can hold a session's main KV history yet fail to reuse it because the model's index (per-position keys that select historical tokens) may be evicted; defines the **state-complete prefix contract** — a reusable prefix ends at the earliest missing position in any required group.
- Disaggregated prefill-decode system with selection-driven read-plan materialization (SRP), backing-aware reclamation (BAR), owner-mapped compact sharded indexer state (OMS), and per-domain allocation (PDA).
- On GLM-5.3 with two eight-H20 nodes vs tuned vLLM/HiSparse: cold 1M-token TTFT **−44.1–44.6%** (largely SRP), four-session wall time **−75.3–75.4%** (largely BAR), and eleven 512K requests makespan **−21.7%** at a 20 GiB device-KV budget where baseline refuses the eleventh; at 24–28 GiB the gap is 5.1–5.4%.
- Gains bounded: cold-sweep TTFT crossover between 256K and 384K (2.7–6.3% slower at 64–192K); one 16-request 256K completion run is 13.0% slower in one order. Pre-registered wave-2 quality screen (286 cases, 294 rows) shows equivalence ±0.05 in both orders; authors note it is not an official benchmark score or lossless-precision proof.

### TRIPWIRE: Risk-Calibrated Commitment for Tool-Using Agents — `2612.33776`
Zhengtao Yao, Qishi Zhan, Liang He, Minxuan Hu, Zihan Dong, Zixiang Zhou, Siheng Wang, Junhao Dong, Yan Wen · **University of Southern California / Marquette University / Tongji University / Cornell University / Georgia Institute of Technology / Peking University / Nanyang Technological University** · cs.AI · Dec-21
- **TRIPWIRE** estimates commitment risk of a proposed action from predicted failure likelihood and action irreversibility with an application-dependent severity cost, then combines it with expected fallback failure risk to obtain **avoidable commitment risk** (expected harm escalation can prevent); calibrates the policy to a target level of residual irreversible harm among autonomously executed actions.
- Across multiple agent backbones and tool-use environments, reduces realized irreversible harm at matched escalation budgets relative to uncertainty-based routing and mutation gating. Oracle analyses identify failure recognition as the main bottleneck; agent representations reveal failures beyond scalar confidence during autonomous tool execution.

### Route Teams, Not Agents: Team-Value Learning for Multi-Agent Reasoning — `2612.33917`
Hengjia Liang · **Independent Researcher** · ICLR 2027 · cs.MA · Dec-21
- **TeamRoute** separates offline outcome learning from online constraint-aware routing: Experience Brain combines context-dependent role, pairwise, and cardinality factors in a latent score space and decodes them into quality/resource estimates; Rational Scheduler uses skill- and capacity-aware optimal transport to generate candidates, then a frozen predictor screens budgets and minimizes predicted cost within a quality tolerance.
- Analysis characterizes a limitation of additive latent scores and derives a conditional quality-loss bound involving prediction error, quality tolerance, and candidate restriction.
- Experiments across reasoning benchmarks show improved average accuracy and favorable accuracy-budget trade-offs; ablations support structured set-level prediction, selection among unseen agent combinations, and transport-guided candidate generation.

### Improved Regret Bounds for Stochastic Contextual Bandits with General Constraints — `2612.35010`
Ahmed Ben Yahmed · **Criteo AI Lab, Paris / CREST, ENSAE, Institut Polytechnique de Paris / FairPlay joint team, Inria** · ICLR 2027 · cs.LG · Dec-21
- Contextual bandits with general constraints under general realizability (reward and cost functions in rich function classes). Develops a **purely primal** framework using online regression oracles to estimate reward/cost functions and sequentially solve approximations of the offline benchmark, in contrast to prevailing primal-dual methods that yield Õ(√T) on both regret and cumulative constraint violation.
- Attains **logarithmic instance-dependent regret** while preserving Õ(√T) constraint violation; results hinge on a refined analysis of the offline benchmark structure. (Constrained contextual bandits — rec/ads-adjacent theory.)

### When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space — `2612.35476`
Baiyang Dai, Yuanda Xu · no affiliation printed (corresponding email @math.princeton.edu) · cs.LG · Dec-21
- Frontier models as interactive **Weight-Space Programmers (WSP)** inspect activations and rewrite neural weights via code without gradient descent. In an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL (**+41.9 ± 5.9 pp HarmBench** across three seeds) where static localization baselines stall (≤ +2.1 pp), sequentially peeling four nearly orthogonal refusal subspaces.
- Self-surgery: tested 4B models attempt self-edits without refusing yet stage zero valid patches; Qwen3.8-27B erases **+44.2 pp** of its own refusals and 510B-class DeepSeek-V4.1-Flash executes online live self-surgery to **92.5% HarmBench** (+74.6 pp) with intact GSM8K/MMLU-Pro, far surpassing offline recursion (26.7%).
- Defenses: mechanistic auditing exposes SwiGLU reader bypasses and inert LLM-designed switches; two deterministic zero-LLM **5% weight-locking** defenses (Lock-and-Entangle, Lock-and-Reinforce) block **96.4%** of Qwen3-4B-SafeRL attack gains across three seeds inside a trusted execution boundary and halt autonomous live self-surgery at 27B and 510B scale (0 live weight updates). On looped Transformers, shared-weight edits compound monotonically with test-time loop depth; 4-pass recurrence destabilizes nonzero defense implants.

## 6. One-liners (26 remaining notable Dec-21/22 papers)

- `2612.36133` **NILES** — SMILES-like circuit language + NILESformer; 0.29 ps median timing error on industrial 7 nm, finds global optimum on 98% of enumerable subgraphs, repairs 67–71% of tightened stages.
- `2612.36092` **Who Is Watching Now, LLM or Human?** — 88,787 Claude Code tasks / 1,142,417 tool calls; refusals ~3.5%; auto-mode classifier blocks ordinary commands 5.7× less often; 64% of typed refusals redirect approach/scope/sequence.
- `2612.36113` **SpeechDecisionBench** — synthetic compositional speech-to-decision benchmark (binary, choice, ordinal); leading systems leave wide headroom on the Challenge subset.
- `2612.36125` **VE-Coder** — coding-agent video-editing harness with persistent editing state and complementary output assessment; Codex raises average scores by 11–16 points on CoVEBench and IVEBench.
- `2612.35194` **Efficient and Proportional Approval Ranking** — polynomial algorithm for prefix-JR + prefix-wPO; some profiles admit no ranking satisfying both prefix-JR and prefix-PO; prefix-EJR + wPO incompatible.
- `2612.35232` **Computing Equilibria in Discrete Tullock Contests** — EPTAS for ε-well-supported Nash equilibrium; PPAD-hard for ε=1/N with non-convex costs; FPTAS for symmetric shared-menu case; exact poly-time for integer-range convex costs.
- `2612.34253` **RepeatMem** — attachable scope-aware agent-memory retrieval materializing reusable key-to-session paths; Boolean selection program + logical-distance ranking; improves accuracy/coverage across 3 benchmarks and 3 memory systems.
- `2612.33946` **WorldOPD** — teacher generates worlds/tasks and simulates student action consequences for on-policy distillation; better cross-environment generalization than real-env OPD and mitigates mixed-RL cross-domain interference.
- `2612.33942` **How Robust Are Activation Probes for LLM Monitors?** — probes generalize across paraphrases but lose accuracy on claims buried in long context; minimax adversarial updates preserve untruthful answers while evading retrained probes (median AUROC approaches chance at selected checkpoints).
- `2612.33864` **S1Skills** — System-I model selects skills from a 10,000-skill noisy library; Jev matches LLM-judge accuracy 31× faster, matches trained retriever at 1.4× speed, beats BM25 by 15 points; +18%/23% agent reward.
- `2612.34801` **Everyone Learns, No One Experiments: Free-Riding in Collaborative Data Acquisition** — equilibria solve one convex program; total equilibrium experimentation spend bounded by a fixed cap; information-value payment restores efficiency, cuts error bound 3× at 32 firms.
- `2612.33791` **Two Birds with One Market** — polynomial-time 2/3-GMMS + EF1 and 4/5-PMMS allocations for additive valuations, improving φ−1≈0.618 and (√17−1)/4≈0.781.
- `2612.35151` **Contrastive Self-Distillation from User Feedback (CoSD)** — cancels message-independent score-shift confound by contrasting real user message against random reference messages; outperforms SDPO across backbones, corpora, on/off-policy.
- `2612.35076` **Tunnel-Taught: Mirroring Frontier Rankings in a Wind Tunnel, Then Matching Them for $5.82** — lattice Boltzmann wind tunnel over 29 untuned models, 2,048 CMA-ES runs, 5 ppm autodiff; 12-cell practice judge tracks 24-cell official judge (Spearman ρ=0.987 over 48 blind shapes); uncontaminated exam ranks same top three untuned models as Dec-2026 general-intelligence leaderboards; 655 non-adversarial answers exposed five simulator bugs, patching cut max sub-cell offset spread 3.60→0.017 in C_D; LFM3-1.7B trained for $5.82 ties top frontier median (1.103 vs 1.105, >20× faster: 1.2 vs 25.7–33.5 min); leakage audit caught 7/64 tasks sharing exam cargo at lower Re, retraining with zero overlap keeps SFT intact (1.118) while shifting GRPO rank 1→6 of 38; 5 ppm autodiff climbs uphill from drag floor (1.099→1.118–1.123) because shedding noise exceeds gradient 4–5×.
- `2612.34841` **Confirming a Known Fact Can Cost Language Models Correct Answers Elsewhere** — Gemma/Qwen/GLM, 32 items each, one query across four two-step questions; when reply confirmed a known first fact and prompt supplied the second, Gemma/Qwen answered that question right yet averaged 0.281/0.234 fewer correct answers per item than with no reply; Gemma abstained 35/37 cases where it lost a correct answer elsewhere vs Qwen wrong 25/44; showing a list of questions judged answerable unaided adds ~0.30 more correct answers per item; 28.2%/31.6% of gain came from questions addressed by neither original nor replacement query.
- `2612.34737` **Continual Learning from a Year of News** — sequential CPT on unseen 2025 Common Crawl News, 206k generated questions; fact acquisition depends mainly on statement frequency and document diversity; frequent statements alone do not guarantee long-term retention — retention depends on subsequent data distribution, with later mentions of the answer (especially in related contexts) predicting it; interventions confirm exposure to answer entity and context both drive retention; generalizes across model families/sizes; open testbed CLKairosNewsQA.
- `2612.35887` **Do LLMs Have Research Taste? BoLeBench** — grades foresight with hindsight from parallel agent rollouts on ML research tasks under matched compute; LLM reads outcome-free abridged descriptions of two attempts and predicts which scored higher; 4,059 blinded pairs from four corpora; on AI4AI pairs with a clear boldness gap a simple pick-the-bolder heuristic beats every full-description judge; top judge 70.3% on agent-attempt corpora vs 66.4% nine-judge majority; pick best of ten right 36.0% vs 10% chance; on 16-judge leaderboard no adjacent ranks separate statistically.
- `2612.34157` **Efficient First-Order Contextual Bandits with Large Action Spaces** — continuous actions and contextual combinatorial semi-bandits (CCSB) under realizability with mean-loss class F and online regression oracle; finite-F regret O(√(L_T* log|F| / h) + log|F|/h) for continuous actions and O(√(A L_T* log|F|) + A log|F|) for CCSB with A base arms; no prior knowledge of L_T*; adaptive relaxation of the decision-estimation coefficient optimization plus Hellinger-type estimation penalty; new one-sided error bound for off-policy evaluation via log-loss regression.
- `2612.35102` **Post-Training Loops Work in Hybrid LLMs** — loop shared middle layers twice in pretrained 9B/27B hybrid models by training shared middle layers, freezing surrounding layers, and using a small gate to control what first pass sends to second; math/science with exactly 1,024 thinking tokens: +4.8 pp (9B) and +4.7 pp (27B) over matched single-pass; 27B scores 88.3% across math/science/code at 65K budget (vs 86.0% pretrained) with 50% fewer thinking tokens on average; on 9B separate recurrent states + shared attention cache preserves 91% of second-pass gain at equal thinking length with no retraining and no extra attention KV memory per token.
- `2612.34279` **LinTree** — plug-and-play linearization adapter after the first layer; query-guided hierarchical tree compresses long inputs into a fixed 256-token prefix, keeping downstream backbone compute constant; phase-synchronized positional indexing + local copy-pointer preserve order and verbatim recall without retraining trunk; adapts frozen 27B in ~2.5 h (1,000 steps) on one 80GB GPU with 8K sequences; across Gemma-3-27B-IT, Mistral-7B, Qwen3-14B extrapolates to 128K tokens, sustains high needle-in-a-haystack accuracy in <2 s (3.6×–15.1× faster), matches full-context single-document LongBench quality with lower perplexity, resolves multi-hop/HashHop via iterative routing.
- `2612.34879` **NullSlot** — prefix-frozen dense/sparse MoE with adapter-free early-layer routing and default-off posterior adapters (cartridges); closed-form gate Pure-1C filters unrelated prompts, checks top match leads runner-up via constant-time Fisher-LDA projection and falls back; on Qwen3.5-27B and Qwen3-30B-A3B doubles verified skill-check pass rate over base with zero general-task activations, rejects 93.8% of uninstalled related-skill queries (4.25× fewer wrong triggers than calibrated 4B retriever), cuts TTFT up to 5.5× vs prompt retrieval; at 1,000 skills beats the retriever by >20 pp in exact routing while abstaining cleanly after removal; transfers to external benchmarks, enables in-place policy swaps and exact restoration across 300 real cartridges.
- `2612.33999` **Which Memories Are Worth Consolidating? (CoMP)** — selects memories whose induced updates can persistently improve the memory-free policy; memories guide trajectory generation and RL consolidates useful behaviors, selecting by compatibility with memory-free policy improvement; ALFWorld, WebShop, ScienceWorld: up to +16.5% relative ALFWorld average performance and +12.7% WebShop task score over GRPO across model scales; generalization benefits on held-out ScienceWorld tasks.
- `2612.34425` **Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment (Messi)** — ICLR 2027; memory-state reward from changes in answerability across consecutive memories using gold-answer likelihood under a frozen reader; conversation-level credit assignment for search and memory-writing actions; seven QA benchmarks: 45.41% / 48.89% average exact match with Qwen2.5-3B/7B; positive-gain memory updates +10.9% relative to MemSearcher; needs only final-answer annotations, no inference-time scoring module.
- `2612.34832` **Homogenization Without Repetition in Verifiable LLM Post-Training (GroupOT)** — binary verifiable rewards lock in homogenization; KL penalty lifts per-prompt melody uniqueness 49.0%→98.2% while pitch coverage moves only +0.47 pp; GroupOT rewards passes against human references via group unbalanced optimal transport, shifting reward from crowded defaults to rarer human patterns at fixed mean valid reward; +6.30 pp folk pitch coverage over matched-KL binary training; on 120 held-out Python problems structural coverage 19.1%→27.1% and Pass@1 +4.86 pp; general language/coding accuracy holds; blind listening confirms higher melodic variety.
- `2612.36088` **CausalCache** — ICLR 2027; training-free cache allocation for diffusion robot policies preserving task-space fidelity; single-block interventions recompute full suffix, end-effector pose objective measures position/orientation errors; fixed-budget compiler minimizes tail risk; no policy retraining or task-success labels; RoboTwin2 retains near-full task success with 76.7% block reuse, 3.94× action-denoising and 2.83× complete-policy inference speedups; 8 calibration episodes comparable to 40; SmolVLA on physical SO-101 across three manipulation tasks.
- `2612.36082` **Goal Recognition in Incomplete Domain Models: Rationality as Model Evidence** — AAMAS 2027 main track; jointly reasons over actor's goal and possible completions of incomplete domain model; hard constraints rule out inconsistent completions and favor completions under which observed behavior is rational/goal-directed; landmark-based recognizer samples completions without a planner; PGCS planning-based recognizer weights completions with plan-cost likelihood; both improve on established landmark method on incomplete-domain benchmark, margin larger for more incomplete models; PGCS highest F1 when time budget allows.

## 7. CTR / ads / recommendation sweep

- Keyword sweep over the **508** new-to-wiki, sibling-absent records (titles + abstracts, word-boundary where appropriate):
  - `click-through`: **0** · `click through`: **0** · `\bCTR\b`: **0** · `click prediction`: **0** · `conversion rate`: **0** · `\bCVR\b`: **0** · `ad auction`: **0** · `auto-bid*`: **0** · `sequential recommendation`: **0**.
  - `pacing`: 3 false positives (`2612.35309` dark-ship classification, `2612.33894` ECG synthesis, `2612.35675` activity signatures) — none budget pacing.
  - `advertis*`: 1 false positive (`2612.34920`, "advertised capabilities" in agent-ecosystem paper).
  - `recommend*`: 9 hits, none a dedicated recommender-system paper (e.g., `2612.35131` legal-document classification, `2612.35112` medical agents, `2612.34839` recovery-method evaluation).
  - `retriev*`: 50 hits; `rerank`: 3 hits (`2612.35444`, `2612.34169`, `2612.34350`).
- **CTR proper is dry for the 17th consecutive report** (matches today's `arxiv-daily` count). No dedicated CTR-prediction, ad-ranking, auto-bidding, or budget-pacing paper among the 508 remaining records.
- **Where the rec/ads papers went:** both siblings cover the dedicated recommendation/advertising lane this window — `arxiv-daily` has CEOS `2612.33820` (CVR/click-path, WSDM 2027) and deployed ads work `2612.34300` / `2612.35210`; `arxiv-ai-search` has DualSpec `2612.34193`, CVGR² `2612.35385`, CoRePo `2612.36097`, MINT `2612.35836`, OVHead `2612.34997`, Large Decision Models `2612.36042`, retriever neurons `2612.36120`, JevRerank, and dormant-recommendation reachability `2612.34130`. Cross-referenced there, not repeated here.
- **Rec/IR/ads-adjacent papers in this report's remaining set:**
  - Retrieval / RAG: `2612.35420` compiled LLM-wikis vs raw documents, `2612.33889` query-biased snippets, `2612.35738` multi-hop RAG evidence-ladder audit, `2612.33760` ThreadAtlas, `2612.34002` HyperGNN-RAG, `2612.34231` hippocampus-inspired biomedical node index, `2612.34833` epistemic drift in RAG, `2612.35915` multi-modal RAG in vector-relational DBs (one-liner pool), `2612.34597` OUKD higher-education corpus.
  - Bandits / constrained online learning (rec/ads-adjacent theory): `2612.35010` constrained contextual bandits (detailed), `2612.34157` large-action contextual bandits/semi-bandits (one-liner), `2612.35010`/`2612.34438`/`2612.34328`/`2612.34531`/`2612.35387` bandit/matching theory in the remaining pool.
  - Serving / agent infrastructure: `2612.34404` ZipBack, `2612.35695` CoPack-Agents, `2612.34721` FolioKV, `2612.34363` KV cache migration, `2612.35034` MoC.
- No dedicated sequential-recommendation paper, CTR architecture, or online CTR A/B result in the remaining 508.

## 8. Flags & caveats

- **Strict-24h window is thin (8 records, only 3 remaining here)**: the 3 remaining strict-24h papers are `2612.36143`, `2612.36153`, `2612.36155` (all detailed above). The other 5 strict-24h records are covered by today's `arxiv-daily` (2) and `arxiv-ai-search` (3). Freshest visible record is `2612.36097` at `2026-12-22T05:10:01Z` (covered in `arxiv-ai-search`). Dec-23 = 0 visible is announcement/indexing lag, not evidence of zero submissions.
- **Rate limiting**: the Export API returned HTTP 429 on the first bulk harvest attempt; the completed harvest used paced requests with retries. Counts come from explicit `submittedDate` range queries over six categories.
- **Sibling overlap**: 85 of 593 records are covered by today's two siblings — 48 in [`arxiv-daily`](arxiv-daily.md) (all in-window) and 37 `arxiv-ai-search` picks in-window (that report has 48 picks total, 11 outside this window's six-category scope). The siblings' pick sets are mutually disjoint and disjoint from this report's 52 picks. Arithmetic: 593 = 508 remaining (this report) + 48 `arxiv-daily` + 37 `arxiv-ai-search` in-window + 0 older wiki. Note `arxiv-ai-search` reports a broader harvest (including 7-category and fill-in picks); this report's 6-category window sweep is narrower and fully reconciled within its own range.
- **Affiliation**: extracted from PDF p.1 text/footnotes where printed; not inferred beyond printed text. `2612.35423` prints no affiliation; `2612.34231` prints no institution name (emails @snu.ac.kr / @narainformation.com); `2612.35476` prints no institution (corresponding email @math.princeton.edu); `2612.35695` and `2612.33917` list Independent Researcher; `2612.36128` lists Cekura; `2612.34721` Tencent; `2612.34404` Korea University; `2612.35420` Amazon; `2612.33760` Illinois State University; `2612.34002` Tianjin University; `2612.34833` University of Rome Tor Vergata; `2612.33776` seven institutions listed above; `2612.35010` Criteo AI Lab / CREST ENSAE / FairPlay Inria; `2612.36056` seven institutions listed above; `2612.36155` Qinghai University / Qinghai Institute of Technology; `2612.35816` University of Waterloo; `2612.34308` City University of Macau / University of Sydney / Xidian University; `2612.36143` CUHK / Nanjing Medical University; `2612.36153` KAIST / Seoul National University; `2612.36109` POSTECH; `2612.33889` University of Queensland / CSIRO; `2612.35738` Microsoft; `2612.33934` HKUST / Tencent Hy; `2612.34357` Amap Alibaba / UNSW / CSIRO; `2612.34920` Zhejiang University / ICT CAS / UCAS / Hangzhou Institute of Blockchain and Data Security.
- **Metrics are author-reported**, not reproduced. All summaries use abstracts/metadata only; full text was read only for PDF p.1 affiliations (plus keyword searches for affiliation footnotes).
- No `raw/` changes. Temporary feeds/caches/PDFs are under the session temp directory only and were removed after use.

## 9. Cross-references

- Same-day sibling: [`arxiv-daily`](arxiv-daily.md) (2026-12-23) — 24 featured + 24 one-liners, covers 48 of the 593 records (incl. strict-24h `2612.36146`, `2612.36154`, CEOS `2612.33820`).
- Same-day sibling: [`arxiv-ai-search`](arxiv-ai-search.md) (2026-12-23) — 48 picks, 37 of them inside this window (incl. strict-24h `2612.36097`, `2612.36136`, `2612.36145`, and the recommendation/CTR lane).
- Prior check: [`arxiv-paper-check`](../2026-12-22/arxiv-paper-check.md) — Dec-19/20 weekend batches, 20 detailed + 11 one-liners.
- Run log: [`wiki/log.md`](../../log.md).
