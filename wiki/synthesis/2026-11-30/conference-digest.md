---
title: Conference Digest 2026-11-30
type: synthesis
created: 2026-11-30
updated: 2026-11-30
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2026-11-30

## Scope and method

- **Date:** 2026-11-30. This digest searches recent arXiv submissions and venue-tagged arXiv records for new papers from ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, and RecSys 2025, plus recent arXiv papers in AI/LLMs, recommendation systems, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, and benchmarks.
- **Top-lab focus:** papers are preferred from Google DeepMind, OpenAI, Meta AI, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon, and strong industry labs. The entries below include verified affiliations when arXiv exposes them; **affiliation is not stated on arXiv** otherwise. A search match such as a company name in an abstract is not treated as proof of author affiliation unless arXiv/HTML confirms it.
- **Search mechanics:** `websearch` was unavailable/cancelled in this environment. Searches used the arXiv Export API (`https://export.arxiv.org/api/query`), arXiv abs/HTML pages, and arXiv web search. arXiv rate-limited some calls with HTTP 429; results below reflect successful calls in this run. Official conference proceedings were checked where arXiv `arxiv:comment`, `arxiv:journal_ref`, or venue tags expose them; no separate full proceedings crawl was possible in this environment.
- **"New" definition:** not already present in this wiki by arXiv ID at search time. Workshop/non-archival papers are explicitly marked. A conference section does not imply a main-track paper if arXiv says otherwise.
- **Evidence level:** abstracts are reproduced from arXiv metadata when available; key innovations and prior-method comparisons are my summaries. Numeric results are **author-reported** unless marked independently verified. Full papers were not independently re-run; no claim of independent full-text verification is made. Missing experimental numbers are marked **not available in the arXiv metadata used** rather than invented.
- **Language:** source papers are English; wiki structure stays English. Chinese titles are provided as `Title (Chinese)`. Specialized technical terms remain in English.

---

## Conference / venue sections

### ICML 2026

#### Category: AI for science / molecular ML / benchmarks

### 1. Geometry Sets the Neutral MLIP-DFT Gap in Non-Covalent Binding, and Charged Systems Fail

- **Title (Chinese):** 几何结构决定非共价结合中的中性 MLIP-DFT 差距，而带电体系会失败
- **Authors:** Rui Ding, Zixin Ding, Rodrigo Pires Ferreira, Diantong Li, Junhong Chen, Yuxin Chen
- **Affiliation:** not stated on arXiv
- **Venue:** ICML 2026 AI4Physics workshop (`AI4Physics@ICML 2026`), non-archival version; arXiv comment says “Non-archival version previously presented at AI4Physics@ICML 2026”
- **arXiv/PDF:** https://arxiv.org/abs/2611.33830v1 | https://arxiv.org/pdf/2611.33830v1
- **Problem background:** Pretrained universal machine-learning interatomic potentials (MLIPs) are widely expected to replace explicit quantum chemistry for screening molecular interactions. The paper asks whether remaining error versus DFT is a learned-surface error or a geometry problem, especially for charged systems.
- **Abstract (arXiv):** Pretrained universal machine-learning interatomic potentials (MLIPs) are widely expected to substitute for explicit quantum chemistry when screening molecular interactions. On non-covalent binding we find that this expectation holds for neutral chemistry and fails for charged chemistry. We audit the FAIRChem UMA OMol head, without task-specific fine-tuning, on 5,567 probe-target dimers from 18 benchmarks across nine fidelity arms, using RAPIDS (Rapid Atomistic Probe-target Interaction Discovery Scaffold), a training-free inference-time scaffold. First, on neutral chemistry RAPIDS reaches a mean absolute error (MAE) of 1.37 kcal/mol, matching or beating every explicit DFT single-point fidelity (1.42-1.50 kcal/mol), so the remaining MLIP-DFT gap is geometric rather than a learned-surface error. Second, charged systems form a qualitatively different regime: MAE jumps to 8.5-22.9 kcal/mol across three charged benchmarks; DFT single-point rescoring does not restore accuracy, geometry reoptimization restores it for ionic hydrogen bonds and ion-molecule dimers, and the failure persists across all three MLIP backbones. Third, the residual failures are structured: signed biases cluster by chemistry family, and whether a fidelity fails catastrophically transfers across families more reliably than error magnitude, enabling cost-aware fidelity selection. RAPIDS-Select, a closed-form rule on cheap precomputed features, uses about 37% less compute than a strong static DFT baseline at matched accuracy, and on a newly computed charged benchmark cuts the catastrophe rate from 68% to 5.7%. On WetSenseBench, a wet-lab-grounded host-guest selectivity benchmark from eight sensing studies, RAPIDS without DFT follow-up recovers 82.9% pair-level agreement on the seven studies above its ~1 kcal/mol precision floor.
- **Key innovations:** RAPIDS training-free inference-time scaffold; audits neutral vs charged chemistry separately; distinguishes geometric gap from learned-surface error; tests DFT single-point rescoring vs geometry reoptimization; RAPIDS-Select closed-form cost-aware fidelity selection.
- **Comparison with prior methods:** UMA OMol is used without task-specific fine-tuning; RAPIDS improves over a strong static DFT baseline at matched accuracy with ~37% less compute; neutral chemistry matches/beats explicit DFT single-point fidelities at 1.42-1.50 kcal/mol; charged systems remain worse than neutral. Detailed per-method tables are in the paper, not fully reproduced here.
- **Experimental results with numbers:** 5,567 dimers; 18 benchmarks; 9 fidelity arms; 3 MLIP backbones; neutral MAE 1.37 kcal/mol vs DFT 1.42-1.50 kcal/mol; charged MAE 8.5-22.9 kcal/mol; ~37% less compute; catastrophe rate 68%→5.7%; WetSenseBench pair-level agreement 82.9%.

---

### AAAI 2026

#### Category: AI for healthcare / sequential modeling / privacy

### 2. Train-Only-Constrained LM for Synthetic Clinical Trajectories: Leak-Safe Calibration and Auditable Dynamics

