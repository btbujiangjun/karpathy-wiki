---
title: Conference Digest 2026-12-05
type: synthesis
created: 2026-12-05
updated: 2026-12-05
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2026-12-05

## Scope and method

- **Date:** 2026-12-05. This digest covers new papers from **ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, RecSys 2025**, plus recent general arXiv work in **AI/LLMs, recommendation systems, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, and benchmarks**.
- **Search mechanics:** `websearch` was **unavailable in this environment** (`Web search cancelled`). All searching used the **arXiv Export API** (`https://export.arxiv.org/api/query`), the `id_list` endpoint, and arXiv HTML/PDF pages. Queries: **12 venue phrases** (40 results each), **10 topic queries**, **14 top-lab sweeps** (Google DeepMind, OpenAI, Meta, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon), and **6 wide category sweeps**, yielding **1,020 unique candidate papers** after deduplication. HTTP 429 rate limits occurred and were retried.
- **"New" definition:** the paper's arXiv ID is **not already present anywhere in this wiki**. The check scanned **11,525 arXiv IDs** across all existing wiki pages, then re-checked by title against the current wiki (including sibling digests written concurrently on 2026-12-05). Papers already covered by earlier digests are excluded; this is why some venues contribute only one or two entries.
- **Venue attribution:** taken from the arXiv `comment` / `journal_ref` metadata or the arXiv page's venue statement. Workshop, Findings, and non-archival papers are explicitly labelled. No separate proceedings crawl was possible in this environment.
- **Affiliation:** best effort from the **PDF page 1** author block; **"not stated on arXiv"** is used when no institution is recoverable. A company name appearing in an abstract or reference list is not treated as proof of affiliation.
- **Evidence level:** abstracts are quoted from arXiv metadata; **key innovations and prior-method comparisons are my summaries**; numeric results are **author-reported** unless marked otherwise. No independent reproduction or full-text numeric audit was performed.
- **Honest coverage notes:** **(1) CTR:** no *new* CTR-specific paper survives deduplication in this window — the wiki already covers the recent CTR stream (DNA, X-split Argus, MTL-MHOL, HME-PFD, HELIX, etc.); the closest new work is marketing-incentive allocation (UADT) below. **(2) Advertising:** the newest ad-ranking/CTR papers (Scenario-/Value-Aware Ad Scaling, AdLoop, OmniPreRank, REAL) are already in the wiki; the entries below are the genuinely new advertisements/auction/marketplace papers. **(3) AAAI 2026 / CIKM 2025 / RecSys 2025:** most fresh arXiv matches are workshop papers, so focus-area coverage is thin. **(4) No proceedings-only paper was independently verified.**
- **Language:** source papers are English; this page is English. Chinese titles are given as `Title (Chinese)`. Technical terms stay in English.

---

## Conference / venue sections

### ICML 2026

#### Category: AI safety / optimization theory

### 1. Probabilistic Robustness Certificates against Adversarial Attacks

- **Title (Chinese):** 对抗攻击的概率鲁棒性证书
- **Authors:** Sara Taheri, Majid Zamani
- **Affiliation:** @@AFF:2612.04159@@
- **Venue:** ICML 2026 (main track), PMLR 306:118037-118055
- **arXiv/PDF:** https://arxiv.org/abs/2612.04159v1 | https://arxiv.org/pdf/2612.04159v1
- **Problem background:** Adversarial defenses either lack formal guarantees or impose restrictive assumptions on model family, threat model, or perturbation budget; many certify only a single point. They also ignore the stochasticity of modern training, so a guarantee may not hold for the *trained* model.
- **Abstract (arXiv):** The growing use of machine learning in safety-critical settings heightens vulnerability to adversarial attacks. Existing defense mechanisms typically either lack formal guarantees or depend on restrictive assumptions about the model family, the threat model, or the perturbation budget, and many only offer point-wise certification. Importantly, they often overlook the inherent stochasticity of modern training pipelines, which undermines their practical reliability. We introduce a probabilistic framework that views gradient-based training as a discrete-time stochastic dynamical system and formulates adversarial robustness as a safety verification task. Leveraging barrier certificates (BCs), we derive sufficient conditions to probabilistically certify a robust radius against worst-case $\ell_p$-bounded perturbation, guaranteeing that the final model parameters remain within a safe set. For tractable computation, we represent BCs with neural networks and obtain probably approximately correct (PAC) guarantees through a scenario convex problem. Our method identifies the largest certified radius for which the trained model is probabilistically accurate with a specified confidence level. Experiments on MNIST, SVHN, and CIFAR-10 show that our framework offers formal robustness guarantees under stochastic training, while being model-agnostic and not requiring prior knowledge of the attack strategy.
- **Key innovations:** Training is modeled as a discrete-time stochastic dynamical system; adversarial robustness becomes safety verification; neural barrier certificates with PAC guarantees via a scenario convex program; yields the largest certified radius at a specified confidence.
- **Comparison with prior methods:** Unlike deterministic point-wise certification and defenses tied to a model family or attack model, this is model-agnostic, applies under stochastic training, and needs no knowledge of the attack strategy.
- **Experimental results with numbers:** MNIST, SVHN, CIFAR-10; certified radii are derived at a given confidence level (exact per-dataset radii are in the paper, not in the abstract). **Author-reported.**

