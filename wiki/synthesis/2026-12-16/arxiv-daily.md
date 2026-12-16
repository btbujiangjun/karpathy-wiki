---
title: arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-16)
type: synthesis
created: 2026-12-16
updated: 2026-12-16
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, recommendation, sequential-recommendation, sequential-modeling, generative-recommendation, advertising, ctr, games, model-architecture, serving, daily-digest]
---

# arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-16)

**14 papers new to the wiki** (submitted 2026-12-12 → 2026-12-14, announced in the Mon/Tue 14–15 Dec 2026 listings), plus **5 cross-referenced papers already covered by earlier digests** (§6).

> **Method note:** Harvest run 2026-12-16 via the arXiv Export API (`cat:cs.IR`, `cat:cs.CL`, `cat:cs.AI`, `cat:cs.LG`, `cat:cs.MA`, sorted by `submittedDate`), plus phrase lanes for `click-through rate`, `CTR prediction`, `auto-bidding`, `ad auction`, `recommender system`. The freshest visible submissions are **2026-12-14 18:59Z** (cs.CL/cs.AI) and **2026-12-15 18:57Z** (cs.LG); the cs.IR feed reaches back to Dec 9 at 90 results, so the window is effectively **Dec 12–15**. Affiliations were read from the **arXiv HTML author blocks** and, where HTML omitted them, from the **PDF first page** (PyMuPDF). All 14 picks were grep-checked against the whole `wiki/` by title and base-ID before selection. Abstracts below are the API abstracts verbatim apart from LaTeX→Unicode normalization (`$\le$` → `≤`, `\&` → `&`); **Key innovations** are my summaries; metrics are author-reported, not reproduced; no full-text audit. Temporary PDFs were cached only under the pre-authorized session temp dir and deleted afterwards. No `raw/` changes.

**Lane notes (honest):**
- **CTR:** still **no new dedicated CTR-prediction architecture**. The `click-through rate` lane's newest hit is `2612.19625` (AIRA, 12 Dec, a pCTR *user*), and the newest dedicated CTR models remain `2611.25659` (DNA, 19 Nov) and `2612.05056` (3 Dec) — all already in the wiki (§6). The drought is now the seventh consecutive report.
- **Advertising:** no new auction / auto-bidding / pacing paper in the window (`2612.12716`, coordinated bidding, is Dec 8 and already in the wiki). Coverage here is **CMO-Bench** (marketing-agent judgment) plus advertising-adjacent work inside the recommendation section (TopoSID's ad-platform A/B, FiGen's search pre-ranking).
- **Games:** one new game-theory simulation paper (§5.1) plus the already-covered **Xatu** Pokémon VGC agent (§6). No new Atari/StarCraft/Dota training paper.
- **Sequential modeling:** the strongest lane this window — **six** sequential/generative-recommendation papers (FiGen, TopoSID, TMGRec, FacetRec, ReadRec, HabitSim) plus a post-training result (Lim-PO). This breaks the "sequential dry" streak flagged in the Dec 13–15 digests.

---

## §0 At a Glance

| # | Paper | Venue / Type | Institution | Lane |
|---|-------|--------------|-------------|------|
| 1 | Nanbeige4.3-3B | Technical report | Nanbeige Lab (Boss Zhipin) | LLM |
| 2 | DeltaLoop | Preprint | SJTU / Shanghai AI Lab / Tsinghua / Fudan / USTC / NTU | LLM architecture |
| 3 | BCA: Bidirectional Causal Attention | Preprint | Meta (MRS Research) | LLM architecture |
| 4 | The Metacognitive Anatomy of Multi-Turn Failures in LLMs | Preprint | Yale / Google Research | LLM evaluation |
| 5 | BigRabbit | Technical report | U. Maryland / UCLA | LLM serving |
| 6 | FiGen | AAAI-27 | Kuaishou | Rec / pre-ranking |
| 7 | TopoSID | AAAI 2027 | Zhejiang U. / Alibaba | Generative rec |
| 8 | TMGRec | Preprint | South China U. of Technology | Generative rec |
| 9 | FacetRec | SIGIR 2027 | UCAS / XJTLU | Sequential rec |
| 10 | ReadRec (Latent Readouts) | Preprint | UCAS | LLM-based rec |
| 11 | HabitSim | TOIS | USTC / Renmin U. / Kuaishou | User simulation |
| 12 | Lim-PO | Preprint | Fudan U. | Generative rec post-training |
| 13 | CMO-Bench | Preprint | NUAA / SJTU / Tsinghua / Noumena AI / HKUST | Advertising-adjacent eval |
| 14 | Strategic Imitation of Public Votes | Preprint | UNC Chapel Hill | Games |

---

## §1 LLMs & Foundation Models

