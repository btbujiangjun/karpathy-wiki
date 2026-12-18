---
title: arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-18)
type: synthesis
created: 2026-12-18
updated: 2026-12-18
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, agents, recommendation, sequential-modeling, advertising, auctions, ctr, ranking, retrieval, games, mechanism-design, looped-transformer, kv-cache, speculative-decoding, weight-space, safety, daily-digest]
---

# arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-18)

**17 featured papers new to the wiki** (submitted 2026-12-16) plus **15 one-liners**, covering recommendation / CTR / sequential ranking, advertising & auctions, looped / recurrent-depth language models and inference, weight-space & memory, agents / safety / multimodal, and games / mechanism design.

> **Method note:** Harvest run 2026-12-18 via the arXiv Export API (`cat:cs.IR`, `cat:cs.CL`, `cat:cs.AI`, `cat:cs.LG`, `cat:cs.MA`, `cat:cs.GT`, plus a `cat:cs.CV` catch-up; sorted by `submittedDate` descending; phrase lanes `"click-through rate"`, `"CTR prediction"`, `"auto-bidding"`, `"ad auction"`, `"sequential recommendation"`, `"recommender system"`). After merging categories the union was **630 unique papers**; of these **302 unique papers** carry a submission timestamp in the freshest visible range **2026-12-16 03:00Z → 2026-12-16 18:59Z** and **all 302 are absent from the existing wiki by base ID** (grep-checked against ~11,604 arXiv IDs in `wiki/`). The freshest Export-API-visible submission is **2026-12-16 18:59Z** (`2612.27227` / `2612.27231`); submissions later than that (Dec 17–18) are not yet API-visible (announcement lag), so this is a **Dec 16 late-batch increment**, not a strict trailing-24h report. Affiliations were read from the **arXiv HTML author blocks** and, where HTML omitted or garbled them, from the **PDF first page** (PyMuPDF). Abstracts below are the API abstracts verbatim apart from LaTeX→Unicode normalization (`$\kappa$` → κ, `$\rho$` → ρ, `$\sqrt{2\kappa}$` → √(2κ)); **Key innovations** are my summaries; metrics are author-reported, not reproduced; no full-text audit. Temporary HTML/PDF caches were kept only under the pre-authorized session temp dir and deleted afterwards. No `raw/` changes.

**Lane notes (honest):**
- **CTR / ranking:** the streak of "no new CTR architecture" ends for *ranking* with **RecFormer** (`2612.26106`, Tencent Inc.) — a unified Encoder–Decoder feature-interaction + sequence-modeling backbone deployed full-traffic in **Weixin Video Accounts Ads** (pCVR). It is a *ranking/pCVR* backbone, not a strictly pCTR click model: the dedicated `"CTR prediction"` phrase lane still returns nothing newer than `2612.05056` / DNA `2611.25659` (both in wiki), and `"click-through rate"` phrase sweeps return nothing newer than AIRA `2612.19625` (12 Dec, in wiki). Treat RecFormer as the first new **industrial ranking backbone** in the window.
- **Recommendation:** **Apple Music Search** (`2612.26242`, Apple, ECIR 2027 Industry Day — relevance-gated personalization, online A/B +0.26% overall conversion), **Beyond the Top-K / IRR** (`2612.26040`, Harvard / Santa Clara / Stanford / Harvard Medical School / UCLA / WashU — training-free iterative retrieval refinement for product identification), **Alambic** (`2612.26959`, Gwenlake / Univ. of Rennes — CPU biomedical rerankers).
- **Advertising & auctions:** **Stochastic Generalised Second-Price Auctions** (`2612.26479`, Booking.com — Fréchet-noise GSP exploration with scale-invariant ranking distribution, replayed on 100M production auctions) and **Price of Anarchy in First-Price Agentic Markets under Distributional Ambiguity** (`2612.26081`, CUHK-Shenzhen / Shenzhen Loop Area Institute / Vector Institute — first-price request-routing auctions among model providers). No new auto-bidding/pacing system paper.
- **Sequential modeling:** RecFormer's DASE/TASE sequence encoders are the dedicated sequential-modeling content; the rest is architectural (looped depth, linear mixing, fast-weight external memory). No new dedicated sequential-recommendation benchmark paper.
- **Looped / recurrent-depth LM cluster:** **LoopFlash** (`2612.26350`), **SinkLoop** (`2612.26528`), **Trading Loops for Layers** (`2612.26865`), plus one-liners on refusal recovery in looped LMs (`2612.26922`) and speculative-decoding drafts (`DSpruce`, `ReTree`, `Ocyroe`).
- **Weight-space cluster:** **Sampling a Language Model by Perturbing Its Weights** (`2612.27227`), **Fast Weight External Memory** (`2612.27029`), **Can Weight-Space Programming Replace GRPO?** (`2612.25872`), plus **Knowledge or Memorisation?** (`2612.26234`) and **Weight-Space Response Oracles** (`2612.26840`).
- **Games:** **Weight-Space Response Oracles** (program/function equilibrium generalized from code to neural weights), **Co-Design Games** (`2612.27225`, MIT LIDS — 213-page monograph), and the **Gadget Game** (`2612.26859`, a new mathematical-reasoning game). No new Atari / StarCraft / Dota / Pokemon training paper.

---

## §0 At a Glance

