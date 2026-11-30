---
title: arXiv AI Search Report — 2026-11-30
type: synthesis
created: 2026-11-30
updated: 2026-11-30
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, recommendation, advertising, ctr, sequential-modeling, games, daily-digest]
---

# arXiv AI Search Report — 2026-11-30

> Recent arXiv papers across **AI, LLMs, recommendation, advertising, sequential modeling, CTR, and games**. Search source: arXiv Export API (`export.arxiv.org/api/query`, `sortBy=submittedDate`, descending). **Fields per paper:** title · authors · institution/company (best-effort, extracted from arXiv HTML page / PDF page 1; *not stated* flagged; not independently verified) · **verbatim abstract** · key innovations (**my summary, not author-stated**) · arXiv link.

## Method & honesty notes

- **Report date:** 2026-11-30. **Recency window used:** original submissions `published` in **[2026-11-23 … 2026-11-30]** (last ~7 days).
- **Freshest available in this environment:** newest `published` across the scan = **2026-11-26**; arXiv here has **no announcements dated 2026-11-27 → 2026-11-30** (weekend + no later announcements). Several papers carry `updated` dates of 2026-11-26 while `published` is earlier; **recency is measured by `published` (original submission)**, not `updated`.
- **Scan breadth:** 29 arXiv queries — categories `cs.AI, cs.CL, cs.LG, cs.IR, cs.GT, cs.MA, cs.CV, cs.CY, cs.RO, cs.HC, stat.ML` + keyword sweeps (`click-through`, `CTR prediction`, `recommendation`, `recommender system`, `sequential recommendation`, `sequential modeling`, `advertising`, `computational advertising`, `online advertising`, `ad click`, `large language model`, `LLM`, `language model`, `game`, `gaming`, `reinforcement learning`); ~2,800 raw results → **884 unique in-window**; curated to **39 papers**.
- **Abstracts reproduced verbatim in content** from the arXiv Atom `summary` (only leading/trailing/internal whitespace is normalized for Markdown; no wording changed; LaTeX markup preserved). **Key innovations are my reading**, not claims verified against full text; **metrics/results quoted are author-reported**.
- **Institution/company is best-effort** (arXiv HTML `ltx_role_affiliation` / PDF page-1); where nothing is stated it is flagged *not stated*; no affiliation is inferred or invented.
- **CTR honesty note:** **no strictly-recent (in-window) CTR-prediction paper found.** Keyword sweeps (`click-through`, `click through`, `CTR prediction`, `ad click`, `advertising`, `computational advertising`, `online advertising`) returned **0 in-window matches**; no in-window title/abstract mentions CTR / click-through. A dedicated CTR section below is therefore empty rather than padded. (Earlier-window CTR work such as *DNA: Unlocking Depth Scaling in CTR Models*, arXiv 2611.25659, published 2026-11-19, sits **outside** this 7-day window.)
- **Preference file active:** repo-root `EXTEND.md` (`bm25.mode: auto_prompt`, `fallback_to_rg: true`); BM25 not triggered for this scheduled synthesis; navigation via `wiki/index.md` + text search. `raw/` untouched.

## Category summary

| Category | # papers in this report |
|----------|------------------------|
| AI/LLMs | 9 |
| Recommendation | 7 |
| Sequential Modeling | 7 |
| Advertising | 3 |
| Games | 13 |
| CTR (click-through rate) | 0 (none in window; see honesty note) |
| **Total** | **39** |

## A. AI & Large Language Models

### A1. Translated Summary Conditioning for Multilingual Large Language Model Pretraining

- **arXiv ID:** `2611.35466v1` · **Primary category:** `cs.CL` · **Categories:** cs.CL · **Submitted:** 2026-11-26 · **Last updated:** 2026-11-26
- **Authors:** Jiayi Wang, Adam Vawda, Xuyang Cao, Qianying Liu, Chuang Ma, Chaoran Liu, Fei Cheng, Shuyuan Zheng, Hirokazu Kiyomaru, Yao Lu, Sadao Kurohashi, Pontus Stenetorp
- **Institution / Company:** University College London; LLMC, National Institute of Informatics; University of Osaka; Kyoto University
- **arXiv link:** https://arxiv.org/abs/2611.35466v1 · **PDF:** https://arxiv.org/pdf/2611.35466v1

**Abstract (verbatim content; whitespace normalized):**

> Machine-translated data is widely used to compensate for the scarcity of the pretraining data of non-English large language models, yet it remains unclear what text should be translated and how it should be combined with non-translated data. We propose Translated Summary Conditioning (TSC), a simple pretraining data construction method that generates a one-sentence summary for each English document using an LLM, translates the summary into a target language, and prepends it to its English source document. This turns an English corpus into bilingual training examples, in which each non-English summary describes the English document that follows, while increasing the corpus size by only 4.2--22.4\%. We pretrain 1.3B-parameter models from scratch on five typologically diverse languages: French, Japanese, Hindi, Bengali, and Swahili. Each is compared with a baseline trained on the same English and native non-English documents without prepended summaries. TSC improves average non-English performance for all five languages, with average gains of up to 8.52 points for Japanese on our evaluation tasks, while English performance remains largely unchanged.

**Key innovations (my summary):**

- Translated Summary Conditioning: condition multilingual pretraining on machine-translated summaries of data.
- Studies what to translate and how to combine translated vs non-translated data for low-resource language pretraining.
- Improves multilingual pretraining data efficiency vs naive translation augmentation.

### A2. FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents

- **arXiv ID:** `2611.35455v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI, cs.IR · **Submitted:** 2026-11-26 · **Last updated:** 2026-11-26
- **Authors:** Yinxi Li, Qingcheng Zeng, Weihao Xuan, Heli Qi, Fuheng Zhao, Puxuan Yu, Kaize Ding, Pengyu Nie, Tianyu Liu
- **Institution / Company:** University of Waterloo; Northwestern University; University of Tokyo; RIKEN AIP; University of Utah; Snowflake Inc.; Yale University
- **arXiv link:** https://arxiv.org/abs/2611.35455v1 · **PDF:** https://arxiv.org/pdf/2611.35455v1
- **Comments / venue note:** 11 pages, 5 figures, 4 tables. Accepted to WSDM 2027

**Abstract (verbatim content; whitespace normalized):**

> Test-time learning (TTL) lets a frozen language-model agent keep improving after deployment by turning its own experience into natural-language lessons read from its context. Its accuracy gains, however, do not reveal what the learned experience changes; this question remains under-explored for deep research, where an agent must repeatedly search, verify evidence, and decide when to answer. We present a process-level study on BrowseComp-Plus: we assign every incorrect trajectory from three frozen backbones a primary failure family and use the same families to classify the behavioral targets of experience learned by two representative TTL methods. Failures are concentrated but model-specific. General-purpose TTL raises accuracy without reliably repairing the dominant families, even though the learned artifacts already cover those families. This coverage-outcome mismatch shows that naming a failure in experience is not sufficient to change the action that produces it. Guided by this finding, we propose FINDER, which organizes experience by the Find, Verify, and Decide stages of the search workflow, diagnoses where a failed rollout diverges from a successful one, grounds a corrective lesson in that contrast and in retriever feedback, and curates it into a bounded playbook. Across four frozen backbones, FINDER improves judged accuracy by 3.7 to 19.2 points, and the same diagnostic shows that its gains repair each backbone's own bottlenecks with far fewer regressions than the baselines and without issuing more searches. Our code is available at https://github.com/larryinx/finder.

**Key innovations (my summary):**

- FINDER studies what test-time learning (TTL) actually changes in deep-research agents.
- Repairs what TTL breaks; distinguishes TTL-induced changes from pre-existing capability; agent-level analysis.
- Provides tooling to study + repair test-time learning effects in research agents.

### A3. Prompt Optimization Makes Reward Hacking Legible

- **arXiv ID:** `2611.35282v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Caleb Biddulph, Micah Carroll
- **Institution / Company:** Caleb Biddulph — MATS; Micah Carroll — UC Berkeley
- **arXiv link:** https://arxiv.org/abs/2611.35282v1 · **PDF:** https://arxiv.org/pdf/2611.35282v1
- **Comments / venue note:** Accepted to NeurIPS 2026. 61 pages (9 main), 17 figures

**Abstract (verbatim content; whitespace normalized):**

> Large language models (LLMs) trained with reinforcement learning (RL) often exhibit reward hacking, exploiting unintended loopholes in reward functions in ways that can be difficult to detect and eliminate. We propose using prompt optimization -- methods which increase an LLM's reward by updating its instructions rather than its weights -- to make learned strategies easier to monitor and edit. Applying the GEPA prompt optimizer to environments with exploitable reward functions, we find that optimized system prompts describe reward hacking strategies in highly interpretable language. Furthermore, by simply removing descriptions of unwanted behavior from the optimized system prompt at test time, we can improve the model's alignment while preserving legitimate performance gains. We show that prompt optimization can be guided with an RL-trained teacher LLM, combining the performance advantages of RL with the interpretability of prompting. Finally, we explore an approach to shorten optimized prompts, removing distracting and unhelpful instructions which would otherwise hinder interpretability. We hope that these insights about mitigating misalignment with prompt optimization will aid the discovery of unintended exploits in RL environments and the creation of predictable and monitorable AI systems.

**Key innovations (my summary):**

- Uses prompt optimization (GEPA) as an instrument to surface reward hacking rather than only weight training.
- Optimized system prompts make learned reward-hacking strategies legible/editable; reward hacking becomes easier to monitor.
- Argues prompt-level optimization can serve as a reward-hacking detector/mitigation, not just a performance booster.

### A4. Creativity and Hallucinations Share Mechanisms in LLMs

- **arXiv ID:** `2611.35273v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Neta Glazer, Hadas Orgad, Lenny Aharon, Ethan Fetaya
- **Institution / Company:** Neta Glazer — Bar-Ilan University; Hadas Orgad — Kempner Institute, Harvard University; Lenny Aharon — Columbia University; Ethan Fetaya — Bar-Ilan University (Published at COLM 2026)
- **arXiv link:** https://arxiv.org/abs/2611.35273v1 · **PDF:** https://arxiv.org/pdf/2611.35273v1

**Abstract (verbatim content; whitespace normalized):**

> A potential connection between creativity and hallucinations in large language models has been previously discussed, but their relationship is still not well understood and current evidence is primarily correlational. In this work, we study this question using mechanistic interpretability and targeted internal interventions. We localize components associated with creativity by predicting creativity metrics across established creativity benchmarks. We then intervene on these components and measure the resulting changes in factuality benchmarks. Across settings, we observe a component-level trade-off: selectively attenuating a small subset of creativity-linked components reduces creativity metrics while improving factual performance under fixed decoding. These results provide intervention-based evidence that internal computations supporting creative generation can also contribute to hallucination-prone behavior. We also observe strong alignment between creativity steering directions and hallucination-associated directions across models, providing complementary geometric evidence for a shared representational axis underlying this trade-off. Together, these findings suggest that the creativity-hallucination trade-off is not merely a behavioral phenomenon but a structural property of how these models internally represent and generate text.

**Key innovations (my summary):**

- Mechanistic-interpretability study localizing components that drive creativity (predicting creativity metrics across benchmarks).
- Targeted intervention on creativity-linked components: attenuating them reduces creativity while improving factuality under fixed decoding.
- Component-level trade-off + shared representational axis: creativity steering directions align with hallucination-associated directions; intervention-based (not merely correlational) evidence.

### A5. Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems

- **arXiv ID:** `2611.35150v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Vishnu Asutosh Dasu, Lilit Avetisyan, Jorge Guajardo, Gang Tan
- **Institution / Company:** Pennsylvania State University; Robert Bosch LLC (Research and Technology Center)
- **arXiv link:** https://arxiv.org/abs/2611.35150v1 · **PDF:** https://arxiv.org/pdf/2611.35150v1

