---
title: "ArXiv Paper Check — AI & CTR (2027-01-02)"
type: synthesis
created: 2027-01-02
updated: 2027-01-02
sources: []
tags: [arxiv, daily-check, ai, ctr, recommendation, advertising, agents, ir, llm, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2027-01-02)

## Scope / Method

- **Query time (UTC):** 2027-01-02T02:20:42Z (environment date: 2027-01-02).
- **Requested window:** "last 24 hours" in AI and CTR (Click-Through Rate) categories.
- **Sources checked (arXiv API / Atom feeds):** `cat:cs.AI OR cat:cs.LG OR cat:cs.IR OR cat:cs.CL` (submittedDate desc), `cat:cs.IR` recent, CTR/ads keyword queries (`all:"click-through rate" AND (cat:cs.IR OR cat:cs.LG OR cat:cs.AI)`, `all:"click through rate prediction"`, `all:"CTR prediction"`, `all:advertising AND all:ranking`). Selected abs metadata fetched via `id_list`.
- **Limits / honesty:** `websearch` was unavailable in this run. arXiv indexing has lag; the freshest API-visible submissions at query time were **2026-12-31** (cs.AI/cs.LG/cs.CL/cs.IR), with no 2027-01-01/2027-01-02-dated submissions visible. Therefore this report covers the freshest visible 24–48h window rather than a literal 2027-01-01→02 arXiv posting day. No PDF deep read / no independent reproduction. Metrics and claims are **author-reported from arXiv abstracts/metadata**. Affiliations are taken only when explicit in metadata/front-matter snippets; not inferred.

## Freshness Snapshot

| Lane | Freshest visible at query time | Notes |
|---|---|---|
| cs.AI / cs.LG / cs.CL (API) | 2026-12-31 `2612.51184v1` | "Silent Influence" (multi-agent eval context) |
| cs.IR (API) | 2026-12-31 `2612.50827v1` | AMIS metadata system |
| CTR keyword (IR/LG/AI) | 2026-12-28 `2612.44931v1` / `2612.44930v1` | ad-creative generation; CTR-adjacent objective/reward |
| "CTR prediction" keyword | 2026-11-19 `2611.25659v1` | DNA (depth-scaling CTR model); no fresher dedicated CTR-prediction model in visible window |

**Bottom line:** Strict visible-24h yield for 2027-01-02 is zero due to arXiv lag; freshest visible papers are 2026-12-31. AI side has interesting agent-evaluation/memory/long-context work; CTR side is still dominated by **CTR-adjacent ad creative/retrieval systems** rather than new core CTR-prediction architectures.

---

## Most Interesting Picks (AI / Agents / LLM)

