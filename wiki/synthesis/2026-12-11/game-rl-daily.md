---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-11)"
type: synthesis
created: 2026-12-11
updated: 2026-12-11
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, marl, self-play, population-based-training, foundation-models, world-models, pcg, procedural-content-generation, benchmarks, game-benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, offline-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-11)

- **Date**: 2026-12-11
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM game agents, NPC intelligence, bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models, model-based RL, offline RL).
- **Paper count**: **17 entries** — **11 new to this wiki** and **6 cross-listed** (marked ↺) from sibling digests published 2026-12-11. Cross-listed entries are the freshest primary coverage of a requested topic; each links to its earlier report and is not counted as new.
- **Window / method**: `websearch` was unavailable in this session ("Web search cancelled" on retry), so this is an **arXiv Export API** sweep run 2026-12-11T03:07Z: category lanes `cat:cs.AI`/`cs.LG` `submittedDate` Dec 9–11 (Dec 9 fully paginated: starts 0/80/160/240; verified totals **Dec 9 `cs.AI`=242 / `cs.LG`=220 / `cs.MA`=14; Dec 10 `cs.AI`=27 / `cs.LG`=23 / `cs.MA`=2; Dec 11 = 0/0/0 — visibility lag, freshest dated submission 2026-12-10**) plus `cat:cs.MA`/`cs.GT` Dec 5–11 and ~35 topic lanes (game+RL, game agent, self-play+game, Minecraft, Atari, StarCraft, NetHack, poker/chess+RL, PCG, level generation, game benchmark, world-model+game, MARL+game, NPC+LLM, Hanabi, Dota, Slay the Spire, robot soccer, ARC-AGI-3, foosball, population-based training), window 2026-11-28 → 2026-12-11 → **559 unique candidates**, deduplicated by arXiv base ID against the whole wiki (**11,894 IDs**). Effective new window: **2026-12-08 → 2026-12-10** (Dec 8 items below were missed by the 2026-12-09 digest, which closed at Dec 8 visibility on Dec 9 morning). Affiliations for new entries come from the arXiv HTML head/footnotes checked this session, with "not stated" where absent (SpireNet; AL-GCM-MARL). **Abstracts below are condensed** from arXiv metadata, not verbatim; **key innovations are my summary**. All numbers are **author-reported**, not independently reproduced. Temporary API/HTML cache was kept only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/game-rl-2026-12-11/` and removed after use; no `raw/` changes.
- **Language**: English, matching the source papers.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game RL | Pot of Gold (PoG) | Multi-policy evolutionary mixtures reach Atari-200M human-normalized IQM 11.7 (vs MEME 9.5) in 11 h on **one** GPU, open source |
| 2 | Game RL | SpireNet (Slay the Spire 2) | Search-free async RL, six character specialists deployed greedily in-engine: 5,510/6,000 Ascension-10 solo wins (91.83%) |
| 3 | Game RL | Balanced Population Evolution (robot soccer) | FXP* dominance-pruning + sampling floor + causal message aggregation fixes self-play/FXP stagnation; emergent passing/division of labour up to 3v3 humanoids |
| 4 | Game RL | Adaptive Policy Orchestration (BVR air combat) | *When* you switch policies matters: state-preserving mid-episode FSM handoff (80.43%) vs cross-episode Bayesian opponent inference (92.05%, +9.85pp) |
| 5 | Game AI Bot ↺ | Look Ahead, Speak Once (PLAR) | Latent reasoning distilled from a privileged solver (10 latents/move): 60% vs 49% action-only fine-tune on unseen visual puzzles; memory 34%→72% |
| 6 | Game AI Bot | Running a Lap in As One | LLMs converge on the same word in 2–3 rounds where humans take ~8, and more directly (26/27 embedding comparisons) |
| 7 | Game Foundation Models ↺ | Claws (Cloning Atari Worlds) | Discrete-commit world model: 99.999% exact next-state on 119M frames, 93.4% of full episodes error-free; agents trained inside transfer intact |
| 8 | Game Foundation Models | AMODE (AAAI 2027) | Action-grounded motion decomposition lets TSSM world models match/beat unconstrained defaults on Atari-100K + DMControl under strict compute/memory budgets |
| 9 | Game Foundation Models ↺ | WorldScape 3.0 | White-box executable scene graphs + few-step causal renderer at >30 FPS (open-ended interaction world model; game-adjacent) |
| 10 | Game Benchmarks ↺ | FoosBench | Real foosball table, one robot per side, unsupervised: Elo Open Play + language Simon Says for VLAs under a live reactive opponent |
| 11 | Game Benchmarks | RoboEscape | Escape-room puzzles in Isaac Sim that separate planner (System 2) from executor (System 1) failure via privileged-reference substitution |
| 12 | Game Benchmarks | Witnessing Discrepant Behavior in Wargaming (SMAC) | Label-free geometry/elastic/MMD ensemble comparison distinguishes policy-linked subgroups from natural trajectory variation on SMAC |
| 13 | Related techniques | ACES (MARL coevolution) | Critic-derived coupling decomposes full-team evolutionary search into coordinated group subproblems; improves multiple MARL backbones |
| 14 | Related techniques ↺ | AL-GCM-MARL (AAAI-27 ext.) | Parameter-sharing gradient conflicts are layer/tensor-localized and drifting; structure-aware mitigation preserves PS efficiency |
| 15 | Related techniques ↺ | Temporal Skill Reuse (TSR, AAAI 2027) | Reuse high-value joint-action fragments as annealed temporal skills for MARL exploration, no high-level policy added |
| 16 | Related techniques | SCOPE / CASA (active sensing MARL) | Agents choose *what to observe* as well as what to do; counterfactual sensing credit beats fixed/random sensing, sim-to-real shown |
| 17 | Related techniques | Non-visual RoboCup predictive world model | Ego-centric Cartesian world model on one robot's hardware budget: preliminary mean prediction error < 1 m (workshop paper) |

---

## 1. Game RL

### 1.1 Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning
- **Authors:** Tyler Clark, Behrad Koohy, Mark Towers, Christine Evers, Jonathon Hare
- **Affiliation:** University of Southampton (Clark, Evers, Hare); Luffy AI (Koohy); Anyscale (Towers) — per arXiv HTML
- **Venue:** Not stated
- **Links:** [arXiv:2612.15047](https://arxiv.org/abs/2612.15047) · [PDF](https://arxiv.org/pdf/2612.15047)

**Abstract (condensed).** Multi-policy deep RL historically holds the top Atari-57 scores, but is rarely adopted because it needs distributed training infrastructure and closed code. **Pot of Gold (PoG)** is a multi-policy algorithm reaching human-normalized interquartile mean **IQM 11.7 on Atari-200M**, vs 9.5 for MEME and 8.9 for Dreamer-v3, while training in **11 hours on a single GPU** with open-source code. Two contributions: (i) an **evolutionary meta-controller** selecting which policy (or combination) to use during data collection, and (ii) **reward rescaling by the second-order standard deviation of returns**, balancing learning across policies with different scales. Analysis finds both *selecting the policy most suitable to the task* and *producing data with diverse policies* are critical. (Also tested as an improvement applied to PPO.)

**Key innovations.**
- Single-GPU, open-source multi-policy RL at IQM 11.7 — removes the distributed-infra barrier that kept MEME-style methods unadopted.
- Evolutionary meta-controller for data-collection policy selection/mixtures + return-scale-aware reward rescaling.
- Population-based-training relevance: this is the population/mixture axis of Game RL, not self-play league play.

### 1.2 SpireNet: Search-Free Reinforcement Learning across Six Characters in Slay the Spire 2
- **Authors:** Haobo Huang
- **Affiliation:** Not stated in the arXiv HTML checked this session (no affiliation line)
- **Venue:** Not stated (19 pages, 6 figures, 11 tables; numerical archive included, per arXiv comment)
- **Links:** [arXiv:2612.14299](https://arxiv.org/abs/2612.14299) · [PDF](https://arxiv.org/pdf/2612.14299)

**Abstract (condensed).** A deck-building agent commits to card choices long before it knows upcoming enemies/rewards. **SpireNet** is a family of **six character-specific policies** trained by **asynchronous RL** and deployed **greedily in the original game engine** (no search at play time). On build 0.114.0, six public checkpoints won **5,510 of 6,000 ordinary solo Ascension-10 games** (1,000 runs per character; 2,400 distinct seeds, since characters share seeds). A seed-overlap-preserving bootstrap gives a 95% interval of **91.07–92.58%** around the **91.83%** equal-character win rate. The paper separates *practising* a strategy from *acquiring* it: a Silent specialist gained **+6.8pp** when given a Shiv deck in combat but only **+0.9pp** over its parent from natural starts; with frozen Silent weights, moderate external steering raised Shiv-criterion end decks from **0.65% to 33.25%** while the paired win-rate change was **+0.60pp** (95% interval spanning zero). For Defect, small-model continuation won more games at a fixed compute deadline; in an equal-update comparison direct expansion beat distilled initialization. Includes checkpoint/outcome programmatic checks and one traced decision.

**Key innovations.**
- Search-free deployment in the shipped engine at Ascension-10 scale (91.83% equal-character win rate), with seed-overlap-aware statistics.
- A clean practice-vs-acquisition decomposition: supplied-deck combat skill (+6.8pp) does not imply deck-building acquisition (+0.9pp).
- Steering a frozen policy changes deck composition 0.65%→33.25% with no detectable win-rate effect — deck identity is steerable independently of strength.

### 1.3 Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer
- **Authors:** Jiayi Zhao, Haitong He, Kangyu Huang, Pucheng Shao, Jianfeng Liao, Zhongyu Li, Zike Yan
- **Affiliation:** Hong Kong Embodied AI Lab and The Chinese University of Hong Kong (He, Huang, Li, Yan; Zhao also QYRO and School of AI, Beihang University); QYRO (Shao, Liao) — per arXiv HTML
- **Venue:** Not stated
- **Links:** [arXiv:2612.14348](https://arxiv.org/abs/2612.14348) · [PDF](https://arxiv.org/pdf/2612.14348)

**Abstract (condensed).** Multi-agent robot soccer is a mixed cooperative-competitive game with long-horizon decisions, physical interaction and strong non-transitivity, making population-based training attractive. Fictitious Cross-Play (FXP) pairs continuous policy learning with counter-policy training to escape self-play's suboptimal team strategies without the full cost of iterated best responses — but in high-dimensional robot soccer the authors observe FXP **stagnating in overly conservative play** while growing populations inflate evaluation cost. **FXP\*** adds **balanced population evolution**: empirical dominance pruning plus an **additive sampling floor** that keeps exposure to moderately challenging opponents. **Causal message aggregation (CMA)** uses teammate information for team performance. The framework uses a hierarchical policy (high-level teamplay over pretrained low-level skills). In wheeled robot soccer FXP* **outperform all compared methods in direct competition** (ablations support each component); demonstrated in mid-sized and small-sized humanoid **3v3** matches with emergent passing, division of labour and tactical off-ball movement.

**Key innovations.**
- Diagnosis: vanilla FXP/self-play populations go conservative in robot soccer; dominance pruning + an evaluation-cost-aware sampling floor is the fix.
- CMA teammate-message aggregation on top of a hierarchical skill policy.
- Population-based training (not league/PSRO) as the mechanism for non-transitive mixed coop-comp play.

### 1.4 Adaptive Policy Orchestration Across Temporal Boundaries in BVR Air-Combat Simulation
- **Authors:** Haocheng Sun
- **Affiliation:** School of Artificial Intelligence, Beijing Normal University (per arXiv HTML affiliation line; contact email domain `bupt.edu.cn` as printed)
- **Venue:** Technical report (7 pages, 6 figures, per arXiv comment)
- **Links:** [arXiv:2612.14393](https://arxiv.org/abs/2612.14393) · [PDF](https://arxiv.org/pdf/2612.14393)

**Abstract (condensed).** A paired study of *when* to adapt in a partially observed beyond-visual-range (BVR) air-combat simulator coupling radar tracking, missile employment and defensive manoeuvring. **Within-episode:** learned+scripted policies are distilled into timed hierarchical finite-state machines (T-HFSMs) under an explicit shared-state contract, enabling **state-preserving handoffs** via a causal sequence router and an out-of-distribution uncertainty gate. **Cross-episode:** episode-level **Bayesian opponent inference** + finite-horizon backward induction over a heterogeneous policy pool. On a held-out 396-game single-episode suite, synchronized within-episode orchestration scores **80.43%** overall — slightly *below* the strongest fixed baseline's 81.06% overall — but lifts the weaker side, Team B, to **84.34%** vs that baseline's 79.29% (the paper's "side-balanced" claim); on 132 held-out best-of-three series, cross-episode orchestration reaches **92.05%** score and **91.67%** series win rate, **+9.85pp** over the strongest fixed baseline (χ²=7.579, p<0.01). Claim: the effective adaptation boundary is dictated by information quality — shared temporal state makes mid-episode handoffs viable, full-episode evidence unlocks cross-episode gains. (Single-author technical report; simulator scope as stated in the paper's appendix.)

**Key innovations.**
- Head-to-head of the two adaptation boundaries (mid-episode handoff vs between-episode inference) in one simulator, with a shared-state contract as the enabler.
- Hierarchical FSM distillation as a policy-switching substrate for game/sim agents.
- Opponent inference over a heterogeneous pool, best-of-three series protocol.

---

## 2. Game AI Bot

### 2.1 Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles (PLAR) ↺
- **Authors:** Amirhossein Abaskohi, Yuhang He, Neel Joshi, Peter West, Giuseppe Carenini, Vibhav Vineet
- **Affiliation:** University of British Columbia; Microsoft Research
- **Venue:** Not stated
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-11/arxiv-ai-search]]; not counted as new.
- **Links:** [arXiv:2612.15943](https://arxiv.org/abs/2612.15943) · [PDF](https://arxiv.org/pdf/2612.15943)

**Abstract (condensed).** Vision-language agents that reason explicitly pay thousands of tokens per move and generalise poorly when fine-tuned to verbalise reasoning; latent reasoning is cheap but agents often ignore it. In puzzles/games the correct reasoning is privileged at training time (engine knows the true state, an exact solver knows the optimal plan). **PLAR** distils that reasoner into latent reasoning: each latent group is trained to decode the board after one more planned move (multi-step lookahead), with a **latent bottleneck + attention mask** forcing action to attend only to latents. For partial-observable puzzles (full board only on the first screen) a few latents carry across moves as memory, refined by RL on the agent's own play. On harder unseen puzzles, PLAR with Qwen3-VL-4B reaches **60% success with 10 latents/move vs 49% action-only fine-tuning and 32% for a text world model writing 486 tokens/move**, across five models from three families; memory lifts memory-puzzles **34%→72%**, RL lifts harder puzzles **60%→67%**. (Submitted 2026-12-10 — freshest game entry in today's sweep.)

**Key innovations.**
- Privileged-solver distillation into *lookahead* latents (current-board-only latents help little; more lookahead steps at test time help).
- Latent bottleneck as an architectural commitment device; carried latents as memory for first-screen-only puzzles, then RL refinement.

### 2.2 Running a Lap Until LLMs Output the Same Word: Language Models Converge Faster and More Directly Than Humans in As One
- **Authors:** Cheng Arn David Goh
- **Affiliation:** Department of Computer Science, University of Toronto
- **Venue:** Not stated
- **Links:** [arXiv:2612.15785](https://arxiv.org/abs/2612.15785) · [PDF](https://arxiv.org/pdf/2612.15785)

**Abstract (condensed).** *As One* is a two-player word game requiring convergence on the same word with **no direct communication** — an observable test of whether LLMs share humans' semantic world. Three LLMs (Sol, DeepSeek, GLM-5.3) played copies of themselves and each other, in free-choice games and on the **83 nonidentical starting pairs** from the Cazalets human baseline; convergence measured in rounds and directness via path efficiency in MiniLM, Word2Vec and GloVe embeddings. Model pairs matched in nearly every game in **2–3 rounds where humans took about eight**; cross-play was slower than self-play but still faster than humans. Paired by starting pair, model trajectories were more efficient than human trajectories in **26 of 27** population-by-embedding comparisons. The authors frame this as behavioural support for the Platonic Representation Hypothesis, with the causal mechanism left open (a JEPA-trained player is proposed as future work). (Single-author study; treat model names/results as author-reported.)

**Key innovations.**
- A tacit-coordination word game used as a measurable LLM-agent convention-formation testbed, with a human baseline on identical starting pairs.
- Self-play vs cross-play convergence gap for LLM pairs; embedding-space path efficiency as a directness metric.

---

## 3. Game Foundation Models

### 3.1 Cloning Atari Worlds: Learning Games in the Weights (Claws) ↺
- **Authors:** Zaishuo Xia, Shawheen Naderi, Weyl Lu, Yubei Chen
- **Affiliation:** University of California, Davis (per sibling report, PDF p.1)
- **Venue:** Not stated (project page sailab.ai/claws, per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-11/conference-digest]]; not counted as new.
- **Links:** [arXiv:2612.13841](https://arxiv.org/abs/2612.13841) · [PDF](https://arxiv.org/pdf/2612.13841)

**Abstract (condensed).** Can a world model clone an Atari game into its weights well enough to replace the simulator, with single-step errors not snowballing over long rollouts? **Claws** learns a neural game simulator directly from interaction data; the key is **committing each predicted state to a discrete value** every step, so a correctly recovered state carries no residual approximation error into subsequent transitions. On **26 Atari games, 17,290 full episodes (up to 20,000 frames)**: exact next-state prediction on 119M frames is **99.999%**, and **93.4%** of complete episodes run first-to-last frame with zero wrong states. Agents trained purely inside Claws transfer to the original games at performance matching agents trained in the originals (evaluated with agents unseen during model training). (Submitted 2026-12-08.)

**Key innovations.**
- Discrete state-commit as the mechanism that converts single-step accuracy into thousand-step exact rollouts.
- Simulator replacement claim tested by transfer, not just prediction accuracy.

### 3.2 AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models
- **Authors:** Le-Tuan Nguyen, Minh-Duong Nguyen, Dung D. Le
- **Affiliation:** VinUniversity, Hanoi, Vietnam (per arXiv HTML)
- **Venue:** AAAI 2027 (per arXiv comment)
- **Links:** [arXiv:2612.15008](https://arxiv.org/abs/2612.15008) · [PDF](https://arxiv.org/pdf/2612.15008)

**Abstract (condensed).** Transformer visual world models process observations holistically, wasting capacity on temporally redundant content, slowing imagined rollouts, biasing models toward static reconstruction, and — when different actions produce averaged futures — weakening causal reasoning and making rollouts unreliable for control. **AMODE** extends TSSM-based visual world models by anchoring transitions on the previous latent state and predicting **action-driven residual motion updates**: full state information is preserved through the content anchor while dynamics operate on sparse, low-entropy motion representations that admit aggressive compression into a smaller hidden size. Added mechanisms: action-grounded diversity regularisation and lightweight action-conditioned temporal discriminators for action sensitivity/rollout stability. On **Atari-100K and the DeepMind Visual Control Suite**, under strict compute/memory budgets, AMODE applied to state-of-the-art TSSM-based world models achieves performance **comparable to or better than their unconstrained default configurations**.

**Key innovations.**
- Motion-subspace dynamics: content anchor (full state) + compressed action-driven residual updates.
- Efficiency claim framed against *unconstrained* defaults under strict budgets — relevant to real-time game inference budgets.
- Action-sensitivity regularisation targeting the averaged-futures failure mode.

### 3.3 WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction ↺
- **Authors:** Jianjie Fang, Xin Zhang, Peizhi Tang, et al.
- **Affiliation:** Tsinghua University; Manifold AI; Zhongguancun Academy; Harbin Institute of Technology; Zhejiang University (per sibling report, PDF p.1)
- **Venue:** Not stated (37 pages, per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-11/conference-digest]]; not counted as new. **Scope note:** open-ended interactive world construction/rendering, game-adjacent rather than a game-playing agent.
- **Links:** [arXiv:2612.15307](https://arxiv.org/abs/2612.15307) · [PDF](https://arxiv.org/pdf/2612.15307)

**Abstract (condensed).** Four capabilities in one evolving state: (1) **open-ended agentic world construction** — executable, versioned, extensible white-box scene representations built from a single photo/monocular video/language by a geometry-aware multimodal model with deterministic verification tools; (2) **live in-process interactive editing** mid-simulation (version updates, guarded language control, articulated/embodiment operation); (3) a data-aligned real-time neural renderer — geometry-conditioned Render World Model trained on multi-source data (3D-engine captures, video-to-3D reconstruction, multimodal filtering, evidence-grounded recaptioning) distilled into a few-step causal streaming renderer; (4) scalable multi-agent interaction & memory (central authoritative simulation + per-view parallel rendering + hierarchical structured memory). Reported rendering is **>30 FPS** under adaptive KV-cache management, validated on unbounded-horizon rollouts and single-photo reconstruction (no reconstruction-accuracy numbers in the abstract). (Submitted 2026-12-09.)

**Key innovations.**
- White-box executable world representation instead of black-box generation, with deterministic verification in the construction loop.
- Real-time (>30 FPS) geometry-conditioned rendering with multi-agent consistent views.

---

## 4. Procedural Content Generation

**Honest thin — no new entry this window.** The exact-phrase lane `all:"procedural content generation"` submitted 2026-11-28 → 2026-12-11 returned **0** hits; `level generation + reinforcement` and `procedural generation + game` lanes returned only already-in-wiki or tangential items. Checked and excluded as tangential: UDGames v1 `2612.08544` (2026-12-05) — Universal-Dependency grammar verification for user/LLM-generated text in low-resource *language-learning* games, demonstrated with an Unreal Engine 5 word game (UDTelephone); it is a grammar-checking framework for learning games, not RL/LLM procedural level/content generation. The freshest classic PCGRL coverage remains in earlier digests (e.g. 2026-12-05); nothing fresh (Dec 8–10) and new to the wiki was found.

---

## 5. Game Benchmarks

### 5.1 FoosBench: A Real-Robot Adversarial Benchmark ↺
- **Authors:** Adidev Jhunjhunwala, Lorenzo De Sanctis, Richard D. Milvenan, et al.
- **Affiliation:** Creative Machines Lab, Columbia University, New York, NY, USA
- **Venue:** Not stated (6 pages, 6 figures, 3 tables, per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-11/arxiv-ai-search]]; not counted as new.
- **Links:** [arXiv:2612.15836](https://arxiv.org/abs/2612.15836) · [PDF](https://arxiv.org/pdf/2612.15836)

**Abstract (condensed).** Can vision-language-action models act in dynamic, strategic, real-time environments? **FoosBench** uses a **real foosball table with an independent robot on each side**, designed to run for long periods without human intervention (two independent robots, an automatic referee and a ball-return system). Success has two components: **Open Play** ranks policies by Elo from full games against a reactive opponent; **Simon Says** requires carrying out complex language instructions. The authors position foosball — fast-paced with a reactive opponent and well-defined success criteria — against typical VLA benchmarks of lone robots manipulating static objects. (Submitted 2026-12-09.)

**Key innovations.**
- Unsupervised physical adversarial benchmark (live opponent, automatic referee/ball return) for VLA/game-agent evaluation.
- Elo-based Open Play plus instruction-following Simon Says on the same table.

### 5.2 RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs
- **Authors:** Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh, Hoseok Lee, Jongmin Park, Taeheon Kim, Youngjae Yu
- **Affiliation:** Seoul National University; University of Massachusetts Amherst; KAIST (per arXiv HTML; per-author mapping as printed there)
- **Venue:** Not stated
- **Links:** [arXiv:2612.14646](https://arxiv.org/abs/2612.14646) · [PDF](https://arxiv.org/pdf/2612.14646)

**Abstract (condensed).** A dual-system (System 2 planner / System 1 executor) robot can fail because the planner chose the wrong subgoal or the executor couldn't execute the right one — end-to-end success can't tell them apart. **RoboEscape** is a benchmark of **chained escape-room puzzles in Isaac Sim** where a mobile manipulator must discover clues/prerequisites and physically act on them. Diagnosis works by **substituting a privileged reference for the planner or the executor at the subgoal handoff**, and difficulty is reported on **six human-rated axes** rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners escapes one scenario but **none solves more than one of five puzzles in another**; learned VLA executors succeed on **43–73%** of puzzle trials. The accompanying RoboEscape Dojo (RED) platform drives simulated and real FFW-SG2 hardware through one LeRobot/ROS 2 interface.

**Key innovations.**
- Planner/executor failure separation by privileged substitution at the handoff — a diagnostic protocol, not just a success rate.
- Human-rated six-axis difficulty profiling; game-like chained-puzzle tasks with physical prerequisites.

### 5.3 Witnessing Discrepant Multi-Agent Behavior in Wargaming Simulations
- **Authors:** Anastasia S. Georgiou, Zachary J. Grey, Dimitris G. Giovanis
- **Affiliation:** Johns Hopkins University (Hopkins Extreme Materials Institute; Civil & Systems Engineering; Applied Mathematics & Statistics), Baltimore, MD, USA; National Institute of Standards and Technology, Boulder, CO, USA (per arXiv HTML)
- **Venue:** Not stated
- **Links:** [arXiv:2612.12278](https://arxiv.org/abs/2612.12278) · [PDF](https://arxiv.org/pdf/2612.12278)

**Abstract (condensed).** In wargaming, movement can reveal hidden policies/tactical roles, but distinguishing genuinely different behaviours from natural trajectory variation is hard — especially without per-agent policy labels. The paper presents an interpretable, geometry-aware framework comparing multi-agent trajectory *ensembles*: **separable shape tensors** (trajectory geometry), **elastic functional analysis** (behaviour features over time) and **maximum mean discrepancy** (distributional separation between behavioural regimes). Demonstrated on the **StarCraft Multi-Agent Challenge (SMAC)** as a controlled wargaming testbed in a mixed-policy setting containing an aggressive-pursuit subgroup, with no individual policy labels used during representation construction or discrepancy scoring. Framed for behaviour discrimination and operational situational awareness where trajectories are the primary measurement. (Analysis/evaluation method paper — no new RL training; submitted 2026-12-08, missed by the Dec 9 digest's visibility window.)

**Key innovations.**
- Label-free ensemble-level behaviour discrimination on SMAC: geometry + functional + distributional views combined.
- Useful as an evaluation/analysis tool for MARL populations (e.g. detecting a deviant subgroup/policy in a league without labels).

---

## 6. Industry Game AI

**No new major-studio paper in the Dec 8–10 window.** No Tencent/NetEase/EA/Ubisoft-style deployed-gameplay-AI paper was both fresh and new to the wiki; the 2026-12-09 digest's industry entry (EdenLive/VAST) remains the latest industry-adjacent coverage and is not repeated. Closest industry-adjacent affiliations today: PoG (Luffy AI + Anyscale authors, but a University of Southampton-led open-source single-GPU result — §1.1), robot-soccer work with QYRO (§1.3), and PLAR's Microsoft Research affiliation (§2.1). SpireNet's six public checkpoints deployed in the original engine are a single-author release with no stated affiliation (§1.2), not a studio deployment. No deployment-scale latency/player numbers are claimed in today's industry-adjacent abstracts beyond PoG's 11 h single-GPU training time.

---

## 7. Related Techniques

### 7.1 ACES: Adaptive Cooperative Coevolution via Search Decomposition for Multi-Agent Reinforcement Learning
- **Authors:** Haoxu Wang, Ming-Chu Yang, Feng-Feng Wei, Yingjie Wang, Wei-Neng Chen
- **Affiliation:** South China University of Technology, Guangzhou, China; Yantai University, Yantai, China (HTML footnotes 1–2; author-to-institution mapping not extracted this session)
- **Venue:** Not stated
- **Links:** [arXiv:2612.14874](https://arxiv.org/abs/2612.14874) · [PDF](https://arxiv.org/pdf/2612.14874)

**Abstract (condensed).** MARL + evolution hybrids typically keep a **fixed full-team search scope**, entangling weakly coupled policies in redundant joint optimisation while coupling-unaware updates disrupt coordination among strongly coupled policies. **ACES** estimates **dynamic search coupling from the centralized critic** and adaptively decomposes full-team evolutionary search into coupling-aligned **group-level subproblems**; each group becomes the unit of cooperative coevolution, jointly evolving strongly coupled policies as coordinated units. Experiments on challenging continuous and discrete tasks show ACES **consistently improves multiple MARL backbones and outperforms state-of-the-art MARL and hybrid MARL–EA baselines** (no game environments named in the abstract — generic MARL technique, transfer-relevant to cooperative game MARL; abstract-level evidence only).

**Key innovations.**
- Critic-derived, time-varying coupling replaces fixed full-team evolutionary search.
- Group-as-unit coevolution preserves established coordination while searching.

### 7.2 A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning (AL-GCM-MARL) ↺
- **Authors:** Qi Xiang, Mingsheng Fu, Liwei Huang, Naizhuo Zeng, Hong Qu
- **Affiliation:** Not stated in the arXiv HTML/abstract page checked this session (sibling report likewise lists none; not inferred)
- **Venue:** Extended version of a paper accepted to AAAI-27 (per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-11/arxiv-daily]]; not counted as new.
- **Links:** [arXiv:2612.15094](https://arxiv.org/abs/2612.15094) · [PDF](https://arxiv.org/pdf/2612.15094)

**Abstract (condensed).** Parameter sharing (PS) forces heterogeneous per-agent gradients through the same parameters, causing conflicting optimisation interference. The paper's diagnosis: conflicts are **localised across layers and tensors**, conflict-prone regions **dynamically change** during training, and full-network aggregation obscures the fine-grained interference. **AL-GCM-MARL** is a general structure-aware mitigation framework exploiting that structure via **adaptive layer localisation + tensor-level conflict resolution**, compatible with different conflict-resolution operators and applicable to both value-decomposition and policy-gradient MARL. Experiments show consistent cooperative-performance gains across diverse MARL backbones while preserving PS parameter efficiency without additional agent-specific parameters. (Submitted 2026-12-09.)

**Key innovations.**
- Structural diagnosis of PS gradient conflict (where it lives, how it drifts) before the fix.
- Operator-agnostic, layer/tensor-level resolution; no extra per-agent parameters.

### 7.3 From Trajectories to Skills: Temporal Skill Reuse for Efficient Exploration in Cooperative MARL (TSR) ↺
- **Authors:** Kangze He, Yuanjun Li, Zhihao Chen, Mingchao Zhang, Kun Hu, Dapeng Li, Lingming Zeng, Bin Zhang, Zhiwei Xu, Zhumin Chen
- **Affiliation:** Shandong University; Key Laboratory of Cognition and Decision Intelligence for Complex Systems, Institute of Automation, Chinese Academy of Sciences
- **Venue:** AAAI 2027 (per arXiv comment)
- **Status:** ↺ Cross-listed from [[synthesis/2026-12-11/arxiv-ai-search]]; not counted as new.
- **Links:** [arXiv:2612.14873](https://arxiv.org/abs/2612.14873) · [PDF](https://arxiv.org/pdf/2612.14873)

**Abstract (condensed).** Cooperative MARL coordination depends on temporally extended behaviours, yet conventional exploration acts at single-step joint actions and never reuses valuable multi-step sequences. **TSR** is a training-time framework that dynamically extracts high-value joint-action fragments from online trajectories and reuses them as **temporal skills** to guide exploration — no separate high-level policy, decentralized execution preserved, backbone learner and evaluation policy unchanged. An auxiliary multi-particle state-value network trained with a **maximum-mean-discrepancy (MMD) objective** scores candidate fragments via a position-aware optimistic heuristic; top scorers enter a compact skill library, retrieved by relative state-feature similarity + fragment quality and initiated with an **interest-weighted reuse probability that anneals**. Across multiple MARL scenarios, TSR-enhanced algorithms improve sample efficiency and achieve competitive/superior performance vs strong baselines. (Submitted 2026-12-09.)

**Key innovations.**
- Fragment-level skill reuse as temporary exploration guidance, explicitly *not* a hierarchical policy.
- MMD-scored skill library with annealed, interest-weighted initiation.

### 7.4 Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning (SCOPE / CASA)
- **Authors:** Sehyeok Kang, Se-Young Yun
- **Affiliation:** Kim Jaechul Graduate School of AI, Korea Advanced Institute of Science and Technology (KAIST), Seoul, South Korea
- **Venue:** Not stated
- **Links:** [arXiv:2612.14359](https://arxiv.org/abs/2612.14359) · [PDF](https://arxiv.org/pdf/2612.14359)

**Abstract (condensed).** Embodied agents often control *how* they acquire information, so they must decide both what to do and what to observe — harder in multi-agent settings where sensing must adapt to local situation and role. The paper formalises **SCOPE** (Sensing Control for Optimized Perception and Execution in MARL): each agent picks a task action (affects the environment) and a **sensing action** (determines its next observation); sensing affects performance only indirectly via future observations, making sensing credit assignment the core difficulty. **CASA** (Counterfactual Adaptive Sensing Assignment) separates task and sensing policies with a sensing-specific critic, assigning sensing credit by counterfactually comparing the chosen sensing mode against alternatives under the same local context. On SCOPE-formulated cooperative MARL benchmarks CASA consistently beats fixed, random and learned-sensing baselines; analyses show the sensing policy adapts to task context and agent roles, with real-robot experiments demonstrating sim-to-real transfer. (Generic cooperative-MARL technique; no named game environment in the abstract.)

**Key innovations.**
- Active perception as a first-class MARL action with its own counterfactual critic.
- Role/context-adaptive sensing specialisation, evaluated sim-to-real.

### 7.5 A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games
- **Authors:** Francesco Petri, Charlotte Primiceri, Emanuele Musumeci, Vincenzo Suriani, Aldo Gangemi
- **Affiliation:** Institute of Cognitive Sciences and Technologies, National Research Council (CNR), Rome, Italy; Sapienza University of Rome (Dept. of Information, Automation and Management Engineering); AlmaAI, University of Bologna, Italy (per arXiv HTML footnotes; funded by the Italian National PhD Program on AI at Sapienza, as printed)
- **Venue:** HSR workshop at the Humanoids conference 2026 (per arXiv comment)
- **Links:** [arXiv:2612.13376](https://arxiv.org/abs/2612.13376) · [PDF](https://arxiv.org/pdf/2612.13376)

**Abstract (condensed).** Robots in fast, chaotic games cannot always afford a large/remote reasoner. The paper presents a **small predictive world model operating on Cartesian coordinates rather than raw images**, lowering the compute needed to run locally on robot hardware. Applied to **RoboCup Humanoid Soccer**: a varied dataset is built by integrating game footage with robot logs and converting everything into the robot's subjective (ego-centric) reference frame. Preliminary experiments report a **mean prediction error of less than 1 metre**. (Workshop paper, submitted 2026-12-08; explicitly preliminary — no league-scale policy results claimed in the abstract. Distinct from the Dec 6 digest's quadruped robot-soccer self-play paper.)

**Key innovations.**
- Non-visual ego-centric world model sized for onboard robot compute in a soccer game domain.
- Footage+log fusion into the robot frame as the training-data recipe.

---

## Coverage notes

- **Visibility**: run at 2026-12-11T03:07Z. Verified arXiv totals: Dec 9 `cs.AI`=242/`cs.LG`=220/`cs.MA`=14, Dec 10 `cs.AI`=27/`cs.LG`=23/`cs.MA`=2, Dec 11 = 0/0/0 (consistent with sibling [[synthesis/2026-12-11/arxiv-paper-check]] / [[synthesis/2026-12-11/tech-report-digest]]). Freshest game-relevant submission is PLAR `2612.15943` (2026-12-10, ↺). Dec 9 batch material not in the 2026-12-09 digest (which closed under Dec 6–8 visibility) is included here: PoG, SpireNet, robot soccer, BVR orchestration, As One, AMODE, RoboEscape, ACES, SCOPE/CASA; Dec 8 items Claws (↺), Wargaming/SMAC and RoboCup world model complete the catch-up.
- **Classic games**: today's new work touches Atari twice at different levels (PoG multi-policy RL on Atari-200M; Claws world-model cloning ↺), SMAC wargaming analysis, Slay the Spire 2 deck-building RL, robot/RoboCup soccer, BVR air-combat simulation, foosball (↺) and visual puzzles (PLAR ↺). **No new** Atari-57-*agent* paper beyond PoG, and no new StarCraft-II/Dota/Go/chess/poker/Minecraft/NetHack training paper was both fresh (Dec 8–10) and new to the wiki; NetHack+ (`2612.06161`) etc. remain covered in earlier digests.
- **Self-play / population-based training**: PoG (evolutionary policy mixtures + meta-controller), robot soccer FXP* (balanced population evolution over FXP counter-policies), ACES (coevolution search decomposition), TSR (↺, annealed skill reuse). League/PSRO-style self-play has no fresh entry today; BVR orchestration is policy-pool selection/inference, not self-play training.
- **PCG**: honest thin (see §4) — exact-phrase lane = 0 in window; UDGames excluded as language-learning grammar verification, not PCG.
- **Industry Game AI**: honest thin (see §6) — no major-studio paper in window; closest are Luffy AI/Anyscale co-authorship on PoG and QYRO on robot soccer.
- **Open-ended learning / curiosity-driven / hierarchical RL / offline RL**: no strictly new game paper in window. Closest: PLAR's solver-distilled lookahead + RL refinement (↺), BVR's T-HFSM hierarchical handoffs, WorldScape's open-ended interaction (↺, game-adjacent), TSR's non-hierarchical skill reuse.
- **Excluded as tangential** (checked, not counted): *Collusion Is a Game* `2612.16607` (2026-12-10; four economic mini-games — pricing/steganography/shipping/council — with 14 LLMs, 237 games; multi-agent mechanism evidence, not a video-game/game-RL result); *Finite-Sample Limits of Clone-Invariant Game-Theoretic AI Evaluation* `2612.14727` (Chatbot-Arena-centred evaluation theory; Atari only as an empirical-boundary comparison); *Preserving Task Principles in Recursive Self-Play* (RGSP) `2612.14114` (API-Bank/ZebraLogic/MATH self-play, no game environment); *Can Language Models Learn from Failures Alone at Test Time?* (CoRed) `2612.15433` (countdown arithmetic games + math/code TTT); *Self-Supervised Camera-Controllable World Models* (LTA) `2612.15909` (novel-view/video world model, no game environment in abstract); MEC Pong networking `2612.15146` (edge-computing latency study, no AI agent); *NFL-World* `2612.10827` (2026-12-07; American-football play-understanding world model — sports analytics, not game-playing agents); UDGames `2612.08544` (see §4).
- **Contradictions**: none observed across entries. Flagged in-text tensions are the papers' own findings: SpireNet's practice-vs-acquisition gap (+6.8pp supplied-deck vs +0.9pp natural-start) and BVR's boundary-dependence (within-episode gain concentrated on Team B; cross-episode gain +9.85pp) — presented as results, not wiki inconsistencies. RoboCup world model (§7.5) is workshop-preliminary (<1 m mean error, no policy results) and is labelled as such.