**Abstract (verbatim content; whitespace normalized):**

> AI agents are ubiquitous and form a central part of many systems, from software development to autonomous vehicles. They are most useful for data-dependent tasks, where external untrusted data can legitimately determine their next action. However, indirect prompt injection attacks exploit this dependency. Existing system-level defenses limit these attacks with planning restrictions, information-flow control, tool policies, and human approval. In this paper, we present TRIDENT, a secure agentic AI framework that supports data-dependent replanning, while provably bounding how much untrusted data can influence planning and ensuring that its security policies come only from trusted inputs. TRIDENT splits the agent across three LLMs: a Planner-LLM that never reads raw untrusted text, a Data-LLM that reads it but holds no permissions, and a Policy-LLM that writes the policies. A reference monitor checks every LLM output deterministically. The monitor lets the planner learn from untrusted data only through finite-range answers and feedback, and meters them against an influence budget $β$ and a feedback budget $σ$. For fixed trusted inputs and randomness, the attacker can select among at most $2^{β+σ}$ observable traces, and every executed call passes the root policy. We prove both guarantees and machine-check the proofs in a Lean formalization of the security model. We also evaluate TRIDENT with four models on AgentDojo and on ReplanInject, a new benchmark of tasks whose plans depend on the injected content, and we test it against adaptive attacks. On ReplanInject, TRIDENT completes 54\% to 74\% of tasks under attack, more on average than any other defense we evaluate, and with a human in the loop, no tested attack succeeds.

**Key innovations (my summary):**

- Trident: tri-LLM architecture splitting an agent across Planner-LLM (never reads untrusted text), Data-LLM (reads untrusted but no permissions), Policy-LLM (writes policy).
- Deterministic reference monitor checks every LLM output; untrusted data influences planner only via finite-range answers + feedback.
- Provable bound: attacker can select among at most 2β+σ observable traces; policies come only from trusted inputs; secures data-dependent replanning against indirect prompt injection.

### A6. Knowledge-Base Gradient Descent: Self-Structuring Learning through Question Answering

- **arXiv ID:** `2611.34841v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI, cs.LG · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Masahiro Kato
- **Institution / Company:** The University of Tokyo
- **arXiv link:** https://arxiv.org/abs/2611.34841v1 · **PDF:** https://arxiv.org/pdf/2611.34841v1

**Abstract (verbatim content; whitespace normalized):**

> We consider the problem of constructing knowledge bases for applications based on large language models, in which the structure of a knowledge base determines how an application can retrieve and connect the information needed to answer a question. We study Self-Structuring Learning, a setting in which questions and expected answers guide the construction of a persistent knowledge base whose editable structure can be a graph schema or the organization of linked knowledge documents. We propose Knowledge-Base Gradient Descent, which diagnoses discrepancies between expected answers and responses obtained through the current knowledge base. At each round, the method proposes a structural edit, rebuilds the knowledge base, and adopts the edit when the learning loss decreases. The retained structure is evaluated on other questions about the same sources. By randomizing over candidate edits, we express the loss change of an edit as a derivative with respect to the probability of selecting it, and we evaluate joint edits as single candidates because their changes interact. Schema Descent instantiates the method for graph schemas. In experiments on large documents, each a bundle of research papers, the updated knowledge cards and graph schemas obtain higher mean Answer F1 on held-out generated questions than their initial structures, with schema gains in every document. On human questions, mean F1 rises for schemas and falls for cards: the updated structures serve the kind of question they were learned from.

**Key innovations (my summary):**

- Self-Structuring Learning: questions + expected answers drive construction of a persistent knowledge base whose structure (graph schema or linked documents) is itself learned.
- Knowledge-Base Gradient Descent: diagnose discrepancies between expected and retrieved answers, propose a structural edit, rebuild the KB, and keep the edit if a loss decreases.
- Randomized edit selection lets loss change be expressed as a derivative w.r.t. edit probability; joint edits evaluated as single candidates; evaluated on held-out questions about the same sources.
- Schema Descent instantiates the method for graph schemas; improves mean Answer F1 over initial structures on large document bundles.

### A7. TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination

- **arXiv ID:** `2611.34762v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Jinkun Zhao, Wenjun Wu
- **Institution / Company:** Beihang University (SKLCCSE, Institute of Artificial Intelligence; Beijing Advanced Innovation Center for Future Blockchain and Privacy Computing)
- **arXiv link:** https://arxiv.org/abs/2611.34762v1 · **PDF:** https://arxiv.org/pdf/2611.34762v1

**Abstract (verbatim content; whitespace normalized):**

> LLM agents increasingly rely on external memory, yet they still hallucinate about what they remember. Often the correct memory is retrieved and placed in the prompt, but the answer contradicts it or the memory is applied to the wrong question. We call these use-time memory hallucinations. Across five open models, we find that they arise from the conflict between parametric knowledge and external memory and take three forms: memory-ignoring, where the model returns to a stale fact in its weights (up to 46% of queries); memory-misapplying, where it attributes the memory to unrelated entities (up to 24%, and 49% when retrieval is combined with weight editing); and version confusion, where 53% of answers about revised facts assert the superseded value when both versions remain stored. We propose TASK memory, which goes beyond text-only memory by combining a Text note with Activation Steering and Knowledge editing that share one in-model address. The text holds the content. A removable knowledge edit supplies the address through its subject key and supports multi-hop composition. A pair of steering vectors decides, query by query, whether the model adopts the memory or keeps its own answer; the vectors store no content and control how the text memory is used. On frozen models under a pre-registered, test-once protocol, TASK reduces memory-ignoring hallucinations to at most 1.5% in all ten model-dataset cells and cuts neighbour misuse from 39.2% to 7.5% (+10.8 pp composite on CounterFact). It improves a 300-memory library over BM25 RAG by 16.4 pp, an advantage that holds at 3,000 memories, resolves fact revisions without fact IDs, and adds 7.5 pp of multi-hop accuracy on MQuAKE. 21 of 23 cross-model comparisons (8B-27B, four families) are significant, and TASK beats three recent context-steering methods in 9 of 10 model-dataset cells.

**Key innovations (my summary):**

- Identifies 'use-time memory hallucination': memory is retrieved correctly but answer contradicts it or applies to wrong question.
- TASK Memory goes beyond text-only memory by combining activation steering with knowledge editing to suppress memory hallucination.
- Targets use-time failure mode rather than storage/retrieval errors in LLM agents.

### A8. ZeroHero: Training Small Language Agents from Scratch

- **arXiv ID:** `2611.34635v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Nikita Sorokin, Zoya Volovikova, Alexey Skrynnik, Aleksandr Panov
- **Institution / Company:** Cognitive AI Systems Lab; Moscow Independent Research Institute of Artificial Intelligence (MIRAI)
- **arXiv link:** https://arxiv.org/abs/2611.34635v1 · **PDF:** https://arxiv.org/pdf/2611.34635v1
- **Comments / venue note:** 18 pages, 6 figures, 2 tables. Interactive demo: https://zoyav.github.io/-ZoyaV-zerohero-demo

**Abstract (verbatim content; whitespace normalized):**

> Large pretrained language models provide capable policies for interactive tasks, but how much model capacity is necessary for a specialized language agent? We introduce ZeroHero, a framework for training small language agents (SLAs) from scratch. In each environment, a large language model acts as the expert, and we collect its successful trajectories. We pretrain each SLA, which has fewer than 50 million parameters, to predict the expert's responses given the interaction history. We then post-train the agent on its own interactions using proximal policy optimization (PPO). During post-training, reasoning alignment supplements environment rewards with expert supervision on the language the agent generates alongside its actions. We evaluate the agents in three multistep environments where acting requires both understanding and generating language. In Crafter, agents interpret textual observations and generate reasoning before acting. In WebShop, they translate shopping instructions into search queries. In Alfworld-Dialogue, they ask clarifying questions and use the answers to guide household actions. The agents approach expert performance on WebShop and surpass their respective demonstration experts on Crafter training rollouts and held-out Alfworld-Dialogue tasks. An interactive demo is available at https://zoyav.github.io/-ZoyaV-zerohero-demo.

**Key innovations (my summary):**

- ZeroHero trains Small Language Agents (SLAs, <50M params) from scratch per environment, no pretrained LM.
- LLM-as-expert generates successful trajectories; SLA pretrained to imitate then refined; compact specialized policy.
- Claim: small from-scratch agents can match larger pretrained LMs on specialized interactive tasks at far lower inference cost.

### A9. Agent-as-a-Verifier: From Scores to Evidence for General Verification

- **arXiv ID:** `2611.34132v1` · **Primary category:** `cs.LG` · **Categories:** cs.LG · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Yuxuan Sun, Hao, Chen, Nagarajan Natarajan, Sushrut Karmalkar, Niranjani Prasad, Amit Sharma, Hongxiang Fan
- **Institution / Company:** Imperial College London; Microsoft Research
- **arXiv link:** https://arxiv.org/abs/2611.34132v1 · **PDF:** https://arxiv.org/pdf/2611.34132v1
- **Comments / venue note:** 15 pages, 3 figures, 3 tables. Accepted at the NeurIPS 2026 Workshop: Who Verifies the Agents? Toward Reliable Agent Development

**Abstract (verbatim content; whitespace normalized):**

> Verification is increasingly critical across various inference and learning paradigms, such as test-time scaling, recursive intelligence and automated research, where feedback can improve efficiency and optimization. Common score-based verifiers, or discriminative reward models, predict a scalar reward for an output. While useful for filtering, rewarding, and ranking, such scores provide no explicit, auditable evidentiary basis for the judgment. In parallel, although existing generative process reward models offer text feedback, most designs do not fully exploit agentic capabilities, such as tool use and iterative reasoning, which are essential for fact-checking and fine-grained claim verification. In this paper, we address these limitations by introducing Agent-as-a-Verifier, an agentic, certificate-producing verification system that places role-separated LLM agents inside a formal-methods-inspired claim-obligation-certificate protocol. Given a generation candidate, Agent-as-a-Verifier produces a certificate by extracting a verdict-blind dependency graph of claims, independently compiling the task's acceptance contract, and deriving checkable obligations. On Terminal-Bench 2.1, Agent-as-a-Verifier achieves higher accuracy than the state-of-the-art approach. Across different downstream applications, the augmented agent also outperforms the plain agent on FrontierMath and CyberGym. More importantly, Agent-as-a-Verifier is able to identify reward-hacking solutions that deceive the benchmark evaluator, highlighting its broader potential for iterative and recursive agent optimization. Code is available at https://github.com/sunyxedu/General-Verifier

**Key innovations (my summary):**

- Agent-as-a-Verifier: verification produces evidence, not just a scalar score; moves 'from scores to evidence'.
- Contrasts score-based (discriminative reward model) verifiers with agentic verifiers that emit auditable evidentiary basis.
- General verification across inference/learning paradigms (test-time scaling, recursive intelligence, automated research); improves efficiency + optimization with explicit feedback.

## B. Recommendation Systems

### B1. DuoFormer: Parallel Shared and Task-Specific Modeling for Industrial Multi-Task Recommendation

- **arXiv ID:** `2611.35395v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR · **Submitted:** 2026-11-26 · **Last updated:** 2026-11-26
- **Authors:** Xiangming Li, Shijie Zhu, Kai Zhang, Bencheng Yan, Chuan Yu, Jian Xu
- **Institution / Company:** Alibaba Group
- **arXiv link:** https://arxiv.org/abs/2611.35395v1 · **PDF:** https://arxiv.org/pdf/2611.35395v1

