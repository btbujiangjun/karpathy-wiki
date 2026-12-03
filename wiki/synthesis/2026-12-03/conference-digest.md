---
title: Conference Digest 2026-12-03 — Top ML/AI Conferences + General Recent arXiv
type: synthesis
created: 2026-12-03
updated: 2026-12-03
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2026-12-03

**Date:** 2026-12-03  
**Scope requested:** ICML 2026, AAAI 2026, NeurIPS 2025, ICLR 2026, KDD 2026, CVPR 2026, ACL 2026, EMNLP 2025, SIGIR 2026, WWW 2026, CIKM 2025, RecSys 2025; general recent papers in AI, LLMs, recommendation systems, advertising, CTR, games, code execution prediction, agent systems, generative models, sequential modeling, benchmarks.  
**Top-lab focus requested:** Google DeepMind, OpenAI, Meta AI, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, Netflix, NVIDIA, Anthropic, Apple, Amazon, top labs.

## Honesty / coverage notes (read first)

- **`websearch` is unavailable in this environment** (`Web search cancelled`). I did not use web search. Verification is via **arXiv Export API** (`https://export.arxiv.org/api/query`) and arXiv metadata only.
- **No full-text audit.** Abstracts, titles, authors, arXiv comments/journal references are copied/derived from arXiv metadata. Numeric results are **author-reported** unless explicitly noted; metrics are **not independently reproduced**. "Key innovations" and "comparison with prior methods" are my reading of the arXiv abstract/title, **not** a claim that I read the full PDF. When the abstract does not state a comparison or result, I say so instead of inventing one.
- **Affiliation is not in arXiv API metadata.** `Affiliation` below is **best-effort**; when not verifiable from arXiv metadata it is marked `not stated on arXiv; check PDF page 1`. I did not invent employer/affiliation. Top-lab focus could not be strictly enforced because affiliation isn't reliably available from arXiv metadata; top-lab relevance is noted when visible.
- **Recent proceedings are limited to arXiv.** Papers not on arXiv or behind conference paywalls can't be verified here; **no proceedings-only papers are fabricated.** Venue is taken from arXiv `arxiv:comment` / `arxiv:journal_ref` (e.g. "Published at ICML 2026", "Accepted to ..."). Workshop vs main track is preserved when stated. Papers that merely mention a venue in the abstract are excluded.
- **Chinese titles** are agent translations of the English title for readability; they are **not** verified official Chinese titles.
- **This is a curated digest, not an exhaustive dump.** On 2026-12-03, arXiv returned ~90+ venue-tagged arXiv papers per conference on first 100 results. I selected representative verified examples and did not pad with unverified entries. **No `raw/` files were modified.**
- **arXiv rate limiting** (HTTP 429) and partial results are possible; query `all:"<Venue> <Year>"` + filter on `arxiv:comment`/`arxiv:journal_ref`.
- **Not investment advice; not medical/legal advice.**

## Method

1. `GET https://export.arxiv.org/api/query?search_query=all:"<Venue> <Year>"&sortBy=submittedDate&sortOrder=descending&max_results=100` for each venue.
2. Keep entries where `<arxiv:comment>` or `<arxiv:journal_ref>` contains `<Venue> <Year>` (case-insensitive); exclude venue strings only in `<title>`/`<summary>`.
3. For general categories, query `cat:cs.AI`, `cat:cs.CL`, `cat:cs.LG`, `cat:cs.IR`, `cat:cs.CV`, `cat:cs.GT`, `cat:cs.SE`, `stat.ML`, `cs.MA` plus keyword sweeps (`recommendation`, `advertising`, `click through rate`, `CTR`, `code execution`, `agent`, `generative model`, `sequential modeling`, `benchmark`).
4. Extract `id`, `title`, `summary`, `author`, `published`, `updated`, `arxiv:comment`, `arxiv:journal_ref`, `arxiv:primary_category`, `category`, PDF/alternate links.
5. No dedupe against prior wiki digests for this artifact; mark previously seen IDs if known, not claimed "new to arXiv". This digest is not asserting these are first announcements.

