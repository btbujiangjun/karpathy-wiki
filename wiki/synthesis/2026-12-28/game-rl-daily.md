---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-28)"
type: synthesis
created: 2026-12-28
updated: 2026-12-28
sources: [arxiv.org]
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, self-play, imitation-learning, world-models, pcg, procedural-content-generation, benchmarks, open-ended, minecraft, brawlhalla, atari, netHack, continual-rl, serving, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-28)

- **Date**: 2026-12-28
- **Scope**: Game RL (Atari, StarCraft, Dota, Go, chess, poker, Minecraft, NetHack, multi-agent RL, self-play, population-based training, open-ended learning), Game AI Bot (LLM-powered game agents, NPC intelligence, game bot frameworks, autonomous gameplay), Game Foundation Models (generalist game models, game-playing foundation models, vision-language game agents), Procedural Content Generation, Game Benchmarks, Industry Game AI, and related techniques (self-play RL, curiosity, hierarchical RL, imitation learning, inverse RL, reward shaping, world models for games, model-based RL, offline RL).
- **Paper count**: **8 entries** — **5 new to this wiki** (first detailed coverage here) and **3 cross-listed** (marked ↺) that are already covered by sibling 2026-12-24/2026-12-28 digests but are the freshest in-window game-RL/agent items. Cross-listed entries are not counted as new.
- **Window / method**: arXiv Export API sweep run 2026-12-28. `websearch` was unavailable (`Web search cancelled`) so discovery used arXiv API only (same constraint as recent digests). A strict Dec 27→28 `cs.AI` submittedDate probe returned no visible entries, consistent with the 2026-12-28 paper-check/daily siblings (Dec 25/26/27/28 = 0 visible; freshest API-visible submissions remain 2026-12-24). Because the strict 24h window is empty, this digest reports **recent papers new to the wiki** from targeted game-RL/agent lanes (game+RL, self-play+game, LLM game agent, Minecraft agent, Atari RL, StarCraft RL, poker RL+LLM, video-game agent, world-model+game, NPC+LLM+game, procedural content generation+game) and flags older/catch-up items by submission date. Dedup was by arXiv base ID against the wiki ID corpus (`/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/wiki_ids.txt`, 12,658 IDs) and against 2026-12-28 sibling digests. Affiliations are best-effort from arXiv PDF page 1 / arXiv HTML; where not stated, marked "not stated (not verified beyond arXiv metadata)". Abstracts are condensed from arXiv metadata/PDF; key innovations are my summary; metrics are author-reported.
- **Honest scope notes**: No fresh Dec 27–28 game-RL submission was API-visible. The strongest genuinely game-specific new item in the sweep is **Brawl Lab** (2026-12-19, Brawlhalla imitation→PPO→self-play). Most Dec-22–24 game/agent papers in the lanes were already covered by the 2026-12-24/27/28 daily siblings (FPDou, Self-Taught Policy Improvement, Gated Counterfactual Memory, Tales of Tribute, CoGrow, CardKS, Xatu, SealWM, etc.). No new Atari/StarCraft/Dota/Go/chess/Minecraft-policy-training paper beyond already-covered entries surfaced; no new NPC-dialogue paper; PCG lane is thin (old catch-up only). PBT/open-ended learning appears only via a thesis catch-up.

## At a glance

| # | Section | Paper | One-line takeaway |
|---|---------|-------|------------------|
| 1 | Game RL / Imitation+RL | Brawl Lab (Brawlhalla) | Imitation of the strongest built-in bot hits 91% action accuracy but wins 2/300 vs hard bots; PPO self-experience lifts to 290/300 (96/100 vs Chosen); self-play improves vs its own midpoint but not clearly vs built-ins |
| 2 | Game RL Benchmark | ShiftBench (continual RL) | Diagnostic benchmark separating shift type from task-information protocol across Craftax/MinAtar streams; method rankings do not transfer across shift types and can reverse under evaluation choices |
| 3 | Open-ended / Robustness | Robust Agents in Open-Ended Worlds (PhD thesis) | UCL thesis unifying MiniHack procedural tasks, Maestro adversarial curricula, QC for multi-agent robustness, and DreamerV3+PAIRED world-model curricula (XLand-Minigrid) |
| 4 | PCG (catch-up) | Procedural Game Level Design with Deep RL | Unity 3D two-agent PPO setup: a hummingbird solver and a floating-island generator co-adapt to produce/play collectible layouts (catch-up, 2025-10) |
| 5 | Industry / Serving | Interactive World Model Serving | Characterizes action-to-frame latency/throughput for 4 open interactive world models on H100s; chunk size trades latency vs throughput, and GPU allocation should be chosen with chunk size |
| 6 | Game RL ↺ | FPDou (DouDizhu) | GWFP-inspired self-play for 3-player imperfect-information DouDizhu; unifies peasants in training, single-step avg+BR update, alternating on/off-policy schedule |
| 7 | Game AI Bot ↺ | Self-Taught Policy Improvement for VLM Game Agents | Uses reasoning traces (not raw actions) as alignment target; privileged-state rollouts distilled into pixel-only policy over ProcGen/MiniHack/Crafter |
| 8 | Game AI Bot / Memory ↺ | Gated Counterfactual Memory for LLM Game Agents | Counterfactual reflection memory with gating for co-evolving LLM game agents (AAMAS 2027 Findings per sibling coverage) |

---

## 1. Game RL