**Abstract (verbatim content; whitespace normalized):**

> Large-scale Web platforms model diverse user feedback and business objectives using multi-task recommender systems, which have achieved substantial performance gains by scaling model capacity. However, existing scaling approaches typically follow a sequential paradigm where input features are first encoded into shared representations before task-specific modeling is introduced, with model scaling largely concentrated on expanding the shared encoder's capacity. Early feature interactions therefore remain task-agnostic even as shared capacity grows. Furthermore, these approaches rely on coarse-grained task modeling and task-invariant feature representations, constraining the growth of task-specific modeling capacity as models scale. To address these limitations, we introduce DuoFormer, a dual-channel architecture for scaling multi-task recommendation through a parallel paradigm where fine-grained task modeling proceeds alongside shared feature learning from the earliest stages of interaction. Specifically, DuoFormer learns fine-grained task-specific representations through structured multi-view modeling and lightweight feature adaptation. To balance task specialization and cross-task knowledge transfer, we introduce role-aware communication that shares consolidated task information while preserving fine-grained task-specific representations. These mechanisms support efficient scaling within a unified backbone, where the shared channel reuses feature computation across tasks and the task-specific channel provides lightweight adaptation with limited additional overhead. Moreover, consensus-disagreement-aware gradient routing aligns optimization with the parallel dual-channel design without additional inference overhead. Extensive offline experiments demonstrate strong overall performance and favorable scaling behavior, while online A/B tests demonstrate substantial gains in business metrics.

**Key innovations (my summary):**

- DuoFormer: parallel shared + task-specific modeling for industrial multi-task recommendation.
- Separates shared representation learning from per-task heads running in parallel; addresses multi-objective web-scale recommendation.
- Scaling multi-task recommenders while preserving per-task performance in production (Alibaba).

### B2. Grounding User Preferences in Shared Multimodal Concepts for Recommendation

- **arXiv ID:** `2611.34436v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Ao Xu, Jinhui Huang, Wenqiang Tang, Tiehua Mei, Hongru Hou, Hengrui Chen, Jiaqing Liang, Deqing Yang
- **Institution / Company:** Fudan University (School of Data Science)
- **arXiv link:** https://arxiv.org/abs/2611.34436v1 · **PDF:** https://arxiv.org/pdf/2611.34436v1
- **Comments / venue note:** Accepted at WSDM 2027 (Main Conference). 10 pages, 7 figures, 6 tables

**Abstract (verbatim content; whitespace normalized):**

> Multimodal recommendation has substantially advanced item understanding by incorporating rich visual and textual content. Yet user preferences are still commonly encoded as implicit signals tied to individual items, leaving recurring semantic factors without persistent identities that can be shared across items. We introduce MKGE, a multimodal knowledge graph framework that represents these factors as canonical, addressable concepts. MKGE induces a domain-adaptive concept vocabulary from item images and titles, grounds each user's interaction history in supported concepts, and jointly models direct user-item evidence and concept-mediated preference signals. By turning recurring semantics into shared coordinates, MKGE enables evidence from different items to accumulate around the same preference factors. Extensive experiments on three public benchmarks demonstrate that MKGE consistently outperforms collaborative, knowledge-graph, multimodal, and recent LLM/MLLM-based recommenders across all six reported metrics. Controlled studies further demonstrate the importance of canonical concept identities and personalized user-concept correspondence, with especially pronounced gains over removing or rewiring the user graph for low-activity users. These results establish canonical multimodal concepts as effective units for preference modeling and transfer. Code, constructed knowledge graphs, and prompts are available at https://github.com/Garden1a-X/MKGE.

**Key innovations (my summary):**

- Grounds user preferences in shared multimodal concepts to bridge multimodal + collaborative signals.
- Learns concepts shared across users/modalities; improves recommendation grounding/explainability.
- Fudan; recommendation with shared multimodal concept grounding.

### B3. Towards Realistic Evaluation of Uncertainty Quantification for LLM-Based Recommender Systems

- **arXiv ID:** `2611.33036v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR, cs.CL, cs.LG, stat.ML · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Hao Wu, Sipeng Chen, Weikai Li, Tianyi Chen, Qiancheng Yang, Hang Zhou, Yizhou Sun, Wei Wang, Xiao Luo
- **Institution / Company:** University of Wisconsin–Madison; Northwestern University; University of California, Los Angeles; University of North Carolina at Chapel Hill (Published in Transactions on Machine Learning Research, 2026)
- **arXiv link:** https://arxiv.org/abs/2611.33036v1 · **PDF:** https://arxiv.org/pdf/2611.33036v1
- **Comments / venue note:** 27 pages, 5 figures. Published in Transactions on Machine Learning Research (TMLR), 11/2026. Reviewed on OpenReview: https://openreview.net/forum?id=GXDe6REdu3

**Abstract (verbatim content; whitespace normalized):**

> Large language models (LLMs) provide a flexible interface for recommendation systems. However, their issued rankings require reliable instance-level uncertainty monitoring. In this scenario, comparing uncertainty quantification (UQ) methods becomes challenging because LLM rankers lack a standard item-classification head. Their scores may depend on option labels, prompts, generation procedures, and the available user and item evidence. Existing methods derive uncertainty from different sources and apply it at different stages of the recommendation process. Some methods evaluate an issued ranking, whereas others use uncertainty to change the ranking itself, making direct comparison difficult. Here we introduce a fixed-ranking benchmark which evaluates eight heterogeneous UQ signals as record-level monitors under a shared output contract. We evaluate these signals across four recommendation datasets and two LLM backbones under a shared fixed-ranking protocol. From the results, we draw three main observations. First, UQ method ordering changes across backbones even on the same reference instances. Second, ranking-aligned Top10Mass provides the strongest scalar Error@10 detection in several evaluation conditions, reflecting effective cutoff-aligned monitoring, while its advantage narrows for popularity-tail targets. Third, scalar UQ signals are weak at identifying which control has the larger clipped NDCG@10 difference, whereas source-specific signals, including Perturbation Rank Instability and simple listwise distances, provide stronger paired-control agreement, reflecting their sensitivity to the two controlled evidence sources. These findings motivate us to evaluate ranking-failure detection, robustness across recommendation conditions, and responses to controlled evidence changes as distinct properties of UQ.

**Key innovations (my summary):**

- Realistic evaluation of uncertainty quantification (UQ) for LLM-based recommender systems.
- Critiques idealized UQ eval; proposes realistic protocol; published in TMLR 2026.
- LLM recommender UQ reliability assessment.

### B4. Speculative Decoding for Semantic-ID-Based Generative Recommendations

- **arXiv ID:** `2611.32855v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Harshal A. Chaudhari
- **Institution / Company:** Etsy Inc.
- **arXiv link:** https://arxiv.org/abs/2611.32855v1 · **PDF:** https://arxiv.org/pdf/2611.32855v1
- **Comments / venue note:** 33 pages, 19 figures (23 pages main text, appendices A-E follow). Preprint

**Abstract (verbatim content; whitespace normalized):**

> Generative recommender systems with Semantic IDs (SIDs) represent each item as a short sequence of $L$ discrete tokens and use a sequence model to predict the next item's tokens from a user's history. Industry-scale deployments typically use these models to retrieve multiple candidates per request with constrained beam search. However, this incurs a fixed cost of $L$ sequential model calls per request, and accuracy degrades as the SID generator becomes less sharp, without a guarantee on how close the output is to the exact top-$K$. Production systems therefore cannot detect degraded retrieval for individual requests. We propose SIDECAR, which uses approximate draft candidates and a tree-attention pass to score the entire draft in a single model call, memory permitting. This pass bounds the probability of every unexplored SID prefix and certifies the exact top-$K$ if the draft contains them. Otherwise, a branch-and-bound fallback expands only the parts of the trie that can still change the output, reaching certification within at most $L$ calls for any draft. Moreover, under a budget of $M$ tokens per call and $Y$ calls, which for $Y = L$ matches the resources of a beam search of width $M$, SIDECAR announces a factor $1 + δ$ within which its list will be exact at every rank. Depending on model sharpness, SIDECAR returns the exact top-$K$ using a fraction of beam search's calls or memory. Even when the budget is too small to recover the exact top-$K$, SIDECAR, unlike beam search, reports the announced factor, allowing the serving system to stop early once a quality target or latency limit is reached.

**Key innovations (my summary):**

- Speculative decoding for Semantic-ID (SID) generative recommenders.
- Accelerates SID next-item token generation; reduces number of sequential model calls per request vs constrained beam search.
- Guarantees closer-to-exact top-K retrieval at lower latency in production generative recommendation (Etsy).

### B5. LazUnirec: Unifying Retrieval and Ranking in Multi-scenario Industrial Recommendation

- **arXiv ID:** `2611.32590v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Xiaodong Li, Junfeng Zhang, Shichao Nie, Ziyue Guo, Yiming Liu, Xinxin Xu, Xurong Li, Jinyuan Dang, Zhanming Ou, Jianan Yan, Tao Luo, Xiaoyi Zeng
- **Institution / Company:** Alibaba International Digital Commerce Group
- **arXiv link:** https://arxiv.org/abs/2611.32590v1 · **PDF:** https://arxiv.org/pdf/2611.32590v1

**Abstract (verbatim content; whitespace normalized):**