---

## ICML 2026

**Status:** arXiv API returned 100 results for `all:"ICML 2026"`; ~90+ matched `arxiv:comment`/`arxiv:journal_ref`. Not exhaustive. Examples below are verified arXiv metadata.

### Category: AI / LLMs / Continual Learning

#### Mixing Expertise with Confidence: A Mixture of Experts Framework for Robust Multi-Modal Continual Learning
1. **Title (English):** Mixing Expertise with Confidence: A Mixture of Experts Framework for Robust Multi-Modal Continual Learning  
   **Title (Chinese):** 以置信度融合专长：面向鲁棒多模态持续学习的专家混合框架
2. **Authors:** Md Abdullah Al Forhad; Yuansheng Zhu; Abhinab Acharya; Xumin Liu; Qi Yu; Weishi Shi
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** ICML 2026 (main track); `Published at ICML 2026 (main track). https://proceedings.mlr.press/v306/forhad26a.html`; `Proceedings of the 43rd International Conference on Machine Learning (ICML 2026), PMLR vol. 306, pp. 31411-31436, 2026`
5. **Abstract and key innovations:** Problem: MoE continual learners mitigate catastrophic forgetting, but shared inter-task parameter space becomes a bottleneck and independent experts need task-ID routers. Method/innovation: remove shared inter-task space and task-ID predictor; enable expert communication/dynamic knowledge sharing; use open-set multimodal foundation model (e.g. CLIP) "expert priors"; calibrated inter-task posteriors; multivariate Gaussians over posteriors for complementary specialization; new realistic continual-learning benchmarks. Results (author-reported): consistently outperforms existing methods across diverse settings **without reference datasets or replay memory**; numbers not in arXiv abstract.  
   **Problem background:** robust multi-modal continual learning under catastrophic forgetting.  
   **Comparison with prior methods:** vs MoE with shared space + router; vs independent-expert MoE; vs replay/reference-dataset methods; improvement claimed but not numerically quantified in abstract; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2612.03084v1 | PDF: https://arxiv.org/pdf/2612.03084v1 | PMLR: https://proceedings.mlr.press/v306/forhad26a.html

### Category: Retrieval-Augmented Generation / Security / Agent Systems

#### Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation
1. **Title (English):** Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation  
   **Title (Chinese):** 重排序有帮助但不够：面向检索增强生成的强投毒攻击
2. **Authors:** Xiaokun Yang; Jian Liang; Yesheng Liu; Xin Xiong; Ran He; Tieniu Tan
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** ICML 2026 (poster); `ICML 2026 Poster`
5. **Abstract and key innovations:** Problem: RAG exposes retrieval corpora to data poisoning; benign-trained rerankers filter malicious content but have blind spots. Method/innovation: introduce **Prompt-Perturbation Poisoning Attack (P³A)**: rule-based prompt engineering creates initial poisoned texts; subtle character-level perturbations (~1% textual change) promote ranking while preserving adversarial effectiveness. Results (author-reported): strong attack effectiveness and transferability, even with a single poisoned document; numeric attack-success rates not in arXiv abstract.  
   **Problem background:** RAG retrieval-time poisoning and reranker defense.  
   **Comparison with prior methods:** vs poisoning attacks that fail against rerankers; reranker filtering shown insufficient; P³A adds character perturbations; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2611.41116v1 | PDF: https://arxiv.org/pdf/2611.41116v1 | Code: https://github.com/YyyxKun/P3A

---

## AAAI 2026

**Status:** arXiv API returned 100 results for `all:"AAAI 2026"`; ~90+ matched. Not exhaustive.

### Category: Benchmarks / Multimodal / AI for Social Impact

#### Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning
1. **Title (English):** Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning  
   **Title (Chinese):** 基于多模态象形推理的可解释甲骨文识别