### 1.1 Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents
- **Authors:** Nanbeige Lab, Chen Yang, Chengrui Huang, Fufeng Lan, Hanhui Chen, Hao Zhou, Haojia Lin, Jianyong Xia, Jiaying Zhu, Jinlin Niu, Kai Wang, Li Wang, Muxuan Li, Qibin Jin, Qiliang Liang, Ran Le, Tao Gu, Tao Zhang, Tianyu Luo, Weizheng Gu, Yang Song, Yun Xing, Yuntao Wen, Zetian Zhang, Ziyao Xu, Zongchao Chen, Zongqiang Li (26 listed names)
- **Institution/Company:** Nanbeige Lab, Boss Zhipin
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.22025
- **Abstract:** We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities. Building on Nanbeige4.2-3B, we use Nanbeige4.3-33B as the teacher to strengthen the compact model's ability to handle long-horizon interactions. To bridge the teacher–student capability gap, we introduce On-Policy Distillation (OPD) between supervised fine-tuning (SFT) and reinforcement learning (RL). The objective combines dense token-level supervision on student-generated turns with response-level reward weighting, concentrating distillation on responses where the student has more to learn from the teacher. Our data curation pipeline preserves task diversity while upsampling critical decisions, challenging turns, and student errors, and filtering out turns with unreliable teacher supervision or limited room for improvement. Experiments show that our OPD method delivers substantial standalone gains and supports further improvements through subsequent RL. Across 41 benchmarks spanning coding, tool use, professional office work, deep search, and complex reasoning, Nanbeige4.3-3B outperforms all ≤4B baselines by a wide margin and takes the overall lead over larger 9B and 15B models. Its agentic performance is robust across diverse harnesses, leading the compared models in all nine tested benchmark–harness combinations. Even in fast, non-thinking mode, it outperforms similarly sized models with thinking enabled on the evaluated agentic tasks. These results demonstrate strong agentic capabilities at a compact parameter scale, supporting both reasoning-intensive and fast interactive workflows.
- **Key innovations:**
  - **On-Policy Distillation as the missing middle layer** between SFT and RL: dense token-level supervision on *student-generated* turns plus response-level reward weighting, concentrating teacher signal where the student's gap is largest.
  - Pipeline-level data curation that upsamples critical decisions, hard turns and student errors while filtering turns with unreliable teacher supervision or little headroom.
  - 3B non-embedding **Looped Transformer** student distilling from a 33B teacher; reports leading all ≤4B baselines and beating larger 9B/15B models across 41 benchmarks, including 9/9 benchmark–harness combinations.

### 1.2 DeltaLoop: Controlling Residual Writes in Looped Transformers
- **Authors:** Yunkai Chai, Jiasong Han, Tong Zhu, Dehong Zheng, Xuyang Hu, Zhe Xu, Zefeng He, Xiaoyang Chen, Xinyu Zhang, Yafu Li, Yun Luo, Yu Cheng
- **Institution/Company:** Shanghai Jiao Tong University; Shanghai AI Laboratory; Tsinghua University; Fudan University; University of Science and Technology of China; Nanyang Technological University
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.22671
- **Abstract:** Looped Transformers increase effective depth without adding parameters by reusing the same layers across multiple passes over a shared residual stream. Recent residual designs allow layers to selectively read earlier representations, yet leave the direction and magnitude of the updates they write unconstrained. Under weight sharing, we find that repeated passes through the same attention layers produce highly aligned updates. When combined with selective residual routing, these updates exhibit severe norm spikes and directional collapse across unrelated inputs. To address this, we introduce DeltaLoop, a looped Transformer that pairs single-stream depth routing with lightweight write control (<0.1% extra parameters). Before each shared output projection, it normalizes the attention context, softly erases overlap with the previous pass, and applies a bounded gate conditioned on per-head norms. Across IsoFLOPs scaling experiments, DeltaLoop consistently outperforms standard looped and multi-stream residual baselines, matches a 1.5×-compute standard looped model, and improves downstream accuracy. Its write control also benefits standard additive loops on its own and extends DeltaLoop reliably to deeper loops and block-level routing.
- **Key innovations:**
  - **Diagnosis first:** under weight sharing, repeated passes through the same attention layers produce highly aligned residual updates; combined with selective residual routing this causes norm spikes and directional collapse across unrelated inputs.
  - **Write-side control** (not just read-side routing): normalize the attention context, softly erase overlap with the previous pass, and apply a bounded per-head-norm gate before the shared output projection — at **<0.1% extra parameters**.
  - IsoFLOPs scaling: beats standard looped and multi-stream residual baselines, matches a **1.5×-compute** standard looped model, and transfers to deeper loops and block-level routing.

