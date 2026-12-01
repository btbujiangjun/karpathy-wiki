---
title: Conference Digest 2026-12-01
type: synthesis
created: 2026-12-01
updated: 2026-12-01
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2026-12-01

> **Scope.** Curated, not exhaustive. Searched arXiv Export API and conference/venue tags for ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, RecSys 2025, plus recent papers in AI/LLMs, recommendation, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, and benchmarks. Focus labs requested: Google DeepMind, OpenAI, Meta AI, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon.
>
> **Method.** `websearch` is unavailable in this environment; used `https://export.arxiv.org/api/query` with `sortBy=submittedDate`, `sortOrder=descending`, venue queries `all:"<Venue> <Year>"`, topic queries, and top-lab queries. arXiv `journal_ref`, `comment`, `arxiv:affiliation`, title, authors, abstract, categories, `published`, `updated`, `arxiv:doi`, and PDF links were inspected. Not every official proceedings page was fetched; conference status is arXiv-reported unless a `journal_ref` says otherwise.
>
> **Honesty.** Numbers below are author-reported from abstracts/metadata; no full-text reproduction or independent metric verification. Comparison with prior methods is included when stated in the abstract or clearly implied; otherwise marked not available. Affiliation is best-effort. arXiv often omits `arxiv:affiliation`; unknown affiliation is marked `not stated in arXiv metadata`, not inferred from names. Chinese titles are translations, not original Chinese titles from authors. This page uses English body text because sources are English arXiv papers; structural keys stay English per wiki schema.
>
> **Preference file active:** repo-root `EXTEND.md`; BM25 not triggered for this scheduled synthesis; no `raw/` changes.

## Category map

| Category | Coverage in this digest |
|---|---|
| AI / LLMs | `Training with Honeypots`, `FiRE`, `Faithful in Steps`, `RECLAIM`, `CLIP-FMoE`, `RPO`, `SelFusion`, `KernelEvolve`, `SepLRM`, `Predicting Program Exit Code... (PrEx)` |
| Recommendation systems | `UniDot`, `OMEGA`, `RankGraph`, `SepLRM`, `Generative Archetype-Grounded Item Representations`, `MCLMR`, `Alibaba International E-commerce Product Search Competition`, `Pinterest relevance assessment`, `TaskBridge`, `KUAISHOU Explorer LLM-Rec Challenge`, `GReF`, `MARC`, `eBay View Item`, `KernelEvolve` |
| Advertising | `Less Traffic, Better Outcomes`, `AHBid`, `RAVEN++`, `RankGraph` (users/posts/ads graph in source); `KernelEvolve` (DLRM); `OMEGA` not ads-specific |
| CTR | `UniDot`; `SepLRM`; `KernelEvolve` (DLRM); no strict-window CTR-only paper selected here; freshest explicit CTR in sibling scan noted below |
| Games | No game-RL/game-benchmark paper selected in this conference digest; `RECLAIM` is ML reproduction, `Same Papers...` is peer review; see sibling `game-rl-daily` / `arxiv-daily` for game coverage |
| Code execution prediction | `SWE-InfraBench`; `RECLAIM`; `Predicting Program Exit Code with LLMs and Programming Language Semantics (PrEx)`; `KernelEvolve` (kernel code); scanned `Readie`, `RESTOR`, `FeatureArc`, `V3AST-Bench` not all included |
| Agent systems | `Faithful in Steps`, `WorldAgen`, `RECLAIM`, `ASpec`, `KernelEvolve`, `SWE-InfraBench`, `RAVEN++` (active RL, not necessarily agent system), `MARC` |
| Generative models | `CLIP-FMoE`, `SpeeDiff`, `Streaming4D`, `SelFusion`, `OMEGA`, `GReF`, `Summarisation preference learning`, `RAVEN++` |
| Sequential modeling | `UniDot`, `OMEGA`, `Generative Archetype-Grounded Item Representations`, `SepLRM`, `RankGraph`, `DREAM`, `Streaming4D`, `GReF` |
| Benchmarks | `FiRE`, `Proactive Defense Benchmark`, `RECLAIM`, `SWE-InfraBench`, `Same Papers, Different Verdicts`, `Alibaba International E-commerce Product Search Competition`, `PrEx`, `Pinterest relevance assessment`, `Adaptive Sparsity Optimization` |

## Conference/venue digest

### ICML 2026

#### 1. Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks
- **Title (English + Chinese):** Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks / 蜜罐训练：重塑大语言模型在对抗攻击下的失败方式
- **Authors:** Samuel Simko, Punya Syon Pandey, Zhijing Jin, Bernhard Schölkopf
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ICML 2026; arXiv `journal_ref`: Proceedings of the 43rd International Conference on Machine Learning, PMLR 306:113257-113285, 2026; comment `ICML 2026`
- **arXiv / PDF link:** https://arxiv.org/abs/2611.37917v1 ; PDF https://arxiv.org/pdf/2611.37917v1
- **Category:** AI / LLM safety; adversarial attacks; benchmark-style training signal
- **Problem background:** Automated red-teaming usually measures attack success rate (ASR), implicitly assuming judge-detected violations equal actionable real-world harm. Safety judges are imperfect; harmful-but-low-actionability outputs are treated same as dangerous outputs.
- **Methodology:** Construct honeypot responses that are frequently flagged harmful by automated judges but provide limited real-world operational value; treat them as hard negatives in safety training. Goal is not only to block harmful outputs but to shape model failure modes so that when defenses fail, outputs are less actionable.
- **Key innovations:** (1) honeypot-style safety training; (2) reshape failure mode toward reduced-actionability outputs; (3) complement ASR-based evaluation by reducing real-world impact and frequency of harmful failures. Source: author abstract; my synthesis not independent verification.
- **Comparison with prior methods:** Prior red-teaming focuses on ASR; this adds safety training that targets actionability of failure, not just violation rate. Full quantitative comparison not available in abstract; see paper for tables.
- **Abstract (author):** Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-actionability outputs rather than highly actionable harm. Inspired by honeypots in computer security, we construct responses that are frequently flagged as harmful by automated judges yet provide limited real-world operational value, and treat them as hard negatives in the safety training pipeline. Our findings show that shaping how models fail under attack can improve overall safety by reducing both the real-world impact and the frequency of harmful failures, and serves as a practical complement to ASR-based evaluations. Our code is available at https://github.com/samuelsimko/training_with_honeypots.
- **Experimental results with numbers:** No numeric table in abstract; author reports safety improves by reducing real-world impact and frequency of harmful failures. Code: https://github.com/samuelsimko/training_with_honeypots . Not independently reproduced.

#### 2. FiRE: Fine-grained Ranking Evaluation for Machine Translation
- **Title (English + Chinese):** FiRE: Fine-grained Ranking Evaluation for Machine Translation / FiRE：机器翻译的细粒度排序评估
- **Authors:** Wenyang Gao, Yinghao Yang, Xi Jin, Jing Li, Yue Zhang
- **Affiliation (company/institution):** Zhejiang University; School of Engineering, Westlake University; Sichuan Lan-bridge Information Technology Co., Ltd. (arXiv `arxiv:affiliation`; per-author mapping not always clear); note Wenyang Gao has Zhejiang University + Westlake University, Jing Li has Sichuan Lan-bridge, Yue Zhang has Westlake University in arXiv HTML
- **Venue/conference:** ICML 2026; comment `accepted at ICML 2026`; 25 pages, 5 figures
- **arXiv / PDF link:** https://arxiv.org/abs/2611.30168v1 ; PDF https://arxiv.org/pdf/2611.30168v1 ; code https://github.com/wygao8/FiRE-MT
- **Category:** benchmarks; machine translation; LLM-as-judge
- **Problem background:** Existing MT evaluation gives coarse overall ranking or is misaligned with human preference; reference-free evaluation lacks interpretable fine-grained feedback. Human-level MT needs subtle error detection.
- **Methodology:** Use off-the-shelf LLMs for criterion-driven pairwise comparison across faithfulness, fluency, and consistency of style; synthesize criterion-level judgments into overall decision. Construct first human-annotated reference-free benchmark for fine-grained ranking evaluation. Aggregation: count criteria favoring A vs B; tie-break lexicographically faithfulness→fluency→style; all ties→E.
- **Key innovations:** (1) criterion-conditioned reference-free pairwise evaluation; (2) three complementary dimensions; (3) new human-annotated benchmark; (4) overall decision synthesis; (5) analysis of LLM evaluator position and self-enhancement bias and tied cases. Source: author abstract + arXiv HTML.
- **Comparison with prior methods:** Outperforms regression-based metrics (e.g. xCOMET, COMET-Kiwi, MetricX-24-XXL, KIWI-XL/XXL) and error-analysis metrics (M-MAD, GEMBA-MQM) in human agreement; outperforms holistic pairwise ranking and `DeepSeek-R1-Direct-Rank`. Compared with MT-Ranker-Base/Large/XXL; FiRE more stable under order swap in reported experiments.
- **Abstract (author):** Developing reliable machine translation (MT) systems hinges on our ability to distinguish superior translations from inferior ones. However, existing evaluation paradigms, whether limited to coarse overall rankings or misaligned with human preferences, fail to deliver interpretable, fine-grained feedback in reference-free settings. We present a Fine-Grained Ranking Evaluation method (FiRE) that leverages off-the-shelf large language models to perform criterion-driven pairwise comparison across three complementary dimensions: faithfulness, fluency, and consistency of style, instead of producing a single holistic judgment. To enable rigorous meta-evaluation of evaluation paradigms in the absence of any suitable testbed, we construct the first human-annotated, reference-free benchmark for fine-grained ranking evaluation, achieving substantial inter-annotator agreement. Through meta-evaluation on this benchmark and existing MQM datasets, FiRE demonstrably outperforms regression-based and error-analysis metrics in aligning with human comparative judgments, while providing more informative insights into translation quality. Finally, our examination of LLM evaluator biases (position and self-enhancement) and their handling of tied cases offers guidance for more nuanced MT evaluation. Code and benchmark resources are available at https://github.com/wygao8/FiRE-MT.
- **Experimental results with numbers:** Benchmark: two directions en→zh and ru→zh; 1,600 data points per direction; 12,800 total annotations; κ=0.57–0.81; 3-annotator 3-class. FiRE+DeepSeek-R1: faithfulness 64.8–72.5%, fluency 68.7–77.9%, style 61.4–66.3%; overall 65.3% en→zh, 70.1% ru→zh. en→zh KIWI-XL 60.4, KIWI-XXL 61.4, XCOMET-XL 56.5, XCOMET-XXL 55.7, MetricX-24-XXL 61.6; ru→zh KIWI-XL 58.2, KIWI-XXL 61.2, XCOMET-XL 57.4, XCOMET-XXL 58.0, MetricX-24-XXL 67.1. FiRE DeepSeek-R1-Direct-Rank 64.3→65.3, FiRE 65.3→65.9 after swap en→zh; ru→zh direct 66.7, FiRE 70.1→64.6 after swap but synthesized overall stable. Position consistency average ~65.6%/67.4%/65.6%. QwQ-FiRE external MQM: he→en overall 69.6, ja→zh 72.4, en→de 66.3. (Author-reported; not reproduced.)