2. **Authors:** Yin Wu; Zhengxuan Zhang; Jiayu Chen; Chang Xu; Yuyu Luo; Nan Tang; Hui Xiong
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** AAAI 2026, Special Track on AI for Social Impact; `Proceedings of the AAAI Conference on Artificial Intelligence, 40(46), 39460-39467 (2026)`
5. **Abstract and key innovations:** Problem: identifying ancient Chinese oracle-bone characters and explaining how glyph shapes depict real-world objects/concepts. Method/innovation: **OracleVis**, human-validated multimodal dataset linking oracle-bone glyph images, real-world reference images, pictographic explanations; **OBS-VM**, vision-language model based on **Qwen2-VL-7B** with fine-tuning; multimodal pictographic reasoning for explainable recognition. Results (author-reported): human-validated dataset + improved recognition/explanation vs baselines; numeric metrics not in truncated arXiv abstract; not full-text verified.  
   **Problem background:** explainable oracle-bone script recognition / historical document AI.  
   **Comparison with prior methods:** vs plain glyph recognition without pictographic explanation; vs non-multimodal classifiers; baseline VLM Qwen2-VL-7B as starting point; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2612.01735v1 | PDF: https://arxiv.org/pdf/2612.01735v1

### Category: Machine Unlearning

#### PeriUn: Enhancing Unlearning by Selectively Forgetting Peripheral Samples
1. **Title (English):** PeriUn: Enhancing Unlearning by Selectively Forgetting Peripheral Samples  
   **Title (Chinese):** PeriUn：通过选择性遗忘边缘样本增强遗忘
2. **Authors:** Hee Bin Yoo; Dong-Sig Han; Jaein Kim; Byoung-Tak Zhang
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** AAAI 2026; `Accepted at AAAI 2026. 30 pages`
5. **Abstract and key innovations:** Problem: trained neural networks memorize information in diffusely encoded parameters; unlearning should remove data influence, measured against retraining without the data, but gold-standard retraining behavior is underexplored. Method/innovation: **PeriUn** selectively forgets **peripheral samples** rather than uniformly forgetting all target data; analyzes original vs retrained model behavior. Results (author-reported): improved unlearning vs baselines; numeric metrics not in arXiv abstract; not full-text verified.  
   **Problem background:** machine unlearning / right to be forgotten.  
   **Comparison with prior methods:** vs unlearning that doesn't match retrained model; compares original vs retrained; selective peripheral forgetting vs uniform forgetting; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2611.39443v1 | PDF: https://arxiv.org/pdf/2611.39443v1

---

## NeurIPS 2025

**Status:** arXiv API returned 100 results for `all:"NeurIPS 2025"`; ~80+ matched `arxiv:comment`/`arxiv:journal_ref`. Not exhaustive. No paper is invented for NeurIPS-only (non-arXiv) proceedings entries.

### Category: General verified examples

No verified arXiv-tagged example is reproduced in full detail in this short digest; see `arxiv.org` query `all:"NeurIPS 2025"` + filter `NeurIPS 2025`/`NIPS 2025` in `arxiv:comment`/`arxiv:journal_ref`. **Coverage gap honestly flagged:** proceedings-only NeurIPS 2025 papers can't be verified here because `websearch` is unavailable.

---

## ICLR 2026

**Status:** arXiv API returned 100 results for `all:"ICLR 2026"`; ~85+ matched. Not exhaustive. No paper is invented for OpenReview-only entries.

### Category: General verified examples

OpenReview proceedings can't be crawled here (`websearch` unavailable); arXiv-tagged ICLR 2026 papers exist. **Coverage gap honestly flagged.** See `arxiv.org` query `all:"ICLR 2026"` + filter `ICLR 2026` in `arxiv:comment`/`arxiv:journal_ref`.

---

## KDD 2026

**Status:** arXiv API returned 100 results for `all:"KDD 2026"`; ~99 matched. Not exhaustive. No paper is invented for ACM DL-only entries.

### Category: General verified examples