### 1.3 BCA: Bidirectional Causal Attention
- **Authors:** Bailin Wang, Chong Wang
- **Institution/Company:** MRS Research at Meta
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.22625
- **Abstract:** Causal attention makes generation efficient by computing each key once, from its left context, and reusing it from a frozen KV cache. But causality constrains only the query at each step, not the cache it reads: an earlier key may absorb its right context, the tokens observed after it up to the current query. We call this capability bidirectional decoding. Existing approaches either lack it or realize it only by re-encoding the prefix at every step. We introduce Bidirectional Causal Attention (BCA), which realizes it natively with a self-updating cache. BCA encodes each key's right context with a segmental linear attention, and linearity lets every key draw on the prefix states of a single causal scan. Attention folding rewrites the right-context contribution as a dot product of query and key features, so BCA is standard attention with a few extra dimensions: training is one scan followed by one attention pass, and decoding keeps the cache append-only. With dedicated kernels, BCA trains at step times comparable to standard attention on the same local-global backbone. On a compute-optimal ladder from 3e18 to 1e21 FLOPs, full attention needs 15-26% more compute to match BCA's loss; BCA also improves long-context performance on RULER up to 128K and mitigates the accuracy drop of standard causal attention on value-before-key retrieval.
- **Key innovations:**
  - Reframes the causal/bidirectional gap: causality constrains the **query**, not the **KV cache**, so an earlier key can be allowed to absorb its right context ("bidirectional decoding") without re-encoding the prefix.
  - **Segmental linear attention** encodes each key's right context; because it is linear, all keys draw on prefix states from a single causal scan. **Attention folding** turns the right-context term into a dot product, so BCA is standard attention with a few extra dimensions and an append-only decode cache.
  - Compute-optimal ladder 3e18→1e21 FLOPs: full attention needs **15–26% more compute** to match BCA's loss; gains on RULER to 128K and on value-before-key retrieval.

### 1.4 The Metacognitive Anatomy of Multi-Turn Failures in LLMs
- **Authors:** Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara, Avinatan Hassidim, Yossi Matias, Arman Cohan, Alon Jacovi, Mohit Agarwal
- **Institution/Company:** Yale University; Google Research
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.22939
- **Abstract:** Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-assessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and how such monitoring relates to the occurrence of MT failures, remains poorly understood. Existing diagnoses primarily rely on anecdotal or text-based analyses, revealing little about when or why such issues emerge. We present the first systematic study of how behavioral and internal signatures of metacognition and MT failures manifest and co-evolve across conversational trajectories. Adapting from established paradigms in psychology, we elicit 8 types of metacognitive judgments from LLMs in MT contexts, and relate these to models' internal representations and to the onset of specific MT failure modes. Across several models and MT tasks spanning 10+ domains, we find that: (a) LLMs' metacognitive judgments are weak and domain-bound from the very first turn, although the outcomes they concern can be linearly decoded from pre-judgment hidden states. Only a small fraction of this signal lies along directions models verbalize, suggesting a bottleneck in expression rather than an absence of monitoring-relevant information. (b) MT failure modes are likewise linearly decodable within domains, and their verbalizable signatures accumulate across post-failure turns. (c) MT failures can be preceded by degradation of the verbalizable metacognitive signal, though such coupling is failure mode-specific. Together, our findings challenge the sufficiency of behavioral evaluation for understanding MT failures and LLM metacognition, and identify internal geometries that present promising targets for improving both.
- **Key innovations:**
  - First systematic **trajectory-level** study of metacognition and multi-turn failure modes: 8 psychologically grounded metacognitive judgments elicited across several models and 10+ domains.
  - **Expression bottleneck, not information absence:** outcomes are linearly decodable from pre-judgment hidden states, but only a small fraction of that signal lies along directions the model verbalizes.
  - Failure modes are linearly decodable within domains; their verbalizable signatures **accumulate after** the failure; degradation of the verbalizable metacognitive signal can **precede** failure (mode-specific coupling) — evidence that behavioral evaluation alone is insufficient.

---

## §2 LLM Serving & Systems

