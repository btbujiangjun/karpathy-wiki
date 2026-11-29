---
title: "ArXiv Paper Check — AI & CTR (2026-11-29)"
type: synthesis
created: 2026-11-29
updated: 2026-11-29
sources:
  - https://export.arxiv.org/api/query?search_query=cat:cs.AI&sortBy=submittedDate&sortOrder=descending&max_results=100
  - https://export.arxiv.org/api/query?search_query=cat:cs.AI+AND+submittedDate:[202611280222+TO+202611290222]&sortBy=submittedDate&sortOrder=descending&max_results=50
  - https://export.arxiv.org/api/query?search_query=cat:cs.IR&sortBy=submittedDate&sortOrder=descending&max_results=100
  - https://export.arxiv.org/api/query?search_query=cat:cs.IR+AND+submittedDate:[202611280222+TO+202611290222]&sortBy=submittedDate&sortOrder=descending&max_results=50
  - https://export.arxiv.org/api/query?search_query=(all:%22click-through+rate%22+OR+all:%22click+through+rate%22+OR+all:%22click-through-rate%22+OR+ti:CTR+OR+abs:CTR)+AND+submittedDate:[202611280222+TO+202611290222]&sortBy=submittedDate&sortOrder=descending&max_results=50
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

# ArXiv Paper Check — AI & CTR (2026-11-29)

> **Window note:** Queried the arXiv Export API at **2026-11-29T02:22Z**. Strict last-24h window **[2026-11-28T02:22Z → 2026-11-29T02:22Z]**. **AI = `cat:cs.AI`**; arXiv has **no "CTR" category**, so CTR is checked as `cat:cs.IR` (home of click-through-rate / recommender / advertising literature) **plus a keyword sweep** (`all:"click-through rate" OR all:"click through rate" OR all:"click-through-rate" OR ti:CTR OR abs:CTR`), verified both client-side and with a server-side `submittedDate:[...]` range query. **Result: 0 new papers in the strict last-24h window — arXiv is quiet.** No "most interesting new" papers to summarize this run. Freshest available papers (outside the window, already known to the wiki) are listed below for context. Abstract/metadata-level screening only, no full-text review; **all metrics/claims are author-reported**; no author affiliations are listed for these entries on arXiv (not stated; not inferred).

## Coverage

| Lane | New papers in strict last-24h window | Freshest available (outside window) |
|------|--------------------------------------|-------------------------------------|
| AI — `cat:cs.AI` | **0** | `2611.34942v1` *Spectrum Adaptation of AI-Native Autoencoder Communications with Transfer Learning* (cs.NI/cs.AI, 2026-11-25T18:59:57Z); freshest cs.AI-only `2611.34841v1` (2026-11-25T18:19Z) |
| CTR — `cat:cs.IR` | **0** | `2611.25659v1` *DNA: Unlocking Depth Scaling in CTR Models* (2026-11-19); newest `cs.IR` `2611.34xxx` hits are general IR, not CTR |
| CTR keyword sweep | **0** | freshest CTR-prediction `2611.25659v1` (DNA, 2026-11-19T07:40:54Z) |

- **Newest `published` anywhere in the snapshot scanned: 2026-11-25T18:59:57Z** (`2611.34942v1`); no `updated`-only new versions inside the 24h window either. Sunday 2026-11-29 + arXiv announcement schedule + no newer submissions → empty window. Consistent with sibling `arxiv-paper-check` runs (2026-11-27/28) which also reported 0.
- Totals scanned this run: `cat:cs.AI` 100 + `cat:cs.IR` 100 + CTR keyword 100, deduped (296 unique); window-filtered counts = 0/0/0; server-side `submittedDate`-range cross-check = 0/0/0.

## Most interesting in the strict last-24h window

**None.** No new AI (`cs.AI`) or CTR papers were submitted in the last 24 hours, so there is nothing new to summarize. The honest count is **0**, not a curated list.

## Freshest available (OUTSIDE the 24h window; context only — NOT new this run)

Clearly-labeled context, **not** counted in the result above. Titles/authors verbatim from arXiv; key contributions are my summary of the papers' own claims.

### AI (freshest `cs.AI`, published 2026-11-25; some overlap with sibling digests)