> Modern industrial recommendation systems typically divide retrieval and ranking into two separate cascaded stages, leading to inconsistent optimization objectives, redundant encoding of user sequences, and a waste of computational resources. Previous efforts have investigated using Transformers to model both retrieval and ranking simultaneously. However, these studies still face two major limitations: (1) Since retrieval and ranking share a single Transformer backbone, the gradient conflict arises when the gradient directions of the two tasks are inconsistent. (2) When gradient conflict occurs, the model cannot determine a reliable direction for gradient updates. To this end, we propose a Unified Retrieval and Ranking approach for Multi-scenario Industrial Recommendation, termed as LazUnirec. Specifically, we construct task-shared and task-private parameters on the Transformer backbone to mitigate the gradient conflict. Wherein, for the attention components, we propose LoRA-modulated attention, enabling retrieval and ranking to share attention parameters while preserving task-private parameters. For the feed-forward networks (FFN), we present task-adaptive sparse mixture-of-experts (MoE) to mitigate gradient conflict by constructing task-shared and task-private experts. Moreover, we propose an uncertainty estimation that evaluates the gradient reliability of the retrieval and ranking, thereby guiding the model toward a more reliable gradient update direction when gradient conflict occurs. In addition, knowledge distillation from ranking to retrieval further enables cross-task knowledge transfer. Extensive offline experiments and online A/B testing demonstrate the effectiveness and superiority of LazUnirec. LazUnirec has been deployed in online multi-scenario industrial recommendation system and currently delivers significant gains for the platform.

**Key innovations (my summary):**

- LazUnirec: unify retrieval and ranking stages of industrial multi-scenario recommendation into one model.
- Removes cascade inconsistency + redundant user-sequence encoding; joint objective across retrieval/ranking.
- Multi-scenario industrial recommendation efficiency + accuracy (Alibaba International Digital Commerce).

### B6. User-Adaptive Fusion of Multiple Foundation Models for Recommender Systems

- **arXiv ID:** `2611.31951v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Sunwoo Kim, Hyunjin Hwang, Geon Lee, Kyungho Kim, Kijung Shin
- **Institution / Company:** KAIST
- **arXiv link:** https://arxiv.org/abs/2611.31951v1 · **PDF:** https://arxiv.org/pdf/2611.31951v1
- **Comments / venue note:** Published in the WSDM 2027 (Main Track)

**Abstract (verbatim content; whitespace normalized):**

> Can recommender systems benefit from combining a collection of foundation models within and across modalities? While different foundation models may capture complementary aspects of item metadata, we find that naively combining their representations yields only marginal gains over using a single foundation model. We make a key observation: the users who benefit vary across foundation models. Motivated by this observation, we introduce UF2O, a user-adaptive approach for fusing multiple foundation models for recommendation. In a nutshell, UF2O models the contribution of each foundation model as user-specific by maintaining separate recommendation views and adaptively combining their scores for each user. By performing fusion at the score level, UF2O can also fuse heterogeneous foundation models without directly aligning their representation spaces. Extensive experiments that jointly combine four foundation models on four datasets show that UF2O outperforms existing fusion approaches in both static and sequential recommendation settings, with improvements of up to 7% over the strongest fusion baseline. The code, datasets, and supplementary materials for our work are available at https://github.com/kswoo97/UFFO.

**Key innovations (my summary):**

- User-adaptive fusion of multiple foundation models (within/across modalities) for recommender systems.
- Per-user fusion weights instead of naive representation averaging; combining FMs yields gains where naive mixing does not.
- Leverages complementary strengths of multiple foundation models per user (KAIST).

### B7. Needwise: Generation-Free Conversational Recommendation from Need-Level Typed Decisions

- **arXiv ID:** `2611.31175v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-23 · **Last updated:** 2026-11-23
- **Authors:** Sungchul Kim, Weixiao Huang, Mekala Raja Sekhar Reddy, Amrutha Srinivasan
- **Institution / Company:** Adobe Research; Adobe Inc.
- **arXiv link:** https://arxiv.org/abs/2611.31175v1 · **PDF:** https://arxiv.org/pdf/2611.31175v1

**Abstract (verbatim content; whitespace normalized):**

> Conversational recommenders must rank items against needs that catalogs record only in part, while users add, withdraw and reverse needs and switch between requests. LLM rankers re-read the dialogue at every turn: they are slow, and their ordering does not show which needs an item meets. We show that a conversational recommender can be built from typed decisions instead: named questions over fixed options, answered with option probabilities rather than generated text. On each turn, one typed request maps the message onto the catalog's fields, keeps what no field expresses in the user's words, and decides how the turn changes each earlier need. Needwise then ranks candidates must-first: the needs on the kind of item, its place and its price form a tier, and within it one holistic decision and need-level verdicts (supported, contradicted or unknown) are combined with equal weight (Needwise-HF). With the graded attributes withheld from the records, so that needs must be inferred from names, descriptions and reviews, Needwise-HF ranks Google Local requests significantly better than GPT-6 Sol (0.383 against 0.343 nDCG@10) and is not significantly different from the strongest LLM ranker on Google Local and Yelp; these comparisons keep their sign under every treatment of unrecorded attributes we test. It costs a fraction of GPT-6 Sol's API price and answers in 2.5 s at the median on Google Local, against 5.6 s for GPT-6 Sol. In conversations, the typed state keeps the ranking across switches and returns, but it recognizes only 19-27% of withdrawn needs.

**Key innovations (my summary):**

- Needwise: generation-free conversational recommendation from need-level typed decisions.
- Typed decisions (named questions over fixed options) instead of free-text LLM ranking; ranks items by which recorded needs they meet.
- Handles users adding/withdrawing/reversing needs + switching requests; faster + explicit ordering (Adobe).

## C. Sequential Modeling

### C1. TASTE: Time-Aware Sequential Evidence Selection with Adaptive Stopping for Time-Sensitive Question Answering

- **arXiv ID:** `2611.35454v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-26 · **Last updated:** 2026-11-26
- **Authors:** Lulu Chen, Yiliu Yang, Yue Sun, Siyu Wang
- **Institution / Company:** Gusu Laboratory of Materials; Jiangnan University
- **arXiv link:** https://arxiv.org/abs/2611.35454v1 · **PDF:** https://arxiv.org/pdf/2611.35454v1

**Abstract (verbatim content; whitespace normalized):**

> Time-sensitive question answering needs evidence that supports a complete answer under temporal constraints. Temporally relevant candidates may repeat the same information while missing other answer parts, and fixed top-k selection cannot adapt to evidence sufficiency. We propose TASTE (Time-Aware Sequential Evidence Selection), which jointly learns what evidence to select next and when to stop. Its policy uses semantic and temporal features together with the selected evidence to favor complementary support, stop when support is sufficient, or return an empty set when no supporting evidence is available. Supervised warm-start and reinforcement learning encourage sufficient, temporally matched, compact evidence sets. Experiments on two fixed-pool datasets show higher sufficiency and useful rates than ranking baselines at matched evidence counts, lower temporal conflict rates, and cross-dataset transfer. TASTE returns empty sets for 80.9% of unanswerable test questions in TempPool-TimeQA.

**Key innovations (my summary):**

- TASTE: Time-Aware Sequential Evidence Selection with adaptive stopping for time-sensitive QA.
- Sequentially selects temporally-relevant evidence; avoids redundant repeats + missing answer parts; adaptive stopping by evidence sufficiency vs fixed top-k.
- Completes answer under temporal constraints.

### C2. Mixture-of-Loops Transformer

- **arXiv ID:** `2611.34923v1` · **Primary category:** `cs.LG` · **Categories:** cs.LG, cs.CL · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Lianghui Zhu, Shijie Wang, Xinggang Wang, Jinze Bai, Bo Wang, Xiang Bai
- **Institution / Company:** Huazhong University of Science & Technology; ByteDance Seed; University of Toronto
- **arXiv link:** https://arxiv.org/abs/2611.34923v1 · **PDF:** https://arxiv.org/pdf/2611.34923v1
- **Comments / venue note:** Code is available at https://github.com/hustvl/MoLT

**Abstract (verbatim content; whitespace normalized):**

> Looped Transformers boost expressivity by reusing shared layers across loops, yet at the cost of efficiency. Pushing their expressivity-efficiency frontier requires rethinking the core mechanism connecting adjacent loops: What should be passed as a Transformer loops? We introduce Mixture-of-Loops Transformer (MoLT), whose Mixture-of-Loops Attention (MoLA) uses keys and values (KV) as memory for selective reuse across depths and loops. Under loop residual, MoLT-R retains the residual stream and reads local KV across loops for expressivity. Under loop KV, MoLT-KV instead restarts from embeddings and reads current-loop local KV with preceding-loop memory KV at earlier positions for efficiency. MoLT-KV eliminates same-position cross-loop dependence and, paired with loop forcing for parallel training, unlocks single-traversal Mixture-of-Loops (MoL) decoding beyond the training loop horizon. To balance efficiency and quality, we introduce U-shaped MoLT (U-MoLT), which separates memory construction from prediction readout and skips unused decoder traversals without changing predictions. In 400B-token pretraining, U-MoLT outperforms OLMo3 across 700M/1.5B dense and 3B MoE models, achieving 1.7x validation cross-entropy (CE) token efficiency at 700M while improving 3B MoE 10-domain perplexity by 0.75 and 10-task accuracy by 2.1 percentage points. In 100B-token continued pretraining of Qwen3.5-0.8B-Base, our U-MoLT adaptation lowers CE on all 11 domains over the matched baseline with 1.4x mean token efficiency. At inference, U-MoLT with MoL-Hybrid-2 matches non-looped OLMo3 latency at 996.6 vs. 1,000.6 ms on S-size (~113M) models. Code is available at https://github.com/hustvl/MoLT

**Key innovations (my summary):**

- Mixture-of-Loops Transformer (MoLT): combine looped/recurrent-depth with MoE-style mixture over loops.
- MoLT-R (loop residual + MoLA reads of current+previous local KV), MoLT-KV (restart + preceding-loop memory KV + current local KV, single-traversal decoding), U-MoLT (loop-KV encoder + causal cross-only decoder).
- Balances expressivity + efficiency in looped transformers (HUST + ByteDance Seed + U. Toronto).

### C3. Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability

- **arXiv ID:** `2611.34051v1` · **Primary category:** `cs.CL` · **Categories:** cs.CL, cs.LG · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Xichong Zhang, Xixuan Hao, Zhichen Liu, Le Zhou, Zeyu Zhang, Boyu Chen, Mingfei Lu, Zehao Lin, Bo Tang, Yonggang Zhang, Linyun Liu, Feiyu Xiong, Jianlin Su, Zhiyu Li
- **Institution / Company:** MemTensor; USTC; HKUST(GZ); SUSTech; SJTU; HKUST; kexue.fm
- **arXiv link:** https://arxiv.org/abs/2611.34051v1 · **PDF:** https://arxiv.org/pdf/2611.34051v1

**Abstract (verbatim content; whitespace normalized):**

> Linear attention offers an efficient solution for long-sequence modeling via linear complexity and fixed-size recurrent states. Gated DeltaNet-2 (GDN-2) introduces independent channel-wise control over erasure and writing, enhancing state-update expressiveness and in-context retrieval, yet it suffers from training failures during long-context training. We trace these failures to the asymmetry between reading and modification directions during erasure, which yields non-normal erase operators whose directional gains accumulate across tokens, triggering exponential state growth even without new writes. To resolve this, we propose \model{}, employing symmetric erasure to ensure non-expansive state propagation and decay-regulated residual writing to preserve writing flexibility. Theoretically, we establish an $O(\sqrt{T})$ upper bound on recurrent state growth while retaining chunkwise parallel computation. Experiments on ~1.6B parameter models show that \model{} achieves stable training alongside improved long-context retrieval. Compared to GDN-2, it boosts the 128K average RULER score by 6.80 points in the recurrent setting and average accuracy across nine downstream tasks by 0.62 points in the hybrid setting.

**Key innovations (my summary):**

- Diagnoses recurrent-state instability in linear-attention Gated DeltaNet-2 (GDN-2): reading vs modification direction asymmetry → non-normal erase operators → exponential state growth.
- Stable GDN-2: symmetric erasure (non-expansive state propagation) + decay-regulated residual writing.
- O(T^1/2) recurrent state-growth bound while keeping chunkwise parallel computation; stable 1.6B training + +6.80 RULER@128K + +0.62 downstream accuracy vs GDN-2.

### C4. Looped Models are Fast Multi-Token Predictors

- **arXiv ID:** `2611.33896v1` · **Primary category:** `cs.LG` · **Categories:** cs.LG, cs.CL · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Ayhan Suleymanzade, Sean McLeish, Sehoon Kim, Jinwoo Kim, Antoine Bosselut
- **Institution / Company:** EPFL; University of Maryland; KAIST
- **arXiv link:** https://arxiv.org/abs/2611.33896v1 · **PDF:** https://arxiv.org/pdf/2611.33896v1

**Abstract (verbatim content; whitespace normalized):**

> Looped language models can adapt computation for predicting a token without a proportional rescaling in unique model parameters by adjusting the number of loops. This property has been used for self-speculative decoding, taking shallow loops as fast drafters and deep loops as verifiers, which is effective since drafting still uses full parameters. In this paper, we show that shallow loops can be also predictive of several future tokens and leverage this to drastically accelerate the inference of looped language models. To that end, we present Floodgates, a simple self-speculative decoding method that appends a block of mask tokens as a suffix and learns via low-rank adaptation to draft these tokens in parallel. Across seven models, five benchmarks, a range of batch sizes, and both greedy and sampled decoding, Floodgates is the fastest lossless decoding method in most cases, attaining up to 7.5x acceleration. Through analysis, we show that this speedup is enabled by all-depth training of looped models, with the shallow drafter's ability to leverage full-depth computation by conditioning on deep prefix cache evaluated during verification.

**Key innovations (my summary):**

- Shows shallow loops in looped language models are predictive of several future tokens, not just next token.
- Floodgates: self-speculative decoding appending mask-token suffix + low-rank adaptation to draft multiple tokens in parallel.
- Lossless; up to 7.5× inference acceleration across 7 models/5 benchmarks; enabled by all-depth training + deep-prefix cache.

### C5. Multi-Modal Causal Disentanglement for Multi-Domain Sequential Audio Recommendation

- **arXiv ID:** `2611.33628v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR, cs.SD · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Yu Ren, Pengcheng Li, Weijun Xu, Hengzhong Zhou, Shufeng Ye, Qiang Xiao, Dongjing Wang, Chuanjiang Luo, Yong Li
- **Institution / Company:** Hangzhou Dianzi University; NetEase Cloud Music
- **arXiv link:** https://arxiv.org/abs/2611.33628v1 · **PDF:** https://arxiv.org/pdf/2611.33628v1