### 2.1 BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching
- **Authors:** Nengneng Yu, Peiqing Chen, Yuchen You, Sixian Xiong, Yibo Zhao, Lin Yang, Zaoxing Liu
- **Institution/Company:** University of Maryland, College Park; University of California, Los Angeles
- **Submitted:** 14 Dec 2026 (BigRabbit Technical Report, December 2026)
- **arXiv:** https://arxiv.org/abs/2612.22935
- **Abstract:** Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an interior batch size that shrinks as contexts grow, and existing engines miss it: serial execution forfeits up to 6.35x decode throughput, and datacenter-style continuous batching loses up to 1.86x. We present BigRabbit, an offloaded MoE serving engine that keeps the batch right-sized throughout serving. BigRabbit rests on three ideas: (1) a performance model that predicts expert misses from only two workload parameters and provably has a unique optimal batch size; (2) an online learner that tracks this optimum, which we prove approximates an offline clairvoyant schedule without knowing future arrivals or output lengths; and (3) a CUDA virtual-memory pool that moves GPU memory between request state and the expert cache without copying, with surplus requests paused to host memory instead of recomputed. Across three consumer GPUs and MoE models from 35B to 320B parameters, BigRabbit averages 1.4% more decode time than an offline schedule that knows request lengths in advance, delivers up to 1.75x the decode throughput of Strata, the fastest open-source baseline, and completes a multi-agent build 1.13x faster than tuned Strata and up to 6.58x faster than other local engines.
- **Key innovations:**
  - Identifies the **interior batch-size optimum** in offloaded local MoE serving (expert cache competes with request state) and quantifies what serial (+6.35× loss) and datacenter-style continuous batching (+1.86× loss) forfeit.
  - A **two-parameter performance model** with a provably unique optimal batch size, plus an online learner proven to approximate an offline clairvoyant schedule without future arrivals/output lengths.
  - **CUDA virtual-memory pool** that moves GPU memory between request state and expert cache without copying; surplus requests are paused to host memory rather than recomputed.
  - On 3 consumer GPUs, 35B–320B MoE: within **1.4%** of an offline schedule that knows request lengths; up to **1.75×** Strata decode throughput and **6.58×** other local engines.

---

## §3 Recommendation & Sequential Modeling

### 3.1 FiGen: Fine-Grained Generation for Interaction-Enhanced Pre-Ranking in Short-Video Search
- **Authors:** Xiaohua Qi, Zan Li, Xiaoze Jiang, Jingwei Zhuo, Kaiqiao Zhan, Xuanping Li
- **Institution/Company:** Kuaishou Technology; one co-author unaffiliated
- **Submitted:** 14 Dec 2026 (AAAI-27)
- **arXiv:** https://arxiv.org/abs/2612.22932
- **Abstract:** Short-video search pre-ranking must score thousands of candidate videos per query under strict latency constraints. The prevailing two-tower architecture, though efficient, lacks early cross-side interaction and struggles to capture query-conditioned matching signals. Existing interaction-enhanced methods mostly follow a discriminative alignment paradigm that fits one tower toward averaged representations, which weakens fine-grained supervision and obscures the inherent semantic diversity among relevant videos. We propose FiGen, a Fine-grained Generative alignment framework that reformulates cross-tower alignment as conditional generation. FiGen employs bidirectional Q2V and V2Q generators to synthesize fine-grained candidate-level representations with Inter-Level semantics and Intra-Level variations, together with target-aware cross-attention to aggregate the most informative generated semantics for late interaction, injecting rich cross-side information without compromising two-tower efficiency. Experiments on public and industry benchmarks, as well as online A/B testing on Kuaishou Search, show that FiGen significantly outperforms strong baselines. It consistently improves user satisfaction and has been deployed to serve hundreds of millions of active users daily.
- **Key innovations:**
  - Reformulates two-tower **cross-side alignment as conditional generation** instead of discriminative fitting toward averaged representations (which washes out fine-grained supervision and semantic diversity).
  - Bidirectional **Q2V and V2Q generators** synthesize candidate-level representations with inter-level semantics and intra-level variations; **target-aware cross-attention** aggregates generated semantics for late interaction.
  - Keeps two-tower serving efficiency; public + industry benchmarks and a Kuaishou Search online A/B, deployed to hundreds of millions of DAU (author-reported).

### 3.2 TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation
- **Authors:** Sirui Chen, Yi Xu, Hao Deng, Yuan Gao, Yu Zhang, Xiaoyi Zeng, Jinxin Hu, Can Wang, Jiawei Chen
- **Institution/Company:** Zhejiang University; Alibaba Group; State Key Laboratory of Blockchain and Data Security; Hangzhou High-Tech Zone (Binjiang) Institute of Blockchain and Data Security
- **Submitted:** 13 Dec 2026 (AAAI 2027)
- **arXiv:** https://arxiv.org/abs/2612.20909
- **Abstract:** Generative recommendation (GR) assigns each item a discrete Semantic ID (SID) via vector quantization and autoregressively predicts user preferences. However, existing quantization methods optimize purely pointwise reconstruction objectives, entirely ignoring the pairwise relational topology between items that is fundamental to recommendation quality. We propose TopoSID, a topological pairwise alignment framework for SID construction that explicitly injects inter-item relational structure into the discrete token space. TopoSID constructs an interaction graph and an attribute graph to capture collaborative and attribute-based item relationships, and defines a parameter-free multi-order topological similarity score that captures structural information theoretically equivalent to GCN propagation, yet avoids the optimization conflicts and scalability bottlenecks of jointly training a graph network. This score is then used as pairwise alignment objectives, supervising SID similarities to reflect high-order graph topology. Extensive experiments demonstrate that TopoSID generally improves recommendation quality across multiple tokenizer backbones, and an online A/B test on an advertising platform confirms significant gains in revenue (+1.77%), ROI (+2.90%), and GMV (+4.64%) with zero additional inference latency.
- **Key innovations:**
  - Attacks the **pointwise-only** objective of SID quantization: pairwise item topology is ignored, even though it drives recommendation quality.
  - Builds an **interaction graph + attribute graph**, then a **parameter-free multi-order topological similarity** that is theoretically equivalent to GCN propagation but avoids joint GNN training's optimization conflicts and scalability limits.
  - Uses that similarity as a **pairwise alignment objective** on SID space, tokenizer-agnostic across backbones; online ad-platform A/B: revenue **+1.77%**, ROI **+2.90%**, GMV **+4.64%**, zero added inference latency.