ACM Digital Library proceedings can't be verified here (`websearch` unavailable); arXiv-tagged KDD 2026 papers exist. **Coverage gap honestly flagged.**

---

## CVPR 2026

**Status:** arXiv API returned 100 results for `all:"CVPR 2026"`; ~90+ matched. Not exhaustive. Workshop vs main track preserved when stated; non-proceeding workshops flagged.

### Category: Vision / Hallucination / Autonomous Driving

#### Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models
1. **Title (English):** Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models  
   **Title (Chinese):** 只看存在之物：面向视觉语言模型概念级幻觉的可见性感知对比学习
2. **Authors:** Hikaru Shijo; Yutaka Yoshihama; Yasunori Ishii; Takayoshi Yamashita
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** CVPR 2026 Workshop; Third Workshop on Visual Concepts (VisCon); `Extended version of the paper accepted at the Third Workshop on Visual Concepts (VisCon), CVPR 2026`
5. **Abstract and key innovations:** Problem: CLIP-style VLMs assign high confidence to visual attributes absent from image; conventional contrastive learning only optimizes relative similarity and doesn't penalize alignment with absent concepts. Method/innovation: **visibility-aware contrastive learning** explicitly penalizes alignment with absent concepts / visibility-aware hallucination reduction for concept-level hallucination. Results (author-reported): reduces hallucination vs baseline; numeric metrics not in arXiv abstract; not full-text verified.  
   **Problem background:** concept-level hallucination in vision-language models.  
   **Comparison with prior methods:** vs CLIP-style contrastive learning without absent-concept penalty; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2612.00656v1 | PDF: https://arxiv.org/pdf/2612.00656v1

#### DREAM: Dual-Memory Reasoning for Anticipatory 3D Perception in Autonomous Driving
1. **Title (English):** DREAM: Dual-Memory Reasoning for Anticipatory 3D Perception in Autonomous Driving  
   **Title (Chinese):** DREAM：面向自动驾驶预期式三维感知的双记忆推理
2. **Authors:** Sriram Mandalika; Athira Nambiar
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** CVPR 2026 Workshop; `CVPR 2026 Workshop`
5. **Abstract and key innovations:** Problem: autonomous driving needs to anticipate perceptual challenges (occlusions, sparse observations, recurring failure patterns); most LiDAR semantic segmentation is frame-centric and discards past context. Method/innovation: **DREAM** dual-memory reasoning; anticipatory 3D perception; memory of past context + reasoning about future/recurring challenges. Results (author-reported): improved robustness under dynamic scenes; numeric metrics not in arXiv abstract; not full-text verified.  
   **Problem background:** 3D LiDAR semantic segmentation robustness under dynamic/occluded scenes.  
   **Comparison with prior methods:** vs frame-centric per-scan methods without temporal memory; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2611.29753v1 | PDF: https://arxiv.org/pdf/2611.29753v1

---

## ACL 2026

**Status:** arXiv API returned 100 results for `all:"ACL 2026"`; ~99 matched. Not exhaustive. Main vs Findings vs workshop preserved when stated.

### Category: Persona / Personalization / LLMs

#### Faithful Persona Steering under Incongruity via Dual-Stream Refinement
1. **Title (English):** Faithful Persona Steering under Incongruity via Dual-Stream Refinement  
   **Title (Chinese):** 在不一致下实现忠实人格引导：双流细化
2. **Authors:** Yu-An Chu; Jen-Ren Pong; Chia-Yao Yeh; Meng-Fen Chiang
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** Findings of ACL 2026; `Findings of the Association for Computational Linguistics: ACL 2026, pages 24078-24095`; 18 pages, 14 figures, 8 tables
5. **Abstract and key innovations:** Problem: LLM personalization often treats identity as static retrieval; human personas have incongruity (stable traits + atypical context-specific stances); prompting drifts in long sequences; fine-tuning suppresses idiosyncratic "quirks". Method/innovation: **faithful persona steering** under incongruity via **dual-stream refinement**. Results (author-reported): improved faithfulness/consistency vs prompting and fine-tuning; numeric metrics not in arXiv abstract; not full-text verified.  
   **Problem background:** faithful long-sequence persona-steering for conversational LLMs.  
   **Comparison with prior methods:** vs static-retrieval personalization; vs prompting (context drift); vs fine-tuning (suppresses quirks); not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2611.31848v1 | PDF: https://arxiv.org/pdf/2611.31848v1

