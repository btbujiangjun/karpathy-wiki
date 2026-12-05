---
title: "ArXiv Paper Check — AI & CTR (2026-12-05)"
type: synthesis
created: 2026-12-05
updated: 2026-12-05
sources: []
tags:
  - arxiv
  - daily-check
  - ai
  - ctr
  - recommendation
  - advertising
  - ir
  - lg
  - daily-digest
---

# ArXiv Paper Check — AI & CTR (2026-12-05)

> **Window note:** Queried the live arXiv Export API (`https://export.arxiv.org/api/query`) at **2026-12-05T02:36Z**. Strict last-24h window = **2026-12-04T02:36Z → 2026-12-05T02:36Z**. **AI** = `cat:cs.AI` (+ `cat:cs.LG`); **CTR** = `cat:cs.IR` + keyword sweep (`all:"click-through rate"`). **There is no arXiv "CTR" category** — CTR papers live in `cs.IR`/`cs.LG`/`stat.ML` and are found by keyword. **Result: 0 new papers in the strict last-24h window.** Abstract/metadata-level screening only, no full-text review; metrics **author-reported**; affiliations not provided by arXiv metadata.

## Headline

- **0 new AI papers and 0 new CTR papers in the strict last-24h window.** Server-side `submittedDate` range checks: `(cat:cs.AI OR cat:cs.LG OR all:"click-through rate")` → **0**; `cat:cs.IR` → **0**. Sanity check: the same filter on 2026-12-03 returns **225** cs.AI papers, so the filter works and arXiv is genuinely quiet in this window (weekend; newest submission available anywhere is **2026-12-03T18:59Z**).
- The summaries below are the **freshest available context, NOT new in the last 24h** (all submitted 2026-12-03).

## Coverage table

| Lane | New in strict last-24h | Freshest available (submitted) |
|------|------------------------|--------------------------------|
| AI — `cat:cs.AI` | 0 | `2612.06322v1` Agentic Geometric Perception (2026-12-03T18:59Z) |
| AI — `cat:cs.LG` | 0 | covered by the date-range cross-check → 0 |
| CTR — `cat:cs.IR` | 0 | `2612.05915v1` MESH multi-hop retrieval (2026-12-03T15:30Z) |
| CTR keyword sweep | 0 | `2612.05056v1` Beyond Pointwise Calibration (2026-12-03T06:01Z) |

## Most interesting freshest-available papers (NOT new in the last 24h)

Titles/authors verbatim from arXiv; key contributions are my summary of the verbatim abstract; **not full-text verified**; numbers **author-reported**. No affiliations on arXiv metadata.

### AI