---

### 2. Gaussian Self-Attention at Long Contexts: Sharp Rates, Score Rank, and Causal Masks

- **Title (Chinese):** 长上下文中的高斯自注意力：尖锐速率、得分秩与因果掩码
- **Authors:** Niles Yang
- **Affiliation:** @@AFF:2611.40895@@
- **Venue:** arXiv preprint (no venue stated)
- **arXiv/PDF:** https://arxiv.org/abs/2611.40895v1 | https://arxiv.org/pdf/2611.40895v1
- **Problem background:** When a softmax row concentrates on a few keys, averaging rows may still cancel value noise. Theory is lacking for how context length, score norm, and score-matrix rank jointly determine the error, especially with causal masks and KV-cache compression.
- **Abstract (arXiv):** When each softmax row concentrates on a few keys, can averaging rows still remove value noise? We study one attention head on a shared context of $n$ i.i.d. Gaussian tokens in fixed dimension, under full and causal masks. At fixed score norm $H$, the sharp worst-case exponent for the expected absolute error of a pooled 1-Lipschitz statistic is $\min\{1/2,1/(1+H^2)\}$; a two-coordinate head attains it for every $H$, answering the Gaussian case of a sharpness question of Bohbot et al. (ICML 2026). Now let the score matrix $H_nB_n$ grow with $n$, where $B_n$ has singular values $1=\sigma_{1,n}\ge\cdots\ge\sigma_{d,n}$, and put $a_n=\sqrt{2\log n}$. For i.i.d. centered unit-variance values independent of the scores, the expected squared pooled mean is the probability that two rows, sampled uniformly with replacement, draw the same key when each samples from its own weights. For either mask and $H_n\ge ha_n$ with fixed $h>0$, this risk is of order $\prod_{j=2}^d(1+a_n\sigma_{j,n})^{-1}$ uniformly in the spectrum, so for $d\ge2$ it vanishes if and only if $a_n\sigma_{2,n}\to\infty$. When $H_n\to\infty$ and $H_n=o(a_n)$, it acquires a further factor $\exp[-(2+o(1))\log n/H_n^2]$. In planar hardmax attention, a weak second direction yields different full and causal crossover curves, with rank-one endpoints $1/2$ and $1/4$. On Qwen2.5-0.5B, at a matched byte budget, a 2/4-bit value cache improves LAMBADA accuracy by 2.00 points over a 2-bit/BF16 allocation. With bit counts and measured reconstruction errors held fixed, ranking values by pooled rather than averaged squared attention changes accuracy by only $-0.17$ points (95% paired interval $[-0.60,0.27]$). With eight 16,384-token prefixes on an H100, the 2/4-bit cache cuts prefix KV storage by 36.9% and steady-state device memory by 7.4%, at the cost of a 7.5% longer decode step than BF16 in the same implementation.
- **Key innovations:** Sharp worst-case exponent for pooled attention under Gaussian tokens; a score-rank-dependent risk formula $\prod_j(1+a_n\sigma_{j,n})^{-1}$ with a necessary-and-sufficient condition for vanishing risk; separate full vs causal crossover curves; bit-allocation experiment for KV-cache compression.
- **Comparison with prior methods:** Answers (the Gaussian case of) a sharpness question from Bohbot et al. (ICML 2026); compared with BF16 and 2-bit/BF16 value-cache allocations, the 2/4-bit allocation is better at matched byte budget.
- **Experimental results with numbers:** Qwen2.5-0.5B: +2.00 LAMBADA points for 2/4-bit vs 2-bit/BF16; pooled-vs-averaged ranking effect −0.17 points [−0.60, 0.27]; on H100 with 8×16,384-token prefixes: −36.9% prefix KV storage, −7.4% steady-state device memory, +7.5% decode-step time vs BF16. **Author-reported.**

---

### AAAI 2026

#### Category: AI for science / self-supervised learning

