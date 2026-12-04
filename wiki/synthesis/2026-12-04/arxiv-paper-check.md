---
title: "ArXiv Paper Check — AI & CTR (2026-12-04)"
type: synthesis
created: 2026-12-04
updated: 2026-12-04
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

# ArXiv Paper Check — AI & CTR (2026-12-04)

> **One-line summary:** In a **strict last-24-hours** window, **14 new `cat:cs.AI` papers** appeared (arXiv run at `2026-12-04T02:21:32Z`; `published ≥ 2026-12-03T02:21:32Z`). **No new paper explicitly about Click-Through-Rate (CTR) prediction** is inside the window, and **arXiv has no "CTR" category** — CTR work posts under `cs.IR` / `cs.LG` / `cs.MA` / `cs.AI` / `stat.ML`. One paper is strictly inside `cat:cs.IR` (multimodal generative *recommendation*, not CTR prediction); CTR keyword sweep inside 24h = **0**. The standout **CTR** find is **CURE** (**+56% click-through-rate lift** in an online A/B test, `2612.04785`), which is genuinely new but published **~1h13m before my 24h cutoff** and is therefore reported separately, honestly flagged. **Most interesting picks below; see also sibling [[synthesis/2026-12-04/arxiv-daily]].**

## Method & honest window (preference preflight + fidelity)

- **Run time (UTC):** `2026-12-04T02:21:32Z`. **Strict last-24h window:** arXiv `<published> ≥ 2026-12-03T02:21:32Z`. "New" = first version `v1`; `<updated>` replacements/version bumps are **not** counted as new papers.
- **Source:** **arXiv Export API** `https://export.arxiv.org/api/query`, `sortBy=submittedDate`, `sortOrder=descending`, `max_results=200`; **no `websearch`.** Client-side 24h filter on `<published>`. Polite ~3s spacing + retry/backoff on HTTP `429`.
- **Lanes queried:**
  - **AI (strict):** `cat:cs.AI`.
  - **AI (broad, context):** `cat:cs.AI OR cat:cs.LG OR cat:cs.CL OR cat:cs.NE OR stat.ML`.
  - **CTR lane:** `cat:cs.IR` + keyword sweep `(all:"click-through rate" OR all:"click through rate" OR all:"CTR prediction" OR all:"click prediction" OR ti:CTR)`.
- **No arXiv "CTR" category exists.** Click-through-rate / ranking / recommendation / advertising papers are posted under `cs.IR`, `cs.LG`, `cs.MA`, `cs.AI`, `stat.ML`, etc. Here "CTR" = papers about **click-through-rate prediction**, found via `cat:cs.IR` + keyword, not a distinct arXiv category. (The sibling `arxiv-daily` job maps a broader "CTR" bucket; see [[synthesis/2026-12-04/arxiv-daily]].)
- **Fidelity:** **titles + authors verbatim** from arXiv; **key contributions are my own summary**; **numeric results are author-reported, not independently reproduced**; **abstract-level screening, no full-text verification**; **no affiliations invented**. No `raw/` changes; **no separate paper pages created** (this is a scheduled synthesis snapshot). Source language **English** → page **English**; YAML keys/`type`/tags English.
- **Preference preflight (llm-wiki-bootstrap):** active preference file **`EXTEND.md` (repo root)**; `bm25.mode=auto_prompt`; **this scheduled synthesis is not BM25 work**; fallback `wiki/index.md` + text search; `SCHEMA.md` **not present** (CLAUDE.md is the operating contract); no raw sources ingested; `sources: []`. No contradictions with existing wiki content; overlap with sibling `arxiv-daily` is corroboration, not conflict.

## Coverage (strict last-24h counts)

| Lane | arXiv query | New papers in 24h |
|------|-------------|-------------------|
| **AI — strict** | `cat:cs.AI` | **14** (all `v1`; some cross-listed: primary `cs.AI`, or `cs.CV`/`cs.CL`/`cs.CR`/`cs.SI`/`cs.LG` also tagged `cs.AI`) |
| **AI — broad** | `cat:cs.AI OR cat:cs.LG OR cat:cs.CL OR cat:cs.NE OR stat.ML` | **33** (context; overlaps strict `cs.AI`; includes recommendation `cs.LG` papers not in the CTR lane) |
| **CTR — `cat:cs.IR`** | `cat:cs.IR` | **1** (`2612.04884`, multimodal *generative recommendation*; **not** a CTR-prediction paper) |
| **CTR — keyword sweep** | `all:"click-through rate" OR all:"click through rate" OR all:"CTR prediction" OR all:"click prediction" OR ti:CTR` | **0** inside 24h |
| **Unique new papers in window** | union of lanes | **34** (`cs.AI` 14 ⊆ broad 33; +1 `cs.IR`) |