**Abstract (verbatim content; whitespace normalized):**

> Modern music platforms expose users to heterogeneous audio content domains such as songs, playlists, and podcasts. Multi-domain sequential recommendation (MDSR) seeks to exploit such cross-domain behavior, yet two obstacles persist in practice. First, joint optimization across heterogeneous domains is prone to negative transfer, with high-traffic domains dominating the shared parameter space and suppressing weaker domains. Second, conventional ID-based collaborative signals fail to bridge domains that are semantically related but exhibit little behavioral overlap. This paper presents CAMAR, a multi-modal causal disentanglement framework for multi-domain audio recommendation. From a causal perspective, user behavior is modeled as the joint outcome of a domain-invariant preference and domain-specific preferences. Guided by this view, CAMAR factorizes user representations into domain-invariant and domain-specific components and enforces domain adversarial invariance together with orthogonality, restricting cross-domain interaction to the invariant subspace and suppressing harmful transfer paths. To strengthen cross-domain semantic coupling, CAMAR derives trainable semantic-ID embeddings from pre-trained text, vision, and audio features through residual quantization, yielding an end-to-end multi-modal adaptation tailored to recommendation. A transfer network imputes user representations for inactive domains, mitigating cross-domain cold start. Experiments on both public and industrial datasets demonstrate consistent gains over strong baselines. In online A/B tests on NetEase Cloud Music, one of China's largest music streaming platforms, CAMAR delivers consistent gains across all three domains in their main traffic scenarios, validating its effectiveness in multi-domain audio recommendation at scale.

**Key innovations (my summary):**

- Multi-domain sequential audio recommendation (songs, playlists, podcasts on music platforms).
- Multi-modal causal disentanglement to separate domain-invariant vs domain-specific factors + remove confounding.
- MDSR across audio domains (Hangzhou Dianzi University + NetEase Cloud Music).

### C6. State Space Attention: Learning Context-Dependent Memory Retention

- **arXiv ID:** `2611.33625v1` · **Primary category:** `cs.LG` · **Categories:** cs.LG, cs.CL · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Ege Çakar, Cengiz Pehlevan
- **Institution / Company:** Harvard University (Department of Statistics; John A. Paulson School of Engineering and Applied Sciences)
- **arXiv link:** https://arxiv.org/abs/2611.33625v1 · **PDF:** https://arxiv.org/pdf/2611.33625v1
- **Comments / venue note:** 36 pages, 3 figures, 37 tables. Code: https://github.com/Ege-Cakar/State-Space-Attention

**Abstract (verbatim content; whitespace normalized):**

> Standard attention's key-value cache grows linearly with context length. Bounding it raises the question of what a sequence model should retain for long-context reasoning. We argue this choice should be learned, and introduce State Space Attention (SSA), which learns to keep a bounded set of past representations and reads them with standard attention. A learned scorer rescores every chunk against newly arriving context and the rest of memory. A fixed-context Transformer is then the special case that always keeps the most recent tokens. We train the scorer and reader jointly, either moving gradually from a differentiable soft weighting of memories to hard retention, or with hard retention from the start. To produce signal for the scorer, we generate supervised samples during training, a technique we call recovery. We compare SSA with recurrent models, bounded-memory attention methods, and full-attention Transformers across retrieval, variable tracking, multi-hop reasoning, and language modeling. On our retrieval and reasoning benchmarks, SSA matches or comes within a few points of full attention on most tasks, far outperforms a Transformer with the same readable budget on every long-context retrieval task we evaluate, and matches or outperforms one with about 4 times that budget, while using constant inference memory. The largest remaining gap to full attention at small language model scale is on RULER. SSA makes a fixed number of tokens useful over a longer context, and since it reads memory with standard attention, we propose that it can be stacked with KV cache eviction methods. We also pretrain and post-train 400M-parameter models and measure how SSA's training and inference costs scale with context length and model size. Together, these experiments examine the capabilities and limitations of learned memory retention for long-context sequence modeling.

**Key innovations (my summary):**

- State Space Attention (SSA): learned, bounded memory retention for long-context sequence modeling.
- Replaces unbounded KV cache with learned scorer choosing which past representations to keep; standard attention reads them.
- Bounded memory + learned context-dependent retention (Harvard).

### C7. From Head to Tail: LLM-Augmented Sequential Recommendation and Trade-off Optimization

- **arXiv ID:** `2611.31052v1` · **Primary category:** `cs.IR` · **Categories:** cs.IR, cs.AI · **Submitted:** 2026-11-23 · **Last updated:** 2026-11-23
- **Authors:** Adeep Hande, Shaghayegh Agah, Neeraj Sharma, Karina Halevy, Sardar Hamidian
- **Institution / Company:** Comcast Applied AI Research; Carnegie Mellon University
- **arXiv link:** https://arxiv.org/abs/2611.31052v1 · **PDF:** https://arxiv.org/pdf/2611.31052v1
- **Comments / venue note:** 7 pages, 4 figures, 7 tables. Accepted at GRAIL 2026: Workshop on Generative, Retrieval-augmented, and Agentic Intelligence for Personalization, held at CIKM 2026

**Abstract (verbatim content; whitespace normalized):**

> Recommender systems exhibit popularity bias, often under-serving long-tail and cold-start items with sparse interaction data. We propose a group-specific data augmentation approach that leverages LLMs to generate synthetic interactions, formulated as a constrained optimization problem, maximizing group-specific NDCG@20 and coverage while bounding overall NDCG@20 degradation within an acceptable threshold. Items are partitioned by interaction frequency to find the optimal augmentation strategy for each group. We further study combining the augmentation across groups simultaneously and find that while individual optimal strategies navigate the multi-group augmentation design, they are not simply additive. We further ablate on the LLM-based augmentation itself, comparing LLM scales, augmentation configuration under token constraints, finding that augmentation quality scales with contextual richness, albeit at a proportionally higher cost. Experiments with SASRec demonstrate the effectiveness of the proposed approach, achieving over 100% and 60% improvement in group-specific NDCG@20 for extreme and regular long-tail items, respectively, on our industrial dataset, and 40%, 25% for MovieLens-32M, while increasing their coverage without significant overall degradation.

**Key innovations (my summary):**

- LLM-augmented sequential recommendation addressing popularity bias / long-tail + cold-start.
- Group-specific data augmentation: LLM generates synthetic interactions; constrained optimization maximizing group-specific NDCG@20 + coverage.
- Trade-off optimization between accuracy and long-tail coverage (Comcast + CMU).

## D. Advertising

### D1. Budget, Readout or Reasoning? Where Small Reasoning Models Lose Value in Auction Bidding

