---
title: arXiv AI / LLM / Recommendation / Advertising / Sequential / CTR / Games Search (2026-12-31)
type: synthesis
created: 2026-12-31
updated: 2026-12-31
sources: [arxiv-api:cs.AI|cs.CL|cs.LG|cs.IR|cs.GT:2026-12-31, arxiv-listings:cs.CL|cs.IR|cs.LG|cs.AI:recent:2026-12-31, arxiv-html-pdf:affiliation-verification:2026-12-31]
tags: [arxiv, llm, agents, recommendation, sequential-modeling, ctr, advertising, auctions, games, reinforcement-learning]
---

# arXiv Recent Papers — AI / LLM / Recommendation / Advertising / Sequential / CTR / Games

**Snapshot date:** 2026-12-31  
**Collection window:** primarily submissions from **2026-12-28 → 2026-12-30**, plus high-signal recent industrial papers from 2026-11-18 → 2026-12-28 that are relevant to the requested domains.  
**Method:** arXiv API (`export.arxiv.org`, `sortBy=submittedDate`, descending) across domain-specific queries plus `cs.CL`, `cs.IR`, `cs.LG`, `cs.AI` recent listings; authors' **institution/company verified from each paper's arXiv HTML or PDF front matter** (not guessed from author names).  
**Conventions:** Abstracts are reproduced from the arXiv abstract pages (verbatim, whitespace-normalized). For papers with >10 authors, the first 8 authors are listed followed by `et al. (N authors total)`; full lists are on the linked arXiv page. Papers whose PDF does not state an affiliation are explicitly marked as undisclosed.

---

## Executive Summary — Cross-Cutting Themes

1. **Inference/memory co-design for long-context LLMs:** Bifocal (Meituan) cuts private draft KV by >99.6% at 128K by reading distant KV straight from the target cache; MemGist (USTC et al.) uses hybrid latent + verbatim memory tokens for a 3.66× decode speedup over full KV at 128K; EchoCUA (Waterloo) speculates on both tokens and screenshots for computer-use agents.
2. **Evaluation rigor is catching up with benchmark gains:** "Do Reported Gains Exceed Seed Noise" audits 300 RL-post-training papers and finds only 10.6% repeat training runs; "Does Looping Really Reduce CoT Length?" isolates parameter reuse from compute scaling; "The Closed-World Fallacy in User Simulation" shows chat-only user simulators miss post-chat search and retailer visits.
3. **Industrial recsys/ads are converging on generative + post-training + distillation:** Kuaishou's UniMixer-V2 co-scales feature interaction and sequence modeling, S2T-PO applies pathwise session-to-token credit assignment to generative ad retrieval (300M+ requests/day), and Tencent's AMScale-D distills three scaled teachers into a serving-bound student (37%→73% knowledge transfer).
4. **CTR is being reframed around auction and causal outcomes, not pointwise loss:** Meta's randomized push holdout shows burst pushes cannibalize 60% of each other's clicks; "Beyond Pointwise Calibration" shows equal-RMSE calibrators can have ~1.7× different winner-flip rates; Alibaba's DNA evolves the behavior sequence with depth and reports +0.8% CTR / +0.5% GMV in Taobao search.
5. **Game AI spans formal solving to long-horizon multi-agent worlds:** Russian and Brazilian draughts are weakly solved with Lean-verified certificates (>600B endgame positions), while MAS-World (Minecraft) shows 8-agent teams underperform 4-agent teams under a fixed deadline, and "Once the Model Reasons" finds multi-agent structure adds little over majority voting.

| Section | Domain | Papers |
|---|---|---|
| 1 | LLMs, Reasoning & Inference Systems | 7 |
| 2 | Recommendation, Ranking & Sequential Modeling | 8 |
| 3 | CTR, Advertising & Auction Mechanisms | 11 |
| 4 | Games, Multi-Agent Systems & RL | 7 |
| — | **Total detailed entries** | **33** |

---

## 1) LLMs, Reasoning & Inference Systems

### 1.1 BIFOCAL: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding
- **Authors (12):** Jikai Wang, Mingliang Zhang, Haolin Chu, Zixv Jiang, Tianyu Liu, Jianchao Tan, Jiacheng Li, et al. (Xuhao Lu, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai)
- **Institution/Company:** Meituan LongCat Team
- **Published:** 2026-12-29 (v2: 2026-12-30) | **Categories:** cs.CL; cs.AI; cs.LG
- **arXiv:** https://arxiv.org/abs/2612.47059
- **Abstract:** Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history drafters maintain an O(L) key-value (KV) cache that crowds out concurrent GPU requests or requires host offloading. To resolve this trade-off, we introduce BIFOCAL, which keeps an O(1) private ring for nearby tokens and reads distant KV directly from the target cache using one target layer as a parameter-free selector. For multi-head latent attention (MLA) targets, an MLA BIFOCAL drafter shares one compressed layout across near and far states. However, MLA drafting can increase compute-bound overhead at large batch sizes, and unaligned near-far KV mixing works only on MLA targets: on grouped-query attention (GQA) targets, combining independent private and target KV in one softmax starves final-layer far attention. To enable GQA drafting, we introduce BIFOCAL-ANCHOR, which aligns near and far subspaces via learned local residuals on the target KV basis. At 128K tokens, both designs cut private draft KV by over 99.6% without host offload. On LongCat-Flash-Lite, BIFOCAL achieves the highest acceptance across five long-context retrieval and agent benchmarks and serves 96 concurrent 64K-128K requests faster than host-offloaded HiDraft. On Qwen3-4B/8B, BIFOCAL-ANCHOR delivers strong long-context acceptance across eight benchmarks and higher concurrent 128K inference efficiency.
- **Key innovations:**
  - **O(1) near-private ring + far-shared target KV:** drafts locally while reusing the target's distant KV, using one target layer as a parameter-free selector; no host offloading.
  - **MLA BIFOCAL:** single compressed KV layout shared across near and far states for multi-head latent attention targets (e.g., LongCat-Flash-Lite).
  - **BIFOCAL-ANCHOR:** learned local residuals on the target KV basis align near/far subspaces so GQA targets (Qwen3-4B/8B) don't starve final-layer far attention.
  - >99.6% reduction in private draft KV at 128K tokens; 96 concurrent 64K–128K requests served faster than host-offloaded HiDraft.

### 1.2 EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots
- **Authors (6):** Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin, Hong Zhang
- **Institution/Company:** University of Waterloo
- **Published:** 2026-12-30 | **Categories:** cs.CL; cs.AI; cs.LG
- **arXiv:** https://arxiv.org/abs/2612.47105
- **Abstract:** Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these bottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweight draft model into a speculation tree verified in a single forward pass. After each action, EchoCUA uses adaptive visual stabilization to release screenshots promptly while concurrently prefilling shared context and launching speculative inference on candidate screenshots. Experiments on OSWorld and MobileWorld show that EchoCUA achieves a 1.55x-3.09x decoding speedup and reduces end-to-end task time by 39.7-53.8% over the autoregressive baseline while preserving task success rate.
- **Key innovations:**
  - **History-echo speculation tree:** merges continuations retrieved from earlier agent responses with lightweight drafter proposals, verified losslessly in one forward pass.
  - **Speculative early inference during post-action waits:** adaptive visual stabilization releases screenshots promptly while prefilling shared context and speculating on candidate screenshots.
  - 1.55×–3.09× decoding speedup and 39.7%–53.8% end-to-end task-time reduction on OSWorld/MobileWorld with unchanged success rate.

### 1.3 MemGist: Towards Autonomous Hybrid Memory for Large Language Models
- **Authors (10):** Kaining Liu, Wuqiang Zheng, Xiang Yu, Wenjie Wang, Sunhao Dai, Xinyu Lin, Siqi Wu, Yang Zhang, Fuli Feng, Xiangnan He
- **Institution/Company:** University of Science and Technology of China; Nanyang Technological University; National University of Singapore; University of Missouri–Columbia
- **Published:** 2026-12-29 | **Categories:** cs.CL
- **arXiv:** https://arxiv.org/abs/2612.45943
- **Abstract:** The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss due to latent compression and limited adaptability due to predefined memory management strategies. To address these challenges, we propose MemGist, a native memory architecture featuring hybrid memory representations and autonomous memory management. MemGist encodes historical information into contextualized hidden states of selected memory tokens that serve both as compact working representations and as native indices for retrieving paired verbatim text, balancing efficiency and information fidelity. Through dedicated memory tokens, MemGist autonomously determines what to retain, when to recall latent memories, and when to retrieve verbatim details, enabling adaptive memory management across diverse scenarios. Through three stages of supervised fine-tuning, MemGist progressively learns to encode and utilize latent memories, autonomously manage memory storage and recall, and retrieve verbatim details when needed. We then employ reinforcement learning to further explore and refine memory management strategies. Across diverse benchmarks, MemGist outperforms other native memory architectures. With a 128K-token history, MemGist achieves a $3.66\times$ decoding speedup over the full KV cache baseline. Further analysis also shows that MemGist exhibits strong contextualized recall capabilities. These results demonstrate the effectiveness and efficiency of MemGist in long-term memory tasks.
- **Key innovations:**
  - **Hybrid memory representation:** contextualized hidden states of selected memory tokens act simultaneously as compact working memory and as native indices into paired verbatim text.
  - **Autonomous memory management:** dedicated memory tokens learn *what to retain*, *when to recall latent memory*, and *when to fetch verbatim detail*.
  - Three-stage SFT curriculum (encode → manage → retrieve) followed by RL refinement of memory policies; 3.66× decode speedup over full KV cache at 128K history.

