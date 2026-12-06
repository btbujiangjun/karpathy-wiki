---
title: Conference Digest 2026-12-06
type: synthesis
created: 2026-12-06
updated: 2026-12-06
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2026-12-06

## Scope and method

- **Date:** 2026-12-06 (Sunday). This digest covers new papers from **ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, RecSys 2025**, plus general recent arXiv work in **AI/LLMs, recommendation systems, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, and benchmarks** (34 papers: 15 venue-tagged + 19 general).
- **Weekend freshness:** 2026-12-06 is a Sunday and arXiv does not announce on weekends; the freshest submission found in every lane is **2026-12-03 18:59 UTC** (all 19 general papers below are from that 2026-12-03 batch), consistent with the sibling 2026-12-06 arxiv-paper-check report. There is no 2026-12-04/05/06 submission in this run.
- **Search mechanics:** `websearch` was attempted and returned **'Web search cancelled'**, so all searching used the **arXiv Export API** (`https://export.arxiv.org/api/query`, `sortBy=submittedDate` desc) plus arXiv PDF page 1 for affiliations. Lanes: 12 venue phrases (40 results each), 10 topic lanes, 14 top-lab lanes (Google DeepMind, OpenAI, Meta AI, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon), and 7 category lanes (cs.AI/CL/IR/LG/CV/MA/GT, 60 each) -> **1,301 unique candidate papers**. Proceedings status is taken from the arXiv `comment`/`journal_ref` metadata (PMLR/ACM/OpenReview links where present); no separate proceedings crawl was possible in this environment, and no proceedings-only paper is claimed.
- **'New' definition:** the paper's base arXiv ID is **not already present anywhere in this wiki**. The dedup scan (regex tolerant of `v1`-suffixed IDs in links) found **11,617 arXiv IDs** already in the wiki at selection time, including the sibling 2026-12-05 digests and the (truncated, unindexed) 2026-12-05 conference-digest; 876 of the 1,301 candidates were new to the wiki, of which the 34 below were curated. A first-pass regex missed version-suffixed IDs and initially mis-flagged four venue papers already covered in the 2026-12-03/12-01 digests; those were caught by a full-text grep re-check and dropped (replacements noted per venue where relevant).
- **Affiliation:** best effort from **PDF page 1** author block (PyMuPDF); **'not stated on arXiv'** when no institution is recoverable there (2 papers). A company/GPU name appearing in an abstract is not treated as proof of affiliation (see the QAPT entry).
- **Evidence level:** abstracts, authors, and venue comments are **verbatim from arXiv metadata**; problem background, key innovations, and prior-method comparisons are **my summaries**; numeric results are **author-reported** unless marked otherwise. No independent reproduction or full-text numeric audit was performed; numbers not present in the abstract are marked as in-paper/not in abstract rather than invented.
- **Language:** source papers are English; this page is English with Chinese titles provided. Technical terms stay in English.

## At a glance