#### 3. Proactive Defense Benchmark against Deepfake Generation
- **Title (English + Chinese):** Proactive Defense Benchmark against Deepfake Generation / 面向 Deepfake 生成的主动防御基准
- **Authors:** Joonhyuk Baek, Wonjune Seo, Jae-yun Kim, Saerom Park, Hoki Kim
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ICML 2026; arXiv `journal_ref`: Proceedings of the 43rd International Conference on Machine Learning (ICML 2026), PMLR 306:5144-5178, 2026; `Accepted at ICML 2026`; 35 pages, 13 figures
- **arXiv / PDF link:** https://arxiv.org/abs/2611.27253v1 ; PDF https://arxiv.org/pdf/2611.27253v1
- **Category:** benchmarks; generative models; deepfake defense
- **Problem background:** Proactive defenses against deepfakes lack unified evaluation; fair comparison impossible; vulnerabilities masked. Metrics disagree.
- **Methodology:** Comprehensive benchmark assessing disruption, robustness, transferability across pixel, perceptual, identity metrics.
- **Key innovations:** Unified protocol; evaluate disruption + robustness + transferability; reveal orthogonal fidelity vs identity axes; identify trade-off. Source: author abstract.
- **Comparison with prior methods:** Prior proactive defenses evaluated ad hoc; this adds unified benchmark; reveals fidelity/identity trade-off; prior individual metric reliance can conflict. Numeric prior-method tables not in abstract; see paper.
- **Abstract (author):** Despite the proliferation of proactive defenses against deepfakes, the lack of a unified evaluation protocol precludes fair comparison and masks critical vulnerabilities. To bridge this gap, we present the first comprehensive benchmark that systematically assesses disruption, robustness, and transferability encompassing pixel, perceptual, and identity metrics. Our extensive analysis reveals that fidelity and identity metrics capture orthogonal performance axes, often leading to conflicting interpretations when relied upon individually. Furthermore, we identify a fundamental trade-off where pea...
- **Experimental results with numbers:** Abstract truncated in arXiv metadata (`...pea...`); no numeric results in abstract. Full paper has extensive analysis; not independently reproduced. Honest truncation flagged.

### AAAI 2026

#### 4. Faithful in Steps: Improving Generalization and Citation in RAG via Query Decomposition
- **Title (English + Chinese):** Faithful in Steps: Improving Generalization and Citation in RAG via Query Decomposition / 逐步保真：通过查询分解改进 RAG 的泛化与引用
- **Authors:** Yue Liu, Zhongying Ru, Shimin Di, Jipeng Zhang, Ruiyuan Zhang, Xiaofang Zhou
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** AAAI 2026; `Accepted by AAAI 2026`
- **arXiv / PDF link:** https://arxiv.org/abs/2611.15538v1 ; PDF https://arxiv.org/pdf/2611.15538v1
- **Category:** agent systems; RAG; generalization; citation
- **Problem background:** RAG mitigates hallucinations but attributable RAG (RAGQ) with quotes degrades on multi-hop reasoning and multi-modal understanding; suffers over-citation, implicit entity identification failure, poor generalization.
- **Methodology:** QDRAG framework using query decomposition to improve generalization and citation. Source abstract notes `QDRA...` truncated; full method details in paper.
- **Key innovations:** Query decomposition for RAGQ; improve verifiability/trustworthiness; target over-citation, implicit entity identification, multi-hop/multimodal generalization. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Existing RAGQs have significant degradation on multi-hop/multimodal; QDRAG proposed to outperform/mitigate; numeric comparison not in truncated abstract; see paper.
- **Abstract (author):** Retrieval-augment generation is a prevalent strategy to mitigate hallucinations of LLMs. The attributable RAG (RAGQ) generates quotes for its answers. The quotes indicate which input contexts support the RAG to derive the answers, enhancing the answer's verifiability and trustworthiness. However, existing RAGQs exhibit significant degradation when dealing with questions that require multi-hop reasoning and multi-modal understanding, suffering from over-citation, implicit entity identification failure, and poor generalization. In this paper, we propose a novel RAGQ framework, namely QDRAG. QDRA...
- **Experimental results with numbers:** No numeric results in arXiv abstract; abstract truncated. Honest truncation flagged; not independently reproduced.

#### 5. Privacy in Context Is Being Overlooked in the Age of General-Purpose LLMs
- **Title (English + Chinese):** Privacy in Context Is Being Overlooked in the Age of General-Purpose LLMs / 语境隐私在通用大语言模型时代被忽视
- **Authors:** Prakhar Ganesh, Yash More, Marco Romanelli, Ferdinando Fioretto, Golnoosh Farnadi
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** AAAI 2026 workshop; `Accepted at Personalization in the Era of Large Foundation Models Workshop @ AAAI 2026`; not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2610.29925v1 ; PDF https://arxiv.org/pdf/2610.29925v1
- **Category:** AI / LLM safety; privacy; personalization
- **Problem background:** Users use one general-purpose system across contexts; unified privacy approach overlooks contextual nature of privacy; unified framework misleading; false sense of security.
- **Methodology:** Position paper arguing contextual privacy; source abstract truncated; no new algorithm fully shown in abstract.
- **Key innovations:** Critique one-size-fits-all prompt privacy; emphasize context; caution against false security. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Critiques unified frameworks; prior work drifting toward unified privacy; no numeric comparison in abstract.
- **Abstract (author):** As large language models (LLMs) continue to grow in scope and capability, privacy concerns are on the rise. Since users increasingly interact with a single general-purpose system across many distinct contexts, there is a natural tendency to pursue a one-size-fits-all solution to privacy. Unfortunately, this overlooks a crucial insight from decades of privacy research: privacy is inherently contextual. In this paper, we argue that existing work in prompt privacy is drifting toward attempts to design a unified framework, which is highly misleading and can foster a false sense of security. Furth...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 6. WorldAgen: Unified State-Action Prediction with Test-Time World Model Training
- **Title (English + Chinese):** WorldAgen: Unified State-Action Prediction with Test-Time World Model Training / WorldAgen：具有测试时世界模型训练的统一状态-动作预测
- **Authors:** Chi Wan, Kangrui Wang, Yuan Si, Pingyue Zhang, Manling Li
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** AAAI 2026; `Accepted to AAAI 2026`
- **arXiv / PDF link:** https://arxiv.org/abs/2609.08162v1 ; PDF https://arxiv.org/pdf/2609.08162v1
- **Category:** agent systems; world models; VLA; test-time training
- **Problem background:** Vision-language-action models struggle when world dynamics shift; prior world modeling + action prediction relies on static pretraining; no active adaptation at deployment; unseen scenarios fail.
- **Methodology:** Unified framework jointly learning world modeling + action prediction; Test-Time Training (TTT) to adapt; source abstract truncated; full details in paper.
- **Key innovations:** Unified state-action prediction + test-time world model training; active adaptation; improve VLA in shifted dynamics. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior VLA/world-model methods rely on static datasets; no active deployment adaptation; WorldAgen adds TTT; numeric comparison not in truncated abstract.
- **Abstract (author):** How can vision-language-action (VLA) models adapt to new environments where world dynamics shift? While recent research has combined world modeling and action prediction to improve VLA performance, existing methods largely rely on pretraining on static datasets, without mechanisms for active adaptation at deployment time. As a result, these models often fail to generalize when deployed in unseen scenarios with novel object configurations or dynamics. We present WorldAgen, a unified framework that jointly learns world modeling and action prediction while enabling Test-Time Training (TTT) to ada...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### NeurIPS 2025

#### 7. RECLAIM: Can Agents Reproduce the Claims of Machine Learning Papers?
- **Title (English + Chinese):** RECLAIM: Can Agents Reproduce the Claims of Machine Learning Papers? / RECLAIM：智能体能否复现机器学习论文的主张？
- **Authors:** Mithil Salunkhe, Haochen Ding, Samridhi Verma, Volodymyr Kindratenko
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** NeurIPS 2025; comment `87 pages, 51 figures, 14 tables`; arXiv `published` 2026-09-23 but venue says NeurIPS 2025; benchmark of 100 NeurIPS 2025 papers
- **arXiv / PDF link:** https://arxiv.org/abs/2609.28850v1 ; PDF https://arxiv.org/pdf/2609.28850v1
- **Category:** agent systems; benchmarks; reproducibility; code execution
- **Problem background:** Reproducing ML paper involves installing software, debugging, running experiments; AI agents increasingly do this; unclear if agents can reproduce claims.
- **Methodology:** Benchmark of 100 NeurIPS 2025 papers; rebuildable yearly; fix result to reproduce, success criteria, GPU-hour budget; agent uses paper + author releases; difficulty tier based on releases. `Run-tier` releases include code/data/weights; `Retrain...` truncated. Source abstract truncated.
- **Key innovations:** Fixed-result reproduction; explicit success criteria; GPU-hour budget; rebuildable benchmark; release-based difficulty tiers. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Unlike task-level SWE/code benchmarks, evaluates full ML paper reproduction; prior no standardized budget/success; numeric agent results not in truncated abstract; see paper.
- **Abstract (author):** Reproducing a machine learning paper involves most research steps, from installing software and debugging to running experiments, work that AI agents increasingly do. We introduce RECLAIM, a benchmark of 100 NeurIPS 2025 papers that can be rebuilt yearly from new conferences. For each paper we fix in advance the result to reproduce, what counts as a successful reproduction, and a GPU-hour budget. An agent must reproduce that result using the paper and whatever its authors released. What the authors released decides the difficulty tier. Run-tier releases include code, data, and weights; Retrain...
- **Experimental results with numbers:** 100 papers; GPU-hour budget; difficulty tiers; no agent score in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 8. SWE-InfraBench: Evaluating Language Models on Cloud Infrastructure Code
- **Title (English + Chinese):** SWE-InfraBench: Evaluating Language Models on Cloud Infrastructure Code / SWE-InfraBench：评估大语言模型的云基础设施代码能力
- **Authors:** Natalia Tarasova, Enrique Balp-Straffon, Aleksei Iancheruk, Yevhenii Sielskyi, Nikita Kozodoi, Liam H. Byrne, Jack Butler, Dayuan Jiang, Marcin Czelej, Andrew Ang, Yash Shah, Roi Blanco, Sergei Ivanov
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** NeurIPS 2025 Workshop on Evaluating the Evolving LLM Lifecycle; `Accepted to NeurIPS 2025 Workshop...`; not main NeurIPS 2025 track
- **arXiv / PDF link:** https://arxiv.org/abs/2606.05249v1 ; PDF https://arxiv.org/pdf/2606.05249v1
- **Category:** code execution prediction; code generation; benchmarks; cloud infrastructure
- **Problem background:** LLMs good at SE but IaC capability underexplored; existing IaC benchmarks focus declarative Terraform and whole-codebase generation; enterprise uses incremental edits.
- **Methodology:** Benchmark reflecting incremental code edits in enterprise development; source abstract truncated; full method in paper.
- **Key innovations:** Cloud infrastructure code evaluation; incremental editing vs whole-codebase generation; not only Terraform/declarative. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Existing IaC benchmarks predominantly declarative Terraform/from-scratch; this targets incremental enterprise edits; numeric comparison not in truncated abstract.
- **Abstract (author):** Building infrastructure-as-code (IaC) in cloud computing is a critical task, underpinning the reliability, scalability, and security of modern software systems. Despite the remarkable progress of large language models (LLMs) in software engineering -- demonstrated across many dedicated benchmarks -- their capabilities in developing IaC remain underexplored. Unlike existing IaC benchmarks that predominantly center on declarative paradigms such as Terraform and involve generating entire codebases from scratch, our benchmark reflects the incremental code edits common in enterprise development wit...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 9. Progress Reward Model for Reinforcement Learning via Large Language Models
- **Title (English + Chinese):** Progress Reward Model for Reinforcement Learning via Large Language Models / 基于大语言模型的强化学习进展奖励模型
- **Authors:** Xiuhui Zhang, Ning Gao, Xingyu Jiang, Yihui Chen, Yuheng Pan, Mohan Zhang, Yue Deng
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** NeurIPS 2025; arXiv `journal_ref`: Advances in Neural Information Processing Systems 38, 100745-100772 (2025); `Published at NeurIPS 2025`; 20 pages, 10 figures; PDF link DOI https://doi.org/10.52202/085713-3370
- **arXiv / PDF link:** https://arxiv.org/abs/2610.22056v1 ; PDF https://doi.org/10.52202/085713-3370
- **Category:** agent systems; reinforcement learning; reward modeling
- **Problem background:** Traditional RL struggles long-horizon sparse rewards. LLMs can help task planning/reward generation. Planning-based needs predefined skill libraries and doesn't optimize low-level control; reward-based needs human feedback/exhaustive search.
- **Methodology:** Progress Reward Model for RL (PRM4RL) using LLMs; source abstract truncated; no low-level details in abstract.
- **Key innovations:** LLM-based progress reward model; reduce need predefined skills/human feedback/exhaustive search; target long-term sparse reward RL. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Compared to planning-based and reward-based LLM-RL; no predefined skill libraries; reduces human feedback/search; numeric comparison not in truncated abstract.
- **Abstract (author):** Traditional reinforcement learning (RL) algorithms face significant limitations in handling long-term tasks with sparse rewards. Recent advancements have leveraged large language models (LLMs) to enhance RL by utilizing their world knowledge for task planning and reward generation. However, planning-based approaches often depend on pre-defined skill libraries and fail to optimize low-level control policies, while reward-based methods require extensive human feedback or exhaustive searching due to the complexity of tasks. In this paper, we propose the Progress Reward Model for RL (PRM4RL), a no...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### ICLR 2026