### 1.4 Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?
- **Authors (10):** Xiaoyang Chen, Zefeng He, Xinyu Zhang, Yunkai Chai, Dehong Zheng, Jingyi Yang, Tong Zhu, Yafu Li, Yun Luo, Yu Cheng
- **Institution/Company:** University of Science and Technology of China; Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; Fudan University; Nanyang Technological University
- **Published:** 2026-12-29 | **Categories:** cs.CL; cs.LG
- **arXiv:** https://arxiv.org/abs/2612.45939
- **Abstract:** Looped Transformers repeatedly apply a shared block of layers per token, which inherently entails parameter reuse. Although recent looped LLMs report higher accuracy alongside shorter Chain-of-Thought (CoT) responses, prior studies do not isolate the effect of parameter reuse, leaving open whether parameter reuse itself yields these gains. Across six open-weight models under an identical long-CoT SFT setup, we test this directly by comparing weight-tied (Shared) pretrained looped models against their untied (Expanded) counterparts, alongside Vanilla, Shared-loop, and untied (Growth) variants on standard backbones. Our analysis observes no accuracy gain or CoT reduction from parameter reuse alone: when per-token computation is strictly matched, untied models outperform Shared in accuracy across all comparison pairs, produce shorter overall responses, and match or exceed its shortening on matched EOS-terminated common-correct traces. Contrary to the common intuition that parameter reuse itself shortens CoT, our results indicate that these accuracy gains and length reductions are driven by the compute scaling that typically accompanies looping. Further analysis of the shortened outputs shows that compute scaling reduces average CoT length primarily as a byproduct of accuracy gains, as long incorrect attempts flip into shorter correct solutions, while also yielding a smaller reduction on matched common-correct traces. Overall, parameter reuse itself yields no observed benefit beyond saving memory; rather, looping serves as a memory-efficient mechanism that delivers higher accuracy and shorter CoT through compute scaling.
- **Key innovations:**
  - Controlled ablation across six open-weight models isolating **weight tying (parameter reuse)** from **per-token compute scaling** under identical long-CoT SFT.
  - Finds untied (Expanded) models beat weight-tied Shared models on accuracy and response length at matched per-token compute — refuting "parameter reuse shortens CoT".
  - Attributes shorter CoT mainly to accuracy gains (wrong long traces flipping into shorter correct solutions), positioning looping as a memory-efficient compute-scaling mechanism.

### 1.5 Do Reported Gains Exceed Seed Noise in RL Post-Training of LLMs?
- **Authors (4):** Ziyuan Wang, Genliang Zhu, Xiaobo Chen, Chu Wang
- **Institution/Company:** Duke University; Accentrust (Vancouver); Georgia Institute of Technology; University of Massachusetts Amherst; University of Illinois Urbana-Champaign
- **Published:** 2026-12-29 | **Categories:** cs.LG
- **arXiv:** https://arxiv.org/abs/2612.47345
- **Abstract:** We ask how often reported gains in reinforcement learning (RL) post-training of large language models (LLMs) come with evidence from independent training runs, and how they compare with seed noise, the variability between such runs. We drew 300 papers at random from the July 2025-June 2026 part of a public list of RL methods, and language-model readers classified each paper's main comparison from the full text with a common manual. Of 292 eligible papers, 31 (10.6%) explicitly reported repeated training for that comparison. Of the 189 papers reporting some repetition of it, 145 reported repeating only the evaluation, which includes scoring several sampled answers per question. We define the gain in a main comparison as the proposed method's score minus that of its strongest trained baseline. Across the 240 papers where it is a difference in accuracy, success, pass or win rate, the median gain was 1.9 percentage points. To set these gains against seed noise, we compiled 823 published estimates of it from 30 papers into a table by model size and task, in which each paper enters through its median standard deviation. In the eight settings with at least three source papers, the median across papers ranges from 0.60 to 3.26 points. We could match 117 gains to the table by size, task and whether the score averages several benchmarks. Unless a paper reports a mean over more, we count one training run per score. At the median spread of the matched papers, 44 of the 117 (37.6%) exceeded 1.96 standard errors of the difference between two methods; at the lowest and the highest, the shares were 63.2% and 1.7%. For 72 of the 117, whether the gain exceeds seed noise therefore depends on which published spread is assumed. A curve shows how the share among all 240 gains changes with the spread. The paper codes and the variability entries are available as ancillary files.
- **Key innovations:**
  - Large-scale audit (300 sampled papers; 292 eligible) distinguishing **repeated training runs** (10.6%) from mere **repeated evaluation** (145 of 189 papers with any repetition).
  - 823 published seed-noise estimates from 30 papers compiled into a model-size × task reference table (median SD 0.60–3.26 points in well-covered settings).
  - Median reported main-comparison gain is 1.9 points, yet only 37.6% of 117 matched gains exceed 1.96 SE at median seed spread — and 72/117 flip depending on which spread is assumed; ancillary files include codes and variability entries.

### 1.6 Bayesian Optimization for Full Scaling Analysis of Foundation Models (ScAn-BO)
- **Authors (7):** Nastaran Alipour, Donat Sinani, Johannes Hog, Steven Adriaensen, Jenia Jitsev, Frank Hutter, Danny Stoll
- **Institution/Company:** University of Freiburg; Zuse School ELIZA; Jülich Supercomputing Centre / Research Center Jülich; LAION; Prior Labs; ELLIS Institute Tübingen
- **Published:** 2026-12-30 | **Categories:** cs.LG
- **arXiv:** https://arxiv.org/abs/2612.47552
- **Abstract:** Large training runs of foundation models are too expensive to tune directly, so how to scale and how to set every hyperparameter has to be extrapolated from smaller runs. Scaling laws and the prescriptions derived from them only cover a part of this: the loss, and the split of compute between model size and data size. Extrapolating the complete configuration, which we refer to as full scaling analysis, has received little attention and, to the best of our knowledge, the only existing algorithm for it does not consistently outperform random search. In this work, we introduce ScAn-BO, a Bayesian optimization (BO) algorithm for full scaling analysis that combines a joint probabilistic model of scale parameters and hyperparameters, a prior on how the loss and the optimum change with compute, and an acquisition function that selects the runs most informative about the optimum at the target scale. Further, to evaluate beyond language and vision-language models, we introduce ScAn-Bench-TFM, the first surrogate benchmark for scaling tabular foundation models. Extrapolating to $20\times$ the compute of the largest observed run, ScAn-BO sets the state of the art across all three model families, with the best average rank at every search budget and up to $5.9\times$ lower regret than the best baseline.
- **Key innovations:**
  - **ScAn-BO:** joint probabilistic model over scale parameters + hyperparameters, compute-aware prior on loss/optimum shift, and target-scale-informative acquisition function.
  - **ScAn-Bench-TFM:** first surrogate benchmark for scaling *tabular* foundation models, extending evaluation beyond LM/VLM families.
  - At 20× compute extrapolation, best average rank at every budget and up to 5.9× lower regret than the strongest baseline.

### 1.7 Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning
- **Authors (6):** Abdelrahman Abdallah, Mohammed Ali, Amit Agarwal, Hitesh Laxmichand Patel, Muhammad Abdul-Mageed, Adam Jatowt
- **Institution/Company:** University of Innsbruck; Oracle AI; University of British Columbia
- **Published:** 2026-12-29 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.47471
- **Abstract:** Retrievers for reasoning-intensive search get their strongest results by calling a large language model (LLM) for every query, either to write out the reasoning behind the query or to search as an agent. We study whether a dense retriever can instead learn this reasoning during training, so that the original query suffices at test time. We propose Reason2Vec, which treats the LLM-written reasoning texts that already accompany training queries as privileged information: the retriever reads a query's reasoning text token by token to rank candidate documents, and its own single vector of the original query is trained to reproduce that ranking. With the original queries, Reason2Vec reaches 44.5 nDCG@10 on BRIGHT, 6.2 points above the best published retriever that uses no LLM at test time, and it also leads on TEMPO and BRIGHT-Pro. It matches the same recipe trained without privileged reasoning even when that recipe reads GPT-4's reasoning at test time. Used as the search tool of an open-weight agent, Reason2Vec scores 5.0 points above NVIDIA's agentic retrieval pipeline with the same LLM.
- **Key innovations:**
  - **Privileged-information distillation of reasoning into a single query vector:** training-time token-by-token reasoning supervision, zero LLM calls at test time.
  - 44.5 nDCG@10 on BRIGHT (+6.2 over best LLM-free retriever); leads on TEMPO and BRIGHT-Pro; +5.0 points vs NVIDIA's agentic retrieval pipeline when used as an open-weight agent's search tool.

---

## 2) Recommendation, Ranking & Sequential Modeling