### 3.3 Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation (TMGRec)
- **Authors:** Yuhao Ke, Hongsen Chen, Jingye Li, Xinbo Chen, Binquan Wu, Boyuan Li, Bin Deng, Xidi Cai, Shaowei Zhang, Qianli Ma
- **Institution/Company:** South China University of Technology
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.21865
- **Abstract:** Autoregressive generative recommendation (AGR) based on semantic IDs (SIDs) promotes knowledge sharing and generalization via shared tokens but may hinder transition pattern memorization due to weaker item distinctions. Meanwhile, most recommendations involve unseen transitions, which models predict far less accurately than seen ones, making generalization crucial to overall performance. To this end, we propose TMGRec, comprising TMGRec-B and a collaborative retrieval-augmented generation module CRAG. In TMGRec-B, we encode user histories with textual soft tokens and condense them into a generalizable global semantic interest driven by query-based aggregation and semantic contrastive learning. Guided by this interest, the decoder models local collaborative transitions using the SIDs of recently interacted items as its conditional prefix to enhance memorization. Furthermore, CRAG organizes each training sample's semantic interest, target item, and model predictions into a retrievable collaborative memory bank. Through local and global retrieval, it expands the candidate space and then adaptively integrates collaborative evidence based on relevance, reliability, and prediction confidence to enhance predictions. By jointly enhancing transition pattern memorization and generalization, TMGRec outperforms 26 baselines across 4 datasets, achieving a 26.4% relative gain in N@10 over the strongest baseline. Moreover, CRAG is a plug-and-play module applicable across diverse recommendation models. Code is available at https://anonymous.4open.science/r/AllRec_TMGRec-8C06/.
- **Key innovations:**
  - Names the **memorization–generalization tension** in SID-based AGR: shared tokens help generalization but weaken item distinctions, hurting memorization of transition patterns; unseen transitions dominate real traffic.
  - **TMGRec-B:** textual soft-token history → global semantic interest via query-based aggregation + semantic contrastive learning; decoder conditions on recent items' SIDs as a prefix to model local collaborative transitions.
  - **CRAG:** a retrievable collaborative memory bank (semantic interest, target, predictions) with local + global retrieval, adaptively fusing evidence by relevance, reliability and prediction confidence; plug-and-play.
  - 26 baselines, 4 datasets, **+26.4% relative N@10** over the strongest baseline (author-reported).

### 3.4 FacetRec: Composing Preference Facets for Sequential Recommendation
- **Authors:** Zesheng Li, Chengchang Pan, Zhixuan Qi, Honggang Qi
- **Institution/Company:** School of Computer Science and Technology, University of Chinese Academy of Sciences; Xi'an Jiaotong-Liverpool University
- **Submitted:** 12 Dec 2026 (SIGIR 2027)
- **arXiv:** https://arxiv.org/abs/2612.19766
- **Abstract:** A user's history supports different next items through different combinations of observations. A single scoring vector ties every candidate to the same preference summary. We introduce FacetRec, which carries complementary preference facets from historical evidence to candidate ranking. Queries anchored in the latest contextual state and history mean allocate evidence competitively within the final encoder layer. Log-sum-exp composition lets each candidate draw support from the facets that match it. Next-item cross-entropy trains the entire model jointly. We characterize evidence allocation and show that composition induces a catalog mixture whose gradients distribute target support across facets. Experiments on Amazon Beauty, Toys, Sports, and Yelp achieve state-of-the-art performance, improving Hit@20 by up to 17.93% and NDCG@20 by up to 18.47% over the strongest baselines. The facet readout adds 132 stored parameters and reduces measured matrix and attention FLOPs by 15.18% on Beauty. These results establish complementary preference composition as a compact architecture for accurate sequential recommendation.
- **Key innovations:**
  - Replaces the single preference summary with **complementary facets**: queries anchored in the latest context state and the history mean compete for evidence inside the final encoder layer.
  - **Log-sum-exp composition** lets each candidate draw support from the facets that match it; analysis shows composition induces a catalog mixture whose gradients spread target support across facets.
  - Extremely cheap: **+132 stored parameters**, **−15.18%** measured matrix/attention FLOPs on Beauty; up to **+17.93% Hit@20** and **+18.47% NDCG@20** over the strongest baselines.

