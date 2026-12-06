---
title: "ArXiv Paper Check — AI & CTR (2026-12-06)"
type: synthesis
created: 2026-12-06
updated: 2026-12-06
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

# ArXiv Paper Check — AI & CTR (2026-12-06)

> **Window note:** Queried the live arXiv Export API (`https://export.arxiv.org/api/query`) at **2026-12-06T02:27Z**. Strict last-24h window = **2026-12-05T02:27Z → 2026-12-06T02:27Z**. **AI** = `cat:cs.AI` (+ `cat:cs.LG`); **CTR** = `cat:cs.IR` + keyword sweep (`all:"click-through rate"`, cross-checked with `all:"click through rate" OR all:"CTR prediction"`). **There is no arXiv "CTR" category** — CTR papers live in `cs.IR`/`cs.LG`/`stat.ML` and are found by keyword. **Result: 0 new papers in the strict last-24h window.** Abstract/metadata-level screening only, no full-text review; metrics **author-reported**; affiliations not provided by arXiv API metadata (none invented).

## Headline

- **0 new AI papers and 0 new CTR papers in the strict last-24h window.** Server-side `submittedDate` range checks: `(cat:cs.AI OR cat:cs.LG OR all:"click-through rate")` on 2026-12-05→06 → **0**; `cat:cs.IR` → **0**. An extended check for 2026-12-04→06 also returns **0** for both `cat:cs.AI` and `cat:cs.IR`. Sanity check: `cat:cs.AI` on 2026-12-03 returns **225**, so the filter works and arXiv is genuinely quiet (Sunday/weekend; newest submission available anywhere is **2026-12-03T18:59:57Z**). This is the second consecutive quiet paper-check after 2026-12-05.
- The summaries below are the **freshest available context, NOT new in the last 24h** (all submitted 2026-12-03), chosen to avoid repeating the 2026-12-05 paper-check picks. IDs were grepped against the wiki at writing time (`new to wiki` = base ID absent from `wiki/**/*.md`).

## Coverage table

| Lane | New in strict last-24h | Freshest available (submitted) |
|------|------------------------|--------------------------------|
| AI — `cat:cs.AI` | 0 | `2612.06322v1` Agentic Geometric Perception (2026-12-03T18:59:57Z) |
| AI — `cat:cs.LG` | 0 | covered by the combined range check → 0 |
| CTR — `cat:cs.IR` | 0 | `2612.05915v1` MESH multi-hop retrieval (2026-12-03T15:30:01Z) |
| CTR keyword sweep | 0 | `2612.05056v1` Beyond Pointwise Calibration (2026-12-03T06:01:11Z); freshest dedicated CTR model still `2611.25659v1` DNA (2026-11-19) |

## Most interesting freshest-available papers (NOT new in the last 24h)

Titles/authors verbatim from arXiv; key contributions are my summary of the verbatim abstract; **not full-text verified**; numbers **author-reported**. No affiliations on arXiv API metadata.

### AI