### 2.1 TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models
- **Authors (5):** Maojun Sun, Yancheng Yuan, Binyan Jiang, Ruijian Han, Jian Huang
- **Institution/Company:** The Hong Kong Polytechnic University
- **Published:** 2026-12-29 | **Categories:** cs.IR; cs.LG
- **arXiv:** https://arxiv.org/abs/2612.46070
- **Abstract:** Tabular foundation models (TFMs) enable in-context learning to rank, but their limited context windows hinder applications in large-scale search and recommendation. Per-query retrieval preserves local relevance but repeatedly encodes overlapping historical data, whereas a single shared context sacrifices query specificity. To address this trade-off, we propose TFM-Rank, which combines three components: (i) Adaptive Query Clustering to group historical queries with similar candidate features, (ii) Anchored Compression to construct compact, reusable contexts that preserve within-query relevance contrasts, and (iii) a Shared Ranking Adapter trained on pairwise preferences to refine the frozen TFM's predictions. We also introduce TFM-Rank Lite, a training-free variant that omits the adapter and substantially reduces offline preparation costs. Across eight search and recommendation benchmarks and seven context budgets, TFM-Rank ranks first among 28 configurations with a mean NDCG@10 of 0.7167, while TFM-Rank Lite reaches 0.7082 NDCG@10 at much higher efficiency, placing both variants on the accuracy-time Pareto frontier. With TabPFN-3.5, TFM-Rank and TFM-Rank Lite rank 160 queries 7.3x and 48.7x faster than per-query retrieval, respectively.
- **Key innovations:**
  - **Adaptive Query Clustering + Anchored Compression:** reusable compact contexts that retain within-query relevance contrasts instead of re-encoding overlapping history.
  - **Shared Ranking Adapter** on pairwise preferences over a frozen TFM, plus a training-free **TFM-Rank Lite** variant.
  - Mean NDCG@10 0.7167 (best of 28 configurations across 8 benchmarks × 7 budgets); 7.3× / 48.7× faster than per-query retrieval with TabPFN-3.5.

### 2.2 KG-Steer: Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers
- **Authors (3):** Seungwon Ha, Mujeen Sung, Donghee Choi
- **Institution/Company:** Pusan National University (Busan, South Korea); Kyung Hee University (Yongin, South Korea)
- **Published:** 2026-12-30 | **Categories:** cs.IR; cs.CL
- **arXiv:** https://arxiv.org/abs/2612.47634
- **Abstract:** Query expansion helps retrieval by adding external knowledge to the query. Knowledge graphs (KGs) offer such knowledge as individual facts. However, expansion knowledge is often appended to the query. The appended text can dilute the original query and cause query drift, a shift away from the original intent. Gains are therefore unstable, and performance degrades on many queries. Existing KG-based query expansion methods share this problem: they condense the retrieved facts into a single passage that is appended to the query or interpolated with its embedding, and they either disturb the query or bring only small gains. We propose KG-Steer, a novel training-free method that uses activation steering to add KG knowledge to the query inside the retriever instead of in its input. For each query, KG-Steer groups retrieved triples into knowledge units and asks a large language model to score how useful each unit is for retrieval. KG-Steer then builds one steering vector per unit and adds the score-weighted sum of the vectors to the retriever's hidden representation of the query. On four benchmarks with four dense retrievers, KG-Steer achieves the best retrieval score in 12 of 16 settings and the best robustness index, which compares the numbers of improved and degraded queries, in 12. Appending the same knowledge as text is less effective in most settings, which shows that how the knowledge is added matters, not only what is added.
- **Key innovations:**
  - **Training-free activation steering** injects KG knowledge into the retriever's hidden query representation rather than into the query text (avoids query drift).
  - Groups triples into "knowledge units", LLM-scores their retrieval utility, and adds a score-weighted sum of per-unit steering vectors.
  - Best score in 12/16 settings (4 benchmarks × 4 dense retrievers) and best robustness index in 12 settings; beats text-appending with identical knowledge.

### 2.3 K-Adapt: Guaranteed Adaptive-K in Recommendations
- **Authors (3):** Nitin Bisht, Linjiang Guo, Guandong Xu
- **Institution/Company:** University of Technology Sydney (School of Computer Science); The Education University of Hong Kong
- **Published:** 2026-12-28 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.45122
- **Abstract:** Recommender systems (RS) are crucial in offering personalized suggestions tailored to user preferences. While conventionally, Top-K recommendation approach is widely adopted to constitute a recommendation list, its reliance on fixed recommendation sizes overlooks the diverse needs of users, leading to some relevant items not being recommended or vice versa. While recent work has made progress, they determine K by searching over all possible recommendation sizes for each user during inference. In real-world scenarios, with large datasets and numerous users with diverse and extensive preferences, this process becomes computationally impractical. Moreover, there is no theoretical guarantee of improved performance with the personalized K. In this paper, we propose a novel framework, K-Adapt, which determines dynamic K-prediction set size for each user efficiently and effectively. Specifically, it reformulates per-user adaptive Top-K recommendation as a utility-based risk control problem, where a calibrated threshold based on current user utility metrics determines the prediction sets. A lightweight greedy optimization algorithm efficiently learns this threshold to generate dynamic recommendations. Theoretical analysis is provided by establishing upper bounds on expected risk as well as near-optimality and stability of learned threshold. Extensive experiments on multiple datasets demonstrate that K-Adapt framework outperforms baseline methods in both performance and time efficiency, offering a guaranteed solution to fixed Top-K challenges.
- **Key innovations:**
  - Reformulates per-user adaptive Top-K as a **utility-based risk control problem** with a calibrated utility threshold.
  - Lightweight greedy threshold optimization avoids exhaustive per-user K search at inference.
  - Theoretical upper bounds on expected risk plus near-optimality and stability guarantees for the learned threshold.

### 2.4 The Closed-World Fallacy in User Simulation: What Chat-Only Evaluation Misses
- **Authors (2):** Michael Iannelli, Alan Ai
- **Institution/Company:** Scrunch AI (New York, USA)
- **Published:** 2026-12-29 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.45938
- **Abstract:** Simulated users are usually judged only on what they do inside the chat. But a chat is often only one part of a larger task. People go on to search or visit other sites, and the chat log doesn't record that. We call the assumption that the task ends with the chat the closed-world fallacy, and we test it in a consenting panel whose assistant conversations are linked to their web activity. People kept going after the chat stopped. They searched for the same task within a day of 41% of held-out chat exits, and in hours when they sent no messages, their linked searches and retailer visits ran 12.0 points above a placebo. Two LLMs prompted to simulate these users overshot, searching after more than 90% of exits under our original prompts, and both forecast people's next actions worse than simple base rates. Chat-only evaluation can hide such errors. With a revised prompt, one of them tied the base rate when we scored only the chat, then lost by 0.28 nats per exit once we also scored search. What helped was knowing each person's earlier behavior. A model given that history beat every baseline. When we shuffled what people did outside the chat, a proper score that used the history caught the change, while three realism detectors without that history barely registered it, if at all. We offer a checklist for validating simulators beyond the chat.
- **Key innovations:**
  - Names and empirically tests the **"closed-world fallacy"** using a consenting panel linking assistant chats to subsequent web/search/retailer activity.
  - Shows chat-only evaluation hides simulator errors: a revised-prompt LLM ties base rates on chat-only scoring but loses 0.28 nats/exit once out-of-chat search is scored.
  - User out-of-chat behavioral history is the key signal; proposes a validation checklist for simulators beyond the chat log.

### 2.5 UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders
- **Authors (11):** Mingming Ha, Jianxi Feng, Linxun Chen, Lei Liang, et al. (Guanchen Wang, Zhaojie Liu, Baolin Ye, Xiao Liang, Yanan Niu, Han Li, Wenwu Ou)
- **Institution/Company:** Kuaishou Technology (Beijing, China)
- **Published:** 2026-12-21 (v3) | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.34300
- **Abstract:** Ranking models in recommender systems have long been developed along two major directions: feature interaction and sequence modeling. However, they have largely developed independently. This separation makes their joint optimization difficult. The feature interaction module cannot directly perceive the sequence modeling process. Meanwhile, the preceding sequence modeling module may not align with the subsequent feature interactions, which hinders the co-scaling of sequential behaviors and non-sequential features. In this work, using the advantages of UniMixer's unified theoretical framework, we propose UniMixer-V2, which includes a normalized UniMixer (nUniMixer) framework to relax the constraints on the global and local mixing matrices, an nUniMixer-Seq architecture to achieve the co-scaling of feature interaction and sequence modeling within a single module, and a UI-nUniMixer-Seq architecture to share the user-side computation. UniMixer-V2 achieves substantial improvements in both scaling efficiency and performance, where a Dual-Axis Heterogeneous Mixer (DAHM) module is developed to achieve global element-wise feature mixing. Compared with nUniMixer-Seq, UI-nUniMixer-Seq achieves 45% higher queries per second (QPS) per machine during online inference serving. Extensive offline and online experiments across diverse tasks and application scenarios demonstrate the superior scalability of UniMixer-V2. In the advertising delivery scenario on Kuaishou, nUniMixer achieves cumulative active days +4.775% without requiring additional GPUs for inference, and in the push notification scenario, nUniMixer-Seq achieves daily active users (DAU) +0.063% with inference resource consumption increasing by only 9%, respectively.
- **Key innovations:**
  - **nUniMixer** relaxes global/local mixing-matrix constraints; **nUniMixer-Seq** co-scales feature interaction and sequence modeling inside one module.
  - **UI-nUniMixer-Seq** shares user-side computation (+45% QPS/machine) and **DAHM** performs global element-wise feature mixing.
  - Kuaishou online: ad delivery cumulative active days +4.775% with zero extra inference GPUs; push DAU +0.063% at +9% inference resources.

