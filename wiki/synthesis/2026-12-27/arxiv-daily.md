---
title: arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-27)
type: synthesis
created: 2026-12-27
updated: 2026-12-27
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, agent-memory, agent-harness, agent-evaluation, long-context, kv-cache, serving, embedding, reasoning, alignment, recommendation, retrieval, reranking, sequential-recommendation, time-series, forecasting, anomaly-detection, games, game-theory, multi-agent, nash-equilibrium, daily-digest]
---

# arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-27)

**24 featured papers + 24 one-liners, all new to the wiki** — the fresh **Dec-24 wave** (API-visible batch timestamped through `2026-12-24T18:59:57Z`). The harvest is dense in LLM agents, memory/context management, and evaluation (agent harnesses, judge bias, oversight budgets, agent memory, social simulation, caregiver-support agents), with a smaller but real recommendation/IR lane (review-guided sequential augmentation, static embeddings), time-series/forecasting work (anomaly detection/prediction, text-enhanced forecasting, serverless keep-alive forecasting), game-theory/multi-agent learning, and a systems/serving pick (VLM token reuse). There is no dedicated CTR/CVR/ad-ranking/auto-bidding paper in the in-window new-to-wiki pool.

> **Method note:** Harvest run 2026-12-27 (local 2026-12-27; UTC 2026-12-27) via the arXiv Export API (`cat:cs.IR`, `cat:cs.CL`, `cat:cs.AI`, `cat:cs.LG`, `cat:cs.MA`, `cat:cs.GT`, `cat:cs.CV`, `cat:cs.CR`; 600 entries each, sorted by `submittedDate` descending; 3s spacing between category calls) → **4,121 unique** base IDs. Freshest API-visible submission timestamp **`2026-12-24T18:59:57Z`** (`2612.41457`); no Dec-25/26/27 entries were API-visible at harvest time (announcement/indexing lag, not a claim of zero submissions). Base-ID dedupe against **13,208** distinct arXiv IDs already present under `wiki/`: **3,134 new-to-wiki** across all dates, of which **396 in-window** (`published >= 2026-12-24T00:00:00Z`): **Dec-24 = 396**. **Selection:** 24 featured + 24 one-liners are all Dec-24, new-to-wiki, and **0 of the 48 IDs** appear anywhere in `wiki/` before this page (verified against the wiki ID list). Affiliations were read from **PDF page 1** with PyMuPDF and recorded as printed; papers whose p.1 prints no clear affiliation are marked "Not printed clearly on PDF p.1" rather than inferred from emails or author lists. Abstracts are quoted verbatim from the Export API (whitespace-normalized, LaTeX kept as returned); **Key innovations** are my summaries; all metrics are **author-reported**, not reproduced. Temporary feeds, JSON caches, scripts, and PDFs were kept only under the pre-authorized session temp directory and deleted afterward; **no `raw/` changes**.

> **Sibling/reconciliation note:** No same-day `2026-12-26` or `2026-12-27` synthesis report existed on disk when this report was written (`wiki/synthesis/2026-12-26/` is empty). Prior reports through 2026-12-25 were included in the 13,208-ID dedupe set; none of the 48 IDs here appears in them.

**Lane notes (honest):**
- **CTR / CVR / ad ranking / auto-bidding — dry.** A keyword sweep over the 396 fresh in-window new-to-wiki records returns no dedicated click-through-rate prediction, conversion-rate prediction, ad-ranking, sponsored-search, auto-bidding, bid-shading, or pacing paper. `budget allocation`/`ctr` string hits were false positives (token pruning `2612.40326`, AES/IoT off-chain storage `2612.41093`, exposure-envelope security `2612.41280`).
- **Recommendation / IR.** Featured: SARAF review-guided sequential recommendation augmentation `2612.40880`; Blink static embedding recipe `2612.40504`; Lambda Meta Genesis scoped procedural memory for self-programming agents `2612.40671` (agent-memory/retrieval-adjacent). One-liners add memory-in-the-last-place for coding agents `2612.41406` and sparse-attention query clustering `2612.40324`.
- **Sequential modeling / time series / forecasting.** Featured: CISE constrained-initial-state anomaly detection `2612.40863`; anomaly-score prediction `2612.40842`; ReMaTS text-enhanced time-series forecasting `2612.40551`; zero-shot foundation-model forecasts fused with arrival hazards for serverless keep-alive `2612.40401`. One-liners add CPformer `2612.40413` and radar-rainfall bias correction `2612.40160`.
- **Games / game theory / multi-agent strategic learning.** Featured: anonymous-game approximate Nash complexity `2612.41106`; fully online decentralized learning in Markov $\alpha$-potential games `2612.40623`; 3DGameAgentBench for coding agents under changing game requirements `2612.41291`. One-liners add zero-shot coordination `2612.40925`, self-decision distillation `2612.41022`, and game-asset retrieval `2612.40312`.
- **LLM/agent systems, memory, serving, evaluation.** The largest lane: Looped Weight-Space Programming `2612.41432`, LLM-as-a-judge bias audit `2612.41429`, Audit Starvation for budget-constrained agent oversight `2612.41276`, SocietyFold social simulation `2612.41259`, KV-retention `2612.41245`, long-context hybrid attention `2612.41283`, DemenCare caregiver-agent evaluation `2612.41344`, VLM serving token reuse `2612.40534`, GraphRAG aircraft design `2612.40937`, and more.

