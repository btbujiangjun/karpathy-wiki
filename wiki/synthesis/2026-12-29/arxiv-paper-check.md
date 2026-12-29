---
title: ArXiv Paper Check — AI & CTR (2026-12-29)
type: synthesis
created: 2026-12-29
updated: 2026-12-29
sources: [arxiv.org]
tags: [arxiv, daily-check, ai, ctr, recommendation, retrieval, agents, llm, world-models, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-29)

> **Window requested:** last 24 hours (strict trailing 24h relative to 2026-12-29).
> **Actual visibility at query time:** arXiv Export API (`sortBy=submittedDate`) shows **no Dec 26–29 submissions visible**; freshest visible entries are **2026-12-25T07:50:14Z** (`2612.41899v1`, cs.IR) and a dense Dec-24 batch (freshest `2026-12-24T18:59:54Z`, `2612.41455v1`). This is consistent with the indexing/announcement lag noted in recent checks (see [[synthesis/2026-12-28/arxiv-paper-check]], [[synthesis/2026-12-27/arxiv-paper-check]]).
> **Method:** arXiv Atom API category sweeps (cs.AI, cs.LG, cs.IR, cs.CL; 40 each) + keyword queries (`"click-through rate"`, `CTR prediction`, `"recommender system"`, `"sequential recommendation"`, ads/click terms). Deduped against `wiki/index.md` (191 of 319 fetched IDs were new-to-wiki at fetch time; many Dec-25 papers are already covered by the same-day [[synthesis/2026-12-29/arxiv-ai-search]]). Affiliation/details below are from arXiv abstracts/metadata only (no PDF deep read); metrics are author-reported.

## 1) Headline

- **Strict last-24h (Dec 28–29 visible): 0 papers found** (indexing lag).
- **Fresh visible window (Dec 24–25):** AI/agent/world-model papers dominate; **no new dedicated CTR-prediction paper** surfaced beyond items already captured in wiki (notably Tencent Ads pCVR distillation `2612.41739` / AMScale-D is already in [[synthesis/2026-12-29/arxiv-ai-search]]; older CTR-prediction hits like `2612.04447`/`2611.25659` predate the window).
- **CTR status:** dry for *new* dedicated CTR/CVR click-through model papers in the fresh-visible window (CTR-proper continues the recent dry streak); closest fresh rec/ads-adjacent item is a scene-atmosphere music recommendation method (`2612.41899`, Dec 25) and previously-covered ads conversion work.

## 2) Most interesting fresh papers (AI / agents / world models)

### 2.1 RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
- **ID / date:** `2612.41368v1` (2026-12-24), cs.AI
- **Authors:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang et al.
- **Link:** https://arxiv.org/abs/2612.41368
- **Key contribution:** A recursive self-improvement framework for *agent harnesses* (prompts/planning/tools/memory/context engineering) rather than model weights. Three stages: **Evolve** (bounded Generate→Analyze→Evolve loop over 5 modules with a fixed main loop), **Scale** (aggregates 1,000+ MCP services into a verifiable "RSI-Task Galaxy" of 10,000+ tasks and a diverse harness galaxy), **Internalize** (train-time harness distillation to convert diverse high-efficiency passing traces into internalized capability).
- **Why interesting:** Treats the harness as a first-class optimizable object with a verifiable task supply; relevant to agentic-engineering / long-horizon tool use.

### 2.2 RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents
- **ID / date:** `2612.41437v1` (2026-12-24), cs.RO/cs.AI
- **Authors:** Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin et al.
- **Link:** https://arxiv.org/abs/2612.41437
- **Key contribution:** Generalist robot-use agent trained from Qwen3.8-27B via **online RL only** (no teacher demonstrations) across **13,890 scenarios, 7 simulators, 5 physics engines, 10 robot embodiments**. Introduces **RUA-Harness** (3D geometric perception, action chunking, shared coordinate frame for cross-embodiment exploration), **RUA-Infra** (async rollouts balancing 20× episode-duration skew), and **DAGPO** (Decoupled Asynchronous Group Policy Optimization, per abstract).
- **Why interesting:** A concrete "scale RL across heterogeneous simulators" recipe; tests whether simulator diversity improves generalization vs. single-sim scaling.

