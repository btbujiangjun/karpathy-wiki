---
title: "ArXiv Paper Check — AI & CTR (2027-01-01)"
type: synthesis
created: 2027-01-01
updated: 2027-01-01
sources: []
tags: [arxiv, daily-check, ai, ctr, recommendation, advertising, agents, games, robotics, ir, daily-digest]
---

# ArXiv Paper Check — AI & CTR (2027-01-01)

## Scope / Method

- **Query time (UTC):** 2027-01-01T02:20:22Z (environment date: 2027-01-01).
- **Requested window:** "last 24 hours" in AI and CTR categories.
- **Sources checked (arXiv API / listings):** `cat:cs.AI` (recent/API), `cat:cs.LG` (recent/API), `cat:cs.IR` recent, CTR/ads keyword queries (`all:"click-through rate" OR all:CTR AND cat:cs.IR`, `all:"click through rate prediction"`), and targeted ID lookups for selected abs pages.
- **Limits / honesty:** `websearch` was unavailable in this run. arXiv submission/indexing visibility has lag; the freshest API-visible AI/IR submissions at query time were **2026-12-31** (`2612.49707`, IR) and **2026-12-30** (multiple cs.AI/cs.LG/cs.CL/cs.RO). No 2027-01-01-dated submissions were visible. Dedicated "CTR prediction" keyword results skew older (freshest relevant CTR-prediction-model hit in that keyword sweep was 2026-10-20 `2610.28798`; newer CTR-adjacent ad-creative/auction work appears under IR/CV/ads queries). Metrics and claims below are **author-reported from arXiv abstracts/metadata**; no PDF deep read, no independent reproduction. Affiliations not consistently exposed by the API; not inferred.

## Freshness Snapshot

| Lane | Freshest visible at query time | Notes |
|---|---|---|
| cs.AI (API) | 2026-12-30 `2612.49157v1` | AnthroVLA (also cs.RO/cs.CV) |
| cs.IR (recent/API) | 2026-12-31 `2612.49707v1` | ChoiceRec (interactive recommendation) |
| cs.LG (API) | 2026-12-30 `2612.49156v1` | motor decoding (q-bio.NC/cs.LG) |
| CTR keyword (IR) | 2026-12-28 `2612.44931v1` | search ad image generation (CTR-adjacent creative) |
| "click through rate prediction" keyword | 2026-10-20 `2610.28798v1` | no fresh dedicated CTR-prediction model in visible 24h window |

**Bottom line:** Strict visible-24h yield for "AI + CTR" is thin and skewed to 2026-12-30/31 items; the most interesting fresh AI items are agent/robotics/game/LLM-behavior papers, while fresh CTR-adjacent items are ad-creative/retrieval papers rather than new CTR-architecture models.

---

## Most Interesting Picks (AI)