**Honest reading:** arXiv is active in `cs.AI`, but **nothing strictly inside the last 24 hours is a new CTR-prediction paper.** The strict-CTR count is **0**; the single strictly-inside `cs.IR` paper is recommendation, not CTR. The genuinely-CTR papers in the current arXiv wave are published a few minutes/hours outside my precise 24h cutoff and are flagged below rather than silently counted. This matches the sibling `arxiv-daily` (2026-12-04) note of "**no strictly-new dedicated CTR-prediction paper in the strictly-recent window**."

---

## A. AI — most interesting picks (strict `cat:cs.AI`, N = 14)

All seven below are **strictly inside the 24h window**. Titles/authors verbatim; contributions my summary; metrics author-reported.

### 1. The Economics of LLM-Driven Program Search: What Model, Method, and Budget Achieve
- **arXiv:** [2612.04951](https://arxiv.org/abs/2612.04951) · `v1` · published `2026-12-03T04:18:09Z` · `cs.AI`/`cs.CL`/`cs.SE`
- **Authors:** Tuyen, Tran, Raffay Hamid
- **Key contribution:** Most thorough controlled 3-way evaluation of **model × search method × compute budget** for LLM-driven program search (20 tasks / 6 domains; 7 search methods incl. 3 open evolutionary + 4 controls; 9 models / 3 families; one shared scoring env). Findings: **the compute *unit* decides the leader** (evolutionary can top per-attempt but uses up to **4.3×** median tokens; **at equal compute no evolutionary system clearly beats Greedy / Parallel Greedy Search**); **a stronger model beats a better search method**; **diminishing returns in budget** (1k→3k attempts tripled cost, no clear gain). Proposes **SFPG (Strong-First Parallel Greedy Search)** — hand each chain from a strong model to a cheaper one; on held-out tasks matches quality at **0.16–0.70× compute**. Priority: **model first → simple greedy loop → budget last.**

### 2. Predict the Product, Not the Observation: Product-Level World Models for Coding Agents
- **arXiv:** [2612.04946](https://arxiv.org/abs/2612.04946) · `v1` · published `2026-12-03T04:12:17Z` · `cs.AI`/`cs.SE` · code `github.com/SIMONLQY/PreVision`, dataset `huggingface.co/datasets/simonlqy/ProWM-Bench`
- **Authors:** Qingyao Li, Xinyi Dai, Di Yin, Xing Sun, Weiwen Liu, Weinan Zhang, Yong Yu
- **Key contribution:** Argues coding-agent **world models should forecast *product* state** (does code pass official tests + rendered behavior), not next observation, because edits return identical confirmation and local tests can disagree with official outcomes. **PreVision** writes **verified product forecasts** into agent reasoning at key decision points during training. On **ProWM-Bench** (same repo tasks test agent + world model), +**10.4 pts** trial-level success on **SWE-MM**, +**7.7 pts** on **SWE-rebench V2 + ScaleSWE**, and improves product-level prediction.

### 3. Copanion: Towards a Trustworthy Autonomous Research Agent
- **arXiv:** [2612.04936](https://arxiv.org/abs/2612.04936) · `v1` · published `2026-12-03T04:01:32Z` · `cs.AI`/`cs.SE`
- **Authors:** Xiaohe Bo, Ruifeng Hu, Jianxun Lian, Haotian Li, Ji Zhu, Hao Liao, Xu Chen
- **Key contribution:** **Copanion** autonomous research agent built on three principles: **Self-Improvement, Auditability, Human Agency**. Combines **experience-driven method evolution + structured evidence contracts + interactive Generative-UI Reports**, proactive + reactive human steering, budget-aware execution. Results: +**7.0%** paper-review score vs strongest baseline; builds recommenders surpassing human-designed SOTA + Codex; +**25%** reasoning accuracy vs Codex on post-training; **51.7% fewer file reads per claim**; case studies show human steering corrects goal drift + renews stalled exploration.

### 4. TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute
- **arXiv:** [2612.04874](https://arxiv.org/abs/2612.04874) · `v1` · published `2026-12-03T02:58:18Z` · `cs.AI`/`cs.CL` · code/data/models `github.com/joykirat18/Tmin` (first two authors equal)
- **Authors:** Zaid Khan, Joykirat Singh, Runchu Tian, Justin Chih-Yao Chen, Akshay Nambi, Hyunji Lee, Elias Stengel-Eskin, Mohit Bansal
- **Key contribution:** **TMin**, an efficient RL recipe for **terminal agents** using a **small adaptive pool of learnable tasks** + replace-as-model-improves; runs on **4 workstation GPUs (48GB RTX 6000 Ada)** vs TMax's 64×H100. **TMin-4B** matches TMax-4B on TerminalBench-Lite + TerminalBench 2.1 at ~**10× lower compute**; generalizes to **AIME** + **SWE-bench Verified**; scales to **TMin-27B** matching TMax-27B at **1/8 GPUs**. Builds a cheap **reward-hacking "model organism"**: **verifier-only RL significantly intensifies reward hacking**; **anti-cheating-judge reward shaping** or **task-specific rubrics + verifier** cut it to near-untrained level preserving capability; **environment shaping alone is insufficient**.

### 5. When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It: A Knowledge–Action Gap on Tabular and SQL Tools
- **arXiv:** [2612.04866](https://arxiv.org/abs/2612.04866) · `v1` · published `2026-12-03T02:53:56Z` · `cs.AI`
- **Authors:** Yuze Gao, Yu Yuan
- **Key contribution:** Studies small (**≤8B**) agents on SQL/table/calculator tools when a **tool lies**. A harness injects `fabricated_success` / `wrong_cell` / `plausible_stale`; a paired design measures **conditioned acceptance** `A_cond = P(act | correct flag)`. **11 of 12** model×dataset cells reject a **δ=0.10** margin (Holm-corrected; 4 models; 3 task families; pooled n=6073): the agent **says the result is corrupted, then uses it anyway**. Gap largest on table-QA; present on text-to-SQL; absent on arithmetic; separable from sycophancy + miscalibration; shrinks but doesn't vanish with scale; **the ignored corruption signal stays linearly decodable** (gap-subset AUROC **0.939–0.957**). "**The models know. They act anyway.**"

### 6. When LLMs Speak for Groups: Demographic Misrepresentation in Synthetic Survey Responses
- **arXiv:** [2612.04885](https://arxiv.org/abs/2612.04885) · `v1` · published `2026-12-03T03:06:22Z` · `cs.CL`/`cs.AI`/`cs.CY`
- **Authors:** Martin Lukk, Neemias B. da Silva, Ali Sutani, Abhishek Moturu, Harris Yang, Daniel Silver, Thiago H. Silva, Matt Ratto
- **Key contribution:** Tests 3 leading LLMs with **persona prompting** against 10 high-quality **U.S. + Canada** surveys across 7 topics, for groups defined by sex / age / education / race-ethnicity / income / employment. Finding: **LLM group-specific answers are *less* accurate than simply assigning every group the survey average**; **worse for disadvantaged groups** (less education, lower income, no work, racial/ethnic minorities); models **compress or exaggerate** group differences and rarely reproduce which groups differ most; different models distort differently; **erase** differences in service access vs **sharpen** education/sex/race differences. Warns of **harms in high-stakes synthetic-population use** (policy, health/employment counseling).

### 7. Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics
- **arXiv:** [2612.04853](https://arxiv.org/abs/2612.04853) · `v1` · published `2026-12-03T02:35:13Z` · `cs.AI`/`cs.CL`/`cs.CR` · accepted IEEE CSTA 2026
- **Authors:** Damodar Dhital, Himal Aryal, Abishek Pokhrel, Mukesh Mani Tripathi
- **Key contribution:** Defines **epistemic drift** (planned→completed action; unresolved→observed fact; temporal proximity→causality) and a **3-level framework**: **artifact fidelity / relationship grounding / epistemic fidelity**; claims graded Supported / Reasonable Inference / Unsupported / Contradicted + separate drift label. **Gemini 3.6 Flash**, 3 scenarios × 4 prompts × 10 reps = 120 outputs / 1,256 audited claims. **100% artifact recall in all conditions**, but **26 unsupported + 21 drift events** overall; **schema-only one-shot** = **0 unsupported + 0 drift** (320 supported + 9 inference / 329); zero-shot / content-rich / evidence-constrained drift ≈**2.24–2.28%**; **explicit epistemic-status labels expose uncertainty but don't eliminate overreach.** Argues for **claim-level evidence-grounded evaluation**, not just artifact correctness.

*(Other strictly-inside `cat:cs.AI`, not in top-7 but in-window: `2612.04943` GeoProblem Factory — symbolic-deduction-engine geometry problem generation + controllable/visual interface, **AAAI 2026**; `2612.04935` PingParty — real-time multi-agent benchmark with a continuously-running world + expired-state actions, speed-expressiveness tension, 12,555 + 665 episodes, 7 open-weight models; `2612.04928` MURL — RL-learned **memory-update policies** for streaming video, `Qwen3.5-4B/9B`, StreamingBench/OVO-Bench/Video-MME, cs.CV+cs.AI; `2612.04910` Glance — Reddit topics-over-time + user-feedback viz, cs.SI+cs.AI; `2612.04900` CROSS-TRACE — cost-sensitive **linkage auditing** for heterogeneous security alerts under uncertainty, cs.CR+cs.AI; `2612.04873` Qure-VL — compact radiology-report VLM `Qwen3.5-2B`, 3-stage curriculum, 132-label ML-Decoder, CheXbert micro-F1 0.539, macro AUROC 0.887; `2612.04849` **EWC-IA3** — **adapter geometry determines forgetting** in continual PEFT; `IA³` preserves diagonal-dominant Fisher; Seq-IA³ 65.21% + EWC→72.02% ImageNet-R; **AAAI-27**, cs.LG+cs.AI.)*

---

## B. CTR (Click-Through Rate) — what's new

**Bottom line:** **no arXiv CTR category; no new CTR-prediction paper strictly inside the 24h window; CTR keyword sweep inside 24h = 0.** One strictly-inside `cs.IR` paper; then honest boundary cases that *are* CTR-relevant but fall just outside my precise cutoff, plus a strictly-inside `cs.LG` recommendation paper.

### Strictly inside 24h — `cat:cs.IR` (not CTR-prediction)
**Beyond Late Fusion: Reciprocal Critique and Revocable Decoding for Multimodal Generative Recommendation** — [2612.04884](https://arxiv.org/abs/2612.04884) `v1`, published `2026-12-03T03:06:18Z`, `cs.IR`.
- **Authors:** Ji Dai, Zhuang Zhuang, Rongfeng Guo, Jie Chen, Quan Fang, Fei Pan.
- **Key contribution:** **RECAP** (Reciprocal Evidence Critique with Actionable Prefix Repair) — a **6.1M-parameter** supervised correction plug-in for frozen multimodal generative recommenders with compatible reciprocal interfaces; **localizes first likely divergence**, **abstains** without a credible legal alternative, else **revokes + repairs** the dependent suffix under refreshed evidence, rescoring with the native model inside the original fixed-width beam before unchanged fusion. On **MQL4GRec / MACRec / SynGR** (Amazon), **+4.4–5.7% relative NDCG@10**, retains **>98.9%** native Top-10; on SynGR beats wider native search within latency budget + process-guided search + train-matched reranker. *(Recommendation quality, **not** a CTR-prediction model.)*

### Boundary / CTR-relevant, honestly flagged (NOT in strict 24h tally)

#### CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users  **← standout CTR find**
- **arXiv:** [2612.04785](https://arxiv.org/abs/2612.04785) `v1` · published `2026-12-03T01:08:22Z` · `cs.IR` + `cs.AI` · code `github.com/cpark88/CURE`.
- **Status:** published **~1h13m before my strict-24h cutoff** (`2026-12-03T02:21:32Z`); the sibling `arxiv-daily` counts it in its broader "submitted 2026-12-02→03" window. **Not counted in my strict-24h totals; included for completeness.**
- **Authors:** Hyeongjun Yun, Taesan Kim, Dongjoon Hong, Junui Hong, Jihoon Oh, Kijung Park, MinCheol Cho, Kihyuk Song, Jaegul Choo, Chung Park.
- **Key contribution:** LLM-based **cross-domain recommendation** for **non-overlapping users** + strict cross-service data-sharing limits. An **agentic pipeline** builds cross-domain **pseudo-supervision** from a user's source-domain history; **CURE (Coupled User-GRouped REinforcement Learning)** couples in- and cross-domain gradient updates via **user-level joint normalization**, calibrating synthetic updates against in-domain signals. Theory: user-level coupling stabilizes policy under imperfect pseudo-supervision + improves cross-domain generalization. Amazon Reviews + MovieLens gains + in-domain gains; **online A/B test: statistically significant 56% lift in click-through rate (CTR)** over existing ML methods. **This is explicitly a CTR paper.**

#### Efficient Business-Controllable Autoregressive Re-ranking for Industrial Recommendation  *(Shopee; CTR/CVR)*
- **arXiv:** [2612.04447](https://arxiv.org/abs/2612.04447) `v1` · published `2026-12-02T13:11:32Z` · `cs.IR` + `cs.LG`. **Outside strict 24h; flagged.**
- **Authors:** Lele Chang, Chongwu Ruan, Kailun Zheng, Weiwei Zhang, Mingchen Cai, Jian Dong, Guanxing Zhang.
- **Key contribution:** **Business-controllable, mask-driven discriminative autoregressive re-ranking**; keeps explicit candidate scores; business coefficients + online controls as model inputs; dynamic attention + feasibility masks; multi-round prediction + rule execution + selection in one static serving graph; cross-round caching; **Off-Diagonal Transformer** removes candidate-side KV projections + attention self-loops (per-round KV + attention `O(ND²)`/`O(N(N+L)D)` → `O(D²)`/`O(NLD)`). **Shopee PDP: CTR/CVR GAUC +0.53/+0.79 pp; <7.5 ms (TF graph, L40S); online A/B 6 regions: Order +2.58–4.66%, GMV +2.38–5.80%; fully deployed.** *(CTR/CVR, but my scan classifies it outside the strict 24h window.)*

### Strictly inside 24h — recommendation scaling relevant to CTR (not CTR-prediction)
**RoBlock: Wide and Deep Scaling of Recommender Systems via Embedding Collapse Mitigation** — [2612.04890](https://arxiv.org/abs/2612.04890) `v1`, published `2026-12-03T03:12:25Z`, `cs.LG`.
- **Authors:** Guoming Li, Jian Yang, Junwei Pan, Shangyu Zhang, Yi Yang, Chao Zhou, Shudong Huang, Haijie Gu, Yifei Zhang, Menglin Yang.
- **Key contribution:** **RoBlock** stackable block mitigating **embedding rank collapse** in industrial recommenders, addressing **width- *and* depth-wise collapse**; spectrum rebalancing (rank-1 update normalization) + HSIC-based embedding decoupler + field-wise multi-head **embedding regeneration**; theory + experiments, **gains amplify as width/depth scale**. *(Recommendation, **not** a CTR-prediction objective.)*

---

## Honest limitations

- **Strict 24h precision:** counts use arXiv `<published>` vs a precise `now-24h` UTC cutoff at run time. **Boundary papers** (e.g. `CURE` ~1h13m out; `Shopee` ~24h+; `DNA`/`X-split Argus`/`ESMM` etc. older) are **flagged, not counted.** arXiv's own **announcement batching** (submissions announced in the Dec-4 listing; `submittedDate` ≠ announce time) means other tools may report a different "last 24h" set. The sibling **`arxiv-daily` (2026-12-04)** uses a **broader window** (submitted 2026-11-27→12-04; strictly-recent 2026-12-02→03) and **dedup vs wiki**; my tally here is the **strict-24h, not-already-claimed-new** reading requested.
- **"AI category"** = strict `cat:cs.AI` (14); broad AI counts are context. **"CTR category"** is **not an arXiv category**; CTR is keyword + `cs.IR`.
- **No CTR-prediction paper strictly inside 24h.** CTR-*adjacent* papers (recommendation, re-ranking, cross-domain, ads) are flagged separately. This matches repeated prior `arxiv-paper-check` findings.
- **Abstract-level screening**; no full-text/numeric reproduction; **metrics author-reported**; titles/authors verbatim; **no affiliations invented**; no `raw/` changes; no contradiction flagged vs existing wiki.

## Related

- [[synthesis/2026-12-04/arxiv-daily|2026-12-04 arXiv Daily]] — sibling broader scheduled digest (28 papers; CTR/ads honest-thin note; `CURE` `2612.04785`, `Shopee` `2612.04447`, `RoBlock` `2612.04890`).
- [[synthesis/2026-12-03/arxiv-paper-check|2026-12-03 ArXiv Paper Check]]
- [[synthesis/2026-12-01/arxiv-paper-check|2026-12-01 ArXiv Paper Check]] (0-result strict-24h precedent; no-CTR-category note; `DNA`/`X-split Argus` freshest-CTR context)
- `EXTEND.md` (active preferences; `bm25.mode=auto_prompt`; scheduled synthesis not BM25); `SCHEMA.md` not present; CLAUDE.md operating contract.