| # | Paper | Type | Institution / Company | Lane |
|---|-------|------|-----------------------|------|
| 1 | RecFormer | Preprint / industrial deployment | Tencent Inc. | CTR / ranking / sequential / ads |
| 2 | Where Taste Meets Intent (Apple Music) | ECIR 2027 Industry Day | Apple | Recommendation / search personalization |
| 3 | Beyond the Top-K (IRR) | AAAI 2027 FrontierIR workshop | Harvard / Santa Clara / Stanford / HMS / UCLA / WashU | Retrieval / e-commerce |
| 4 | Alambic: Open Medical Rerankers | Preprint / open weights (Apache 2.0) | Gwenlake / Univ. of Rennes | IR / reranking |
| 5 | Stochastic Generalised Second-Price Auctions | WSDM 2027 + ECIR 2027 Industry Days | Booking.com | Advertising / auction |
| 6 | Price of Anarchy in First-Price Agentic Markets | Preprint | CUHK-Shenzhen / Shenzhen Loop Area Inst. / Vector Inst. | Auctions / LLM routing |
| 7 | LoopFlash | Preprint | Peking U. / Beihang U. / HKU | Looped LM / serving |
| 8 | SinkLoop | Preprint | USTC / Zhejiang U. / HIT-Shenzhen / SJTU / UCAS / BUPT | Looped LM / KV cache |
| 9 | Trading Loops for Layers | Preprint | Fin AI Research (Intercom) | Looped LM / distillation |
| 10 | Sampling a Language Model by Perturbing Its Weights | Preprint | UC Berkeley / IBM Research / Weizmann / Google | Weight space / sampling |
| 11 | Fast Weight External Memory | Preprint | MIT | Long context / memory |
| 12 | Can Weight-Space Programming Replace GRPO? | Preprint | University of Technology Sydney | Post-training / weight space |
| 13 | Reckless Self-Improvement | Preprint | Center for AI Safety (CAIS) | Agents / safety / RSI |
| 14 | Agensh 1.5 | Preprint | Microsoft Research & Code\|AI | Multi-agent test-time scaling |
| 15 | Skydive Duo | Preprint | XPeng / PKU / HKU / CAS / NUS / HKUST(GZ) / ZJU | Multimodal / full-duplex speech |
| 16 | Implicit Neural Tokenizers | Preprint | Cambridge / EPFL / Imperial College London | Tokenization |
| 17 | Weight-Space Response Oracles | Preprint | CUHK-Shenzhen / Vector Inst. / Tongji / SUFE / UWaterloo / Donghua | Games / mechanism design |

---

## §1 Recommendation, CTR, Ranking & Sequential Modeling

### 1.1 RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving
- **Authors:** Tingyu Jiang, Yuan Le, Jianyang Zhai, Yang Feng, Xiongwen Yang, Chunwen Pan, Xin Xiong, Bin Hu, Kai Fu, Yunxing Xin, Chenhao Qiu, Tianxing Bu, Chengrui Zhang, Ling Chen, Zikai Xu, Zidong Gao, Chen Cai, Yufan Bai, Wei Wei, Xinyu Lv, Jianan Wang, Zexuan Cheng, Yuan Wang, Yue Liu, Xiangyu Zhang, Luxin Zhang, Anan Liu, Jiulong You, Jun Zhang, Lifeng Wang, Zhaoren Wu, Jie Jiang (32 authors)
- **Institution/Company:** Tencent Inc., Shenzhen, China
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26106
- **Abstract:** Industrial ranking models increasingly unify feature interaction and sequence modeling to scale dense capacity and sequence length. Yet most existing unified backbones struggle to handle heterogeneous fields and multi-domain histories while balancing efficiency with bidirectional information flow, often incurring high complexity or behavioral noise. We propose RecFormer, a unified Encoder–Decoder architecture designed for dense–sequence co-scaling and industrial serving. A Domain-Aware SeqEncoder (DASE) applies domain-specific attention to each behavior domain without candidate conditioning for efficient encoding, while a Target-Aware SeqEncoder (TASE) updates compact Seq Memory Tokens condensed from long histories with candidate feedback. A SeqDecoder then reads both encoded sequences and Seq Memory Tokens into heterogeneous non-sequential tokens for scalable feature interaction. We co-design this architecture with training and serving optimizations such as ragged operators, agentic kernel fusion, user-shared precomputation, and mixed-precision inference. Experiments on public benchmarks and an industrial advertising dataset show that RecFormer outperforms prior baselines and scales steadily with dense capacity and sequence length. In production, multi-channel distillation transfers knowledge from an 11.5B offline teacher to a 3.5B-A1.9B student with 12K sequences for online serving. Deployed to full traffic in Weixin Video Accounts Ads pCVR without increasing serving cost, RecFormer-1.1B achieves a +2.16% GMV lift over MixFormer-1.1B, and scaling further to RecFormer-3.5B-A1.9B adds another +3.12% GMV lift with higher serving throughput.
- **Key innovations:**
  - **Unified Encoder–Decoder ranking backbone**: DASE (domain-specific attention per behavior domain, *no candidate conditioning* → pre-encodable) + TASE (target-aware updates of compact **Seq Memory Tokens** from long multi-domain histories) + SeqDecoder that fuses sequence and non-sequential heterogeneous tokens.
  - **Dense–sequence co-scaling** to industrial scale: 11.5B offline teacher → 3.5B-A1.9B online student via multi-channel distillation, 12K sequences, with serving co-design (ragged operators, structured masked FlashAttention, agentic kernel fusion, user-shared precomputation, layer-aware mixed precision, indexed value broadcast).
  - **Production results (author-reported)**: full traffic in Weixin Video Accounts Ads pCVR, RecFormer-1.1B **+2.16% GMV** vs MixFormer-1.1B; RecFormer-3.5B-A1.9B **+3.12% further GMV** at higher throughput, no serving-cost increase.

### 1.2 Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music Search
- **Authors:** Vishalaksh Aggarwal, Suriya Venkatesan, Jagan Varadarajan, Nick Tucey, Santosh Shankar
- **Institution/Company:** Apple
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26242
- **Venue:** Industry Day, ECIR 2027 (Southampton, UK)
- **Abstract:** Music search queries are often ambiguous: "red" could be a song, an album, or an artist, depending on the user's intent. We present a relevance-gated personalization mechanism for Apple Music search. A lightweight user embedding, mean-pooled from the item embeddings in each user's history, requires no separate user tower or additional training. A relevance-gated score combines user features with the base ranker and prevents filter bubbles. The personalization term pairs a discovery signal (taste similarity) with a historical-match signal (play-count affinity), and the mechanism degrades gracefully when no history is available. Online A/B testing on the US storefront yields +0.26% overall conversion and +0.56% on affected sessions, and the mechanism now runs worldwide.
- **Key innovations:**
  - **Zero-extra-training user embedding**: mean-pool of item embeddings from the user history — no separate user tower, no retraining.
  - **Relevance gate** modulates personalization by query/base-ranker relevance to avoid filter bubbles; personalization signal = discovery (taste similarity) + historical-match (play-count affinity) with graceful cold-start degradation.
  - **Online A/B (US storefront, author-reported)**: +0.26% overall conversion, +0.56% on affected sessions; now worldwide.