- **Knowledge-Base Gradient Descent: Self-Structuring Learning through Question Answering** — `2611.34841v1`, cs.AI, [abs](https://arxiv.org/abs/2611.34841v1). Authors: Masahiro Kato.
  - **Key contribution:** "Knowledge-Base Gradient Descent" (KBGD), a method that *learns the structure* of a persistent LLM knowledge base: at each round it diagnoses discrepancies between expected and retrieved answers, proposes a structural edit (graph-schema or linked-document organization), rebuilds the KB, and adopts the edit iff learning loss decreases. Frames edit selection as a derivative w.r.t. candidate-edit probability; evaluates edits jointly. **Schema Descent** instantiation on graph schemas. On large document bundles, updated knowledge cards / graph schemas reach higher mean Answer F1 on held-out questions; gains on human questions only when matching question style. Directly relevant to LLM-wiki maintenance. (arXiv metadata; no affiliation listed.)

- **TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination** — `2611.34762v1`, cs.AI, [abs](https://arxiv.org/abs/2611.34762v1). Authors: Jinkun Zhao, Wenjun Wu.
  - **Key contribution:** identifies "use-time memory hallucinations" (memory-ignoring up to 46%, memory-misapplying up to 24%/49%, version confusion 53%) arising from parametric-vs-external-memory conflict; proposes TASK memory = text note + removable knowledge edit (subject key, multi-hop) + paired steering vectors sharing one in-model address. On frozen models, pre-registered test-once: memory-ignoring ≤1.5% in all 10 cells; neighbour misuse 39.2%→7.5%; +10.8 pp composite on CounterFact; beats BM25 RAG by 16.4 pp at 300 memories and at 3,000; resolves revisions w/o fact IDs; +7.5 pp multi-hop on MQuAKE. (metrics author-reported.)

- **Attack Policy Selection can Mislead Monitor Evaluators** — `2611.34934v1`, cs.LG/cs.AI, [abs](https://arxiv.org/abs/2611.34934v1). Authors: Charlie Griffin, Oliver Makins, Asa Cooper Stickland, Alessandro Abate, Yarin Gal, Abby D'Cruz, Xander Davies.
  - **Key contribution:** monitor (AI-safety classifier) evaluation results are highly sensitive to how attack policies are generated and how much they're optimized; on an ex-production OpenAI monitor, false-negative rate ranged 0.5%→20.8% across RL optimization levels and 6.4%→23.0% across methods at best optimization (optimized prompting vs transcript editing); attacks developed against proxy monitors transfer to a held-out GPT-5.4 monitor. Warns that weak attack baselines give false confidence; interpreting results as deployment evidence needs a separate "legitimacy" argument for the proxies. (metrics author-reported.)

- **Tune for Retention, Not Just Gain: SFT Forgets Far Less than You Think** — `2611.34579v1`, cs.LG/cs.AI, [abs](https://arxiv.org/abs/2611.34579v1). Authors: Nirmit Joshi, Nathan Srebro, Eran Malach. (arXiv comment: 28 pages, 17 figures.)
  - **Key contribution:** challenges the view that supervised fine-tuning (SFT) is inherently prone to catastrophic forgetting because it is off-policy; shows that while maximizing new-task performance can induce forgetting, lower learning rate + smaller batch size recover similar gains with little/no forgetting; jointly tuning hyperparameters for gain + retention makes vanilla SFT retain prior capabilities far better than reported and competitive with on-policy Self-Distillation Fine-Tuning (SDFT); notes SDFT still needs a retention-aware criterion. Questions what actually drives forgetting. (metrics author-reported.)

- **How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches** — `2611.34875v1`, cs.SE/cs.AI, [abs](https://arxiv.org/abs/2611.34875v1). Authors: Aakash Goel, Benjamin Steenhoek, Yu Hu.
  - **Key contribution:** patch size ≠ over-editing; introduces **Delta Residue Attribution (DRA)** — replays agent trajectories, traces each patch unit to the step that wrote it, reverts it, reruns tests to decide necessity. On 7,660 resolved GitHub Copilot CLI trajectories from 18 frontier models (SWE-bench Verified 6,728 + DeepSWE 932): agents change more lines than developers, but extra edits are mostly tests (61% SWE-bench) / docs (13%) or code (58% DeepSWE); agent code at least as necessary as developers' (NP_code 0.887 vs 0.864; 0.797 vs 0.785); ~11% of agent code units unneeded (89% behavior-changing); necessity varies by model, not tied to resolve rate (Spearman −0.59 on DeepSWE); DRA pruning removes most unneeded code (67% recall/46% precision; 89% still resolve); recommends reporting code necessity + harness-level pruning + training. (metrics author-reported.)

### CTR (freshest CTR-prediction; published before the window; known to wiki)

- **DNA: Unlocking Depth Scaling in CTR Models** — `2611.25659v1`, cs.IR, [abs](https://arxiv.org/abs/2611.25659v1). Authors: Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, Hanmo Xu, Chaoqun Song, Hua Zong, Zongyuan Wu, Hongbin Zhou, Huimin Yi, Zhixuan Zhang, Dan Ou, Haihong Tang. (arXiv comment: 10 pages, 5 figures.)
  - **Key contribution:** for CTR prediction, depth-scaling of cross-attention over long user behavior sequences tapers because keys/values are re-projected from the same fixed sequence each layer; **Dual-stream Nexus Attention (DNA)** lets the sequence itself evolve with depth — per layer, request (query+user+scene) reads sequence, then each behavior token reads the updated request and updates itself; update once per request, shared across candidates, linear complexity. At equal forward FLOPs, AUC +0.08–0.26 pt vs cross-attention stacks; keeps improving where stacks plateau; **DNA-4 deployed in Taobao search; online A/B: CTR +0.8%, GMV +0.5%** (vs 16→28 layers = +0.02 pt baseline). (metrics author-reported.)

- **X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction** — `2611.24283v1`, cs.IR, [abs](https://arxiv.org/abs/2611.24283v1). Authors: Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin. (arXiv comment: first three authors contributed equally.)
  - **Key contribution:** production ad-ranking framework; **history compressor** encodes past interactions into compact tokens computed **offline and reused across candidates**, online ranker scores ads via cross-attention to these + recent events; end-to-end training with autoregressive click loss + distillation of candidate-specific click logits from a larger uncompressed-history teacher; token count + recent-history length tunable for serving budget. Offline −0.81% normalized entropy vs production; **+15% online inference cost; online A/B +4.65% conversions value +2.96% clicks**; deployed in a large-scale real-time bidding system. (metrics author-reported.)

- **Serving-Aligned Entire-Space Conversion Modeling via Click-Through Rate Knowledge Distillation** — `2611.15137v1`, cs.LG, [abs](https://arxiv.org/abs/2611.15137v1). Authors: Pavel Dolin, Xun Zou, Jiatian Wu, Deguang Kong.
  - **Key contribution:** ESMM trains pCVR + auxiliary pCTR but serving pairs pCVR with a *separately trained* pCTR, causing training-serving pCTCVR mismatch; proposes **knowledge distillation from logged serving pCTR scores to supervise ESMM's auxiliary pCTR tower** (variants KD-α, α = hard-label weight; KD-0.3 best). On Ali-CCP, KD-0.3 improves serving-pCTCVR ROC-AUC +2.1% & PR-AUC +9.9%, pCVR +1.6% & +8.8% vs ESMM; with 5% negative downsampling, mean AUC +1.2%/+0.9%, PR-AUC +8.5%/+4.5%. (metrics author-reported.)

## Interpretation

- **Supported by the data:** 0 new `cat:cs.AI`; 0 new `cat:cs.IR`; 0 new CTR keyword hits in the strict [2026-11-28T02:22Z → 2026-11-29T02:22Z] window (client-side filter + server-side `submittedDate` range both = 0). Newest `published` = 2026-11-25T18:59Z. No new versions (`updated`-only) in-window.
- **Not a claim that arXiv is globally empty:** only `cs.AI`, `cs.IR`, and CTR keywords checked (not e.g. `cs.LG`, `cs.CL`, `cs.CV`, `stat.ML`); CTR has no dedicated arXiv category; snapshot scanned = 100+100+100. Abstract/metadata-level screening; no full-text review; no author affiliations listed for these entries on arXiv (not stated; not inferred).
- **Nothing ingested as a new wiki page this run** (0 papers); only this synthesis + index + log updated. Freshest-available items above are pointers; many already appear in sibling digests (2026-11-27/28 `arxiv-paper-check`, `arxiv-daily`, `arxiv-ai-search`). All metrics author-reported; key contributions are my summary, not verification.

## Related

- [[synthesis/2026-11-28/arxiv-paper-check|2026-11-28 ArXiv Paper Check]]
- [[synthesis/2026-11-27/arxiv-paper-check|2026-11-27 ArXiv Paper Check]]
- [[synthesis/2026-11-25/arxiv-paper-check|2026-11-25 ArXiv Paper Check]]
- [[synthesis/2026-11-24/arxiv-paper-check|2026-11-24 ArXiv Paper Check]]
- [[synthesis/2026-11-28/arxiv-daily|2026-11-28 ArXiv Daily]]
