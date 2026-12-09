---
title: "ArXiv Paper Check — AI & CTR (2026-12-09)"
type: synthesis
created: 2026-12-09
updated: 2026-12-09
sources: []
tags:
  - arxiv
  - daily-check
  - ai
  - ctr
  - recommendation
  - advertising
  - retrieval
  - ir
  - lg
  - daily-digest
---

# ArXiv Paper Check — AI & CTR (2026-12-09)

> **Window note:** Queried the live arXiv Export API (`https://export.arxiv.org/api/query`) at **2026-12-09T02:20Z**. Strict last-24h window = **2026-12-08T02:20Z → 2026-12-09T02:20Z**. **AI** = `cat:cs.AI` (+ `cat:cs.LG`); **CTR** = `cat:cs.IR` + keyword sweep (`all:"click-through rate"`). **There is no arXiv "CTR" category** — CTR papers live in `cs.IR`/`cs.LG`/`stat.ML` and are found by keyword. Abstract/metadata-level screening only, no full-text review; metrics **author-reported**; no affiliations invented.

## Headline

- **Strict window, as visible at query time: 8 `cs.AI` + 3 `cs.LG` = 11 papers; 0 `cs.IR`; 0 CTR-keyword papers.** All 11 were submitted 2026-12-08 between 02:27Z and 03:10Z — i.e. the visible strict-window material is a ~45-minute slice at the start of Dec 8, not a full day's cohort (see visibility-lag flag below).
- **Visibility lag is load-bearing.** `cat:cs.AI` on 2026-12-08 (whole day) returns only **21** papers, latest `2612.12374v1` at 03:10:07Z; 2026-12-09 returns **0** so far. Sanity/day counts: Dec 7 = 294, Dec 6 = 106, Dec 4 = 229 (the Dec-08 check reported Dec 4 = 227; the 2-paper difference is late visibility, not a filter change). So most Dec-8 daytime submissions were **not yet visible** in the API at Dec-09 02:20Z. Counts below are *visible-at-query*, not the final Dec-8 cohort. This supersedes the Dec-08 checks' "Dec 6/7 = 0 / freshest = Dec 4" statements for *available* content — those were correct at their query times (see sibling `wiki/synthesis/2026-12-09/arxiv-ai-search.md`, which flags the same correction).
- **Novelty vs wiki:** base-ID grep over `wiki/**/*.md` (including today's uncommitted sibling `arxiv-ai-search`). `2612.12357` (Pokémon VGC) is already fully summarized there (Games) — cross-listed here, not new. `2612.12374` (GeoCodeBench) appears there only as a "freshest example" mention, so its first full summary is here. The other 9 strict-window papers are **new to the wiki**.

## Coverage table

| Lane | In strict last-24h (visible) | Freshest visible (submitted) |
|------|------------------------------|------------------------------|
| AI — `cat:cs.AI` | **8** | `2612.12374v1` GeoCodeBench (2026-12-08T03:10Z); Dec-8 day total visible = 21 |
| AI — `cat:cs.LG` | **3** | `2612.12352v1` CookLab (2026-12-08T02:38Z); Dec-8 day total visible = 20 |
| CTR — `cat:cs.IR` | **0** | `2612.12286v1` ChemVD (2026-12-08T01:19Z, ~1h *before* the window); Dec-8 day total visible = 2 |
| CTR keyword sweep | **0** | `2612.05056v1` Beyond Pointwise Calibration (2026-12-03, already in wiki); freshest dedicated CTR model still `2611.25659v1` DNA (2026-11-19) |

## Most interesting strict-window papers

Titles/authors verbatim from arXiv; key contributions are my summary of the verbatim abstract; **not full-text verified**; numbers **author-reported**.

### AI

1. **MaxSail: Navigating the Sea of Web Information with Agentic Search** — Mone Marina, Yuepeng Sheng, Yibo Liu, Tian Zhao, Xingye Chen, Xingran Zhao, Yongshun Zhang, Yizhang Chen, Yuwei Huang, Anxiang Zeng. arXiv [2612.12367v1](http://arxiv.org/abs/2612.12367v1) (cs.AI; new to wiki). **Key contribution:** an **agentic search system for sustained, evidence-grounded open-web research** combining capability-oriented mid-training with post-training on verifiable tasks built by answer-first knowledge-graph construction and question auditing (SFT aligns tool-use trajectories; RL improves task resolution and efficiency). Controlled 9B SFT comparisons beat both original and refined open-source alternatives without longer evaluation trajectories. Inference-time context management (**VeriMax**, answer-verification-guided exploration) plus multi-agent search help further: the 35B-A3B model with VeriMax reaches **86.9% on BrowseComp, 90.7 F1 on DeepSearchQA, and 48.3% on held-out LoHoSearch** (AVG@8), with the fewest tool-use rounds and highest tool-call compression among compared agents; RL reduces both rounds and tool calls vs SFT.

2. **Uncertainty Quantification is a Means, Not an End: Evaluating and Enhancing Intervention Utility in Large Language Models** — Guanran Luo, Wentao Qiu, Zhongquan Jian, Meihong Wang, Qingqiang Wu. arXiv [2612.12373v1](http://arxiv.org/abs/2612.12373v1) (cs.AI; new to wiki). **Key contribution:** argues evaluating UQ by error-detection accuracy alone is a fallacy — UQ only matters as a trigger for downstream action — and re-evaluates it in a complete decision loop with a **bounded balanced gain metric (S)** and a unified orthogonal comparison protocol. Its lightweight, plug-and-play **risk diagnosis module** turns high uncertainty into structured revision checklists (fine-grained input- and answer-side risks). Across six benchmarks, five UQ estimators and four generation models, risk-guided revision beats blind generic self-review by **+12.6 points average net gain**, curbs over-correction on initially correct responses, and cuts revision tokens **34.1%** and latency **30.8%** (**4.5–7.4× higher net gain per unit time**).

3. **GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation** — Hao Zhou, Quanjun Zhang, Jingzhou Chen, Weifeng Sun, Liang Xiao. arXiv [2612.12374v1](http://arxiv.org/abs/2612.12374v1) (cs.AI + cs.SE; AAAI 2027; first full summary here — mentioned as freshest example in sibling `arxiv-ai-search`). **Key contribution:** **178 end-to-end tasks reconstructed from real open-source projects** across four geospatial application categories, each with a natural-language spec, real geospatial input data, a reproducible Docker environment and a dedicated evaluator; models must generate code that completes the full workflow and produces the required data products. Across 11 LLMs and two agent frameworks, **even the best model–agent configuration passes <58% correctness** — a clean capability-boundary result for scientific code generation.

4. **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation** — Qirui Chen, Lunjie Zhu, Yumeng Zhang, Jun Zhang. arXiv [2612.12344v1](http://arxiv.org/abs/2612.12344v1) (cs.AI + cs.SD/cs.CV/cs.MM; new to wiki). **Key contribution:** attention is **66% of denoising time** in MiniMax-H3 and video tokens are >98% of the sequence, yet existing sparse methods ignore audio and joint AV accelerators need extra training. StripeAttn is **training-free**: it keeps text/audio attention exact and sparsifies only video–video attention via (i) continuous temporal stripes + local window, (ii) multimodal routing (text/audio/video queries retrieve semantically aligned video blocks), and (iii) zero-copy Paged FlashAttention-3 execution. On MiniMax-H3 it gives a **1.767× end-to-end speedup** at the lowest KVD/FAD and best TV-IB/CLIP/CLAP on JavisBench-mini, and improves **12 of 16 VBench dimensions** (Total 80.74% → 82.21%).

5. **Precision As You Need: A Stochastic-Computing Mixture-of-Precision Neural Network Accelerator** (PaYN) — Haoran Jin, Barry Lyu, Kangqi Zhang, Jirong Yang, Soren Walther, Jonathan Postelnik, Qiuyi Ding, Justin Shin, Cheng Chiu, Aaron Xiong, Nathan Bleier. arXiv [2612.12358v1](http://arxiv.org/abs/2612.12358v1) (cs.AI + cs.AR; HPCA 2027; new to wiki). **Key contribution:** makes precision a **temporal** resource via stochastic computing (value in bit-stream density; multiply = one gate), so one datapath exposes **128 selectable stream lengths** and every compute group takes its own. Offline two-phase calibration (reconstruction error, then end-to-end-loss fine-tuning) emits a compact threshold table used at inference with no retraining/online search; a restructured SC systolic array (TSMC 22nm RTL) terminates each group's stream at its selected length. Holding perplexity within **1.10× of FP16**, it cuts stream compute **60–74%**; on 14B at 1.03× FP16 it reaches **2.0× energy-delay-product reduction vs a binary-parallel INT8 array**, and at 6.58 bits spends **19–24% less energy than W6A6** on all four language models tested.

6. **CookLab: Benchmarking Multimodal Perception of Evolving Physical and Chemical Processes** — Yanbaihui Liu, Zhuorui Jiang, Boyuan Chen. arXiv [2612.12352v1](http://arxiv.org/abs/2612.12352v1) (cs.LG; new to wiki). **Key contribution:** a dataset/benchmark using cooking as a controlled setting: **26.86 hours** of synchronized visual, thermal, acoustic, olfactory, humidity and temperature measurements across nine food categories. Tasks span food recognition, visible/hidden-state estimation, cross-modal prediction, hidden-surface generation, internal-temperature estimation and temporal tracking across flips. Adding acoustic + olfactory sensing cuts visible- and hidden-state estimation errors by **23.7% and 11.6%** vs vision alone, and surface-specific memory cuts hidden-state error between flips by **17.5%** — partial observability, not just recognition, is the tested skill.

7. **Residual-Aware Sparsification and Pruning: Protecting Principal Subspaces During Sparsification or Pruning** (RASP) — Jonathan Pilault, Atah Nuh Mih, Filip Grigorov, Zhan Su. arXiv [2612.12340v1](http://arxiv.org/abs/2612.12340v1) (cs.LG + cs.CL; NeurIPS 2026 ML for Systems / EACL 2027; new to wiki). **Key contribution:** a **training-free wrapper** that protects a low-rank principal component and confines sparsification to the residual (`W = Lr + Rr` → `Lr + RrM`), bounding approximation error by the residual singular-value tail with an explicit rank-controlled trade-off. At **50% equivalent sparsity** it improves average generation scores by up to **+7.33 over GRIFFIN, +7.93 over WANDA, +2.10 over TEAL** across evaluated Llama/Gemma models (TEAL+RASP even exceeds dense on four Gemma 2 9B IT benchmarks), and a custom sparse kernel cuts H100 projection latency **~40–46%** vs dense.

### Remaining strict-window papers (one-line each, all new to wiki except #9)

8. **Learning Heterogeneous Spatial Frequency Mappings for SAR-to-Optical Image Translation via Mixture-of-Experts Routing** (CFMoE-GAN) — He Gao, Baoxiang Huang, Milena Radenkovic, Ge Chen. arXiv [2612.12350v1](http://arxiv.org/abs/2612.12350v1) (cs.AI + cs.CV). Prior-guided routing bridge + cross-frequency MoE dynamically decouple low/high-frequency SAR features (boundary-vs-speckle ambiguity) with a DINO-based relational perceptual consistency loss; reported SOTA reconstruction fidelity on three benchmarks (no numeric gains in abstract).
9. **One Agent, Many Teams: Learning Pokémon VGC Doubles from Human Replays** — Xin Li. arXiv [2612.12357v1](http://arxiv.org/abs/2612.12357v1) (cs.AI). **Cross-listed:** already fully summarized in sibling `wiki/synthesis/2026-12-09/arxiv-ai-search.md` (Games) — one policy cloned from human replays + PPO refinement; holding a team out of cloning barely matters, PPO training teams matter most. Not repeated here.
10. **Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods** — Muchammad Daniyal Kautsar, Ridwan Akmal, William Hilmy Susatyo, Putu Annand Kurnia Iswari, Syukron Abu Ishaq Alfarozi. arXiv [2612.12362v1](http://arxiv.org/abs/2612.12362v1) (cs.AI). DQN (balanced/fair) vs DDPG (throughput-maximizing) in a CCTV/YOLOv8-calibrated microscopic simulator of a Yogyakarta intersection; both cut peak-hour mean queue lengths by up to **21%** vs baseline.
11. **Route Choice as Generative Modeling: On the Equivalence and Generalization of Logit Route Choice via Generative Flow Networks** — Seongjin Choi. arXiv [2612.12346v1](http://arxiv.org/abs/2612.12346v1) (cs.LG). Theory note: GFlowNets recover the exact logit route-choice distribution under link-additive costs (Flow Matching ↔ flow conservation, Detailed Balance ↔ Dial's STOCH, Trajectory Balance ↔ path-based logit loading), and extend to non-additive route-level rewards; eight controlled experiments.

## CTR note (honest thin)

No new CTR paper in the window: `cat:cs.IR` strict = 0 and `all:"click-through rate"` strict = 0. The freshest IR paper visible at all is `2612.12286v1` ChemVD (2026-12-08T01:19Z, just before the window; reaction-variable construction, not CTR) — noted, not summarized. The freshest CTR-keyword hit remains **`2612.05056v1` Beyond Pointwise Calibration** (2026-12-03, already in wiki) and the freshest dedicated CTR model remains **`2611.25659v1` DNA** (2026-11-19, already in wiki). CTR-adjacent ranking/value papers from the Dec 6–7 batch (LiveCast watch-time, LTV-GPT) are covered in sibling `arxiv-ai-search` and explicitly labelled adjacent there — not CTR-classification papers.

## Method & flags

- **Query:** arXiv Export API, `submittedDate` ranges for `cat:cs.AI`/`cs.LG`/`cs.IR` (2026-12-08T02:20Z → 2026-12-09T02:20Z) + `all:"click-through rate"` same range; per-day counts for Dec 4/6/7/8/9 (`cs.AI`), Dec-8 day counts (`cs.LG`/`cs.IR`), and unfiltered freshest CTR-keyword sweep; abstracts/authors for all 11 strict-window papers via `id_list`.
- **Sanity:** `cat:cs.AI` Dec 7 = 294, Dec 6 = 106, Dec 4 = 229 → date filter functional; Dec-8 visible total (21, latest 03:10Z) and Dec-9 = 0 reflect API announcement/visibility lag, flagged above — the strict-window count will grow as Dec-8 daytime submissions become visible.
- **Novelty:** picks deduped by base arXiv ID against all `wiki/**/*.md` (including today's sibling reports on disk).
- **Limits:** abstract/metadata only, no full text; metrics author-reported and not independently reproduced; no affiliations in arXiv API metadata (none invented); `raw/` untouched; `sources: []`.