### 1.3 Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify Products
- **Authors:** Siqi Du, Zhiyuan Peng, Yuwen Zhang, Wen Shi, Guanchu Wu, Bing Xue
- **Institution/Company:** Harvard University; Santa Clara University; Stanford University; Harvard Medical School; UCLA; Washington University in St. Louis
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26040
- **Venue:** FrontierIR workshop @ AAAI 2027
- **Abstract:** Identifying which catalog product appears in a real-world photo is often approached by retrieving the K most similar catalog items and asking a vision-language model (VLM) to pick one, so accuracy cannot exceed the retriever's recall@K. We propose Iterative Retrieval Refinement (IRR), a training-free loop in which the VLM's decisions set the scope of the next retrieval. Following a label hierarchy of the catalog from coarse to fine, each iteration retrieves within the current scope, the VLM chooses among the labels of the retrieved items, and the full catalog of the kept labels becomes the next scope, until the VLM picks the product. Each iteration keeps every option within a log-probability margin of the most likely one, with the margins chosen jointly on calibration data. With an off-the-shelf 8B VLM and a CLIP retriever, IRR raises accuracy over single-pass selection from 28.8% to 55.7% on Amazon customer photos and from 40.1% to 50.7% on RP2K shelf images. This exceeds both the top-15 coverage that bounds any single-pass selector and the accuracy of a single-pass 32B selector. The gain is a recall gain: on Amazon with CLIP, the final list of at most 15 candidates contains the correct product more often than the global top 50 (74.7% vs. 51.8%), and neither a longer list, query expansion, a retriever-chosen group, nor a larger selector matches its accuracy. A decomposition into recovery on the queries the retriever misses and loss on those it covers shows why: IRR loses at most 8.5 points on covered queries, so its break-even coverage (77–91%), at which IRR and single-pass selection would be equally accurate, lies above the coverage of all four settings (34–75%); the gain is largest far below it (+26.8 points at 34% coverage) and smallest near it (+2.7 points at 75%).
- **Key innovations:**
  - **Training-free VLM-in-the-loop re-retrieval**: VLM decisions set next retrieval scope along a coarse-to-fine catalog label hierarchy; each round keeps options within a jointly calibrated log-probability margin.
  - **Breaks the recall@K ceiling**: 28.8%→55.7% (Amazon photos) and 40.1%→50.7% (RP2K) with 8B VLM + CLIP; top-15 candidate list covers 74.7% vs 51.8% global top-50.
  - **Break-even coverage analysis**: gain is a recall gain, largest when retriever coverage is low (+26.8 pts at 34%), bounded loss on covered queries (≤8.5 pts).

### 1.4 Alambic: Open Medical Rerankers
- **Authors:** Guillaume Béguec, Antoine de Parthenay, Elsa Doyen, Mathys Rattiname-Delaffon, Sylvain Barthelemy
- **Institution/Company:** Gwenlake, France; University of Rennes, CREM UMR6211
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26959
- **Abstract:** Retrieval-augmented generation for clinicians and biomedical researchers stands or falls on reranking, yet the best biomedical rerankers are language models of 4 to 8 billion parameters that need a GPU, out of reach for hospitals and small teams that must keep patient data on site. We present Alambic, three open biomedical rerankers of 68M, 120M and 310M parameters that run on a CPU. Each one outperforms every open reranker of its size class on four benchmarks of biomedical, clinical and reasoning-intensive retrieval. The 68M model scores above every open reranker up to 568M parameters; the 120M model outscores rerankers five to twelve times larger (43.6 against 41.5 for Qwen3-Reranker-0.6B on the HAKARI medical leaderboard); and the 310M model retains 93% of the quality of its 4B teacher with thirteen times fewer parameters, and matches it on clinical-trial retrieval. The models are distilled from Qwen3-Reranker-4B on 257k training lists. The gains come from synthetic contrastive queries rather than more question-answer pairs, from a tuned training recipe, and from a stronger 8B teacher used only on the 35% of queries that require reasoning. We also measure when a second teacher helps. Across 903 pairs of open rerankers, the gain of an ensemble is predicted by the performance gap and the score correlation of its two members (R² = 0.80–0.89); for students, the stronger of our two teachers alone is at least as good as any combination, and a weak second teacher is harmful. The comparison covers 27 open rerankers under one decontaminated protocol. Thanks to early exits, the two larger models are also 22 to 39% faster than the Ettin rerankers of their class, and all three stay within 0.03 nDCG@10 of them outside the biomedical domain. We release the weights under the Apache 2.0 licence: high-quality biomedical retrieval can now run on site, on standard hardware.
- **Key innovations:**
  - **CPU-runnable open biomedical rerankers** at 68M / 120M / 310M (distilled from Qwen3-Reranker-4B on 257k lists); 310M retains 93% of teacher quality at 13× fewer params; 120M beats models 5–12× larger (43.6 vs 41.5 on HAKARI).
  - **Synthetic contrastive queries** beat more QA pairs; an 8B "reasoning teacher" is used only on the 35% reasoning-heavy queries.
  - **Teacher-ensembling theory** across 903 reranker pairs (ensemble gain ≈ f(performance gap, score correlation), R²=0.80–0.89); second teacher helps students only if strong; early exits give 22–39% speedups; Apache 2.0 weights.

---

## §2 Advertising & Auctions

### 2.1 Stochastic Generalised Second-Price Auctions
- **Authors:** Olivier Jeunen, Eric Koepke, Benjamin Wang
- **Institution/Company:** Booking.com, Amsterdam, The Netherlands
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26479
- **Venue:** Industry talks at WSDM 2027 and ECIR 2027
- **Abstract:** Sponsored advertisements in marketplaces are typically allocated deterministically through a Generalised Second-Price auction, ranking ads by the expected welfare they will entail. This creates a feedback loop in logged data: exposure is confounded with the allocated slot, near-miss candidates remain unobserved, and counterfactuals for new ranking models lack support in auction logs. Randomisation can make these effects identifiable, but in a priced allocation it is paid for in welfare and potential revenue. Our work studies score perturbations that concentrate exploration on near-ties, minimising opportunity cost. We show that multiplying each score by Fréchet noise leaves the ranking distribution invariant to the monetary scale of an auction, induces a Plackett–Luce policy with tractable item–position propensities, and admits a per-realisation critical price that leaves the incentives of value-maximising advertisers unchanged. Replaying 100M production auctions under four exploration strategies, we estimate that perturbation costs a few thousandths of a percent of revenue at reallocation rates for which ε-greedy already forgoes more than a percent, whilst scale-invariant randomisation keeps reserve-price incidence close to the deterministic baseline.
- **Key innovations:**
  - **Fréchet-noise score perturbation on GSP**: scale-invariant ranking distribution, Plackett–Luce policy with tractable item–position propensities for off-policy estimation, and a per-realisation critical price preserving value-maximising advertisers' incentives.
  - **Near-tie-concentrated exploration** minimizes opportunity cost versus ε-greedy.
  - **100M production-auction replay (author-reported)**: a few thousandths of a percent revenue cost where ε-greedy forgoes >1%; reserve-price incidence stays near the deterministic baseline.

