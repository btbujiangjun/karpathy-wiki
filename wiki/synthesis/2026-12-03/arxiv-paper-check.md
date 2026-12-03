---
title: ArXiv Paper Check — AI & CTR (2026-12-03)
type: synthesis
created: 2026-12-03
updated: 2026-12-03
sources: [arxiv.org]
tags: [arxiv, daily-check, ai, ctr, click-through-rate, recommendation, advertising, retrieval, ir, lg, agents, llm, test-time-learning, world-models, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-03)

## Scope & method

- **Window:** strict trailing 24 hours, `[2026-12-02T02:22Z, 2026-12-03T02:22Z]`; current time `2026-12-03T02:22Z` (UTC; 2026-12-03). `<published> >= cutoff`.
- **Source:** arXiv Export API `https://export.arxiv.org/api/query`, `sortBy=submittedDate`, server-side `submittedDate:[202612020000 TO 202612040000]` + client-side scan. No `websearch`. `raw/` untouched.
- **AI category:** `cat:cs.AI`. **CTR (Click-Through Rate):** arXiv has **no dedicated "CTR" category**; scanned `cat:cs.IR` + keyword sweeps `all:"click-through rate"`, `all:"click through rate"`, `ti:CTR`, `abs:CTR`, `all:"CTR prediction"`, `all:"click prediction"`, `all:"click-through prediction"`, `all:"conversion rate" AND all:"click"`.
- **Screening:** abstract / metadata level only; **no full-text**; all numbers are **author-reported**. **Deduped** against existing wiki pages; no duplicate paper pages created. (Paper `2612.03069` is also listed in sibling `wiki/synthesis/2026-12-03/arxiv-daily.md`.)

## Headline counts

- **AI (`cs.AI` category): 8 new papers** in window (all `v1`; no version updates). `cs.AI` has 24 submissions on 2026-12-02; **8** fall inside strict last-24h.
- **CTR (Click-Through Rate): 0 new papers** in window. No new click-through-rate / click-prediction / conversion paper; CTR keyword sweeps + `cat:cs.IR` on 2026-12-02 returned **0**.
- **One additional new non-AI `cs.IR` paper** in window (not CTR, not `cs.AI`): `2612.03042`. Total new in window across scanned queries = **9**.

## Most interesting picks

### AI

1. **From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning** — `2612.03069v1` (cs.AI)
   - *Authors:* Rui Zou, Yutao Zhu, Mengqi Wei, Ji-Rong Wen
   - *Key contribution:* **SC2SE**, an agentic test-time learning framework for math reasoning. **Frozen parameters**, **no ground-truth** feedback; **four collaborating agents** (problem solving, stepwise correction, skill evolution, role calibration). Distills correction experience into **reusable skills**; **role calibration** checks each skill's suitability before/after aggregation; forms a test-time self-evolution loop **correction → skill accumulation → skill-assisted answering → further correction**. On 4 LLMs × 5 math datasets, skill-assisted initial answers beat RSI baselines; with further correction **+14.3 pp mean accuracy** over best baseline. (arXiv [2612.03069](https://arxiv.org/abs/2612.03069v1); 31 pp, 11 figs.)
   - *Relevance:* test-time self-improvement without weight updates; skill accumulation; agent roles. On-theme for LLM scaling/agentic learning.