### 1.1 Brawl Lab: From Imitation to Reinforcement Learning
- **Authors:** Sagar Chethan Kumar; Rohith Kanathur
- **Affiliation:** Department of Computer Science, Columbia University (both authors) — per PDF page 1
- **Venue:** Not stated (arXiv comment: 16 pages, 16 figures; code/results URL in comment)
- **Links:** [arXiv:2612.31968](https://arxiv.org/abs/2612.31968) · [PDF](https://arxiv.org/pdf/2612.31968)

**Abstract (condensed).** The paper tests how far imitation of an expert goes in a fighting game and what self-experience adds. A neural network is trained to copy Chosen, the strongest built-in bot in Brawlhalla. After four hours of training on 32,417 games, it predicts Chosen's button presses correctly 91% of the time on unseen games, but only 48% when Chosen changed buttons. It wins just 2 of 300 games against the three hardest bots. The same network is then trained from 4,096 games with PPO. Against the three hardest bots it wins 290 of 300 games, including 96 of 100 against Chosen. In those same games, the share of active time spent in states Chosen rarely visited falls from 13.0% to 6.5%. Continued training against earlier policy versions for 1,024 self-play games yields a policy that wins 72 of 100 against its own midpoint version, but shows no clear gain against built-in bots.

**Key innovations.**
- Clean imitation-vs-RL decomposition in a real platform fighter: high offline action-prediction accuracy (91%) is shown to be a poor proxy for autonomous play quality (2/300 wins), exposing distribution-shift/off-expert-state failure.
- Practical post-imitation PPO stage: same network, 4,096 PPO games, reaches 290/300 vs three hardest built-ins and 96/100 vs Chosen (author-reported), while reducing time in Chosen-rare states (13.0%→6.5%).
- Self-play diagnostic: improvement transfers to the self-play opponent pool (72/100 vs midpoint) but not clearly to fixed built-in bots — an honest negative/nuance on self-play generalization.

**Scope note:** Game-specific RL (Brawlhalla). This is the only clearly new game-playing RL training paper in today's sweep.

### 1.2 ShiftBench: Why the Type of Shift Matters in Continual Reinforcement Learning
- **Authors:** Haosen Shi; Changnan Xiao; Sinno Jialin Pan
- **Affiliation:** The Chinese University of Hong Kong (Shi, Pan); ChangnXX.github.io (Xiao) — as printed on PDF page 1 (second affiliation is a personal/site identifier, not a named institution)
- **Venue:** Not stated
- **Links:** [arXiv:2612.33029](https://arxiv.org/abs/2612.33029) · [PDF](https://arxiv.org/pdf/2612.33029)

**Abstract (condensed).** Continual RL agents face different forms of non-stationarity: changing reward objectives, shifting environment dynamics, and cross-game transitions. Existing benchmarks often conflate what changes with the task information given to the agent. ShiftBench isolates these dimensions on a shared recurrent Q-learning backbone, pairing four fixed task streams (cumulative-reward, disjoint-reward, and environment-shift Craftax streams, plus a recurring MinAtar stream) with three task-information protocols (task-aware, task-unaware, task-agnostic). Replay-based, parameter-based, and option/skill-guided methods are evaluated under a unified pipeline. The diagnostics show method rankings do not transfer reliably across shift types; providing task identifiers can improve final performance under one shift while degrading it under another; and rankings also depend on evaluation design (immediate phase-end vs final return, and weighting of repeated tasks).

**Key innovations.**
- Factorial diagnostic design: shift type × task-information protocol on one backbone, making it possible to attribute failures to shift structure vs information regime rather than benchmark confounds.
- Game-RL-relevant benchmark substrate: Craftax and MinAtar streams (including cross-game recurrence) give a controlled setting for continual game-playing agents.
- Negative/diagnostic result: no stable winner across shift types; task IDs and evaluation choices can reverse conclusions (author-reported).

**Scope note:** Not a game-playing agent paper; included because it directly evaluates continual RL on game streams (Craftax/MinAtar), relevant to Game RL evaluation.

### 1.3 Robust Agents in Open-Ended Worlds (PhD Thesis, catch-up)
- **Authors:** Mikayel Samvelyan
- **Affiliation:** University College London, Department of Computer Science (PhD thesis) — per PDF cover
- **Venue:** PhD Thesis, UCL (submitted/dated Oct 18, 2024 on cover; arXiv posting 2025-12-09)
- **Links:** [arXiv:2512.08139](https://arxiv.org/abs/2512.08139) · [PDF](https://arxiv.org/pdf/2512.08139)

**Abstract (condensed).** The thesis addresses robustness and generalization of AI agents in open-ended worlds. It introduces MiniHack, a sandbox framework for procedurally generated NetHack-based RL tasks focused on generalization. It presents Maestro, an adversarial-curriculum approach for improving robustness and generality in two-player zero-sum games by generating progressively harder opponents/environments. It probes multi-agent robustness using quality-diversity methods to identify vulnerabilities in state-of-the-art football/soccer agents and suggests improved training. It also extends curriculum learning to cooperative settings (MAESTRO) and combines world models with adversarial curricula (DreamerV3 + PAIRED-style regret curricula in XLand-Minigrid), yielding agents that generalize to unseen domains.

**Key innovations.**
- MiniHack/NetHack procedural task sandbox for generalization-focused Game RL evaluation.
- Maestro/MAESTRO adversarial curricula for robust two-player zero-sum and cooperative multi-agent settings.
- Quality-diversity auditing of football-agent vulnerabilities; world-model + regret-based open-ended curriculum (DreamerV3 + PAIRED) for XLand-Minigrid generalization.

**Scope note:** Catch-up entry (thesis cover 2024, arXiv-posted 2025-12-09; not previously in wiki). Included because it directly covers Game RL/open-ended learning benchmarks (NetHack/MiniHack/XLand-Minigrid/soccer) requested in scope.