1. **Introspective Features for Failure Prediction in Vision-Language-Action Models** — Ziyao Shangguan, Ann Song, Tesca Fitzgerald. arXiv [2612.06308v1](http://arxiv.org/abs/2612.06308v1) (cs.RO + cs.AI + cs.LG; 2026-12-03; new to wiki). **Key contribution:** **WAIT features** — hypothesis-driven introspective signals over relationships among attention weights, value vectors and hidden states, organized as World Sensitivity, Attention-Attribution Agreement, Internal Coordination and Temporal Consistency; a temporal model over these features (episode-level outcome labels) predicts VLA failures earlier and more accurately than input/output/latent baselines across three policy families and two LIBERO settings, and generalizes to unseen tasks.

2. **Self-Reinforcing Creativity in Diffusion Generative Models** — Maya Vishnevsky, Shelly Golan, Guy Ohayon, Daniel Cohen-Or, Or Patashnik. arXiv [2612.06302v1](http://arxiv.org/abs/2612.06302v1) (cs.CV + cs.AI + cs.GR + cs.LG; 2026-12-03; new to wiki). **Key contribution:** fine-tunes a diffusion model to be novel by **rewarding perceptual distance from its own original outputs** (a distance derived from the model itself) under a KL penalty to the pretrained distribution — no external supervision or reward function. Off-the-shelf KL-regularized RL post-training for diffusion models fits this objective directly ("self-reinforcing"); shown from a 2D toy and unconditional MNIST up to large text-to-image, preserving quality/coherent structure while departing from typical pretrained generations, via ordinary sampling (no per-sample steering).

3. **Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning** — Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous. arXiv [2612.06223v1](http://arxiv.org/abs/2612.06223v1) (cs.LG + cs.AI + cs.CV + stat.ML; 2026-12-03; new to wiki). **Key contribution:** first systematic JEPA scaling study — video LeVJEPA encoders **5.5M–1.01B** parameters pretrained on ~**170,000 hours** of video; empirical laws both for training-to-convergence (multi-pass protocol) and for one mostly-fresh pass; test loss tracks downstream image/video/robotics performance with scale; compute-optimal allocation puts more of each increment into **model size than data**, with optimal fresh-data size growing roughly as the square root of model size.

4. **Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests** — Zainb Maged Arafa Zahran, Fatma Yousuf Mohamed Abu Al Wafa, Wafaa Mohamed Elsayed Ahmed, Mostafa Mohamed Mostafa Mohamed Elsayed, Timofey Sanko, Yuan Tian. arXiv [2612.06172v1](http://arxiv.org/abs/2612.06172v1) (cs.AI + cs.CL + cs.SE; AAAI 2027 Agentic Software Engineering workshop per arXiv comment; 2026-12-03; new to wiki). **Key contribution:** forensic audit on AIDev (**7.69M PRs, six coding agents**): **41%** of PRs contain an emoji, but only **8.4%** after removing template text (~four in five emoji-bearing PRs are template-only, e.g. Jules title prefixes). Composed emoji still identify the agent well above chance on unseen repos (**macro-F1 0.62 vs 0.17 chance**) — mostly tool signature, with a residual agent style; template removal is required before PR text is used to describe/identify agents.

5. **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration** — Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang, Cheng-Kuan Lin, Yu-Chee Tseng, Yu-Lun Liu. arXiv [2612.06318v1](http://arxiv.org/abs/2612.06318v1) (cs.CV + cs.AI; 2026-12-03; new to wiki). **Key contribution:** training-free, plug-and-play feature caching for Diffusion Transformers that exploits the **low-rank structure of AdaLN modulation parameters** to build a compact cache at adjustable rank, plus Test-Time Correction on top of forecasting-based caching; reported **90–99% less feature-cache memory** than module-level caching on recent DiTs while improving both inference speed and generation quality (author-reported SOTA claim).

### CTR / IR

6. **MESH: Towards Efficient and Accurate Multi-Hop Retrieval of Enterprise Information for Confidential AI Systems** — Yusen Fan, Bharadwaj Veeravalli, Bharath Ramesh. arXiv [2612.05915v1](http://arxiv.org/abs/2612.05915v1) (cs.IR + cs.CR + cs.PF; 2026-12-03; freshest `cs.IR` — listed in the 2026-12-05 coverage table, first summarized here). **Key contribution:** compiles confidential documents into linked knowledge pages plus hybrid-indexed navigation summaries; a retrieval agent steers **bounded iterative search by unresolved evidence requirements**, and every answer claim must resolve to text actually read (summaries are navigation only). Deployment design: Intel TDX confidential VM for retrieval + NVIDIA H100 confidential-computing inference, keys released after attestation. Author-reported: highest HotpotQA **F1 0.798**, highest 2WikiMultiHopQA supporting-page recall **0.950**, with **31–35% less answering time** and **14–30% fewer retrieval steps** at competitive accuracy.

7. **Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning** — Qunhui Zhang. arXiv [2612.05414v1](http://arxiv.org/abs/2612.05414v1) (cs.IR + cs.AI + cs.CL; 2026-12-03; new to wiki). **Key contribution:** multi-hop RAG with **zero offline (and, in Light mode, zero query) LLM calls**: a normalized 12-definition subject–document ontology raises complete gold-chain connectivity to **88.1% / 69.1% / 88.9%** on MuSiQue / 2WikiMultiHopQA / HotpotQA; Light mode (one fixed VirtualSet expression) reaches **86.48% macro Recall@5** over 3,000 Wikipedia queries and Heavy mode (receiver-typed traversal with Generic Constraints Projection) **94.81% Recall@5**, transferring zero-shot to MultiHop-RAG news at 78.45% Hits@4 (author-reported).

8. **EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants** — Ruofan Hu, Weijie Chen, Rongsheng Zhang, Yidan Lin, Shengyang Xu, Tangjie Lv, Tao Jin, Zhou Zhao. arXiv [2612.05380v1](http://arxiv.org/abs/2612.05380v1) (cs.CL + cs.IR; 2026-12-03; new to wiki). **Key contribution:** benchmark for the **unstated link** between a past memory and the current request — 1,309 instances, histories up to **193K tokens**, implicit associations typed by regulatory focus theory (constraint- vs optimization-oriented, nine subtypes). Across 11 systems / four memory families: target memories are retained (**98.1%**) far more often than effectively delivered (**52.4%**), and even delivered memories are under-utilized (constraint-oriented > optimization-oriented) — a retention-vs-delivery-vs-use gap for personalized assistants (CTR-adjacent personalization, not CTR prediction itself).

9. **CTR — honest thin note (no new dedicated pick):** no dedicated CTR-prediction paper appears in the freshest batch. The freshest CTR-keyword paper remains **Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes** ([2612.05056v1](http://arxiv.org/abs/2612.05056v1), Dongyue Xie, stat.AP, 2026-12-03) — already summarized in [[synthesis/2026-12-05/arxiv-paper-check|2026-12-05 ArXiv Paper Check]] (differential log errors drive auction winner flips / second-price CPC errors; at RMSE 0.001, step isotonic regression needs ~13× the samples of a monotone B-spline yet still ~1.7× the flip/CPC errors). The freshest dedicated CTR *model* is still **DNA: Unlocking Depth Scaling in CTR Models** (`2611.25659v1`, 2026-11-19; Taobao online A/B CTR +0.8%, GMV +0.5%), tracked since November.

## Interpretation

- **No new work in the strict last-24h window — and none since 2026-12-03** (extended Dec 4→6 check also 0). Consistent with the arXiv weekend cadence and with yesterday's quiet check; the next weekday announcement should repopulate the window.
- The freshest (2026-12-03) batch, beyond yesterday's picks, is strongest on **VLA failure introspection, self-reinforcing novelty in diffusion, JEPA scaling laws, memory-efficient diffusion caching, and agent-attribution forensics**; on the IR side, **confidential multi-hop retrieval (MESH), zero-LLM ontology RAG, and implicit-association memory evaluation**.
- **CTR remains thin**: no dedicated CTR-prediction paper in the freshest batch; the closest fresh work is auction calibration, and DNA (2026-11-19) remains the freshest dedicated CTR model.
- No contradiction with prior wiki content. Metrics are author-reported and **not independently verified**; no full-text review; no `raw/` changes.

## Method / provenance

- arXiv Export API `https://export.arxiv.org/api/query` at 2026-12-06T02:27Z: (1) `(cat:cs.AI OR cat:cs.LG OR all:"click-through rate") AND submittedDate:[202612050000 TO 202612062359]` → 0 (strict-24h client bound 2026-12-05T02:27Z also 0); (2) `cat:cs.IR AND submittedDate:[202612050000 TO 202612062359]` → 0; (3) extended `cat:cs.AI` / `cat:cs.IR` on `[202612040000 TO 202612062359]` → 0 / 0; (4) sanity `cat:cs.AI AND submittedDate:[202612030000 TO 202612032359]` → 225 (filter verified); (5) unfiltered `cat:cs.AI`, `cat:cs.IR`, `all:"click-through rate"` (+ `"click through rate" OR "CTR prediction"` cross-check) sorted by `submittedDate` descending for freshest context; novelty-vs-wiki by base-ID grep over `wiki/**/*.md`. No `websearch`; no `raw/` changes.

## Related

- [[synthesis/2026-12-05/arxiv-paper-check|2026-12-05 ArXiv Paper Check]] (previous quiet day; freshest-batch picks 2612.06167 / .06322 / .06312 / .06243 / .06157 / .05056 / .04785)
- [[synthesis/2026-12-04/arxiv-paper-check|2026-12-04 ArXiv Paper Check]]
- [[synthesis/2026-12-05/arxiv-daily|2026-12-05 arXiv Daily]] (sibling digest covering many of the same 2026-12-03 papers)