#### 10. CLIP-FMoE: Scalable CLIP via Fused Mixture-of-Experts with Enforced Specialization
- **Title (English + Chinese):** CLIP-FMoE: Scalable CLIP via Fused Mixture-of-Experts with Enforced Specialization / CLIP-FMoE：通过融合专家混合与强制专业化实现可扩展 CLIP
- **Authors:** Luong Tran, Lan-Cuong Nguyen, Huynh Dang Nguyen, Dat Nguyen Cong, Dung D. Le, Van Nguyen
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ICLR 2026 Poster; `ICLR 2026 Poster`
- **arXiv / PDF link:** https://arxiv.org/abs/2611.30233v1 ; PDF https://arxiv.org/pdf/2611.30233v1
- **Category:** generative models; CLIP; MoE; zero-shot
- **Problem background:** MoE scales models but CLIP MoE adaptations have computational overhead in sequential training and zero-shot degradation.
- **Methodology:** Integrate MoE into CLIP fine-tuning; Isolated Constrained Contrastive Learning; train specialized experts on cluster-... truncated. Fused Mixture-of-Experts + enforced specialization. Source abstract truncated.
- **Key innovations:** CLIP + fused MoE; enforced specialization; reduce sequential training overhead; preserve zero-shot capabilities. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior CLIP MoE adaptations suffer computational overhead + zero-shot degradation; CLIP-FMoE addresses; numeric comparison not in truncated abstract.
- **Abstract (author):** Mixture-of-Experts (MoE) architectures have emerged as a promising approach for scaling deep learning models while maintaining computational efficiency. However, existing MoE adaptations for Contrastive Language-Image Pre-training (CLIP) models suffer from significant computational overhead during sequential training and degradation of zero-shot capabilities. To address these limitations, we propose CLIP-FMoE, a novel approach that integrates MoE architecture into CLIP fine-tuning. Our method uses Isolated Constrained Contrastive Learning, a pipeline that trains specialized experts on cluster-...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 11. Automated Stateful Specialization for Adaptive Agent Systems
- **Title (English + Chinese):** Automated Stateful Specialization for Adaptive Agent Systems / 自适应智能体系统的自动化有状态专业化
- **Authors:** Myan Vu, Harrish Ayyanar, Jiang Pang, Anwiketh Reddy, Mayank Goel
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ICLR 2026; `Accepted at ICLR 2026`; 24 pages, 8 figures
- **arXiv / PDF link:** https://arxiv.org/abs/2611.01870v1 ; PDF https://arxiv.org/pdf/2611.01870v1
- **Category:** agent systems; adaptive agents; evolutionary search
- **Problem background:** Automated agent design produces static workflows lacking adaptability or per-query optimizers preventing accumulation of deep agent-level expertise.
- **Methodology:** ASpec framework; stateful teams of specialist agents accumulate knowledge; reconfigure for novel tasks without human intervention; autonomously discover specialist archetypes via evolutionary search; cultivate experience... truncated.
- **Key innovations:** Stateful specialist teams; full agent lifecycle management; evolutionary archetype discovery; no-human reconfiguration; knowledge accumulation. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior static workflows vs per-query optimizers; ASpec reconciles; numeric comparison not in truncated abstract.
- **Abstract (author):** Current automated agent design frameworks produce either static workflows that lack adaptability or per-query optimizers that prevent the accumulation of deep, agent-level task expertise. We propose a new direction that reconciles these paradigms: creating stateful teams of specialist agents that accumulate knowledge over time and can be reconfigured for novel tasks entirely without human intervention. To this end, we introduce ASpec, a framework that manages this full agent lifecycle by first autonomously discovering specialist archetypes via evolutionary search and then cultivating their exp...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 12. Same Papers, Different Verdicts: Tracing Version Drift in LLM Peer Review
- **Title (English + Chinese):** Same Papers, Different Verdicts: Tracing Version Drift in LLM Peer Review / 同一篇论文，不同裁决：追踪 LLM 同行评审中的版本漂移
- **Authors:** Jizhou Guo
- **Affiliation (company/institution):** not stated in arXiv metadata; paper evaluates models from OpenAI, Google, Anthropic but affiliation of author not in structured metadata
- **Venue/conference:** ICLR 2026; comment says results of registered tests needing ICLR 2027 decisions will be added after 16 December 2026; note date caveat
- **arXiv / PDF link:** https://arxiv.org/abs/2611.20608v1 ; PDF https://arxiv.org/pdf/2611.20608v1
- **Category:** benchmarks; LLM evaluation; peer review; version drift
- **Problem background:** Venues/benchmarks read LLM review scores as measurements; providers replace models monthly; model version drift can change verdicts.
- **Methodology:** Audit 20 frontier models from OpenAI, Google, Anthropic on ICLR 2027 submissions under review; pre-registered tests; compare earlier vs later model versions. Note `published` arXiv 2026-11-16; venue ICLR 2026; registered tests after 16 Dec 2026 pending.
- **Key innovations:** Version-drift audit; registered tests; measure accept-side shifts; no paper moving up in paired comparisons reported. Source: author abstract.
- **Comparison with prior methods:** Prior LLM review evaluation often uses fixed model; this varies model version; no claim ICLR 2026 vs 2027 note aside; numeric below.
- **Abstract (author):** Venues and benchmarks read LLM review scores as measurements of a paper, while providers replace their models within months. We audit twenty frontier models from OpenAI, Google and Anthropic on ICLR 2027 submissions while they were under review, with tests registered before the decisions. Between an earlier and a later version of Claude Opus and of Gemini, the share of papers placed on the accept side falls by 52 and 53 percentage points on 183 and 60 randomly drawn submissions, and by 43 to 79 points in six further paired comparisons, with no paper moving up in any of them. Stating a 30% acce...[truncated in arXiv metadata; see source]
- **Experimental results with numbers:** 20 frontier models; Claude Opus version drop 52 percentage points on 183 submissions; Gemini version drop 53 percentage points on 60 submissions; six further paired comparisons 43–79 points; no paper moving up; `Stating a 30% acce...` truncated. Registered tests needing ICLR 2027 decisions after 2026-12-16; not independently reproduced.

### KDD 2026

#### 13. UniDot: A Unified Network for Sequence Modeling and Feature Interaction in Large-scale Recommendation
- **Title (English + Chinese):** UniDot: A Unified Network for Sequence Modeling and Feature Interaction in Large-scale Recommendation / UniDot：大规模推荐中序列建模与特征交互的统一网络
- **Authors:** Rongcheng Lin, Yan Sun, Jamey Zhang, Guanglei Xiong, Ivan Ji, Xianjie Chen, Shujian Bu
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** KDD 2026 UniRec Workshop; `KDD 2026 UniRec Workshop`; not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2608.16797v1 ; PDF https://arxiv.org/pdf/2608.16797v1
- **Category:** sequential modeling; recommendation systems; CTR; feature interaction
- **Problem background:** Industrial recommenders have feature-interaction models and sequential models that evolved separately; production couples loosely; post-click conversion prediction.
- **Methodology:** UniDot unified architecture from factorization-machine view; embedding inner product same primitive as attention query·key; unify feature interaction + sequence modeling. Source abstract truncated.
- **Key innovations:** FM/attention dot-product unification; unified sequence + feature interaction; post-click conversion; production recommendation. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior feature-interaction vs sequential families loosely coupled; UniDot unifies; no numeric table in truncated abstract.
- **Abstract (author):** Industrial recommenders rely on two model families that have evolved largely independently: feature-interaction models over multi-field user/item features, and sequential models over user-behavior histories. Production systems couple them only loosely. To unify the two, we present UniDot, a novel architecture for post-click conversion prediction built from the factorization-machine (FM) point of view: the embedding inner product---which powers collaborative filtering and lets a recommender generalize to unseen user--item pairs---is the same primitive as attention's query dot key scoring, so a ...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 14. Less Traffic, Better Outcomes: Competition-Aware Request Dispatch in Real-Time Ad Exchanges
- **Title (English + Chinese):** Less Traffic, Better Outcomes: Competition-Aware Request Dispatch in Real-Time Ad Exchanges / 流量更少，结果更好：实时广告交易所中的竞争感知请求分发
- **Authors:** Jonaid Shianifar, Blaz Mramor, Fangda Zou, Matthieu C. Martin, Xingsheng Guo, Zhihua Zhu, Rong Zhou, Bichen Shi
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** AdKDD 2026 workshop co-located with KDD 2026; `Accepted for presentation at AdKDD 2026...`; not KDD main track
- **arXiv / PDF link:** https://arxiv.org/abs/2608.03705v1 ; PDF https://arxiv.org/pdf/2608.03705v1
- **Category:** advertising; real-time bidding; auction; request dispatch
- **Problem background:** RTB ad exchanges forward nearly all requests to DSPs though only small fraction receive bids; over-distribution weakens auction outcomes; DSPs throttle under compute/budget; limited bidding capacity underused.
- **Methodology:** Competition-aware request dispatch; distributional bid prediction; probabilistic forwarding per request per DSP; per-DSP thresholds adapted over time via lightweight policy optimization; decide forward or not.
- **Key innovations:** Not forwarding all requests; distributional bid prediction; probabilistic per-DSP dispatch; adaptive thresholds. Source: author abstract.
- **Comparison with prior methods:** Prior RTB forwards nearly all; DSP throttling; reduces traffic while improving outcomes; numeric tables not in truncated abstract.
- **Abstract (author):** Real-time bidding (RTB) ad exchanges typically forward nearly all incoming requests to demand-side platforms (DSPs), even though only a small fraction receive bids. This over-distribution weakens auction outcomes: DSPs throttle participation under compute and budget constraints, reducing the effective use of limited bidding capacity. We present a competition-aware request dispatch framework that uses distributional bid prediction and probabilistic forwarding to decide whether each request should be sent to each DSP. The system adapts per-DSP thresholds over time through lightweight policy opti...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 15. Collaborative Memory Augmentation for Generative Recommendation
- **Title (English + Chinese):** Collaborative Memory Augmentation for Generative Recommendation / 生成式推荐的协作记忆增强
- **Authors:** Enze Liu, Zhen Tian, Wayne Xin Zhao
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** KDD 2026 Research Track; `Accepted by KDD 2026 Research Track`
- **arXiv / PDF link:** https://arxiv.org/abs/2608.01315v1 ; PDF https://arxiv.org/pdf/2608.01315v1
- **Category:** generative recommendation; sequential modeling; recommendation systems
- **Problem background:** Generative recommendation models item transitions seq2seq; existing GR focuses individual user sequences in constrained parametric space; no explicit cross-user collaborative signals.
- **Methodology:** OMEGA collaborative memory augmentation; bridge implicit parametric knowledge + explicit collaborative signals; latent context... truncated. Source abstract truncated.
- **Key innovations:** OMEGA; collaborative memory; explicit cross-user signals; generative recommendation. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior GR individual sequence + internal parametric; OMEGA adds collaborative memory; numeric comparison not in truncated abstract.
- **Abstract (author):** Generative Recommendation (GR) has exhibited great potential by modeling item transitions as a sequence-to-sequence task. Despite the success of GR, existing frameworks primarily focus on modeling individual user sequences within a constrained internal parametric space, failing to explicitly leverage cross-user collaborative signals. To address this issue, we propose \textbf{OMEGA}, a cOllaborative MEmory augmentation framework for Generative recommendAtion. OMEGA bridges the gap between implicit parametric knowledge and explicit collaborative signals. We first introduce a latent context compr...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### CVPR 2026

