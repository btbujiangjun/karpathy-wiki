---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-09)"
type: synthesis
created: 2026-12-09
updated: 2026-12-09
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, marl, self-play, foundation-models, world-models, pcg, procedural-content-generation, benchmarks, game-benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, offline-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-09)

- **Date**: 2026-12-09
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM game agents, NPC intelligence, bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models, model-based RL, offline RL).
- **Paper count**: **15 entries** — **11 new to this wiki** and **4 cross-listed** (marked ↺) from sibling digests published today. Cross-listed entries are included only where they are the freshest primary coverage of a requested topic; each links to its earlier report and is not counted as new.
- **Window / method**: `websearch` was unavailable in this session ("Web search cancelled" on every query), so this is an **arXiv Export API** sweep: topic queries (game+RL, game agent+LLM, self-play, Minecraft, world-model+game, poker, chess, PCG, benchmarks) plus server-side `submittedDate` windows `2026-12-01 → 2026-12-09` and `2026-12-06 → 2026-12-09`. That returned **91 unique entries** in the dated windows alone, heavily overlapping. Game-relevant hits were deduplicated by arXiv base ID against the whole wiki. The Dec 6/7/8 batches are now visible (freshest submission **2026-12-08**, `2612.12357`), correcting yesterday's "freshest = 2026-12-05" — yesterday's [[synthesis/2026-12-08/game-rl-daily]] was written under arXiv visibility lag. Effective window: **2026-12-05 → 2026-12-08**, weighted to Dec 6–8.
- **Honesty notes**: venue is stated only when present in arXiv metadata/comments. Affiliations come from the arXiv HTML author blocks checked this session, with "not stated" where absent (Battle Robots; EdenLive's explicit affiliation line is blank in HTML, with a VAST intern footnote). **Abstracts below are condensed** from the arXiv metadata, not verbatim; **key innovations are my summary**. All numbers are **author-reported**, not independently reproduced. No full-text audit beyond abstract + HTML head. No temp files were written to disk; no `raw/` changes.
- **Language**: English, matching the source papers.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game RL ↺ | One Agent, Many Teams (Pokémon VGC) | BC from human replays + PPO: team strength comes mostly from the PPO pool, not cloning coverage |
| 2 | Game RL | When Better Models Play Worse (Pokémon search) | *Where* a learned model sits in a timed search agent matters (+9.8pp as root prior); offline accuracy does not predict strength (−28.0pp trap) |
| 3 | Game RL ↺ | Mixed Canonical League Play for Skat | PPO card-play policy (27M BC decisions + league self-play) beats its Fox teacher in fixed-deal play |
| 4 | Game RL | All Strong Chess AIs Are Alike | Blunder decodability follows strength, not training regime; strong chess nets stitch/converge across architectures |
| 5 | Game AI Bot | Game Agents Are Zero-Shot Robot Agents (Game2Bot) | Frozen Lumine 2 game agent drives real manipulation after gamified interface alignment — zero robot demos, zero weight updates |
| 6 | Game AI Bot | LiveWorldBench | Real-time worlds that don't wait: only 3.7% of frontier trials pass; pace, not reasoning, is the binding failure |
| 7 | Game Foundation Models | CoWorld | 415 view-hour multi-agent world-model dataset/model spanning real wearers, GTA V, Minecraft, Counter-Strike, It Takes Two |
| 8 | Game Foundation Models ↺ | Upshot | Game-as-ruler measure exposes a consequence gap in game world models; post-training repairs it to within 9% |
| 9 | PCG ↺ | UniGameBench | 99% launch success but <60% of checkpoints pass — game *generation* verification, not level PCG |
| 10 | Game Benchmarks | Battle Robots | Agents must design a robot *and* fight with it against live opposition (5 LLM agents, pilot study) |
| 11 | Game Benchmarks | Lab-Games | 6 hidden-mechanism environments where the evaluator knows ground-truth mechanisms; no-play agents cannot infer them |
| 12 | Game Benchmarks | GameRecon-Bench | 32 browser games to reconstruct black-box; progression/outcomes (47.50) harder than control/recovery (60.03) |
| 13 | Industry Game AI | EdenLive | Real-time generative rendering decoupled from explicit game-engine state: 720p at >24 FPS on one GPU |
| 14 | Related techniques | BATTLE | Two-timescale MARL converging to ε-Nash in general-sum stochastic games; collusion is contingent, not universal |
| 15 | Related techniques | Sample-Efficient Self-Training & Self-Play for LLMs | Sample-efficiency decomposition for self-play post-training (math/coding, not games — technique transfer only) |

---

## 1. Game RL

### 1.1 One Agent, Many Teams: Learning Pokémon VGC Doubles from Human Replays ↺
- **Authors:** Xin Li
- **Affiliation:** Google, Cambridge, MA, USA (per arXiv HTML; views stated as the author's own, not necessarily the employer's)
- **Venue:** Not stated (8 pages, 4 figures, 4 tables per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-09/arxiv-ai-search]]; not counted as new.
- **Links:** [arXiv:2612.12357](https://arxiv.org/abs/2612.12357) · [PDF](https://arxiv.org/pdf/2612.12357)

**Abstract (condensed).** Competitive Pokémon VGC (doubles) is a two-player, partially observable, simultaneous-move stochastic game: each side brings 4 of 6 Pokémon, fields 2, and picks a joint action every turn, preceded by an irreversible bring-4/lead-2 preview. Prior work found a specialist–generalist trade-off as the training team set grows. This paper trains **one policy for many teams**: behavior cloning from a large human replay corpus, refined with **PPO on a small team pool**, plus a learned bring-4/lead-2 preview model and PPO first against scripted opponents, then a mixture including **frozen self-play snapshots**. Evaluated against poke-env scripted players and a small human playtest, holding a team out of cloning barely changes how well the agent plays it, whereas the agent plays best on the teams PPO trained on; equally popular teams never seen by PPO land in between. Part of the lead is PPO, the rest is replay frequency. (Freshest submission in today's sweep, 2026-12-08.)

**Key innovations.**
- Disentangles *cloning coverage* from *PPO pool coverage* — the latter is what makes a team playable.
- Learned preview (bring-4/lead-2) model as a first-class component of a generalist VGC policy.
- Frozen-self-play-snapshot mixture after scripted-opponent PPO.

### 1.2 When Better Models Play Worse: Investigating Model Accuracy, Placement, and Search Effort in Competitive Pokémon Search Agents
- **Authors:** S M Abdulla Al Mamun, Mohd. Ruhul Ameen, Akif Islam
- **Affiliation:** University of Manchester, UK; Varendra University, Bangladesh; University of Rajshahi, Bangladesh
- **Venue:** Not stated (8 pages, 7 figures per arXiv comment)
- **Links:** [arXiv:2612.08749](https://arxiv.org/abs/2612.08749) · [PDF](https://arxiv.org/pdf/2612.08749)

**Abstract (condensed).** Timed-game search agents are usually assembled from components that look better in isolation (higher held-out accuracy, more solver iterations, tighter equilibria). This paper tests whether those proxies predict playing strength in a competitive Pokémon search agent (simultaneous moves, hidden team configurations) that maintains a belief over the opponent's hidden sets and searches a tree over public histories under a fixed time per move, using learned models as root prior, in-tree player model and leaf evaluator. Its per-tier versions reached the **top 500 of seven Generation 9 singles ladders** and sustained that in three. Across **34 recorded model interventions and 8,458 controlled games**, the clearest determinant of strength was *where* a model was used, not how accurate it was: the same behavior model added **+9.8pp [+5.4, +14.1] as a root prior** at unchanged search size but only **+3.8pp [−0.6, +8.1] inside the tree**. No same-role replacement chosen by offline metrics produced a detectable gain; the largest such replacement **lost 28.0pp on replication**, and a replay audit showed most of its offline advantage came from information unavailable at decision time. A pre-specified budget experiment (751 → 60,767 median iterations) estimated only **+0.59pp per doubling [−0.16, +1.34]**. Evidence is from one agent family and mostly one opponent family.

**Key innovations.**
- Deployment-role evaluation of learned components: same model, different placement, different strength.
- A concrete leakage trap — offline gains from decision-time-unavailable information (−28.0pp on replication).
- Budget-scaling estimate showing search iterations are nearly saturated (+0.59pp/doubling).

### 1.3 Mixed Canonical League Play for Skat: A Network-Agnostic Policy Framework with a Search Player as Teacher, Examiner, and Benchmark ↺
- **Authors:** Stefan Edelkamp, Marcel Petráň
- **Affiliation:** Charles University, Prague, Czech Republic (Petráň, per arXiv HTML); Edelkamp's affiliation not stated in the checked HTML head
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-09/arxiv-ai-search]]; not counted as new.
- **Links:** [arXiv:2612.10070](https://arxiv.org/abs/2612.10070) · [PDF](https://arxiv.org/pdf/2612.10070)

**Abstract (condensed).** A neural Skat card-play policy is trained in C++ with **PPO**: a small network handles only card play, while the existing **Fox** player supplies auction, game selection and skat putting. **Behavioral cloning on 27 million decisions** from recorded Fox games provides supervised initialization. **League training** samples current self-play, Fox, and frozen snapshots, with periodic Fox examinations measuring progress; the environment relabels every suit game as the canonical clubs game and sorts non-trump suits lexicographically. On current runs the policy **surpasses its Fox teacher** in internal examinations, outscores Fox in fixed-deal head-to-head play, and wins the paired aggregate **Seeger** against full-search Fox.

**Key innovations.**
- League self-play (current + teacher + frozen snapshots) over a BC anchor, for a 3-player trick-taking game.
- Canonicalization (all suit games → clubs) to collapse the state space.
- Search player (Fox) reused as teacher, examiner and benchmark in one loop.

### 1.4 All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis
- **Authors:** David Litman, Terrence J. Sejnowski
- **Affiliation:** Salk Institute for Biological Studies, La Jolla, CA; University of California, San Diego (Sejnowski)
- **Venue:** Not stated
- **Links:** [arXiv:2612.09309](https://arxiv.org/abs/2612.09309) · [PDF](https://arxiv.org/pdf/2612.09309)

**Abstract (condensed).** The Platonic Representation Hypothesis predicts that as neural networks improve, their internal representations converge regardless of architecture, objective or modality. Chess is a controlled testbed (ground-truth position values; public models differing in data, objective — human imitation, self-play, distillation — architecture and size). The authors' initial hypothesis — that outcome-trained networks would build better machinery to recognize tempting blunders than imitation-trained ones — **failed**: blunder decodability from activations follows **playing strength, not training regime**. Direct convergence tests: (i) middle-layer nearest neighbors are shared by each pair of models; (ii) a single learned linear map stitches the early layers of one model into the late layers of another — including a CNN stitched with a transformer — and the stitched models remain strong; (iii) highly similar attention heads are learned independently across square-token transformers; (iv) two networks with different architectures and data grow increasingly aligned as they train. The authors note early brain-imaging evidence suggesting expert human brains may converge on the same representations (open question).

**Key innovations.**
- Falsifies the training-regime hypothesis for chess representations; strength is the predictor.
- Cross-architecture stitching (CNN↔transformer) with retained playing strength.
- Links chess-engine convergence to the Platonic Representation Hypothesis, with human-brain parallel flagged as tentative.

---

## 2. Game AI Bot

### 2.1 Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation (Game2Bot)
- **Authors:** Zhiyuan Xu, Yaosheng Liu
- **Affiliation:** Jacobi.ai (Xu); Southeast University, Nanjing, China (Liu)
- **Venue:** Not stated (marked "Preprint" in arXiv comment)
- **Links:** [arXiv:2612.10228](https://arxiv.org/abs/2612.10228) · [PDF](https://arxiv.org/pdf/2612.10228)

**Abstract (condensed).** Generalist 3D-game foundation agents pretrained on thousands of hours of commercial PC gameplay (keyboard-and-mouse) already master closed-loop 3D spatial alignment, multi-slice action chunking and adaptive System-1/System-2 reasoning. Naive zero-shot deployment as a robot policy **fails (0%)** due to depth illusions, end-stop ambiguity, mouse-flick self-collisions and key stickiness. The paper inverts the adaptation direction: align robotic perception/cognition/actuation *into* the observation-action manifold of a 3D PC game, unlocking real-time contact-rich manipulation with **zero robot demonstrations and zero policy weight updates**. **Game2Bot** is a four-stage Gamified Embodiment Pipeline: (1) Zero-Privileged Visual Quest Compiler lifting open-vocabulary symbolic graphs into a 3-primitive quest queue (move, grasp, release); (2) See-Through Dual-RGB-D chase-cam synthesis & button-prompt HUDs; (3) Fast/Slow asynchronous engine (**0 ms motor stall, 136–205 ms reflex**); (4) Load-Aware Smooth Cross-Embodiment Actuation. Across **1,147 closed-loop episodes** (LIBERO-Spatial/Object/Goal), frozen **Lumine 2 (9B)** clears 4-stage shelf restocking zero-shot and reaches **90.0% / 70.0% / 50.0%** success with zero training and no privileged simulator state — outperforming privileged static oracles (68.0% / 65.0%) — at 5 Hz real-time rates.

**Key innovations.**
- Interface alignment instead of policy fine-tuning: bring the robot to the game manifold, not vice versa.
- A pretrained AAA game agent (Lumine 2, 9B) as a frozen manipulation policy across embodiments.
- Quantified naive-transfer failure modes (0%) and their engineered fixes.

### 2.2 LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?
- **Authors:** Prince Zizhuang Wang, Yuding Wang, Yingtao Luo, Zelong Xu, Aojie Yuan, Xueying Ding, Chenhao Liang, Haiyue Zhang, Chaorui Yao, Defu Cao, Yifu Lu, Yuhang Yao, Yiyue Qian, Yue Zhao, Xiyang Hu, Shuli Jiang, et al.
- **Affiliation:** Agent Frontier Team; Carnegie Mellon University; University of Southern California; University of Wisconsin–Madison; Arizona State University; University of California, Los Angeles; Princeton University; University of Notre Dame; (one independent researcher)
- **Venue:** Not stated (18 pages, 11 figures; project page + code released)
- **Links:** [arXiv:2612.08593](https://arxiv.org/abs/2612.08593) · [PDF](https://arxiv.org/pdf/2612.08593)

**Abstract (condensed).** Most agent benchmarks freeze the world between actions; the few that let the clock run use bespoke worlds and grade pass/fail at a single speed. **LiveWorldBench** runs tasks on the world's own clock in **real software, real games and live robot physics**, each outcome checked by a task-specific verifier rather than a judge model. A gateway places every look, input and world event on one clock, enabling multiple tempos plus a paused control. Across **18 configurations** of frontier and open-weight models (including faster inference tiers and a reasoning-effort sweep), **only 3.7% of trials pass**, most tasks are solved by no configuration, and **no open-weight model passes a single trial**. Agents mostly fail on pace: in **60% of frontier trials** the agent acts too late or too rarely. Tempo sweep (tasks that support it): closed models pass **22.9% paused, 12.2% at half speed, 7.6% at native speed, 0.3% at double speed**. Faster inference helps only models that already decide well; more reasoning does not help at all.

**Key innovations.**
- Real-time benchmark with verifier-checked outcomes and a tempo axis (paused → 2×), not a single-speed pass/fail.
- Isolates *pace* as the failure mode (60% too-late/too-rare) against fast-inference and reasoning-effort controls.

---

## 3. Game Foundation Models

### 3.1 CoWorld: Expanding World Modeling to Diverse and Realistic Multi-Agent Environments
- **Authors:** Teng Hu, Songhang Shen, Mingchun Lu, Yuheng Chen, Jiachang Zhang, Yi Lu, Jiangning Zhang, Lizhuang Ma, Ran Yi, Dacheng Tao
- **Affiliation:** Shanghai Jiao Tong University; Zhejiang University; Nanyang Technological University, Singapore
- **Venue:** Not stated
- **Links:** [arXiv:2612.11927](https://arxiv.org/abs/2612.11927) · [PDF](https://arxiv.org/pdf/2612.11927)

**Abstract (condensed).** Video world models mostly assume a single agent and viewpoint; extending them to realistic multi-agent environments faces data scarcity/fragmentation, heterogeneous control/event representations, and cross-view adaptation overhead that degrades pretrained priors. **CoWorld** is a unified dataset-and-modeling framework. **CoWorld Data: 415 view-hours** — two-wearer real-world first-person recordings (80h), instrumented **GTA V** sessions (80h), and curated views from **Minecraft, Counter-Strike and It Takes Two** (255h). A unified temporal annotation protocol aligns participant actions, shared scene events and per-view camera motion on one timeline, distinguishing simulator controls from visually inferred actions while recording cross-view corroboration. **CoWorld Model** combines synchronized side-by-side view packing with unified semantic control conditioning (heterogeneous camera trajectories and controls serialized into a single timed prompt), reusing a pretrained video generator's native visual/text pathways **without domain-specific encoders**. Across all five sources it outperforms existing multi-agent world models in cross-view consistency, visual quality and motion fidelity, and generalizes zero-shot to unseen multiplayer games and embodied manipulation.

**Key innovations.**
- Multi-agent/multi-view world-model data at 415 view-hours spanning real wearers + four games (GTA V, Minecraft, Counter-Strike, It Takes Two).
- One timeline protocol for actions/events/camera across simulator controls and inferred actions.
- No bespoke cross-view/action encoders — timed-prompt conditioning preserves pretrained video priors; zero-shot transfer claimed.

### 3.2 Upshot: Measuring and Repairing Action Consequences in Game World Models ↺
- **Authors:** Xi He, Feiyu Du, Yapeng Tian
- **Affiliation:** The Chinese University of Hong Kong (He); University of Texas at Dallas (Du, Tian)
- **Venue:** Not stated (20 pages, 9 figures)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-09/arxiv-ai-search]]; not counted as new.
- **Links:** [arXiv:2612.09260](https://arxiv.org/abs/2612.09260) · [PDF](https://arxiv.org/pdf/2612.09260)

**Abstract (condensed).** Game world models can draw a punch that lands while the opponent's health bar barely moves — a **consequence gap** present in every game measured, and missed by current evaluators. The measure lets the game be the ruler: from one image and shared sampling noise, generate videos under a strike stream and control streams, read opponent state with a readout checked against game memory, and express strike-minus-control change in units of the change the game itself records. Released models deal about **a fifth of the game's damage in Street Fighter II and half in Street Fighter III**; the released Pong model's ball response departs from the game's by **48%**. A frontier VLM judge's verdict carries no size: it passes the same share of SFII strike videos at a fifth of the game's damage as at four fifths. **Upshot** post-training trains strike rollouts toward the game's own consequence record and control rollouts toward none, anchored to the released model — no added sampling cost, applicable to latent video diffusion (SFII/III) and autoregressive pixel-space diffusion (DIAMOND, Pong). It brings the response **within 9% of the game's on average** over the three games vs 18% for the next closest method (supervised fine-tuning); hold videos lose no health.

**Key innovations.**
- Consequence-gap metric calibrated in game-recorded units, exposing VLM-judge blindness to magnitude.
- Post-training repair from game state alone, across two world-model families, to within 9%.

---

## 4. Procedural Content Generation

### 4.1 UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification ↺
- **Authors:** Qixiang Yin, Huanjin Yao, Cai Yuchen (Yuchen Cai), Defan Xue, Jianghao Chen, Ziyi Wang, Fei Su, Zhicheng Zhao
- **Affiliation:** Beijing University of Posts and Telecommunications; Zhongguancun Academy; HKUST; University of Science and Technology of China
- **Venue:** Not stated (technical report, work in progress, per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-09/arxiv-ai-search]]; not counted as new. **Scope note:** this is game *generation* verification (LLM-written games), not classic PCGRL level generation — see coverage notes.
- **Links:** [arXiv:2612.10323](https://arxiv.org/abs/2612.10323) · [PDF](https://arxiv.org/pdf/2612.10323)

**Abstract (condensed).** Launching and looking convincing do not establish that mechanics, state transitions and multi-stage objectives work as specified. **UniGameBench** comprises **100 human-reviewed, requirement-rich tasks spanning 18 genres, seven implementation technologies, and 2D/2.5D/3D** formats. Requirements map to **782 interaction trajectories with 2,198 checkpoints** across nine diagnostic capabilities. Execution skills guide adaptive interaction/recovery; an execution subagent collects timestamped gameplay evidence, which a separate review subagent assesses against fixed checkpoint criteria. Experiments across **eight models and two agent harnesses** show configurations with **99% launch success can pass fewer than 60% of checkpoints**.

**Key innovations.**
- Checkpoint-level functional verification of generated games (2,198 checkpoints), separating launch/visual success from working mechanics.
- Genre/technology/format breadth (18 genres × 7 stacks × 2D/2.5D/3D) in one benchmark.

---

## 5. Game Benchmarks

### 5.1 Battle Robots: Evaluating Agents through Robot Design and Simulated Combat
- **Authors:** Xinnan Dai, Haozheng Luo, Ziwei Dong, Juanhui Li, Sisong Bei, Kaitao Song, Cheng Luo, Kai Guo, Fengze Liu, Aoran Wang, Ching-Yuen Huang, Yiyue Qian, Caihua Shan
- **Affiliation:** Not stated in the arXiv HTML checked this session (no affiliation lines present)
- **Venue:** Not stated
- **Links:** [arXiv:2612.09300](https://arxiv.org/abs/2612.09300) · [PDF](https://arxiv.org/pdf/2612.09300)

**Abstract (condensed).** Whether LLM agents can operate their own designs under active opposition is unclear. **Battle Robots** is a physics-based game: agents assemble candidate robots from components derived from basic robots, test them in practice, and select one assembly for competition; each agent then generates design-specific tactical instructions guiding an executor during combat. The formulation links designs to observations, actions and competitive outcomes, and the shared workshop/arena supports future human–agent comparisons. Pilot study: **five LLM agents** against rule-based opponents and head-to-head, providing preliminary evidence that LLM agents can jointly design robots and develop control strategies under active opposition.

**Key innovations.**
- Co-design benchmark: design choice → tactics → outcome, under live opposition (not open-loop construction).
- Shared workshop/arena designed for human–agent comparison.

### 5.2 Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth
- **Authors:** Shuyang Xie, Shuxiao Xie, Feng Zhu, Wan Xu, Wangmeng Zuo
- **Affiliation:** Harbin Institute of Technology; Fudan University
- **Venue:** Not stated (41 pages, 5 figures, 27 tables per arXiv comment)
- **Links:** [arXiv:2612.09581](https://arxiv.org/abs/2612.09581) · [PDF](https://arxiv.org/pdf/2612.09581)

**Abstract (condensed).** Coding agents excel when rules are fully specified; scientific/engineering work requires experimental discovery under a budget. **Lab-Games** provides **6 CPU-only environments with partial rulebooks**: agents write code to probe hidden mechanisms and solve each task for a test score, while the evaluator knows the **exact mechanism ground truth**. Evaluating **11 coding agents from 4 model families**: within one hour the strongest agent uncovers nearly all hidden mechanisms on four environments, while the other two leave substantial room. Each agent also submits a predictor scored against ground truth (understanding score). Across all 6 environments, agents **without play cannot infer the hidden mechanisms** from public rules and prior knowledge alone. On two tested environments, wide test-score gaps emerge only with both play and full logs. Replayable session logs + exact ground truth enable process-level diagnosis of how agents experiment and where discovery goes wrong.

**Key innovations.**
- Ground-truth mechanism scoring separates *score* from *understanding* (submitted predictor).
- Play/log ablation: discovery requires interaction, not prior knowledge.

### 5.3 GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement
- **Authors:** Hongmin Zhan, Fanrui Zhang, Guoxin Wang, Yunwei Jiang, Sizhuo Zhou, Tianqi You, Jiawei Liu, Zheng-Jun Zha, Kaipeng Zhang
- **Affiliation:** University of Science and Technology of China; Institute of Automation, Chinese Academy of Sciences; Shanghai Jiao Tong University; Shanda Group
- **Venue:** Not stated (27 pages, 18 figures, 12 tables; project page + code released)
- **Links:** [arXiv:2612.08539](https://arxiv.org/abs/2612.08539) · [PDF](https://arxiv.org/pdf/2612.08539)

**Abstract (condensed).** **GameRecon-Bench** comprises **32 games** implemented with browser technologies, Three.js and Godot, where multimodal agents explore reference games **without source-code access** via a unified action-observation interface and reconstruct offline-runnable replicas within a fixed time budget. A function-aware evaluation framework based on game-specific semantic trees (runtime, visual and source-code evidence) scores two dimensions: **Intrinsic Logic** and **External Rendering**. Across **ten model-harness configurations**, reconstructing game progression/outcomes (mean **47.50**) is harder than session control/recovery (**60.03**). **ReconEvolve-rsi**, a recursive self-improvement framework that operates **without updating model weights** (dual-loop evolution of exploration/construction strategies and the mechanism that generates them), improves Intrinsic Logic and External Rendering by **+17.62 and +31.45 points** on eight held-out games over the initial agent, outperforming a time-matched control.

**Key innovations.**
- Black-box game reconstruction benchmark (32 games) with function-level semantic-tree scoring.
- Weight-free recursive self-improvement transfer to held-out games (+17.62 / +31.45).

---

## 6. Industry Game AI

### 6.1 EdenLive: Real-Time Generative Rendering from Any Visual Reference
- **Authors:** Zehuan Huang, Tian-Xing Xu, Chunli Peng, Cheng Zhang, Zeyi Zheng, Yifei Song, Zekai Gu, Zhipeng Yu, Peng Wang, Yan-Pei Cao
- **Affiliation:** VAST (per HTML contribution footnote — intern-at-VAST / project-lead marks; the explicit affiliation line is blank in the HTML checked)
- **Venue:** Not stated (project page at vast-eden.ai; Project Eden series)
- **Links:** [arXiv:2612.11880](https://arxiv.org/abs/2612.11880) · [PDF](https://arxiv.org/pdf/2612.11880)

**Abstract (condensed).** **EdenLive** continuously renders enhanced/stylized video from reference videos of varying geometric granularity — from proxy videos produced by a coding agent or **a game engine** to directly recorded videos — guided by a target first frame and text prompt. The design **decouples interaction-induced evolution from rendering**: upstream code/engine maintains game logic and world state explicitly and precisely, while EdenLive renders the reference into detailed output, so world state stays inspectable/modifiable/testable and interaction extends to any quantity the upstream program exposes. A vision encoder maps references into a shared feature space to mitigate appearance leakage; the generator is distilled into a few-step chunk-wise autoregressive model served with one-chunk lookahead pipelining (simulation → encoding → generation). Experiments report good reference control/visual quality while generating **720P video in real time at over 24 FPS on a single GPU**, on both short- and long-horizon generation. Applications include real-time previews of agent-built games (EdenGolem) with explicit game state.

**Key innovations.**
- Engine-state/rendering separation: game logic stays in the engine, generative model only renders — a deployment-friendly contract for real-time game inference.
- Streaming serving system (one-chunk lookahead) at 720p >24 FPS single-GPU.
- Honest scope: industry-adjacent lab (VAST), not a major game studio shipping in a title; no studio deployment numbers in the abstract.

---

## 7. Related Techniques

### 7.1 BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion
- **Authors:** Nan Chen, Yumin Xu, Ruixun Zhang, Mingyue Zhong
- **Affiliation:** The Chinese University of Hong Kong; Peking University
- **Venue:** Not stated (v2)
- **Links:** [arXiv:2612.07868](https://arxiv.org/abs/2612.07868) · [PDF](https://arxiv.org/pdf/2612.07868)

**Abstract (condensed).** **BATTLE** is a belief-augmented two-timescale learning algorithm for general-sum multi-agent RL. Instead of solving a Nash equilibrium each episode (Nash Q-learning), it combines a perturbed best-response rule, a **fictitious-play belief estimator requiring only rivals' actions**, and a two-timescale schedule (Q-values faster than policies/beliefs) to tame non-stationarity. The authors prove convergence with high probability to an **ε-Nash equilibrium** from any initialization in the basin of a Lyapunov-stable rest point, without the global-optimum/saddle-point conditions the literature typically imposes. Applied to Bertrand oligopoly and algorithmic market making, **collusion is contingent, not universal**: initial policies and patience determine which equilibrium is reached; explicit belief modeling separates robust reward-punishment collusion from fragile pseudo-collusion; in market making, adverse selection acts as a novel disciplining force. (Scope note: economic stochastic games, not video games — included as MARL technique transfer.)

**Key innovations.**
- Action-only fictitious-play beliefs + two-timescale updates, with ε-Nash convergence guarantees under weaker conditions.
- Contingency analysis of collusion (initialization, patience, belief modeling, adverse selection).

### 7.2 Sample-Efficient Self-Training and Self-Play for Large Language Models
- **Authors:** Deep Shah, Nehal Kathrotia
- **Affiliation:** Google, Mountain View, USA
- **Venue:** Not stated
- **Links:** [arXiv:2612.10086](https://arxiv.org/abs/2612.10086) · [PDF](https://arxiv.org/pdf/2612.10086)

**Abstract (condensed).** As high-quality human text is exhausted, post-training depends on self-training, self-play and RL with verifiable rewards, yet scaling exposes a paradox: synthetic traces are cheap to generate while useful learning signal is scarce — most compute goes to decoding long rollouts that yield zero/misleading gradient updates. The paper presents a unifying algorithmic+systems framework shifting optimization from raw rollout volume to **capability gain per generated token**, decomposing sample efficiency into multiplicative bottlenecks across task selection, rollout pruning, dense credit assignment, asynchronous decoding and verification. Tests across **nearly 600 competition math and coding problems**: easy prompts cost **1.5×–2.6× fewer tokens** than mixed prompts, so skipping mastered prompts saves less compute than prompt counts suggest (curriculum/verification assumptions examined). (Scope note: math/coding self-play, **no game environment** — included only as a self-play post-training technique relevant to game-agent RL pipelines.)

**Key innovations.**
- Multiplicative-bottleneck decomposition of self-play sample efficiency (selection → pruning → credit → async decode → verification).
- Systems implication for game RL: rollout volume is the wrong budget unit; mastered-prompt skipping saves less than counts suggest.

---

## Coverage notes

- **Visibility correction**: yesterday's digest reported freshest submission 2026-12-05 because the Dec 6/7/8 batches were not yet visible on arXiv. They are visible today (freshest `2612.12357`, 2026-12-08), consistent with sibling [[synthesis/2026-12-09/arxiv-ai-search]] and [[synthesis/2026-12-09/arxiv-paper-check]].
- **Classic games**: today's new work touches Pokémon (VGC doubles, Gen-9 search — two entries), chess representation convergence, Skat league play (↺), and Minecraft/GTA V/Counter-Strike/It Takes Two as world-model domains (CoWorld). No new Atari/StarCraft/Dota/Go/NetHack paper was both fresh (Dec 5–8) and new to the wiki; NetHack+ (`2612.06161`) and the action-history-copying study (`2612.05412`) remain covered in earlier digests.
- **Self-play / population-based training**: Pokémon VGC (frozen self-play snapshots), Skat (league: current + Fox + frozen snapshots), Sample-Efficient Self-Training (LLM self-play, tangential). Chess paper spans imitation/self-play/distillation regimes.
- **PCG**: honest thin for classic PCGRL — no new RL-for-level-generation paper in the Dec 5–8 window (freshest PCGRL entry remains `2611.22250`, 2026-11-17, already in wiki). UniGameBench (↺) covers LLM game *generation* verification instead.
- **Industry Game AI**: no major-studio (e.g. Tencent ARC / NetEase / EA) paper in the Dec 5–8 window. EdenLive (VAST) is the closest deployed-system entry; Google (Pokémon VGC author affiliation, personal-views note) and Shanda Group (GameRecon co-affiliation) are the other industry-adjacent affiliations. Yesterday's GameHorizon/Tencent ARC entry is not repeated.
- **Open-ended learning / curiosity / hierarchical RL / offline RL**: no strictly new game paper in window. Closest: GameRecon's weight-free recursive self-improvement and CoWorld's zero-shot transfer claims.
- **Excluded as tangential** (checked, not counted): ExactLLM `2612.11095` (Shapley "games" = cooperative-game estimators, not video games), Sparse Equilibria `2612.12219` (normal-form game complexity), Semantic Option Value negotiation `2612.12333` (contract negotiation benchmark), Algonauts `2612.12155` (brain/video-game neuroscience challenge), SpyCraft `2612.11545` (image-retouching self-play game framing).
- **Contradictions**: none observed across entries. One author-reported tension flagged in-text: Pokémon search paper's offline-metric trap (−28.0pp) vs its own root-prior gain (+9.8pp) — presented as the paper's central finding, not a wiki inconsistency.