### 3. Exploring Joint-Embedding Predictive Architectures for Self-Supervised Representation Learning of Powder X-ray Diffraction Patterns

- **Title (Chinese):** 探索联合嵌入预��架构用于粉末X射线衍射图的自监督表示学习
- **Authors:** Ming-Chiang Chang, Brian DeCost
- **Affiliation:** @@AFF:2610.33310@@
- **Venue:** AAAI 2026 Fall Symposium Series, workshop "Parsimonious Scientific Machine Learning" (workshop paper)
- **arXiv/PDF:** https://arxiv.org/abs/2610.33310v1 | https://arxiv.org/pdf/2610.33310v1
- **Problem background:** Powder XRD is the main high-throughput route to crystal structures, but lattice variation shifts peaks non-linearly (breaking matrix-factorization methods), while supervised learning faces a combinatorial explosion for multi-phase mixtures.
- **Abstract (arXiv):** Powder X-ray diffraction (XRD) is the primary high-throughput method for resolving crystal structures, a cornerstone of materials science. As high-throughput synthesis and self-driving laboratories advance, automated XRD pattern analysis has become vital for accelerating materials discovery. However, traditional matrix factorization methods fail when lattice variations cause non-linear peak shifts. At the same time, supervised learning approaches face a combinatorial explosion when handling multi-phase mixtures. To overcome these challenges, we adopt a self-supervised Joint Embedding Predictive Architecture (JEPA) to learn representation embeddings from 1D diffraction patterns. By optimizing a masked self-prediction loss directly within the latent space, the framework captures high-level crystallographic semantics. Downstream evaluations show that lightweight attentive probes trained on frozen JEPA representations achieve space group classification and lattice parameter estimation accuracy close to much larger supervised vision transformers. Furthermore, latent probing reveals that the learned representation space naturally organizes physical transformations, isolating smooth trajectories for peak broadening. Interestingly, decoding along latent paths between single-phase crystal representations yields realistic multi-phase mixture patterns, demonstrating an emergent continuous structure learned without explicit multi-phase supervision.
- **Key innovations:** JEPA with masked latent-space prediction on 1D XRD; frozen representations with lightweight attentive probes; latent space organizes physical transformations (e.g., peak broadening); interpolation between single-phase latents produces realistic multi-phase patterns without multi-phase supervision.
- **Comparison with prior methods:** Avoids the non-linear peak-shift failure of matrix factorization and the multi-phase combinatorial explosion of supervised pipelines; probe accuracy approaches much larger supervised vision transformers.
- **Experimental results with numbers:** Space-group classification and lattice-parameter estimation near larger supervised ViTs; emergent multi-phase decoding (exact metrics in the paper, not in the abstract). **Author-reported.**

---

### NeurIPS 2025

#### Category: probabilistic forecasting / generative models

### 4. Adaptive Quantization in Generative Flow Networks for Probabilistic Sequential Prediction

- **Title (Chinese):** 面向概率序列预测的生成流网络自适应量化
- **Authors:** Nadhir Hassen, Zhen Zhang, Johan Verjans
- **Affiliation:** @@AFF:2612.03658@@
- **Venue:** NeurIPS 2025 (camera-ready)
- **arXiv/PDF:** https://arxiv.org/abs/2612.03658v1 | https://arxiv.org/pdf/2612.03658v1
- **Problem background:** Calibrated probabilistic forecasts over continuous future values remain hard. GFlowNets can generate compositional objects step by step, but their action spaces are discrete and non-differentiable, which blocks direct use on continuous time series.
- **Abstract (arXiv):** Probabilistic time series forecasting, essential in domains like healthcare and neuroscience, requires models capable of capturing uncertainty and intricate temporal dependencies. While deep learning has advanced forecasting, generating calibrated probability distributions over continuous future values remains challenging. We introduce Temporal Generative Flow Networks (Temporal GFNs), adapting Generative Flow Networks (GFNs) - a powerful framework for generating compositional objects - to this sequential prediction task. GFNs learn policies to construct objects (e.g. forecast trajectories) step-by-step, sampling final objects proportionally to a reward signal. However, applying GFNs directly to continuous time series necessitates addressing their inherently discrete action spaces and ensuring differentiability. Our framework tackles this by representing time series segments as states and sequentially generating future values via quantized actions chosen by a forward policy. We introduce two key innovations: (1) An adaptive, curriculum-based quantization strategy that dynamically adjusts the number of discretization bins based on reward improvement and policy entropy, balancing precision and exploration throughout training. (2) A straight-through estimator mechanism enabling the forward policy to output both discrete (hard) samples for trajectory construction and continuous (soft) samples for stable gradient propagation. Training utilizes a trajectory balance loss objective, ensuring flow consistency, augmented by an entropy regularizer. We provide theoretical bounds on the quantization error's impact and the adaptive factor's range. We demonstrate how Temporal GFNs offer a principled way to leverage the structured generation capabilities of GFNs for probabilistic forecasting in continuous domains.
- **Key innovations:** Temporal GFlowNets for continuous forecasting; curriculum-based adaptive quantization driven by reward improvement and policy entropy; straight-through estimator giving hard samples for trajectories and soft samples for gradients; trajectory-balance loss plus entropy regularization; theoretical bounds on quantization error and adaptive factor range.
- **Comparison with prior methods:** Adapts GFlowNets (previously for compositional/discrete objects) to continuous probabilistic forecasting, addressing the discrete-action and differentiability limitations that block direct application.
- **Experimental results with numbers:** Theoretical error bounds; empirical benchmarks are in the paper (not summarized numerically in the abstract). **Author-reported.**

