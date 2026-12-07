---
title: "ArXiv Paper Check — AI & CTR (2026-12-07)"
type: synthesis
created: 2026-12-07
updated: 2026-12-07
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

# ArXiv Paper Check — AI & CTR (2026-12-07)

> **Window note:** Queried the live arXiv Export API (`https://export.arxiv.org/api/query`) at **2026-12-07T03:07Z** (initial checks 02:21Z). Strict last-24h window = **2026-12-06T03:07Z → 2026-12-07T03:07Z**. **AI** = `cat:cs.AI` (+ `cat:cs.LG`); **CTR** = `cat:cs.IR` + keyword sweep (`all:"click-through rate"`). **There is no arXiv "CTR" category** — CTR papers live in `cs.IR`/`cs.LG`/`stat.ML` and are found by keyword. **Result: 0 new papers in the strict last-24h window.** Abstract/metadata-level screening only, no full-text review; metrics **author-reported**; affiliations not provided by arXiv API metadata (none invented).

## Headline

- **0 new AI papers and 0 new CTR papers in the strict last-24h window.** Server-side `submittedDate` checks at 03:07Z: `cat:cs.AI` on 2026-12-06 → **0**, on 2026-12-07 (so far) → **0**, on 2026-12-05 → **0**; `cat:cs.LG` and `cat:cs.IR` on 2026-12-06→07 → **0**; `all:"click-through rate"` on 2026-12-04→07 → **0**. Sanity check: `cat:cs.AI` on 2026-12-03 returns **256** today, so the filter works — the window is genuinely quiet (Monday check before the new announcement cycle fills).
- **New since the last check:** a **2026-12-04 submission batch** is now visible in the API (it was not present in the 2026-12-05/06 checks, which reported freshest = 2026-12-03): **`cat:cs.AI` on 2026-12-04 = 127**, **`cat:cs.IR` on 2026-12-04 = 7**. Freshest `cs.AI` item is `2612.07530v1` UrbanAtlas (2026-12-04T14:13:15Z); freshest `cs.IR` item is `2612.07423v1` EdgeVDB (2026-12-04T13:00:06Z). The summaries below are this **freshest-available Dec 4 batch, NOT new in the last 24h**; picked IDs were grepped against the wiki at writing time (`new to wiki` = base ID absent from `wiki/**/*.md` — all picks below pass).

## Coverage table

| Lane | New in strict last-24h | Freshest available (submitted) |
|------|------------------------|--------------------------------|
| AI — `cat:cs.AI` | 0 | `2612.07530v1` UrbanAtlas (2026-12-04T14:13:15Z); Dec 4 total = 127 |
| AI — `cat:cs.LG` | 0 | covered by the Dec 6→07 range check → 0 |
| CTR — `cat:cs.IR` | 0 | `2612.07423v1` EdgeVDB (2026-12-04T13:00:06Z); Dec 4 total = 7 |
| CTR keyword sweep | 0 | `2612.05056v1` Beyond Pointwise Calibration (2026-12-03T06:01:11Z); freshest dedicated CTR model still `2611.25659v1` DNA (2026-11-19) |

## Most interesting freshest-available papers (Dec 4 batch — NOT new in the last 24h)

Titles/authors verbatim from arXiv; key contributions are my summary of the verbatim abstract; **not full-text verified**; numbers **author-reported**. No affiliations on arXiv API metadata.

### AI