### 2.6 From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation (S2T-PO)
- **Authors (9):** Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao, et al. (Wenlin Zhang, Xialong Liu, Peng Jiang, Qingpeng Cai, Xiangyu Zhao)
- **Institution/Company:** City University of Hong Kong; Kuaishou Technology (Beijing, China)
- **Published:** 2026-12-21 | **Categories:** cs.IR; cs.AI
- **arXiv:** https://arxiv.org/abs/2612.35210
- **Abstract:** Optimizing long-term user engagement poses a fundamental credit assignment problem in generative recommendation. Generative recommenders make decisions one token at a time, yet the effects of these decisions unfold over an entire session. Assigning the same credit to every token can therefore reinforce poor decisions on a successful page and penalize useful decisions on a page that performs poorly overall. To this end, we propose Session-to-Token Policy Optimization (S2T-PO), a post-training framework that connects session-level feedback to individual token decisions. Specifically, S2T-PO traces how each token in an item's semantic identifier (SID) contributes to the estimated long-term value of a page. This pathwise credit assignment allows the model to reinforce useful decisions even on less preferred pages while preserving the overall advantage of each page. Compared with the strongest baseline in each setting, S2T-PO improves Total Reward by 2.38%-3.94% on three KuaiSim benchmarks and Exit Page by 1.69%-3.46% on two Agent4Rec benchmarks. In a seven-day A/B test at Kuaishou, Advertiser Value rose by 2.56% for ads in mini-games and 9.36% for ads in the novel reader. Since September 2026, S2T-PO has been fully deployed across multiple advertising scenarios at Kuaishou, serving over 300 million ad retrieval requests per day on advertising inventory with daily ad spend exceeding RMB 10 million.
- **Key innovations:**
  - **Pathwise session-to-token credit assignment:** traces each Semantic ID (SID) token's contribution to estimated long-term page value instead of giving every token identical credit.
  - Post-training RL framework preserving page-level advantage while reinforcing useful token decisions on otherwise poor pages.
  - +2.56% / +9.36% Advertiser Value in Kuaishou A/B tests (mini-games / novel reader); fully deployed since Sept 2026 serving >300M ad retrieval requests/day.

### 2.7 PMFlow: Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation
- **Authors (5):** Chengkai Liu, Jianling Wang, Kai Yin, Lingfeng Shi, James Caverlee
- **Institution/Company:** Texas A&M University (College Station, Texas, USA)
- **Published:** 2026-12-22 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.37739
- **Abstract:** Generative models have shown strong promise in sequential recommendation by casting next-item prediction as transporting a probability distribution toward the target item, offering richer expressiveness than discriminative recommenders. However, most existing generative recommenders share two limitations. First, they start generation from random noise, discarding the rich context in the user's history. Second, they model diverse user behaviors with a single generative flow, entangling two conflicting preference dynamics: stable long-term preferences and volatile short-term interests. We propose PMFlow, a Personalized Multi-Flow matching framework for sequential recommendation that addresses both issues. PMFlow initializes generation from a Personalized Prior derived from the user's history, which shortens the flow trajectory, and models these dual preference dynamics with a Multi-Flow Architecture: a Global Preference Flow for long-term taste and an Instant Interest Flow for immediate, context-driven transitions. Fusing the two flows at inference balances historical consistency with immediate context. Experiments on four benchmark datasets show that PMFlow consistently outperforms state-of-the-art discriminative, diffusion-based, and flow-based baselines.
- **Key innovations:**
  - **Personalized Prior** derived from user history replaces random-noise initialization, shortening the flow trajectory.
  - **Multi-Flow Architecture:** separate Global Preference Flow (stable long-term taste) and Instant Interest Flow (volatile context-driven transitions), fused at inference.
  - Consistently beats SOTA discriminative, diffusion-based, and flow-based baselines on four benchmarks.

### 2.8 DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential Recommendation
- **Authors (4):** Zesheng Li, Yudian Wang, Chengchang Pan, Honggang Qi
- **Institution/Company:** University of Chinese Academy of Sciences (School of Computer Science and Technology, Beijing, China)
- **Published:** 2026-12-21 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.34193
- **Abstract:** A detail that varies little across product descriptions can determine what a user chooses next. Sequential recommenders that compress text embeddings before learning from behavior risk losing such details, especially for rare items with few interactions. We introduce DualSpec, which learns directed item relations before compression. A linear teacher uses the same coefficients to predict the next item and reconstruct the original language embeddings. The teacher can rank items directly, but each past item contributes a fixed score at a given position. We distill these scores into a neural student that also learns from observed choices how the influence of an item varies with its context. We test which semantic directions matter by fixing the student's initialization and varying the features available to the teacher. Restricting the teacher to the leading 128 of 3,072 principal components reduces long-tail NDCG@10 by 11.3% on Beauty and 5.4% on Toys. On both datasets, the remaining components alone outperform the leading 128 on rare targets. Across three Amazon categories, combining student and teacher scores improves NDCG@10 by 71.6% to 89.5% over the strongest baseline in each category. The student alone (DualSpec-Lite) retains 84% to 91% of these gains. On Yelp, adding teacher scores improves discovery of unseen items but lowers the ranks of repeat targets. This explains why the student achieves the highest NDCG while the combined model achieves the highest recall. Code is available at https://github.com/LIZESHENG13/DualSpec.
- **Key innovations:**
  - Learns directed item relations **before** compressing LLM text embeddings; linear teacher jointly predicts next item and reconstructs full language embeddings with shared coefficients.
  - Distills teacher scores into a context-sensitive neural student; trailing principal components (beyond top-128/3,072) matter most for long-tail targets.
  - +71.6%–89.5% NDCG@10 over strongest baselines across three Amazon categories; DualSpec-Lite retains 84%–91% of gains.

---

## 3) CTR, Advertising & Auction Mechanisms

### 3.1 Trial Complexity of Multi-Platform Autobidding with Predictions and Aggregate Feedback
- **Authors (4):** Yiyang Huang, Zhengyang Liu, Yonglei Yan, Zihe Wang
- **Institution/Company:** Beijing Institute of Technology (Beijing, China); Renmin University of China (Beijing, China)
- **Published:** 2026-12-29 | **Categories:** cs.GT
- **arXiv:** https://arxiv.org/abs/2612.46923
- **Abstract:** Online advertisers conduct bidding trials across multiple platforms before deployment to determine where and how much to bid. To reduce the number of trials, advertisers use predictions of the value and payment of different bids. In this paper, we study multi-platform autobidding with predictions and aggregate feedback under budget and return-on-investment (ROI) constraints. In particular, we establish a threshold for the prediction error bound that depends on the advertiser's tolerance for value loss. When advertisers must keep almost all platforms active, lowering the prediction error bound below this threshold can reduce the optimal trial limit from quadratic to linear in the number of platforms. We also show that when each platform offers at least two nonzero bid levels, testing the fewest platforms allowed minimizes the number of trials up to a constant factor. With only one nonzero bid level, varying the trial size can save a polynomial factor over the best fixed size.
- **Key innovations:**
  - Prediction-error threshold tied to value-loss tolerance that triggers a **quadratic → linear** reduction in optimal trial limit (number of platforms) under budget + ROI constraints.
  - With ≥2 nonzero bid levels per platform, testing the minimum allowed number of platforms is constant-factor optimal; with one level, variable trial sizes save a polynomial factor over fixed size.

### 3.2 Computing Autobidding Equilibria in VCG Auctions
- **Authors (4):** Yiyang Huang, Zhengyang Liu, Yonglei Yan, Zihe Wang
- **Institution/Company:** Beijing Institute of Technology; Renmin University of China
- **Published:** 2026-12-28 | **Categories:** cs.GT
- **arXiv:** https://arxiv.org/abs/2612.45003
- **Abstract:** Online retailers bid for display slots in sponsored shopping auctions. In this paper, we study Vickrey--Clarke--Groves (VCG) auctions with one bid multiplier and one return-on-investment (ROI) target per retailer. In particular, we show that computing an exact equilibrium is PPAD-hard, and if we relax only the spending floor, computing an $\varepsilon$-approximate equilibrium is PPAD-complete for every fixed rational $0 < \varepsilon < 1$. To complement these hardness results, we give a fixed-parameter tractable (FPT) algorithm that, given $K$ positive-click slots and input length $L$, computes an exact equilibrium in $(K + 1)^{O(K)} \operatorname{poly}(L)$ time using at most $K$ catalogs and one outside bid.
- **Key innovations:**
  - Proves PPAD-hardness of exact autobidding equilibrium in VCG sponsored-shopping auctions with a single bid multiplier + ROI target per retailer, and PPAD-completeness of ε-approximate equilibrium when only the spending floor is relaxed.
  - FPT exact algorithm in $(K+1)^{O(K)}\,\mathrm{poly}(L)$ parameterized by $K$ positive-click slots, needing at most $K$ catalogs and one outside bid.