---

### 5. How Classifier Features Transfer to Downstream: An Asymptotic Analysis in a Two-Layer Model

- **Title (Chinese):** 分类器特征如何迁移到下游任务：两层模型中的渐近分析
- **Authors:** Hee Bin Yoo, Sungyoon Lee, Cheongjae Jang, Dong-Sig Han, Jaein Kim, Seunghyeon Lim, Byoung-Tak Zhang
- **Affiliation:** @@AFF:2611.39441@@
- **Venue:** NeurIPS 2025
- **arXiv/PDF:** https://arxiv.org/abs/2611.39441v1 | https://arxiv.org/pdf/2611.39441v1
- **Problem background:** Pretrained features transfer to new tasks without retraining, and larger datasets are believed to help, but the theoretical conditions under which transfer succeeds are unclear.
- **Abstract (arXiv):** Neural networks learn effective feature representations, which can be transferred to new tasks without additional training. While larger datasets are known to improve feature transfer, the theoretical conditions for the success of such transfer remain unclear. This work investigates feature transfer in networks trained for classification to identify the conditions that enable effective clustering in unseen classes. We first reveal that higher similarity between training and unseen distributions leads to improved Cohesion and Separability. We then show that feature expressiveness is enhanced when inputs are similar to the training classes, while the features of irrelevant inputs remain indistinguishable. We validate our analysis on synthetic and benchmark datasets, including CAR, CUB, SOP, ISC, and ImageNet. Our analysis highlights the importance of the similarity between training classes and the input distribution for successful feature transfer.
- **Key innovations:** Asymptotic two-layer analysis linking training/unseen distribution similarity to Cohesion and Separability; shows input-distribution relevance governs whether features remain distinguishable.
- **Comparison with prior methods:** Provides theoretical conditions where prior empirical "more data helps" observations hold, and when transfer fails.
- **Experimental results with numbers:** Validated on synthetic data plus CAR, CUB, SOP, ISC, ImageNet (87-page paper; no single headline number in the abstract). **Author-reported.**

---

### ICLR 2026

#### Category: multimodal region understanding / reinforcement learning theory

### 6. Grasp Any Region v2: Generalist Multimodal Region Experts at Scale