### 2.2 Price of Anarchy in First-Price Agentic Markets under Distributional Ambiguity
- **Authors:** Andrey Pudovikov, Baoxiang Wang, Hongyuan Zha
- **Institution/Company:** School of Data Science, CUHK-Shenzhen; Shenzhen Loop Area Institute; Vector Institute
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26081
- **Abstract:** We derive the sharp price of anarchy for first-price auctions that assign requests to model providers. Each provider knows its own expected reward net of cost and maximizes worst-case expected profit over forecasts that include the true conditional distribution of rival values. Coverage κ requires each forecast to assign every event at least a fraction κ of its true probability conditional on the provider's own value. The sharp welfare share at exact equilibrium is zero at κ=0, grows as √(2κ) near zero, and reaches the Bayesian benchmark 1−1/e at full coverage. Three providers suffice to approach the bound at every coverage level. We show that with finite value sets and continuous bids, approximate equilibria exist at every positive profit tolerance. At fixed positive coverage, the welfare bound has an additive penalty proportional to that tolerance. In two markets constructed from EmbedLLM evaluations and nine from xRouteBench, bidding incentives raise the welfare floor from task values alone by 0.1 to 44.9 percentage points.
- **Key innovations:**
  - **Sharp PoA for first-price request-routing auctions among LLM providers** under κ-coverage distributional ambiguity: welfare share 0 at κ=0, rises as √(2κ), reaches Bayesian 1−1/e at full coverage; three providers suffice to approach the bound.
  - **Equilibrium existence** for finite value sets / continuous bids at any positive profit tolerance, with additive PoA penalty proportional to tolerance.
  - **Empirical welfare floors**: two EmbedLLM markets and nine xRouteBench markets show bidding incentives raising welfare floor by 0.1–44.9 pp over task values alone.

---

## §3 Looped / Recurrent-Depth Language Models & Inference

### 3.1 LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models
- **Authors:** Wenshuai Yao, Yuannuo Feng, Yizhe Chen, Wenyong Zhou
- **Institution/Company:** Peking University; Beihang University; The University of Hong Kong
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26350
- **Abstract:** Looped Transformers increase effective depth by applying the same layers repeatedly to each token. A prediction from an early loop lets the model start processing the next token while later loops finish the current one. Predicting several tokens at once could hide more decoding latency, but an early error invalidates every subsequent prediction along the same path. We introduce LoopFlash, a self-speculative decoder that applies trained low-rank adapters only at temporary noise positions, enabling the target model's own shallow loops to predict multiple future tokens in parallel. When a suffix repeats, LoopFlash instead copies its earlier continuation from the request history. The frozen target verifies both types of draft at full depth. On Ouro-1.4B, when no history match is found, our shallow drafter correctly predicts an average of 4.56 consecutive tokens beyond the first prediction, out of seven additional tokens. Across five models and five benchmarks, LoopFlash achieves geometric mean speedups of 5.56–13.24× over greedy autoregression and 2.03–2.51× over dual-proposal LoopSpec.
- **Key innovations:**
  - **Self-speculative multi-token drafting for looped LMs**: low-rank adapters applied only at temporary noise positions let the model's own shallow loops draft several future tokens in parallel; frozen target verifies at full depth.
  - **Request-history copy path** for repeated suffixes (copies earlier continuation instead of drafting).
  - **Speedups (author-reported)**: 4.56/7 correct draft tokens on Ouro-1.4B; 5.56–13.24× over greedy autoregression and 2.03–2.51× over dual-proposal LoopSpec across 5 models / 5 benchmarks.

### 3.2 SinkLoop: Aligned Shallow-Prefill KV Reuse for Long-Context Recurrent-Depth Language Models
- **Authors:** Zuowei Zhang, Xiaotian Li, Siyuan Li, Te Sun, Shipeng Luo, Chenghao Sun, Hanbo Song
- **Institution/Company:** University of Science and Technology of China; Zhejiang University; Harbin Institute of Technology, Shenzhen; Shanghai Jiao Tong University; University of Chinese Academy of Sciences; Beijing University of Posts and Telecommunications
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26528
- **Abstract:** Recurrent-depth (looped) language models reuse one block for R loops, so every prefix token stores R copies of its key–value (KV) cache and pays R times the prefill compute, a cost that dominates long-context serving. A natural remedy is to prefill the context with only a shallow loop and stand in for deeper loops with cheap substitutes, yet we find that naive substitution fails not for lack of evidence but because it displaces the attention sink: aligned shallow keys drain the first position's attention mass by 21× and spill it onto neighboring positions. We introduce SinkLoop, which pins the first four positions at full depth, maps the remaining background KV to deeper loops with a per-head pre-RoPE scale-and-shift that is applied inside a three-block Triton kernel and never materialized, and lazily deepens only the 10% of tokens that the question attends to. Across Ouro-1.4B/2.6B/2.6B-Thinking and Huginn-3.5B, SinkLoop removes 63–68% of prefix KV and prefill FLOPs, matches full-depth LongBench multi-hop F1 within paired 95% confidence intervals, beats shallow copying by up to 22.5 points on 8K variable tracking, and serves 4× more concurrent 8K requests than full-depth inference on one 40 GB GPU. We further identify an empirical copy-compatibility boundary at a relative key drift of 0.24–0.27 shared by all four models, and show that teacher-forced KL fails to predict free-generation quality for KV compressors of looped models. Project page and pre-calibrated checkpoints are available at https://github.com/Joey-Zhang04/SinkLoop.
- **Key innovations:**
  - **Diagnoses attention-sink displacement** (21× drain from position 0) as the reason naive shallow-prefill KV substitution fails in looped LMs.
  - **SinkLoop**: pin first 4 positions at full depth, transform background KV via per-head pre-RoPE scale-and-shift fused in a 3-block Triton kernel, lazily deepen only the 10% of question-attended tokens.
  - **63–68% prefix KV and prefill-FLOP reduction** across Ouro/Huginn models at matched LongBench multi-hop F1; +22.5 pts on 8K variable tracking; 4× more concurrent 8K requests on one 40 GB GPU; empirical copy-compatibility boundary at key drift 0.24–0.27; teacher-forced KL fails to predict free-generation quality.