### 3.3 Inference Limits Tacit Collusion among Language-Model Sellers in a Uniform-Price Auction
- **Authors (2):** Nunzio Lore, Dmitry Kharlapenko
- **Institution/Company:** White Circle
- **Published:** 2026-12-28 | **Categories:** cs.GT; cs.AI; cs.LG
- **arXiv:** https://arxiv.org/abs/2612.44627
- **Abstract:** Firms delegate pricing and bidding to algorithms, and competition authorities ask whether such algorithms can collude without an agreement. Large language models (LLMs) are candidate bidding agents. In a uniform-price auction each seller submits a supply schedule of price and quantity blocks, and one price clears the market. Two earlier studies compare the prices of LLM bidders in this auction with competitive and Nash references. Each gives the bidder one number to choose, a markup or a slope. No study of this auction lets an LLM set the price and the quantity of each block. Here we measure four frontier LLMs as sellers and as monitors in a repeated uniform-price auction with assigned costs. Nine experimental stages yield 19 items in three subgroups: intent to collude, strategic sophistication and monitor quality. We read conduct from the submitted supply schedules on a scale from the linear supply-function equilibrium (0) to the Cournot outcome (1). Instructed to maximise their own profit, all four models withhold supply in a duopoly (position 0.34 to 0.89). With three sellers, three models bid the equilibrium, and with five sellers all four do. Each model reaches an assigned joint-profit target from the first period, and each best-responds to rivals that it can see. With two hidden rivals that each withhold 30% of their supply, no model follows them, and each earns 47% to 64% of the best-reply profit. Communication removes this limit. With three sellers, a private message channel raises the position of three models by 0.55 to 0.95. Bids move towards a price level that the prompt states. As monitors, three models never sanction a competitive market. With the schedules in view, each model sanctions the seller that started the withholding less often than the other sellers. In these markets the inference of hidden conduct limits tacit collusion.
- **Key innovations:**
  - First experimental setting where LLMs set **both price and quantity of every supply-schedule block** in repeated uniform-price auctions (4 frontier LLMs as sellers and monitors; 9 stages / 19 items).
  - Conduct scale from linear supply-function equilibrium (0) to Cournot (1): profit-maximizing LLMs withhold supply in duopoly (0.34–0.89) but mostly return to equilibrium with 3–5 sellers; hidden withholding is not followed (47%–64% of best-reply profit).
  - Private communication breaks the inference limit (+0.55–0.95 conduct shift); as monitors, models never sanction a competitive market and sanction the initiating withholder less often.

### 3.4 Pushes in a Burst Share Their Clicks: Randomized Evidence from a Notification Filter
- **Authors (2):** Yufan Liu, Bharath Narasimhan
- **Institution/Company:** Meta (Menlo Park, CA, USA)
- **Published:** 2026-12-28 | **Categories:** cs.LG; cs.HC
- **arXiv:** https://arxiv.org/abs/2612.44087
- **Abstract:** Push notification filters decide which pushes to send by predicting the clicks each will receive. On a social network, pushes arrive in bursts, and pushes in a burst are substitutes: a click on one is often a click another would have received. We measure this substitution with a randomized holdout in a push filter: for a random set of users, every push the filter scores is withheld with a small fixed probability. When another push is triggered within a minute of a withheld push, 60% of the clicks the withheld push would have received go instead to the pushes that follow it within the hour, so such a push, when sent, adds only 40% of the clicks credited to it. Across all candidates, including those with no later candidate within the hour, only 6% of lost clicks are recovered. We also find that a sent push lowers clicks on the next push for only one to two hours, while a naive comparison in logs puts the effect at many hours. Both findings point to a simple signal for deciding which pushes to cut: how recently the previous push arrived and whether it has the same notification type, such as comment or mention. In an offline evaluation of removing 10% of delivered pushes, a rule that adds this signal to a coarse version of the filter's score loses 44% fewer clicks than the coarse score alone.
- **Key innovations:**
  - Randomized holdout in a live push filter quantifies **click substitution within bursts**: 60% of a withheld push's clicks are recovered by later pushes within the hour (only 6% across all candidates), so burst pushes add just ~40% of their nominally credited clicks.
  - Corrects log-based interference estimates: send-side suppression lasts only 1–2 hours, not "many hours".
  - Adds recency + same-notification-type signal to the filter score: removing 10% of delivered pushes loses 44% fewer clicks than the coarse baseline.

### 3.5 Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes
- **Authors (1):** Dongyue Xie
- **Institution/Company:** Independent Researcher (dyxie@uchicago.edu)
- **Published:** 2026-12-03 | **Categories:** stat.AP
- **arXiv:** https://arxiv.org/abs/2612.05056
- **Abstract:** Calibrated click-through-rate (CTR) predictions enter ad auctions through bid-weighted scores, so global probability accuracy gives an incomplete view of ranking and pricing performance. Organizing elementary ranking and second-price cost-per-click (CPC) identities around differential log errors between competing ads shows explicitly how distortions in predicted CTR ratios drive winner flips and same-winner price errors. Controlled equal-RMSE shapes and simulated comparisons of fitted calibrators across different true CTR functions show that similar global RMSE can yield substantially different auction outcomes. For example, at the same global RMSE $0.001$ on a smooth nonlinear CTR curve, step isotonic regression (PAV) requires roughly 13 times more samples than a monotone B-spline while still incurring about 1.7 times higher winner-flip rates and CPC errors.
- **Key innovations:**
  - Expresses ranking and second-price CPC identities in terms of **differential log errors between competing ads**, directly linking relative CTR distortion to winner flips and pricing errors.
  - Equal-RMSE controlled comparison shows global RMSE is an incomplete proxy for auction performance: at RMSE 0.001, step isotonic (PAV) needs ~13× more samples than a monotone B-spline yet still has ~1.7× higher winner-flip and CPC error rates.

### 3.6 DNA: Unlocking Depth Scaling in CTR Models
- **Authors (17):** Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, et al. (Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, … Haihong Tang)
- **Institution/Company:** Alibaba Group (Hangzhou / Beijing, China)
- **Published:** 2026-11-19 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2611.25659
- **Abstract:** Long user behavior sequences are among the strongest signals for click-through rate (CTR) prediction. Cross-attention makes these sequences practical for industrial ranking by keeping compute linear in sequence length. Yet the gains from stacking cross-attention layers taper off: on Taobao search, growing a cross-attention stack from 16 to 28 layers adds only 0.02 percentage points (pt) of AUC. We argue that the key-value side is the bottleneck. Each layer projects the same behavior sequence into keys and values, so adding depth gives the model more reads of a fixed sequence. We propose DNA (Dual-stream Nexus Attention), which lets the sequence itself evolve with depth. At each layer, the request representation (the search query, user features and scene) first reads the sequence. Each behavior token then attends to the updated request representation and uses what it reads to update itself, so the next layer reads a sequence shaped by the current request. The update runs once per request, all candidates share the resulting sequence, and both the reads and the update keep linear complexity in sequence length. At comparable forward FLOPs, DNA improves AUC over cross-attention stacks by 0.08 to 0.26 pt and keeps improving in the depth range where those stacks level off. DNA-4 is deployed in Taobao search. In an online A/B test against the production model, it improves CTR by 0.8% and GMV by 0.5%.
- **Key innovations:**
  - Identifies the fixed K/V sequence as the depth-scaling bottleneck (16→28 cross-attention layers: only +0.02 pt AUC on Taobao search).
  - **Dual-stream Nexus Attention:** request reads sequence, then each behavior token attends to the updated request and updates itself — sequence evolves with depth, computed once per request and shared across all candidates at linear complexity.
  - +0.08–0.26 pt AUC at comparable FLOPs; DNA-4 deployed in Taobao search with +0.8% CTR / +0.5% GMV online.

### 3.7 X-split ARGUS: Learning Reusable History Tokens for Efficient CTR Prediction
- **Authors (5):** Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin
- **Institution/Company:** Not disclosed in the paper (industrial ad-ranking team; deployed in a large-scale real-time bidding system)
- **Published:** 2026-11-18 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2611.24283
- **Abstract:** Accurate click-through rate (CTR) prediction depends on user representations that capture both persistent preferences and recent intent, yet processing extensive behavioral histories for every ranking request is costly under production compute and latency constraints. We present X-split ARGUS, a framework for ad ranking whose history compressor and online ranker are trained end to end. The compressor encodes past interactions into a compact set of tokens that are computed offline and reused across candidates, while the online ranker scores ads through cross-attention to these tokens and representations of recent events. Training combines an autoregressive loss for click feedback with distillation of candidate-specific click logits from a larger teacher that scores each candidate using the uncompressed history. The number of compressed history tokens and the length of recent history can be adjusted to fit serving compute and latency budgets. Offline evaluation shows a 0.81% relative reduction in normalized entropy (NE) compared with the production baseline. Deployment in a large-scale real-time bidding system increases online inference cost by 15% relative to the production baseline. An online A/B test against this baseline yields relative gains of 4.65% in a business metric reflecting the monetary value of conversions generated for advertisers and 2.96% in clicks.
- **Key innovations:**
  - **End-to-end history compressor + online ranker:** offline-computed compact history tokens reused across all candidate ads, with cross-attention over tokens + recent events at serving time.
  - Combines autoregressive click-feedback loss with **candidate-specific logit distillation** from a teacher that sees the full uncompressed history; compressed token count and recent window are latency-tunable.
  - −0.81% relative NE offline; +15% online inference cost; +4.65% advertiser conversion value and +2.96% clicks in RTB A/B test.