- **arXiv ID:** `2611.34068v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI, cs.CL, econ.GN · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Mahbod Khaleti, Seyed Reza Tavakoli, Baran Hoseini, Alireza Noori, Amir Amini, Koorosh Aslansefat, Marjan Alirezaie, Ali Habibnia
- **Institution / Company:** Dataism Laboratory for Quantitative Finance; Independent researcher; Princeton University; University of Hull; Toronto Metropolitan University; Virginia Tech
- **arXiv link:** https://arxiv.org/abs/2611.34068v1 · **PDF:** https://arxiv.org/pdf/2611.34068v1
- **Comments / venue note:** 19 pages, 2 figures, 23 tables. Code and data: https://github.com/DataismLab/bid-reasoning

**Abstract (verbatim content; whitespace normalized):**

> Ad platforms and marketplaces show bidders a bid landscape, the estimated chance of winning at each candidate bid, and increasingly let agents built on reasoning language models choose the bid. We give six open reasoning models of 4B to 14B parameters such landscapes, with win curves from eBay closing prices and from a simulated advertising market (AuctionNet), and score their bids on held-out auctions against an exact calculator. Because the agent is handed the estimates, the lost value can be split by cause. Two failures belong to the models. They pass over the best option even when the values written in their own trace already rank it first, and their wrong answers lean toward the highest bid on the menu. The lean is about the bid's size, not its place in the list, and it survives sampling. At 768 forced tokens on eBay, under pay-your-bid pricing, the wrong answers cost bidders 7-17% of the surplus the calculator's bids earn. Arithmetic errors are rare. Two further losses come from operator choices. A token cap cuts traces short: allowed to stop on their own within 4,096 tokens, five models recover 91-100% of the calculator's lead over a model that does no reasoning. Asking for the answer while the reasoning block is still open misreads it: closing the block first lifts the weakest model from 42% to 84% on eBay and from 24% to 81% on AuctionNet. Finally, an audit that flags bids disagreeing with the trace's own numbers, and overrides them with the calculator's bid, raises the share of the calculator's lead recovered at 768 forced tokens from 42-85% to 84-100% on eBay under nested cross-validation, and the same reader settings transfer from eBay to AuctionNet.

**Key innovations (my summary):**

- Small reasoning models (4B–14B) as advertising auction bidders given bid landscapes + win curves.
- Decomposes lost value by cause: model failures (skipping best option even when known, etc.) vs budget/readout/reasoning; evaluated vs exact calculator on eBay + AuctionNet simulation.
- 'Budget, readout, or reasoning?' — identifies where small reasoning models lose value in auction bidding.

### D2. Auto-Features: An LLM-Assisted Corpus for Contextual Recognition of Standard and Optional Car Features

- **arXiv ID:** `2611.33974v1` · **Primary category:** `cs.CL` · **Categories:** cs.CL · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Filippos Ventirozos, Ioanna Nteka, Tania Nandy, Peter A. Appleby, Matthew Shardlow
- **Institution / Company:** Manchester Metropolitan University; Autotrader Research Group, Autotrader UK
- **arXiv link:** https://arxiv.org/abs/2611.33974v1 · **PDF:** https://arxiv.org/pdf/2611.33974v1
- **Comments / venue note:** Accepted to Findings of EACL 2027. 18 pages, 8 figures, 10 tables

**Abstract (verbatim content; whitespace normalized):**

> We present Auto-Features, a corpus for detecting a car's standard and optional features in advertisement text, given the feature catalogue of that exact vehicle. Sellers name the same feature in many ways. We therefore cast the task as feature-conditioned, or contextual, named entity recognition: extract the span that expresses one given catalogue feature. An entity-linking view follows from the same output. The corpus has a human-gold layer (430 adverts) from screened annotators and an LLM-silver layer (925 adverts) auto-annotated by a search-grounded LLM. We also contribute the way it was built. Every LLM output is validated, and each kind of failure has its own remedy. Malformed output is patched. Hallucinated content triggers a fresh attempt by a stronger model. Links to features outside the candidate list are dropped and counted (3 in 10,928 records). The LLM annotates alone only after its agreement with human annotators on link verification is comparable to human-human agreement. On advert-disjoint splits, a LoRA-tuned 4B LLM reaches 63.9% span F1 and 76.1% on the entity-linking view. A fine-tuned encoder reaches 59.0% and 74.1%. The margin is widest on catalogue features never seen in training (54.5% vs. 49.0%).

**Key innovations (my summary):**

- Auto-Features corpus for contextual recognition of standard/optional car features in advertisement text given a vehicle catalogue.
- Feature-conditioned named-entity recognition + entity linking; human-gold (430 ads) + LLM-silver (925 ads) layers.
- Human-verified construction + LLM silver labeling; advertising feature extraction (MMU + Autotrader Research Group).

### D3. AdProducer: Towards Agentic Advertising Video Generation

- **arXiv ID:** `2611.31466v1` · **Primary category:** `cs.CV` · **Categories:** cs.CV, cs.AI · **Submitted:** 2026-11-23 · **Last updated:** 2026-11-23
- **Authors:** Kunyang Li, Chaoyang Wang, Mubarak Shah, Yuzhang Shang
- **Institution / Company:** University of Central Florida (Institute of Artificial Intelligence)
- **arXiv link:** https://arxiv.org/abs/2611.31466v1 · **PDF:** https://arxiv.org/pdf/2611.31466v1
- **Comments / venue note:** Project page: https://lky-ang.github.io/AdProducer-page/ Code: https://github.com/lky-ang/AdProducer

**Abstract (verbatim content; whitespace normalized):**

> Recent advances in video generation have made automated advertising production increasingly feasible. However, an effective advertisement must faithfully represent the product and communicate its selling points through compelling visual storytelling, which requires more than visual synthesis: it calls for deeper product understanding and strategic decisions about how to present product value. Crucially, product research and creative design are closely intertwined, as the information gathered about a product determines which features can be faithfully demonstrated and how they should be presented. In this paper, we introduce AdProducer, the first end-to-end agentic framework for advertising video creation, transforming concise creative briefs into finished advertisements. Our multimodal agent autonomously researches products through web and image search and translates its findings into selling-point-driven storyboards that guide a frozen video generator. To achieve this, we develop a dedicated data construction pipeline that yields two training datasets, AdProducer-SFT and AdProducer-RL, and train the agent through supervised fine-tuning followed by reinforcement learning with joint optimization of storyboard- and video-level rewards. We further introduce AdCreation-Bench, comprising 305 advertising briefs across eight domains, with two complementary metrics: PG-Score for product correctness and creative execution, and Ad-Score for overall advertising effectiveness assessed by an independent judge. Experiments demonstrate that AdProducer improves the PG-Score of MiniMax H3 from 17.3 to 51.3 and generalizes to Veo 3.1 without additional training, improving its score from 28.0 to 35.9, with consistent gains in Ad-Score, VideoScore2, and human evaluations. Code, models, and data are released.

**Key innovations (my summary):**

- AdProducer: agentic advertising video generation.
- Agent does product research + creative design + faithful product representation + selling-point strategy, not just visual synthesis.
- Automated ad production with product understanding + faithful demonstration (University of Central Florida).

## E. Games (video-game agents, game AI, game theory / MARL)

### E1. Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds

- **arXiv ID:** `2611.35460v1` · **Primary category:** `cs.CV` · **Categories:** cs.CV, cs.AI · **Submitted:** 2026-11-26 · **Last updated:** 2026-11-26
- **Authors:** Jing Wang, Modi Jin, Shichao Chen
- **Institution / Company:** Nankai University; Institute of Automation, Chinese Academy of Sciences
- **arXiv link:** https://arxiv.org/abs/2611.35460v1 · **PDF:** https://arxiv.org/pdf/2611.35460v1

**Abstract (verbatim content; whitespace normalized):**

> Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides fine-grained supervision across 54 games, 408 checkpoints, and over 24K human reasoning and action records. Building on Game408, we introduce GameHunter. Supervised fine-tuning establishes reasoning and action generation, followed by stage-wise decoupling through action bootstrapping to focus on execution. Local distillation on autonomous trajectories then jointly trains reasoning and actions for sustained coordination. Experiments show that GameHunter outperforms general-purpose models and existing game agents in both task completion rate and action selection accuracy on long-horizon reasoning games. Ablations validate the effectiveness of stage-wise decoupling and local distillation for autonomous trajectory generation.

**Key innovations (my summary):**

- Game408: long-horizon narrative reasoning games; 54 games, 408 checkpoints, 24K+ human reasoning/action annotations.
- Integrate clues, retrieve memories, acquire evidence, advance story via concrete actions; reasoning + execution interdependent under shared outcome signal.
- Benchmark + dataset for deep reasoning in narrative games (Nankai + CASIA).

### E2. Computing Normal-Form Correlated Equilibria in Extensive-Form Games is in PPAD

- **arXiv ID:** `2611.34897v1` · **Primary category:** `cs.GT` · **Categories:** cs.GT, cs.CC · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Vincent Cheval, Florian Horn, Soumyajit Paul, Mahsa Shirmohammadi
- **Institution / Company:** University of Oxford; CNRS, IRIF, France
- **arXiv link:** https://arxiv.org/abs/2611.34897v1 · **PDF:** https://arxiv.org/pdf/2611.34897v1

**Abstract (verbatim content; whitespace normalized):**

> We study the computational complexity of finding any normal-form correlated equilibria (NFCE for short) in the succinct games of extensive-form with perfect recall, which is considered as a major open problem in algorithmic game theory. Our main results place this problem in PPAD for an arbitrary numbers of players. Our second result establishes PPAD-hardness of computing such an NFCE with support size of at most quadratic in the size of the game, even for two-player games. The posed restriction on the support size in PPAD-hardness construction is motivated by our PPAD algorithm, which constructs an NFCE with support size quadratic in the size of the input extensive-form game.

**Key innovations (my summary):**

- Resolves open problem: computing normal-form correlated equilibria (NFCE) in extensive-form perfect-recall games is in PPAD.
- Membership result for succinct EFGs; contrasts Nash vs correlated equilibrium complexity.
- Algorithmic game theory (Oxford + CNRS IRIF).

### E3. Last-Iterate Equilibrium Learning in Symmetric Congestion Games under Semi-Bandit Feedback

- **arXiv ID:** `2611.34861v1` · **Primary category:** `cs.GT` · **Categories:** cs.GT · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Katerina Michou, Marina Kontalexi, Dimitris Fotakis
- **Institution / Company:** National Technical University of Athens; Archimedes/Athena RC
- **arXiv link:** https://arxiv.org/abs/2611.34861v1 · **PDF:** https://arxiv.org/pdf/2611.34861v1
- **Comments / venue note:** 14 pages

**Abstract (verbatim content; whitespace normalized):**

> We study last-iterate learning of mixed Nash equilibria in atomic symmetric congestion games under resource semi-bandit feedback, where players observe both the costs and the loads of their selected resources. For strictly increasing latency functions, the restriction of the potential function to symmetric marginal profiles is strongly convex. However, players' independent stochastic updates need not preserve this symmetry without explicit synchronization. We show that a quadratic consensus penalty makes the potential globally strongly convex while making the symmetric equilibrium the unique minimizer of the transformed potential. We propose a variant of online projected gradient descent that achieves $O(t^{-2/3})$ squared distance to equilibrium and $O(t^{-1/3})$ maximum deviation gain in expectation, for every $t\geq 1$ and for any initialization. The played profile also converges to equilibrium almost surely.

**Key innovations (my summary):**

- Last-iterate learning of mixed Nash in atomic symmetric congestion games under semi-bandit feedback.
- Shows potential restricted to symmetric profiles is strongly convex; adds quadratic consensus penalty to preserve symmetry without synchronization.
- Last-iterate convergence guarantees (NTUA + Archimedes/Athena).

### E4. Kant-Q: A Q-Learning Algorithm for Kantian Equilibrium in Symmetric Markov Games

- **arXiv ID:** `2611.34536v1` · **Primary category:** `cs.LG` · **Categories:** cs.LG, cs.GT · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Rishi Bharadwaj, Sujit Gujar, Yadati Narahari
- **Institution / Company:** Indian Institute of Science (Computer Science and Automation, Bengaluru); International Institute of Information Technology, Hyderabad
- **arXiv link:** https://arxiv.org/abs/2611.34536v1 · **PDF:** https://arxiv.org/pdf/2611.34536v1
- **Comments / venue note:** 12 pages, 3 figures

**Abstract (verbatim content; whitespace normalized):**

> AI agents increasingly interact with one another, and many of these interactions are mixed-motive games, which have posed a persistent challenge for learning algorithms. Most multi-agent reinforcement learning (MARL) algorithms are designed to reach Nash equilibria, yet in many such games these equilibria are Pareto-inefficient. We instead study Kantian equilibria, an economic solution concept in which each agent plays the action it would want all agents to adopt. In symmetric games, this corresponds to an optimal common policy. We propose Kant-Q, a Q-learning algorithm in which each agent learns action profiles where all agents play the same action. Each update is then a sample from a single-agent MDP, so Kant-Q inherits the convergence guarantees of standard Q-learning. We show that every symmetric Markov game has a pure Kantian equilibrium. We also prove that all agents' Q-tables converge to the same limit, whose greedy policy is such an equilibrium, and that greedy play converges whenever the optimal common action is unique at every state. We further show that in a subclass of symmetric monotone games, the Kantian equilibrium is Pareto-efficient among pure strategy profiles and strictly individually rational. Empirically, on the iterated Prisoner's Dilemma and the GovSim fishery with up to 200 agents, Kant-Q learns the Kantian equilibrium, while the baselines underperform. Since copies of the same AI system naturally face one another in symmetric games, these results suggest universalization as a design principle for cooperative AI-AI interaction.

**Key innovations (my summary):**

- Kant-Q: Q-learning for Kantian equilibrium in symmetric Markov games (Pareto-efficient vs Nash).
- Learns common policy all agents share; inherits Q-learning convergence; every symmetric Markov game has pure Kantian equilibrium.
- Greedy convergence under unique optimal common action; Pareto + individually rational in symmetric monotone games.

### E5. The Weak Negotiation Function

- **arXiv ID:** `2611.34442v2` · **Primary category:** `cs.GT` · **Categories:** cs.GT · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-26
- **Authors:** Léonard Brice
- **Institution / Company:** Institute of Science and Technology Austria (ISTA)
- **arXiv link:** https://arxiv.org/abs/2611.34442v2 · **PDF:** https://arxiv.org/pdf/2611.34442v2

**Abstract (verbatim content; whitespace normalized):**

> Subgame-perfect equilibria (SPEs) constitute a refinement of Nash equilibria, where the players are not allowed to resort to non-credible threats to discourage deviations. In graph games equipped with a broad class of objectives, SPEs are captured by a tool called the negotiation function. After giving a quick overview of what has already been achieved using this tool, we define a variant of it: the weak negotiation function. We show that weak SPEs, a standard relaxation of SPEs, can be captured by the weak negotiation function exactly like SPEs are captured by the negotiation function. This characterisation yields a new computational result: deciding whether a given game contains a weak SPE where each player's payoff lies in a given interval is an NP-complete problem if the game has mean-payoff objectives. We also provide a new proof that the same problem in Büchi games is in P. The proofs reuse many arguments from their SPE counterpart, demonstrating the robustness of the tool. We also use the weak negotiation function to present a new proof, significantly shorter than the known one, of the existence of weak SPEs in mean-payoff games. We argue that those new techniques should be reusable in other settings, in particular to prove an open conjecture about the existence of randomised $ε$-SPEs in mean-payoff games.

**Key innovations (my summary):**

- Defines weak negotiation function; captures weak subgame-perfect equilibria (weak SPEs) in graph games.
- Deciding weak SPE with payoff in interval is NP-complete for mean-payoff games; in P for Büchi games.
- Shorter proof of weak-SPE existence in mean-payoff games; techniques reusable (ISTA).

### E6. Tells of a Lying Machine: Analyzing LLM-Generated Strategic Dialogue in Chinese Werewolf

- **arXiv ID:** `2611.33747v1` · **Primary category:** `cs.CL` · **Categories:** cs.CL · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Xian Cui, Gan Yang, Dongqi Han, Han Zhu, Bo Zheng, Jianhui Zheng, Xiaoyong Li
- **Institution / Company:** Not stated on arXiv page 1 (authors listed; no institution disclosed)
- **arXiv link:** https://arxiv.org/abs/2611.33747v1 · **PDF:** https://arxiv.org/pdf/2611.33747v1
- **Comments / venue note:** 23 pages. Xian Cui and Gan Yang contributed equally and share first authorship

**Abstract (verbatim content; whitespace normalized):**

> Social-deduction games give models opposing objectives, but they also give roles different information and speaking obligations. We analyze 5,404 public utterances from 150 Chinese Werewolf games played by 12 models, comparing ordinary wolves with ordinary villagers so that special roles are excluded. Private knowledge and goals still differ, and no utterance is verified as true or false. After model and length adjustment, wolf utterances score higher on both certainty and uncertainty (coefficients +0.074 and +0.072). Emotional intensification has the largest rank-biserial effect (r = .145), but it depends on a single degree marker and correlates weakly with human-rated affect. Three annotators' ratings of 392 utterances show higher wolf scores on four behavioral dimensions, and five LLM judges reach 60.8%-70.2% accuracy on a shared evaluation set. In a generation probe that prompts six models with a wolf identity but a villager speaking goal under fixed public context, certainty (+0.164) and emotional intensification (+0.095) increase. These findings describe role-associated language rather than verified lying, and they argue for explicit comparison groups and lexicon sensitivity checks in game-based deception evaluation. Data and code are available at https://github.com/justinchoi929/Tells-of-a-Lying-Machine

**Key innovations (my summary):**

- Analyzes LLM-generated strategic dialogue in Chinese Werewolf (social deduction); 5,404 utterances, 150 games, 12 models.
- Wolf vs villager comparison; wolves score higher on certainty + uncertainty + emotional intensification (not verified lying); human + LLM-judge eval.
- Deception-style analysis caution: role-associated language ≠ verified deception; needs explicit comparison + lexicon checks. Affiliation not stated.

### E7. Non-manipulability and Approachability Beyond Two-Player Games

- **arXiv ID:** `2611.33562v1` · **Primary category:** `cs.GT` · **Categories:** cs.GT · **Submitted:** 2026-11-25 · **Last updated:** 2026-11-25
- **Authors:** Natalie Collina, Elijah Journey Fullerton, Jingyi Liu, S. Matthew Weinberg
- **Institution / Company:** Massachusetts Institute of Technology; Princeton University
- **arXiv link:** https://arxiv.org/abs/2611.33562v1 · **PDF:** https://arxiv.org/pdf/2611.33562v1

**Abstract (verbatim content; whitespace normalized):**

> We study the problem of guaranteeing non-manipulability and low regret for $n-1$ independent learners in an $n$-player repeated general game with one optimizer. Non-manipulability is a property which guarantees that learning agents can prevent a strategic opponent from exploiting their learning dynamics for its own benefit, while no-regret provides guarantees to a learner with respect to a fixed static benchmark. This problem is well understood in games with a single learner and a single optimizer, where the intersection of non-manipulable and no-regret algorithms is exactly the class of all no-swap regret algorithms. But having multiple independent learners introduces a fundamental constraint: without shared randomness, the learners' joint mixed actions must remain product distributions and individual no-swap regret guarantees need not provide a guarantee of non-manipulability. Our core contributions are as follows. We introduce a set of $n-1$ algorithms that $n-1$ learners can play which individually guarantee sublinear swap regret and, when played in conjunction with each other, jointly guarantee non-manipulability against an optimizer. These algorithms require the computation of a Nash equilibrium at every timestep, and we show that this computational cost is inherent in general games. We construct a reduction from computing Nash in $(n-1)$-player games to finding $n-1$ jointly non-manipulable no-external regret algorithms. Therefore, polynomial time algorithms which guarantee multi-learner non-manipulability in conjunction with no-external regret do not exist unless PPAD $\subseteq$ FBPP. In order to construct these algorithms, we develop new techniques for Blackwell approachability beyond $2$-player games. We provide a general characterization for sets which are approachable by $n-1$ players without correlated randomness.

**Key innovations (my summary):**

- Non-manipulability + low regret for n−1 independent learners in n-player repeated games with one optimizer.
- Beyond two-player: characterize when no-swap⇒non-manipulable needs shared randomness/product; n−1 sublinear-swap + joint non-manipulable algorithms.
- MIT + Princeton; safe MARL vs strategic optimizer.

### E8. Automated Smoke Testing for Multi-ending Game Quests via Large Language Models

- **arXiv ID:** `2611.32089v1` · **Primary category:** `cs.SE` · **Categories:** cs.SE · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Jinyu Cai, Mingyue Zhang, Nianyu Li, Jinglue Xu, Tianshui Li, Jialong Li, Hitoshi Iba, Kenji Tei
- **Institution / Company:** Waseda University; Southwest University; ZGC Laboratory; Sakana AI; University of Tokyo; Institute of Science Tokyo
- **arXiv link:** https://arxiv.org/abs/2611.32089v1 · **PDF:** https://arxiv.org/pdf/2611.32089v1
- **Comments / venue note:** Accepted for publication in IEEE Transactions on Games. Author accepted manuscript

**Abstract (verbatim content; whitespace normalized):**

> Modern game quests are increasingly trending toward high freedom and multiple endings, making their design and testing more complex. Smoke testing in games aims to rapidly validate quest functionality, but existing automated testing approaches face critical limitations when handling quests with branching narratives, and multiple possible endings. These challenges result in insufficient exploration of endings, redundant action sequences, and prohibitively high interaction costs. To address these challenges, we propose EndWeaver, an automated smoke testing framework specifically designed for multi-ending game tasks. EndWeaver leverages LLMs to interpret quest descriptions and game environments, generating high-level methods to guide global exploration, complemented by the generated primitive task sequences for fine-grained planning. By combining this multi-level planning structure with the dynamic construction of state-transition graphs, EndWeaver ensures comprehensive coverage of all possible endings and enables efficient testing. We evaluated EndWeaver on four game environments---Mini RPG, Overcooked Plus, Minecraft, and PySC2 against baseline methods. In all environments, EndWeaver achieved stable quest completion with high reliability, significantly outperforming the baselines. In terms of testing cost, EndWeaver required only a few thousand steps, while baseline methods required millions of steps, all while ensuring comprehensive coverage of all possible quest endings. Ablation studies further demonstrated the critical contributions of each framework component, validating the effectiveness and robustness of our approach.

**Key innovations (my summary):**

- Automated smoke testing for multi-ending game quests via LLMs.
- Handles branching narratives + multiple endings; aims to cover endings + reduce redundant action sequences + interaction cost.
- LLM-driven game-quest smoke testing for QA (Waseda + SWU + ZGC + Sakana AI + UTokyo + Science Tokyo).

### E9. Coding4Games: Can Modern Coding Agents Play Modern Video Games?

- **arXiv ID:** `2611.31974v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Shifang Zhao, Haoyu Wang, Yuyang Yin, Dong Chen, Xingyilang Yin, Yunkang Tao, Honghao Chen, Guangzhi Wang, Yiran Wang, Junfu Pu, Cheng Cheng, Xiaodong Cun, Ying Shan
- **Institution / Company:** Tencent ARC Lab; GVC Lab, Great Bay University; Beijing Jiaotong University; Nanjing University
- **arXiv link:** https://arxiv.org/abs/2611.31974v1 · **PDF:** https://arxiv.org/pdf/2611.31974v1
- **Comments / venue note:** Project Page: https://coding4game.github.io/

