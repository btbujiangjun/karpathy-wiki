---
title: "Game RL & Game AI Bot — Daily Digest (2027-01-02)"
type: synthesis
created: 2027-01-02
updated: 2027-01-02
sources: [arxiv-api:export.arxiv.org:2027-01-02, arxiv-pdf-frontmatter:2027-01-02]
tags: [game-rl, game-ai, reinforcement-learning, multi-agent-rl, self-play, foundation-models, world-models, pcg, benchmarks, npc, llm-agents, imitation-learning, model-based-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2027-01-02)

> **Scope:** arXiv Export API sweep (2027-01-02) over targeted queries for game RL, LLM game agents/NPCs, game benchmarks, world models for games, PCG, self-play/imitation/model-based RL. Queries included `game reinforcement learning`, `"LLM agent" game`, `"game agent" benchmark`, `"world model" game`, `"procedural content generation" game`, and `"game AI" "large language model"` (129 unique IDs before relevance filtering; 108 game-relevant candidates screened).
>
> **Tooling/coverage note:** `websearch` was unavailable in this run (cancelled), so this digest is **arXiv-first** and does not claim complete proceedings coverage (NeurIPS/ICLR/CoG/AAAI/IEEE proceedings were not separately crawled). Selected papers were verified against arXiv PDF front matter. No `raw/` sources were added. Temporary PDFs/cache were stored only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/game-rl-2027-01-02/` and deleted after use.
>
> **Freshness / visibility:** newest visible game-relevant arXiv entries in the sampled window were **2026-12-31** (AlphaBelief multiplayer poker; Go-MLLM-Bench listed as Dec 31 API entry / ICLR 2027 preprint), **2026-12-30** (AI-Esport Bench / Return to the Rules), then Dec 28–29 items (LoL-GPT, Go-MLLM-Bench page date context, MAS-World↺/Two Birds One Token↺ cross-listed in prior digest). No 2027-01-01/02 game-specific submissions were visible in these queries (possible indexing lag; not proof of absence).
>
> **Dedupe:** checked against existing wiki synthesis pages (including [[synthesis/2027-01-01/game-rl-daily|2027-01-01 game-rl-daily]] and [[synthesis/2026-12-31/game-rl-daily|2026-12-31 game-rl-daily]]). Already-covered items are marked **↺ cross-listed** and not treated as new discoveries. Metrics/claims are **author-reported**.

## At a Glance

| # | Paper | Date (arXiv) | Area | Why it matters |
|---|---|---:|---|---|
| 1 | AlphaBelief | 2026-12-31 | Game RL / imperfect-info self-play | Single self-play model beats top-100 pros in multiplayer poker across varying stacks/rules |
| 2 | Return to the Rules (AI-Esport Bench) | 2026-12-30 | Game AI bot / program-space agent | LLM coding agent evolves white-box rule policies; frozen code plays 7 games with zero LLM calls |
| 3 | Go-MLLM-Bench | 2026-12-31* | Game benchmark / VLM reasoning | Separates Go perception, move decision, and state-update skills in 19x19 Go |
| 4 | LoL-GPT | 2026-12-28 | Game AI analysis / MLLM | Knowledge-grounded LoL teamfight detection/tactical analysis with spatial formation cues |
| 5 | Neuro-Symbolic LLM Agents for Social Deduction Games | 2026-12-22 | LLM game agent / belief tracking | POMDP/planning over LLM-likelihood belief updates for deception games (AAMAS 2027) |
| 6 | Board Game Digitization (BG-100/BG-DIVER) | 2026-12-21 | LLM coding agents / game rules | Benchmarks faithful implementation of 100 board-game rule systems via deterministic replay |
| 7 | THIRD-ARC | 2026-12-18 | Game agent evaluation / perception audit | Diagnoses ARC-AGI-3 perceptual/reporting bottlenecks and tests intervention impact |
| 8 | RSIGames-PlayBench | 2026-12-10 | Real-time game agent benchmark | Versioned Learner-as-Coach protocol; frozen retests improve Mario harmonic score (+39.8%) |
| 9 | Cloning Atari Worlds (CLAWS) | 2026-12-08 | World model for games / model-based RL infra | Learns exact Atari simulators in weights; 93.4% episodes reproduced exactly end-to-end |
| 10 | DECODE | 2026-12-11 | World model / long-horizon video-game sim | Self-distillation that decouples unpredictable content from drift for long AR video rollouts |

\* API/paper date context: arXiv listing shows 2026-12-31; PDF front matter labels ICLR 2027 conference paper.

---

## 1) Game RL (self-play, imperfect information, control)

### 1. Superhuman AI for real-world multiplayer poker
- **Title (EN):** Superhuman AI for real-world multiplayer poker
- **Authors:** Boning Li; Longbo Huang
- **Affiliation:** Institute for Interdisciplinary Information Sciences, Tsinghua University (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-31)
- **arXiv / PDF:** https://arxiv.org/abs/2612.50198 | https://arxiv.org/pdf/2612.50198v1
- **Abstract (condensed):** Poker is a benchmark for imperfect-information multi-agent games. Prior superhuman multiplayer systems were constrained to fixed stacks/rules, while real tables vary. AlphaBelief trains one model solely by self-play (no human game data) and performs real-time search at decision time. Over 12,000 hands across three rule variants with stacks redrawn every hand, two top-100 professionals each faced five AlphaBelief copies and together lost an estimated 97±38 milli-big-blinds per hand (author-reported).
- **Key innovations:**
  - Single self-play-trained model generalized across varying stack sizes and rule variants.
  - Real-time decision computation at table (search + learned model) rather than fixed-setting specialist.
  - Real-world-style evaluation protocol: multiplayer, redrawn stacks, multiple rule variants, top professionals.
- **Relevance:** Strong evidence point for practical game-RL self-play in imperfect-information multiplayer settings.

### 2. Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench
- **Title (EN):** Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench
- **Authors:** Chuyu Ma, Shangzhe Ning, Weiyu Ma, Zikang Li, Xinyu Cui, Jian Zhao (†equal contribution; *corresponding)
- **Affiliation:** Beijing Zhongguancun Academy; Tianjin University; University of Science and Technology of China; Beijing University of Posts and Telecommunications; Institute of Automation, Chinese Academy of Sciences; Zhongguancun Institute of Artificial Intelligence (per PDF front matter)
- **Venue/conference:** ZGCA AI Game Technical Report / arXiv preprint (2026-12-30)
- **arXiv / PDF:** https://arxiv.org/abs/2612.49047 | https://arxiv.org/pdf/2612.49047v1
- **Abstract (condensed):** Contrasts opaque deep-RL game players with inspectable but manually bounded rule systems. Proposes "Return to the Rules": a coding agent uses pretrained priors to write/test/evolve a standalone rule policy through local practice and log inspection, then freezes code for real-time play with zero LLM calls. AI-Esport Bench evaluates submitted policies via direct relative competition across 7 games in 4 genres and 124,568 matches. GPT-6.3 Astra ranks first in all 7 games entered (author-reported), including wins against baseline systems during development.
- **Key innovations:**
  - Program-space offline optimization: LLM as policy programmer/evolver, not online controller.
  - White-box, auditable, zero-runtime-LLM decision policies.
  - Relative-competition benchmark (124,568 matches) to avoid static-benchmark ceiling saturation.
- **Relevance:** A deployment-friendly "game bot" pattern: expensive agentic coding at build time, cheap deterministic runtime play.

---

## 2) LLM / MLLM Game Agents, NPCs, and Social Play

### 3. Go-MLLM-Bench: Perception, Decisions, and State Updates in 19x19 Go
- **Title (EN):** Go-MLLM-Bench: Perception, Decisions, and State Updates in 19x19 Go
- **Authors:** Jiaqing Xie; Ziheng Chi; Shifan Zhao
- **Affiliation:** Fudan University; ETH Zurich; Tongji University (per PDF front matter)
- **Venue/conference:** ICLR 2027 conference paper (per PDF) / arXiv 2026-12-31
- **arXiv / PDF:** https://arxiv.org/abs/2612.44651 | https://arxiv.org/pdf/2612.44651v1
- **Abstract (condensed):** Argues that visual perception, action selection, and state update are distinct skills conflated by one success metric. Builds a Go benchmark pairing images, exact board matrices, and move histories for 300 positions from distinct 19x19 games; evaluates board reading/move prediction and separate state-update games. Fine-tuned models can read 65/66 tracking images exactly but make no exact updates in 60 attempts; handing update to a rule engine from the model's own reading recovers every state (author-reported).
- **Key innovations:**
  - Decomposed evaluation for perception vs. decision vs. state transition in a deterministic game.
  - Evidence that accurate board reading does not imply executable state updating.
  - Hybrid diagnosis: model reads, symbolic engine updates.
- **Relevance:** Useful for LLM/VLM game-agent debugging; highlights perception-state-action gap in board/game environments.

### 4. LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends
- **Title (EN):** LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends
- **Authors:** Grigor Grigoryan; Cesar O. Diaz; Jordi Sanchez-Riera
- **Affiliation:** Institut de Robòtica i Informàtica Industrial (IRI), CSIC-UPC; Omashu S.L (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-28; IEEE-style manuscript format on PDF)
- **arXiv / PDF:** https://arxiv.org/abs/2612.45128 | https://arxiv.org/pdf/2612.45128v1
- **Abstract (condensed):** General MLLMs lack domain knowledge for complex LoL interactions. LoL-GPT injects structured League of Legends knowledge and trains incrementally: detect key in-game entities, then align teamfight semantics with curated textual annotations. It performs downstream teamfight detection and outcome analysis, and incorporates spatial positional information to identify formations/tactical patterns associated with successful engagements.
- **Key innovations:**
  - Domain-knowledge injection for esports video understanding.
  - Structured entity/teamfight grounding before tactical reasoning.
  - Spatial formation features for outcome/tactic analysis.
- **Relevance:** Industry-adjacent game AI for esports analytics; bridges perception and tactical decision support.

### 5. Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception
- **Title (EN):** Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception
- **Authors:** Chenyuan Zhang; Haochong Luo; Guang Hu; Hamid Rezatofighi; Buser Say; Mor Vered
- **Affiliation:** Monash University; The University of Melbourne (per PDF front matter)
- **Venue/conference:** AAMAS 2027 (per PDF) / arXiv 2026-12-22
- **arXiv / PDF:** https://arxiv.org/abs/2612.36094 | https://arxiv.org/pdf/2612.36094v1
- **Abstract (condensed):** Social deduction games require decisions under uncertainty and deception. Existing LLM/neuro-symbolic agents track beliefs but select actions via prompting/heuristics/single-game policies rather than planning over beliefs. This work formulates games as POSGs and, from one controlled agent's perspective, reduces to a POMDP over hidden roles. An LLM provides action likelihoods for opponents; a symbolic tracker converts them into explicit posteriors; the same likelihood drives a planner for information-gathering/action selection.
- **Key innovations:**
  - Principled LLM+symbolic integration for both belief inference and planning.
  - Explicit posterior over hidden roles from LLM action likelihoods.
  - Belief-space planning for social deduction (not just dialogue/heuristics).
- **Relevance:** Strong LLM-game-agent design for deception/NPC/social strategy settings.

---

## 3) Benchmarks and Evaluation for Game Agents

### 6. Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization
- **Title (EN):** Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization
- **Authors:** Peisong Wang, Aochuan Chen, Fangwen Mu, Zhitao Wang, Zinan Zheng, Heng Chang, Jun Zhou, Long Wang, Jia Li (*equal contribution; †corresponding)
- **Affiliation:** HKUST (Guangzhou); WeChat Pay, Tencent; Tsinghua University (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-21)
- **arXiv / PDF:** https://arxiv.org/abs/2612.34655 | https://arxiv.org/pdf/2612.34655v1
- **Abstract (condensed):** Existing coding benchmarks under-test long-horizon, stateful rule interactions. The paper proposes board-game digitization with a non-visual interface to isolate executable rule logic and verify implementations via deterministic differential replay over rule-targeted histories. BG-100 requires coding agents to turn written rules of 100 board games into non-visual Python engines; BG-DIVER generates rule-directed tests.
- **Key innovations:**
  - Stateful software-engineering benchmark grounded in board-game rule systems.
  - Deterministic differential replay for long-horizon rule correctness.
  - Rule-directed test generation (BG-DIVER) to reach deep game states.
- **Relevance:** Useful for evaluating game-rule implementation agents and game-engine/tooling automation.

### 7. THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules
- **Title (EN):** THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules
- **Authors:** Jin Nakamura, Naoki Takahashi, Yoshihide Sawada, Fumiya Uchiyama, Shota Takashiro, Masanori Koyama, Kohei Hayashi
- **Affiliation:** Third Intelligence, Inc.; The University of Osaka; Hokkaido University; Aichi Sangyo University; SOKENDAI; The University of Tokyo (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-18)
- **arXiv / PDF:** https://arxiv.org/abs/2612.30616 | https://arxiv.org/pdf/2612.30616v1
- **Abstract (condensed):** Evaluates LLM-agent perception in ARC-AGI-3 interactive games with unknown rules/controls/goals. THIRD-ARC labels screen changes and uses an LLM judge to compare changes with agent action-selection reports, detecting omissions, inaccurate descriptions, and unsupported claims. Across four models, errors vary by model/change type. Resuming from identical states with/without a message describing selected unreported/misreported change improves reporting accuracy and increases aggregate level attainment for Qwen3.8-Max and Opus5 (author-reported).
- **Key innovations:**
  - Report-vs-screen-change audit for interactive-game perception.
  - Causal intervention test linking perception errors to downstream progress.
  - Targets unknown-rule game environments (ARC-AGI-3).
- **Relevance:** Diagnostic layer for generalist game agents where failures come from perception, not only planning.

### 8. RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries
- **Title (EN):** RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries
- **Authors:** Lin Wang, YiJun Jiang, JunYe Chen, Yan Mo, YeYu Su, Shuaiqi Cheng, Zhidian Yuan, ChiHeng Xu (*equal; †corresponding)
- **Affiliation:** Coolnext; Stevens Institute of Technology; Peking University; HKUST (Guangzhou); Tsinghua University (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-10)
- **arXiv / PDF:** https://arxiv.org/abs/2612.17023 | https://arxiv.org/pdf/2612.17023v1
- **Abstract (condensed):** Releases versioned real-time game-agent evaluation data and tests claims about self-learning. In a Learner-as-Coach protocol on three Super Mario Bros. stages, nine learner models play baseline, coach a shared executor by revising rules, then freeze rules for retest at same starts. The team recomputes 324 episode scores exactly, verifies historical/short-task archives, and matches SHA-256 commitments. Frozen retests beat baseline at 63/81 matched starts and mean harmonic score rises 9.88→13.81 (+39.8%), but learner-level confidence interval/sign-flip test show weaker statistical support ([0.68,7.12], p=0.0625; author-reported).
- **Key innovations:**
  - Versioned, auditable real-time game-agent evaluation artifacts.
  - Learner-as-Coach protocol separating coaching from frozen retest.
  - Evidence-boundary analysis (episode-level gains vs learner-level uncertainty).
- **Relevance:** Methodological benchmark for game-agent self-improvement claims.

---

## 4) World Models / Generative Simulators for Games

### 9. Cloning Atari Worlds: Learning Games in the Weights
- **Title (EN):** Cloning Atari Worlds: Learning Games in the Weights
- **Authors:** Zaishuo Xia; Shawheen Naderi; Weyl Lu; Yubei Chen
- **Affiliation:** University of California, Davis (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-08)
- **arXiv / PDF:** https://arxiv.org/abs/2612.13841 | https://arxiv.org/pdf/2612.13841v1
- **Abstract (condensed):** Studies whether a world model can clone Atari games faithfully enough to replace the original simulator. CLAWS learns neural game simulators from interaction data and evaluates on agents unseen during world-model training over 17,290 complete episodes across 26 Atari games (up to 20,000 frames). Reports 99.999% exact next-state prediction accuracy across 119M frames, with 93.4% of complete episodes reproduced without a single incorrect state. Agents trained entirely within CLAWS transfer to original games with matched performance (author-reported).
- **Key innovations:**
  - Discrete-state commitment at every step to prevent error accumulation.
  - Episode-level exact-clone evaluation at long horizons.
  - Simulator replacement test: policies trained in learned clone transfer to real Atari.
- **Relevance:** High-signal model-based RL/world-model result for classic game environments.

### 10. DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation
- **Title (EN):** DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation
- **Authors:** Xiaoxi Liang; Yishan Huang; Jiasheng Zhang; Renlong Chen
- **Affiliation:** Philo AI; University of Hong Kong (per PDF front matter)
- **Venue/conference:** arXiv preprint (2026-12-11)
- **arXiv / PDF:** https://arxiv.org/abs/2612.18615 | https://arxiv.org/pdf/2612.18615v1
- **Abstract (condensed):** Long autoregressive video generation drifts as errors accumulate, limiting world-model/game-engine/interactive use. Existing on-policy self-distillation methods can degrade under regression loss when unpredictable content co-occurs with drift. DECODE decouples unpredictable content from drift via Drift Grafting (add rollout-vs-real difference onto clean history) and training-side handling to preserve real content while exposing student drift.
- **Key innovations:**
  - Diagnoses drift-unpredictable-content entanglement in OPSD training.
  - Drift Grafting data construction to carry student drift without destroying real content.
  - Targets long-rollout stability for interactive/world-model video generation.
- **Relevance:** Infrastructure for playable world models/game simulation where long-horizon consistency matters.

---

## 5) Cross-listed / Nearby Signals (already in wiki or adjacent)

- **↺ TeamworkBench** (`2612.45869`, 2026-12-29) — Minecraft multi-agent collaboration benchmark; already covered in [[synthesis/2027-01-01/game-rl-daily|2027-01-01 game-rl-daily]].
- **↺ SABER** (`2612.44427`, 2026-12-28) — VLM-script + pixel-refiner 2D sprite animation PCG; already covered in 2027-01-01 digest.
- **↺ MAS-World** (`2612.46738`, 2026-12-29) and **↺ Two Birds, One Token** (`2612.46165`, 2026-12-29) — Minecraft multi-agent/world-model-policy papers; already covered.
- **Adjacent but not game-control papers in same sweep:** SkyCUA (`2612.48821`, computer-use agent latency), Cadence (`2612.46053`, recursive self-improvement harness), DuetHarness (`2612.30014`, agent harness co-optimization), SGBC (`2612.44833`, auto-bidding Stackelberg game) — useful agent/RL systems context, but not core game-play RL/bot papers.

## Gaps / Next Sweep

- No fresh visible 2027-01-01/02 game-specific arXiv entries in sampled queries (possible lag).
- No direct websearch/proceedings crawl this run; future pass should verify CoG/AAAI/NeurIPS workshop pages and major game-studio tech reports.
- Classic lanes with no clear new breakthrough in this sample: StarCraft II/Dota 2/NetHack/Go-chess self-play frontier systems, real-time FPS/RTS production bot deployments.
- NPC-specific lane was thin in arXiv keyword results; next pass should query `NPC dialogue game LLM` and recent GDC/industry posts once websearch is available.