### 3.5 Latent Readouts for LLM-Based Recommendation (ReadRec)
- **Authors:** Zesheng Li, Shan Chen, Chengchang Pan, Honggang Qi
- **Institution/Company:** School of Computer Science and Technology, University of Chinese Academy of Sciences
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.21451
- **Abstract:** Language-model recommenders form latent states by feeding back hidden states or generating preliminary recommendations. Can the title decoder form these states as it reads the interaction history? ReadRec appends learned readouts to the history prompt. Causal attention lets each readout gather evidence from the history. Next-title prediction trains the readouts and decoder jointly. We derive how the readouts depend on historical tokens and how title supervision updates their queries. On three product domains, ReadRec improves all four metrics over the corresponding decoder baseline under both decoding settings. It leads IntuRec in 11 of 12 comparisons under B decoding and all 12 under D. Four readouts add 6,144 parameters to a 1.5B decoder. ReadRec reaches 2.65--2.68 times IntuRec's online throughput on an A800 and uses 50.2% fewer parameters in its online recommendation pipeline. The code is available at https://github.com/LIZESHENG13/ReadRec.
- **Key innovations:**
  - Asks whether the **title decoder itself** can form the latent recommendation state while reading history — no separate feedback loop or preliminary generation required.
  - **Learned readout tokens** appended to the history prompt gather evidence via causal attention; next-title prediction trains readouts and decoder jointly, with a derivation of how readouts depend on history and how title supervision updates their queries.
  - Four readouts = **+6,144 parameters** on a 1.5B decoder; **2.65–2.68×** IntuRec online throughput on an A800 and **50.2% fewer** parameters in the online pipeline.

### 3.6 HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation
- **Authors:** Zhipeng Yi, Ruizi Wang, Chen Xu, Chuyuan Wang, Xiaoshuang Chen, Kaiqiao Zhan, Yongqi Liu, Wenjie Wang
- **Institution/Company:** University of Science and Technology of China; Renmin University of China; Kuaishou Technology
- **Submitted:** 14 Dec 2026 (TOIS)
- **arXiv:** https://arxiv.org/abs/2612.21573
- **Abstract:** The emergence of Large Language Models (LLMs) has made user simulation a promising paradigm for evaluating recommendation strategies without costly online experiments. Short-video recommendation is especially challenging because users watch continuous video sequences within each visit while exhibiting persistent consumption patterns across sessions. Existing LLM-based simulators rely on prompting or token-level fine-tuning to model item-level or single-session responses, leaving cross-session behavioral consistency unmodeled in the training objective. Through an empirical analysis of longitudinal short-video logs, we observe substantial cross-session persistence in user consumption intensity. Grounded in economic habit-formation theory, where past consumption accumulates into a habit stock that shapes current utility, we propose HabitSim, a habit-aware LLM user simulator. HabitSim formulates a surrogate reward that integrates concave intra-session gratification utility with a session-level habit bonus governed by the user's historical habit stock. To make parameter estimation reliable on real-world interaction logs, we introduce a multi-task denoising module that extracts a calibrated engagement target from noisy click and completion feedback, and design a reliability-weighted hybrid reward that interpolates between population-level and personalized utility parameters according to user-level data support. Initialized via supervised fine-tuning, HabitSim optimizes session-level watch-time trajectories with Group Relative Policy Optimization (GRPO). Extensive experiments on two real-world datasets demonstrate that HabitSim outperforms traditional watch-time predictors and representative LLM-based simulators across video-level, session-level, and distributional metrics, while providing informative signals for downstream policy analysis and cold-start recommendation.
- **Key innovations:**
  - Empirical finding: **cross-session persistence** in short-video consumption intensity is substantial — and is unmodeled by existing item-level / single-session LLM simulators.
  - Grounds simulation in **economic habit-formation theory**: a habit stock accumulated from past consumption shapes current utility; surrogate reward = concave intra-session gratification + session-level habit bonus.
  - **Multi-task denoising** extracts a calibrated engagement target from noisy clicks/completions; a **reliability-weighted hybrid reward** interpolates population vs personalized utility parameters by per-user data support.
  - SFT initialization + **GRPO** on session-level watch-time trajectories; outperforms watch-time predictors and LLM simulators on video/session/distributional metrics (2 datasets).