- **Title (Chinese):** 抓取任意区域 v2：规模化的通用多模态区域专家
- **Authors:** Yuhao Wang, Haobo Yuan, Haochen Wang, Yueyi Sun, Yunhai Tong, Lu Qi, Zhaoxiang Zhang, Ming-Hsuan Yang, Jason Li
- **Affiliation:** @@AFF:2612.03255@@
- **Venue:** arXiv preprint; extended version of the ICLR 2026 paper "Grasp Any Region" (GAR)
- **arXiv/PDF:** https://arxiv.org/abs/2612.03255v1 | https://arxiv.org/pdf/2612.03255v1
- **Problem background:** Multimodal LLMs describe whole images well but are unreliable about specific regions, especially cluttered scenes and interacting objects. The ICLR 2026 GAR paper handled regions via RoI-aligned feature replay, but its training data had noisy captions, it needed custom vision modules, and it catastrophically forgot general skills.
- **Abstract (arXiv):** Multimodal large language models (MLLMs) describe whole images well but remain unreliable about specific regions, especially in cluttered scenes or across interacting objects. Our conference work, Grasp Any Region (GAR), enables region-level captioning and reasoning via RoI-aligned feature replay. However, its training data contains noisy captions, while the model requires custom vision modules and suffers from catastrophic forgetting of general skills. In this paper, we address these limitations in two steps. First, we present GAR-v2, a dedicated expert for mask-based region understanding. We train it on a 2M regional dataset built by filtering mislabeled or out-of-mask captions and expanding multi-region reasoning data. Then, to avoid custom vision modules and catastrophic forgetting, we distill GAR-v2 into an original general-purpose MLLM, GAR-Lite, via privileged dual-teacher on-policy distillation. GAR-Lite generates responses from boxes and optional crops alone. Frozen GAR-v2 supervises its regional outputs with masks and RoI features, and the original MLLM supervises general prompts. On GAR-Bench, GAR-v2-9B achieves 75.0% on both VQA and captioning, outperforming GAR-8B by 15.1% and 8.3%, respectively. Across 11 general benchmarks, GAR-Lite-9B reaches 81.4%, close to its Qwen3.5-9B backbone at 81.7%, while improving by 12.4% to 21.7% on four region benchmarks to closely match its GAR-v2-9B teacher. Together, GAR-v2 and GAR-Lite offer a practical path to region-level understanding that is both accurate and general. Code, models, and demo are available at https://msalab-pku.github.io/projects/Grasp-Any-Region-v2/index.html.
- **Key innovations:** 2M filtered regional dataset; GAR-v2 mask-based region expert; privileged dual-teacher on-policy distillation into GAR-Lite, which uses only boxes and optional crops and retains general ability.
- **Comparison with prior methods:** GAR-v2-9B beats GAR-8B by +15.1% (VQA) and +8.3% (captioning); GAR-Lite-9B is within 0.3 points of its Qwen3.5-9B backbone in general average (81.4 vs 81.7) while gaining +12.4 to +21.7 points on four region benchmarks.
- **Experimental results with numbers:** GAR-Bench: 75.0% VQA and 75.0% captioning; 11 general benchmarks: 81.4%; four region benchmarks: +12.4% to +21.7%. **Author-reported.**

---

### 7. Minimax Optimal Adversarial Reinforcement Learning

- **Title (Chinese):** 极小极大最优的对抗强化学习
- **Authors:** Yudan Wang, Kaiyi Ji, Ming Shi, Shaofeng Zou
- **Affiliation:** @@AFF:2611.38536@@
- **Venue:** ICLR 2026
- **arXiv/PDF:** https://arxiv.org/abs/2611.38536v1 | https://arxiv.org/pdf/2611.38536v1
- **Problem background:** In episodic MDPs with adversarially chosen transition kernels, prior regret bounds are $\tilde{\mathcal{O}}(\sqrt{T}+C^P)$ where $C^P$ can make total regret linear in $T$. Whether sublinear regret is even possible under fully adversarial transitions was open.
- **Abstract (arXiv):** Consider episodic Markov decision processes (MDPs) with adversarially chosen transition kernels, where the transition kernel is adversarially chosen at each episode. Prior works have established regret upper bounds of $\widetilde{\mathcal{O}}(\sqrt{T} + C^P)$, where $T$ is the number of episodes and $C^P$ quantifies the degree of adversarial change in the transition dynamics. This regret bound may scale as large as $\mathcal{O}(T)$, leading to a linear regret. This raises a fundamental question: *Can sublinear regret be achieved under fully adversarial transition kernels?* We answer this question affirmatively. First, we show that the optimal policy for MDPs with adversarial transition kernels must be history-dependent. We then design an algorithm of Adversarial Dynamics Follow-the-Regularized-Leader (AD-FTRL), and prove that it achieves a sublinear regret of $\widetilde{\mathcal{O}}(\sqrt{(|\mathcal{S}||\mathcal{A}|)^K T})$, where $K$ is the horizon length, $|\mathcal{S}|$ is the number of states, and $|\mathcal{A}|$ is the number of actions. Such a regret cannot be achieved by simply solving this problem as a contextual bandit. We further construct a hard MDP instance and prove a matching lower bound on the regret, which thereby demonstrates the minimax optimality of our algorithm.
- **Key innovations:** Proves optimal policies must be history-dependent under adversarial kernels; AD-FTRL algorithm; matching lower bound establishing minimax optimality.
- **Comparison with prior methods:** Improves on the $\tilde{\mathcal{O}}(\sqrt{T}+C^P)$ bound (which can be linear) and shows a contextual-bandit reduction cannot achieve the same rate.
- **Experimental results with numbers:** Theoretical: regret $\tilde{\mathcal{O}}(\sqrt{(|\mathcal{S}||\mathcal{A}|)^K T})$ with matching lower bound; no empirical numbers in the abstract. **Theory paper.**

---