2. **PQCImplement-Bench: Evaluating LLMs on Implementing NIST Post-Quantum Standards in Production Cryptographic Libraries** — `2612.03088v1` (cs.CR; cross cs.AI, cs.SE)
   - *Authors:* Souhardya Saha Dip, Moshood A. Fakorede, A. B. Siddique, Umar Farooq
   - *Key contribution:* benchmark of **15 tasks from 14 pull requests across 9 repos, 7 languages**, for **coding agents** turning NIST standards (**ML-KEM, ML-DSA, SLH-DSA; FIPS 203-205**) into conforming patches; each task = pre-change snapshot + reviewed spec; **two independent oracles**: repository tests **and** NIST validation vectors; evaluated **GPT-6.1-Sol, Kimi K3.1 Pro, GLM-5.3-FlashX** in **OpenHands**. Problem-only: GPT-6.1-Sol **29.0% validation / 18.9% repo**; **+ interface spec → 100% validation** (GPT-6.1-Sol); Kimi K3.1 Pro **55.8%**; GLM-5.3-FlashX **6.7%**; repo tests **93.7 / 52.4 / 0.0%**. Releases dataset + eval framework. (arXiv [2612.03088](https://arxiv.org/abs/2612.03088v1); 10 pp, 1 fig, 6 tables.)
   - *Relevance:* agentic coding benchmark; effect of precise interface spec; correctness vs standard conformance.

3. **AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs** — `2612.03065v1` (cs.AI)
   - *Authors:* Zechao Chen, Sijie Wang, Zheng Bian, Xiang Li, Runping Chen, Dabiao Huang, Zeyong Cai, Jianshe Zhang, Zhe Liu, Jiayu Pan, Yonghan Dong, Yaoyuan Wang
   - *Key contribution:* task-construction method + **24 tasks on Ascend NPUs** spanning **Pre-Training, RL Training, Serving**; 4 scopes (**Implementation Optimization, Joint Optimization, Model Adaptation, Open Build**); **9 agents, 216 runs, 2 h budget/task**. Findings: agents can optimize supplied impls, integrate models, independently build infra; scopes test distinct capabilities; agents use runtime feedback to validate/revise; **performance optimization hardest while preserving correctness; RL Training worst** (compute, updates, weight transfer, generation integration). [ascendinfrabench.github.io](https://ascendinfrabench.github.io/). (arXiv [2612.03065](https://arxiv.org/abs/2612.03065v1).)
   - *Relevance:* agentic infra engineering; correctness vs speedup; RL training difficulty.

4. **LLM-Assisted Exploration of Equally Good Concept Bottleneck Models** — `2612.03059v1` (cs.AI)
   - *Authors:* Haosen Shi, Sichao Li, Sai Ma, Chudi Zhong
   - *Key contribution:* **PluralCBM**, a **diversity-regularized joint-training** framework discovering **semantically distinct yet comparably accurate** **Concept Bottleneck Models** within **LLM-generated concept spaces**. Addresses deterministic pipelines that overlook diversity/complementarity. Evaluates concept-space **coverage + validity** on 2 text-classification tasks; produces **multiple distinct decision rationales** on **4 high-stakes tasks (medicine, finance, content safety)**, enabling **audit + steering**. (arXiv [2612.03059](https://arxiv.org/abs/2612.03059v1); 17 pp, 9 figs, 15 tables.)
   - *Relevance:* interpretability; LLM-built concept vocabularies; multiplicity of equally-good models; auditability.

5. **RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos** — `2612.03019v1` (cs.RO; cross cs.AI, cs.CV)
   - *Authors:* Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos
   - *Key contribution:* embodiment-agnostic robot **world model** on a **pretrained video-diffusion** backbone; **post-trained only on human egocentric videos**; predicts action consequences + contact for grippers/dexterous hands/humanoids **without robot-specific parameter updates**. Shared representation: **Visual Geometry Action (VGA)** (dense surface normals in camera frame) + **Visual Contact Field (VCF)** (camera-frame contact, no fixed finger/joint index); reads VCF from video-token features (no extra contact tokens/history); jointly predicts future **RGB + contact**. Across **5 embodiments, ranks first on 18/20 dataset–metric pairs**; beats SOTA contact prediction on human + robot videos; **VLM ranking** of candidate rollouts improves offline rollout selection. [Project page](https://jiayi-wu-leo.github.io/robotzero/). (arXiv [2612.03019](https://arxiv.org/abs/2612.03019v1).)
   - *Relevance:* world modeling; transfer across embodiments; contact prediction; human-video pretraining.

### CTR (Click-Through Rate)

**No new CTR / click-through-rate prediction paper in the last-24h window.** No picks. See [CTR section](#ctr-click-through-rate).

## Other new papers in window (AI category)

| arXiv | Title | Authors | Primary cat. | Key contribution |
|---|---|---|---|---|
| [2612.03041v1](https://arxiv.org/abs/2612.03041v1) | Intent Makes the Difference: Intention Diffusion for Action Anticipation | Seulgi Kim, Mohit Prabhushankar, Ghassan AlRegib | cs.CV (cross cs.AI) | **IntenDiff**, hierarchical diffusion modeling **intention-level + observation-level uncertainty** via temporally evolving **sub-intentions**; sub-intention diffusion grounded in language by **co-fine-tuning a VLM** (contrastive alignment); action diffusion with **uncertainty-aware conditioning**; consistent gains on **6 benchmarks**, SOTA; **accepted WACV 2027**. |
| [2612.03028v1](https://arxiv.org/abs/2612.03028v1) | AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship | Minghan Wang, Ye Bai, Kirsty Sim, Philip Rawson-Harris, Yasmeen George, Iain Abbott | cs.AI | End-to-end **clinical agent** for blood-culture review + **antimicrobial stewardship**; **24-task** spec; structured Clinical Review Report; **LLM Reasoning** vs **tool-using Agentic Reasoning**; clinician-inspection interface; 100 retrospective cases (MIMIC-IV + Alfred): high factuality + completeness; preliminary clinician eval: Agentic higher agreement **antimicrobial coverage 88% vs 70%**, **treatment-change need 94% vs 86%**. |
| [2612.03060v1](https://arxiv.org/abs/2612.03060v1) | Short-Term Forecasting of Subsurface Drainage Flow and Water-Table Depth Using Deep Learning | Ashkan Tehrani, Ramin Akbari, Ehsan Ghane, Jiyoon Yi | cs.LG (cross cs.AI, cs.CE) | **LSTM** DNN for **1/3/7-day** subsurface-drainage flow + water-table depth; multi-horizon + sliding formulations; **maximum-mean-discrepancy regularization**; noise-augmented training; **multi-field pooling**; outperforms **DRAINMOD** (e.g. WTD NSE 0.70–0.91 vs 0.29–0.60; KGE 0.83–0.92 vs 0.57–0.76); weather-forecast uncertainty hurts long horizons. Submitted to *Artificial Intelligence in Agriculture*. |

## Other new paper in window (not AI / not CTR)

| arXiv | Title | Authors | Categories | Key contribution |
|---|---|---|---|---|
| [2612.03042v1](https://arxiv.org/abs/2612.03042v1) | Detection-Driven CSI-AoI Effective Capacity Maximization for ISAC Systems Using FBC | Peina Zhao, Jingqing Wang, Wenchi Cheng, Liping Liang | cs.IT; cross cs.IR | **Not AI-category, not CTR.** **ISAC**; detection-driven **CSI age-of-information (CSI-AoI)** effective-capacity framework under **finite blocklength coding (FBC)**; models CSI update via target-detection probability; derives CSI-AoI distribution + violation exponent; maps AoI→channel mismatch→effective SNR/rate/decode-error; **Markovian effective capacity** + low-complexity steady-state approx; maximizes under detection/reliability/power constraints. |

## CTR (Click-Through Rate)

- **0 new papers** in strict last-24h. No arXiv "CTR" category; CTR research lives under `cs.IR`, `cs.LG`, `stat.ML`, `cs.CY`, `cs.SI`, etc. Sweeps `all:"click-through rate"`, `all:"click through rate"`, `ti:CTR`, `abs:CTR`, `all:"CTR prediction"`, `all:"click prediction"`, `all:"click-through prediction"`, `all:"conversion rate" AND all:"click"` + `cat:cs.IR` on 2026-12-02 → **0**.
- **No CTR picks.** (Recommendation/advertising papers outside CTR not counted.)

## Notes & caveats

- **Screening depth:** abstract + metadata only; no full-text; key contributions are faithful summaries; **metrics/results author-reported**, not independently reproduced. No affiliations invented (arXiv API metadata has no author institutions; some papers print none on page 1).
- **Dedup:** no duplicate paper pages created; verified IDs not already ingested as standalone wiki pages. `2612.03069` is also listed in sibling `wiki/synthesis/2026-12-03/arxiv-daily.md`. All `v1`.
- **arXiv timing:** scan run `2026-12-03T02:22Z`; arXiv Dec-2 daily announcement is live. Strict last-24h = `published >= 2026-12-02T02:22Z`. `cs.AI` has 24 submissions on Dec-2; **8** are strictly within 24h. (A looser reading including the whole Dec-2 announcement would add papers published Dec-2 00:00–02:22; we report strict.)
- **No contradictions** with existing wiki pages. `websearch` not used; `raw/` not modified.