### 3.7 Lim-PO: Replacing Reinforcement Learning with Fine-Tuning for Generative Recommendation
- **Authors:** Ziyun Huang
- **Institution/Company:** Fudan University
- **Submitted:** 12 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.19841
- **Abstract:** Generative recommendation has become an important direction in recommender systems. During reinforcement learning (RL) alignment of end-to-end generative recommenders, however, low signal-to-noise ratios and sparse rewards limit the gains from RL. The prevailing view is that these difficulties can be addressed by improving RL algorithms or by using a ranking model to provide additional supervision. Our main theorem shows that, for a range of RL algorithms including GRPO, supervised fine-tuning can fully reproduce their effects in no-thinking generative recommenders at substantially lower cost. Its weights are given by a function that depends solely on the probabilities of trajectories with nonzero reward. We call this family of methods Lim-PO. Our experiments demonstrate significant gains in both training performance and efficiency. These results suggest a new approach to designing post-training algorithms for generative recommendation.
- **Key innovations:**
  - A **theorem**, not just an empirical trick: for a range of RL algorithms including GRPO, SFT can *fully reproduce* their effect in **no-thinking** generative recommenders, at substantially lower cost.
  - The equivalent SFT weights depend **only on the probabilities of trajectories with nonzero reward** — turning sparse-reward RL alignment into a closed-form supervised objective (Lim-PO family).
  - Reports gains in both training performance and efficiency; scope caveat: no-thinking generative recommenders only (single-author preprint).

---

## §4 Advertising & CTR

> **CTR lane (honest thin, 7th consecutive report):** no new dedicated CTR-prediction architecture in the Dec 12–15 window. Phrase sweeps: `click-through rate` newest = `2612.19625` AIRA (12 Dec, a **pCTR user** for product titles, already in wiki), `CTR prediction` newest = `2612.05056` (3 Dec) and `2611.25659` DNA (19 Nov), both already in wiki. Nothing new to feature as a click model.
>
> **Advertising lane:** no new auction / auto-bidding / pacing paper this window. `2612.12716` (coordinated bidding for value maximizers, 8 Dec) and `2612.16098` (CUPA advertiser uplift) are already in the wiki. The one new advertising-adjacent paper is a **marketing-judgment benchmark** for agents.

### 4.1 CMO-Bench: Measuring Marketing Judgment of AI Agents Across the Digital Campaign Lifecycle
- **Authors:** Guanyun Zou, Fei Ye, Tianyi Zhang, Zeming Liu, Jianghao Lin, Quanming Yao, Yangqiu Song, Jiajun Li, Huan Zhao
- **Institution/Company:** Nanjing University of Aeronautics and Astronautics; Shanghai Jiao Tong University; Tsinghua University; Noumena AI; The Hong Kong University of Science and Technology
- **Submitted:** 14 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.22656
- **Abstract:** Frontier AI agents perform strongly on coding and reasoning benchmarks, yet these advances have not produced reliable decision-making in economically consequential workflows such as digital marketing. We argue that this disconnect reflects a core evaluation gap: existing benchmarks reward closed-form answers or surface file completion rather than professional judgment under coupled budget, channel and compliance constraints. This paper introduces CMO-Bench, a benchmark designed to evaluate AI agents on decision-time marketing judgment across the full digital campaign lifecycle. Developed with senior marketing practitioners and grounded in the IAB Digital Media Buying and Planning Certification, CMO-Bench organizes 160 tasks across six work domains and three campaign stages. Tasks place agents in sanitized offline workspaces with post-hoc outcomes sealed out, while evaluation decouples file-delivery gates from 3,352 evidence-anchored binary criteria that credit valid alternatives. Current results expose a sharp execution-judgment chasm: across 13 frontier systems, agents pass file-delivery gates on 99.4% of attempts, yet mean scores span only 0.1272 to 0.2257 against a 0.9913 expert reference mean. Beyond ranking frontier systems, CMO-Bench provides a diagnostic instrument for closing the gap between fluent deliverable generation and commercially sound decision-making.
- **Key innovations:**
  - Targets the **judgment gap**, not file completion: 160 tasks × 6 work domains × 3 campaign stages, built with senior practitioners and grounded in the IAB Digital Media Buying and Planning Certification.
  - **Sanitized offline workspaces with post-hoc outcomes sealed**, and evaluation that separates file-delivery gates from **3,352 evidence-anchored binary criteria** that credit valid alternatives.
  - Headline result: across 13 frontier systems, **99.4%** of attempts pass the file-delivery gates, yet mean scores are only **0.1272–0.2257** vs a **0.9913** expert reference — a diagnostic for the execution–judgment chasm.

---

## §5 Games

