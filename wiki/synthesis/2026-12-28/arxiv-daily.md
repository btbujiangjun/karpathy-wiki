---
title: arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-28)
type: synthesis
created: 2026-12-28
updated: 2026-12-28
sources: [arxiv.org]
tags: [arxiv, daily, ai, llm, inference, serving, sparse-attention, kv-cache, diffusion-lm, looped-lm, reasoning, agents, agent-memory, agent-security, recommendation, ir, sequential-modeling, time-series, forecasting, auctions, mechanism-design, game-theory, multi-agent, ctr-dry, daily-digest]
---

# arXiv Daily — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-28)

**24 featured papers + 24 one-liners, all new to the wiki** — a **delayed-visibility Dec-24 edition**. The arXiv Export API had **no 2025-12-25/26/27/28 entries visible** at harvest time (strict trailing-24h and `submittedDate:[202612250000 TO 202612280059]` sweeps returned 0), while the freshest visible submission remained **`2026-12-24T18:59:57Z`** (`2612.41457`). This report therefore covers Dec-24 papers that were not yet absorbed into earlier wiki pages. It is intentionally disjoint from the 10 Dec-24 picks already recorded in [arxiv-paper-check (2026-12-27)](../2026-12-27/arxiv-paper-check.md), which are cross-referenced but not repeated.