### 2.3 CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps
- **ID / date:** `2612.41338v1` (2026-12-24), cs.LG/cs.AI
- **Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu
- **Link:** https://arxiv.org/abs/2612.41338
- **Key contribution:** Training-free sampler for continuous diffusion language models (CDLMs) that extrapolates prediction changes to strengthen cross-position feedback, reducing incompatible token combinations under few NFEs. Claims **~1000 tokens in 16 steps** from the same pretrained models (author-reported).
- **Why interesting:** Pushes parallel diffusion-LM decoding toward very low NFE regimes; a systems/algorithmic knob rather than retraining.

### 2.4 Strongly Language-Centric Causal World Models
- **ID / date:** `2612.41447v1` (2026-12-24), cs.CV/cs.AI
- **Authors:** Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng, Ceyuan Yang et al.
- **Link:** https://arxiv.org/abs/2612.41447
- **Key contribution:** Argues for "language centricity" in world models along **language granularity** (text tokens/frame, update frequency) and **language integration** (LM-generator coupling). Every few frames an LM emits a dense next-state description; a flow-matching video generator renders what text leaves out, with shared attention over interleaved text/frames.
- **Why interesting:** Makes language the causal state carrier and video a renderer; a clean design point in the world-model space.

### 2.5 WorldShop: Training-Free Scene Editing for Interactive World Models
- **ID / date:** `2612.41455v1` (2026-12-24), cs.CV/cs.AI
- **Authors:** Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag
- **Link:** https://arxiv.org/abs/2612.41455
- **Key contribution:** Training-free in-rollout editing for autoregressive world models by treating context memory as the editing interface: project overlapping memory observations into a panorama, apply edit, synchronize changes across stored latent history, then continue generation from updated memory.
- **Why interesting:** Addresses the "can explore but can't revise" limitation of interactive world models without retraining.

### 2.6 Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents
- **ID / date:** `2612.41292v1` (2026-12-24), cs.AI
- **Authors:** Suyang Xi, Songtao Hu, Shansong Wang, Mojtaba Safari, Mingzhe Hu, Qiyi Xie et al.
- **Link:** https://arxiv.org/abs/2612.41292
- **Key contribution:** **ClinEvolve**: sandboxed meta-agent repairs executable clinical decision programs and can rewrite its own repair program, but accepts changes only if they pass prespecified safety gates on held-out patients. Across 2,400 acute-abdominal patients, guideline errors fell **32.6%→23.3%** while newly-incorrect decisions (10.1%) stayed near unchanged-agent rerun variability (9.7%) (author-reported).
- **Why interesting:** A concrete safety-gated RSI protocol; emphasizes "target score up" is insufficient without edit-procedure safety accounting.

### 2.7 When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State
- **ID / date:** `2612.41317v1` (2026-12-24), cs.AI/cs.LG
- **Authors:** Muralidhar Kurni, Ramesh Krishnamaneni
- **Link:** https://arxiv.org/abs/2612.41317
- **Key contribution:** Formalizes authorization under stale policy state via time-bounded, authority-enforced predicate commitments ("policy leases"), not cached verdicts. Optimizes weighted certifiable ALLOW/DENY decisions under a flexibility floor; gives exact/adaptive channel-factored inference (ACFI) results and runtime comparisons (semantic ACFI 50.25 ms vs 477.39 ms in a dense binary case; author-reported).
- **Why interesting:** Useful abstraction for offline/disconnected agents that must know when to act vs. abstain safely.

