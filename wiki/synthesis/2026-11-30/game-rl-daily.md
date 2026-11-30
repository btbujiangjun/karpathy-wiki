---
title: "Game RL & Game AI Bot — Daily Digest (2026-11-30)"
type: synthesis
created: 2026-11-30
updated: 2026-11-30
sources: []
tags: [game-rl, game-ai, llm-agents, reinforcement-learning, multi-agent-rl, self-play, population-based-training, foundation-models, world-models, pcg, benchmarks, npc, industry-game-ai, vlm, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-11-30)

- **Date**: 2026-11-30
- **Window**: new papers via arXiv Export API (`export.arxiv.org/api/query`, sorted by `submittedDate`, descending), submitted **2026-10-30 → 2026-11-30** (~31 days), ~45 topic queries across the 7 requested topics + related techniques; deduped (by base arXiv ID) against the whole-wiki ID baseline (all `wiki/synthesis/**/game-rl-daily.md` + sibling digests) so only papers **not already in this wiki** are listed. Honest note: arXiv is quiet in the **strict last-24h window 2026-11-29→2026-11-30** (0 new submissions, corroborated by sibling `wiki/synthesis/2026-11-30/*` digests); a recent 31-day window is used instead. **Recent proceedings**: `websearch` is unavailable in this environment ("Web search cancelled"); proceedings/conference info is taken **best-effort from arXiv `comment` + `journal_ref` fields** (e.g. NeurIPS 2026, ICLR 2026, IEEE CoG 2026, IEEE GEM 2026, SODA 2027); proceedings-only papers not mirrored on arXiv were not verifiable. **Affiliation**: arXiv Atom feed does not carry affiliations; extracted best-effort from arXiv HTML page-1 (`ltx_role_affiliation`), `Not stated` where absent, always verify on PDF p.1. All metrics/claims are **author-reported**, not independently reproduced. **Language**: source papers are English.
- **Topic coverage**: 1 Game RL; 2 Game AI Bot (LLM/VLM agents, NPC, frameworks); 3 Game Foundation Models; 4 Procedural Content Generation; 5 Game Benchmarks; 6 Industry Game AI; 7 Related techniques (self-play, imitation, MARL structure, continual/robust RL, world models). Topic 4 is thin in this window; strong PCG papers were already covered in earlier digests (see note in §4).

## Executive Summary

The freshest submissions (2026-11-25→26) cluster on **generative game worlds + interactive world models** and **long-horizon game agents**. (1) **Game Foundation Models**: MaLiang (Tencent) paints playable worlds from integer maps at 22 fps; Zoooo-WM/WorldRuler/WM^MLLM push persistent, rule-following, editable world models; LongWM-Bench measures long-horizon retention; PlaySmith compiles VLM knowledge into a **code world model** with zero inference-time tokens and ~15× lower latency. (2) **Cross-game RL**: CAMOPD (LIGHTSPEED + HKUST) does conflict-aware multi-teacher on-policy distillation for zero-shot cross-game generalization; Craftax-classic permanent/transient continual RL (Mila + Google DeepMind); ordered PPO clipping on **Atari**; LLM **self-play** under data scarcity. (3) **Classic-game RL progress**: chess (temporal-conditioned human behavioral cloning @ IEEE GEM 2026; visual-diffusion "next best move" incl. Connect Four/Go/billiards; Maia-2 user simulation), Go (Go-Go-Go real-time variant; **EXPSPACE-completeness of Go under Chinese rules**, prelim **SODA 2027**), concurrent stochastic games complexity, monadic alpha-beta pruning. (4) **MARL theory + practice**: separation principle (SALT), assume/guarantee contracts (IHA-MARL), modular MARLKIT, strategically-robust dynamic equilibria, imitation-bootstrapped MARL (SMAC), diffusion trajectory augmentation (**SMAC/SMAC-v2**), LLM-agent information-network steering. (5) **LLM/VLM game agents**: Game408/GameHunter (54 games, 408 checkpoints), white-box equilibrium agent for GLEE economic games (0 inference cost, 117k games), deception-mitigation as a partially-observable game, insider-attack/defense in LLM consensus. (6) **Industry**: Tencent (MaLiang); Unity (CrowdDirector); Huawei + Nanjing Univ (AutoRPG on **Genshin Impact / Wuthering Waves / Arknights: Endfield**, low-latency human-like combat QA); Google DeepMind (AtariBench; Mila+DeepMind continual RL); note **AutoRPG targets shipped commercial games but is a research QA tool, not a studio-authored deployment**; no named game studio (EA/Ubisoft/Riot/Blizzard/Valve/Nintendo/Sony/Epic/miHoYo/NetEase Tencent Games…) publishing shipped in-game AI here; WorldRuler builds data on **GTA-V + Habitat**. (7) **Related**: self-play VLM verifier (PROVE), imitation-bootstrapped MARL, ICLR-2026 Pareto-optimality result for RLHF reward models. Details per topic below.

---

## 1) Game RL — Reinforcement Learning in Games, MARL, Self-Play, PBT, Open-Ended

