---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-08)"
type: synthesis
created: 2026-12-08
updated: 2026-12-08
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, marl, self-play, foundation-models, world-models, pcg, procedural-content-generation, benchmarks, game-benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, offline-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-08)

- **Date**: 2026-12-08
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM game agents, NPC intelligence, bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models, model-based RL, offline RL).
- **Paper count**: **16 entries** — **8 new to this wiki** and **8 cross-listed** (marked ↺) from earlier sibling digests. Cross-listed entries are included only where the requested topic would otherwise be empty or thin; each links to its earlier report and is not counted as new.
- **Window / method**: arXiv Export API sweeps (10 queries: game+RL, game agents+LLM, self-play, multi-agent games, world models, benchmarks, PCG, Atari/Minecraft/StarCraft/Dota/NetHack/Hanabi, poker/chess/Mahjong/Werewolf/Diplomacy, NPC/playtesting) sorted by submission date. That returned **245 entries, heavily overlapping across queries**; game-relevant hits were then deduplicated by arXiv ID against the existing wiki. Freshest submission in any lane is **2026-12-05**; the 2026-12-06/07/08 batches are not yet visible on arXiv. The effective recent window is **2026-09 → 2026-12-05**, weighted toward late November–early December.
- **Honesty notes**: `websearch` was unavailable in this session ("Web search cancelled"), so this is an **arXiv-only** sweep, not a live proceedings crawl; venue is stated only when present in arXiv metadata/comments. Affiliations come from arXiv HTML author blocks (PDF p.1 for two entries), with "not stated" where absent. **Abstracts below are condensed** from the arXiv metadata, not verbatim; **key innovations are my summary**. All numbers are **author-reported**, not independently reproduced. No full-text audit. Temp PDFs were written only under the pre-approved `/var/folders/q9/.../T/opencode/` directory and deleted after use; no `raw/` changes.
- **Language**: English, matching the source papers.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game RL | Outbidding and Outbluffing Elite Humans (Liar's Poker) | First elite-human-level multiplayer Liar's Poker agent, via R-NaD self-play with zero test-time compute |
| 2 | Game RL | Ad-Hoc Teamwork from Human Demonstrations | Recovers hidden human conventions from unlabeled Hanabi demos to build a better proxy-bot suite |
| 3 | Game RL | When Not to Exploit (LLM Poker Agents) | Opponent memory pays off against exploitable styles, but LLM "when to exploit" judgment is biased |
| 4 | Game RL | X-Box | Cross-embodiment self-play boxing: GNN whole-body tracker + PSRO strategies, zero-fall on real humanoids |
| 5 | Game AI Bot | The Idea Gap | ARC-AGI-3 failures are mostly missing *ideas*, not context, tools, time or a bigger model |
| 6 | Game AI Bot ↺ | ZETA | Dual-system VLM agent completes 20 hours of GTA V's main story |
| 7 | Game Foundation Models | Beyond Pixels | State-grounded video world models that can train on unpaired video |
| 8 | Game Foundation Models | Onto (Being Before Seeing) | Persistent interactive video worlds built on an explicit 3D scaffold |
| 9 | Game Foundation Models ↺ | PokéWorld | Long-context Pokémon world model with stateful and paired-rollout training |
| 10 | PCG ↺ | Stack more levels | Scaling PCG-generated Mario levels plus DRAIL for human-like play |
| 11 | Game Benchmarks | MERLIN | British military anti-submarine wargame released as an imperfect-information RL benchmark |
| 12 | Game Benchmarks ↺ | CounterPlay | 615 tasks across 108 games expose counterfactual-adaptation gaps in frontier models |
| 13 | Game Benchmarks ↺ | GameStation | Long-horizon multimodal agent benchmark on nine modern games |
| 14 | Industry Game AI ↺ | GameHorizon Suite | Tencent ARC's 5,000-hour AAA gameplay dataset and multi-horizon benchmark |
| 15 | Related techniques ↺ | VIMC | In-context visual RL using Monte-Carlo returns, without domain-specific pretraining |
| 16 | Related techniques | Recursive Collective Intelligence | Equal-budget ladder for multi-agent LLM collective intelligence, evaluated partly on Hanabi |

---

## 1. Game RL

### 1.1 Outbidding and Outbluffing Elite Humans: Mastering Liar's Poker via Self-Play and Reinforcement Learning
- **Authors:** Richard Dewey, János Botyánszki, Ciamac C. Moallemi, Andrew T. Zheng
- **Affiliation:** Allometry Labs; Columbia Business School; UBC Sauder School of Business
- **Venue:** NeurIPS 2026 (camera-ready)
- **Links:** [arXiv:2612.09196](https://arxiv.org/abs/2612.09196) · [PDF](https://arxiv.org/pdf/2612.09196)

**Abstract (condensed).** Poker-like games are a classic testbed for multiplayer dynamics, imperfect information and reasoning under uncertainty, but elite no-limit Texas hold'em play mostly reduces to heads-up exchanges. The authors present **Solly**, the first AI agent to reach elite human play in **Liar's Poker**, a game with continuous multi-player engagement, independent hand distributions and a rebid rule that encourages bluffing. Solly is trained by self-play using an extension of **Regularized Nash Dynamics (R-NaD)** — model-free, actor-critic deep RL — with **zero test-time compute**. It learns advanced bidding, performs strongly against learned best responses, and reaches elite human level in both heads-up and multiplayer play.

**Key innovations.**
- First demonstration that regularized self-play policy-gradient methods can compete with elite humans in imperfect-information games with **three or more players**.
- Extends R-NaD to Liar's Poker's rebid/bluffing structure.
- Pure learned policy at inference (no search or test-time compute), in contrast to blueprint-plus-resolver poker systems.
- Evaluated against human experts and learned best responses, not just scripted bots.

### 1.2 Ad-Hoc Teamwork from Human Demonstrations
- **Authors:** Darius Muglich, Niklas Lauffer, Tin Dizdarević, Jakob Foerster
- **Affiliation:** University of Oxford; BOLD; CHAI, University of California, Berkeley
- **Venue:** NeurIPS 2026
- **Links:** [arXiv:2612.08646](https://arxiv.org/abs/2612.08646) · [PDF](https://arxiv.org/pdf/2612.08646)

**Abstract (condensed).** Humans in cooperative games rely on **conventions** — reusable patterns that coordinate a team but can fail outside it. Evaluating ad-hoc agents is hard because human demonstration datasets are unlabeled: trajectories do not say which player, group or convention produced them. Consequently, proxy bots built by regularized self-play around a pooled behavioral-cloning policy can stay concentrated around one dominant mode. The paper introduces a pipeline that (1) learns latent convention structure from unlabeled demonstrations, (2) selects a compact set of distinct but plausible conventions, and (3) reconstructs each into a high-performing playable proxy with **KL-regularized PPO**, including an offline procedure to calibrate the KL target. On **Hanabi**, the BC-derived proxy suite is highly concentrated, and the relative ordering of agents changes when evaluated with the latent proxy suite.

**Key innovations.**
- Unsupervised recovery of convention diversity from unlabeled human demos.
- Compact proxy-suite selection instead of a single pooled BC bot.
- Offline KL-penalty calibration for PPO+KL reconstruction.
- Evidence that standard proxy evaluation can mis-rank Hanabi agents.

### 1.3 When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates
- **Authors:** Kang Wang, Hongming Zhang, Yanna Wang, Bo Xu
- **Affiliation:** Institute of Automation, Chinese Academy of Sciences
- **Venue:** Not stated
- **Links:** [arXiv:2612.08993](https://arxiv.org/abs/2612.08993) · [PDF](https://arxiv.org/pdf/2612.08993)

**Abstract (condensed).** Profit against unbalanced poker opponents comes from modeling the specific opponent, and LLMs are natural candidates for this adaptation. The paper builds a **four-rung ladder** of LLM poker agents: memory; memory plus a game-theory solver prior; exploitation gated by the LLM's own reads; and deception against opponents that model the agent back. Under a paired-deal protocol with all-in equity correction, against exploitable styles, an approximate solver and adaptive LLMs, three findings emerge. (1) Memory converts exploitable styles into significant profit, with about half attributed to memory content rather than prompt scaffolding, but it adds nothing against adaptive opponents. (2) LLM hand reads are trustworthy, yet the judgment of **when to exploit** is biased: the gated agent wins against exploitable opponents, loses to balanced ones, and collapses at six-max tables. (3) An opponent's model of the agent is cheaply writable: randomizing bet sizes corrupts it at no measurable cost, and seeding a false persona rewrites even a strong exploiter's profile at a cost that 200 hands do not repay.

**Key innovations.**
- Systematic four-rung ladder isolating memory, solver priors, gating and deception.
- Confidence-gated exploitation as an explicit design choice.
- Paired-deal evaluation with all-in equity correction.
- Shows that opponent models of LLM agents are adversarially writable.

### 1.4 X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots
- **Authors:** Kaige Liu, Wentao Dong, Kangning Yin, Yiming Sun, Yang Tang, Yang Li, Ming Zhou, Weinan Zhang
- **Affiliation:** Huazhong University of Science and Technology; Shanghai Jiao Tong University; Shanghai Innovation Institute; Shanghai Artificial Intelligence Laboratory; Tongji University
- **Venue:** Not stated
- **Links:** [arXiv:2611.40488](https://arxiv.org/abs/2611.40488) · [PDF](https://arxiv.org/pdf/2611.40488)

**Abstract (condensed).** High-dynamic robot-to-robot interaction such as boxing remains hard for autonomous humanoids, and adversarial policies are typically learned by self-play on a single embodiment. **X-Box** is a hierarchical framework that decouples cross-embodiment motion tracking from adversarial strategy learning while sharing one parameter set across embodiments. A low-level morphology-aware whole-body tracker injects skeletal topology through a graph neural network; a high-level **policy-space response oracle (PSRO)** module learns distinct, transferable counter-strategies. Across four humanoid embodiments it substantially improves cross-embodiment transfer and reaches a **97.6% win rate** against the state-of-the-art method. Real deployments on A3 and G1 robots show stable, **zero-fall** autonomous combat despite sensing occlusions.

**Key innovations.**
- Cross-embodiment self-play with shared parameters.
- GNN-based morphology-aware tracker paired with PSRO strategy populations.
- Sim-to-real humanoid boxing with zero falls; population-based training in a physical game setting.

---

## 2. Game AI Bot

### 2.1 The Idea Gap: Why Open LLM Agents Fail New Environments
- **Authors:** Satyam Dwivedi, Nishi Kumari, Diwakar Mishra, Avinash Pandey, Anurag Purushottam, Pawan Rajput, Piyush Tripathi, Rakhi Verma
- **Affiliation:** Vaikhari AI; Null Hypothesis Enthusiasts (independent research collective)
- **Venue:** Not stated (submitted to the ARC Prize 2026 Paper Track, ARC-AGI-3, per the arXiv comment)
- **Links:** [arXiv:2612.08999](https://arxiv.org/abs/2612.08999) · [PDF](https://arxiv.org/pdf/2612.08999)

**Abstract (condensed).** A failed score does not reveal whether an agent lacked context, tools, time, a world model, a larger model or the **idea**. The authors measure this on the agent's own failures: on **ARC-AGI-3**, where an agent must learn an unseen game from its actions, they replay **35 failed level attempts** of the strongest open agent, restore its conversation and code, and continue under one change at a time against repeated unchanged runs. The **idea gap** is clears with the level's key idea supplied minus clears without it, corrected by a same-length placebo. Rules written from the game source and checked on the engine show mechanics were right but the idea was missing in **22 of 35** failures. Context handling, repairs, prompting, reasoning effort, a cross-game library and offered world-model tools all stayed within the unchanged range; a larger model of the same family performed below it. Two levers moved clears in every setting and added: **time** and **the idea**. Told the idea, the agent cleared **116 of 157** public levels versus 90, raising full-game score from **48.96 to 66.06**; a same-length block of true but irrelevant rules recovered part of the gain. Ideas the agent wrote for itself *lowered* clears (76 vs 90). A copy of the real engine as a simulator cleared 9 of 22 idea-missing levels alone and 16 with the idea. The rules, cases, test set and protocol are released.

**Key innovations.**
- A causal "idea gap" protocol with a same-length placebo, measured by replaying real failures.
- Separates missing mechanics from missing concepts (mechanics correct in 22/35 failures).
- Negative results: more context/tools/reasoning effort or a larger model does not close an idea gap; self-generated ideas can hurt.
- Releases a reusable diagnostic for any agent on ARC-AGI-3-style games.

### 2.2 ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent ↺
- **Authors:** Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng, JingJing Gong, Yining Zheng, Yuxin Wang, Xipeng Qiu
- **Affiliation:** Shanghai Innovation Institute; Fudan University; Suzhou University
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-04/game-rl-daily]]; not counted as new.
- **Links:** [arXiv:2611.36517](https://arxiv.org/abs/2611.36517) · [PDF](https://arxiv.org/pdf/2611.36517)

**Abstract (condensed).** Frontier AAA games are a demanding AGI testbed: diverse skills, real-time interaction and long-horizon objectives, with highly state-dependent action semantics. **ZETA** is a generalist embodied agent powered by **MOSS-ZETA-preview**, a trained vision-language model, with a **dual-system** architecture: System 1 handles fast reactive control, System 2 handles long-horizon reasoning and memory. A **dual-path inference infrastructure** addresses KV-cache inconsistency caused by history compression, enabling efficient inference over long interactions. ZETA completes **20 hours of main-story gameplay in GTA V** and shows cross-game generalization to **GTA VI** in livestreamed gameplay. The framework and inference infrastructure are released, with model weights to follow; GTA VI gameplay trajectories are released for world-model research.

**Key innovations.**
- Dual-system VLM agent for sustained AAA gameplay.
- KV-cache-consistent dual-path inference under history compression.
- 20-hour completion and cross-title transfer between GTA V and GTA VI.

---

## 3. Game Foundation Models

### 3.1 Beyond Pixels: Grounding Video World Models with State-Centric Information
- **Authors:** Alyx Liao, Václav Volhejn, Amélie Royer
- **Affiliation:** Kyutai, Paris
- **Venue:** Not stated
- **Links:** [arXiv:2612.07837](https://arxiv.org/abs/2612.07837) · [PDF](https://arxiv.org/pdf/2612.07837)

**Abstract (condensed).** Video world models predict future frames from actions, but many rely on off-the-shelf VAE latents that are hard to interpret or control. This work studies explicit state information alongside video. A modular training recipe improves efficiency; LLM priors over the state space are injected as data augmentation to correct policy bias or introduce novel actions. A **dual-stream model** noises states and frames separately, so it can train on unpaired data: with only **10% of clips paired**, it comes within **0.4 gFID** of the fully paired model at the same state error. Joint state/video modeling also induces a natural uncertainty measure for a partially observable world state. The authors design state-based metrics for in-game physics understanding on the **Rocket Science** dataset and confirm their findings on **ViZDoom**.

**Key innovations.**
- State-grounded video world modeling instead of pixels/latents alone.
- Dual-stream separate noising enabling unpaired video training.
- State-space uncertainty as a byproduct.
- Physics-understanding metrics tied to engine state.

### 3.2 Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds (Onto)
- **Authors:** Yi-Hua Huang, Peter Hedman, Tuotuo Li, Ziyi Yang, Jan-Michael Frahm, Johannes Kopf, Xiaojuan Qi
- **Affiliation:** University of Hong Kong; Meta
- **Venue:** Not stated
- **Links:** [arXiv:2612.07009](https://arxiv.org/abs/2612.07009) · [PDF](https://arxiv.org/pdf/2612.07009)

**Abstract (condensed).** Interactive video worlds need controllable navigation, persistent appearance and dynamic response, yet camera-conditioned few-step video models drift from commanded trajectories, mislocalize memory and render inconsistent revisits. **Onto** grounds a causal few-step renderer in an explicit 3D scaffold established *before* rendering: it conditions on scaffold depth to follow cameras, stores generated appearance in memory attached to the scene and moving objects, and retrieves that memory on revisits and during object motion. The scaffold also provides a common interface for user actions, physics simulation and game logic, enabling shared exploration/editing, dynamic objects with persistent appearance, programmable gameplay, and fluid/fire/smoke simulation. Onto precisely tracks commanded cameras and renders consistent revisits with little image-quality degradation, outperforming evaluated causal few-step video world models and scaffold-memory baselines. The same simulated robot trajectory can be rendered under different prompts. Scaffolds can be authored from a photo or text prompt via coding agents, or imported from real captures and game engines; an optional outdoor authoring tool, **Scene Harness**, builds a 500 m tile in under five minutes on average.

**Key innovations.**
- Explicit 3D scaffold before rendering rather than inferring structure from frames.
- Persistent scene/object memory for revisit consistency.
- Unified interface spanning actions, physics and game logic.
- Scaffold authoring via coding agents or game-engine import.

### 3.3 PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game ↺
- **Authors:** Minhyuk Hwang, Joonghyuk Shin, Jaesik Park
- **Affiliation:** Seoul National University; Sisyphm (project)
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-08/arxiv-daily]]; not counted as new.
- **Links:** [arXiv:2612.07628](https://arxiv.org/abs/2612.07628) · [PDF](https://arxiv.org/pdf/2612.07628)

**Abstract (condensed).** Video world models can generate plausible clips following interactive inputs, yet their outcomes can disagree with distant history. This paper studies that gap over **hours of play** in **Pokémon Emerald**, where choices made minutes or hours earlier determine what appears on screen or whether a story event should occur. It constructs **PokéLogic**, a benchmark from gameplay annotated with program state, testing input effects, persistence and history-dependent events (including whether the model recalls the partner chosen at the start). Standard training fails on long-context game logic; **PokéWorld** uses a three-stage recipe: (1) short-clip pretraining, (2) **stateful training** carrying state through whole playthroughs, and (3) **paired rollout training** that continues from the model's own frames after two histories requiring different outcomes. In closed-loop tests from recorded history, partner recall improves from **31% to 91%** and history score from **1% to 86%** versus standard training of the same backbone on the same data and ticks. The paper also probes how game logic evolves inside the model.

**Key innovations.**
- PokéLogic, a long-horizon, state-annotated world-model benchmark.
- Stateful training across entire playthroughs.
- Paired counterfactual rollout training for history-dependent events.

---

## 4. Procedural Content Generation

### 4.1 Stack more levels: how to get general and human-like Mario playing ↺
- **Authors:** Shinichi Arimura, Yuchen Li, Julian Togelius
- **Affiliation:** New York University
- **Venue:** Not stated in arXiv metadata (IEEE 2026 copyright block on the arXiv HTML)
- **Status:** ↺ Cross-listed from [[synthesis/2026-11-24/game-rl-daily]]; not counted as new. No new PCG paper appeared in this window.
- **Links:** [arXiv:2611.16175](https://arxiv.org/abs/2611.16175) · [PDF](https://arxiv.org/pdf/2611.16175)

**Abstract (condensed).** Super Mario Bros. is widely used in game AI and procedural content generation, yet it is unclear whether a model-free agent can reliably win unseen levels. The authors train PPO agents on increasingly large sets of PCG-generated Mario levels and evaluate generalization on **1,000 held-out** levels. They shape competent PPO policies into three gameplay archetypes — **runner, killer, collector** — then fine-tune with **Diffusion-Reward Adversarial Imitation Learning (DRAIL)** on human demonstrations. More distinct PCG training levels generally improve unseen-level performance, and DRAIL increases action-level human-likeness while preserving much of the persona induced by PPO pretraining.

**Key innovations.**
- Large-scale PCG level diversity as a generalization lever for model-free RL.
- Persona shaping into distinct play styles.
- DRAIL fine-tuning for human-like play without discarding learned personas.

---

## 5. Game Benchmarks

### 5.1 MERLIN: A Benchmark for Adversarial Decision-Making under Imperfect Information
- **Authors:** Felix Rydell, Mika Cohen
- **Affiliation:** Swedish Defence Research Agency (FOI)
- **Venue:** Not stated (initial report)
- **Links:** [arXiv:2612.09207](https://arxiv.org/abs/2612.09207) · [PDF](https://arxiv.org/pdf/2612.09207)

**Abstract (condensed).** **MERLIN** is an RL benchmark based on an adversarial, asymmetric, imperfect-information **anti-submarine warfare (ASW) wargame** created by the British military. The report describes the game and its implementation, trains two baseline RL agents using **PPO** and an **Ataraxos-inspired** method, and presents and discusses baseline results. The environment and training code are released at `github.com/FelixRydell/MERLIN`.

**Key innovations.**
- A military wargame with genuinely asymmetric, imperfect information as an RL benchmark.
- Two contrasting baseline learners (PPO vs Ataraxos-inspired).
- Open environment and training code for reproducible adversarial decision-making research.

### 5.2 Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play (CounterPlay) ↺
- **Authors:** Mingyu Zhang, Yan Li, Yanjie Chen, Siyuan Chen, Tianxi Tan, Yuxiang Wu, Mohan Chen, Tianhao Cai, Bowen Ma, Youbin He, Kexuan Zhou, Jiaxin Li, Cewu Lu, Yong-Lu Li
- **Affiliation:** Shanghai Jiao Tong University; Shanghai Innovation Institute
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-05/game-rl-daily]]; not counted as new.
- **Links:** [arXiv:2612.05882](https://arxiv.org/abs/2612.05882) · [PDF](https://arxiv.org/pdf/2612.05882)

**Abstract (condensed).** How far can frontier models adapt through interaction when task demands or world dynamics change? **CounterPlay** is an interaction benchmark of **615 tasks across 108 video games**. Its diagnostic subset pairs changes to mechanics, goals and constraints within visually and operationally complex games, and matched comparisons connect performance changes to task conditions, available feedback and response time. Among six frontier models, **GPT-6 Astra** leads overall, yet even the strongest models remain far below human performance in **counterfactual adaptation, rapid reaction and long-term memory**. These gaps conceal retained abilities: with prior context available, leading models follow early requirements despite intervening tasks. Slowdown, feedback-retaining retries and exploration-refined code recover some initial failures.

**Key innovations.**
- 108-game, 615-task benchmark focused on *interaction* rather than static QA.
- Matched counterfactual pairs that isolate adaptation to changed mechanics/goals/constraints.
- Failure-recovery analysis of mitigation strategies.

### 5.3 GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games ↺
- **Authors:** Xiaoran Shang, Zhenyu Wu, Zonglin Li, Tianyao Cai, Qizhi Pei, Jinjie Gu, Feng Zhao, Lijun Wu
- **Affiliation:** University of Science and Technology of China; Shanghai Jiao Tong University; Ant Group
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-04/game-rl-daily]]; not counted as new.
- **Links:** [arXiv:2612.05164](https://arxiv.org/abs/2612.05164) · [PDF](https://arxiv.org/pdf/2612.05164)

**Abstract (condensed).** Existing game benchmarks often use symbolic observations, fixed agent loops or short episodes, limiting coverage of sustained multimodal decision-making. **GameStation** evaluates multimodal agents on long-horizon tasks in modern video games: **130 tasks across nine games** covering puzzle/spatial reasoning, strategic planning, compositional execution and sensorimotor control, with task templates that support expansion. **GameStationHarness (GSH)** is an extensible harness for reliable execution across hundreds or thousands of interaction rounds. Evaluations of frontier proprietary and open-source MLLMs and GUI-native models show even the strongest struggle, with overall scores varying by **more than 40 points** across models. Further experiments compare GSH with existing game harnesses and analyze how harness design affects performance and decision cost.

**Key innovations.**
- Long-horizon modern-game benchmark spanning four capability families.
- Extensible execution harness for very long episodes.
- Quantified harness-design effects and decision-cost analysis.

---

## 6. Industry Game AI

### 6.1 GameHorizon Suite: Multi-Horizon Data and Evaluation in Gameplay ↺
- **Authors:** Yiran Wang, Xingyilang Yin, Junfu Pu, Guangzhi Wang, Kaifeng Li, Mingyu Ouyang, Huiqiang Sun, Lingen Li, Cheng Cheng, Wangbo Yu, Honghao Chen, Xiaodong Cun, Chi-Man Pun, Zhiguo Cao, Ying Shan
- **Affiliation:** ARC Lab, Tencent; GVC Lab, Great Bay University; University of Macau (per author affiliations)
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-09-22/game-rl-daily]]; not counted as new.
- **Links:** [arXiv:2609.25001](https://arxiv.org/abs/2609.25001) · [PDF](https://arxiv.org/pdf/2609.25001)

**Abstract (condensed).** Modern video games are a measurable testbed for visual understanding, instruction decomposition, goal planning and precise action control over multiple temporal horizons, but existing datasets/benchmarks cover few games, lack language instructions, or rely on high-variance online rollouts. **GameHorizon Suite** has three parts. **GameHorizon-Annotator** is a scalable automated pipeline for multi-horizon instructions. **GameHorizon-Data** is described as the first large-scale AAA gameplay dataset with temporally aligned videos, player actions and multi-horizon instructions: **5,000 hours from 21 games**, collected by **100 human expert players**. **GameHorizon-Bench** provides reproducible offline and stepwise online testing: thousands of standardized questions in three primary tasks plus diagnostic variants offline, and an online track that checks whether offline scores reflect actual gameplay and localizes failures within long-horizon play. Evaluating **47 models** through **more than one million** invocations reveals a clear task-difficulty hierarchy and pronounced capability differences.

**Key innovations.**
- Multi-horizon instruction annotation pipeline.
- 5,000-hour AAA gameplay dataset from 100 expert players.
- Offline + stepwise online benchmark with failure localization across 47 models.

---

## 7. Related Techniques

### 7.1 Visual In-Context Reinforcement Learning with General-Purpose Pretrained Regressors (VIMC) ↺
- **Authors:** Heng-Zhuang Li, Zhen Xu, Hao-Run Cai, Si-Yang Liu, Jun-Peng Jiang, Han-Jia Ye
- **Affiliation:** School of Artificial Intelligence, Nanjing University; National Key Laboratory for Novel Software Technology, Nanjing University
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-02/game-rl-daily]]; not counted as new.
- **Links:** [arXiv:2612.01153](https://arxiv.org/abs/2612.01153) · [PDF](https://arxiv.org/pdf/2612.01153)

**Abstract (condensed).** In-context RL avoids per-task training by conditioning a pretrained model on past interactions, but prior methods rely on domain-specific pretraining or on labeling history with repeated value updates or a trained teacher. The authors show neither is necessary for high-dimensional visual tasks and introduce **Visual In-context Monte Carlo (VIMC)**: use Monte-Carlo returns from completed episodes as labels and condition a general-purpose pretrained regressor on them as examples accumulate. Analyzing the FIFO buffer reveals that repetitive visual observations can crowd out rare informative examples. **VIMC-Pro** therefore curates context by grouping experiences by visual similarity and allocating context slots according to each group's prediction bias. The methods outperform competitive baselines across diverse visual tasks, with analysis showing strong generalizability and scalability.

**Key innovations.**
- Monte-Carlo returns as in-context labels, removing domain-specific pretraining.
- FIFO-buffer diagnosis of context crowding.
- VIMC-Pro bias-aware context curation at negligible overhead.

### 7.2 Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems
- **Authors:** Lixuan He, Shengqu Cai, Fang Wu, Shikang Zheng, Liwei Jiang, Manling Li, Yi Ma, Li Fei-Fei, Leonidas Guibas, Gordon Wetzstein, Yejin Choi, Yining Hong
- **Affiliation:** Stanford University; University of California, Berkeley; NVIDIA; Northwestern University
- **Venue:** Not stated
- **Links:** [arXiv:2611.32606](https://arxiv.org/abs/2611.32606) · [PDF](https://arxiv.org/pdf/2611.32606)

**Abstract (condensed).** LLM agent teams are usually credited for beating a single agent without accounting for their extra computation, and a plain vote over independent answers already explains most reported gains. The paper introduces the **equal-budget ladder**, grading a group at three levels: outperforming a single agent, a compute-matched majority vote, and compute-matched pass@n. It defines **Recursive Collective Intelligence (RCI)** as a group whose own output, without a teacher or external labels, makes its next generation smarter at equal cost. Three findings follow. (1) Interaction improves collective intelligence when it moves information across agents: forwarding split facts lifts groups above pass@n at three model scales, by about a third at 27B. (2) Organization emerges spontaneously: identical 27B agents form hubs and improve accuracy by **18 percentage points**; encoding that organization in a prompt reaches level 3 at less than half the token budget in a descriptive comparison. (3) Groups recursively improve: two label-free generations climb the ladder, and on **PlanBench, HiddenBench and Hanabi**, each generation outperforms its predecessor on unseen problems for four to six generations. The conclusion is that a group beats its members when it forwards useful information more efficiently than it spends tokens coordinating, and can learn to do so from its own work.

**Key innovations.**
- Equal-budget ladder that controls for the compute a team consumes.
- Formal definition of recursive collective intelligence.
- Evidence for spontaneous organization (hubs) and label-free multi-generation improvement.
- Honest scope: primarily a multi-agent LLM paper; Hanabi is one of three evaluation domains, not the focus.

---

## Coverage notes

- **Classic games**: this sweep's fresh work touches poker (Liar's Poker), Hanabi (Ad-Hoc Teamwork, RCI), ARC-AGI-3 games (The Idea Gap), game worlds for video world models (Beyond Pixels on Rocket Science/ViZDoom, Onto), and a military wargame (MERLIN). No new Atari/StarCraft/Dota/Go/chess/Minecraft/NetHack paper was both fresh and not already in the wiki; those lanes were dominated by papers covered in earlier digests.
- **Self-play / population-based training**: Liar's Poker (R-NaD self-play), Ad-Hoc Teamwork (self-play proxies), X-Box (self-play + PSRO).
- **PCG**: thin in this window; one cross-listed Mario/PCG entry. No new RL-for-level-generation paper appeared after 2026-11-17.
- **Industry Game AI**: no new major-studio paper in the window; GameHorizon (Tencent ARC) is cross-listed as the standing industry dataset/benchmark. ZETA's Shanghai Innovation Institute and Liar's Poker's Allometry Labs are the other industry-adjacent labs.
- **Open-ended learning / PBT**: no strictly new open-ended-learning paper in the window; X-Box's league/PSRO is the closest population-based entry.
- **Contradictions**: none observed across entries.
