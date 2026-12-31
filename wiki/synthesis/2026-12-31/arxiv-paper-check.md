---
title: "ArXiv Paper Check — AI & CTR (2026-12-31)"
type: synthesis
created: 2026-12-31
updated: 2026-12-31
sources: [arxiv.org]
tags: [arxiv, daily-check, ai, llm, ctr, advertising, recommendation, agents, rl, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2026-12-31)

## Scope / Method

- **Query time (env):** 2026-12-31 (Wed, Asia/Shanghai)
- **Requested window:** "last 24 hours" in AI and CTR categories.
- **Actual freshest visible via arXiv API (submittedDate desc) at query time:** `cs.AI`/`cs.LG`/`cs.CL` freshest = 2026-12-30 (e.g. `2612.47735v1`); `cs.IR` freshest = 2026-12-29. CTR-keyword queries (`"click-through rate" OR "CTR prediction"`) returned freshest CTR-specific hits from 2026-12-28 (`2612.44931`, `2612.44930`) with older dedicated CTR-model papers in the same result set. No 2026-12-31 submissions were visible in the API responses at query time (likely arXiv indexing/announcement lag; not proof of no submissions).
- **Categories/queries checked:** `cat:cs.AI`, `cat:cs.LG`, `cat:cs.IR`, `cat:cs.CL`; keyword queries for `"click-through rate" OR "CTR prediction"` and recommender/ads ranking.
- **Selection:** hand-picked for relevance to AI/LLM agents, RL/systems, and CTR/ads/recommendation. Summaries are based on arXiv abstracts/metadata only (no PDF deep read). Metrics/claims are **author-reported**.
- **Affiliations:** not reliably exposed in the arXiv Atom metadata used here; see each paper for full author affiliations.

## CTR / Advertising / Recommendation Picks

### 1) The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **arXiv:** [2612.44931](https://arxiv.org/abs/2612.44931) (v1, 2026-12-28)
- **Authors:** Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma et al. (14 authors)
- **Categories:** cs.CV, cs.IR
- **Key contribution:** Formulates *context-aware* ad image generation for e-commerce search, where an ad image appears alongside competing products. Instead of generating from the target product alone, it aggregates historically co-displayed products to represent the competitive context. A Context Modeling Module predicts target-dependent relevance scores to reweight/denoise multimodal context features, encodes interactions into a context memory, and queries it with the target product to extract target-specific competitive features used to guide generation. Directly addresses the "company it keeps" effect in search-ad creatives.

### 2) When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- **arXiv:** [2612.44930](https://arxiv.org/abs/2612.44930) (v1, 2026-12-28)
- **Authors:** Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma et al. (16 authors)
- **Categories:** cs.CV, cs.IR
- **Key contribution:** Proposes **CoDiA**, a cooperative diffusion+autoregressive paradigm for generating coordinated image-title ad pairs aimed at user engagement/CTR. An autoregressive semantic planner jointly predicts ad titles and visual priors in a shared multimodal perception space; these signals condition a diffusion visual renderer for semantically aligned, high-fidelity ad images. Introduces Self-Evaluation Coordination (SEC) to reuse the planner for self-evaluation, targeting weak multimodal synergy and unimodal reward bias in decoupled pipelines.