| # | Venue / category | arXiv | Title |
|---|---|---|---|
| 1 | ICML 2026 | [2611.36740](https://arxiv.org/abs/2611.36740v1) | Multimodal Scaling Laws for Task & Data-Optimized Models of Visual Cortex |
| 2 | AAAI 2026 Summer Symposium Series | [2607.08883](https://arxiv.org/abs/2607.08883v1) | Optimizing Against Safety Representations: Activation-Guided Adversarial Suffixes and the  |
| 3 | NeurIPS 2025 | [2610.18325](https://arxiv.org/abs/2610.18325v1) | ShoeFit: A New Dataset and Dual-image-stream DiT Framework for Virtual Footwear Try-On |
| 4 | ICLR 2026 | [2610.23404](https://arxiv.org/abs/2610.23404v1) | Information Estimation with Discrete Diffusion |
| 5 | ICLR 2026 GRaM Workshop | [2612.03882](https://arxiv.org/abs/2612.03882v1) | Eq-WaLa: Equivariant Augmentation and Regularization for Wavelet Latent Flow Matching |
| 6 | KDD 2026 | [2608.03096](https://arxiv.org/abs/2608.03096v1) | FakeI2V-Bench: Benchmarking the Applicability of Image-level Deepfake Detectors for Deepfa |
| 7 | CVPR 2026 | [2608.29252](https://arxiv.org/abs/2608.29252v1) | Dynamic Important Example Mining for Reinforcement Finetuning |
| 8 | ACL 2026 Main Conference | [2608.03411](https://arxiv.org/abs/2608.03411v1) | DUD: Decoupled Update Dynamics for Reliable Uncertainty Quantification in Large Language M |
| 9 | EMNLP 2025 | [2511.23391](https://arxiv.org/abs/2511.23391v1) | Ambiguity Awareness Optimization: Towards Semantic Disambiguation for Direct Preference Op |
| 10 | SIGIR 2026 | [2607.17457](https://arxiv.org/abs/2607.17457v1) | The Matryoshka Hypencoder |
| 11 | WWW 2026 | [2603.16800](https://arxiv.org/abs/2603.16800v1) | RaDAR: Relation-aware Diffusion-Asymmetric Graph Contrastive Learning for Recommendation |
| 12 | WWW 2026 | [2603.00502](https://arxiv.org/abs/2603.00502v1) | Trinity: A Scenario-Aware Recommendation Framework for Large-Scale Cold-Start Users |
| 13 | CIKM 2025 | [2511.13808](https://arxiv.org/abs/2511.13808v1) | Zipf-Gramming: Scaling Byte N-Grams Up to Production Sized Malware Corpora |
| 14 | CIKM 2025 | [2510.04502](https://arxiv.org/abs/2510.04502v1) | Causality-aware Graph Aggregation Weight Estimator for Popularity Debiasing in Top-K Recom |
| 15 | RecSys 2025 | [2507.20161](https://arxiv.org/abs/2507.20161v1) | Practical Multi-Task Learning for Rare Conversions in Ad Tech |
| 16 | arXiv preprint | [2612.05693](https://arxiv.org/abs/2612.05693v1) | Safety-Critical Parameters in LLMs and MLLMs: Identification, Characterization, and Interv |
| 17 | Accepted to TACL | [2612.05728](https://arxiv.org/abs/2612.05728v1) | Enhanced Two-Phase Membership Inference Attacks on Large Language Models |
| 18 | arXiv preprint | [2612.06202](https://arxiv.org/abs/2612.06202v1) | Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations |
| 19 | Submitted to Journal of Information Security and Application | [2612.05593](https://arxiv.org/abs/2612.05593v1) | PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI |
| 20 | arXiv preprint | [2612.05556](https://arxiv.org/abs/2612.05556v1) | DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidanc |
| 21 | Technical report | [2612.05953](https://arxiv.org/abs/2612.05953v1) | TraceMetis: Towards Agent Comprehensibility |
| 22 | arXiv preprint | [2612.06310](https://arxiv.org/abs/2612.06310v1) | Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing |
| 23 | Accepted at BMVC 2026; arXiv preprint | [2612.05275](https://arxiv.org/abs/2612.05275v1) | Continual Concept Erasure and Restoration of Diffusion Models |
| 24 | arXiv preprint | [2612.06258](https://arxiv.org/abs/2612.06258v1) | PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following wi |
| 25 | arXiv preprint | [2612.06106](https://arxiv.org/abs/2612.06106v1) | PQCMigrate-Bench: Can LLM Agents perform Real-World Post-Quantum Cryptographic Migrations? |
| 26 | arXiv preprint | [2612.06015](https://arxiv.org/abs/2612.06015v1) | CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows |
| 27 | arXiv preprint | [2612.05716](https://arxiv.org/abs/2612.05716v1) | SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Special |
| 28 | arXiv preprint | [2612.05672](https://arxiv.org/abs/2612.05672v1) | Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Dr |
| 29 | arXiv preprint | [2612.05252](https://arxiv.org/abs/2612.05252v1) | CurveK: Throughput-Curve Estimation for Batched Speculative Decoding |
| 30 | arXiv preprint | [2612.04967](https://arxiv.org/abs/2612.04967v1) | Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Historie |
| 31 | arXiv preprint | [2612.05562](https://arxiv.org/abs/2612.05562v1) | REMAIN: Remembering Past the Context in Streaming Egocentric Video |
| 32 | arXiv preprint | [2612.05484](https://arxiv.org/abs/2612.05484v1) | Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space |
| 33 | arXiv preprint | [2612.05312](https://arxiv.org/abs/2612.05312v1) | Real-Time Pareto Strategy Synthesis for Single-Pursuer Multi-Evader Target Guarding Under  |
| 34 | arXiv preprint | [2612.06237](https://arxiv.org/abs/2612.06237v1) | QAPT: Question-Aware Path Tracing for Vision-Language Models |

---

## Conference / venue sections

### ICML 2026

#### Category: NeuroAI / scaling laws

### 1. Multimodal Scaling Laws for Task & Data-Optimized Models of Visual Cortex

- **Title (Chinese):** 视觉皮层任务与数据优化模型的多模态扩展规律
- **Authors:** Abdulkadir Gokce, Yingtian Tang, Martin Schrimpf
- **Affiliation:** NeuroAI Lab, EPFL (PDF p.1)
- **Venue:** ICML 2026 (main track), PMLR 306:35514-35571, 2026
- **arXiv/PDF:** https://arxiv.org/abs/2611.36740v1 | https://arxiv.org/pdf/2611.36740v1
- **Problem background:** Task-optimized neural networks are the leading in-silico models of sensory cortex, but the field lacks a unified understanding of which modeling choices drive brain alignment; prior NeuroAI work is fragmented across datasets and modalities, so scaling trends are not comparable.
- **Abstract (arXiv):** Task-optimized neural networks are the leading in-silico models of sensory cortex, yet the field lacks a unified understanding of which modeling choices drive improved brain alignment. Prior NeuroAI work is fragmented across datasets and modalities, making it difficult to determine robust scaling trends. Here, we systematically investigate the scaling laws of model-to-brain alignment across 8 neural datasets (spanning electrophysiology, fMRI, EEG, and MEG) and over 600 models with diverse architectures and pretraining configurations. We report three scaling trends: (1) Pretraining saturation: Alignment improves with pretraining compute and data scale but saturates across all recording modalities. (2) Complementary fine-tuning: Hybrid task & neural data optimization yields consistent improvements in alignment that generalize across datasets and modalities. (3) Mapping scaling: Increasing the number of neural samples to fit model-to-brain mappings yields log-linear gains with the largest impact on alignment. Finally, we propose a novel subject-shared cross-attention mapping which drastically reduces parameter count and improves alignment. Taken together, these results establish multimodal scaling laws that guide resource allocation for next-generation brain models.
- **Key innovations:** Systematic audit across 8 neural datasets (electrophysiology, fMRI, EEG, MEG) and 600+ models varying architecture and pretraining: (1) pretraining saturation, (2) complementary hybrid task+neural fine-tuning, (3) mapping scaling with log-linear gains; plus a subject-shared cross-attention mapping that drastically cuts parameters while improving alignment.
- **Comparison with prior methods:** Prior work is fragmented single-dataset/single-modality; this is framed as the first unified multimodal scaling-law study and a resource-allocation guide for brain models.
- **Experimental results with numbers:** 8 datasets; 600+ models; alignment improves with pretraining compute/data but saturates in all modalities; hybrid fine-tuning gains generalize across datasets/modalities; more neural samples for mapping give log-linear gains with the largest alignment impact. Exact coefficients are in the 58-page paper, not in the abstract. **Author-reported.**

---

### AAAI 2026

#### Category: LLM safety / mechanistic interpretability

### 2. Optimizing Against Safety Representations: Activation-Guided Adversarial Suffixes and the Geometry of Refusal

- **Title (Chinese):** 针对安全表征进行优化：激活引导的对抗后缀与拒绝行为的几何结构
- **Authors:** Ege Çakar, Hannah Guan, Kayden Kehe
- **Affiliation:** Harvard University, John A. Paulson School of Engineering and Applied Sciences (PDF p.1)
- **Venue:** AAAI 2026 Summer Symposium Series (symposium paper); earlier version presented at ICLR Re-Align workshop under a different title
- **arXiv/PDF:** https://arxiv.org/abs/2607.08883v1 | https://arxiv.org/pdf/2607.08883v1
- **Problem background:** Behavioral alignment can mask fragile internal safety representations, and refusal appears mediated by low-dimensional activation directions; how such representations are structured, localized, and accessed by optimization is unclear.
- **Abstract (arXiv):** Behavioral alignment in large language models often masks fragile internal safety representations. Recent work suggests that refusal behavior is mediated by low-dimensional directions in activation space. This raises questions about how such representations are structured, localized, and accessed by optimization. We study adversarial suffix attacks as a probe of representational alignment. We introduce Activation-Guided GCG, which replaces output-based objectives with losses that directly target a model's internal refusal direction. Across several objective variants, we find that suppressing refusal globally across all layers and positions is more effective than targeting a single layer-position pair. This suggests that safety representations are distributed across the forward pass rather than causally localized to a single site. We further introduce Soft-GCG, a continuous relaxation of discrete suffix optimization using Gumbel-Softmax. Soft-GCG achieves a 33 $\times$ speedup over standard GCG while improving attack success rates. Evaluating across model scales, we find that smaller models remain vulnerable while larger models resist both activation- and suffix-based attacks at our compute-constrained settings, consistent with larger and better safety trained models being harder to jailbreak. Together, our results clarify how safety mechanisms are encoded and can be broken in contemporary models. These insights provide concrete guidance for designing more robust and representation-aware alignment strategies.
- **Key innovations:** Activation-Guided GCG replaces output-based objectives with losses targeting the internal refusal direction; finds global suppression across all layers/positions beats single layer-position targeting ( safety is distributed, not causally localized to one site); Soft-GCG continuous relaxation via Gumbel-Softmax.
- **Comparison with prior methods:** Versus standard (output-objective) GCG and single-site activation targeting; across model scales, smaller models stay vulnerable while larger models resist both activation- and suffix-based attacks at the authors' compute-constrained settings.
- **Experimental results with numbers:** Soft-GCG: 33x speedup over standard GCG while improving attack success rates. **Author-reported.**

---

### NeurIPS 2025

#### Category: generative models / virtual try-on

### 3. ShoeFit: A New Dataset and Dual-image-stream DiT Framework for Virtual Footwear Try-On

- **Title (Chinese):** ShoeFit：虚拟鞋履试穿的新数据集与双图像流 DiT 框架
- **Authors:** Yuhan Li, Zhiyu Jin, Yifan Tong, Wenxiang Shang, Benlei Cui, Xuanhong Chen, Hangcheng Zhu, Bingbing Ni
- **Affiliation:** Shanghai Jiao Tong University; Alibaba Group (PDF p.1)
- **Venue:** NeurIPS 2025
- **arXiv/PDF:** https://arxiv.org/abs/2610.18325v1 | https://arxiv.org/pdf/2610.18325v1
- **Problem background:** Virtual footwear try-on (VFTON) is underexplored versus garment try-on: matched product/model data are scarce, source shoe views and target foot poses are viewpoint-misaligned, and complex footwear materials interact with environmental lighting causing background-induced color distortion.
- **Abstract (arXiv):** Virtual footwear try-on (VFTON), a critical yet underexplored area in virtual try-on (VTON), aims to synthesize faithful try-on results given diverse footwear and model images while maintaining 3D consistency and texture authenticity. Unlike conventional garment-focused VTON methods, VFTON presents unique challenges due to (1) Data Scarcity, which arises from the difficulty of perfectly matching product shoes with models wearing the identical ones, (2) Viewpoint Misalignment, where the target foot pose and source shoe views are always misaligned, leading to incomplete texture information and detail distortion, and (3) Background-induced Color Distortion, where complex material of footwear interacts with environmental lighting, causing unintended color contamination. To address these challenges, we introduce MVShoes, a multi-view shoe try-on dataset consisting of 7305 well-annotated image triplets, covering diverse footwear categories and challenging try-on scenarios. Furthermore, we propose a dual-stream DiT architecture, ShoeFit, designed to mitigate viewpoint misalignment through Multi-View Conditioning with 3D Rotary Position Embedding, and alleviate background-induced distortion using the LayeredRefAttention which leverages background features to modulate footwear latents. The proposed framework effectively decouples shoe appearance from environmental interferences while preserving high-quality texture detail through decoupled denoising and conditioning branches. Extensive quantitative and qualitative experiments demonstrate that our method substantially improves rendering fidelity and robustness under challenging real-world product shoes, establishing a new benchmark in high-fidelity footwear try-on synthesis.
- **Key innovations:** MVShoes multi-view dataset (7,305 annotated image triplets); dual-stream DiT ShoeFit with Multi-View Conditioning via 3D Rotary Position Embedding for viewpoint misalignment and LayeredRefAttention using background features to modulate footwear latents, decoupling shoe appearance from environmental interference via separate denoising/conditioning branches.
- **Comparison with prior methods:** Versus conventional garment-focused virtual try-on methods, which do not address footwear-specific scarcity, misalignment, and lighting-driven color contamination; authors report substantial fidelity/robustness gains on challenging real-world product shoes.
- **Experimental results with numbers:** MVShoes: 7,305 well-annotated image triplets across diverse footwear categories and challenging scenarios. Per-metric tables are in the paper, not in the abstract. **Author-reported.**

---

### ICLR 2026

#### Category: generative models / information theory / equivariance

### 4. Information Estimation with Discrete Diffusion

- **Title (Chinese):** 用离散扩散进行信息估计
- **Authors:** Alberto Foresti, Giulio Franzese, Pietro Michiardi
- **Affiliation:** EURECOM, Department of Data Science, Biot, France (PDF p.1)
- **Venue:** ICLR 2026 (Poster)
- **arXiv/PDF:** https://arxiv.org/abs/2610.23404v1 | https://arxiv.org/pdf/2610.23404v1
- **Problem background:** Mutual information and related information-theoretic measures are widely used on real-world discrete data, but existing methods embed discrete data into continuous space and reuse continuous neural estimators, requiring careful embedding/estimator engineering and suffering in high dimensions.
- **Abstract (arXiv):** Information-theoretic measures, such as Mutual Information (MI), play a crucial role in understanding non-linear relationships between random variables and are widely used across scientific disciplines. Yet, their use on real-world discrete data remains challenging. Existing methods typically rely on embedding discrete data into a continuous space and apply neural estimators originally designed for continuous distributions. This process requires careful engineering for both the embedding model and estimator architecture, but suffers from issues related to high data dimensionality. In this work, we introduce InfoSEDD, a discrete diffusion-based approach that bridges information-theoretic estimation and generative modeling such that they can be used to compute Kullback-Leibler divergences. Backed by Continuous Time Markov Chains theory principles, the design of InfoSEDD is lightweight and scalable and allows seamless integration with pretrained models. We showcase the versatility of our approach through applications on motif discovery in genetic promoter data, semantic-aware model selection in text summarization, and entropy estimation in Ising models. Finally, we construct consistency tests on real-world textual and genomics data. Our experiments demonstrate that InfoSEDD outperforms alternatives that rely on the "embedding trick". Our results position InfoSEDD as a robust and scalable tool for information-theoretic analysis of discrete data.
- **Key innovations:** InfoSEDD: discrete-diffusion approach bridging information-theoretic estimation and generative modeling so generative models can compute KL divergences; grounded in Continuous Time Markov Chain theory; lightweight/scalable and integrable with pretrained models; validated with consistency tests on text and genomics data.
- **Comparison with prior methods:** Versus the 'embedding trick' (embed discrete data, then apply continuous estimators); authors report InfoSEDD outperforms those alternatives; applications include genetic-promoter motif discovery, semantic-aware model selection for summarization, and entropy estimation in Ising models. No per-task numbers in the abstract.
- **Experimental results with numbers:** Qualitative/relational results only in the abstract; **author-reported**, full tables in the paper.

---

### 5. Eq-WaLa: Equivariant Augmentation and Regularization for Wavelet Latent Flow Matching

- **Title (Chinese):** Eq-WaLa：小波隐空间流匹配的等变增强与正则化
- **Authors:** Ka-Hei Hui, Arianna Rampini, Pradyumna Reddy, Mehdi Safaee, Aditya Sanghi, Pradeep Kumar Jayaraman
- **Affiliation:** Autodesk AI Lab / Autodesk Research (PDF p.1)
- **Venue:** ICLR 2026 GRaM Workshop (Geometry-grounded Representation Learning and Generative Modeling), Proceedings Track
- **arXiv/PDF:** https://arxiv.org/abs/2612.03882v1 | https://arxiv.org/pdf/2612.03882v1
- **Problem background:** Latent implicit 3D generative models neglect rotational symmetry, so representations depend on arbitrary coordinate frames; real datasets additionally lack consistent canonical orientations.
- **Abstract (arXiv):** Despite their strong performance in compact 3D shape modeling, latent implicit generative models typically neglect geometric symmetries of 3D shapes, particularly rotation invariance, causing representations to depend on arbitrary coordinate frames rather than intrinsic shape structure. To tackle this, we propose an equivariant generative framework for 3D shapes that explicitly accounts for rotational variability during training. Our method builds on a compact wavelet-tree representation of a shape's signed distance field (SDF), enabling multi-scale, channel-efficient encoding and efficient convolutional processing. To address the common challenge of unaligned orientations in real-world datasets, we introduce two key components: (i) a novel wavelet-domain rotation augmentation scheme that enables exact on-the-fly construction of rotated inputs via the inherent equivariance of wavelet transforms, and (ii) a latent-space regularization strategy that enforces consistency under discrete latent rotations. Combined with a flow matching model trained on these augmented and regularized latents, our framework can produce high-quality 3D shapes. We validate the effectiveness of these components, showing improved reconstruction accuracy and faster generative convergence on the Thingi10K dataset, which lacks consistent canonical orientations. Furthermore, we also demonstrate the scalability of our approach to large-scale settings, including both unconditional and text-conditioned shape generation tasks on the diverse and complex Objaverse dataset.
- **Key innovations:** Compact wavelet-tree SDF representation (multi-scale, channel-efficient, convolutional); wavelet-domain rotation augmentation exploiting wavelet equivariance for exact on-the-fly rotated inputs; latent-space regularization enforcing consistency under discrete latent rotations; flow matching on the augmented/regularized latents; validated unconditioned and text-conditioned on Objaverse.
- **Comparison with prior methods:** Versus non-equivariant latent implicit generative models on unaligned data; authors report improved reconstruction accuracy and faster generative convergence on Thingi10K (no canonical orientations).
- **Experimental results with numbers:** Thingi10K reconstruction/convergence improvements and Objaverse scalability (unconditional + text-conditioned); exact numbers in the paper, not in the abstract. **Author-reported.**

---

### KDD 2026

#### Category: benchmarks / deepfake detection

### 6. FakeI2V-Bench: Benchmarking the Applicability of Image-level Deepfake Detectors for Deepfake Video Detection

- **Title (Chinese):** FakeI2V-Bench：评估图像级深伪检测器用于深伪视频检测的适用性
- **Authors:** Pei Li, Sihan Chen, Delong Ran, Tianshuo Cong
- **Affiliation:** Shandong University, School of Cyber Science and Technology; Institute for Network Sciences and Cyberspace (BNRist) (PDF p.1)
- **Venue:** KDD 2026 (to appear, Jeju, Korea, August 9-13, 2026)
- **arXiv/PDF:** https://arxiv.org/abs/2608.03096v1 | https://arxiv.org/pdf/2608.03096v1
- **Problem background:** Video generation advances are intensifying the deepfake threat while deepfake-video detection benchmarks remain underdeveloped, and whether image-level detectors work in the video domain has not been systematically assessed.
- **Abstract (arXiv):** Recent advances in video generation models have significantly intensified the deepfake threat, yet the current deepfake video detection benchmarks remain underdeveloped. In particular, the effectiveness of image-level detectors in the video domain has not been systematically assessed. To fill this gap, we present FakeI2V-Bench, a benchmark for evaluating state-of-the-art video-level deepfake detectors in challenging scenarios, with a particular focus on systematically assessing the performance of image-level deepfake detectors in the video domain. FakeI2V-Bench comprises 97,548 videos, containing content generated by the latest powerful generation models and covering a broader range of categories. Using this dataset, we conduct a systematic evaluation of eight video-level detectors and twelve representative image-level detectors. Experimental results show that the best-performing image-level detector achieves an 80.16% AUC, slightly outperforming the strongest video-level detector (i.e., 79.99% AUC). Going beyond benchmarking, we present IV-Bridge, a general framework that enhances the applicability of image-level deepfake detectors to videos. IV-Bridge employs a random forest model with statistical features to aggregate frame-level predictions, allowing eleven image-level detectors to surpass state-of-the-art video-level approaches, with the best-performing variant achieving a 93.80% AUC. Overall, FakeI2V-Bench establishes a rigorous benchmark for deepfake video detection and introduces a novel pathway for extending image-level detectors to the video domain, offering new insights and directions for future research. Code and data are available at https://github.com/CryptoAILab/FakeI2V-Bench.
- **Key innovations:** FakeI2V-Bench benchmark (97,548 videos from latest generation models, broad categories) evaluating 8 video-level and 12 image-level detectors; IV-Bridge framework aggregating frame-level predictions of an image-level detector with a random forest over statistical features.
- **Comparison with prior methods:** Best image-level detector (80.16% AUC) slightly beats the strongest video-level detector (79.99% AUC); with IV-Bridge, eleven image-level detectors surpass state-of-the-art video-level approaches.
- **Experimental results with numbers:** Dataset: 97,548 videos; 8 video-level + 12 image-level detectors evaluated; best image-level 80.16% AUC vs best video-level 79.99% AUC; IV-Bridge best variant 93.80% AUC. **Author-reported.**

---

### CVPR 2026

#### Category: vision-language reasoning / reinforcement fine-tuning

### 7. Dynamic Important Example Mining for Reinforcement Finetuning

- **Title (Chinese):** 面向强化微调的动态重要样本挖掘
- **Authors:** Haoru Tan, Sitong Wu, Yanfeng Chen, Shizhen Zhao, Yang-Tian Sun, Tianjia Liu, Chirui Chang, Shaofeng Zhang, Samm Sun, Xiuzhe Wu, Ruobing Xie, Xiaojuan Qi
- **Affiliation:** The University of Hong Kong (HKU); Tencent Hunyuan Team; The Chinese University of Hong Kong; Stanford University (PDF p.1)
- **Venue:** CVPR 2026 (journal_ref: CVPR-2026)
- **arXiv/PDF:** https://arxiv.org/abs/2608.29252v1 | https://arxiv.org/pdf/2608.29252v1
- **Problem background:** Reinforcement fine-tuning (RFT) data-selection methods are mostly static/heuristic, treating a sample's value as fixed over training and ignoring the non-stationary dynamics of policy learning.
- **Abstract (arXiv):** Reinforcement fine-tuning (RFT) is increasingly used to strengthen the reasoning abilities of large models, yet its effectiveness is bound by how training data are selected and used. Most data-centric RFT methods rely on static or heuristic sample selection, implicitly assuming a sample's value is fixed over training. This overlooks the non-stationary dynamics of policy learning and can lead to suboptimal updates. We propose Dynamic Important Example Mining (DIEM), a principled and fully automated framework that makes data utilization adaptive throughout RFT. DIEM integrates two components into each optimization step: (i) a gradient-alignment importance estimator that efficiently approximates each sample's marginal contribution to policy improvement; and (ii) a constrained batch reweighting scheme that maximizes aggregate utility while preserving the update's gradient magnitude to stabilize optimization. Across several reasoning benchmarks, DIEM consistently outperforms strong static and dynamic baselines. The code will be released via https://github.com/hrtan/DIEM.
- **Key innovations:** DIEM: per-step gradient-alignment importance estimator approximating each sample's marginal contribution to policy improvement, plus constrained batch reweighting maximizing aggregate utility while preserving update gradient magnitude for stability; fully automated, adaptive throughout RFT.
- **Comparison with prior methods:** Versus strong static and dynamic baselines across several reasoning benchmarks; authors report consistent outperformance (no per-benchmark numbers in the abstract). Code to be released via github.com/hrtan/DIEM.
- **Experimental results with numbers:** Consistent outperformance over static/dynamic baselines on several reasoning benchmarks; exact values in the paper. **Author-reported.**

---

### ACL 2026

#### Category: NLP / uncertainty quantification

### 8. DUD: Decoupled Update Dynamics for Reliable Uncertainty Quantification in Large Language Models

- **Title (Chinese):** DUD：用于大语言模型可靠不确定性量化的解耦更新动力学
- **Authors:** Yixin Bu, Runze Xia, Guanyun Zou, Yupeng Ji, Haodong Liu, Piji Li
- **Affiliation:** Nanjing University of Aeronautics and Astronautics; Key Laboratory of Brain-Machine Intelligence Technology, Ministry of Education (PDF p.1; Yupeng Ji and Haodong Liu listed only as 'Researcher' with 163.com emails)
- **Venue:** ACL 2026 Main Conference
- **arXiv/PDF:** https://arxiv.org/abs/2608.03411v1 | https://arxiv.org/pdf/2608.03411v1
- **Problem background:** Probability-based UQ metrics fail to capture a model's true epistemic state, and mechanistic hidden-state methods aggregate residual-stream updates, conflating FFN parametric memory with Attention contextual processing and obscuring memory-context misalignment.
- **Abstract (arXiv):** Accurate Uncertainty Quantification (UQ) is critical for reliable deployment of Large Language Models (LLMs), yet traditional probability-based metrics often fail to capture the model's true epistemic state. While recent mechanistic approaches leverage hidden state dynamics, they typically aggregate residual stream updates, conflating the distinct roles of parametric memory (Feed-Forward Networks) and contextual processing (Attention). We argue that this aggregation obscures fine-grained mechanistic conflicts, such as memory-context misalignment, that are fundamental indicators of uncertainty. To address this, we introduce \textbf{D}ecoupled \textbf{U}pdate \textbf{D}ynamics \textbf{(DUD)}, a framework that explicitly decouples FFN and Attention contributions via noise-induced causal interventions. By quantifying the independent restoration capabilities of each module, we construct a dual-stream dynamic profile that captures the model's internal fragility. Extensive experiments demonstrate that DUD significantly outperforms state-of-the-art baselines in both uncertainty estimation and calibration, while exhibiting superior cross-dataset generalization, validating decoupled dynamics as a robust proxy for model faithfulness.
- **Key innovations:** DUD explicitly decouples FFN and Attention contributions via noise-induced causal interventions, quantifying each module's independent restoration capability into a dual-stream dynamic profile of internal fragility.
- **Comparison with prior methods:** Versus residual-stream-aggregating mechanistic UQ and state-of-the-art UQ baselines; authors report significant gains in uncertainty estimation and calibration with superior cross-dataset generalization (no numbers in the abstract).
- **Experimental results with numbers:** Outperforms SOTA baselines on UQ and calibration with better cross-dataset generalization per the abstract; tables in the paper. **Author-reported.**

---

### EMNLP 2025

#### Category: NLP / preference optimization

### 9. Ambiguity Awareness Optimization: Towards Semantic Disambiguation for Direct Preference Optimization

- **Title (Chinese):** 歧义感知优化：面向直接偏好优化的语义消歧
- **Authors:** Jian Li, Shenglin Yin, Yujia Zhang, Alan Zhao, Xi Chen, Xiaohui Zhou, Pengfei Xu
- **Affiliation:** Tencent, AI Technology Center of OVB; Peking University, School of Computer Science (PDF p.1)
- **Venue:** EMNLP 2025 (main)
- **arXiv/PDF:** https://arxiv.org/abs/2511.23391v1 | https://arxiv.org/pdf/2511.23391v1
- **Problem background:** Identical or semantically similar (ambiguous) content frequently appears inside DPO preference pairs; the authors argue/prove this injects ambiguity into alignment training and caps DPO gains, a factor prior token-importance work has not targeted.
- **Abstract (arXiv):** Direct Preference Optimization (DPO) is a widely used reinforcement learning from human feedback (RLHF) method across various domains. Recent research has increasingly focused on the role of token importance in improving DPO effectiveness. It is observed that identical or semantically similar content (defined as ambiguous content) frequently appears within the preference pairs. We hypothesize that the presence of ambiguous content during DPO training may introduce ambiguity, thereby limiting further improvements in alignment. Through mathematical analysis and proof-of-concept experiments, we reveal that ambiguous content may potentially introduce ambiguities, thereby degrading performance. To address this issue, we introduce Ambiguity Awareness Optimization (AAO), a simple yet effective approach that automatically re-weights ambiguous content to reduce ambiguities by calculating semantic similarity from preference pairs. Through extensive experiments, we demonstrate that AAO consistently and significantly surpasses state-of-the-art approaches in performance, without markedly increasing response length, across multiple model scales and widely adopted benchmark datasets, including AlpacaEval 2, MT-Bench, and Arena-Hard. Specifically, AAO outperforms DPO by up to 8.9 points on AlpacaEval 2 and achieves an improvement of by up to 15.0 points on Arena-Hard.
- **Key innovations:** AAO automatically re-weights ambiguous content by semantic similarity computed from the preference pairs themselves; validated mathematically and with proof-of-concept experiments before large-scale evaluation.
- **Comparison with prior methods:** Versus DPO and state-of-the-art approaches across multiple model scales on AlpacaEval 2, MT-Bench, and Arena-Hard; AAO surpasses DPO by up to 8.9 points on AlpacaEval 2 and up to 15.0 points on Arena-Hard, without markedly increasing response length.
- **Experimental results with numbers:** Up to +8.9 points (AlpacaEval 2) and up to +15.0 points (Arena-Hard) over DPO. **Author-reported.**

---

### SIGIR 2026

#### Category: information retrieval / efficient retrieval

### 10. The Matryoshka Hypencoder

- **Title (Chinese):** Matryoshka Hypencoder：可伸缩的 Hypencoder 检索
- **Authors:** Majd Alkawaas, Sean MacAvaney
- **Affiliation:** University of Glasgow (PDF p.1)
- **Venue:** SIGIR 2026
- **arXiv/PDF:** https://arxiv.org/abs/2607.17457v1 | https://arxiv.org/pdf/2607.17457v1
- **Problem background:** The Hypencoder encodes queries as shallow Q-Nets scoring precomputed document embeddings, but a single fixed Q-Net size forces one effectiveness/efficiency point at deployment.
- **Abstract (arXiv):** The Hypencoder is a recently-proposed retrieval approach that encodes queries as shallow neural networks ("Q-Nets") that estimate relevance over pre-computed document embeddings. Inspired by Matryoshka Representation Learning, we show that the Hypencoder can be extended to support multiple sizes of Q-Nets, allowing trade-offs between effectiveness and efficiency when deployed. We find that this "Matryoshka Hypencoder" achieves comparable in-domain effectiveness with approximately 7x fewer active parameters in-domain and half as many active parameters out-of-domain, which corresponds to a 1.6-3.4x increase in scoring throughput. This work paves the way for practical deployment of Hypencoders.
- **Key innovations:** Matryoshka-style extension supporting multiple Q-Net sizes in one model, allowing effectiveness-efficiency trade-offs at deployment via smaller active sub-networks.
- **Comparison with prior methods:** Versus the original single-size Hypencoder at comparable in-domain effectiveness: ~7x fewer active parameters in-domain and half as many out-of-domain, i.e. 1.6-3.4x higher scoring throughput.
- **Experimental results with numbers:** ~7x fewer active parameters (in-domain), 0.5x (out-of-domain); 1.6-3.4x scoring throughput. **Author-reported.**

---

### WWW 2026

#### Category: recommendation systems / graph learning / cold-start

### 11. RaDAR: Relation-aware Diffusion-Asymmetric Graph Contrastive Learning for Recommendation

- **Title (Chinese):** RaDAR：面向推荐的关系感知扩散不对称图对比学习
- **Authors:** Yixuan Huang, Jiawei Chen, Shengfan Zhang, Zongsheng Cao
- **Affiliation:** University of Electronic Science and Technology of China; National University of Defense Technology; Ant Group; Tsinghua University (PDF p.1)
- **Venue:** WWW 2026 (ACM Web Conference 2026)
- **arXiv/PDF:** https://arxiv.org/abs/2603.16800v1 | https://arxiv.org/pdf/2603.16800v1
- **Problem background:** GNN+GCL collaborative filtering suffers when random edge perturbations distort critical structure/semantics across augmented views and when data sparsity limits collaborative-signal propagation.
- **Abstract (arXiv):** Collaborative filtering (CF) recommendation has been significantly advanced by integrating Graph Neural Networks (GNNs) and Graph Contrastive Learning (GCL). However, (i) random edge perturbations often distort critical structural signals and degrade semantic consistency across augmented views, and (ii) data sparsity hampers the propagation of collaborative signals, limiting generalization. To tackle these challenges, we propose RaDAR (Relation-aware Diffusion-Asymmetric Graph Contrastive Learning Framework for Recommendation Systems), a novel framework that combines two complementary view generation mechanisms: a graph generative model to capture global structure and a relation-aware denoising model to refine noisy edges. RaDAR introduces three key innovations: (1) asymmetric contrastive learning with global negative sampling to maintain semantic alignment while suppressing noise; (2) diffusion-guided augmentation, which employs progressive noise injection and denoising for enhanced robustness; and (3) relation-aware edge refinement, dynamically adjusting edge weights based on latent node semantics. Extensive experiments on three public benchmarks demonstrate that RaDAR consistently outperforms state-of-the-art methods, particularly under noisy and sparse conditions.
- **Key innovations:** RaDAR combines a graph generative model (global structure) with a relation-aware denoising model (edge refinement): (1) asymmetric contrastive learning with global negative sampling, (2) diffusion-guided augmentation with progressive noise injection/denoising, (3) relation-aware edge refinement adjusting weights by latent node semantics.
- **Comparison with prior methods:** Versus state-of-the-art GCL recommenders on three public benchmarks, consistently better particularly under noisy and sparse conditions (no numbers in the abstract).
- **Experimental results with numbers:** Three public benchmarks; consistent gains, strongest under noise/sparsity per the abstract. **Author-reported.**

---

### 12. Trinity: A Scenario-Aware Recommendation Framework for Large-Scale Cold-Start Users

- **Title (Chinese):** Trinity：面向大规模冷启动用户的场景感知推荐框架
- **Authors:** Wenhao Zheng, Wang Lu, Fangshuang Tang, Yiyang Lu, Jun Yang, Pengcheng Xiong, Yulan Yan
- **Affiliation:** Microsoft, Redmond, WA, USA (PDF p.1 spells 'Mircosoft Corp' [sic])
- **Venue:** WWW 2026
- **arXiv/PDF:** https://arxiv.org/abs/2603.00502v1 | https://arxiv.org/pdf/2603.00502v1
- **Problem background:** Early-stage users in a new scenario combine sparse behavioral signals, low-engagement cohorts, and unstable model performance when a new experience replaces an established product; prior work addresses only parts via architecture.
- **Abstract (arXiv):** Early-stage users in a new scenario intensify cold-start challenges, yet prior works often address only parts of the problem through model architecture. Launching a new user experience to replace an established product involves sparse behavioral signals, low-engagement cohorts, and unstable model performance. We argue that effective recommendations require the synergistic integration of feature engineering, model architecture, and stable model updating. We propose Trinity, a framework embodying this principle. Trinity extracts valuable information from existing scenarios while ensuring predictive effectiveness and accuracy in the new scenario. In this paper, we showcase Trinity applied to a billion-user Microsoft product transition. Both offline and online experiments demonstrate that our framework achieves substantial improvements in addressing the combined challenge of new users in new scenarios.
- **Key innovations:** Trinity integrates feature engineering, model architecture, and stable model updating synergistically, extracting information from existing scenarios while keeping new-scenario predictive effectiveness/accuracy; showcased on a billion-user Microsoft product transition.
- **Comparison with prior methods:** Versus partial remedies (architecture-only cold-start handling); authors report substantial improvements offline and online for the combined new-users-in-new-scenarios challenge (no lift numbers in the abstract).
- **Experimental results with numbers:** Billion-user Microsoft product transition; substantial offline+online improvements claimed, exact lifts in the paper. **Author-reported.**

---

### CIKM 2025

#### Category: data mining / malware detection / recommendation debiasing

### 13. Zipf-Gramming: Scaling Byte N-Grams Up to Production Sized Malware Corpora

- **Title (Chinese):** Zipf-Gramming：将字节 N 元组扩展到生产规模的恶意软件语料
- **Authors:** Edward Raff, Ryan R. Curtin, Derek Everett, Robert J. Joyce, James Holt
- **Affiliation:** CrowdStrike; Booz Allen Hamilton (PDF p.1 author block)
- **Venue:** CIKM 2025 (34th ACM International Conference on Information and Knowledge Management)
- **arXiv/PDF:** https://arxiv.org/abs/2511.13808v1 | https://arxiv.org/pdf/2511.13808v1
- **Problem background:** Byte n-gram classifiers are the only approach the authors found fast/small enough for their malware-detection deployments (sub-2MB, multiple GB/s, sub-10ms latency), and 6-8 grams work best, but finding top-k frequent n-grams over terabytes is too costly for regular model updates.
- **Abstract (arXiv):** A classifier using byte n-grams as features is the only approach we have found fast enough to meet requirements in size (sub 2 MB), speed (multiple GB/s), and latency (sub 10 ms) for deployment in numerous malware detection scenarios. However, we've consistently found that 6-8 grams achieve the best accuracy on our production deployments but have been unable to deploy regularly updated models due to the high cost of finding the top-k most frequent n-grams over terabytes of executable programs. Because the Zipfian distribution well models the distribution of n-grams, we exploit its properties to develop a new top-k n-gram extractor that is up to $35\times$ faster than the previous best alternative. Using our new Zipf-Gramming algorithm, we are able to scale up our production training set and obtain up to 30\% improvement in AUC at detecting new malware. We show theoretically and empirically that our approach will select the top-k items with little error and the interplay between theory and engineering required to achieve these results.
- **Key innovations:** A new top-k n-gram extractor exploiting the Zipfian distribution of n-grams (theory + engineering), up to 35x faster than the previous best alternative, selecting top-k items with little error.
- **Comparison with prior methods:** Versus the previous best top-k extractor (35x speedup) and smaller/older training sets: scaling up production training yields up to 30% AUC improvement at detecting new malware.
- **Experimental results with numbers:** Constraints: <2MB model, multiple GB/s, <10ms latency; top-k extraction up to 35x faster; up to +30% AUC on new malware. **Author-reported.**

---

### 14. Causality-aware Graph Aggregation Weight Estimator for Popularity Debiasing in Top-K Recommendation

- **Title (Chinese):** 用于 Top-K 推荐流行度去偏的因果感知图聚合权重估计器
- **Authors:** Yue Que, Yingyi Zhang, Xiangyu Zhao, Chen Ma
- **Affiliation:** City University of Hong Kong; Dalian University of Technology (PDF p.1)
- **Venue:** CIKM 2025
- **arXiv/PDF:** https://arxiv.org/abs/2510.04502v1 | https://arxiv.org/pdf/2510.04502v1
- **Problem background:** Graph aggregation in recommender systems is highly sensitive to popularity bias (echo effects in propagation); prior graph debiasing (edge reconstruction/weight adjustment) lacks aggregation-rationality insight/optimality guarantees and does not balance training with debiasing.
- **Abstract (arXiv):** Graph-based recommender systems leverage neighborhood aggregation to generate node representations, which is highly sensitive to popularity bias, resulting in an echo effect during information propagation. Existing graph-based debiasing solutions refine the aggregation process with attempts such as edge reconstruction or weight adjustment. However, these methods remain inadequate in fully alleviating popularity bias. Specifically, this is because 1) they provide no insights into graph aggregation rationality, thus lacking an optimality guarantee; 2) they fail to well balance the training and debiasing process, which undermines the effectiveness. In this paper, we propose a novel approach to mitigate popularity bias through rational modeling of the graph aggregation process. We reveal that graph aggregation is a special form of backdoor adjustment in causal inference, where the aggregation weight corresponds to the historical interaction likelihood distribution. Based on this insight, we devise an encoder-decoder architecture, namely Causality-aware Graph Aggregation Weight Estimator for Debiasing (CAGED), to approximate the unbiased aggregation weight by optimizing the evidence lower bound of the interaction likelihood. In order to enhance the debiasing effectiveness during early training stages, we further design a momentum update strategy that incrementally refines the aggregation weight matrix. Extensive experiments on three datasets demonstrate that CAGED outperforms existing graph-based debiasing methods. Our implementation is available at https://github.com/QueYork/CAGED.
- **Key innovations:** CAGED reveals graph aggregation as a special backdoor adjustment in causal inference (aggregation weight = historical interaction likelihood distribution) and approximates the unbiased weight with an encoder-decoder optimizing the evidence lower bound of interaction likelihood, plus a momentum update refining weights incrementally, especially early in training.
- **Comparison with prior methods:** Versus existing graph-based debiasing methods on three datasets; authors report CAGED outperforms them (no numbers in the abstract). Code: github.com/QueYork/CAGED.
- **Experimental results with numbers:** Three datasets; outperforms existing graph-based debiasing methods per the abstract. **Author-reported.**

---

### RecSys 2025

#### Category: recommendation systems / advertising conversion

### 15. Practical Multi-Task Learning for Rare Conversions in Ad Tech

- **Title (Chinese):** 面向广告技术中稀有转化的实用多任务学习
- **Authors:** Yuval Dishi, Ophir Friedler, Yonatan Karni, Natalia Silberstein, Yulia Stolin
- **Affiliation:** Teads, Netanya, Israel (PDF p.1)
- **Venue:** RecSys 2025
- **arXiv/PDF:** https://arxiv.org/abs/2507.20161v1 | https://arxiv.org/pdf/2507.20161v1
- **Problem background:** Online-advertising conversion events are often rare (<1%), so single-task conversion prediction is data-starved; frequent and rare conversion types nonetheless share structure.
- **Abstract (arXiv):** We present a Multi-Task Learning (MTL) approach for improving predictions for rare (e.g., <1%) conversion events in online advertising. The conversions are classified into "rare" or "frequent" types based on historical statistics. The model learns shared representations across all signals while specializing through separate task towers for each type. The approach was tested and fully deployed to production, demonstrating consistent improvements in both offline (0.69% AUC lift) and online KPI performance metric (2% Cost per Action reduction).
- **Key innovations:** Multi-task model classifying conversions into rare vs frequent types by historical statistics, learning shared representations across all signals with separate specialized task towers per type; tested and fully deployed to production.
- **Comparison with prior methods:** Versus single-task/baseline practice as deployed at Teads: consistent offline AUC lift and online KPI improvement in production.
- **Experimental results with numbers:** Offline: +0.69% AUC lift; online: 2% Cost per Action reduction; fully deployed. **Author-reported.** Note: this is the digest's closest CTR/conversion-ranking entry; no dedicated new CTR-prediction paper survives dedup in this window (see honest gaps).

---

## General recent arXiv by category

### Category: AI / LLMs

### 16. Safety-Critical Parameters in LLMs and MLLMs: Identification, Characterization, and Intervention

- **Title (Chinese):** LLM 与 MLLM 中的安全关键参数：识别、刻画与干预
- **Authors:** Zefeng Wu, Weiwei Qi, Wei Gu, Tianhang Zheng, Zikang Zhang, Xiaojun Jia, Zhan Qin, Kui Ren
- **Affiliation:** not stated on arXiv PDF p.1 (author names only; no institution recovered)
- **Venue:** arXiv preprint (26 pages, 7 figures, 21 tables)
- **arXiv/PDF:** https://arxiv.org/abs/2612.05693v1 | https://arxiv.org/pdf/2612.05693v1
- **Problem background:** Gradient-based safety-critical-parameter identification uses generic training-objective gradients rather than output safety itself, ignores layer/module variation in parameter magnitudes, barely covers MLLMs, and a single gradient cannot reflect local parameter geometry.
- **Abstract (arXiv):** Recent studies have started to investigate internal safety-relevant components, such as safety-critical parameters and neurons, in large language models (LLMs) by gradient-based importance attribution to guide safety interventions. However, existing gradient-based methods have four limitations. First, they rely on gradients of generic training objectives, which measure discrepancies between model outputs and specific response patterns rather than directly measuring output safety. Second, they overlook parameter variations across layers and modules. Third, safety-critical parameters in multimodal large language models (MLLMs) remain underexplored. Furthermore, a single gradient is insufficient to reflect local parameter geometry. To address the first three limitations, we propose Multimodal Safety Index (MSI), which quantifies output safety using the expected safety value and develops estimators for its gradient and parameter variation magnitudes for importance attribution. To address the fourth limitation, we extend MSI to Neighborhood-Consensus Multimodal Safety Index (NC-MSI) by aggregating gradients across locally perturbed model states. Using NC-MSI, we identify distinct safety-critical parameter distributions in LLMs and MLLMs and propose two targeted intervention strategies: Safety Enhancement Tuning (SET) aligns unsafe models by updating only a few safety-critical parameters, preserving general capabilities. Safety-Preserving Adaptation (SPA) freezes critical parameters and adopts our optimizer, SafeAdamW, enabling aligned models to acquire new capabilities without significant safety degradation. Experiments across LLMs and MLLMs demonstrate that SET reduces the attack success rate of under-aligned models by over 70% in only 100 steps using 1% of parameters, whereas SPA limits safety degradation of aligned models to within 0.5% on average after 1,000 steps of fine-tuning.
- **Key innovations:** Multimodal Safety Index (MSI) quantifies safety by expected safety value with estimators for its gradient and parameter-variation magnitudes; Neighborhood-Consensus MSI (NC-MSI) aggregates gradients over locally perturbed model states; interventions: Safety Enhancement Tuning (SET, update only few critical params) and Safety-Preserving Adaptation with SafeAdamW (freeze critical params).
- **Comparison with prior methods:** Versus prior gradient-attribution identification/intervention methods; SET cuts under-aligned models' attack success by over 70% within 100 steps using 1% of parameters, while SPA keeps aligned models' safety degradation within 0.5% on average after 1,000 fine-tuning steps, preserving general/new capabilities.
- **Experimental results with numbers:** SET: >70% ASR reduction, 100 steps, 1% parameters; SPA: <=0.5% average safety degradation after 1,000 steps. **Author-reported.**

---

### 17. Enhanced Two-Phase Membership Inference Attacks on Large Language Models

- **Title (Chinese):** 面向大语言模型的增强两阶段成员推断攻击
- **Authors:** Ahmad Mohammadi, Ivan Habernal
- **Affiliation:** Ruhr University Bochum, Trustworthy Human Language Technologies / Research Center for Trustworthy AI, Germany (PDF p.1)
- **Venue:** Accepted to TACL (pre-MIT Press publication version); arXiv preprint listing
- **arXiv/PDF:** https://arxiv.org/abs/2612.05728v1 | https://arxiv.org/pdf/2612.05728v1
- **Problem background:** Membership inference on LLMs is doubted to work reliably, and if at all only with many documents; whether it works on short target texts and whether it can audit real pretraining corpora are open.
- **Abstract (arXiv):** Membership inference attacks (MIAs) on large language models (LLMs) compromise privacy by identifying whether a specific data sample was included in the model's training dataset, exploiting the empirical observation that LLMs remember the data they were trained on. The goal of MIA is to detect a signal during the inference phase that indicates whether the data were memorized. However, existing research doubts that MIA works reliably on LLMs, and if so, it requires a large number of documents. In this work, we address two open questions. First, by proposing ETP-MIA which significantly outperforms the existing state of the art, we demonstrate that the MIA works on LLMs even on short lengths of target text. Second, we test ETP-MIA in a challenging real-world scenario by auditing LLaMA3-70B for the use of copyrighted books. We identify several books whose memorization signals are consistent with membership in the pre-training data, and we show with additional control experiments that these signals cannot be explained by the age of the text or other properties unrelated to membership, offering a valuable method for real-world privacy auditing.
- **Key innovations:** ETP-MIA two-phase attack significantly outperforming prior SOTA, demonstrated on short texts; applied to audit LLaMA3-70B for copyrighted-book memorization with control experiments ruling out text-age/property explanations.
- **Comparison with prior methods:** Versus existing MIA state of the art (significantly outperformed per the abstract); real-world audit identifies several books whose signals are consistent with pretraining membership.
- **Experimental results with numbers:** Short-text MIA works (SOTA beaten per abstract; no numeric table in abstract); LLaMA3-70B book audit with controls. **Author-reported.**

---

### Category: Agent systems

### 18. Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations

- **Title (Chinese):** Compose：大规模多仓库代码迁移的编码智能体编排
- **Authors:** Pantazis Deligiannis, Rahee Ghosh Peshawaria, Gabriela Martinez Sanchez, Galen Hunt
- **Affiliation:** Microsoft CoreAI (PDF p.1)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.06202v1 | https://arxiv.org/pdf/2612.06202v1
- **Problem background:** When each owning team migrates its own code, teams repeat the same reasoning/implementation/validation and migrations finish only when every team finds time; a user directing coding agents must still coordinate work and review changes across repositories.
- **Abstract (arXiv):** Code migrations recur as platforms, dependencies, and architectural requirements change, and they are costly in legacy code. When each owning team migrates its own code, teams repeat the same reasoning, implementation, and validation, and the migration is complete only when every team finds time for it among its other work. Coding agents can adapt edits to each codebase, but the user directing a migration must still coordinate their work and review the resulting changes across repositories. We present Compose, an agentic system for centralized coordination of code migrations. A contract derived from the user's instructions records the migration goal and constraints, while coding agents make context-specific edits in each repository. Compose captures each repository's changes and validation evidence, groups recurring edits and clusters related groups for review across repositories, and carries review feedback into later, user-authorized iterations. We evaluated Compose on ten historical open-source migrations and a parser SDK migration across 350 repositories at Microsoft. Six open-source migrations met all core requirements in the first iteration, and review feedback led to completion of the other four. In the SDK migration, 285 repositories passed build and corpus regression checks in the first iteration; two more iterations completed it. The 4,036 edit occurrences formed 11 edit groups.
- **Key innovations:** Compose derives a contract (goal + constraints) from user instructions, lets coding agents make codebase-specific edits per repository, captures changes + validation evidence, groups recurring edits and clusters related groups for cross-repository review, and feeds review feedback into later user-authorized iterations.
- **Comparison with prior methods:** Versus uncoordinated per-team/per-repository agent use: on ten historical open-source migrations, six met all core requirements in iteration 1 and review feedback completed the other four; on a Microsoft parser-SDK migration across 350 repositories, 285 passed build + corpus-regression checks in iteration 1 and two more iterations completed it.
- **Experimental results with numbers:** 10 OSS migrations (6 complete at iteration 1); 350-repo SDK migration: 285/350 passed first iteration, completed after 2 more; 4,036 edit occurrences in 11 edit groups. **Author-reported.**

---

### 19. PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI

- **Title (Chinese):** PvP：面向智能体 AI 工具投毒攻击的意图条件异常检测
- **Authors:** Max de Leeuw, Cristoffer Leite, Indika Kumara
- **Affiliation:** Tilburg University; Eindhoven University of Technology; Jheronimus Academy of Data Science, Netherlands (PDF p.1)
- **Venue:** Submitted to Journal of Information Security and Applications (JISA); arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.05593v1 | https://arxiv.org/pdf/2612.05593v1
- **Problem background:** Tool poisoning in the planning phase evades simple regex filters (no context), agent-isolation patterns (trust metadata at plan creation), and weight-access detectors (impractical).
- **Abstract (arXiv):** Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a tool/task execution plan: Simple filters (e.g., regular expressions) miss context, agent isolation patterns trust metadata during plan creation, and attack detection methods need access to model weights. To improve the detection of tool poisoning attacks, this work introduces the first contextual anomaly detection approach for agentic AI planning by building on the Plan-then-Execute (Plan-and-Act) pattern, which separates task planning from its step-by-step execution. We first operationalise user intent using sentence embeddings and k-NN clustering, allowing the contextualisation of user prompts and execution plans. We then evaluate multiple features to quantify tool-name semantics, tool relevance, coherence, and tool frequency in agentic planning. We create a dataset of tool plans with anomalies by building on existing benchmarks and grafting attacks based on the MITRE ATLAS framework. After testing multiple candidate detectors, our selected approach achieves 91.7% True Positive Rate (TPR) at 5.1% False Positive Rate (FPR) with robust generalisation even to new prompts. This shows its viability for detecting tool poisoning in an Agentic AI environment and introduces an architecture that can serve as a foundation for more secure agentic systems.
- **Key innovations:** PvP, presented as the first contextual anomaly detection for agentic planning under Plan-then-Execute: operationalizes user intent with sentence embeddings + k-NN clustering, then scores tool-name semantics, relevance, coherence, and frequency; dataset built by grafting MITRE ATLAS-based attacks onto existing benchmarks.
- **Comparison with prior methods:** Versus candidate detectors the authors tested (selected detector chosen); generalizes to new prompts per the abstract.
- **Experimental results with numbers:** 91.7% true positive rate at 5.1% false positive rate. **Author-reported.**

---

### 20. DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance

- **Title (Chinese):** DP-Bits：用计价 guidance 为智能体规划器界定不可信数据的影响
- **Authors:** Nils Lukas, Tameem Bakr
- **Affiliation:** Mohamed bin Zayed University of Artificial Intelligence (MBZUAI) (PDF p.1)
- **Venue:** arXiv preprint (26 pages)
- **arXiv/PDF:** https://arxiv.org/abs/2612.05556v1 | https://arxiv.org/pdf/2612.05556v1
- **Problem background:** Secure-by-design agent control isolates the planner from untrusted data (planner writes code, interpreter runs it) at large utility cost; hint-based utility recovery lacks a provable influence bound, so adaptive attacks cannot be ruled out.
- **Abstract (arXiv):** Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We propose DP-Bits, which provably bounds the influence of hints by giving each source of untrusted data a budget in bits, measured through a priced guidance protocol. The planner agent asks a reader model multiple-choice questions and predicts each answer, and DP-Bits lets the answer deviate from this prediction only by a bounded factor, charging the source more bits the less the planner expected the answer. Our evaluation on AgentDojo and AgentDyn shows that (i) DP-Bits with Qwen3.8-27B keeps much of the utility of an agent without a defense, (ii) adaptive attacks undermine methods that give hints without a provable bound, (iii) DP-Bits bounds the influence of every answer by construction, whereas the influence of a free-text hint is hard to measure after the fact, and (iv) stronger models solve more tasks at the same budget, so DP-Bits scales with model capability. Pricing untrusted data in bits thus gives users of agentic systems fine-grained control over the security-utility trade-off, with a provable guarantee.
- **Key innovations:** DP-Bits gives each untrusted source a budget in bits via a priced guidance protocol: the planner asks a reader model multiple-choice questions and predicts answers; answers may deviate from prediction only by a bounded factor, charging more bits for less-expected answers, bounding every answer's influence by construction.
- **Comparison with prior methods:** Versus undefended agents (utility reference) and unbounded-hint defenses on AgentDojo/AgentDyn: adaptive attacks undermine unbounded-hint methods, while DP-Bits (Qwen3.8-27B [sic in abstract]) keeps much undefended utility and stronger models solve more tasks at the same bit budget.
- **Experimental results with numbers:** Provable per-source bit budgets; utility retained close to undefended and scaling with model capability per the abstract (no numeric table in abstract). **Author-reported.**

---

### 21. TraceMetis: Towards Agent Comprehensibility

- **Title (Chinese):** TraceMetis：迈向智能体可理解性——从原始轨迹理解智能体行为的框架
- **Authors:** Zhao Zhang, Chao Peng, Peijie Dong, Laiheng Song, Guoqing Wang, Hande Dong, Qiang Lin, Yingfei Xiong
- **Affiliation:** Peking University; Tencent; The Hong Kong University of Science and Technology (Guangzhou) (PDF p.1)
- **Venue:** Technical report (23 pages); project: tencent.github.io/TraceMetis; code: github.com/tencent/tracemetis
- **arXiv/PDF:** https://arxiv.org/abs/2612.05953v1 | https://arxiv.org/pdf/2612.05953v1
- **Problem background:** LLM agents now run hundreds of steps over hours/days and reviewers see only milestones or final results; raw traces interleave actions from different goals, scatter same-goal actions, and provide no action-to-run grouping, so reviewers cannot tell subgoals, failed attempts, approach changes, or caveats.
- **Abstract (arXiv):** Large language model (LLM) agents now carry out tasks that span hundreds of steps over hours or days, and people increasingly review such runs only at milestones or after they finish. To trust a run, a reviewer must tell which subgoals the agent pursued, which attempts failed, why it changed approach, and what caveats qualify its result; we call this property agent comprehensibility. The trace of a run records every action, yet it answers none of these questions directly: it interleaves actions from different goals, scatters actions serving the same goal across the log, and provides no grouping between a single action and the whole run. Following evidence that people understand purposeful activity as a hierarchy of goals, we reorganize the trace into a goal tree, which attaches each action to the goal it served and each goal to the larger goal it served, up to the user's task, and states for every goal what it set out to do and what it produced. We present TraceMetis, which reconstructs goal trees from unmodified logs of agents such as WorkBuddy, Claude Code, Codex, Cursor, Pi, and Antigravity, and updates them while the agent runs. Because the purpose of an action often becomes clear only from later actions, TraceMetis revises the tree with an LLM as each batch arrives and checks every revision with code. A web viewer draws child goals inside their parents, marks only exceptions such as failures, and links every statement to the raw actions behind it. In a blind pairwise study, 14 agent users compared trees built by six LLMs on 142 of their own sessions. They judged 78.7% of the trees helpful for understanding the run, rising to 86.8% for sessions longer than 450 actions. Trees from GPT-6.1 Sol, Gemini 4 Carbon, and Claude Opus 5.5 were preferred in about 73% of comparisons against the other three LLMs, and preferred trees tended to have more goals and levels.
- **Key innovations:** TraceMetis reorganizes unmodified logs (WorkBuddy, Claude Code, Codex, Cursor, Pi, Antigravity) into a goal tree attaching each action to its goal and each goal to its parent up to the user task, revising the tree with an LLM as batches arrive (purpose often emerges only later) and checking every revision with code; a web viewer nests child goals in parents, marks only exceptions, and links statements to raw actions.
- **Comparison with prior methods:** In a blind pairwise study, 14 agent users compared goal trees from six LLMs on 142 of their own sessions and judged 78.7% helpful (86.8% for sessions >450 actions); GPT-6.1 Sol, Gemini 4 Carbon, and Claude Opus 5.5 trees were preferred in ~73% of comparisons against the other three LLMs, and preferred trees tended to have more goals/levels.
- **Experimental results with numbers:** 14 users; 142 sessions; 78.7% helpful overall, 86.8% for >450-action sessions; ~73% preference for three named models' trees. **Author-reported.**

---

### Category: Generative models

### 22. Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing

- **Title (Chinese):** Divide and Accelerate：利用源-目标不对称性高效视频编辑
- **Authors:** Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor
- **Affiliation:** Cornell University; Decart (PDF p.1)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.06310v1 | https://arxiv.org/pdf/2612.06310v1
- **Problem background:** Video editors built on pretrained video generators must additionally process the source video even though source tokens are given and need not be synthesized — yet source features are empirically more redundant than target features across denoising steps and neighboring frames.
- **Abstract (arXiv):** Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, finding that source features are more redundant than target features across both denoising steps and neighboring frames. Motivated by this observation, we introduce DnA, a training-free, role-aware acceleration framework that independently optimizes feature caching and temporal token reduction for source and target tokens under a given compute budget. Across diverse video editors, editing tasks, and acceleration methods, our approach consistently improves the quality-compute trade-off, preserving visual fidelity even at aggressive acceleration rates of up to 10x in FLOPs.
- **Key innovations:** DnA, a training-free role-aware acceleration framework that independently optimizes feature caching and temporal token reduction for source vs target tokens under a compute budget.
- **Comparison with prior methods:** Versus uniform (role-agnostic) acceleration across diverse editors/tasks/methods: consistently better quality-compute trade-off, preserving fidelity even at aggressive rates.
- **Experimental results with numbers:** Up to 10x FLOPs acceleration with preserved visual fidelity. **Author-reported.**

---

### 23. Continual Concept Erasure and Restoration of Diffusion Models

- **Title (Chinese):** 扩散模型的持续概念擦除与恢复
- **Authors:** Shrikrishna Lolla, Vemuluri Karthikeya, Korada Sri Vardhana, Soma Biswas
- **Affiliation:** Indian Institute of Science (IISc) (PDF p.1)
- **Venue:** Accepted at BMVC 2026; arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.05275v1 | https://arxiv.org/pdf/2612.05275v1
- **Problem background:** Deployed text-to-image models must not produce restricted content, and restriction sets evolve with policy/licensing; sequential erasure lacks a standardized comparison protocol, and selective restoration (re-enabling one erased concept without undoing others) was never formally defined/evaluated.
- **Abstract (arXiv):** As text-to-image generative models are deployed at scale, ensuring they cannot produce restricted, harmful, or legally protected content has become a critical safety requirement. Most concept-erasing techniques implicitly assume a static set of forbidden concepts. In real-world deployments, however, restrictions evolve due to changing policies, licensing agreements, and safety requirements, making continual erasing a practical necessity. While a few recent works have explored sequential concept removal, no standardized protocol exists for comparing continual erasure methods under consistent concept sequences, prompt sets, and evaluation metrics, leaving it unclear which methods degrade gracefully over repeated erasures and which do not. Moreover, restoration, the selective re-enabling of a previously erased concept without undoing other erasures, has never been formally defined or evaluated, despite being essential for long-term model governance. To close both gaps, we (i) introduce CORE-Bench, a standardized benchmark for jointly evaluating continual concept erasure and restoration across multiple domains; (ii) formally define the restoration task and propose a general constrained counter-edit formulation that instantiates selective restoration for both training-based and closed-form erasers; and (iii) demonstrate, through systematic benchmarking, the clear advantage of attention-based closed-form editors for selective restoration with minimal leakage over training-based alternatives on open-source diffusion models.
- **Key innovations:** CORE-Bench standardized benchmark jointly evaluating continual erasure + restoration; formal restoration task definition with a constrained counter-edit formulation instantiating selective restoration for both training-based and closed-form erasers.
- **Comparison with prior methods:** Across erasers on open-source diffusion models, attention-based closed-form editors show a clear advantage for selective restoration with minimal leakage over training-based alternatives.
- **Experimental results with numbers:** Benchmark + formulation contributions; systematic benchmarking conclusions in the abstract, numeric tables in the paper. **Author-reported.**

---

### Category: Benchmarks

### 24. PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers

- **Title (Chinese):** PLAIDEval：带统一验证器的提示级轴控指令遵循数据集
- **Authors:** Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis, Sadhana Kumaravel, Danish Contractor
- **Affiliation:** IBM Research - AI (PDF p.1)
- **Venue:** arXiv preprint (28 pages)
- **arXiv/PDF:** https://arxiv.org/abs/2612.06258v1 | https://arxiv.org/pdf/2612.06258v1
- **Problem background:** Instruction-following benchmarks use different constraint vocabularies and scorers, making scores incomparable; analysis of 11 IF benchmarks found reasoning directives and in-context examples rare and unsolvable instructions nearly absent.
- **Abstract (arXiv):** Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. Reasoning directives and in-context examples are rare, while unsolvable instructions are nearly absent. To address these gaps, we introduce PLAIDEval, a benchmark of 1,450 items in five splits: Base, Reason, ICL, Agentic, and Unsolvable. A synthetic pipeline generates each instruction together with its verifiers and a hardening filter selects the final items. On the 1,300 items outside Unsolvable, the best frontier model scores .37 and the best local model scores .25 STRICT (items passing all verifiers), compared with .70-.95 on existing benchmarks, and models fail most on the gap splits. We release the benchmark and verifiers under the Apache 2.0 license at https://github.com/IBM/PLAIDEval.
- **Key innovations:** PLAIDEval: shared suite of 78 constraint types instantiated on a common scale; 1,450 items in five splits (Base, Reason, ICL, Agentic, Unsolvable) from a synthetic pipeline generating instructions with verifiers plus a hardening filter; Apache-2.0 release.
- **Comparison with prior methods:** Versus existing IF benchmarks: existing scores (.70-.95) collapse to .37 (best frontier) / .25 (best local) STRICT on PLAIDEval's non-Unsolvable items, with failures concentrated on the gap splits.
- **Experimental results with numbers:** 1,450 items; 1,300 scored STRICT items: best frontier .37, best local .25 vs .70-.95 on existing benchmarks. **Author-reported.**

---

### 25. PQCMigrate-Bench: Can LLM Agents perform Real-World Post-Quantum Cryptographic Migrations?

- **Title (Chinese):** PQCMigrate-Bench：LLM 智能体能否完成真实的后量子密码迁移？
- **Authors:** Krishna Upadhyay, Daniel Liu, A. B. Siddique, Umar Farooq
- **Affiliation:** Louisiana State University; University of Kentucky (PDF p.1)
- **Venue:** arXiv preprint (11 pages)
- **arXiv/PDF:** https://arxiv.org/abs/2612.06106v1 | https://arxiv.org/pdf/2612.06106v1
- **Problem background:** PQC migration changes key generation/encoding, algorithm negotiation, shared-secret derivation and signatures, and migrated software must stay interoperable with classical peers during staggered upgrades.
- **Abstract (arXiv):** Software that relies on public-key cryptography must migrate to post-quantum cryptography (PQC). Migration requires changes to how software generates and encodes keys, which algorithms it offers to peers, and how it derives shared secrets and produces signatures. Because systems upgrade at different times, migrated software must remain compatible with peers that still use classical algorithms. We present PQCMigrate-Bench, a benchmark of 22 tasks built from real-world PQC changes in 17 open-source repositories spanning nine programming languages. The tasks include bindings to existing PQC libraries, extensions of protocols and key formats, and protocol redesigns. We evaluate GLM 5.3 Flash and GPT-6.2 Sol under a ReAct-style agentic setup, with hidden tests for grading. GLM 5.3 Flash resolved 50% of the tasks and GPT-6.2 Sol resolved 55%. Each migration task involves several components, such as key generation, key encoding, encapsulation, and protocol handshakes. For error analysis, we evaluate each component separately. GPT-6.2 Sol passed all tests for 67% of the components and GLM 5.3 Flash passed for 57%, and most of this difference lies in key encapsulation and decapsulation. We release the benchmark and agentic harness for future research.
- **Key innovations:** Benchmark of 22 tasks from real PQC changes in 17 repositories across 9 languages (library bindings, protocol/key-format extensions, protocol redesigns), graded by hidden tests under a ReAct-style agentic setup; per-component error analysis (generation, encoding, encapsulation, handshake).
- **Comparison with prior methods:** GLM 5.3 Flash resolved 50% of tasks and GPT-6.2 Sol [sic] 55%; component-level all-tests-pass rates 57% vs 67%, difference concentrated in key encapsulation/decapsulation.
- **Experimental results with numbers:** 22 tasks / 17 repos / 9 languages; 50% vs 55% task resolution; 57% vs 67% component pass. **Author-reported.**

---

### 26. CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows

- **Title (Chinese):** CADAgentBench：LLM 智能体端到端机械工程工作流基准
- **Authors:** Jiale Liu, Guanguan Ke, Shaokun Zhang, Xinchen Zhang, Huazheng Wang, Qingyun Wu
- **Affiliation:** Pennsylvania State University; Tsinghua University; Oregon State University; AG2.ai (PDF p.1)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.06015v1 | https://arxiv.org/pdf/2612.06015v1
- **Problem background:** Existing CAD benchmarks are fragmented, mostly single-turn shape generation without structural physics or relying on model-based judges, unlike end-to-end mechanical development.
- **Abstract (arXiv):** Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and open-ended structural design optimization. Each task provides an interactive sandbox with 3D rendering and an in-loop solver, while an isolated rule-based verifier grades true-scale geometry and unseen load checks. We ground 200 public tasks in real industrial parts and published standards, perturbing dimensions to limit reliance on prior knowledge and verifying task solvability. We benchmark 11 frontier LLM agents, finding that the strongest achieves 75.0% overall and different model families lead two different tracks. Trajectory analysis further reveals that dense drawings remain hard despite 3D rendering, whereas design agents overfit in-loop checks and fail the final judge. These findings provide practical guidance for the broader research community.
- **Key innovations:** Agentic benchmark with interactive sandbox (3D rendering + in-loop solver) and an isolated rule-based verifier grading true-scale geometry and unseen load checks; 200 public tasks grounded in real industrial parts/standards with perturbed dimensions and solvability verification; closed-ended reconstruction + open-ended structural design optimization tracks.
- **Comparison with prior methods:** Benchmarking 11 frontier LLM agents: strongest reaches 75.0% overall, different families lead the two tracks; dense drawings stay hard despite 3D rendering and design agents overfit in-loop checks while failing the final judge.
- **Experimental results with numbers:** 200 tasks; 11 agents; best overall 75.0%. **Author-reported.**

---

### Category: LLM inference systems / speculative decoding

### 27. SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization

- **Title (Chinese):** SiblingAttention：通过张量-向量特化的高效 Prefill-Decode 注意力并行
- **Authors:** Jianxing Xu, Yuanbo Wen, Yihan Wang, Jun Bi, Jianuo Xin, Xiyue Yu, Zidong Du, Qi Guo
- **Affiliation:** University of Science and Technology of China; State Key Lab of Processors, Institute of Computing Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences (PDF p.1)
- **Venue:** arXiv preprint (13 pages)
- **arXiv/PDF:** https://arxiv.org/abs/2612.05716v1 | https://arxiv.org/pdf/2612.05716v1
- **Problem background:** Hybrid batching/chunked prefill runs prefill and decode together, but POD-Attention's intra-SM co-execution serializes on Tensor Core contention while CUDA Cores idle.
- **Abstract (arXiv):** To improve GPU utilization, modern large language model (LLM) serving systems leverage hybrid batching and chunked prefill techniques to process prefill and decode requests together. While such batching naturally enables joint processing of prefill and decode tokens in the model's token-wise layers, attention requires dedicated techniques to exploit prefill-decode parallelism. POD-Attention enables concurrent prefill-decode attention execution within the same GPU streaming multiprocessor (SM), but contention between prefill and decode attention for tensor units (Tensor Cores) causes serialization while leaving vector units (CUDA Cores) underutilized. In this paper, we propose SiblingAttention, an attention kernel that enables effective intra-SM prefill-decode parallelism via tensor-vector specialization. SiblingAttention specializes warpgroups within each persistent CTA to execute either prefill or decode attention, mapping their major computations to the tensor and vector units, respectively, thus mitigating compute unit contention. Building on this, we introduce on-chip storage optimizations that reduce the memory footprints of individual warpgroups and asymmetrically allocate the register and shared memory resources, ensuring prefill-decode attention co-residency under hardware constraints. Furthermore, we develop adaptive work-tile scheduling that allows prefill warpgroups to switch roles and atomically acquire remaining decode work tiles, alleviating workload imbalance under decode-heavy scenarios. Evaluations on Hopper GPUs show that SiblingAttention achieves up to 2.07x mean speedup in prefill-decode attention over POD-Attention across diverse hybrid batch configurations, with near-optimal parallelism efficiency. When integrated into vLLM, SiblingAttention further improves end-to-end serving throughput by up to 15.4% and reduces P95 TTFT by up to 27.7% over POD-Attention.
- **Key innovations:** SiblingAttention specializes warpgroups inside each persistent CTA to prefill (tensor units) or decode (vector units), with on-chip storage optimizations and asymmetric register/shared-memory allocation for co-residency, plus adaptive tile scheduling letting prefill warpgroups atomically take remaining decode tiles under decode-heavy imbalance.
- **Comparison with prior methods:** Versus POD-Attention on Hopper GPUs across hybrid-batch configurations and integrated in vLLM.
- **Experimental results with numbers:** Up to 2.07x mean prefill-decode attention speedup over POD-Attention; in vLLM up to +15.4% end-to-end throughput and up to -27.7% P95 TTFT. **Author-reported.**

---

### 28. Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets

- **Title (Chinese):** 超越草拟边界：基于验证器对齐草稿子网的双粒度自推测解码
- **Authors:** Xinxin Zhang, Pu Zhao, Cheng Ji, Chao Wu
- **Affiliation:** Nanjing University of Science and Technology; Northeastern University (PDF p.1)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.05672v1 | https://arxiv.org/pdf/2612.05672v1
- **Problem background:** Self-speculative decoding reuses the target model as its own drafter, but coarse depth/module shortcuts leave fine-grained draft-side redundancy unexploited.
- **Abstract (arXiv):** With the widespread deployment of large language models (LLMs) in long-sequence generation, the core optimization objective is shifting from solely improving model quality to balancing generation performance with autoregressive decoding efficiency. Existing self-speculative decoding methods address this challenge by reusing the target model as its own drafter; however, most designs rely on coarse-grained depth or module shortcuts, leaving substantial fine-grained computational redundancy on the draft side underutilized. To this end, we propose training-free bi-grained self-speculative decoding(Bi-SSD), a framework that achieves fine-grained optimization of draft-side computation by searching for verifier-aligned draft subnets within the unchanged target model. Specifically, we first perform analysis at both the block level and the MLP channel level to evaluate their impact on verifier acceptance rate and actual inference latency, based on which we construct draft subnets. Bi-SSD then jointly searches and materializes candidate draft subnets, determines whether to enable compensation based on validation set performance, and selects effective subnets according to the actual acceptance rate and inference speed observed during draft-verification processes. Finally, we introduce probe aware dynamic routing (PADR), which adaptively selects among candidate dynamic draft subnets, and integrates it with exact batched verification to improve inference throughput while preserving the output distribution of the target model. Experimental results demonstrate that Bi-SSD effectively reduces redundant computation on the draft side and improves practical inference throughput, achieving exact verification with the full target model without requiring additional training or introducing an independent draft model.
- **Key innovations:** Training-free Bi-SSD searches verifier-aligned draft subnets inside the unchanged target model, analyzing block-level and MLP-channel-level impact on acceptance and latency, jointly searching/materializing candidates, enabling compensation by validation performance, and selecting subnets by observed acceptance/speed; probe-aware dynamic routing (PADR) picks among dynamic subnets with exact batched verification preserving the target distribution.
- **Comparison with prior methods:** Versus coarse-grained self-speculative shortcuts and separate-draft-model speculative decoding: exact verification with the full target model, no extra training or independent draft model.
- **Experimental results with numbers:** Exact-verification throughput gains claimed; no numeric table in the abstract. **Author-reported.**

---

### 29. CurveK: Throughput-Curve Estimation for Batched Speculative Decoding

- **Title (Chinese):** CurveK：面向批量推测解码的吞吐量曲线估计
- **Authors:** Guanghui Wang, Ting Ma, Zhiyong Yang, Zitai Wang, Meizhen Liu, Jinfeng Li, Longtao Huang, Hui Xue, Haiwen Hong, Qianqian Xu, Qingming Huang
- **Affiliation:** University of Chinese Academy of Sciences; Alibaba Group; State Key Laboratory of AI Safety, Institute of Computing Technology, CAS; Beijing Academy of Artificial Intelligence (PDF p.1)
- **Venue:** arXiv preprint (43 pages); code: github.com/Alibaba-VELLDEPTH/CurveK
- **arXiv/PDF:** https://arxiv.org/abs/2612.05252v1 | https://arxiv.org/pdf/2612.05252v1
- **Problem background:** In batched serving, requests share one draft length k but have different acceptance patterns; adjusting k by arm-level rewards, draft-side statistics, or acceptance estimates is coarse because none directly represents how acceptance changes across draft positions in the current batch.
- **Abstract (arXiv):** Speculative decoding accelerates large language model inference by drafting multiple tokens and verifying them simultaneously, but its efficiency critically depends on selecting an appropriate draft length $k$. This choice is particularly challenging in batched serving environments, where diverse requests share a common draft length but exhibit different acceptance patterns. Existing methods dynamically adjust $k$ using arm-level rewards, draft-side statistics, or acceptance estimates. However, we theoretically show that these signals remain coarse: they do not directly represent how acceptance changes across draft positions in the current batch. This position-specific view defines a throughput curve over candidate draft lengths, whose maximum gives the draft length selected by our objective. Motivated by this insight, we formulate dynamic draft-length selection as estimating the batch throughput curve and choosing its peak. We propose CurveK, a lightweight and easy-to-implement method that estimates this curve from accepted-token depths already returned by the verifier. Importantly, CurveK requires neither additional training nor changes to the verification process. Experiments with 8B and 70B models in vLLM show throughput improvements over baselines across diverse workloads, including mixed-workload settings. Ablation studies validate the design of CurveK, and further analysis shows that its curve estimates consistently select high-throughput draft lengths.
- **Key innovations:** CurveK estimates the batch throughput curve over candidate draft lengths from accepted-token depths already returned by the verifier and selects its peak; requires neither additional training nor verification-process changes.
- **Comparison with prior methods:** Versus reward/statistic/acceptance-based dynamic-k baselines in vLLM with 8B and 70B models across diverse and mixed workloads; ablations validate the design and the estimated peak consistently selects high-throughput draft lengths.
- **Experimental results with numbers:** Throughput improvements over baselines in vLLM (8B/70B, incl. mixed workloads); exact percentages in the paper, not in the abstract. **Author-reported.**

---

### Category: Recommendation / agentic-commerce memory

### 30. Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories

- **Title (Chinese):** Diversity Is Measured, Not Assumed：从真实订单历史生成记忆评估
- **Authors:** Mario Michael Krell, Ellen Ma, Sebastian Zuba, Marcus Yearwood
- **Affiliation:** DoorDash (PDF p.1)
- **Venue:** arXiv preprint (56 pages; 9 pages main text)
- **arXiv/PDF:** https://arxiv.org/abs/2612.04967v1 | https://arxiv.org/pdf/2612.04967v1
- **Problem background:** Memory benchmarks for agentic commerce evaluate agents downstream of memory, confounding memory quality with agent behavior/harness, and unconstrained question generation suffers diversity collapse.
- **Abstract (arXiv):** Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory. Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness. We present PantryBenchGen, a pipeline that generates consumer memory benchmarks at scale from order histories, and we run it on the public Delivery Hero Recommendation Dataset (DHRD). Each question is drafted by an LLM constrained by up to five semantic axes (memory type, lookup type, verb, noun, situation). LLM judges then evaluate the question-answer pair against evidence in the consumer's order history. Questions deemed unsupported then become abstention questions to test for hallucination. A deterministic parser check with Stanza, an open-source NLP tool, confirms that each question matches the intent of its fixed semantic axes. Our pipeline makes question diversity measurable as variety (Vendi count over embeddings), coverage (over category pairs within semantic axes), and complexity (lookup type, and number and selection of constrained semantic axes). We find that without constraints from semantic axes, we observe diversity collapse in question-drafting which replicates in both a private cohort and DHRD. On the Stockholm cohort, a Vendi count over sentence embeddings finds 7.6 distinct questions per 40 exported free draws, against 12.2 to 14.8 for constrained questions. Our variety and coverage findings replicate across three LLM families (Claude Opus 5, GPT-5.6, and Gemini 3.5 Flash) and all three cities in DHRD. We release PantryBenchGen for teams to generate benchmarks from their own data, with the DHRD run and its Mem0 and Letta artifacts as a reference.
- **Key innovations:** PantryBenchGen generates consumer-memory benchmarks at scale from order histories (run on the public Delivery Hero Recommendation Dataset): LLM-drafted questions constrained by up to five semantic axes (memory type, lookup type, verb, noun, situation), LLM-judge evidence checking converting unsupported QA into abstention questions, and a deterministic Stanza parser check; diversity measured as variety (Vendi count), coverage, and complexity.
- **Comparison with prior methods:** Versus unconstrained drafting: Stockholm cohort Vendi count 7.6 distinct questions per 40 free draws vs 12.2-14.8 constrained; variety/coverage findings replicate across three LLM families (Claude Opus 5, GPT-5.6, Gemini 3.5 Flash [sic]) and all three DHRD cities, plus a private cohort.
- **Experimental results with numbers:** Vendi 7.6 (free) vs 12.2-14.8 (constrained) per 40 draws; replicated across 3 model families x 3 cities. **Author-reported.** This is the digest's recommendation/memory-adjacent entry (agentic commerce); no dedicated recommender-model paper in the Dec-3 general batch survives dedup.

---

### Category: Sequential modeling / streaming video memory

### 31. REMAIN: Remembering Past the Context in Streaming Egocentric Video

- **Title (Chinese):** REMAIN：流式第一人称视频中超越上下文的记忆
- **Authors:** An-Kai Chen, Yi-Chun Chang, Cheng-Han Chiang, Chi-Wei Lee, Wingwa Fu, Po-Chih Kuo, Shang-Hong Lai
- **Affiliation:** National Tsing Hua University; Tohoku University (PDF p.1)
- **Venue:** arXiv preprint (11 pages)
- **arXiv/PDF:** https://arxiv.org/abs/2612.05562v1 | https://arxiv.org/pdf/2612.05562v1
- **Problem background:** Streaming video models either discard/compress distant history (losing hours-old context) or caption every clip with a generative model regardless of query demand (expensive memory writes).
- **Abstract (arXiv):** Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention. Existing streaming models discard or compress distant history, losing context from hours earlier, whereas long-video memory systems preserve it by captioning every clip with a generative model regardless of query demand. We introduce REMAIN, which pairs a local streaming window with a caption-free long-term memory. Instead of captions, REMAIN indexes past clips by two complementary keys, speech and frames, and reads the retrieved clips with the current window in one model call. By bypassing dense captioning during ingestion, REMAIN writes memory continuously at low cost while remaining ready to answer a query at any moment. On TeleEgo's multi-hour egocentric streams, REMAIN preserves accuracy on queries whose evidence lies within the window, and improves accuracy by 9.1 points once the evidence falls outside it. On EgoLifeQA's week-long stream, with every setting carried over from TeleEgo, it improves accuracy over the window alone by 7.2 points. With speech recognition as a front end shared by every method, writing the memory takes 84 to 94% less GPU time than captioning every clip. These findings demonstrate that, given transcribed speech, multi-hour egocentric streams can be indexed cheaply and interpreted strictly on demand. Code and the evaluation protocol will be released.
- **Key innovations:** REMAIN pairs a local streaming window with caption-free long-term memory indexed by two complementary keys (speech + frames), retrieving past clips and reading them with the current window in one model call; memory is written continuously at low cost and interpreted strictly on demand given transcribed speech.
- **Comparison with prior methods:** Versus window-only streaming and caption-everything long-video memory on TeleEgo (multi-hour egocentric) and EgoLifeQA (week-long): accuracy preserved inside the window and improved outside it, while memory writing is far cheaper than captioning.
- **Experimental results with numbers:** +9.1 accuracy points when evidence falls outside the window (TeleEgo); +7.2 points on EgoLifeQA week-long stream; 84-94% less GPU time to write memory than captioning every clip (shared ASR front end). **Author-reported.**

---

### Category: Code-related agent control (honest thin category)

### 32. Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space

- **Title (Chinese):** LLM 智能体能否编程模型安全？探索权重空间中的自主安全控制
- **Authors:** Junchi Chen, Changtao Miao, Zhenchao Jin, Yuxiao Xiang, Kaichao Jiang, Haojie Yuan, Qi Chu, Tao Gong, Nenghai Yu
- **Affiliation:** University of Science and Technology of China; Anhui Province Key Laboratory of Digital Security; University of Hong Kong (PDF p.1; two further affiliations beyond the page-1 snippet are not itemized here)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.05484v1 | https://arxiv.org/pdf/2612.05484v1
- **Problem background:** LLM safety alignment is fragile under parameter changes, and existing weight interventions rely on researcher-designed procedures; with open weights and code execution, general agents might autonomously edit safety behavior.
- **Abstract (arXiv):** Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether general-purpose agents can autonomously modify a model's safety behavior via gradient-free weight interventions while preserving normal task capabilities. We propose Autonomous Safety Control, a reusable framework built around a closed-loop hypothesize-experiment-analyze-decide cycle in weight space. Guided by development and validation feedback, agents formulate testable hypotheses, select parent checkpoints across a branching candidate lineage, construct targeted edits alongside matched random controls, and iteratively revise strategies before freezing a final candidate. We evaluate our framework across multiple agent harnesses, editing LLMs, and target models on standard safety and utility benchmarks. Applied to safety-alignment weakening on Qwen3.5-2B, our framework raises HarmBench harmfulness from 8.81% to 85.53% with only a 0.85% mean capability drop, outperforming static baselines, while process ablations confirm closed-loop iteration surpasses open-loop editing and matched random controls. The same workflow weakens alignment on the masked-diffusion LLM LLaDA-8B-Instruct, compromises adversarial concept erasure on Stable Diffusion v1.4, and restores safety on weakened models without original weights or edit diffs, demonstrating effective bidirectional safety control with limited capability loss.
- **Key innovations:** Autonomous Safety Control: closed-loop hypothesize-experiment-analyze-decide cycle in weight space with branching candidate lineage, targeted edits + matched random controls, iterative strategy revision, and a frozen final candidate; evaluated across agent harnesses, editing LLMs, and target models.
- **Comparison with prior methods:** Versus static baselines, open-loop editing, and matched random controls (ablations confirm closed-loop iteration wins): applied to weakening Qwen3.5-2B safety, to LLaDA-8B-Instruct, to Stable Diffusion v1.4 concept erasure (compromise), and to restoring weakened models without original weights/diffs (bidirectional control).
- **Experimental results with numbers:** Qwen3.5-2B HarmBench harmfulness 8.81% -> 85.53% with only 0.85% mean capability drop. **Author-reported.** Honest category note: this is code-execution-enabled weight editing, not code-execution-outcome prediction; no strictly-new paper on predicting code execution results was found in this window.

---

### Category: Games / game-theoretic control (honest thin category)

### 33. Real-Time Pareto Strategy Synthesis for Single-Pursuer Multi-Evader Target Guarding Under Asymmetric Information

- **Title (Chinese):** 非对称信息下单追击者多逃避者目标守卫的实时 Pareto 策略合成
- **Authors:** Abinash Agasti, Jitesh Mohanan, Nikhil Sobanbabu, Puduru Viswanadha Reddy, Bharath Bhikkaji
- **Affiliation:** not stated on arXiv PDF p.1 (author names only)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.05312v1 | https://arxiv.org/pdf/2612.05312v1
- **Problem background:** A single informed pursuer must capture multiple decentralized, non-communicating evaders before any invades a stationary target, without prescribing an a priori capture order; each evader plays the Nash strategy of its perceived 1-vs-1 subgame.
- **Abstract (arXiv):** This article considers a one-pursuer, n-evader target-guarding game in which an informed pursuer seeks to capture multiple decentralized evaders before any of them invades a stationary target. Inspired by intrusion scenarios where evaders lack communication while the pursuer observes the full configuration, we formulate an asymmetric-information game in which each evader executes the Nash strategy of its perceived one-versus-one subgame. The pursuer must counter multiple simultaneous threats without prescribing a capture order a priori. Using a state-dependent threat measure for each evader, we formulate the pursuer's heading selection as a multi-objective optimization problem and analytically characterize its Pareto-optimal solution set. Motivated by practical implementation, we adapt this framework to a sampled-data setting and propose a real-time pursuer strategy that is Pareto-optimal and guarantees target safety and finite-time capture of all evaders, provided the target initially lies within the pursuer's dominance region and the capture radius exceeds twice the per-step travel distance. We further develop an augmented strategy that guarantees target safety against arbitrary evader headings, at the cost of a larger capture radius. Finally, numerical simulations and robotic testbed experiments validate the theoretical results.
- **Key innovations:** State-dependent threat measure per evader; pursuer heading as multi-objective optimization with analytically characterized Pareto-optimal set; sampled-data real-time strategy guaranteeing target safety + finite-time capture of all evaders when the target starts in the pursuer's dominance region and capture radius exceeds twice per-step travel distance; augmented variant guaranteeing safety against arbitrary evader headings at larger capture radius.
- **Comparison with prior methods:** Versus fixed-order/perceived-subgame baselines by construction (Pareto-optimal headings, no prescribed order); validated in numerical simulations and robotic testbed experiments.
- **Experimental results with numbers:** Theoretical guarantees under stated conditions (dominance region; radius > 2x per-step travel); simulation + robotic testbed validation, no numeric table in the abstract. **Author-reported.** Honest category note: game-theoretic pursuit-evasion, not a video-game/game-AI paper; the Dec-3 game-AI batch was already covered by the 2026-12-05 sibling digests.

---

### Category: Vision-language systems

### 34. QAPT: Question-Aware Path Tracing for Vision-Language Models

- **Title (Chinese):** QAPT：面向视觉语言模型的问答感知路径追踪
- **Authors:** Jiahui Fan, Matthias Nießner
- **Affiliation:** Technical University of Munich, Germany (PDF p.1)
- **Venue:** arXiv preprint
- **arXiv/PDF:** https://arxiv.org/abs/2612.06237v1 | https://arxiv.org/pdf/2612.06237v1
- **Problem background:** In embodied/agentic loops, VLMs serve as reward/critic models on rendered images; physically based path tracing gives higher fidelity but at considerable sampling cost, while not all pixels/samples contribute equally to answering the question.
- **Abstract (arXiv):** Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tracing (PT) is increasingly adopted in such pipelines for higher-fidelity rendering, but at considerable sampling cost, especially for difficult light transports. We observe that a visually satisfying full rendering is not always necessary for a VLM to answer the question, and not all pixels and samples contribute equally to the answer accuracy. We propose QAPT, a question-aware PT pipeline that allocates samples with emphasis on the regions and path components that are most relevant to the question. We first introduce a relevance module that predicts the significance of each pixel and path component to the question, and a budget module that predicts the sampling budget. We allocate the samples according to the question relevance. After that, our renderings allow for a fine-tuned sample-aware VLM that ignores regions without useful samples to answer the question more efficiently and accurately. In evaluations on our controlled synthetic VQA dataset, QAPT achieves higher VLM accuracy than rendering and VLM acceleration baselines, using only 0.8 samples per pixel per frame on average. QAPT enables PT with VLM in the loop at an interactive frame rate ($\sim$10 frames per second) on an NVIDIA RTX 4090 GPU, with $\sim$+20/54 p.p. success rates and $\sim$1.6-2.8$\times$ end-to-end speedup, compared to other rendering baselines in two agentic scenarios.
- **Key innovations:** QAPT allocates path-tracing samples by predicted question relevance: a relevance module scores each pixel and path component for the question, a budget module predicts sampling budget, rendering emphasizes relevant regions/components, and a fine-tuned sample-aware VLM ignores sample-free regions.
- **Comparison with prior methods:** Versus rendering-acceleration and VLM-acceleration baselines on a controlled synthetic VQA dataset and two agentic scenarios: higher VLM accuracy at only ~0.8 samples/pixel/frame on average, interactive ~10 fps end-to-end.
- **Experimental results with numbers:** ~0.8 spp average; ~10 fps on an NVIDIA RTX 4090; ~+20/54 p.p. success rates and ~1.6-2.8x end-to-end speedup vs rendering baselines in two agentic scenarios. **Author-reported.** Note: affiliation is TUM; NVIDIA is the evaluation GPU, not an author affiliation.

---

## Honest coverage gaps

- **CTR:** no dedicated new CTR-prediction paper survives whole-wiki dedup in this window (the recent CTR stream — DNA, X-split Argus, CURE, Shopee auto-reranking, relative-CTR-error calibration, etc. — is already in the wiki via the 2026-12-04/05 digests). The closest new entries are the RecSys 2025 Teads rare-conversion multi-task paper (2507.20161, venue section above) and, in sibling digests, the 2026-12-03-batch advertising work already covered.
- **Advertising:** new-to-wiki advertising papers in the 2026-12-03 batch were already covered by the 2026-12-05 sibling digests (RADA, REAL, PRProducer, MarketingSynth); none is repeated here.
- **Code execution prediction:** no strictly-new paper that predicts code execution outcomes/results was found. The closest entry (2612.05484) uses code execution for autonomous weight-space safety editing and is flagged as such in its entry; Compose (2612.06202) executes builds/regression checks as validation evidence.
- **Games:** no new video-game/game-AI paper survives dedup (the 2026-12-03 game batch — NetHack+, CounterPlay, Predictive Double Oracle, etc. — is in the 2026-12-05 arxiv-daily/game-rl-daily). The single games-section entry (2612.05312) is pursuit-evasion game theory, flagged as such.
- **Sequential modeling:** covered by one new streaming-video-memory paper (2612.05562) plus sequence-adjacent venue work (WWW/CIKM recommendation and time-series-adjacent papers in earlier digests); the dedicated sequential-recommendation papers in the Dec-3 batch were already in the wiki.
- **Proceedings-only papers:** none independently verified; venue attribution rests solely on arXiv comment/journal_ref metadata quoted per entry (workshop/symposium/findings status labelled where stated).
- **Top-lab focus:** verified top-lab affiliations in this digest include Alibaba Group (ShoeFit; CurveK), Microsoft (Trinity WWW 2026; Compose), Tencent (Tencent Hunyuan DIEM; EMNLP 2025 AAO; TraceMetis), Ant Group (RaDAR), DoorDash (PantryBenchGen), and Autodesk AI Lab (Eq-WaLa GRaM@ICLR 2026). Lab-name matches in abstracts alone (e.g. an RTX 4090 evaluation GPU) were not treated as affiliations.