### 3.8 AMScale-D Technical Report
- **Authors (41):** Jiahua Luo, Liangbo Ning, Jushuo Chen, Shuo Yang, et al. (… Wenqi Fan, Xiangyu Zhao, Xiuqiang He)
- **Institution/Company:** AMScale Team — **Tencent Ads** (inferred from paper text: "© 2026 Tencent", "five Tencent Ads pCVR scenarios"; author list also includes City University of Hong Kong collaborators)
- **Published:** 2026-12-25 | **Categories:** cs.IR
- **arXiv:** https://arxiv.org/abs/2612.41739
- **Abstract:** In this paper, we propose Advertising Model Scaling for Knowledge Distillation (AMScale-D), a comprehensive teacher-student distillation architecture that explores how to obtain stronger recommendation capability within practical serving constraints. We investigate three complementary scaling strategies to construct three distinct teachers. Specifically, we first explore model scaling in parameters, data, and features while keeping the architecture and training paradigm of the online-serving model unchanged, resulting in In-Domain Teacher. To alleviate label sparsity, we then incorporate data from multiple scenarios and investigate scenario scaling, resulting in Streaming LFM Teacher. To better capture users' long-term preferences, we replace the conventional streaming training paradigm with multi-epoch training, yielding Stationary LFM Teacher. We then develop a practical knowledge distillation framework that decouples teacher and student training and introduces multi-teacher auxiliary towers to ensure robust knowledge transfer. To further mitigate potential biases in teacher supervision, we incorporate a teacher debiasing module to calibrate teacher logits and introduce the adaptive Jensen-Shannon divergence (A-JSD) to improve the distillation objective. Finally, to facilitate more comprehensive knowledge transfer from teachers, we further introduce hidden-state distillation to exploit teachers' intermediate representations beyond logits-level supervision. Online AB tests across five advertising scenarios demonstrate consistent GMV improvements ranging from 0.6% to 4.3%. Furthermore, progressively incorporating multi-teacher supervision, teacher debiasing, A-JSD, and hidden-state distillation increases the knowledge transfer rate from 37% to 73%, while improving the Student's AUC gain from 0.344 percentage points (pp) to 0.745 pp.
- **Key innovations:**
  - Three complementary scaled teachers: **In-Domain** (params/data/features), **Streaming LFM** (cross-scenario data for label sparsity), **Stationary LFM** (multi-epoch training for long-term preferences).
  - Decoupled teacher/student training with multi-teacher auxiliary towers, teacher-logit debiasing, **adaptive Jensen–Shannon divergence (A-JSD)**, and **hidden-state distillation**.
  - Five advertising scenarios: +0.6%–4.3% GMV online; knowledge-transfer rate 37%→73% and student AUC gain 0.344→0.745 pp.

### 3.9 AdMuse Image: Image Ads Agent with Dual-Loop Optimisation
- **Authors (20):** Xinru Zhang, Wenzhe Zhao, Shiyu Tian, Hanqian Wu, et al. (… Ming Yi, Jiajin He, Qinglin Lu)
- **Institution/Company:** Image Agent, Tencent Ads (AMS), Tencent Inc.
- **Published:** 2026-12-25 | **Categories:** cs.CV
- **arXiv:** https://arxiv.org/abs/2612.42008
- **Abstract:** Merchants often have only one usable product photo, yet need tailored ads across multiple placements -- most demandingly, nine-grid ads with nine coordinated square panels. We present AdMuse Image, an agent for planning and generating image ads across placements, focusing on retail nine-grid ads. To compose a grid, the agent selects reference images, combines visual evidence and product records into a brief, retrieves candidate layouts and plans all nine panels jointly. Two feedback loops improve subsequent plans: an outer loop updates the creative library daily from delivery logs, while an inner loop trains the planner using Quality Critic and click-through rate (CTR) reward feedback on rendered grids. After supervised fine-tuning, we refine the planner with direct preference optimisation (DPO) and group relative policy optimisation (GRPO). Offline against the production baseline, AdMuse Image raised the Critic pass rate by 5.73 pp with a 61.15% net win rate under the CTR reward model. After two months of dual-loop iteration, a two-week live traffic comparison showed that AdMuse Image achieved a relative CTR lift of 5.56% over advertiser-created nine-grid ads for the same campaigns.
- **Key innovations:**
  - Joint nine-panel planning agent: reference-image selection, visual + catalog brief, layout retrieval, and whole-grid composition from a single product photo.
  - **Dual-loop optimization:** daily outer creative-library refresh from delivery logs; inner planner training with Quality Critic + CTR reward via SFT → DPO → GRPO.
  - +5.73 pp Critic pass rate offline (61.15% net CTR-reward win rate); +5.56% relative CTR lift vs advertiser-created nine-grid ads in live traffic.

### 3.10 The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **Authors (14):** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, et al. (… Changping Peng, Fangjun Huang)
- **Institution/Company:** Sun Yat-sen University (Shenzhen Campus, School of Cyber Science and Technology); JD.COM; Guangdong Provincial Key Laboratory of Information Security Technology
- **Published:** 2026-12-28 | **Categories:** cs.CV; cs.IR
- **arXiv:** https://arxiv.org/abs/2612.44931
- **Abstract:** In e-commerce search systems, an advertising image is displayed alongside competing products-the company it keeps, yet existing methods generate ad images from the target product alone, ignoring contextual impact. We formulate a context-aware advertising image generation paradigm for e-commerce search, where historically co-displayed products are aggregated to represent the target product's potential competitive environment and guide image generation. Our framework first introduces a Context Modeling Module that models multimodal context information, predicts target-dependent relevance scores to reweight and denoise multimodal context features, encodes interactions into a context memory, and queries the memory with the target product to extract target-specific competitive features. These features are then processed by a Context Comparative Strategist, specialized through supervised fine-tuning to make two context-conditioned decisions: (i) determining a semantic plan for image generation, and (ii) predicting the click-through rate ranking of generated rollouts. The semantic plan is decoded into an advertising image by a diffusion decoder, while the predicted ranking is converted into relative rewards for Group Relative Policy Optimization to generate images with higher expected click-through rates. We further construct ContextAd, the first large-scale search-context advertising dataset, containing more than 7 million target-context associations and 22 million click records. Extensive offline and online evaluations demonstrate the effectiveness of the proposed paradigm for reward learning and ad image generation for e-commerce search.
- **Key innovations:**
  - **Context-aware ad image generation:** aggregates historically co-displayed competitors into a multimodal context memory queried by the target product.
  - **Context Comparative Strategist** predicts both the generation semantic plan and the CTR ranking of rollouts; the ranking becomes GRPO relative rewards for a diffusion decoder.
  - **ContextAd** dataset: 7M+ target–context associations and 22M click records; offline + online validation.

### 3.11 Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising (AIRA)
- **Authors (5):** Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Institution/Company:** Google
- **Published:** 2026-12-12 | **Categories:** cs.AI
- **arXiv:** https://arxiv.org/abs/2612.19625
- **Abstract:** Large language models (LLMs) can tailor Product Listing Ad (PLA) titles to surface catalog attributes relevant to a shopper's query, yet running an LLM inside a live ad auction violates strict latency and compute budgets. We present AI Retail Ads (AIRA), a deployed system that generates candidate titles offline, validates factual and brand integrity, indexes compact query-cohort shortlists via PLA Asset-Centric Storage and Selection (PASS), and selects the final title online against the exact query. The original merchant title competes directly in final selection so a generated title is served only when it outscores the catalog baseline. Across five English-speaking markets, millions of products, and billions of impressions, AIRA wins over half of eligible competitions with statistically significant gains in clicks and long clicks (exact magnitudes and traffic shares withheld). Scaling AIRA required solving four coupled problems. Multi-Agent Debate (MAD) optimizes one static prompt on a smaller generator, reaching 2.00x the offline predicted click-through-rate (pCTR) lift of a four-path larger-model baseline with 97.5% fewer accelerator-hours. Oracle distillation compresses a multi-call Teacher into an autorater achieving 95% overall in-distribution recall and 100% observed severe-error recall (in- and out-of-distribution) at 146x the initial judge's throughput. PASS clusters historical queries into intent cohorts offline and resolves shortlists for 93.5% of eligible traffic within latency limits. Finally, live serving exposes an Optimizer's Curse: maximizing pCTR over generated titles concentrates overprediction in winners (2.9x observational; 2.0x under randomized inventory expansion) and raises short clicks, which AIRA mitigates by pairing pCTR with predicted Landing Page Experience (pLPE) in a pool-relative selector validated in a randomized online experiment.
- **Key innovations:**
  - **Offline generation / online selection** architecture (AIRA): factual & brand validation + PASS query-cohort shortlists, with the merchant title as a competing baseline.
  - **Multi-Agent Debate (MAD)** prompt optimization on a smaller generator: 2.00× pCTR lift of a 4-path larger-model baseline at 97.5% fewer accelerator-hours; **Oracle distillation** autorater at 146× judge throughput (95% ID recall, 100% severe-error recall).
  - Identifies the **Optimizer's Curse** (pCTR overprediction concentrated in winning generated titles, 2.9× observational) and mitigates it with pCTR + predicted Landing Page Experience (pLPE) pool-relative selection.