#### 16. DREAM: Dual-Memory Reasoning for Anticipatory 3D Perception in Autonomous Driving
- **Title (English + Chinese):** DREAM: Dual-Memory Reasoning for Anticipatory 3D Perception in Autonomous Driving / DREAM：自动驾驶中用于前瞻性 3D 感知的双记忆推理
- **Authors:** Sriram Mandalika, Athira Nambiar
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** CVPR 2026 Workshop; `CVPR 2026 Workshop`; not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2611.29753v1 ; PDF https://arxiv.org/pdf/2611.29753v1
- **Category:** general AI; autonomous driving; 3D perception; sequential modeling
- **Problem background:** Frame-centric LiDAR semantic segmentation discards past context; occlusions, sparse observations, recurring failure patterns; dynamic scenes reduce robustness.
- **Methodology:** DREAM dual-memory REAsoning framework; continual LiDAR semantic segmentation; experience-driven anticipatory perception; two memories... truncated.
- **Key innovations:** Dual-memory; continual LiDAR semantic segmentation; anticipatory process. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior frame-centric independent scan processing; DREAM retains context/experience; numeric comparison not in truncated abstract.
- **Abstract (author):** Autonomous driving systems must not only interpret the current scene but also anticipate perceptual challenges such as occlusions, sparse observations, and recurring failure patterns. However, most existing LiDAR semantic segmentation methods operate in a frame-centric manner, processing each scan independently and discarding past contextual experience, which limits robustness under dynamic scene changes. We propose DREAM, a Dual-memory REAsoning framework for continual LiDAR seMantic segmentation that reframes perception as an experience-driven and anticipatory process. DREAM maintains two co...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 17. SpeeDiff: Scalable Pixel-Anchored End-to-End Latent Diffusion Model
- **Title (English + Chinese):** SpeeDiff: Scalable Pixel-Anchored End-to-End Latent Diffusion Model / SpeeDiff：可扩展的像素锚定端到端潜在扩散模型
- **Authors:** Bingliang Zhang, Wenda Chu, Yizhuo Li, Linjie Yang, Yisong Yue, Katherine L. Bouman, Yang Song, Qiushan Guo
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** CVPR 2026; arXiv `journal_ref`: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026, pp. 35893-35903; `Accepted to CVPR 2026`; 29 pages, 17 figures, 14 tables
- **arXiv / PDF link:** https://arxiv.org/abs/2610.36419v1 ; PDF https://arxiv.org/pdf/2610.36419v1
- **Category:** generative models; latent diffusion
- **Problem background:** Conventional latent diffusion uses pretrained frozen VAE two-stage training; end-to-end naive joint training causes latent-space collapse; convergence.
- **Methodology:** Scalable Pixel-anchored End-to-end Diffusion (SpeeDiff); jointly train VAE + diffusion from scratch; prevent latent collapse; diffusion loss guides VAE encoder; pixel-anchored latent; source abstract truncated. 
- **Key innovations:** Joint VAE+diffusion training; pixel-anchored end-to-end latent diffusion; collapse prevention; faster convergence potential. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Conventional two-stage pretrained frozen VAE; naive end-to-end degrades; SpeeDiff addresses; no numeric table in truncated abstract.
- **Abstract (author):** We present Scalable Pixel-anchored End-to-end Diffusion (SpeeDiff), a latent diffusion method that jointly trains the VAE and the diffusion model from scratch. In principle, joint training allows the diffusion loss gradient to directly guide the VAE encoder, encouraging the formation of a generation-friendly latent space and potentially yielding faster convergence than the conventional two-stage approach with a pretrained frozen VAE. However, a naive end-to-end implementation severely degrades performance, as unrestricted backpropagation of the diffusion loss leads to latent space collapse. Ou...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 18. Streaming4D: Accelerate 4D World Models via Block-wise Video Generation and Incremental Reconstruction
- **Title (English + Chinese):** Streaming4D: Accelerate 4D World Models via Block-wise Video Generation and Incremental Reconstruction / Streaming4D：通过分块视频生成与增量重建加速 4D 世界模型
- **Authors:** Xiaoyan Liu, Jiaxin Liu, Kangrui Li, Sifan Zhou
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** CVPR 2026 4DV Workshop; `Accepted by CVPR 2026 4DV Workshop`; not main track; version v2
- **arXiv / PDF link:** https://arxiv.org/abs/2609.00610v2 ; PDF https://arxiv.org/pdf/2609.00610v2
- **Category:** generative models; 4D world models; sequential modeling
- **Problem background:** Sequential decoupling: generate video then reconstruct 3D; high interaction latency; not real-time interactive.
- **Methodology:** Tightly coupled synchronous pipeline; block-wise autoregressive video generation + incremental 3D reconstruction; generate temporal video blocks + immediately reconstruct complete blocks. Source abstract truncated.
- **Key innovations:** Block-wise streaming; synchronous generation+reconstruction; reduce interaction latency. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Traditional frame-by-frame + delayed geometry recovery; Streaming4D couples; no numeric table in truncated abstract.
- **Abstract (author):** Current 4D generation paradigms are often bottlenecked by a sequential decoupling design: video is generated first, followed by 3D reconstruction, leading to high interaction latency. This limits applications in interactive real-time scenarios. To this end, we propose \textbf{Streaming4D}, a tightly coupled synchronous pipeline that integrates block-wise autoregressive video generation with incremental 3D reconstruction. Unlike traditional frame-by-frame emission and delayed geometry recovery, Streaming4D generates temporal video blocks and immediately triggers reconstruction for each complete...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### ACL 2026

#### 19. Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking
- **Title (English + Chinese):** Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking / 高效学习是否推理：用于自适应思考的根 token 策略优化
- **Authors:** Taehyeon Kim, Hyunsoo Lee, Youngsoo Jang, Moontae Lee
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ACL 2026 Oral; `ACL 2026 Oral`
- **arXiv / PDF link:** https://arxiv.org/abs/2610.17767v1 ; PDF https://arxiv.org/pdf/2610.17767v1
- **Category:** AI / LLMs; reasoning; RL; efficiency
- **Problem background:** Large reasoning models externalize explicit reasoning traces; overthinking; uniform heavy computation across varying difficulty; expensive training; limited recipes.
- **Methodology:** RPO Root-token Policy Optimization; model self-determines when to reason; source abstract truncated. 
- **Key innovations:** Root-token policy optimization; adaptive thinking; reduce overthinking; not rely on opaque routing; open-source mechanism. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Proprietary models mitigate via opaque routing; open-source lack efficient mechanism; RPO internalizes adaptive reasoning; numeric comparison not in truncated abstract.
- **Abstract (author):** Large reasoning models (LRMs) achieve strong performance by externalizing explicit reasoning traces before producing the answer, yet suffer from overthinking challenge that allocates uniformly heavy computation to queries of varying difficulty. While proprietary models mitigate this via opaque routing, open-source LRMs still lack an efficient mechanism to internalize adaptive reasoning due to both expensive training cost and limited disclosure of training recipes. In response, we introduce RPO (Root-token Policy Optimization), a framework that enables LRMs to self-determine when to reason by t...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 20. SelFusion: Self-distillation for Diffusion Language Models
- **Title (English + Chinese):** SelFusion: Self-distillation for Diffusion Language Models / SelFusion：扩散语言模型的自蒸馏
- **Authors:** Hyeongsoo Lim, Jinyoung Kim, Eunseo Seo, Minho Jang, Jiwon Yoon
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ACL 2026 main conference; arXiv `journal_ref`: Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (ACL 2026), pages 22077-22089, 2026; PDF https://doi.org/10.18653/v1/2026.acl-long.1008
- **arXiv / PDF link:** https://arxiv.org/abs/2608.22898v1 ; PDF https://doi.org/10.18653/v1/2026.acl-long.1008
- **Category:** generative models; diffusion language models; distillation
- **Problem background:** Diffusion language models reduce autoregressive latency but generation quality degraded; conventional KD marginal or harmful.
- **Methodology:** SelFusion self-distillation for DLMs; no external teacher; two... truncated. Source abstract truncated.
- **Key innovations:** Self-distillation without external teacher; improve DLM quality; reduce AR latency. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Naive conventional KD marginal/degrades; SelFusion; prior DLM vs AR latency/quality; no numeric table in truncated abstract.
- **Abstract (author):** Diffusion language models (DLMs) alleviate the inherent latency bottleneck of autoregressive (AR) large language models (LLMs), but their degraded generation quality limits practical applicability. Although knowledge distillation (KD) can be a promising direction for improving performance, we empirically find that naively applying conventional KD yields only marginal gains, or even degrades generation quality. Based on these observations, we propose a novel self-distillation framework for DLMs, namely SelFusion. To enable effective KD without an external teacher model, SelFusion performs two f...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 21. Evidence-Aligned Entity Verification for Hallucination Detection in Retrieval-Augmented Generation
- **Title (English + Chinese):** Evidence-Aligned Entity Verification for Hallucination Detection in Retrieval-Augmented Generation / 用于检索增强生成幻觉检测的证据对齐实体验证
- **Authors:** Runsong Jia, Zhen Fang, Mengjia Wu, Jie Lu, Yi Zhang
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** ACL 2026; `ACL 2026`; PDF https://doi.org/10.18653/v1/2026.findings-acl.1477 ; Findings? PDF DOI says findings-acl; arXiv comment `ACL 2026`
- **arXiv / PDF link:** https://arxiv.org/abs/2609.08267v1 ; PDF https://doi.org/10.18653/v1/2026.findings-acl.1477
- **Category:** benchmarks; RAG; hallucination detection
- **Problem background:** Hallucination detection relies on internal uncertainty/self-consistency/pretrained knowledge; outdated/coverage; RAG retrieves but need verify evidence alignment; entities.
- **Methodology:** Evidence-aligned entity verification for hallucination detection in RAG; source abstract truncated.
- **Key innovations:** Evidence-aligned entity verification; use retrieved context; target factual accuracy. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior internal-signal methods; RAG plus verification; no numeric table in truncated abstract.
- **Abstract (author):** Hallucination detection is crucial for large language models (LLMs), as hallucinated content creates significant barriers in applications requiring factual accuracy. Current detection methods mainly depend on internal signals like uncertainty and self-consistency checks, using the model's pre-trained knowledge to identify unreliable outputs. However, pre-trained knowledge may become outdated and has coverage limitations, especially for specialized or recent information. To address these limitations, retrieval-augmented generation (RAG) has emerged as a promising solution by retrieving relevant...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### EMNLP 2025