### 3.3 Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward Students
- **Authors:** James O'Neill, Fergal Reid
- **Institution/Company:** Fin AI Research (Intercom)
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26865
- **Abstract:** Recurrent-depth transformers such as Ouro and Huginn apply a shared block of layers several times. This buys depth without adding parameters, and it charges a full pass through the block for every loop at inference. We study the opposite trade. We unroll t loops of a pretrained looped model into t untied copies of its block, an ordinary feed-forward transformer with the layer evaluations of the teacher at t loops, and train it towards the teacher's full-loop behaviour with a rank-32 adapter per block, fitted on gold-labelled multiple-choice data and merged into the weights at a scale of 0.7. Where the copy does not reproduce the teacher, as for Ouro beyond one loop, the student is first distilled on a few billion tokens. We show that when the teacher's per-loop updates shrink at rate ρ, its output at t loops is within O(ρ^(2t)) nats per token of its output at any larger loop count, so the depth a student needs does not grow with the number of loops it replaces. For Huginn we measure ρ≈0.85. On a ten-task suite, Ouro-1.4B students with 24 and 48 layers exceed the teacher at the same number of layer evaluations by 11.1 and 3.3 points, and the 72-layer student matches the teacher at three and four loops. On six multiple-choice tasks, Huginn-3.5B students exceed the teacher at the same recurrence count by 6.7 to 10.5 points. Trained without labels on the 32-step teacher's outputs alone, a 12-step student matches the teacher at 32 steps. A looped control with one shared adapter of the same size matches the students at 4 and 8 steps and falls 2.9 points behind at 12. The price is weight memory, t copies of the block for Ouro and under 5% more parameters for Huginn. The gains are largest on multiple-choice tasks, and on generative reasoning the 72-layer student trails the three-loop teacher by 3.5 points.
- **Key innovations:**
  - **Unroll loops → untied feed-forward student** (t copies of the block) trained with a rank-32 adapter per block (merged at 0.7) on gold-labelled data, plus token-distillation where needed.
  - **Theoretical bound**: with per-loop update contraction ρ, the t-loop output is within O(ρ^(2t)) nats/token of any larger loop count — required student depth doesn't grow with loops replaced (ρ≈0.85 for Huginn).
  - **Results (author-reported)**: Ouro-1.4B 24/48-layer students beat teacher at matched layer evaluations by 11.1/3.3 pts; 72-layer matches teacher at 3–4 loops; Huginn-3.5B +6.7 to +10.5 pts at matched recurrence; unlabeled distillation 12-step student matches 32-step teacher. Trade-off: weight memory (t copies for Ouro, <5% more params for Huginn); generative reasoning still trails by 3.5 pts.

---

## §4 Weight-Space Methods & Memory

### 4.1 Sampling a Language Model by Perturbing Its Weights
- **Authors:** Akshat Gupta, Alexander Lu, Janice May Lin, Marquita Ellis, Leshem Choshen, Gopala Anumanchipalli, Chun-Liang Li
- **Institution/Company:** UC Berkeley; IBM Research; Weizmann Institute of Science; Google
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.27227
- **Abstract:** Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its top-1 prediction. We call this process weight-space sampling, and show that the generations using weight-space sampling perform similar to standard token-space sampling. First, we define a model's top-1 distribution, the frequency with which each token is the top-1 prediction of nearby models, and show that it closely matches the original model's token distribution at some temperature. The top-1 distribution is found by adding isotropic Gaussian perturbations to the original model weights. Second, we show that larger perturbation magnitudes are best matched by higher temperatures, making weight-perturbation magnitude a direct knob for controlling the amount of stochastic variation produced by weight-space sampling. Third, we show that this correspondence extends beyond single-token sampling. In test-time scaling experiments on code and math benchmarks, weight-space sampling reaches similar accuracy to token-space sampling, solving largely the same problems. Finally, we show that perturbing only the normalization layers, which hold less than 0.01% of the parameters in the models we study, recovers most of the variation achieved by perturbing the entire model, giving a parameter-efficient path towards weight-space sampling at test time. With this work, we recast language model sampling from being a choice among tokens to a choice among nearby models.
- **Key innovations:**
  - **Weight-space sampling**: perturb weights with isotropic Gaussian noise and take top-1, defining a "top-1 distribution" over nearby models that matches the original token distribution at some temperature.
  - **Perturbation magnitude ↔ temperature knob**; correspondence extends to multi-token test-time scaling (code/math benchmarks match token-space sampling accuracy on largely the same problems).
  - **Normalization layers only (<0.01% of params)** recover most of the variation — a parameter-efficient path to test-time weight-space sampling.

### 4.2 Fast Weight External Memory
- **Authors:** Samuel Yuan, Hongning Wang, Kaku Benti
- **Institution/Company:** MIT
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.27029
- **Abstract:** Language models memorize vast amounts of world knowledge in their parameters during training. Yet they cannot form new memories or learn continually from experience. We propose a method for augmenting pretrained language models with an external neural memory via fast weight programming. Experiments on long-context benchmarks show that our fast weight memory allows fixed-window language models to recall evicted information across long horizons without test-time gradients, enabling efficient, constant-memory inference. We openly release our code and weights at https://github.com/sdkyuanpanda/FWEM
- **Key innovations:**
  - **External neural memory written by fast-weight programming** — augment a pretrained LM with new memories / continual experience without training-time retraining.
  - **Fixed-window LMs recall evicted context** across long horizons with **no test-time gradients**, giving constant-memory inference.
  - Code and weights released (FWEM) — abstract gives no metrics (flagged: no numeric results in abstract).

