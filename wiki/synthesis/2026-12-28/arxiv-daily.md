---
title: arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-28)
type: synthesis
created: 2026-12-28
updated: 2026-12-28
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, agent-memory, agent-evaluation, long-context, kv-cache, serving, embeddings, reasoning, recommendation, sequential-recommendation, retrieval, time-series, forecasting, anomaly-detection, games, game-theory, multi-agent, ctr-dry, daily-digest]
---

# arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-28)

**24 featured papers + 24 one-liners, all new to the wiki** — harvested from the freshest API-visible Dec-24 wave (no Dec-25/26/27/28 entries visible at harvest time). Focus is on LLM agents/memory/oversight, long-context/KV/serving efficiency, recommendation/IR, time-series forecasting, and game-theory/multi-agent learning. No dedicated CTR/CVR/ad-ranking/auto-bidding paper was found in the in-window new-to-wiki pool.

> **Method note:** Harvest run 2026-12-27 (local) / 2026-12-27 UTC via the arXiv Export API (`cat:cs.IR`, `cat:cs.CL`, `cat:cs.AI`, `cat:cs.LG`, `cat:cs.MA`, `cat:cs.GT`, `cat:cs.CV`, `cat:cs.CR`; 600 entries each, `submittedDate` desc; 3s spacing) → **4,121 unique** base IDs. Freshest API-visible submission timestamp **`2026-12-24T18:59:57Z`** (`2612.41457`); no Dec-25+ entries were API-visible (indexing lag, not a claim of zero submissions). Dedupe against **13,208** distinct arXiv IDs already present under `wiki/`: **3,134 new-to-wiki** overall, **396 in-window** (`published >= 2026-12-24`), all Dec-24. **Selection:** 24 featured + 24 one-liners, all Dec-24 and absent from `wiki/` before this page (checked against wiki ID set). Affiliations for featured papers were read from **PDF page 1** via PyMuPDF and recorded as printed; unclear/missing p.1 affiliations are marked explicitly (no inference from emails/author lists). Abstracts are quoted from arXiv API metadata (whitespace-normalized); key innovations are summaries; all metrics are **author-reported**, not reproduced. Temporary files/PDFs were kept only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/arxiv-daily-2026-12-27/` and deleted after use; **no `raw/` changes**.

> **Lane notes (honest):** **CTR/CVR/ad ranking/auto-bidding/pacing: dry.** Keyword sweep over the 396 in-window new-to-wiki records found no dedicated click-through/conversion/ad-ranking/auction-bidding paper (false positives: token-pruning "budget", AES IoT "CTR" string, security exposure envelope). Recommendation/IR is represented by SARAF sequential-rec augmentation and embedding/agent-memory retrieval-adjacent picks; time-series lane is represented by anomaly detection/prediction and forecasting papers; games lane is represented by Nash-complexity and Markov-game learning theory plus a coding-agent game benchmark.

---

## §0 At a Glance

| # | Paper | Date | Primary | Institution / Company | Lane |
|---|-------|------|---------|-----------------------|------|
| 1 | [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432) | 2026-12-24 | cs.LG | Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), Abu Dhabi, UAE | Algorithmic reasoning / weight-space program |
| 2 | [Auditing LLM-as-a-Judge Biases in Decision Models](https://arxiv.org/abs/2612.41429) | 2026-12-24 | cs.CL | University of Southern California | LLM-as-judge bias audit |
| 3 | [PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies](https://arxiv.org/abs/2612.41311) | 2026-12-24 | cs.CV | Nanyang Technological University, Physical Vision Group | Rigid-body neural simulation |
| 4 | [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276) | 2026-12-24 | cs.AI | Independent Researcher, Vienna, Austria | Agent oversight / audit budget |
| 5 | [Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs](https://arxiv.org/abs/2612.41268) | 2026-12-24 | cs.LG | Not printed clearly on PDF p.1 (author emails only) | JEPA/OOD theory warning |
| 6 | [SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model](https://arxiv.org/abs/2612.41259) | 2026-12-24 | cs.CL | The University of Hong Kong; Peking University; Independent Researcher; National University of Singapore; Peking University Shenzhen Graduate School; Nanyang Technological University; Zhejiang Lab (as printed on p.1) | Social simulation / agents |
| 7 | [Reversing the Matthew Split in KV Retention](https://arxiv.org/abs/2612.41245) | 2026-12-24 | cs.AI | Hong Kong University of Science and Technology (Guangzhou) | KV retention / long context |
| 8 | [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344) | 2026-12-24 | cs.CL | University of Tennessee, Knoxville; University of Tennessee Health Science Center; University of North Texas; University of Mississippi | Caregiver agent evaluation |
| 9 | [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](https://arxiv.org/abs/2612.41283) | 2026-12-24 | cs.AI | Institute of Automation, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Zhongguancun Academy; Peking University; Beihang University; Zhongguancun Institute of Artificial Intelligence | Long-context VLM efficiency |
| 10 | [SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback](https://arxiv.org/abs/2612.40880) | 2026-12-24 | cs.IR | National University of Singapore; Singapore Management University | Sequential recommendation augmentation |
| 11 | [Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory](https://arxiv.org/abs/2612.40671) | 2026-12-24 | cs.AI | Jinan University; Meta Entropy Extreme Way Artificial Intelligence Technology (Guangzhou) Co., Ltd. (as printed) | Agent procedural memory |
| 12 | [Discriminative Flow Matching: A Teacher-Guided Feature Regularize](https://arxiv.org/abs/2612.41405) | 2026-12-24 | cs.CV | Indian Institute of Science, Bengaluru; Indian Institute of Technology Guwahati | Representation learning / flow matching |
| 13 | [Blink's Awakening: A Recipe for Fast Static Embedding Models](https://arxiv.org/abs/2612.40504) | 2026-12-24 | cs.CL | Minish (technical report) | Static embeddings |
| 14 | [CISE: Time Series Anomaly Detection as Constrained Initial State Estimation](https://arxiv.org/abs/2612.40863) | 2026-12-24 | cs.LG | Zhengzhou University (School of Computer Science and Artificial Intelligence) | TS anomaly detection |
| 15 | [Predicting Anomaly Scores, Not Signals: Anomaly Future Score for Multivariate Time Series Anomaly Prediction](https://arxiv.org/abs/2612.40842) | 2026-12-24 | cs.LG | Not printed clearly on PDF p.1 (author names only: Julián Luengo, Alberto D. Cencillo, Leonardo Concepción, Isaac Triguero) | TS anomaly prediction |
| 16 | [ReMaTS: Residual Learning with History-Matched Difference Supervision for Text-Enhanced Time Series Forecasting](https://arxiv.org/abs/2612.40551) | 2026-12-24 | cs.LG | South China University of Technology | TS forecasting + text |
| 17 | [Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions](https://arxiv.org/abs/2612.40401) | 2026-12-24 | cs.LG | UC San Diego; University of Southern California; Columbia University; Rice University; University of Wisconsin–Madison | TS forecasting / serverless systems |
| 18 | [Settling the Complexity of Computing Approximate Nash Equilibria in Anonymous Games](https://arxiv.org/abs/2612.41106) | 2026-12-24 | cs.GT | Not printed clearly on PDF p.1 (author: Yu Cheng) | Game theory / Nash complexity |
| 19 | [Fully Online Decentralized Learning in Markov $α$-Potential Games with High-Probability Nash Regret and Last-Iterate Guarantees](https://arxiv.org/abs/2612.40623) | 2026-12-24 | cs.LG | University of Illinois Urbana-Champaign (Department of Industrial and Systems Engineering / Coordinated Science Laboratory) | Markov games / decentralized learning |
| 20 | [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291) | 2026-12-24 | cs.SE | The Chinese University of Hong Kong; Yale University; Nanjing University; and many collaborating institutions (large multi-institution benchmark; see PDF p.1) | Coding-agent game benchmark |
| 21 | [AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models](https://arxiv.org/abs/2612.40326) | 2026-12-24 | cs.CV | Huazhong University of Science and Technology (School of Electronic Information and Communications) | VLM token pruning / anomaly detection |
| 22 | [REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era](https://arxiv.org/abs/2612.40364) | 2026-12-24 | cs.CV | RIKEN Center for Advanced Intelligence Project (AIP); The University of Tokyo | Agentic remote-sensing registration |
| 23 | [Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design](https://arxiv.org/abs/2612.40937) | 2026-12-24 | cs.AI | KAIST; Hanyang University; NARNIA LABS | Agentic GraphRAG / design |
| 24 | [TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving](https://arxiv.org/abs/2612.40534) | 2026-12-24 | cs.DC | KAIST; Meta (author affiliation listed as Meta); Inha University | VLM serving / token reuse |

---

## §1 LLM Agents, Memory, Oversight & Reasoning

### 1. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning
- **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- **Institution/Company:** Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), Abu Dhabi, UAE
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41432
- **Primary category:** cs.LG
- **Comment:** 29 pages
- **Abstract (verbatim, arXiv API):** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. The same recipe carries to eight more benchmarks, where the written transformers reach 100% for only 1 to 37 US dollars in tokens each. We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods. Code and weights are available at https://github.com/mbzuai-oryx/LoopedWSP.
- **Key innovations (summary):**
  - Frames long algorithmic reasoning as **looped weight-space programming**: an LLM compiles a natural-language spec into weights for a fixed loop-unrolled Transformer scaffold, executed as a deterministic repeated step.
  - Uses a **deterministic verifier + iterative repair** loop for synthesis (pass/fail on held-out tests) rather than relying on free-form context reasoning.
  - Reported: solves 100% on Maze-Hard with 20K weights while gradient descent on same architecture solves 0%; generalizes up to 100,000×100,000 mazes; 8 more benchmarks reach 100% for ~$1–$37 token cost (author-reported).

### 2. Auditing LLM-as-a-Judge Biases in Decision Models
- **Authors:** Wanqiong Deng, Zixiang Xu, Yue Zhao
- **Institution/Company:** University of Southern California
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41429
- **Primary category:** cs.CL
- **Abstract (verbatim, arXiv API):** Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it changes the outcome. Generative LLM judges favor an answer for its position, a majority, an authority, or self-authorship; decision models are trained from such LLMs, their backbones. Do they carry these biases, and how does training change them? We audit 20 decision models for seven biases, comparing 19 open-weight models with their backbones. For six, we read an option's probability before and after one detail changes; for backbone preference, models judge blind pairs from their backbone and an unrelated model. Tests, requests, and judgments are available as DECIBEL. Overall, decision models favor the first open-ended answer, follow authority statements, and prefer their backbone's answers; on financial questions, an authority backing the wrong option lowers accuracy from 79% to 53%. Training shrinks every cue's effect, with open-ended answer order and authority keeping the largest share; the more a backbone prefers its own answers, the more its models do. Models from one backbone vary widely, so each needs its own audit, especially for answer order and authority, before its probabilities drive decisions.
- **Key innovations (summary):**
  - Audits **decision LLMs** that output option probabilities (threshold-driven decisions), not just free-form judge text, across 7 bias types and 20 decision models / 19 open-weight backbones.
  - Introduces/uses the **DECIBEL** test set (requests/judgments available) comparing each model before/after one cue change and measuring backbone-preference in blind pairs.
  - Finds authority/order/backbone-preference biases persist after training; on financial questions an authority backing the wrong option drops accuracy 79%→53% (author-reported).

### 3. Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It
- **Authors:** Aymen Fakhreddine
- **Institution/Company:** Independent Researcher, Vienna, Austria
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41276
- **Primary category:** cs.AI
- **Comment:** Accepted at the MultiRobust workshop at AAAI 2027
- **Abstract (verbatim, arXiv API):** We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall averages over violation types. Using three agentic environments, two worker models, and 10,800 labeled decisions, we observe: two cheap monitors (semantic entropy and an LLM judge) have complementary blind spots; auditing by a fitted approximation of the likelihood-ratio ranking catches the type the judge misses less often than random auditing would, at every budget we test; and aggregate metrics do not reveal this. A judge ablation shows that one blind spot comes largely from missing information: revealed the principal's true requirement, the judge ranks those violations about as well as the others. Repairing it, however, can move the starvation to the type the remaining monitor misses, and for a worker whose violations are dominated by one type, score-ranked auditing misses whole types even with the informed monitor (an observational finding). We evaluate remedies as a multi-objective problem, trading overall recall against worst-type recall. In pooled evaluation with full calibration labels, a robust linear program over monitor-score strata recovers the starved type in all environments, but its advantage over the best mixture of ranking and random audits is significant only in configurations with severe starvation; selection rules do not improve on a fixed policy. Analyses of the expanded errands dataset followed a plan frozen before three new seeds were collected, including a prospective evaluation on those seeds.
- **Key innovations (summary):**
  - Formalizes **audit starvation**: under small audit budgets, rare/heterogeneous violation types can be missed entirely even when overall recall looks acceptable.
  - Proposes **STARVE-AUDIT**, a constrained bandit policy with a per-type coverage floor plus upper-confidence harm-index allocation of remaining budget.
  - Reports lower worst-type miss rate / harm-weighted regret vs round-robin, Thompson sampling, and UCB in synthetic regimes and a small agent-log case study (author-reported).

### 4. SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model
- **Authors:** Yuqi Chen, Sixuan Li, Qinglin He, Xueai Li, Henry Hengyuan Zhao, Arden Sun, Sijie Hu, Zhan Lin, Yunfeng Cai, Bin Zhu, Zhiwu Chen, Ying Li
- **Institution/Company:** The University of Hong Kong; Peking University; Independent Researcher; National University of Singapore; Peking University Shenzhen Graduate School; Nanyang Technological University; Zhejiang Lab (as printed on p.1)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41259
- **Primary category:** cs.CL
- **Abstract (verbatim, arXiv API):** Must a large language model (LLM) reason about every individual to simulate a society accurately? We find that learning to predict individual actions can improve collective forecasts, yet accurate social simulation does not require reasoning about every individual. We introduce SocietyFold, which preserves individual interactions while adapting the scale of prediction. We train a unified social world model using Cross-Scale Social Reasoning (CSSR), a bottom-up approach that aggregates individual actions into group and population counts. During top-down inference, collective forecasts guide selective reasoning about who acts. We build TRACE-TREE from public social media records, linking 10,000 information cascades to a network of 22.1 million accounts. Joint fine-tuning outperforms single-scale training at all three scales. Under individual inference, our trained model, SocietyFold-4B, reduces mean absolute error (MAE) in next-generation share counts by 29.4% relative to the best zero-shot result among nine general-purpose LLMs. Across all 11 topics and five language groups, SocietyFold achieves lower prediction error than two efficient simulation baselines using the same model. By switching from individual to adaptive inference, we reduce MAE in final cascade size by 61% and token consumption by 93.4%.
- **Key innovations (summary):**
  - **SocietyFold** adapts simulation scale: learns from individual actions but can infer at group/population level to avoid reasoning about every individual.
  - Uses **Cross-Scale Social Reasoning (CSSR)** and TRACE-TREE (10,000 cascades linked to 22.1M accounts) for bottom-up training and top-down selective reasoning.
  - Reported: 29.4% MAE reduction in next-generation share counts vs best zero-shot among 9 LLMs; adaptive inference cuts final-cascade-size MAE by 61% and token consumption by 93.4% (author-reported).

### 5. Reversing the Matthew Split in KV Retention
- **Authors:** GuoLi Wu, Zeyi Wen
- **Institution/Company:** Hong Kong University of Science and Technology (Guangzhou)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41245
- **Primary category:** cs.AI
- **Comment:** 36 pages, 13 figures, 35 tables
- **Abstract (verbatim, arXiv API):** KV pairs are evicted once the cache exceeds its budget--a common practice in long-context serving. Existing compression methods default to greedy eviction on a single metric (e.g., accumulated attention). We observe that this greedy rule produces a bipolar "Matthew split" quality distribution: some retain or even surpass the uncompressed baseline, while others degrade significantly, so some answers markedly worsen. Motivated by this observation, we develop a training-free re-ranking post-process, named RankKV, which reallocates the host keep set using multiple criteria while retaining a minimum share of the host's attention score. RankKV balances the two poles of this Matthew split, which we attribute to the local optimum induced by single-surrogate greedy eviction. Our experimental results show that behind mainstream compressors (e.g., H2O, SnapKV), the post-process yields a positive gain across a wide range of settings. RankKV maintains the host's already-good prompts while substantially lifting the badly damaged ones. Moreover, it hot-plugs behind existing compressors at no training cost, and reverses this Matthew split. Our code is available at https://github.com/WuGL-CS/RankKV.
- **Key innovations (summary):**
  - Identifies a bipolar **"Matthew split"** in KV eviction: single-metric greedy compression helps some prompts but severely hurts others.
  - Proposes **RankKV**, a training-free post-process that re-ranks the host compressor keep-set using multiple criteria while retaining a minimum attention-score share.
  - Hot-plugs behind H2O/SnapKV-style compressors and lifts badly damaged prompts while preserving good ones (author-reported; code linked in abstract).

### 6. Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory
- **Authors:** Taiwu Yao, Xinjie Hou, Jingqing Liang, Haiyong Guo, Yang Liu, Longxin Lin, Lin Cui
- **Institution/Company:** Jinan University; Meta Entropy Extreme Way Artificial Intelligence Technology (Guangzhou) Co., Ltd. (as printed)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40671
- **Primary category:** cs.AI
- **Abstract (verbatim, arXiv API):** As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for sustained task performance. Existing memory mechanisms often retain experience as textual records, leaving agents to reconstruct executable procedures for subsequent tasks. Although executable skill libraries enable direct reuse, previously acquired skills may depend on contextual information that is unavailable in new sessions. Moreover, successful execution in one context does not guarantee that a skill should be retained or shared across others. To address these challenges, we propose Lambda Meta Genesis (LMG), a self-programming agent framework that enables agents to accumulate and reuse executable skills and workflows across sessions without updating model parameters. LMG introduces Memory Continuation (MC), which organizes experience within hierarchical scopes and separates the assessment of immediate applicability from decisions about long-term retention and cross-session promotion. We evaluate the historical information retrieval and utilization capabilities of MC on two long-term memory benchmarks. With MC, the agent achieves 88.5% accuracy on 757 questions from four LoCoMo conversations and 91.2% on all 500 LongMemEval-S questions.
- **Key innovations (summary):**
  - **Lambda Meta Genesis (LMG)** is a self-programming agent framework with scoped procedural/executable memory for cross-session reuse without model-parameter updates.
  - **Memory Continuation (MC)** separates immediate applicability assessment from long-term retention/cross-session promotion within hierarchical scopes.
  - Reported: 88.5% accuracy on 757 LoCoMo questions and 91.2% on 500 LongMemEval-S questions (author-reported).

### 7. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support
- **Authors:** Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, Linda O. Nichols, Sharon Bowland, Yunhe Feng, Xiaopeng Zhao, Wenjun Zhou
- **Institution/Company:** University of Tennessee, Knoxville; University of Tennessee Health Science Center; University of North Texas; University of Mississippi
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41344
- **Primary category:** cs.CL
- **Abstract (verbatim, arXiv API):** Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to understand, or unrealistic for home-based care. We introduce DemenCare, a caregiver-centric evaluation framework with pilot human evaluation for assessing LLM-generated educational support for informal dementia caregivers. DemenCare defines ten metrics across five categories: safety, actionability, empathy, clarity, and grounding. We conduct two human rating studies comparing peer-written and LLM-generated answers to informal caregiver questions. The results show that AI-generated responses generally receive higher ratings than sampled peer-written responses on most dimensions. Additionally, we find that grounding alone does not guarantee stronger empathy, redirection, or crisis-sensitive support. In particular, retrieval-augmented generation (RAG) answers score higher than baseline LLM answers on reading level and are otherwise rated similarly, with no gain in empathy or redirection. DemenCare provides a literature-informed candidate metric set, an operational scoring rubric, and pilot evidence about its use for developing and auditing AI systems for informal dementia caregiver support, without implying readiness for autonomous clinical deployment. The present evaluation covers 45 answers spanning 25 unique caregiver questions and should be read as hypothesis-generating rather than as a comprehensive benchmark.
- **Key innovations (summary):**
  - Introduces **DemenCare**, a caregiver-centric evaluation framework for dementia caregiver-support LLM responses (safety, actionability, empathy, clarity, grounding; 10 metrics).
  - Runs two human-rating studies comparing peer-written and LLM-generated answers to informal caregiver questions.
  - Finds AI answers rate higher on most dimensions; grounding/RAG improves reading level but does not guarantee empathy/redirection/crisis-sensitive support (pilot, 45 answers/25 questions; author-reported).

---

## §2 Long Context, Retrieval, Embeddings & Serving

### 8. HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models
- **Authors:** Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li
- **Institution/Company:** Institute of Automation, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Zhongguancun Academy; Peking University; Beihang University; Zhongguancun Institute of Artificial Intelligence
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41283
- **Primary category:** cs.AI
- **Comment:** Accepted at ICLR 2027. 28 pages, 9 figures
- **Abstract (verbatim, arXiv API):** While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient attention must combine global context compression with exact token-level retrieval. Our analysis reveals substantial heterogeneity across modalities, heads, and depth: visual rows are often diffuse and compressible, whereas text rows motivate exact token-level retrieval, and heterogeneous cross-modal mass makes universal replacement unsafe. We therefore propose HyLin, a Hybrid Linear architecture centered on a modality-routed hybrid attention module, HLWA. In replaceable VLM layers, HLWA routes visual queries through a constant-state global Linear Attention stream and applies causal softmax attention over the full text prefix, and then restores multimodal row order. Theory-guided calibration and downstream sensitivity identify high-risk layers, with 25% retained as full attention. A four-stage curriculum performs operator alignment, layer selection, vision-language distillation, and supervised fine-tuning. For video DiTs, we instantiate the principle of combining global compression with exact retrieval with a distinct bidirectional operator. HyLin-7B closely tracks its full-attention teacher on numerous benchmarks while delivering $2.1\times$ prefill and $3.6\times$ decode speedup together with $3.4\times$ memory reduction at 64K tokens; the video-DiT variant accelerates HunyuanVideo-13B by $1.94\times$ with competitive VBench quality.
- **Key innovations (summary):**
  - **HyLin/HLWA**: modality-aware hybrid attention for long-context VLMs—routes visual queries through constant-state linear-attention global compression and keeps causal softmax over full text prefix, then restores multimodal row order.
  - Uses theory-guided calibration/downstream sensitivity to keep 25% high-risk layers as full attention; four-stage curriculum (operator alignment, layer selection, V-L distillation, SFT).
  - Reported: HyLin-7B near full-attention teacher with 2.1× prefill / 3.6× decode speedup and 3.4× memory reduction at 64K tokens; video-DiT variant accelerates HunyuanVideo-13B by 1.94× with competitive VBench quality (author-reported).

### 9. Blink's Awakening: A Recipe for Fast Static Embedding Models
- **Authors:** Stéphan Tulkens, Thomas van Dongen
- **Institution/Company:** Minish (technical report)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40504
- **Primary category:** cs.CL
- **Comment:** 9 pages main text + appendix (19 total), 4 figures, 21 tables. Technical report for blink-8M, blink-multilingual-64M and blink-code-16M
- **Abstract (verbatim, arXiv API):** Static embedding models represent a text as the mean of its token vectors. With no attention or feed-forward layers, they are orders of magnitude faster than transformer encoders while retaining strong retrieval and similarity performance. We present three static models: blink-8M (English, 7.7M parameters), blink-multilingual-64M (100+ languages, 64.0M parameters), and blink-code-16M (code retrieval, 16.0M parameters), all trained with the same recipe. For each model, we train a domain-specific greedy tokenizer, initialize the embeddings via teacher lookup with PCA and SIF weighting, distill sentence embeddings from a transformer teacher, train contrastively with in-batch and domain-matched hard negatives, and, finally, use model averaging. Across all three domains, the resulting models outperform existing similar-sized static embeddings on a variety of tasks. We also report cross-domain ablations examining which design choices transfer across modalities.
- **Key innovations (summary):**
  - **Blink** recipe for fast static embedding models (blink-8M, blink-multilingual-64M, blink-code-16M) aimed at efficient retrieval/embedding use cases.
  - Focuses on practical small/static embedding models rather than large contextual encoders (technical report).
  - See report for benchmark/training details; abstract-level metadata is brief (author-reported technical report).

### 10. TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving
- **Authors:** Jinyeong Lim, Yunheon Lee, Hwijoon Lim, Sungjae Chung, Dongsu Han, Jaehong Kim
- **Institution/Company:** KAIST; Meta (author affiliation listed as Meta); Inha University
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40534
- **Primary category:** cs.DC
- **Comment:** 17 pages, 19 figures
- **Abstract (verbatim, arXiv API):** Vision-language models (VLMs) are increasingly deployed for video understanding, and the rise of video agents has made efficient VLM serving an important systems problem. With many concurrent users and agents, requests frequently re-read the same video frames, which makes reuse of earlier computation central to efficient serving. Existing serving systems do so with a KV cache, an embedding cache, or both. However, these caches scale poorly to many concurrent users, as they are too large to retain, difficult to reuse across prompts and models, and managed in isolation from each other. Vision tokens, in contrast, are small enough to retain for many users and reusable across prompts and models. We present TokenBox, a system that stores vision tokens alongside KV caches and serves VLM requests from both. TokenBox manages the two together, dividing storage capacity between them as the workload shifts and deciding, for each request, which KV caches to fetch and which to recompute from vision tokens. Integrated into vLLM and evaluated on four video workloads, TokenBox lowers the mean time to first token (TTFT) by up to 45.6% and sustains up to 1.9x the goodput of the best baseline, and it reaches the same hit rate with up to 7x less storage capacity.
- **Key innovations (summary):**
  - **TokenBox** reuses vision tokens for fast/efficient VLM serving, reducing redundant vision-token computation across requests/turns.
  - Serving-system optimization focused on vision-token caching/reuse for multimodal LLM inference.
  - Targets lower latency/cost for VLM serving (author-reported; see paper for throughput/latency numbers).

### 11. REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era
- **Authors:** Pengyu Dai, Hongruixuan Chen, Jian Song, Clifford Broni-Bediako, Hao Zheng, Weihao Xuan, Yuzeng Chen, Junshi Xia, Naoto Yokoya
- **Institution/Company:** RIKEN Center for Advanced Intelligence Project (AIP); The University of Tokyo
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40364
- **Primary category:** cs.CV
- **Abstract (verbatim, arXiv API):** Registering sub-meter optical and synthetic aperture radar (SAR) imagery remains a persistent challenge due to fundamental differences in sensor physics and viewing geometry, compounded by spatially varying misalignment from terrain relief. Conventional pipelines lock in tile sizes, feature matchers, and geometric models ahead of time, forcing outputs even when a scene violates those assumptions and leaving human analysts to diagnose failures through close visual inspection and manual revision. To automate this adaptive judgment, we introduce Registrar (REGIStration Through Reasoning, Acting, and Revising), a training-free framework that delegates image registration to large language model (LLM) agents capable of writing code, executing tools, and inspecting imagery. Equipped with interchangeable matchers, a dense displacement field tool, and a full-resolution visual memory, an agent registers each scene dynamically without a prescribed workflow. Evaluated across 15 full sub-meter scenes from BRIGHT and SpaceNet-9 (0.31-0.96 m resolution, up to 33,000 pixels along the longer edge), LLM agents from four vendors improve every scene over delivered georeferencing, reducing mean error at hidden tie points from 49.4 to 10.6-15.8 pixels at a cost of US$2-5 and 50-98 minutes per scene, with the top two agents outperforming tie-point interpolation. Whereas fixed pipelines assembled from the same tools each degrade at least one scene, the agents tailor matching strategies to each scene and visually verify candidate outputs--even rejecting displacement fields with low held-out match error upon detecting terrain distortion. Rather than replacing existing matchers, Registrar maximizes their utility and seamlessly accommodates stronger matchers and LLMs as they emerge. Serving as the baseline for the 2027 IEEE GRSS Data Fusion Contest, our framework ushers multimodal registration into the agentic era.
- **Key innovations (summary):**
  - **REGISTRAR** is a multimodal remote-sensing image registration system in an agentic/tool-use setting.
  - Combines multimodal reasoning with registration workflows for remote-sensing image alignment.
  - Positions registration as an agentic multimodal task; see paper for quantitative registration benchmarks (author-reported).

### 12. Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design
- **Authors:** Jinsu Ra, Sunwoong Yang, Namwoo Kang
- **Institution/Company:** KAIST; Hanyang University; NARNIA LABS
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40937
- **Primary category:** cs.AI
- **Comment:** 25 pages, 16 figures
- **Abstract (verbatim, arXiv API):** Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently structured and difficult to trace. This study presents a large language model (LLM) multi-agent framework employing the house of quality (HoQ) to explicitly assess requirement-to-design relationships and prioritize design decisions. The framework integrates an aircraft reference library and engineering knowledge retrieved from a knowledge graph (KG) to sequentially determine quantitative design variables. An anonymized leave-one-out cross-validation protocol with aircraft-family exclusion is adopted to mitigate information leakage without requiring control over LLM pretraining. Evaluations cover in-distribution (ID) business jets, commercial and military transports, and out-of-distribution (OOD) unmanned aircraft. Under ID conditions, the framework achieves a median prediction error of 9.6%, outperforming Raymer based methods and remaining competitive with the data driven method. Under OOD conditions, the framework achieves a median prediction error of 43%, compared with 102% for the data driven method. Its relative advantages become more apparent when suitable reference aircraft are scarce or underlying design relationships differ. Ablation studies highlight the complementary roles of individual components, with the HoQ supporting prediction completeness and KG retrieval enhancing engineering design reasoning. Evaluations using commercial LLMs demonstrate applicability across different models. The framework establishes a systematic, traceable, and repeatable design procedure for translating stakeholder requirements into aircraft design specifications with reduced reliance on manual engineering effort.
- **Key innovations (summary):**
  - **ACDC** (Aircraft Conceptual Design Chat) is an agentic GraphRAG framework bridging natural-language requirements and aircraft conceptual design artifacts.
  - Uses graph-structured retrieval over design knowledge to connect requirements to design decisions/parameters.
  - Application-focused agentic RAG system for engineering design workflows (author-reported).

---

## §3 Recommendation / Sequential Modeling / IR

### 13. SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback
- **Authors:** Zixuan Li, Yunshan Ma, Lizi Liao, Tat-Seng Chua
- **Institution/Company:** National University of Singapore; Singapore Management University
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40880
- **Primary category:** cs.IR
- **Abstract (verbatim, arXiv API):** User behavior sequences, typically logged in chronological order, are fundamental to many e-commerce tasks such as sequential recommendation and purchase intention prediction. However, these sequences are often short, which poses challenges for sequence modeling methods that rely on longer input data to perform well. To address this, recent works have explored augmenting short sequences with pseudo interactions in reverse order. While these approaches show promise, they often overlook guidance from the final task signal, leaving the connection between augmented data and downstream performance ambiguous. In this paper, we propose SARAF: Sequence Augmentation with Reasoning and AI Feedback. SARAF is a novel and model-agnostic framework that leverages large language models (LLMs) to enhance short user sequences. It enriches the data by extracting user and item features from textual context and generates augmented sequences through reasoning. To ensure alignment with downstream tasks, SARAF introduces an AI-based labeler that ranks augmentation candidates for each raw sequence, creating a preference dataset. This dataset is then used to improve augmentation quality through Direct Preference Optimization (DPO). We validate SARAF on multiple public datasets through extensive experiments. Results demonstrate that SARAF effectively addresses the short sequence issue and significantly boosts the performance of state-of-the-art sequential recommendation models. It also consistently outperforms existing augmentation methods, highlighting its potential for data-centric improvements in sequence modeling.
- **Key innovations (summary):**
  - **SARAF** augments short user behavior sequences for sequential recommendation using LLM reasoning over review/text context, generating candidate pseudo-interactions.
  - Adds an AI-based labeler to rank augmentation candidates by downstream-task preference, forming a DPO dataset to align augmentation quality with the target task.
  - Model-agnostic gains reported over SOTA sequential recommenders and prior augmentation methods on multiple public datasets (author-reported).

---

## §4 Time Series & Forecasting

### 14. CISE: Time Series Anomaly Detection as Constrained Initial State Estimation
- **Authors:** Demao Zhao
- **Institution/Company:** Zhengzhou University (School of Computer Science and Artificial Intelligence)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40863
- **Primary category:** cs.LG
- **Abstract (verbatim, arXiv API):** A central problem in time series anomaly detection is how to define an anomaly. Existing methods typically define anomalies as deviations from normal behavioral patterns via trajectory distances, prediction errors, or reconstruction errors; however, normal trajectories often differ substantially across runs, whereas anomalous trajectories may still incur small reconstruction errors. We observe that trajectories of the same system under varying initial states and operating regimes differ in waveform yet obey shared dynamical laws. Based on this observation, we propose CISE (Constrained Initial State Estimation), an unsupervised anomaly detection method that tests whether a single initial state satisfying normal state constraints can simultaneously explain an entire observation window under shared dynamics. Geometrically, we orthogonally decompose the trajectory fitting residual into exterior and interior subspace components measuring departures from shared dynamics and violations of normal state constraints. Local affine approximation of the normal state manifold from finite historical observations reduces estimation to closed-form ridge regression on a CPU without model pretraining or gradient iterations. Under a unified trajectory representation, CISE supports both offline anomaly localization and online detection, achieving strong accuracy and cross-entity generalization across 350 univariate and 180 multivariate time series in TSB-AD.
- **Key innovations (summary):**
  - Reframes time-series anomaly detection as **constrained initial state estimation (CISE)** rather than only scoring observed signals.
  - Uses a constrained estimation perspective to identify anomalous initial/system states driving observed time-series behavior.
  - Targets anomaly detection in time series; details/metrics in paper (author-reported).

### 15. Predicting Anomaly Scores, Not Signals: Anomaly Future Score for Multivariate Time Series Anomaly Prediction
- **Authors:** Julián Luengo, Alberto D. Cencillo, Leonardo Concepción, Isaac Triguero
- **Institution/Company:** Not printed clearly on PDF p.1 (author names only: Julián Luengo, Alberto D. Cencillo, Leonardo Concepción, Isaac Triguero)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40842
- **Primary category:** cs.LG
- **Comment:** 31 pages, 5 figures, 22 tables (12-page article and supplementary material). Submitted to IEEE Transactions on Knowledge and Data Engineering. Code available at https://github.com/ari-dasci/S-AFS
- **Abstract (verbatim, arXiv API):** Time series anomaly prediction estimates, from the recent history of a multivariate signal, how likely each future step is to be anomalous. Most unsupervised methods forecast the future values of the signal and derive the risk from them, without measuring whether the system is already behaving abnormally. However, in the benchmarks used to compare them, most anomalous steps belong to an anomaly that has already started, and no method has been compared with holding the current score of a detector. In this work, we present the Anomaly Future Score (AFS), which predicts the future anomaly score directly. AFS adds the forecast scores of two state detectors fitted to the training data and the score expected from a forecasting detector, without labels or synthetic anomalies. On fifteen datasets, AFS obtains the best average rank among twelve methods in VUS-ROC and point-wise AUC-ROC. Adding the expected forecasting score to the standardised held score of five other detectors brings them to the level of AFS. We also find that held-score baselines outperform earlier predictors on average but degrade faster than AFS as the horizon grows, and that anomalies starting after a normal history are predicted close to chance by every method.
- **Key innovations (summary):**
  - Proposes predicting **future anomaly scores** (Anomaly Future Score) for multivariate time-series anomaly prediction, instead of forecasting raw signals then scoring.
  - Directly models anomaly-risk evolution for earlier warning in multivariate streams.
  - Submitted to IEEE TKDE (per p.1); author-reported method targets anomaly prediction rather than post-hoc detection.

### 16. ReMaTS: Residual Learning with History-Matched Difference Supervision for Text-Enhanced Time Series Forecasting
- **Authors:** Tu Lin, Zixian Lin, Xiaoyu Sun, Jingyao Guan, Xiang Tan, Yue Yan, Huiping Zhuang
- **Institution/Company:** South China University of Technology
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40551
- **Primary category:** cs.LG
- **Abstract (verbatim, arXiv API):** Time series forecasting supports decision-making in domains such as energy and transportation, yet historical numerical values alone often miss external events, motivating the use of news and reports. Although existing text-enhanced methods incorporate such cues, lower forecasting error does not guarantee effective use of the text. In joint training, the numerical branch may dominate optimization and keep changing the errors left for the text branch to correct, while per-example losses do not supervise correction differences under similar histories. To address these issues, we propose ReMaTS, which trains text experts to predict the fixed residual between the ground-truth future and the base forecast, giving them a stable learning target while freezing the numerical backbone. Beyond per-example residual supervision, ReMaTS pairs training examples with similar numerical histories, retains the closest 25% (Match25), and supervises their correction differences without adding retrieval cost at inference. Moreover, it learns separate corrections from report and search texts and uses a dynamic router to adaptively combine them with the base forecast. Across nine Time-MMD domains, ReMaTS ranks first in 15 of 18 domain-metric combinations, reducing MSE by 4.10%, 8.96% and 11.96% over VoT in Environment, Economy and Agriculture, respectively.
- **Key innovations (summary):**
  - **ReMaTS** adds residual learning with **history-matched difference supervision** for text-enhanced time-series forecasting.
  - Uses historical matching/difference signals to supervise residual corrections when fusing textual context with time-series forecasts.
  - Aims to improve multimodal TS forecasting by better aligning text-conditioned residuals with historical patterns (author-reported).

### 17. Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions
- **Authors:** Ziyan Sui, Yunqing Ma, Chenhao Liu, Leyi Du, Tong Xia
- **Institution/Company:** UC San Diego; University of Southern California; Columbia University; Rice University; University of Wisconsin–Madison
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40401
- **Primary category:** cs.LG
- **Abstract (verbatim, arXiv API):** Serverless platforms mitigate cold starts by keeping idle applications in memory, which incurs memory costs. Pretrained time series foundation models could supply the forecasts behind keep-alive decisions without platform-specific training, yet their reported accuracy on cloud workloads is poor. We evaluate these models in terms of downstream decision cost rather than forecasting error. We derive the keep-alive rule that is optimal under a minute-level cost model, estimate invocation probabilities from predictive quantiles, and propose FM?Warm, which fuses an hourly zero-shot forecast with a minute-level arrival hazard estimated from each application's invocation history. The decision layer is calibrated on platform data and requires three globally fitted scalars per trace and one online bias per application. On 2,000 applications from Azure and 1,000 functions from Huawei, FM?Warm lowers the geometric-mean cost over eight cold-start weights by 47% and 64% relative to a tuned hybrid histogram, and by 17% on both traces relative to the hazard alone. It performs comparably to the same fusion with a gradient-boosted model trained on platform data. Among the eight forecasters compared, the Brier score of the invocation probability is strongly correlated with decision cost, whereas the mean absolute scaled error is not.
- **Key innovations (summary):**
  - Fuses **zero-shot foundation-model forecasts** with arrival-hazard modeling for serverless keep-alive decisions.
  - Combines probabilistic arrival/risk signals with foundation-model time-series forecasts to decide when to keep serverless instances warm.
  - Targets practical serverless cold-start/keep-alive tradeoffs; evaluation details in paper (author-reported).

---

## §5 Games, Multi-Agent Learning & Benchmarks

### 18. Settling the Complexity of Computing Approximate Nash Equilibria in Anonymous Games
- **Authors:** Yu Cheng
- **Institution/Company:** Not printed clearly on PDF p.1 (author: Yu Cheng)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41106
- **Primary category:** cs.GT
- **Abstract (verbatim, arXiv API):** We study the complexity of computing approximate Nash equilibria in anonymous games, where each player's payoff depends only on their own action and the number of other players choosing each action. It is known that an $ε$-approximate Nash equilibrium can be computed in polynomial time when $ε$ is constant (for every constant number of actions), whereas finding one is $\mathsf{PPAD}$-complete when $ε$ is exponentially small in the number of players (even for $5$ actions). A longstanding question is whether this problem admits a fully polynomial-time approximation scheme (FPTAS), which runs in time polynomial in both the input size and $1/ε$. We show that if an FPTAS exists for every constant number of actions, then every problem in $\mathsf{PPAD}$ can be solved in time $O(2^{s^δ})$ for every constant $δ> 0$, where $s$ is the input size.
- **Key innovations (summary):**
  - Settles complexity results for computing **approximate Nash equilibria in anonymous games** (game-theory/complexity contribution).
  - Focuses on anonymous-game structure to characterize computational hardness/tractability boundaries for approximation.
  - Theoretical result; see paper for formal bounds and model assumptions (author-reported).

### 19. Fully Online Decentralized Learning in Markov $α$-Potential Games with High-Probability Nash Regret and Last-Iterate Guarantees
- **Authors:** S. Rasoul Etesami
- **Institution/Company:** University of Illinois Urbana-Champaign (Department of Industrial and Systems Engineering / Coordinated Science Laboratory)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40623
- **Primary category:** cs.LG
- **Abstract (verbatim, arXiv API):** We study decentralized learning of Nash equilibria (NE) in infinite-horizon discounted Markov games under bandit feedback, focusing on Markov $α$-potential games. We develop an algorithm for a fully online setting in which each player receives a single realized cost sample per time step and updates its policy only at the visited state along a continuing trajectory, without any coordination. In this setting, we address the challenges of online state visitation, drifting occupancy measures, simultaneous policy adaptation, and one-sample estimation through novel stopping-time, coupling, charging, and dynamic-tracking arguments. Our algorithm achieves a high-probability $\widetilde O(T^{-1/5})$ time-averaged Nash-gap (NE-regret) bound, together with residual terms capturing the potential approximation error $α$, estimation-oracle bias $L_{\widehat A}$, and transition sensitivity $δ_P$, thereby accommodating multiple sources of approximation error within a unified finite-time analysis. With a different choice of parameters, we also show that the same algorithm achieves a high-probability $\widetilde O(T^{-1/9})$ last-iterate NE-gap bound with slightly worse residual terms. Crucially, neither bound depends on a distribution-mismatch coefficient, which can scale prohibitively with the size of the state space. To our knowledge, this work provides the first fully online, decentralized learning framework that establishes both finite-time NE-regret and last-iterate NE-gap guarantees for Markov $α$-potential games, thereby closing an important gap in the literature.
- **Key innovations (summary):**
  - Studies **fully online decentralized learning** in Markov $\alpha$-potential games with high-probability Nash-regret and last-iterate guarantees.
  - Provides decentralized learning dynamics/analysis for Markov games beyond stationary one-shot settings.
  - Claims high-probability Nash-regret control and last-iterate convergence guarantees (author-reported theory).

### 20. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
- **Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, Ruiqi Chen, Yuhang Tian, Haozhe Wang, Haotian Ren, Honglin Lin, Huanxuan Liao, Zichen Xu, Xiatao Sun, Shuo Lu, Yunyi Yang, Juanxi Tian, Runkun Chen, Liyang Li, Jianyong Xia, Guangyue Peng, Cheng Yang, Fanjunduo Wei, Shijie Guo, Ellis Xu, Qiuhe Hong, Yanjie Liang, Chenxin Li, Ming Xu, Shubo Li, Zequn Xie, Haoyang Zhang, Guanyu Jiang, Qiliang Liang, Shuwen Xu, Haodong Li, Zhenheng Tang, Yanjun Zhao, Hao Wang, Xianpan Zhou, Dubing Chen, Zihan Wang, Weijie Wang, Pyuyi Chufeng Huang, Yifan Zhou, Hongbo Wang, Tianfu Wang, Hongshan Lin, Junwei He, Jianye Pang, Junyi Zhu, Yunhao Zhuang, Zenghao Guan, Wei Feng, Chunji Lv, Songhan Zuo, Xinyi Huang, Yuchen Li, Xiuyuan Zhu, Zihao Ji, Muzhen Cai, Siyuan Liang, Yuan Liu, Hao Wang, Haoning Xu, Xuanyi Liu, Junlong Li, Wenkui Yang, Yuzhe Zhang, Liyang Gao, Quan He, Siyuan Qiu, Juntao Li, Yupu Wang, Meng Liu, Ziyi Guo, Dehan Li, Jun Feng, Xiao Cui, Chenyue Wang, Junhao Shi, Bizhe Bai, Dongyang Chen, Jialin Zhang, Yuzheng Xu, Yifan Jiang, Jiehang Zhong, Diandian Zhang, Donghao Zhou, Yanzhe Liang, Chen Huang, Yucong Sun, Haojie Hu, Youxin Jiang
- **Institution/Company:** The Chinese University of Hong Kong; Yale University; Nanjing University; and many collaborating institutions (large multi-institution benchmark; see PDF p.1)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41291
- **Primary category:** cs.SE
- **Comment:** 29 pages, 16 figures, 20 tables. Project page: https://3dgameagentbench.github.io/
- **Abstract (verbatim, arXiv API):** Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We introduce 3DGameAgentBench, a benchmark that follows 65 browser-based 3D games through 529 user requests. For each saved build, the request history determines which behaviors to test and what each test should expect. We rank agents on the delivered games and replay selected tests across builds to determine when failures first appear and whether requested changes persist. Among 25 agent configurations, the top two switched places when we added tests for earlier requirements still in force. We evaluated 1,525 builds with both earlier and final-turn tests. Of the 53 that passed every final-turn test, 25 failed at least one earlier test. In a separate study of 19 rule changes, 72 of 76 runs met the new rule when it took effect. All 72 met it at every subsequent check through delivery.
- **Key innovations (summary):**
  - **3DGameAgentBench** evaluates coding agents under changing 3D game requirements, stressing adaptation across evolving specs/tasks.
  - Large benchmark/project with real-to-sim/game-dev oriented tasks and many collaborating institutions (per p.1).
  - Targets agent robustness under requirement drift in game development workflows (author-reported benchmark).

---

## §6 Vision/Multimodal Efficiency & Other Notable AI

### 21. PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies
- **Authors:** Dhrubo Saha, Chuanxia Zheng
- **Institution/Company:** Nanyang Technological University, Physical Vision Group
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41311
- **Primary category:** cs.CV
- **Abstract (verbatim, arXiv API):** Neural simulators have emerged as a promising direction for physical AI, but existing approaches typically predict the motion of dense surface points autoregressively. In this paper, we introduce PHYSCAST: a simple, flexible, and general framework for accurate and efficient neural simulation of rigid bodies. To enforce rigidity, PHYSCAST directly predicts the SE(3) motion of each object, so that all of its surface points move together as a coherent whole. We also predict all future frames simultaneously, without relying on error-prone motion histories. Extensive experiments on four MOVi datasets and two articulated-body datasets demonstrate substantial improvements in terms of both accuracy and efficiency. Notably, PHYSCAST is the first neural rigid body simulator that works effectively on articulated bodies, being 100 times more accurate and 300 times faster. Finally, unlike previous methods, PHYSCAST continues to improve as the training dataset grows, making it a promising step toward foundation models for rigid-body neural simulation.
- **Key innovations (summary):**
  - Presents **PHYSCAST/RigidCast** for accurate and efficient neural rigid-body simulation (project page per p.1).
  - Targets physical prediction/control with a much smaller model than prior SOTA shown on p.1 (9.62M vs 148M parameters; author-reported figure).
  - Focuses on rigid-body dynamics simulation efficiency; see paper for full benchmark numbers.

### 22. Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs
- **Authors:** Recep Kerem Çelik, Can Göloğlu
- **Institution/Company:** Not printed clearly on PDF p.1 (author emails only)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41268
- **Primary category:** cs.LG
- **Comment:** Code, Lean 4 proofs, and result ledgers: https://github.com/cango91/beyond-full-rank (archive DOI: 10.5281/zenodo.25578374)
- **Abstract (verbatim, arXiv API):** Joint-embedding models such as LeJEPA train an encoder to map data to a standard Gaussian while giving augmented views the same embedding. If an invertible encoder met the Gaussian goal exactly, the volume change measured by its Jacobian would track data density. JEPA-SCORE exploits this link, using the Jacobian log-volume as a zero-shot density score, e.g. for out-of-distribution (OOD) detection. We show the score can rank inputs backwards even when embeddings look healthy. On FashionMNIST and CIFAR-10, Gaussianized 32-dimensional heads use over 98% of their rank, have low covariance error (at most 0.31), and support accurate linear probes (74.5-86.1% on the head, 80.0-89.3% on the backbone), yet OOD AUROC falls as low as 0.02 against chance 0.5. Pretrained LeJEPA, I-JEPA, DINO, and DINOv2 Vision Transformers likewise score patch-shuffled and semantically close OOD images above in-distribution ones, though most still rank unrelated textures and species correctly. We trace the inversion to view invariance: matching a Gaussian stretches regions where data are dense, while invariance flattens those same regions. In one dimension we prove LeJEPA's regularizer (SIGReg) caps the encoder's slope at a constant times 1/p(x), so the densest regions get the tightest cap; a KL objective contains a barrier that prevents this. For encoders that reduce dimension, invariance to crops and color changes can shrink the Jacobian around the training data without disturbing the Gaussian fit. We also prove rescaled random-projection sketches of the log-volume are biased upward on anisotropic spectra; the core bounds are checked in Lean 4. Rank, covariance, and probe accuracy do not certify a Jacobian-based OOD score, so its ranking should be tested directly before use.
- **Key innovations (summary):**
  - Shows Jacobian log-volume OOD scores used by Gaussianized JEPAs can invert rankings even when embeddings look healthy (rank/covariance/linear-probe metrics pass).
  - Provides theory/diagnosis: view invariance can flatten dense regions while Gaussianization stretches them; 1D SIGReg slope cap and KL-barrier analysis; Lean-4-checked random-projection sketch bounds.
  - Empirical warning across FashionMNIST/CIFAR-10 and pretrained JEPA/DINO ViTs: AUROC can fall as low as 0.02 vs 0.5 chance; rank/covariance/probe accuracy do not certify Jacobian OOD scores (author-reported).

### 23. Discriminative Flow Matching: A Teacher-Guided Feature Regularize
- **Authors:** Om Govind Jha, Manoj Bamniya, Ayon Borthakur
- **Institution/Company:** Indian Institute of Science, Bengaluru; Indian Institute of Technology Guwahati
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41405
- **Primary category:** cs.CV
- **Abstract (verbatim, arXiv API):** We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation. A conditional vector field is trained along linear interpolations between the two representations, while a sample-dependent scalar gate scales the predicted residual and an endpoint constraint couples the refined representation to the teacher target. The EMA teacher is used only during training, and on standard CIFAR-100 classification the auxiliary modules can be discarded at inference with minimal accuracy change (our compression, retrieval, and CIFAR-100 pruning evaluations retain the one-step refined feature). Across evaluations on CIFAR-100, CUB-200, FGVC-Aircraft, and Stanford Cars and in ViT-Base scaling, DFM improves over the baseline on most benchmarks, lowers expected calibration error (ECE) on pretrained fine-grained benchmarks, and degrades more gently than Mixup-CutMix, label smoothing, and the baseline under zero-shot structured MLP-channel pruning on CUB-200, FGVC-Aircraft, and CIFAR-100. Furthermore, after recovery fine-tuning under quantization and structured pruning without re-indexing existing database embeddings, DFM achieves $55.67\pm0.70\%$ mean un-reindexed top-1 retrieval accuracy ($67.00\pm0.79\%$ with 4-bit weights and 8-bit activations) across a 50/50 mixed database, preserving higher mean-centered cosine alignment (0.82) and lower cross-model bias ($34.54\pm0.80\%$) than standard regularizers. Finally, training DFM and Mixup-CutMix separately and averaging their predicted probabilities avoids the interference seen under joint training, outperforming both standalone models and joint training on all three tested benchmarks.
- **Key innovations (summary):**
  - **Discriminative Flow Matching (DFM)** trains a teacher-guided latent vector field between strongly augmented student and weakly augmented EMA-teacher representations, with sample-dependent residual gate and endpoint constraint.
  - Uses EMA teacher only at training; auxiliary modules can be discarded at inference for CIFAR-100 classification (refined feature retained in retrieval/pruning evaluations).
  - Reports gains on most CIFAR-100/CUB-200/FGVC-Aircraft/Stanford Cars/ViT-Base settings, lower ECE on pretrained fine-grained benchmarks, and better robustness under structured pruning/quantization and un-reindexed retrieval (author-reported).

### 24. AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models
- **Authors:** Tianyi Ma, Xinyi Xu, Xurui Li, Dayou Huang, Yu Zhou
- **Institution/Company:** Huazhong University of Science and Technology (School of Electronic Information and Communications)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40326
- **Primary category:** cs.CV
- **Abstract (verbatim, arXiv API):** Large multimodal models for industrial anomaly detection use high-resolution multi-crop inputs to capture global structure and local details. However, the additional visual tokens substantially increase computational cost. Existing pruning methods exploit relationships among visual tokens or LLM attention. Yet uniform pruning across crops may discard anomaly evidence, and shallow attention can be affected by positional bias. We propose AnomalyPruning, a two-stage visual token pruning framework that consists of pre-LLM redundancy reduction and task-relevant token selection within the LLM. First, we introduce Redundancy-Aware Budget Allocation, which estimates the redundancy of each crop. Based on the redundancy of each crop, we adaptively allocate token budgets across crops for pre-LLM pruning. Second, Attention-Distilled Token Pruning trains a lightweight shallow branch to predict deep-layer text-to-vision attention, enabling accurate task-relevant selection at the shallow layer. Experiments with LLaVA-OneVision-7B on MVTec AD and MMAD demonstrate an improved trade-off between classification accuracy and latency. At a 70% target pruning ratio, AnomalyPruning achieves 91.01% accuracy on MVTec AD, only 0.17 percentage points below the unpruned model, while reducing latency by 67.63%. On MMAD, it increases accuracy from 60.85% to 62.02% and reduces latency by 64.21%. Code is available at https://github.com/HUST-SLOW/AnomalyPruning.
- **Key innovations (summary):**
  - **AnomalyPruning** performs crop-adaptive, attention-distilled token pruning for industrial anomaly detection with large multimodal models.
  - Allocates visual tokens by crop relevance and distills attention to keep anomaly-relevant evidence under compute budgets.
  - Improves VLM efficiency for industrial anomaly detection while preserving detection quality (author-reported).

---

## §7 One-Liners (New to Wiki)

| # | Paper | Date | Primary | Institution / Company | Why noted |
|---|-------|------|---------|-----------------------|-----------|
| 1 | [Strongly Language-Centric Causal World Models](https://arxiv.org/abs/2612.41447) | 2026-12-24 | cs.CV | Not extracted (one-liner; see PDF p.1) | Proposes strongly language-centric causal world models that use language as the causal state interface for video/world prediction. |
| 2 | [Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?](https://arxiv.org/abs/2612.41441) | 2026-12-24 | cs.CV | Not extracted (one-liner; see PDF p.1) | Tests whether video models can retake dynamic scenes from extreme viewpoints, probing 3D consistency under large camera changes. |
| 3 | [Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](https://arxiv.org/abs/2612.41439) | 2026-12-24 | cs.RO | Not extracted (one-liner; see PDF p.1) | Seasoned Place benchmarks spatial understanding for "seasoned robots" in realistic environments. |
| 4 | [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437) | 2026-12-24 | cs.RO | Not extracted (one-liner; see PDF p.1) | RUA-R1 scales reinforcement learning across heterogeneous simulators for robot-use agents. |
| 5 | [VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?](https://arxiv.org/abs/2612.41416) | 2026-12-24 | cs.CV | Not extracted (one-liner; see PDF p.1) | VideoGEAR evaluates whether video generation/editing models obey instruction algebra/composition. |
| 6 | [Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era](https://arxiv.org/abs/2612.41280) | 2026-12-24 | cs.CR | Not extracted (one-liner; see PDF p.1) | Headless data mediation ("shrinking the exposure envelope") for agentic access in post-quantum-era security settings. |
| 7 | [Bandwidth Overshoot in Quantum Feature Maps Under Distribution Shift](https://arxiv.org/abs/2612.41253) | 2026-12-24 | quant-ph | Not extracted (one-liner; see PDF p.1) | Analyzes bandwidth overshoot in quantum feature maps under distribution shift. |
| 8 | [Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints](https://arxiv.org/abs/2612.41198) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | Pure exploration in bandits with unknown linear constraints; identifies safely optimal arms. |
| 9 | [An AES Based Secured Off-Chain Storage Layer for Three Tier IoT Framework](https://arxiv.org/abs/2612.41093) | 2026-12-24 | cs.CR | Not extracted (one-liner; see PDF p.1) | AES-based secured off-chain storage layer for a three-tier IoT framework (not CTR prediction). |
| 10 | [Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making](https://arxiv.org/abs/2612.41022) | 2026-12-24 | cs.AI | Not extracted (one-liner; see PDF p.1) | Self Decision Distillation reframes token prediction toward Jevons-like typed decision making. |
| 11 | [SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference](https://arxiv.org/abs/2612.40925) | 2026-12-24 | cs.NE | Not extracted (one-liner; see PDF p.1) | SAN learns style-adaptive zero-shot coordination via dynamic partner inference. |
| 12 | [Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs](https://arxiv.org/abs/2612.40806) | 2026-12-24 | cs.AI | Not extracted (one-liner; see PDF p.1) | Studies metacognitive signals to rebalance exploration/exploitation in LLMs. |
| 13 | [A Tropical Linear Approximation Framework and the Tropical Inversion Problem](https://arxiv.org/abs/2612.40768) | 2026-12-24 | math.OC | Not extracted (one-liner; see PDF p.1) | Tropical linear approximation framework and the tropical inversion problem. |
| 14 | [The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache](https://arxiv.org/abs/2612.40502) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | The 2KB Token attends directly to a shared cross-layer KV cache for memory/throughput gains. |
| 15 | [CPformer: A Multi-Scale Cross-Patch Transformer for Time Series Forecasting](https://arxiv.org/abs/2612.40413) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | CPformer uses multi-scale cross-patch Transformer structure for time-series forecasting. |
| 16 | [Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented Analytics Framework at Production Scale](https://arxiv.org/abs/2612.40372) | 2026-12-24 | cs.AI | Not extracted (one-liner; see PDF p.1) | LLM-augmented analytics framework for deriving actionable insights from hybrid enterprise data. |
| 17 | [Mining Community Profiles in LLM-Contaminated Social Data](https://arxiv.org/abs/2612.40361) | 2026-12-24 | cs.SI | Not extracted (one-liner; see PDF p.1) | Mines community profiles while accounting for LLM-contaminated social data. |
| 18 | [Digital Watermarking vs. Image Fingerprinting for Game-Asset Identification: Exact-Version and Family Retrieval](https://arxiv.org/abs/2612.40312) | 2026-12-24 | eess.IV | Not extracted (one-liner; see PDF p.1) | Compares digital watermarking vs image fingerprinting for game-asset identification and family retrieval. |
| 19 | [Product Error Networks: A Deep Learning Framework for Probabilistic Bias Correction of Radar Rainfall Errors across CONUS](https://arxiv.org/abs/2612.40160) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | Product Error Networks learn probabilistic bias correction for radar rainfall errors across CONUS. |
| 20 | [Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | Nesterov Policy Optimization brings Nesterov-style acceleration ideas to policy optimization. |
| 21 | [Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation](https://arxiv.org/abs/2612.41191) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | Improves plasticity in continual reinforcement learning via orthogonal equivalence transformation. |
| 22 | [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406) | 2026-12-24 | cs.AI | Not extracted (one-liner; see PDF p.1) | "Memory in the Last Place" stores records for coding agents with bounded net loss. |
| 23 | [SIEVE: Estimate-Aware Clustering in the Query-Induced Space for Sparse Attention](https://arxiv.org/abs/2612.40324) | 2026-12-24 | cs.LG | Not extracted (one-liner; see PDF p.1) | SIEVE performs estimate-aware clustering in query-induced space for sparse attention. |
| 24 | [A Scalable Deep Graph Generative Framework for Digital Twin Networks](https://arxiv.org/abs/2612.40400) | 2026-12-24 | cs.NI | Not extracted (one-liner; see PDF p.1) | Scalable deep graph generative framework for digital twin networks. |

## §8 Notes / Caveats

- All abstracts are copied from arXiv API metadata; key-innovation bullets are concise summaries, not claims reproduced by this wiki.
- Metrics and comparisons are **author-reported** unless explicitly marked otherwise.
- No CTR/CVR/ad-ranking/auto-bidding/pacing paper was identified in the fresh in-window deduped pool; this is an absence-of-evidence observation for this harvest window, not a claim that no such paper exists on arXiv.
- The 2026-12-25+ arXiv window was not API-visible at harvest time; this report covers the freshest visible Dec-24 batch.
- Temp harvest artifacts were stored only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/arxiv-daily-2026-12-27/` and removed after writing this report.