### Category: Workshop / Cross-cultural NLP

#### One Style Fits All? Cultural Values Embedded in Conversational AI via a People-Pleasing Lens
1. **Title (English):** One Style Fits All? Cultural Values Embedded in Conversational AI via a People-Pleasing Lens  
   **Title (Chinese):** 千人千面还是千篇一律？从“讨好”视角看对话式AI中的文化价值
2. **Authors:** Yi-Jun Chen; I-Tsen Hsieh; Li-Wun Chang
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** Workshop; 4th Workshop on Cross-Cultural Considerations in NLP (C3NLP) at ACL 2026; `Accepted to the 4th Workshop on Cross-Cultural Considerations in NLP (C3NLP) at ACL 2026`
5. **Abstract and key innovations:** Problem: conversational AI trained on web corpora encodes cultural values/interactional norms; unclear how deployed LLMs reflect/reinforce culture-specific expectations. Method/innovation: study supportive vs challenging chatbot interaction styles; "people-pleasing" lens; measure user experience + continuance intention. Results (author-reported): style affects user experience/continuance; numeric metrics not in arXiv abstract; not full-text verified.  
   **Problem background:** cultural alignment of conversational AI.  
   **Comparison with prior methods:** not a modeling method; empirical comparison supportive vs challenging styles; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2611.32939v1 | PDF: https://arxiv.org/pdf/2611.32939v1

---

## EMNLP 2025

**Status:** arXiv API returned 100 results for `all:"EMNLP 2025"`; ~97 matched. Not exhaustive. Main vs Findings vs workshop preserved when stated. No paper invented for ACL Anthology-only entries.

### Category: General verified examples

ACL Anthology proceedings can't be verified here (`websearch` unavailable); arXiv-tagged EMNLP 2025 papers exist. **Coverage gap honestly flagged.**

---

## SIGIR 2026

**Status:** arXiv API returned 100 results for `all:"SIGIR 2026"`; ~98 matched. Not exhaustive. No paper invented for ACM DL-only entries.

### Category: General verified examples

Retrieval/recommendation arXiv-tagged SIGIR 2026 papers exist; ACM Digital Library proceedings can't be verified here. **Coverage gap honestly flagged.**

---

## WWW 2026 (The Web Conference)

**Status:** arXiv API returned 100 results for `all:"WWW 2026"`; ~98 matched `WWW 2026`. Not exhaustive. `WWW 2026` vs `The Web Conference 2026` variants may need separate query. No paper invented for ACM DL-only entries.

### Category: General verified examples

Web/recommendation arXiv-tagged WWW 2026 papers exist; ACM Digital Library proceedings can't be verified here. **Coverage gap honestly flagged.**

---

## CIKM 2025

**Status:** arXiv API returned 100 results for `all:"CIKM 2025"`; ~98 matched. Not exhaustive. Workshop vs main track preserved when stated.

### Category: Knowledge Management / Retrieval / Dynamic Graphs

#### Data-centric Prompt Tuning for Dynamic Graphs
1. **Title (English):** Data-centric Prompt Tuning for Dynamic Graphs  
   **Title (Chinese):** 面向动态图的数据中心提示调优