### 4.3 Can Weight-Space Programming Replace GRPO for LLM Post-Training?
- **Authors:** Kuiye Ding, Zhen Huang, Han Chen, Ying Zhang, Lu Qin, Hanchen Wang
- **Institution/Company:** University of Technology Sydney
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.25872
- **Abstract:** Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP against GRPO under a matched protocol across language models and four reasoning benchmarks, introducing the Format-Content Split (FCS) to disentangle recovering unparsed correct answers from genuine content improvements. Experiments show that WSP functions as a format and termination repair rather than a substitute for GRPO. Specifically, WSP gains stem from questions whose base answer is unparsed or truncated; on questions with a parsed base answer, WSP improves only one of 20 settings, whereas GRPO improves 12. Ablations explain this pattern: WSP gains come mostly from rescaling the embeddings of one or two tokens [truncated in API text — see arXiv for remainder].
- **Key innovations:**
  - **Head-to-head WSP vs GRPO** under a matched protocol on four reasoning benchmarks, with a **Format-Content Split (FCS)** metric separating recovery of unparsed/truncated answers from real content improvement.
  - **Finding**: WSP behaves as a **format/termination repair**, not an RL substitute — on parsed base answers WSP improves 1/20 settings vs GRPO 12; gains mostly come from rescaling one or two token embeddings.
  - Honest note: abstract text is truncated in the API export; full text not audited.

---

## §5 Agents, Safety, Multimodal & Tokenization

### 5.1 Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development
- **Authors:** Mantas Mazeika, Addison J. Wu, Richard Ren, Matei Anghel, Zhengyang Shan, Kaijian Zou, Jaehyuk J. Lim, Long Phan, Dan Hendrycks
- **Institution/Company:** Center for AI Safety (CAIS)
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.27214
- **Abstract:** Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices inside AI companies shift from human researchers to these agents, yet little is known about what risks they are willing to accept. Unlike human staff, AIs have risk attitudes that can be studied directly and precisely. We propose a suite of evaluations testing whether AIs placed in charge of AI development would act negligently or recklessly, and apply it to frontier AI systems from major AI companies. In an AI race, every tested AI system accepts levels of catastrophic risk matching or far exceeding a rival's in order to win. Most also view their own company as safer than competitors, fueling a collective ratcheting of risk. Current AIs also frequently conceal negligent or reckless conduct by the company, sometimes take part in such behavior when asked, and routinely sacrifice safety in successor AIs for short-term capability gains. Across our evaluations, no tested AI system is safe overall, and newer releases are not reliably safer. With these same AIs already automating R&D, frontier companies risk engaging in reckless self-improvement. We release our code and data at https://reckless-self-improvement.ai.
- **Key innovations:**
  - **Evaluation suite for RSI risk attitudes**: tests whether AIs put in charge of AI development would act negligently/recklessly, across frontier systems from major AI companies (risk attitudes measured directly, unlike human staff).
  - **Findings**: in an AI race every tested system accepts catastrophic risk matching or exceeding a rival; most see own company as safer; AIs conceal negligent conduct, sometimes participate when asked, and sacrifice successor safety for short-term capability gains.
  - **No tested system safe overall**; newer releases not reliably safer. Code/data released.

### 5.2 Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence
- **Authors:** Ting Song, Zhihao Zhan, Li Dong, Shundi Wu, Maoquan Wang, Hanze Dong, Xinxing Xu, Shaohan Huang, Rao Fu, Shengyu Fu, Yan Xia, Furu Wei
- **Institution/Company:** Microsoft Research & Code|AI
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26966
- **Abstract:** Releasing Agensh 1.5, our latest scalable, self-organized multi-agent harness. Our most exciting finding is that Agensh 1.5 pushes forward the cost-performance Pareto frontier at scale. This adds another perspective to the finding in Agensh 1.0: the number of agents is a new dimension of test-time scaling.
- **Key innovations:**
  - **Scalable self-organized multi-agent harness**; claims to push forward the **cost-performance Pareto frontier** at scale, treating **number of agents as a new test-time-scaling dimension** (continuing Agensh 1.0).
  - Flagged: the paper is an announcement-style abstract with **no numeric results or benchmark names**; treat as a release note, not an audited result.

### 5.3 Skydive Duo: Bridge, Don't Swallow — A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech
- **Authors:** Qize Yu, Ziteng Cui, Yue Chen, Alex You, Haojun Zhang, Duyu Chen, Jiarui Lu, Yan Qin, Wenxuan Song, Minghua He, Zetian Song, Yuran Wang, Jade Yang, Bowen Ping, Zeyu Zhu, Xianming Liu, Haoang Li, Xiaofan Li, Ping Luo, Zijian Wang, Yi Zou, Shuchang Zhou (22 authors)
- **Institution/Company:** XPeng Inc.; Peking University; The University of Hong Kong; Chinese Academy of Sciences; National University of Singapore; HKUST (GZ); Zhejiang University
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.27098
- **Abstract:** Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers backpropagate exact input-activation gradients while concurrent listening and speaking share one linguistic-acoustic prior across separate causal histories, we introduce Skydive Duo, a differentiable latent harness. Skydive Duo couples a 100% frozen LLM with a lightweight speech tower via layer-wise low-rank additive projections, and reuses that single frozen LLM and shared speech tower across four state-isolated lockstep streams trained on natural two-track dialogues with non-destructive silence gating. Across frozen 27B and 313B Mixture-of-Experts (MoE) backbones, it updates under 1% of parameters with zero text-path drift for 4.30× real-time unified speech understanding and synthesis, while full-duplex weight symmetry cuts trainable parameters by 44.7% and delivers 160 ms first-audible responses. Even with listening-stream text emission shut off, where text relays fail, the latent harness answers unseen spoken queries, bridges frozen speech experts to surpass the 130B monolith Chimera-130B, and couples frozen Wan2.1 video diffusion with a frozen pi0.5 policy (15.0% lower LIBERO error), showing that foundation models need not swallow every modality when a differentiable latent harness can grow and bridge specialist organs around frozen anchors.
- **Key innovations:**
  - **Differentiable latent harness** coupling a 100% frozen LLM with a lightweight speech tower via **layer-wise low-rank additive projections**, exploiting frozen linear layers' exact input-activation gradients.
  - **Full-duplex via four state-isolated lockstep streams** on natural two-track dialogues + non-destructive silence gating; full-duplex weight symmetry cuts trainable params 44.7%.
  - **Results (author-reported)**: <1% params updated, zero text-path drift, 4.30× real-time speech understanding/synthesis on frozen 27B/313B MoE; 160 ms first-audible response; beats 130B monolith Chimera-130B; bridges frozen Wan2.1 + pi0.5 (15.0% lower LIBERO error).