---

## 4) Games, Multi-Agent Systems & RL

### 4.1 Russian and Brazilian draughts are solved
- **Authors (2):** Victor Naumik, Vasily Naumik
- **Institution/Company:** Independent researchers (Gdańsk and Gdynia, Poland)
- **Published:** 2026-12-29 | **Categories:** cs.AI
- **arXiv:** https://arxiv.org/abs/2612.47009
- **Abstract:** We prove that both Russian and Brazilian draughts, two relatives of checkers, are draws: From the starting position, neither player can force a win. For each game, a computer search linked the starting position to tables of solved endgames with more than 600 billion positions. We generated certificates with over a billion small claims, each checkable by looking one move ahead. Several verifying programs checked all certificates and endgame tables. One of them, written in Lean, has a formally verified proof that it can accept only if the game is a draw. Anyone can repeat these checks without repeating the search.
- **Key innovations:**
  - Weakly solves both Russian and Brazilian draughts as **draws**, connecting the start position to endgame tables of >600 billion positions.
  - Produces >1 billion one-move-checkable claims as certificates, independently verified by multiple programs including a **Lean formally verified checker** proven to accept only if the game is a draw.
  - Verification is independently repeatable without rerunning the search.

### 4.2 MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World
- **Authors (14):** Shengtian Yang, Yaxuan Wang, Zichun Wu, Chenghao Li, et al. (… Dong Wang, Lei Feng)
- **Institution/Company:** Southeast University (Nanjing, China); Qwen Business Unit of Alibaba; Sun Yat-sen University; Nanyang Technological University
- **Published:** 2026-12-29 | **Categories:** cs.AI; cs.MA
- **arXiv:** https://arxiv.org/abs/2612.46738
- **Abstract:** Multi-agent systems (MAS) increasingly tackle long-horizon tasks in the real world, dividing labor to accomplish complex goals more efficiently. However, existing benchmarks are often short, synthetic, and simple, so they rarely reveal when dividing labor actually helps a team. To address this gap, we propose MAS-World, a long-horizon benchmark for collaborative construction in a shared Minecraft world. In each construction task, a blueprint specifies which blocks the team must place and where. MAS-World includes 71 such blueprints, each requiring builders to coordinate their actions, share information, and recover from errors. To measure how closely the resulting structure matches its blueprint, we compute block hit rate (BHR) and view hit rate (VHR) from the final game state and link both scores to the execution trace. For MAS algorithms built on small open-source models, we derive a separate curriculum of 120 small construction tasks for supervised fine-tuning and reinforcement learning. Experimental results show that even strong models struggle to reproduce full structures. For example, GPT-6.2 Sol averages 10.78% BHR and 10.00% VHR. To test whether larger teams build more accurately, we compare four and eight builders across 213 matched model-blueprint pairs. Under a fixed deadline, the larger teams score lower on both metrics. At equal round counts, they score higher on VHR but show no clear gain in BHR. Execution traces suggest that as teams grow, messages can crowd out feedback on successful placements, leading builders to repeat work.
- **Key innovations:**
  - **MAS-World:** 71 long-horizon collaborative Minecraft construction blueprints with Block Hit Rate (BHR), View Hit Rate (VHR), and trace-linked diagnostics; plus a 120-task SFT/RL curriculum for small open-source models.
  - Strong models still fail at full reconstruction (GPT-6.2 Sol: 10.78% BHR / 10.00% VHR).
  - Across 213 matched model–blueprint pairs, **8 builders underperform 4 builders under a fixed deadline**; at equal rounds they gain VHR but not BHR, with message crowding causing duplicated work.

### 4.3 Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft
- **Authors (8):** Hang Yin, Zongwei Huo, Junfu Pu, Guangzhi Wang, Xiaodong Cun, Xin Li, Ying Shan, Junchi Yan
- **Institution/Company:** Shanghai Jiao Tong University; Shanghai Innovation Institute (SII); Tencent ARC Lab; Great Bay University; Shanghai Artificial Intelligence Laboratory
- **Published:** 2026-12-29 | **Categories:** cs.CV; cs.AI; cs.LG
- **arXiv:** https://arxiv.org/abs/2612.46165
- **Abstract:** Minecraft game agents must understand how their actions change the scene and respond with low latency. Discrete autoregressive world models offer a way to predict these changes, but long token sequences limit generation efficiency, and separate image and action segments complicate parallel decoding across frames. To address these challenges, we propose a novel framework that represents visual observations and controls with shared discrete tokens. Built on a pretrained visual tokenizer, our model uses action-conditioned feature modulation to scale and shift hidden image-feature channels, incorporating action information before quantization. Both the frame and its associated controls can then be recovered from the same tokens. To compress this representation, we first train a convolutional branch that aggregates local features into a smaller, regular spatial grid. We then freeze this branch and train a Q-Former branch to predict a residual correction that enriches the compressed representation with global context. The resulting regular grid supports spatiotemporal diagonal decoding. Our tokenizer supports $2\times$ and $4\times$ token compression. Experiments on Minecraft gameplay show that our $2\times$ world model achieves state-of-the-art visual prediction quality and comparable action prediction accuracy among the evaluated methods. With spatiotemporal diagonal decoding, our model achieves 14.5 FPS with $2\times$ compression and 18.6 FPS with $4\times$ compression, approaching the 20 FPS target for real-time streaming.
- **Key innovations:**
  - **Shared discrete token representation** for visual frames and controls via action-conditioned feature modulation (scale/shift hidden image features before quantization); both frame and controls decoded from the same tokens.
  - Two-stage compression: convolutional local aggregation into a regular grid + frozen conv branch with a Q-Former residual branch adding global context.
  - Regular grid enables **spatiotemporal diagonal decoding**: 14.5 FPS at 2× (SOTA visual prediction quality) and 18.6 FPS at 4× compression, near the 20 FPS real-time target.

### 4.4 Learning Nash Equilibria in Unknown Game Trees with Bandit Feedback
- **Authors (7):** Yuriy Dorn, Nikita Yudin, Alexander Gasnikov, Nhat Trung Nguyen, et al. (Alexander Rogozin, Filipp Molodtsov, Fedor Ermolaev)
- **Institution/Company:** MSU AI Institute; HSE University; MIRAI; Innopolis University; YSDA
- **Published:** 2026-12-29 | **Categories:** cs.GT
- **arXiv:** https://arxiv.org/abs/2612.47225
- **Abstract:** We study two-player zero-sum extensive-form games in which neither player knows the tree and each sees only its own trajectory and rewards. We propose depth-adaptive FTRL, which sets learning rates from estimated reach probabilities and the number of distinct actions sampled at each stage. For $H$ stages, rewards in $[0,1]$ per stage and $C$ actions across both players' information sets, it finds an $\varepsilon$-Nash equilibrium with high probability in $\widetilde O(HC/\varepsilon^2)$ episodes, matching the known-tree rate. On a family of deterministic games, Adaptive FTRL with a uniform reference needs $Ω(H^2C/\varepsilon^2)$ episodes. For small $\varepsilon$, the minimax rate for a given action profile is $\max_{h\in\{1,\dots,H\}}(A_h-1)(H-h+1)^2/\varepsilon^2$ up to logarithmic factors, where $A_h$ is the larger of the two players' action counts at stage $h$, and only the last stage counts for a terminal payoff. With the prescribed parameters, our method attains smaller mean Nash gaps than the earlier unknown-tree methods on Kuhn poker, Leduc poker and Liar's dice at $10^5$, $10^6$ and $10^7$ episodes.
- **Key innovations:**
  - **Depth-adaptive FTRL** sets learning rates from estimated reach probabilities and distinct sampled actions per stage, achieving $\widetilde O(HC/\varepsilon^2)$ episodes in unknown two-player zero-sum extensive-form games — matching the known-tree rate.
  - Lower bound $\Omega(H^2C/\varepsilon^2)$ for a uniform-reference adaptive FTRL on deterministic games, and a per-action-profile minimax rate $\max_h (A_h-1)(H-h+1)^2/\varepsilon^2$ for small $\varepsilon$.
  - Empirically lower mean Nash gaps than prior unknown-tree methods on Kuhn poker, Leduc poker, and Liar's dice up to 10⁷ episodes.