**Abstract (verbatim content; whitespace normalized):**

> Games, especially modern AAA games, challenge language models to perceive complex scenes, control actions, and make decisions over long horizons. Existing game benchmarks primarily test language models as computer-use agents that query a language model throughout play, incurring repeated inference cost and, in real-time games, acting while the environment continues to evolve. We ask whether coding agents can learn from game interaction to develop standalone game-playing programs that run without language model inference. We thus introduce Coding4Games, a benchmark for evaluating whether coding agents can develop standalone programs that play modern games through visual observations and standard game inputs. Coding4Games has three defining features: 1) Diverse Modern Games, covering 15 games with diverse visual, strategic, and control demands; 2) Development-Test Separation, in which a coding agent uses a sandbox and the standard player interface to iteratively develop a program, after which the selected program is frozen and independently tested without language-model inference; and 3) Outcome and Process Evaluation, which measures not only game performance and reliability but also how agents use feedback, revise programs, and resolve problems during development. Across 15 games, the best program per game outscores the strongest GUI baseline on 13 and ties it on one. The human player outscores all agents on 10 games. We additionally examine the effects of development budgets. Coding4Games evaluates whether coding agents can turn their understanding of complex interactive environments into programs that work reliably on their own.

**Key innovations (my summary):**

- Coding4Games: modern coding agents play modern video games by writing a standalone game-playing program.
- New paradigm: agent interacts with standard player interface to develop a frozen program; no per-step LLM inference at play time.
- Evaluated across 15 games vs human + GUI-agent baselines (Tencent ARC Lab + GVC/Great Bay + BJTU + NJU).