#### 22. Refined Assessment for Translation Evaluation: Rethinking Machine Translation Evaluation in the Era of Human-Level Systems
- **Title (English + Chinese):** Refined Assessment for Translation Evaluation: Rethinking Machine Translation Evaluation in the Era of Human-Level Systems / 精细评估翻译评价：重新思考人类水平系统时代的机器翻译评估
- **Authors:** Dmitry Popov, Vladislav Negodin, Ekaterina Enikeeva, Iana Matrosova, Nikolay Karpachev, Max Ryabinin
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** Findings of EMNLP 2025; arXiv `journal_ref`: Findings of the Association for Computational Linguistics: EMNLP 2025, pp. 22079-22095 (2025); 17 pages; PDF https://doi.org/10.18653/v1/2025.findings-emnlp.1203
- **arXiv / PDF link:** https://arxiv.org/abs/2610.33749v1 ; PDF https://doi.org/10.18653/v1/2025.findings-emnlp.1203
- **Category:** benchmarks; machine translation; human evaluation
- **Problem background:** Human-level MT traditional metrics can't detect subtle errors; MQM/ESA inconsistencies variable expertise, complex categories, coarse severity, accuracy bias over fluency, time constraints.
- **Methodology:** RATE protocol; streamlined error taxonomy; expanded severity; multidimensional scoring accuracy+fluency; high-quality dataset human evals English-Russian WMT24 professional linguists; expert assessments without time pressure. Dataset https://huggingface.co/datasets/yandex/wmt24-en-ru-rate
- **Key innovations:** RATE; professional linguists; no time pressure; streamlined taxonomy; expanded severity; balance accuracy/fluency. Source: author abstract.
- **Comparison with prior methods:** Critiques MQM/ESA; expert no-time vs standard evaluations differ; SOTA MT may surpass human accuracy but lag fluency; accuracy-biased metrics hide; no numeric table in abstract beyond protocol.
- **Abstract (author):** As machine translation systems approach human-level quality, traditional evaluation methodologies struggle to detect subtle translation errors. We critically examine limitations in current gold-standard approaches (MQM and ESA), including inconsistencies from variable annotator expertise, excessive categorization complexity, coarse severity granularity, accuracy bias over fluency, and time constraints. To address this issue, we introduce a high-quality dataset consisting of human evaluations for English-Russian translations from WMT24, created by professional linguists. We show that expert assessments without time pressure yield substantially different results from standard evaluations. To enable consistent and rich annotation by these experts, we developed the RATE (Refined Assessment for Translation Evaluation) protocol. RATE provides a streamlined error taxonomy, expanded severity ratings, and multidimensional scoring balancing accuracy and fluency, facilitating deeper analysis of MT outputs. Our analysis, powered by this expert dataset, reveals that state-of-the-art MT systems may have surpassed human translations in accuracy while still lagging in fluency - a critical distinction obscured by existing accuracy-biased metrics. Our findings highlight that advancing MT evaluation requires not only better protocols but crucially, high-quality annotations from skilled linguists.
- **Experimental results with numbers:** No numeric metric table in abstract; qualitative claim SOTA accuracy > human but fluency lag; dataset size not in abstract. Not independently reproduced.

#### 23. Optimising Factual Consistency in Summarisation via Preference Learning from Multiple Imperfect Metrics
- **Title (English + Chinese):** Optimising Factual Consistency in Summarisation via Preference Learning from Multiple Imperfect Metrics / 通过来自多个不完美指标的偏好学习优化摘要的事实一致性
- **Authors:** Yuxuan Ye, Raul Santos-Rodriguez, Edwin Simpson
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** EMNLP 2025 Findings; `EMNLP 2025 Findings`; PDF https://doi.org/10.18653/v1/2025.findings-emnlp.940
- **arXiv / PDF link:** https://arxiv.org/abs/2605.26840v1 ; PDF https://doi.org/10.18653/v1/2025.findings-emnlp.940
- **Category:** generative models; summarisation; preference learning; benchmarks
- **Problem background:** RL with evaluation metrics as rewards; factual consistency metrics underdeveloped; individual factuality metrics unreliable.
- **Methodology:** Automated training pipeline aggregating scores from different weak metrics; map scores to preferences; filter high-disagreement cases; generate lexically similar summary pairs varying decoding to learn factual differences; no complex reward shaping; source-only preference dataset. 
- **Key innovations:** Multiple imperfect metric aggregation; preference filtering; lexical pair generation; no external source docs needed. Source: author abstract.
- **Comparison with prior methods:** Individual metrics unreliable; combination captures diverse errors; avoids complex reward shaping; smaller models can match larger factuality; no numeric table in abstract.
- **Abstract (author):** Reinforcement learning with evaluation metrics as rewards is widely used to enhance specific capabilities of language models. However, for tasks such as factually consistent summarisation, existing metrics remain underdeveloped, limiting their effectiveness as signals for shaping model behaviour.While individual factuality metrics are unreliable, their combination can more effectively capture diverse factual errors. We leverage this insight to introduce an automated training pipeline that improves factual consistency in summaries by aggregating scores from different weak metrics. Our approach avoids the need for complex reward shaping by mapping scores to preferences and filtering out cases with high disagreement between metrics. For each source document, we generate lexically similar summary pairs by varying decoding strategies, enabling the model to learn from factual differences caused by subtle lexical differences. This approach constructs a high-quality preference dataset using only source documents.Experiments demonstrate consistent factuality gains across models, ranging from early encoder-decoder architectures to modern large language models, with smaller models reaching comparable factuality to larger ones.
- **Experimental results with numbers:** No numeric table in abstract; qualitative consistent gains across encoder-decoder + LLMs; smaller models comparable factuality to larger. Not independently reproduced.

#### 24. RAVEN++: Pinpointing Fine-Grained Violations in Advertisement Videos with Active Reinforcement Reasoning
- **Title (English + Chinese):** RAVEN++: Pinpointing Fine-Grained Violations in Advertisement Videos with Active Reinforcement Reasoning / RAVEN++：用主动强化推理定位广告视频中的细粒度违规
- **Authors:** Deyi Ji, Yuekui Yang, Liqun Liu, Peng Shu, Haiyang Wu, Shaogang Tang, Xudong Chen, Shaoping Ma, Tianrun Chen, Lanyun Zhu
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification; EMNLP 2025 Oral Industry Track suggests industry but no structured affiliation
- **Venue/conference:** EMNLP 2025 Oral, Industry Track; `EMNLP 2025 (Oral, Industry Track)`
- **arXiv / PDF link:** https://arxiv.org/abs/2511.19168v1 ; PDF https://arxiv.org/pdf/2511.19168v1
- **Category:** advertising; video moderation; active RL; generative/AI reasoning
- **Problem background:** Video ad moderation complex; fine-grained violation localization; explainability; generalization; prior RAVEN coarse detection.
- **Methodology:** RAVEN++; Active Reinforcement Learning adapts training to difficulty; hierarchical reward functions + reasoning distillation; progressive multi-stage training knowledge injection + curriculum passive RL + active RL.
- **Key innovations:** Three innovations: active RL; fine-grained violation understanding; progressive multi-stage training. Source: author abstract.
- **Comparison with prior methods:** Prior RAVEN coarse-grained; outperforms general-purpose LLMs + specialized RAVEN in fine-grained understanding, reasoning, generalization; public + proprietary; offline + online A/B. Source abstract; numeric tables not included.
- **Abstract (author):** Advertising (Ad) is a cornerstone of the digital economy, yet the moderation of video advertisements remains a significant challenge due to their complexity and the need for precise violation localization. While recent advancements, such as the RAVEN model, have improved coarse-grained violation detection, critical gaps persist in fine-grained understanding, explainability, and generalization. To address these limitations, we propose RAVEN++, a novel framework that introduces three key innovations: 1) Active Reinforcement Learning (RL), which dynamically adapts training to samples of varying difficulty; 2) Fine-Grained Violation Understanding, achieved through hierarchical reward functions and reasoning distillation; and 3) Progressive Multi-Stage Training, which systematically combines knowledge injection, curriculum-based passive RL, and active RL. Extensive experiments on both public and proprietary datasets, on both offline scenarios and online deployed A/B Testing, demonstrate that RAVEN++ outperforms general-purpose LLMs and specialized models like RAVEN in terms of fine-grained violation understanding, reasoning capabilities, and generalization ability.
- **Experimental results with numbers:** No numeric table in abstract; qualitative offline + online A/B improvement; not independently reproduced.

### SIGIR 2026

