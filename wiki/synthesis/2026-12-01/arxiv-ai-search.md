---
title: arXiv AI Search Report — 2026-12-01
type: synthesis
created: 2026-12-01
updated: 2026-12-01
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, recommendation, advertising, ctr, sequential-modeling, games, daily-digest]
---

# arXiv AI Search Report — 2026-12-01

## Scope and method

- **Date:** 2026-12-01.
- **Sources:** arXiv Export API (`https://export.arxiv.org/api/query`) plus arXiv HTML page-1 for affiliation extraction when available; no `raw/` files modified.
- **Strict recency window:** `published` 2026-11-24T00:00Z → 2026-12-01T23:59Z. Freshest `published` observed in this scan: 2026-11-28; no 2026-11-29→2026-12-01 entries in the queried slices.
- **Queries (11):** `cat:cs.AI`, `cat:cs.CL`, `cat:cs.LG`, `cat:cs.IR`, `cat:cs.GT`, LLM keyword, recommendation, advertising/adtech, sequential modeling, CTR, games/game-theory. `max_results=100`, `sortBy=submittedDate`, `sortOrder=descending`.
- **Coverage:** 1,100 query results returned; 893 unique arXiv IDs; 516 unique papers inside strict window; selected 31 papers. Counts are from this scan, not a claim that every arXiv paper on arXiv was inspected.
- **Abstracts:** verbatim from arXiv API `summary` (not paraphrased). **Key innovations:** my concise reading of title/abstract; not a full-text audit. **Metrics/numbers:** author-reported unless explicitly noted.
- **Institution/company:** best-effort from arXiv HTML `Affiliation:` fields; `Not stated on arXiv` when not recoverable. No affiliation is inferred from author name alone.

## Category status in strict window

- **AI/LLMs:** active; selected 6.
- **Recommendation:** active; selected 9.
- **Sequential Modeling:** active; selected 5 additional papers; several recommendation/sequential papers overlap conceptually.
- **Advertising:** sparse; selected 1 explicit in-window advertising/auction paper. No strict in-window dedicated ad-tech paper beyond that was selected; recommendation papers with ads are noted where relevant.
- **CTR:** no strict in-window paper matched the explicit CTR query sweep; included 2 freshest available CTR papers outside the strict 7-day window, flagged below.
- **Games:** active; selected 8 game-AI / game-theory papers.

## AI/LLMs

### 1. Rethinking Task Success for Embodied LLM Agents