> **Method note:** Harvest run 2026-12-28 via the arXiv Export API (`cat:cs.AI/LG/CL/IR/MA/GT/CV/CR/stat.ML/OS`, 600 entries each, `submittedDate` desc, paged 200; plus explicit `submittedDate:[202612250000 TO 202612280059]` sweeps which returned 0). API response header `updated` 2026-12-25T02:00:30Z; freshest visible submission **`2026-12-24T18:59:57Z`**. **5,228 unique** base IDs harvested; **13,208** arXiv IDs already present under `wiki/` before this page (regex scan). In-window recent new-to-wiki by date: Dec-22 **507**, Dec-23 **499**, Dec-24 **398**. **Selection:** all 24 featured + 24 one-liners are from Dec-24, new-to-wiki at selection time, and checked absent from prior synthesis pages; the 10 IDs already featured in the 2026-12-27 paper-check (`2612.41450/41435/41397/41318/41241/41137/40698/40988/40566/41454`) are excluded. Affiliations were read from **PDF page 1** (PyMuPDF text extract) for the featured papers where noted; no affiliation was invented. Abstracts are quoted/paraphrased from arXiv metadata; **key innovations/metrics are my summaries of author-reported claims, not reproduced**. Temporary harvest/PDF files were written only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/` and deleted after use; **no `raw/` changes**.

**Lane notes (honest):**
- **CTR / CVR / ad-ranking / bidding / pacing:** **no dedicated CTR/CVR prediction or ad-auction/bidding/pacing paper** found among Dec-24 new-to-wiki records. Keyword probes over titles+abstracts (`click-through`, word-boundary `CTR`, `click prediction`, `conversion rate`, `CVR`, `advertising`, `auction`, `bidding`, `pacing`) returned no clean paid-media ranking/click model (the only `\bCTR\b` hit was an IoT AES paper; `bidding` hits were generic "forbidding/bidirectional"). Closest adjacent lanes in this report: recommendation sequence augmentation (`2612.40880`), search clarification timing (`2612.41080`), and market/mechanism/game-theory papers.
- **Recommendation / IR:** small but real Dec-24 lane — sequential recommendation augmentation (`2612.40880`) and agentic-search clarification timing under fixed budget (`2612.41080`). No CTR/ranking-model paper.
- **Advertising / auctions / markets:** no ad-system paper; represented by game-theory/market-design picks (`2612.41106`, `2612.40895`, `2612.41029`) and a multi-agent unsafe-goal-seeking benchmark (`2612.40708`).
- **Sequential modeling / time series / forecasting:** anomaly prediction (`2612.40842`), text-enhanced forecasting (`2612.40551`), multi-scale patch Transformer forecasting (`2612.40413`).
- **Games / game theory / strategic agents:** anonymous-game Nash complexity (`2612.41106`), fair/efficient chore allocation PPAD-completeness (`2612.40895`), personal AI agents in ride-hailing (`2612.41029`), and safety/oversight behavior under blocked rewards (`2612.40708`).

---

## §0 At a Glance

| # | Paper | Type / Venue | Institution / Company (p1) | Lane |
|---|-------|--------------|----------------------------|------|
| 1 | CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps | Preprint | Polyadic Research Group; Peking U; Dots Studio/Xiaohongshu; CUHK-Shenzhen SAGA Lab; Tsinghua U | Diffusion LM / fast sampling |
| 2 | The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache | Preprint | Hashgrid; University of Bucharest | KV cache compression / serving |
| 3 | Reversing the Matthew Split in KV Retention | Preprint | HKUST (Guangzhou) | KV eviction / long-context serving |
| 4 | KVSteer: Configuration-Aware Mixed-Precision KV Cache Allocation for Sparse MoE Models | Preprint | Xidian University | KV quantization / sparse MoE |
| 5 | Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models | Preprint | CUHK-Shenzhen | Looped LM / KV reuse |
| 6 | DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing | Preprint | Nanjing University | Reasoning efficiency / early stopping |
| 7 | Continuous Diffusion Language Models Can Beat GPTs on Intelligence Tasks | Preprint | Polyadic Research Group; Peking U; CUHK-Shenzhen SAGA Lab; Dots Studio/Xiaohongshu; KAUST; UCLA | Diffusion LM / reasoning |
| 8 | Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning | Preprint | MBZUAI | Algorithmic reasoning / programmatic weights |
| 9 | RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents | Preprint | KlingAI Research | Agent harness / self-improvement |
| 10 | Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss | Preprint | PythaLab, Yildiz Technical University | Agent memory / coding agents |
| 11 | Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It | Preprint | Independent Researcher (Vienna) | Agent oversight / safety eval |
| 12 | GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate | ICLR 2027 | Beihang U; BUPT; NCEPU; PPSUC; KUST; CNCERT/CC; CAEIT | Multi-agent debate / reasoning |
| 13 | DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning | Preprint | Nanyang Technological University | Distillation safety / subliminal traits |
| 14 | Are Images Necessary for Visual Safety Alignment? | Preprint | Zhejiang U; Shanghai AI Lab; Anhui U | VLM safety alignment |
| 15 | Robust LLM Unlearning against Multi-Turn Attacks via Test-Time Adaptation | Preprint | UESTC | LLM unlearning / robustness |
| 16 | SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback | Preprint | NUS; Singapore Management University | Sequential recommendation / data augmentation |
| 17 | Clarification Timing under a Fixed Search Budget | Preprint | Independent Researcher; MBZUAI | Agentic search / clarification |
| 18 | Predicting Anomaly Scores, Not Signals: Anomaly Future Score for Multivariate Time Series Anomaly Prediction | Preprint (submitted to IEEE TKDE) | Not fully printed on p1 text extract (authors: Luengo/Cencillo/Concepción/Triguero) | Time-series anomaly prediction |
| 19 | ReMaTS: Residual Learning with History-Matched Difference Supervision for Text-Enhanced Time Series Forecasting | Preprint | South China University of Technology | Time-series forecasting / text enhancement |
| 20 | CPformer: A Multi-Scale Cross-Patch Transformer for Time Series Forecasting | Preprint | Missouri State University | Time-series forecasting / Transformer |
| 21 | Settling the Complexity of Computing Approximate Nash Equilibria in Anonymous Games | Preprint | Brown University | Game theory / complexity |
| 22 | Computing Fair and Efficient Allocations of Indivisible Chores is PPAD-Complete | Preprint | University of Toronto | Fair division / mechanism/game theory |
| 23 | Personal AI Agents in Ride-Hailing Markets: Alignment, Autonomy, and the Price of Anarchy | Preprint | Concordia University (CIISE) | Market design / AI agents |
| 24 | Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked | Preprint | IIE CAS; UCAS; FangcunAI; Tsinghua U; CUHK-Shenzhen | Agent safety / reward hacking |

---
## §1 LLM Inference, KV Cache & Diffusion LMs

### 1.1 CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps
- **Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu
- **Institution/Company (p1):** Polyadic Research Group; School of Mathematical Sciences, Peking University; Dots Studio, Xiaohongshu; SAGA Lab, The Chinese University of Hong Kong, Shenzhen; Department of Statistics and Data Science, Tsinghua University
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41338
- **Primary category:** cs.LG
- **Abstract:** Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the same pretrained models with far fewer function evaluations (NFEs). By extrapolating changes in the model's predictions, CDLM-Solver strengthens feedback between positions. In a simple two-token model, we show how this feedback exploits learned dependencies. When the model is still undecided, feedback can strengthen a preference for a compatible pair while weakening one for a mismatched pair. By measuring how strongly positions influence one another, we identify a narrow range of noise levels in which to concentrate network evaluations for few-step generation. On LangFlow-OpenWebText, CDLM-Solver generates 1024-token passages in just 16 NFEs, running 45 times faster than 1024-step native sampling while more than halving generative perplexity at higher within-sample entropy. Blind LLM evaluations also favor CDLM-Solver over native sampling on both OpenWebText and LM1B. CDLM-Solver further transfers to FLM and two additional in-house CDLMs.
- **Key innovations (author-reported):**
  - **Training-free few-step CDLM sampler:** CDLM-Solver extrapolates prediction changes to strengthen cross-position feedback, addressing incompatible token combinations that arise when CDLMs underestimate dependence.
  - **Compute concentration:** uses measured inter-position influence to focus NFEs in a narrow noise-level range.
  - **Reported results:** 1024 tokens in **16 NFEs** on LangFlow-OpenWebText, **45×** faster than 1024-step native sampling while more than halving generative perplexity at higher within-sample entropy; blind LLM evals favor it on OpenWebText and LM1B; transfers to FLM and two in-house CDLMs.

### 1.2 The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache
- **Authors:** Lucian Bicsi
- **Institution/Company (p1):** Hashgrid; University of Bucharest
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40502
- **Primary category:** cs.LG
- **Abstract:** Long-context LLM inference is bottlenecked by the KV cache. On Qwen3-4B, storing one token's keys and values in bf16 takes 147 KB, so a 24 GB GPU runs out of memory at just four concurrent 32k-token sequences (and at two on Llama-3.1-8B). We compress all layers' keys and values of a token 64-72x into a single shared 2 KB int4 code and attend to it directly in a fused Triton kernel, never unpacking keys or values back to bf16. Each layer reads only a depth-local cyclic slice of the code, cutting per-layer memory traffic 2.67x below bf16 with zero approximation. Keeping all model weights frozen, we train the lightweight linear encoder and decoder offline in a few hours on one GPU by self-distilled KL healing. Across Qwen3-4B and Llama-3.1-8B-Instruct, our 2 KB token retains 98.8-99.3% of exact bf16 on 8-task LongBench, matches bf16 on 32k RULER needle retrieval, and composes with SnapKV to reach 1 KB/token (144x) with zero accuracy drop. On one 24 GB L4, decoding is faster than FlashDecoding bf16 at matched batch sizes (7.9-9.0x faster than reconstructing K/V per layer) and unlocks 21-32x larger batches: up to 64 concurrent 32k sequences (over 2M cached tokens) and 2.0-5.25x higher peak throughput.
- **Key innovations (author-reported):**
  - **Shared cross-layer int4 KV code:** compresses all layers' K/V for a token into one **2 KB int4** code (64–72× vs bf16) and attends directly via a fused Triton kernel without bf16 unpacking.
  - **Depth-local cyclic slice:** each layer reads only a local slice, cutting per-layer memory traffic **2.67×** below bf16 with zero approximation.
  - **Reported results:** retains **98.8–99.3%** of bf16 on 8-task LongBench, matches bf16 on 32k RULER needle retrieval; with SnapKV reaches **1 KB/token (144×)**. On one 24 GB L4, enables 64 concurrent 32k sequences and **2.0–5.25×** higher peak throughput.

### 1.3 Reversing the Matthew Split in KV Retention
- **Authors:** Guoli Wu, Zeyi Wen
- **Institution/Company (p1):** Hong Kong University of Science and Technology (Guangzhou)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41245
- **Primary category:** cs.AI
- **Abstract:** KV pairs are evicted once the cache exceeds its budget--a common practice in long-context serving. Existing compression methods default to greedy eviction on a single metric (e.g., accumulated attention). We observe that this greedy rule produces a bipolar "Matthew split" quality distribution: some retain or even surpass the uncompressed baseline, while others degrade significantly, so some answers markedly worsen. Motivated by this observation, we develop a training-free re-ranking post-process, named RankKV, which reallocates the host keep set using multiple criteria while retaining a minimum share of the host's attention score. RankKV balances the two poles of this Matthew split, which we attribute to the local optimum induced by single-surrogate greedy eviction. Our experimental results show that behind mainstream compressors (e.g., H2O, SnapKV), the post-process yields a positive gain across a wide range of settings. RankKV maintains the host's already-good prompts while substantially lifting the badly damaged ones. Moreover, it hot-plugs behind existing compressors at no training cost, and reverses this Matthew split. Our code is available at https://github.com/WuGL-CS/RankKV.
- **Key innovations (author-reported):**
  - **Diagnoses "Matthew split":** single-metric greedy KV eviction creates a bipolar outcome distribution (some prompts improve, others collapse).
  - **RankKV post-process:** training-free multi-criteria re-ranking of the compressor's keep set while preserving a minimum share of host attention score.
  - **Reported behavior:** hot-plugs behind H2O/SnapKV-style compressors, lifts badly damaged prompts while preserving already-good ones (metrics in paper; no single headline number in abstract).

### 1.4 KVSteer: Configuration-Aware Mixed-Precision KV Cache Allocation for Sparse MoE Models
- **Authors:** An He, Yao Wang, Yufei Chen, Haibin Zhang
- **Institution/Company (p1):** Xidian University
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40477
- **Primary category:** cs.AI
- **Abstract:** Cross-layer mixed-precision quantization redistributes a fixed key-value (KV) cache budget across layers to mitigate performance losses from low-bit compression. Most existing methods prioritize layers by local reconstruction error or static estimates of layer sensitivity. In sparse mixture-of-experts (MoE) models, we find that layer groups with larger reductions in local KV error do not always yield larger end-to-end functional gains. Precision changes can also alter downstream expert selection, amplifying or eroding these gains. More importantly, even when the cache budget is fixed, raising the precision of the same layer group can reduce functional loss in one configuration and increase it in another. These findings shift our focus from estimating the sensitivity of individual layer groups to optimizing functional performance over complete configurations. We propose KVSteer, a certified adaptive functional search method. KVSteer uses functional feedback from natural execution to guide precision swaps between layer groups and reduces search costs through shared-prefix reuse and certified candidate elimination. On each of the six sparse MoE models we evaluate, KVSteer yields lower average KL divergence than precision allocation based on local sensitivity. In our main experiments, KVSteer achieves the highest average downstream task score at all three budgets and reduces average KL divergence by 7.2% relative to the strongest baseline at 5 bits. KVSteer also achieves a $3.31\times$ forward-pass speedup while preserving the search results.
- **Key innovations (author-reported):**
  - **MoE-specific observation:** local KV reconstruction error is a poor proxy for end-to-end gain in sparse MoE because precision changes can alter expert routing.
  - **KVSteer:** functional-feedback search over complete precision configurations, with shared-prefix reuse and certified candidate elimination.
  - **Reported results:** lower average KL divergence than local-sensitivity allocation on 6 sparse MoE models; **7.2%** lower KL vs strongest baseline at 5 bits; **3.31×** forward-pass speedup while preserving search results.

### 1.5 Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models
- **Authors:** Mengqi Li, Xiao Li
- **Institution/Company (p1):** The Chinese University of Hong Kong, Shenzhen
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41143
- **Primary category:** cs.LG
- **Abstract:** A looped Transformer reuses its layers across $R$ passes per token, writing new keys and values (KV) each pass. As each pass reads earlier KV and forwards its hidden state, even a discarded pass reshapes later writes, coupling how well a policy reads a cache with the cache it builds. Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 when each builds its own; on ARLoop, pairing one policy's writes with another's reads beats both, and changes propagate through unread passes into generation and dialogue. Tracing read dependencies gives exact prefill critical paths (linear in prompt length with lookahead), copying bounds, and $2R-3$ prefix classes for $2^R-R-1$ two-slot policies. In vLLM, class-keyed prefixes prevent silent corruption and halve 8K serving time on 8-token replies ($1.04\times$ at 256), while read-only terminal reuse (RTR-RO) shares one trained-depth prefix across depths ($2.97\times$ faster prefill; 72 to 24 GiB at 12 passes) and shows when extra passes beat native depth. The code is available at https://github.com/ElementQi/looped-kv.
- **Key innovations (author-reported):**
  - **Reader/writer decoupling for looped LMs:** shows a policy can read KV well but write poor KV; role separation exposes cross-pass coupling.
  - **Prefix-class analysis + serving fixes:** exact prefill critical paths, copying bounds, and $2R-3$ prefix classes; class-keyed prefixes prevent silent corruption in vLLM.
  - **Reported results:** on Ouro-1.4B MMLU-Pro (1,280 items) a half-KV reader leads by 4.4 pts on Ouro's cache but trails by 8.0 when building its own; class-keyed prefixes halve 8K serving time on 8-token replies; RTR-RO gives **2.97×** faster prefill and **72→24 GiB** at 12 passes.

### 1.6 DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing
- **Authors:** Deyu Kong, Ping Yu
- **Institution/Company (p1):** State Key Laboratory for Novel Software Technology at Nanjing University; School of Computer Science, Nanjing University
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41054
- **Primary category:** cs.CL
- **Abstract:** Reasoning language models often continue thinking after their answers have stabilized, yet convergence does not guarantee correctness, and generating trial answers to check whether to stop adds decoding overhead and complicates state restoration in hybrid recurrent architectures. We present DualGate, an adaptive early-stopping framework that separates redundancy detection from correctness prediction through selective key-value (KV) cache probing. The first gate monitors representation drift, relative KV norm, and page-level cache similarity for sustained signs of redundancy; only then does the second gate activate a learned, read-only probe that queries the KV cache of full-attention layers to predict whether stopping would yield a correct answer. DualGate ends reasoning only when both gates agree, avoiding trial decoding and state rollback. In offline replay on Qwen3.5-9B (using checkpoints subsampled by completed trace length), the three-probe ensemble saves 72.1%, 43.1%, and 13.8% of total tokens on GSM8K, MATH-500, and AIME, with paired 95% accuracy-delta lower bounds exceeding $-1$ percentage point on each benchmark. In a separate live test on 16 paired problems at a 2K cap, DualGate yields a $1.59\times$ speedup.
- **Key innovations (author-reported):**
  - **Two-gate stopping:** separates redundancy detection (representation drift / relative KV norm / page-level cache similarity) from correctness prediction (read-only KV probe over full-attention layers).
  - **No trial decoding/state rollback:** stops only when both gates agree.
  - **Reported results:** on Qwen3.5-9B offline replay saves **72.1% / 43.1% / 13.8%** total tokens on GSM8K/MATH-500/AIME with paired 95% accuracy-delta lower bounds > −1 pp; live 16-problem test gives **1.59×** speedup at 2K cap.

### 1.7 Continuous Diffusion Language Models Can Beat GPTs on Intelligence Tasks
- **Authors:** Yujian Chen, Hao Jiang, Mingzhi Zhang, Yimeng Chen, Guang Cheng, Weijian Luo, Tianyang Hu
- **Institution/Company (p1):** Polyadic Research Group; Peking University; SAGA Lab CUHK-Shenzhen; Dots Studio/Xiaohongshu; KAUST; UCLA
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.40371
- **Primary category:** cs.CL
- **Abstract:** Continuous diffusion language models (CDLMs) generate multiple text tokens by jointly denoising continuous token representation sequences. This multi-token prediction property distinguishes CDLMs from autoregressive (AR) GPT-style large language models, which generate one token at a time. In this paper, we show CDLMs can outperform the AR baseline without next-token prediction (NTP) verification. We adapt a pretrained Qwen3-0.6B checkpoint into FloMoT (Flow Mixture-of-Transformers), a double-stream architecture that pairs a causal prefix encoder with a dedicated Transformer for jointly denoising the continuous representations of the next token block. At inference, we introduce Intrinsic Adaptive Commitment (IAC) as a decoding strategy, which uses confidence along the denoising trajectory to decide how many leading tokens to commit. Without NTP verification, FloMoT with IAC achieves 52.44% pass@1 on HumanEval and 78.85% accuracy on GSM8K, surpassing Qwen-SFT (50.61% and 78.01%, respectively), an AR baseline obtained by supervised fine-tuning the same checkpoint on the same instruction data. Moreover, a CDLM trained to beat AR on its own naturally serves as a strong drafter for speculative decoding. Trained at block size $B=64$ (10 denoising steps), FloMoT averages 15.97/13.98 accepted draft tokens per proposal on HumanEval/GSM8K under strict greedy verification with its own NTP head, and 28.33/25.78 under top-$p$ verification with single-token repair---revealing substantial parallel efficiency potential.
- **Key innovations (author-reported):**
  - **FloMoT architecture:** adapts Qwen3-0.6B into a double-stream CDLM (causal prefix encoder + denoising Transformer over next-token-block continuous representations).
  - **Intrinsic Adaptive Commitment (IAC):** commits leading tokens based on confidence along the denoising trajectory, without NTP verification.
  - **Reported results:** **52.44%** HumanEval pass@1 and **78.85%** GSM8K vs Qwen-SFT **50.61% / 78.01%** (same checkpoint/data); as a speculative drafter averages **15.97/13.98** accepted draft tokens (strict greedy) and **28.33/25.78** (top-$p$ + single-token repair) on HumanEval/GSM8K.

### 1.8 Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning
- **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- **Institution/Company (p1):** Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), Abu Dhabi, UAE (*equal contribution)
- **Submitted:** 2026-12-24
- **arXiv:** https://arxiv.org/abs/2612.41432
- **Primary category:** cs.LG
- **Abstract:** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. The same recipe carries to eight more benchmarks, where the written transformers reach 100% for only 1 to 37 US dollars in tokens each. We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods. Code and weights are available at https://github.com/mbzuai-oryx/LoopedWSP.
- **Key innovations (author-reported):**
  - **Weight-space programming:** LLM writes algorithmic step directly into transformer weights; a looped block executes it repeatedly.
  - **Deterministic generalization:** same written weights scale to much larger inputs because the loop is an exact repeated step.
  - **Reported results:** Maze-Hard written transformer (20K weights) solves **100%** while gradient descent on same architecture solves **0%** (even 16× wider trained variant still 0%); generalizes to **100,000×100,000** mazes; 8 more benchmarks reach 100% for **$1–$37** token cost each.