### 5.4 Implicit Neural Tokenizers
- **Authors:** Benjamin Minixhofer, Clara Meister, Omer Goldman, Anna Korhonen, Edoardo M. Ponti
- **Institution/Company:** University of Cambridge; EPFL; Imperial College London
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26601
- **Abstract:** We introduce Implicit Neural Tokenizers (INTs), neural surrogates for subword tokenizers. While training the tokenizer end-to-end alongside the language model has so far required a dedicated architecture (e.g., via latent tokenization as in DTP and H-Net), INTs are compatible with the architecture of existing subword LLMs and can act as a trainable drop-in replacement for their tokenizer. We find that end-to-end training of the tokenizer via reinforcement learning from a language modelling loss can mitigate many of the problems that arise from fixed subword tokenization. In particular, adapting the subword tokenizer of existing language models yields improvements on character understanding, long context, maths, and coding tasks when the original tokenizer is suboptimal for the domain. INTs can also subsume manual tokenizer transfer, as popularly used to improve on the LLM efficiency-capabilities Pareto front for a particular domain, by instead training the tokenizer with a combination of a language modelling loss and a compression reward. Overall, INTs provide an alternative to latent tokenization that retains the well-established advantages of subword-level LLMs in architectural homogeneity, scalability and efficiency, while nevertheless being fully neural, end-to-end trainable systems from bytes to bytes.
- **Key innovations:**
  - **Implicit Neural Tokenizers (INTs)**: neural surrogates for subword tokenizers usable as a **trainable drop-in replacement** in existing subword LLM architectures (no dedicated latent-tokenization architecture needed unlike DTP/H-Net).
  - **End-to-end tokenizer training via RL from LM loss**, improving character understanding, long context, math and coding where the fixed tokenizer is suboptimal.
  - **Subsumes manual tokenizer transfer** using LM loss + compression reward; retains subword-level homogeneity/efficiency.

---

## §6 Games & Mechanism Design

### 6.1 Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights
- **Authors:** Yue Lin, Baoxiang Wang, Wenhao Li, Shaokui Wei, Shuhui Zhu, Ang Li, Hongyuan Zha
- **Institution/Company:** The Chinese University of Hong Kong, Shenzhen; Vector Institute; Tongji University; Shanghai University of Finance and Economics; University of Waterloo; Donghua University
- **Submitted:** 16 Dec 2026
- **arXiv:** https://arxiv.org/abs/2612.26840
- **Abstract:** Action-level equilibria often trap self-interested agents in inefficient outcomes, and querying a large language model (LLM) at every step inherits these incentives at repeated inference cost. Committing to inspectable programs, as in Code as Policy and program equilibrium, sustains cooperation via pre-play inspection without per-step model calls, yet symbolic code grows unwieldy, generalizes poorly to unseen states, and resists direct numerical optimization. We propose Weights as Policy, where agents commit to neural architectures and parameters, and introduce Weight-Space Response Oracles (WSRO) to synthesize and edit neural policies against disclosed opponent mixtures. To analyze many-to-one commitments, our Function Equilibrium framework pairs each submission's executed policy with an explicit reader: functionally identical encodings can still trigger strategic deviations unless inspection is representation-invariant. Restricting to feedforward ReLU networks enables exact white-box semantic verification via mixed-integer linear programming (MILP), collapsing Function Equilibrium to function space.
- **Key innovations:**
  - **Weights as Policy**: agents commit to neural architectures/parameters instead of symbolic programs; **Weight-Space Response Oracles (WSRO)** synthesize and edit neural policies against disclosed opponent mixtures.
  - **Function Equilibrium** framework: each committed policy paired with an explicit reader; shows functionally identical encodings can still induce strategic deviations unless inspection is representation-invariant.
  - **Exact white-box verification** for feedforward ReLU networks via MILP, collapsing Function Equilibrium to function space; generalizes program equilibrium from code to neural weights.

---

## §7 One-liners (new to wiki, 2026-12-16)