### Temporal Conditioning for Human Behavioral Cloning in Chess (2611.33106v1)
- **Title**: Temporal Conditioning for Human Behavioral Cloning in Chess
- **Authors**: Victor Dziwniel; Tianxiang Lu
- **Affiliation**: IU International University of Applied Sciences, Erfurt, Germany
- **Venue/conference**: **2026 IEEE Gaming, Entertainment, and Media Conference (GEM), Berlin** (accepted manuscript; journal_ref pp.1–6); arXiv 2026-11-24 (cs.AI). Code + weights released (GitHub/HuggingFace).
- **Abstract**: Behavioral-cloning models in chess predict human moves from board state but ignore temporal inputs such as remaining clock; time pressure strongly determines human decision quality. We introduce a time-aware transformer extending a Chessformer-style architecture with learned temporal-conditioning tokens (player clock, time control, recent tempo) plus behavioral heads for thinking time and resignation; trained on large-scale online chess data; temporal conditioning gives modest overall gains but substantially stronger gains under time pressure and reduces systematic over-strength vs time-agnostic baselines; better thinking-time/resignation prediction and human move-quality degradation in critical time regimes.
- **Key innovations**: Learned temporal-conditioning tokens (clock/time-control/tempo); behavioral heads for thinking time + resignation; models human time-pressure degradation instead of maximal play; human-like (not engine-strong) chess; **imitation learning / behavioral cloning**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.33106) · [PDF](https://arxiv.org/pdf/2611.33106v1) · [Code](https://github.com/Prof-it/temporal-chess-model) · [Weights](https://huggingface.co/holymolyyy/temporal-chess-model)

### Learning the Next Best Move with Visual Diffusion Models (2611.30879v1)
- **Title**: Learning the Next Best Move with Visual Diffusion Models
- **Authors**: Amir Razlighi; Ali Mahdavi Amiri; Yiorgos Chrysanthou; Andrey Voynov; Daniel Cohen-Or
- **Affiliation**: Simon Fraser University; University of Cyprus; CYENS Centre of Excellence; **Google DeepMind**; Tel Aviv University
- **Venue/conference**: arXiv preprint 2026-11-23 (cs.GR); project page.
- **Abstract**: Visual diffusion models can learn to predict the next best move in sequential-reasoning tasks without explicitly exploring future steps or exhaustive search; fine-tuning a pretrained model on visual-state→next-best-move pairs selects actions whose value depends on consequences several steps ahead, predicted directly in image space without symbolic representation or search; repeated predictions build a solution one decision at a time; demonstrated on **chess puzzles, tile pathfinding, Connect Four, Go, billiards**; in chess it finds best move more often than recalling similar positions incl. sacrifices whose benefit emerges later; learns move costs implicitly.
- **Key innovations**: Next-Best-Move prediction in **image space**; no explicit search at inference; implicit lookahead; works across games (chess/Go/Connect Four/billiards); **model-based / visual RL** flavor with diffusion.
- **Links**: [arXiv](https://arxiv.org/abs/2611.30879) · [PDF](https://arxiv.org/pdf/2611.30879v1) · [Project](https://amirhossein-razlighi.github.io/next_best_move)

### Playing Dumb: How a Chess Transformer Simulates Users Across Skill Levels (2611.03439v1)
- **Title**: Playing Dumb: How a Chess Transformer Simulates Users Across Skill Levels
- **Authors**: Difan Jiao; George Eilender; Zhenwei Tang; Ashton Anderson
- **Affiliation**: Department of Computer Science, University of Toronto
- **Venue/conference**: arXiv preprint 2026-11-02 (cs.AI).
- **Abstract**: Studies **Maia-2**, a chess transformer predicting human moves conditioned on skill; holds board + weights fixed; probes 172 chess concepts show encoded knowledge nearly constant across skill; lower-skill behavior reflects different use of retained knowledge, not less knowledge; fine-tuning only the final output layer raises best-move accuracy in lowest skill band 14.4%→82.8%, transferable from highest-skill representations; SAE concept steering improves lower-skill decisions without changing concept encoding.
- **Key innovations**: User simulation across skill levels; knowledge-vs-use disentangling via probes + SAE; output-layer recovery of strong play; relevant to **human-like game bots** and skill-graded opponents.
- **Links**: [arXiv](https://arxiv.org/abs/2611.03439) · [PDF](https://arxiv.org/pdf/2611.03439v1)

### Alpha-Beta Pruning via Monadic Continuations (2611.32320v1)
- **Title**: Alpha-Beta Pruning via Monadic Continuations
- **Authors**: Martín Escardó; Paulo Oliva
- **Affiliation**: Department of Computer Science, University of Birmingham; School of Electronic Engineering and Computer Science, Queen Mary University of London
- **Venue/conference**: arXiv preprint 2026-11-24 (cs.AI).
- **Abstract**: Monadic formulation of alpha-beta pruning combining continuation + reader monads; alpha-beta bounds recorded within monadic outcomes, move types unchanged; ordinary continuation monad suffices to return optimal outcomes and optimal plays; proved correctness (same optimal outcomes/plays as exhaustive minimax); tic-tac-toe implementation shows 39× reduction in plays evaluated vs exhaustive search; compositional adversarial-search alternative.
- **Key innovations**: **Alpha-beta pruning** reformulated + **formally verified**; monadic abstraction; no move-type bounds; optimal-play extraction.
- **Links**: [arXiv](https://arxiv.org/abs/2611.32320) · [PDF](https://arxiv.org/pdf/2611.32320v1)

### The Computational Complexity of Concurrent Stochastic Games: Exact Value and Approximation (2611.30447v1)
- **Title**: The Computational Complexity of Concurrent Stochastic Games: Exact Value and Approximation
- **Authors**: Ali Asadi; Krishnendu Chatterjee
- **Affiliation**: Institute of Science and Technology Austria (ISTA)
- **Venue/conference**: arXiv preprint 2026-11-23 (cs.GT).
- **Abstract**: Two-player zero-sum **concurrent stochastic games**, infinite horizon, simultaneous actions, limit-average objective; approximation within additive error improves from TFNP[NP] to **TFNP**, gap problem in NP∩coNP; exact decision improves from PSPACE/SQRT-SUM-hard to ∃ℝ ∩ co-∃ℝ and PosSLP-hard.
- **Key innovations**: Tighter complexity bounds for concurrent stochastic games; game-theoretic RL foundations.
- **Links**: [arXiv](https://arxiv.org/abs/2611.30447) · [PDF](https://arxiv.org/pdf/2611.30447v1)

### Conflict-Aware Multi-Teacher On-Policy Distillation in Aligned Action Spaces for Cross-Game Generalization (2611.21094v1)
- **Title**: Conflict-Aware Multi-Teacher On-Policy Distillation in Aligned Action Spaces for Cross-Game Generalization
- **Authors**: Jing Yi; Cehao Yang; Hualei Zhang; Haitao Li
- **Affiliation**: **LIGHTSPEED**; HKUST(GZ); HKUST
- **Venue/conference**: arXiv preprint 2026-11-16 (cs.AI).
- **Abstract**: Zero-shot cross-game generalization: consolidate source-game experts into one VLM controlling unseen games from raw pixels, no target-game updates; CAMOPD fixes token→action misalignment (subword length bias) via complete-action alignment over legal actions, and multi-teacher policy conflict via cross-evaluation of visual specialists across source games (upweight compatible, suppress conflicting); on GameWorld temporal/directional transfer with Qwen3.5-4B, 26/30 (86.7%) & 24/30 (80.0%) Task-1 zero-shot on unseen GeoDash/Doodle Jump, beating prompting/weight-merging/multi-task.
- **Key innovations**: **Cross-game generalization**; conflict-aware multi-teacher **on-policy distillation**; aligned semantic action space; calibrated categorical policy; **Game Foundation Model** post-training.
- **Links**: [arXiv](https://arxiv.org/abs/2611.21094) · [PDF](https://arxiv.org/pdf/2611.21094v1)

### Imitation Bootstrapped Multi-Agent Reinforcement Learning (2611.18543v2)
- **Title**: Imitation Bootstrapped Multi-Agent Reinforcement Learning
- **Authors**: Tony H. Zhang; Connor Mattson; Daniel S. Brown
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-13 (cs.AI); preliminary version at PhysCollaBot Workshop, IROS 2026. Code/videos released.
- **Abstract**: Extends imitation-bootstrapped RL to cooperative teams; Round-Robin Behavior Cloning (R2BC) lets one demonstrator control one agent at a time while others run current policies; IBMARL trains imitation policy + RL policy per agent; centralized-critic ensemble selects among per-agent action proposals; gated imitation penalty (soft Q-filtered BC); at test time RL policy runs alone; on 4 cooperative MARL benchmarks surpasses imitation 2.6–4.2× faster on 2 tasks, only method to surpass on other 2, exceeds demonstrator on 2; works with real human demos.
- **Key innovations**: **Imitation + MARL**; R2BC; gated imitation penalty; centralized critics; **self-play-style proposal selection**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.18543) · [PDF](https://arxiv.org/pdf/2611.18543v2) · [Project](https://zhanghutony.github.io/ibmarl/)

### MASTARS: Multi-Agent Sequential Trajectory Augmentation with Return-Conditioned Subgoals (2611.17793v1)
- **Title**: MASTARS: Multi-Agent Sequential Trajectory Augmentation with Return-Conditioned Subgoals
- **Authors**: Jiwon Jeon; Myungsik Cho; Woojun Kim; Seongmin Kim; Woohyeon Byeon; Seungyul Han; Youngchul Sung
- **Affiliation**: KAIST; UNIST
- **Venue/conference**: arXiv preprint 2026-11-13 (cs.AI).
- **Abstract**: Offline **MARL** trajectory augmentation; MASTARS generates diverse + coordinated + globally coherent trajectories sequentially across agents with diffusion + inpainting for cross-agent consistency; significant gains on **MPE, SMAC, SMAC-v2** (StarCraft Multi-Agent Challenge) across offline MARL methods.
- **Key innovations**: Diffusion-based multi-agent trajectory augmentation; sequential-across-agents generation; inpainting coordination; **offline RL in games (SMAC)**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.17793) · [PDF](https://arxiv.org/pdf/2611.17793v1)

### A Modular Perspective for Modeling MARL Systems (2611.12314v1)
- **Title**: A Modular Perspective for Modeling MARL Systems
- **Authors**: Tiziano Maisonhaute; Jean-Christophe Soulié; Fabien Michel
- **Affiliation**: LIRMM, Université de Montpellier, CNRS; CIRAD
- **Venue/conference**: arXiv preprint 2026-11-09 (cs.LG); MARLKIT framework released.
- **Abstract**: Decomposes MARL into 8 interchangeable modules (agents, environments, learning, reward modeling, training/execution, communication, other-agent modeling, evaluation); MARLKIT framework; controlled variation/combination; reproducible experimentation.
- **Key innovations**: **MARL systems engineering**; modular reuse; MARLKIT.
- **Links**: [arXiv](https://arxiv.org/abs/2611.12314) · [PDF](https://arxiv.org/pdf/2611.12314v1) · [GitHub](https://github.com/tmaisonhaute/marlkit)

### A Separation Principle for Cooperative Multi-Agent Reinforcement Learning (2611.09644v1)
- **Title**: A Separation Principle for Cooperative Multi-Agent Reinforcement Learning
- **Authors**: Lucia Pezzetti; Nicolas Lanzetti; Antonio Terpin; Florian Dörfler; Giorgia Ramponi
- **Affiliation**: ETH Zürich; Caltech; University of Zürich
- **Venue/conference**: arXiv preprint 2026-11-06 (cs.MA).
- **Abstract**: Cooperative MARL with decoupled dynamics + shared population objective; proves separation principle (population cost-to-go upper-bounded by optimal-transport problem with single-agent cost-to-go); SALT learns single-agent policy + coordinates via optimal transport; scales + transfers to unseen fleet sizes; vehicle-delivery & grid-world gains (15–61%); canonical example mobility fleet; note applied to routing, not a video-game env.
- **Key innovations**: **Separation principle for cooperative MARL**; SALT; optimal transport; scalability.
- **Links**: [arXiv](https://arxiv.org/abs/2611.09644) · [PDF](https://arxiv.org/pdf/2611.09644v1)

### Assume/Guarantee Contracts for the Compositional Multi-Agent Reinforcement Learning of Heterogeneous Teams (2611.19078v1)
- **Title**: Assume/Guarantee Contracts for the Compositional Multi-Agent Reinforcement Learning of Heterogeneous Teams
- **Authors**: Dominic Klukas; Cyrus Neary
- **Affiliation**: University of British Columbia, Vancouver, Canada
- **Venue/conference**: arXiv preprint 2026-11-14 (cs.AI).
- **Abstract**: Heterogeneous-team MARL; assume/guarantee contracts (AGC-MAS): compositional subtask automaton + timeout + success-probability + dispatch; Iterative Heterogeneous Assignment for MARL (IHA-MARL) alternates contract assignment + training + capability reassessment; agent substitution + contract reuse; 100% final eval success on 3 benchmarks ×5 seeds; ~7–11× less training-loop time vs baselines; note applied to heterogeneous teams, benchmarks not necessarily video games.
- **Key innovations**: **Compositional MARL**; assume/guarantee contracts; iterative assignment; reuse/substitution.
- **Links**: [arXiv](https://arxiv.org/abs/2611.19078) · [PDF](https://arxiv.org/pdf/2611.19078v1)

### Strategically Robust Multi-Agent Control (2611.16388v1)
- **Title**: Strategically Robust Multi-Agent Control
- **Authors**: Boris Velasevic; Nicolas Lanzetti; Eric Mazumdar
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-12 (math.OC).
- **Abstract**: New equilibrium concept **strategically robust dynamic equilibrium** interpolating game-theoretic control ↔ robust control against misspecified opponent policies; open/closed-loop; computational benefits; vehicle platooning, inventory, network control; "free-lunch" welfare improvements; **dynamic games**, applied domains not video games.
- **Key innovations**: **Strategic robustness**; novel equilibrium; robust MARL/game-theoretic control.
- **Links**: [arXiv](https://arxiv.org/abs/2611.16388) · [PDF](https://arxiv.org/pdf/2611.16388v1)

### Permanent and Transient Representations for Continual Reinforcement Learning (2611.07327v1)
- **Title**: Permanent and Transient Representations for Continual Reinforcement Learning
- **Authors**: Nishanth Anand; Doina Precup
- **Affiliation**: McGill University; Mila; **Google DeepMind**
- **Venue/conference**: **NeurIPS 2026** (arXiv 2026-11-05, cs.LG).
- **Abstract**: Continual RL stability-plasticity; permanent (slow parametric) + transient (fast non-parametric) value systems; novel non-parametric transient estimator; image-based tasks + **Craftax-Classic**; outperforms baselines; **continual / open-ended-ish learning**.
- **Key innovations**: **Continual RL**; complementary learning systems; non-parametric transient value; Craftax game.
- **Links**: [arXiv](https://arxiv.org/abs/2611.07327) · [PDF](https://arxiv.org/pdf/2611.07327v1)

### Ordered Policy Optimization (2611.08936v1)
- **Title**: Ordered Policy Optimization
- **Authors**: Dongkyu Derek Cho; Pan Xu
- **Affiliation**: Duke University (Statistics; Biostatistics; Computer Science; Electrical & Computer Engineering)
- **Venue/conference**: **NeurIPS 2026** (arXiv 2026-11-06, cs.LG).
- **Abstract**: PPO variant; sorts importance ratios per minibatch, gives extreme ratios adaptive sample-wise clipping radii from a target tail profile instead of fixed range; still first-order; strong results on **MuJoCo + Atari**; **related technique: reward/trust-region shaping**.
- **Key innovations**: Adaptive ordered clipping; robust PPO; Atari.
- **Links**: [arXiv](https://arxiv.org/abs/2611.08936) · [PDF](https://arxiv.org/pdf/2611.08936v1)

### Zero-Shot Weight-Space Programming Across a Difficulty-Graded Ladder of Two-Player Games (2611.09271v4)
- **Title**: Zero-Shot Weight-Space Programming Across a Difficulty-Graded Ladder of Two-Player Games
- **Authors**: Eduardo C. Garrido-Merchán
- **Affiliation**: Universidad Pontificia Comillas (IIT, DIGNUM), Madrid, Spain
- **Venue/conference**: arXiv preprint 2026-11-06 (cs.AI); all networks + oracles + cold-prompt protocol released.
- **Abstract**: LLM constructs feed-forward network weights by hand, zero-shot, no training; 4-rung ladder (Nim, tic-tac-toe, Connect Four ×2 sizes, chess endgame) + structurally-unrelated matched-difficulty replicas; 10 networks; 6 proven correct vs independent oracle; chess rung exact on legality/1-ply mate but collapses on multi-move planning (84.1–100%→0.57–9.13%); **two-player games**; note weight-space programming, not classic RL training.
- **Key innovations**: **Weight-space programming**; LLM→policy network; verification; two-player games.
- **Links**: [arXiv](https://arxiv.org/abs/2611.09271) · [PDF](https://arxiv.org/pdf/2611.09271v4)

### Toward LLM Self-Play Under Data Scarcity: Effectiveness, Generalizability, and Trustworthiness (2611.08908v1)
- **Title**: Toward LLM Self-Play Under Data Scarcity: Effectiveness, Generalizability, and Trustworthiness
- **Authors**: Zhiyin Yu; Yuchen Mou; Bingzhe Wu; Zhonghai Wu; Shiyang Feng; Xiao Luo
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-06 (cs.AI); blue-sky / research-agenda paper.
- **Abstract**: Argues real-world LLM self-play needs effectiveness + generalizability + trustworthiness under data scarcity; three directions: data-centric self-play (experience generation), generalizable self-play (open-world/unverifiable tasks), trustworthy self-play (safe self-evolution); **self-play**; note applied to LLMs, not a specific game.
- **Key innovations**: **LLM self-play**; data scarcity; trustworthy self-evolution agenda.
- **Links**: [arXiv](https://arxiv.org/abs/2611.08908) · [PDF](https://arxiv.org/pdf/2611.08908v1)

### AtariBench: Evaluating Spatiotemporal Reasoning of Vision-Language Models in Atari Gameplay (2611.08755v1)
- **Title**: AtariBench: Evaluating Spatiotemporal Reasoning of Vision-Language Models in Atari Gameplay
- **Authors**: Mingjia Huo; Yao Fu; Bo Chang; Yaqing Wang; Dawei Zhu; Dylan Zhang; Xinyang Yi; Lichan Hong; Ed H. Chi; Hao Zhang; Jiaxi Tang
- **Affiliation**: University of California San Diego; **Google DeepMind**; Peking University; University of Illinois Urbana-Champaign
- **Venue/conference**: **NeurIPS 2026, Evaluations & Datasets Track** (arXiv 2026-11-05, cs.CV).
- **Abstract**: Controlled benchmark, **20 Atari 2600 games**, sequential decisions from high-temporal-resolution streams; decouples in-game dynamics from wall-clock inference; tests motion/direction inference, spatiotemporal reasoning, action grounding; SOTA VLMs show brittle sequential decision-making + over-reliance on text history; separability analysis; memory/prompting study; **Atari + Game Benchmark**.
- **Key innovations**: New **Atari** VLM-acting benchmark; spatiotemporal reasoning eval; perception-vs-action gap; **NeurIPS 2026**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.08755) · [PDF](https://arxiv.org/pdf/2611.08755v1)

### From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model (2611.35702v1)
- **Title**: From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model
- **Authors**: Yao Tong; Jiaxin Qi; Yan Cui; Yuhua Zheng; Jianqiang Huang
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-26 (cs.AI); agent harness PlaySmith.
- **Abstract**: VLM agents playing video games are costly per-step; PlaySmith constructs 3 modules from visual gameplay: visual Observer (persistent object identity), action-conditioned displacement (ACD, action→motion separating player vs autonomous physics), controller (lookahead over self-constructed Predictor); across **8 2D browser games**, competitive scores, **0 VLM tokens during episodes**, mean per-step latency 4.526→0.293 s; **self-constructed code world model**; **real-time inference**.
- **Key innovations**: **Code world model**; VLM→code distillation; ACD; zero inference-time tokens; **real-time game AI**; **world model for games**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.35702) · [PDF](https://arxiv.org/pdf/2611.35702v1)

### Beating the Pool, Not the Game: A White-Box Equilibrium Agent for Language-Based Economic Games (2611.10932v1)
- **Title**: Beating the Pool, Not the Game: A White-Box Equilibrium Agent for Language-Based Economic Games
- **Authors**: Sudhanshu Srivastava; Faisal Aqlan
- **Affiliation**: University of Louisville
- **Venue/conference**: arXiv preprint 2026-11-07 (cs.RO); **GLEE Competition** agent "sudsho".
- **Abstract**: Rule-based agent for **GLEE Competition** (bargaining, negotiation, persuasion); pool-percentile scoring sets demand targets + clamped equilibrium bounds; zero inference-time LLM calls; deterministic replay; 117,280 games, rating 2056, $0 inference, 26th/71 accounts; pool-aware clamp +274–330 rating vs replay baselines; **language-based economic games**, not a video game.
- **Key innovations**: **White-box equilibrium**; no-LLM inference; **$0 cost**; language-game bot; **GLEE benchmark**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.10932) · [PDF](https://arxiv.org/pdf/2611.10932v1)

### Go-Go-Go: the game of Go without turns (2611.06786v1)
- **Title**: Go-Go-Go: the game of Go without turns
- **Authors**: Andrea Cambiaghi; Marco Tarini
- **Affiliation**: Not stated on arXiv (see PDF p.1); University of Milan (host of reference implementation gogogo.di.unimi.it).
- **Venue/conference**: arXiv preprint 2026-11-04 (cs.HC); open-source playable implementation.
- **Abstract**: Real-time Go variant, simultaneous + asynchronous stone placement, anti-spam min-delay by spatial distance; preserves most Go rules + strategic flavor; shifts slow strategy→fast reflex; balance immediate vs reasoned plays; open-source online reference implementation; **game design** + game AI context; note no RL agent here, but a computer-played variant.
- **Key innovations**: Real-time **Go variant**; **automated game design**; open-source implementation.
- **Links**: [arXiv](https://arxiv.org/abs/2611.06786) · [PDF](https://arxiv.org/pdf/2611.06786v1) · [Play](http://gogogo.di.unimi.it)

### Go under Chinese Rules with a Succinct Game History is Complete for Exponential Space (2611.18201v1)
- **Title**: Go under Chinese Rules with a Succinct Game History is Complete for Exponential Space
- **Authors**: Markus Bläser; Felix Czerner
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-13 (cs.GT); **preliminary version at ACM-SIAM Symposium on Discrete Algorithms (SODA 2027)**.
- **Abstract**: Go under Chinese rules + super-ko no-repetition; introduces succinct game history (Boolean circuit judge); proves **EXPSPACE-complete** for first-player win; hardness from legally reachable position; resolves open question; **Go**; note complexity theory, not RL.
- **Key innovations**: **EXPSPACE-completeness of Go (Chinese rules)**; succinct history; reachable-position hardness; **SODA 2027**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.18201) · [PDF](https://arxiv.org/pdf/2611.18201v1)

**Notes on Topic 1 coverage.** Found no *new* (not-already-in-wiki) papers in this 31-day window for: classic **Dota 2 / OpenAI Five-style**, **StarCraft II / AlphaStar** (SMAC used by MASTARS above), **NetHack / MiniHack**, **Minecraft** RL-as-gameplay (Minecraft appears in PCG/quantum/world-model contexts + `2611.32765 EviCraft`, already covered), **poker / imperfect-information RL** (poker appears in `2611.21710 Learning In-Context Adaptivity...`, already covered), explicit **population-based training (PBT)** (`2611.29014 Population-Based Post-Training for LLMs`, already covered; PBT-style `PopGen`, `ConventionPlay`, `Population-Based...` in `conference-digest`), or **open-ended learning** (`2611.24302 OpenKAGE`, already covered). Honest gap, not fabrication. Classic-env coverage this window: **Atari** (Ordered Policy Optimization; AtariBench; Learning-to-Undo `2611.23081`, already covered; JAXtari `2610.23650`, conference-digest), **chess**, **Go**, **Connect Four**, **billiards**, **tic-tac-toe/Nim**, **Craftax**, **SMAC/SMAC-v2**, **MPE**, **GameWorld**, **GLEE**.

---

## 2) Game AI Bot — LLM/VLM Game Agents, NPC Intelligence, Bot Frameworks, Autonomous Gameplay

### Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds (2611.35460v1)
- **Title**: Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds
- **Authors**: Jing Wang; Modi Jin; Shichao Chen
- **Affiliation**: Nankai University; Institute of Automation, Chinese Academy of Sciences
- **Venue/conference**: arXiv preprint 2026-11-26 (cs.CV).
- **Abstract**: Long-horizon narrative reasoning games need clue integration, memory retrieval, evidence acquisition, action; reasoning+execution interdependent; Game408 dataset: **54 games, 408 checkpoints, 24K+ human reasoning/action records**; GameHunter agent: SFT → stage-wise decoupling (action bootstrapping) → local distillation on autonomous trajectories; outperforms general models + existing game agents on task completion + action accuracy; **long-horizon narrative game agent**.
- **Key innovations**: New **narrative-game benchmark** + agent; stage-wise decoupling; local distillation; long-horizon reasoning↔execution.
- **Links**: [arXiv](https://arxiv.org/abs/2611.35460) · [PDF](https://arxiv.org/pdf/2611.35460v1)

### AutoRPG: Harnessing Systematic AI for Non-Intrusive Low-Latency Mobile RPG Combat (2611.29673v1)
- **Title**: AutoRPG: Harnessing Systematic AI for Non-Intrusive Low-Latency Mobile RPG Combat
- **Authors**: Haibo Lin; Zhong Li; Chunbo Qin; Shu Zhang; Tian Zhang; Xuandong Li
- **Affiliation**: Nanjing University; **Huawei Technologies Co., Ltd.**
- **Venue/conference**: arXiv preprint 2026-11-22 (cs.SE).
- **Abstract**: Automated mobile-RPG combat for QA + human-like real-time control + low latency; uses player experience; two stages (high-level strategic planning + lightweight execution: target tracking, movement, dodge, abnormal-state); tested on **Genshin Impact, Wuthering Waves, Arknights: Endfield**; outperforms 4 baselines on quality + generalization + human-likeness; **shipped commercial games as test targets, research QA tool, not a studio-authored deployed NPC**; **real-time game AI**.
- **Key innovations**: Human-like low-latency combat agent; non-intrusive QA automation; strategic + lightweight execution; shipped-game targets; **industry-adjacent**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.29673) · [PDF](https://arxiv.org/pdf/2611.29673v1)

### CrowdDirector: Runtime Orchestration of Crowd Simulation through Natural-Language Directives (2611.08763v1)
- **Title**: CrowdDirector: Runtime Orchestration of Crowd Simulation through Natural-Language Directives
- **Authors**: Xiaohan Sun; Vuk Radovanovic; Merce Alvarez; Carol O'Sullivan; Yiorgos Chrysanthou; Panayiotis Charalambous
- **Affiliation**: Trinity College Dublin; CYENS – Centre of Excellence
- **Venue/conference**: arXiv preprint 2026-11-05 (cs.GR); **Unity** scene integration.
- **Abstract**: Natural-language control of virtual crowds at runtime; LLM invoked only on instruction change → structured instruction; scene validator checks entity/action existence (matches human better than LLM self-assessment); GNN per-tick action+target selection; Unity handles movement/animation; offline-trained with LLM guidance; better instruction-following than handwritten rules without repeated LLM calls; **game-industry crowd AI + NPC**; **LLM + GNN hybrid**; **real-time inference**.
- **Key innovations**: LLM-on-change + GNN-per-tick hybrid; scene validator; **Unity**; **NPC/crowd AI**; avoids per-tick LLM cost; **industry**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.08763) · [PDF](https://arxiv.org/pdf/2611.08763v1)

### Steering Emergent Behavior in Multi-Agent LLM Systems via Information Networks (2611.11714v2)
- **Title**: Steering Emergent Behavior in Multi-Agent LLM Systems via Information Networks
- **Authors**: Sepehr Ilami; Babak Heydari
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-09 (cs.MA); **author-flagged preliminary / not public release**.
- **Abstract**: Multi-agent LLM groups; manager designs information network (who observes whom) to raise welfare; 10 identical agents, repeated group-decision games (coordination, anti-coordination, social dilemmas, discovery); disclosure as contagion; value of info alignment-contingent (helps if aligned, harms under free-riding/congestion; public-goods best with no info); "barbell" modular worst wiring; against full transparency; **multi-agent LLM games**; note preliminary.
- **Key innovations**: Information-network design; observation contagion; alignment-dependent transparency; **multi-agent LLM**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.11714) · [PDF](https://arxiv.org/pdf/2611.11714v2)

### Beating the Pool, Not the Game (2611.10932v1) — see §1 (GLEE white-box equilibrium agent; language-based economic games; $0 inference).
### Persuasion from Within (2611.28660v1) — see §7 (model-based insider attacks in multi-agent LLM debate/consensus).
### Mitigating Agentic Deception via Evaluation-Side Partially Observable Games (2611.12835v1) — see §7.

**Notes on Topic 2 coverage.** No *new* paper in this window for a net-new general **LLM-game-agent framework** beyond those already in wiki (AutoPILOT/AFK-Bench `2611.28202`, PlayScriptBench `2611.27741`, PlaySmith `2611.35702` §1, Game408, AutoRPG, CrowdDirector); no *new* standalone **NPC** system beyond CrowdDirector + `2611.29372 Emotion-Aware...` + `2611.14431 MANA...` (already covered) + `LLM-based NPCs in Video Games` survey `2611.05427` (already covered). Game-agent eval progress this window is concentrated in §5.

---

## 3) Game Foundation Models — Generalist Game Models, Game-Playing FMs, Vision-Language(-Action)

### MaLiang: Painting Playable Game Worlds from Numbers (2611.35782v1)
- **Title**: MaLiang: Painting Playable Game Worlds from Numbers
- **Authors**: Zhiyang Deng; Shushan Xu; Yeying Jin
- **Affiliation**: **Tencent**; National University of Singapore; Nanyang Technological University
- **Venue/conference**: arXiv preprint 2026-11-26 (cs.CV); project page + code.
- **Abstract**: Playable video generation conditions video model on proxy footage; MaLiang conditions a video diffusion transformer directly on a per-pixel integer map (scene/characters/body parts/attack effects); Native Numerical Conditioning (9.4M-param class-pooling encoder) removes proxy rendering + video autoencoder; map = Numerical Canvas editable by game rules; integer conditioning matches color-coded quality/layout with more precise control; distilled causal student streams **22 fps on single GPU**, next-step reflects edits, unseen procedural worlds; FVD 154 vs 391 vs 33B renderer; **PCG + streaming game worlds + industry (Tencent)**.
- **Key innovations**: **Native numerical conditioning**; numerical canvas; rule-editable worlds; causal streaming distillation; **PCG**; **Tencent**; **real-time inference**; **game foundation model**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.35782) · [PDF](https://arxiv.org/pdf/2611.35782v1) · [Project](https://yeyinglab.github.io/MaLiang/) · [Code](https://github.com/YeyingLab/MaLiang)

### Toward Social World Models: Emergent Stories and Playable Cinematic Worlds (2611.35062v1)
- **Title**: Toward Social World Models: Emergent Stories and Playable Cinematic Worlds
- **Authors**: Zoooo Team; Zeyu Zhang; Xianghao Kong; Songlin Yang; Longji Huang; Mingchen Li; Xuyi Yang; Hohin Kwan; Shiqin Hou; Yudi Xie; Siyu Huang; Xuhuan Shen; Eddy Chen; Lvmin Zhang; Anyi Rao
- **Affiliation**: Banana Lab; HKUST; Stanford University
- **Venue/conference**: arXiv preprint 2026-11-25 (cs.AI); project page.
- **Abstract**: Social world models sustaining persistent evolving virtual societies; autonomous characters accumulate experience, relationships, stories; Zoooo-WM: long-horizon social evolution + explicit state control + multi-agent interaction; emergent storytelling + cinematic quality + playability; games / interactive cinema / filmmaking; **social world model**; note vision paper.
- **Key innovations**: **Social world models**; persistent societies; emergent narrative; playable cinematic worlds; multi-agent.
- **Links**: [arXiv](https://arxiv.org/abs/2611.35062) · [PDF](https://arxiv.org/pdf/2611.35062v1) · [Project](https://research.zoooo.ai/Zoooo-WM)

### WorldRuler: Interactive World Modeling under Configurable Rules (2611.24869v2)
- **Title**: WorldRuler: Interactive World Modeling under Configurable Rules
- **Authors**: Mingliang Zhai; Chuanhao Li; Jiaming Tan; Zhen Li; Yuwei Wu; Yunde Jia; Zian Meng; Yuanyang Yin; Kaipeng Zhang
- **Affiliation**: Alaya Lab; Beijing Institute of Technology; The University of Tokyo; Shenzhen MSU-BIT University; Shanghai Innovation Institute
- **Venue/conference**: arXiv preprint 2026-11-18 (cs.AI); v2 corrects authors/affiliations; homepage; **GTA-V + Habitat** data pipeline (RuleVerse).
- **Abstract**: Generative world models must follow user-defined rules beyond real-world physics; WorldRuler executable 3D rule graph (rule definitions/dependencies/object states, save/restore); closed loop rule execution + video generation + perceptual feedback; dynamic object binding; object-attribute replacement + counterfactual training; RuleVerse dataset from **GTA-V + Habitat**; rule-state persistence + rule-to-visual realization; **rule-following interactive world model for games**.
- **Key innovations**: **Rule-following world model**; executable rule graph; counterfactual reconstruction; RuleVerse dataset; **GTA-V/Habitat**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.24869) · [PDF](https://arxiv.org/pdf/2611.24869v2) · [Project](https://alaya-lab.github.io/WorldRuler/)

### WM^MLLM: Turning MLLMs into World Models (2611.24193v1)
- **Title**: WM^MLLM: Turning MLLMs into World Models
- **Authors**: Baiang Li; Enze Xie; Jincheng Yu; Jin Wang; Haozhe Liu; Yitong Li; Juanxi Tian; Felix Heide
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-18 (cs.CV); project page.
- **Abstract**: Interactive world model on MLLMs; world state kept outside generator (panorama + revision history); MLLMs write operations on state, pick local edit region, verify candidates; exact revisit reproducibility; local edits leave outside-region pixels unchanged; MBench-A/CompBench/WBench metrics; **persistent editable world model**; note not game-specific but relevant to game worlds.
- **Key innovations**: **MLLM-native world model**; external persistent state; exact revisit; verified local edits; **world model**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.24193) · [PDF](https://arxiv.org/pdf/2611.24193v1) · [Project](https://ztmotalee.github.io/wmmllm/)

### LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction (2611.36088v1)
- **Title**: LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction
- **Authors**: Jiaming Wang; Yufei Chen; Jiangtao Wu; Zhiqi Bai; Ziming Pan; Yanghai Wang; Fangqi Zhu; Chengting Yu; Liangyu Yuan; Qinghe Wang; Jiaxin Xie; Wenbo Su; Zhaoxiang Zhang; Jiaheng Liu
- **Affiliation**: Not stated on arXiv in machine-readable form (see PDF p.1); affiliation markup unparsed.
- **Venue/conference**: arXiv preprint 2026-11-26 (cs.CV).
- **Abstract**: Long-horizon interactive world-model benchmark; 300 tasks, 60–180 s rollouts; sustained control + revisit memory; combined inputs/repeated control changes/six trajectory families with delayed+repeated revisits; visual+motion + checklists (visual quality, temporal consistency, revisit retention, physical/causal validity, camera response); 12 interactive world models; coherent scene evolution common weakness; **Game Benchmark + world model**.
- **Key innovations**: Long-horizon **world-model benchmark**; revisit retention; causal validity; reproducible.
- **Links**: [arXiv](https://arxiv.org/abs/2611.36088) · [PDF](https://arxiv.org/pdf/2611.36088v1)

### Conflict-Aware Multi-Teacher On-Policy Distillation... (2611.21094v1) — see §1 (cross-game VLM foundation model post-training).
### PlaySmith (2611.35702v1) — see §1 (self-constructed code world model VLM agent).
### Game408 / GameHunter (2611.35460v1) — see §2 (narrative-game foundation agent + benchmark).

**Notes on Topic 3 coverage.** No *new* generalist **Gamer**-class release in this window beyond those already covered (`2611.18397 Gamer`, `2611.23140 GameRealm`, `2611.26807 NitroGen`, `2611.11136`, `MARL-GPT`, etc.). "Game Foundation Models" here = generalist game agents + **game/world foundation models**; this window's new contributions are in **world-model** form (MaLiang, Zoooo-WM, WorldRuler, WM^MLLM, LongWM-Bench) + **cross-game distillation** (CAMOPD) + **code world models** (PlaySmith). Note: several "world model" papers are not game-specific (driving/robotics/video); only those clearly touching games are listed.

---

## 4) Procedural Content Generation — RL for Levels, LLM for Content, Automated Game Design

### MaLiang: Painting Playable Game Worlds from Numbers (2611.35782v1) — see §3 (PCG streaming worlds; numerical canvas; unseen procedural worlds; Tencent).
### Toward Social World Models... (2611.35062v1) — see §3 (social worlds; emergent storytelling; playable worlds).
### WorldRuler (2611.24869v1) — see §3 (rule-defined worlds; counterfactual rule realization; RuleVerse).
### Go-Go-Go (2611.06786v1) — see §1 (real-time Go variant; automated game design).
### CrowdDirector (2611.08763v1) — see §2 (runtime crowd orchestration; natural-language; Unity; NPC).

**Notes on Topic 4 coverage (honest).** In this strict 31-day, not-already-in-wiki window, **no new standalone PCG paper** (PCGRL / LLM-level-gen / automated-game-design) surfaced beyond MaLiang + social-world models + rule-following worlds. **Strong PCG work was already covered in recent digests** and is *not* re-listed: `2611.22250 PCGRL for Complex Platformers...`, `2611.16175 Stack more levels... Mario`, `2611.29238 GameAnything`, `2611.17821 SceneAgent`, `2611.24073 3D GameDev Arena`, `2611.17681 OCTAVE`, `2611.33457 Playfulness as Feedback...`, `2611.33101 GREMLIN`, `2608.17947 Procedural Content Metageneration... (IEEE CoG 2026)`, `2610.33139 Minecraft seed search`, `2610.19213 PREFER`, `Craftax goal compilers 2611.19537`, etc. Recent proceedings hits for PCG (not re-listed, verify venue): `2608.17947 Procedural Content Metageneration... IEEE CoG 2026`, `AutoUE 2603.07106`, `Mortar 2601.00105 automatic game design`. Recommend next-window keyword sweep `procedural content generation AND (reinforcement learning OR LLM)`. 

---

## 5) Game Benchmarks — New Game-Based Evaluation Suites & Agent Benchmarks

### AtariBench (2611.08755v1) — see §1 (**NeurIPS 2026**; 20 Atari 2600; VLM spatiotemporal reasoning; Google DeepMind).
### LongWM-Bench (2611.36088v1) — see §3 (300-task long-horizon interactive world-model benchmark; 12 models).
### Game408 (2611.35460v1) — see §2 (54 games / 408 checkpoints / 24K records; long-horizon narrative).
### MaLiang / LongWM-Bench / RuleVerse — see §3/§4 (world-model + PCG datasets).
### Beating the Pool / GLEE (2611.10932v1) — see §1/§2 (GLEE competition benchmark; 117k games; language-based economic games).

**Previously covered (not re-listed).** New-in-window check against wiki shows no additional *new* game-benchmark suites here beyond those above; recent ones already in wiki: `AutoPILOT/AFK-Bench 2611.28202`, `PlayScriptBench 2611.27741`, `AstronautBench 2611.26910`, `PlayCraft`, `MANGO Arena 2611.23613`, `MARL-BattleGrounds 2610.14883`, `3D GameDev Arena 2611.24073`, `MANGO`, `Chess-World-Model 2605.30100`, `MINDGAMES 2605.29512`, `UnityBench-Mini3D 2610.35980`, `GTAGym 2611.13028`, `Schedule-Rank-Profile 2611.28368`, `WorldAuditBench 2611.25543`, `S1Arena-MM 2611.29773`, `GameDojo 2611.30771`, `Coding4Games 2611.31974`, `AtariBench`, `LongWM-Bench`, `Game408`, `CausalGame`, `PlayScriptBench`, etc.

---

## 6) Industry Game AI — Studios, Deployment, Real-Time Inference

- **Tencent** — **MaLiang** (`2611.35782`, §3/§4): Tencent + NUS + NTU; streaming playable worlds at **22 fps single GPU**; integer-conditioned video diffusion; industry + PCG. (Tencent also affiliated in `CAMOPD` chain? no.)
- **Unity** — **CrowdDirector** (`2611.08763`, §2): Unity scene integration; natural-language runtime crowd orchestration; **GNN + LLM hybrid**; real-time; Trinity College Dublin + CYENS. (Unity-affiliated industry; not a Unity-authored paper.)
- **Huawei + Nanjing University** — **AutoRPG** (`2611.29673`, §2): low-latency human-like automated combat for QA on **Genshin Impact (miHoYo/HoYoverse), Wuthering Waves (Kuro Games), Arknights: Endfield (Hypergryph)**; research QA tool, **not shipped in-game NPC**. 
- **Google DeepMind** — **AtariBench** (`2611.08755`, §1/§5; DeepMind coauthors + NeurIPS 2026); **Doina Precup / Mila + DeepMind** continual RL `2611.07327`; **Google DeepMind** coauthor on visual-diffusion NBM `2611.30879`. **Not** a studio-authored game-deployment paper; research contributions.
- **Shipped-game targets (not studio-authored)**: AutoRPG→Genshin Impact/Wuthering Waves/Arknights:Endfield; WorldRuler→**GTA-V (Rockstar) + Habitat** training data; Craftax/Minecraft/SMAC/GameWorld/GLEE environments.
- **Game-theory/alignment industry**, **Li Auto** coauthor on `2611.12835` (not game AI). 
- **Honest finding**: no paper from a **named game studio** (EA, Ubisoft, Riot, Blizzard/Activision, Valve, Nintendo, Sony/PlayStation, Epic, miHoYo/HoYoverse, NetEase Games, Tencent Games proper, Krafton, Cygames, Capcom, Square Enix, Konami, Sega, Bandai Namco, Roblox, Xbox) authoring shipped in-game AI deployment in this window; "Industry Game AI" outputs are **industry-adjacent research** (Tencent/Unity/Huawei/DeepMind affiliations + shipped games as targets). Consistent with prior `game-rl-daily` findings.

**Notes on Topic 6.** Real-time inference emphasis this window: PlaySmith 4.526→0.293 s/step + 0 tokens; CrowdDirector LLM-on-change + GNN-per-tick; AutoRPG low-latency human-like combat; MaLiang 22 fps streaming; Beating-the-Pool $0 inference; `2611.29673`, `2611.35702`, `2611.35782`, `2611.08763`, `2611.10932`. 

---

## 7) Related Techniques — Self-Play, Imitation/Inverse RL, Hierarchical, Curiosity, World Models, Model-Based/Offline RL, Reward Shaping, Transfer

### Self-Play
- **Toward LLM Self-Play Under Data Scarcity** (`2611.08908`, §1): LLM self-play blue-sky; data-centric + generalizable + trustworthy. 
- **Imitation Bootstrapped MARL** (`2611.18543`, §1): R2BC + RL proposal selection (self-play-ish). 
- **Perturb, Repair, Verify: Self-Play Vision-Language Verifiers for Compositional Understanding** (`2611.05158v1`, NEW): PROVE self-play loop (Mutator→Verifier→Repairer→re-verify; typed perturbations; structured rewards; shared-backbone); **University of Southern California; VisLab, University of Amsterdam**; arXiv 2026-11-03 (cs.CV); improves compositional verification; note **not a game environment**. [arXiv](https://arxiv.org/abs/2611.05158) · [PDF](https://arxiv.org/pdf/2611.05158v1)
- **CAMOPD** (`2611.21094`, §1/§3): multi-teacher on-policy distillation; self-improvement-ish. 
- **PlaySmith** (`2611.35702`, §1): self-constructed code world model. 
- **Maia-2** output-layer recovery (`2611.03439`, §1). 
- **Craftax program policies** `2611.19537`, `2611.24302 OpenKAGE` (already covered).
- Honest: no *new* classic two-player self-play-RL (AlphaZero-style PBT) paper in window beyond MASTARS/IBMARL + LLM self-play + CAMOPD; PBT/open-ended already covered.

### Imitation Learning in Games
- **Temporal Conditioning for Human Behavioral Cloning in Chess** (`2611.33106`, §1): human-like BC + temporal tokens. 
- **Imitation Bootstrapped MARL** (`2611.18543`, §1): R2BC + imitation+RL; **imitation**. 
- **MASTARS** (`2611.17793`, §1): augment offline demos; SMAC. 
- **AutoRPG** (`2611.29673`, §2): human-likeness; player-experience. 
- **Playing Dumb / Maia-2** (`2611.03439`, §1). 
- **Game408** (`2611.35460`, §2): SFT on human reasoning+action. 
- Robotic-chess `2611.12676`, videos→behavior-cloning `2512.21586`, `2611.25197 From Self-Play...DAgger`, already covered.
- Honest: no *new* dedicated **inverse-RL-from-gameplay** or **curiosity-driven-exploration** paper in window.

### Inverse RL / Reward Shaping / Hierarchical / Offline / Model-Based / Curiosity / Transfer
- **Ordered Policy Optimization** (`2611.08936`, §1): trust-region/clipping shaping; **Atari**. 
- **Enforcing Axioms for AI Alignment under Loss-Based Rules** (`2611.13369v1`, NEW): ICLR-2026-published; reward-model **Pareto optimality** under pairwise-comparison loss; principles-as-voters + linear social choice; PO can fail for polynomial + 1-hidden-layer ReLU reward models; recovers PO for linear under idealized uniform comparisons; dataset-design; **Alexandros Hollender; Sonja Kraiczy**; affiliation not stated; note **not a game environment** (RLHF alignment + game-theoretic social choice). [arXiv](https://arxiv.org/abs/2611.13369) · [PDF](https://arxiv.org/pdf/2611.13369v1)
- **Strategically Robust Multi-Agent Control** (`2611.16388`, §1): robust + game-theoretic; dynamic games. 
- **Permanent/Transient Continual RL** (`2611.07327`, §1): **continual RL**; Craftax. 
- **Conflict-Aware Multi-Teacher On-Policy Distillation** (`2611.21094`, §1/§3): **cross-game transfer**; distillation. 
- **PlaySmith** (`2611.35702`, §1): **model-based RL**; **world model**. 
- **Learning the Next Best Move with Visual Diffusion Models** (`2611.30879`, §1): **model-based**; implicit lookahead; no search. 
- **MaLiang** (`2611.35782`, §3): **world model**; rule-driven. 
- **WorldRuler / WM^MLLM / Zoooo-WM / LongWM-Bench** (§3): **world models for games**. 
- **MASTARS** (`2611.17793`, §1): **offline RL**; augmentation. 
- **Hierarchical RL**: no *new* hierarchical-RL-in-games paper in window (HRL appears in `2611.30695 Hierarchical Multi-Timescale...AI-RAN`, already covered / not games); Game408 uses stage-wise decoupling (not classic HRL). 
- **Curiosity / intrinsic motivation**: no *new* curiosity-for-games paper in window; `2611.13113 Building World Models from Intrinsic Motivation`, `2611.33193...`, already covered. Honest gap. 
- **Persuasion from Within** (`2611.28660`, NEW, §7 sub-note below) & **Mitigating Agentic Deception** (`2611.12835`, NEW) — RL + world model + game-theoretic **attack/defense**. 

### Mitigating Agentic Deception via Evaluation-Side Partially Observable Games (2611.12835v1)
- **Title**: Mitigating Agentic Deception via Evaluation-Side Partially Observable Games
- **Authors**: Hanxiao Li; Shutong Liu; Yongjia Ma; Jiaming Ji; Juntao Dai; Shuning Zhang; Kejian Shi; Kai Chen; Pu Feng; Yuqing Ma; Qi Dou; Yaodong Yang; Xianglong Liu; Simin Li
- **Affiliation**: SKLSDE Lab, Beihang University; Zhongguancun Laboratory; **Li Auto Inc.**; Peking University & BigAI; Tsinghua University; The Chinese University of Hong Kong; Hefei Comprehensive National Science Center
- **Venue/conference**: arXiv preprint 2026-11-09 (cs.LG); code + project site.
- **Abstract**: LLM agents can be deceptive (cheat for reward, appear helpful); attribute to evaluation-side partial observability; formulate deception mitigation as **Evaluation-Side Partially Observable Extensive-Form Game (e-PoG)** max-min (agent vs monitor + fixed verifier); **Subgame-Perfect Oversight Equilibrium (SPOE)**; existence; faithful under perfect verifier; two-timescale policy gradient + NLI verification + deterministic checks; Gemma3-4B-IT + Qwen3-4B/8B on Agentic Role-Playing/SearchQA/WebShop; +26.0% deception mitigation + up to +39.8% task success; weak-to-strong; **partially observable games + MARL-style oversight**; note applied to LLM-agent eval, not a video game.
- **Key innovations**: **e-PoG**; SPOE; monitor+verifier game; **agentic deception** mitigation; **partially observable games**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.12835) · [PDF](https://arxiv.org/pdf/2611.12835v1) · [Code](https://github.com/Toyoid/deceptive-agent) · [Project](https://shutongliu-dev.github.io/epog-agentic-deception/)

### Persuasion from Within: Model-Based Insider Attacks in Multi-Agent LLM Debate and Consensus (2611.28660v1)
- **Title**: Persuasion from Within: Model-Based Insider Attacks in Multi-Agent LLM Debate and Consensus
- **Authors**: Bangyan Ju; Xiaolin Sun; Yibin Hu; Zizhan Zheng
- **Affiliation**: Not stated on arXiv (see PDF p.1)
- **Venue/conference**: arXiv preprint 2026-11-21 (cs.AI).
- **Abstract**: Multi-agent LLM collective decision-making ("consensus games"); malicious insider; sequential decision-making; **model-based insider attack**: learn world model of benign agents from offline trajectories → train persuasion policy + plan messages; numerical-consensus + multi-agent-debate case studies; most effective + stealthiest; transfers; robust to Byzantine defenses; **defense: adversarial training on attack data** removes attack; **world model + RL + planning**; **multi-agent LLM games**; note applied to LLM systems, not a video game.
- **Key innovations**: **Model-based attack**; world-model learning; persuasion policy; planning; adversarial hardening; **multi-agent LLM**.
- **Links**: [arXiv](https://arxiv.org/abs/2611.28660) · [PDF](https://arxiv.org/pdf/2611.28660v1)

---

## Method & Honesty Notes

- **Discovery**: arXiv Export API (`export.arxiv.org/api/query`), `sortBy=submittedDate`, `sortOrder=descending`, `max_results=50`, retried on transient errors; ~45 queries across 7 topics + related; window `submittedDate:[202610300000 TO 202611302359]`. 
- **Strict-24h honesty**: 0 new submissions in strict last-24h `2026-11-29→2026-11-30` (corroborated by sibling `wiki/synthesis/2026-11-30/arxiv-daily.md`, `arxiv-paper-check.md`, `conference-digest.md`, `tech-report-digest.md`); used 31-day window. 
- **Dedup**: base arXiv ID vs whole-wiki baseline (`wiki/synthesis/**`, `game-rl-daily` + siblings; `grep -oE '[0-9]{4}\.[0-9]{4,5}'`). Papers already in earlier `game-rl-daily` digests (e.g. `Gamer`, `GameRealm`, `NitroGen`, `AutoPILOT`, `PlayScriptBench`, `AstronautBench`, `PlayCraft`, `PCGRL`, `GREMLIN`, `OpenKAGE`, `Population-Based...`, `Kant-Q`, `Coupling-Aware...`, `Epistemic Social Learning`, `Virtual Double Oracle`, `RIDGE`, `Balatro`, `MANGO`, `MARL-GPT`, `UnityBench-Mini3D`, `AtariBench`...) are referenced but not re-listed; cross-references marked "already covered". 
- **Venue**: `arXiv preprint` unless arXiv `comment`/`journal_ref` states acceptance (NeurIPS 2026, ICLR 2026, NeurIPS workshop, **IEEE CoG 2026**, **IEEE GEM 2026**, **SODA 2027**, AIIDE/EXAG, etc.); **not full-text verified**; `websearch` unavailable; proceedings-only not on arXiv not found. 
- **Affiliation**: arXiv Atom lacks affiliations; extracted best-effort from arXiv HTML page-1; `Not stated` where absent; emails/daggers stripped; verify PDF p.1. Industry claims are **affiliation-based**, not proof of shipped deployment. 
- **Abstract**: verbatim arXiv `summary` reproduced (lightly cleaned whitespace) — not paraphrased for accuracy. **Key innovations** are my summary. **Metrics/claims author-reported**, not independently reproduced. 
- **Categories**: noise filtered (non-game uses of "game"/"world model"; pure game-theory applications in finance/traffic/quantum/etc. excluded; noted where relevant). 
- **Language**: papers are English; wiki content English; structural identifiers English. 
- **Not previously in wiki**: `raw/` untouched; this is a synthesis page; no new source pages. 

*Sources note: discovery via arXiv Export API; no `raw/` ingest; `sources: []`.*

---

## Changelog

- `wiki/synthesis/2026-11-30/game-rl-daily.md` created. Updated `wiki/index.md` + appended `wiki/log.md`.
