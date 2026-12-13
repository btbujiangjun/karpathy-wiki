---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-13)"
type: synthesis
created: 2026-12-13
updated: 2026-12-13
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, marl, self-play, population-based-training, foundation-models, world-models, game-world-models, pcg, procedural-content-generation, benchmarks, game-benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, offline-rl, mapf, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-13)

- **Date**: 2026-12-13
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM game agents, NPC intelligence, bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models, model-based RL, offline RL).
- **Paper count**: **13 entries** — **10 new to this wiki** (first detailed coverage here) and **3 cross-listed** (marked ↺) from sibling digests published 2026-12-13. Cross-listed entries are the freshest primary coverage of a requested topic; each links to its earlier report and is not counted as new.
- **Window / method**: arXiv Export API sweep run 2026-12-13: verified category totals by `submittedDate` — **Dec 9 `cs.AI`=242 / `cs.LG`=220 / `cs.MA`=14 / `cs.GT`=10 / `cs.CL`=88; Dec 10 `cs.AI`=219 / `cs.LG`=177 / `cs.MA`=7 / `cs.GT`=6 / `cs.CL`=76; Dec 11 = 0, Dec 12 = 0, Dec 13 = 0 in all five categories** (sanity: Dec 9–10 totals reproduce yesterday's verified complete batch). Dec 11–13 submissions are not yet announced — the same weekend announcement lag concluded independently by today's siblings [[synthesis/2026-12-13/arxiv-paper-check]], [[synthesis/2026-12-13/arxiv-daily]] and [[synthesis/2026-12-13/arxiv-ai-search]] (Fri Dec-11 submissions expected in the Mon Dec-14 listing); do not read Dec 11–13 = 0 as "no papers submitted". There is therefore **no Dec 11–13 submission in this digest**: the 10 new entries are flagged **catch-up** entries submitted 2026-11-28 → 2026-12-10 that surface in today's lanes, were verified absent from the whole wiki by base-ID dedup, and are dated in their entries (the Dec 10 batch itself was fully enumerated yesterday and today by the siblings, so no Dec-10 game paper remained unreported after yesterday's digest except PersistentMem, caught by today's world-model lane). Sweeps: full Dec 9–10 `cs.MA` scan (21 papers) plus ~49 topic lanes (game+RL, game agent, self-play+game, Minecraft, Atari, StarCraft, NetHack, Dota, chess/poker/Go+RL, PCG exact phrase, level generation/design, game benchmark, world model (+video/game/interactive/playable/multiplayer variants), MARL+game, MAPF, NPC, Hanabi, Pokémon, Slay the Spire, robot soccer, ARC-AGI, population-based, open-ended, generalist/foundation+game, video-game agent, embodied+game, curiosity/imitation/offline/hierarchical RL+game, foosball, Skat/Werewolf/Avalon), window 2026-11-28 → 2026-12-13 → **284 unique candidates** (top-fetched per lane), deduplicated by arXiv base ID against the whole wiki (**11,818 IDs** at analysis time). Affiliations for new entries come from the arXiv HTML header/footnotes checked this session, with "not stated"/grouped caveats where the header does not map authors individually (CS:WM first author; UnboundRun; Causal Self Forcing). **Abstracts below are condensed** from arXiv metadata, not verbatim; **key innovations are my summary**. All numbers are **author-reported**, not independently reproduced. Temporary API/HTML cache was kept only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/game-rl-2026-12-13/` and deleted after use; no `raw/` changes.
- **Language**: English, matching the source papers.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game AI Bot | SCAPE (IEEE ICCE 2027) | Story-graph controller guides a player through authored scenes in interactive video worlds: 79% of planned transitions completed vs 62% timer / 48% VLM director, 17 left incomplete |
| 2 | Game AI Bot ↺ | Distributed Local Guidance (MAPF) | Geometrically partitions the agent team so PIBT-style Local Guidance is built concurrently per subgroup — runtime down in dense settings at comparable solution quality |
| 3 | Game AI Bot ↺ | Lazy-CBS-RTC (AAAI 2027) | Branch-independent rectangle/target/corridor symmetry constraints for optimal MAPF: 26,101 more instances solved than baseline Lazy-CBS on 53,000 problems, still 790 fewer than the strongest CBS variant |
| 4 | Game Foundation Models | CS:WM | Factorized multiplayer world model on Counter-Strike 2: coding-agent-authored Rust engine advances one persistent world state, a shared neural renderer draws any player's view (ten agents, seven maps) |
| 5 | Game Foundation Models / Industry | Waypoint-2 (Overworld) | Real-time interactive video world model trained on gameplay footage: 720p at 75 FPS on a single RTX 5090 including decoding, via encoder/decoder factorization (Separable Causal Diffusion) |
| 6 | Game Foundation Models | Worlds at Anchor | Multi-agent world generation with explicit 3D anchors sampled along target camera rays, so agents exchange features by scene geometry — plus SharedScene-Bench for cross-agent consistency |
| 7 | Game Foundation Models | Twin-in-the-Loop | Video generator coupled to a shared digital twin that stores object poses: one participant's off-screen change persists and appears in the other's later view |
| 8 | Game Foundation Models | PersistentMem | Continual RGB-D 3D memory (geometrically aligned, persistent) for long-horizon video world models, so revisited scenes stay spatially consistent over extended rollouts (freshest new entry, Dec 10) |
| 9 | Game Benchmarks | UnboundRun + Parkour-Revisit | Procedural parkour environment with exact-geometry replay for evaluating appearance persistence on long revisits: revisit LPIPS 0.380 (FIFO-19) → 0.314 at fixed renderer/history budget; 40 FPS at 832×480 on three GPUs |
| 10 | Industry Game AI | SpatialRT | Pure-CUDA rendering decoupled from physics (UE5-compatible): 65,535 concurrent photorealistic worlds, 1.01M FPS single-GPU, online RL / imitation sped up 41.3–140.9× (embodied-sim infrastructure, not a game bot) |
| 11 | Related techniques | Recover, Then Reinforce (RTR) | Two-stage post-training for distilled interactive world models: teacher task-vector transfer restores rare interactions, then dual-horizon policy optimization (DAVPO) reinforces on own rollouts — trajectory error −73.6%/−67.8%/−21.3% |
| 12 | Related techniques | Causal Self Forcing (CSF) | Few-step interactive video distillation where a Diffusion-Forcing causal teacher scores on-policy rollouts under heavily noised history (errors masked, not propagated): student beats matched baselines and its own multi-step teacher, gap widens at minute-long generation |
| 13 | Related techniques ↺ | Pareto-Frontier Communication Topologies | Truth Retention / Error Correction process metrics yield a Pareto set of complementary LLM-MAS communication DAGs; best complementary strategy +36.4% accuracy over general baselines (no game environment) |

---

## 1. Game RL

**Honest thin — no new entry this window.** The Dec 10 batch is complete (`cs.AI`=219, `cs.LG`=177, `cs.MA`=7, `cs.GT`=6, fully enumerated by yesterday's and today's siblings) and Dec 11–13 submissions are unannounced (0 visible), so there is no newly-visible classic-game RL training paper: the full Dec 9–10 `cs.MA` scan (21 papers) contains ACES/TSR/adaptive-sensing/robot-soccer, all already in the wiki, plus the LLM-MAS topology paper cross-listed in §7.3 ↺. Every Dec-window hit in the Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack lanes is likewise already covered (Pot of Gold, Claws, NetHack+ `2612.06161`, Liar's Poker self-play `2612.09196`, SpireNet, Pokémon VGC/search). The nearest RL-flavoured game-adjacent work today is RL *post-training of a world-model generator* on its own interactive rollouts (§7.1), simulation-acceleration for online RL training (§6.1), and classical optimal MAPF planning algorithms for multi-agent navigation (§2.2–2.3) — none is a new Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack policy-training result, and none is counted here as one. No fresh self-play, population-based-training, or open-ended-learning game paper either (robot-soccer population evolution and the ARC-AGI-3 offline-RL system remain yesterday's coverage).

---

## 2. Game AI Bot

### 2.1 SCAPE: Condition-Checked Story Graphs for Interactive Video World Models
- **Authors:** Chanyeong Lim, Sumin Lee, Eunji Lee, Hyuk-Jae Lee, Nam-Joon Kim
- **Affiliation:** Seoul National University (Lim — Computer Science and Engineering; S. Lee — Civil, Urban and Environmental Engineering; E. Lee — Mechanical Engineering; Hyuk-Jae Lee; Kim, corresponding) — per arXiv HTML header
- **Venue:** Accepted to IEEE ICCE 2027 (Oral presentation, per arXiv comment; first three authors contributed equally)
- **Links:** [arXiv:2611.40523](https://arxiv.org/abs/2611.40523) · [PDF](https://arxiv.org/pdf/2611.40523)

**Abstract (condensed).** *Catch-up entry: submitted 2026-11-30; surfaced in today's interactive-world lane and in no earlier digest.* Interactive video world models generate explorable scenes under real-time camera and text control, but following an *authored story* in such a world requires controlling which scene comes next and when the transition fires. **SCAPE** builds a story graph from a short story text (graph, staged cue prompts, scene key images), constrains the controller to the current scene's outgoing edges, stages cues to bring a transition landmark into view, and changes scene only after a separate decision model checks that the player has actually reached the landmark in the generated frames; at a branch it first identifies which landmark the player is approaching. Evaluation used three independent judge models on blinded frames across **47 generated worlds**: on 32 linear worlds SCAPE completes grounded transitions on **79% of 130 planned transitions** vs **62%** for a timer and **48%** for a vision-language director alone, while leaving **17 planned transitions incomplete**; premature-transition share is 31pp lower than the timer (p = 2×10⁻⁵). On 15 branching worlds it takes the player's branch at its landmark in **21 of 30 sessions** vs 5 for the director alone (author-reported).

**Key innovations.**
- Story progression as a graph-constrained controller with a *visual condition check* gating scene transitions — neither a fixed timer nor a free-running VLM director decides when the story advances.
- Branch selection by identifying the landmark the player is actually approaching, separating *where the player is heading* from *which edge may fire*.
- Honest incompleteness: the condition check refuses transitions the player never grounds (17 incomplete), trading completion for groundedness.

### 2.2 Distributed Local Guidance for High-Performance MAPF ↺
- **Authors:** Haruki Watanabe, Keisuke Okumura
- **Affiliation:** Institute of Science Tokyo; National Institute of Advanced Industrial Science and Technology (AIST) — per sibling report, arXiv HTML header
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-13/arxiv-ai-search]] §5.3; not counted as new. **Scope note:** classical multi-agent pathfinding (one-shot and lifelong) for gridworld-style navigation — the planning substrate under game/multi-robot agents, not a learned bot.
- **Links:** [arXiv:2612.12689](https://arxiv.org/abs/2612.12689) · [PDF](https://arxiv.org/pdf/2612.12689)

**Abstract (condensed).** In one-shot and lifelong MAPF, leading dense-environment methods are configuration-based algorithms derived from PIBT and enhanced with congestion-mitigation guidance; Local Guidance (LG) — spatiotemporal cues around each agent at each timestep — substantially improves quality but is expensive enough to compromise the ultra-lightweight planning that makes PIBT attractive. **Distributed Local Guidance (DLG)** geometrically partitions the agent team into subgroups and constructs LG independently per subgroup, enabling concurrent computation. The authors report that an appropriate distribution scheme significantly reduces runtime in populated settings while maintaining solution quality comparable to the original LG (no numeric speedups in the abstract).

**Key innovations.**
- Parallelizing guidance construction by team partition rather than weakening the guidance — speed from concurrency, not from a cheaper heuristic.
- Directly relevant to real-time multi-agent navigation (RTS units, crowd NPCs) where per-timestep planning budgets are tight.

### 2.3 Symmetry Reasoning for Lazy Conflict-Based Search in Multi-Agent Path Finding (Lazy-CBS-RTC) ↺
- **Authors:** Elijah Lewis, Andy Li, Yue Zhang, Graeme Gange, Daniel Harabor, Peter J. Stuckey
- **Affiliation:** Monash University, Melbourne, Australia — per sibling report, arXiv HTML footnote block
- **Venue:** Accepted at AAAI 2027 (per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-13/arxiv-ai-search]] §5.4; not counted as new. **Scope note:** optimal MAPF solver (constraint programming + nogood learning), not RL.
- **Links:** [arXiv:2612.10429](https://arxiv.org/abs/2612.10429) · [PDF](https://arxiv.org/pdf/2612.10429)

**Abstract (condensed).** Lazy-CBS replaces CBS's constraint-tree search with constraint programming and nogood learning, which can exponentially reduce solution time, but existing symmetry reasoning relies on CBS subtree semantics — valid only along one constraint-tree branch — whereas Lazy-CBS constraints must be **globally valid**. The authors encode rectangle, target, and corridor symmetries in the GEAS CP solver with branch-independent validity, give a theoretical analysis, and evaluate on **53,000 standard problem instances**: **Lazy-CBS-RTC solves 26,101 more problems than baseline Lazy-CBS** and reaches a new state of the art for optimal solving on the empty, random, and warehouse domains — while honestly solving **790 fewer instances than the strongest reported CBS variant** from the literature (author-reported).

**Key innovations.**
- Globally-valid symmetry constraints (vs branch-local CBS reasoning) as the enabling formulation for nogood-learning MAPF solvers.
- The authors' own negative comparison (790 fewer than the best CBS variant) is reported as-is: Lazy-CBS-RTC dominates its own baseline line, not the whole field.

---

## 3. Game Foundation Models

### 3.1 CS:WM: A Coactive Code World Model for Multi-Agent Environments — A Case Study on Counter-Strike 2
- **Authors:** Weiyu Ma, Zeyuan Gong, Xinyu Cui, Jian Zhao
- **Affiliation:** KAUST (Gong); Institute of Automation, Chinese Academy of Sciences (Cui); Zhongguancun Academy / Zhongguancun Institute of Artificial Intelligence (Zhao) — per arXiv HTML header; first author's affiliation is marked only with a dagger in the header and is not named adjacent to his name (not inferred)
- **Venue:** Not stated
- **Links:** [arXiv:2612.08155](https://arxiv.org/abs/2612.08155) · [PDF](https://arxiv.org/pdf/2612.08155)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-02; surfaced in today's world-model + game lanes and in no earlier digest.* Most video world models are single-agent — future pixels for one camera from ego actions — entangling dynamics with rendering and losing causal consistency when multiple agents act concurrently under partial observability. The **Coactive Code World Model** paradigm factorizes the two: an executable **code engine** resolves all agents' joint actions to advance a single, persistent, observer-invariant world state, and a typed interface plus shared neural renderer synthesize first-person observations for any chosen viewpoint at rendering time — so off-screen actions persist and switching observers preserves the world. **CS:WM** instantiates this on **Counter-Strike 2**, a ten-agent 3D testbed across seven maps/environments, pairing a **coding-agent-authored Rust engine** with a single map-aware video Transformer. On 145 views from 42 held-out windows the final renderer generates **eight-second 720p videos from one initial frame** (median per-view pixel error **22.4** on a 0–255 scale), and driven by Rust-engine rollouts without retraining, trajectories stay within 100 world units of recorded play in **34 of 40 views** (author-reported). The authors present this as a domain-agnostic blueprint for generalized multi-agent world models beyond CS2.

**Key innovations.**
- Dynamics-in-code / rendering-in-network factorization: joint multi-agent causality lives in an executable engine (authored by a coding agent), not in pixel space — the complement of DONK's explicit-entity-state diffusion from yesterday (§3 there).
- Observer-invariant persistent state with a typed state-to-observation interface: any player's view is a rendering of one shared world, and renderer swap (proxy-refined) needs no engine retraining.

### 3.2 Waypoint-2: A Separable Causal Video World Model for Real-Time Streaming on Consumer Devices
- **Authors:** Jerry Xiong, Rajit Rajpal, Andrew Lapp, Shahbuland Matiana, Mithun Hunsur, Liew Wei Pyn, Anmol Agarwal, Ryan Craig, Scottie Fox, Chris Foster, Elizabeth DaCruz, Carson Poole, Irene Park, David Rossi, Spencer Frazier, Louis Castricato
- **Affiliation:** Overworld — per arXiv HTML header (equal-contribution marks on the first five authors as printed)
- **Venue:** Not stated
- **Links:** [arXiv:2612.08135](https://arxiv.org/abs/2612.08135) · [PDF](https://arxiv.org/pdf/2612.08135)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-01; surfaced in today's video-world-model lane and in no earlier digest.* **Waypoint-2** is a real-time interactive video world model trained on gameplay and egocentric real-world footage, generating **720p video on consumer GPUs from text, keyboard, and mouse input**. Its **Separable Causal Diffusion (SCD)** factorizes a causal video DiT into an encoder that summarizes context **once per frame** and a lightweight decoder that attends only to the current frame and runs at every denoising step — so most capacity sits in the per-frame-once encoder and a larger model fits a fixed frame-rate budget. Training is staged to match: decoder pretrained on text-to-image data, encoder+decoder trained jointly on bidirectional video, then converted to causal generation. On an **RTX 5090** Waypoint-2 generates **720p at 75 FPS including decoding**, and under the same benchmark runs faster than Waypoint-1.5 on every GPU tested despite having more parameters and generating higher-resolution video (author-reported; no parameter count or quality scores in the abstract).

**Key innovations.**
- Amortizing context encoding across denoising steps (encoder once/frame, decoder per step) as the lever that buys both model size and frame rate on consumer hardware.
- Gameplay-footage training with keyboard/mouse control — a playable-world-model data recipe, with the staged T2I→bidirectional→causal curriculum as the training path.

### 3.3 Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors
- **Authors:** Woonho Ko, Minjun Kim, Hyun-kyu Ko, Younghyun Kim, Woojeong Baek, Eunbyung Park
- **Affiliation:** Yonsei University — per arXiv HTML header (v2)
- **Venue:** Not stated (project page given in arXiv comment)
- **Links:** [arXiv:2612.09618](https://arxiv.org/abs/2612.09618) · [PDF](https://arxiv.org/pdf/2612.09618)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-06 (v2 2026-12-10); surfaced in today's video-world-model lane and in no earlier digest.* Multi-agent video world models must keep one scene consistent across agents, especially in regions no agent's initial frame shows; prior sharing leaves the spatial correspondence between agents' video tokens implicit. **Worlds at Anchor** uses **3D Anchor Attention**: shared 3D anchors gather features from video tokens and redistribute them across agents by scene geometry — sampled along target camera rays, with uncertain anchor depths refined during generation so anchors align with scene surfaces and connect tokens that correspond to the same scene locations in different agents' views. The authors collect two-agent video datasets (static and dynamic scenes) and introduce **SharedScene-Bench** for cross-agent scene consistency, reporting better scene consistency than prior multi-agent video world models in both static and dynamic scenes and superior visual quality in static scenes (author-reported; no numeric scores in the abstract).

**Key innovations.**
- Explicit geometric correspondence (shared 3D anchors on target rays) as the cross-agent communication channel, instead of implicit token sharing.
- A dedicated cross-agent consistency benchmark (SharedScene-Bench) for the multiplayer-view-consistency failure mode — the evaluation counterpart to CS:WM's/DONK's consistency claims.

### 3.4 Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models
- **Authors:** Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo
- **Affiliation:** Seoul National University (Kim, Cha, Joo); NVIDIA (Cha, Wang, Trevithick, De Mello); RLWRLD (Joo) — per arXiv HTML header
- **Venue:** Not stated (project page given in arXiv comment)
- **Links:** [arXiv:2612.13701](https://arxiv.org/abs/2612.13701) · [PDF](https://arxiv.org/pdf/2612.13701)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-08; surfaced in today's video-world-model lane and in no earlier digest.* When several people act in a shared virtual world, one participant's change must persist after it leaves view and appear to everyone who looks later — the exact failure video generators have. **Twin-in-the-Loop** couples the generator to a **shared digital twin**: the generator produces the interaction, the twin stores the resulting object poses; given twin renders and participants' body motions, the generator jointly produces both participants' egocentric views. A geometry interpreter (object IDs, NOCS maps, depth) links generated pixels back to the twin's known geometry so object poses can be recovered from partial views, update the twin, and condition later views through its renders. Training/evaluation data are two-person interactions with synchronized egocentric video and ground-truth object states; the authors report that updating the twin from generated video makes later views more consistent with another participant's object changes, with demonstrations in rooms reconstructed from real captures (no numeric scores in the abstract).

**Key innovations.**
- Closed loop generate → interpret → update twin → render: the twin is persistent shared state *written by the generator's own output*, not a pre-built simulator (contrast CS:WM's code engine, §3.1, and DONK's generated entity state yesterday).
- Geometry-mediated correspondence (IDs/NOCS/depth) as the read/write interface between pixels and twin state.

### 3.5 PersistentMem: Continual 3D Memory for Long-Horizon Video World Models
- **Authors:** Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo, Yanwen Guo
- **Affiliation:** Nanjing University (Yu, Ren, Xu, Zhan, Zhang, Li, Guo J., Guo Y.); Mogo Ace (Fu) — per arXiv HTML header
- **Venue:** Not stated
- **Links:** [arXiv:2612.16990](https://arxiv.org/abs/2612.16990) · [PDF](https://arxiv.org/pdf/2612.16990)

**Abstract (condensed).** *Freshest new entry today: submitted 2026-12-10; caught by today's world-model lane (yesterday's digest ran before this ID was in the game lanes).* Video world models conditioned on scene history and interactive controls lose spatial consistency over long horizons, especially when revisiting established scenes, and existing memory mechanisms degrade as generation extends. **PersistentMem** maintains a **persistent RGB-D memory through geometric alignment**, constructs 3D geometry from it for subsequent generation, and adds a training strategy for integrating the memory into long-term generation. The authors report more stable spatial consistency than existing methods over extended rollouts (no numeric scores in the abstract). Scope note: general long-horizon video world models with interactive controls — game-adjacent (revisit consistency is the playable-world requirement that UnboundRun, §5.1, benchmarks) rather than a game-playing agent.

**Key innovations.**
- Continual, geometrically aligned RGB-D memory as persistent world state across revisits — memory that is *updated and reprojected by geometry*, not a rolling frame buffer (contrast UnboundRun's visibility-guided KV retrieval, §5.1).

---

## 4. Procedural Content Generation

**Honest thin for generative PCG — one procedural-environment entry.** The exact-phrase lane `all:"procedural content generation"` submitted 2026-11-28 → 2026-12-13 returned **0** hits (verified with a corrected total parser this session), and `all:"level generation" AND all:"game"` likewise returned **0**; the broader `procedural AND game` lane returned only false positives and already-in-wiki items. No RL-for-level-generation or LLM-for-game-content paper was both window-visible and new to the wiki. The closest new material: **UnboundRun's procedural parkour environment** (§5.1) — procedural *construction* of layouts/routes with exact-geometry replay, built as an evaluation instrument rather than a learned generator — and **SCAPE's authored story graphs** (§2.1), which procedurally expand a short story text into a graph, staged cues and key images. Neither is PCGRL or LLM level generation, and neither is counted here as one. The NPC lane is likewise empty: `all:"non-player character"` in-window = **0**.

---

## 5. Game Benchmarks

### 5.1 UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory
- **Authors:** Xiyao Deng, Zhiyang Deng, Xingyi Yang, Yeying Jin
- **Affiliation:** Tencent; National University of Singapore; The Hong Kong Polytechnic University — as printed grouped under the first three authors in the arXiv HTML header (per-author mapping not extracted; no affiliation printed adjacent to Yeying Jin)
- **Venue:** Not stated (project page and code given in arXiv comment)
- **Links:** [arXiv:2612.02942](https://arxiv.org/abs/2612.02942) · [PDF](https://arxiv.org/pdf/2612.02942)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-02; surfaced in today's interactive-world lane and in no earlier digest.* Playable generative worlds must preserve the appearance of previously rendered surfaces across long-horizon revisits during real-time exploration — **interactive appearance persistence** — but passive-video/short-rollout/gradual-camera benchmarks cannot produce the rapid nonlinear trajectories and long revisit intervals that test it. The authors therefore build a **procedural parkour environment** whose layouts and control routes can be varied and replayed with exact geometry, yielding **Parkour-Revisit** (geometry-aligned evaluation) and **UnboundRun-Pairs** (synchronized whitebox–RGB supervision). The model pairs agent-guided course extension with a two-step causal renderer conditioned on whitebox observations and a style frame, plus a training-free **3D visibility-guided memory** that retrieves historical KV entries by occlusion-aware surface visibility and restricts attention to tokens of currently visible surfaces. On Parkour-Revisit it reduces revisit LPIPS from **0.380 (FIFO-19) to 0.314** with renderer and active-history budget held fixed; the full pipeline runs at **40 FPS at 832×480 on three GPUs** (author-reported).

**Key innovations.**
- Benchmark-first design: a procedural, exactly-replayable parkour environment that *manufactures* the hard revisit trajectories (fast motion, long intervals) instead of hoping passive benchmarks contain them.
- Memory retrieval by exact engine visibility rather than recency (FIFO-19 control at fixed budget isolates the retrieval gain: LPIPS 0.380 → 0.314).
- Whitebox–RGB paired supervision from the same procedural generator — geometry supervision for free, from the construction process itself.

**Benchmark cross-refs (in-entry elsewhere):** SharedScene-Bench for cross-agent consistency (§3.3); SCAPE's 47-world transition/branching evaluation (§2.1). No new Dec 11–13 benchmark exists to report (§1 visibility note).

---

## 6. Industry Game AI

### 6.1 SpatialRT: Over 200× Acceleration for Photorealistic Embodied Simulation
- **Authors:** Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You, Junli Liu, Delin Qu, Jiacheng Bao, Haoran Yang, Dong Wang, Zhigang Wang, Bin Zhao
- **Affiliation:** Shanghai Artificial Intelligence Laboratory; Northwestern Polytechnical University — numbered affiliations 1–2 as printed in the arXiv HTML header (per-author mapping not extracted; corresponding-author email at `pjlab.org.cn`)
- **Venue:** Not stated (code and project page `spatialrt.com` given in the abstract; v2 dated 2026-12-10 in HTML header)
- **Links:** [arXiv:2612.14607](https://arxiv.org/abs/2612.14607) · [PDF](https://arxiv.org/pdf/2612.14607)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-09 (v2 2026-12-10); surfaced in today's embodied/interactive-world lanes and in no earlier digest. Scope note: simulation infrastructure for embodied-agent training — photorealistic rendering decoupled from physics, UE5-compatible — not a game-playing agent or a studio deployment.* Training generalist embodied agents needs massive closed-loop interaction, but simulators that lock physics to heavy graphics pipelines collapse to ~1,000 concurrent worlds per GPU once photorealistic cameras open. **SpatialRT** is a standalone pure-CUDA rendering engine decoupling physics from rendering, paired with **SpatialWorld**, a city-scale interactive world (streets/airspace to enterable two-story interiors; 17,288 indoor venues, 50,202 automatic doors, 2.07M+ graspable objects, plus a SpatialWorld-Bench). It compiles static geometry and global illumination into one shared O(1) GPU scene cache fused with dynamic agents stepped by any physics backend, and plugs into Unreal Engine 5 / Isaac Lab / RoboLab / MuJoCo "in two lines of Python". Author-reported: **65,535 concurrent worlds** (64× workstation peaks) at **1.01M FPS** (208×–2,466× over complex-scene simulators); **342×–1,427×** multi-GPU photorealistic acceleration (378× on 48 GPUs); online RL and interactive imitation sped up **41.3×–140.9×**; co-resident 6B world-action-model post-training on headless 80 GiB GPUs (5.6× render, 3.3× coupled speedup) with zero-shot transfer to live Unreal Engine 5.8.2.

**Key innovations.**
- Rendering/physics decoupling with a baked shared scene cache as the concurrency lever — photorealism and headless-cluster throughput stop trading off.
- RL-training throughput as the headline metric (41.3–140.9× online-RL speedup, UE5 zero-shot transfer): simulator speed framed as an RL wall-clock result, which is the game-AI-relevant claim here.

**Industry note (honest).** No major-studio (Tencent/NetEase/EA/Ubisoft-style) deployed-gameplay-AI paper was both fresh and new to the wiki in the Dec 10 window (Dec 11–13 unannounced). Closest industry signals today: **Overworld** on Waypoint-2 (§3.2 — a company affiliation, gameplay-trained, consumer-GPU real-time, but benchmark FPS only, no player-facing deployment numbers); **Decart.ai** authorship on RTR (§7.1, live-deployment claim for its Lucy world model); **NVIDIA** co-authorship on Twin-in-the-Loop (§3.4); Tencent in UnboundRun's grouped header (§5.1); Shanghai AI Laboratory on SpatialRT (§6.1). Reflex/TeleServe (yesterday's serving entries, §6 there) remain the serving-infrastructure coverage; no new serving paper surfaced today.

---

## 7. Related Techniques

### 7.1 Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction (RTR)
- **Authors:** Chuyang Ke, Nikhil Vemuri, Kuangxiao Gu, Gabriele Serussi, Kfir Aberman, Noam Malali, Chaim Baskin
- **Affiliation:** Decart.ai (Ke, Gu, Serussi, Malali, Baskin); Massachusetts Institute of Technology (Vemuri — work done while at Decart.ai); Google DeepMind (Aberman); INSIGHT Lab, Ben-Gurion University of the Negev (Serussi, Baskin) — per arXiv HTML header/footnotes
- **Venue:** Not stated
- **Links:** [arXiv:2612.09450](https://arxiv.org/abs/2612.09450) · [PDF](https://arxiv.org/pdf/2612.09450)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-06; surfaced in today's interactive-world lane and in no earlier digest.* Real-time video-to-video world models must stay consistent with visual inputs over long horizons, but long-horizon interaction behaviours are sparsely represented in training data and fragile in aggressively distilled autoregressive generators: mode-seeking distillation suppresses rare interaction trajectories (leaving successful behaviours unreachable for RL), and SFT on the few-step model degrades quality. **Recover, Then Reinforce (RTR)** fixes reachability first — fine-tune the non-distilled teacher on interaction data and transfer the resulting **task vector** to the distilled generator, no redistillation — then **reinforces** the recovered generator on its own rollouts via **Dual-horizon Autoregressive Video Policy Optimization (DAVPO)**, which estimates each chunk's advantage at two horizons (short-horizon immediate consequences + long-horizon episode impact). On **Lucy** (Decart's real-time video world model) across ball interaction, cat following, and punching-bag interaction, RTR reduces trajectory error by **73.6%, 67.8%, and 21.3%** over baseline, with gains persisting in live deployments (author-reported).

**Key innovations.**
- Support recovery before RL: distillation can delete the very trajectories RL would need — restore them by teacher task-vector transfer, *then* optimize; RL-on-rollouts cannot fix a missing mode.
- Dual-horizon credit assignment for chunked autoregressive generation (immediate + episode-level advantage per chunk) — the RL-post-training analogue for playable world models.

### 7.2 Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation (CSF)
- **Authors:** Jingyang Ou, Ziheng Chen, Hongzhou Zhu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Bo Zheng, Chongxuan Li
- **Affiliation:** Gaoling School of Artificial Intelligence, Renmin University of China (incl. Beijing Key Laboratory of Research on Large Models and Intelligent Governance; Engineering Research Center of Next-Generation Intelligent Search and Recommendation, MOE); Alibaba Group; Tsinghua University; Shanghai Jiao Tong University; Zhejiang University — as printed in the arXiv HTML header (per-author mapping not extracted)
- **Venue:** Not stated
- **Links:** [arXiv:2611.38678](https://arxiv.org/abs/2611.38678) · [PDF](https://arxiv.org/pdf/2611.38678)

**Abstract (condensed).** *Catch-up entry: submitted 2026-11-28 (window edge); surfaced in today's video-world-model lane and in no earlier digest. Scope note: few-step distillation technique for interactive video world models — training infrastructure, no game environment evaluated.* Few-step autoregressive video world models are usually distilled (DMD) from bidirectional teachers that are architecturally mismatched with their causal students; causal teachers avoid the mismatch but have yielded weaker students, conventionally blamed on error accumulation in multi-step sampling. The authors challenge this: in DMD the teacher never generates — it only **scores** student rollouts — and scoring need not accumulate error if the teacher avoids scoring under a clean yet drifted context. **Causal Self Forcing (CSF)** therefore lets a Diffusion-Forcing teacher score on-policy student rollouts under a **heavily noised history context**, where rollout errors are largely masked rather than propagated. Built on Wan2.2-5B, the few-step CSF student outperforms strictly matched distillation baselines with either teacher type and **surpasses its own multi-step teacher**, with the advantage widening in minute-long generation and matching or exceeding substantially larger world models (author-reported; no numeric tables in the abstract).

**Key innovations.**
- Reframing the causal-teacher gap as a *scoring-context* problem (clean drifted history) rather than a *sampling-quality* problem — diagnosis first, then the noised-history fix.
- On-policy rollout scoring under masked history as the distillation mechanism for minute-long interactive generation.

### 7.3 Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems ↺
- **Authors:** Qingquan Zhang, Biao Liu, Zheng Tan, Wenxing Lan, Zhongxiang Dai, Bo Yuan
- **Affiliation:** Southern University of Science and Technology, Shenzhen; University of Birmingham, UK; The Chinese University of Hong Kong, Shenzhen — per sibling report, arXiv HTML header
- **Venue:** Not stated (18 pages, per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-13/arxiv-daily]] §7.1; not counted as new. **Scope note:** LLM multi-agent *reasoning* systems — no game environment evaluated; included under the multi-agent communication-technique lane (transferable to LLM game-agent teams: who talks to whom decides whose correct calls survive and whose errors get fixed).
- **Links:** [arXiv:2612.16188](https://arxiv.org/abs/2612.16188) · [PDF](https://arxiv.org/pdf/2612.16188)

**Abstract (condensed).** Final-answer accuracy is too coarse a signal for communication-topology discovery in LLM-MAS: topologies with similar accuracy differ in preserving correct upstream group decisions vs recovering from erroneous ones. The authors define two process metrics along communication trajectories — **Truth Retention (TR)** and **Error Correction (EC)** — run bi-objective optimization over them to obtain an empirical **Pareto frontier** of communication DAGs with distinct retention–correction profiles, prove that selecting from a complementary DAG set can beat any individual topology, and give four paradigms for using the set under increasing observation/computation budgets. Across 12 datasets the best strategy improves overall accuracy by **up to 36.4%** over general baselines (author-reported; submitted 2026-12-10).

**Key innovations.**
- Process metrics (TR/EC) instead of outcome-only accuracy for topology search — topologies are differentiated by *how* they fail, not just whether.
- Complementary-topology selection as a compute-budgeted paradigm ladder, with a theoretical oracle/selection bound.

---

## Coverage notes

- **Visibility**: run 2026-12-13. Verified totals (corrected `totalResults` parsing, re-run this session): Dec 9 `cs.AI`=242/`cs.LG`=220/`cs.MA`=14/`cs.GT`=10/`cs.CL`=88; Dec 10 `cs.AI`=219/`cs.LG`=177/`cs.MA`=7/`cs.GT`=6/`cs.CL`=76; Dec 11/12/13 = 0 in all five. Identical conclusion to today's three siblings (weekend announcement lag; Mon Dec-14 listing expected) — Dec 11–13 = 0 must not be read as "no papers submitted". Freshest new entry today: PersistentMem `2612.16990` (2026-12-10). Dec 9–10 batches were fully enumerated yesterday/today by siblings, so today's new material is the catch-up set below plus PersistentMem; **zero entries are Dec 11–13 submissions**.
- **Catch-up entries** (submitted 2026-11-28 → 2026-12-10, verified absent from the whole wiki by base-ID dedup, dated in-text): Causal Self Forcing (2026-11-28), SCAPE (2026-11-30), Waypoint-2 (2026-12-01), CS:WM (2026-12-02), UnboundRun (2026-12-02), Recover-Then-Reinforce (2026-12-06), Worlds at Anchor (2026-12-06, v2 2026-12-10), Twin-in-the-Loop (2026-12-08), SpatialRT (2026-12-09, v2 2026-12-10), PersistentMem (2026-12-10). They surfaced today because the world-model/interactive-world lanes were swept with video-world-model phrasing yesterday's game lanes did not use; they are included because no earlier digest carried them, not because they are Dec 11–13 submissions.
- **Classic games (§1)**: no new Dec 9–10 training paper for Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack. Today's game environments are Counter-Strike 2 ten-agent play (CS:WM, §3.1), gameplay footage (Waypoint-2, §3.2), procedural parkour (UnboundRun, §5.1), generated story worlds (SCAPE, §2.1), and MAPF grid/warehouse domains (§2.2–2.3).
- **Self-play / population-based training / open-ended / hierarchical / offline RL**: no fresh game self-play or PBT paper in window. Closest: RTR's RL post-training on world-model rollouts with dual-horizon credit (§7.1, not policy self-play), MARL planning algorithms (§2.2–2.3, classical search not learned policies), Pareto-topology selection for LLM agent teams (§7.3 ↺, no game env).
- **PCG**: honest thin (see §4) — exact-phrase lane = 0 and level-generation lane = 0 in the Nov 28 → Dec 13 window (both verified this session); UnboundRun's procedural environment (§5.1) is procedural *construction for evaluation*, SCAPE's story graphs (§2.1) are authored-content expansion — neither is generative PCG.
- **NPC**: exact-phrase lane `non-player character` = 0 in-window; no LLM-NPC paper surfaced in any lane.
- **Industry Game AI**: honest thin (see §6 note) — no major-studio gameplay paper; Overworld (Waypoint-2), Decart.ai (RTR), NVIDIA (Twin-in-the-Loop) are the closest industry signals, none with player-facing deployment numbers.
- **Excluded as tangential** (checked, not counted): *Missing or Misranked?* `2612.09009` (2026-12-05; ARC-AGI-2 static-grid solver: generation-vs-selection analysis of a 34.31-public-leaderboard entry — not an interactive game); *Encode Alone, Compose Together* `2612.13022` and *LEAF* `2612.12514` (↺ sibling [[synthesis/2026-12-13/arxiv-ai-search]] §5.1–5.2; latent-communication composition gap on HotpotQA and LLM failure attribution — document-QA/debugging, no game env; Pareto §7.3 is kept over these two because its TR/EC topology-selection process metrics target agent-team communication design directly); *The Vase Test* `2612.17223` (↺ sibling [[synthesis/2026-12-13/arxiv-paper-check]]; "specification gaming" by robot-use agents in simulation — gaming-the-check ≠ game AI); *DejaWorld* `2612.15199` (2026-12-09; heterogeneous *robot* world models, GPT-VLM policy preview for robot tasks); *Video Models as Generative Renderers* survey `2612.02428` (2026-12-01; 340-work specification-ladder survey — game engines are one tier-3 specification source among many, too broad for a game entry); *Coarse Learning in Markov Decision Problems* `2612.17088` (2026-12-10; generic coarse-Q-learning theory, no game environment); *Would Firms Adopt LLM Pricing Agents?* `2612.15329`, *Talk Is Not Coordination* `2612.08633`, *When Transparency Backfires* `2611.39305` (economic/institutional multi-agent games — pricing duopolies, collusion detectors, bribery — agents are not playing a video/commercial game to win or improve); *When We Don't See the Same Picture* `2612.06603` (image reference games as a visual-alignment post-training testbed, ICML'26 workshop — reference-game protocol, not a game-playing agent); robot world models *TwinWM* `2612.08422`, *KIWI* `2612.08995`, *GigaWorld-Policy-0.6* `2611.40739` (manipulation, no game env); *Coding2Anything* survey `2612.11844` (code-as-interface across seven domains, games/world-building one strand). Already-in-wiki Dec 9–10 game items (DONK, RSIGames pair, Concordia, CaIR, ACES/TSR, robot soccer, BVR) are not re-counted; see yesterday's [[synthesis/2026-12-12/game-rl-daily]].
- **Contradictions**: none observed across entries. Flagged tensions are the papers' own findings, carried in-text: Lazy-CBS-RTC still solves 790 fewer instances than the strongest CBS variant (§2.3); SCAPE leaves 17/130 planned transitions incomplete by design (§2.1); Worlds at Anchor claims superior visual quality only in static scenes, not dynamic (§3.3); UnboundRun's revisit gain is modest in absolute LPIPS (0.380 → 0.314) at fixed budget (§5.1). PersistentMem/Waypoint-2/Twin-in-the-Loop abstracts carry no numeric quality scores — none invented here.