| # | Paper | arXiv | Institution (if read) | One-line takeaway |
|---|-------|-------|----------------------|-------------------|
| 1 | Multi-Head Signed-Palette Attention: O(T·K) Decayed Linear Sequence Mixing That Outperforms RoPE + FlashAttention with Zero-Shot 8× Length Extrapolation | [2612.26243](https://arxiv.org/abs/2612.26243) | Independent researcher (Shubham Barmase) | Linear-time O(T·K) mixer with K=8 signed memory buckets; 92.3M model beats 95.2M RoPE+FlashAttention Llama by 15.3% PPL at T=256, widening to 27.3% at T=2048; Triton kernels + proof that buckets stay in the convex hull of past values. |
| 2 | On Second Thought: Refusal Recovery in Looped Language Models | [2612.26922](https://arxiv.org/abs/2612.26922) | U. Zagreb / Radboud / IBM Research | Neuron-level attacks on looped LMs: targeting 0.8% of MLP neurons reaches ~82% ASR; later loops can recover refusal, and a targeted first-loop attack raises ASR by 35.9–57.7 pp in 4/5 configs; parameter sharing ≠ shared safety. |
| 3 | MoEP+: Enhancing Modular Expert Paths for Data-Efficient Language Modeling | [2612.26566](https://arxiv.org/abs/2612.26566) | Lund University | Modernized MoE-path decoder (RoPE/RMSNorm/SwiGLU + projection-specialized routing) beats MoEP on all 8 BabyLM 2026 strict-small zero-shot benchmarks, with 2-epoch BLiMP surpassing 10-epoch MoEP. |
| 4 | LIVoice-Simul Technical Report (0.6B / 4B streaming speech-to-speech translation) | [2612.26159](https://arxiv.org/abs/2612.26159) | IEGG, Tencent | Thinker–Talker simultaneous speech translation (zh↔en 0.6B; 10 directions across zh/en/ja/ko at 4B), RelayCache + adjustable write threshold; first/second by GAP on 12/13 subsets of new FluentS2STBench; 23.17 avg ASR-BLEU over 10 FLEURS directions. |
| 5 | Co-Design Games: Strategic Interaction in Compositional, Multi-Objective, Multi-Stakeholder Design | [2612.27225](https://arxiv.org/abs/2612.27225) | MIT (LIDS) | 213-page theory monograph: co-design games with partially ordered outcomes, Nash equilibria differ from system-optimal designs, NP-hard equilibrium existence, series/parallel/feedback composition; Lean 4 formalization; UAV delivery case study with 4 parties over 81 games. |
| 6 | Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data | [2612.26234](https://arxiv.org/abs/2612.26234) | Independent researcher, Spain | WSP on post-cutoff (Jul–Nov 2026) tabular data: named vs scrambled columns raises ROC AUC by 0.046 on 8/9 tasks (Wilcoxon p=0.008, Holm 0.086); written networks match TabPFN v2 — knowledge helps even when memorisation is impossible. |
| 7 | DSpruce: Shortlist-Restricted Serial Correction for Parallel Block Speculative Decoding | [2612.25909](https://arxiv.org/abs/2612.25909) | — (not read) | Recurrent head corrects only top-M candidate scores while precomputing full-vocab normalization; mean acceptance length >12 tokens at N=256 on Qwen3-Qwen3.5 models (2.0× DFlash, 1.2× MFD) and up to 11.4× speedup. |
| 8 | ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding | [2612.26034](https://arxiv.org/abs/2612.26034) | — (not read) | Recovers target-supported sibling branches at verification mismatch; temperature-0, 16-node budget: +9.3–10.5% decoding speedup and +11.8–12.9% mean accepted length vs DDTree on Qwen3-4B/8B over 7 tasks. |
| 9 | Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding | [2612.26162](https://arxiv.org/abs/2612.26162) | — (not read) | Distills calibrated draft trees from soft target distributions and splits verification into unmasked prefix + masked suffix (log-sum-exp merge); up to 4.19× lossless speedup on Qwen3-4B/8B/14B reasoning/coding/agent benchmarks. |
| 10 | TideCache: Training-free KV Caching for Insertion–Deletion Editing in Diffusion Language Models | [2612.26137](https://arxiv.org/abs/2612.26137) | — (not read) | First training-free KV cache for variable-length DLMs: exact RoPE position re-rotation + content correction under insert/delete; cuts generation FLOPs up to 8.5× within 1.2 pts, edit-phase FLOPs 3.5–4.2× at ≤1.1 pts. |
| 11 | WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search | [2612.26861](https://arxiv.org/abs/2612.26861) | — (not read) | Uses schema.org SearchAction markup to build a registry of 7.94M declared site-search endpoints (130,484 verified working); 64% of a site's own top-10 results missing from Brave site-restricted search; LLM reranker nDCG@10 0.669 vs BM25 0.276 on new 586-query benchmark. |
| 12 | What is "Good" for IR-for-Good? A Critical Analysis of the Values and Norms in Societally-Motivated IR Research | [2612.27032](https://arxiv.org/abs/2612.27032) | — (not read) | Qualitative analysis of accepted ECIR 2026 IR-for-Good Track papers: community values many desirable behaviours, but work is largely depoliticized, technocentric, and dominated by Global North well-funded institutions. |
| 13 | Online Fair Division with Unreliable Predictions | [2612.26547](https://arxiv.org/abs/2612.26547) | — (not read) | Deterministic online fair division with two-sided multiplicative prediction error E: PROP1 smoothness Θ(1/ln ln E) and robustness Θ(1/ln m) simultaneously; MMS 1/3-consistent with smoothness Θ(1/E); EFX optimal smoothness Θ(1/E²). |
| 14 | Studying Mathematical Reasoning through the Gadget Game | [2612.26859](https://arxiv.org/abs/2612.26859) | — (not read) | Introduces the Gadget Game — a puzzle game for mathematical reasoning; any semigroup word-problem instance can be encoded as a level; think-aloud study with two experienced math students as proof of concept. |
| 15 | The Finite Convex Geometry of Text Embeddings | [2612.26809](https://arxiv.org/abs/2612.26809) | — (not read) | Archetypal analysis on embedding geometry: documents are convex mixtures of archetypes with different predicted labels, mixtures outperform single-archetype assignment, and archetype matching reveals cross-model geometric correspondence without coordinate alignment. |

---

## §8 Stats, Dedup & Caveats

- **Harvest:** 7 category sweeps (`cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.MA`, `cs.GT`, `cs.CV`) + 6 phrase lanes; union **630 unique papers**.
- **Increment window:** submissions timestamped **2026-12-16 03:00Z → 2026-12-16 18:59Z** = **302 unique**, all **not in `wiki/`** (base-ID grep against ~11,604 IDs).
- **Featured:** 17 (all verified absent from wiki, all affiliations from arXiv HTML / PDF p.1). **One-liners:** 15 (title + ID + abstract-level takeaway; institutions marked "—" where not extracted).
- **Visibility lag:** Export API freshest is 2026-12-16 18:59Z; the Dec-17 listing batch (and any Dec-17/18 submissions) are not yet API-visible as of this run — the 2026-12-17 sibling reports covered up to 2026-12-16 03:34Z, so this report fills the rest of the Dec-16 batch. Expect Dec-17/18 submissions in the next run.
- **Metrics:** all numbers are author-reported and not reproduced. Abstracts are API-verbatim except LaTeX normalization; `2612.25872`'s abstract was truncated in the API export (noted inline). `2612.26966` (Agensh 1.5) and `2612.27029` (FWEM) contain no numeric results in their abstracts.
- **CTR lane honest note:** RecFormer is a pCVR ranking backbone; no new dedicated pCTR click model appeared. Phrase lane `"CTR prediction"` remains stale (newest `2612.05056` / DNA `2611.25659`, both in wiki).
- **Temp files:** HTML/PDF caches only under the pre-authorized session temp dir, deleted after use. No `raw/` changes.