1. **What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks** — Rohith Nama, Sai Muralidhar Jayanti, Mohammad Rostami, Rahul Nama, Subhrangshu Nandi. arXiv [2612.06911v1](http://arxiv.org/abs/2612.06911v1) (cs.AI; 2026-12-04; new to wiki). **Key contribution:** a reusable protocol that changes **one harness setting at a time (19 changes, seven categories)** and reads task success rate alongside route/grounding/verification/recovery behaviours — a change counts only if it moves TSR beyond reruns of the unchanged harness. On SOP-Bench across 11 models: 30 look-alike tools listed after the real ones lower TSR by up to **9pp (24pp shuffled in)**, agents fill unknowable fields in **94–100%** of runs, and a short re-query rule recovers **57–70%** of success lost to transient empty results — reliability aspects final-answer accuracy cannot capture.

2. **RSR-Edit: Suppressing Contextual Knowledge Rollback via Stage-Specific Refinement** — Keli He, Xiaopeng Li, Shasha Li, Jintao Tang, Puzhen Su, Chunxi Guo, Chen Xu, Ting Wang. arXiv [2612.06917v1](http://arxiv.org/abs/2612.06917v1) (cs.CL + cs.AI + cs.LG; AAAI 2027 Main Track per arXiv comment; 2026-12-04; new to wiki). **Key contribution:** diagnoses *contextual knowledge rollback* (an edited LLM reverts to the old fact when the prompt mentions it) as a three-stage pathway — early-layer subject-MLP keys, middle-layer attention propagation, late-layer attention extraction — and applies **stage-specific refinement (RSR-Edit)** inside the base editor's editable scope. Reported to generally suppress rollback across five editing methods × three backbones × two datasets × three prefixes.

3. **PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution** — Hanrui Xu, Zongji Yu, Bo Peng, Yingjun Shang, Run Liu, Chen Gong, Chaochao Lu. arXiv [2612.06903v1](http://arxiv.org/abs/2612.06903v1) (cs.AI; 2026-12-04; new to wiki). **Key contribution:** test-time adaptation for action-conditioned world models under changed dynamics — **executed counterfactual supervision**: alternative action sequences are executed from the same restored decision context (potential-outcomes framing), outcome differences become preferences, and a lightweight policy adapter is trained with the pretrained world model and base controller frozen. Across eight tasks, author-reported SOTA among compared AWM adaptation methods, **+13.2pp (+31.0% relative) over frozen control** while largely preserving nominal-task performance.

4. **UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing** — Tianhui Liu, Hetian Pang, Xin Zhang, Hongyuan Su, Jie Feng, Yong Li, Pan Hui. arXiv [2612.07530v1](http://arxiv.org/abs/2612.07530v1) (cs.AI; 2026-12-04T14:13:15Z, freshest `cs.AI` in the API; new to wiki). **Key contribution:** an **8B agentic VLM** trained on a large spatio-temporal sensing dataset (satellite + street-view + cross-view; five task families) that selects/executes virtual reasoning tools before answering, optimized with a Dynamic Process-Aware reward over tool use, intermediate reasoning, structure and accuracy. Author-reported accuracy **0.608** across 12 settings, **+35.9% over its Qwen3-VL-8B base**, with transfer to unseen cities.

5. **Lie Generation and Optimal-Depth Representation for Unnormalized Linear Attention** — Kuo Gai, Xiayang Li, Shihua Zhang. arXiv [2612.06913v1](http://arxiv.org/abs/2612.06913v1) (cs.LG + cs.AI + stat.ML; 2026-12-04; new to wiki). **Key contribution:** theory for linear attention — proves the formal real Lie algebra generated by unnormalized attention heads is **all positive-degree Gram-polynomial coefficients** (even with rank-one flanking matrices), gives an exact construction converting Lie decompositions into multi-head residual networks, and a matching depth lower bound: minimum attention depth for Gram degree *R* is **⌈log₃(2R+1)⌉**.

### CTR / IR

6. **Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking** — Jeewoo Yoon, Seong Choi, Jinyoung Han. arXiv [2612.06892v1](http://arxiv.org/abs/2612.06892v1) (cs.CL + cs.AI + cs.IR; AAAI 2027 Main Track extended version per arXiv comment; 2026-12-04; new to wiki). **Key contribution:** traces multi-hop reranker failure to the **query-invisible bridge** (a later-hop gold passage is relevant to an intermediate entity, not the query surface; confirmed with an oracle bridge-injection probe) and fixes it training-free with **Grounded-Bridge Reranking** — recover the bridge entity in a single citation-backed LLM call, ground it via a named-entity index with a global-frequency gate, promote gold into top-5 with no extra LLM call. Across four retrievers × six benchmarks (7,255 queries): first on recall@5 in every cell (up to **+15 points** over no reranking), never significantly worse on F1, decoding **3.5× fewer tokens** than listwise reranking (author-reported).

7. **E4EL: CRF-Based Efficient Zero-Shot End-to-End Framework for E-Commerce Entity Linking** — Hsiao-Ying Lu, Zeyu Wang, Zhejun Shen, Petar Ristoski. arXiv [2612.06652v1](http://arxiv.org/abs/2612.06652v1) (cs.IR + cs.SI; 2026-12-04; new to wiki). **Key contribution:** a lightweight alternative to transformer two-stage/generative entity linking for e-commerce search query understanding — high-recall low-latency candidate detector + MLP trained with a **CRF loss** modelling mention- and entity-level coherence, plus KG-topology entity embeddings from a GNN. Evaluated on **eBay's inventory-centric knowledge graphs** against the current production baseline: higher F1 at low-latency inference (no numeric F1 in the abstract). Closest batch item to industrial search/relevance ranking practice.

8. **ChunkingVDR: Bridging Page-Level and Token-Level Visual Document Retrieval with Structured Page Chunks** — Zeliang Li, Xiaofen Xing, Kailing Guo, JinChen Tang, Xiangmin Xu. arXiv [2612.07150v1](http://arxiv.org/abs/2612.07150v1) (cs.IR + cs.CV; AAAI-27 per arXiv comment; 2026-12-04; new to wiki). **Key contribution:** chunk-level multi-vector VDR between single-vector page embeddings and token-level late interaction — axial chunk pyramid over page partitions, lightweight residual alignment adapter (multi-node contrastive), two-route multi-scale retrieval. On ViDoRe v3 it improves mainstream single-vector backbones by **+2.10 (8B) / +3.09 (2B) points** on average, and ChunkingVDR-8B reaches **96% of the best token-level model's performance at 1.99% of its storage and 12.05% of its latency** (author-reported).

9. **CTR — honest thin note (no new dedicated pick):** no paper with `all:"click-through rate"` was submitted 2026-12-04→07 (**0**), so the Dec 4 batch contains **no dedicated CTR-prediction paper** either. The freshest CTR-keyword paper remains **Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes** ([2612.05056v1](http://arxiv.org/abs/2612.05056v1), Dongyue Xie, stat.AP, 2026-12-03) — already summarized in [[synthesis/2026-12-05/arxiv-paper-check|2026-12-05 ArXiv Paper Check]] and re-verified today as still the freshest `click-through rate` hit, ahead of CURE (`2612.04785v1`, NeurIPS 2026, +56% online CTR A/B). The freshest dedicated CTR *model* is still **DNA: Unlocking Depth Scaling in CTR Models** (`2611.25659v1`, 2026-11-19), tracked since November. Other Dec 4 `cs.IR` items not summarized above: EdgeVDB on-device vector DB (`2612.07423v1`), interpretable exercise recommendation via stochastic control (`2612.07250v1`), persona-conditioned memory DualMem/RoleMemo (`2612.06745v1`, cs.CL+cs.IR).

## Interpretation

- **No new work in the strict last-24h window (Dec 6→7), and none submitted Dec 5–6 either** — but the **Dec 4 batch (127 `cs.AI` + 7 `cs.IR`) became visible in the API today**, after the Dec 5/6 checks reported freshest = Dec 3. Readers should treat today's picks as *newly available*, not *submitted in the last 24h*.
- The Dec 4 batch is strongest on **agent-benchmark methodology (HSA), knowledge-editing rollback (RSR-Edit, AAAI 2027), causal test-time world-model adaptation (PAIRS), agentic urban VLM (UrbanAtlas), and linear-attention theory**; on the IR side, **multi-hop reranking diagnosis (GBR, AAAI 2027), production e-commerce entity linking (E4EL/eBay), and storage-efficient visual document retrieval (ChunkingVDR, AAAI-27)**.
- **CTR remains thin**: zero `click-through rate` submissions Dec 4→7; the closest fresh industrial item is E4EL's e-commerce search entity linking, and DNA (2026-11-19) remains the freshest dedicated CTR model.
- No contradiction with prior wiki content. Metrics are author-reported and **not independently verified**; no full-text review; no `raw/` changes.

## Method / provenance

- arXiv Export API `https://export.arxiv.org/api/query`, final verification **2026-12-07T03:07Z**: (1) `cat:cs.AI AND submittedDate:[202612060000 TO 202612062359]` → 0 (Dec 7-to-date also 0); (2) `cat:cs.LG` / `cat:cs.IR` on `[202612060000 TO 202612072359]` → 0 / 0; (3) `cat:cs.AI` on Dec 5 → 0, on Dec 4 → 127; `cat:cs.IR` on Dec 4 → 7; (4) `all:"click-through rate" AND submittedDate:[202612040000 TO 202612072359]` → 0, unfiltered freshest CTR-keyword hit = `2612.05056v1` (2026-12-03); (5) sanity `cat:cs.AI` on 2026-12-03 → 256 (filter verified). Abstracts/authors/categories cross-checked on `arxiv.org/abs` pages. Novelty-vs-wiki by base-ID grep over `wiki/**/*.md`. Note: direct `curl` from the shell hit arXiv API HTTP 429/timeouts mid-run; final counts were re-verified via fetched API responses. No `websearch`; no `raw/` changes.

## Related

- [[synthesis/2026-12-06/arxiv-paper-check|2026-12-06 ArXiv Paper Check]] (previous quiet day; freshest-batch picks 2612.06308 / .06302 / .06223 / .06172 / .06318 / .05915 / .05414 / .05380 — Dec 3 batch, not repeated here)
- [[synthesis/2026-12-05/arxiv-paper-check|2026-12-05 ArXiv Paper Check]] (first summarized the CTR-keyword freshest `2612.05056` cited above)
- [[synthesis/2026-12-04/arxiv-paper-check|2026-12-04 ArXiv Paper Check]]