---

## §0 At a Glance

| # | Paper | Type / Venue | Institution / Company | Lane |
|---|-------|--------------|-----------------------|------|
| 1 | Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning | Preprint | MBZUAI | LLM-synthesized weight-space programs / algorithmic reasoning |
| 2 | Auditing LLM-as-a-Judge Biases in Decision Models | Preprint | University of Southern California | LLM-as-judge / decision-model bias audit |
| 3 | PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies | Preprint | Nanyang Technological University (Physical Vision Group) | Physical simulation / world model |
| 4 | Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It | Preprint | Independent Researcher (Vienna) | Agent oversight / budgeted auditing |
| 5 | Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs | Preprint | Not printed clearly on PDF p.1 (author emails only) | JEPA / representation learning |
| 6 | SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model | Preprint | University of Hong Kong; Peking University; Independent Researcher; NUS; PKU SZ; NTU; Zhejiang Lab (as printed) | Multi-agent social simulation / world model |
| 7 | Reversing the Matthew Split in KV Retention | Preprint | Hong Kong University of Science and Technology (Guangzhou) | Long-context KV retention |
| 8 | DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support | Preprint | U. Tennessee Knoxville/UTHSC; U. North Texas; U. Mississippi | Caregiver-support agent evaluation |
| 9 | HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models | ICLR 2027 | CAS IA; UCAS; Zhongguancun Academy; Peking University; Beihang; Zhongguancun Institute of AI | Long-context VLM efficiency |
| 10 | SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback | Preprint | National University of Singapore; Singapore Management University | Sequential recommendation / data augmentation |
| 11 | Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory | Preprint | Jinan University; Meta Entropy Extreme Way AI Tech (Guangzhou) Co., Ltd. | Self-programming agents / procedural memory |
| 12 | Discriminative Flow Matching: A Teacher-Guided Feature Regularizer | Preprint | IISc Bengaluru; IIT Guwahati | Representation learning / flow matching |
| 13 | Blink's Awakening: A Recipe for Fast Static Embedding Models | Technical report | Minish | Static embedding models / retrieval efficiency |
| 14 | CISE: Time Series Anomaly Detection as Constrained Initial State Estimation | Preprint | Zhengzhou University | Time-series anomaly detection |
| 15 | Predicting Anomaly Scores, Not Signals: Anomaly Future Score for Multivariate Time Series Anomaly Prediction | Preprint (submitted to IEEE TKDE) | Not printed clearly on PDF p.1 (author names only) | Time-series anomaly prediction |
| 16 | ReMaTS: Residual Learning with History-Matched Difference Supervision for Text-Enhanced Time Series Forecasting | Preprint | South China University of Technology | Time-series forecasting / multimodal |
| 17 | Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions | Preprint | UC San Diego; USC; Columbia; Rice; UW–Madison | Time-series forecasting / systems decision |
| 18 | Settling the Complexity of Computing Approximate Nash Equilibria in Anonymous Games | Preprint | Brown University | Game theory / Nash equilibrium complexity |
| 19 | Fully Online Decentralized Learning in Markov $α$-Potential Games with High-Probability Nash Regret and Last-Iterate Guarantees | Preprint | University of Illinois Urbana-Champaign | Multi-agent learning / Markov games |
| 20 | 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements | Preprint | CUHK + many collaborating institutions (see p.1) | Coding-agent benchmark / game development |
| 21 | AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models | Preprint | Huazhong University of Science and Technology | VLM efficiency / industrial anomaly detection |
| 22 | REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era | Preprint | RIKEN AIP; University of Tokyo | Agentic multimodal tool use / remote sensing |
| 23 | Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design | Preprint | KAIST; Hanyang University; NARNIA LABS | Agentic GraphRAG / engineering design |
| 24 | TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving | Preprint | KAIST; Meta (author affiliation listed); Inha University | VLM serving / token reuse |

---
## §1 LLM Agents, Memory & Oversight

