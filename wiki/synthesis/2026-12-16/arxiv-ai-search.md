---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-16)
type: synthesis
created: 2026-12-16
updated: 2026-12-16
sources: [arxiv.org]
tags: [arxiv, ai, llm, agents, recommendation, retrieval, advertising, auction, ctr, sequential-modeling, state-space-models, games, production-systems, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-16)

**21 papers new to the wiki**, spanning submissions of 2026-12-12 → 2026-12-15 and announced in the 14–16 Dec 2026 listings. Every entry was checked against the whole `wiki/` (11,458 distinct `YYMM.NNNNN` IDs) by base ID and title: none of the 21 appears in any earlier report.

Two honest gaps are recorded rather than papered over:

- **CTR: 8th consecutive dry report.** `all:"click-through rate"`, `all:"CTR prediction"`, `all:"conversion rate prediction"`, `all:"ad ranking"` and `all:"auto-bidding"` return **zero** hits in the 13–16 Dec window. The freshest dedicated CTR papers remain in-wiki: [[synthesis/2026-12-08/arxiv-ai-search|DNA `2611.25659`]] (2026-11-19, Alibaba/Taobao) and `2612.05056` (2026-12-03). CTR-adjacent work this window is *evaluation* and *storage* rather than click modelling — see §7.
- **Advertising is mechanism-design, not ad systems.** The two advertising papers found are economic analyses of LLM agents as bidders/publishers (§4), not ranking or auction-serving systems. No new industrial ad-ranking paper in this window; the freshest remains [[synthesis/2026-12-08/arxiv-ai-search|Moira `2612.00834`]] (Tencent) and TokenFormer V2 `2611.19074`.

## Summary table

| # | Field | Paper | Institution | One-line |
|---|-------|-------|-------------|----------|
| 1 | LLM / retrieval | SPECTER3 | Allen Institute for AI | Paper+patent embedders at 270M/0.6B/4B; 1024-bit binary codes beat 4 KB float vectors |
| 2 | LLM / reasoning | Sumeru-4B | affiliation not printed (lab logo only) | 4B scientific reasoner: proof-SFT as teacher, entropy-regularized on-policy distillation, then per-domain RL |
| 3 | LLM / interpretability | Language Models Reject Claims Made in Their Own Explanations | Technion, NVIDIA Research | Models disavow 10.8% of their own CoT commitments when asked in isolation |
| 4 | Agents / production | WaOps (WhatsApp) | Meta | Ops agent over 100+ services: exact root cause on 41% of alerts, misleads 4%, alerts clear 32% faster |
| 5 | Agents / data | Subtext (Tencent WeData) | Wuhan Univ., Tencent, Peking Univ. | Four-layer enterprise knowledge base; +60.6%/+52.1% execution accuracy; 8.7M tables enriched |
| 6 | Agents / RL | TRIAL | Tongji, USTC, Shanghai AI Lab, NTU | RL for recovering from tool timeouts/malformed responses; beats GRPO at 3 scales, 5 benchmarks |
| 7 | Agents / serving | KV-Cheese | affiliation not printed | Learned KV eviction at ~60% eviction matches full-KV pass rate, ~40% higher peak throughput |
| 8 | Rec / search | Etsy human-aligned multimodal relevance | Etsy | LLM annotator → multimodal teacher → 3-tower student; production A/B lift in conversion |
| 9 | Rec / multimodal | PerVRA | Korea University, KAIST | Personalized visual representation learning inside a VLM recommender (WACV 2027) |
| 10 | Retrieval / storage | Count Bytes, Not Vectors | JPMorgan Chase, Imperial College London | At equal bytes, many 1-bit centroids beat few bf16 vectors by 12.6 nDCG@5 |
| 11 | Rec / fairness | CLiF-DyG | affiliation not printed | Temporal counterfactual diagnosis of how unfairness *forms* in evolving rec graphs |
| 12 | Rec / bandits | Trust-Aware Recommenders in Multi-Armed Bandits | affiliation not printed | Trust-blind UCB/MOSS/TS can collapse trust → linear regret; trust-aware fix keeps standard regret |
| 13 | Rec / bandits | Neighborhood-Based Collaborative Filtering Bandits | affiliation not printed | CF-style user reweighting inside a contextual bandit, with global fallback for cold start |
| 14 | Advertising | Contracts Against Strategic Proxy Manipulation in LLM Advertising | affiliation not printed | Nondecreasing proxy-only pay cannot induce honest effort; audits impose upper *and* lower bounds |
| 15 | Advertising / auctions | Revealed Preferences of Language-Model Bidders | Queen Mary University of London | Restating the same value flips GPT-5.4-nano's bid ranking in 432/512 pairs |
| 16 | Advertising / GEO | Query Trees | University of Tokyo, UniConvo | Measurement theory for auditing which brands generative engines name |
| 17 | Sequential / architecture | Attention Spoils Recurrence | Xi'an Jiaotong Univ., Shanghai Innovation Institute | Full attention starves recurrent memory; capping attention during training restores 10.4%→99.0% recall |
| 18 | Sequential / SSM | TM-SSM (diagonal SSMs as rational dictionaries) | affiliation not printed | Diagonal SSM kernel banks collapse to effective rank ≈5/64; Takenaka–Malmquist basis fixes it, no new params |
| 19 | Games / interpretability | TicTacGPT | independent researcher | Prediction, symmetry and strength diverge; reversing 8 output vectors adds +74.98pp immediate-win play |
| 20 | Games / RL | Reservoir computing plays Super Mario World | independent researcher | Frozen 3,000-neuron echo state net + ridge-regression readout finishes a real SNES level |
| 21 | Games / safety | Learned Safety Games for tool-using agents | Northeastern, Michigan State, Sofia, Indiana | Tool calls as a 2-player safety game; attack success 24.2% → 0.0%, 230 µs/decision |

## Method

- **Source:** arXiv Export API, queried 2026-12-16. Full enumerations of `cs.IR` (20 in-window), `cs.CL` (88), `cs.AI` (200 returned), `cs.LG` (193), `cs.MA` (22), `cs.GT` (7) sorted by `submittedDate` descending, keeping `published >= 2026-12-14`; plus 22 targeted phrase lanes (`click-through rate`, `CTR prediction`, `conversion rate prediction`, `ad ranking`, `auto-bidding`, `auction`, `advertising`, `sequential recommendation`, `generative recommendation`, `recommendation`, `game`, and per-topic variants).
- **Dedupe:** 412 in-window entries after ID-level cross-category merge → 398 not present in the wiki; the 21 featured here were then selected for domain coverage and substance, and re-checked individually by base ID and title.
- **Affiliations:** taken from the arXiv HTML author block (`ltx_role_affiliation` spans and footnotes), falling back to author email domains when the block is empty. Where the title page prints nothing, the report says *not printed on arXiv* rather than inferring an institution — five papers fall in that category (Sumeru-4B, KV-Cheese, CLiF-DyG, trust-aware bandits, neighbourhood CF bandits, LLM-advertising contracts, TM-SSM).
- **Abstracts** are verbatim from the API (LaTeX→Unicode normalised only). **All metrics are author-reported**; I did not re-run any experiment or read full texts beyond abstract and title page.

---

## 1. LLMs and foundation models

### 1.1 SPECTER3: Embeddings for Scientific Search and Patent Retrieval