1. **Waiting for Gödel: Do Self-Improving Agents Improve at Improving?** — Anja Surina, Thomas Foster, Louis Kirsch, Edward Hughes. arXiv [2612.06167v1](http://arxiv.org/abs/2612.06167v1) (cs.AI; 2026-12-03). **Key contribution:** separates the **editor** (makes a modification) from the **target** (is modified) to measure recursive self-improvement directly instead of inferring it from accelerating benchmarks. Across five models and three benchmarks on agent-harness self-modification: self-modification improves validation performance, but **evolved editors do not consistently produce better edits** than their initial counterparts even under explicit selection for editor advantage; they do emit fewer tokens per edit. A simple prompt change substantially narrows a previously reported evolved-editor advantage.

2. **Agentic Geometric Perception** — Seokju Cho, Chan Hee Song, Abhishek Badki, et al. arXiv [2612.06322v1](http://arxiv.org/abs/2612.06322v1) (cs.CV + cs.AI; 2026-12-03). **Key contribution:** instead of a fixed inference pipeline, an **agent uses test-time computation to search over the inference procedure itself**: an off-the-shelf coding agent writes and executes a per-sample program from images/video, a task description, and existing methods as tools, with no task-specific training. Across 12 tasks (camera/object pose, point tracking, view synthesis) it beats the strongest existing method in **15 of 16 benchmark settings**, with accuracy gains up to **5.8×**.

3. **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours** (WDDQ) — Jerry Xiong, Ying Shen, Ismini Lourentzou. arXiv [2612.06312v1](http://arxiv.org/abs/2612.06312v1) (cs.CV + cs.AI; 2026-12-03). **Key contribution:** a compute-efficient recipe for a Minecraft world model: a highly compressed latent autoencoder, a high-fidelity causal diffusion decoder, and a masked predictor feeding a latent-frame diffusion model. Trains from scratch in **< 50 GPU hours** and outperforms existing open-source models **without** distilling pretrained visual encoders, scene overfitting, or privileged 3D information.

4. **Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs** — Mohit Singh Chauhan, Dylan Bouchard. arXiv [2612.06243v1](http://arxiv.org/abs/2612.06243v1) (cs.CL + cs.AI + cs.LG; 2026-12-03). **Key contribution:** shows LLM watermarking (required by regulation) **degrades uncertainty quantification**: mean AUROC drops **0.05–0.09** for token-probability scorers and **0.10–0.15** for self-consistency scorers under SynthID/GumbelSoft. Proposes **echoed-salt generation**, a black-box fix (distinct random prefix per sample, discarded before scoring) that restores self-consistency AUROC to within **0.01** of unwatermarked sampling across 4 schemes, 5 open-weight LLMs and 4 datasets, and recovers most of the loss on two commercial LLMs.

5. **MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs** — Zhihao Tang, Chao Li, Jun Zhao. arXiv [2612.06157v1](http://arxiv.org/abs/2612.06157v1) (cs.AI; 2026-12-03). **Key contribution:** a two-stage **Lean 4** framework (offline compiler + Z3 full-space auditor over 4 NCCN/CSCO oncology guidelines, **1,861 executable rules**; online kernel with **23 machine-checked theorems**) used as an interactive safety world model for MLLMs. On 428 multi-cancer cases with DeepSeek-V4.1-Flash and GPT-6.2-Astra it drives **high-risk releases to 0%** and lifts whole-plan certification to **98.4% / 100%**; static auditing also finds 362 binary negative-default leaks and genuine guideline contradictions.

### CTR

6. **Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes** — Dongyue Xie. arXiv [2612.05056v1](http://arxiv.org/abs/2612.05056v1) (stat.AP; 2026-12-03). **Key contribution:** shows global probability accuracy (RMSE/ECE) is an incomplete view of CTR calibration because auctions consume **ratios between competing ads**: organizing ranking and second-price CPC identities around **differential log errors** explains winner flips and same-winner price errors. Controlled and simulated comparisons show similar global RMSE can yield very different auction outcomes — at the same RMSE 0.001, step isotonic regression (PAV) needs ~**13×** more samples than a monotone B-spline yet still incurs ~**1.7×** higher winner-flip rates and CPC errors.

7. **CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users** — Hyeongjun Yun, Taesan Kim, Dongjoon Hong, et al. arXiv [2612.04785v1](http://arxiv.org/abs/2612.04785v1) (cs.IR + cs.AI; NeurIPS 2026; 2026-12-03). **Key contribution:** cross-domain recommendation when users do not overlap: an LLM agentic pipeline builds cross-domain pseudo-supervision from source-domain history, and **CURE** couples in-/cross-domain gradient updates via **user-level joint normalization** (theory: stabilizes policy updates under imperfect pseudo supervision). Online A/B test reports a statistically significant **+56% CTR** lift over existing ML methods. *(Already covered by the 2026-12-04 sibling digests.)*

## Interpretation

- **No new work in the strict last-24h window**; this matches the arXiv weekend cadence. The freshest batch (2026-12-03) is strongest on **agent self-improvement / test-time agentic search**, **cheap world models**, and **safety / verification** (watermarking vs UQ, formal medical verification).
- **CTR is thin**: no dedicated CTR-prediction paper in the freshest batch either; the closest are **auction calibration** (relative CTR errors) and **CURE** (cross-domain RL with a CTR lift). Older dedicated CTR work (DNA, X-split Argus) remains tracked in prior wiki reports.
- No contradiction with prior wiki content. Metrics are author-reported and **not independently verified**; no full-text review; no `raw/` changes.

## Method / provenance

- arXiv Export API `https://export.arxiv.org/api/query`: (1) `(cat:cs.AI OR cat:cs.LG OR all:"click-through rate") AND submittedDate:[202612040000 TO 202612052359]` → 0; (2) `cat:cs.IR AND submittedDate:[202612040000 TO 202612052359]` → 0; (3) sanity check `cat:cs.AI AND submittedDate:[202612030000 TO 202612032359]` → 225 (filter verified); (4) unfiltered `cat:cs.AI`, `cat:cs.IR`, `all:"click-through rate"` sorted by `submittedDate` descending for freshest context. No `websearch`; no `raw/` changes.

## Related

- [[synthesis/2026-12-04/arxiv-paper-check|2026-12-04 ArXiv Paper Check]]
- [[synthesis/2026-12-03/arxiv-paper-check|2026-12-03 ArXiv Paper Check]]
- [[synthesis/2026-12-04/arxiv-daily|2026-12-04 arXiv Daily]] (sibling digest covering many of the same 2026-12-03 papers)