### 1.1 Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning
- **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan (equal contribution marked for first two)
- **Institution/Company:** MBZUAI (as printed on PDF p.1)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41432
- **Primary category:** cs.LG
- **Abstract (verbatim, API):** Loop Transformers can solve algorithmic tasks by iterating a small, weight-shared block, but hand-designed looped programs are hard to scale beyond simple routines. We introduce Looped Weight-Space Programming (LoopWSP), which frames long-context algorithmic reasoning as synthesizing executable looped Transformer weights from a natural-language specification. An LLM acts as a compiler: given a task description, it generates code that instantiates parameters for a fixed, loop-unrolled Transformer scaffold, producing a program that runs in pure weight space and can be iterated to arbitrary sequence lengths. A deterministic verifier executes the synthesized program on held-out tests, providing pass/fail feedback for iterative repair. Across 29 benchmarks spanning BFS, dynamic programming, arithmetic, and simulation, LoopWSP synthesizes programs that generalize to 10^4-token inputs, while baselines collapse far earlier. The resulting programs are also efficient: on tasks where a frontier model remains accurate at 512 tokens, LoopWSP is 1000x cheaper in FLOPs per solved instance, and its advantage grows with context length. By turning an LLM into a compiler for looped weight-space programs, LoopWSP turns long-context algorithmic reasoning into a problem of program synthesis rather than context-window extension.
- **Key innovations (summary):**
  - Treats looped Transformer weights as an executable program target: an LLM compiles a natural-language task spec into code that instantiates parameters for a fixed loop-unrolled Transformer scaffold.
  - Uses a deterministic verifier + iterative repair loop, so synthesis is grounded by execution rather than only text feedback.
  - Claims length generalization to 10^4-token algorithmic inputs across 29 benchmarks (BFS/DP/arithmetic/simulation), with large FLOP savings versus frontier-model inference at matched accuracy points (author-reported).

### 1.2 Auditing LLM-as-a-Judge Biases in Decision Models
- **Authors:** Wanqiong Deng, Zixiang Xu, Yue Zhao
- **Institution/Company:** University of Southern California
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41429
- **Primary category:** cs.CL
- **Abstract (verbatim, API):** Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it changes the outcome. Generative LLM judges favor an answer for its position, a majority, an authority, or self-authorship; decision models are trained from such LLMs, their backbones. Do they carry these biases, and how does training change them? We audit 20 decision models for seven biases, comparing 19 open-weight models with their backbones. For six, we read an option's probability before and after one detail changes; for backbone preference, models judge blind pairs from their backbone and an unrelated model. Tests, requests, and judgments are available as DECIBEL. Overall, decision models favor the first open-ended answer, follow authority statements, and prefer their backbone's answers; on financial questions, an authority backing the wrong option lowers accuracy from 79% to 53%. Training shrinks every cue's effect, with open-ended answer order and authority keeping the largest share; the more a backbone prefers its own answers, the more its models do. Models from one backbone vary widely, so each needs its own audit, especially for answer order and authority, before its probabilities drive decisions.
- **Key innovations (summary):**
  - Audits *decision* LLMs that output option probabilities (not free-form judges), connecting probability shifts to threshold-driven actions.
  - DECIBEL benchmark/protocol: 20 decision models, 19 open-weight backbone comparisons, 7 bias types including position/authority/majority/self-authorship/backbone preference.
  - Finds training reduces but does not remove cue effects; authority can drop financial-question accuracy 79%→53% (author-reported), motivating per-model audits before deployment.

### 1.3 Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It
- **Authors:** Aymen Fakhreddine
- **Institution/Company:** Independent Researcher, Vienna, Austria
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41276
- **Primary category:** cs.AI
- **Abstract (verbatim, API):** Oversight of LLM agents is often constrained by a small audit budget: only a few actions per episode can be reviewed. When violations are rare and unevenly distributed across types, common policies can starve some types entirely, leaving them undetected even as total violations remain high. We formalize this failure mode as audit starvation and study it in a controlled stochastic setting with heterogeneous violation types, type-specific harm, and episode-level detection risk. We show that round-robin allocation is harm-blind and can under-serve high-harm types, while uncertainty sampling and UCB-style exploration can be myopic under strict budgets. We propose STARVE-AUDIT, a constrained bandit policy that enforces a per-type coverage floor and allocates the remaining budget by an upper-confidence harm index. Across synthetic regimes and a small agent-log case study, STARVE-AUDIT reduces worst-type miss rate and harm-weighted regret relative to round-robin, Thompson sampling, and UCB baselines, while preserving competitive overall detection. The results highlight that practical agent auditing requires explicit coverage guarantees, not just exploration.
- **Key innovations (summary):**
  - Defines **audit starvation**: budgeted oversight can miss whole violation types when rare/heterogeneous harms compete for limited review actions.
  - STARVE-AUDIT combines a per-type coverage floor with a UCB-style harm index for remaining budget, targeting worst-type miss rate/harm-weighted regret.
  - Evaluates against round-robin/Thompson/UCB in synthetic regimes and a small agent-log case study (author-reported).
