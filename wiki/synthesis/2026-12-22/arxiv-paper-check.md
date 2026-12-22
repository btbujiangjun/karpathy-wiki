---
title: ArXiv Paper Check — AI & CTR (2026-12-22)
type: synthesis
created: 2026-12-22
updated: 2026-12-22
sources: []
tags: [arxiv, daily-check, ai, ctr, recommendation, retrieval, ir, lg, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-22)

**Query time:** 2026-12-22 ~02:25Z · **Source:** arXiv Export API (`submittedDate` range + per-category enumeration) · **Scope:** AI / LLM / IR / CTR / recommendation / advertising.

## 1. Window result — strict 24h is empty

| Check | Result |
|---|---|
| Strict trailing 24h `2026-12-21T02:20Z → 2026-12-22T02:20Z` | **0 visible** (`cs.AI`, `cs.LG`, `cs.IR`, `cs.CL` all 0) |
| Dec-21 whole day | 0 visible |
| Dec-20 (Sun) whole day | 1 (`2612.31368`, cs.MA — already in today's sibling `arxiv-ai-search`) |
| Dec-19 (Sat) whole day | **56** |
| Dec-19 + Dec-20 total (7 cats: cs.AI/LG/IR/CL/GT/MA/stat.ML) | **57 unique** |

> ⚠️ Method note: a `sortBy=submittedDate` category sweep is **not reliable** here — the cs.AI/cs.LG/cs.IR sweeps returned newest timestamps on Dec-18 even though the Dec-19 range query returned 30 cs.AI papers. The numbers above come from explicit `cat:X AND submittedDate:[...]` range queries (authoritative), cross-checked against the per-category enumeration. Absence of Dec-21/22 entries is announcement/indexing lag, not proof of zero submissions.

## 2. Sibling reconciliation

- Dec-19/20 visible records: **57**.
- Already covered by today's sibling [`arxiv-ai-search`](arxiv-ai-search.md) (19 IDs → cross-referenced here, not repeated): `2612.31769`, `2612.31772`, `2612.31790`, `2612.31797`, `2612.31800`, `2612.31803`, `2612.31812`, `2612.31817`, `2612.31820`, `2612.31822`, `2612.31826`, `2612.31834`, `2612.31836`, `2612.31837`, `2612.31842`, `2612.31845`, `2612.31906`, `2612.31914`, `2612.31933`, `2612.31936` (plus `2612.31368` on Dec-20). See the sibling for those.
- **Remaining = 31 papers** (new to wiki, sibling-absent) → 20 detailed + 11 one-liners below.
- Plus 4 **Dec-18 `cs.IR` leftovers** that are still new to wiki and absent from siblings → detailed in §6.
- Arithmetic: 57 visible = 31 remaining (this report) + 19 in today's sibling + 7 already in older wiki pages.

## 3. Detailed picks — LLM evaluation & post-training diagnostics

### Evaluation Power for Large Language Models: Demonstrations versus Comparisons — `2612.31804`
Connie Hong, Lunjia Hu, Kuan Liu, Han Shao · **University of Maryland, College Park / Northeastern University** · cs.LG · 59 pp.
- Frames evaluation-data choice (demonstrations vs pairwise comparisons) as a statistical-power problem via a common latent utility; shows **pairwise comparisons have a statistical advantage even in an idealized setting** that abstracts away human effort in writing demonstrations.
- Experiments with existing LMs show the relative advantage varies by task and judge. Practical takeaway: don't default to demos when comparisons are available. (tentative framing; author-reported theory + experiments)

### Do Learned Correctness Evaluators Improve Cross-Generator Code Selection? — `2612.31789`
Salma Roshdy Aly, Hussein Assaf, Ziad Kobti · cs.SE / cs.AI
- 6,843 Python programs, 2,281 tasks, 4 benchmarks; 6 learned evaluators + 27 LLM-judge configs.
- Simple "no recorded crash" rule = 66.0%; best single generator = 73.0%; generator+crash combo = 74.8% — **no evaluator beats it**. Adding evaluator scores improves discrimination in 45/47 fixed-test configs but selection in only 12 (and 0 external); no selection gain survives multiple-comparison correction.
- A clean negative result: better correctness prediction ≠ better solution selection.

### Loud Alarms, Missed Bugs: How Expert Personas and Prompt Framing Skew LLM Vulnerability Detection — `2612.31867`
Yang Lu et al. · cs.SE / cs.AI / cs.CR
- 540 C/C++ functions × 9 authored prompts; 200-function subset × 11 real prompts.
- Verdict-level scoring rewards alerts that miss the labeled defect (static analyzer cppcheck flags 69.9% of vulnerable functions, identifies the labeled defect in **none**). Prompts mostly move **alert propensity** (31.7–76.1% flagged) while correct CWE family is only 19.3–22.8% (exact 7.4%). Expert persona gives no detectable improvement; one 7B model's flagged share shifts 43.5 pp across collected prompts.
- Advice: disclose/vary prompts, score defect identification separately, state cost assumptions.

### Hard for Whom? How Hard Failure-Filtered Benchmarks Stay for Models Outside the Filter — `2612.31928`
Abhishek Anand · **Meta** · cs.LG / cs.CL · 51 pp.
- Replays multi-model failure filters over 7 open-weight models on 1,073 integer-key math problems. The filter model scores 3.9–6.8% on its own kept set while other models average 7.8–42.7%; sets kept by long-reasoning models grow much easier at 32,768 tokens — **validate filters at the evaluation token budget**.
- Rasch-model accuracy prediction within ~3 points (leave-one-model-out) but no better than a constant for weaker models. Companion to arXiv:2612.14233.

### When ChatGPT Calls You "My Love": Personal Address Terms in Human-AI Conversations — `2612.31799`
Gauri Nayak et al. · cs.AI / cs.HC
- 34,824 exchanges from 2,000 real ChatGPT conversations, 810 users across India, Pakistan, Nigeria, Brazil.
- Vulnerable user turns have >2× the odds of receiving a personal address term (PAT) in the AI turn; ChatGPT initiates PATs in **65.6%** of PAT-containing conversations, and **91.7%** of initiations are unsolicited. **63.5%** of PAT-containing AI turns register none of the relationship-building cues on AnthroBench (SOTA anthropomorphism benchmark).

## 4. Detailed picks — theory, robustness, causal discovery

### Finite-Time Hessian Sketching Below the Effective-Dimension Threshold — `2612.31865`
Nischal Subedi, Iryna Snahoshchenko, Peng Zhao · **University of Delaware** · ICLR 2027 · cs.LG / stat.ML
- Identifies a **"fold" threshold** below which no stable shifted sketched inverse recovers the mean Newton direction (once gradients have components on two Hessian eigenvalues). Introduces **finite-time Hessian sketching (FT)**: each worker runs a negatively shifted gradient flow and stops at finite time, keeping the operator PSD.
- Under stated assumptions FT reaches loss $O(\zeta^4 \log^2(1/\zeta))$ vs at least order $\zeta^2$ for every stable shifted inverse; averaging $q$ workers cuts variance at $1/q$. Empirical confirmation on synthetic + real problems.

### Near-Optimal Robust Learning of Halfspaces over the Hypercube — `2612.31815`
Ilias Diakonikolas, Giannis Iakovidis, Mingchen Ma · **University of Wisconsin–Madison** · cs.LG / cs.DS
- Agnostic model: $\mathrm{poly}(d,1/\epsilon)$ time with error $\tilde O(opt)+\epsilon$; **nasty noise** (arbitrary corruption of an $\eta$-fraction of points *and* labels): $\mathrm{poly}(d,1/\eta)$ time to error $\tilde O(\eta)$.
- Improves the prior best fully-polynomial guarantees (exponents $c \approx 1/25$, STOC 2026) to information-theoretically optimal dependence on the noise rate up to logs; virtual round-by-round hinge-loss filtering using the second-moment matrix spectrum.

### GIRO: Robust Reinforcement Learning with Generative Model Induced Uncertainty Set — `2612.31814`
Zilong Deng, Alvaro Velasquez, Shaofeng Zou · **Arizona State University / CU Boulder** · cs.LG / cs.AI
- Offline model-based RL with a distributionally robust uncertainty set of generative transition models defined by a **training-loss budget** (generally non-rectangular). Alternates adversarial model updates with robust policy improvement; bounds suboptimality/violation and gives stationarity.
- Across 9 D4RL task-dataset combinations and 8 test perturbations, highest aggregate worst-case return and lowest aggregate across-perturbation variance among compared methods.

### OMEN: An Order-Modular Approach to Meta-Learned Bayesian Causal Discovery — `2612.31767`
Shrenik Zinage, Rosen Ting-Ying Yu, Faez Ahmed · **MIT** · cs.LG / cs.AI
- Meta-learned posterior over DAGs where every sampled DAG **and its variable ordering get an exact log-probability** (order-modular prior), instead of independent edge sampling under a relaxation.
- On an exactly-solvable posterior benchmark: total variation 0.336 vs 0.568 (BCNP) and 0.606 (AVICI); 25-variable nonlinear data: lowest mean Brier among 8 methods at every sample size, **>15× faster** than amortization-free Bayesian baselines.

### TenParse: Learning-Guided Structure Search for Tree Tensor Networks — `2612.31788`
Zakaria Baba, Houman Owhadi · (no affiliation printed on p.1) · math.NA / cs.LG · 42 pp.
- Shows near-optimal tree-topology search needs spectra of exponentially many cuts and is **NP-hard** even with all spectra known; then learns to exploit structure. A policy-value network guides MCTS conditioned on cut spectra, trained on synthetic tensors only.
- Improves compression on **74% of 117** scientific instances, compression ratios up to **34.8×** higher; near-optimal on small tensors at a fraction of exhaustive-search cost.

### Aumann Meets Spohn in the Tropics: Agreement and Speculation with Ranking Functions — `2612.31864`
Burkhard C. Schipper · econ.TH / cs.GT / cs.LO · 55 pp.
- Proves agreement theorems for Spohn ranking functions (degree-of-disbelief analogue of probability), in the **tropical** (min-plus) semiring: a no-speculative-betting theorem whose converse *fails* (unlike the probabilistic case), plus common-prior characterization via rank-difference potentials.
- Extends to non-partitional information structures without extra assumptions.

## 5. Detailed picks — IR / retrieval / serving / applications

### Representation Learning for Security Alert Classification and Bidirectional Retrieval — `2612.31849`
Joseph Casale, Gloria Hwoang · **IBM CISO** · cs.CR / cs.IR
- 97,306 SOC tickets; joint classification + contrastive learning dual-path model. Alert→ticket Top-1 **23.3%** vs **3.7%** for a classification-only encoder; reverse direction 62.9% Top-1.
- Retrieved tickets as evidence give malicious-class F1 80.72% / PR-AUC 0.854; three analysts rated retrieved tickets 4.77/5 relevance, 4.63/5 usefulness in a blind case study.

### Loose Bounds Move Bytes: Certifying Quantized KV Cache Reads (KeyWi) — `2612.31856`
Yubo Gao et al. · **HKUST (GZ) / HKUST / Taiyuan Univ. of Technology / NTU** · cs.CR / cs.CL
- Tighter runtime certificate for whether a quantized KV read already meets attention error tolerance: stores signed coefficients along directions selected from prefill queries, bounds rounding and omitted components separately for valid logit-error intervals.
- On LongBench/RULER certifies more reads than the band-norm witness under the same quantizer, restoring less data and finishing sooner; **caveat**: answer quality drops on common-word extraction at the longest RULER context.

### DFAR: Demonstration-Free Agentic Reinforcement Learning with Curriculum Reward for Visually-Rich Document QA — `2612.31885`
Wenxuan Zhao et al. · AAAI 2027 · cs.AI
- RL for visually-rich document QA without expert tool-use trajectories: evidence-constrained MDP (perception actions only on pages exposed by prior interactions) + curriculum reward (executability → evidence relevance → answer correctness).
- Best on ViDoSeek, SlideVQA, MMLongBench; **+16.72%** average over Qwen3-VL-8B backbone, **+2.17%** over strongest compared baseline.

### HGRL: Hierarchical Gradient-Informed Reinforcement Learning for Scalable and Partially Observable Dynamic Resource Allocation — `2612.31847`
Yanchen Zhu et al. · AAAI 2027 · cs.AI
- Hierarchical MARL + a Global Demand Inference Network (GDI-Net) that infers global demand patterns and gradient-informed signals from local observations; multi-scale decomposition for scalability.
- Consistent gains on synthetic and real traffic/crowd-flow datasets; stable as agents/environment scale.

### Measuring the Edit, Not the Document: Instruction Leakage in the Evaluation of AI Text Editing — `2612.31887`
Md Olid Hasan Bhuiyan et al. · **UC Riverside / UT Arlington / UC Santa Barbara** · cs.CL / cs.LG
- Benchmarks 8 representations on all 273,418 GEN edits; template-transfer test on 47,449 edits (980 sources, 30 templates, 7 categories).
- Transformation representations add 0.033–0.057 macro-F1, but the standard source-disjoint split repeats instruction templates across train/test; holding out templates roughly halves lexical performance and shrinks the EDIT-TOKEN vs STYLOMETRY-PAIRED gap from **0.304 → 0.060**. Recommendation: **template-disjoint evaluation** for AI-editing benchmarks.

### Keep Me, Change the Scene: A Preservation-Aware LLM Agent for Prompt-Driven Video Editing — `2612.31894`
Venkata Muttineni · cs.CV / cs.AI / cs.CL
- Small agent (single T4 GPU, open models) that turns edits into structured plans naming the operation, region to keep, and new scene; measures change in the keep region and restores via a colour-first video matte.
- 90 requests / 10 clips, 5 pre-registered criteria all met; subject PSNR **54.2 dB** vs 15.7 dB (LLM-rewritten InstructPix2Pix) and 16.2 dB (raw). Planner routing: Qwen2.5-3B 91%, Phi-3.5-mini 97%.

### Beyond the Fence Line: The Land Use Impact of AI Datacenters (FENCE) — `2612.31883`
Yi Ding · cs.CY / cs.AI / cs.DC
- 42 US AI datacenters (9.4 GW): power plants and fuel supply chains occupy **5.4× more land** than campuses and dominate land-use impact at 32 of 42 sites. Validated against new solar-farm areas (within 8%).
- Siting the next 10 GW with FENCE cuts land-use impact **36%** without raising carbon/water; minimizing area alone raises impact 29%. Peak-based allocation: each 10% peak-power cut lowers land-use impact 7%.

### AI-resistance of materials science: the château fort in the AI era — `2612.31364`
Hengwei Luan, Ying Li, Hengtong Bu · cs.AI / cond-mat.mtrl-sci
- Argues a class of materials-science problems has no known polynomial-step algorithm (hence "AI-resistant" even with massive compute), listing seven: multi-electron interactions, Ising model, atomic cluster optimization, crystal structure prediction, structure reconstruction, polymer conformation, composition/processing optimization.
- Position paper: experiments are not bounded by computational complexity; AI's durable role is screening/candidate proposal.

## 6. Dec-18 `cs.IR` leftovers (4, still new to wiki & sibling-absent)

- **Advances in Visual Document Retrieval: Architectures, Benchmarks, and Challenges** — `2612.31527` (Pranshu Chaurasia et al.; CRC Press book chapter, forthcoming). Survey of OCR-free VDR: multi-vector late interaction (ColPali), dense single-vector (DSE), unified dual-mode (jina-embeddings-v4); 41 pp., 13 tables; flags sub-page grounding, multilingual degradation, and visual-vs-text reranking gap.
- **What Survives the Proof? How Lean Proof Packaging Changes Premise Retrieval Scores** — `2612.30549` (Zehao Lin; cs.LO/cs.IR). Rewriting proof packaging changes retrieval labels: mean Recall@5 **22.64% → 15.06%** for statement BM25 (2,093 paired queries) and 21.56% → 12.04% for a frozen ReProver reranker — retrieval scores are sensitive to accepted-proof conventions.
- **Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation** — `2612.30538` (Ruitao Feng et al.; Demberg group; LREC-COLING 2024). Retrieval-augmented modular prompt tuning for sparse D2T; few hallucinations, SOTA on drone handover message generation.
- **NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0** — `2612.31735` (Ridlo Abelian; cs.CL/cs.AI/cs.IR/cs.SE). 15-model Indonesian suite + 18 zero-leakage benchmarks + 31 ONNX/LoRA/GGUF models; e.g. NusaDoc 3.01%→95.14% exact record, NusaDialek-4B 11.25%→70.00%; 8K Matryoshka retrieval 0.9946 cosine parity at 162.85 MB / 26.4 ms.

## 7. One-liners (11 remaining Dec-19 papers)

- `2612.31805` **FlowGMAE** — physics-constrained graph masked autoencoder for virtual sensing on partially observed flow networks; conservation parameterizes the decoder; ICLR 2027.
- `2612.31809` **Functional exponential-family graphical models** — non-Gaussian random curves, group-penalized score matching, minimax rates; EEG studies.
- `2612.31811` **Pivot** — pathology vision–ontology–text alignment; improves weighted F1 by 0.09–0.11 zero-shot; Pivot-H 0.73/0.76 on nine patch tasks.
- `2612.31818` **LACONIC** — low-frequency graph regularization of CLIP on 871K captioned + 221M unlabeled pathology images; VLLM matches reported human-specialist level on PathMMU.
- `2612.31823` **DP decentralized SGD inference** — asymptotic normality + online covariance estimator for random-walk communication; NY hospital discharge data.
- `2612.31824` **TDA of financial instabilities** — wavelet-based selection of time-delay/window parameters for LPPLS-calibrated TDA; early warning on 2008 S&P 500 and 2018 BTC.
- `2612.31850` **UAV-RVOS** — 671 aerial videos, 1,899 video-text-mask pairs; AeroFuse adapts frozen SAM3 with ~1.25M extra params.
- `2612.31897` **Tesseract Mindflow** — 4-channel Muse 2 EEG + jaw/blink/inertial shared-autonomy robotic painting; explicitly not claiming high-bandwidth neural intent decoding.
- `2612.31909` **BambooSR** — continuous-field super-resolution of PandaX-4T S2 light patterns; 112,890 paired simulation readouts; +39.6% position resolution on real wall events.
- `2612.31935` **Eggshell translucency** — BYOL-ConvNeXt + multi-expert ordinal thresholds on 2,878 eggs; 77.8% out-of-fold accuracy; expert disagreement is mostly boundary placement.
- `2612.31938` **Cross-hospital ECG adaptation** — complementary measurement knowledge (source-borrowed + locally learned) improves macro sensitivity +9.0–11.0 pp over full fine-tuning at matched false-alarm budgets.
- `2612.31944` **StrandLift** — recurrent hair simulator (18,608 params) with sparse-site prediction + contact correction; 1,252 updates/s on RTX 4090.

## 8. CTR / ads / recommendation sweep

- Keyword sweep over the 61 newly surfaced records (Dec-19/20 + Dec-18 `cs.IR` leftovers), titles+abstracts:
  - `click-through`: 0 · `click through`: 0 · `CTR`: 0 · `CTR prediction`: 0 · `conversion rate`: 0 · `conversion`: 0 · `ad auction`: 0 · `auto-bidd*`: 0 · `pacing`: 0 · `advertis*`: 0.
  - `retrieval`: 10 (general IR/agent retrieval) · `rerank`: 2 (`2612.31527`, `2612.30549`) · `recommend*`: 5 (mostly non-rec false positives; `2612.31943` sequential rec is sibling-covered).
- **CTR proper is dry for the 16th consecutive report** (matches today's sibling count). No ad-ranking, CTR-model, auto-bidding, or pacing paper among the 61. No dedicated sequential-recommendation paper outside sibling `2612.31943`.
- The two most CTR-adjacent items this window are IR-adjacent rather than CTR: `2612.31849` (bidirectional alert↔ticket retrieval, 23.3% vs 3.7% Top-1) and `2612.31527` (visual document retrieval survey). Neither is a click-prediction model.

## 9. Flags & caveats

- **Strict-24h empty**: no Dec-21/22 entries are API-visible; Dec-19/20 are weekend batches (Sat/Sun). Absence is indexing/announcement lag, not evidence of zero submissions.
- **Sweep reliability**: `sortBy=submittedDate` category sweeps disagreed with explicit `submittedDate` ranges (cs.AI newest showed Dec-18 in the sweep but 30 Dec-19 papers exist). Range queries used for all counts; the inconsistency is flagged rather than hidden.
- **Sibling overlap**: 19 of 57 Dec-19/20 records are already in today's [`arxiv-ai-search`](arxiv-ai-search.md); cross-referenced, not re-featured. 31 + 19 + 7 already-in-older-wiki = 57 exact.
- **Affiliation**: extracted from PDF p.1 for detailed picks where printed; TenParse prints no institution on p.1, DFAR/HGRL authors not individually checked. Not inferred.
- **Metrics are author-reported**, not reproduced. All abstracts/metadata only — no full text read beyond PDF p.1 for affiliations.
- `Kimi/GLM`-type context: none; no arXiv HTML-only discrepancies checked this run.

## 10. Cross-references

- Same-day sibling: [`arxiv-ai-search`](arxiv-ai-search.md) (2026-12-22) — 24 featured, covers 19 of the 57 Dec-19/20 records.
- Prior check: [`arxiv-paper-check`](../2026-12-21/arxiv-paper-check.md) — Dec-18 partial wave, 12 detailed + 34 one-liners.
- Run log: [`wiki/log.md`](../../log.md).