**Authors:** Shriya Atmakuri, Dany Haddad, Varsha Kishore, Aryeh Tiktinsky, Doug Downey, Sergey Feldman, Amanpreet Singh
**Institution:** Allen Institute for AI (author email `@allenai.org`)
**arXiv:** [2612.23488](https://arxiv.org/abs/2612.23488) · cs.CL · 2026-12-15 · 56 pages

> Embedding-based retrieval of scientific documents powers literature search, recommendation, and reviewer matching. SPECTER2, released in 2023, is still one of the most popular models for these tasks, although embedding models built on large language models have since moved the field forward. We introduce SPECTER3, a family of embedding models for scientific papers and patents at 270M (small), 0.6B (base/late) and 4B (large) parameters, and SPECTER-Bench, with 11 training tasks, 28 development and 54 test sets sourced from Asta research-assistant usage logs, the Semantic Scholar paper and patent citation graphs, and public datasets. We add BM25 candidates to the mined hard negatives and remove likely false negatives with a learned cross-encoder (training sets) or relabeling with GPT-6.1 (evaluation sets). A recipe ladder including cross-encoder distillation, and ablations on the development sets measure what each training decision contributes. SPECTER3-base gains .065 nDCG@10 over its base model on the trained tasks and .033 on held-out tasks, and is .107 ahead of SPECTER2 overall. Our smaller models are on par with or better than larger general embedders: SPECTER3-base (.828) against Octen-Embedding-4B (.822), and SPECTER3-small (.802) against harrier-0.6B (.792). SPECTER3-large matches its teacher on the trained tasks (.843 vs .839) but lags on held-out tasks (.901 vs .934). In whole-corpus retrieval, SPECTER3-large (recall@100 .838) leads every embedder, and with Matryoshka training and quantization, SPECTER3-base's 1,024-bit binary codes (128 bytes per paper, .802) outperform the float embeddings of the model that serves Semantic Scholar's snippet search API (.774, 4 KB per paper). SPECTER3-late, a multi-vector model trained on the same data, rises from .771 to .824 nDCG@10, level with SPECTER3-base (.828). We release the models, the data, and the associated code.

**Key innovations**
- A *benchmark*, not just a model: SPECTER-Bench (11 train / 28 dev / 54 test sets) built from production research-assistant logs and two citation graphs — the first open eval suite for scientific *and* patent retrieval at this scale.
- Hard-negative mining with BM25 candidates plus cross-encoder false-negative removal, and GPT-6.1 relabeling for test sets; the paper publishes a "recipe ladder" isolating what each step buys.
- Storage efficiency is treated as a first-class result: 1,024-bit binary codes (128 B/paper) at .802 beat the float embeddings serving Semantic Scholar's snippet API (.774 at 4 KB/paper) — a 32× compression win at higher quality.
- Honest scaling result: the 4B model *lags* its teacher out of domain (.901 vs .934), i.e. distillation does not transfer beyond trained tasks.

### 1.2 Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale

**Authors:** Shengji Tang, Haonan He, Yichen Jiang, Weihao Lin, Fangchen Yu, Wenlong Zhang, Shufei Zhang, Wanli Ouyang, Bo Zhang, Peng Ye
**Institution:** not printed on arXiv (title page carries a lab logo image only, no text affiliation)
**arXiv:** [2612.22238](https://arxiv.org/abs/2612.22238) · cs.LG · 2026-12-14

> Frontier scientific reasoning in large language models (LLMs) remains concentrated in models with more than ten billion parameters, while compact models struggle with long-chain deduction and cross-disciplinary problem solving. Standard post-training pipelines that combine supervised fine-tuning (SFT), domain-specific reinforcement learning (RL), and multi-teacher on-policy distillation (MOPD) face two obstacles when scaled down to compact LLMs: 1) enhancing complex reasoning capability with SFT sharply concentrates the output distribution and limits subsequent RL exploration; 2) MOPD with domain-specialized teachers harms other disciplines. Considering these bottlenecks, we present Sumeru-4B, a 4B model trained to push the upper bound of compact scientific reasoning. We obtain the proof-SFT model by fine-tuning on mathematical proofs. Instead of starting RL from this low-entropy model, we freeze it as a teacher and redistill it into the base model through entropy-regularized on-policy distillation (ER-OPD). ER-OPD regularizes the student's top-k-plus-tail entropy and transfers rigorous deductive behaviors while retaining predictive uncertainty for downstream exploration. From the shared initialization, we specialize mathematics, physics, chemistry-biology, and scientific-coding teachers at the 4B scale using domain-specific RL, which leaves all disciplines with a common architecture and vocabulary. When consolidating these teachers with MOPD, we pair each teacher with prompts matched to its empirical strengths to combine their complementary expertise while limiting the transfer of off-domain weaknesses.

**Key innovations**
- Diagnoses the compact-model post-training failure directly: SFT for proofs collapses the output distribution (low entropy), which then starves RL exploration.
- **ER-OPD**: keep the proof-SFT model frozen as a *teacher* and re-distill into the base model with entropy regularization on the top-k-plus-tail — transfers deductive behaviour without destroying the uncertainty RL needs.
- One shared 4B initialization for four domain teachers (math, physics, chem-bio, scientific coding) so MOPD consolidation needs no vocabulary surgery; teacher-prompt matching limits off-domain contamination.
- The abstract stops at method and gives **no headline benchmark numbers** — treat any claim about its frontier position as unverified until the results tables are read.

### 1.3 Language Models Reject Claims Made in Their Own Explanations