### 3) AdMuse Image: Image Ads Agent with Dual-Loop Optimisation
- **arXiv:** [2612.42008](https://arxiv.org/abs/2612.42008) (v1, 2026-12-25)
- **Authors:** Xinru Zhang, Wenzhe Zhao, Shiyu Tian, Hanqian Wu, Tianyu Chang, Zining Chen et al. (20 authors)
- **Categories:** cs.CV
- **Key contribution:** An agent for planning/generating image ads across placements, with a focus on retail nine-grid ads. It selects references, builds a brief from visual evidence + product records, retrieves layouts, and plans all nine panels jointly. Uses two feedback loops: an outer loop updates a creative library from delivery logs, and an inner loop trains the planner with Quality Critic and **CTR reward** feedback on rendered grids (SFT + DPO + GRPO). Relevant as an end-to-end CTR-optimized creative-generation system.

### 4) DNA: Unlocking Depth Scaling in CTR Models
- **arXiv:** [2611.25659](https://arxiv.org/abs/2611.25659) (v1, 2026-11-19; surfaced by CTR query)
- **Authors:** Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen et al. (17 authors)
- **Categories:** cs.IR
- **Key contribution:** Diagnoses why deep cross-attention CTR stacks plateau on long user-behavior sequences: layers keep re-reading a fixed key/value projection of the same sequence. **DNA (Dual-stream Nexus Attention)** lets the behavior sequence evolve with depth by having the request representation read the sequence and then letting behavior tokens attend back to the updated request to update themselves. Targets depth scaling for industrial CTR prediction where cross-attention is used for linear-in-sequence-length efficiency.

### 5) X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction
- **arXiv:** [2611.24283](https://arxiv.org/abs/2611.24283) (v1, 2026-11-18; surfaced by CTR query)
- **Authors:** Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin
- **Categories:** cs.IR
- **Key contribution:** End-to-end trained framework for ad ranking that compresses long user histories into compact tokens computed offline and reused across candidates, while an online ranker scores ads via cross-attention to these tokens plus recent events. Trains with autoregressive click-feedback loss and distillation of candidate-specific click logits from a larger teacher that sees uncompressed history. Addresses production latency/compute constraints for CTR prediction with long behavioral histories.

### 6) Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes
- **arXiv:** [2612.05056](https://arxiv.org/abs/2612.05056) (v1, 2026-12-03)
- **Authors:** Dongyue Xie
- **Categories:** stat.AP
- **Key contribution:** Shows that global CTR calibration/RMSE is insufficient for ad auctions because bid-weighted scores depend on *relative* CTR errors between competing ads. Organizes ranking and second-price CPC identities around differential log errors to explain winner flips and same-winner price errors. Controlled simulations show similar global RMSE can yield very different auction outcomes (e.g., at RMSE 0.001 on a smooth nonlinear CTR curve, step isotonic regression needs ~13× more samples than a monotone B-spline while incurring ~1.7× higher winner-flip rates and CPC errors). Useful framing for CTR model evaluation in auction systems.

## AI / LLM / Agents Picks (freshest visible 2026-12-29~30)

### 7) EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots
- **arXiv:** [2612.47105](https://arxiv.org/abs/2612.47105) (v1, 2026-12-29)
- **Authors:** Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin, Hong Zhang
- **Categories:** cs.CL, cs.AI, cs.LG
- **Key contribution:** Lossless acceleration for computer-use agents (CUAs), which alternate multimodal LLM calls with GUI post-action waits. EchoCUA reuses earlier responses to accelerate decoding (merging retrieved candidate continuations with a lightweight draft model into a speculation tree verified in one forward pass) and repurposes post-action waits for speculative early inference. Targets GPU underutilization and repetitive CUA decoding/action latency.

### 8) LLM Agents Recover from Silent Tool Failures When Told or When They Know Better
- **arXiv:** [2612.47719](https://arxiv.org/abs/2612.47719) (v1, 2026-12-30)
- **Authors:** Sugam Panthi, Muhaiminul Yeamin, Siyan Luo, Rabab Abdelfattah
- **Categories:** cs.CL, cs.SE
- **Key contribution:** Audits "silent" tool failures (wrong value returned in normal format) in multi-step LLM tool use. Uses fault injection on ToolHop tasks and a fictional-name copy to separate genuine recovery from parametric memorization. Finds large recovery gaps (45% real vs 6% fictional when a named backup tool exists but no failure message), showing memorized knowledge can overstate agent robustness; exposing failures via later tool interfaces reduces the gap.

### 9) Recovering Pruned MoEs by Adapting Expert Outputs
- **arXiv:** [2612.47585](https://arxiv.org/abs/2612.47585) (v1, 2026-12-30)
- **Authors:** Fufang Wen, Xiaoyu Dong, Yujie Chen, Zheng Fang, Guanlin Li, Chenbo Zeng et al. (7 authors)
- **Categories:** cs.LG, cs.CL
- **Key contribution:** Studies post-pruning recovery for MoE LLMs under a fixed budget. Learns per-expert channel scales or rank-one corrections via next-token KD and merges them into expert weights before inference. Reports that expert-output updates outperform router-only distillation on GSM8K/SVAMP across heavily pruned models (e.g., OLMoE Rank-one KD +20.9 pp over Router KD on held-out GSM8K, author-reported), with practical guidance (Channel KD for Qwen3, matched-LoRA/rank-one for OLMoE).

### 10) Russian and Brazilian draughts are solved
- **arXiv:** [2612.47009](https://arxiv.org/abs/2612.47009) (v1, 2026-12-29)
- **Authors:** Victor Naumik, Vasily Naumik
- **Categories:** cs.AI, cs.LO, math.CO
- **Key contribution:** Proves Russian and Brazilian draughts are draws from the start position. Combines computer search linking the start position to solved endgame tables (>600B positions) with over a billion one-move-checkable certificate claims. Includes a Lean verifier with a formally verified proof that acceptance implies the game is a draw. A notable games/AI+formal-verification result.

### 11) Self-improving AI successfully performs spine interventions
- **arXiv:** [2612.46970](https://arxiv.org/abs/2612.46970) (v1, 2026-12-29)
- **Authors:** Blanca Inigo, Michelle Song, Zeli Ma, Samuel Blake, Jain Amit, Axel Krieger et al. (7 authors)
- **Categories:** cs.AI
- **Key contribution:** Agentic/self-improving surgical system that formulates an execution strategy from public multimodal sources, trials in physics-based simulation, and improves strategy/tools by analyzing experience traces. Reports sim-to-real transfer without adaptation for three needle-based spine interventions. Interesting as an embodied-agent loop where self-improvement replaces scarce human surgical demonstrations.

### 12) Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers
- **arXiv:** [2612.47634](https://arxiv.org/abs/2612.47634) (v1, 2026-12-30)
- **Authors:** Seungwon Ha, Mujeen Sung, Donghee Choi
- **Categories:** cs.IR, cs.AI, cs.CL
- **Key contribution:** Proposes **KG-Steer**, a training-free KG-based query expansion method that injects knowledge via activation steering inside the dense retriever rather than appending text to the query (which can cause query drift). Groups retrieved triples into knowledge units and uses an LLM to score/select them for steering. Relevant to retrieval/recommendation pipelines where query intent preservation matters.

## Quick Takeaways

- **CTR/ads signal is strongest in creative generation and CTR-model systems:** the freshest CTR-keyword hits are ad creative systems (`2612.44931`, `2612.44930`, `2612.42008`) rather than classic CTR prediction benchmarks; dedicated CTR prediction modeling papers in the same query window skew older (e.g., DNA/X-split Argus).
- **Auction-aware CTR evaluation matters:** `2612.05056` is a useful reminder that CTR model quality should be judged by relative/ranking/auction impact, not only pointwise calibration.
- **Fresh AI papers (2026-12-29/30 visible) lean toward agent reliability and systems:** CUA acceleration (`2612.47105`), silent tool-failure auditing (`2612.47719`), and MoE post-pruning recovery (`2612.47585`) are practical engineering-facing contributions.
- **Indexing lag caveat:** this check reflects what arXiv API exposed at query time; a true 2026-12-31 submission batch may appear later.

## Sources (arXiv links)

- https://arxiv.org/abs/2612.44931
- https://arxiv.org/abs/2612.44930
- https://arxiv.org/abs/2612.42008
- https://arxiv.org/abs/2611.25659
- https://arxiv.org/abs/2611.24283
- https://arxiv.org/abs/2612.05056
- https://arxiv.org/abs/2612.47105
- https://arxiv.org/abs/2612.47719
- https://arxiv.org/abs/2612.47585
- https://arxiv.org/abs/2612.47009
- https://arxiv.org/abs/2612.46970
- https://arxiv.org/abs/2612.47634
