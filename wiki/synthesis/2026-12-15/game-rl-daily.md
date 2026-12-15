---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-15)"
type: synthesis
created: 2026-12-15
updated: 2026-12-15
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, marl, self-play, population-based-training, foundation-models, world-models, game-world-models, pcg, procedural-content-generation, benchmarks, game-benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, offline-rl, mapf, pokemon-vgc, minecraft, atari, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-15)

- **Date**: 2026-12-15
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM game agents, NPC intelligence, bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models, model-based RL, offline RL).
- **Paper count**: **14 entries** — **11 new to this wiki** (first detailed coverage here) and **3 cross-listed** (marked ↺) from sibling digests published 2026-12-15. Cross-listed entries are the freshest primary coverage of a requested topic; each links to its earlier report and is not counted as new.
- **Window / method**: arXiv Export API sweep run 2026-12-15 (the `websearch` tool returned cancelled on retry, as on previous days, so no web search is used). Verified category totals by `submittedDate`: **Dec 9 `cs.AI`=246/`cs.LG`=229/`cs.MA`=14/`cs.GT`=10/`cs.CL`=92/`cs.IR`=16; Dec 10 `cs.AI`=260/`cs.LG`=224/`cs.MA`=8/`cs.GT`=6/`cs.CL`=98/`cs.IR`=20; Dec 11 `cs.AI`=239/`cs.LG`=204/`cs.MA`=14/`cs.GT`=7/`cs.CL`=82/`cs.IR`=11; Dec 12 `cs.AI`=55/`cs.LG`=68/`cs.MA`=2/`cs.GT`=1/`cs.CL`=29/`cs.IR`=2; Dec 13 `cs.AI`=4/`cs.LG`=5/`cs.MA`=0/`cs.GT`=0/`cs.CL`=2/`cs.IR`=1; Dec 14 and Dec 15 = 0 in all six categories**. The Dec-12 totals have grown since today's siblings' morning spot-checks (`cs.AI`=37/`cs.LG`=34 at 02:10Z in [[synthesis/2026-12-15/arxiv-ai-search]]) — the Dec-11/12 batches were still indexing this morning; Dec 13 is now partially visible (all 4 Dec-13 `cs.AI` + all 5 `cs.LG` papers enumerated here — none is a game paper) and Dec 14–15 = 0 visible is announcement lag, **not** "no papers submitted" (same conclusion as today's siblings, whose freshest marker was Dec-12 07:50Z `2612.19736`). Sweeps: ~40 all-time topic lanes (game+RL, game agent, LLM+game, Minecraft, Atari, StarCraft, NetHack, Dota, self-play+game, MARL+game, PCG exact phrase, level generation/design, game benchmark, NPC, world model variants, interactive/playable world, MAPF, Hanabi, Pokémon, card games, Slay the Spire/Tales of Tribute/GuanDan, ARC-AGI, population-based/open-ended, curiosity/imitation/offline/hierarchical/model-based RL+game, robot soccer, Werewolf/Avalon; top-40 per lane) plus windowed Dec 11–13 lanes (incl. full `cs.MA`=17 and `cs.GT`=9 enumerations) plus exact-phrase window lanes for 2026-11-28 → 2026-12-13 → **1,317 unique candidates** combined, deduplicated by arXiv base ID against the whole wiki (**12,010 IDs** at analysis time; window ≥2026-11-28 subset = 197 papers, 82 new to the wiki, of which 11 are game-relevant enough for detailed entries here and the rest are tangential or already-covered — see Coverage notes). Affiliations for new entries from arXiv HTML headers and PDF first pages (Xatu prints no institution, only the author's email — marked not stated, not inferred); affiliations for ↺ entries as in the sibling reports. Condensed abstracts; all metrics author-reported. Temp cache only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/game-rl-2026-12-15/`, deleted after use; no `raw/` changes.
- **No 2026-12-14 game-rl-daily exists** (the series ran 2026-12-12, 2026-12-13, then today); the Dec-11/12 batches therefore enter this digest as flagged catch-ups where the game lanes surface them, dated in their entries. Freshest new entry: Dirtflow (2026-12-12 20:43Z).
- **Language**: English, matching the source papers.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game RL | Xatu (Pokémon VGC) | Lightweight cloned policy (1.4 GPU-hours) + robust one-turn matrix-game search with a safe-exploitation guarantee + two-scale opponent adaptation across a best-of-three set and repeated ladder matches: top 1% of the public ladder, 75.6% of pre-registered sets won, won every series vs six invited experts up to a Worlds top-8 finisher |
| 2 | Game RL | SealWM | Structured world model (semantic + geometry + motion decomposition of the RSSM state) for model-based RL imagination: Atari100k IQM +65.1% and DMC mean return +31.6% over DreamerV3 (author-reported) |
| 3 | Game RL ↺ | CardKS | Residual key-structure modeling for combinatorial card games: per-action residual-hand search retrieves a Top-K support for a candidate-conditioned Actor–Critic trained by online PPO self-play; new KSCB human-expert benchmark (GuanDan/DouDizhu) + KSPlay simulator |
| 4 | Game RL ↺ | Tales of Tribute transformer RL | Transformer RL agent over embedded game states/legal actions for the IEEE CoG Scripts-of-Tribute competition: beats the prior purely-neural agent, competitive with strong search agents (no win rates in abstract) |
| 5 | Game AI Bot | CoGrow | Planner–controller co-evolution for long-horizon tasks: an executable LLM planner harness and low-level controllers adapt to each other via execution feedback and targeted online RL — relative gains +9.3% Minecraft / +76.9% Craftax / +21.4% RoboCasa vs strongest baselines |
| 6 | Game AI Bot | Scalable MAPF-PC (LaCAM-PC) | MAPF with precedence constraints at new scale: task-progress-augmented configurations + precedence donation; solves up to 91.7% of 5,020 benchmark instances (CBS-PC 2.6%, PBS-PC 24.0%) and scales to 6,000 agents / 12,000 goals |
| 7 | Game Foundation Models | DECODE | Self-distillation for long autoregressive video generation that decouples drift from unpredictable content (Drift Grafting + low-frequency Target Projection + Content-root Anchor): beats SOTA self-distillation on VBench-Long and drift-sensitive metrics |
| 8 | Game Foundation Models | WorldRehearsal | Training-free agent harness around a frozen video world model (harness reasons/plans/keeps persistent state; generator only renders): +31.84 pts navigation, +36.92 pts scene revisits across five backbones |
| 9 | Game Foundation Models | SemWM | Data-efficient streaming world models: semantic action priors + staged causal adaptation + 4-step distillation on frozen MiniMax-H3 with ~10K labeled clips per view (first- and third-person) |
| 10 | Procedural Content Generation | Dirtflow (Minecraft editing) | TRELLIS 1.0 3D backbones adapted to read/predict Minecraft block states with a categorical readout: text-guided generation/editing inside a player-selected region, world outside preserved exactly; 53/96 constructed tests connect correctly (0/96 without block channels) |
| 11 | Game Benchmarks | WorldAA | Unified world-model evaluation framework (4 task categories × 8 capability dimensions, WorldAAKit): 20 models × 24 benchmarks, coverage-aware WorldAA Index — visual quality/single-task strength ≠ accurate dynamics or long-horizon execution (scope: general world models, not game-specific) |
| 12 | Game Benchmarks | PhyEvo-Bench | Physical state-evolution benchmark with State-Persistence + Interaction-Evolution criteria over 18 predictive/generative models, plus training-free History-Guided State Rectification (scope: general world models) |
| 13 | Related techniques ↺ | ATLAS | Per-agent latent vectors (vs COMPASS's single shared latent) for inference-time search over MARL policy families: new SOTA on 14 scenarios × 3 environments up to 200 agents, up to +45% at scale (NeurIPS 2026 per sibling) |
| 14 | Related techniques | AptMem (What Memory Do World Models Need?) | Per-attention-head adaptive memory (learned KV summaries + retained exemplar KV, allocated by response error) for interactive video world models: WBench quality comparable to full-history KV at lower latency and peak GPU memory |

---

## 1. Game RL

### 1.1 Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC
- **Authors:** Xin Li (single author)
- **Affiliation:** Not stated — the PDF first page prints only the author's email (`yexun3xiao@gmail.com`); no institution is named and none is inferred
- **Venue:** Not stated
- **Links:** [arXiv:2612.20094](https://arxiv.org/abs/2612.20094) · [PDF](https://arxiv.org/pdf/2612.20094)

**Abstract (condensed).** *New entry: submitted 2026-12-12; surfaced in today's windowed Pokémon/`cs.MA` lanes and in no earlier digest (the Dec-12 `cs.MA` enumeration is just 2 papers, this is one of them).* Pokémon VGC is a simultaneous-move, stochastic, imperfect-information doubles game played in best-of-three (Bo3) sets, where existing strong agents train for hundreds of GPU-hours and treat every game independently. **Xatu** instead studies repeated-opponent play at two time scales: a **small policy cloned from human Bo3 games (1.4 GPU-hours on a single consumer GPU)** is paired with two lightweight laptop-CPU mechanisms — (1) a **robust one-turn matrix-game search** that anchors choices to the cloned prior while guarding against the opponent's worst plausible reply, carrying a formal safe-exploitation guarantee, and (2) **two-scale adaptation** tracking opponent behavior and hidden parameters across both games of a set and across repeated matches. In controlled multi-team evaluations Xatu outperforms classical game-theoretic baselines (Pure Nash equilibrium, Restricted Nash Response) and its own ablations without cover or adaptation, and a domain-independent noisy matrix-game benchmark reproduces the same ranking outside Pokémon. On the public ranked ladder, pre-registered 225-set runs on fresh accounts reached the **top 1% of ranked accounts**, with the final configuration winning **75.6%** of its sets; against six invited tournament experts up to a World Championships top-8 finisher, the frozen agent won **12 of 18 mirror sets and every three-set series** (author-reported). Scope note: imitation-cloned prior + search/adaptation rather than RL training from scratch — the RL-free, compute-light end of competitive-game agents, in explicit contrast to the hundreds-of-GPU-hours agents it positions against.

**Key innovations.**
- Repeated-opponent structure as the problem (within-set and across-set adaptation), instead of treating every game as an anonymous one-shot — the adaptation unit is the *series*, not the turn.
- Safe-exploitation search: worst-plausible-reply guard anchored to a cloned human prior, with a formal guarantee — classical equilibrium baselines are beaten in controlled play *and* on the live ladder.
- Pre-registered live-ladder evaluation (225 sets, fresh accounts, top 1%) plus expert series vs named-calibre opponents (Worlds top-8 finisher) — deployment-grade evidence unusual for a single-author paper; the domain-independent noisy matrix-game benchmark reproducing the ranking guards against a Pokémon-only artifact.

### 1.2 SealWM: Structured Visual World Model for Reinforcement Learning
- **Authors:** Rui Yang, Yiren Lu, Yiran Qiao, Yunlai Zhou, Jing Ma
- **Affiliation:** Case Western Reserve University (all five authors, equal contribution) — per arXiv HTML header
- **Venue:** Not stated
- **Links:** [arXiv:2612.10177](https://arxiv.org/abs/2612.10177) · [PDF](https://arxiv.org/pdf/2612.10177)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-07 (cs.CV only, so the game lanes missed it); verified absent from the whole wiki.* Model-based RL improves sample efficiency by training policies on imagined trajectories, but most methods learn world-model representations via RGB reconstruction — and accurate visual reconstruction does not guarantee the model captures the mechanisms governing how the world evolves. **SealWM** organizes the deterministic recurrent state of a recurrent state-space model (RSSM) around complementary **semantic and physical representations**, the physical split further into **geometry and motion** components (the HTML method section adds pre-observation prediction plus semantic/physical predictive supervision and directed recurrent communication between components), which exchange information to jointly model action consequences. Experiments on **Atari100k and the DeepMind Control Suite** improve over DreamerV3 on both — **Atari100k IQM +65.1%** and **DMC mean return +31.6%** (author-reported). This is the model-based-RL lane for games in today's digest: the contribution is representation structure for imagination, evaluated directly on Atari.

**Key innovations.**
- Functional specialization inside the RSSM state (semantic / geometry / motion) with inter-component communication — structure-matching the dynamics instead of hoping RGB reconstruction induces it.
- Headline gains are on the standard sample-efficient benchmarks (Atari100k human-normalized IQM, DMC return) against DreamerV3, the incumbent world-model RL baseline — directly comparable to the model-based game-RL literature rather than a bespoke game.

### 1.3 CardKS: Residual Key-Structure Modeling for Long-Horizon Decisions ↺
- **Authors:** Zhenxin Lin, Zhouzheng Xu, Yuchen Zou, Wenhao Chen, Jianyu Chen, Anzheng Wang, Yonggao Tang, Hao Huang, Yun Rui, Kai Chen, Haibiao Chen
- **Affiliation:** AI Product Center, Kingsoft Corporation; Seayoo, Kingsoft Corporation; School of Information and Electronic Engineering, East China Normal University; Academy of Advanced Interdisciplinary Studies, Wuhan University; School of Integrated Circuits, Harbin Institute of Technology, Shenzhen — per sibling report, arXiv PDF first page
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-15/arxiv-ai-search]] §6.1; not counted as new.
- **Links:** [arXiv:2612.18124](https://arxiv.org/abs/2612.18124) · [PDF](https://arxiv.org/pdf/2612.18124)

**Abstract (condensed).** In combinatorial card games each action reorganizes the remaining hand into different playable combinations, so return-based value filtering — trained on sparse, delayed rewards with extensive self-play — can prematurely exclude structure-preserving actions before the policy explores them. **CardKS** computes each legal action's directly induced residual hand, runs bounded depth-first search with optimistic upper-bound pruning over feasible arrangements (disjoint complete covers by legal combinations), and scores them with a linear structural-value function (remaining group burden, preserved combination assets, control potential) calibrated from human-expert decisions to retrieve a compact Top-K candidate support; a candidate-conditioned Actor–Critic then learns long-horizon decisions via **online PPO self-play**. The authors also construct **KSCB**, a de-identified human-expert benchmark for GuanDan and DouDizhu, and **KSPlay** for high-throughput rule simulation/parallel evaluation. Author-reported consistent gains over domain-specialized baselines across GuanDan, DouDizhu, and Gin Rummy, including equal-budget retrained structural ablations and Top-K sensitivity analyses (no headline numeric wins in the abstract). Industry note: the first two affiliations are Kingsoft game entities — the closest game-company authorship in today's §1 (see §6).

**Key innovations.**
- Structure-preserving candidate retrieval *before* the policy acts: explicit residual-hand combinatorics as the action-support prior, instead of pure learned value ranking under sparse rewards.
- Benchmark + simulator shipped with the agent (KSCB human-expert data, KSPlay throughput) — the evaluation infrastructure is part of the contribution (cross-ref §5).

### 1.4 A Transformer-Based Architecture for Reinforcement Learning in Tales of Tribute ↺
- **Authors:** Dominik Budzki, Jakub Kowalski
- **Affiliation:** Institute of Computer Science, University of Wrocław, Poland (both authors) — per sibling reports, arXiv HTML header
- **Venue:** IEEE Conference on Games 2026 (Scripts of Tribute / Tales of Tribute AI Competition; per arXiv header via sibling reports)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-15/arxiv-daily]] §6.1 and [[synthesis/2026-12-15/arxiv-ai-search]] §6.2; not counted as new.
- **Links:** [arXiv:2612.18784](https://arxiv.org/abs/2612.18784) · [PDF](https://arxiv.org/pdf/2612.18784)

**Abstract (condensed).** Collectible card games combine hidden information, stochastic draws, large action spaces, and long-term strategic dependencies. The authors present a **transformer-based RL agent** for this setting that reasons over embedded representations of game states and legal actions, evaluated in **Scripts of Tribute**, the framework of the Tales of Tribute AI Competition (annual, IEEE Conference on Games). Author-reported: it **outperforms the previously published purely neural-network-based agent** for this game and is **competitive against strong search-based agents** — no numeric win rates in the abstract (flagged in both sibling reports). The only classic-game RL *training* paper in the Dec-11 batch besides CardKS (the windowed `game`+`reinforcement learning` lane for Dec 11–13 returns exactly this one paper).

**Key innovations.**
- Transformer-over-state-and-legal-actions as the policy architecture for a hidden-information CCG — set-structured reasoning over the legal-action set rather than a fixed action head.
- Neural-vs-search positioning in an established competition framework (beats prior neural agent, competitive with search) — the honest gap (no numbers in abstract) is carried over from the sibling reports unchanged.

**Classic-game lanes — honest thin beyond §1.1–1.4.** Window lanes 2026-11-28 → 2026-12-13 verified today: `Atari` = 5 hits (Pot of Gold, Cloning Atari Worlds, Laplacian Flows, LOCAL, finite-sample clone-invariant evaluation — all already in wiki, none Dec 11–13); `StarCraft` = 4 hits (all in wiki); `NetHack` = 1 hit (NetHack+ `2612.06161`, in wiki); `Dota` lane = 0 new; `game agent` exact phrase = 4 hits, all in wiki (PlayBench `2612.17023`, Game-Agents-as-Zero-Shot-Robots, JoyTwin, action-history-copying). Dec 11–13 windowed lanes: `game`+RL = 1 (Tales, §1.4), `self-play` = 1 (CardKS, §1.3), `Atari`/`StarCraft`/`game agent`/`NPC` = 0. No fresh Go/chess/poker training paper in window (the Dec-05 Liar's Poker self-play and Dec-03 chess-tandem papers remain earlier coverage). §1.2's SealWM is the only fresh Atari-*evaluated* training result today (Dec-07 catch-up).

---

## 2. Game AI Bot

### 2.1 CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks
- **Authors:** Kaichen He, Siyuan Cao, Zihao Wang, Yitao Liang, Zilong Zheng, Yiwu Zhong
- **Affiliation:** School of Intelligence Science and Technology, State Key Laboratory of General AI, Peking University (He, Cao, Wang, Liang, Zhong); Beijing Institute for General Artificial Intelligence (Zheng) — per PDF first page
- **Venue:** Not stated (project page `github.com/PKU-VaLuE-Lab/CoGrow` in abstract/comment)
- **Links:** [arXiv:2612.18192](https://arxiv.org/abs/2612.18192) · [PDF](https://arxiv.org/pdf/2612.18192)

**Abstract (condensed).** *New entry: submitted 2026-12-11; the only new LLM-planner game-agent paper in the Dec-11 batch (found via the windowed Minecraft lane).* Agentic long-horizon approaches pair a high-level LLM planner, which decomposes tasks into skills, with low-level controllers — but the planner's skill decomposition may not match controller capabilities: coarse skills are hard to learn, overly fine skills make planning hard. **CoGrow** co-evolves the two sides through closed-loop execution: the planner is an **executable harness** (a large pretrained model organizing skills), the controller is an action policy following skill instructions; execution feedback identifies **bottleneck stages** and improves controllers through **targeted online RL**; when local learning plateaus and failures persist, the planner harness is refined and the affected controllers learn the new skills. Across Minecraft, Craftax, and RoboCasa it achieves **relative gains of 9.3%, 76.9%, and 21.4%** respectively against the strongest baselines (author-reported). Scope note: RoboCasa is robotic manipulation; the first two environments are games, and the Minecraft lane (`Minecraft` + agent/LLM, Nov 28–Dec 13 = 6 hits) contains no other new entry today.

**Key innovations.**
- Co-evolution instead of one-sided adaptation: the planner's skill granularity is itself revised when controller learning plateaus — bottleneck diagnosis decides *which side* to change.
- Hierarchical RL with a learning planner: targeted online RL on bottleneck stages only, rather than uniform fine-tuning of all controllers.
- The +76.9% Craftax relative gain (learning skills from scratch) vs +9.3% Minecraft (organizing pretrained skills) split shows where the mechanism pays: building the skill library, not just prompting it.

### 2.2 A Scalable Configuration-Search Framework for Multi-Agent Path Finding with Precedence Constraints
- **Authors:** Viraj Parimi, Brian C. Williams
- **Affiliation:** Massachusetts Institute of Technology — per PDF first page
- **Venue:** Not stated (code + project website in PDF)
- **Links:** [arXiv:2612.10390](https://arxiv.org/abs/2612.10390) · [PDF](https://arxiv.org/pdf/2612.10390)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-07; verified absent from the whole wiki.* Multi-Agent Path Finding with Precedence Constraints (MAPF-PC) requires ordered goal sequences under arbitrary acyclic goal dependencies. CBS-PC is complete and optimal but demonstrated only at dozens of agents; PBS-PC reaches hundreds by sacrificing both guarantees; scalable priority-inheritance/lazy-configuration-search methods (PIBT, LaCAM) don't transfer directly because active goals depend on task progress, and an agent blocked by precedence may be unable to resolve the blockage itself. The authors augment joint configurations with **task progress** and introduce **precedence donation** — priority propagated through the dependency graph to the agents owning the blocking goals — and build three planners: **PIBT-PC** (fast online, incomplete), **LaCAM-PC** (PIBT-PC inside lazy configuration search, complete), and **LaCAM\*-PC** (retained/rewired configuration graph, anytime improvement, eventual optimality). On a released benchmark of **5,020 standard instances** (14 maps, varying goal-sequence lengths/precedence structures) the methods solve **up to 91.7%** vs **2.6%** (CBS-PC) and **24.0%** (PBS-PC), staying within **3% of sum-of-loss** on jointly solved instances, and scale to **6,000 agents / 12,000 goals** — over an order of magnitude beyond the previously reported MAPF-PC frontier (author-reported). Scope note: classical planning, not a learned bot — included as the multi-agent navigation substrate for game/RTS/crowd agents, as with DLG/Lazy-CBS-RTC in earlier digests; its benchmark is also a §5 asset.

**Key innovations.**
- Precedence donation as the missing transfer mechanism: priority inheritance extended along the *dependency* graph, so a blocked agent can effectively borrow the blocker-owner's priority.
- A completeness ladder (incomplete-fast → complete → anytime-optimal) sharing one coordination core, with the benchmark released at 5,000+ instances — the scale claim is benchmarked, not anecdotal.

**Game AI Bot — honest thin otherwise.** No new LLM-NPC paper (`non-player character` lane Nov 28–Dec 13 = **0**, verified today), no new Minecraft LLM-agent systems paper besides CoGrow (§2.1; the other Minecraft+agent window hits — DuplexWorld-Omni, CoWorld, EditableWorlds, action-history-copying, LiveCraft — are already in the wiki), and the Dec-11 `cs.MA` enumeration (14 papers) contains no other game-playing bot (ATLAS is §7.1; the rest is enterprise/swarm/economics systems work). The Dec-13 papers (9 enumerated) contain no game agent.

---

## 3. Game Foundation Models

### 3.1 DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation
- **Authors:** Xiaoxi Liang, Yishan Huang, Jiasheng Zhang, Renlong Chen
- **Affiliation:** Philo AI (Liang, Zhang, Chen); University of Hong Kong (Huang) — per PDF first page
- **Venue:** Not stated (project page/code in PDF)
- **Links:** [arXiv:2612.18615](https://arxiv.org/abs/2612.18615) · [PDF](https://arxiv.org/pdf/2612.18615)

**Abstract (condensed).** *New entry: submitted 2026-12-11.* Autoregressive video generation — a key building block for world models and game engines — suffers severe drift over long rollouts. On-policy self-distillation (OPSD) gives denser supervision than Forcing-based methods but degrades or gains little; the authors find **drift co-occurs with natural motion**, and the resulting unpredictable content degrades OPSD's regression loss. **DECODE** decouples unpredictable content from drift on both sides: data-side **Drift Grafting** adds (student online rollout − real video) onto the clean history, preserving real content while carrying the student's own drift; training-side **Target Projection Supervision** makes the teacher supervise only the **low-frequency band**, avoiding the unpredictable high-frequency details grafting superimposes; plus a **Content-root Anchor** keeping the opening clean. DECODE surpasses current SOTA self-distillation methods on **VBench-Long** and additional drift-sensitive metrics (author-reported; no numeric tables in the abstract). Scope note: general AR video generation (world-model/game-engine infrastructure), no game environment evaluated — the game relevance is long-horizon interactive generation stability, the same requirement as CSF/RTR in earlier digests.

**Key innovations.**
- Diagnosis first: drift and natural motion co-occur, so regression-to-clean-video punishes unpredictable-but-correct content — the fix separates the two signals instead of strengthening the loss.
- Drift Grafting keeps the student's error in-context (on-policy) without contaminating the content target; low-frequency-only teacher supervision is the complementary guard on the loss side.

### 3.2 WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models
- **Authors:** Yangbo Bian, Donghai Hong, Jiayi Zhou, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **Affiliation:** Peking University (all authors); Physis AI (Dai, Ji, Chen) — per PDF first page
- **Venue:** Not stated (project website in PDF)
- **Links:** [arXiv:2612.13168](https://arxiv.org/abs/2612.13168) · [PDF](https://arxiv.org/pdf/2612.13168)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-08; verified absent from the whole wiki.* Pretrained video models trade visual fidelity against reliable instruction-following and scene consistency over long interactions. **WorldRehearsal** is a **training-free** agent system that separates world reasoning/memory from visual generation: a system harness interprets instructions, plans motion, and maintains a **persistent world state**, while a **frozen** video model synthesizes visual observations; visual references and prompts convey plans and memory to the generator, whose outputs feed subsequent interactions. Across **five backbones** it achieves average improvements of **31.84 pts in navigation** and **36.92 pts in scene revisits** while largely preserving image quality (author-reported). The harness/generator split is the foundation-model analogue of CoGrow's planner/controller split (§2.1): capability from orchestration around a frozen generator, not from retraining it.

**Key innovations.**
- Training-free control+memory wrapper with a persistent state owned by the harness — the generator becomes a renderer of harness state (contrast CS:WM's code-engine state, 2026-12-13 §3.1, achieved by generation instead of code).
- Backbone-agnostic evaluation (five frozen video models, navigation + revisit gains separated) isolates the harness contribution from any single generator.

### 3.3 SemWM: Data-Efficient Streaming World Models with Semantic Action Priors
- **Authors:** Yuyao Li, Ziyang Zhang, Yubin Jing, Haofan Wang, Yichen Gong
- **Affiliation:** Tsinghua University (Li); Peking University (Zhang); Georgia Institute of Technology (Jing); Lovart AI (Wang, Gong) — per PDF first page
- **Venue:** Not stated (PDF headed as a LovartResearch technical report dated November 2026; arXiv submitted 2026-12-07; project page/code/weights in abstract)
- **Links:** [arXiv:2612.10366](https://arxiv.org/abs/2612.10366) · [PDF](https://arxiv.org/pdf/2612.10366)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-07; verified absent from the whole wiki. Industry-adjacent: Lovart AI co-authorship (see §6).* Interactive streaming world models usually need large-scale action-labeled data and control branches trained from scratch, and converting an offline model to a few-step streaming generator under lightweight fine-tuning easily degrades it. **SemWM** builds first-person and third-person **four-step streaming world models on the frozen MiniMax-H3 backbone with roughly 10K labeled clips each**: a learnable **semantic action bank initialized from motion-descriptive sentences** is optimized jointly with attention LoRA (using the pretrained text-following prior instead of a from-scratch control branch); staged adaptation introduces full-clip block-wise causal attention, then a sliding-window KV cache + first-chunk attention sink; finally online causal-consistency distillation + autoregressive distribution-matching distillation yield the 4-step generator. Action-control and VBench evaluations on held-out sets show reliable action following, smooth switching, and consistent visual quality at four denoising steps; ablations confirm semantic initialization/joint updates are essential, and staged adaptation beats direct sliding-window training under the same budget (author-reported; no headline numeric scores in the abstract). Scope note: general streaming world models (first-person views are game-like control, but no game environment/benchmark is evaluated).

**Key innovations.**
- Language-prior action conditioning: the control interface is initialized from motion descriptions and co-trained with LoRA — data efficiency (~10K clips/view) comes from reusing the text prior, not from a new control tower.
- Staged conversion (causal → windowed/sink → distilled) as an ablation-backed recipe: changing causal direction and history truncation simultaneously is diagnosed as the degradation source and sequenced apart.

---

## 4. Procedural Content Generation

### 4.1 Dirtflow: Adapting 3D Generative Models for Minecraft World Editing
- **Authors:** Ivan Banny (single author)
- **Affiliation:** Eindhoven University of Technology — per PDF first page
- **Venue:** Not stated (code repository in PDF)
- **Links:** [arXiv:2612.20237](https://arxiv.org/abs/2612.20237) · [PDF](https://arxiv.org/pdf/2612.20237)

**Abstract (condensed).** *Freshest new entry today: submitted 2026-12-12 20:43Z (cs.CV only).* Dirtflow generates and edits Minecraft structures from text and the surrounding blocks: the player selects a region and describes the desired change; the model produces valid game blocks within it and **preserves the world outside it exactly**. The method adapts the pretrained 3D backbones of **TRELLIS 1.0** to read block states and predict them directly, replacing its mesh/appearance decoders with a **categorical readout**, trained on Minecraft schematics using **6 L4 GPUs**. It generates recognizable houses and trees, completes partial structures, and adapts construction to existing terrain, but struggles with details and complex requests. In constructed tests, **53 of 96** generations make the required connections to existing blocks and preserve specified openings; **disabling the block-information channels in both stages reduces this to none**; material-stage conditioning also improves block choices during completion and repair; failures are traced to the geometry/material separation, with continued geometry-reconstruction gains from more structure training (author-reported). This is generative content editing of a real game world — PCG by adaptation of a pretrained 3D generator, not PCGRL.

**Key innovations.**
- Pretrained-3D-generator transfer to discrete game blocks: TRELLIS backbone kept, mesh/appearance decoders replaced by a categorical block readout — editing competence without training a game model from scratch.
- The block-information ablation is absolute (53/96 → 0/96 connections/openings): conditioning on surrounding blocks is doing *all* of the boundary-respecting work, which is precisely the property world-editing needs.
- Honest failure attribution (geometry/material separation) with a measured scaling direction (more structure training → better geometry reconstruction).

**PCG exact lanes — correction to yesterday's series.** Verified today with window queries (2026-11-28 → 2026-12-13): `all:"procedural content generation"` = **1 hit** and `all:"level generation" AND all:"game"` = **1 hit** — both the same paper, **ReWARD** `2612.17732` (Dec 10), which is **already in the wiki** ([[synthesis/2026-12-14/arxiv-daily]] §6.4: cross-domain reward estimation for PCGRL level generation, +12.1% relative unseen-domain controllability). This corrects the 2026-12-13 digest's "exact-phrase lane = 0" claim (its parser/query missed this hit); there is still **no new** exact-phrase PCG paper — Dirtflow (§4.1) is today's only new generative-content entry, and no new RL-for-level-generation paper exists in window beyond ReWARD. NPC exact lane (`non-player character`) = **0** in window (see §2 note).

---

## 5. Game Benchmarks

### 5.1 WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis
- **Authors:** Junshu Pan, Zhixiang Zhou, Xingyu Hu, Wenhan Wang, Kejia Bian, Xiaoyang Yuan, Ji Zhao, Yuanshi Wang, Zongkai Liu, Ningxin Hu, Tiancheng Yu, Tiancheng Han, Jiayin Chen, Kaipeng Zhang, Bin Fu, Tianxing Chen, Yu Qiao, Qiaosheng Zhang, Wenqi Shao
- **Affiliation:** MassLab@SII; Shanghai Innovation Institute (most authors dual-affiliated 1–2 as printed); The University of Hong Kong (Tianxing Chen) — per PDF first page
- **Venue:** Not stated (Artificial Analysis leaderboard + WorldAAKit code in PDF)
- **Links:** [arXiv:2612.13258](https://arxiv.org/abs/2612.13258) · [PDF](https://arxiv.org/pdf/2612.13258)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-08; verified absent from the whole wiki. Scope note: general world-model evaluation (incl. embodied/manipulation paradigms), not a game benchmark — included because playable-game world models are evaluated inside this framework's video-generation/world-model categories, and its coverage-aware indexing addresses the cherry-picked-benchmark failure mode of game/world-model leaderboards.* Heterogeneous evaluation protocols, model interfaces, and execution environments hinder systematic comparison across world-model paradigms (general world models, world-action models, VLA policies, video generation, foundation models). **WorldAA** characterizes capabilities across **4 task categories × 8 capability dimensions**, implemented via **WorldAAKit**, which automates model–benchmark matching while preserving native protocols and traceability; **20 models × 24 benchmarks** are evaluated and a **WorldAA Index** disentangles supported-task performance from coverage-aware overall performance. Findings: growing cross-paradigm capability overlap, yet strengths remain task-dependent — foundation models rival specialized policies on selected manipulation tasks, strong world understanding/planning does not imply reliable physical execution, and high visual quality + strong single-task performance do not imply accurate physical dynamics or robust long-horizon execution (author-reported).

**Key innovations.**
- Coverage-aware scoring (supported-task vs overall) as the headline methodological move: a model is no longer rewarded for only entering benchmarks it wins.
- One harness (WorldAAKit) across five paradigms with native-protocol preservation — comparability without flattening each benchmark's own protocol.

### 5.2 Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification (PhyEvo-Bench)
- **Authors:** Liming Wan, Lisheng Wen, Lei Zhang
- **Affiliation:** Chongqing University (all three authors) — per arXiv HTML header
- **Venue:** Not stated
- **Links:** [arXiv:2612.10183](https://arxiv.org/abs/2612.10183) · [PDF](https://arxiv.org/pdf/2612.10183)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-07; verified absent from the whole wiki. Scope note: predictive/generative world models in general, not a game environment.* Existing benchmarks cannot identify two failure modes — incoherent object states and unrealistic interaction responses. **PhyEvo-Bench** evaluates physical state evolution under two criteria: **State Persistence (SP)** — coherent object states across motion and occlusion scenarios — and **Interaction Evolution (IE)** — plausible responses to interaction conditions. Pilots on **18 predictive and generative models** show physically implausible states are frequent, especially **after occlusion and at the beginning of interaction**; the companion **History-Guided State Rectification (HSR)** is a training-free method using reliable early states to rectify later implausible states (author-reported advances; no numeric tables in the abstract).

**Key innovations.**
- Failure-mode-separated criteria (persistence under occlusion vs interaction response) instead of a single video-quality score — the two modes have different triggers (occlusion, interaction onset) and different fixes.
- HSR as a training-free rectification baseline shipped with the benchmark: benchmarks here come with a measured intervention, not just a leaderboard.

**Benchmark cross-refs (in-entry elsewhere):** KSCB human-expert benchmark + KSPlay simulator (§1.3); Xatu's domain-independent noisy matrix-game benchmark + pre-registered ladder protocol (§1.1); MAPF-PC's 5,020-instance benchmark (§2.2). No new dedicated *game* benchmark (Minecraft/Atari/game-agent suite) was both window-visible (Dec 11–13) and new to the wiki: the `benchmark`+`game` window lane returns Xatu (§1.1) plus in-wiki items only, and the Dec-11 `cs.MA`/`cs.GT` enumerations contain no game benchmark (AτA agentic-economies §6.3 in [[synthesis/2026-12-15/arxiv-daily]] is a marketplace-agent benchmark, not a game suite — see Coverage notes).

---

## 6. Industry Game AI

**Honest thin — no major-studio deployed-gameplay paper.** No Tencent/NetEase/EA/Ubisoft/Krafton-style studio paper was both fresh (Dec 11–13) and new to the wiki. Closest industry signals in today's entries: **Kingsoft / Seayoo** authorship on CardKS (§1.3 ↺ — a game company's card-game agent *with* a human-expert benchmark, but no player-facing deployment numbers in the abstract); **Lovart AI** co-authorship on SemWM (§3.3 — an AI company, streaming world-model infra, no game deployment); **Philo AI** authorship on DECODE (§3.1); **Physis AI** dual affiliations on WorldRehearsal (§3.2). The Dec-10 Krafton deployed-teammate safety audit (`2612.17122`) remains in-wiki coverage ([[synthesis/2026-12-14/arxiv-daily]] §6.5) and is not re-counted. Real-time game-inference/serving: no new serving paper in window today (Reflex/TeleServe remain the in-wiki coverage from 2026-12-12).

---

## 7. Related Techniques

### 7.1 Coordinating RL Agents through Scalable Inference-Time Search (ATLAS) ↺
- **Authors:** Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe, Noah De Nicola, Claude Formanek, Ruan de Kock, Sasha Abramowitz, Omayma Mahjoub, Arnol Fokam, Simon Du Toit, Asim Osman, Siddarth Singh, Ulrich Mbou Sob, Willie Brink, Arnu Pretorius, Felix Chalumeau
- **Affiliation:** InstaDeep; Stellenbosch University; AIMS South Africa — per sibling reports, arXiv HTML header/footnotes
- **Venue:** Accepted at NeurIPS 2026 (per [[synthesis/2026-12-15/conference-digest]] §34 / PDF footer via sibling)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-15/arxiv-daily]] §6.2 and [[synthesis/2026-12-15/conference-digest]] #34; not counted as new. **Scope note:** MARL for large-scale systems control (power grids, traffic) in simulated/digital environments — no game environment evaluated; included as the transferable multi-agent coordination technique (test-time policy-family search).
- **Links:** [arXiv:2612.18577](https://arxiv.org/abs/2612.18577) · [PDF](https://arxiv.org/pdf/2612.18577)

**Abstract (condensed).** COMPASS builds a continuous family of policies conditioned on latent vectors that can be efficiently searched at test time, but requires all agents to share a single latent vector, limiting reachable joint policies. **ATLAS** gives **each agent its own latent vector** while still optimizing a joint objective — expanding the searchable joint-policy space at negligible computational cost with **no additional training**. Author-reported: new state-of-the-art on a **14-scenario benchmark across three environments**, scaling to teams of **up to 200 agents** widely out of distribution, with the lead sharpening with team size and compute, reaching **up to 45%** performance gain at scale (submitted 2026-12-11).

**Key innovations.**
- Per-agent latent conditioning as a strict enlargement of COMPASS's shared-latent search space — coordination capacity added at inference, not in training.
- Scale-dependent advantage (lead grows with team size/compute to +45%): the regime where game/RTS multi-agent systems actually operate.

### 7.2 What Memory Do World Models Need? (AptMem)
- **Authors:** Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- **Affiliation:** National University of Singapore (all four authors, as printed on PDF first page)
- **Venue:** Not stated (project page in arXiv source)
- **Links:** [arXiv:2612.13504](https://arxiv.org/abs/2612.13504) · [PDF](https://arxiv.org/pdf/2612.13504)

**Abstract (condensed).** *Catch-up entry: submitted 2026-12-08; verified absent from the whole wiki.* Interactive video world models must preserve appearance/spatial layout on revisits, but retaining growing history as memory is costly: learned memory compression condenses into compact states yet loses fine detail/spatial consistency, training-free history selection keeps detail yet may discard what a later revisit needs, and combining them uniformly adds cost and attention competition between overlapping representations. **AptMem** tailors **each attention head's** history using long-range summaries, visual detail, or both: a **Summary Codec** learns compact KV summaries of long-range context while an **Exemplar Selector** retains representative original KV entries; **Response-based Head Allocation** measures how exemplar-only/summary-only/joint memory change each head's attention response versus full history, and (with KV storage) guides candidate assignments evaluated by whole-model response error and video quality with the backbone frozen. On **WBench**, AptMem achieves higher aggregate quality than the evaluated memory-reduction baselines and quality comparable to full-history KV, with lower latency and peak GPU memory in separate profiling (author-reported). Scope note: general interactive video world models — the revisit-consistency requirement for playable worlds (cf. PersistentMem 2026-12-13 §3.5, WorldRehearsal §3.2 here), not a game-playing agent.

**Key innovations.**
- Memory form as a *per-head* decision (summaries vs exemplars vs both) allocated by measured attention-response error — adaptivity at the granularity where the two memory types actually differ.
- Frozen-backbone evaluation against full-history KV (quality parity at lower latency/memory) frames memory reduction as an efficiency result with a quality floor, not a quality trade-off claim.

---

## Coverage notes

- **Visibility**: run 2026-12-15 (arXiv Export API; `websearch` cancelled on retry, unused). Verified totals: Dec 9 `cs.AI`=246/`cs.LG`=229/`cs.MA`=14/`cs.GT`=10/`cs.CL`=92/`cs.IR`=16; Dec 10 260/224/8/6/98/20; Dec 11 239/204/14/7/82/11; Dec 12 55/68/2/1/29/2; Dec 13 4/5/0/0/2/1; Dec 14–15 = 0 in all six. Dec-12 totals exceed this morning's sibling spot-checks (37/34) because the batch was still indexing at 02:10Z — indexing progress, not a content disagreement. Dec 13 is partially visible: all 9 Dec-13 `cs.AI`+`cs.LG` papers enumerated, none game-related (`α`-Smith is a workflow-fuzzing false positive on "level"). Dec 14–15 = 0 must not be read as "no papers submitted". Freshest new entry today: Dirtflow `2612.20237` (2026-12-12 20:43Z); freshest new *game-RL* entry: Xatu `2612.20094` (2026-12-12 16:18Z).
- **Catch-up entries** (submitted 2026-12-07 → 2026-12-12, verified absent from the whole wiki by base-ID dedup at 12,010 IDs, dated in-text): SealWM (Dec 7, cs.CV-only so game lanes missed it), PhyEvo-Bench (Dec 7), SemWM (Dec 7), MAPF-PC (Dec 7), WorldRehearsal (Dec 8), AptMem (Dec 8), WorldAA (Dec 8), CoGrow (Dec 11), DECODE (Dec 11), Xatu (Dec 12), Dirtflow (Dec 12). They are included because no earlier digest carried them (there was no 2026-12-14 game-rl-daily, and Dec-07/08 world-model papers fell between the Dec-13 digest's lanes), not because they are Dec-13 submissions — **zero entries are Dec-13 submissions** (none game-related exists in the visible Dec-13 batch).
- **§1 classic games**: fresh Dec-11/12 material is card/creature games only — Xatu (Pokémon VGC, §1.1), CardKS (GuanDan/DouDizhu, §1.3 ↺), Tales of Tribute (CCG, §1.4 ↺) — plus SealWM's Atari100k *evaluation* (§1.2). No new Atari/StarCraft/Dota/Go/chess/poker/NetHack training paper in window (lanes verified: Atari = 5 all-in-wiki, StarCraft = 4 all-in-wiki, NetHack = 1 in-wiki, Dota = 0 new). Self-play appears in CardKS (PPO self-play, §1.3); population-based training / open-ended learning: no fresh game paper (window hits are in-wiki, e.g. Balanced Population Evolution robot soccer Dec-09, already covered).
- **Game AI Bot / NPC**: CoGrow (§2.1) is the only new LLM-planner game-agent paper; NPC exact lane = 0 (Nov 28–Dec 13, verified today); `game agent` exact = 4 hits all in-wiki. MAPF-PC (§2.2) is classical planning substrate, scoped as such.
- **PCG**: see §4 correction note — exact-phrase and level-generation+game lanes each = 1 hit in window (ReWARD `2612.17732`, Dec 10, already in [[synthesis/2026-12-14/arxiv-daily]] §6.4), correcting the 2026-12-13 digest's "= 0" claim; no *new* exact-phrase PCG paper. Dirtflow (§4.1) is generative Minecraft editing (pretrained-3D transfer), not PCGRL.
- **Industry (§6)**: honest thin — Kingsoft/Seayoo (CardKS §1.3), Lovart AI (SemWM §3.3), Philo AI (DECODE §3.1), Physis AI (WorldRehearsal §3.2) are the closest signals; no major-studio gameplay/deployment paper and no new real-time serving paper in window.
- **Excluded as tangential** (checked in sweeps, not counted): *Automating Auditing Games of Sandbagging* `2612.19345` (↺ sibling §6.3/§6 games-adjacent red-blue auditing *protocol*, LLM agents auditing sandbagging — game-theoretic setting, not gameplay); *A$\tau$A* `2612.19026` (↺ sibling; agentic-economies marketplace benchmark — users/providers, not a game suite); *When Debaters Are Self-Interested* `2612.18151` (↺ sibling; MAD free-riding public-goods game theory); *OSCP* `2612.13675` (Dec 8, NEW to wiki; ordered state-change auxiliary loss for foundation-model-agent RL on ALFWorld/WebShop/ScienceWorld — +9.5/+5.8pts over GRPO — interactive-text-agent RL with no game environment, related-technique adjacent at best); *Acting Without Knowing* `2612.10187` (Dec 7, NEW; LMM planning/prediction/transfer dissociation on virtual physics puzzles — benchmark-methodology adjacent, puzzles are not a named game); *Back to Structure / RelWorld* `2612.14321` (Dec 9, NEW; graph plug-in for general world models, no game env); *Communication-Aware Hybrid Quantum–Classical MARL* `2612.19648` (Dec 12, NEW; multi-source sensor tracking, no game); *Restorative Swarming* `2612.19277` / *Parametric Humans* `2612.19303` (Dec 11, NEW; LLM agent-network rehabilitation / personality models — no game to play); robot world models *Bri4Dge* `2612.19475`, *Robotic Reward-R1* `2612.19314`, *Action-Conditioned Video World Model as Robotic Data Platform* `2612.18985` (Dec 11, NEW; manipulation, no game env); *DashWorld* `2612.17885` (dashboard world-model benchmark, already in wiki); *Too Safe to Learn* `2612.20325` / *Encore* `2612.20324` (Dec 13 RL theory/distillation, no game env); *Beyond Sum-of-Costs MAPF* `2611.38760` (Nov 28 window-edge, NEW; EA-LNS execution-time MAPF — the MAPF-PC entry §2.2 is kept over it as the stronger, benchmark-scale planning result, and its Nov-28 date predates this series' catch-up window); economic-game theory hits in `cs.GT` Dec 11–13 (auctions, prophet inequalities, fair division) — agents are not playing a video/commercial game.
- **Already-in-wiki window items deliberately not re-featured** (dedup): KeyTree `2612.19717` (robot world-model RL post-training, sibling [[synthesis/2026-12-15/arxiv-paper-check]] one-liner), RSIGames-PlayBench `2612.17023`, DONK `2612.17162`, PersistentMem `2612.16990`, Pot of Gold `2612.15047`, Cloning Atari Worlds `2612.13841`, NetHack+ `2612.06161`, PokéWorld `2612.07628`, JoyTwin `2612.07498`, Upshot `2612.09260`, MERLIN `2612.09207`, Liar's Poker `2612.09196`, Skat league play `2612.10070`, Pokémon VGC replays `2612.12357` (Dec-08 predecessor to Xatu §1.1), GameStation `2612.05164`, Lumine 2 `2612.02332`, CounterStrike-25K (imitation learning dataset), ReWARD `2612.17732` (§4 note), plus the Dec-12/13 game-rl-daily entries (CS:WM, Waypoint-2, SCAPE, UnboundRun, RTR, DONK et al.).
- **Contradictions / discrepancies**: (1) PCG exact-lane count — the 2026-12-13 digest reported `procedural content generation` = 0 for Nov 28→Dec 13; today's verified re-query returns 1 (ReWARD `2612.17732`, Dec 10, already featured 2026-12-14). The Dec-13 claim is corrected here; no new PCG paper is created by the correction. (2) Dec-12 category totals vs this morning's siblings (indexing in progress at their 02:10Z spot-check; content conclusions identical). No inter-entry contradictions; in-text tensions carried: Xatu is imitation+search, not RL-from-scratch (§1.1 scoping); Tales/CardKS abstracts carry no headline win numbers (§1.3–1.4); DECODE/SemWM/WorldRehearsal evaluate no game environment (§3 scoping); Dirtflow's absolute success is 53/96 with detail failures (§4.1); WorldAA/PhyEvo are general world-model evaluations, not game benchmarks (§5 scoping).
