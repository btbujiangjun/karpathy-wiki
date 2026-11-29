---
title: Conference Digest 2026-11-29
type: synthesis
created: 2026-11-29
updated: 2026-11-29
sources: [2611.30168v1, 2611.15538v1, 2610.22056v1, 2611.30233v1, 2611.14493v1, 2611.22506v1, 2611.29635v1, 2610.33749v1, 2610.37231v1, 2604.27852v1, 2603.21024v1, 2511.14865v1, 2611.34928v1, 2606.11023v1, 2611.34068v1, 2611.25659v1, 2611.34897v1, 2611.34711v1, 2611.34907v1, 2611.34813v1, 2611.34939v1]
tags: [arxiv, conference, synthesis, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest — 2026-11-29

> **Scope.** This digest is generated on 2026-11-29. It targets new/recent papers on arXiv that are tagged in `arxiv:comment` or `arxiv:journal_ref` as being accepted at **ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, RecSys 2025**, plus a separate **General Recent arXiv & Industry** section for AI/LLMs, recommendation systems, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, and benchmarks.
>
> **Verification level.** Papers are verified against arXiv Export API metadata (`https://export.arxiv.org/api/query`) where retrieval succeeds. Venue matching uses `arxiv:comment` / `arxiv:journal_ref`. **No full-text PDF reading is performed unless stated.** Numeric results are **author-reported** in abstracts; not independently re-run. Affiliation is best-effort from arXiv `arxiv:affiliation`; when not present it is marked **not stated on arXiv** and no affiliation is inferred. Chinese titles are provided as a faithful translation; if no official Chinese title exists, it is my translation.
>
> **Honesty note.** Web search was unavailable in this environment (`websearch` returned cancelled); arXiv API was used directly. arXiv API requests intermittently timed out; a paper is included only if its arXiv metadata/abstract was retrieved. Proceedings websites were not exhaustively crawled. This is not an exhaustive list of every accepted paper; it is a curated, verified subset. Where a required field is unavailable, it is marked **not available / not stated** rather than fabricated.

---

## Part I — Conference Papers by Venue

### 1. ICML 2026

#### FiRE: Fine-grained Ranking Evaluation for Machine Translation / 细粒度排序评估：面向机器翻译的评估

- **Title (English):** FiRE: Fine-grained Ranking Evaluation for Machine Translation
- **Title (Chinese):** 细粒度排序评估：面向机器翻译的评估（FiRE）
- **Authors:** Wenyang Gao; Yinghao Yang; Xi Jin; Jing Li; Yue Zhang. Wenyang Gao and Yinghao Yang contributed equally (per arXiv comment).
- **Affiliation:** Wenyang Gao [Zhejiang University; School of Engineering, Westlake University]; Yinghao Yang [School of Engineering, Westlake University]; Xi Jin [Zhejiang University]; Jing Li [Sichuan Lan-bridge Information Technology Co., Ltd]; Yue Zhang [School of Engineering, Westlake University]. Not a stated company/institution for every author; best-effort from arXiv metadata.
- **Venue/conference:** ICML 2026 (accepted; arXiv comment “25 pages, 5 figures, accepted at ICML 2026”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.30168v1> · <https://arxiv.org/pdf/2611.30168v1> · code <https://github.com/wygao8/FiRE-MT>. arXiv ID `2611.30168v1`. Submitted 2026-11-23.
- **Abstract (as provided by arXiv):** “Developing reliable machine translation (MT) systems hinges on our ability to distinguish superior translations from inferior ones. However, existing evaluation paradigms, whether limited to coarse overall rankings or misaligned with human preferences, fail to deliver interpretable, fine-grained feedback in reference-free settings. We present a Fine-Grained Ranking Evaluation method (FiRE) that leverages off-the-shelf large language models to perform criterion-driven pairwise comparison across three complementary dimensions: faithfulness, fluency, and consistency of style, instead of producing a single holistic judgment. To enable rigorous meta-evaluation of evaluation paradigms in the absence of any suitable testbed, we construct the first human-annotated, reference-free benchmark for fine-grained ranking evaluation, achieving substantial inter-annotator agreement. Through meta-evaluation on this benchmark and existing MQM datasets, FiRE demonstrably outperforms regression-based and error-analysis metrics in aligning with human comparative judgments, while providing more informative insights into translation quality. Finally, our examination of LLM evaluator biases (position and self-enhancement) and their handling of tied cases offers guidance for more nuanced MT evaluation. Code and benchmark resources are available at https://github.com/wygao8/FiRE-MT.”
- **Problem background:** Existing MT metrics are either coarse holistic rankings or misaligned with human preferences; reference-free, interpretable, fine-grained feedback is lacking.
- **Methodology:** Use off-the-shelf LLMs for criterion-driven pairwise comparison on three dimensions — faithfulness, fluency, consistency of style. Build a human-annotated reference-free benchmark for meta-evaluation; evaluate on that benchmark and existing MQM datasets; analyze position bias, self-enhancement bias, and tied cases.
- **Key innovations:** (1) fine-grained multi-criteria pairwise evaluation instead of single holistic judgment; (2) first human-annotated reference-free fine-grained ranking benchmark; (3) meta-evaluation on new benchmark + MQM; (4) analysis of LLM evaluator biases and tie handling.
- **Comparison with prior methods:** FiRE “demonstrably outperforms regression-based and error-analysis metrics in aligning with human comparative judgments” (abstract); prior paradigms are coarse overall rankings or misaligned with human preferences. Specific numeric margins vs each baseline are not in the abstract; not full-text verified.
- **Experimental results with numbers:** The abstract does not give exact numeric scores vs baselines. It reports “substantial inter-annotator agreement” and better human-judgment alignment; no accuracy/score numbers. Not independently verified; full PDF not read.

---

### 2. AAAI 2026

#### Faithful in Steps: Improving Generalization and Citation in RAG via Query Decomposition / 逐步忠实：通过查询分解改进 RAG 的泛化与引用

- **Title (English):** Faithful in Steps: Improving Generalization and Citation in RAG via Query Decomposition
- **Title (Chinese):** 逐步忠实：通过查询分解改进 RAG 的泛化与引用
- **Authors:** Yue Liu; Zhongying Ru; Shimin Di; Jipeng Zhang; Ruiyuan Zhang; Xiaofang Zhou.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** AAAI 2026 (arXiv comment “Accepted by AAAI 2026”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.15538v1> · <https://arxiv.org/pdf/2611.15538v1>. arXiv ID `2611.15538v1`. Submitted 2026-11-11.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates improving RAG generalization and citation faithfulness via query decomposition.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 3. NeurIPS 2025

#### PRM4RL: Progress Reward Model for Reinforcement Learning via Large Language Models / 基于大语言模型的进度奖励模型 PRM4RL

- **Title (English):** Progress Reward Model for Reinforcement Learning via Large Language Models
- **Title (Chinese):** 基于大语言模型的进度奖励模型（PRM4RL）
- **Authors:** Xiuhui Zhang; Ning Gao; Xingyu Jiang; Yihui Chen; Yuheng Pan; Mohan Zhang; Yue Deng.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** NeurIPS 2025 (arXiv comment “Published at NeurIPS 2025”; `Advances in Neural Information Processing Systems 38, 100745-100772 (2025)`).
- **arXiv/PDF links:** <https://arxiv.org/abs/2610.22056v1> · <https://arxiv.org/pdf/2610.22056v1>. arXiv ID `2610.22056v1`. Submitted 2026-10-15. Code <https://github.com/deng-ai-lab/PRM4RL>.
- **Abstract (as provided by arXiv):** “Traditional reinforcement learning (RL) algorithms face significant limitations in handling long-term tasks with sparse rewards. Recent advancements have leveraged large language models (LLMs) to enhance RL by utilizing their world knowledge for task planning and reward generation. However, planning-based approaches often depend on pre-defined skill libraries and fail to optimize low-level control policies, while reward-based methods require extensive human feedback or exhaustive searching due to the complexity of tasks. In this paper, we propose the Progress Reward Model for RL (PRM4RL), a novel framework that integrates task planning and dense reward to enhance RL. For high-level planning, a complex task is decomposed into a series of simple manageable subtasks, with a subtask-oriented, fine-grained progress function designed to monitor task execution progress. For low-level reward generation, inspired by potential-based reward shaping, we use the progress function to construct a Progress Reward Model (PRM), providing theoretically grounded optimality and convergence guarantees, thereby enabling effective policy optimization. Experimental results on robotics control tasks demonstrate that our approach outperforms both LLM-based planning and reward methods, achieving state-of-the-art performance. Code is available at https://github.com/deng-ai-lab/PRM4RL.”
- **Problem background:** RL struggles with long-horizon tasks and sparse rewards. LLM-based planning needs predefined skill libraries and doesn't optimize low-level control; reward-based methods need extensive human feedback or exhaustive search.
- **Methodology:** Decompose complex tasks into simple subtasks; use subtask-oriented fine-grained progress functions; construct a Progress Reward Model (PRM) for low-level dense reward inspired by potential-based reward shaping; integrate LLM task planning + PRM + policy optimization.
- **Key innovations:** (1) LLM-based hierarchical planning + progress tracking; (2) progress function → PRM dense reward; (3) potential-based reward shaping with optimality/convergence guarantees; (4) end-to-end low-level control optimization.
- **Comparison with prior methods:** Outperforms “both LLM-based planning and reward methods” (abstract); avoids predefined skill libraries and exhaustive human feedback/search. Prior LLM-RL uses world knowledge for planning/reward but has those limitations. Specific numeric margins not in abstract; not full-text verified.
- **Experimental results with numbers:** “state-of-the-art performance” on robotics control tasks; no numeric scores in abstract. Not independently verified; full PDF not read.

---

### 4. ICLR 2026

#### CLIP-FMoE: Scalable CLIP via Fused Mixture-of-Experts with Enforced Specialization / CLIP-FMoE：通过融合专家混合与强制专业化实现可扩展 CLIP

- **Title (English):** CLIP-FMoE: Scalable CLIP via Fused Mixture-of-Experts with Enforced Specialization
- **Title (Chinese):** CLIP-FMoE：通过融合专家混合与强制专业化实现可扩展 CLIP
- **Authors:** Luong Tran; Lan-Cuong Nguyen; Huynh Dang Nguyen; Dat Nguyen Cong; Dung D. Le; Van Nguyen.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** ICLR 2026 (arXiv comment “ICLR 2026 Poster”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.30233v1> · <https://arxiv.org/pdf/2611.30233v1>. arXiv ID `2611.30233v1`. Submitted 2026-11-23.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates scalable CLIP via fused mixture-of-experts.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 5. KDD 2026

#### Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents / 企业分析智能体评估框架的比较分析：稳定性、检测与发现

- **Title (English):** Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents
- **Title (Chinese):** 企业分析智能体评估框架的比较分析：稳定性、检测与发现
- **Authors:** Howard Zhang; Chuck Arvin; Logan Brown; Mihir Bhatia; Neelu Choudhary; Lily Miao.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** KDD 2026, Jeju, Korea (arXiv comment “Accepted to KDD 2026, Jeju, Korea. 9 pages, 3 figures”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.14493v1> · <https://arxiv.org/pdf/2611.14493v1>. arXiv ID `2611.14493v1`. Submitted 2026-11-10.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates comparing agent evaluation frameworks for enterprise analytics agents.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 6. CVPR 2026

#### EfficientVPR: Toward Efficient Visual Place Recognition via Scene-Aware Prompt Tuning and Adaptive Feature Enhancement / EfficientVPR：通过场景感知提示微调与自适应特征增强实现高效视觉位置识别

- **Title (English):** EfficientVPR: Toward Efficient Visual Place Recognition via Scene-Aware Prompt Tuning and Adaptive Feature Enhancement
- **Title (Chinese):** EfficientVPR：通过场景感知提示微调与自适应特征增强实现高效视觉位置识别
- **Authors:** Wenjing Tang; Chuanguang Yang; Zhulin An; Libo Huang; Yongjun Xu.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** CVPR 2026 (`Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026, pp. 33738-33748`; arXiv comment “18 pages, 11 figures, accepted at CVPR 2026”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.22506v1> · <https://arxiv.org/pdf/2611.22506v1>. arXiv ID `2611.22506v1`. Submitted 2026-11-17.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates efficient visual place recognition.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 7. ACL 2026

#### Diversity in Unity, Theory in Practice: Hierarchical Multitask Benchmarks for Chinese Minority Languages / 求同存异，理论联系实践：中国少数民族语言的层次多任务基准

- **Title (English):** Diversity in Unity, Theory in Practice: Hierarchical Multitask Benchmarks for Chinese Minority Languages
- **Title (Chinese):** 求同存异，理论联系实践：中国少数民族语言的层次多任务基准
- **Authors:** Yijie Li; Xi Cao; Yuan Sun; Quulgan Minggad; Abdulla Ablikim; JiaQingCaiWang.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** ACL 2026 (`Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) (ACL 2026)`; arXiv comment “Camera-Ready Version; Accepted at ACL 2026”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.29635v1> · <https://arxiv.org/pdf/2611.29635v1>. arXiv ID `2611.29635v1`. Submitted 2026-11-22.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates hierarchical multitask benchmarks for Chinese minority languages.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 8. EMNLP 2025

#### Refined Assessment for Translation Evaluation: Rethinking Machine Translation Evaluation in the Era of Human-Level Systems / 精炼翻译评估：重新思考人类级系统时代的机器翻译评估

- **Title (English):** Refined Assessment for Translation Evaluation: Rethinking Machine Translation Evaluation in the Era of Human-Level Systems
- **Title (Chinese):** 精炼翻译评估：重新思考人类级系统时代的机器翻译评估
- **Authors:** Dmitry Popov; Vladislav Negodin; Ekaterina Enikeeva; Iana Matrosova; Nikolay Karpachev; Max Ryabinin.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** Findings of EMNLP 2025 (`Findings of the Association for Computational Linguistics: EMNLP 2025, pp. 22079-22095 (2025)`; arXiv comment “Published in Findings of EMNLP 2025. 17 pages.”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2610.33749v1> · <https://arxiv.org/pdf/2610.33749v1>. arXiv ID `2610.33749v1`. Submitted 2026-10-24. Dataset <https://huggingface.co/datasets/yandex/wmt24-en-ru-rate>.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates rethinking MT evaluation in the era of human-level systems.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 9. SIGIR 2026

#### TaskBridge: Technical Report for SIGIR 2026 eCommerce Challenge / TaskBridge：SIGIR 2026 电子商务挑战赛技术报告

- **Title (English):** TaskBridge: Technical Report for SIGIR 2026 eCommerce Challenge
- **Title (Chinese):** TaskBridge：SIGIR 2026 电子商务挑战赛技术报告
- **Authors:** Zhiheng Fu; Yupeng Hu; Zixu Li; Zhiwei Chen; Qinlei Huang; Shaokun Wang; Han Liu; Fan Liu; Weili Guan; Liqiang Nie.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** SIGIR 2026 eCom Workshop (arXiv comment “Technical Report on the First-Place Solution for eCommerce Challenge @ SIGIR 2026 eCom Workshop”). **Workshop/technical report, not main-track SIGIR.**
- **arXiv/PDF links:** <https://arxiv.org/abs/2610.37231v1> · <https://arxiv.org/pdf/2610.37231v1>. arXiv ID `2610.37231v1`. Submitted 2026-10-27.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates first-place solution for SIGIR 2026 eCommerce Challenge.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified. The title/arXiv comment says “First-Place Solution”; not independently verified.

---

### 10. WWW 2026

#### NeocorRAG: Less Irrelevant Information, More Explicit Evidence, and More Effective Recall via Evidence Chains / NeocorRAG：更少无关信息、更明确证据、更有效召回的证据链 RAG

- **Title (English):** NeocorRAG: Less Irrelevant Information, More Explicit Evidence, and More Effective Recall via Evidence Chains
- **Title (Chinese):** NeocorRAG：更少无关信息、更明确证据、更有效召回的证据链 RAG
- **Authors:** Shiyao Peng; Qianhe Zheng; Zhuodi Hao; Zichen Tang; Rongjin Li; Qing Huang; Jiayu Huang; Jiacheng Liu; Yifan Zhu; Haihong E.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** WWW 2026 (`Proc. ACM Web Conf. 2026, pages 1899-1910`; arXiv comment “Accepted to WWW 2026”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2604.27852v1> · <https://arxiv.org/pdf/2604.27852v1>. arXiv ID `2604.27852v1`. Submitted 2026-04-30.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates improving RAG recall and evidence quality via evidence chains.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 11. CIKM 2025

#### Query, Decompose, Compress: Structured Query Expansion for Efficient Multi-Hop Retrieval / 查询、分解、压缩：面向高效多跳检索的结构化查询扩展

- **Title (English):** Query, Decompose, Compress: Structured Query Expansion for Efficient Multi-Hop Retrieval
- **Title (Chinese):** 查询、分解、压缩：面向高效多跳检索的结构化查询扩展
- **Authors:** JungMin Yun; YoungBin Kim.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** CIKM 2025 (arXiv comment “Accepted to CIKM 2025”).
- **arXiv/PDF links:** <https://arxiv.org/abs/2603.21024v1> · <https://arxiv.org/pdf/2603.21024v1>. arXiv ID `2603.21024v1`. Submitted 2026-01-14. (arXiv submission date differs from conference year; venue per arXiv comment.)
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates structured query expansion for efficient multi-hop retrieval.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### 12. RecSys 2025

#### FinTRec: Transformer Based Unified Contextual Ads Targeting and Personalization for Financial Applications / FinTRec：面向金融应用的统一上下文广告定向与个性化 Transformer

- **Title (English):** FinTRec: Transformer Based Unified Contextual Ads Targeting and Personalization for Financial Applications
- **Title (Chinese):** FinTRec：面向金融应用的统一上下文广告定向与个性化 Transformer
- **Authors:** Dwipam Katariya; Snehita Varma; Akshat Shreemali; Benjamin Wu; Kalanand Mishra; Pranab Mohanty.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** CARS @ RecSys 2025 workshop (arXiv comment “10 pages, 7 figures, Accepted at CARS @ RecSys 2025”). **Workshop, not main-track RecSys.**
- **arXiv/PDF links:** <https://arxiv.org/abs/2511.14865v1> · <https://arxiv.org/pdf/2511.14865v1>. arXiv ID `2511.14865v1`. Submitted 2025-11-18.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates unified contextual ads targeting and personalization for financial applications.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

## Part II — General Recent arXiv & Industry Papers by Category

> The following section covers general recent papers not necessarily tied to the listed venues. Venue/workshop status is noted. Affiliation is best-effort; not stated on arXiv unless shown. Numeric results are author-reported. No full-text verification. Chinese titles are my translations.

### A. AI & Large Language Models

#### Diverse Alternative Reasoning Traces for Hard Math Problems / 困难数学问题的多样化替代推理轨迹

- **Title (English):** Diverse Alternative Reasoning Traces for Hard Math Problems
- **Title (Chinese):** 困难数学问题的多样化替代推理轨迹
- **Authors:** Lukas Aichberger; Adam Golinski; Arno Blaas; Arwen Bradley; Jacob Springer; Mehrdad Farajtabar; Michael Kirchhof; Sinead Williamson.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** arXiv preprint; arXiv comment “NeurIPS 2026 (Workshops)”. Not a listed NeurIPS 2025 paper. General recent AI/LLM paper.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34928v1> · <https://arxiv.org/pdf/2611.34928v1>. arXiv ID `2611.34928v1`. Submitted 2026-11-25.
- **Abstract (as provided by arXiv):** “Post-training large language models (LLMs) for mathematical reasoning often relies on accepted traces whose final answers pass a verifier. For hard math problems, however, such traces can be rare under independent Monte Carlo (MC) sampling. To address this, we propose Diverse Alternative Reasoning Traces (DART), a trace-mining method that starts from a rejected trace, decomposes it into reasoning steps, and ranks them by position-weighted uncertainty. It then generates deliberately distinct alternative candidates for highly ranked steps using reference-answer guidance and a meta-thought before completing the resulting traces. On greedy-unsolved DeepMath-103K problems, DART recovers 37% more problems than MC sampling at a matched number of generated traces. Its estimated generation cost per recovered problem is nearly identical, while its cost per accepted trace is 30% lower. Post-training Llama-3.1-8B-Instruct on traces mined by DART achieves the highest point estimate in five of six evaluations across MATH-500 and AIME benchmarks. These results demonstrate that revisiting rejected traces with DART can expand problem coverage and provide effective post-training data.”
- **Problem background:** RL/post-training for math reasoning relies on verifier-passing accepted traces; such traces are rare under independent Monte Carlo sampling for hard problems.
- **Methodology:** Trace mining from rejected traces; decompose into steps; rank steps by position-weighted uncertainty; generate deliberately distinct alternatives for highly ranked steps with reference-answer guidance + meta-thought; complete traces; post-train Llama-3.1-8B-Instruct.
- **Key innovations:** Recover useful signal from rejected traces; position-weighted uncertainty ranking; diverse alternative trace generation; improved coverage at matched generated-trace count.
- **Comparison with prior methods:** Compares to independent Monte Carlo (MC) sampling; recovers 37% more problems at matched traces; cost per accepted trace 30% lower; highest point estimate in 5/6 evals on MATH-500/AIME after post-training Llama-3.1-8B-Instruct. (Abstract-level; not independently verified.)
- **Experimental results with numbers:** DART recovers **37% more problems** than MC on greedy-unsolved DeepMath-103K at matched generated traces; estimated generation cost per recovered problem ~same; cost per accepted trace **30% lower**; post-trained Llama-3.1-8B-Instruct has highest point estimate in **5 of 6** evaluations across MATH-500 and AIME. Not full-text verified.

---

### B. Recommendation Systems

#### Generative Archetype-Grounded Item Representations for Sequential Recommendation / 面向序列推荐的生成式原型锚定物品表示

- **Title (English):** Generative Archetype-Grounded Item Representations for Sequential Recommendation
- **Title (Chinese):** 面向序列推荐的生成式原型锚定物品表示
- **Authors:** Yifan Li; Jiahong Liu; Xinni Zhang; Hao Chen; Yankai Chen; Wenhao Yu; Jianting Chen; Irwin King.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** WWW 2026 Oral (arXiv comment “Accepted by WWW 2026 (Oral)”). Also listed here for recommendation-systems category.
- **arXiv/PDF links:** <https://arxiv.org/abs/2606.11023v1> · <https://arxiv.org/pdf/2606.11023v1>. arXiv ID `2606.11023v1`. Submitted 2026-06-09.
- **Abstract (as provided by arXiv):** Abstract not retrieved in this run after arXiv API timeout; see arXiv link. Not reproduced to avoid fabrication. **Not available.**
- **Problem background:** Not available from retrieved metadata; topic indicates generative archetype-grounded item representations for sequential recommendation.
- **Methodology:** Not available from retrieved metadata; not full-text verified.
- **Key innovations:** Not available from retrieved metadata; not full-text verified.
- **Comparison with prior methods:** Not available from retrieved metadata; not full-text verified.
- **Experimental results with numbers:** Not available from retrieved metadata; not full-text verified.

---

### C. Advertising

#### Budget, Readout or Reasoning? Where Small Reasoning Models Lose Value in Auction Bidding / 预算、读出还是推理？小型推理模型在拍卖出价中为何损失价值

- **Title (English):** Budget, Readout or Reasoning? Where Small Reasoning Models Lose Value in Auction Bidding
- **Title (Chinese):** 预算、读出还是推理？小型推理模型在拍卖出价中为何损失价值
- **Authors:** Mahbod Khaleti; Seyed Reza Tavakoli; Baran Hoseini; Alireza Noori; Amir Amini; Koorosh Aslansefat; Marjan Alirezaie; Ali Habibnia.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** arXiv preprint; advertising/auction bidding. “Ad platforms and marketplaces…”; win curves from eBay closing prices and simulated advertising market AuctionNet (per abstract).
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34068v1> · <https://arxiv.org/pdf/2611.34068v1>. arXiv ID `2611.34068v1`. Submitted 2026-11-25. Code/data <https://github.com/DataismLab/bid-reasoning>.
- **Abstract (as provided by arXiv):** “Ad platforms and marketplaces show bidders a bid landscape, the estimated chance of winning at each candidate bid, and increasingly let agents built on reasoning language models choose the bid. We give six open reasoning models of 4B to 14B parameters such landscapes, with win curves from eBay closing prices and from a simulated advertising market (AuctionNet), and score their bids on held-out auctions against an exact calculator. Because the agent is handed the estimates, the lost value can be split by cause. Two failures belong to the models. They pass over the best option even when the values written in their own trace already rank it first, and their wrong answers lean toward the highest bid on the menu. The lean is about the bid's size, not its place in the list, and it survives sampling. At 768 forced tokens on eBay, under pay-your-bid pricing, the wrong answers cost bidders 7-17% of the surplus the calculator's bids earn. Arithmetic errors are rare. Two further losses come from operator choices. A token cap cuts traces short: allowed to stop on their own within 4,096 tokens, five models recover 91-100% of the calculator's lead over a model that does no reasoning. Asking for the answer while the reasoning block is still open misreads it: closing the block first lifts the weakest model from 42% to 84% on eBay and from 24% to 81% on AuctionNet. Finally, an audit that flags bids disagreeing with the trace's own numbers, and overrides them with the calculator's bid, raises the share of the calculator's lead recovered at 768 forced tokens from 42-85% to 84-100% on eBay under nested cross-validation, and the same reader settings transfer from eBay to AuctionNet.”
- **Problem background:** Small reasoning models choosing auction bids from bid landscapes; unclear whether lost value comes from reasoning budget, answer readout, model failures, or operator choices; need fair scoring vs exact calculator on held-out auctions.
- **Methodology:** Six open reasoning models 4B–14B; eBay closing-price win curves + AuctionNet simulated ad market; held-out auction scoring vs exact calculator; split lost value by cause; test token caps; test readout before/after closing reasoning block; audit bids disagreeing with trace numbers and override with calculator bid; nested cross-validation; transfer eBay→AuctionNet.
- **Key innovations:** Decompose lost auction value into model vs operator choices; identify picking non-best option despite own trace; identify bias toward highest bid; show token-cap and readout effects; propose trace-number audit + calculator override.
- **Comparison with prior methods:** Compares small reasoning models vs exact calculator; vs no-reasoning model; vs calculator bid; tests token cap 768 vs 4,096; readout with reasoning block open vs closed; audit+override vs raw model; transfer across eBay and AuctionNet. (Abstract-level.)
- **Experimental results with numbers:** At **768 forced tokens** on eBay pay-your-bid, wrong answers cost **7–17%** surplus vs calculator; arithmetic errors rare; with **4,096 tokens**, **five models recover 91–100%** of calculator lead over no-reasoning; closing reasoning block first lifts weakest model **42→84%** on eBay and **24→81%** on AuctionNet; audit+override raises calculator-lead share at 768 forced tokens **42–85%→84–100%** on eBay (nested CV) and transfers to AuctionNet. Not full-text verified.

---

### D. CTR (Click-Through Rate)

#### DNA: Unlocking Depth Scaling in CTR Models / DNA：释放 CTR 模型的深度扩展

- **Title (English):** DNA: Unlocking Depth Scaling in CTR Models
- **Title (Chinese):** DNA：释放 CTR 模型的深度扩展
- **Authors:** Caiyuan Li; Wenjie Wu; Yuheng Huang; Xiao Zhou; Silu Zhou; Ke Chen; Zinan Zhao; Xinrui Zeng; Hanmo Xu; Chaoqun Song; Hua Zong; Zongyuan Wu; Hongbin Zhou; Huimin Yi; Zhixuan Zhang; Dan Ou; Haihong Tang.
- **Affiliation:** Not stated on arXiv metadata; not verified. Abstract says **DNA-4 is deployed in Taobao search**; Taobao is Alibaba's marketplace, but paper affiliation is not stated. No affiliation is inferred.
- **Venue/conference:** arXiv preprint; CTR; DNA-4 deployed in Taobao search. Not a listed conference venue in this run.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.25659v1> · <https://arxiv.org/pdf/2611.25659v1>. arXiv ID `2611.25659v1`. Submitted 2026-11-19.
- **Abstract (as provided by arXiv):** “Long user behavior sequences are among the strongest signals for click-through rate (CTR) prediction. Cross-attention makes these sequences practical for industrial ranking by keeping compute linear in sequence length. Yet the gains from stacking cross-attention layers taper off: on Taobao search, growing a cross-attention stack from 16 to 28 layers adds only 0.02 percentage points (pt) of AUC. We argue that the key-value side is the bottleneck. Each layer projects the same behavior sequence into keys and values, so adding depth gives the model more reads of a fixed sequence. We propose DNA (Dual-stream Nexus Attention), which lets the sequence itself evolve with depth. At each layer, the request representation (the search query, user features and scene) first reads the sequence. Each behavior token then attends to the updated request representation and uses what it reads to update itself, so the next layer reads a sequence shaped by the current request. The update runs once per request, all candidates share the resulting sequence, and both the reads and the update keep linear complexity in sequence length. At comparable forward FLOPs, DNA improves AUC over cross-attention stacks by 0.08 to 0.26 pt and keeps improving in the depth range where those stacks level off. DNA-4 is deployed in Taobao search. In an online A/B test against the production model, it improves CTR by 0.8% and GMV by 0.5%.”
- **Problem background:** CTR from long user behavior sequences; cross-attention keeps compute linear but stacking layers tapers off; key-value side is fixed per layer; depth scaling limited.
- **Methodology:** Dual-stream Nexus Attention (DNA): request reads sequence; behavior tokens attend to updated request and update themselves; sequence evolves with depth; update once per request; candidates share result; linear complexity in sequence length.
- **Key innovations:** Make key-value sequence evolve with depth; dual-stream request↔token updating; shared per-request update; preserve linear complexity; enable depth scaling.
- **Comparison with prior methods:** Compares to cross-attention stacks; 16→28 layers adds only **0.02 pt AUC** for cross-attention on Taobao; DNA improves AUC **0.08–0.26 pt** at comparable forward FLOPs and keeps improving where stacks level off. (Abstract-level.)
- **Experimental results with numbers:** Cross-attention 16→28 layers: **+0.02 pt AUC** on Taobao search; DNA vs cross-attention at comparable FLOPs: **+0.08–0.26 pt AUC**; DNA-4 deployed in Taobao search; online A/B vs production: **CTR +0.8%, GMV +0.5%**. Not independently verified; no full-text read.

---

### E. Games

#### Computing Normal-Form Correlated Equilibria in Extensive-Form Games is in PPAD / 计算扩展式博弈中的范式相关均衡属于 PPAD

- **Title (English):** Computing Normal-Form Correlated Equilibria in Extensive-Form Games is in PPAD
- **Title (Chinese):** 计算扩展式博弈中的范式相关均衡属于 PPAD
- **Authors:** Vincent Cheval; Florian Horn; Soumyajit Paul; Mahsa Shirmohammadi.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** arXiv preprint; algorithmic game theory; games. Not a listed conference venue in this run.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34897v1> · <https://arxiv.org/pdf/2611.34897v1>. arXiv ID `2611.34897v1`. Submitted 2026-11-25.
- **Abstract (as provided by arXiv):** “We study the computational complexity of finding any normal-form correlated equilibria (NFCE for short) in the succinct games of extensive-form with perfect recall, which is considered as a major open problem in algorithmic game theory. Our main results place this problem in PPAD for an arbitrary numbers of players. Our second result establishes PPAD-hardness of computing such an NFCE with support size of at most quadratic in the size of the game, even for two-player games. The posed restriction on the support size in PPAD-hardness construction is motivated by our PPAD algorithm, which constructs an NFCE with support size quadratic in the size of the input extensive-form game.”
- **Problem background:** Computational complexity of finding any normal-form correlated equilibrium (NFCE) in succinct extensive-form games with perfect recall; major open problem in algorithmic game theory.
- **Methodology:** Complexity-theoretic reduction/algorithm; place problem in PPAD for arbitrary number of players; construct NFCE with quadratic support; prove PPAD-hardness with support size ≤ quadratic, even for two-player games.
- **Key innovations:** Show NFCE in extensive-form games is in PPAD for arbitrary players; quadratic-support construction; matching PPAD-hardness for quadratic support.
- **Comparison with prior methods:** Prior status was considered a major open problem; this paper places it in PPAD and shows hardness; not compared to specific numeric baselines. (Abstract-level.)
- **Experimental results with numbers:** Support size **quadratic in game size**; PPAD-hard even for **two-player** games with support ≤ quadratic; no numeric experiments. Not full-text verified.

---

### F. Code Execution Prediction

#### Spec2Weights: Certifying Networks that a Language Model Writes from a Specification / Spec2Weights：认证语言模型从规范生成的网络

- **Title (English):** Spec2Weights: Certifying Networks that a Language Model Writes from a Specification
- **Title (Chinese):** Spec2Weights：认证语言模型从规范生成的网络
- **Authors:** Soumik Bhattacharjee; Musa Tur Farazi; Md Nasir Uddin; Tishna Sabrina; Chowdhury Mohammad Rakin Haider.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** arXiv preprint; code execution prediction / certifying LM-written networks. Not a listed conference venue in this run.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34711v1> · <https://arxiv.org/pdf/2611.34711v1>. arXiv ID `2611.34711v1`. Submitted 2026-11-25.
- **Abstract (as provided by arXiv):** “A language model can write the weights of a small MLP, CNN, RNN or GNN from a plain-language specification, with no data and no gradient step. We ask when such a network can be proved exact in the float32 arithmetic it actually runs in. A float-safety lemma makes exhaustive float32 enumeration a proof for any summation order, and a layered error bound covers networks whose weights are not short binary fractions. With dynamic programming, template checks, an SMT proof, breadth-first search and induction for weight-tied recurrences, this certifies 12 of 15 written networks (one after a single constant fix) on every input of a stated domain (up to 10^16 inputs, or every graph or grid up to a size bound), in a minute of CPU or less each. The certificates also say where a network stops being exact: the shortest-path network is exact iff the distance is at most 4,096 and fails at the predicted hops. Thirty new specifications were each written by a fresh session of one model family (Claude Opus 5.5). Twenty-five first submissions are certified exact for any summation order; the five tax schedules stay within $0.11 of the true tax at every whole dollar in one fixed float32 run. An open 27B model passes 23 of the 30, and 25 with more thinking and code execution, so the method transfers in part. We also prove two limits of learning from examples: input coordinates never active in training cannot be learned from more in-range data, and Luhn-type checksums have exponentially small target-dependent gradient variance across their family. Tuned gradient descent on the same architectures agrees with both, which cover two of our five failure classes.”
- **Problem background:** LM can write weights of small MLP/CNN/RNN/GNN from plain-language spec with no data and no gradient; need prove exactness in actual float32 arithmetic; current tests don't certify all inputs.
- **Methodology:** Float-safety lemma; exhaustive float32 enumeration; layered error bound; dynamic programming; template checks; SMT proof; BFS; induction for weight-tied recurrences; generate specs with model; certify networks.
- **Key innovations:** Certification of LM-written networks; float32 exactness proofs; layered error bound; multiple proof strategies; identify where exactness stops; report failure classes.
- **Comparison with prior methods:** Compares to tuned gradient descent on same architectures; proves limits of learning from examples; no direct numeric baseline table in abstract. (Abstract-level.)
- **Experimental results with numbers:** Certifies **12/15** written networks (one after single constant fix) on every input of stated domain; up to **10^16** inputs or all graphs/grids up to size bound; **≤1 min CPU each**; shortest-path exact iff distance **≤4,096**; **30** new specs by fresh session of one model family (**Claude Opus 5.5**); **25/30 first submissions certified exact**; five tax schedules within **$0.11**; open **27B** model **23/30**, **25/30** with more thinking + code execution. The paper names Claude Opus 5.5 / open 27B model in abstract; this is not a claim about my own identity. Not full-text verified.

---

### G. Agent Systems

#### Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation / Agentic LongLive：用于长视频生成的异步智能体记忆

- **Title (English):** Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation
- **Title (Chinese):** Agentic LongLive：用于长视频生成的异步智能体记忆
- **Authors:** Shaoteng Liu; Shuai Yang; Wei Huang; Luozhou Wang; Song Han; Yukang Chen.
- **Affiliation:** Not stated on arXiv metadata; not verified. Project page `https://nvlabs.github.io/LongLive/Agentic-LongLive/`. **`nvlabs` project host suggests NVIDIA research, but paper affiliation is not stated; no affiliation is inferred.**
- **Venue/conference:** arXiv preprint; agent systems + long video generation. Not a listed conference venue in this run.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34907v1> · <https://arxiv.org/pdf/2611.34907v1>. arXiv ID `2611.34907v1`. Submitted 2026-11-25. Project page <https://nvlabs.github.io/LongLive/Agentic-LongLive/>.
- **Abstract (as provided by arXiv):** “Real-time autoregressive video generators stream minutes of video and accept new prompts on the fly, but struggle to keep people, objects, and places consistent over a long interactive story. Agent systems provide such memory for offline multi-shot generation, yet they read the whole script in advance, plan each shot before generating it, and regenerate failed shots, which a live stream does not allow. We present Agentic LongLive, an asynchronous agentic memory for long video generation. A memory agent on separate GPUs reads only the prompts revealed so far, never the generated video, and keeps a text state and evolving images for every person, object, and scene. From this entity memory it composes a global image and a per-shot memory image, which an auxiliary GPU prefills into the generator's attention sink before the next shot starts, and writes entity cards for the prompts that name them, so the video never waits for memory and video errors are not written back. A small language model, trained with reinforcement learning and an image reward calibrated using downstream video outcomes, decides what to remember before the next prompt is known. On LongStory-Online, a new benchmark of 25 stories (857 shots) revealed one shot at a time, Agentic LongLive improves persistent-state accuracy of LongLive-2.0, its base generator, by 26.3 points, protagonist identity by 44.9, and revisited-place consistency by 40.4, at about 1% extra generation time on H100. The full system streams faster than real time on one 8xB200 node with the generator in BF16 (34.3 FPS), keeps image quality stable over 14-minute stories, and improves identity on two MiniMax-H3 generators, one of which, LongLive-H3, also runs in real time with it. To our knowledge, it is the first real-time video generator with text and image memory kept by an LLM agent.”
- **Problem background:** Real-time long interactive video generation loses consistency of people/objects/places; offline agent memory reads full script, pre-plans shots, regenerates failures; can't use that in live streaming.
- **Methodology:** Asynchronous agentic memory on separate GPUs; memory agent reads only revealed prompts, not generated video; maintain text state + evolving images per entity; compose global + per-shot memory images; auxiliary GPU prefills attention sink; entity cards; small LM trained with RL + image reward calibrated on downstream video outcomes decides what to remember; no video-error write-back.
- **Key innovations:** Asynchronous non-blocking memory; entity memory; global + per-shot memory image; attention-sink prefill; RL-trained memory policy; no regeneration; real-time streaming.
- **Comparison with prior methods:** Compares to LongLive-2.0 base generator; offline multi-shot agent memory reads full script/pre-plans/regenerates; compares LongLive-H3/MiniMax-H3. (Abstract-level.)
- **Experimental results with numbers:** **LongStory-Online**: 25 stories, **857 shots**, one shot at a time; persistent-state accuracy **+26.3 pts**; protagonist identity **+44.9**; revisited-place consistency **+40.4**; **~1% extra generation time on H100**; **8xB200 BF16**, **34.3 FPS** > real time; stable image quality over **14-minute** stories; improves identity on two MiniMax-H3 generators; LongLive-H3 real-time. Not full-text verified.

---

### H. Generative Models

#### Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models / 用代码解视觉：编程智能体是比视频模型更强的视觉推理者

- **Title (English):** Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models
- **Title (Chinese):** 用代码解视觉：编程智能体是比视频模型更强的视觉推理者
- **Authors:** Dezhi Luo; Fengyuan Yu; Haotian Zhang; Zehong Zhao; Ran Ji; Siyuan An; Huayi Qin; Qingying Gao; Zhongang Cai; Lei Yang; Ziqi Huang; Ruisi Wang; Maijunxian Wang; Hokin Deng.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** arXiv preprint; generative models + visual reasoning + coding agents. Not a listed conference venue in this run.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34813v1> · <https://arxiv.org/pdf/2611.34813v1>. arXiv ID `2611.34813v1`. Submitted 2026-11-25.
- **Abstract (as provided by arXiv):** “Video generation models are increasingly evaluated as visual reasoners: given a first frame and a natural-language prompt, can the model produce the video in which the specified task is carried out? The paradigm is considered advantageous because the reasoning is native to the visual medium, unfolding directly in the frames rather than through language or code. Whether this native route is in fact the more reliable path to visual reasoning has not been tested against a symbolic alternative under the same conditions. We therefore pose the same tasks, with identical inputs, output specification and evaluator, to both media: rather than denoising pixels, a coding agent writes a program that renders the answer video, which an unmodified rule-based evaluator scores. On VBVR-Pro-Bench (Xu et al., 2026), a 500-instance suite spanning five cognitive categories with symbolic ground truth, the agent receives the same first frame and prompt as the video model, with no access to ground truth, metadata or generation models, and one attempt per instance. Three closed-model agents (Codex with gpt-6-astra, Claude Code with Fable 5.1 and Gemini CLI with Gemini 3.1 Pro) score 0.923, 0.894 and 0.893, each more than 0.22 above the strongest video model. Among 23 runnable open-weight models, the best, GLM-5, reaches 0.572, above all video models except the RL-trained one. Together, we show that for tasks whose solutions can be computed from a first frame and a prompt, program synthesis is currently a substantially more reliable route to visual reasoning than video generation. We further distinguish depictive programs, which navigate the image to recover a transferable scheme, from propositional programs, which operate on hard-coded values, revealing how visual reasoning unfolds in agent-written programs and what it implies for its nature of reasoning in general.”
- **Problem background:** Video generation models as visual reasoners vs symbolic code-rendering agents; need same tasks/inputs/output/evaluator; native visual reasoning vs program synthesis reliability.
- **Methodology:** Pose identical tasks to video models and coding agents; coding agent writes program rendering answer video; unmodified rule-based evaluator; VBVR-Pro-Bench 500-instance suite; five cognitive categories; symbolic ground truth; no ground-truth/metadata/generation-model access; one attempt.
- **Key innovations:** Fair comparison of video models vs code-rendering agents; program synthesis for visual reasoning; distinguish depictive vs propositional programs.
- **Comparison with prior methods:** Compares coding agents vs video models; closed-model agents vs 23 runnable open-weight models; GLM-5 best open; symbolic alternative under same conditions. (Abstract-level.)
- **Experimental results with numbers:** **VBVR-Pro-Bench** 500 instances, 5 categories; closed agents **Codex+gpt-6-astra 0.923**, **Claude Code+Fable 5.1 0.894**, **Gemini CLI+Gemini 3.1 Pro 0.893**; each **>0.22** above strongest video model; **23** runnable open-weight models; best **GLM-5 0.572**, above all video models except RL-trained one. Model names in abstract are references to other systems, not claims about my own identity. Not full-text verified.

---

### I. Sequential Modeling

#### DNA: Unlocking Depth Scaling in CTR Models (sequential-user-behavior variant) / DNA：释放 CTR 模型的深度扩展（序列用户行为变体）

- **Title (English):** DNA: Unlocking Depth Scaling in CTR Models
- **Title (Chinese):** DNA：释放 CTR 模型的深度扩展
- **Authors:** Caiyuan Li; Wenjie Wu; Yuheng Huang; Xiao Zhou; Silu Zhou; Ke Chen; Zinan Zhao; Xinrui Zeng; Hanmo Xu; Chaoqun Song; Hua Zong; Zongyuan Wu; Hongbin Zhou; Huimin Yi; Zhixuan Zhang; Dan Ou; Haihong Tang.
- **Affiliation:** Not stated on arXiv metadata; not verified. Abstract says **DNA-4 is deployed in Taobao search**; no paper affiliation is inferred.
- **Venue/conference:** arXiv preprint; sequential modeling of long user behavior sequences for CTR. See also CTR section D.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.25659v1> · <https://arxiv.org/pdf/2611.25659v1>. arXiv ID `2611.25659v1`.
- **Abstract (as provided by arXiv):** Same as CTR section D. Key sequence modeling excerpt: “Long user behavior sequences are among the strongest signals for click-through rate (CTR) prediction. Cross-attention makes these sequences practical for industrial ranking by keeping compute linear in sequence length. … We propose DNA (Dual-stream Nexus Attention), which lets the sequence itself evolve with depth.”
- **Problem background:** Sequential user behavior modeling; long sequences; cross-attention depth scaling tapers; key-value side fixed.
- **Methodology:** Evolve sequence representation with depth; request↔token dual-stream; linear complexity; shared per-request update.
- **Key innovations:** Depth-scalable sequential representation; not just more reads of fixed sequence.
- **Comparison with prior methods:** vs cross-attention stacks; see CTR section D.
- **Experimental results with numbers:** Same as CTR section D. Not independently verified.

---

### J. Benchmarks

#### A Mesh for Every Moment / 每一刻的网格：MEMO 动态场景网格重建基准

- **Title (English):** A Mesh for Every Moment
- **Title (Chinese):** 每一刻的网格：MEMO 动态场景网格重建基准
- **Authors:** Roy Or-El; Jeong Joon Park; Ira Kemelmacher-Shlizerman.
- **Affiliation:** Not stated on arXiv metadata; not verified. No company/institution is inferred.
- **Venue/conference:** arXiv preprint; benchmarks + dynamic geometry reconstruction. Not a listed conference venue in this run.
- **arXiv/PDF links:** <https://arxiv.org/abs/2611.34939v1> · <https://arxiv.org/pdf/2611.34939v1>. arXiv ID `2611.34939v1`. Submitted 2026-11-25. Project page <https://memo-4d.github.io>.
- **Abstract (as provided by arXiv):** “We present MEMO (a Mesh for Every MOment), a method that reconstructs the geometry of complete dynamic scenes, captured by multiple synchronized cameras, and extracts a mesh at every frame. Existing dynamic Gaussian splatting methods either model appearance alone or target isolated objects segmented by foreground masks, and all of them recover meshes by TSDF fusion or Poisson reconstruction, whose fixed grids limit the detail they can capture. At the core of MEMO is a per-Gaussian motion model inspired by Gaussian processes, which represents each Gaussian's position and rotation over time as a combination of temporal Gaussian kernels. The model keeps every Gaussian a valid surface element throughout the sequence and carries an implicit representation of the dynamic geometry, so a mesh can be derived at any time from a field defined by the Gaussians. Although common in real captures, large and fast motion poses a challenge that dynamic Gaussian splatting methods usually overlook. To account for it, we design a track-based initialization scheme that fits each Gaussian's initial trajectory to point tracks in closed form. We evaluate MEMO on Blender-Moments, a new benchmark of nine animated scenes with ground-truth meshes at every frame, and on two real-world datasets. MEMO reconstructs the most accurate geometry among state-of-the-art methods, and remains competitive in novel-view synthesis and training time. Project page: https://memo-4d.github.io”
- **Problem background:** Dynamic scene geometry reconstruction; meshes at every frame; dynamic Gaussian splatting limitations; TSDF/Poisson fixed grids; large/fast motion.
- **Methodology:** Per-Gaussian motion model inspired by Gaussian processes; temporal Gaussian kernels; valid surface elements; track-based closed-form initialization; mesh from Gaussian field; multi-camera synchronized capture.
- **Key innovations:** **Blender-Moments** benchmark: nine animated scenes with ground-truth meshes every frame; MEMO mesh every frame; per-Gaussian motion; track init.
- **Comparison with prior methods:** vs dynamic Gaussian splatting; vs TSDF fusion; vs Poisson reconstruction; “most accurate geometry among state-of-the-art methods”; competitive novel-view synthesis + training time. (Abstract-level.)
- **Experimental results with numbers:** Benchmark **nine animated scenes**; ground-truth meshes every frame; plus two real-world datasets; no numeric scores in abstract. Not full-text verified.

---

## Industry / Top-Lab Coverage Note

The requested focus includes **Google DeepMind, OpenAI, Meta AI, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon, and top labs.** In this run, arXiv metadata did not reliably state affiliations. Therefore:

- No paper is included *solely* on inferred affiliation.
- If a paper mentions a company in its abstract (e.g., Taobao search, AuctionNet, Claude Opus 5.5, GLM-5, MiniMax-H3), that is recorded as **abstract-mentioned**, not as verified paper affiliation.
- Papers with project pages hosted under `nvlabs.github.io` are flagged as such; **not** counted as verified NVIDIA affiliation.
- A verified affiliation filter could not be satisfied for the listed industry labs because arXiv `arxiv:affiliation` was mostly absent and web search was unavailable. **Not claimed.**

---

## Coverage & Honesty

- **What was checked:** arXiv Export API metadata + abstracts for returned entries; venue strings in `arxiv:comment` / `arxiv:journal_ref`; arXiv IDs, titles, authors, submission dates, links; best-effort affiliations when `arxiv:affiliation` present.
- **What was not checked:** full PDFs; proceedings websites; OpenReview; ACM/IEEE/PMLR/AOJ/PVLDB proceedings beyond arXiv metadata; independent replication; numeric claims beyond abstract. No external `websearch`.
- **Not exhaustive:** Not every accepted paper at ICML 2026 / AAAI 2026 / NeurIPS 2025 / ICLR 2026 / KDD 2026 / CVPR 2026 / ACL 2026 / EMNLP 2025 / SIGIR 2026 / WWW 2026 / CIKM 2025 / RecSys 2025 is included. Proceedings not yet on arXiv or not tagged are omitted. Workshop/non-archival entries are flagged. Main-track vs workshop is noted where known.
- **arXiv API instability:** Repeated requests sometimes timed out; a subset is included where retrieval succeeded. Where abstract is not retrieved, marked **not available** rather than guessed.
- **Numeric results:** author-reported from abstracts; not re-run; no full-text verification. Claims like “state-of-the-art” are quoted as author claims.
- **Top-lab focus:** requested labs are prioritized in intent but **not verified** when affiliation is not stated. No affiliation fabrication.