#### 25. TaskBridge: Technical Report for SIGIR 2026 eCommerce Challenge
- **Title (English + Chinese):** TaskBridge: Technical Report for SIGIR 2026 eCommerce Challenge / TaskBridge：SIGIR 2026 电商挑战赛技术报告
- **Authors:** Zhiheng Fu, Yupeng Hu, Zixu Li, Zhiwei Chen, Qinlei Huang, Shaokun Wang, Han Liu, Fan Liu, Weili Guan, Liqiang Nie
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** SIGIR 2026 eCommerce Challenge @ SIGIR 2026 eCom Workshop; `Technical Report on the First-Place Solution for eCommerce Challenge...`; workshop, not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2610.37231v1 ; PDF https://arxiv.org/pdf/2610.37231v1
- **Category:** recommendation systems; benchmarks; query reformulation; eCommerce
- **Problem background:** SIGIR 2026 eCommerce Challenge query reformulation task-oriented queries→product retrieval + BM25; lexical gap; preserve intent; adapt number reformulations Automatic/Interactive protocols.
- **Methodology:** TaskBridge catalog-anchored framework; Catalog Semantic Anchoring; Unified Five-Candidate Rewriting; Protocol-Aware Selection; source abstract truncated.
- **Key innovations:** Catalog anchoring; five-candidate rewriting; protocol-aware selection; first-place solution. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior lexical-gap query reformulation; catalog anchoring; protocol adaptation; no numeric table in truncated abstract.
- **Abstract (author):** The SIGIR 2026 eCommerce Challenge Query Reformulation Task evaluates the reformulation of task-oriented queries into expressions suitable for product retrieval, followed by BM25-based retrieval. These queries often imply product needs through activity-level semantics, creating a lexical gap with catalog descriptions. Systems must preserve task intent while adapting the number of reformulations to the Automatic and Interactive protocols. We propose TaskBridge, a catalog-anchored framework comprising Catalog Semantic Anchoring, Unified Five-Candidate Rewriting, and Protocol-Aware Selection. It ...
- **Experimental results with numbers:** First-place; no numeric metric in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 26. KUAISHOU Explorer LLM-Rec Challenge 2026: Reasoning Generative Recommendation
- **Title (English + Chinese):** KUAISHOU Explorer LLM-Rec Challenge 2026: Reasoning Generative Recommendation / 快手 KUAISHOU Explorer LLM-Rec Challenge 2026：推理生成式推荐
- **Authors:** Jiangxia Cao, Hao Peng, Wenlong Xu, Jiaxin Deng, Zhixin Ling, Xingmei Wang, Kun Shang, Can Tang, Zhihuai Cai, Jun Du, Fang Su, Xiaojuan Liu, Yiling Li, Chenglong Yu, Chongling Rao, Haixuan Gao, Haitao Xu, Jian Liang, Ruiming Tang, Chenglong Chu, Guohong Mu, Honghui Bao, Hui Wang, Jialong Chen, Jiao Ou, Muhao Wei, Peng Zhang, Renpu Liu, Ruochen Yang, Shugui Liu, Xinqi Jin, Yan Sun, Yifan Wang, Yingzhi He, Yufei Ye, Yusen Huo, Tingkuo Wang, Jihong Zhang, Lanxi Zhu, Pengyuan Liu, Zhipeng Yi, Luankang Zhang, Hang Lv, Xuyang Zhi, Tianyu Li, Bintao Wu, Chuang Ou, Siyue Su, Ziyuan Wang, Yuliang Sun, Baiyan Che, Feiyang Xu, Shiwen Zhang, Shiteng Cao, Chongcong Jiang, Yuan Fang, Xiangwu Yang, Hao Deng, Zijian Du, Pengxun Wang, Xiaoming Wang, Shun Qin, Yingqi Song, Tianyi Li, Naixiao Peng, Chenyu Zhou, Qiliang Jiang, Quan Zheng, Cheng Jin, Siying Zeng, Hongjia Xu, Junwu Hu, Teng Fu, Zhengkang Mei, Haijun Yu, Kai Li, Shengyang Zhou, Zhijia Wei, Siyi Xiong, Bo Liu, Zichun Guo, Zhubin Han, Jinpeng Fu, Bingqian Liu, Yuyi Wang, Yu Liu, Qinghai Tan, Ruijie Zhou, Zhuohang Li, Zhijia Zhong, Xiangnan He, Jirong Wen, Min Zhang, Wenwu Ou, Peng Jiang, Han Li, Kaiqiao Zhan, Yanan Niu, Lantao Hu, Kun Gai
- **Affiliation (company/institution):** Kuaishou (challenge organizer); paper title `KUAISHOU`; many authors; no structured `arxiv:affiliation` list in API; affiliation not individually verified
- **Venue/conference:** KUAISHOU Explorer LLM-Rec Challenge 2026 @ SIGIR 2026; `KUAISHOU Explorer LLM-Rec Challenge 2026...`; workshop/challenge, not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2609.39828v1 ; PDF https://arxiv.org/pdf/2609.39828v1
- **Category:** recommendation systems; generative recommendation; sequential modeling; LLM-Rec
- **Problem background:** Generative recommendation attracting industrial/academic interest; LLM surge; Semantic ID OneRec/OneRec-V2 deployed; scaling autoregressive next-item prediction.
- **Methodology:** Build on OneRec; explore OneRec-Think, OpenOneRec... truncated. Source abstract truncated. Full method in paper.
- **Key innovations:** Semantic ID based OneRec/OneRec-V2; autoregressive next-item; scaling; OneRec-Think/OpenOneRec... note truncated. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Building on OneRec/OneRec-V2 success; further models OneRec-Think/OpenOneRec; no numeric table in truncated abstract. Not independently reproduced.
- **Abstract (author):** Generative recommendation, has been attracted a surge of attentions in industrial and academic research community, towards to build more smart system to build next-generation recommender. Under the significant developing wave of large language model, our team have been developed Semantic ID based OneRec/OneRec-V2. These models have been widely deployed in production and demonstrate the scaling potential of the autoregressive next-item prediction paradigm for industrial recommender systems. Building on the success of OneRec, we further explored a series of models, including OneRec-Think, OpenOn...[truncated in arXiv metadata; see source]
- **Experimental results with numbers:** Production deployment claim; scaling claim; no numeric result in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 27. Adaptive Sparsity Optimization with Learnable Soft Top-K and Per-Term Thresholding for Efficient Retrieval
- **Title (English + Chinese):** Adaptive Sparsity Optimization with Learnable Soft Top-K and Per-Term Thresholding for Efficient Retrieval / 用于高效检索的可学习 Soft Top-K 与逐词阈值自适应稀疏优化
- **Authors:** Wentai Xie, Parker Carlson, Shanxiu He, Tao Yang
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** SIGIR 2026; arXiv `journal_ref`: Proc. SIGIR '26 (2026) 2072-2083; `Accepted at SIGIR 2026`; PDF https://doi.org/10.1145/3805712.3809625
- **arXiv / PDF link:** https://arxiv.org/abs/2610.02572v1 ; PDF https://doi.org/10.1145/3805712.3809625
- **Category:** retrieval; sequential? no; neural sparse retrieval; efficiency
- **Problem background:** LLM semantic term expansion neural sparse retrieval; learned models + sparsification still long doc/query vectors; LLM vocab huge; retrieval time/space.
- **Methodology:** Optimize sparsity via learnable soft top-K + per-term thresholding + FLOPs regularization; increase query/document sparsity; source abstract truncated.
- **Key innovations:** Learnable soft top-K; per-term thresholding; FLOPs regularization; efficient retrieval. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior sparsification still long vectors; this synergistic adaptive; no numeric table in truncated abstract.
- **Abstract (author):** Recent work on neural sparse retrieval has demonstrated strong relevance by leveraging Large Language Models (LLMs) for semantic term expansion. However, learned models paired with previous sparsification techniques still yield overly long document and query vectors partly due to a large LLM vocabulary, imposing a serious challenge to retrieval time and space efficiency. This paper proposes a scheme for optimizing model sparsity through a synergy of adaptive strategies, including learnable soft top-K, per-term thresholding, and FLOPs regularization to increase the sparsity of query and documen...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### WWW 2026

#### 28. Generative Archetype-Grounded Item Representations for Sequential Recommendation
- **Title (English + Chinese):** Generative Archetype-Grounded Item Representations for Sequential Recommendation / 用于序列推荐的生成式原型锚定物品表示
- **Authors:** Yifan Li, Jiahong Liu, Xinni Zhang, Hao Chen, Yankai Chen, Wenhao Yu, Jianting Chen, Irwin King
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** WWW 2026 Oral; `Accepted by WWW 2026 (Oral)`; PDF https://doi.org/10.1145/3774904.3792587
- **arXiv / PDF link:** https://arxiv.org/abs/2606.11023v1 ; PDF https://doi.org/10.1145/3774904.3792587
- **Category:** sequential modeling; recommendation systems; item representations; LLM
- **Problem background:** Sequential recommendation next interaction; item representation bottleneck; static LLM attributes; semantic-behavior gap; target audiences define item identity.
- **Methodology:** Generative archetype-grounded item representations; source abstract truncated. 
- **Key innovations:** Generative archetypes; target audience grounding; bridge semantic + behavioral. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior static LLM encoding fixed attributes; semantic space not reflect behavior; this adds archetype + target audience; no numeric table in truncated abstract.
- **Abstract (author):** Sequential recommendation aims to predict users' next interaction with items by analyzing their historical behavior. However, the limited quality of item representations remains a critical bottleneck. While pre-trained large language models (LLMs) can provide rich semantic representations, existing approaches only rely on static encoding of fixed attributes, overlooking the crucial role of target audiences in defining item identity. Moreover, the semantic space struggles to reflect actual user behavior, resulting in a significant gap between semantic representations and behavioral patterns. To...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 29. MCLMR: A Model-Agnostic Causal Learning Framework for Multi-Behavior Recommendation
- **Title (English + Chinese):** MCLMR: A Model-Agnostic Causal Learning Framework for Multi-Behavior Recommendation / MCLMR：面向多行为推荐的模型无关因果学习框架
- **Authors:** Ranxu Zhang, Junjie Meng, Ying Sun, Ziqi Xu, Bing Yin, Hao Li, Yanyong Zhang, Chao Wang
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** WWW 2026 Oral; `Accepted by WWW 2026(oral)`; version v2
- **arXiv / PDF link:** https://arxiv.org/abs/2603.25126v2 ; PDF https://arxiv.org/pdf/2603.25126v2
- **Category:** recommendation systems; multi-behavior recommendation; causal learning
- **Problem background:** MBR uses views/clicks/purchases; data sparsity; confounding from user habits + item multi-behavior distributions; aggregation heterogeneous auxiliary; semantic gaps; bias.
- **Methodology:** Model-agnostic causal learning; source abstract truncated. 
- **Key innovations:** Causal confounding; multi-behavior aggregation; align representations; reduce bias; model-agnostic. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior MBR not principled confounding, aggregation, semantic alignment, bias; MCLMR addresses; no numeric table in truncated abstract.
- **Abstract (author):** Multi-Behavior Recommendation (MBR) leverages multiple user interaction types (e.g., views, clicks, purchases) to enrich preference modeling and alleviate data sparsity issues in traditional single-behavior approaches. However, existing MBR methods face fundamental challenges: they lack principled frameworks to model complex confounding effects from user behavioral habits and item multi-behavior distributions, struggle with effective aggregation of heterogeneous auxiliary behaviors, and fail to align behavioral representations across semantic gaps while accounting for bias distortions. To addr...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 30. AHBid: An Adaptable Hierarchical Bidding Framework for Cross-Channel Advertising
- **Title (English + Chinese):** AHBid: An Adaptable Hierarchical Bidding Framework for Cross-Channel Advertising / AHBid：面向跨渠道广告的自适应分层竞价框架
- **Authors:** Xinxin Yang, Yangyang Tang, Yikun Zhou, Yaolei Liu, Yun Li, Bo Yang
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** WWW 2026; `accepted by WWW'2026`; 11 pages, 6 figures; PDF https://doi.org/10.1145/3774904.3792322
- **arXiv / PDF link:** https://arxiv.org/abs/2602.22650v1 ; PDF https://doi.org/10.1145/3774904.3792322
- **Category:** advertising; auto-bidding; cross-channel; RL/optimization
- **Problem background:** Auto-bidding in dynamic ads; cross-channel budget/constraints; heterogeneous channels; current optimization-based + RL methods lack flexibility/adaptation; source abstract truncated.
- **Methodology:** Adaptable hierarchical bidding; source abstract truncated. 
- **Key innovations:** Hierarchical bidding; cross-channel adaptation; combine? no numeric details in abstract. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior optimization-based vs RL; lacks flexibility; AHBid hierarchical; no numeric table in truncated abstract.
- **Abstract (author):** In online advertising, the inherent complexity and dynamic nature of advertising environments necessitate the use of auto-bidding services to assist advertisers in bid optimization. This complexity is further compounded in multi-channel scenarios, where effective allocation of budgets and constraints across channels with distinct behavioral patterns becomes critical for optimizing return on investment. Current approaches predominantly rely on either optimization-based strategies or reinforcement learning techniques. However, optimization-based methods lack flexibility in adapting to dynamic ma...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### CIKM 2025