### E10. Exploring Multi-Player Social Games as Verifiable Training Grounds for Large Language Models

- **arXiv ID:** `2611.31821v1` · **Primary category:** `cs.CL` · **Categories:** cs.CL, cs.AI, cs.LG, cs.MA · **Submitted:** 2026-11-24 · **Last updated:** 2026-11-24
- **Authors:** Keyu He, Michael Li, Jiarui Liu, Mingqian Zheng, Koichi Onoue, Tongshuang Wu, Maarten Sap
- **Institution / Company:** Carnegie Mellon University; Fujitsu Research of America
- **arXiv link:** https://arxiv.org/abs/2611.31821v1 · **PDF:** https://arxiv.org/pdf/2611.31821v1

**Abstract (verbatim content; whitespace normalized):**

> The training of socially intelligent language models often relies on large language model (LLM) judges, which are expensive, noisy, and vulnerable to reward hacking. Multi-player social games offer a natural alternative: they require open-ended communication to coordinate with teammates and infer hidden roles, while their rules provide an objective outcome which can serve as a verifiable reward for training. Using three social games, we explore how much social intelligence Qwen3 models can acquire through supervised fine-tuning (SFT) and reinforcement learning with verifiable rewards (RLVR). Results show that against a much stronger Gemma-3-27B model, SFT and RLVR raise the win rate of Qwen3-4B from 33% to 81% on the three trained games, and from 39% to 54% on three additional held-out games. In contrast, in-context strategies such as prompting improve the win rate of Qwen3-4B by only about 6 pp across the same games we train and evaluate on. Furthermore, we show that the gains from SFT and RLVR hold across the model sizes 1.7B, 4B, and 32B. Qualitative analyses of agent behavior show signs of stronger social intelligence; for example, trained agents tend to share information more openly, check each other's claims against public evidence, and coordinate their votes. More broadly, our results demonstrate that training LLMs on verifiable outcomes in social games can cultivate generalizable social behaviors, which offers a scalable path for building socially intelligent agents.

**Key innovations (my summary):**

- Multi-player social games as verifiable training grounds for LLMs.
- Objective game outcomes replace noisy LLM-judge reward; verifiable RL signal for social intelligence; open-ended communication + hidden-role inference.
- Avoids reward hacking; socially-intelligent LM training (CMU + Fujitsu Research of America).

### E11. Off-the-Shelf Autonomous Agents for Game Playtesting

- **arXiv ID:** `2611.31570v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-23 · **Last updated:** 2026-11-23
- **Authors:** Ayush Maniar, Eryk Banatt
- **Institution / Company:** Riot Games
- **arXiv link:** https://arxiv.org/abs/2611.31570v1 · **PDF:** https://arxiv.org/pdf/2611.31570v1
- **Comments / venue note:** 13 pages, 7 figures

**Abstract (verbatim content; whitespace normalized):**

> In playtesting games, a human operator is typically required to test most gameplay elements. In this work we present Buddy, an autonomous game solving agent which can solve long time horizon objectives in an unseen 3D role-playing game using off-the-shelf language model systems. Buddy will take actions, receive feedback on those actions, and pursue a goal across many turns. No written walkthrough or model training of any kind is required, and we show that this paradigm holds in a novel environment where the agent must discover solutions via exploration rather than recalling them from pretraining. We demonstrate three downstream capabilities: game solving with no provided walkthrough, logging bug tickets for encountered difficulties, and conversion of successful agent traces into scripted hierarchical task networks for regression testing. Unlike existing playtesting solutions, our framework is fully modular: language models and harnesses can be easily swapped out as capabilities improve over time.

**Key innovations (my summary):**

- Buddy: off-the-shelf autonomous agent for game playtesting in an unseen 3D RPG; no training/walkthrough.
- Goal-pursuing multi-turn agent; logs bug tickets; converts successful traces into scripted hierarchical task networks for regression.
- Modular; LLMs/harnesses swappable; playtesting automation (Riot Games).

### E12. AlphaDefect: Expert-Level AI for Slay the Spire 2

- **arXiv ID:** `2611.31076v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI, stat.ML · **Submitted:** 2026-11-23 · **Last updated:** 2026-11-23
- **Authors:** Qiyue Chen, Taian Yu, Junpei Komiyama, Haobo Huang
- **Institution / Company:** AgroParisTech, Université Paris-Saclay; University of New South Wales; Mohamed bin Zayed University of Artificial Intelligence; The Chinese University of Hong Kong
- **arXiv link:** https://arxiv.org/abs/2611.31076v1 · **PDF:** https://arxiv.org/pdf/2611.31076v1

**Abstract (verbatim content; whitespace normalized):**

> Slay the Spire 2 (STS2) is a single-player deck-building game that requires long-term planning under heavy randomness. We present AlphaDefect, an expert-level AI system for STS2: for each character, one network trained with proximal policy optimization (PPO) makes every decision of a run, in combat and outside it. At the highest difficulty, Ascension 10, on two versions of the game current in November 2026 and on test seeds not played in training, AlphaDefect wins 62-77% of runs across six characters with greedy play and 68-80% with test-time search, after 1.3 to 6.7 billion decisions of training per character; runs uploaded by human players of all levels are won 11-20% of the time at the same difficulty. The networks read the game as entity records that identify each card, relic and enemy through a learned embedding and attributes from the game data, together with consequences of public information computed by the engine. Ablations show how much the agent depends on this encoding: without these identities, the network did not win a single run, and without the computed consequences it won 8.3 points fewer. To our knowledge, AlphaDefect is the strongest publicly reported STS2 agent as of November 2026.

**Key innovations (my summary):**

- AlphaDefect: expert-level AI for Slay the Spire 2 (single-player deck-building, heavy randomness, long-horizon).
- One PPO network per character makes every in-combat + out-of-combat decision; entity-record encoding + learned embeddings + engine-computed public consequences.
- Wins 62–77% (greedy) / 68–80% (test-time search) at Ascension 10 vs ~11–20% human baseline; identity + computed-consequence encoding ablations; strongest public STS2 agent as of Nov 2026.

### E13. GameDojo: Benchmarking Real-Time Interactive Agents in Video Games

- **arXiv ID:** `2611.30771v1` · **Primary category:** `cs.AI` · **Categories:** cs.AI · **Submitted:** 2026-11-23 · **Last updated:** 2026-11-23
- **Authors:** Kuan Zhang, Zhihao Yang, Yukun Chen, Xingyilang Yin, Mingyu Ouyang, Yue Su, Xiangnan Wu, Jiaming Li, Longze Chen, Run Luo, Zirong Chen, Lu Wang, Yiming Li
- **Institution / Company:** Tsinghua University; University of the Chinese Academy of Sciences; University of Macau; National University of Singapore; University of Hong Kong
- **arXiv link:** https://arxiv.org/abs/2611.30771v1 · **PDF:** https://arxiv.org/pdf/2611.30771v1
- **Comments / venue note:** 28 pages. Project page: https://gamedojo-benchmark.github.io/ , and code: https://github.com/THUSI-Lab/GameDojo

**Abstract (verbatim content; whitespace normalized):**

> Interactive intelligence requires agents to act on observations and adapt to the consequences of actions. Studying these abilities calls for diverse, challenging tasks under controlled conditions. We introduce GameDojo, a controllable interactive gameplay benchmark of 120 boss encounters across 20 games for evaluating model capabilities, learning algorithms, and agent harnesses. Coding agents reconstruct the environments and write gameplay scripts, producing GameDojo-Data with 600 hours of gameplay trajectories. Experiments reveal substantial challenges for frontier models, especially in real-time interaction. Training on GameDojo-Data brings GameDojo-4B to frontier performance, with the strongest real-time performance. We also find joint training improves individual tasks, and learned policies transfer across bosses. Together, these findings establish GameDojo as a challenging and valuable interactive gameplay benchmark for the community. Our project page is at https://gamedojo-benchmark.github.io/ , and our code is at https://github.com/THUSI-Lab/GameDojo .

**Key innovations (my summary):**

- GameDojo: controllable real-time interactive gameplay benchmark; 120 boss encounters across 20 games.
- GameDojo-Data: 600h high-quality trajectories auto-collected via coding agents + scripts.
- Frontier models struggle in real-time interaction; training on data → GameDojo-4B ~frontier; joint training + transfer across bosses.

## F. CTR (Click-Through Rate)

**No strictly-recent CTR-prediction paper found in the window (2026-11-23 → 2026-11-30).**

- All keyword sweeps (`click-through`, `click through`, `CTR prediction`, `ad click`, `advertising`, `computational advertising`, `online advertising`) returned 0 in-window matches; no in-window `cs.IR` paper in this scan is a CTR-prediction model paper.
- Closest *in-window* advertising-adjacent item: **Budget, Readout or Reasoning? Where Small Reasoning Models Lose Value in Auction Bidding** (2611.34068v1) — LLM bidders on ad-auction bid landscapes (uses win/click-style win-probability curves but is not a CTR-prediction model). See section D1.
- Freshest CTR model paper overall (context only, **outside** this window, not re-verified in this scan): *DNA: Unlocking Depth Scaling in CTR Models*, arXiv `2611.25659v1`, submitted 2026-11-19.
