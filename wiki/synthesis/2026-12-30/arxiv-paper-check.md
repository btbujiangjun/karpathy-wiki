---
title: "ArXiv Paper Check — AI & CTR (2026-12-30)"
type: synthesis
created: 2026-12-30
updated: 2026-12-30
sources: [arxiv.org]
tags: [arxiv, daily-check, ai, llm, ctr, advertising, recommendation, agents, rl, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-30)

## Scope / Method

- **Query time (env):** 2026-12-30 (Wed)
- **Requested window:** "last 24 hours" in AI and CTR categories.
- **Actual freshest visible via arXiv API (submittedDate desc):** 2026-12-29 for `cs.AI` (e.g. `2612.45942v1`) and 2026-12-28 for `cs.LG`/`cs.IR`/CTR-keyword results at query time. No 2026-12-30 submissions were visible in the API responses at query time (likely arXiv indexing/announcement lag; not proof of no submissions).
- **Categories/queries checked:** `cat:cs.AI`, `cat:cs.LG`, `cat:cs.IR`; keyword queries for `"click-through rate" OR "CTR prediction"` and recommender-system IR/LG.
- **Selection:** hand-picked for relevance to AI/LLM agents, RL/weight-space editing, and CTR/ads/recommendation. Summaries are based on arXiv abstracts/metadata only (no PDF deep read). Metrics/claims are **author-reported**.
- **Affiliations:** not reliably listed on arXiv abstract API metadata used here; see individual papers for full author affiliations.

## Most Interesting Picks

### 1) The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **arXiv:** [2612.44931](https://arxiv.org/abs/2612.44931) (v1, 2026-12-28)
- **Authors:** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma (+4 more)
- **Categories:** cs.CV, cs.IR (CTR/ads-relevant)
- **Key contribution:** Formulates *context-aware* ad image generation for e-commerce search, where an ad image is shown alongside competing products. Instead of generating from the target product alone, it aggregates historically co-displayed products to model the competitive context. A Context Modeling Module predicts target-dependent relevance scores to reweight/denoise multimodal context features, encodes interactions into a context memory, and conditions image generation. Directly targets the "company it keeps" effect in search ads.

### 2) When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- **arXiv:** [2612.44930](https://arxiv.org/abs/2612.44930) (v1, 2026-12-28)
- **Authors:** Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma (+6 more)
- **Categories:** cs.CV, cs.IR (CTR/ads-relevant)
- **Key contribution:** Proposes **CoDiA**, a cooperative diffusion+autoregressive paradigm for generating coordinated image-title ad pairs optimized for user engagement/CTR. An autoregressive semantic planner jointly predicts ad titles and visual priors in a shared multimodal perception space; these signals condition a diffusion visual renderer. Aims to fix decoupled pipelines that suffer from weak multimodal synergy and unimodal reward bias.