### 1) Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior
- **arXiv:** [2612.51184](https://arxiv.org/abs/2612.51184) (v1, 2026-12-31)
- **Authors:** Samarth Raina; Vidhi Bhutani; Raj Milind Taware; Kartik Garg; Amit Dhanda; Vinija Jain; Aman Chadha; Amitava Das
- **Categories:** cs.AI, cs.CL
- **Why interesting:** A clean behavioral/mechanistic probe showing that tiny inter-agent context can bias LLM evaluators without appearing in rationales — directly relevant to multi-agent oversight and LLM-as-judge pipelines.
- **Key contributions (author-reported):**
  - **Minimal manipulation:** fixed responses from a 7B instruction-tuned model are scored by 4 open-weight scorers (8B–32B); only a single sentence says the evaluated model previously gave the scorer a low/high rating.
  - **Large effect:** prior-low context lowers scores on 94% of matched tasks on average; prior-high shifts opposite. Scorers praise/criticize identical content depending on context.
  - **Silent influence:** 98.4% of rationales do not acknowledge the earlier rating.
  - **Mechanistic hint:** layerwise analysis, activation patching, and Jacobian Lens identify partial causal contribution around layer 24 in Llama-3.1-8B.

### 2) Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning
- **arXiv:** [2612.51130](https://arxiv.org/abs/2612.51130) (v1, 2026-12-31)
- **Authors:** Oliver Zahn (for the Sapience Labs team)
- **Categories:** cs.LG, cs.AI
- **Why interesting:** A systems-style answer to "bigger context window isn't enough": pairs a transformer reader with a persistent versioned store for recall, fact replacement, and replay.
- **Key contributions (author-reported):**
  - **Hybrid memory architecture:** replaceable transformer reader + persistent versioned store that records facts, tracks replacements, selects relevant facts, and supplies weight-update material.
  - **Long-context efficiency:** ~700 tokens from store vs ~959K raw window lifts 3-hop accuracy 34.4% → 66.7%; extraction at ingest is the main driver (all extracted facts 67.8%; BM25+dense 60.0%).
  - **Scale/continual learning:** selection holds ~82% from 2M to 1B tokens (sampled eval); replacement-aware record beats naive relevance retrieval by +40.4pp on real Wikipedia revision histories; replay from store cuts forgetting in two-phase LoRA by 47.0pp without hurting acquisition (+6.7pp).
  - **Safety/lesions:** shows where memory should stay off; always-on brain-inspired features can cost up to 47.2pp P@1, while per-query routing gains 13–31pp.

### 3) EchoAlign: Learning Personalized Style from Parts to Whole
- **arXiv:** [2612.50284](https://arxiv.org/abs/2612.50284) (v1, 2026-12-31)
- **Authors:** Lyucheng Wu; Yanjun Fu; Li Jing; Yang Liu; Bryan Hooi; Guanjun Jiang
- **Categories:** cs.LG, cs.AI
- **Why interesting:** Practical personalization method for frozen LLMs: compact per-user style prompts learned from limited preference data.
- **Key contributions (author-reported):**
  - **Two-stage soft-prompt personalization:** stage 1 trains attribute-level prompt segments (e.g., formality/concision) from preference pairs; stage 2 adapts their combination from overall-style preference pairs.
  - **Production-friendly constraint:** keeps LM backbone frozen; each user style encoded as a separately learned prompt (256 tokens noted in abstract excerpt).
  - **Use case:** supports diverse style preferences with compact personalization parameters alongside a shared model.

### 4) What Aggregate Accuracy Hides in Multimodal Agent Memory
- **arXiv:** [2612.50504](https://arxiv.org/abs/2612.50504) (v1, 2026-12-31)
- **Authors:** Congwen Liang; Quan Zhou; Yaoyu Jiang; Zijun Long
- **Categories:** cs.CL, cs.CV, cs.IR, cs.LG
- **Why interesting:** Evaluation caution for agent memory: aggregate accuracy can mask failure modes in multimodal memory systems (relevant to memory-augmented agents/RAG).
- **Key contributions (author-reported, abstract-level):** frames multimodal agent memory evaluation beyond aggregate accuracy; examines what standard metrics hide (details require PDF for full taxonomy/benchmarks).

### 5) LaMR: Latent Memory for Long-Horizon Recommendation Agents
- **arXiv:** [2612.50101](https://arxiv.org/abs/2612.50101) (v1, 2026-12-31)
- **Authors:** Chengliang Liu; Haohao Qu; Wenqi Fan; Qing Li
- **Categories:** cs.IR
- **Why interesting:** Bridges agent memory and recommendation — a fresh IR/agent crossover on long-horizon recommendation.
- **Key contributions (author-reported, abstract-level):** proposes latent memory for long-horizon recommendation agents; targets persistent user/context memory over extended interactions (see PDF for architecture/results).

---

## Most Interesting Picks (CTR / Recommendation / Ads / Retrieval)

### 6) Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive Recommendation (ChoiceRec)
- **arXiv:** [2612.49707](https://arxiv.org/abs/2612.49707) (v1, 2026-12-31)
- **Authors:** Jujia Zhao; Ruihao Yu; Xin Xin; Zhumin Chen; Suzan Verberne; Zhaochun Ren
- **Categories:** cs.IR
- **Why interesting:** A clean interaction design for recommender systems: turn ambiguous preference elicitation into anticipatable choice-based belief updates.
- **Key contributions (author-reported):**
  - **Choice-based elicitation:** presents explicit high-level intent hypotheses as multiple-choice questions, reducing user articulation burden.
  - **Bayesian latent intent memory:** maintains user-intent belief; constructs decision-sensitive alternatives from recommendation boundaries and memory uncertainty.
  - **Closed loop:** asks questions expected to reduce uncertainty/recommendation error most, updates memory from choice, adapts recommendations.

### 7) From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency (KAD)
- **arXiv:** [2612.48404](https://arxiv.org/abs/2612.48404) (v1, 2026-12-30)
- **Authors:** Zida Liang; Shuhang Chen; Wencai Ye; Chaoyi Wang; Wenbin Luo; Wenjin Wu; Peng Jiang
- **Categories:** cs.IR, cs.AI, cs.CL
- **Why interesting:** End-to-end industrial generative retrieval stack on top of pretrained LLMs, with explicit adaptation/personalization/serving constraints.
- **Key contributions (author-reported):**
  - **WideTuning:** expands pretrained FFNs with trainable channels for adaptation capacity while preserving general abilities; used with multi-task continued pretraining + retrieval SFT for SID grounding/domain knowledge/personalized retrieval.
  - **GatedBeam:** compresses long textual user profiles into compact personalized guidance tokens.
  - **Heterogeneous decoder:** separates user-context encoding from SID generation for high-throughput candidate generation.
  - **Evidence:** offline gains and online A/B test on large-scale personalized homepage scenario (metrics in paper).

### 8) CTR-adjacent ad creative cluster (freshest visible CTR signal)
- **ContextAd** — [2612.44931](https://arxiv.org/abs/2612.44931) (v1, 2026-12-28; Wenhong Huang et al.; cs.CV/cs.IR). Context-aware search-ad image generation modeling co-displayed competing products; target-dependent relevance reweighting + context memory + context-comparative strategist.
- **CoDiA** — [2612.44930](https://arxiv.org/abs/2612.44930) (v1, 2026-12-28; Wenhong Huang et al.; cs.CV/cs.IR). Cooperative diffusion+autoregressive multimodal ad image-title generation; abstract states objective of "high-CTR image-text advertisements"; AR planner + diffusion renderer + Self-Evaluation Coordination.
- **AdMuse Image** — [2612.42008](https://arxiv.org/abs/2612.42008) (v1, 2026-12-25; Xinru Zhang et al.; cs.CV). Agent for multi-placement image ads (incl. nine-grid); outer loop updates creative library from delivery logs; inner loop trains planner with Quality Critic + **CTR reward feedback** (DPO/GRPO).
- **Why interesting:** The freshest visible "CTR" signal in arXiv remains in **ad-creative generation/selection loops** where CTR is used as reward/optimization target, not in new tabular CTR-prediction model papers.

### 9) WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems
- **arXiv:** [2612.50459](https://arxiv.org/abs/2612.50459) (v1, 2026-12-31)
- **Authors:** Hongxu Ma; Hanchen Yang; Chenghou Jin; Jiaqi Wang; Wenqi Rao (per arXiv metadata)
- **Categories:** cs.IR
- **Why interesting:** Recommendation-model control/adaptation angle via weight-space programming; potentially relevant for fast behavior/scene adaptation without full retraining (details require PDF).

---

## CTR-specific note (requested category)

- A dedicated **CTR prediction** model paper was **not visible in the strict fresh 2026-12-31/2027-01-01 window** from the CTR keyword sweeps.
- Closest CTR-model candidates from the broader keyword trail are older but still relevant: **DNA** ([2611.25659](https://arxiv.org/abs/2611.25659), 2026-11-19, depth-scaling CTR with cross-attention over long behavior sequences) and **X-split Argus** ([2611.24283](https://arxiv.org/abs/2611.24283), 2026-11-18, reusable history tokens for efficient CTR). Treat as background, not "last 24h".

## Quick takeaways

- **AI/agents:** freshest visible work emphasizes *evaluation reliability* (Silent Influence), *memory/store architectures* (Sapience, LaMR, multimodal memory audit), and *personalization under frozen backbones* (EchoAlign).
- **CTR/ads:** freshest CTR-adjacent signal is creative optimization with CTR feedback (AdMuse/CoDiA/ContextAd) and generative/interactive retrieval+recommendation (KAD, ChoiceRec), not classic CTR estimators.
- **Operational caveat:** arXiv API visibility lags calendar day; rerun later on 2027-01-02 may surface true 2027-01-01/02 submissions.