#### 31. GReF: A Unified Generative Framework for Efficient Reranking via Ordered Multi-token Prediction
- **Title (English + Chinese):** GReF: A Unified Generative Framework for Efficient Reranking via Ordered Multi-token Prediction / GReF：通过有序多 token 预测实现高效重排序的统一生成框架
- **Authors:** Zhijie Lin, Zhuofeng Li, Chenglei Dai, Wentian Bao, Shuai Lin, Enyun Yu, Haoxiang Zhang, Liang Zhao
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** CIKM 2025; `Accepted by CIKM 2025`
- **arXiv / PDF link:** https://arxiv.org/abs/2510.25220v1 ; PDF https://arxiv.org/pdf/2510.25220v1
- **Category:** recommendation systems; reranking; generative models; sequential modeling
- **Problem background:** Multi-stage recommendation reranking; model intra-list correlations; combinatorial permutations; two-stage generator-evaluator; separate training inefficient; autoregressive generator. 
- **Methodology:** Unified generative framework; ordered multi-token prediction; source abstract truncated. 
- **Key innovations:** Unified generative reranking; ordered multi-token prediction; address generator-evaluator separation; source abstract truncated. 
- **Comparison with prior methods:** Prior two-stage generator-evaluator; separation hinders end-to-end; autoregressive; GReF unified + ordered multi-token; no numeric table in truncated abstract. Source: author abstract; not full-text verified.
- **Abstract (author):** In a multi-stage recommendation system, reranking plays a crucial role in modeling intra-list correlations among items. A key challenge lies in exploring optimal sequences within the combinatorial space of permutations. Recent research follows a two-stage (generator-evaluator) paradigm, where a generator produces multiple feasible sequences, and an evaluator selects the best one. In practice, the generator is typically implemented as an autoregressive model. However, these two-stage methods face two main challenges. First, the separation of the generator and evaluator hinders end-to-end traini...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 32. Alibaba International E-commerce Product Search Competition DcuRAGONs Team Technical Report
- **Title (English + Chinese):** Alibaba International E-commerce Product Search Competition DcuRAGONs Team Technical Report / 阿里巴巴国际电商产品搜索竞赛 DcuRAGONs 团队技术报告
- **Authors:** Thang-Long Nguyen-Ho, Minh-Khoi Pham, Hoang-Bao Le
- **Affiliation (company/institution):** Competition organized by Alibaba International; `Alibaba International E-commerce Product Search Competition @ CIKM 2025`; authors' own affiliation not stated in arXiv metadata; DcuRAGONs team
- **Venue/conference:** Alibaba International E-commerce Product Search Competition @ CIKM 2025; workshop/competition; not CIKM main track
- **arXiv / PDF link:** https://arxiv.org/abs/2510.25428v1 ; PDF https://arxiv.org/pdf/2510.25428v1 ; leaderboard https://alibaba-international-cikm2025.github.io ; code https://github.com/... (truncated in abstract)
- **Category:** recommendation systems; benchmarks; multilingual eCommerce search; LLM
- **Problem background:** Multilingual eCommerce query-product relevance; recommendation performance; LLM capabilities; data-centric.
- **Methodology:** Data-centric method using LLMs; highest score; source abstract truncated. 
- **Key innovations:** Data-centric LLM method; multilingual relevance; highest leaderboard. Source: author abstract; not independently verified beyond leaderboard link.
- **Comparison with prior methods:** Highest score vs other solutions in competition; no numeric score in truncated abstract; source says highest. Not independently reproduced.
- **Abstract (author):** This report details our methodology and results developed for the Multilingual E-commerce Search Competition. The problem aims to recognize relevance between user queries versus product items in a multilingual context and improve recommendation performance on e-commerce platforms. Utilizing Large Language Models (LLMs) and their capabilities in other tasks, our data-centric method achieved the highest score compared to other solutions during the competition. Final leaderboard is publised at https://alibaba-international-cikm2025.github.io. The source code for our project is published at https:...
- **Experimental results with numbers:** Highest score; no numeric score in truncated abstract; leaderboard link. Not independently reproduced.

#### 33. MARC: Multimodal and Multi-Task Agentic Retrieval-Augmented Generation for Cold-Start Recommender System
- **Title (English + Chinese):** MARC: Multimodal and Multi-Task Agentic Retrieval-Augmented Generation for Cold-Start Recommender System / MARC：面向冷启动推荐系统的多模态多任务智能体检索增强生成
- **Authors:** Seung Hwan Cho, Yujin Yang, Danik Baeck, Minjoo Kim, Young-Min Kim, Heejung Lee, Sangjin Park
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** RDGENAI @ CIKM 2025 workshop; `Accepted at RDGENAI at CIKM 2025 workshop`; not main track; version v2
- **arXiv / PDF link:** https://arxiv.org/abs/2511.08181v2 ; PDF https://arxiv.org/pdf/2511.08181v2
- **Category:** recommendation systems; cold-start; agent systems; RAG; multimodal
- **Problem background:** Cold-start recommendation; modality info; agent reasoning; food/beverage domain knowledge graphs/ontology; source abstract truncated.
- **Methodology:** MARC multimodal multi-task cocktail recommender; agentic RAG; knowledge graph/ontology; source abstract truncated. 
- **Key innovations:** Multimodal + multi-task agentic RAG; cold-start; domain KG; source abstract truncated. 
- **Comparison with prior methods:** Prior cold-start uses modality or agents; KG/ontology; MARC combines; no numeric table in truncated abstract. Not full-text verified.
- **Abstract (author):** Recommender systems (RS) are currently being studied to mitigate limitations during cold-start conditions by leveraging modality information or introducing Agent concepts based on the exceptional reasoning capabilities of Large Language Models (LLMs). Meanwhile, food and beverage recommender systems have traditionally used knowledge graph and ontology concepts due to the domain's unique data attributes and relationship characteristics. On this background, we propose MARC, a multimodal and multi-task cocktail recommender system based on Agentic Retrieval-Augmented Generation (RAG) utilizing gra...[truncated in arXiv metadata; see source]
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### RecSys 2025

#### 34. RankGraph: Unified Heterogeneous Graph Learning for Cross-Domain Recommendation
- **Title (English + Chinese):** RankGraph: Unified Heterogeneous Graph Learning for Cross-Domain Recommendation / RankGraph：面向跨域推荐的统一异构图学习
- **Authors:** Renzhi Wu, Junjie Yang, Li Chen, Hong Li, Li Yu, Hong Yan
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** RecSys 2025; arXiv `journal_ref`: RecSys 2025
- **arXiv / PDF link:** https://arxiv.org/abs/2509.02942v1 ; PDF https://arxiv.org/pdf/2509.02942v1
- **Category:** recommendation systems; cross-domain; graph learning; sequential? no
- **Problem background:** Cross-domain recommendation integrate fine-grained user/item relationships across domains; recommendation foundation models.
- **Methodology:** Scalable graph learning; construct heterogeneous graphs users/posts/ads/entities across products; GPU-accelerated GNN + contrastive learning; source abstract truncated. 
- **Key innovations:** Unified heterogeneous graph; cross-domain; GPU GNN; contrastive learning; foundation model core. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior domain-specific; unified graph; no numeric table in truncated abstract. 
- **Abstract (author):** Cross-domain recommendation systems face the challenge of integrating fine-grained user and item relationships across various product domains. To address this, we introduce RankGraph, a scalable graph learning framework designed to serve as a core component in recommendation foundation models (FMs). By constructing and leveraging graphs composed of heterogeneous nodes and edges across multiple products, RankGraph enables the integration of complex relationships between users, posts, ads, and other entities. Our framework employs a GPU-accelerated Graph Neural Network and contrastive learning, ...
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

#### 35. LLM-based Relevance Assessment for Web-Scale Search Evaluation at Pinterest
- **Title (English + Chinese):** LLM-based Relevance Assessment for Web-Scale Search Evaluation at Pinterest / 基于大语言模型的 Pinterest 网页级搜索评估相关性判定
- **Authors:** Han Wang, Alex Whitworth, Pak Ming Cheung, Zhenjie Zhang, Krishna Kamath
- **Affiliation (company/institution):** Pinterest Search (authors at Pinterest; title says `at Pinterest`); arXiv `published` 2025-09-03; v2; RecSys 2025 EARL Workshop
- **Venue/conference:** RecSys 2025 EARL Workshop; `RecSys 2025 EARL Workshop`; not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2509.03764v2 ; PDF https://arxiv.org/pdf/2509.03764v2
- **Category:** recommendation systems; search evaluation; benchmarks; LLM-as-judge
- **Problem background:** Relevance evaluation; human annotation costly/slow; scalability; online experiments; alignment with human annotations.
- **Methodology:** Automate relevance evaluation for online experiments using fine-tuned LLMs at Pinterest Search; rigorously validate LLM judgments vs human annotations; source abstract truncated. 
- **Key innovations:** Fine-tuned LLM judge; scalable human-aligned relevance measurement; not independently reproduced. Source: author abstract. 
- **Comparison with prior methods:** Human annotation traditional; LLMs reliable if aligned; no numeric table in truncated abstract. 
- **Abstract (author):** Relevance evaluation plays a crucial role in personalized search systems to ensure that search results align with a user's queries and intent. While human annotation is the traditional method for relevance evaluation, its high cost and long turnaround time limit its scalability. In this work, we present our approach at Pinterest Search to automate relevance evaluation for online experiments using fine-tuned LLMs. We rigorously validate the alignment between LLM-generated judgments and human annotations, demonstrating that LLMs can provide reliable relevance measurement for experiments while gr...[truncated in arXiv metadata; see source]
- **Experimental results with numbers:** No numeric results in truncated abstract; qualitative alignment claim. Honest truncation flagged; not independently reproduced.

#### 36. Optimal signals assignment for eBay View Item page
- **Title (English + Chinese):** Optimal signals assignment for eBay View Item page / eBay 商品页信号的最优分配
- **Authors:** Matan Mandelbrod, Biwei Jiang, Gilad Wagner, Tal Franji, Guy Feigenblat
- **Affiliation (company/institution):** eBay View Item page context; title `for eBay View Item page`; authors' own affiliation not stated in arXiv metadata; CONSEQUENCES 2025 workshop co-located with RecSys 2025
- **Venue/conference:** CONSEQUENCES 2025 workshop co-located with ACM RecSys 2025; `Accepted at CONSEQUENCES 2025...`; not main track
- **arXiv / PDF link:** https://arxiv.org/abs/2510.01198v1 ; PDF https://arxiv.org/pdf/2510.01198v1
- **Category:** recommendation systems; advertising? no; business metrics; UX signals
- **Problem background:** eBay View-Item page signals textual/visual snippets; intelligent purchase + engagement.
- **Methodology:** Two statistical models for optimal VI signal population; both A/B tested; source not detailed in abstract. 
- **Key innovations:** Optimal signal assignment; statistical models; A/B tested. Source: author abstract. 
- **Comparison with prior methods:** No prior-method comparison in abstract; A/B vs baseline implicit; no numeric table in abstract.
- **Abstract (author):** Signals are short textual or visual snippets displayed on the eBay View-Item (VI) page, providing additional, contextual information for users about the viewed item. The aim in displaying the signals is to facilitate intelligent purchase and to incentivise engagement. In this paper, we present two approaches for developing statistical models that optimally populate the VI page with signals. Both approaches were A/B tested, and yielded significant increase in business metrics.
- **Experimental results with numbers:** Significant increase in business metrics; no numeric table in abstract. Not independently reproduced.

## General recent arXiv / top-lab notes

### A. AI / LLMs and agent systems