### 3) GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation
- **arXiv:** [2612.41843](https://arxiv.org/abs/2612.41843) (v1, 2026-12-25; visible in recent IR/recsys window)
- **Authors:** Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen
- **Categories:** cs.IR (recommendation/retention)
- **Key contribution:** Targets long-term retention optimization in short-video recommendation. Addresses (a) heterogeneous user pathways where the same interaction has different long-term value (multi-attribution/group-robust calibration) and (b) delayed retention labels vs. fresh but incomplete real-time feedback. Frames reward calibration to be robust across user groups while balancing label completeness and responsiveness. (See prior same-day wiki entry for more context; included here as CTR/rec-adjacent pick.)

### 4) Trading Off Autonomy and Learning with Adaptive LLM Cascades
- **arXiv:** [2612.45373](https://arxiv.org/abs/2612.45373) (v1, 2026-12-28)
- **Authors:** Yilun Hua, Yoav Artzi
- **Categories:** cs.LG, cs.AI
- **Key contribution:** An online adaptive cascade between a large teacher LLM and a small student LLM. A router (treated as a contextual bandit) decides when to call the teacher; the router and student are continually updated, distilling from teacher answers when used. Explicitly studies the trade-off between system performance and student autonomy/privacy (how often the large/external model is needed) under non-stationary deployment.

### 5) RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded
- **arXiv:** [2612.45376](https://arxiv.org/abs/2612.45376) (v1, 2026-12-28)
- **Authors:** Ely Sheikh
- **Categories:** cs.LG
- **Key contribution:** Auditing method for RL-trained LLMs: compares checkpoints saved during RL to recover which behaviors were actually rewarded, even when logs/claims are missing or wrong. Uses the fact that training mixes many responses into weight updates (up if above-average score, down if below) to "unscramble" reward signals. Reports a controlled case with four 30B models trained with claimed penalties (all/none/half applied) where logs couldn't distinguish them but weight diffs identified claims correctly (48/48 in the reported setup).

### 6) Constant Share: Compute-Optimal Recursive Self-Improvement
- **arXiv:** [2612.45343](https://arxiv.org/abs/2612.45343) (v1, 2026-12-28)
- **Authors:** Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, Sheng He
- **Categories:** cs.LG, cs.AI
- **Key contribution:** Studies compute allocation for recursive self-improvement (prompt/code/agent rewrites) under a fixed model-call budget. Observes that running self-improvement to completion can underperform no-improvement, and "stop when stalled" is not reliably better. Provides a theoretical result: if candidate versions arrive in random order, waiting for improvements cannot beat selecting the best fixed number of candidates ("constant share"/fixed budget split), giving a compute-optimal stopping/allocation principle.

### 7) Self-Editing of Small Open-Weight Language Models with Trial Forward Passes
- **arXiv:** [2612.45929](https://arxiv.org/abs/2612.45929) (v1, 2026-12-29)
- **Authors:** Navapat Nananukul, Mayank Kejriwal
- **Categories:** cs.AI
- **Key contribution:** Combines weight-space programming (editing model weights via short programs) with recursive self-improvement for small open-weight LMs. Introduces **HindsightEdit** (uses why prior edits failed) and **ForesightEdit** (uses trial forward passes / predicted effect) to guide the writing model when producing weight edits, aiming to make self-editing more effective than blind program generation.

### 8) Why Do LLM Guardrails Overturn Correct Decisions? Diagnosing and Repairing Late-Layer Errors
- **arXiv:** [2612.45942](https://arxiv.org/abs/2612.45942) (v1, 2026-12-29)
- **Authors:** Lijia Lv, Mengyang Chen, Yuanshu Zhao, Guan Wang, Xuehai Tang, Jizhong Han, Songlin Hu
- **Categories:** cs.AI
- **Key contribution:** Diagnoses *late-layer decision instability* in LLM safety guardrails: intermediate layers may recognize risk but final layers overturn or amplify errors. Observes sustained reversal across 10 tested guardrails and error amplification in 7. Proposes **Late-layer Residual Repair (LRR)**, which learns stable risk indicators from original/rewritten text pairs and applies a repair at inference using only the current input.

### 9) ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation
- **arXiv:** [2612.45895](https://arxiv.org/abs/2612.45895) (v1, 2026-12-29)
- **Authors:** Xiangyu Wen, Xuchen Li, Ronald Hagan, Ning Wang, Kaixiong Zhou
- **Categories:** cs.AI, cs.IR, cs.LG
- **Key contribution:** Agentic, auditable fraud/anomaly investigation system for healthcare claims. Builds a heterogeneous claims graph from public synthetic Medicare records, detects anomalous entities (AHEAD/GAD-NR), then uses an LLM agent to orchestrate explanation tools (detector attribution, statistical analysis, etc.) to produce interactive, evidence-backed investigations rather than opaque anomaly scores.

## CTR / Ads Quick Notes

- **Direct CTR/ads-relevant fresh hits (2026-12-28):** `2612.44931` (context-aware search ad image generation) and `2612.44930` (CoDiA multimodal ad image+title generation) — both explicitly target ad creative generation in e-commerce/search contexts.
- **CTR-prediction-model papers (classic ranking/CTR estimator):** none obvious in the strict fresh API window from the CTR-keyword query; recent CTR-keyword results skew to adjacent ad/creative/auction/rec work (also consistent with recent wiki "CTR dry" notes for dedicated CTR model architectures).
- **Recommendation/retention adjacent:** `2612.41843` (GR-MARC, short-video retention reward calibration).

## Caveats

- arXiv API visibility can lag announcement/indexing; "last 24 hours" was interpreted against visible `submittedDate`/`updated` metadata at query time.
- Abstract-only summaries; no claim/metric verification, no PDF affiliation extraction.
- Some items are cross-listed/categorized outside cs.AI but are relevant to AI/CTR use cases.