### 1) AnthroVLA: Towards Human-Like Whole-Body Intelligence
- **arXiv:** [2612.49157](https://arxiv.org/abs/2612.49157) (v1, 2026-12-30)
- **Authors:** Xuchuan Chen; Zekun Qi; Yintianrun Zhang; Ruixi Yu; Dairu Liu; Luyang Niu; Yuxuan Wan; Weiheng Liu; Zekai Li; Chenghuai Lin; Yingsheng Zhang; Zhuo Cao; He Wang; Li Yi
- **Categories:** cs.RO, cs.AI, cs.CV
- **Why interesting:** Targets "whole-body intelligence" for humanoid loco-manipulation, separating high-level wrist/ankle intent from a whole-body tracker trained at scale.
- **Key contributions (author-reported):**
  - **System 1 / System 0 split:** S1 predicts only wrist+ankle poses (task contact constraints) pretrained on ~50,000 hours of egocentric human video; S0 is a whole-body tracker trained on >4,000 hours of human motion to produce human-like full-body motion.
  - **A-RTC (anchored real-time chunking):** executes each predicted action chunk in the frame it was predicted in and transitions without pausing, addressing moving-body-frame drift during locomotion.
  - **Localization insight:** claims training/deployment localization must be consistent (not necessarily globally accurate), so leg odometry suffices.
  - **Real-robot results:** on Unitree G1, 4 loco-manipulation tasks (200 robot + 1,000 human demos each) with mean success 82.5%; chains all four in one episode; smoother than human teleoperation; A-RTC reduces inter-chunk jumps ~10x vs common execution schemes in simulation.

### 2) Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench
- **arXiv:** [2612.49047](https://arxiv.org/abs/2612.49047) (v1, 2026-12-30)
- **Authors:** Chuyu Ma; Shangzhe Ning; Weiyu Ma; Zikang Li; Xinyu Cui; Jian Zhao
- **Categories:** cs.AI
- **Why interesting:** A "return to rules" counterpoint to black-box RL/game agents: LLMs synthesize auditable rule policies that are frozen for zero-LLM-call real-time play.
- **Key contributions (author-reported):**
  - **Offline code-space optimization:** coding agent writes/tests/evolves standalone rule policy via local practice + log inspection; deploys frozen code (no online LLM).
  - **AI-Esport Bench:** direct relative competition across 7 games / 4 genres / 124,568 matches, designed to avoid static-benchmark saturation.
  - **Results:** GPT-6.3 Astra ranked first in all 7 games entered; development-stage wins against Hokoff DRL agents; a 353-line Honor of Kings policy executed 600 official matches at zero online API cost.
  - **Audit findings:** joint code+action-log audits expose silent defects (e.g., 80,640 empty-board finishes) and four failure modes (semantic grounding, priority ordering, cross-rule coupling, evidence-driven iteration). Replay calibration against shared reference table reverses 12/64 cross-cohort comparisons.

### 3) Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation
- **arXiv:** [2612.49083](https://arxiv.org/abs/2612.49083) (v1, 2026-12-30)
- **Authors:** Anikait Singh; Chelsea Finn; Aviral Kumar; Rémi Munos
- **Categories:** cs.LG, cs.AI, cs.CL, cs.MA
- **Why interesting:** Addresses open-ended agent adaptation where no task verifier exists by learning to *discover* rubrics at deployment.
- **Key contributions (author-reported):**
  - **Reward discovery framing:** infer a natural-language rubric as a reward function from small deployment-time interaction.
  - **Generator+judge loop:** rubric generator proposes task-specific criteria; LLM judge scores trajectories and gives criterion-level feedback; both optimized with RL over branched rollouts to recover oracle reward orderings on held-out trajectories.
  - **Deployment use:** inferred reward can rank candidate responses or provide signal for lightweight RL policy optimization.
  - **Evaluation:** user simulation in Human-LM and data curation for unseen-task LM fine-tuning under fixed budget; outperforms ICL, evolutionary search, and rubric-based fine-tuning baselines (per abstract).

### 4) Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions
- **arXiv:** [2612.49042](https://arxiv.org/abs/2612.49042) (v1, 2026-12-30)
- **Authors:** Zihan Chen; Di Zhu; Zixuan Li; Lei Nico Zheng
- **Categories:** cs.CL, cs.AI, cs.HC, cs.SE
- **Why interesting:** Empirical check on a common agent UX pattern (recommended multiple-choice clarifications) with implications for agent evaluation and simulator validity.
- **Key contributions (author-reported):**
  - **Real-user evidence:** 21,289 clarifying questions from >3,000 people in SWE-chat/Agent Arena logs. Developers pick agent's first option 59% / other 31% / open 10%; general users 33%/46%/21%.
  - **Simulator gap:** Claude user-simulators leave the menu <=4% vs humans 17% (devs) / 34% (general); most simulator "assistant bias" is failure to walk away. On-menu choice rates of Claude Opus 5.6 can match humans.
  - **Practical guidance:** decide menu-vs-freeform first (often once for multi-question batches); report no-model baselines (first-option rule, fixed answer rates); probability mode can rank interruption value.

### 5) Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs
- **arXiv:** [2612.49102](https://arxiv.org/abs/2612.49102) (v1, 2026-12-30)
- **Authors:** Weibo Li; Xiyang Hu
- **Categories:** cs.AI, cs.CL, cs.MA
- **Why interesting:** A careful negative/diagnostic result for latent-communication claims: "private" sparse features may not be agent-specific.
- **Key contributions (author-reported):**
  - **Setup:** 3 same-model agents on GSM8K/MATH; compare final-layer last-token states after own-history / one-shared / all-three-answers contexts.
  - **Alignment finding:** shared/all answers substantially reduce state dispersion and variance outside shared linear subspace; one shared answer of similar length aligns even more; alignment can occur even when final answers already agree.
  - **Caution on interpretability labels:** sparse-dictionary features labeled "private" do not consistently track shifts, depend on init/threshold, and affect agents nearly equally; synthetic control shows absolute-threshold mislabeling. Conclusion: private label alone is not evidence of agent-specific information.

---

## Most Interesting Picks (CTR / Recommendation / Ads)

### 6) From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency (KAD)
- **arXiv:** [2612.48404](https://arxiv.org/abs/2612.48404) (v1, 2026-12-30)
- **Authors:** Zida Liang; Shuhang Chen; Wencai Ye; Chaoyi Wang; Wenbin Luo; Wenjin Wu; Peng Jiang
- **Categories:** cs.IR, cs.AI, cs.CL
- **Why interesting:** End-to-end industrial generative retrieval stack on top of pretrained LLMs, with explicit adaptation/personalization/serving constraints.
- **Key contributions (author-reported):**
  - **WideTuning:** expands pretrained FFNs with trainable channels for extra adaptation capacity while preserving general abilities; combined with multi-task continued pretraining + retrieval SFT for SID grounding/domain knowledge/personalized retrieval.
  - **GatedBeam:** compresses long textual user profiles into compact personalized guidance tokens (reduces context burden).
  - **Heterogeneous decoder:** separates user-context encoding from SID generation for high-throughput candidate generation.
  - **Evidence:** offline gains and online A/B test on large-scale personalized homepage scenario (metrics not in abstract text extracted here; see paper).

### 7) Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive Recommendation (ChoiceRec)
- **arXiv:** [2612.49707](https://arxiv.org/abs/2612.49707) (v1, 2026-12-31)
- **Authors:** Jujia Zhao; Ruihao Yu; Xin Xin; Zhumin Chen; Suzan Verberne; Zhaochun Ren
- **Categories:** cs.IR
- **Why interesting:** Reframes interactive recommendation clarification as constrained choice elicitation, making belief updates anticipatable.
- **Key contributions (author-reported):**
  - **Choice-based intent elicitation:** presents explicit high-level intent hypotheses as multiple-choice questions (recognition over recall/articulation).
  - **Bayesian latent intent memory:** maintains user-intent belief; builds decision-sensitive alternatives from recommendation boundaries and memory uncertainty.
  - **Closed-loop policy:** selects questions expected to most reduce uncertainty/recommendation error, updates memory from choice, adapts recommendations.

### 8) CTR-adjacent ad creative: ContextAd + CoDiA + AdMuse Image (freshest visible CTR/ads cluster)
- **arXiv:** [2612.44931](https://arxiv.org/abs/2612.44931) ContextAd (2026-12-28, Wenhong Huang et al.; cs.CV/cs.IR) — models product context for search advertising image generation.
- **arXiv:** [2612.44930](https://arxiv.org/abs/2612.44930) CoDiA (2026-12-28, Wenhong Huang et al.; cs.CV/cs.IR) — cooperative diffusion+autoregressive multimodal ad image-title generation; abstract states "high-CTR image-text advertisements" objective and shared semantic planning + diffusion rendering.
- **arXiv:** [2612.42008](https://arxiv.org/abs/2612.42008) AdMuse Image (2026-12-25, Xinru Zhang et al.; cs.CV) — agent for multi-placement image ads (incl. nine-grid); dual-loop optimization uses delivery-log updates and planner training with Quality Critic + **CTR reward feedback**.
- **Why interesting:** The freshest visible "CTR" signal in arXiv is currently coming through **ad creative generation/selection loops** (CTR as reward/optimization target) rather than classic tabular CTR prediction architectures.
- **Caution:** CTR gains/online metrics are not fully captured in abstracts; treat as author-reported and verify in PDFs.

---

## CTR / "CTR prediction" Category Check (explicit)

- **No arXiv subject category named "CTR".** CTR-related work appears mainly in `cs.IR`, `cs.LG`, `stat.AP`, `cs.GT`, and ad/rec cross-lists.
- **Fresh dedicated CTR-prediction-model hit (keyword sweep):** none in visible 2026-12-30~2027-01-01 window. Freshest keyword-sweep examples were older (e.g., 2026-10-20 `2610.28798` "Explicit Feedback Contract for Iterative ML-Agent Harnesses"; 2026-09-29 `2609.37905` "Beyond Interaction Capacity..." recursive models for CTR prediction; 2026-08-25 `2608.24091` native multimodal representation learning for CTR in e-commerce). These are outside the requested 24h window.
- **Closest fresh CTR-adjacent work:** ad image/title generation optimized with CTR reward/objective (2612.42008 / 2612.44930 / 2612.44931) and earlier auction/CTR-evaluation items (e.g., 2612.05056 "Beyond Pointwise Calibration" already in wiki).

## Quick Notes / Gaps

- This run used arXiv API/listings only (no websearch, no PDF full-text extraction). 
- No new `raw/` sources were ingested; this is a synthesis/report page.
- If you want, next pass can: (1) fetch PDF front pages to verify affiliations for the 8 picks, (2) pull the 2026-12-30 cs.AI list deeper for additional LLM-systems papers, (3) run a narrower CTR-prediction sweep over cs.IR+cs.LG with date filter once arXiv indexes 2026-12-31/2027-01-01 submissions.
