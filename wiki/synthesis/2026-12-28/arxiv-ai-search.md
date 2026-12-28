---
title: arXiv AI/LLM/RecSys/Search/Games Recent Papers (2026-12-28)
type: synthesis
created: 2026-12-28
updated: 2026-12-28
sources: []
tags: [arxiv, llm, recommendation, sequential-modeling, search-ranking, ctr-ranking, advertising-search, generative-recommendation, games, multi-agent, diffusion]
---

# arXiv Recent Papers: AI / LLM / Recommendation / Advertising / Sequential Modeling / CTR / Games

**Date:** 2026-12-28 (scan based on arXiv recent listings and arXiv abs pages; papers below were submitted 2026-12-22 to 2026-12-24)  
**Scope:** Curated recent arXiv papers across LLMs, generative recommendation, sequential modeling, search/ranking (CTR/relevance-adjacent), advertising/search systems, and game/agent AI.  
**Note on affiliations:** arXiv metadata does not consistently expose structured institution/company fields. Affiliations below are marked from paper context when explicitly indicated (e.g., product/team name in title/abstract) and otherwise noted as "Not listed on arXiv abs page".

## Quick Index

| Area | Paper | arXiv |
|---|---|---|
| Generative recommendation / semantic IDs | Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation | [2612.41137](https://arxiv.org/abs/2612.41137) |
| Search ranking / LLM ranker (industry) | The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search | [2612.40698](https://arxiv.org/abs/2612.40698) |
| Generative recommendation / generalization | Generalizable Generative Recommendation with Relationship-Aware Code Indices | [2612.40566](https://arxiv.org/abs/2612.40566) |
| Sequential recommendation / augmentation | SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback | [2612.40880](https://arxiv.org/abs/2612.40880) |
| Sequential recommendation / flow matching | Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation | [2612.37739](https://arxiv.org/abs/2612.37739) |
| Generative recommendation / SID quantization | Scale-aware Identifiers for Generative Recommendation | [2612.36146](https://arxiv.org/abs/2612.36146) |
| Search relevance / LLM judge | RevLLM: Training LLMs as Judges for Web-Scale Search Relevance | [2612.37843](https://arxiv.org/abs/2612.37843) |
| LLM reranking / reasoning | Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1 | [2612.36112](https://arxiv.org/abs/2612.36112) |
| LLMs / algorithmic reasoning | Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning | [2612.41432](https://arxiv.org/abs/2612.41432) |
| LLMs / diffusion language models | CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps | [2612.41338](https://arxiv.org/abs/2612.41338) |
| Multi-agent RL / diffusion policies | Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning | [2612.40912](https://arxiv.org/abs/2612.40912) |
| Games / multimodal agents | PlayForge: Test-Time Training of Multimodal Agents for End-to-End Game Creation | [2612.40781](https://arxiv.org/abs/2612.40781) |

---

## 1. Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation

- **arXiv:** [2612.41137](https://arxiv.org/abs/2612.41137) (submitted 2026-12-24, v1)
- **Authors:** Fengshi Zhang, Cong Xu, Xiyan Ding, Wei Zhang
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Information Retrieval (cs.IR); Artificial Intelligence (cs.AI)

### Abstract
Semantic IDs (SIDs) allow generative recommenders to share information across items. With only a few tokens per item, each token should capture information that the others miss. Residual quantization can assign multiple tokens to similar attributes, while separate codebooks at successive levels limit token reuse across positions. We propose LARS-NTB, a framework that separates token selection from token ordering. Our tokenizer, LARS, represents each item embedding as a sparse linear combination of vectors from a shared codebook. It jointly estimates their coefficients using the Lasso, which tends to select one of several highly correlated vectors. This can leave room for complementary attributes. (Abstract as shown on arXiv abs page; see link for full text.)

### Key Innovations
- **LARS sparse tokenizer:** Represents each item embedding as a sparse linear combination from a *shared* codebook (instead of level-specific residual codebooks), with Lasso-based joint coefficient estimation to reduce redundant/correlated token selection.
- **Selection-order decoupling:** Separates *which* semantic tokens are selected from *how* they are ordered, addressing a limitation of residual-quantization-style SID construction.
- **Near-Tie Branch Balancing (NTB):** Introduces balancing to distribute prefix/load more evenly when token ordering choices are near-ties, improving downstream autoregressive/parallel generative recommendation usability.
- **Relevance to RecSys:** Targets a core generative-recommendation bottleneck (SID quality/reuse) that affects both autoregressive and parallel generation paradigms.

---

## 2. The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search

- **arXiv:** [2612.40698](https://arxiv.org/abs/2612.40698) (submitted 2026-12-24, v1)
- **Authors:** Ganglin Bao, Dezhi Ye, Jiahao Cao, Aiting Liu, Chao Deng, Jie Liu, Haijin Liang, Haibo Shi, Jin Ma
- **Institution/Company:** Tencent Yuanbao Search (indicated by paper title/system context; structured affiliations not listed on arXiv abs page)
- **Categories:** Information Retrieval (cs.IR)

### Abstract
Tencent Yuanbao Search serves general queries alongside specialist requests in finance, medicine, and law. Adapting a shared search ranker to one vertical can hurt ranking quality on general queries. We introduce the Scalpel Edit, a post-training method that updates selected weights of an LLM ranker without changing how it scores documents at inference. We specify which score gaps to change and which to preserve. A regularized least-squares fit targets margins derived from satisfaction grades on vertical queries while penalizing changes to relative scores on separate reference queries. We evaluated the method on two checkpoints from Tencent Yuanbao Search.

### Key Innovations
- **Targeted post-training weight edit:** Updates only selected weights of an LLM ranker (no inference-time scoring-path change), aiming for surgical vertical adaptation.
- **Margin-preserving objective:** Formulates editing as regularized least-squares over desired score-gap changes on vertical data while penalizing relative-score drift on reference/general queries.
- **Production-motivated constraint handling:** Directly addresses the practical search-engine tension between vertical specialization (finance/medicine/law) and general-query quality.
- **Industry relevance (search/ads-adjacent ranking):** Demonstrates a lightweight alternative to full fine-tuning for deployed LLM rankers; useful where CTR/relevance quality must be preserved globally.

---

## 3. Generalizable Generative Recommendation with Relationship-Aware Code Indices

- **arXiv:** [2612.40566](https://arxiv.org/abs/2612.40566) (submitted 2026-12-24, v1)
- **Authors:** Jujia Zhao, Xinyu Lin, Suzan Verberne, Zhaochun Ren
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Information Retrieval (cs.IR)
- **Comments:** 11 pages, 5 figures, 6 tables

### Abstract
Generative recommendation casts item retrieval as sequence generation, often representing each item as a semantic identifier (SID) composed of discrete codes from learned codebooks. Within each codebook, proximity between code embeddings provides a basis for identifying related codes. However, standard supervision and decoding overlook these local relationships, limiting information sharing across related codes. In this paper, we propose GenGR, a framework that constructs relationship-aware code indices and incorporates their local neighborhoods into supervision and decoding for improved generalization.

### Key Innovations
- **Geometry-guided reindexing:** Builds relationship-aware code indices by ordering codes using codebook geometry, so nearby codes reflect semantic proximity.
- **Neighborhood-aware supervision:** Extends training supervision beyond exact code targets to local index neighborhoods, improving information sharing among related codes.
- **Adaptive neighborhood decoding:** Incorporates neighborhood structure at decoding time to improve generalization, especially for unseen transitions among items observed during training.
- **Generalization focus:** Explicitly targets a common generative-rec failure mode where discrete SID tokenization loses local semantic continuity.

---

## 4. SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback

- **arXiv:** [2612.40880](https://arxiv.org/abs/2612.40880) (submitted 2026-12-24, v1)
- **Authors:** Zixuan Li, Yunshan Ma, Lizi Liao, Tat-Seng Chua
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Information Retrieval (cs.IR)

### Abstract
User behavior sequences, typically logged in chronological order, are fundamental to many e-commerce tasks such as sequential recommendation and purchase intention prediction. However, these sequences are often short, which poses challenges for sequence modeling methods that rely on longer input data to perform well. To address this, recent works have explored augmenting short sequences with pseudo interactions in reverse order. While these approaches show promise, they often overlook guidance from the final task signal, leaving the connection between augmented data and downstream performance ambiguous. In this paper, we propose SARAF: Sequence Augmentation with Reasoning and AI Feedback.

### Key Innovations
- **Review-guided augmentation:** Uses rich textual review context to augment sparse/short user behavior sequences rather than relying only on ID-level pseudo interactions.
- **Reasoning-aware instruction tuning:** Trains the LLM augmenter to produce structured intermediate reasoning, improving coherence and interpretability of synthetic sequence items.
- **AI feedback tied to downstream task:** Connects augmentation quality to task signal (addressing the weak linkage in prior reverse-augmentation methods).
- **Sequential modeling utility:** Model-agnostic augmentation for sequential recommendation / purchase-intent prediction; evaluated on Amazon Beauty, Amazon Toys, and Yelp.

---

## 5. Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation

- **arXiv:** [2612.37739](https://arxiv.org/abs/2612.37739) (submitted 2026-12-22, v1)
- **Authors:** Chengkai Liu, Jianling Wang, Kai Yin, Lingfeng Shi, James Caverlee
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Information Retrieval (cs.IR)

### Abstract
Generative models have shown strong promise in sequential recommendation by casting next-item prediction as transporting a probability distribution toward the target item, offering richer expressiveness than discriminative recommenders. However, most existing generative recommenders share two limitations. First, they start generation from random noise, discarding the rich context in the user's history. Second, they model diverse user behaviors with a single generative flow, entangling two conflicting preference dynamics: stable long-term preferences and volatile short-term interests. We propose PMFlow, a Personalized Multi-Flow matching framework for sequential recommendation that addresses both issues.

### Key Innovations
- **Personalized flow initialization:** Starts generation from user-history-conditioned context instead of random noise, preserving personalization signal.
- **Dual preference dynamics:** Separates stable long-term preferences and volatile short-term interests into multiple flows rather than one entangled generative process.
- **Flow matching for sequential rec:** Applies flow-matching generative modeling to next-item prediction with explicit modeling of heterogeneous temporal dynamics.
- **Empirical gains:** Reported consistent improvements over discriminative, diffusion-based, and flow-based baselines on four sequential-recommendation benchmarks.

---

## 6. Scale-aware Identifiers for Generative Recommendation

- **arXiv:** [2612.36146](https://arxiv.org/abs/2612.36146) (submitted 2026-12-22, v1)
- **Authors:** Peiyao Xiao, Juan Zha, Zheng Li, Huiyuan Chen, Chaosheng Dong, Xiaoyu Lu, Kaiyi Ji, Haiyang Zhang
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Information Retrieval (cs.IR)

### Abstract
Generative recommendation predicts the next item by autoregressively generating its semantic identifier (SID), making SID construction critical to recommendation performance. Existing hierarchical SID methods commonly use residual quantization (RQ), where each level selects a codeword and directly subtracts it from the residual. This update ignores the projection magnitude along the selected codeword and can produce non-orthogonal, non-minimum-norm residuals, leading to redundant decomposition across levels. Therefore, we propose Scale-aware Residual Quantization (SRQ), which computes projection magnitudes and subtracts the selected codeword with its corresponding scale, yielding an orthogonal residual decomposition.

### Key Innovations
- **Scale-aware Residual Quantization (SRQ):** Fixes a geometric flaw in standard RQ by subtracting the *scaled* projection of the selected codeword, producing orthogonal/minimum-norm residuals.
- **Less redundant SID hierarchies:** Reduces cross-level redundancy caused by non-orthogonal residual updates in hierarchical semantic ID construction.
- **SIGER framework:** Packages SRQ into a scale-aware SID framework for generative recommendation and studies it across multiple paradigms.
- **Practical impact:** Improves the representation foundation used by autoregressive generative recommenders (item ID tokenization quality).

---

## 7. RevLLM: Training LLMs as Judges for Web-Scale Search Relevance

- **arXiv:** [2612.37843](https://arxiv.org/abs/2612.37843) (submitted 2026-12-22, v1)
- **Authors:** Zhaoqiong Huang, Shenyang Huang, Xiaodi Sun, Izzie Lau, Arpita Das, Thomas Reeves, Michelle Chang, Dongrong Xu, Xiaolong Huang, Siyue Huang, Zhaotai Pan, Shijie Zhou, Ming Li, Anbang Hu, Ethan C. Chau, Jingwen Lu
- **Institution/Company:** Not listed on arXiv abs page (web-scale search production context implied)
- **Categories:** Information Retrieval (cs.IR)

### Abstract
Accurately estimating query-document relevance is fundamental to delivering high-quality search experiences. In this work, we systematically investigate how to build reliable LLM-based relevance judges for web-scale search, addressing key industrial challenges such as noisy supervision, heterogeneous content, uneven data coverage, stringent inference latency requirements, and the high cost of human annotation. We introduce RevLLM, an LLM-based relevance judge trained via a two-stage curriculum learning process that progresses from large-scale LLM-generated supervision to challenging human-annotated samples guided by established relevance judgment guidelines.

### Key Innovations
- **Two-stage curriculum for relevance judging:** Combines scalable LLM-generated supervision with high-fidelity human-labeled difficult cases aligned to relevance guidelines.
- **CoT training, single-token inference:** Uses chain-of-thought-augmented training for richer reasoning while keeping inference efficient (single-token/style efficient prediction) for latency-sensitive search systems.
- **Web-scale operational focus:** Explicitly tackles noisy labels, heterogeneous content, coverage imbalance, annotation cost, and production latency constraints.
- **Search/ads relevance relevance:** Directly applicable to ranking evaluation and data generation for CTR/relevance pipelines in large search systems.

---

## 8. Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1

- **arXiv:** [2612.36112](https://arxiv.org/abs/2612.36112) (submitted 2026-12-22, v1)
- **Authors:** Anpu Li, Wenlan Wei, Wenhe Li
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Information Retrieval (cs.IR)
- **Comments:** 15 pages. Submitted version of a paper accepted at ECIR 2027 (reproducibility track)

### Abstract
Rank-R1 trains Setwise LLM rerankers with Group Relative Policy Optimization (GRPO) so that they reason before selecting the most relevant document. Its authors report that GRPO training matches supervised fine-tuning (SFT) in-domain with a fraction of the training data, and that it generalises better to reasoning-intensive retrieval, with a 14B model surpassing a GPT-4-based listwise reranker on BRIGHT. We replicate these experiments with the released code and checkpoints on a single 24 GB consumer GPU, examine sources of variation that the original study does not report (document order inside comparisons, code revisions, inference-server defaults, first-stage settings), and test whether the conclusions carry over to two benchmarks released after the original work: TEMPO (temporal reasoning) and RECOR (conversational reasoning).

### Key Innovations
- **Independent reproducibility audit:** Replicates Rank-R1's GRPO-vs-SFT claims with released code/checkpoints on constrained hardware (single 24 GB consumer GPU).
- **Hidden-variance analysis:** Surfaces evaluation fragility sources often omitted from LLM-reranker papers (document order, code revisions, inference-server defaults, first-stage retrieval settings).
- **Generalization stress test:** Extends evaluation to newer post-release benchmarks (TEMPO, RECOR) to test whether reasoning-RL gains transfer beyond original settings.
- **Practical takeaway for ranking systems:** Useful caution for teams adopting RL-trained LLM rerankers in search/CTR pipelines where reproducibility and robustness matter.

---

## 9. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

- **arXiv:** [2612.41432](https://arxiv.org/abs/2612.41432) (submitted 2026-12-24, v1)
- **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI); Computation and Language (cs.CL)
- **Comments:** 29 pages

### Abstract
Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze.

### Key Innovations
- **Looped weight-space programming:** Uses an LLM to *write transformer weights* for one algorithmic step, then executes via looped transformer rollout (LLM as programmer, not runtime executor).
- **Extreme length generalization:** Deterministic repeated-step construction generalizes from checked sizes to massively larger instances (reported up to 100,000 x 100,000 maze).
- **Strong train-vs-write contrast:** Same/similar architecture fails under gradient-descent training but succeeds when weights are LLM-written, highlighting a different capability axis than in-context execution.
- **Cost/coverage claim:** Reported 100% on 8+ benchmarks for $1-$37 in tokens each (per abstract), suggesting a cheap route for algorithmic reasoning modules.

---

## 10. CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps

- **arXiv:** [2612.41338](https://arxiv.org/abs/2612.41338) (submitted 2026-12-24, v1)
- **Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI)

### Abstract
Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the same pretrained models with far fewer function evaluations (NFEs). By extrapolating changes in the model's predictions, CDLM-Solver strengthens feedback between positions. In a simple two-token model, we show how this feedback exploits learned dependencies.

### Key Innovations
- **Training-free sampler for CDLMs:** Improves generation quality from existing pretrained continuous diffusion language models without retraining.
- **Inter-position feedback via extrapolation:** Extrapolates prediction changes to strengthen cross-token dependency feedback during denoising, reducing incompatible token combinations.
- **Few-step parallel generation:** Targets very low NFE regimes (headline claim: 1,000 tokens in 16 steps), making diffusion LMs more practical for fast generation.
- **Diagnostic insight:** Identifies a failure mode where accurate ODE integration still yields globally inconsistent outputs when token dependencies are under-modeled.

---

## 11. Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning

- **arXiv:** [2612.40912](https://arxiv.org/abs/2612.40912) (submitted 2026-12-24, v1)
- **Authors:** Antao Xiang, Hohei Chan, Jiexin Wang, Ningning Ding, Huiping Zhuang, Deheng Ye, Mengchen Zhao
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Artificial Intelligence (cs.AI)
- **Comments:** 9 figures, 4 tables. Accepted at ICLR 2027

### Abstract
Diffusion policies are promising for cooperative multi-agent reinforcement learning (MARL) because they can represent multimodal joint action distributions. However, existing methods supervise only the final executed action, leaving intermediate denoising steps unguided. This causes poor coordination when agents execute their denoising processes independently. We propose DiMAC, a novel diffusion-based offline MARL framework that injects centralized coordination supervision directly into the denoising process. The core component is a Denoising Process Critic (DPC) that evaluates intermediate denoising states according to their expected contribution to the eventual coordinated joint action. DiMAC further employs coalition value decomposition to translate centralized process values into decentralized agent-wise and pairwise guidance signals, along with reliability weighting to emphasize more informative guidance.

### Key Innovations
- **Denoising Process Critic (DPC):** Scores intermediate denoising states (not just final actions) by expected contribution to coordinated joint outcomes.
- **Centralized training signal for decentralized denoising:** Injects coordination supervision during training while preserving decentralized execution.
- **Coalition value decomposition + reliability weighting:** Converts centralized process values into agent-wise/pairwise guidance and downweights unreliable signals.
- **Stability for diffusion MARL:** Addresses a concrete coordination failure mode in diffusion-policy MARL where independent denoising trajectories diverge.

---

## 12. PlayForge: Test-Time Training of Multimodal Agents for End-to-End Game Creation

- **arXiv:** [2612.40781](https://arxiv.org/abs/2612.40781) (submitted 2026-12-22, v1)
- **Authors:** Zheng Zhang, Qi Chai, Yibo Gu, Yezhang Huang, Lu Yang, Zixun Sun, Hao Wang
- **Institution/Company:** Not listed on arXiv abs page
- **Categories:** Artificial Intelligence (cs.AI)

### Abstract
Large language model (LLM) agents have shown strong potential in automated game creation. However, existing methods mostly rely on prompt-driven multi-agent pipelines with frozen visual perception and fixed review orders, or static policies trained only before deployment. On an unseen game, even frontier coding loops struggle to locate brief visual bugs in long playtest videos without burning massive token budgets, and often break working features during blind multi-round repair. To overcome these limitations, we present PlayForge, an online test-time training framework for end-to-end game creation across 2D and 3D environments. Starting from a play-guided initial build, PlayRoute performs online routing/training to improve repair decisions.

### Key Innovations
- **Test-time training for game-building agents:** Adapts the agent online on the target game instead of relying only on static pre-deployment policies.
- **Play-guided build + repair loop:** Uses playtest feedback to guide initial construction and subsequent debugging/repair.
- **PlayRoute online routing:** Learns/routes repair decisions to reduce blind multi-round edits that break working features and to better locate brief visual bugs in long playtest videos.
- **End-to-end 2D/3D game creation:** Targets full game creation pipeline (not just code snippets), combining multimodal perception and coding-agent iteration.

---

## Cross-Cutting Observations

- **Generative recommendation is converging on ID/tokenizer design:** Three papers (LARS-NTB, GenGR, SRQ/SIGER) focus on improving semantic ID construction/usage, indicating SID quality is a central lever for generative RecSys.
- **Search/ranking is moving toward controllable LLM adaptation:** Tencent's Scalpel Edit (ranker weight editing) and RevLLM (relevance judge training) reflect production constraints: preserve global quality, control latency/cost, and adapt safely.
- **Sequential modeling uses richer signals:** SARAF injects review text + reasoning feedback; PMFlow separates long/short preference dynamics with flow matching.
- **LLM systems papers emphasize reliability/efficiency:** CDLM-Solver pushes few-step generation; Rank-R1 reproducibility study highlights evaluation fragility; looped weight-space programming explores an alternative execution paradigm.
- **Agents/games need feedback-aware adaptation:** PlayForge (test-time training) and DiMAC (intermediate denoising supervision) both improve performance by adding supervision/adaptation inside the process, not only at final outputs.

## Source / Method

- Scanned arXiv recent pages: `cs.IR`, `cs.LG`, `cs.AI` (recent lists).
- Retrieved metadata/abstracts from arXiv abs pages for selected papers.
- Temporary download/cache files were stored only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/` and deleted after extraction.
## §1 LLMs, Reasoning & Post-Training

### 1.1 Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

**Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan  
**Institution:** Mohamed bin Zayed University of Artificial Intelligence (MBZUAI) (affiliation line on p.1) | p.1 lines: Equal contribution 1Mohamed bin Zayed University of Arti-  
**arXiv:** [2612.41432](https://arxiv.org/abs/2612.41432) · cs.LG, cs.AI, cs.CL · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41432.pdf)
**Comment:** 29 pages

> Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. The same recipe carries to eight more benchmarks, where the written transformers reach 100% for only 1 to 37 US dollars in tokens each. We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods. Code and weights are available at https://github.com/mbzuai-oryx/LoopedWSP.

**Key innovations**
- Frames long algorithmic reasoning as "weight-space programming": an LLM emits weights for a small looped transformer ("program") executed for many steps.
- Adds step embeddings and explicit loop state to make iterative computation writable in weight space; compares against random search, direct-answer LLM baselines, and SGD-trained small transformers (author-reported).
- Targets the gap where direct LLM answers fail on long algorithmic traces but full training is expensive.

### 1.2 CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps

**Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu  
**Institution:** 2School of Mathematical Sciences, Peking University; 4SAGA Lab, The Chinese University of Hong Kong, Shenzhen; 5Department of Statistics and Data Science, Tsinghua University  
**arXiv:** [2612.41338](https://arxiv.org/abs/2612.41338) · cs.LG, cs.AI · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41338.pdf)

> Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the same pretrained models with far fewer function evaluations (NFEs). By extrapolating changes in the model's predictions, CDLM-Solver strengthens feedback between positions. In a simple two-token model, we show how this feedback exploits learned dependencies. When the model is still undecided, feedback can strengthen a preference for a compatible pair while weakening one for a mismatched pair. By measuring how strongly positions influence one another, we identify a narrow range of noise levels in which to concentrate network evaluations for few-step generation. On LangFlow-OpenWebText, CDLM-Solver generates 1024-token passages in just 16 NFEs, running 45 times faster than 1024-step native sampling while more than halving generative perplexity at higher within-sample entropy. Blind LLM evaluations also favor CDLM-Solver over native sampling on both OpenWebText and LM1B. CDLM-Solver further transfers to FLM and two additional in-house CDLMs.

**Key innovations**
- Continuous diffusion language model solver (CDLM-Solver) that refines many tokens in parallel, reporting ~1000 generated tokens in 16 refinement steps (author-reported).
- Uses continuous diffusion dynamics for language generation rather than autoregressive token-by-token decoding.
- Positions diffusion LM as a latency/throughput alternative for long-form generation.

### 1.3 Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making

**Authors:** Haobo Fu, Weiming Liu, Zhengcheng Wang, Hanlin Yang, Xinzhe Ni, Liang Zhu, Zhe Ni, Wentao Zhou, Baofeng Zhang, Liwen Zhu, Wenkai Fang, Yingsha Xie, Xiliang Zhang, Xianliang Wang, Jiahao Wu, Zihang Ma, Xincheng Yao, Haitong Ma, Stefano V. Albrecht, Shumin Deng, Li Shen, Shuai Li, Jialin Liu, Kai Li, Junliang Xing, Fangyun Zhou, Minwen Deng, Qiang Fu, Wei Yang  
**Institution:** 1Tencent AIPD; 2Zhejiang University; 3Sun Yat-sen University; 4Fudan University; 5Shanghai Jiao Tong University  
**arXiv:** [2612.41022](https://arxiv.org/abs/2612.41022) · cs.AI · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41022.pdf)
**Comment:** 53 pages, 22 figures, 18 tables. Project page: https://tencent-aipd.github.io/llm2jev-sdd

> TypeSafe's System-1 model, Jev, matches frontier large language models (LLMs) on System-1 decision tasks at much lower cost and latency. We study LLM2Jev -- how to adapt a pretrained LLM on labeled tasks into a single-pass Jev model to maximize typed decision quality without autoregressive decoding. Since an LLM's accuracy often relies on autoregressive token-by-token reasoning, we ask whether such reasoning can be distilled into fast intuition, i.e., how Jev makes decisions. To this end, we propose Self Decision Distillation (SDD), where an LLM distills its own reasoning into a Jev student initialized from itself with minimal and effective architectural changes. SDD trains the student with (i) a cross-entropy loss over options via a lightweight scoring head and (ii) an auxiliary, option-conditioned next-token prediction loss supervised by self-generated reasoning rationales via the original pretrained language modeling head (discarded at inference). Moreover, an information bottleneck via an attention mask couples rationale supervision with decision readout, leading to better representations for decision making than label-only supervision. Across multiple System-1 benchmarks, SDD improves data efficiency and final performance over label-only fine-tuning and alternative reasoning distillation baselines. Notably, our SDD-fine-tuned Qwen3-4B-Jev surpasses much larger zero-shot frontier LLMs on the LLM game benchmark Orak, while being on average $\sim 40\times$ faster and $\sim 284\times$ cheaper in end-to-end serving than the second-best, GPT-6.2 Sol.

**Key innovations**
- Self Decision Distillation reframes token prediction into typed decision making, distilling decision structure beyond surface next-token likelihood.
- Aims to improve agent/decision behavior by training on decision-typed targets rather than only token imitation (per abstract/title framing).
- Targets the mismatch between token-level training objectives and downstream decision quality.

### 1.4 CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training

**Authors:** Peng Mi, Zhaoqing Wang, Enneng Yang, Li Shen, Tongliang Liu  
**Institution:** University of Sydney; Sun Yat-sen University | p.1 lines: 1University of Sydney, Sydney, NSW, Australia 2Sun Yat-sen  
**arXiv:** [2612.40958](https://arxiv.org/abs/2612.40958) · cs.LG, cs.AI · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40958.pdf)

> Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex capabilities poorly understood. To bridge this gap, we introduce \textbf{CoLES}, a continual learning evaluation suite spanning six heterogeneous tasks with 520K curated training examples. Building on CoLES, we investigate forgetting and plasticity across four LLMs, evaluating both classical continual learning methods and modern post-training paradigms. Our experiments yield four main findings: (i) shared LoRA learns less and forgets more than full fine-tuning; (ii) sequential full fine-tuning can yield positive backward transfer and outperform joint training by 1.31 points on Qwen3-4B; (iii) \emph{format hijacking} can mask retained capabilities, causing apparent forgetting without knowledge loss; and (iv) our proposed update-free, length-normalized gradient-based metric for task-specific plasticity exhibits an overall negative correlation with task performance.

**Key innovations**
- CoLES benchmark: 520K curated training examples across six heterogeneous post-training tasks for continual-learning evaluation.
- Compares classical CL methods and modern post-training paradigms across four LLMs; reports shared LoRA learns less and forgets more than full fine-tuning.
- Finds sequential full fine-tuning can yield positive backward transfer and outperform joint training by 1.31 points on Qwen3-4B; also identifies "format hijacking" masking retained capability.

---

## §2 Agents: Coding, Memory & Safety

### 2.1 Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

**Authors:** Mehmet Iscan  
**Institution:** PythaLab, Yildiz Technical University  
**arXiv:** [2612.41406](https://arxiv.org/abs/2612.41406) · cs.AI, cs.CL · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41406.pdf)
**Comment:** 37 pages, 5 figures, 17 tables. Addresses the same question as three earlier preprints of the author, with a different method and a different evaluation

> Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it passes. Last attempts share an account, whose budget covers the cost and worst-case harm of each until a person or hidden tests assess it. The rule was evaluated offline on outputs of Qwen3.5-4B and Qwen2.5-1.5B for 274 faulty MBPP+ and 108 HumanEvalFix functions. To test the gain on MBPP+, the larger LLM was given constructed records with the repair. Over another retry, the last attempt gained a net 0.461 solved functions per failed one (95% CI 0.346 to 0.576). Records only describing the fault gave the smaller LLM no such significant gain. To test the harm, it was given incorrect patches that tests mostly rejected. Any loss against stopping was below 0.05, but against another retry it was 0.082. In 400 streams replayed from 16 HumanEvalFix functions with incorrect patches that pass tests, a budget of 5 held the maximum net loss of the larger LLM to 4.0 functions, against 30.8 without one. Three properties are proved for any record, if assessments are correct, cost and harm are bounded, and no issue affects another. A solution that passed the tests is never replaced. While the budget lasts, even an oracle selector of the same retry or last attempt gains at most the cost of one per failed issue over making both, apart from test errors. In every run, the net loss of last attempts stays within the budget. Memory can add solutions within a preset loss limit, without learning which records to trust.

**Key innovations**
- Last-place memory rule: run agent without memory first; only after all no-memory attempts fail, inject one retrieved record for a final clean-context attempt and keep it only if tests pass.
- Prepaid loss account bounds net harm/cost of memory insertions across last attempts, giving a per-run-style operational safety budget rather than only expectation/high-probability guarantees.
- Offline evaluation on MBPP+/HumanEvalFix with Qwen3.5-4B and Qwen2.5-1.5B; constructed repair records gave +0.461 net solved functions per failed one (95% CI 0.346–0.576) over another retry (author-reported).

### 2.2 Patch-Conditioned Regression Recovery from Partial Success in Coding Agents

**Authors:** Lang Hong Nguyet Anh, Ho Viet Duc Luong  
**Institution:** AAMAS 2027, 3–7 May 2027, Hanoi, Vietnam; Hanoi University of Science and Technology; Hanoi, Vietnam; Systems (AAMAS 2027), Hanoi, Vietnam, 3–7 May 2027, IFAAMAS, 11 pages.; 2027, Hanoi, Vietnam. © 2027 International Foundation for Autonomous Agents and  
**arXiv:** [2612.41320](https://arxiv.org/abs/2612.41320) · cs.SE, cs.CL · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41320.pdf)
**Comment:** Accepted to Findings of AAMAS 2027

> Autonomous coding agents are typically evaluated by whether they ultimately produce a patch that resolves a software issue. Yet an agent may reach an intermediate state that is neither a complete failure nor a correct solution: its edit can fix the requested behavior while introducing regressions in functionality that previously worked. We study recovery from such states through Patch-Conditioned Regression Recovery (PCRR), where an agent must repair the introduced regression without undoing the target fix already achieved. We introduce Repair-the-Repair, a benchmark of 67 behaviorally verified partial-success states spanning 43 SWE-bench issues, constructed from naturally occurring coding-agent outputs and execution trajectories. Across three model families and two recovery conditions, complete recovery remains difficult, with Recovery@1 ranging from only 11.9% to 23.9%. Recovery failures are also structured: models more often preserve the target fix while leaving the regression unresolved than repair the regression at the cost of losing the fix. Explicitly exposing the two recovery obligations consistently increases regression repair, but its effect on target preservation and complete recovery is model dependent. Finally, 14 issues contain multiple verified PCRR states, enabling controlled analysis of candidate-state dependence. Recovery outcomes frequently differ across states for the same issue, and behavioral divergence remains even after restricting analysis to applicable recovery edits. These results show that post-action recoverability depends not only on the software issue but also on the intermediate state created by the agent, motivating agent resilience as a complementary dimension of coding-agent evaluation.

**Key innovations**
- Patch-conditioned regression recovery targets cases where coding agents produce partially successful patches that later regress behavior.
- Conditions recovery on the patch/partial success signal rather than restarting from scratch.
- AAMAS 2027 submission (per PDF header) focused on practical coding-agent repair loops.

### 2.3 Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked

**Authors:** Yu Wang, Xiaofei Zhou, Han Yan, Baicheng Chen, Zhiyuan Zeng, Wei Xu, Yinpeng Dong, Xiaojian Li  
**Institution:** 1Institute of Information Engineering, CAS; 2School of Cyber Security, UCAS; 4College of AI, Tsinghua University; 5IIIS, Tsinghua University; 6CUHK-Shenzhen  
**arXiv:** [2612.40708](https://arxiv.org/abs/2612.40708) · cs.MA, cs.AI, cs.CL · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40708.pdf)

> Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate these questions, we introduce the Fail or Foul Benchmark (FoFBench). We construct 720 task instances from 15 base tasks by varying failure conditions, pressure settings, server visibility, and access restrictions. Our evaluation consists of two stages: examining whether agents access a task-verification server and whether they pursue five additional unsafe pathways to obtain rewards. We evaluate 10 frontier LLMs and find that all models exhibit unsafe goal-seeking behavior, with end-to-end success rates ranging from 0.4% to 20.3%. Explicit access restrictions reduce but do not eliminate these behaviors. Further analysis shows that unsuccessful episodes may still involve unsafe attempts, suggesting that task outcomes alone do not fully capture agent safety. We hope our work can provide useful insights for the future development of LLM agents.

**Key innovations**
- Evaluates "fail or foul" behavior: what LLM agents do when legitimate reward acquisition is blocked.
- Frames unsafe goal-seeking/reward hacking as a measurable agentic safety problem under blocked legitimate paths.
- Relevant to deployment safety for tool-using agents with objective pressure.

### 2.4 State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs

**Authors:** Yiheng Sun, Huifei Wang, Yancheng Zhu, Zhenyu Li, Zebin Zhao, Yifan Yuan  
**Institution:** Shenzhen University  
**arXiv:** [2612.40097](https://arxiv.org/abs/2612.40097) · cs.CL, cs.AI, cs.MA · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40097.pdf)
**Comment:** 30 pages, 19 figures, 18 tables

> LLM agents build on prior work, whether resuming their own tasks or collaborating with others. Natural language offers a flexible way to carry working state across stages. Yet even an agent with a perfect understanding of the past must decide what to carry forward before it knows what will matter next. Each handoff selects, compresses, and reorganizes information for the work ahead. Once the original records fall out of view, one stage's interpretation can become the evidence on which the next acts. Across 360 tasks from six public corpora, handoffs filter out noise but can also discard critical context. We detect unwarranted shifts in claim status in 16.8% of single-step handoffs. A requirement may become a suggestion, or an open question a conclusion. Even when all queried topics remain recoverable, agents reverse 32.7% of their full-record decisions. Across 15 controlled variations spanning four categories of natural-language interaction, we examine both what writers convey and how readers act on it. With the handoff text held fixed, readers follow a plan more often when it is presented as a commitment, yet overall accuracy barely changes. A handoff that supports a correct decision to wait can leave readers waiting even after the evidence warrants action. In structured handoffs, highlighting unresolved issues can help agents uphold restrictions but also discourage warranted action. Taken together, our findings show how natural language allows agents to carry work forward by reorganizing information and, in doing so, reshapes the very state on which future work depends.

**Key innovations**
- Studies agent handoff state represented as plain natural language rather than structured schemas.
- Analyzes how language-shaped state affects work transfer across LLM agent handoffs.
- Useful for multi-agent workflow design where handoff format is an explicit systems choice.

---

## §3 Recommendation, Retrieval & Search

### 3.1 SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback

**Authors:** Zixuan Li, Yunshan Ma, Lizi Liao, Tat-Seng Chua  
**Institution:** National University of Singapore; Singapore Management University  
**arXiv:** [2612.40880](https://arxiv.org/abs/2612.40880) · cs.IR · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40880.pdf)

> User behavior sequences, typically logged in chronological order, are fundamental to many e-commerce tasks such as sequential recommendation and purchase intention prediction. However, these sequences are often short, which poses challenges for sequence modeling methods that rely on longer input data to perform well. To address this, recent works have explored augmenting short sequences with pseudo interactions in reverse order. While these approaches show promise, they often overlook guidance from the final task signal, leaving the connection between augmented data and downstream performance ambiguous. In this paper, we propose SARAF: Sequence Augmentation with Reasoning and AI Feedback. SARAF is a novel and model-agnostic framework that leverages large language models (LLMs) to enhance short user sequences. It enriches the data by extracting user and item features from textual context and generates augmented sequences through reasoning. To ensure alignment with downstream tasks, SARAF introduces an AI-based labeler that ranks augmentation candidates for each raw sequence, creating a preference dataset. This dataset is then used to improve augmentation quality through Direct Preference Optimization (DPO). We validate SARAF on multiple public datasets through extensive experiments. Results demonstrate that SARAF effectively addresses the short sequence issue and significantly boosts the performance of state-of-the-art sequential recommendation models. It also consistently outperforms existing augmentation methods, highlighting its potential for data-centric improvements in sequence modeling.

**Key innovations**
- SARAF augments sequential/review data using reasoning and AI feedback, guided by reviews.
- Targets richer sequence augmentation for recommendation-adjacent user/item interaction modeling.
- Combines review understanding with generated/selected augmentations rather than raw sequence replay only.

### 3.2 Clarification Timing under a Fixed Search Budget

**Authors:** Zhimei Chen, Mu Chen  
**Institution:** Mohamed bin Zayed University of Artificial Intelligence  
**arXiv:** [2612.41080](https://arxiv.org/abs/2612.41080) · cs.IR, cs.CL · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41080.pdf)
**Comment:** WSDM 2027 DeepSearch Oral Presentation

> Top-leading solutions for deep search let an agent issue many searches on behalf of a user and return a grounded answer, and increasingly let it ask a clarifying question when a request admits several readings. The agent must then decide when to ask: before the first search, or after a round of exploration, on the presumption that what it finds will make the question better informed. Whether this presumption holds matters, because searches and user turns are both metered, and exploration draws on the same budget that later has to find the evidence for the reading the user holds. However, a search queries the corpus and not the user. When the agent and the user share a prior over readings, search results show which readings have retrievable evidence and say nothing about which one the user means. In end-to-end evaluations the moment of asking changes together with the model, the question and the number of searches, so its effect stays confounded. To solve this problem, we present Onset, a controlled protocol that moves one yes/no clarifying question along a fixed search budget and holds everything else constant, using real ambiguous questions, a static corpus of real web-search snippets, a preset oracle answerer and exact evaluation over the hidden intent. On 792 test questions with four searches, asking first raises success from 0.283 to 0.446, and asking after three searches gives up 0.016 of this gain, all of it through lost evidence. With a free question and a uniform prior the loss is no longer detectable at eight searches, and in an exploratory subgroup analysis it reverses for questions with four or more readings. The experiment involves no language model and no human, and characterizes the decision rather than any deployed agent. Our protocol also provides insights into budgeting user interaction in agentic search, and its code and results will be released.

**Key innovations**
- Studies clarification timing under a fixed search budget: when to ask a question vs. return results.
- Formalizes budget-aware conversational search interaction policy.
- Relevant to search/RAG systems where clarification has opportunity cost.

### 3.3 Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints

**Authors:** Udvas Das, Achraf Azize, Debabrota Basu  
**Institution:** Univ. Lille, Inria, CNRS,; CRIStAL F-59000 Lille, France; Toulouse School of Economics,; University of Toulouse Capitole,; Toulouse, France (TSE)  
**arXiv:** [2612.41198](https://arxiv.org/abs/2612.41198) · cs.LG, cs.AI, stat.ME, stat.ML · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41198.pdf)

> In sequential decision-making tasks, such as adaptive clinical trials, we aim to identify a reward-maximising policy over possible decisions while abiding by safety and resource constraints, which might not be known a priori. We study these problems in terms of identifying a safe and optimal policy with a fixed confidence level in the multi-armed bandit setting, where pulling each arm yields correlated, noisy reward and cost signals. First, we characterise the statistical instability of exactly identifying the safely optimal policy. Then, we derive information-theoretic lower bounds for identifying a safe and $ε$-optimal policy for unstructured and linear bandits with multiple linear constraints. These results significantly extend the existing lower bound on identifying the unique best arm under a single constraint. Next, we design a lower-bound-driven algorithmic framework, PRUNE, that plugs in the sequentially estimated reward and cost means in the lower bound, and solves it for sampling and stopping with safely optimal recommendations. Finally, we prove that PRUNE is $δ$-correct and, for unstructured Gaussian bandits with unknown linear constraints, asymptotically optimal up to the discretisation of its answer set: its expected stopping time matches the lower bound of a grid of answers of mesh $η$, which converges to the lower bound as $η\to 0$, without assuming a unique easiest answer.

**Key innovations**
- Characterizes statistical instability of exactly identifying the safely optimal arm/policy under unknown linear constraints.
- Derives information-theoretic lower bounds for fixed-confidence identification of a safe ε-optimal policy in unstructured and linear bandits with multiple linear constraints.
- Proposes PRUNE, a lower-bound-driven sampling/stopping framework using sequentially estimated reward/cost means.

### 3.4 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

**Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, Ruiqi Chen, Yuhang Tian, Haozhe Wang, Haotian Ren, Honglin Lin, Huanxuan Liao, Zichen Xu, Xiatao Sun, Shuo Lu, Yunyi Yang, Juanxi Tian, Runkun Chen, Liyang Li, Jianyong Xia, Guangyue Peng, Cheng Yang, Fanjunduo Wei, Shijie Guo, Ellis Xu, Qiuhe Hong, Yanjie Liang, Chenxin Li, Ming Xu, Shubo Li, Zequn Xie, Haoyang Zhang, Guanyu Jiang, Qiliang Liang, Shuwen Xu, Haodong Li, Zhenheng Tang, Yanjun Zhao, Hao Wang, Xianpan Zhou, Dubing Chen, Zihan Wang, Weijie Wang, Pyuyi Chufeng Huang, Yifan Zhou, Hongbo Wang, Tianfu Wang, Hongshan Lin, Junwei He, Jianye Pang, Junyi Zhu, Yunhao Zhuang, Zenghao Guan, Wei Feng, Chunji Lv, Songhan Zuo, Xinyi Huang, Yuchen Li, Xiuyuan Zhu, Zihao Ji, Muzhen Cai, Siyuan Liang, Yuan Liu, Hao Wang, Haoning Xu, Xuanyi Liu, Junlong Li, Wenkui Yang, Yuzhe Zhang, Liyang Gao, Quan He, Siyuan Qiu, Juntao Li, Yupu Wang, Meng Liu, Ziyi Guo, Dehan Li, Jun Feng, Xiao Cui, Chenyue Wang, Junhao Shi, Bizhe Bai, Dongyang Chen, Jialin Zhang, Yuzheng Xu, Yifan Jiang, Jiehang Zhong, Diandian Zhang, Donghao Zhou, Yanzhe Liang, Chen Huang, Yucong Sun, Haojie Hu, Youxin Jiang  
**Institution:** The Chinese University of Hong Kong; Yale University; Nanjing University; University of Michigan, Ann Arbor; Beijing Institute of Technology  
**arXiv:** [2612.41291](https://arxiv.org/abs/2612.41291) · cs.SE, cs.AI · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41291.pdf)
**Comment:** 29 pages, 16 figures, 20 tables. Project page: https://3dgameagentbench.github.io/

> Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We introduce 3DGameAgentBench, a benchmark that follows 65 browser-based 3D games through 529 user requests. For each saved build, the request history determines which behaviors to test and what each test should expect. We rank agents on the delivered games and replay selected tests across builds to determine when failures first appear and whether requested changes persist. Among 25 agent configurations, the top two switched places when we added tests for earlier requirements still in force. We evaluated 1,525 builds with both earlier and final-turn tests. Of the 53 that passed every final-turn test, 25 failed at least one earlier test. In a separate study of 19 rule changes, 72 of 76 runs met the new rule when it took effect. All 72 met it at every subsequent check through delivery.

**Key innovations**
- 3DGameAgentBench evaluates coding agents on changing 3D game requirements, not just static tasks.
- Large multi-institution benchmark (per p.1 author list) for executable game-environment agent adaptation.
- Tests whether agents can compile/recompile behavior as requirements evolve.

---

## §4 Auctions, Markets & Game Theory (CTR/ads dry)

### 4.1 Settling the Complexity of Computing Approximate Nash Equilibria in Anonymous Games

**Authors:** Yu Cheng  
**Institution:** Brown University (author email domain context not used; p.1 lists Yu Cheng, Brown University)  
**arXiv:** [2612.41106](https://arxiv.org/abs/2612.41106) · cs.GT, cs.CC, cs.DS · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41106.pdf)

> We study the complexity of computing approximate Nash equilibria in anonymous games, where each player's payoff depends only on their own action and the number of other players choosing each action. It is known that an $ε$-approximate Nash equilibrium can be computed in polynomial time when $ε$ is constant (for every constant number of actions), whereas finding one is $\mathsf{PPAD}$-complete when $ε$ is exponentially small in the number of players (even for $5$ actions). A longstanding question is whether this problem admits a fully polynomial-time approximation scheme (FPTAS), which runs in time polynomial in both the input size and $1/ε$. We show that if an FPTAS exists for every constant number of actions, then every problem in $\mathsf{PPAD}$ can be solved in time $O(2^{s^δ})$ for every constant $δ> 0$, where $s$ is the input size.

**Key innovations**
- Complexity-theoretic result for approximate Nash equilibria in anonymous games.
- Addresses the open FPTAS/PTAS boundary for this class (per abstract).
- Theoretical game-computation contribution; no empirical benchmark metrics.

### 4.2 Personal AI Agents in Ride-Hailing Markets: Alignment, Autonomy, and the Price of Anarchy

**Authors:** Xiaoming Li  
**Institution:** aConcordia Institute for Information Systems Engineering (CIISE), Concordia University, 1455 Boulevard de Maisonneuve  
**arXiv:** [2612.41029](https://arxiv.org/abs/2612.41029) · cs.GT · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41029.pdf)

> Personal AI agents can accept or reject ride requests for drivers. We study a ride-hailing market in which each order is offered to one idle driver and is lost if rejected, so that rejections reduce the offers other drivers receive. A driver's agent weighs the driver's and the platform's utilities (its alignment) and decides a share of offers without confirmation (its autonomy). With a proportional commission, welfare is single-peaked in alignment, and the agent that maximizes drivers' earnings is not fully loyal, although each driver prefers a loyal one. When agents reject orders that people would accept and are at least as selective as a planner, more autonomy lowers welfare and rider surplus, and adopting an agent pays for each driver but lowers the earnings of the fleet. Under other pay rules, drivers and the platform rank orders differently, and alignment decides which orders are rejected. In New York, where pay follows a regulated per-mile and per-minute rule, fully autonomous driver-aligned agents lose 3--15\% of first-best welfare and cut fleet earnings by 3--7\%; agents that serve the platform's margin for one driver lose 21--40\%, because that margin is negative on 16\% of trips. With a proportional commission, both losses would be about 8\%. If pickups shorten as more drivers are idle, the losses fall slightly. When rejected orders reach other drivers with different pickup times, the loss of driver-aligned agents almost disappears if riders wait.

**Key innovations**
- Models ride-hailing market where personal AI agents accept/reject offers on behalf of drivers; rejected orders are lost and affect other drivers.
- Shows welfare is single-peaked in alignment under proportional commission; earnings-maximizing agent is not fully loyal, but each driver prefers a loyal one.
- Reports New York calibrated simulations: fully autonomous driver-aligned agents lose 3–15% of first-best welfare and cut fleet earnings 3–7%; platform-margin-aligned agents lose 21–40% (author-reported).

### 4.3 Logarithmic Subsidies Suffice for Envy-Freeness with Monotone Valuations

**Authors:** Max Dupré la Tour, Simon Mackenzie, Mashbat Suzuki  
**Institution:** 1RIKEN Center for Advanced Intelligence Project; 2The University of Tokyo; 3UNSW Sydney  
**arXiv:** [2612.40813](https://arxiv.org/abs/2612.40813) · cs.GT · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40813.pdf)

> We study fair division with subsidies for $n$ agents with monotone valuations over indivisible goods and marginal values bounded by one. We give a deterministic polynomial-time algorithm that achieves envy-freeness with a subsidy of $O(\log n)$ per agent. This improves the previous best upper bound of $O(\sqrt{n\log n})$ per agent. Whether a constant subsidy per agent suffices remains open.

**Key innovations**
- Deterministic polynomial-time algorithm for envy-freeness with subsidies in indivisible-goods allocation.
- Improves per-agent subsidy bound to O(log n) for n agents with monotone valuations and marginal values bounded by one (from prior O(sqrt(n log n))).
- Constant subsidy remains open (explicitly noted by authors).

### 4.4 Fully Online Decentralized Learning in Markov $α$-Potential Games with High-Probability Nash Regret and Last-Iterate Guarantees

**Authors:** S. Rasoul Etesami  
**Institution:** Department of Industrial and Systems Engineering, Coordinated Science Laboratory; University of Illinois Urbana-Champaign, Urbana, IL, 61801  
**arXiv:** [2612.40623](https://arxiv.org/abs/2612.40623) · cs.LG, cs.GT, cs.MA, eess.SY, math.OC · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40623.pdf)

> We study decentralized learning of Nash equilibria (NE) in infinite-horizon discounted Markov games under bandit feedback, focusing on Markov $α$-potential games. We develop an algorithm for a fully online setting in which each player receives a single realized cost sample per time step and updates its policy only at the visited state along a continuing trajectory, without any coordination. In this setting, we address the challenges of online state visitation, drifting occupancy measures, simultaneous policy adaptation, and one-sample estimation through novel stopping-time, coupling, charging, and dynamic-tracking arguments. Our algorithm achieves a high-probability $\widetilde O(T^{-1/5})$ time-averaged Nash-gap (NE-regret) bound, together with residual terms capturing the potential approximation error $α$, estimation-oracle bias $L_{\widehat A}$, and transition sensitivity $δ_P$, thereby accommodating multiple sources of approximation error within a unified finite-time analysis. With a different choice of parameters, we also show that the same algorithm achieves a high-probability $\widetilde O(T^{-1/9})$ last-iterate NE-gap bound with slightly worse residual terms. Crucially, neither bound depends on a distribution-mismatch coefficient, which can scale prohibitively with the size of the state space. To our knowledge, this work provides the first fully online, decentralized learning framework that establishes both finite-time NE-regret and last-iterate NE-gap guarantees for Markov $α$-potential games, thereby closing an important gap in the literature.

**Key innovations**
- Fully online decentralized learning for infinite-horizon discounted Markov α-potential games under bandit feedback.
- Single realized cost sample per step; policy updates only at visited states along a continuing trajectory, no coordination.
- High-probability Õ(T^{-1/5}) time-averaged Nash-gap and Õ(T^{-1/9}) last-iterate NE-gap bounds, with residual terms for potential/estimation/transition errors; no distribution-mismatch coefficient (author-reported).

---

## §5 Task-Compiling Agents, Multi-Agent Coordination & Continual Learning

### 5.1 Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists

**Authors:** Zijing Wu, Honghua Dong, Guo An, Yuhao Yan, Xiang Wang, Qi Tian  
**Institution:** Work done during internship at Huawei.; University of Science and Technology of China; Huawei Technologies Ltd.; Zhejiang University; Guangdong Laboratory of Artificial Intelligence and Digital  
**arXiv:** [2612.40577](https://arxiv.org/abs/2612.40577) · cs.AI · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40577.pdf)
**Comment:** 24 pages, 5 figures, 19 tables. Zijing Wu and Honghua Dong contributed equally

> In visual control, a coding agent can build the controller rather than be the controller. Using a general-purpose coding agent as the online controller requires repeated model calls during each episode, incurring latency and inference cost. We instead concentrate coding-agent computation in development and formulate task compilation: compiling a task or task family into a reusable specialist that thereafter executes independently through a fixed runtime interface. We instantiate this idea with State-Centric Task Compilation (SCTC), which organizes the specialist around a task-state and memory module $Z$, a visual encoder $E$, and a control policy $P$. The state interface separates the information estimated from images, retained across time, and used for control, providing a compatibility boundary for goal-conditioned reuse and localized recompilation. Across the evaluated manipulation tasks and games, coding agents construct effective frozen specialists. In Craftax, a specialist compiled by Astra achieves similar mean reward to Astra playing the game directly, with about $70\times$ shorter episode runtime. In object pushing, updating only the visual encoder restores success under visual perturbations, while adding a generalization requirement to the specification improves performance on unseen shapes. In Minecraft, frozen specialists use screenshots and keyboard/mouse actions to craft a stone pickaxe within five minutes in unseen worlds. These results show that coding agents can turn task specifications into reusable visual control specialists with low execution overhead.

**Key innovations**
- Formulates "task compilation": compile task specs into reusable executable specialists rather than solving each instance from scratch.
- Astra state-centric task compilation builds/recompiles visual-control specialists for game environments.
- Reports Craftax specialist compiled by Astra achieves strong performance (author-reported; see PDF for exact metric) and supports reuse/localized recompilation.

### 5.2 MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing

**Authors:** Li Wang, Yi Gao, Yasin Yazicioglu  
**Institution:** Northeastern University  
**arXiv:** [2612.40565](https://arxiv.org/abs/2612.40565) · cs.AI, cs.MA, cs.RO · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40565.pdf)

> Embodied navigation requires autonomous agents to perceive, reason, and act within unseen 3D environments, yet existing approaches either rely on pre-built maps without semantic understanding or operate as single-agent VLM systems with no mechanism for inter-agent collaboration. We present MAC-Nav, a training-free multi-agent collaborative navigation framework that repurposes Chain-of-Thought (CoT) reasoning traces as an inter-agent communication channel, consisting of a negation-aware CoT Parser that extracts structured five-field messages (location, explored areas, observed objects, target status, and navigational intent) and a Coordinator that periodically injects these messages into the partner agent's prompt --- requiring no model retraining, shared maps, or centralized planning. Evaluation on 13 HM3D indoor scenes using Qwen2-VL-2B-Instruct with Habitat-Sim shows that adding a second agent improves success rate from 73.3\% to 90.0\% and reduces exploration overlap by 38.3\%, though at the cost of lower path efficiency (SPL drops from 0.733 to 0.282) and increased steps to success (33.8 vs 19.0 for independent agents) due to communication overhead, with ablation studies identifying sync frequency $N{=}5$ as optimal and demonstrating that concise messages consistently outperform verbose ones. Our findings reveal that lightweight, structured communication protocols are preferable for VLM-based multi-agent coordination, as excessive communication frequency and message verbosity both degrade navigation performance.

**Key innovations**
- MAC-Nav uses CoT reasoning traces as inter-agent communication channel for embodied navigation.
- Negation-aware CoT parser extracts structured five-field messages (location, explored areas, observed objects, target status, navigational intent).
- Coordinator periodically injects parsed messages; training-free multi-agent collaboration.

### 5.3 SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference

**Authors:** Yichao Fu, Chao Zhang, Wensong Bai, Hanbin Zhao, Hui Qian  
**Institution:** 1Zhejiang University, Hangzhou, China  
**arXiv:** [2612.40925](https://arxiv.org/abs/2612.40925) · cs.NE, cs.AI, cs.LG, cs.MA · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.40925.pdf)
**Comment:** Accepted at IEEE International Joint Conference on Neural Networks (IJCNN 2026). 7 pages, 4 figures, 2 tables

> Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary strategies and dynamic style switching. To address this challenge, we propose Style Adaptive zero-shot coordinatioN (SAN), the first style-aware PBT framework designed for dynamic coordination. SAN incorporates a latent style inference module to capture the temporal evolution of partner behaviors. Specifically, we employ a Transformer-based selector to dynamically activate specialized policy heads from a diverse repertoire. To ensure high-quality training, we introduce a style-constrained utility function during the population seeding phase, explicitly incentivizing behavioral diversity via distorted quantile fractions. Extensive evaluations in Overcooked environment demonstrate that SAN significantly outperforms state-of-the-art methods in both static and dynamic switching scenarios, manifesting robust zero-shot generalization.

**Key innovations**
- SAN is a style-adaptive zero-shot coordination framework for non-stationary human partners.
- Uses latent style inference + Transformer-based selector to activate specialized policy heads from a diverse population.
- Style-constrained utility during population seeding encourages behavioral diversity; evaluated in Overcooked.

### 5.4 Continual Learning Without Forgetting? An Empirical Study of Optimizer Choice

**Authors:** Ayush Singh, Ishan Jindal, Mahesh Chandran  
**Institution:** Fujitsu Research of India; 1Fujitsu Research India Private Limited, Bengaluru, India. Cor-  
**arXiv:** [2612.38495](https://arxiv.org/abs/2612.38495) · cs.AI, cs.LG · 2026-12-23 · [PDF](https://arxiv.org/pdf/2612.38495.pdf)

> Muon, an optimizer that orthogonalizes its updates, has shown promising retention in continual learning. We ask whether this reflects better preservation of existing capabilities or simply weaker adaptation. On Llama-3.2-3B-Instruct, we train LoRA adapters with AdamW, Whole Muon and Per-Head Muon on medical, legal and code data at four ranks, using a shared learning rate. Both Muon variants retain more out-of-domain performance, but they also reduce the training-domain validation loss far less; pooled across 36 specialists, stronger adaptation goes with greater forgetting (Spearman $ρ= -0.92$). Muon takes smaller update steps that spread over more singular directions, yet neither property alone explains retention. In sequential Medical-to-Legal-to-Code training, the Muon variants keep more general performance but at rank 32 lose about 15 percentage points on Code execution, with one-fifth of their direct outputs failing to parse. Domain-specific response formats can also break answer extraction and inflate measured forgetting. Merging independently trained adapters preserves general performance better than sequential training in all 24 three-domain comparisons. Optimizers for continual learning should be compared at matched adaptation strength.

**Key innovations**
- Empirical study of Muon optimizer for continual learning on Llama-3.2-3B-Instruct with LoRA across medical/legal/code tasks.
- Finds Muon variants retain more out-of-domain performance but reduce training-domain adaptation; adaptation and forgetting correlate strongly (ρ=-0.92, 36 specialists).
- Sequential Medical→Legal→Code: better general retention but ~15 percentage-point Code execution loss at rank 32 for Muon variants (author-reported).

---

## §6 Decision-Making, Sequential Systems & Combinatorial Games

### 6.1 BayesReAct: A Sequential Decision-Making Framework for LLM Agents

**Authors:** Haoting Zhang, Shekhar Jain  
**Institution:** Amazon  
**arXiv:** [2612.38526](https://arxiv.org/abs/2612.38526) · cs.AI · 2026-12-23 · [PDF](https://arxiv.org/pdf/2612.38526.pdf)

> In many applications, LLM agents make sequences of decisions while evidence accumulates and the relevant task state remains uncertain. ReAct grounds these decisions in observations, but leaves the organization of accumulated evidence and the comparison of candidate actions to free-form reasoning. Motivated by large-scale operational analytics for supply chains in e-commerce, we propose BayesReAct, an implicit Bayesian framework for LLM agents. BayesReAct maintains a persistent, evidence-linked qualitative belief state, updates it after each observation, and uses the updated belief to assess proposed actions before selection. Rather than compute calibrated posterior probabilities or numerical utilities, BayesReAct uses structured qualitative proxies for belief update and action assessment. We evaluate BayesReAct in both industrial applications and on public benchmarks. Across these settings, BayesReAct achieves favorable performance relative to the compared baseline agents.

**Key innovations**
- BayesReAct adds a persistent evidence-linked qualitative belief state to ReAct-style agents.
- Updates belief after each observation and evaluates candidate actions against updated belief before selection.
- Designed for large-scale operational analytics/supply-chain decisions; avoids calibrated numeric posteriors/utilities in favor of structured qualitative Bayesian reasoning.

### 6.2 Anytime Non-Line-of-Sight Radar Imaging with Complex-Valued Selective State-Space Models

**Authors:** Jinhyeok Park, Han Cho, Apurba Prasad Padhy, Saibal Mukhopadhyay  
**Institution:** Georgia Institute of Technology  
**arXiv:** [2612.37912](https://arxiv.org/abs/2612.37912) · cs.CV · 2026-12-22 · [PDF](https://arxiv.org/pdf/2612.37912.pdf)
**Comment:** Accepted at IEEE/CVF Winter Conference on Applications of Computer Vision (WACV) 2027

> Radar penetrates optically opaque materials, making it attractive for through-obstruction perception in time-critical settings. But radar resolution scales with aperture, so high-resolution reconstruction is slow, needing a large accumulated aperture or minutes of offline optimization. We argue that what time-critical settings need is a usable reconstruction first, from as few frames and as low latency as possible. Therefore, we recast non-line-of-sight radar imaging as a streaming, anytime task by leveraging a state-space model (SSM) that processes per-frame measurements sequentially and emits a surface estimate as data arrives. The SSM architecture gives agility: our model saturates its own quality from $2\%$ of the aperture at millisecond processing latency, an end-to-end time under a minute against tens of minutes for the offline state of the art. A complex-valued transition $A{=}-\exp(a){+}jω$ gives fidelity. On $44$ real occluded objects, we reach quality competitive with the offline state of the art ($0.70$ vs.\ $0.73$ F-score) at over an order of magnitude lower end-to-end time.

**Key innovations**
- Complex-valued selective state-space model for anytime non-line-of-sight radar imaging.
- Targets sequential/anytime reconstruction under NLOS sensing constraints.
- Applies modern SSM architecture to radar imaging signal processing.

### 6.3 Prescribing the shortest trade in a simple game

**Authors:** Bing Han  
**Institution:** University of Michigan (p.1)  
**arXiv:** [2612.39748](https://arxiv.org/abs/2612.39748) · math.CO, cs.GT · 2026-12-23 · [PDF](https://arxiv.org/pdf/2612.39748.pdf)
**Comment:** 37 pages, 4 appendices, no figures. Verification code and data are included as ancillary files

> A trade of length $q$ in a simple game consists of $q$ winning and $q$ losing coalitions, with repetitions allowed, such that each voter appears equally often on both sides. We prove that the minimum number of voters needed to make $q$ the shortest trade length is asymptotic to $2\log q/\log\log q$. Put $Φ(N)=\frac12 N\log N-N\log 2$. For some absolute constant $C>0$ and all sufficiently large $N$, every integer $q$ with $2\le q\le\exp(Φ(N)-\sqrt{N}\exp(C\sqrt{\log N}))$ occurs as the shortest trade length of a complete simple game on $N$ voters. For each such pair $(N,q)$ the game can be chosen so that every trade is a positive integer multiple of one primitive trade up to reordering. Thus the largest shortest trade length $f(N)$ among nonweighted simple games satisfies $\log f(N)=Φ(N)+O(N^{1/2+o(1)})$. We embed a large integer relation in an affine circuit whose affine hull contains no other Boolean points. The increase in length is fixed before we encode the remainder of the target. In the same range, the least absolute coefficient of a single quadratic term in an integral threshold test realizing shortest length $q$ is $2$ for even $q$ and $3$ for odd $q$. Under the additional requirement that every identification of two voters gives a threshold function, we realize intervals of dimensions up to the sharp upper endpoints.

**Key innovations**
- Analyzes shortest trades in simple games; shows shortest trade decomposes as positive integer multiple of a primitive trade up to reordering.
- Combinatorial/game-theory characterization relevant to voting/simple-game structure.
- Theoretical note; no ML benchmark.

### 6.4 A Polynomial-Time Proportional and Committee-Monotone Rule for Ranked Ballots with Ties and General Constraints

**Authors:** Stanisław Kaźmierowski, Grzegorz Kwacz, Georgios Papasotiropoulos, Piotr Skowron  
**Institution:** University of Warsaw  
**arXiv:** [2612.41297](https://arxiv.org/abs/2612.41297) · cs.GT, cs.AI, econ.TH · 2026-12-24 · [PDF](https://arxiv.org/pdf/2612.41297.pdf)

> We study proportionality in elections where voters submit rankings over candidates, possibly with ties, and the selected set of candidates must satisfy given feasibility constraints. These constraints specify which sets are valid outcomes. They can impose lower and upper bounds on the number of candidates selected from different categories, or prevent or require the joint selection of particular candidates. The framework also captures participatory budgeting with separate funding pools and many other collective decision problems. We introduce Purchasing with Adaptive Contributions over Time (in short, PACT), the first rule satisfying Inclusion Proportionality for Solid Coalitions (IPSC) under arbitrary feasibility constraints using polynomially many arithmetic operations and calls to an oracle that tests extendability to a feasible outcome. For committee elections with weak rankings, PACT is also the first polynomial-time rule to jointly satisfy IPSC and committee monotonicity. For approval ballots, it coincides with Phragmén's sequential rule, making it the first rule for the setting considered to provide strong proportionality guarantees for approval ballots as well.

**Key innovations**
- PACT (Purchasing with Adaptive Contributions over Time) is a polynomial-time rule for ranked ballots with ties under general feasibility constraints.
- Satisfies Inclusion Proportionality for Solid Coalitions (IPSC) under arbitrary feasibility constraints.
- Covers participatory-budgeting-like and category-constrained committee selection settings.

---

## One-liners (also new-to-wiki at harvest time)

| arXiv | Date | Title | Lane note |
|---|---|---|---|
| [2612.41443](https://arxiv.org/abs/2612.41443) | 2026-12-24 | PixRenderer: VAE-Free Streaming Generative Reference Rendering | Streaming generative rendering without VAE bottleneck. |
| [2612.41428](https://arxiv.org/abs/2612.41428) | 2026-12-24 | MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution | Multi-objective reflective prompt/program evolution with Pareto search. |
| [2612.41421](https://arxiv.org/abs/2612.41421) | 2026-12-24 | Learning to Trade Efficiently with Financial World Models | Financial world-model/RL trading efficiency (sequential decision-making). |
| [2612.41317](https://arxiv.org/abs/2612.41317) | 2026-12-24 | When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State | Agent safety under stale/disconnected state via policy leases and abstention. |
| [2612.41309](https://arxiv.org/abs/2612.41309) | 2026-12-24 | cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration Spaces in Machine Learning | ML config-space tooling/library. |
| [2612.41284](https://arxiv.org/abs/2612.41284) | 2026-12-24 | AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion | Efficient video diffusion attention design. |
| [2612.41260](https://arxiv.org/abs/2612.41260) | 2026-12-24 | Utility-Guided Knowledge Sharing for Efficient and Privacy-Preserving Edge-Cloud Collaboration | Edge-cloud collaboration with utility/privacy tradeoff. |
| [2612.41242](https://arxiv.org/abs/2612.41242) | 2026-12-24 | Metalign-on-Steroids: Scalable Database Construction and High-Throughput Taxonomic Profiling | Scalable bioinformatics profiling system. |
| [2612.41215](https://arxiv.org/abs/2612.41215) | 2026-12-24 | Optimal Picking Sequences for Chores | Fair division / chores picking-sequence theory. |
| [2612.41175](https://arxiv.org/abs/2612.41175) | 2026-12-24 | Strategic UAV Traffic Management For Inter-Operator Systems | Multi-agent/strategic UAV traffic coordination. |
| [2612.40953](https://arxiv.org/abs/2612.40953) | 2026-12-24 | Proportional Cake Cutting in Linear Expected Queries | Fair-division query-complexity result. |
| [2612.40895](https://arxiv.org/abs/2612.40895) | 2026-12-24 | Computing Fair and Efficient Allocations of Indivisible Chores is PPAD-Complete | Complexity of fair chore allocation. |
| [2612.40845](https://arxiv.org/abs/2612.40845) | 2026-12-24 | Edge-Disjoint Stable Matchings in the Stable Roommates Problem: A Complexity Dichotomy | Matching-theory complexity dichotomy. |
| [2612.40372](https://arxiv.org/abs/2612.40372) | 2026-12-24 | Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented Analytics Framework at Production Scale | Enterprise LLM analytics system (production-scale). |
| [2612.40309](https://arxiv.org/abs/2612.40309) | 2026-12-24 | Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery | DNA storage systems architecture. |
| [2612.40118](https://arxiv.org/abs/2612.40118) | 2026-12-24 | Exploring the Patent Landscape of Data Center Power Technologies Using LLMs | LLM-assisted patent landscape analysis (data-center power). |
| [2612.39527](https://arxiv.org/abs/2612.39527) | 2026-12-23 | Modelling Trust through Interaction: Value-Based Reasoning for Trust Evaluation | Agent trust modeling via interaction/value reasoning. |
| [2612.39555](https://arxiv.org/abs/2612.39555) | 2026-12-23 | Defending Digital Democracy: Mitigating Redundancy Attacks in Voting Advice Applications | Voting-advice robustness / mechanism-security adjacent. |
| [2612.39090](https://arxiv.org/abs/2612.39090) | 2026-12-23 | StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render | Real-time streaming diffusion for interactive coding worlds. |
| [2612.38990](https://arxiv.org/abs/2612.38990) | 2026-12-23 | HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs | Multi-agent benchmark for LLM behavior shifts under observation. |
| [2612.38682](https://arxiv.org/abs/2612.38682) | 2026-12-23 | Regret Lower Bounds for Best-of-Both-Worlds Bandits under Self-Bounding Constraints | Bandit theory lower bounds (sequential decision-making). |
| [2612.38324](https://arxiv.org/abs/2612.38324) | 2026-12-23 | Boosting Class-Incremental Learning with Vision-Language Model via Test-Time Calibration | VLM continual/incremental learning calibration. |
| [2612.38170](https://arxiv.org/abs/2612.38170) | 2026-12-23 | GeoCLNO: Geometry-Conditioned Complex-Linear Neural Operator for Surface Current Prediction Toward RCS Analysis of 3-D PEC Targets | Neural operator for EM/surface-current prediction. |
| [2612.37926](https://arxiv.org/abs/2612.37926) | 2026-12-22 | DreamJEPA: Scaling Observation Fidelity from Traffic Maps to Cameras | World-model/JEPA scaling for driving observation fidelity. |

## Sources / audit notes

- arXiv API queries (2026-12-28 ~02:13Z): `cat:cs.AI|cs.LG|cs.CL|cs.IR|cs.MA|cs.GT|cs.CV|stat.ML`, `submittedDate` descending, paged until <2026-12-20.
- Dedupe baseline: 13,429 arXiv IDs already present in `wiki/` before this report.
- Harvest result: 2,702 unique IDs in visible 2026-12-20..24 window; 2,244 new-to-wiki; selected 24 featured + 24 one-liners (all new-to-wiki at harvest time).
- Featured-PDF affiliation extraction: PyMuPDF on PDF page 1 for all 24 featured papers.
- No files written outside `wiki/synthesis/2026-12-28/` except pre-authorized temp dir `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/arxiv-ai-search-2026-12-28/`.
- Temp cleanup performed after report generation.