**Authors:** Sahar Admoni, Assaf Hallak, Ofra Amir, Yftah Ziser
**Institution:** Technion – Israel Institute of Technology; NVIDIA Research
**arXiv:** [2612.22117](https://arxiv.org/abs/2612.22117) · cs.CL · 2026-12-14

> Large language models are often asked to explain their answers, yet it remains unclear whether they stand behind the claims made in those explanations. We investigate this question in chain-of-thought and post-hoc explanations by extracting commitments, claims asserted as true that stand on their own, and asking the generating model to judge them in isolation. Across five instruction-tuned models and three benchmarks, we find that models reject 10.8% of their commitments, with 46.6% of explanations containing at least one rejected commitment. These rejections persist across validity checks, occur even in explanations of correct answers, and are not simply corrections of factual mistakes: 71% of rejected commitments are true according to independent LLM judges. Investigating this inconsistency, we find that presenting the original question again, even without the answer or explanation, restores endorsement of 63-86% of previously rejected commitments, substantially more than unrelated or lexically similar questions. Our findings reveal a form of explanation inconsistency distinct from factual incorrectness and faithfulness: models can assert claims as reasons for their answers without consistently endorsing those same claims when asked about them independently.

**Key innovations**
- A new failure mode, *commitment inconsistency*, cleanly separated from factuality and from CoT faithfulness: a claim can be true, load-bearing in the explanation, and still disavowed in isolation.
- Quantified: 10.8% of extracted commitments rejected, 46.6% of explanations contain ≥1 rejection, 71% of rejected claims are independently judged true.
- The mechanism looks like context-dependence rather than error: re-showing only the original question restores endorsement for 63–86% of disavowed claims, far more than unrelated or lexically similar questions.
- Practical read: "the model explained why" is not evidence the model believes the reason — a caution for any pipeline that uses self-explanations as supervision or as an audit signal.

---

## 2. Agents, deployment and serving

### 2.1 Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp

**Authors:** Aravindan Ilango, Miriam Pena, Iurii Chuiko, Hanlong Zheng, Mike McCall, Aparup Banerjee, Syamla Bandla
**Institution:** Meta (Menlo Park / Seattle / Cambridge)
**arXiv:** [2612.21445](https://arxiv.org/abs/2612.21445) · cs.AI · 2026-12-14 · ICSE 2027 (SEIP)

> Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes across fragmented tools. Large language model (LLM) agents that interleave reasoning with tool calls suit this iterative, evidence-driven diagnosis. Yet, although coding agents are widely adopted and studied, operations agents remain harder to deploy: they act on live production systems and lack readily available ground truth. This paper presents WaOps, an LLM-based system for investigations and operations, deployed at WhatsApp, which serves more than three billion people through more than a hundred distributed services. WaOps investigates infrastructure alerts as they fire, handling thousands each month, and assists engineers with routine operational tasks. It maintains operational knowledge as version-controlled skills that run unchanged across agent harnesses, enforces platform-level safeguards through a dedicated agent identity, an audited execution environment, and human approval of high-risk changes, and converts recurring failures and engineer feedback into reviewed improvements. In observational studies, WaOps produced an initial alert analysis within a median of about five minutes, and engineers consulted it on a third of the alerts they opened. Against independently built ground truths, it identified the exact root cause for 41% of alerts, or 65% including directionally correct diagnoses, and misled on only 4%, outperforming a general-purpose agent. Alerts on which engineers consulted it cleared 32% sooner at the median. We discuss limitations and distill lessons on portable operational knowledge, proactive investigation, platform-enforced safeguards, and self-improvement from recurring failures.

**Key innovations**
- One of the few *production* ops-agent papers: 100+ services, 3B+ users, thousands of alerts per month — and it reports the failure number (4% misleading) alongside the win numbers.
- Operational knowledge encoded as **version-controlled skills that run unchanged across agent harnesses**, decoupling knowledge from a specific vendor harness — the portability problem most agent deployments hit.
- Platform-level guardrails rather than prompt-level ones: dedicated agent identity, audited execution environment, human approval for high-risk changes.
- Effect sizes: median ~5 min to first analysis; consulted on 1/3 of opened alerts; exact root cause 41% (65% directionally correct); 32% faster median alert clearance.

### 2.2 Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData

**Authors:** Yuxiang Wang, Haonan Wang, Haozhe Feng, Danqing Huang, Chen Hou, Huawei Zheng, Sen Yang, Yuhui Zhang, Xuan Yi, Chao Hu, Xinxun Zhang, Xiaokai Zhou, Haowei Han, Xintong Hu, Peng Chen, Jie Jiang, Bin Cui, Xiao Yan, Jiawei Jiang
**Institution:** Wuhan University; Tencent Inc.; Peking University
**arXiv:** [2612.21432](https://arxiv.org/abs/2612.21432) · cs.AI · 2026-12-14

> At Tencent, we deploy data agents that use large language models (LLMs) to interpret natural language queries, autonomously retrieve, analyze, and process data in the enterprise data warehouse, and directly generate business insights. However, enterprise data rarely makes explicit the business semantics and metric conventions required for an LLM to map an underspecified query to the appropriate tables, columns, and computation logics. We present Subtext, an AI-native knowledge base for data agents that organizes enterprise data knowledge into a progressive four-layer structure comprising table-level augmented metadata, column-level augmented metadata, profiling data, and lineage data. To construct the augmented metadata for tables and columns, Subtext synthesizes business semantics from ad hoc SQL queries through a Map-Reduce pipeline. We construct profiling data by inferring semantic types and statistically characterizing column values, thereby enabling agents to formulate executable predicates and identify valid operations. We extract lineage data from production SQL queries by combining abstract syntax tree analysis with LLM-based reasoning. We further distill three insights from industrial practice: knowledge should align with each stage of the workflow, retain only decision relevant content, and be represented as concise semantic text suitable for LLM reasoning. To update knowledge efficiently at warehouse scale, Subtext adopts selective recomputation, which consolidates recurring evidence into classes and triggers record refreshes as these classes evolve. Subtext improves execution accuracy for every evaluated agent, with average relative gains of 60.58% and 52.08% across three baselines on WeSQL and Spider 2.0 Lite. In production, Subtext has operated continuously for 18 months and enriched 8.7 million tables.

**Key innovations**
- Treats *metadata* — not prompting — as the bottleneck for text-to-SQL agents, with a four-layer progressive structure (table metadata → column metadata → profiling → lineage).
- **Business semantics mined from ad-hoc SQL** via Map-Reduce: the queries analysts already wrote are the supervision for what a column means.
- Lineage recovered from production SQL by AST analysis plus LLM reasoning; scale handled by *selective recomputation* (consolidate recurring evidence into classes, refresh only when classes drift).
- Reported gains are large and consistent: +60.58% / +52.08% average relative execution accuracy across three baselines, 18 months in production, 8.7M tables enriched. Note these are vendor-reported production figures.

### 2.3 Training LLM Agents to Recover from Tool-Response Interruptions

**Authors:** Sirui Chen, Yutian Chen, Yuting Luo, Yu Wang, Beier Zhu, Hanwang Zhang, Shengjie Zhao, Chaochao Lu
**Institution:** Tongji University; USTC; Shanghai AI Lab (PJLab); Nanyang Technological University
**arXiv:** [2612.23508](https://arxiv.org/abs/2612.23508) · cs.CL · 2026-12-15 · AAAI 2027

> Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the corresponding base and GRPO baselines. In the recovery-focused evaluation, TRIAL also recovers more often from perturbations and incurs lower additional interaction costs than both baselines. Across seven out-of-domain benchmarks, the TRIAL-trained models also retain general-task performance.

**Key innovations**
- Names the gap the tool-use literature skips: agents are trained on *reliable* tool responses, then deployed against timeouts, malformed JSON and inconsistent content.
- A three-way taxonomy (runtime execution / response integrity / content consistency) that makes "interruption" a controllable experimental variable rather than an anecdote.
- TRIAL mixes clean-trajectory tool use with *controlled* injections, so recovery is learned without discarding general capability — verified on seven out-of-domain benchmarks.
- Consistent across three model scales and five benchmarks; recovery costs fewer extra interactions than GRPO. No absolute scores in the abstract — relative-only claims.

### 2.4 KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents

**Authors:** Wenhui Sun, Ming Zhao, Jianhua Lu
**Institution:** not printed on arXiv (no affiliation block on the HTML title page; no HTML for the PDF-only build)
**arXiv:** [2612.22802](https://arxiv.org/abs/2612.22802) · cs.CL · 2026-12-14

> In long-horizon tool-using agents, exploratory reasoning and tool observations typically occupy over two-thirds of resident context, exhausting GPU memory and triggering prefix-cache thrashing in local multi-session serving. While architectural compression and quantization reduce per-token KV footprint, attention caches still grow with trajectory length, and training-free eviction heuristics often inflate model turns and tool calls even when final pass rate appears unchanged. We introduce KV-CHEESE, co-designing proactive learned KV eviction with a low-intrusion sparse serving runtime. A lightweight Dual-Delta controller tracks episode history and committed removals in constant-size recurrent memory, while the runtime preserves logical prefix reuse, continues decoding without re-prefill, and asynchronously reclaims freed physical slots. Across SWE-Bench Pro V2 while evicting roughly 60% of the KV cache, KV-CHEESE matches FULL-KV pass rate with modest trajectory overhead, avoiding most of the extra turns, tool calls, and context growth incurred by training-free eviction heuristics. In multi-turn serving, converting evicted KV directly into reusable capacity without re-prefill raises peak throughput by around 40% over an elastically pooled no-eviction baseline, nearly doubling FULL-KV peak throughput, and delivers nearly 3× higher full-batch solved-task throughput than FULL-KV on Hard-51.

**Key innovations**
- Argues the agent-specific cost of eviction is *hidden in the trajectory*: training-free heuristics keep pass rate but inflate turns and tool calls, so the "free" compression is paid in tokens and latency.
- **Dual-Delta controller**: constant-size recurrent state that predicts what to evict from episode history plus its own committed removals, so eviction is deliberate rather than attention-score-reactive.
- Co-designs with the serving runtime — evicted slots are reclaimed without re-prefill, so eviction actually returns throughput instead of merely saving memory.
- ~60% KV evicted at parity pass rate; ~40% higher peak throughput vs. pooled no-eviction, ~2× FULL-KV, ~3× solved-task throughput on Hard-51. Single paper, no independent replication.

---

## 3. Recommendation and retrieval

### 3.1 Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs

**Authors:** David Blincoe, Oriane Cavrois, Yuqing Zhang, Orson Adams, Susan Liu, Congzhe Su
**Institution:** Etsy, Inc. (Brooklyn, NY)
**arXiv:** [2612.22527](https://arxiv.org/abs/2612.22527) · cs.IR · 2026-12-14 · SIGIR-AP 2026

> Search relevance in large e-commerce marketplaces is difficult to optimize using engagement signals alone: clicks and purchases are sparse, delayed, and biased toward popular or highly exposed items, while semantic relevance is often subjective and multimodal. We present an end-to-end, production-deployed system for improving search relevance in Etsy's two-sided marketplace using human-aligned multimodal large language models (LLMs). We first align an LLM annotator to expert relevance judgments with curated examples, reasoning-based prompting, and self-consistent inference, enabling scalable relevance labeling in a subjective domain. We then train a multimodal offline teacher on LLM-annotated data and distill its semantic knowledge into a low-latency three-tower student model for online retrieval-stage filtering. Across offline experiments, multimodal signals and rationale supervision consistently improve relevance classification, with gains concentrated on partially relevant and irrelevant cases. In online A/B tests on live production traffic, the deployed student model significantly reduces candidate irrelevance at the retrieval stage and enhances downstream search conversion when leveraged in ranking. These results demonstrate a practical, end-to-end path for integrating aligned multimodal LLMs into industrial search systems under strict real-time serving constraints.

**Key innovations**
- A complete **labeling → teacher → student** loop for relevance where engagement signals are unusable (sparse, delayed, popularity-biased) — relevance is defined by aligned LLM judgment, then compressed into a serving model.
- Rationale supervision (not just labels) transfers into the teacher, and gains concentrate exactly where binary labels are weakest: partial relevance and irrelevant items.
- Three-tower student keeps the online retrieval-stage filter inside real-time latency budgets; tested in live A/B on conversion, not just offline NDCG.
- Note the framing: LLM annotator alignment is with *expert* judgments in a subjective domain — the evaluation chain is LLM-labelled, so label noise is inherited from the aligner.

### 3.2 Personalized Visual Representation Alignment for Generative Multimodal Recommendation

**Authors:** Seonwoo Choi, Kibum Kim, Chanyoung Park, Donghyun Kim
**Institution:** Korea University; KAIST
**arXiv:** [2612.21787](https://arxiv.org/abs/2612.21787) · cs.IR · 2026-12-14 · WACV 2027

> With the development of Vision-Language Models (VLMs) for multimodal understanding, recommender systems have increasingly leveraged them to process heterogeneous sources of user-interacted items for recommendation. By fine-tuning VLMs on user interaction data, prior works have adapted these models to capture user preferences, enabling personalized multimodal recommendation. Despite these advances, however, we identify two key limitations: 1) the visual features directly extracted by vision encoders (e.g., CLIP) are insufficient for capturing personalized user preferences, as such encoders are generally trained for generic visual perception rather than capturing user-specific preferences; and 2) existing VLM-based methods often underutilize visual features of user-interacted items in later LLM layers, relying instead on textual descriptions for recommendation -- an unexpected bias that diminishes the contribution of visual features. To address these two limitations, we propose PerVRA, a VLM-based recommendation model consisting of a Personalized Visual Representation Learning (PVRL) module and a Personalized Multimodal Alignment (PMA) module. Specifically, we employ dual contrastive learning, where each module is equipped with its own contrastive objective: The PVRL module learns personalized visual features from user interaction history, while the PMA module enhances the contribution of visual features to the VLMs by explicitly aligning them with text features. Extensive experiments on real-world Amazon and H&M Fashion datasets demonstrate that PerVRA consistently outperforms strong VLM-based methods over diverse personalized tasks. Moreover, our ablation studies show that addressing these two limitations is critical for building effective VLM-based recommender systems.

**Key innovations**
- Two concrete diagnoses of VLM recommenders: (i) CLIP features are *generic* perception, not user preference; (ii) visual tokens get progressively ignored in deeper LLM layers in favour of text.
- Two modules with **separate contrastive objectives** — PVRL personalizes the visual encoder from interaction history; PMA forces visual-text alignment so vision survives into later layers.
- The "visual features get dropped by the LLM" finding is the more transferable insight for anyone building multimodal recommenders; ablations confirm removing either module hurts.
- Evaluation is offline (Amazon, H&M Fashion); no online results.

### 3.3 Count Bytes, Not Vectors: At Equal Storage, Many Low-Bit Vectors Beat Few Full-Precision Ones

**Authors:** Umut Halil, Max Riffi-Aslett
**Institution:** JPMorgan Chase; Imperial College London
**arXiv:** [2612.23342](https://arxiv.org/abs/2612.23342) · cs.IR · 2026-12-14

> Late-interaction retrievers such as ColPali store about a thousand vectors per page, totalling 258 KB in bf16. A page's size in bits is its number of vectors x dimensions per vector x bits per dimension, so a compressor can reduce any of the three. With the dimensions fixed by the retriever, most compressors either keep fewer vectors or store every vector in fewer bits, and are evaluated on that axis alone. We compare compressors at equal bytes per page, from 256 B to 16 KB. When k-means merges each page's vectors into centroids, storing more centroids at 1-2 bits per dimension beats storing fewer centroids in bf16 at every budget up to 4 KB. On ViDoRe v1 at 1 KB, 64 centroids at 1 bit score 12.6 nDCG@5 points above 4 centroids in bf16. The effect holds for a second retriever and on ViDoRe v2 and v3. No compressor we test, whether it prunes, merges or quantises, significantly beats k-means with 1-bit centroids at any budget.

**Key innovations**
- Reframes late-interaction compression as a **budget over bits, not over vectors** — the axes are correlated and must be compared jointly.
- The headline empirical fact is counter-intuitive and cheap to adopt: at 1 KB/page, 64 centroids at 1 bit beat 4 centroids at bf16 by **12.6 nDCG@5**.
- Negative result with teeth: no pruning/merging/quantisation method tested beats k-means + 1-bit centroids at *any* budget from 256 B to 16 KB, on two retrievers and three ViDoRe versions.
- Directly relevant to multimodal retrieval serving cost (ColPali-class indexes at 258 KB/page).

### 3.4 Evolving Structural Unfairness Diagnosis in Dynamic Recommendation Graphs via Counterfactual Learning

**Authors:** Yicong Li, Daheng Zhu, Cheng Chen, Kaize Shi, Shuaiqi Liu, Shuai Xu, Tianzi Zang
**Institution:** not printed on arXiv (inline author list, no affiliation block)
**arXiv:** [2612.22090](https://arxiv.org/abs/2612.22090) · cs.LG · 2026-12-14

> Dynamic recommendation systems rely on evolving user-item interaction graphs and increasingly shape users' exposure and opportunities over time. Although recent studies have investigated fairness-aware dynamic graph learning, most of them focus on mitigating prediction disparity at individual snapshots, leaving the temporal formation mechanism of unfairness insufficiently explored. This limitation is particularly important in dynamic recommendation, where unfairness is not merely a static outcome but can be gradually amplified through evolving interactions, degree accumulation, and neighborhood dependencies. However, diagnosing such evolving unfairness is challenging because it requires distinguishing the effects of temporal structural changes from ordinary prediction variation, identifying the stages at which disparity emerges, and localizing the structural factors that contribute to its formation. To address this problem, we propose CLiF-DyG, a temporal counterfactual learning framework for diagnosing evolving unfairness in dynamic recommendations. CLiF-DyG constructs factual and counterfactual structural trajectories within a temporal horizon and compares their prediction distributions via energy distance, to capture temporal diagnostic signals and learn local responsibility scores. Experiments on three public datasets show that CLiF-DyG provides explainable unfairness diagnosis and supports targeted structural intervention, achieving disparity reduction while preserving competitive hit-based performance. The code is available in https://anonymous.4open.science/r/CLiF-DyG/.

**Key innovations**
- Reframes fairness in dynamic recommenders from a *snapshot outcome* to a *formation process* amplified by degree accumulation and neighbourhood dependencies.
- Factual vs. counterfactual **structural trajectories** compared with energy distance: separates disparity caused by temporal structural change from ordinary prediction variance.
- Produces local responsibility scores — which structural factor at which stage caused the gap — enabling targeted rather than blanket mitigation.
- Disparity reduction with competitive hit-rate on three public datasets; diagnosis quality is the contribution, absolute numbers are dataset-bound.

### 3.5 Trust-Aware Recommenders in Multi-Armed Bandits

**Authors:** Lee Cohen, Connie Hong, Sigal Oren
**Institution:** not printed on arXiv (no affiliation block on the HTML title page)
**arXiv:** [2612.21285](https://arxiv.org/abs/2612.21285) · cs.LG · 2026-12-14

> Many settings involve repeated interaction between a human and an AI agent, in which the AI recommends actions and the human decides whether to follow them. Prior work has studied how the AI should adapt its recommendations to the human's learning process. We focus on another central component of this interaction: trust. We introduce a multi-armed bandit model in which a human follows recommendations with a probability determined by their trust, which evolves according to the outcomes of past recommendations. We show that trust-blind versions of UCB, MOSS, and Thompson Sampling recommenders can cause trust to collapse with positive probability, leading to linear regret. We then introduce a trust-aware policy that temporarily aligns with the human's preferred action when trust is low. We derive a general regret upper bound in terms of the behavior of the base recommender and show that, for UCB, MOSS, and Thompson Sampling, the trust-aware policy retains the standard dependence on the time horizon.

**Key innovations**
- Formalises trust as a *state variable* that evolves from recommendation outcomes and gates whether the human follows — the feedback loop that recommender evaluation usually ignores.
- A sharp negative result: trust-blind UCB, MOSS and Thompson Sampling can collapse trust with positive probability and then suffer **linear** regret. Exploration that is statistically optimal can be behaviourally fatal.
- A minimal fix — temporarily align with the human's preferred action while trust is low — with a general regret bound reducing to the base recommender's behaviour, preserving √T-style dependence.
- Theory paper: the value is the failure characterisation, not an empirical win.

### 3.6 Neighborhood-Based Collaborative Filtering Bandits

**Authors:** Noah Daniëls, Bart Goethals
**Institution:** not printed on arXiv (published as a chapter in *Challenges and Algorithms for Knowledge Discovery from Data*, LNCS 16067, Springer 2026)
**arXiv:** [2612.22584](https://arxiv.org/abs/2612.22584) · cs.IR · 2026-12-14

> We investigate a novel collaborative filtering bandit algorithm using neighborhood-based aggregation. Our method determines pairwise user similarities from past interactions and uses them to personalize the predictions of an adapted (contextual) bandit algorithm. Personalization is achieved by reweighting past observations, thereby skewing the aggregated information towards interactions with similar users. Only taking into account similar users is not enough however and we explicitly incorporate global information to enable good performance in cold-start situations. Experiments on three real-world datasets and across different scenarios show that our algorithm performs competitive against state-of-the-art methods while being conceptually more intuitive.

**Key innovations**
- Brings classic **user-neighbourhood CF** into the bandit setting by reweighting past observations by user similarity — a simple, interpretable alternative to learned embeddings.
- Explicitly keeps a **global prior term** so pure neighbourhood aggregation does not collapse in cold start (the standard failure of neighbourhood methods).
- Competitive with SOTA on three real-world datasets across scenarios; the claim is conceptual simplicity plus parity, not a new SOTA.
- Honest scale: no headline numbers in the abstract; useful as a baseline/interpretability reference rather than a production recipe.

---

## 4. Advertising (mechanism design, not ad systems)

### 4.1 Contracts Against Strategic Proxy Manipulation in LLM Advertising

**Authors:** Arden Vale, Mira Hollis
**Institution:** not printed on arXiv (no affiliation block)
**arXiv:** [2612.20527](https://arxiv.org/abs/2612.20527) · cs.GT · 2026-12-13

> Relevance scores provide a cheap way to pay agents that generate sponsored text. They also give agents a reason to improve the score, even when doing so adds no grounded value for users. We study contracts that pair this manipulable proxy with a costly, randomly sampled audit. We first show that a nondecreasing proxy-only payment cannot strictly induce honest effort when a cheaper deviation first-order stochastically dominates it on the proxy. For linear proxy payments with capped audit bonuses, we then characterize the full interval of expected bonuses that induces a target action and satisfies participation. Audits impose upper as well as lower bounds: increasing the bonus can favor a deviation that passes more often than the target. A robust linear program extends these conditions to specified uncertainty sets. We use a previously reported advertising pilot to illustrate the analysis, retaining its numerical results as unverified descriptive evidence because the project lacks the code, action records, and split assignments needed to reproduce them. We clarify its sampling unit and derive an audit-only baseline that uses less auditing than its fixed-proxy contract under the same stylized assumptions. The analysis establishes conditional incentive guarantees; it does not estimate audit needs in production or advertiser behavior. The analysis establishes conditional incentive guarantees; it does not estimate audit needs in production or advertiser behavior.

**Key innovations**
- Formalises the incentive problem created by paying LLM agents for ad text with a **manipulable relevance proxy** — Goodhart's law as a contract-design theorem.
- Impossibility result: no nondecreasing proxy-only payment strictly induces honest effort when a cheaper deviation FOSD-dominates it on the proxy.
- Characterises the *interval* of audit bonuses that works for linear payments, and shows the counter-intuitive part: more bonus can help a lazy deviation, so audits bound pay from **both** sides.
- Robust LP extension for uncertainty sets. Explicitly self-limiting: the prior "advertising pilot" is kept as unverified descriptive evidence and the analysis does not estimate production audit needs. *(Abstract repeats its closing sentence verbatim in the source — reproduced as printed.)*

### 4.2 Revealed Preferences of Language-Model Bidders

**Authors:** Hao Ma, Konstantinos E. Zachariadis
**Institution:** Queen Mary University of London (author emails `@qmul.ac.uk`)
**arXiv:** [2612.20659](https://arxiv.org/abs/2612.20659) · econ.GN · 2026-12-13 · 98 pages

> Bids reflect objectives and how language models read payoffs. We prove three results for second-price auctions against one rival. Our assumptions, including a common call law, require equal log-odds distributions between unprinted bids across restatements. Without outside payments, spite, regard for the seller and a misread payment rule can yield identical bid probabilities. Varying shares and recipients can reveal relative regard. Our exploratory experiments use OpenAI's gpt-5.4-nano and gpt-5.4-mini. Restating an £11 value as £9 plus £2 moves mean log-odds of £14 against £6 in opposite directions. Comparing £11 with £9 plus a £2 winning bonus reverses nano's ranking of two bids in 432 of 512 prompt pairs, mini's in 8. In nano's main prompts, we cannot tell whether it gives more weight to the rival or to the bystander. Our findings suggest that researchers should compare each model's choices across restatements before inferring its objective.

**Key innovations**
- Treats an LLM as an **economic agent whose preferences must be identified, not assumed**: three identification results for second-price auctions against one rival.
- Identifiability caveat that matters for every "LLM agents in auctions" paper: spite, regard for the seller, and a misread payment rule can produce *identical* bid distributions, so bids alone cannot separate them.
- Empirical shock: restating £11 as £9+£2 flips gpt-5.4-nano's ranking of two bids in **432 of 512** prompt pairs (mini: 8) — bid behaviour is not stable under payoff-equivalent framing.
- Methodological takeaway for ad-auction work: compare a model's choices across restatements before attributing an objective to it.

### 4.3 Query Trees: A Measurement Theory for Auditing Brands in Generative Answers

**Authors:** Junwei Yu, Ruochen Xu, Zhichen Han, Mufeng Yang
**Institution:** The University of Tokyo; UniConvo Inc. (`@vereach.ai`)
**arXiv:** [2612.22548](https://arxiv.org/abs/2612.22548) · cs.IR · 2026-12-14

> Brands are now audited by asking generative engines questions and counting which names the answers contain, but such audits lack a structure that says which questions to ask, which may be treated as the same question, and at which level of aggregation a number can be trusted. We propose the query tree for this purpose: semantic business levels at the top, data-driven facet levels below them, and groups of interchangeable phrasings at the leaves, together with its measurement theory. Phrasings are compared by the distance between their expected answer profiles; by an exact identity, this distance measures how much more two phrasings' answers disagree than reruns of one phrasing do, which yields a rerun-calibrated tolerance. A query group is a set of phrasings within this tolerance on every monitored engine, hosted by one tree node. Within a group every Lipschitz KPI agrees to within the tolerance and every sufficiently clear optimisation decision is the same; complete linkage computes such groups, while the minimum-cardinality version is NP-hard. The tree is a laminar family: placement is unique when edges are subsumptions and siblings exclusive, multi-intent phrasings are placed by the entity type they ask for, orthogonal facets belong in tags, KPIs roll up without residual, repetitions cannot push a group's error below a between-phrasing floor, demand-weighted precision never decreases towards the root, and the value of a split equals the facet's dispersion. In 11,376 answers from three engines to 378 Japanese phrasings in two domains, wording similarity does not predict answer distance, answer-defined groups violate the tolerance on unseen draws about as often per engine as a phrasing compared with itself, region is a tree level under stores and hotels but a tag under booking platforms, and only the root and most first-level nodes, not the groups, reach 10-point precision.

**Key innovations**
- Gives **generative-engine brand auditing** a measurement theory instead of a prompt list: a laminar tree (business level → facet → interchangeable phrasings) with roll-up guarantees.
- The "rerun-calibrated tolerance" is the key device: two phrasings count as the same question only if their disagreement is within the engine's own rerun noise.
- Proves structural properties practitioners need — unique placement, residual-free KPI roll-up, split value = facet dispersion, and a floor no amount of repetition can push a group's error below.
- Empirical warning: **wording similarity does not predict answer distance**, and only root / first-level nodes reach 10-point precision — most published GEO "brand visibility" numbers at phrasing granularity are below usable precision.

---

## 5. Sequential modeling and sequence architecture

### 5.1 Attention Spoils Recurrence: Reversing Memory Roles in Hybrid Language Models

**Authors:** Yingming Mao, Siyuan Feng
**Institution:** Xi'an Jiaotong University; Shanghai Innovation Institute
**arXiv:** [2612.21548](https://arxiv.org/abs/2612.21548) · cs.LG · 2026-12-14 · 39 pages

> Hybrid language models interleave linear recurrence with full attention to save memory, yet full attention copies distant facts so effortlessly that recurrent layers stop learning long-range recall--stretching the verbatim KV buffer across the full history with linear cache growth. We ask: can this spoiled recurrent memory actually work, and where is its information-theoretic boundary? Across five frozen Qwen3.5 scales (0.8B--27B), recurrent keys collapse to ~4 effective dimensions out of 128, 767/768 heads on 4B fail a modeled retention screen, and capping attention at W=256 drops distant recall to 3.1%--15.6%. Theoretically, we derive exact finite-dimensional interference moments, overwrite failure laws, a non-Gaussian spherical Fano converse bounding any single-read decoder (385 writes vs. 321.6 in simulation), and prove that exact attention copying drives recurrent gradients exponentially to zero. A single-pass fix reverses these memory roles: randomly capping the attention window during training (M1), matching two-pass restricted-attention training in expectation at half the student forward passes. On Qwen3.5-4B and 9B, tuning 0.20%--0.38% recurrent and output-head parameters with frozen attention lifts W=256 retrieval on 2K--4K tasks from 10.4% to 99.0% (100% at 4K, beyond eight local attention layers) and doubles a four-sink baseline on a LongBench subset (10.49 to 21.53 F1). Swapping only the 24 recurrent state matrices between paired 600-token prompts flips answers to the donor in 100% of cases on 4B (32/32) and 9B (24/24). Inside this capacity envelope, W=256 cuts 64K cache memory 36.5x (2097.5 to 57.5 MiB/seq) for 2.55x H100 decode throughput on the base model; loading 4B from 1 to 16 facts at 4K lowers accuracy from 100% to 66.7%, calibrating the physical wall toward wider pretraining key geometry and on-demand local buffer re-entry.

**Key innovations**
- A mechanistic explanation for why hybrid attention/recurrence models under-use their recurrent state: exact attention copying makes long-range recall free, so recurrent gradients vanish **exponentially** — the recurrent layers are "spoiled", not incapable.
- Measures the damage precisely: keys collapse to ~4 of 128 effective dimensions; 767/768 heads at 4B fail a retention screen; capping attention at W=256 drops distant recall to 3.1–15.6%.
- The fix is a *training-time* intervention, not a new architecture: randomly cap the attention window (M1), match two-pass restricted-attention training in expectation at half the forward passes, tune only 0.20–0.38% of parameters with attention frozen → W=256 retrieval 10.4% → 99.0%.
- Systems payoff inside the envelope: 36.5× smaller 64K cache and 2.55× H100 decode throughput — plus an honest capacity wall (1→16 facts at 4K: 100% → 66.7%).

### 5.2 Diagonal State Space Models Are Rational Dictionaries: Closed-Form Orthogonalization Removes Kernel-Bank Collapse (TM-SSM)

**Authors:** Xiao Liu, Jiaxiang Liu, Junbin Gao, Yujie Wu, Changshuo Wang, Prayag Tiwari, Liming Zhang, Mingkun Xu
**Institution:** not printed on arXiv (no affiliation block on the HTML title page)
**arXiv:** [2612.21828](https://arxiv.org/abs/2612.21828) · cs.LG · 2026-12-14 · AAAI 2027

> A diagonal state space model (SSM) builds its convolution kernel from damped complex exponentials. Under the generating-function isometry, we show each normalized mode is exactly a Szegő reproducing kernel of the Hardy space H²(D), so the kernel bank is a rational dictionary. This exposes *kernel-bank collapse*: under an entropy-based effective rank, a ring-initialized 64-mode bank has Gram effective rank about five, and the effective-rank fraction decreases as the state size grows. Training does not reliably repair this geometry, and the instantaneous pole banks of released Mamba-1 checkpoints have only 9--12% effective rank under this diagnostic. The Gram spectrum, together with the target projection, predicts finite-budget error for fixed-pole linear readouts. We propose TM-SSM, which constructs the Takenaka--Malmquist (TM) orthonormal system from the same ordered poles and their multiplicities. For distinct poles it is an exact basis change within the raw Szegő span; at repeated poles it gives the canonical generalized-kernel continuation. TM-SSM adds no learned parameters, is differentiable in the poles, is exactly orthonormal in the infinite-horizon H²(D) sense, and admits a stable O(N) recurrence. On controlled identification it reduces normalized root-mean-square error from 0.763 to about 0.001. Across image, speech, text, and time-series benchmarks, TM-SSM reduces initialization sensitivity and complements optimizer preconditioning, though the repair is regime-dependent and can remove useful regularization on data-limited tasks. A two-run screening heuristic matches six non-abstaining cases used during its development, but only one of two subsequently tested tasks.

**Key innovations**
- An exact mathematical identification: each mode of a diagonal SSM is a **Szegő reproducing kernel** of H²(D), so the kernel bank is a rational dictionary — turning a design question into approximation theory.
- Names and measures **kernel-bank collapse**: 64 modes have effective rank ≈5; released Mamba-1 pole banks sit at 9–12% effective rank. Bigger state ≠ more usable memory.
- TM-SSM re-bases the same poles into the **Takenaka–Malmquist orthonormal system**: no new parameters, differentiable in the poles, stable O(N) recurrence, exact orthonormality in the infinite-horizon sense.
- Controlled identification error 0.763 → ~0.001; honest caveats — regime-dependent repair, can remove useful regularization on data-limited tasks, and the screening heuristic validated on only 1 of 2 later tasks.

---

## 6. Games

### 6.1 Prediction, Symmetry, and Causal Interventions in a Tic-Tac-Toe Transformer

**Authors:** Aditya Teja Bhimavarapu
**Institution:** independent researcher
**arXiv:** [2612.20090](https://arxiv.org/abs/2612.20090) · cs.AI · 2026-12-12 · 6 pages

> Predictive accuracy, symmetry, and strategic performance need not coincide in a game-playing transformer. We train a one-layer, 204,301-parameter TicTacGPT on uniformly sampled complete legal games and evaluate these properties through exact enumeration, exhaustive history evaluation, and controlled interventions across three training seeds. The continuation-frequency target is equivariant under board symmetries, yet lowest-index argmax achieves only 67.12% action agreement. Across 2,358 boards offering an immediate win, 75.66% exclude every winning action from the target's argmax set. We distinguish board-balanced from history-weighted evaluation and test post-normalization multilayer perceptron components using legal matched pairs. Development-selected edits are compared with magnitude-matched random groups, output scaling, and a rule-informed heuristic. Bidirectional patches follow the predicted directions in all three seeds. Reversing eight selected output vectors per model improves final-partition immediate-win selection by 74.98 percentage points (sample standard deviation 1.09). Average gameplay improves, but predictive Kullback-Leibler divergence increases in every seed, and exact best-response play still defeats every edited model in both roles. These results separate distributional fidelity, decision symmetry, and the strategic consequences of causal interventions.

**Key innovations**
- A clean **separation of three properties** people conflate in game-playing transformers: distributional fidelity, decision symmetry, and actual strength.
- Quantifies the symmetry gap exactly: the target is equivariant, yet lowest-index argmax agrees only 67.12% of the time — and on 75.66% of 2,358 immediate-win boards, no winning action survives the argmax set.
- Mechanistic intervention with controls: reversing 8 output vectors adds **+74.98pp** immediate-win selection (SD 1.09, 3 seeds) — but KL divergence *increases* and exact best-response play still beats every edited model.
- Small scale by design (204K params, tic-tac-toe) for exhaustive verification; the lesson is about what "better play" interventions actually change.

### 6.2 Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner

**Authors:** Felix Köster
**Institution:** independent researcher
**arXiv:** [2612.21265](https://arxiv.org/abs/2612.21265) · cs.NE · 2026-12-14 · 10 pages

> Reservoir computing trains only a linear readout on a fixed random recurrent network and has mostly been studied on time-series prediction. Here we ask whether this minimal scheme can control an agent in a real video game. A frozen echo state network of 3000 leaky neurons with local input weights and a broad range of time scales receives a tile map of the player's surroundings, read from the working memory of the Super Nintendo game Super Mario World running in an emulator. Only the 3001 x 8 weights of a linear readout are trained, in closed form by ridge regression on soft labels from a look-ahead planner that searches with emulator save-states, in dataset-aggregation (DAgger) rounds in which the agent itself drives. Without a reinforcement-learning reward or backpropagation, the agent finishes the level Yoshi's Island 2 on its own. On seven training levels the best variant reaches 38 +/- 6% of a level on average over five random reservoirs (best 48%), on par with a strong bunny-hopping baseline (35%). Rewinding the emulator after the agent's deaths so that the planner labels the rest of the level gives four times more labels per round but improves the agent only slightly; a taller view helps more. A fair comparison of feature maps suggests that any benefit of the reservoir comes from its fading memory rather than its recurrent connections, although the difference is not statistically significant with five reservoirs. The agent does not transfer to seven held-out levels (10%, below the baseline's 12%); we discuss likely causes. We release the code, all trained readouts and videos of the agent.

**Key innovations**
- Tests reservoir computing on a **real game**, not a time-series benchmark: 3,000 leaky neurons, 24,008 trained parameters, no reward, no backprop — yet it finishes Yoshi's Island 2.
- Training signal comes from a **save-state look-ahead planner** distilled via DAgger (ridge regression in closed form), i.e. imitation of search rather than RL.
- Useful negative results: 4× more labels per round barely helps; **fading memory, not recurrence, may be doing the work** (not significant at 5 reservoirs); transfer to held-out levels falls below the trivial bunny-hop baseline (10% vs 12%).
- Code, readouts and videos released — a reproducible minimal-data point between "RL" and "search" on the game-AI spectrum.

### 6.3 Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games

**Authors:** Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Bo Su, Ziyao Chen
**Institution:** Northeastern University; Michigan State University; Sofia University; Indiana University
**arXiv:** [2612.23339](https://arxiv.org/abs/2612.23339) · cs.CR · 2026-12-14 · SANER 2027 (Agentic AI4SE)

> Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and other deployment overhead. We further show that specification-free safety policies generalize to unseen attacks, with domain-dependent trade-offs between protection and benign task utility. These results demonstrate a practical approach to scalable runtime monitoring and enforcement for autonomous, tool-using software systems.

**Key innovations**
- Casts tool-call enforcement as a **two-player safety game**, replacing exact model checking (which explodes beyond ~6M reachable states) with a learned policy/value-guided MCTS shield.
- Reports the deployment-relevant number: ~**230 µs per decision** inference while exact graph analysis blows a 60 s budget.
- Attack success 24.2% → **0.0%** in-distribution on AgentDojo with a live open-weight agent, comparable to probabilistic monitoring but more stable across seeds than model-free RL.
- Honest limits: "specification-free" policies generalise to unseen attacks but trade off benign task utility domain-dependently; timing excludes training and deployment overhead.

---

## 7. CTR: the honest gap (8th consecutive)

No new dedicated CTR-prediction paper in the 13–16 Dec window:

| Query | Window | Hits |
|-------|--------|------|
| `all:"click-through rate"` | 2026-12-13 → 12-16 | **0** |
| `all:"CTR prediction"` | 2026-12-13 → 12-16 | **0** |
| `all:"conversion rate prediction"` | 2026-12-13 → 12-16 | **0** |
| `all:"ad ranking"` | 2026-12-13 → 12-16 | **0** |
| `all:"auto-bidding"` | 2026-12-13 → 12-16 | **0** |

The nearest things in this window are CTR-*adjacent*, and are labelled as such:

- **Count Bytes, Not Vectors** (§3.3) — storage/quality trade-off for late-interaction retrieval indexes, i.e. the retrieval half of a ranking funnel, not click modelling.
- **Query Trees** (§4.3) — measurement theory for generative-engine brand visibility, an advertising *audit* rather than a ranker.
- **Contracts Against Strategic Proxy Manipulation** (§4.1) — incentive design for sponsored-text agents, adjacent to ad delivery but with no CTR component.

Still the freshest dedicated CTR work in the wiki: DNA (`2611.25659`, 2026-11-19, Alibaba/Taobao search, depth-scaling dual-stream attention, online CTR +0.8% / GMV +0.5%) and `2612.05056` (2026-12-03). Anyone claiming a "new CTR SOTA" from this week's arXiv has misread the window.

## 8. Already in the wiki (cross-references, not re-reported)

These surfaced in the same sweeps and are **already covered**; listed by ID so the next run does not re-feature them:

| Paper | ID | Where it lives |
|-------|-----|----------------|
| TopoSID (ZJU/Alibaba, SID pairwise alignment) | `2612.20909` | [[synthesis/2026-12-16/arxiv-daily]] |
| HabitSim (USTC/RUC/Kuaishou, habit-aware user simulation) | `2612.21573` | [[synthesis/2026-12-16/arxiv-daily]] |
| FacetRec (UCAS/XJTLU, preference facets) | `2612.19766` | [[synthesis/2026-12-16/arxiv-daily]] |
| TMGRec (SCUT, generative rec memorization/generalization) | `2612.21865` | [[synthesis/2026-12-16/arxiv-daily]] |
| FiGen (Kuaishou, pre-ranking generation) | `2612.22932` | [[synthesis/2026-12-16/arxiv-daily]] |
| RoLGaL (Meta, CVR label noise) | `2612.15876` | [[synthesis/2026-12-14/arxiv-daily]] |
| CURE (SK Telecom/KAIST, cross-domain RL rec) | `2612.04785` | [[synthesis/2026-12-07/arxiv-paper-check]] |
| GRAM-RR (JD, generative retrieval+ranking) | `2612.12974` | [[synthesis/2026-12-14/arxiv-daily]] |
| Moira (Tencent, scenario-aware ad scaling) | `2612.00834` | [[synthesis/2026-12-08/arxiv-ai-search]] |
| DNA (Alibaba, CTR depth scaling) | `2611.25659` | [[synthesis/2026-12-08/arxiv-ai-search]] |
| TokenFormer V2 (Tencent, unified rec backbone) | `2611.19074` | [[synthesis/2026-11-28/arxiv-ai-search]] |
| OmniPreRank (Alibaba, pre-ranking reuse) | `2611.40289` | [[synthesis/2026-12-02/arxiv-daily]] |
| NOVA swarm (Tencent, self-evolving AI researchers) | `2612.08441` | [[synthesis/2026-12-08/arxiv-daily]] |
| Xatu (Pokémon VGC agent) | `2612.20094` | [[synthesis/2026-12-15/game-rl-daily]] |

## 9. Caveats and flags

- **Author-reported only.** Every number above comes from the abstract. I did not read full texts, re-run baselines, or verify production A/B claims (Etsy, Tencent, Meta, WhatsApp figures are all vendor-reported).
- **Affiliations are never inferred.** Six papers print no affiliation on arXiv (Sumeru-4B — lab logo image only; KV-Cheese; CLiF-DyG; trust-aware bandits; neighbourhood CF bandits; LLM-advertising contracts; TM-SSM). For KV-Cheese and neighbourhood CF the HTML build is absent/404, so even the email-domain fallback was unavailable.
- **Weak-signal entries are marked in-text**: Sumeru-4B and the two bandit papers give no headline numbers in their abstracts; the LLM-advertising contract paper explicitly disowns reproducibility of the pilot it cites; the TM-SSM paper reports its own screening heuristic failed on 1 of 2 later tasks.
- **Single-author work** (TicTacGPT, Reservoir Mario) is high-quality but narrow — do not generalise the tic-tac-toe or Mario findings to production-scale game AI.
- **Window boundary.** The 2026-12-15 cs.IR/cs.CL submissions were not yet announced at query time (freshest visible: cs.CL 14 Dec 18:59Z, cs.AI 15 Dec 03:33Z, cs.MA 15 Dec 00:26Z). A follow-up sweep is warranted on 2026-12-17 for that batch rather than treating this window as closed.
- **Sibling overlap.** The same-day [[synthesis/2026-12-16/arxiv-daily]] covers a different, complementary slice (14 papers, mostly Dec 12–14 rec/serving/games). Cross-references in §8 are ID-level, summaries written independently from abstracts.
