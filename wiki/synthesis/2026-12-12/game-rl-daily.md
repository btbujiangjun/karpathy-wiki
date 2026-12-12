---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-12)"
type: synthesis
created: 2026-12-12
updated: 2026-12-12
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, marl, self-play, population-based-training, foundation-models, world-models, pcg, procedural-content-generation, benchmarks, game-benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, offline-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-12)

- **Date**: 2026-12-12
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM game agents, NPC intelligence, bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models, model-based RL, offline RL).
- **Paper count**: **11 entries** — **8 new to this wiki** (first detailed coverage here) and **3 cross-listed** (marked ↺) from sibling digests published 2026-12-12. Cross-listed entries are the freshest primary coverage of a requested topic; each links to its earlier report and is not counted as new.
- **Window / method**: arXiv Export API sweep run 2026-12-12T03:00Z: verified category totals by `submittedDate` — **Dec 9 `cs.AI`=242 / `cs.LG`=220 / `cs.MA`=14 / `cs.GT`=10; Dec 10 `cs.AI`=219 / `cs.LG`=177 / `cs.MA`=7 / `cs.GT`=6; Dec 11 = 0 in all four; Dec 12 = 0** (sanity `cs.AI` Dec 4 = 229). Two load-bearing visibility facts: (i) the Dec 10 batch is now fully visible (`cs.AI` 27 → 219 and `cs.LG` 23 → 177 since yesterday's 03:07Z run, so Dec 10 papers submitted after ~05:00Z appear here for the first time), and (ii) Dec 11 submissions are not yet announced (0 visible; consistent with sibling [[synthesis/2026-12-12/arxiv-paper-check]] finding `/list/new` still showing the Fri Dec 11 announcement and `/abs` probes past `2612.17347` returning 404). Full Dec 10 `cs.AI`/`cs.LG`/`cs.MA`/`cs.GT` scans plus ~35 topic lanes (game+RL, game agent, self-play+game, Minecraft, Atari, StarCraft, NetHack, Dota, poker/chess+RL, PCG, level generation, game benchmark, world-model+game, MARL+game, NPC+LLM, Hanabi, Dota, Slay the Spire, Pokémon, robot soccer, ARC-AGI-3, foosball, population-based training, interactive world, open-ended), window 2026-11-28 → 2026-12-12 → **499 unique candidates**, deduplicated by arXiv base ID against the whole wiki (**11,957 IDs** at analysis time). Effective windows: the newly-visible remainder of Dec 10, plus five flagged **catch-up** entries submitted 2026-11-30 → 2026-12-05 that surface in today's lanes and were in no earlier digest (AcePlayer, No Silver Bullets, ABot-World-0.5, Swerve, Reflex, TeleServe — six, each dated in its entry). Affiliations for new entries come from the arXiv HTML header/footnotes checked this session, with "not stated" where absent (No Silver Bullets; ABot-World-0.5). **Abstracts below are condensed** from arXiv metadata, not verbatim; **key innovations are my summary**. All numbers are **author-reported**, not independently reproduced. Temporary API/HTML cache was kept only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/game-rl-2026-12-12/` and removed after use; no `raw/` changes.
- **Language**: English, matching the source papers.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game AI Bot ↺ | RSIGames-Play | Receipt-grounded cross-episode rule learning for real-time games: 17-rule controller wins 28/30 sealed-seed CAIRNFALL games; GTA VI showcase unranked |
| 2 | Game AI Bot | No Silver Bullets (ARC-AGI-2 & 3) | Top-ranked ARC systems from many complementary choices, no single trick: ARC-AGI-3 at 75.56 via file-persistent test-time learning + offline RL on recorded trajectories |
| 3 | Game Foundation Models | DONK | Multiplayer world model with explicit shared entity state: one-step real-time generation on 4-player Rocket League, transfers to Counter-Strike 2 |
| 4 | Game Foundation Models | AcePlayer | Generalist 3D game player (2B backbone + AceTrack spatial encoder): 57.2% MCU, 31.53% on three unseen games incl. Black Myth: Wukong and Rust |
| 5 | Game Foundation Models | ABot-World-0.5 | Iris-5B/Halo-30B physical-reliability scaling: 150K→1.2M samples more than doubles reliability; Halo streams 720p/24 FPS with audio |
| 6 | Game Foundation Models | Swerve | Training-free in-flight action response for interactive video world models: 2.61×/1.87× earlier response at near-regeneration fidelity |
| 7 | Game Benchmarks ↺ | RSIGames-PlayBench | Mario Learner-as-Coach data release whose own decomposition attributes +3.08 of the +3.94 headline gain to executor swap, only +0.86 to learned rules |
| 8 | Game Benchmarks ↺ | Concordia Island | Google DeepMind sandbox of hundreds of generative agents living in one town, with a synthetic-psychology evaluation suite (not a video game) |
| 9 | Industry Game AI | Reflex | Real-time serving for interactive world models on 32×H800: time-to-first-chunk −44.0%, stall ratio −66.3%, time-to-action −65.3% (author-reported "up to") |
| 10 | Industry Game AI | TeleServe (TeleAI) | Action-aware streaming serving for interactive world models: 1.07–1.57× throughput and 1.20–1.40× lower p95 action-to-frame latency vs best baseline per workload |
| 11 | Related techniques | CaIR (AAAI 2027) | Context-aware intrinsic reward from rollout clustering encourages diverse LLM RL exploration: Codeforces Pass@16 +15.0% (no game environment) |

---

## 1. Game RL

**Honest thin — no new entry this window.** The full Dec 10 scans (`cs.AI`=219, `cs.LG`=177, `cs.MA`=7, `cs.GT`=6) contain no new Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack training paper, and every Dec-window hit in the classic-game lanes is already covered in earlier digests (Atari: Pot of Gold, Claws; NetHack+: `2612.06161`; Liar's Poker self-play: `2612.09196`; chess tandem training: `2612.06546`; Pokémon VGC/search; Hanabi ad-hoc teamwork; Slay the Spire 2 SpireNet). The freshest RL-flavoured game work today is cross-episode rule learning in RSIGames-Play (§2.1 ↺), offline RL on recorded agent trajectories inside the ARC-AGI systems paper (§2.2), and intrinsic-reward exploration for LLM RL (§7.1) — none is a new classic-game RL training result, and none is counted here as one.

---

## 2. Game AI Bot

### 2.1 RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries ↺
- **Authors:** Lin Wang, YiJun Jiang, JunYe Chen, Yan Mo, YeYu Su, Shuaiqi Cheng, Zhidian Yuan, ChiHeng Xu
- **Affiliation:** Coolnext; Stevens Institute of Technology; Peking University; The Hong Kong University of Science and Technology (Guangzhou); Tsinghua University — per sibling report, arXiv HTML header
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-12/arxiv-daily]] §5.1; not counted as new.
- **Links:** [arXiv:2612.17004](https://arxiv.org/abs/2612.17004) · [PDF](https://arxiv.org/pdf/2612.17004)

**Abstract (condensed).** An LLM game agent can err two ways: choosing a bad action, or *believing an action happened when the game did something else* — and cross-episode learning compounds the second, since rules distilled from misattributed outcomes poison every later episode. **RSIGames-Play** connects games through two-function adapters and grounds every action claim in a **receipt from the game**: session/revision/expiry-stamped snapshots, intent re-checked at the execution boundary, persisted before dispatch, released only on a matching terminal receipt, ambiguous outcomes kept as unknown. Its learning interface accepts a rule proposal only with completed receipts plus a pre-declared two-arm comparison, returning supported/refuted/unknown. At a pinned commit in the real-time boss game **CAIRNFALL**, a learner starting from empty knowledge wrote a **17-rule controller winning 28/30 sealed-seed games** (Wilson 95% interval [0.79, 0.98]; all three SHA-256 commitments match; a 62-episode archive of 1,050 native steps replays exactly). A receipt-derived lava-death rule predicts deaths on 53 unseen seeds with no false positives, but its first paired test stays at ceiling because the adapter already surfaces the same information. After the pinned commit, GPT-6.2 Sol played **15.16 hours of GTA VI story mode** through the same contract without human intervention, reported by the authors as an unranked showcase (session/version caveats apply — treat as author-reported, not a benchmark result). Every claim is graded by reproducibility level.

**Key innovations.**
- Receipt-grounded execution contract separating *action-choice* errors from *action-attribution* errors — the failure mode that cross-episode rule learning amplifies.
- Evidence-gated learning interface (completed receipts + pre-declared two-arm test → supported/refuted/unknown) instead of free-form rule accretion.
- Pinned-commit reproducibility grading (hashes → exact replay → live re-execution) for real-time game-agent claims.

### 2.2 No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents
- **Authors:** Yi-Chia Chen, Simon Frieder
- **Affiliation:** Not stated in the arXiv HTML checked this session (no institution line; contact emails `@fieldsmodel.org` and a `fieldsmodelorg/ARC-Forge` repository as printed — no institution inferred)
- **Venue:** Not stated (72 pages, 13 figures, per arXiv comment)
- **Links:** [arXiv:2612.07885](https://arxiv.org/abs/2612.07885) · [PDF](https://arxiv.org/pdf/2612.07885)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-04; surfaced in today's ARC-AGI-3/game-RL lanes and in no earlier digest.* A coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM the authors name as Qwen3.8-Flash-Next and run without internet on limited hardware/time. For ARC-AGI-3, test-time learning happens only through context and the agent's own files: each agent probes a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows — **no weights trained on the test games and no learned exploration policy**. Deployment of the 176B-parameter model alongside concurrent sessions combines expert pruning, three-bit expert quantization and quantization-aware distillation; an adapted SGLang keeps sparse-attention history in host memory and preserves session state across tool calls, a speculative drafter trained on agent trajectories improves decoding throughput, and a server-side recorder preserves exact token sequences and behaviour probabilities to support distillation and **offline RL on trajectories from the deployed runtime**. One selected submission per track uses RL-trained weights (loaded at start-up on ARC-AGI-2, swapped in after six hours on ARC-AGI-3). Highest-scoring submissions: **87.22 on ARC-AGI-2** (four L4 GPUs, twelve hours) and **75.56 on ARC-AGI-3** (one RTX PRO 6000, nine hours) on the public leaderboards (author-reported). The paper's thesis is in its title: top-ranked performance comes from many complementary design, inference and training choices, not any single component.

**Key innovations.**
- ARC-AGI-3 game-agent pattern: rule hypotheses tested in short action batches, confirmed/refuted knowledge persisted in files across context windows — test-time learning with zero weight updates on the test games.
- Exact-trajectory recording (tokens + behaviour probabilities) turning deployed agent runs into distillation/offline-RL data; RL-weight swap-in mid-run on the ARC-AGI-3 track.
- Systems stack (expert pruning + 3-bit quantization + host-memory sparse attention + trajectory-trained speculative drafter) as the enabler of concurrent agent sessions under tight hardware.

---

## 3. Game Foundation Models

### 3.1 DONK: Multiplayer World Models with Generative World State
- **Authors:** Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou
- **Affiliation:** The Chinese University of Hong Kong (Fang, Lu, Qian, Wang); National University of Singapore (Shou) — per arXiv HTML header
- **Venue:** Technical Report (19 pages, 6 figures, 12 tables, per arXiv comment; project/code/weights URLs given there). Mentioned only in passing in sibling [[synthesis/2026-12-12/tech-report-digest]]'s technical-report keyword sweep; first detailed coverage here.
- **Links:** [arXiv:2612.17162](https://arxiv.org/abs/2612.17162) · [PDF](https://arxiv.org/pdf/2612.17162)

**Abstract (condensed).** Multiplayer world models must synthesize consistent views of one shared environment while preserving the consequences of each player's actions; prior approaches either leave physical state implicit in visual features or separate its evolution from video generation through an external state model. **DONK** jointly generates multi-view video and **explicit entity states**: in its shared-state diffusion, each entity is a token in a shared state row, denoised together with the video in one network, coupling physical dynamics to visual synthesis, grounding all views in a common world state, and enabling state readout and editing throughout a rollout. Shared-state distillation (flow-map learning + on-policy distribution matching) produces video and state in **one step**, aligning every view with the generated state. On **four-player Rocket League** the authors claim state-of-the-art performance, with the one-step model running in real time and surpassing every compared method in visual quality, control and cross-view consistency, plus the best one-minute rollouts; edits to the generated state carry over to all four views, and experiments on **Counter-Strike 2** show the same design transfers to a second multiplayer game. (No numeric scores in the abstract; submitted 2026-12-10 — the freshest new game entry in today's sweep.)

**Key innovations.**
- Explicit, editable shared entity state as tokens denoised *with* the video — physical state is generated, not implicit or externally siloed.
- One-step shared-state distillation aimed at real-time multiplayer generation with cross-view consistency over 1-minute rollouts.
- State-edit propagation to all views as a controllability test, and Rocket League → Counter-Strike 2 transfer.

### 3.2 AcePlayer: A Generalist 3D Game Player via Action-Conditioned Embedding Prediction of Scene Dynamics
- **Authors:** Ruoxuan Zhang, Kailing Li, Zheyuan Zhou, Boyang Chu, Yingshan Lei, Zhengguang Wang, Chenghao Yu, Xiaoyu Zhou, Hongxia Xie, Liang Du, Zixun Sun
- **Affiliation:** Tencent; Jilin University; East China Normal University — as printed under the first two authors in the arXiv HTML header (other authors' affiliations not printed there; per-author mapping not extracted)
- **Venue:** Not stated (project page given in HTML header)
- **Links:** [arXiv:2612.11122](https://arxiv.org/abs/2612.11122) · [PDF](https://arxiv.org/pdf/2612.11122)

**Abstract (condensed).** *Catch-up entry: submitted 2026-11-30 (arXiv v1 dateline/HTML header); surfaced in today's game-benchmark lanes and in no earlier digest.* Instruction-conditioned control in 3D games requires continuously adapting actions as viewpoints and target distances change, but existing methods rely largely on behavioural imitation and semantic alignment, leaving action-induced scene dynamics inadequately represented and limiting precise closed-loop control. **AcePlayer** is a lightweight generalist agent pairing a learned spatial encoder with a **2B-parameter language backbone** for instruction-conditioned, closed-loop keyboard-and-mouse control. Its spatial encoder is trained by **AceTrack**, which couples action-conditioned future-feature prediction with joint point-trajectory and depth reconstruction, supervising the shared visual encoder to capture action-induced spatial evolution. The accompanying **AceAction** cross-game dataset comprises **5,979 hours of gameplay and 340.34M actions across 41 games** with verified, temporally aligned hierarchical instructions. Closed-loop results (author-reported): **57.2%** average success on the full MCU benchmark; **38.13%** across three in-domain games (Peacekeeper Elite, Counter-Strike, GTA5); **31.53%** across three unseen games (Black Myth: Wukong, Genshin Impact, Rust). AceTrack reduces cross-frame target-correspondence error from **18.58 to 7.71 pixels** vs V-JEPA 2.1. The authors state they will publicly release AceAction and the AcePlayer model.

**Key innovations.**
- Geometric supervision (future features + point trajectories + depth) as the representation-learning objective for a generalist game player, instead of imitation/semantic alignment alone.
- Cross-game instruction-aligned dataset at 5,979 h / 340.34M actions / 41 games, with unseen-game evaluation (31.53%) as the generalisation test.

### 3.3 ABot-World-0.5: Reliable Physical Intelligence via Scaling
- **Authors:** ABot-World Team
- **Affiliation:** Not stated in the arXiv HTML checked this session (team byline only)
- **Venue:** Technical report (v2 dated 2026-12-04 in HTML header; v1 submitted 2026-12-03)
- **Links:** [arXiv:2612.05986](https://arxiv.org/abs/2612.05986) · [PDF](https://arxiv.org/pdf/2612.05986)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-03 (v2 2026-12-04); surfaced in today's interactive-world lane and in no earlier digest. Scope note: general interactive world models for physical reliability, game-adjacent rather than a game-playing agent.* The paper argues the next frontier for interactive world models is not visual realism but worlds whose physical consequences can be relied upon — an unbroken "Chain of Causation" in which every action alters scene state and shapes what follows. **ABot-World-0.5** pairs **Iris-5B** (action-conditioned video) with **Halo-30B** (native audiovisual generation) to study how physical intelligence scales with interaction data and capacity: scaling from **150K to 1.2M samples more than doubles physical reliability** for both models, lifting previously near-failing dynamics such as gravity into consistent behaviour; at 1.2M samples, data alone brings both models together on local contact, whereas multi-agent reactions and long-term memory plateau at 5B and are unlocked by Halo-30B, which also surpasses Iris-5B's 1.2M score with **37.5% less data**. The stack includes PhysTracer (temporally annotated causal events), EventAlign (local prompts bound to audiovisual latents), physics-guided recursive self-improvement (rollout failures become targeted training data), few-step causal distillation with FantasyDecoder streaming Halo at **720p and 24 FPS** with synchronized audio, and FantasyEvo refining offline prompt harnesses for single-pass live steering. (No absolute reliability scores in the abstract.)

**Key innovations.**
- Scaling-law framing for *physical reliability* (not visual quality): data scale fixes local contact/gravity by 1.2M samples; capacity (30B) is what unlocks multi-agent reactions and long-term memory.
- Failure-driven recursive self-improvement loop and 720p/24 FPS streaming with synchronized audio for live interaction.

### 3.4 Swerve, Don't Wait: In-Flight Action Response for Interactive World Models
- **Authors:** Moxu Duan, Mengfei Gu, Jingwen Fu, Yuwang Wang
- **Affiliation:** Beijing Jiaotong University (Duan, Gu); Zhongguancun Academy (Fu); Tsinghua University (Wang) — per arXiv HTML header
- **Venue:** Not stated (project page, per arXiv comment)
- **Links:** [arXiv:2611.40351](https://arxiv.org/abs/2611.40351) · [PDF](https://arxiv.org/pdf/2611.40351)

**Abstract (condensed).** *Catch-up entry: submitted 2026-11-30; surfaced in today's interactive-world lane and in no earlier digest. Scope note: general interactive video world models (incl. game-world backbones minWM/HY-WorldPlay), not a game-playing agent.* Interactive video world models generate video chunk by chunk, so actions arriving mid-generation wait until the next chunk. The authors identify **denoising inertia** as the root cause in few-step samplers: the first denoising step largely dictates the action trajectory (persistence), while later steps read little of the action (resistance) and mostly add shared refinement. **Swerve** is a training-free, plug-and-play denoising-state editor: it rewrites the first step under the new action, partially retains the reusable refinement from completed steps, and reallocates the remaining steps within the original compute budget; a frame mask enables precise sub-chunk control for short key presses and rapid action sequences within one chunk. Reported results: response **2.61× earlier** than the default waiting strategy on minWM and **1.87× earlier** on HY-WorldPlay, at near-perfect fidelity to full regeneration (LPIPS **0.040** and **0.025**) with **−0.03%** VBench score; orthogonal to existing training-free accelerators, boosting HY-WorldPlay's response speedup from 1.87× to **2.70×**.

**Key innovations.**
- Diagnosis-first fix: denoising inertia (first-step persistence + later-step action resistance) dictates *where* an in-flight action can be injected.
- Budget-preserving, training-free mid-chunk action injection with sub-chunk frame masking — directly relevant to real-time playable world models.

---

## 4. Procedural Content Generation

**Honest thin — no new entry this window.** The exact-phrase lane `all:"procedural content generation"` submitted 2026-11-28 → 2026-12-12 returned **0** hits (same as yesterday), and the `level generation + game/agent` lanes returned only already-in-wiki or tangential items (e.g. PartKey `2612.13905` part-level 3D generation; DuetCrafter `2612.06105` mesh generation; the Dec 10 `3D Coding` survey `2612.17181` mentions games only as one application area among engineering/BIM/robotics/driving — excluded as tangential, see Coverage notes). No RL-for-level-generation or LLM-for-game-content paper was both fresh/window-visible and new to the wiki.

---

## 5. Game Benchmarks

### 5.1 RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries ↺
- **Authors:** Lin Wang, YiJun Jiang, JunYe Chen, Yan Mo, YeYu Su, Shuaiqi Cheng, Zhidian Yuan, ChiHeng Xu
- **Affiliation:** Coolnext; Stevens Institute of Technology; Peking University; The Hong Kong University of Science and Technology (Guangzhou); Tsinghua University — per sibling report, arXiv HTML header (same team as §2.1)
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-12/arxiv-daily]] §5.2; not counted as new.
- **Links:** [arXiv:2612.17023](https://arxiv.org/abs/2612.17023) · [PDF](https://arxiv.org/pdf/2612.17023)

**Abstract (condensed).** An open data release for real-time game agents built around a **Learner-as-Coach** protocol on three Super Mario Bros. stages: nine learner models play a baseline, coach a shared executor by revising rules, and freeze those rules for an executor retest at the same starts. The authors recompute all **324 episode scores** exactly, verify a 120-episode historical batch and a 531-attempt short-task archive, and match three SHA-256 commitments. Frozen retests beat the baseline at 63/81 matched starts and the mean harmonic score rises **9.88 → 13.81 (+39.8%)** — but with learners as the unit the 95% interval is **[0.68, 7.12]** (sign-flip p = 0.0625), and an exact decomposition plus a post-hoc executor-only control attribute **+3.08 of the +3.94 gain to the executor swap and only +0.86 to the rules** (95% CI [−2.11, 4.29]). Three rule packs credibly beat no rules and one credibly hurts; frozen scores are unrelated to each learner's own play (r = −0.01), so the authors recommend ranking by frozen score rather than by gain. On short tasks a reflective harness ties independent retries at an equal three-attempt budget (77/100 passes each). The release includes a data card, a model-free verification path, and a checklist of controls needed for a causal self-learning claim. (The executor-vs-rules decomposition is the paper's own finding — the +39.8% headline should not be quoted without it.)

**Key innovations.**
- Versioned, receipt-traceable eval data with exact score recomputation — every number traceable to an episode, a version and a role.
- Learner-as-Coach protocol separating *rule quality* from *executor quality*, with the decomposition showing most of the apparent self-learning gain is executor swap.
- Recommendation to rank by frozen retest score, not by gain over own play (r = −0.01 between the two).

### 5.2 Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents ↺
- **Authors:** Logan Cross, Stephanie C. Y. Chan, Davide Paglieri, Brian Eoff, Krishna Somandepalli, Adam Bales, Matija Franklin, William A Cunningham, Sasha Vezhnevets, Joel Z. Leibo
- **Affiliation:** Google DeepMind (Univ. of Toronto also listed for William A. Cunningham) — per sibling report, arXiv HTML header
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-12/arxiv-daily]] §5.3; not counted as new. **Scope note:** open-ended generative-agent sandbox for synthetic psychology, not a video-game benchmark.
- **Links:** [arXiv:2612.16981](https://arxiv.org/abs/2612.16981) · [PDF](https://arxiv.org/pdf/2612.16981)

**Abstract (condensed).** Generative agents can simulate human behaviour on lab experiments and surveys, but can they sustain coherent lives across an entire simulated town? **Concordia Island** is a scalable, open-ended sandbox in which **hundreds of agents autonomously live, work, socialize, and adapt to significant life events**. Its evaluation suite for synthetic psychology combines validated psychometric instruments (emotion, personality, life satisfaction) with open-ended reflections on meaning and identity, organised as: (1) longitudinal tracking of baselines and responses to exogenous shocks such as job displacement, (2) psychometric reliability and validity, and (3) automated qualitative analysis (framework-driven auditing + inductive thematic coding) over the large simulation artifacts produced. Across a comparison of agent decision-logics × base LLMs, some combinations produce self-reports with partial similarity to human emotional structure, context-appropriate responses to life events, and meaningful individual differences — alongside systematic failure modes such as unrealistic attractor basins in long-run simulations.

**Key innovations.**
- Town-scale (hundreds of agents) open-ended sandbox used as an evaluation instrument, with longitudinal shock-response tracking rather than one-shot task scores.
- Three-part evaluation (longitudinal / psychometric / qualitative-audit) for generative-agent simulations, with named long-run failure modes.

---

## 6. Industry Game AI

### 6.1 Reflex: Serving Interactive World Models in Real Time
- **Authors:** Xiaoxiao Jiang, Hanfeng Lu, Wei Wang
- **Affiliation:** Hong Kong University of Science and Technology (per arXiv HTML header)
- **Venue:** Not stated (preprint, per HTML footnote)
- **Links:** [arXiv:2612.05223](https://arxiv.org/abs/2612.05223) · [PDF](https://arxiv.org/pdf/2612.05223)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-03; surfaced in today's interactive-world lane and in no earlier digest. Scope note: serving infrastructure for interactive (incl. game-style) world models — no major-studio deployment is claimed.* Interactive world models generate continuous video conditioned on live user controls, requiring fast session startup, stall-free playback and low action-to-display latency; serving them couples elastic worker activation with the risk that buffered-but-unplayed frames are invalidated when controls change. **Reflex** couples elastic runtime execution with real-time session/chunk scheduling: new workers are provisioned via parallel peer-GPU RDMA weight transfers and a local all-gather; stage-boundary pause and in-place KV rollback handle control changes; low-overhead GPU borrowing uses a three-step sequence-parallel transition (expand KV-independent compute immediately, prepare the expanded KV layout in the background, write back only incremental updates on scale-down). The scheduler routes arriving sessions between active and starting workers to minimise first-chunk completion time and schedules stage-level borrowing across a rolling lookahead window. Evaluated on a **32-GPU H800 cluster with LingBot-World 2.0 (14B)**: time to first chunk reduced by **up to 44.0%**, playback stall ratio by **up to 66.3%**, time to action by **up to 65.3%**, and continuity index improved by **up to 30.5%** over state-of-the-art baselines (author-reported "up to" figures).

**Key innovations.**
- Elastic serving designed around control-change invalidation: KV rollback + background KV-layout preparation instead of treating buffered frames as disposable.
- GPU borrowing as a first-class scheduling primitive for action-responsive interactive generation.

### 6.2 TeleServe: Serving Interactive Action-Conditioned World Models for Fast Visual Responses
- **Authors:** Wenbin Li, Hao Du, Yuankai Fan, Zuoxin Li, Jiawei Shao, Xuelong Li
- **Affiliation:** Institute of Artificial Intelligence, China Telecom (TeleAI) — per arXiv HTML header (Li Wenbin: work done during an internship at TeleAI; Xuelong Li: corresponding author)
- **Venue:** Not stated (14 pages, 10 figures, per arXiv comment)
- **Links:** [arXiv:2612.08979](https://arxiv.org/abs/2612.08979) · [PDF](https://arxiv.org/pdf/2612.08979)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-05; surfaced in today's interactive-world lane and in no earlier digest. Scope note: streaming serving systems paper (TeleAI) for interactive world models — deployment infrastructure, not a game-playing agent or studio gameplay AI.* Autoregressive diffusion transformers generate successive video chunks conditioned on user actions while maintaining persistent temporal state, so serving must sustain continuous playback *and* respond quickly to newly arrived actions. The authors name the mismatch **action-blind serving**: existing streaming systems optimise playback deadlines over timely visual responses. **TeleServe** targets the throughput/action-responsiveness Pareto frontier by bounding each session's playout lookahead with a slack budget (preventing stale-buffer buildup), decoupling denoising from cache writing (keeping state maintenance off the current response's critical path), and combining cost-aware placement with step-boundary reselection to serve urgent actions promptly; within denoising, BubbleBatch overlaps a compute pipeline and a preparation pipeline to hide per-job setup behind active DiT steps while batching compatible cache-writing work across sessions. Versus the best of SlackServe/TurboServe/FIFO **per workload**, TeleServe raises per-session throughput by **1.07–1.57×** and cuts p95 visible action-to-frame latency by **1.20–1.40×** on five workloads and **44.3×** on the longest trace (author-reported).

**Key innovations.**
- Action responsiveness as an explicit serving objective (slack-budgeted lookahead + decoupled cache writing), complementing Reflex's elastic-execution angle (§6.1).
- BubbleBatch compute/preparation pipelining to hide per-job setup in interactive DiT serving.

**Industry note (honest).** No major-studio (Tencent/NetEase/EA/Ubisoft-style) deployed-gameplay-AI paper was both fresh and new to the wiki in the Dec 10 window. Closest industry-adjacent affiliations today: TeleAI on TeleServe (§6.2), Tencent in AcePlayer's HTML affiliation header (§3.2), and Google DeepMind on Concordia Island (§5.2 ↺). Reflex (§6.1) is university systems work evaluated on LingBot-World; neither serving paper reports player-facing deployment numbers.

---

## 7. Related Techniques

### 7.1 Context-Aware Intrinsic Reward for LLM Exploration (CaIR)
- **Authors:** Ruiqi Shi, Sinno Jialin Pan
- **Affiliation:** The Chinese University of Hong Kong (per arXiv HTML; both author emails `@cuhk.edu.hk` as printed)
- **Venue:** Accepted at AAAI 2027 (per arXiv comment; code/models linked there)
- **Links:** [arXiv:2612.16560](https://arxiv.org/abs/2612.16560) · [PDF](https://arxiv.org/pdf/2612.16560)

**Abstract (condensed).** RL training for LLMs often converges prematurely to a narrow set of patterns/solutions, limiting exploration of the generation space. **CaIR** (Context-aware Intrinsic Reward) uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups with respect to the context/task, then assigns intrinsic rewards based on group sizes, encouraging discovery of novel and diverse behaviours. Experiments span mathematics, coding and professional QA; the headline result is **Pass@16 on Codeforces improved by 15.0%** (author-reported). (Scope note: LLM RL exploration — no game environment is evaluated; included under the curiosity/intrinsic-reward technique lane, transfer-relevant to game RL exploration bonuses.)

**Key innovations.**
- Context-conditioned rollout clustering (auxiliary-LLM grouping) as the novelty signal, rather than a fixed count/token-frequency bonus.
- Group-size-based intrinsic reward targeting premature convergence to a narrow solution pattern set.

---

## Coverage notes

- **Visibility**: run at 2026-12-12T03:00Z. Verified totals: Dec 9 `cs.AI`=242/`cs.LG`=220/`cs.MA`=14/`cs.GT`=10; Dec 10 `cs.AI`=219/`cs.LG`=177/`cs.MA`=7/`cs.GT`=6; Dec 11 = 0/0/0/0; Dec 12 = 0. Yesterday's digest ran at 2026-12-11T03:07Z when Dec 10 showed only `cs.AI`=27/`cs.LG`=23/`cs.MA`=2 (early-day slice); today the Dec 10 batch is complete, and its post-~05:00Z remainder (incl. DONK, RSIGames pair ↺, Concordia ↺, CaIR) is the genuinely new material. Dec 11 submissions remain unannounced (sibling [[synthesis/2026-12-12/arxiv-paper-check]]: `/list/new` freshest block = Fri Dec 11; `/abs` probes beyond `2612.17347` → 404) — do not read Dec 11 = 0 as "no papers submitted". Freshest new game entry today: DONK `2612.17162` (2026-12-10T17:31Z); freshest Dec 10 submission overall per sibling checks is `2612.17347` (18:59Z, not game-related).
- **Catch-up entries**: AcePlayer (2026-11-30), Swerve (2026-11-30), ABot-World-0.5 (2026-12-03, v2 12-04), Reflex (2026-12-03), No Silver Bullets (2026-12-04), TeleServe (2026-12-05) surfaced in today's interactive-world / ARC-AGI-3 / game-benchmark lanes, are verified absent from the whole wiki by base-ID dedup, and are dated in their entries. They are included because no earlier digest carried them, not because they are Dec 10–11 submissions.
- **Classic games**: no new Dec 10–11 training paper for Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack (§1). Today's game environments are Rocket League + Counter-Strike 2 (DONK), commercial 3D titles incl. Black Myth: Wukong/Genshin Impact/Rust (AcePlayer), CAIRNFALL + GTA VI showcase (RSIGames-Play ↺), Super Mario Bros. stages (PlayBench ↺), and ARC-AGI-3 interactive games (No Silver Bullets).
- **Self-play / population-based training / open-ended / hierarchical / offline RL**: no fresh game self-play or PBT paper in window. Closest: RSIGames cross-episode rule learning from receipt-backed paired evidence (↺, §2.1), No Silver Bullets' offline RL on exact recorded trajectories + file-persistent test-time learning (§2.2), Concordia's open-ended sandbox (↺, §5.2), CaIR intrinsic-reward exploration (§7.1, no game env).
- **PCG**: honest thin (see §4) — exact-phrase lane = 0 in the Nov 28 → Dec 12 window.
- **Industry Game AI**: honest thin (see §6 note) — no major-studio gameplay paper; TeleAI serving (§6.2) + Tencent affiliation header (§3.2) are the closest industry signals.
- **Excluded as tangential** (checked, not counted): *DuplexWorld-Omni* `2612.14354` (2026-12-09; Minecraft is 1 of 5 everyday-task environments — computer/smart-home/pedestrian/in-car — in a full-duplex audio-visual assistant benchmark; best system completes all stages in 31.7% of tasks); *Cooperation Bench* `2612.15271` (↺ sibling [[synthesis/2026-12-12/arxiv-daily]] §5.4; simulated workplace/office agents, not a game); *Learning Latent Skills for Hierarchical World Models* (WISH) `2612.16244` (2026-12-10; latent skills for human/robot manipulation video, no game environment); *Actions Have Consequences: Policy Causality in MDPs* `2612.16628` (generic MDP policy-cause theory, no game env); *SimNet++* `2612.13621` and *RIFT* `2611.41314` (robot scene reconstruction/interactive twins, not game agents); *Interevent time distributions of team communication in online games* `2612.07353` (physics.soc-ph timing statistics of Dota 2 team chat, no agent/RL method); *Laal* `2612.06607` (LLM agents validated on the Beer Distribution supply-chain game — system-dynamics exercises, not game-playing RL/agents); *3D Coding* survey `2612.17181` (2026-12-10; games one application area among many); *Zero-Shot Multi-Agent Graph RL for voltage control* `2612.16236` and *Policy Gradient Methods for Continuous-Time LQ Games* `2612.16431` (power-systems / differential-game theory, not video-game RL).
- **Contradictions**: none observed across entries. Flagged tensions are the papers' own findings, carried in-text: PlayBench's +39.8% headline decomposes to +3.08 executor-swap vs +0.86 rules (§5.1, sibling-flagged); RSIGames-Play's lava rule is redundant at ceiling because the adapter already exposes the same information (§2.1); No Silver Bullets' "no silver bullet" claim is an across-the-board multi-component attribution, not a single ablation (§2.2). The GTA VI 15.16-hour session in §2.1 is an unranked post-commit showcase as reported by the authors/sibling, not independently verified gameplay evidence.