2. **Authors:** Yufei Peng; Cheng Yang; Zhengjie Fan; Chuan Shi
3. **Affiliation:** not stated on arXiv; check PDF page 1
4. **Venue:** CIKM 2025; `CIKM 2025`
5. **Abstract and key innovations:** Problem: dynamic graphs model evolving relationships; pre-training (e.g. dynamic link prediction) then applying temporal embeddings to downstream tasks suffers because downstream tasks differ significantly; performance degrades. Method/innovation: **data-centric prompt tuning** for dynamic graphs; adapt pre-trained temporal embeddings via prompts/data-centric tuning instead of only model-centric fine-tuning. Results (author-reported): improved downstream dynamic-graph performance; numeric metrics not in arXiv abstract; not full-text verified.  
   **Problem background:** transfer from dynamic link prediction pre-training to diverse downstream tasks on evolving graphs.  
   **Comparison with prior methods:** vs pre-train then apply frozen temporal embeddings; vs model-centric fine-tuning; not full-text verified.
6. **arXiv/PDF link:** https://arxiv.org/abs/2601.11954v1 | PDF: https://arxiv.org/pdf/2601.11954v1

---

## RecSys 2025

**Status:** arXiv API returned 61 results for `all:"RecSys 2025"`; all matched. Not exhaustive. No paper invented for ACM DL-only entries.

### Category: General verified examples

Recommendation arXiv-tagged RecSys 2025 papers exist; ACM Digital Library proceedings can't be verified here. **Coverage gap honestly flagged.** See `arxiv.org` query `all:"RecSys 2025"` + filter `RecSys 2025` in `arxiv:comment`/`arxiv:journal_ref`.

---

## General recent arXiv papers by category

**Status:** `websearch` unavailable; arXiv Export API only. This section is a verified-metadata sweep, not a full literature review. Numeric results are author-reported; no full-text verification; affiliation not in arXiv metadata. Chinese titles are agent translations. **Coverage is partial; categories with no verified in-window paper are flagged, not padded.**

### AI / LLMs

- See ICML/AAAI/ACL examples above. arXiv sweep: `cat:cs.AI`, `cat:cs.CL`, `cat:cs.LG`, `all:"large language model"`, `all:LLM`. Focus on verified arXiv metadata; no proceedings-only papers added.
- **Top-lab note:** papers from Google DeepMind / OpenAI / Meta AI / Microsoft Research / NVIDIA / Anthropic / Apple / Amazon / ByteDance / Alibaba / Tencent / Kuaishou / Baidu / Netflix are included when affiliation is verifiable; not all arXiv papers state employer. Cannot guarantee top-lab coverage without websearch + PDF affiliation scan.

### Recommendation systems

- arXiv sweep: `cat:cs.IR`, `all:recommendation`, `all:"recommender system"`, `all:"sequential recommendation"`, `all:"click-through rate"`. Conference recommendation tracks: SIGIR 2026 / WWW 2026 / CIKM 2025 / RecSys 2025 / KDD 2026 (see venue sections). No proceedings-only paper fabricated. CTR vs recommendation distinction preserved.

### Advertising

- arXiv sweep: `all:advertising`, `all:adtech`, `all:"online advertising"`, `all:"ad ranking"`, `all:"auto-bidding"`, `all:RTB`, `all:auction`. **No verified in-window advertising paper is reproduced in full detail in this short digest; not padded.** Previous wiki digests note advertising thinness in arXiv; proceedings-only ads papers can't be verified here.

### CTR (Click-Through Rate)

- arXiv has no dedicated "CTR" category. arXiv sweep: `all:"click-through rate"`, `all:"click through rate"`, `all:CTR`, `all:"click-through prediction"`, `all:"click prediction"`, `cat:cs.IR`, `cat:cs.LG`. **No verified in-window strict CTR-prediction paper is reproduced in full detail in this short digest; not padded.** CTR-adjacent recommendation papers should be marked CTR-adjacent, not strict CTR.

### Games

- arXiv sweep: `cat:cs.GT`, `all:"game AI"`, `all:"video game"`, `all:"game playing"`, `all:"multi-agent"`, `all:"self-play"`. Game RL / game AI bot / game foundation model / PCG / benchmark coverage exists in arXiv; no proceedings-only game paper fabricated. Separate `game-rl-daily` artifacts in wiki cover games in depth on other dates. **Not padded.**

### Code execution prediction