### 2.8 Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites
- **ID / date:** `2612.41229v1` (2026-12-24), cs.CL/cs.AI
- **Authors:** Jie Ying
- **Link:** https://arxiv.org/abs/2612.41229
- **Key contribution:** **AIRBench** (117 accepted papers with pre-ChatGPT arXiv sources as human-written proxies). Generates matched neutral rewrites (clarity-preserving) and acceptance-maximizing rewrites (may alter/exaggerate) and has 5 LLMs review all versions to measure reviewer preference/bias.
- **Why interesting:** Directly probes the LLM-author/LLM-reviewer fairness loop with a controlled matched design.

## 3) Recommendation / CTR / ads-adjacent (fresh-visible)

### 3.1 Geo-Scenic Affect Coding: A Music Recommendation Method That Estimates the Atmosphere of a Scene from Location and Time
- **ID / date:** `2612.41899v1` (2026-12-25), cs.IR/cs.HC/cs.MM
- **Authors:** Riku Hayashi, Asako Uraki, Yusuke Takahashi
- **Link:** https://arxiv.org/abs/2612.41899
- **Key contribution:** Maps location+time to scene atmosphere (landscape/weather/time/season) → pleasure-arousal placement → Hevner adjective-cluster strengths → musical-element target point → nearest-song retrieval. A context-aware music recommendation pipeline without requiring explicit user mood input.
- **Why interesting:** Freshest visible IR entry; recommendation is driven by inferred scene affect rather than collaborative/user-history signals.
- **CTR relevance:** Not a CTR/click-through-rate prediction model; recommendation/affective retrieval only.

### 3.2 CTR / ads keyword sweep (no new dedicated hit)
- **Queries:** `"click-through rate"`, `"click through rate"` (cs.IR/LG), `CTR prediction` (cs.IR/LG/AI), `"recommender system"` (cs.IR), `"sequential recommendation"`, ads/click/ranking terms.
- **Result:** Top CTR-prediction hits returned were older (`2612.04447v3` 2026-12-02, `2611.25659` 2026-11-19, `2611.24283` 2026-11-18). Fresh-window ads/rec items are either already in wiki (e.g. **AMScale-D `2612.41739`**, Tencent Ads pCVR distillation, covered in [[synthesis/2026-12-29/arxiv-ai-search]]) or not CTR-model papers (e.g. `2612.39876` TENANT is naming/triggering, not CTR prediction; `2612.19625` is ad-title generation, earlier window).
- **Conclusion:** **No new dedicated CTR prediction/ranking model paper in the last-24h visible window.** The CTR lane remains dry for *new* papers beyond existing wiki coverage.

## 4) Quick picks (also notable, new-to-wiki at fetch)

| ID | Date | Area | One-line |
|---|---|---|---|
| `2612.41421` | 2026-12-24 | cs.LG / finance | LeJEPA-WM: predict frozen market representations, then lightweight policy for Sharpe; compute-allocation analysis for world-model vs policy learning. |
| `2612.41334` | 2026-12-24 | cs.AI / systems | NumericBridge: mitigates numerical discrepancies across GPU/NPU stacks at scale. |
| `2612.41273` | 2026-12-24 | cs.CV/cs.AI | TestDrive: self-evolving agentic verification of driving VLAs via action-level prior corrections. |
| `2612.41227` | 2026-12-24 | cs.AI / testing | Parrot: Pareto-guided compositional perturbation testing (degradation × fidelity) across vision/NL/code. |
| `2612.41307` | 2026-12-24 | cs.AI / SciML | Fisher-informed neural operators for PDE-constrained inversion. |

## 5) Notes / limitations

- **Indexing lag:** requested 24h window has no visible arXiv entries; report uses freshest visible Dec 24–25 batch.
- **Dedup:** many Dec-25 items already entered the wiki via same-day synthesis (`arxiv-ai-search` 2026-12-29); those are not re-featured here except the CTR-status note.
- **Evidence level:** abstract/metadata screen only; no PDF figure/table verification, no affiliation verification beyond arXiv metadata, no metric reproduction.
- **CTR definition:** "CTR paper" here means click-through-rate prediction/ranking/auction-click modeling; adjacent ads/recommendation papers are labeled as adjacent.