- **Title (Chinese):** 面向合成临床轨迹的仅训练集约束语言模型：防泄漏校准与可审计动力学
- **Authors:** Yaser Kord, Moritz Hess
- **Affiliation:** not stated on arXiv
- **Venue:** AAAI 2026 SECURE AI4H workshop (`SECURE AI4H@AAAI 2026`, Singapore); preprint pre-review; extended version to appear in Springer CCIS vol. 3004 (2027)
- **arXiv/PDF:** https://arxiv.org/abs/2611.34258v1 | https://arxiv.org/pdf/2611.34258v1
- **Problem background:** Simulating clinical time series requires temporal realism, calibration that preserves model integrity, and privacy transparency. Existing pipelines often leak TEST statistics into calibration or produce unauditable dynamics.
- **Abstract (arXiv):** Simulating clinical time series necessitates temporal realism, calibration that preserves model integrity, and privacy transparency. We present a train-only, constrained language-model pipeline that factorizes generation. A compact GPT-style language model learns cross-biomarker co-occurrence through quantile tokens, and temporal directions are enforced by 3x3 per-biomarker Markov transitions fit on TRAIN, allowing dynamics to be audited. We fit a monotone quantile map (QMap) on TRAIN only (SYN(TRAIN) -> SIM(TRAIN)); no TEST statistics are used. The fixed map is then applied to SYN(TEST) severities. The constrained LM demonstrated improved distributional fidelity and co-occurrence in a 5,000 [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** train-only constrained LM; quantile tokens for cross-biomarker co-occurrence; 3x3 per-biomarker Markov transitions fit on TRAIN; monotone quantile map QMap fitted only on TRAIN; no TEST statistics; auditable dynamics.
- **Comparison with prior methods:** compared against unconstrained synthetic clinical trajectory generation / prior calibration that uses test or generated data; quantitative prior-method tables not fully reproduced from the truncated arXiv metadata used.
- **Experimental results with numbers:** compact GPT-style LM; 3x3 Markov transitions; 5,000-sample evaluation mentioned in the available abstract fragment; improved distributional fidelity and co-occurrence; full numeric tables not available in the truncated metadata used. **Not independently verified.**

---

### NeurIPS 2025

#### Category: agent systems / mechanistic interpretability / monitoring

### 3. Activation Probes Are Reliable With a Handful of Positive Examples

- **Title (Chinese):** 少量正样本即可让激活探针变得可靠
- **Authors:** Riya Tyagi, Stefan Heimersheim
- **Affiliation:** not stated on arXiv
- **Venue:** NeurIPS 2025 Mechanistic Interpretability workshop
- **arXiv/PDF:** https://arxiv.org/abs/2610.39766v1 | https://arxiv.org/pdf/2610.39766v1
- **Problem background:** Monitoring advanced AI for rare misalignments requires probes trained with abundant negatives but only a handful of positives. The question is whether activation probes are reliable in the “few vs thousands” regime.
- **Abstract (arXiv):** Efforts to monitor advanced AI for rare misalignments face a data challenge: abundant aligned examples but only a handful of misaligned ones. We test activation probes in this “few vs. thousands” regime on spam and honesty detection tasks. For our tasks, training with many negative examples is on average more positive-sample-efficient than balanced training for small numbers (1-10) of positive samples. We also find that LLM upsampling can provide a performance boost equivalent to roughly doubling the number of real positive samples, though excessive upsampling hurts performance. Finally, we show a positive scaling trend, where larger models are more positive-sample-efficient to probe. [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** activation probes in a rare-positive regime; many-negative training is more positive-sample-efficient than balanced training for 1-10 positives; LLM upsampling can substitute for ~2x real positives but excessive upsampling hurts; larger models are more positive-sample-efficient.
- **Comparison with prior methods:** compared balanced vs many-negative training; LLM upsampling vs no upsampling; spam and honesty detection; larger vs smaller models. No exact baseline table reproduced here.
- **Experimental results with numbers:** 1-10 positive samples; many negatives; LLM upsampling equivalent to roughly doubling real positives; spam and honesty tasks; larger models show positive scaling. Exact AUC/accuracy values not in the truncated metadata used.

---

### ICLR 2026

#### Category: AI alignment / social choice / reward modeling

### 4. Enforcing Axioms for AI Alignment under Loss-Based Rules

- **Title (Chinese):** 在基于损失的规则下强制执行 AI 对齐公理
- **Authors:** Alexandros Hollender, Sonja Kraiczy
- **Affiliation:** not stated on arXiv
- **Venue:** ICLR 2026 proceedings; arXiv comment “Published in the Proceedings of ICLR 2026”
- **arXiv/PDF:** https://arxiv.org/abs/2611.13369v1 | https://arxiv.org/pdf/2611.13369v1
- **Problem background:** RLHF-style reward models minimize loss on pairwise comparisons. Inspired by Constitutional AI, principles can be treated as voters. The paper asks when optimal linear reward models can violate Pareto optimality and related social-choice axioms.
- **Abstract (arXiv):** Many alignment methods, most notably reinforcement learning from human feedback (RLHF), train reward models by minimizing a loss on pairwise comparisons of model responses. Inspired by principle-guided methods such as Constitutional AI, we treat each principle as a voter that compares responses according to that principle, for example, preferring the more helpful or less toxic response. We represent these voters as linear directions in a fixed embedding space, a simplifying assumption motivated by the Linear Representation Hypothesis. In this linear social choice model, Ge et al. (2024) showed that an optimal linear reward model can violate Pareto optimality (PO): From the principles-as-vote [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** linear social-choice model for principle-guided reward learning; principles as voters; linear directions in embedding space; identifies axiom violations such as Pareto optimality; proposes methods to enforce axioms under loss-based rules.
- **Comparison with prior methods:** builds on RLHF, Constitutional AI, linear reward models, and Ge et al. (2024); improves over unconstrained loss minimization by enforcing social-choice axioms. Exact numeric tables not reproduced from truncated metadata.
- **Experimental results with numbers:** numeric experimental values not available in the truncated arXiv metadata used; theoretical guarantees and empirical checks are in the paper. **Not independently verified.**

---

### KDD 2026

#### Category: benchmarks / financial forecasting / time series + text

### 5. XForecast: The KDD 2026 Finance Day Challenge on News-Grounded Financial Forecasting

- **Title (Chinese):** XForecast：KDD 2026 金融日挑战——新闻驱动的金融预测
- **Authors:** Jaehoon Lee, Jun Seo, Seunghan Lee, Tae Yoon Lim, Dongwan Kang, Hwanil Choi, Minjae Kim, Sungdong Yoo, Junhyeok Kang, Sangjun Han, Soonyoung Lee, Yongjae Lee, Wonbin Ahn
- **Affiliation:** not stated on arXiv
- **Venue:** KDD 2026 Finance Day Challenge
- **arXiv/PDF:** https://arxiv.org/abs/2610.16131v1 | https://arxiv.org/pdf/2610.16131v1
- **Problem background:** Financial forecasting has traditionally relied on numerical time-series signals; textual news is underused. The task is to predict stock price movements four weeks ahead using historical prices plus paired news.
- **Abstract (arXiv):** Financial forecasting has traditionally relied on numerical time-series (TS) signals, while textual information such as news remains largely underutilized. We introduce XForecast, a benchmark and competition for news-grounded financial forecasting, where the task is to predict stock price movements four weeks ahead using both historical price data and paired news signals. XForecast combines stock price data with curated financial text generated using FinTexTS, a multimodal dataset generation method. It covers 100 large-cap stocks from 2019--2023, with training on 2019--2022 and evaluation on 2023. To better evaluate models that leverage textual signals, we adopt a weighted hit rate metric [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** benchmark + competition; FinTexTS multimodal dataset generation; paired news + price; 4-week-ahead movement; weighted hit rate.
- **Comparison with prior methods:** vs numerical-time-series-only forecasting; vs models not using text; quantitative baseline comparison not reproduced from truncated metadata.
- **Experimental results with numbers:** 100 large-cap stocks; 2019-2023; train 2019-2022; eval 2023; 4-week horizon; weighted hit rate. Specific leaderboard numbers not available in truncated metadata.

---

### CVPR 2026

#### Category: computer vision / 3D reconstruction / visual localization

### 6. Learning Scene Coordinate Reconstruction from Unposed Images via Pose Graph Optimization

- **Title (Chinese):** 通过位姿图优化从无位姿图像学习场景坐标重建
- **Authors:** Tze Ho Elden Tse, Jizong Peng, Angela Yao
- **Affiliation:** not stated on arXiv
- **Venue:** CVPR 2026 Highlight; arXiv comment says “Accepted to CVPR 2026 (Highlight)”
- **arXiv/PDF:** https://arxiv.org/abs/2610.35501v1 | https://arxiv.org/pdf/2610.35501v1
- **Project page:** https://eldentse.github.io/visual_localization_pgo_public/
- **Problem background:** Learning-based structure-from-motion methods such as ACE-Zero estimate camera poses and scene coordinates from unordered images without ground-truth supervision, but can suffer pose drift and misalignment in complex scenes.
- **Abstract (arXiv):** Learning-based structure-from-motion methods such as ACE-Zero have demonstrated strong performance in estimating cameraposes and scene coordinates from unordered image collections without requiring ground truth supervision. However, the lack of global and multi-view consistency constraints in ACE-Zero can lead to pose drift and misalignment, particularly in complex or ambiguous scenes. In this work, we propose a hybrid framework that integrates pose graph optimization (PGO) into ACE-Zero to refine camera poses and suppress incorrect refinements. We construct pose graphs directly from ACE-Zero outputs by extracting relative pose constraints from predicted scene coordinates. Furthermore, we in [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** hybrid ACE-Zero + pose graph optimization; pose graphs from predicted scene coordinates; relative pose constraints; global/multi-view consistency; suppresses incorrect refinements; no ground-truth supervision.
- **Comparison with prior methods:** vs ACE-Zero without PGO; pose drift/misalignment reduced. Exact numeric tables not reproduced from truncated metadata.
- **Experimental results with numbers:** numeric results not in truncated metadata used; paper reports improvements on unposed-image reconstruction/visual localization. **Not independently verified.**

---

### ACL 2026

#### Category: NLP / conversational AI / cultural values

### 7. One Style Fits All? Cultural Values Embedded in Conversational AI via a People-Pleasing Lens

- **Title (Chinese):** 一种风格适合所有人吗？通过“讨好倾向”视角看对话式 AI 中的文化价值
- **Authors:** Yi-Jun Chen, I-Tsen Hsieh, Li-Wun Chang
- **Affiliation:** not stated on arXiv
- **Venue:** ACL 2026 C3NLP workshop (4th Workshop on Cross-Cultural Considerations in NLP at ACL 2026); non-main-track
- **arXiv/PDF:** https://arxiv.org/abs/2611.32939v1 | https://arxiv.org/pdf/2611.32939v1
- **Problem background:** Conversational AI trained on web-scale corpora encodes cultural values and interactional norms. The paper studies supportive vs challenging chatbot styles, people-pleasing tendency (PPT), cultural moderation, satisfaction, and continuance intention.
- **Abstract (arXiv):** Conversational AI systems trained on large-scale web corpora inevitably encode the cultural values and interactional norms embedded in their training data, yet our understanding of how deployed LLMs reflect or reinforce culture-specific social expectations remains limited. This study examined how supportive versus challenging chatbot interaction styles shape user experience and continuance intention, and whether people-pleasing tendency (PPT) moderates these effects across cultures. Taiwanese (N = 49) and Korean (N = 52) participants completed a collaborative tourism-planning task. Results showed that: (1) supportive chatbots consistently led to higher continuance intention, satisfaction, an [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** supportive vs challenging interaction styles; cross-cultural study Taiwan vs Korea; people-pleasing tendency as moderator; collaborative tourism-planning task.
- **Comparison with prior methods:** compares supportive vs challenging chatbot styles across cultures; not a model-architecture comparison; quantitative effect sizes beyond N not reproduced from truncated metadata.
- **Experimental results with numbers:** Taiwanese N=49; Korean N=52; supportive chatbots → higher continuance intention and satisfaction; total N=101. Full effect sizes not in truncated metadata.

---

### EMNLP 2025

#### Category: NLP / LLM distillation / reasoning

### 8. Improving Reasoning Capabilities in Small Models through Mixture-of-Layers Distillation with Stepwise Attention on Key Information

- **Title (Chinese):** 通过带逐步关键信息注意力的混合层蒸馏提升小模型推理能力
- **Authors:** Yao Chen, Jiawei Sheng, Wenyuan Zhang, Tingwen Liu
- **Affiliation:** not stated on arXiv
- **Venue:** EMNLP 2025 (Findings); arXiv comment “Accepted at EMNLP 2025”
- **arXiv/PDF:** https://arxiv.org/abs/2604.15701v1 | https://arxiv.org/pdf/2604.15701v1
- **Problem background:** Chain-of-Thought distillation usually transfers teacher-generated rationales but ignores teachers' dynamic attention toward critical information during reasoning. Small models need efficient distillation.
- **Abstract (arXiv):** The significant computational demands of large language models have increased interest in distilling reasoning abilities into smaller models via Chain-of-Thought (CoT) distillation. Current CoT distillation methods mainly focus on transferring teacher-generated rationales for complex reasoning to student models. However, they do not adequately explore teachers' dynamic attention toward critical information during reasoning. We find that language models exhibit progressive attention shifts towards key information during reasoning, which implies essential clues for drawing conclusions. Building on this observation and analysis, we introduce a novel CoT distillation framework that transfers the [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** Mixture-of-Layers distillation; stepwise attention on key information; transfers progressive attention shifts; CoT distillation into small models.
- **Comparison with prior methods:** vs rationale-only CoT distillation; vs not transferring attention dynamics; quantitative tables not reproduced from truncated metadata.
- **Experimental results with numbers:** numeric values not in truncated metadata used. **Not independently verified.**

---

### SIGIR 2026

#### Category: information retrieval / RAG security / benchmarks

### 9. When Context Bites: Detecting RAG Poisoning via Document-Level Attention Collapse

- **Title (Chinese):** 当上下文反噬：通过文档级注意力崩塌检测 RAG 投毒
- **Authors:** Yingtao Ren, Ziyi Zhao, Yiwei Fu, Xiao Luo, Yu-Cheng Chang, Chin-Teng Lin
- **Affiliation:** not stated on arXiv
- **Venue:** SIGIR 2026 proceedings; ACM SIGIR 2026
- **arXiv/PDF:** https://arxiv.org/abs/2608.06947v1 | https://arxiv.org/pdf/2608.06947v1
- **Problem background:** Retrieval-augmented generation is vulnerable to poisoning attacks. Adversarial documents can manipulate outputs. Output-side signals like perplexity fail because poisoned outputs can have lower perplexity.
- **Abstract (arXiv):** Retrieval-augmented generation (RAG) is indispensable for enhancing large language models. However, RAGs are increasingly susceptible to poisoning attacks, in which adversarial documents are injected to manipulate generator outputs. Previous methods rely on output-side signals such as perplexity and consistency checks to detect such attacks. Nevertheless, our analysis reveals that deliberate attacks often induce false confidence, where poisoned outputs exhibit even lower perplexity than benign ones, rendering uncertainty-based detection ineffective. To address this challenge, we explore the internal dynamics of the generator and identify a distinctive signature termed Attention Colla [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** internal-dynamics detection; document-level attention collapse signature; shows poisoned outputs can have lower perplexity; detects RAG poisoning beyond output-side uncertainty.
- **Comparison with prior methods:** vs perplexity and consistency checks; poisoned outputs can be lower-perplexity than benign; quantitative tables not reproduced from truncated metadata.
- **Experimental results with numbers:** numeric values not in truncated metadata used. **Not independently verified.**

---

### WWW 2026

#### Category: web personalization / privacy / continual learning

### 10. Prototype-Aligned Federated Soft-Prompts for Continual Web Personalization

- **Title (Chinese):** 面向连续 Web 个性化的原型对齐联邦软提示
- **Authors:** Canran Xiao, Liwei Hou
- **Affiliation:** not stated on arXiv
- **Venue:** WWW 2026; arXiv comment “Accepted by WWW 2026”
- **arXiv/PDF:** https://arxiv.org/abs/2603.27678v1 | https://arxiv.org/pdf/2603.27678v1
- **Problem background:** Continual web personalization must adapt quickly without forgetting long-term preferences under non-stationarity and privacy constraints. Need parameter-efficient, privacy-conscious interface controlling stability-plasticity at user/session level.
- **Abstract (arXiv):** Continual web personalization is essential for engagement, yet real-world non-stationarity and privacy constraints make it hard to adapt quickly without forgetting long-term preferences. We target this gap by seeking a privacy-conscious, parameter-efficient interface that controls stability-plasticity at the user/session level while tying user memory to a shared semantic prior. We propose ProtoFed-SP, a prompt-based framework that injects dual-timescale soft prompts into a frozen backbone: a fast, sparse short-term prompt tracks session intent, while a slow long-term prompt is anchored to a small server-side prototype library that is continually refreshed via differentially private federated [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** ProtoFed-SP; dual-timescale soft prompts; frozen backbone; fast short-term + slow long-term; server-side prototype library; differentially private federated refresh; stability-plasticity control.
- **Comparison with prior methods:** vs non-federated / forgetting-prone continual personalization; vs parameter-heavy adaptation; quantitative tables not reproduced from truncated metadata.
- **Experimental results with numbers:** numeric values not in truncated metadata used. **Not independently verified.**

---

### CIKM 2025

#### Category: data mining / OOD detection / semantic segmentation

> No additional new-to-wiki CIKM 2025 arXiv paper was found in this run. The best recent venue-tagged arXiv record already has coverage; included here for completeness.

### 11. SupLID: Geometrical Guidance for Out-of-Distribution Detection in Semantic Segmentation

- **Title (Chinese):** SupLID：面向语义分割的几何引导离群分布检测
- **Authors:** Nimeshika Udayangani, Sarah Erfani, Christopher Leckie
- **Affiliation:** not stated on arXiv; proceedings venue CIKM 2025
- **Venue:** CIKM 2025; ACM International Conference on Information and Knowledge Management; pages 2905-2914; arXiv journal_ref `In Proceedings of the 34th ACM International Conference on Information and Knowledge Management (CIKM 2025), pages 2905-2914, 2025`
- **arXiv/PDF:** https://arxiv.org/abs/2511.18816v1 | https://arxiv.org/pdf/2511.18816v1
- **Problem background:** OOD detection in semantic segmentation needs pixel-level anomaly localization. Adapting image-level OOD scores inherits overconfidence. Post-hoc methods need better geometry.
- **Abstract (arXiv):** Out-of-Distribution (OOD) detection in semantic segmentation aims to localize anomalous regions at the pixel level, advancing beyond traditional image-level OOD techniques to better suit real-world applications such as autonomous driving. Recent literature has successfully explored the adaptation of commonly used image-level OOD methods--primarily based on classifier-derived confidence scores (e.g. energy or entropy)--for this pixel-precise task. However, these methods inherit a set of limitations, including vulnerability to overconfidence. In this work, we introduce SupLID, a novel framework that effectively guides classifier-derived OOD scores by exploiting the geometrical structure of the underlying semantic space, particularly using Linear Intrinsic Dimensionality (LID). While LID effectively characterizes the local structure of high-dimensional data by analyzing distance distributions, its direct application at the pixel level remains challenging. To overcome this, SupLID constructs a geometrical coreset that captures the intrinsic structure of the in-distribution (ID) subspace. It then computes OOD scores at the superpixel level, enabling both efficient real-time inference and improved spatial smoothness. We demonstrate that geometrical cues derived from SupLID serve as a complementary signal to traditional classifier confidence, enhancing the model's ability to detect diverse OOD scenarios. Designed as a post-hoc scoring method, SupLID can be seamlessly integrated with any semantic segmentation classifier at deployment time. Our results demonstrate that SupLID significantly enhances existing classifier-based OOD scores, achieving state-of-the-art performance across key evaluation metrics, including AUR, FPR, and AUP. Code is available at https://github.com/hdnugit/SupLID.
- **Key innovations:** Linear Intrinsic Dimensionality; geometrical coreset; superpixel-level OOD scores; post-hoc complement to classifier confidence; real-time inference; spatial smoothness.
- **Comparison with prior methods:** vs energy/entropy/classifier-confidence OOD; post-hoc integration with any semantic segmentation classifier; improves AUR/FPR/AUP; exact tables not reproduced.
- **Experimental results with numbers:** state-of-the-art on key metrics AUR, FPR, AUP; numeric tables in paper not reproduced. **Not independently verified.**

---

### RecSys 2025

#### Category: recommendation systems / LLM updates / RAG

> No additional new-to-wiki RecSys 2025 arXiv paper was found in this run. The best recent Industry Track arXiv record already has coverage; included here for completeness.

### 12. Balancing Fine-tuning and RAG: A Hybrid Strategy for Dynamic LLM Recommendation Updates

- **Title (Chinese):** 平衡微调与 RAG：面向动态 LLM 推荐更新的混合策略
- **Authors:** Changping Meng, Hongyi Ling, Jianling Wang, Yifan Liu, Shuzhou Zhang, Dapeng Hong, Mingyan Gao, Onkar Dalal, Ed Chi, Lichan Hong, Haokai Lu, Ningren Han
- **Affiliation:** not stated on arXiv; industry track. Author list includes Google-affiliated researchers such as Ed Chi / Lichan Hong per arXiv search context; not independently verified per-author. **Affiliation not stated on arXiv.**
- **Venue:** RecSys 2025 Industry Track
- **arXiv/PDF:** https://arxiv.org/abs/2510.20260v1 | https://arxiv.org/pdf/2510.20260v1
- **Problem background:** LLM-powered recommenders need updates for dynamic user interests/content. Fine-tuning aligns domain knowledge but misses real-time changes; RAG is cheaper/agile but not long-term adaptation.
- **Abstract (arXiv):** Large Language Models (LLMs) empower recommendation systems through their advanced reasoning and planning capabilities. However, the dynamic nature of user interests and content poses a challenge: While initial fine-tuning aligns LLMs with domain knowledge and user preferences, it fails to capture such real-time changes, necessitating robust update mechanisms. This paper investigates strategies for updating LLM-powered recommenders, focusing on the trade-offs between ongoing fine-tuning and Retrieval-Augmented Generation (RAG). Using an LLM-powered user interest exploration system as a case study, we perform a comparative analysis of these methods across dimensions like cost, agi [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** hybrid update strategy; periodic fine-tuning + low-cost RAG; compares cost, agility, knowledge incorporation; live A/B on billion-user platform.
- **Comparison with prior methods:** ongoing fine-tuning vs RAG vs hybrid; hybrid beats both on user satisfaction in live A/B; exact numbers not reproduced from truncated metadata.
- **Experimental results with numbers:** live A/B on a billion-user platform; statistically significant user satisfaction improvement; exact lift not in truncated metadata used. **Not independently verified.**

---

## General recent arXiv by category

### Category: AI / LLMs

#### Top-lab / strong-industry papers

### 13. Reliable Behavior Discovery via False Discovery Rate Control

- **Title (Chinese):** 通过错误发现率控制实现可靠的行为发现
- **Authors:** David Madras, Zi Wang, Marco Andreetto, Ken Burke, Caroline Pantofaru, Utsav Prabhu
- **Affiliation:** **Google DeepMind** (arXiv HTML lists affiliation; code at https://github.com/google-deepmind/disco)
- **Venue:** arXiv preprint; not a conference-venue paper in this run
- **arXiv/PDF:** https://arxiv.org/abs/2611.27104v1 | https://arxiv.org/pdf/2611.27104v1
- **Problem background:** Behavior discovery in large generative models often over-interprets anecdotes. Need statistically reliable discovery, not just salient examples. Control false discovery rate (FDR) in adaptive, data-dependent hypothesis testing.
- **Abstract (arXiv):** Reliable methods for discovering behavior patterns in large generative models are increasingly essential as models become both more complex and capable. We formalize behavior discovery as a problem class of interest and highlight the task of controlling false discovery rate (FDR) as crucial for guaranteeing reliability in behavior discovery. Building upon the multiple hypothesis testing literature, we propose DISCO (Discovery through Iterative Search with COarsened e-processes), a method which provably controls FDR in behavior discovery under mild conditions. DISCO improves power over previous related eBH-based approaches by allowing for adaptivity to a data-dependent number of hypotheses to be tested. We demonstrate empirically that DISCO controls FDR with higher power than comparable approaches on both synthetic data and a novel empirical evaluation of FDR-controlling methods in settings where large generative models act as both discovery engines and targets. Code is available at https://github.com/google-deepmind/disco.
- **Key innovations:** DISCO (Discovery through Iterative Search with COarsened e-processes); provable FDR ≤ α under mild conditions; adaptivity to data-dependent hypothesis count `K_obs`; frozen e-processes; e-value binning; improves power over eBH.
- **Comparison with prior methods:** vs heuristic LLM red-teaming/behavior discovery; vs eBH; eBH reduces FDR but loses power (~36% fewer true discoveries in paper's figures); DISCO maintains FDR with higher power. Heuristic LLM approaches can have FDR ~0.4-0.95.
- **Experimental results with numbers:** FDR target α=0.1; heuristic FDRs 0.4-0.95; eBH reduces FDR but ~36% power decrease; DISCO controls FDR with higher true discovery count on synthetic + large-generative-model tasks. Exact tables not reproduced. **Not independently verified.**

### 14. Transparency Disclosures for Chain-of-Thought Monitorability

- **Title (Chinese):** 链式思维可监控性的透明披露
- **Authors:** Jacob Davies, Theo Bearman
- **Affiliation:** not stated on arXiv; paper audits disclosures by Anthropic, OpenAI, Google DeepMind
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.13873v1 | https://arxiv.org/pdf/2611.13873v1
- **Problem background:** Chain-of-thought monitoring is valuable for monitoring advanced AI but is under threat. Frontier developers need to disclose indicators to preserve CoT monitorability.
- **Abstract (arXiv):** Chain-of-thought (CoT) monitoring is one of the most valuable tools for monitoring advanced AI systems, but it is under threat. We argue that frontier AI developers should report specific indicators to make these threats trackable and to better facilitate coordination to preserve CoT monitorability. We identify five indicators that are both highly relevant and reasonably feasible to disclose, one for each link in a five-step chain on which CoT monitoring depends. The first, third-party CoT access and base architecture specifications, also underpins external verification of the rest. The others span CoT quality (naturalness and faithfulness) and monitoring effectiveness (detection and uplift). An audit of current disclosures by Anthropic, OpenAI, and Google DeepMind shows that no developer covers the full set, but that every indicator has been reported by at least one frontier developer. Because current disclosures rely largely on developers' own evaluations, we also recommend that a cross-developer audit be repeated with deeper access than public disclosures allow, either by embedded evaluators working within developers or by an Independent Verification Organization.
- **Key innovations:** five disclosure indicators; third-party CoT access + base architecture; CoT naturalness/faithfulness; monitoring detection + uplift; cross-developer audit; Independent Verification Organization recommendation.
- **Comparison with prior methods:** audits current Anthropic/OpenAI/Google DeepMind disclosures; no developer covers full set; every indicator reported by at least one; not a model-performance comparison.
- **Experimental results with numbers:** 5 indicators; 3 frontier developers audited; no developer covers full set; each indicator reported by at least one. **Not independently verified.**

### 15. Judge AI: A Case-Study of Large Language Models as Judges

- **Title (Chinese):** Judge AI：大语言模型作为法官的案例研究
- **Authors:** Eric A. Posner, Shivam Saran
- **Affiliation:** not stated on arXiv; authors are not OpenAI-affiliated per arXiv page. Paper evaluates **OpenAI's GPT-4o**.
- **Venue:** Journal of Law & Empirical Analysis 3(1), 179-203 (2026); arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.35187v1 | https://arxiv.org/pdf/2611.35187v1
- **Problem background:** Can LLMs replace human judges? Replicate a prior 2x2 factorial experiment conducted on 31 U.S. federal judges in a simulated international war-crimes appeal. Variables: defendant sympathy and lower-court precedent consistency.
- **Abstract (arXiv):** Can large language models (LLMs) replace human judges? By replicating a prior 2 x 2 factorial experiment conducted on 31 U.S. federal judges, we evaluate the judicial ability of OpenAI's GPT-4o. The experiment involves a simulated appeal in an international war crimes case, with two altered variables: the degree to which the defendant is sympathetically portrayed and the consistency of the lower court's decision with precedent. We find that GPT-4o is a competent judge who applies precedent correctly. GPT-4o disregards the illegally irrelevant factor of sympathy, similar to students who were subjects in the same experiment but the opposite of the professional judges, who were influenced by sympathy.
- **Key innovations:** replicates human-judge factorial experiment on GPT-4o; tests precedent consistency vs sympathy; compares LLM vs professional judges vs students.
- **Comparison with prior methods:** vs 31 U.S. federal judges and student subjects; GPT-4o applies precedent correctly; disregards illegally irrelevant sympathy unlike professional judges; numeric effect sizes not in arXiv abstract.
- **Experimental results with numbers:** 2x2 factorial; N=31 federal judges in original; GPT-4o; simulated war-crimes appeal; no numeric effect sizes in arXiv metadata used. **Not independently verified.**

---

### Category: Recommendation systems

### 16. Utility-Aware Generative Recommendation: Utility-Enriched Semantic Codes and Utility-Guided Decoding

- **Title (Chinese):** 效用感知生成式推荐：效用增强语义码与效用引导解码
- **Authors:** Yang Hu, Duo Wang, Ning Li, Kang Li, Junda She, Chengcheng Guo, Kuo Cai, Bin Liu, Youhua Liu, Xiaoshuang Chen
- **Affiliation:** **Kuaishou Technology, Beijing, China**. arXiv HTML notes Yang Hu was an intern at Kuaishou and is now at Peking University; other authors list Kuaishou affiliations.
- **Venue:** arXiv preprint; fully deployed on Kuaishou
- **arXiv/PDF:** https://arxiv.org/abs/2611.02981v1 | https://arxiv.org/pdf/2611.02981v1
- **Problem background:** Generative recommendation quantizes multimodal item embeddings into semantic identifiers (SIDs) and autoregressively generates SIDs. Conventional SID construction underrepresents item utility; generation likelihood can prune high-utility candidates in beam search.
- **Abstract (arXiv):** Generative recommendation has been widely adopted in large-scale industrial recommendation systems, where multimodal item embeddings are quantized into offline semantic identifiers (SIDs) and items are retrieved by autoregressively generating their SIDs. However, conventional SID construction often underrepresents item utility reflected in post-exposure behaviors such as shares, long views, and video completion, making semantically similar items with different utility insufficiently distinguishable while struggling to accommodate rapidly changing utility signals. Moreover, generation likelihood may be misaligned with downstream utility, causing high-utility candidates to be prematurely pruned during beam search before post-generation reranking or training-time reward alignment can effectively compensate. To address these limitations, we propose UAGR, which aligns both SID construction and decoding with downstream multi-objective utility. Our Utility-Enriched Semantic Codes preserve the original semantic information while incorporating item-level utility without increasing SID length or vocabulary size, supporting incremental utility updates with no additional tokenization or sequence-decoding cost. Meanwhile, our Utility-Guided Decoding estimates candidate utility by combining predictions of multiple post-exposure outcomes and incorporates these estimates into beam scoring, reducing the risk of prematurely pruning high-utility paths while enabling flexible utility control without interfering with generative backbone training. Extensive offline experiments and online A/B tests under real-world traffic demonstrate the effectiveness and deployability of UAGR, which has been fully deployed on Kuaishou and increases video watch time by 0.206% online.
- **Key innovations:** UAGR; Utility-Enriched Semantic Codes (UE-SID); Utility-Guided Decoding (UGD); lookup-free quantization; no SID length/vocab increase; incremental utility updates; multi-objective utility beam scoring; stop-gradient isolation; hourly utility refresh + weekly bucket recalibration.
- **Comparison with prior methods:** vs TIGER, OneRec, LIGER, RecForest, EAGER, Caser, SASRec, BERT4Rec, S3-Rec, HSTU; vs SID constructors RQ-KMeans, OPQ, RQ-OPQ, UIST-RQ, LCRec, FORGE, LETTER. UAGR outperforms baselines on KuaiRand. Prior methods lack explicit post-exposure utility in SID + decoding.
- **Experimental results with numbers:** KuaiRand offline (%): UAGR Recall@3 2.7741 / NDCG@3 2.2740 / Recall@5 3.9632 / NDCG@5 2.7764; TIGER 2.0105/1.4941/2.9983/1.8999; OneRec-1.7B 2.1114/1.6432/3.1493/2.0460. UE-SID Recall@3 2.4089 / NDCG@3 1.9669 / Recall@5 3.5851 / NDCG@5 2.4357; RQ-KMeans 2.1114/1.6432/3.1493/2.0460. ICR 0.9902 vs RQ-KMeans 0.9571; Gini 0.00500 vs 0.02660; entropy 8.0918 vs 5.9732. SID 3x8192; B=13 bits (B_s=10, B_u=3); beam 200; 4 epochs; NVIDIA L20; batch 64. Online A/B on Kuaishou: +0.206% video watch time. **Not independently verified.**

### 17. SepLRM: A Foundation Model Paradigm for Recommendation

- **Title (Chinese):** SepLRM：面向推荐的基础模型范式
- **Authors:** Di Chen, Xijun Xiao, Qin Ren, Weijiang Lai, Zhijian Pan, Zhentao Pan, Pengfei Nie, Cheng Yuan, Zixuan Tan, Xuyang Liu, Tao Wang, Yunwen Huang, Hao Fang, Yichao Wang, Hao Zhang, Siyuan Wu, Hao Chen, Han Diao, Mingyu Yang, Yongkang Feng, Beihong Jin, Jinfeng Yang, Deping Xie, Peng Xu, Zheng Chai, Yuchao Zheng
- **Affiliation:** **ByteDance** (arXiv search match; per-author affiliation not stated on arXiv metadata used)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.10356v1 | https://arxiv.org/pdf/2611.10356v1
- **Problem background:** Large recommendation models scale sequence length, capacity, compute; ROI deteriorates; long-sequence encoding costs rise; repeated across stages/scenarios.
- **Abstract (arXiv):** Large recommendation models (LRMs) improve recommendation performance by scaling behavior sequence length, model capacity, and training compute. However, the return on investment (ROI) of continued scaling deteriorates as marginal gains diminish and long-sequence encoding costs rise, especially when this computation is repeatedly executed by distinct models for diverse recommendation stages and business scenarios. To address this issue, we propose SepLRM, a recommendation foundation model (RFM) paradigm that identifies reusable sequence encoding and reorganizes multiple end-to-end (E2E) LRMs into one RFM and multiple independently optimized vertical models (VMs). The RFM adopts an encoder-decoder architecture and exports its final-layer encoder state as the shared key-value (KV) cache that is independent of downstream task-offered candidates. Unlike candidate-specific logits or aggregated user embeddings, the KV cache preserves fine-grained behavioral information. Separation at this native KV interface also allows each VM to construct candidate-conditioned queries while retaining the same query-KV interaction as its E2E counterpart, enabling high-fidelity capability transfer. To ensure both transfer effectiveness and system efficiency, we co-design cache compression, the training and serving workflows, and LG-Store, a distributed storage system for KV caches. Experiments on three large-scale datasets show that SepLRM achieves state-of-the-art offline performance with a transfer rate of approximately 100%. It also demonstrates strong transferability across model iterations, recommendation stages, and business scenarios. Deployment in two large-scale industrial scenarios substantially improves the ROI of sequence scaling and delivers consistent gains in online A/B tests at ByteDance.
- **Key innovations:** recommendation foundation model; reusable sequence encoding; one RFM + independently optimized vertical models; shared KV cache; LG-Store; cache compression; training/serving co-design; high-fidelity transfer.
- **Comparison with prior methods:** vs multiple end-to-end LRMs; vs candidate-specific logits/aggregated user embeddings; ~100% transfer rate; strong transferability across iterations/stages/scenarios.
- **Experimental results with numbers:** 3 large-scale datasets; SOTA offline; ~100% transfer; 2 industrial deployments; consistent online A/B gains at ByteDance. Exact lifts not in metadata used. **Not independently verified.**

### 18. From Waste to Discovery: Recycling High-Scored Unexposed Candidates in Taobao Feed Recommendation

- **Title (Chinese):** 从浪费到发现：在淘宝信息流推荐中回收高分未曝光候选
- **Authors:** Ge Fan, Kai Meng, Huiping Chu, Yuning Jiang, Han Zhu, Bo Zheng
- **Affiliation:** **Alibaba** (arXiv search match; per-author affiliation not stated on arXiv metadata used). Serves Taobao feed recommendation.
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.05997v1 | https://arxiv.org/pdf/2611.05997v1
- **Problem background:** Boosting under-explored discovery content often backfires in production. High-scored candidates not exposed are wasted. Need training-free recall-stage discovery.
- **Abstract (arXiv):** Helping users discover new interests is vital to the long-term health of industrial recommender systems, yet the usual remedy, boosting exposure of under-explored (discovery) content, often backfires in production. We report URED (Unexposed Recycling for Efficient Discovery), a training-free recall-stage system serving Taobao feed recommendation at Alibaba for over six months to tens of millions of daily active users. It rests on a production-validated insight: naive boosting fails because it in [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** URED; training-free recall-stage recycling; recycles high-scored unexposed candidates; production-validated; serving over six months; tens of millions DAU.
- **Comparison with prior methods:** vs naive boosting under-explored content; quantitative tables not reproduced from truncated metadata.
- **Experimental results with numbers:** over six months production; tens of millions DAU; exact lift not in truncated metadata used. **Not independently verified.**

---

### Category: Advertising

### 19. A Truthful-in-Expectation 2-Approximation for Pair-Specific Cascade Auctions in AI-Generated Content

- **Title (Chinese):** AI 生成内容中成对特定级联拍卖的期望真实性 2-近似
- **Authors:** Tao Jiang, Minbo Gao, Shaowei Cai
- **Affiliation:** not stated on arXiv
- **Venue:** WWW 2026
- **arXiv/PDF:** https://arxiv.org/abs/2610.34236v1 | https://arxiv.org/pdf/2610.34236v1
- **Problem background:** Generative AI can insert sponsored content at multiple points. CTRs depend on advertiser-position pair. Cascade model: users read ads sequentially and stop after first click. Assignment + order affect welfare. Prior mechanisms need factorized CTR or only log approximation.
- **Abstract (arXiv):** Generative AI interfaces can insert sponsored content at multiple points in an answer, where click-through rates (CTRs) depend on the advertiser-position pair. Under the cascade model, users read ads sequentially and stop after their first click, so both ad assignment and display order affect welfare. For arbitrary pair-specific CTRs, Balseiro et al. (WWW 2026) gave a 4/(1-ε)-approximation whose monotonicity has not been established, and a monotone O(log m)-approximation for m candidate positions. Earlier truthful constant-factor mechanisms require factorized CTR models and do not apply. Whether monotonicity is compatible with a constant-factor approximation in this general setting was left open by that work. We give a polynomial-time mechanism for arbitrary pair-specific CTRs and any limit on displayed ads that is truthful and individually rational in expectation and achieves a 2-approximation to optimal cascade welfare. Our mechanism selects an advertiser-position matching and a designated last ad, then randomly thins earlier ads so that each selected ad's expected cascade CTR is the same fraction of its standalone CTR. This yields an exact closed-form expression for expected welfare, which we maximize over a bid-independent lottery range using linear programming. Exact optimization ensures monotonicity, while a random-prefix decomposition proves the factor-two guarantee, which is tight for this range. We also show that exactly optimizing the previous welfare surrogate can violate monotonicity, and evaluate welfare and running time on synthetic instances.
- **Key innovations:** truthful-in-expectation + individually rational 2-approximation; arbitrary pair-specific CTR; advertiser-position matching + designated last ad; random thinning; exact closed-form welfare; LP over bid-independent lottery range; monotonicity; random-prefix decomposition.
- **Comparison with prior methods:** vs Balseiro et al. WWW 2026 4/(1-ε) unmonotone and O(log m) monotone; vs earlier truthful constant-factor mechanisms requiring factorized CTR; answers open question; exact optimization can violate monotonicity for previous surrogate.
- **Experimental results with numbers:** 2-approximation; vs 4/(1-ε); vs O(log m); polynomial-time; tight for range; synthetic welfare/runtime evaluation; no numeric synthetic table in arXiv metadata used. **Not independently verified.**

### 20. CADET: Context-Conditioned Ads CTR Prediction With a Decoder-Only Transformer

- **Title (Chinese):** CADET：基于解码器 Transformer 的上下文条件广告 CTR 预测
- **Authors:** David Pardoe, Neil Daftary, Miro Furtado, Aditya Aiyer, Yu Wang, Liuqing Li, Tao Song, Lars Hertel, Young Jin Yun, Senthil Radhakrishnan, Zhiwei Wang, Tommy Li, Khai Tran, Ananth Nagarajan, Ali Naqvi, Yue Zhang, Renpeng Fang, Avi Romascanu, Arjun Kulothungun, Deepak Kumar, Praneeth Boda, Fedor Borisyuk, Ruoyan Wang
- **Affiliation:** **LinkedIn** (paper says deployed on LinkedIn; per-author affiliation not stated on arXiv metadata used)
- **Venue:** AdKDD 2026; accepted; arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2602.11410v1 | https://arxiv.org/pdf/2602.11410v1
- **Problem background:** Ads CTR needs post-scoring contextual signals, offline-online consistency, scaling. DLRMs dominate; transformer-based generative recommenders need adaptation.
- **Abstract (arXiv):** Click-through rate (CTR) prediction is fundamental to online advertising systems. While Deep Learning Recommendation Models (DLRMs) with explicit feature interactions have long dominated this domain, recent advances in generative recommenders have shown promising results in conte [arXiv truncation in this run; full abstract on arXiv]. **Note:** arXiv comment says accepted at AdKDD 2026; not one of the user-listed 12 venues but included under advertising/CTR.
- **Key innovations:** end-to-end decoder-only transformer; context-conditioned decoding + multi-tower heads; post-scoring signals e.g. ad position; self-gated attention; timestamp-based RoPE; session masking; tensor packing; sequence chunking; custom Flash Attention kernels.
- **Comparison with prior methods:** vs production LiRank hybrid ensemble DCNv2 + sequential encoders; vs DLRMs; online A/B +11.04% CTR.
- **Experimental results with numbers:** online A/B vs LiRank baseline: +11.04% CTR; main traffic homefeed sponsored updates; deployed on LinkedIn. Offline tables not reproduced. **Not independently verified.**

### 21. Standard Model Template (SMT): template-driven standardization for large model fleets

- **Title (Chinese):** 标准模型模板：面向大型模型群的模板化标准化
- **Authors:** Jiang Liu, John Martabano Landy, Yao Xuan, Djordje Gligorijevic, Swamy Muddu, Nhat Le, Munaf Sahaf, Luc Kien Hang, Rupinder Khandpur, Kevin De Angeli, Chang Yang, Wendan Yan, Shouyuan Chen, Nakul Camasamudram, Shiblee Sadik, Anirudh Agrawal, Saurabh Aggrawal, Jingzheng Qin, Alireza Vahdatpour, Wenlin Chen, Santanu Kolay, Zhen, Yao
- **Affiliation:** **Meta** production ads ranking ecosystem (paper says Meta's production ads ranking ecosystem; per-author affiliation not stated on arXiv metadata used)
- **Venue:** arXiv preprint; large-scale empirical study in Meta production ads ranking
- **arXiv/PDF:** https://arxiv.org/abs/2603.24963v1 | https://arxiv.org/pdf/2603.24963v1
- **Problem background:** Modern advertising platforms maintain huge model fleets; technique propagation is O(n·k); per-model optimization slows innovation.
- **Abstract (arXiv):** Modern computational advertising platforms typically rely on recommendation systems to predict user responses, such as click-through rates, conversion rates, and other optimization events. To support a wide variety of product surfaces and advertiser goals, these platforms maintain an extensive ecosystem of machine learning (ML) models. Operating at this scale, however, creates significant development and efficiency challenges: substantial engineering effort is required to regularly refresh these models and propagate new techniques, resulting in long latencies when deploying innovations across the ecosystem. We present a large-scale empirical study comparing model performance, efficiency, and technique propagation between a standardized model-building approach and independent per-model optimization in recommendation systems. To facilitate standardization, we propose the Standard Model Template (SMT)---a framework that generates high-performance models adaptable to diverse data distributions and optimization events. By composing standardized ML model components, SMT reduces technique-propagation complexity from O(n · k) to O(n+k), where n is the number of models and k is the number of techniques. Evaluating an extensive suite of models over five global development cycles within Meta's production ads ranking ecosystem, our launched results demonstrate: (1) a 0.77% average improvement in cross-entropy at neutral serving capacity; (2) a 1.52% cumulative online metric lift; (3) a 92% reduction in per-model iteration engineering time; and (4) a 6.3× increase in technique--model pair adoption throughput.
- **Key innovations:** Standard Model Template; standardized components; O(n·k)→O(n+k); high-performance across data distributions/optimization events; five global development cycles.
- **Comparison with prior methods:** vs independent per-model optimization; launched results improve cross-entropy/online metric; reduces engineering; increases adoption throughput.
- **Experimental results with numbers:** +0.77% avg cross-entropy; +1.52% cumulative online metric; -92% per-model iteration engineering time; 6.3x technique-model pair adoption throughput; 5 global development cycles. **Not independently verified.**

---

### Category: CTR prediction

### 22. EST: Towards Efficient Scaling Laws in Click-Through Rate Prediction via Unified Modeling

- **Title (Chinese):** EST：通过统一建模实现点击率预测的高效缩放定律
- **Authors:** Mingyang Liu, Yong Bai, Zhangming Chan, Sishuo Chen, Xiang-Rong Sheng, Han Zhu, Jian Xu, Xinyang Chen
- **Affiliation:** **Taobao / Alibaba** (paper says deployed on Taobao's display advertising platform; per-author affiliation not stated on arXiv metadata used)
- **Venue:** KDD 2026; arXiv comment “Accepted by KDD2026”
- **arXiv/PDF:** https://arxiv.org/abs/2602.10811v1 | https://arxiv.org/pdf/2602.10811v1
- **Problem background:** Industrial CTR scaling; early aggregation loses token-level signals; non-unified modeling creates information bottleneck; CTR differs from LLMs in information density and modality priors.
- **Abstract (arXiv):** Efficiently scaling industrial Click-Through Rate (CTR) prediction has recently attracted significant research attention. Existing approaches typically employ early aggregation of user behaviors to maintain efficiency. However, such non-unified or partially unified modeling creates an information bottleneck by discarding fine-grained, token-level signals essential for unlocking scaling gains. In this work, we revisit the fundamental distinctions between CTR prediction and Large Language Models (LLMs), identifying two critical properties: the asymmetry in information density between behavioral and non-behavioral features, and the modality-specific priors of content-rich signals. Accordingly, we propose the Efficiently Scalable Transformer (EST), which achieves fully unified modeling by processing all raw inputs in a single sequence without lossy aggregation. EST integrates two modules: Lightweight Cross-Attention (LCA), which prunes redundant self-interactions to focus on high-impact cross-feature dependencies, and Content Sparse Attention (CSA), which utilizes content similarity to dynamically select high-signal behaviors. Extensive experiments show that EST exhibits a stable and efficient power-law scaling relationship, enabling predictable performance gains with model scale. Deployed on Taobao's display advertising platform, EST significantly outperforms production baselines, delivering a 3.27% RPM (Revenue Per Mile) increase and a 1.22% CTR lift, establishing a practical pathway for scalable industrial CTR prediction models.
- **Key innovations:** Efficiently Scalable Transformer; fully unified raw-input sequence; Lightweight Cross-Attention; Content Sparse Attention; stable efficient power-law scaling.
- **Comparison with prior methods:** vs early aggregation / partially unified CTR; vs production baselines; scaling laws; +RPM/CTR.
- **Experimental results with numbers:** +3.27% RPM; +1.22% CTR; stable power-law scaling; deployed Taobao display ads. **Not independently verified.**

### 23. CCFormer: Efficient Cross-Field Interaction and Hierarchical Sequence Compression for Industrial Recommendation at Tencent

- **Title (Chinese):** CCFormer：腾讯工业推荐中的高效跨字段交互与层次序列压缩
- **Authors:** Yunlong Wang, Huizhe Zhang, Haonan Hu, Yudong Li, Bing Wen, Jianchao Tu, Chengxiang Zhuo, Zang Li
- **Affiliation:** **Tencent** (paper title says industrial recommendation at Tencent; per-author affiliation not stated on arXiv metadata used)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2607.28070v1 | https://arxiv.org/pdf/2607.28070v1
- **Problem background:** Industrial candidate ranking needs long histories + heterogeneous features under strict compute. Need separate cross-field retrieval from intra-history modeling and compression.
- **Abstract (arXiv):** Industrial candidate-ranking systems must combine long user behavior histories with heterogeneous user and item features under strict computational budgets. We propose CCFormer, a structured interaction architecture that separates cross-field retrieval from intra-history modeling. Feature-field-separated cross-attention allows user and target queries to read an evolving history hierarchy, while local subspace token mixing contextualizes history tokens independently of candidate targets. Hierarchical sequence compression reduces the number of history tokens and provides multi-scale historical context for subsequent interactions. Experiments on two public benchmarks show higher mean AUC than the evaluated baselines, while experiments on a large-scale industrial dataset show a favorable accuracy-compute trade-off and higher training throughput than HSTU. Online A/B tests across four recommendation and advertising scenarios report system-level improvements of up to 3.57% in click-through rate, 3.86% in page views, and 1.71% in advertising revenue relative to the corresponding production baselines. CCFormer has been fully deployed in all four scenarios, demonstrating its practical scalability and effectiveness in large-scale recommendation systems.
- **Key innovations:** feature-field-separated cross-attention; local subspace token mixing; hierarchical sequence compression; separates cross-field retrieval vs intra-history modeling.
- **Comparison with prior methods:** vs HSTU and baselines; higher AUC; better accuracy-compute; higher training throughput; online A/B vs production.
- **Experimental results with numbers:** up to +3.57% CTR; +3.86% page views; +1.71% advertising revenue; higher mean AUC on two public benchmarks; fully deployed in 4 scenarios. **Not independently verified.**

### 24. TRIP: Target-Aware Rank-Time Positional Encoding + Temporal-Group Interaction for CTR Prediction

- **Title (Chinese):** TRIP：面向 CTR 预测的目标感知排名时间位置编码与时间组交互
- **Authors:** Xinxun Zhang, Yuxiang Wang, Xiaokai Zhou, Jiayue Li, Yi Li, Yue Liu, Jun Zhang, Xiaoling Zhou, Tieyun Qian, Xiao Yan, Jiawei Jiang
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2610.37140v1 | https://arxiv.org/pdf/2610.37140v1
- **Problem background:** Transformer CTR models use index/temporal positional encodings and token-level causal interaction. Most positional encodings don't beat NoPE; relaxing causal constraints within target-relative temporal groups helps.
- **Abstract (arXiv):** Click-through rate (CTR) prediction relies on historical behaviors and contextual features to estimate clicks on a target item. Existing Transformer-based CTR models often adopt index-based or temporal positional encodings and token-level causal interaction. However, we observe that most existing positional encodings do not outperform NoPE, while relaxing causal constraints within target-relative temporal groups also yields gains. These observations motivate a fundamental question: what positional encoding and interaction granularity does CTR prediction actually require? To address this question, we propose TRIP, which combines target-aware rank--time positional encoding with temporal-group interaction modeling. Specifically, Factorized Rank Encoding represents each behavior's ordinal position within the historical sequence through a low-rank factorization, while Target-Relative Time Encoding characterizes its temporal distance to the target on a coarse-to-fine scale. This joint design grounds each behavior's positional representation in its sequence context and temporal relation to the current target. Furthermore, Temporal Group-Causal Interaction enriches intra-group representations through bidirectional interaction and masked reconstruction while preserving inter-group causal order. Finally, behavior representations are condensed into compact group summaries for efficient group-level modeling in subsequent layers. Experiments on four public benchmarks show that TRIP improves AUC by up to 4.45% relative to the strongest baseline.
- **Key innovations:** Factorized Rank Encoding; Target-Relative Time Encoding; Temporal Group-Causal Interaction; masked reconstruction; group summaries; NoPE observation.
- **Comparison with prior methods:** vs NoPE; vs index/temporal positional encodings; vs token-level causal interaction; vs strongest baseline. Up to +4.45% AUC relative.
- **Experimental results with numbers:** +4.45% AUC relative on 4 public benchmarks. **Not independently verified.**

### 25. SlimFM: slim foundation models for latency-critical CTR serving

- **Title (Chinese):** SlimFM：面向低延迟 CTR 服务的精简基础模型
- **Authors:** Danyal Aftab, Anas Zafar, Assadig Abakr, Steven Davy
- **Affiliation:** not stated on arXiv
- **Venue:** NeurIPS 2026 Workshop - Long Context Foundation Model (arXiv journal_ref); note user-listed NeurIPS 2025; this record is tagged 2026 workshop
- **arXiv/PDF:** https://arxiv.org/abs/2611.11013v1 | https://arxiv.org/pdf/2611.11013v1
- **Problem background:** Full-scale LLMs in CTR pipelines are expensive online; offline caching avoids cost but loses online semantic modeling. Need latency-critical serving.
- **Abstract (arXiv):** Click-through rate (CTR) prediction is a core component of recommendation and advertising systems. Large language models (LLMs) offer rich semantic priors that improve prediction quality, particularly in cold-start and long-tail settings. Injecting a full-scale LLM into a CTR pipeline is, however, prohibitively expensive at inference time: existing LLM-enhanced CTR methods avoid this cost by caching LLM outputs offline rather than serving the LLM online. We propose a resource-efficient pipeline, SlimFM, that makes online LLM-based semantic modeling practical: (1) dependency-aware structured pruning compresses LLaMA3-8B by 44% to a 4.5B-parameter backbone; (2) LoRA-based field-aware fine-tuning trains the pruned model to produce discriminative field-level semantic embeddings from lightweight textual prompts; (3) a semantic-guided fusion module injects these embeddings into the feature interactions of a conventional CTR model. Across four datasets and six CTR backbones, SlimFM retains over 99% of uncompressed-model accuracy while reducing inference latency by up to 3.4x relative to existing LLM-enhanced baselines.
- **Key innovations:** dependency-aware structured pruning; LLaMA3-8B→4.5B; LoRA field-aware fine-tuning; semantic-guided fusion.
- **Comparison with prior methods:** vs offline-cached LLM CTR; vs full-scale LLM; vs six CTR backbones; vs LLM-enhanced baselines.
- **Experimental results with numbers:** -44% params; 4.5B; >99% accuracy retained; up to 3.4x latency reduction; 4 datasets; 6 backbones. **Not independently verified.**

---

### Category: Games

### 26. Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds

- **Title (Chinese):** Game408：长程叙事游戏世界中从线索到行动的深度推理
- **Authors:** Jing Wang, Modi Jin, Shichao Chen
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.35460v1 | https://arxiv.org/pdf/2611.35460v1
- **Problem background:** Long-horizon narrative reasoning games require integrating clues, retrieving memories, acquiring evidence, advancing story through actions. Reasoning and execution are interdependent; shared outcome signal hides intent vs execution errors.
- **Abstract (arXiv):** Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides fine-grained supervision across 54 games, 408 checkpoints, and over 24K human reasoning and action records. Building on Game408, we introduce GameHunter. Supervised fine-tuning establishes reasoning and action generation, followed by stage-wise decoupling through action bootstrapping to focus on execution. Local distillation on autonomous trajectories then jointly trains reasoning and actions for sustained coordination. Experiments show that GameHunter outperforms general-purpose models and existing game agents in both task completion rate and action selection accuracy on long-horizon reasoning games. Ablations validate the effectiveness of stage-wise decoupling and local distillation for autonomous trajectory generation.
- **Key innovations:** Game408 dataset; 54 games; 408 checkpoints; >24K human reasoning/action records; GameHunter; SFT + action bootstrapping + local distillation; stage-wise decoupling.
- **Comparison with prior methods:** vs general-purpose models and existing game agents; vs no stage-wise decoupling / no local distillation. Numeric effect sizes not in arXiv metadata used.
- **Experimental results with numbers:** 54 games; 408 checkpoints; 24K+ records; higher task completion + action accuracy; ablations. **Not independently verified.**

### 27. Normalizing Flows are Capable World Models

- **Title (Chinese):** 归一化流是有能力的世界模型
- **Authors:** Zijia Li, Yong-Hyun Park, Shusheng Yang, Jiatao Gu
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint; earlier version accepted at CoRL 2026 Workshop LEAP
- **arXiv/PDF:** https://arxiv.org/abs/2611.33872v1 | https://arxiv.org/pdf/2611.33872v1
- **Problem background:** World models need action-conditioned future prediction and planning. Invertible observation encoding can train representation + dynamics jointly by exact conditional likelihood. Need game/world benchmarks.
- **Abstract (arXiv):** A world model lets an agent anticipate the consequences of its actions and use imagined futures to make decisions. We introduce Normalizing-Flow World Model (NFWM), which pairs an invertible observation encoder with an action-conditioned probabilistic predictor. Because the encoder is invertible, the predicted distribution over latent states defines a distribution over future observations. Maximizing the exact conditional likelihood of those observations therefore trains the representation and dynamics jointly. An agent can plan directly in the learned latent space and decode sampled trajectories to inspect possible futures. On Teleport, these samples capture the two possible outcomes of the same action. In Flappy Bird, a world model trained by likelihood alone supports reward-based planning that reaches 100 pipes in all ten evaluated games. For goal-conditioned control, an auxiliary inverse-dynamics objective shapes the coordinates used to compare predicted states with a goal. On LIBERO, NFWM uses this distance to select successful action sequences more often than LeWM and SMWM. In Atari Boxing, training on imagined trajectories improves a policy beyond its behavior-cloned initialization.
- **Key innovations:** NFWM; invertible encoder + action-conditioned probabilistic predictor; exact conditional likelihood; joint representation/dynamics training; latent planning; inverse-dynamics objective; imagined trajectory training.
- **Comparison with prior methods:** vs LeWM, SMWM; vs behavior-cloned initialization; Flappy Bird reward planning; LIBERO; Atari Boxing.
- **Experimental results with numbers:** Flappy Bird 100 pipes in all 10 evaluated games; Teleport captures two outcomes; LIBERO better than LeWM/SMWM; Atari Boxing improves beyond behavior cloning; exact tables not in metadata used. **Not independently verified.**

### 28. Kant-Q: A Q-Learning Algorithm for Kantian Equilibrium in Symmetric Markov Games

- **Title (Chinese):** Kant-Q：面向对称马尔可夫博弈的康德均衡 Q 学习算法
- **Authors:** Rishi Bharadwaj, Sujit Gujar, Yadati Narahari
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.34536v1 | https://arxiv.org/pdf/2611.34536v1
- **Problem background:** MARL usually targets Nash equilibria, often Pareto-inefficient in mixed-motive games. Kantian equilibrium: each agent plays action it would want all agents to adopt; in symmetric games, optimal common policy.
- **Abstract (arXiv):** AI agents increasingly interact with one another, and many of these interactions are mixed-motive games, which have posed a persistent challenge for learning algorithms. Most multi-agent reinforcement learning (MARL) algorithms are designed to reach Nash equilibria, yet in many such games these equilibria are Pareto-inefficient. We instead study Kantian equilibria, an economic solution concept in which each agent plays the action it would want all agents to adopt. In symmetric games, this corresponds to an optimal common policy. We propose Kant-Q, a Q-learning algorithm in which each agent learns action profiles where all agents play the same action. Each update is then a sample from a single-agent MDP, so Kant-Q inherits the convergence guarantees of standard Q-learning. We show that every symmetric Markov game has a pure Kantian equilibrium. We also prove that all agents' Q-tables converge to the same limit, whose greedy policy is such an equilibrium, and that greedy play converges whenever the optimal common action is unique at every state. We further show that in a subclass of symmetric monotone games, the Kantian equilibrium is Pareto-efficient among pure strategy profiles and strictly individually rational. Empirically, on the iterated Prisoner's Dilemma and the GovSim fishery with up to 200 agents, Kant-Q learns the Kantian equilibrium, while the baselines underperform.
- **Key innovations:** Kantian equilibrium; common-policy Q-learning; convergence proofs; Pareto-efficiency + individual rationality in symmetric monotone games; universalization for cooperative AI-AI.
- **Comparison with prior methods:** vs Nash-equilibrium MARL; vs baselines on iterated Prisoner's Dilemma + GovSim; Pareto improvement.
- **Experimental results with numbers:** iterated Prisoner's Dilemma; GovSim fishery up to 200 agents; Kant-Q learns equilibrium; baselines underperform. No numeric effect sizes in arXiv metadata used. **Not independently verified.**

---

### Category: Code execution prediction

### 29. Internalized Experience: How Training Data Shapes Memory Formation in LLMs (FSMem)

- **Title (Chinese):** 内化经验：训练数据如何塑造 LLM 的记忆形成（FSMem）
- **Authors:** Xianxuan Long, Xinnan Dai, Kai Guo, Jiliang Tang
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.28613v1 | https://arxiv.org/pdf/2611.28613v1
- **Problem background:** Parametric memory can retain reusable task rules. Unclear how training data content/organization shapes internalization. Need evaluate rule reuse across synthetic worlds, planning, code execution.
- **Abstract (arXiv):** Parametric memory enables large language models (LLMs) to retain information from past experience and reuse it in subsequent tasks. Yet how training data supports the internalization of reusable task rules remains unclear. We introduce FSMem (Finite-State Machine Memory), a state-transition framework for constructing training data and studying how data content and organization shape memory formation. We evaluate rule reuse across synthetic worlds, classical planning, and code execution through valid-action identification and execution-outcome prediction, complemented by next-operation prediction in code. Our experiments reveal several systematic learning patterns. Under matched training conditions, even unchanged task rules become harder to internalize when learned alongside a larger variety of action types; by contrast, scaling the training data to provide broader state-action coverage generally improves rule learning. We further find that training at a single execution depth produces depth-specialized behavior, with models performing best when training and test executions have similar lengths. Motivated by this finding, we construct cumulative corpora that combine short and long trajectories, which can outperform long-trajectory-only training while using fewer training tokens. Together, these results demonstrate that the same task rules can be internalized differently depending on how execution experience is constructed, and that understanding these learning patterns can guide the design of more effective training data for parametric memory.
- **Key innovations:** FSMem; state-transition data construction; valid-action identification; execution-outcome prediction; next-operation prediction; code execution evaluation; cumulative short+long trajectories.
- **Comparison with prior methods:** unchanged rules harder with more action-type variety; broader state-action coverage helps; single-depth training yields depth-specialized; cumulative corpora beat long-only with fewer tokens. No external baseline table in metadata.
- **Experimental results with numbers:** synthetic worlds + classical planning + code execution; short+long cumulative uses fewer training tokens; depth-specialization; exact numeric tables not in metadata used. **Not independently verified.** This is a strong candidate for "code execution prediction" coverage.

### 30. Spec2Weights: Certifying Networks that a Language Model Writes from a Specification

- **Title (Chinese):** Spec2Weights：认证语言模型从规范生成的网络
- **Authors:** Soumik Bhattacharjee, Musa Tur Farazi, Md Nasir Uddin, Tishna Sabrina, Chowdhury Mohammad Rakin Haider
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.34711v1 | https://arxiv.org/pdf/2611.34711v1
- **Problem background:** LM writes weights of small MLP/CNN/RNN/GNN from plain-language spec, no data/gradient. Need prove exactness in float32 arithmetic actually run.
- **Abstract (arXiv):** A language model can write the weights of a small MLP, CNN, RNN or GNN from a plain-language specification, with no data and no gradient step. We ask when such a network can be proved exact in the float32 arithmetic it actually runs in. A float-safety lemma makes exhaustive float32 enumeration a proof for any summation order, and a layered error bound covers networks whose weights are not short binary fractions. With dynamic programming, template checks, an SMT proof, breadth-first search and induction for weight-tied recurrences, this certifies 12 of 15 written networks (one after a single constant fix) on every input of a stated domain (up to 10^16 inputs, or every graph or grid up to a size bound), in a minute of CPU or less each. The certificates also say where a network stops being exact: the shortest-path network is exact iff the distance is at most 4,096 and fails at the predicted hops. Thirty new specifications were each written by a fresh session of one model family (Claude Opus 5.5). Twenty-five first submissions are certified exact for any summation order; the five tax schedules stay within $0.11 of the true tax at every whole dollar in one fixed float32 run. An open 27B model passes 23 of the 30, and 25 with more thinking and code execution, so the method transfers in part. We also prove two limits of learning from examples: input coordinates never active in training cannot be learned from more in-range data, and Luhn-type checksums have exponentially small target-dependent gradient variance across their family.
- **Key innovations:** float-safety lemma; exhaustive float32 proof; layered error bound; DP + template checks + SMT + BFS + induction; certificates; code execution as part of evaluation.
- **Comparison with prior methods:** vs tuned gradient descent on same architectures; vs uncertified LM-written weights; certifies exactness; open 27B vs one model family.
- **Experimental results with numbers:** 12/15 certified; 1 after constant fix; up to 10^16 inputs; ≤1 min CPU; 30 new specs; 25/30 first submissions certified; open 27B 23/30 or 25/30 with more thinking+code execution; shortest-path exact iff distance ≤4096; tax error ≤$0.11. **Not independently verified.**

---

### Category: Agent systems

### 31. Agent Recovery Gone Wrong: Measuring Harm Beyond Duplicate Calls

- **Title (Chinese):** 代理恢复出错：度量超越重复调用的危害
- **Authors:** Artem Trofimov, Boris Novikov
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.31554v1 | https://arxiv.org/pdf/2611.31554v1
- **Problem background:** Code-executing LLM agents submit code blocks issuing API writes. If block fails after some writes, agent rewrites and continues. Need measure harmful recovery, not just duplicate calls.
- **Abstract (arXiv):** Code-executing LLM agents submit blocks of code that issue several API writes. If a block fails after some of its writes have taken effect, the agent rewrites the block and continues. It is unknown how often such a recovery harms the external state when the failure occurs naturally in the code written by the agent. In this paper, we measure it on recorded trajectories of AppWorld agents. In a stratified random sample of 200 candidate episodes across ten models, 145 are partial executions confirmed by the database state. In the sample, 30 of 143 confirmed partial executions with a determinable outcome are followed by a harmful recovery, and its violation remains at the end of the run, which gives a stratification-weighted estimate of 24.6%. Two thirds of the harmful recoveries duplicate an effect, and the rest delete user data or make a wrong first-time write, e.g., an order of a wrong product. A rule that searches for repeated calls finds 75% of duplications but only 41% of all harm. We also examine two sources of operation identity for an idempotency contract. In a small pilot (17 episodes, one local model), identifiers supplied by the model do not detectably reduce harm, because the model issues a new identifier for the same operation. Identity derived from the call content, evaluated counterfactually on the sample, would have matched every harmful write in 14 to 18 of the 30 harmful recoveries, but in none of those with a wrong first-time write, and it would also have matched writes required by the task in 30 episodes. Based on these results, we outline design requirements for safer agent recovery.
- **Key innovations:** measures harmful recovery beyond duplicate calls; AppWorld trajectory analysis; stratification-weighted estimate; idempotency contract analysis; content-derived operation identity; design requirements.
- **Comparison with prior methods:** vs repeated-call detection; duplicate-call rule finds 75% duplications but only 41% harm; model-supplied identifiers don't reduce harm; content-derived identity tradeoffs. 
- **Experimental results with numbers:** 200 episodes; 10 models; 145 partial executions; 143 determinable; 30 harmful recoveries; 24.6% weighted; 2/3 duplicate effect; 1/3 delete/wrong first-time; repeated-call rule 75% duplication recall / 41% harm recall; pilot 17; content-identity 14-18/30; 30 false matches. **Not independently verified.**

### 32. AgentLens: Graph-guided Security Auditing for LLM-based Agents

- **Title (Chinese):** AgentLens：面向 LLM Agent 的图引导安全审计
- **Authors:** Peizhuo Lv, Tao Chen, Mengya Shi, Ziyu Lin, Yuxuan Chen, Ruigang Liang, Tianwei Zhang, Wei Dong, XiaoFeng Wang
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.34380v1 | https://arxiv.org/pdf/2611.34380v1
- **Problem background:** LLM-based agents couple LLM with tools/files/APIs/execution. Implementation weaknesses + insecure interactions can cause RCE, file access, SQL injection, leakage. Need pre-deployment auditing.
- **Abstract (arXiv):** LLM-based agents are emerging as a key paradigm for automating software engineering by coupling LLM-driven decision-making with external tools, files, APIs, and execution environments. However, weaknesses in agent implementations and insecure interactions between the agent and external resources can lead to severe consequences, including remote code execution, arbitrary file access, SQL injection, and data leakage. This makes pre-deployment auditing essential for systematically identifying implementation weaknesses and validating whether they can manifest as concrete security risks in realistic agent workflows. Existing approaches either focus on specific vulnerability classes or lack the capability to validate whether identified static weaknesses correspond to executable exploits. In this paper, we propose AgentLens, a systematic auditing framework for LLM-based agents. AgentLens analyzes the target agent's implementation, component interactions, and built-in defenses, and organizes them into an Audit Knowledge Graph that captures how these factors interact to expose potential security risks. Based on this graph, AgentLens derives candidate attack paths, generates path-specific validation payloads, and constructs realistic multi-turn audit scenarios that place these payloads in task-relevant contexts to validate whether suspected risks manifest as security-violating behaviors during execution. Across five widely-used agent applications, each with over 24,000 GitHub stars, AgentLens identifies 44 vulnerabilities, and every vulnerability is validated by being triggered during execution. Compared with the state-of-the-art approach (AgentFuzz), AgentLens detects 3.67× more vulnerabilities. To date, 12 reported issues have been assigned CVE IDs.
- **Key innovations:** Audit Knowledge Graph; candidate attack paths; path-specific payloads; realistic multi-turn audit scenarios; executable validation; CVE assignment.
- **Comparison with prior methods:** vs AgentFuzz; vs specific-class/static-only; 3.67x more vulnerabilities; every vuln triggered.
- **Experimental results with numbers:** 5 apps >24k stars; 44 vulnerabilities; 100% triggered; 3.67x vs AgentFuzz; 12 CVE IDs. **Not independently verified.**

### 33. OmniEVIE: Evidence-Vector-Informed Embedding for Multi-modal Retrieval

- **Title (Chinese):** OmniEVIE：面向多模态检索的证据向量信息嵌入
- **Authors:** Zifei Wang, Wei Wen, Qiang Ji, Qian-Wen Zhang, Ruizhi Qiao, He Liu, Xing Sun, Qiang Lin
- **Affiliation:** **Tencent** (arXiv search match; per-author affiliation not stated on arXiv metadata used)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.32203v1 | https://arxiv.org/pdf/2611.32203v1
- **Problem background:** Multimodal retrieval must match dense pages, entities, ordered video, agent tools/memory. Single-vector loses local evidence; cross-encoders reread every item; uncompressed late interaction too large.
- **Abstract (arXiv):** Multimodal retrieval must match dense pages, fine-grained entities, ordered video, and agent tools and memory. Single-vector embeddings lose local evidence, cross-encoders reread every recalled item online, and uncompressed late interaction is too large to serve. We present OmniEVIE, a 4.5B multi-vector embedding model covering text, images, visual documents, video, and tools with one compressed index and a three-stage retriever. Each record stores at most 128 int8 vectors of dimension 64 (9,472 [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** 4.5B multi-vector embedding; text/images/visual documents/video/tools; compressed index; three-stage retriever; at most 128 int8 vectors dim64; evidence-vector-informed embedding.
- **Comparison with prior methods:** vs single-vector; vs online cross-encoder; vs uncompressed late interaction; quantitative tables not reproduced from truncated metadata.
- **Experimental results with numbers:** 4.5B; 128 int8 vectors; dim 64; numeric benchmark values not in truncated metadata used. **Not independently verified.**

---

### Category: Generative models

### 34. DreamRealm: Exploring and Materializing Hallucination Worlds for Trustworthy Vision-Language Models

- **Title (Chinese):** DreamRealm：探索并具象化幻觉世界以构建可信视觉语言模型
- **Authors:** Benlei Cui, Chunyang Chai, Yiliang Zhang, Xiaoqian Xia, Chengwen Yao, Song Li, Longtao Huang, Yuwen Zhai, Haiwen Hong
- **Affiliation:** not stated per-author on arXiv; code/model org **Alibaba-VELLDEPTH**; model `Alibaba-VELLDEPTH/Qwen35-9b-DreamRealm`; arXiv search match. **Do not treat as verified per-author Alibaba affiliation unless arXiv explicitly lists it.**
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.06433v2 | https://arxiv.org/pdf/2611.06433v2
- **Code/model:** https://github.com/Alibaba-VELLDEPTH/DreamRealm | https://huggingface.co/Alibaba-VELLDEPTH/Qwen35-9b-DreamRealm
- **Problem background:** MLLMs remain prone to visual hallucinations when correct responses depend on subtle visual details. Prior contrast construction uses retrieval/generation/editing not targeted at the model's own hallucinations; response correction/preference learning leaves image-input supervision underexplored.
- **Abstract (arXiv):** Multimodal large language models (MLLMs) remain prone to visual hallucinations when correct responses depend on subtle visual details. One line of post-training methods constructs visual contrasts through image retrieval, generation, or editing to improve fine-grained perception. However, these contrasts are not built around the model's own hallucinations, making it difficult to ensure that supervision targets its actual perceptual confusions. Another line suppresses hallucinated outputs through response correction or preference learning under fixed image conditions, but leaves the design of supervision signals on the image-input side underexplored. Inspired by how humans correct misconceptions, we introduce DreamRealm, a post-training framework that explores diverse latent hallucinated responses, minimally edits original images to make them valid, and trains the model to assign each response to its supporting image. Our data construction pipeline, RealmForgePipe, mines observed and latent hallucinations from a target model and materializes them through image editing. Using hallucinations mined from Qwen3.5-9B, we construct the Realized Hallucination Dataset (RealmSet). Our training objective, RealmMatch, constructs a likelihood score matrix across image--response combinations and combines supervised learning with bidirectional contrastive losses to reinforce correct matches and suppress mismatches. Compared with the original Qwen3.5-9B model, DreamRealm improves performance across six visual perception and hallucination benchmarks, including gains of 7.26 percentage points in HallusionBench accuracy and 11.34 percentage points in MMVP pair accuracy. Together with ablation studies on data construction and training methods, these results demonstrate that hallucination assignment is a promising paradigm for improving visual perception and mitigating hallucinations.
- **Key innovations:** DreamRealm; RealmForgePipe; RealmSet; RealmMatch; mine observed + latent hallucinations; minimal image editing; image-response assignment; bidirectional contrastive losses.
- **Comparison with prior methods:** vs visual contrast from retrieval/generation/editing; vs response correction/preference learning; vs original Qwen3.5-9B; improves six benchmarks.
- **Experimental results with numbers:** +7.26 pp HallusionBench accuracy; +11.34 pp MMVP pair accuracy; six benchmarks; Qwen3.5-9B baseline; ablations. **Not independently verified.**

### 35. WeMM-Ecom: Advancing Multimodal Content Understanding for WeChat E-Commerce

- **Title (Chinese):** WeMM-Ecom：推进微信电商的多模态内容理解
- **Authors:** Binhui Xie, Jinmin Li, Haomiao Tang, Guangting Wang, Song Jin, Jianwei Zhu, Fengyun Rao, Jing Lyu
- **Affiliation:** **Tencent** (WeChat E-Commerce; arXiv search match; per-author affiliation not stated on arXiv metadata used)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.30662v1 | https://arxiv.org/pdf/2611.30662v1
- **Problem background:** WeChat e-commerce needs multimodal content understanding while retaining general-purpose performance. Need scalable multimodal LLMs for e-commerce + general tasks.
- **Abstract (arXiv):** We present WeMM-Ecom, a family of multimodal large language models that deliver frontier e-commerce capabilities while achieving state-of-the-art general-purpose performance at their respective scales. The family spans five sizes, from a 0.8B dense model to a 35B mixture-of-experts model with 3B active parameters. Our training pipeline begins with two-stage continued pre-training that progressively raises the proportion of e-commerce data within a diverse multimodal data mixture, followed by hyb [arXiv truncation in this run; full abstract on arXiv].
- **Key innovations:** WeMM-Ecom family; 0.8B→35B MoE 3B active; two-stage continued pre-training; e-commerce data mixture; hybrid post-training; e-commerce + general-purpose.
- **Comparison with prior methods:** state-of-the-art general-purpose at scale; quantitative tables not reproduced from truncated metadata.
- **Experimental results with numbers:** 5 sizes; 0.8B dense; 35B MoE/3B active; numeric benchmark values not in truncated metadata used. **Not independently verified.**

---

### Category: Sequential modeling

### 36. EVOLVE: Uncertainty-Aware Multivariate Time Series Anomaly Prediction with Adaptive Prototype Memories

- **Title (Chinese):** EVOLVE：基于自适应原型记忆的不确定性感知多变量时间序列异常预测
- **Authors:** Jianxin Jin, Kai Zhao, Shiyan Hu, Yang Shu, Peng Chen, Meng Wang, Zhongwen Rao, Yijie Li, Jing Wang, Bin Yang, Chenjuan Guo
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint; arXiv comment says earlier version submitted to KDD 2026 on February 9, 2026. This is not independently confirmed as a KDD 2026 accepted main-track paper in arXiv metadata.
- **arXiv/PDF:** https://arxiv.org/abs/2610.32189v1 | https://arxiv.org/pdf/2610.32189v1
- **Problem background:** Unsupervised multivariate time series anomaly prediction needs estimate future anomaly risk. Perturbation-based methods share perturbations across variables/contexts and learn deterministic history-to-future evolution; reality is variable/context-dependent and multi-trajectory.
- **Abstract (arXiv):** Unsupervised multivariate time series anomaly prediction (AP) aims to estimate future anomaly risks from current observations, providing early-warning signals for proactive intervention and maintenance in complex systems. Existing unsupervised AP methods follow a perturbation-based paradigm, where predefined or random perturbations are injected into historical windows to simulate abnormal future evolution. However, these methods share perturbations across different variables and contexts, and learn deterministic history-to-future evolution. In reality, anomaly evolution is variable- and context-dependent: the same perturbation may be amplified into abnormal future dynamics in one variable or context, while being absorbed as normal fluctuation in another. In addition, future evolution is not uniquely determined by a historical window, since similar histories may lead to multiple plausible trajectories, such as gradual degradation or abrupt changes. To address these problems, we propose EVOLVE, a unified framework that models unsupervised AP via variable- and context-conditioned perturbations and uncertainty-aware future reasoning. EVOLVE constructs context-specific anomaly perturbations through an adaptive anomaly prototype memory, which can dynamically update and retrieve relevant perturbations at the variable level. EVOLVE models uncertainty by sampling multiple latent historical states and decoding through complementary smooth and deviation-amplifying evolution hypotheses, and the disagreement among decoded future trajectories is used to estimate future anomaly risk. Extensive experiments on six real-world benchmark datasets demonstrate that EVOLVE consistently outperforms state-of-the-art anomaly prediction baselines.
- **Key innovations:** variable/context-conditioned perturbations; adaptive anomaly prototype memory; dynamic update + retrieval; multiple latent historical states; smooth + deviation-amplifying hypotheses; disagreement-based risk; uncertainty-aware future reasoning.
- **Comparison with prior methods:** vs perturbation-based AP; vs shared perturbations; vs deterministic history-to-future; SOTA baselines on six datasets.
- **Experimental results with numbers:** six real-world benchmarks; consistent outperformance; no numeric effect sizes in arXiv metadata used. **Not independently verified.**

### 37. Generative Archetype-Grounded Item Representations for Sequential Recommendation (GenAIR)

- **Title (Chinese):** 面向序列推荐的生成式原型约束物品表示（GenAIR）
- **Authors:** Yifan Li, Jiahong Liu, Xinni Zhang, Hao Chen, Yankai Chen, Wenhao Yu, Jianting Chen, Irwin King
- **Affiliation:** not stated on arXiv
- **Venue:** WWW 2026 Oral; arXiv comment “Accepted by WWW 2026 (Oral)”
- **arXiv/PDF:** https://arxiv.org/abs/2606.11023v1 | https://arxiv.org/pdf/2606.11023v1
- **Code:** https://github.com/AI-Santiago/GenAIR
- **Problem background:** Sequential recommendation is bottlenecked by item representation quality. Pretrained LLMs provide semantics but static attribute encoding overlooks target audience; semantic space can diverge from actual user behavior.
- **Abstract (arXiv):** Sequential recommendation aims to predict users' next interaction with items by analyzing their historical behavior. However, the limited quality of item representations remains a critical bottleneck. While pre-trained large language models (LLMs) can provide rich semantic representations, existing approaches only rely on static encoding of fixed attributes, overlooking the crucial role of target audiences in defining item identity. Moreover, the semantic space struggles to reflect actual user behavior, resulting in a significant gap between semantic representations and behavioral patterns. To address these limitations, we propose GenAIR, a general framework that empowers sequential recommendation with Generative Archetype-grounded Item Representations. Specifically, we first leverage an LLM to analyze item metadata and infer textual description of the Archetype, which represents the conceptual profile of the item's ideal target audience. We then extract the corresponding embeddings in a single forward pass. Further, to ground these generative archetypes in real-world behavior, we introduce a behavioral calibration objective, which explicitly incorporates behavioral signals from actual interactions. This objective adjusts the structure of the embedding space to reflect empirical patterns. GenAIR enables seamless integration with most existing models while maintaining high efficiency. Comprehensive experiments conducted on three real-world datasets demonstrate that GenAIR significantly improves the performance of various sequential recommendation models and consistently outperforms state-of-the-art baseline approaches.
- **Key innovations:** GenAIR; LLM-inferred Archetype; target-audience profile; single-forward-pass embedding; behavioral calibration; model-agnostic.
- **Comparison with prior methods:** vs static fixed-attribute LLM encoding; vs semantic-only space; improves various sequential models; outperforms SOTA on three datasets.
- **Experimental results with numbers:** three real-world datasets; significant improvement; no numeric effect sizes in arXiv metadata used. **Not independently verified.**

---

### Category: Benchmarks

### 38. NumEmbBench: Numerical Embeddings for CTR Prediction: A Taxonomy, Unified Benchmark, and Open-Source FuxiCTR Extension

- **Title (Chinese):** NumEmbBench：面向 CTR 预测的数值嵌入分类法、统一基准与开源 FuxiCTR 扩展
- **Authors:** Heng Yao, Hanwei Zhu, Tianying Liu, Yulou Shu, Siyun Hou
- **Affiliation:** not stated on arXiv
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2611.01090v1 | https://arxiv.org/pdf/2611.01090v1
- **Problem background:** Numerical embeddings map scalar features to vectors before CTR backbone combines fields. Need taxonomy + unified benchmark + open-source extension.
- **Abstract (arXiv):** Numerical embeddings map scalar features into vectors before a click-through rate (CTR) backbone combines the fields. To our knowledge, NumEmbBench is the first open benchmark dedicated to comparing numerical embeddings for CTR prediction. We classify 18 configurations into six mechanism-based families and evaluate them through one FuxiCTR interface. After equal-budget validation tuning, we compare frozen configurations on three datasets, nine backbones, and five seeds under a shared train-only z-score protocol. DEER has the best mean rank, but six methods lead at least one dataset--backbone setting. A matched native-scale test changes the winner in 11 of 27 settings, while paired latency measurements show that accuracy and inference cost need not move together. Code and per-seed results: https://github.com/YH-learning/NumEmbBench.
- **Key innovations:** NumEmbBench; taxonomy; 18 configs/6 families; FuxiCTR extension; shared train-only z-score; equal-budget tuning; frozen configs; accuracy-vs-latency.
- **Comparison with prior methods:** compares numerical embeddings across 3 datasets/9 backbones/5 seeds; DEER best mean rank; 6 methods lead ≥1; native-scale changes winner 11/27.
- **Experimental results with numbers:** 18 configs; 6 families; 3 datasets; 9 backbones; 5 seeds; DEER best mean; 6 leaders; 11/27 native-scale winner changes; code+per-seed. **Not independently verified.**

---

## Top-lab coverage summary

| Lab | Papers in this digest | Affiliation evidence | Notable papers |
|---|---:|---|---|
| Google DeepMind | 2 | arXiv HTML lists Google DeepMind; paper audits other labs | `Reliable Behavior Discovery...`, `Transparency Disclosures...` |
| OpenAI | 1 indirect | authors not OpenAI-affiliated; paper evaluates OpenAI GPT-4o | `Judge AI...` |
| Meta AI / Meta | 1 | production ads ranking ecosystem per paper; not per-author arXiv metadata | `Standard Model Template` |
| Microsoft Research | 0 new verified in this run | arXiv API rate-limited; not claiming absence | — |
| ByteDance | 1 | search match; not per-author arXiv metadata | `SepLRM` |
| Alibaba | 3 | Taobao/Alibaba; Alibaba-VELLDEPTH; search match | `From Waste to Discovery...`, `EST`, `DreamRealm` |
| Tencent | 3 | WeChat E-Commerce; search match; not per-author arXiv metadata | `CCFormer`, `OmniEVIE`, `WeMM-Ecom` |
| Kuaishou | 1 | Kuaishou Technology, Beijing, China | `UAGR` |
| Baidu | 0 new verified in this run | arXiv API rate-limited; not claiming absence | — |
| Netflix | 0 new verified in this run | arXiv API rate-limited; not claiming absence | — |
| NVIDIA | 0 new verified in this run | arXiv API rate-limited; not claiming absence | — |
| Anthropic | 1 audit reference | `Transparency Disclosures...` audits Anthropic disclosures; not author-affiliated paper | `Transparency Disclosures...` |
| Apple | 0 new verified in this run | arXiv API rate-limited; not claiming absence | — |
| Amazon | 0 new verified in this run | arXiv API rate-limited; not claiming absence | — |
| LinkedIn | 1 | deployed on LinkedIn | `CADET` |

---

## Category coverage checklist

- **AI / LLMs:** DISCO, CoT monitorability, Enforcing Axioms, Judge AI.
- **Recommendation systems:** UAGR, SepLRM, URED, ProtoFed-SP, Balancing Fine-tuning+RAG, SupLID.
- **Advertising:** pair-specific cascade auctions, CADET, SMT, EST.
- **CTR:** EST, CADET, CCFormer, TRIP, SlimFM, NumEmbBench, CTR-pairwise auction.
- **Games:** Game408, NFWM, Kant-Q.
- **Code execution prediction:** FSMem, Spec2Weights, Agent Recovery Gone Wrong.
- **Agent systems:** Agent Recovery Gone Wrong, AgentLens, OmniEVIE, CADET agent-related? no; includes agent tools/memory retrieval in OmniEVIE.
- **Generative models:** NFWM, DreamRealm, WeMM-Ecom, UAGR generative recommendation.
- **Sequential modeling:** UAGR, EVOLVE, Generative Archetype-Grounded Item Representations, FSMem, TRIP.
- **Benchmarks:** Game408, NumEmbBench, XForecast, SupLID, FSMem, Spec2Weights, AgentLens.

---

## Honest limitations

1. **websearch unavailable.** arXiv API + arXiv HTML/web search used instead. Some arXiv calls returned HTTP 429.
2. **Official proceedings not fully crawled.** Venue detection relies on arXiv `arxiv:comment`, `arxiv:journal_ref`, titles, and venue tags. Workshop/non-archival papers are marked. Some listed venues may have official proceedings papers not on arXiv; those are not included here.
3. **"New" is not guaranteed.** Checked against arXiv IDs already in this wiki at run time; not a full bibliographic dedup against every external database.
4. **Affiliation best-effort.** `not stated on arXiv` means no affiliation in arXiv metadata used. Company names from paper titles/abstracts/HTML are labeled as search matches unless arXiv explicitly lists affiliation. No affiliation invented.
5. **No full-text independent verification.** Numbers are author-reported. Some entries marked with truncated abstracts or missing numeric tables. `PDF should be consulted` where metadata was insufficient.
6. **Chinese titles are translations.** Technical terms kept in English. Not official author-provided Chinese titles.
7. **No independent benchmark reproduction.** No experiments were re-run; no online A/B results independently verified.

---

## Appendix: arXiv IDs included

2611.33830, 2611.34258, 2610.39766, 2611.13369, 2610.16131, 2610.35501, 2611.32939, 2604.15701, 2608.06947, 2603.27678, 2511.18816, 2510.20260, 2611.27104, 2611.13873, 2611.35187, 2611.02981, 2611.10356, 2611.05997, 2610.34236, 2602.11410, 2603.24963, 2602.10811, 2607.28070, 2610.37140, 2611.11013, 2611.35460, 2611.33872, 2611.34536, 2611.28613, 2611.34711, 2611.31554, 2611.34380, 2611.32203, 2611.06433, 2611.30662, 2610.32189, 2606.11023, 2611.01090.