#### G1. KernelEvolve: Scaling Agentic Kernel Coding for Heterogeneous AI Accelerators at Meta
- **Title (English + Chinese):** KernelEvolve: Scaling Agentic Kernel Coding for Heterogeneous AI Accelerators at Meta / KernelEvolve：在 Meta 扩展面向异构 AI 加速器的智能体内核编程
- **Authors:** Gang Liao, Hongsen Qin, Ying Wang, Alicia Golden, Michael Kuchnik, Yavuz Yetim, Jia Jiunn Ang, Chunli Fu, Yihan He, Samuel Hsia, Zewei Jiang, Dianshi Li, Uladzimir Pashkevich, Varna Puvvada, Feng Shi, Matt Steiner, Ruichao Xiao, Liyuan Li, Nathan Yan, Xiayu Yu, Zhou Fang, Roman Levenstein, Kunming Ho, Haishan Zhu, Alec Hammond, Richard Li, Ajit Mathews, Kaustubh Gondkar, Abdul Zainul-Abedin, Ketan Singh, Hongtao Yu, Wenyuan Chi, Barney Huang, Sean Zhang, Noah Weller, Zach Marine, Wyatt Cook, Carole-Jean Wu, Gaoxiang Liu
- **Affiliation (company/institution):** Meta (title `at Meta`); no structured `arxiv:affiliation` list in API; not individually verified
- **Venue/conference:** General recent arXiv; no venue tag in API; `published` 2025-12-29; version v4
- **arXiv / PDF link:** https://arxiv.org/abs/2512.23236v4 ; PDF https://arxiv.org/pdf/2512.23236v4
- **Category:** agent systems; code execution; generative kernel coding; recommendation systems (DLRM)
- **Problem background:** DLRM training/inference speed; model architecture diversity; kernel primitive diversity; hardware generation/architecture heterogeneity; scale.
- **Methodology:** KernelEvolve agentic kernel coding framework; input kernel specifications; automate kernel generation + optimization across heterogeneous hardware; source abstract truncated. 
- **Key innovations:** Agentic kernel coding; kernel generation+optimization; heterogeneous accelerators; DLRM; source abstract truncated. 
- **Comparison with prior methods:** No numeric table in truncated abstract; prior manual kernels; not independently reproduced. 
- **Abstract (author):** Making deep learning recommendation model (DLRM) training and inference fast and efficient is important. However, this presents three key system challenges - model architecture diversity, kernel primitive diversity, and hardware generation and architecture heterogeneity. This paper presents KernelEvolve-an agentic kernel coding framework-to tackle heterogeneity at-scale for DLRM. KernelEvolve is designed to take kernel specifications as input and automate the process of kernel generation and optimization for recommendation model across heterogeneous hardware architectures. KernelEvolve does so...[truncated in arXiv metadata; see source]
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### B. Recommendation systems / sequential modeling

#### G2. SepLRM: A Foundation Model Paradigm for Recommendation
- **Title (English + Chinese):** SepLRM: A Foundation Model Paradigm for Recommendation / SepLRM：推荐的基础模型范式
- **Authors:** Di Chen, Xijun Xiao, Qin Ren, Weijiang Lai, Zhijian Pan, Zhentao Pan, Pengfei Nie, Cheng Yuan, Zixuan Tan, Xuyang Liu, Tao Wang, Yunwen Huang, Hao Fang, Yichao Wang, Hao Zhang, Siyuan Wu, Hao Chen, Han Diao, Mingyu Yang, Yongkang Feng, Beihong Jin, Jinfeng Yang, Deping Xie, Peng Xu, Zheng Chai, Yuchao Zheng
- **Affiliation (company/institution):** ByteDance (arXiv query match; no structured `arxiv:affiliation` list in API; not individually verified; title not explicit `at ByteDance`)
- **Venue/conference:** General recent arXiv; no venue tag in API; `published` 2026-11-07
- **arXiv / PDF link:** https://arxiv.org/abs/2611.10356v1 ; PDF https://arxiv.org/pdf/2611.10356v1
- **Category:** recommendation systems; sequential modeling; generative? no; foundation models
- **Problem background:** LRMs scale behavior sequence length, model capacity, training compute; ROI diminishing; long-sequence encoding cost; repeated computation across stages/scenarios.
- **Methodology:** SepLRM recommendation foundation model paradigm; identify reusable sequence encoding; reorganize multiple end-to-end LRMs... truncated. Source abstract truncated. 
- **Key innovations:** Reusable sequence encoding; reorganize E2E LRMs; reduce repeated computation; foundation model. Source: author abstract; not full-text verified.
- **Comparison with prior methods:** Prior continued scaling diminishing returns; repeated sequence encoding across models; SepLRM reuses; no numeric table in truncated abstract.
- **Abstract (author):** Large recommendation models (LRMs) improve recommendation performance by scaling behavior sequence length, model capacity, and training compute. However, the return on investment (ROI) of continued scaling deteriorates as marginal gains diminish and long-sequence encoding costs rise, especially when this computation is repeatedly executed by distinct models for diverse recommendation stages and business scenarios. To address this issue, we propose SepLRM, a recommendation foundation model (RFM) paradigm that identifies reusable sequence encoding and reorganizes multiple end-to-end (E2E) LRMs i...[truncated in arXiv metadata; see source]
- **Experimental results with numbers:** No numeric results in truncated abstract. Honest truncation flagged; not independently reproduced.

### C. Code execution prediction

#### G3. Predicting Program Exit Code with LLMs and Programming Language Semantics
- **Title (English + Chinese):** Predicting Program Exit Code with LLMs and Programming Language Semantics / 用大语言模型与编程语言语义预测程序退出码
- **Authors:** Lara Marinov, Aditya Thimmaiah, Jayanth Srinivasa, Junyi Jessy Li, Milos Gligoric
- **Affiliation (company/institution):** not stated in arXiv metadata; no independent affiliation verification
- **Venue/conference:** LMPL 2026; `Accepted at LMPL 2026`; PDF https://doi.org/10.1145/3843750.3843842; arXiv `published` 2026-09-01
- **arXiv / PDF link:** https://arxiv.org/abs/2609.00579v1 ; PDF https://doi.org/10.1145/3843750.3843842
- **Category:** code execution prediction; benchmarks; programming-language semantics
- **Problem background:** LLMs good at code generation/translation; unclear whether they apply given semantics or rely on pretraining priors; semantic validity; invalid rule violation; complexity; modified semantics.
- **Methodology:** Novel task Program Executability Prediction (PrEx): predict semantically valid vs invalid + which formal rule violated given syntax + operational semantics. Dataset with systematically generated invalid transformations from valid programs. Evaluate open-source coding LLMs under two semantic formalisms + two semantic shifts across Human-Written, LLM-Translated, Fuzzer-Generated splits. Code https://github.com/EngineeringSoftware/prex
- **Key innovations:** PrEx task; systematic invalid program dataset; semantic shifts; invalid rule prediction. Source: author abstract. 
- **Comparison with prior methods:** Prior LLM code tasks not test rule application; PrEx reveals reliance on pretraining priors; no numeric table in abstract. 
- **Abstract (author):** Large language models (LLMs) have shown proficiency in various software engineering tasks, such as code generation and translation. However, a key limitation in their performance may be their (lack of) understanding of programming-language semantics. Even when explicit semantics are given, it remains unclear whether LLMs apply those rules or lean on priors learned during pre-training instead. We study if LLMs lean on priors or given semantics with a novel task--Program Executability Prediction (PrEx)--that asks models to predict whether a program is semantically valid or invalid (and, if invalid, which formal rule it violates) given the program's syntax and operational semantics. Because PrEx requires both valid and invalid programs, we build a dataset with systematically generated invalid transformations derived from valid programs. We evaluate open-source coding LLMs under two semantic formalisms and two semantic shifts across Human-Written, LLM-Translated, and Fuzzer-Generated program splits. Our findings show that LLMs lean on pre-training priors rather than systematically applying the given rules, performing especially poorly on modified semantics and degrading further as program complexity increases. PrEx is available at https://github.com/EngineeringSoftware/prex.
- **Experimental results with numbers:** No numeric table in abstract; qualitative finding LLMs rely on pre-training priors; worse on modified semantics + complexity. Not independently reproduced.

## Cross-cutting notes on requested top-lab focus

The requested labs are not equally represented in arXiv metadata. Selected papers verified as title/query matches:
- **Meta AI:** `KernelEvolve... at Meta` (Meta title). No structured affiliation in API. Meta `Muse Spark...` etc scanned but not included.
- **ByteDance:** `SepLRM...` arXiv query match; not individually verified; note not explicit title. `Kuaishou` distinct from ByteDance. 
- **Kuaishou:** `KUAISHOU Explorer LLM-Rec Challenge 2026...` challenge organizer; huge author list; no structured affiliations.
- **Alibaba:** `Alibaba International E-commerce Product Search Competition...`; organizer Alibaba International. `UniDot` etc not verified affiliation.
- **Pinterest:** `LLM-based Relevance Assessment... at Pinterest`; `Pinterest Search`.
- **eBay:** `Optimal signals assignment for eBay View Item page`; no author affiliation in API.
- **EMNLP 2025 Industry Track RAVEN++:** no structured affiliation; not claiming a specific top lab.
- **Google DeepMind / OpenAI / Microsoft Research / NVIDIA / Anthropic / Apple / Amazon / Netflix / Baidu / Tencent:** no selected paper in this digest had verifiable structured affiliation for those labs in arXiv API. `Same Papers, Different Verdicts` evaluates OpenAI/Google/Anthropic models but does not prove author affiliation. `CLIP-FMoE` etc not verified. Sibling digests in this repo contain additional top-lab/technical-report coverage; this conference digest does not invent affiliation.
- **CTR:** No strict-window CTR-only paper selected here. CTR relevance is through `UniDot`, `OMEGA`, `GReF`, `SepLRM`, `RankGraph`, `AHBid`, `KernelEvolve`, and advertising papers. Freshest explicit CTR in sibling scan: `DNA` 2611.25659v1, `X-split Argus` 2611.24283v1, `Serving-Aligned ESMM + CTR knowledge distillation` 2611.15137v1; see `wiki/synthesis/2026-12-01/arxiv-paper-check.md` / `arxiv-daily.md`. Not duplicated here.
- **Games:** No game-RL/game-benchmark paper selected in this conference digest; `RECLAIM` can evaluate ML papers but is not a game benchmark; `Same Papers...` is peer review, not games. See sibling `wiki/synthesis/2026-12-01/arxiv-daily.md` and `wiki/synthesis/2026-11-30/game-rl-daily.md` for game coverage; do not infer absence from this page alone.

## Source & verification notes

- arXiv API base: `https://export.arxiv.org/api/query`.
- Venue detection: arXiv `arxiv:journal_ref` + `arxiv:comment`. `NeurIPS 2025` paper `RECLAIM` has arXiv `published` in 2026 but venue NeurIPS 2025; `SWE-InfraBench` is NeurIPS 2025 workshop, not main; `UniDot` KDD 2026 UniRec workshop; `Less Traffic...` AdKDD 2026; `Same Papers...` arXiv comment ICLR 2026 but evaluates ICLR 2027 papers + pending registered tests; `EMNLP 2025` entries are Findings unless noted; `CIKM 2025` `MARC` workshop; `RecSys 2025` `Pinterest`/`eBay`/`RankGraph` workshop/main distinctions noted.
- Abstracts with `...` are arXiv metadata truncation, not my truncation. No full-text verification. Some abstracts have `\textbf` etc cleaned minimally; original punctuation retained where possible.
- Chinese titles are model-generated translations; not official author Chinese titles; technical terms kept where useful.
- `sources` frontmatter uses source identifier `arxiv.org`, not local raw filenames; no `raw/` modifications.