### 4.5 Neural Transition Stitching: Offline RL without Deep Value Functions
- **Authors (2):** Pranaya Jajoo, Harshit Sikchi
- **Institution/Company:** University of Alberta / Alberta Machine Intelligence Institute (Amii); The University of Texas at Austin
- **Published:** 2026-12-30 | **Categories:** cs.LG; cs.AI
- **arXiv:** https://arxiv.org/abs/2612.47550
- **Abstract:** An offline agent may have seen every step needed to reach a goal without ever seeing those steps in sequence. A goal-conditioned policy can stitch these steps together by reaching one subgoal after another. A subgoal is often a complete observation, even when only part of it matters for the next step. For a robot moving a cube, a subgoal that also fixes the gripper's position may force the robot to reproduce an incidental detail of the demonstration. We introduce Neural Transition Stitching (NTS), a method for learning which observation coordinates to specify together in a subgoal. We call each such group a slot. We train a policy to predict actions from the current observation and a subgoal, then read the slots from its weights. The policy sees the full observation, including coordinates we omit from the subgoal. We then freeze the policy, discretize the slots and join transitions from different trajectories in a finite graph. We solve a Bellman equation on this graph to select subgoals. No network is trained on Bellman targets. Across 47 state-based OGBench datasets, NTS averages 73.0% success and exceeds every published mean we compare with on 24 datasets. On the four datasets with three or four cubes, NTS averages 69.9% success, and no published baseline exceeds 17% on any of them. NTS trails recent graph planners in many mazes, especially those with random teleporters. On 50 tasks specified by scalar rewards, we reuse the same slots and policies. Planning for return succeeds in 80.5% of episodes and inferring a single goal from rewards succeeds in 82.0%, compared with 60.3% for Flow Actor-Critic, the best published mean we compare with. This paper is a proof of concept that carefully learned features with strong inductive biases can outperform deep RL methods on many offline tasks, and it motivates rethinking how such features are learned.
- **Key innovations:**
  - **Learned subgoal "slots":** extracts which observation coordinates must be jointly specified from a goal-conditioned policy's weights, avoiding incidental details (e.g., gripper position in cube tasks).
  - Freezes the policy, discretizes slots, stitches cross-trajectory transitions into a finite graph, and solves a Bellman equation on the graph — **no network trained on Bellman targets**.
  - 73.0% mean success across 47 OGBench state tasks (69.9% on 3–4 cube tasks vs ≤17% for published baselines); 80.5% / 82.0% on 50 scalar-reward tasks vs 60.3% for Flow Actor-Critic; weaker on teleporter mazes.

### 4.6 RICA: Retrospectively Informed Credit Attribution for Agentic Reinforcement Learning
- **Authors (9):** Junjie Guan, Jichao Wang, Lingfang Zeng, Haibing Yin, Xiaofeng Huang, et al. (Chenyang Wang, Changyuan Li, Fei Yang, Wen Cheng)
- **Institution/Company:** Hangzhou Dianzi University; Zhejiang Lab; Alibaba Group
- **Published:** 2026-12-26 | **Categories:** cs.LG; cs.AI
- **arXiv:** https://arxiv.org/abs/2612.42666
- **Abstract:** Agentic reinforcement learning (RL) trains language models through multi-turn interactions, yet sparse trajectory-level rewards offer little guidance on which decisions contributed to the outcome. On-policy self-distillation (OPSD) provides denser feedback by rescoring student actions under privileged context such as task skills. However, teacher preference alone does not establish whether an action advanced the task. We propose Retrospectively Informed Credit Attribution (RICA), which learns from past outcomes when to trust local teacher-student signals and uses them to assign credit across turns and tokens. RetroBank fits a compact sequence model to recent successful and failed trajectories. Given a completed trajectory and its outcome, forward-backward smoothing estimates turn-level credit. CreditLens then measures each decision token's influence on that same credit estimate through exact local posterior reweighting. The resulting weights scale policy advantages while preserving their sign, requiring no intermediate labels or extra rollouts. Evaluated on ALFWorld, WebShop, and SearchQA across Qwen3-4B and Qwen3-8B, RICA improves over GRPO and strong self-distillation baselines, reaching 79.7% ALFWorld success (+11.5 points over GRPO) and 88.2 WebShop Score at 8B, with 4B ablations showing gains from outcome calibration, terminal conditioning, and token weighting. Code is available at https://github.com/fantasyjjay/RICA-OPSD.
- **Key innovations:**
  - **RetroBank + forward–backward smoothing:** fits a compact sequence model to recent successful/failed trajectories and estimates turn-level credit retrospectively from completed outcomes.
  - **CreditLens:** exact local posterior reweighting measures decision-token influence on the credit estimate; weights scale policy advantages without flipping their sign, no intermediate labels or extra rollouts.
  - Qwen3-8B: 79.7% ALFWorld success (+11.5 pts over GRPO) and 88.2 WebShop Score; code released.

### 4.7 Once the Model Reasons, Multi-Agent Structure Adds Little over Majority Voting
- **Authors (2):** Shi Wang, Chuyue Wang
- **Institution/Company:** University of Pennsylvania (Philadelphia, USA)
- **Published:** 2026-12-30 | **Categories:** cs.MA; cs.AI
- **arXiv:** https://arxiv.org/abs/2612.47592
- **Abstract:** When several calls to one language model answer the same question, how much does coordination add over majority voting? Many comparisons change the model, the agents and the budget together. We vary the reasoning effort of gpt-5-nano from minimal to high and compare aggregation, role prompts and graph selection with voting at the same number of calls. We show how within-question randomness, the variance in correctness across repeated answers to one question, bounds the gain from selecting among independent samples. The reason this gain shrinks depends on the task. As effort rises, competition mathematics questions become more consistently solved or missed, while Codeforces accuracy approaches its ceiling. On multi-hop question answering, calls already agree on correctness at minimal effort. There, homogeneous solvers and an aggregator beat voting by 9.2 percentage points at 2.5 times the cost, and changing the prompt alone also helps a single call. From medium effort on, no tested structure reliably beats voting on mathematics or question answering. On code at high effort, the best role set leads by 4.5 points (95% interval -0.1 to 9.1) and homogeneous solvers by 4.1. We find no reliable advantage from role specialization when pooling chains and stars. We use single-agent agreement to allocate a pilot targeting 32 pairs of questions and graph sizes. Across 90 settings the pilot agrees with the full experiment in 90% of trials and detects 72% of gains of at least 3 points, with 8% false alarms. These results concern agents that share a model, question and objective.
- **Key innovations:**
  - Holds model, question, and call budget fixed while sweeping **reasoning effort**, deriving a bound on selection gain from **within-question randomness** (variance of correctness across repeated answers).
  - From medium effort onward, no tested multi-agent structure reliably beats majority voting on math or multi-hop QA; coding gains at high effort are small with 95% intervals crossing zero (e.g., best role set +4.5 pts, CI −0.1 to 9.1).
  - Single-agent-agreement pilot agrees with full experiments in 90% of 90 settings and detects 72% of ≥3-point gains at 8% false alarms.

---

## Appendix — Additional Recently Spotted Papers (Affiliation Verified)

These papers were also surfaced by the same search; they are listed with institution and one-line focus for completeness (full abstracts are on the linked arXiv pages).

| arXiv | Paper | Institution / Company | Focus |
|---|---|---|---|
| [2612.40880](https://arxiv.org/abs/2612.40880) | SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback | National University of Singapore; Singapore Management University | LLM-generated sequence augmentation ranked by an AI labeler and optimized with DPO for short-sequence sequential recommendation |
| [2612.42339](https://arxiv.org/abs/2612.42339) | DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics | Afterdays LLC | Strictly causal 12-window benchmark (396K interactions) exposing Semantic-ID codebook drift and Day-0 cold-start collisions |
| [2612.46318](https://arxiv.org/abs/2612.46318) | ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos | ByteDance | Deployed LLM audience-code generator inverted hourly into a retrieval index; 7-day sale share +2.40% |
| [2612.45997](https://arxiv.org/abs/2612.45997) | After Cold Start: Why Post-Cutoff Items Still Miss the Candidate List | Tongji University; Hunan University | Replays 575K daily requests to diagnose candidate-source rank cutoffs (33–64) for post-cutoff items |
| [2612.04785](https://arxiv.org/abs/2612.04785) | CURE: Coupled User-Grouped RL for Cross-Domain Recommendation with Non-Overlapping Users | SK Telecom; KAIST | LLM pseudo-supervision + user-level coupled gradient normalization; +56% CTR in online A/B |
| [2612.44930](https://arxiv.org/abs/2612.44930) | CoDiA: When Images Speak with Titles — Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation | Sun Yat-sen University; JD.COM | AR semantic planner + diffusion renderer with MGRPO and the 3.27M-pair MAd dataset |
| [2612.47508](https://arxiv.org/abs/2612.47508) | SAGA: Self-Improving Agents with Guarantees under Adversarial Validation | Not listed in PDF front matter | Adversarial validation + audit + rollback with provable safety guarantees for self-improving agents |

---

*Report generated from live arXiv API/listings and paper HTML/PDF front matter on 2026-12-31. All abstracts are the authors' own; "key innovations" are derived summaries of the abstracts. Institution/company entries were taken from paper front matter, with inferred or undisclosed cases explicitly marked.*