- **arXiv ID:** `2611.38531v1`
- **Published:** 2026-11-28T05:07:42Z  
- **Updated:** 2026-11-28T05:07:42Z  
- **Primary category:** `cs.CL`; categories: `cs.CL`
- **Authors:** Zhimei Chen, Mu Chen
- **Institution/company:** Not stated on arXiv
- **arXiv comment:** 7 pages, 2 figures, 4 tables. Zhimei Chen and Mu Chen contributed equally; Mu Chen is the corresponding author
- **arXiv link:** [https://arxiv.org/abs/2611.38531v1](https://arxiv.org/abs/2611.38531v1)
- **PDF link:** [https://arxiv.org/pdf/2611.38531v1](https://arxiv.org/pdf/2611.38531v1)
- **Abstract (verbatim arXiv):**

> Trained language agents complete about 90% of the household tasks in ALFWorld, a benchmark of embodied text games. Top-leading solutions attribute these gains to better trajectory data and credit assignment, and read the success rate as evidence that the agent acts on what it observes. However, we find that ALFWorld can be solved with almost no observation: a script that visits receptacles in an order fixed by training-set frequencies and checks one fact per stop, whether the target is present, solves all unseen games. More importantly, even this fact need not be observed, since the list of admissible actions that trained agents receive at every step contains it. Success rate thus cannot distinguish an agent that perceives from one that follows a routine. We introduce Lookout, an evaluation protocol that measures what an agent reads by editing the observation and the action list separately and by perturbing episodes in ways a routine cannot absorb. Specifically, applied to six open models, it shows that the strongest still solves 75% of unseen games with every observation emptied, almost never retries an action that the environment reports as failed, and loses 27 points of success when told a false location.

- **Key innovations (my summary; not independent verification):**
  - Finds ALFWorld success rate cannot distinguish perception from routine; almost no observation can solve it.
  - Shows admissible-action lists can leak target facts and trained agents often do not retry failed actions.
  - Introduces Lookout: separately edit observations and action lists and perturb episodes so routines cannot absorb changes.
  - On six open models, strongest still solves 75% with observations emptied; false location reduces success by 27 points.

### 2. MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

- **arXiv ID:** `2611.37957v1`
- **Published:** 2026-11-27T18:59:57Z  
- **Updated:** 2026-11-27T18:59:57Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`, `cs.CL`
- **Authors:** Sohee Yang, Selcuk Gun, Nora Kassner, Rafael Mosquera-Gómez, Minsuk Chang, Yennie Jun, Yuan Shangguan, Julie Liu, Idan Heimlich Shtacher, Michele Bevilacqua, Yang Song, Abhijit Rao, Sun Jae Lee, Eric Zhu, Chenmei Li, Palak Jain, Abhirut Gupta, Jifan Zhu, Shashi Narayan, Stephan Lee, Prateek Kolhar, Anirudha Rayasam, Xiaowei Li, Kurt Bollacker, Peter Mattson, Mor Geva, Max Bartolo, Sebastian Riedel
- **Institution/company:** Google DeepMind; Google; MLCommons; Tel Aviv University; UCL
- **arXiv comment:** Project page: https://multiverse-benchmark.com
- **arXiv link:** [https://arxiv.org/abs/2611.37957v1](https://arxiv.org/abs/2611.37957v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37957v1](https://arxiv.org/pdf/2611.37957v1)
- **Abstract (verbatim arXiv):**

> As agents improve, users delegate increasingly complex tasks involving sequences of tool calls across multiple services. These requests are often incomplete or constrained, requiring agents to ask for clarification or follow instructions that change how they ordinarily use tools and communicate. Moreover, users often make requests through end-user harnesses, such as Hermes and OpenClaw, which change how models act. Therefore, a tool-use benchmark for such tasks must use realistic service interfaces, support multi-turn user interaction, assess instruction-based behavioral steering, and compare models across harnesses. Trustworthy evaluation also requires distinguishing agent failures from errors introduced by the infrastructure, harness integrations, user simulators, or verifiers. We present MultiVerse, a benchmark for cross-service delegation that simulates 35 real-world services with 809 tools in a self-contained sandbox. Its tasks include behavioral instructions and multi-turn settings that test whether agents seek missing information from a reticent user simulator. We compare nine proprietary and three open-weight models on the same tasks under one bare harness (a simple loop) and four end-user harnesses. The strongest model-harness pair achieves a mean success rate of 70.0%, compared with 52.4% with an open-weight model. Instruction-following weaknesses differ across constraints and models. Agents struggle to obtain user-held information: in the multi-turn setting, 29.5% of attempts end without the agent consulting the user for information needed to solve the task. No harness is consistently best. On average, end-user harnesses perform nearly identically to the bare harness, despite large gains and losses for particular model-harness-setting combinations. MultiVerse enables the community to reliably test agent improvements in the various aspects that matter in real-world tool use.

- **Key innovations (my summary; not independent verification):**
  - MultiVerse simulates 35 real-world services with 809 tools in a self-contained sandbox.
  - Tasks include incomplete instructions, changing instructions, behavioral steering, multi-turn clarification, and reticent user simulators.
  - Compares 12 models across one bare harness and four end-user harnesses; reports no consistently best harness.
  - Separates agent failures from infrastructure, harness-integration, user-simulator, and verifier errors.

### 3. A Single Pass Captures the Gain of Document Assessment in Retrieval-Augmented Generation

- **arXiv ID:** `2611.37839v1`
- **Published:** 2026-11-27T18:02:29Z  
- **Updated:** 2026-11-27T18:02:29Z  
- **Primary category:** `cs.CL`; categories: `cs.CL`
- **Authors:** Jungseob Lee, Sugyeong Eo, Chanjun Park, Hyeonseok Moon, Jaehyung Seo
- **Institution/company:** Korea University; Yonsei University Mirae Campus; Soongsil University; Sookmyung Women’s University; Konkuk University
- **arXiv comment:** 20 pages, 4 figures, 24 tables
- **arXiv link:** [https://arxiv.org/abs/2611.37839v1](https://arxiv.org/abs/2611.37839v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37839v1](https://arxiv.org/pdf/2611.37839v1)
- **Abstract (verbatim arXiv):**

> Retrieval-augmented generation gives a large language model (LLM) only a few retrieved documents, so outdated or misleading passages can displace useful evidence. Document assessment scores the candidates before generation, and recent systems spend extra LLM calls on repeated judgments or specialized assessor roles. However, it is unclear how much of this work a system with a fixed retriever and answer generator needs. To answer this question, we compare assessment recipes under a matched protocol that fixes the questions, candidate pools, answer generator, and context budget. Across conflicting, entity-ambiguous, and open-domain question answering with five open-weight LLMs, we find that a single assessment pass, such as one relevance judgment for each document, captures the gain of assessment, whereas repeated judgments, extra roles, and answer voting multiply the calls without a reliable further gain. The gain comes chiefly from which documents enter the context and tends to be largest under tight budgets. For new retrieval settings without answer labels, we propose a score-entropy pilot that recommends which recipe to validate first, and on two held-out benchmarks it recommends the most accurate recipe or one nearly tied with it.

- **Key innovations (my summary; not independent verification):**
  - A single document-assessment pass captures the gain under a matched protocol fixing questions, candidate pools, answer generator, and context budget.
  - Repeated judgments, extra assessor roles, and answer voting add calls without reliable further gains.
  - Proposes score-entropy pilot to choose which assessment recipe to validate first in label-free retrieval settings.
  - Shows benefit chiefly comes from which documents enter context and is largest under tight context budgets.

### 4. Value-grounded schema-graph reasoning for auditable Text-to-SQL in electronic medical records

- **arXiv ID:** `2611.37363v1`
- **Published:** 2026-11-27T12:39:11Z  
- **Updated:** 2026-11-27T12:39:11Z  
- **Primary category:** `cs.CL`; categories: `cs.CL`
- **Authors:** Weikuan Qiu, Chongzhao Xu, Xijian Zhuo, Jinlian Ma
- **Institution/company:** School of Integrated Circuits, Shandong University; School of Physics, Central South University
- **arXiv comment:** 10 pages, 4 figures, 7 tables. Submitted to Knowledge-Based Systems
- **arXiv link:** [https://arxiv.org/abs/2611.37363v1](https://arxiv.org/abs/2611.37363v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37363v1](https://arxiv.org/pdf/2611.37363v1)
- **Abstract (verbatim arXiv):**

> Electronic medical records (EMRs) store longitudinal patient data in relational databases, which are queried with structured query language (SQL), a language unfamiliar to most clinicians. While large language models (LLMs) can generate SQL from natural language questions, clinicians without SQL expertise still lack the means to audit how a generated query is grounded. We therefore address this gap with VGSG-CoT (Value-Grounded Schema-Graph Chain-of-Thought), a knowledge-grounded Text-to-SQL framework whose explicit chain of thought (CoT) exposes table, column, value, join, and aggregation decisions as auditable steps. Because explicit CoT can degrade accuracy in compact models, VGSG-CoT couples the CoT with a grounded evidence module (GEM) that retrieves value- and schema-level evidence from the database, and leverages grounded CoT distillation to train 1.5B and 7B generators that jointly produce the CoT and SQL. On MIMICSQL, VGSG-CoT achieves execution accuracies of 0.943 and 0.956 using the 1.5B and 7B generators, respectively, while the reasoning steps remain consistent with the final SQL. These results indicate that database-grounded evidence can offset the accuracy cost of explicit reasoning and enable auditable decision support for EMRs.

- **Key innovations (my summary; not independent verification):**
  - VGSG-CoT makes table, column, value, join, and aggregation decisions explicit and auditable.
  - GEM retrieves value-level and schema-level evidence from the database.
  - Grounded CoT distillation trains compact 1.5B/7B generators to produce reasoning trace plus SQL.
  - Reported MIMICSQL execution accuracy 0.943 (1.5B) and 0.956 (7B); metrics are author-reported.

### 5. SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling

- **arXiv ID:** `2611.37191v1`
- **Published:** 2026-11-27T10:19:34Z  
- **Updated:** 2026-11-27T10:19:34Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`
- **Authors:** Yu Bao, Pak Lon Ip 1 1 footnotemark:, Qiyu Ruan, Xitong Gao, Chengzhong Xu 2 2 footnotemark:
- **Institution/company:** University of Macau; SKL of Internet of Things for Smart City, University of Macau; Department of Computer Science, University of Macau; Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences
- **arXiv comment:** Accepted at NeurIPS 2026. 34 pages, 7 figures
- **arXiv link:** [https://arxiv.org/abs/2611.37191v1](https://arxiv.org/abs/2611.37191v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37191v1](https://arxiv.org/pdf/2611.37191v1)
- **Abstract (verbatim arXiv):**

> Process reward models provide step-level feedback for reasoning, but reliable process supervision remains difficult to obtain: human annotations are costly, Monte Carlo rollouts require large sampling budgets, and LLM judges can introduce prompt-sensitive biases. We introduce SPRM, an outcome-only framework that constructs process rewards directly from terminal correctness signals. SPRM views a reasoning trajectory as a temporally ordered cooperative game, where reasoning steps act as participants and the final outcome reward is the shared payoff. Following this allocation view, SPRM learns a differentiable trajectory value function from outcomes and distributes the baseline-relative payoff difference to steps through Aumann-Shapley-style Step Value Integration. We further analyze its Shapley properties under the temporal and causal structure of reasoning trajectories. To stabilize supervision, SPRM incorporates model-counterfactual consistency and estimates a cross-trajectory inherent score that captures each step's context-independent value from semantically similar steps. These signals train a dual-head process reward model that jointly represents trajectory-specific marginal credit and cross-trajectory inherent step value. Across ProcessBench, PRMBench, and Best-of-N reranking on AceMath-RewardBench, SPRM improves first-error localization, marginal-contribution-sensitive evaluation, and test-time reasoning selection over existing open PRMs trained from human, rollout, curated, or outcome-broadcast supervision. These results suggest that marginal-contribution-based credit redistribution offers an effective and scalable route to process supervision from outcome-only data. Our code is available at https://github.com/by0214/sprm-open.

- **Key innovations (my summary; not independent verification):**
  - Outcome-only process reward construction; no human step labels, Monte Carlo rollouts, or LLM-judge requirement.
  - Models a reasoning trajectory as a temporally ordered cooperative game with shared outcome payoff.
  - Aumann-Shapley-style Step Value Integration allocates baseline-relative payoff to steps; analyzes Shapley properties under temporal/causal structure.
  - Adds model-counterfactual consistency and cross-trajectory inherent-score stabilization.

### 6. Human-Like Generalization of Risk Preferences in LLMs

- **arXiv ID:** `2611.36627v1`
- **Published:** 2026-11-26T20:34:43Z  
- **Updated:** 2026-11-26T20:34:43Z  
- **Primary category:** `cs.GT`; categories: `cs.GT`, `cs.AI`
- **Authors:** Sara Fish *, Felix Sosa, Sonia Murthy
- **Institution/company:** Not stated on arXiv
- **arXiv comment:** Accepted to the NeurIPS 2026 Workshop on Economics for Machine Learning (non-archival)
- **arXiv link:** [https://arxiv.org/abs/2611.36627v1](https://arxiv.org/abs/2611.36627v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36627v1](https://arxiv.org/pdf/2611.36627v1)
- **Abstract (verbatim arXiv):**

> The success of real-world interactions between humans and LLM-based chatbots depends on the character, preferences, and values of the LLM's "Assistant" persona. However, the extent to which isolated measures of LLM behavior -- e.g., evaluations using standard instruments from economics, cognitive science, or psychology -- are predictive of realistic LLM chatbot behavior is unclear. In this work, we investigate this question of generalizability in the specific domain of risk preferences. We measure the risk preferences of 54 LLMs using three kinds of evaluations: surveys, lottery choice questions, and responses to human-written risky dilemmas obtained via a preregistered human experiment (N=547). The first two evaluation categories are standard in psychology and experimental economics, and the last evaluation category reflects how LLM chatbots are used in practice. We find that survey evaluations predict the degree of riskiness of an LLM's responses to human-written risky dilemmas, while lottery evaluations do not, matching human risk preference generalization behavior. Moreover, we find that evaluations that are predictive in humans exhibit amplified predictive power when applied to LLMs. Overall, our work provides a blueprint for using and adapting instruments from the social sciences to develop practical evaluations for LLMs.

- **Key innovations (my summary; not independent verification):**
  - Tests whether isolated LLM risk-preference measures generalize to realistic chatbot behavior.
  - 54 LLMs measured via surveys, lottery choices, and human-written risky dilemmas; preregistered human experiment N=547.
  - Survey evaluations predict riskiness in human-written dilemmas; lottery evaluations do not, matching human generalization.
  - Predictive instruments show amplified predictive power in LLMs; provides blueprint for adapting social-science evals.

## Recommendation

### 1. Bidirectional Across Items, Sequential Within IDs: Hierarchy-Preserving Masked Discrete Diffusion for Generative Recommendation

- **arXiv ID:** `2611.37093v1`
- **Published:** 2026-11-27T08:50:14Z  
- **Updated:** 2026-11-27T08:50:14Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`
- **Authors:** Katherine Tieu, Dongqi Fu, Si Zhang, Hanqing Zeng, Chenglin Wei, Yinglong Xia, Hong Li, Jingrui He
- **Institution/company:** Meta; University of Illinois Urbana-Champaign
- **arXiv link:** [https://arxiv.org/abs/2611.37093v1](https://arxiv.org/abs/2611.37093v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37093v1](https://arxiv.org/pdf/2611.37093v1)
- **Abstract (verbatim arXiv):**

> Generative recommendation represents items with hierarchical semantic IDs (SIDs) and casts next-item prediction as sequence generation. Autoregressive language models preserve the coarse-to-fine order imposed by residual quantization but apply the same causal factorization across the interaction sequence. Masked discrete diffusion enables bidirectional learning across items; however, independently masking SID components can expose a fine residual code while hiding its required coarse prefix. We introduce Hierarchy-Preserving Diffusion (HPD), a masked discrete diffusion language modeling formulation that separates two dependency levels: (1) Across SIDs, full self-attention captures relations across the interaction sequence. (2) Within each SID, prefix-independent masking restricts each corrupted sequence to an observed prefix followed by a masked suffix. HPD combines this corruption with a training pipeline that first optimizes new SID-token embeddings and output weights with a fixed backbone and then jointly optimizes all parameters. Catalog-constrained beam search decodes the target SID from coarse to fine. HPD requires no task-specific architectural changes. Across three domains, Industrial and Scientific, Office Products, and Baby Products, we compare Qwen3-8B/LLaDA-8B-Base and Qwen2.5-7B/Dream-7B-Base autoregressive/diffusion large language model (AR-LLM/dLLM) pairs. At the final checkpoint, HPD achieves higher Hit Rate and NDCG than its matched AR-LLM at every evaluated cutoff. In the 8B LLaDA comparison, HPD obtains the best or tied-best score across all 18 metric--domain combinations. Comparisons with standard MDLM and DiffGRM evaluate HPD against alternative masked discrete diffusion objectives. An ablation shows that the proposed HPD pipeline outperforms the SID-token-only variant on every metric for Dream-7B-Base on Industrial and Scientific and LLaDA-8B-Base on Baby Products.

- **Key innovations (my summary; not independent verification):**
  - Hierarchy-Preserving Diffusion (HPD) for generative recommendation with hierarchical semantic IDs.
  - Bidirectional full self-attention across items; prefix-independent masking within each SID.
  - Separates across-SID and within-SID dependencies; preserves coarse-to-fine SID hierarchy.
  - Two-stage training then joint optimization; catalog-constrained coarse-to-fine beam search; no task-specific architecture changes.

### 2. MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services

- **arXiv ID:** `2611.36946v1`
- **Published:** 2026-11-27T06:00:17Z  
- **Updated:** 2026-11-27T06:00:17Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Yingbin Mo, Wenjia Yi, Qihang Li, Peng Zhang, Xiuqi Zheng, Jialu Wang, Tao Feng, Qingsong Hua, Wei Lin
- **Institution/company:** Meituan
- **arXiv comment:** 12 pages, 5 figures, 7 tables
- **arXiv link:** [https://arxiv.org/abs/2611.36946v1](https://arxiv.org/abs/2611.36946v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36946v1](https://arxiv.org/pdf/2611.36946v1)
- **Abstract (verbatim arXiv):**

> One practical application of generative recommendation (GR) is in local lifestyle services, where user needs are closely tied to location and time. In this context, semantic identifiers (SIDs) must capture both behavioral and geographic relationships, while the generator must account for preferences and accessibility that vary by location and time. Therefore, we present MT-STAR, a spatio-temporally aware generative recommendation framework with three components. First, we construct a collaborative geospatial SID (CoGeo-SID), whose prefixes reflect both geographic proximity and relationships inferred from user interactions. Second, we design a progressive learning method that aligns new contextual tokens with domain-specific knowledge and enhances the generator's ability to perceive user interests. Third, we introduce beam-guided preference optimization (BGPO), which adjusts the relative ranking of candidates based on behavioral preferences while taking into account request-dependent spatiotemporal accessibility. Offline experiments show a 35.79% relative improvement in Order-Recall@30 over conventional dense retrieval. Incorporating the geographic penalty reduces the proportion of out-of-range candidates in the top 30 from 6.43% to 2.57%. In an online A/B test, MT-STAR achieves a 0.26% relative uplift in UV_CTCVR over the control group. MT-STAR has been fully deployed across Meituan's hotel business and now serves tens of millions of users.

- **Key innovations (my summary; not independent verification):**
  - MT-STAR for spatio-temporally aware generative recommendation in Meituan local-life services.
  - CoGeo-SID: collaborative geospatial semantic identifiers whose prefixes reflect geographic proximity and user-interaction relationships.
  - Progressive learning aligns new contextual tokens with domain knowledge and improves user-interest perception.
  - Beam-guided preference optimization (BGPO) adjusts candidate ranking using behavioral preferences and request-dependent spatiotemporal accessibility.
  - Author-reported: 35.79% relative Order-Recall@30 gain vs dense retrieval; out-of-range top-30 6.43%→2.57% with geographic penalty; 0.26% UV_CTCVR uplift online; deployed in Meituan hotel business serving tens of millions.

### 3. WeightRec: Evolving Sequential Recommenders with LLM-Guided Weight Edits

- **arXiv ID:** `2611.36398v1`
- **Published:** 2026-11-26T17:05:01Z  
- **Updated:** 2026-11-26T17:05:01Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Xu Huang, Jiawei Feng, Hongzheng Qin, Jiancan Wu
- **Institution/company:** University of Science and Technology of China
- **arXiv link:** [https://arxiv.org/abs/2611.36398v1](https://arxiv.org/abs/2611.36398v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36398v1](https://arxiv.org/pdf/2611.36398v1)
- **Abstract (verbatim arXiv):**

> Sequential recommenders require continual adaptation as new user interactions arrive, item popularity changes, and previously unseen items enter the catalog. Existing update methods typically rely on gradient-based fine-tuning or predefined post-hoc corrections, without explicitly diagnosing which model parameters contribute to performance degradation. We propose WeightRec, an LLM-guided framework that updates trained sequential recommenders through direct weight editing. WeightRec enables an LLM agent to inspect model parameters, probe hidden representations, and evaluate interventions to identify promising parameter-level updates. Each update is represented as a symbolic program that specifies the target parameters and computes edit values from feedback statistics. To reduce overfitting to the data used to construct edits, WeightRec evaluates candidate programs on chronologically subsequent interactions. Accepted programs form an edit chain that can be re-materialized as new feedback arrives, either independently of gradient-based training or on top of a fine-tuned model. Experiments on three datasets and three sequential recommendation backbones show that WeightRec achieves higher NDCG@10 than the evaluated post-hoc corrections in all nine single-update settings. After three successive streaming updates, WeightRec improves NDCG@10 over incremental fine-tuning by 25% on average as a standalone updater and by 28% when combined with fine-tuning. These results demonstrate the potential of LLM-guided weight editing for adapting deployed recommender systems without modifying their inference architectures.

- **Key innovations (my summary; not independent verification):**
  - WeightRec evolves trained sequential recommenders via LLM-guided direct weight editing.
  - LLM agent inspects parameters, probes hidden representations, evaluates interventions, identifies harmful parameters.
  - Updates are symbolic programs specifying target parameters + edit values from feedback statistics.
  - Candidate programs evaluated on chronologically subsequent interactions; accepted programs form re-materializable edit chain.
  - No inference-architecture changes; standalone or on top of fine-tuning. Author-reported NDCG@10 gains.

### 4. Beyond Post-hoc Rationales: Improving Reasoning SFT for LLM-based Recommendation

- **arXiv ID:** `2611.36031v1`
- **Published:** 2026-11-26T12:51:42Z  
- **Updated:** 2026-11-26T12:51:42Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Yufei Ye, Jiaxin Deng, Xingmei Wang, Yingzhi He, Jian Liang, Ruiming Tang, Cheng Luo, Hao Wang, Defu Lian, Enhong Chen
- **Institution/company:** Kuaishou Technology; University of Science and Technology of China
- **arXiv comment:** Accepted to WSDM '27
- **arXiv link:** [https://arxiv.org/abs/2611.36031v1](https://arxiv.org/abs/2611.36031v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36031v1](https://arxiv.org/pdf/2611.36031v1)
- **Abstract (verbatim arXiv):**

> Large language models equipped with Semantic IDs have enabled LLM-based generative recommendation by formulating next-item prediction as autoregressive token generation. Recent systems have begun to introduce CoT-style rationales into training, yet at the SFT stage their reasoning mode often lags behind direct prediction. We identify three causes: target-exposed CoT synthesis produces post-hoc rationales that are hard for the student to reproduce at inference; text-level CoT filters poorly reflect recommendation quality; and standard SFT dilutes supervision on the final target SID with long rationale tokens. We propose R$^2$-SFT, a reasoning-enhanced SFT framework for recommendation foundation models. R$^2$-SFT first synthesizes target-blind rationales from user history only, then uses a warm-up recommender as a SID-perplexity scorer to select rationales under a criterion aligned with the recommendation objective, and finally adds a target-aware loss that strengthens supervision on the recommended SID. Extensive experiments on RecIF-Bench demonstrate that R$^2$-SFT consistently enables reasoning-mode recommendation to surpass its non-reasoning counterpart at the SFT stage, and improves Pass@32 by 69\% on average over the OpenOneRec-SFT reasoning baseline. Code is available at https://github.com/aboluo2003/R-2-SFT.

- **Key innovations (my summary; not independent verification):**
  - R²-SFT reasoning-enhanced supervised fine-tuning for LLM generative recommendation.
  - Identifies target-exposed post-hoc CoT, weak text filters, and diluted target-SID supervision as causes.
  - Synthesizes target-blind rationales from user history only.
  - Selects rationales with warm-up recommender SID-perplexity scorer aligned to recommendation objective.
  - Adds target-aware loss to strengthen final SID supervision; RecIF-Bench Pass@32 +69% avg over OpenOneRec-SFT reasoning baseline.

### 5. Experience-Driven Online Learning for Agentic Recommender Systems

- **arXiv ID:** `2611.36008v1`
- **Published:** 2026-11-26T12:33:41Z  
- **Updated:** 2026-11-26T12:33:41Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`, `cs.LG`
- **Authors:** Xin Xia, Junliang Yu, Min Gao, Hongzhi Yin, Shane Culpepper
- **Institution/company:** Chongqing University; Griffith University; The University of Queensland
- **arXiv link:** [https://arxiv.org/abs/2611.36008v1](https://arxiv.org/abs/2611.36008v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36008v1](https://arxiv.org/pdf/2611.36008v1)
- **Abstract (verbatim arXiv):**

> Large language models have enabled a new generation of agentic recommender systems, where recommendation can be formulated as an interactive decision-making process. However, most existing approaches learn either from offline training on historical interaction data or through reward-guided optimization, making it difficult to learn continually from post-deployment interactions. This limitation is amplified in dynamic recommendation environments, where evolving user preferences and interaction patterns generate rich and structured feedback that is difficult to faithfully capture with scalar reward proxies alone. This raises a fundamental question: how can rich interaction trajectories be transformed into reusable knowledge for continual improvement? To address this issue, we propose Online Experience-Driven Agentic Recommendation (OEAR), which introduces experience as an intermediate form of reusable knowledge that bridges interaction and model improvement. OEAR extracts transferable experiences from runtime agent interactions and internalizes them into agent backbones through on-policy experience distillation. Across successive learning rounds, updated agents generate new interaction trajectories that in turn provide supervision for subsequent improvement, forming a closed interaction-learning loop. Extensive experiments on three benchmarks show that OEAR consistently outperforms existing baselines in both recommendation and user simulation, with performance improving progressively over successive online learning rounds.

- **Key innovations (my summary; not independent verification):**
  - Online Experience-Driven Agentic Recommendation (OEAR).
  - Experience as reusable knowledge bridging runtime interactions and model improvement.
  - Extracts transferable experiences from agent interactions; internalizes via on-policy experience distillation.
  - Closed loop: updated agents generate new trajectories that supervise later rounds.
  - Three benchmarks; improves recommendation + user simulation progressively; no production deployment independently verified.

### 6. When Popularity Fails: Fair and Equitable Long-Tail Recommendation with Fairness-Constrained Learning

- **arXiv ID:** `2611.35573v1`
- **Published:** 2026-11-26T05:29:18Z  
- **Updated:** 2026-11-26T05:29:18Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Subham Raj, Prateek, Sriparna Saha, Brijraj Singh, Niranjan Pedanekar
- **Institution/company:** Indian Institute of Technology Patna; Sony Research India
- **arXiv comment:** Under Review in SN Computer Science Journal
- **arXiv link:** [https://arxiv.org/abs/2611.35573v1](https://arxiv.org/abs/2611.35573v1)
- **PDF link:** [https://arxiv.org/pdf/2611.35573v1](https://arxiv.org/pdf/2611.35573v1)
- **Abstract (verbatim arXiv):**

> Recommendation systems play a critical role in modern digital platforms but often exhibit strong popularity bias, where a small subset of highly popular items dominates user exposure while the majority remain underrepresented. This imbalance limits content diversity and raises fairness concerns, as items from minority creators or niche communities frequently fall in the long tail. Existing long-tail and fairness-aware methods are typically developed independently and address bias only after representations have been learned from skewed interaction logs. We propose Fairness-Aware Biased User History Synthesis (FA-BUHS), a framework that integrates fairness constraints directly into the user history synthesis process, intervening before biased representations can form. Our fairness-constrained sampling strategy generates synthetic interaction histories that balance long-tail exposure with demographic group representation, enabling the model to learn user embeddings from a more equitable distribution. We further incorporate conditional adversarial debiasing to remove demographic leakage from latent embeddings while preserving collaborative filtering signals. Evaluated on MovieLens-1M and BookCrossing against long-tail, causal, and fairness-aware baselines, FA-BUHS improves tail-item NDCG@10 by up to 69.8\% and demographic parity by over 100\%, showing that upstream fairness-aware synthesis can jointly address popularity bias and fairness without sacrificing recommendation quality.

- **Key innovations (my summary; not independent verification):**
  - Fairness-Aware Biased User History Synthesis (FA-BUHS).
  - Integrates fairness constraints into user-history synthesis before biased representations form.
  - Fairness-constrained sampling balances long-tail exposure + demographic group representation.
  - Conditional adversarial debiasing removes demographic leakage while preserving collaborative filtering signal.
  - MovieLens-1M + BookCrossing; tail-item NDCG@10 +69.8%; demographic parity +100%; no sacrifice in quality claimed.

### 7. DuoFormer: Parallel Shared and Task-Specific Modeling for Industrial Multi-Task Recommendation

- **arXiv ID:** `2611.35395v1`
- **Published:** 2026-11-26T01:31:31Z  
- **Updated:** 2026-11-26T01:31:31Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Xiangming Li, Shijie Zhu, Kai Zhang, Bencheng Yan, Chuan Yu, Jian Xu
- **Institution/company:** Alibaba Group
- **arXiv link:** [https://arxiv.org/abs/2611.35395v1](https://arxiv.org/abs/2611.35395v1)
- **PDF link:** [https://arxiv.org/pdf/2611.35395v1](https://arxiv.org/pdf/2611.35395v1)
- **Abstract (verbatim arXiv):**

> Large-scale Web platforms model diverse user feedback and business objectives using multi-task recommender systems, which have achieved substantial performance gains by scaling model capacity. However, existing scaling approaches typically follow a sequential paradigm where input features are first encoded into shared representations before task-specific modeling is introduced, with model scaling largely concentrated on expanding the shared encoder's capacity. Early feature interactions therefore remain task-agnostic even as shared capacity grows. Furthermore, these approaches rely on coarse-grained task modeling and task-invariant feature representations, constraining the growth of task-specific modeling capacity as models scale. To address these limitations, we introduce DuoFormer, a dual-channel architecture for scaling multi-task recommendation through a parallel paradigm where fine-grained task modeling proceeds alongside shared feature learning from the earliest stages of interaction. Specifically, DuoFormer learns fine-grained task-specific representations through structured multi-view modeling and lightweight feature adaptation. To balance task specialization and cross-task knowledge transfer, we introduce role-aware communication that shares consolidated task information while preserving fine-grained task-specific representations. These mechanisms support efficient scaling within a unified backbone, where the shared channel reuses feature computation across tasks and the task-specific channel provides lightweight adaptation with limited additional overhead. Moreover, consensus-disagreement-aware gradient routing aligns optimization with the parallel dual-channel design without additional inference overhead. Extensive offline experiments demonstrate strong overall performance and favorable scaling behavior, while online A/B tests demonstrate substantial gains in business metrics.

- **Key innovations (my summary; not independent verification):**
  - Dual-channel architecture with shared feature learning and fine-grained task-specific modeling in parallel.
  - Structured multi-view modeling + lightweight feature adaptation per task.
  - Role-aware communication shares consolidated task info while preserving task-specific representations.
  - Consensus-disagreement-aware gradient routing aligns optimization without inference overhead; online A/B gains author-reported.

### 8. Speculative Decoding for Semantic-ID-Based Generative Recommendations

- **arXiv ID:** `2611.32855v1`
- **Published:** 2026-11-24T15:57:21Z  
- **Updated:** 2026-11-24T15:57:21Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Harshal A. Chaudhari
- **Institution/company:** Etsy Inc.
- **arXiv comment:** 33 pages, 19 figures (23 pages main text, appendices A-E follow). Preprint
- **arXiv link:** [https://arxiv.org/abs/2611.32855v1](https://arxiv.org/abs/2611.32855v1)
- **PDF link:** [https://arxiv.org/pdf/2611.32855v1](https://arxiv.org/pdf/2611.32855v1)
- **Abstract (verbatim arXiv):**

> Generative recommender systems with Semantic IDs (SIDs) represent each item as a short sequence of $L$ discrete tokens and use a sequence model to predict the next item's tokens from a user's history. Industry-scale deployments typically use these models to retrieve multiple candidates per request with constrained beam search. However, this incurs a fixed cost of $L$ sequential model calls per request, and accuracy degrades as the SID generator becomes less sharp, without a guarantee on how close the output is to the exact top-$K$. Production systems therefore cannot detect degraded retrieval for individual requests. We propose SIDECAR, which uses approximate draft candidates and a tree-attention pass to score the entire draft in a single model call, memory permitting. This pass bounds the probability of every unexplored SID prefix and certifies the exact top-$K$ if the draft contains them. Otherwise, a branch-and-bound fallback expands only the parts of the trie that can still change the output, reaching certification within at most $L$ calls for any draft. Moreover, under a budget of $M$ tokens per call and $Y$ calls, which for $Y = L$ matches the resources of a beam search of width $M$, SIDECAR announces a factor $1 + δ$ within which its list will be exact at every rank. Depending on model sharpness, SIDECAR returns the exact top-$K$ using a fraction of beam search's calls or memory. Even when the budget is too small to recover the exact top-$K$, SIDECAR, unlike beam search, reports the announced factor, allowing the serving system to stop early once a quality target or latency limit is reached.

- **Key innovations (my summary; not independent verification):**
  - SIDECAR for Semantic-ID generative recommendation; approximate draft + single tree-attention scoring pass.
  - Certifies exact top-K if draft contains candidates; branch-and-bound fallback expands only output-changing trie parts.
  - Reduces sequential SID-length model calls; exact top-K often with fraction of beam-search calls/memory.
  - Announces (1+δ) approximation factor when exact recovery not possible; reports certification under token/call budgets.

### 9. LazUnirec: Unifying Retrieval and Ranking in Multi-scenario Industrial Recommendation

- **arXiv ID:** `2611.32590v1`
- **Published:** 2026-11-24T13:26:54Z  
- **Updated:** 2026-11-24T13:26:54Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Xiaodong Li, Junfeng Zhang, Shichao Nie, Ziyue Guo, Yiming Liu, Xinxin Xu, Xurong Li, Jinyuan Dang, Zhanming Ou, Jianan Yan*, Tao Luo, Xiaoyi Zeng
- **Institution/company:** Alibaba International Digital Commerce Group
- **arXiv link:** [https://arxiv.org/abs/2611.32590v1](https://arxiv.org/abs/2611.32590v1)
- **PDF link:** [https://arxiv.org/pdf/2611.32590v1](https://arxiv.org/pdf/2611.32590v1)
- **Abstract (verbatim arXiv):**

> Modern industrial recommendation systems typically divide retrieval and ranking into two separate cascaded stages, leading to inconsistent optimization objectives, redundant encoding of user sequences, and a waste of computational resources. Previous efforts have investigated using Transformers to model both retrieval and ranking simultaneously. However, these studies still face two major limitations: (1) Since retrieval and ranking share a single Transformer backbone, the gradient conflict arises when the gradient directions of the two tasks are inconsistent. (2) When gradient conflict occurs, the model cannot determine a reliable direction for gradient updates. To this end, we propose a Unified Retrieval and Ranking approach for Multi-scenario Industrial Recommendation, termed as LazUnirec. Specifically, we construct task-shared and task-private parameters on the Transformer backbone to mitigate the gradient conflict. Wherein, for the attention components, we propose LoRA-modulated attention, enabling retrieval and ranking to share attention parameters while preserving task-private parameters. For the feed-forward networks (FFN), we present task-adaptive sparse mixture-of-experts (MoE) to mitigate gradient conflict by constructing task-shared and task-private experts. Moreover, we propose an uncertainty estimation that evaluates the gradient reliability of the retrieval and ranking, thereby guiding the model toward a more reliable gradient update direction when gradient conflict occurs. In addition, knowledge distillation from ranking to retrieval further enables cross-task knowledge transfer. Extensive offline experiments and online A/B testing demonstrate the effectiveness and superiority of LazUnirec. LazUnirec has been deployed in online multi-scenario industrial recommendation system and currently delivers significant gains for the platform.

- **Key innovations (my summary; not independent verification):**
  - LazUnirec unifies retrieval and ranking in multi-scenario industrial recommendation.
  - Task-shared + task-private Transformer parameters; LoRA-modulated attention.
  - Task-adaptive sparse MoE FFN experts for shared/private experts.
  - Uncertainty-guided gradient reliability; ranking→retrieval knowledge distillation; deployed online; A/B author-reported.

## Sequential Modeling

### 1. Adaptive Sequence Modeling for Progressive Emergency Medical Service Protocol Prediction Under Streaming Information

- **arXiv ID:** `2611.38357v1`
- **Published:** 2026-11-27T23:12:37Z  
- **Updated:** 2026-11-27T23:12:37Z  
- **Primary category:** `cs.LG`; categories: `cs.LG`
- **Authors:** Pasan D. Gunawardena 1
- **Institution/company:** Texas A&M University; Texas A&M University EMS
- **arXiv link:** [https://arxiv.org/abs/2611.38357v1](https://arxiv.org/abs/2611.38357v1)
- **PDF link:** [https://arxiv.org/pdf/2611.38357v1](https://arxiv.org/pdf/2611.38357v1)
- **Abstract (verbatim arXiv):**

> Emergency Medical Technicians (EMTs) must select treatment protocols under time and cognitive constraints as patient information accumulates. Existing Emergency Medical Services (EMS) prediction systems typically evaluate completed records, leaving early-stage protocol discrimination and progressive evidence accumulation underexplored. We present a framework for progressive EMS protocol prediction and matched-evidence evaluation. Progressive Clinical Feature Learning (PCFL) formulates protocol ranking across six cumulative, workflow-informed stages. Stage-wise Ensembles for Temporal Pooling (STEP) integrates current-stage, earlier-stage, and modality-specific predictions through cross-fitted logarithmic pooling and confidence-conditioned Temporal Feature Aggregation (TFA). Staged-Evidence Prompting (SEP) enables fair comparisons with large language models (LLMs) under identical stage-specific observability. The Dispatch--Protocol Confidence Score (DPCS) explores contextual reliability through stage-dependent tiers derived from validation protocol recall and dispatch-conditioned accuracy. Across 82 protocols in the 2024 National Emergency Medical Services Information System (NEMSIS) dataset, accuracy increases from 20.72\% top-1 (38.34\% top-3) at dispatch to 59.31\% top-1 (79.82\% top-3) after provider impressions, with structured predictors outperforming zero-shot and few-shot LLMs at every stage. Controlled experiments demonstrate late-stage pooling gains over three-seed ensembles across seed replications, cross-year transfer, and timing-restricted vitals, while twelve-seed joint ensembling achieves comparable accuracy and adaptive gating improves log-likelihood. DPCS stratifies observed accuracy, although posterior confidence provides stronger error detection. These findings inform the design of progressive clinical decision support under evolving information availability.

- **Key innovations (my summary; not independent verification):**
  - Progressive Clinical Feature Learning (PCFL): protocol ranking over six cumulative workflow stages.
  - Stage-wise Ensembles for Temporal Pooling (STEP): cross-fitted log pooling + confidence-conditioned Temporal Feature Aggregation.
  - Staged-Evidence Prompting (SEP): identical stage-specific observability for LLMs.
  - Dispatch-Protocol Confidence Score (DPCS); NEMSIS 2024; 82 protocols; accuracy rises as information accumulates.

### 2. Stiefel-Projected 4D Tucker Fast-Weight Memory: Zero-SVD Cubic-Kernel Linear Attention, Exact Subspace Unlearning and O(1) Multi-Hop Retrieval

- **arXiv ID:** `2611.36196v1`
- **Published:** 2026-11-26T14:53:35Z  
- **Updated:** 2026-11-26T14:53:35Z  
- **Primary category:** `cs.LG`; categories: `cs.LG`
- **Authors:** Shubham Barmase, —, Prior Work: arXiv:2611.33983
- **Institution/company:** Independent Researcher
- **arXiv comment:** 10 pages, 6 figures, 3 tables. Prior work: arXiv:2611.33983. Code: https://github.com/shu195
- **arXiv link:** [https://arxiv.org/abs/2611.36196v1](https://arxiv.org/abs/2611.36196v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36196v1](https://arxiv.org/pdf/2611.36196v1)
- **Abstract (verbatim arXiv):**

> Linear-time sequence models and fast-weight associative memories (Linear Attention, RetNet, Mamba-2, Gated DeltaNet) compress sequence history into a fixed 2D matrix state to achieve O(1) per-token inference, but degree-1 dot-product kernels suffer distractor bleed-through and sharp capacity collapse once stored items exceed O(d) on correlated embeddings. We introduce Stiefel-Projected 4D Tucker Fast-Weight Memory, elevating the recurrent state to an asymmetric 4th-order Tucker core projected through orthonormal Stiefel frames. We prove two exact structural theorems: (1) ambient 4th-order outer-product updates map isomorphically into the latent core with zero SVD truncation, and (2) parallel dual-form training computes a degree-3 product kernel ((Q2 K2^T) * (Q3 K3^T) * (Q4 K4^T) * M) V1 without materializing the 4D core, matching O(1) recurrent inference to max_diff = 2.29e-6. Using three independent Stiefel key frames (r_k = 10 -> 1,000 effective key dims) with r_v = 64 (64,000 floats = 250 KiB, smaller than a 256x256 2D matrix), our Hadamard-Gram Dual-Ridge solver achieves 98.6% Recall@1 at N = 1,024 correlated needles (4x past D = 256) where 2D DeltaNet collapses to 0.0%. On real BAAI/bge-small-en-v1.5 Wikipedia embeddings (1,000 edges), a single 0.256 MB 4D core hits 99.8% Recall@1 vs 94.8% for a 2.3x larger 2D core; on 12k-edge HotpotQA (1,500 bridge questions), it reaches 82.6% Both-Gold@2 vs 29.6% for single-shot Vector RAG. Dropped into a 4-layer TinyStories Transformer, 4D Stiefel-Tucker Attention reaches 111.78 PPL (2.88M backbone) vs 116.76 PPL for 2D Linear Attention (3.16M) and 134.09 for Softmax (3.15M), while achieving 100.00% on over-saturated MQAR and bit-exact (||Mk|| = 0.0000) 1-step machine unlearning via orthogonal subspace erasure.

- **Key innovations (my summary; not independent verification):**
  - Stiefel-Projected 4D Tucker Fast-Weight Memory for higher-order associative recall.
  - 4th-order Tucker core + orthonormal Stiefel frames; zero-SVD updates.
  - Parallel dual-form training computes degree-3 product kernel without materializing 4D core.
  - O(1) recurrent inference; exact subspace unlearning; O(1) multi-hop retrieval claims; independent researcher.

### 3. Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability

- **arXiv ID:** `2611.34051v2`
- **Published:** 2026-11-25T09:30:49Z  
- **Updated:** 2026-11-26T06:48:22Z  
- **Primary category:** `cs.CL`; categories: `cs.CL`, `cs.LG`
- **Authors:** Xichong Zhang, Xixuan Hao, Zhichen Liu, Le Zhou, Zeyu Zhang, Boyu Chen, Mingfei Lu, Zehao Lin, Bo Tang, Yonggang Zhang, Linyun Liu, Feiyu Xiong, Jianlin Su, Zhiyu Li
- **Institution/company:** Not stated on arXiv
- **arXiv link:** [https://arxiv.org/abs/2611.34051v2](https://arxiv.org/abs/2611.34051v2)
- **PDF link:** [https://arxiv.org/pdf/2611.34051v2](https://arxiv.org/pdf/2611.34051v2)
- **Abstract (verbatim arXiv):**

> Linear attention offers an efficient solution for long-sequence modeling via linear complexity and fixed-size recurrent states. Gated DeltaNet-2 (GDN-2) introduces independent channel-wise control over erasure and writing, enhancing state-update expressiveness and in-context retrieval, yet it suffers from training failures during long-context training. We trace these failures to the asymmetry between reading and modification directions during erasure, which yields non-normal erase operators whose directional gains accumulate across tokens, triggering exponential state growth even without new writes. To resolve this, we propose Stable GDN-2, employing symmetric erasure to ensure non-expansive state propagation and decay-regulated residual writing to preserve writing flexibility. Theoretically, we establish an $O(\sqrt{T})$ upper bound on recurrent state growth while retaining chunkwise parallel computation. Experiments on ~1.6B parameter models show that Stable GDN-2 achieves stable training alongside improved long-context retrieval. Compared to GDN-2, it boosts the 128K average RULER score by 6.80 points in the recurrent setting and average accuracy across nine downstream tasks by 0.62 points in the hybrid setting.

- **Key innovations (my summary; not independent verification):**
  - Stable GDN-2 for recurrent state stability in Gated DeltaNet-2.
  - Diagnoses asymmetry between reading/modification directions during erasure → non-normal erase operators → exponential state growth.
  - Symmetric erasure ensures non-expansive state propagation.
  - Decay-regulated residual writing preserves writing flexibility.
  - O(√T) recurrent-state growth bound; chunkwise parallel computation retained.
  - ~1.6B models; 128K RULER +6.80 recurrent; nine-task hybrid accuracy +0.62.

### 4. State Space Attention: Learning Context-Dependent Memory Retention

- **arXiv ID:** `2611.33625v1`
- **Published:** 2026-11-25T01:56:07Z  
- **Updated:** 2026-11-25T01:56:07Z  
- **Primary category:** `cs.LG`; categories: `cs.LG`, `cs.CL`
- **Authors:** Ege Çakar, Cengiz Pehlevan
- **Institution/company:** Harvard University
- **arXiv comment:** 36 pages, 3 figures, 37 tables. Code: https://github.com/Ege-Cakar/State-Space-Attention
- **arXiv link:** [https://arxiv.org/abs/2611.33625v1](https://arxiv.org/abs/2611.33625v1)
- **PDF link:** [https://arxiv.org/pdf/2611.33625v1](https://arxiv.org/pdf/2611.33625v1)
- **Abstract (verbatim arXiv):**

> Standard attention's key-value cache grows linearly with context length. Bounding it raises the question of what a sequence model should retain for long-context reasoning. We argue this choice should be learned, and introduce State Space Attention (SSA), which learns to keep a bounded set of past representations and reads them with standard attention. A learned scorer rescores every chunk against newly arriving context and the rest of memory. A fixed-context Transformer is then the special case that always keeps the most recent tokens. We train the scorer and reader jointly, either moving gradually from a differentiable soft weighting of memories to hard retention, or with hard retention from the start. To produce signal for the scorer, we generate supervised samples during training, a technique we call recovery. We compare SSA with recurrent models, bounded-memory attention methods, and full-attention Transformers across retrieval, variable tracking, multi-hop reasoning, and language modeling. On our retrieval and reasoning benchmarks, SSA matches or comes within a few points of full attention on most tasks, far outperforms a Transformer with the same readable budget on every long-context retrieval task we evaluate, and matches or outperforms one with about 4 times that budget, while using constant inference memory. The largest remaining gap to full attention at small language model scale is on RULER. SSA makes a fixed number of tokens useful over a longer context, and since it reads memory with standard attention, we propose that it can be stacked with KV cache eviction methods. We also pretrain and post-train 400M-parameter models and measure how SSA's training and inference costs scale with context length and model size. Together, these experiments examine the capabilities and limitations of learned memory retention for long-context sequence modeling.

- **Key innovations (my summary; not independent verification):**
  - State Space Attention (SSA): learned memory retention + standard attention over bounded memory.
  - Scorer rescores chunks against new context; hard or soft retention; recovery training signal.
  - Constant inference memory vs linearly growing KV cache; fixed-context Transformer is special case.
  - Can stack with KV cache eviction; Harvard; author-reported benchmarks and 400M pretrain/post-train scaling.

### 5. One Token, Many Lessons: Sliding-Window Attention within Gated Delta Networks

- **arXiv ID:** `2611.33257v1`
- **Published:** 2026-11-24T17:34:05Z  
- **Updated:** 2026-11-24T17:34:05Z  
- **Primary category:** `cs.LG`; categories: `cs.LG`, `cs.AI`
- **Authors:** YuchenSong, Yangbin Chen
- **Institution/company:** Xi’an Jiaotong-Liverpool University
- **arXiv link:** [https://arxiv.org/abs/2611.33257v1](https://arxiv.org/abs/2611.33257v1)
- **PDF link:** [https://arxiv.org/pdf/2611.33257v1](https://arxiv.org/pdf/2611.33257v1)
- **Abstract (verbatim arXiv):**

> Linear attention compresses historical context into a fixed-size recurrent state, reducing the computational and memory costs of long-sequence modeling. From the perspective of test-time regression (TTR), the state matrix can be viewed as an online-learned regression model, where keys and values serve as inputs and targets respectively, and queries are used to read from the model. From this perspective, the effectiveness of state learning depends not only on the update rule but also on how the key-value learning pairs used for state updates are constructed. While existing work has largely focused on how the state is updated and organized, we investigate how the learning pairs used for state updates are constructed. To this end, we propose Sliding-Window Gated DeltaNet (SWGDN), which replaces short convolutions in Delta-Rule linear attention with sliding-window attention to perform content-dependent local aggregation of projected queries, keys, and values. Our experiments show that SWGDN makes the key-value pairs used in consecutive updates more similar in both GDN2 and KDA. In SWGDN, carrying information from the same token across updates can help the recurrent state reinforce a previously learned association. The local mixing strategy can be incorporated into any Delta-Rule-based linear attention architecture without changing its state update equations or chunkwise parallel algorithms. We apply this strategy to two Delta-Rule variants, GDN2 and KDA, and experimental results demonstrate that SWGDN outperforms the original Delta-Rule baseline across multiple benchmarks.

- **Key innovations (my summary; not independent verification):**
  - Sliding-Window Gated DeltaNet (SWGDN).
  - Views recurrent state as online-learned test-time regression model; key/value pairs + queries.
  - Investigates construction of key-value learning pairs, not only state update/organization.
  - Replaces short convolutions in Delta-Rule linear attention with sliding-window attention for content-dependent local aggregation.
  - No change to state-update equations or chunkwise parallel algorithms; works with GDN2/KDA.
  - Same token across updates reinforces associations; outperforms Delta-Rule baseline.

## Advertising

### 1. Budget, Readout or Reasoning? Where Small Reasoning Models Lose Value in Auction Bidding

- **arXiv ID:** `2611.34068v1`
- **Published:** 2026-11-25T09:40:08Z  
- **Updated:** 2026-11-25T09:40:08Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`, `cs.CL`, `econ.GN`
- **Authors:** Mahbod Khaleti, Seyed Reza Tavakoli, Baran Hoseini, Alireza Noori, Amir Amini, Koorosh Aslansefat, Marjan Alirezaie, Ali Habibnia
- **Institution/company:** Dataism Laboratory for Quantitative Finance; Independent researcher; Princeton University; Toronto Metropolitan University; University of Hull; Virginia Tech
- **arXiv comment:** 19 pages, 2 figures, 23 tables. Code and data: https://github.com/DataismLab/bid-reasoning
- **arXiv link:** [https://arxiv.org/abs/2611.34068v1](https://arxiv.org/abs/2611.34068v1)
- **PDF link:** [https://arxiv.org/pdf/2611.34068v1](https://arxiv.org/pdf/2611.34068v1)
- **Abstract (verbatim arXiv):**

> Ad platforms and marketplaces show bidders a bid landscape, the estimated chance of winning at each candidate bid, and increasingly let agents built on reasoning language models choose the bid. We give six open reasoning models of 4B to 14B parameters such landscapes, with win curves from eBay closing prices and from a simulated advertising market (AuctionNet), and score their bids on held-out auctions against an exact calculator. Because the agent is handed the estimates, the lost value can be split by cause. Two failures belong to the models. They pass over the best option even when the values written in their own trace already rank it first, and their wrong answers lean toward the highest bid on the menu. The lean is about the bid's size, not its place in the list, and it survives sampling. At 768 forced tokens on eBay, under pay-your-bid pricing, the wrong answers cost bidders 7-17% of the surplus the calculator's bids earn. Arithmetic errors are rare. Two further losses come from operator choices. A token cap cuts traces short: allowed to stop on their own within 4,096 tokens, five models recover 91-100% of the calculator's lead over a model that does no reasoning. Asking for the answer while the reasoning block is still open misreads it: closing the block first lifts the weakest model from 42% to 84% on eBay and from 24% to 81% on AuctionNet. Finally, an audit that flags bids disagreeing with the trace's own numbers, and overrides them with the calculator's bid, raises the share of the calculator's lead recovered at 768 forced tokens from 42-85% to 84-100% on eBay under nested cross-validation, and the same reader settings transfer from eBay to AuctionNet.

- **Key innovations (my summary; not independent verification):**
  - Studies small reasoning models bidding on ad auction landscapes; splits value loss by cause.
  - Finds models can pass over best option even when own trace ranks it first; wrong answers lean toward highest bid.
  - Token caps truncate reasoning; closing reasoning block before answer recovers performance.
  - Audit flags bids disagreeing with trace numbers and overrides with calculator; raises recovered calculator lead.

## CTR

### 1. DNA: Unlocking Depth Scaling in CTR Models **[OUTSIDE STRICT WINDOW]**

- **arXiv ID:** `2611.25659v1`
- **Published:** 2026-11-19T07:40:54Z  
- **Updated:** 2026-11-19T07:40:54Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, Hanmo Xu, Chaoqun Song, Hua Zong, Zongyuan Wu, Hongbin Zhou, Huimin Yi, Zhixuan Zhang, Dan Ou, Haihong Tang
- **Institution/company:** Alibaba Group
- **arXiv comment:** 10 pages, 5 figures
- **arXiv link:** [https://arxiv.org/abs/2611.25659v1](https://arxiv.org/abs/2611.25659v1)
- **PDF link:** [https://arxiv.org/pdf/2611.25659v1](https://arxiv.org/pdf/2611.25659v1)
- **Abstract (verbatim arXiv):**

> Long user behavior sequences are among the strongest signals for click-through rate (CTR) prediction. Cross-attention makes these sequences practical for industrial ranking by keeping compute linear in sequence length. Yet the gains from stacking cross-attention layers taper off: on Taobao search, growing a cross-attention stack from 16 to 28 layers adds only 0.02 percentage points (pt) of AUC. We argue that the key-value side is the bottleneck. Each layer projects the same behavior sequence into keys and values, so adding depth gives the model more reads of a fixed sequence. We propose DNA (Dual-stream Nexus Attention), which lets the sequence itself evolve with depth. At each layer, the request representation (the search query, user features and scene) first reads the sequence. Each behavior token then attends to the updated request representation and uses what it reads to update itself, so the next layer reads a sequence shaped by the current request. The update runs once per request, all candidates share the resulting sequence, and both the reads and the update keep linear complexity in sequence length. At comparable forward FLOPs, DNA improves AUC over cross-attention stacks by 0.08 to 0.26 pt and keeps improving in the depth range where those stacks level off. DNA-4 is deployed in Taobao search. In an online A/B test against the production model, it improves CTR by 0.8% and GMV by 0.5%.

- **Key innovations (my summary; not independent verification):**
  - DNA: Dual-stream Nexus Attention for CTR; unlocks depth scaling in CTR models.
  - Identifies key-value side as bottleneck; each layer re-projects same fixed behavior sequence.
  - Sequence itself evolves with depth: request reads sequence; each behavior token attends to updated request and updates itself.
  - Update once per request; all candidates share resulting sequence; linear complexity in sequence length for reads + update.
  - On Taobao search, 16→28 cross-attention layers +0.02pt AUC; DNA +0.08–0.26pt at comparable FLOPs; DNA-4 deployed.
  - Online A/B CTR +0.8%, GMV +0.5%; Alibaba; outside strict window.

### 2. X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction **[OUTSIDE STRICT WINDOW]**

- **arXiv ID:** `2611.24283v1`
- **Published:** 2026-11-18T11:58:37Z  
- **Updated:** 2026-11-18T11:58:37Z  
- **Primary category:** `cs.IR`; categories: `cs.IR`
- **Authors:** Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny
- **Institution/company:** Not stated on arXiv
- **arXiv comment:** Alexander Ploshkin, Nikita Stepanov and Alexey Pismenny contributed equally to this work
- **arXiv link:** [https://arxiv.org/abs/2611.24283v1](https://arxiv.org/abs/2611.24283v1)
- **PDF link:** [https://arxiv.org/pdf/2611.24283v1](https://arxiv.org/pdf/2611.24283v1)
- **Abstract (verbatim arXiv):**

> Accurate click-through rate (CTR) prediction depends on user representations that capture both persistent preferences and recent intent, yet processing extensive behavioral histories for every ranking request is costly under production compute and latency constraints. We present X-split ARGUS, a framework for ad ranking whose history compressor and online ranker are trained end to end. The compressor encodes past interactions into a compact set of tokens that are computed offline and reused across candidates, while the online ranker scores ads through cross-attention to these tokens and representations of recent events. Training combines an autoregressive loss for click feedback with distillation of candidate-specific click logits from a larger teacher that scores each candidate using the uncompressed history. The number of compressed history tokens and the length of recent history can be adjusted to fit serving compute and latency budgets. Offline evaluation shows a 0.81% relative reduction in normalized entropy (NE) compared with the production baseline. Deployment in a large-scale real-time bidding system increases online inference cost by 15% relative to the production baseline. An online A/B test against this baseline yields relative gains of 4.65% in a business metric reflecting the monetary value of conversions generated for advertisers and 2.96% in clicks.

- **Key innovations (my summary; not independent verification):**
  - X-split ARGUS learns reusable history tokens for efficient CTR prediction in ad ranking.
  - History compressor + online ranker trained end-to-end.
  - Offline reusable history tokens reduce per-request online compute; adjustable compressed-history length.
  - Autoregressive click loss + candidate-specific click-logit distillation from larger teacher.
  - Offline NE −0.81%; online +4.65% advertiser conversion value +2.96% clicks; online inference cost +15%.
  - Outside strict window; no in-window explicit CTR-prediction paper in query sweep.

## Games

### 1. Drafting for the Players: Player-Aware Values and Proposals for MOBA Draft Search

- **arXiv ID:** `2611.38325v1`
- **Published:** 2026-11-27T22:12:22Z  
- **Updated:** 2026-11-27T22:12:22Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`, `cs.LG`
- **Authors:** Max Segan, Ernest Pysher, Hod Lipson
- **Institution/company:** Columbia University; independent researcher
- **arXiv comment:** 21 pages: 11-page main paper and 10-page supplementary material
- **arXiv link:** [https://arxiv.org/abs/2611.38325v1](https://arxiv.org/abs/2611.38325v1)
- **PDF link:** [https://arxiv.org/pdf/2611.38325v1](https://arxiv.org/pdf/2611.38325v1)
- **Abstract (verbatim arXiv):**

> A draft model for a multiplayer online battle arena game is a learned value function that scores a draft by its chance of winning, and a search drafter picks heroes by optimizing it. On 84,658 ranked Heroes of the Storm games from a later, untouched patch, adding the ten players raises accuracy from 57.2% to 62.7%. We score drafters by the players' later real results on the heroes each drafter gives them. Search over a hero-only value shows no detected gain over one-step greedy drafting, and adding the players to the value alone loses 3.3 points to player-aware greedy, because the candidate heroes still come from population behavior. When both the value and the candidates know the players, our drafter beats player-aware greedy by 2.2 points and the players' own drafts by 2.8 on those later results. The gain lies in the learned player-aware prior: picking straight from it, with no search at play time, is not detectably behind the full drafter, while a flat prior over greedy's candidates loses 3.6 points. The drafter stays on well-covered compositions, with 1.3% of its teams below a support floor against 6.3% of human teams.

- **Key innovations (my summary; not independent verification):**
  - Player-aware MOBA drafting for Heroes of the Storm; learned value function + search.
  - Adds player identity/skill info to value and candidate generation.
  - Search prior + value both know players; floor support training reduces off-support risk.
  - 84,658 ranked games held-out patch; accuracy 57.2%→62.7% with players; +2.2 vs player-aware greedy; Columbia.

### 2. Searching Beyond the Data: Value-Function Exploitation and the Cost of Staying on Support in MOBA Drafting

- **arXiv ID:** `2611.38323v1`
- **Published:** 2026-11-27T22:08:09Z  
- **Updated:** 2026-11-27T22:08:09Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`, `cs.LG`
- **Authors:** Max Segan, Ernest Pysher, James Frankel, Hod Lipson
- **Institution/company:** Columbia University; independent researcher
- **arXiv comment:** 22 pages: 10-page main paper and 12-page supplementary material
- **arXiv link:** [https://arxiv.org/abs/2611.38323v1](https://arxiv.org/abs/2611.38323v1)
- **PDF link:** [https://arxiv.org/pdf/2611.38323v1](https://arxiv.org/pdf/2611.38323v1)
- **Abstract (verbatim arXiv):**

> Search over a learned value function can find the value function's mistakes in states the data barely cover. We measure this in drafting for Heroes of the Storm, using 1.94 million logged drafts. Monte Carlo tree search over a learned win-probability model does leave the data: 63% of its teams contain a three-hero combination that humans played together fewer than 25 times, against 5% of human teams. Yet on 260,539 later real games, the model is no more wrong on rare teams than on common ones; its main measured error is a winner's curse of about 1.4 points on the teams it likes most. In simulated worlds fit to the data, where every team's true value is known, the value function's errors cost the search 1.6 points, while blocking rare teams at play time costs 2.2 to 2.7. Training the search's prior under the same floor cuts the floor's cost from 2.6 points to 1.1 over eight training seeds. With prior and floor together, 99.7% of teams stay on support with no detected loss against the unconstrained policy. The pessimistic offline reinforcement learning methods we tested either lose strength or leave the data more than search does.

- **Key innovations (my summary; not independent verification):**
  - Value-function exploitation in MOBA drafting; MCTS can find value-function mistakes off support.
  - Measures support vs value error on 1.94M logged drafts + later real games.
  - Winner’s curse ~1.4 points on liked teams; support floor cost reduced by training prior under floor.
  - 99.7% teams on support with no detected loss; pessimistic offline RL not clearly better.

### 3. ADEPT: Expert-Guided Policy Learning for Visual Game Agents via Action-Focused Step-Level Supervision

- **arXiv ID:** `2611.37849v1`
- **Published:** 2026-11-27T18:10:08Z  
- **Updated:** 2026-11-27T18:10:08Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`
- **Authors:** Zhuotong Zhou 1 Qian Zeng 2 Zijun Liu 3 Wentao Liu 4
- **Institution/company:** Fudan University; Zhejiang University; Shanghai Tianyou Software Co., Ltd.; Shanghai Institute of Innovation; Anhui University; East China Normal University; University of Melbourne; Chabiyue (Shanghai) Information Technology Co., Ltd.; Zhejiang Century Huatong Group Co., Ltd.
- **arXiv link:** [https://arxiv.org/abs/2611.37849v1](https://arxiv.org/abs/2611.37849v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37849v1](https://arxiv.org/pdf/2611.37849v1)
- **Abstract (verbatim arXiv):**

> Training visual game agents that map multimodal observations directly to native keyboard-and-mouse actions is challenging: offline imitation suffers from costly data collection, diluted action supervision, and poor generalization to unseen states, whereas online reinforcement learning struggles with sparse terminal rewards over long horizons. We propose Apprentice, a three-stage framework that trains a unified visual game agent across diverse games, leveraging lightweight programmatic experts that read internal game states during training as both offline demonstrators and online step-level judges. First, programmatic experts synthesize verified gameplay trajectories at high success rates, which are annotated offline with step-level rationales and goals. Second, Action-Focused Supervised Fine-Tuning cold-starts the agent while counteracting supervision dilution from verbose rationales and repetitive waiting steps without extra inference latency. Third, Expert-Guided On-Policy Learning updates the agent over truncated rollouts via criticality-adaptive on-policy imitation and expert-rewarded policy optimization, providing dense step-level supervision to generalize to unseen states. Across 45 tasks from nine games, our trained agent outperforms the strongest VLM baseline by 39.7% in success rate, 38.6% in progress rate, and 40.0% in task coverage.

- **Key innovations (my summary; not independent verification):**
  - ADEPT / Apprentice: three-stage visual game agent training.
  - Programmatic experts synthesize verified trajectories + step-level rationales/goals.
  - Action-Focused SFT counters supervision dilution; Expert-Guided On-Policy Learning with criticality-adaptive imitation + expert reward.
  - 45 tasks across nine games; dense step supervision; company/university affiliations listed on arXiv page.

### 4. CoPlay: Learning When to Speak and What to Say as Game Companions

- **arXiv ID:** `2611.37162v1`
- **Published:** 2026-11-27T09:57:13Z  
- **Updated:** 2026-11-27T09:57:13Z  
- **Primary category:** `cs.AI`; categories: `cs.AI`
- **Authors:** Chenkai Pan, Xinglong Xu, Yuxia Zhu, Wenhui Ren, Jintao Chen, Asher Qin, Cheng Tan
- **Institution/company:** Peking University; Tencent; University of Chinese Academy of Sciences; Zhejiang University
- **arXiv comment:** 21 pages, 17 figures
- **arXiv link:** [https://arxiv.org/abs/2611.37162v1](https://arxiv.org/abs/2611.37162v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37162v1](https://arxiv.org/pdf/2611.37162v1)
- **Abstract (verbatim arXiv):**

> A game companion watches the player's screen and must decide both what to say and whether to speak at all. A warning about an incoming threat is useful only while the player can still act on it, and for most of a session silence is the right response. Question-driven video benchmarks score answers to questions that accompany a clip or a stream. They evaluate the answer rather than the decision to intervene, and a posed question marks when a reply is expected. We formulate game companionship as two complementary modes, reactive answering and proactive intervention, and build CoPlayBench: 818 first-person videos from nine games with 5,153 event-level annotations of speaking windows, success criteria and reference replies, plus a disjoint 1,635-video Train split. Evaluation covers grounded advice, situated support, response timeliness and intervention judgment in both modes. CoPlayer, trained with shared supervised fine-tuning and separate track-specific reinforcement learning, gives correct advice with fitting support on 34.3% of advice questions, against 14.5% for the best of eight frontier models. Its unprompted lines also land inside annotated speaking windows more often than a frequency-matched random speaker. GitHub link: https://github.com/openraiser/CoPlayer.

- **Key innovations (my summary; not independent verification):**
  - CoPlay formulates game companionship as reactive answering + proactive intervention.
  - CoPlayBench: 818 first-person videos from nine games, 5,153 event-level annotations, disjoint 1,635-video train split.
  - Shared SFT + track-specific RL; CoPlayer.
  - Reported 34.3% vs 14.5% best frontier on advice questions; unprompted lines inside speaking windows more often than random.

### 5. FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation

- **arXiv ID:** `2611.37049v1`
- **Published:** 2026-11-27T08:10:23Z  
- **Updated:** 2026-11-27T08:10:23Z  
- **Primary category:** `cs.CV`; categories: `cs.CV`, `cs.AI`
- **Authors:** Ziyuan Zhao, Yuxuan Wu, Gus Xia
- **Institution/company:** Mohamed bin Zayed University of Artificial Intelligence
- **arXiv comment:** 18 pages, 6 figures, 15 tables
- **arXiv link:** [https://arxiv.org/abs/2611.37049v1](https://arxiv.org/abs/2611.37049v1)
- **PDF link:** [https://arxiv.org/pdf/2611.37049v1](https://arxiv.org/pdf/2611.37049v1)
- **Abstract (verbatim arXiv):**

> Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these methods depend on deterministic logic programmed by humans or LLM agents, or on full-parameter joint fine-tuning, which limits the models' generalizability and flexibility. In this paper, we propose FANE, a hierarchical architecture that aligns a neural state engine with a pretrained video backbone so that the two levels complement each other: the engine provides the rules that the video lacks, and the video provides the geometry of the map that the engine lacks. With the backbone frozen, we train only one lightweight neural state engine and lightweight adaptation modules, achieving rule-consistent game simulation. To test our method, we release DoomState, a benchmark with exact ground truth on both videos and game states from engine simulation. Experiments show that our method maintains strong rule adherence, state accuracy and visual quality on both trained maps and unseen maps compared with other control architectures. Overall, our bi-directionally aligned neural engine architecture is rule-consistent and training-efficient, and it offers a new perspective on designing playable game world models.

- **Key innovations (my summary; not independent verification):**
  - FANE for rule-consistent video game simulation.
  - Function-aligned neural engine aligns learned dynamics with game rule functions.
  - Aims for simulation fidelity + rule consistency.
  - MBZUAI; author-reported; no full-text audit.

### 6. Linear Last-Iterate Convergence of Single-Call Scale-Invariant Regret Matching

- **arXiv ID:** `2611.36410v1`
- **Published:** 2026-11-26T17:14:29Z  
- **Updated:** 2026-11-26T17:14:29Z  
- **Primary category:** `cs.GT`; categories: `cs.GT`
- **Authors:** Boning Li, Longbo Huang
- **Institution/company:** Tsinghua University
- **arXiv comment:** 49 pages, 10 figures
- **arXiv link:** [https://arxiv.org/abs/2611.36410v1](https://arxiv.org/abs/2611.36410v1)
- **PDF link:** [https://arxiv.org/pdf/2611.36410v1](https://arxiv.org/pdf/2611.36410v1)
- **Abstract (verbatim arXiv):**

> Regret matching needs no step-size tuning and drives the counterfactual regret minimisation solvers behind superhuman poker agents. Decision-time solvers need the last iterate that agents play in practice to converge, whereas classical guarantees cover only the time-averaged strategy, whose use requires storing a second strategy copy while the last iterate can cycle. In self-play on a 2p0s matrix game, a scale-invariant modification restores an optimal parameter-free average-iterate convergence rate, yet its effective step size is the inverse regret-vector length. Because this trajectory-dependent quantity might not converge, fixed-step contraction arguments fail, while clipping makes updates nonsmooth and fixed points form a cone. Prior work proved a conditional last-iterate rate requiring two payoff evaluations per round, leaving open both how large the step size grows for a single-call learner under simultaneous or alternating schedules and a finite-round test for entering the convergence regime. Here, we analyse scale-invariant predictive regret matching plus with one payoff evaluation per round under both schedules, proving an explicit upper bound showing its regret norm saturates at a finite limit. We derive the exact local recursion on the equilibrium face and its closed-form convergence rate, finding sharp stability thresholds on the limiting step size of $1/\sqrt3$ and $2/3$ with a fastest contraction rate of $1/\sqrt2$. We also provide a single-round certificate applying whenever the algorithm lands strictly below its schedule's threshold from any initial regrets. Across 240 random games, our closed-form rates match empirical slopes, all 163 games with a rank-unique mixed equilibrium are certified below threshold, and alternating updates approach a factor-of-two speedup on larger games. These results give explicit parameter-free last-iterate rates at one evaluation per round.

- **Key innovations (my summary; not independent verification):**
  - Scale-invariant predictive regret matching+ with one payoff evaluation per round.
  - Last-iterate convergence, not just time-averaged strategy; linear last-iterate rate.
  - Simultaneous + alternating schedules; no storage of second strategy copy.
  - Finite regret-norm saturation; exact local recursion on equilibrium face; closed-form rate.
  - Sharp thresholds 1/√3 + 2/3; fastest contraction 1/√2; single-round certificate.
  - 240 random games; rates match empirical slopes; 163/163 rank-unique mixed equilibria certified; alternating ~2× speedup.

### 7. Field-Time Transformers: Universal Model Architecture for Imperfect-Information Games by Structured Attention

- **arXiv ID:** `2611.35759v1`
- **Published:** 2026-11-26T08:35:16Z  
- **Updated:** 2026-11-26T08:35:16Z  
- **Primary category:** `cs.LG`; categories: `cs.LG`, `cs.GT`
- **Authors:** Zhiyuan Fan, Gabriele Farina
- **Institution/company:** MIT
- **arXiv comment:** 25 pages, 5 figures, 6 tables
- **arXiv link:** [https://arxiv.org/abs/2611.35759v1](https://arxiv.org/abs/2611.35759v1)
- **PDF link:** [https://arxiv.org/pdf/2611.35759v1](https://arxiv.org/pdf/2611.35759v1)
- **Abstract (verbatim arXiv):**

> Self-play reinforcement learning in imperfect-information games is an active research area. While most of the recent progress focuses on the learning algorithm side, there is surprisingly little focus on the model architecture. Most agents rely on recurrent methods such as LSTM to encode the history information, which tends to compress the entire game into one state. However, this is different from how people play unfamiliar games in the real world: a useful reasoning strategy is to track the individual components of the game and analyze their self-interaction or cross-interaction over time. For example, a player can inspect the card colors or ranks in Hanabi independently rather than mixing everything. In this work, we propose the Field-Time Transformer (FTT) inspired by this thinking pattern. FTT takes the history of different components, or fields, as inputs, and alternately uses field attention among the fields at the same timestep and temporal attention along each field's history. As almost all games admit such a decomposable structure, this design provides a general architecture for imperfect-information games. FTT presents strong empirical performance on a variety of games. For cooperative games where an absolute score is available, we show that the FTT agent is more sample efficient compared to the previous LSTM baselines. It reaches the state-of-the-art scores of 24.78, 24.96, 24.95, and 24.86, with perfect rates of 84.75%, 97.12%, 95.84%, and 88.80% in two- to five-player Hanabi, respectively. In more competitive game environments, Dou Dizhu, Guan Dan, and Dark Chess, the FTT agents also achieve stronger performance compared to the released agents in a variety of games, including those with test-time improvement.

- **Key innovations (my summary; not independent verification):**
  - Field-Time Transformer (FTT) for imperfect-information games.
  - Alternating field attention among components at same timestep + temporal attention along each field's history.
  - Uses decomposable game structure; avoids compressing entire history into one recurrent state.
  - Hanabi, Dou Dizhu, Guan Dan, Dark Chess; stronger than released agents; Hanabi scores/perfect rates reported.

### 8. Computing Normal-Form Correlated Equilibria in Extensive-Form Games is in PPAD

- **arXiv ID:** `2611.34897v1`
- **Published:** 2026-11-25T18:48:36Z  
- **Updated:** 2026-11-25T18:48:36Z  
- **Primary category:** `cs.GT`; categories: `cs.GT`, `cs.CC`
- **Authors:** Vincent Cheval, Florian Horn, Soumyajit Paul, Mahsa Shirmohammadi
- **Institution/company:** CNRS; IRIF; University of Oxford
- **arXiv link:** [https://arxiv.org/abs/2611.34897v1](https://arxiv.org/abs/2611.34897v1)
- **PDF link:** [https://arxiv.org/pdf/2611.34897v1](https://arxiv.org/pdf/2611.34897v1)
- **Abstract (verbatim arXiv):**

> We study the computational complexity of finding any normal-form correlated equilibria (NFCE for short) in the succinct games of extensive-form with perfect recall, which is considered as a major open problem in algorithmic game theory. Our main results place this problem in PPAD for an arbitrary numbers of players. Our second result establishes PPAD-hardness of computing such an NFCE with support size of at most quadratic in the size of the game, even for two-player games. The posed restriction on the support size in PPAD-hardness construction is motivated by our PPAD algorithm, which constructs an NFCE with support size quadratic in the size of the input extensive-form game.

- **Key innovations (my summary; not independent verification):**
  - Computing any normal-form correlated equilibrium (NFCE) in extensive-form perfect-recall games is in PPAD.
  - Resolves major open problem for arbitrary number of players.
  - PPAD algorithm constructs NFCE with support size quadratic in game size.
  - PPAD-hardness even for two-player games when support size ≤ quadratic; CNRS/IRIF/Oxford.

## Honest limits

- arXiv API `summary` is used verbatim; **key innovations are my extraction**, not author-stated claims or independent reproduction.
- `Institution/company` is best-effort; arXiv API does not carry affiliations. Some recent papers have no affiliation in arXiv HTML; those are marked `Not stated on arXiv`. No affiliation is invented.
- Numeric results in abstracts are **author-reported**; no official repo, production deployment, full PDF body, or external benchmark is independently verified unless explicitly stated in the paper text quoted above.
- `websearch` was not needed; arXiv Export API was used directly. No `raw/` source was changed.

## Related wiki entries

- Prior sibling: [[synthesis/2026-11-30/arxiv-ai-search]] and [[synthesis/2026-11-29/arxiv-ai-search]].
- This page is `wiki/synthesis/2026-12-01/arxiv-ai-search.md`.