### 5.1 Strategic Imitation of Public Votes in a Hidden-Role Game
- **Authors:** Jialiang Yao
- **Institution/Company:** Department of Statistics and Operations Research, University of North Carolina at Chapel Hill
- **Submitted:** 13 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.20800
- **Abstract:** In the hidden-role game Mafia, an innocent player may vote against a false accuser. A mafia member can cast the same vote to discredit a genuine police officer. Does it help to check whether the voter also publicly nominated the accuser? We varied nominations and ballots independently in a 16-player simulation with scripted agents. In 8,192 paired openings where the mafia chose its night victim by speaking order, checking both actions raised the town's win rate by 2.45 percentage points over checking ballots alone when the mafia imitated only the ballot. When the mafia imitated only the nomination, checking both gained 2.42 points over checking nominations alone. Both advantages persisted in 8,192 fresh openings with uniform night targeting. Under joint imitation, all three rules produced identical winners within each sample. Most additional losses occurred when a second challenge left both rival claimants under suspicion and civilians reverted to their baseline rule. The value of consistency depends on which actions an opponent can coordinate and which claimants survive to face another vote.
- **Key innovations:**
  - Controlled **16-player Mafia simulation** that varies nominations and ballots independently with scripted agents — isolating "consistency checking" from role inference.
  - Checking **both** public actions (nomination + ballot) beats checking ballots alone by **+2.45pp** town win rate when the mafia imitates only the ballot, and beats nominations alone by **+2.42pp** when it imitates only the nomination; both replicate on 8,192 fresh openings with uniform night targeting.
  - Boundary condition: under **joint imitation** all three rules produce identical winners; losses concentrate where a second challenge leaves both claimants suspect and civilians revert to baseline — the value of consistency depends on what an opponent can coordinate and which claimant survives.

> **Games cross-ref:** the freshest competitive-game agent in the wiki remains **Xatu** (`2612.20094`, Pokémon VGC, submitted 12 Dec) — covered in [[synthesis/2026-12-15/game-rl-daily|game-rl-daily 2026-12-15]] §1.1. No new Atari/StarCraft/Dota/Go/chess training paper was visible in this window.

---

## §6 Cross-Referenced (already in wiki)

| arXiv | Title | Where covered |
|-------|-------|---------------|
| [2612.20094](https://arxiv.org/abs/2612.20094) | Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC | [[synthesis/2026-12-15/game-rl-daily]] §1.1 |
| [2612.15876](https://arxiv.org/abs/2612.15876) | RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling (AdKDD@KDD 2026, Meta) | [[synthesis/2026-12-11/arxiv-ai-search]] |
| [2612.12716](https://arxiv.org/abs/2612.12716) | Coordinated Bidding Mechanism for Value Maximizers with Budget and ROI Constraints | [[synthesis/2026-12-11/arxiv-ai-search]] |
| [2612.19625](https://arxiv.org/abs/2612.19625) | Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising (AIRA) | [[synthesis/2026-12-15/arxiv-ai-search]] §5.1 |
| [2612.05056](https://arxiv.org/abs/2612.05056) | Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes | [[synthesis/2026-12-13/arxiv-daily]] §6 |

---

## §7 Coverage Notes

- **Window:** API `submittedDate` shows cs.IR/cs.CL/cs.AI through **2026-12-14 18:59Z**, cs.LG through **2026-12-15 18:57Z**. Dec 15 submissions in cs.IR/cs.CL/cs.AI are not yet visible (announcement lag), so this digest is a Dec 12–15 increment, not a strict trailing-24h report.
- **Lane counts:** LLM/architecture/eval ×4, serving ×1, recommendation & sequential ×7, advertising-adjacent ×1, games ×1. Cross-refs ×5.
- **Topics intentionally not featured:** graph-RAG security (`2612.15364`, `2612.14246`), retrieval infrastructure (BlitzRank++, `2612.22833`; `2612.21696`), agent benchmarks (`2612.22634`, `2612.22933`) — visible in the harvest but outside this digest's lanes or already covered.
- **Affiliation source:** arXiv HTML author/affiliation blocks for most papers; PDF first page for TopoSID, FiGen, DeltaLoop, Strategic Imitation and Xatu (HTML absent or affiliations omitted). FiGen's second affiliation is "Unaffiliated"; it is not inferred as Kuaishou for that author.
- **Scope caveats carried in-text:** Lim-PO is single-author and applies to no-thinking generative recommenders; FacetRec/ReadRec share authors and UCAS affiliation (independent papers); CMO-Bench scores are benchmark results, not production outcomes; HabitSim's gains are on two offline datasets; BigRabbit's baselines are local/consumer-GPU engines, not datacenter serving.
- **Contradictions:** none found between these papers and existing wiki pages. The "sequential dry" claim in the Dec 13–15 digests is **superseded** for this window: six new sequential/generative-recommendation papers appeared.