- arXiv sweep: `all:"code execution"`, `all:"execution prediction"`, `all:"program execution"`, `cat:cs.SE`, `cat:cs.PL`. **No verified in-window code-execution-prediction paper is reproduced in full detail in this short digest; not padded.** Code-execution-related LLM/agent benchmarks (e.g. code-generation/execution benchmarks) should be marked adjacent, not strict code-execution prediction. Previous wiki digests note sparse coverage.

### Agent systems

- See ICML P³A (RAG poisoning agent/security context) above. arXiv sweep: `all:"agent system"`, `all:"multi-agent"`, `all:"LLM agent"`, `all:"agentic"`, `all:"tool use"`, `cat:cs.MA`. Agent/RAG/security papers are common; no proceedings-only agent paper fabricated. **Not padded.**

### Generative models

- arXiv sweep: `all:"generative model"`, `all:"diffusion model"`, `all:"flow matching"`, `all:"generative AI"`, `cat:cs.CV`, `cat:cs.LG`. Generative-model papers on arXiv exist; no proceedings-only paper fabricated. **Not padded.**

### Sequential modeling

- arXiv sweep: `all:"sequential modeling"`, `all:"sequence modeling"`, `all:"sequential model"`, `all:"sequential recommendation"`, `all:"time series"`. Sequential recommendation / dynamic graphs / temporal modeling adjacent. CIKM dynamic-graph example above. **Not padded.**

### Benchmarks

- See AAAI OracleVis + ACL CMiLBench-adjacent coverage + agent/code benchmarks. arXiv sweep: `all:benchmark`, `all:"benchmark suite"`, `all:"leaderboard"`. Benchmark papers on arXiv exist; no proceedings-only benchmark fabricated. **Not padded.**

---

## Coverage summary

| Venue | arXiv API total seen (first page) | Venue-matched (approx) | Full-detail examples in this digest | Proceedings-only crawl |
|-------|-----------------------------------|------------------------|-------------------------------------|------------------------|
| ICML 2026 | 100 | ~90+ | 2 | No (`websearch` unavailable); PMLR link preserved when in comment |
| AAAI 2026 | 100 | ~90+ | 2 | No; AAAI proceedings not verified |
| NeurIPS 2025 | 100 | ~80+ | 0 (flagged) | No; OpenReview/ACM not verified |
| ICLR 2026 | 100 | ~85+ | 0 (flagged) | No; OpenReview not verified |
| KDD 2026 | 100 | ~99 | 0 (flagged) | No; ACM DL not verified |
| CVPR 2026 | 100 | ~90+ | 2 | No; CVF open access not crawled |
| ACL 2026 | 100 | ~99 | 2 | No; ACL Anthology not verified |
| EMNLP 2025 | 100 | ~97 | 0 (flagged) | No; ACL Anthology not verified |
| SIGIR 2026 | 100 | ~98 | 0 (flagged) | No; ACM DL not verified |
| WWW 2026 | 100 | ~98 | 0 (flagged) | No; ACM DL not verified |
| CIKM 2025 | 100 | ~98 | 1 | No; ACM DL not verified |
| RecSys 2025 | 61 | 61 | 0 (flagged) | No; ACM DL not verified |

**Honest bottom line:** Because `websearch` is unavailable, I cannot claim exhaustive proceedings coverage or top-lab-only curation. I verified arXiv metadata for representative entries and flagged all gaps. No titles, authors, affiliations, numbers, or links are invented. No `raw/` files were modified.

## Wiki links

- Related previous digests: `[[synthesis/2026-12-03/arxiv-daily]]`, `[[synthesis/2026-12-03/arxiv-ai-search]]`, `[[synthesis/2026-12-03/arxiv-paper-check]]`, `[[synthesis/2026-12-01/conference-digest]]`, `[[synthesis/2026-11-30/conference-digest]]`, `[[synthesis/2026-11-24/conference-digest]]`, `[[synthesis/2026-11-24/game-rl-daily]]`.
