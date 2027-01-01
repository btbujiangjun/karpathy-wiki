---
title: "Game RL & Game AI Bot — Daily Digest (2027-01-01)"
type: synthesis
created: 2027-01-01
updated: 2027-01-01
sources: [arxiv-api:export.arxiv.org:2027-01-01, arxiv-pdf-frontmatter:2027-01-01]
tags: [game-rl, game-ai, reinforcement-learning, multi-agent-rl, self-play, foundation-models, world-models, pcg, benchmarks, npc, llm-agents, imitation-learning, model-based-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2027-01-01)

> **Scope:** arXiv Export API sweep (20 targeted queries, `submittedDate` desc, 25 results/query, 408 unique IDs after dedupe) covering: game RL (Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack), multi-agent RL/self-play/PBT/open-ended learning, LLM-powered game agents/NPC intelligence/autonomous gameplay, game foundation models (generalist/VLA/VLM gameplay), PCG via RL/LLM, game-agent benchmarks, world models for games, imitation/inverse RL/model-based RL/reward shaping/offline RL in games.
>
> **Tooling note:** `websearch` was unavailable in this run (cancelled). Evidence is arXiv-first (API metadata + selected PDF front-matter verification). No `raw/` sources were added. Temporary PDFs/cache were written only under `/var/folders/q9/tsl_tl5548x7j892sgt3qvlc0000gn/T/opencode/game-rl-2027-01-01/` and removed after use.
>
> **Freshness / visibility:** newest genuinely game-relevant items in the sampled API window are **2026-12-29** (TeamworkBench, MAS-World↺, Two Birds One Token↺), **2026-12-28** (SABER, Gamification Is All You Need), **2026-12-27** (GG Agents↺), then Dec 22–24 (Minecraft-CoT/Social Deduction/KissChess/FPDou/Self-Taught Policy Improvement↺). No 2026-12-30/31/2027-01-01 game-specific arXiv submissions were visible in these queries (possible indexing lag; not proof of absence).
>
> **Dedupe:** checked against existing wiki index/synthesis pages. Items already present are marked **↺ cross-listed** (not counted as new discovery). Metrics/claims are **author-reported** (abstract/PDF front matter), not independently reproduced.

## At a Glance

| # | Paper | Date | Area | Why it matters |
|---|---|---:|---|---|
| 1 | TeamworkBench | 2026-12-29 | Multi-agent benchmark / Minecraft | Paradigm-neutral 50-task construction benchmark showing paradigm rankings flip across tasks/models |
| 2 | SABER | 2026-12-28 | PCG / game asset generation | VLM-script + pixel-refiner pipeline for 2D sprite animation; fast, palette-consistent |
| 3 | Brawl Lab | 2026-12-19 | Game RL / imitation→RL / fighting game | Imitation copies Chosen (91% acc) but fails in play; PPO self-improvement reaches 290/300 vs hardest bots |
| 4 | NFL-World | 2026-12-07 | World model / sports game understanding | Multimodal video+tracking world model for play classification, retrieval, motion forecasting |
| 5 | 3AGameFactory-GameBench | 2026-12-01 | Game-dev benchmark / LLM agents | Full-cycle game-production benchmark (white-box build, assets, playtest/refine) |
| 6 | CounterStrike-25K | 2026-12-01 | Dataset / imitation & shared world model | ~25k player-view hours CS2; 1,250h synchronized 10-view gameplay for multi-agent learning |
| 7 | GameRecreationBench | 2026-11-30 | Game agent benchmark / coding agents | 100 games (48 3D): agents play then recreate executable Godot games; best 55.12/100 |
| 8 | Apprentice (ADEPT) | 2026-11-27 | Visual game agent / imitation+RL | Programmatic experts as demonstrators/judges for keyboard-mouse visual game agents |
| 9 | Coding Agents as Task Compilers (SCTC) | 2026-12-24 | Game/control agent systems | Compiles tasks into reusable specialists; Craftax specialist ~70× shorter episode runtime vs online agent |
| 10 | Social Deduction Games for LLM Social Skills | 2026-12-22 | LLM game training / social play | Auto-generates executable social-deduction environments; mixed-game GRPO improves transfer |
| 11 | GG Agents ↺ | 2026-12-27 | Real-time generalist game benchmark | 100 private real-time games for continual-learning generalist agents |
| 12 | GMAtari ↺ | 2026-12-17 | Game RL benchmark | Standardized Atari harness; single-stream reward/min evaluation |
| 13 | MAS-World ↺ | 2026-12-29 | Multi-agent benchmark / Minecraft | Long-horizon collaborative construction with BHR/VHR trace-linked metrics |
| 14 | Two Birds, One Token ↺ | 2026-12-29 | World model + policy / Minecraft | Shared discrete tokens for visual world modeling and low-latency action decoding |

---

## 1) Game RL (self-play, imitation→RL, control)

### 1. Brawl Lab: From Imitation to Reinforcement Learning
- **Title (EN):** Brawl Lab: From Imitation to Reinforcement Learning
- **Authors:** Sagar Chethan Kumar; Rohith Kanathur
- **Affiliation:** Department of Computer Science, Columbia University (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2612.31968 | https://arxiv.org/pdf/2612.31968v1
- **Abstract (condensed):** Studies how far imitation of a strong built-in Brawlhalla bot (Chosen) goes, then improves the same network with PPO. Imitation from 32,417 games reaches 91% button-prediction accuracy on unseen games but drops to 48% when Chosen changes buttons and wins only 2/300 games against the three hardest bots. PPO over 4,096 games wins 290/300 against those bots (96/100 vs Chosen); self-play fine-tuning wins 72/100 against its midpoint checkpoint but gives no clear gain vs built-in bots.
- **Key innovations:** Clean imitation-vs-RL ablation in a real fighting game; shows high offline action-prediction accuracy can be a poor proxy for policy competence; PPO + self-play progression analysis.
- **Evidence notes:** Results are author-reported in a single game domain; no claim of general fighting-game SOTA beyond Brawlhalla bots.

### 2. Apprentice: Teaching Visual Game Agents to Play with Programmatic Experts as Demonstrators and Step-Level Judges
- **Title (EN):** Apprentice: Teaching Visual Game Agents to Play with Programmatic Experts as Demonstrators and Step-Level Judges (PDF title: ADEPT: Expert-Guided Policy Learning...)
- **Authors:** Zhuotong Zhou, Qian Zeng, Zijun Liu, Wentao Liu, Biao Yuan, Siyu Song, Jingying Zhou, Youjia Li, Xiaokun Wang, Min Ji, Ji Wang (per PDF front matter)
- **Affiliation:** Fudan University; Zhejiang University; Shanghai Tianyou Software Co., Ltd.; Shanghai Institute of Innovation; Anhui University; East China Normal University; University of Melbourne; Chabiyue (Shanghai) Information Technology Co., Ltd.; Zhejiang Century Huatong Group Co., Ltd. (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2611.37849 | https://arxiv.org/pdf/2611.37849v2
- **Abstract (condensed):** Proposes a three-stage framework for visual keyboard-mouse game agents. Programmatic experts with internal game-state access synthesize verified trajectories and provide step-level rationales/goals; Action-Focused SFT reduces supervision dilution from verbose/repetitive steps; Expert-Guided On-Policy Learning uses truncated rollouts with criticality-adaptive imitation and expert-rewarded policy optimization.
- **Key innovations:** Uses privileged programmatic experts as both offline demonstrators and online dense judges; action-focused SFT for native control; step-level supervision for long-horizon visual game play.
- **Relevance:** Directly targets practical game-bot training where pixel-only deployment is needed but training-time state access exists.

### 3. Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists
- **Title (EN):** Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists
- **Authors:** Zijing Wu\*, Honghua Dong\*, Guo An, Yuhao Yan, Xiang Wang, Qi Tian (\*equal; †affiliation markers per PDF)
- **Affiliation:** (see PDF front matter; authors list includes Xiang Wang/Qi Tian affiliations in paper header)
- **Venue:** arXiv preprint (v2)
- **arXiv / PDF:** https://arxiv.org/abs/2612.40577 | https://arxiv.org/pdf/2612.40577v2
- **Abstract (condensed):** Instead of using a coding agent as an online controller, compiles tasks into reusable specialists with fixed runtime interfaces. SCTC organizes a specialist around task-state/memory module Z, visual encoder E, and control policy P. Across evaluated manipulation tasks and games, compiled frozen specialists are effective; in Craftax, an Astra-compiled specialist achieves similar mean reward to Astra playing directly with ~70× shorter episode runtime (author-reported).
- **Key innovations:** Task-compilation framing for agents; state-centric interface separating perception/memory/control; localized recompilation boundary.
- **Relevance:** Game-agent deployment pattern: pay coding-agent cost once at build time, run cheap specialist at play time.

---

## 2) Multi-Agent / LLM Game Agents & Social Play

### 4. TeamworkBench: A Paradigm-Agnostic Benchmark for Multi-Agent Collaboration in Minecraft
- **Title (EN):** TeamworkBench: A Paradigm-Agnostic Benchmark for Multi-Agent Collaboration in Minecraft
- **Authors:** Ziyan Jiang\*, Zhixiu Zhang\*, Ruiling Yu, Yunjun Gao, Yuren Mao (\*equal; †corresponding)
- **Affiliation:** School of Software Technology, Zhejiang University; College of Artificial Intelligence, Zhejiang University (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2612.45869 | https://arxiv.org/pdf/2612.45869v1
- **Abstract (condensed):** Introduces a paradigm-neutral benchmark/framework of 50 Minecraft construction tasks across 5 building families and 10 difficulty levels. Teams organize collaboration freely under common evaluation; construction quality is assessed separately from resource efficiency. Evaluating 10 paradigms across 3 LMs and 6 tasks, 36–44 of 45 paradigm pairs reverse rankings across tasks; same-model teams can achieve identical quality at nearly 3× inference-cost difference.
- **Key innovations:** Paradigm-agnostic multi-agent benchmark design; quality-vs-resource separation; cross-task ranking-instability evidence for collaboration paradigms.
- **Relevance:** Useful for Minecraft/game-agent coordination research; cautions against claiming one MAS paradigm dominates from narrow tasks.

### 5. Social Deduction Games for LLM Social Skills Improvement
- **Title (EN):** Social Deduction Games for LLM Social Skills Improvement
- **Authors:** Kaikai Li, Bingbing Xu, Nuoyan Lyu, Yu Zhao, Bin Xie, Rongxin Chen, JiaTang Luo, Huawei Shen
- **Affiliation:** University of Chinese Academy of Sciences; State Key Laboratory of AI Safety, Institute of Computing Technology, CAS (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2612.36107 | https://arxiv.org/pdf/2612.36107v1
- **Abstract (condensed):** Proposes a template-based framework that compiles natural-language game descriptions into executable social games. A weaker model is trained via GRPO with a stronger partner across mixed generated games. Mixed-environment training improves transfer on unseen persuasion/coordination/multi-agent benchmarks (ToMBench Persuasion Story Task, LLM-Coordination Overcooked, MAgIC) relative to less-consistent single-game training.
- **Key innovations:** Auto-synthesized executable social-game environments; mixed-game RL/post-training for social skills; transfer-focused evaluation.
- **Relevance:** Game-as-training-environment for LLM social/strategic behavior, including social deduction and coordination.

### 6. Cross-listed context (already in wiki)
- **MAS-World** (`2612.46738`, 2026-12-29, ↺) — long-horizon Minecraft collaborative construction benchmark; GPT-6.2 Sol reported at 10.78% BHR / 10.00% VHR (author-reported). https://arxiv.org/abs/2612.46738
- **Self-Taught Policy Improvement for Vision-Language Game Agents** (`2612.38204`, 2026-12-23, ↺) — reasoning-trace distillation for pixel game-playing VLMs. https://arxiv.org/abs/2612.38204
- **Minecraft-CoT** (`2612.36183`, 2026-12-22, ↺ in prior digests/index). https://arxiv.org/abs/2612.36183
- **Xatu** (`2612.20094`, 2026-12-12, ↺) — Pokémon VGC Bo3 low-compute clone+search+adaptation agent. https://arxiv.org/abs/2612.20094

---

## 3) Game Foundation / World Models

### 7. NFL-World: A Multimodal World Model for Understanding American Football Plays
- **Title (EN):** NFL-World: A Multimodal World Model for Understanding American Football Plays
- **Authors:** Haisen Kang\*, Chen Xu\*, Michael J. Lopez, Ronald Yurko, Chenyan Xiong (\*equal)
- **Affiliation:** Carnegie Mellon University; National Football League (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2612.10827 | https://arxiv.org/pdf/2612.10827v1
- **Abstract (condensed):** Learns compact predictive game-state representations from synchronized video and player tracking. Learns modality-specific temporal representations, compresses into latent tokens, and interleaves tokens in a causal transformer predicting successive modality representations. Reports best overall performance among evaluated methods on play classification, similar-play retrieval, and player-motion forecasting.
- **Key innovations:** Joint video+tracking predictive world/state model; token interleaving for multimodal game-state fusion; compression for efficient fusion.
- **Relevance:** Sports-game world-modeling/understanding; adjacent to game analytics and agent decision support (not a control policy).

### 8. Cross-listed context (already in wiki)
- **Two Birds, One Token** (`2612.46165`, 2026-12-29, ↺) — shared discrete tokens for Minecraft world modeling + policy. https://arxiv.org/abs/2612.46165
- **GG Agents** (`2612.43281`, 2026-12-27, ↺) — real-time generalist gaming benchmark across 100 private games. https://arxiv.org/abs/2612.43281
- **GMAtari** (`2612.29626`, 2026-12-17, ↺) — standardized Atari harness/evaluation. https://arxiv.org/abs/2612.29626

---

## 4) PCG / Game Assets / Automated Game Design

### 9. SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement
- **Title (EN):** SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement
- **Authors:** Jiashu Pu, Ling Cheng, Qian Shao
- **Affiliation:** Independent Researcher (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2612.44427 | https://arxiv.org/pdf/2612.44427v1
- **Abstract (condensed):** Animates an artist-approved initial 2D sprite frame from a text motion prompt. A VLM writes verified Python block-editing scripts for reusable macro structure; PixelPainter (200M-parameter CNN-Transformer-U-Net editor) refines non-rigid details with edit gate and discrete palette pointer. On an 11-game benchmark, reports +24.8 points average over strong baselines and 1.17s animation generation (8B VLM) on one RTX 3090 (author-reported).
- **Key innovations:** Macro-to-micro decomposition (programmatic structure + pixel refinement); palette/alpha-aware discrete refinement; data recipe from coding-agent-verified scripts + localized pixel-edit labels.
- **Relevance:** Practical PCG/asset-production tool for 2D games; complements gameplay RL by targeting art pipeline.

---

## 5) Game Benchmarks / Datasets / Evaluation

### 10. 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities
- **Title (EN):** 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities
- **Authors:** Yifan Yang\*, Bohan Zeng\*†, Kaixin Zhu\*, Tianqi Xiao\*, Yuanyi Yan\*, Jinhang Liu\*, Dongge Yu\*, Zhou Liu\*, Chengyu Shen\*, Zeli Su\*, Mingkun Chang\*, Daili Hua\*, Zihao Wu\*, Yifan Dai\*, Yuran Wang\*, Chengzhuo Tong\* et al. (*equal contribution; see PDF for full author list)
- **Affiliation:** Northeastern University; Peking University; Nanyang Technological University; Northwest Polytechnical University; Huazhong University of Science and Technology; Sun Yat-sen University; Shanghai Jiao Tong University; HKUST; CASIA; Tsinghua University; Tencent; etc. (per PDF front matter)
- **Venue:** arXiv preprint (v2)
- **arXiv / PDF:** https://arxiv.org/abs/2612.01413 | https://arxiv.org/pdf/2612.01413v2 | Code: https://github.com/OpenDCAI/GameFactory-3A
- **Abstract (condensed):** Full-cycle benchmark for end-to-end game production: white-box construction, standalone asset generation, and playtesting/refinement. Constructs complex game-production cases and evaluates LLM agents and generative models stage-by-stage. Reports current systems remain far from reliably producing complete games.
- **Key innovations:** Pipeline-decomposed game-dev evaluation; stage-level diagnosis with final integrated-game target; complex multi-asset cases.
- **Relevance:** Benchmark for autonomous/agentic game creation (planning, coding, assets, playtesting), adjacent to game-AI bot/agent evaluation.

### 11. CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling
- **Title (EN):** CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling
- **Authors:** Anirudhh Ramesh
- **Affiliation:** ETH Zürich (per PDF front matter; author note indicates affiliation context)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2612.01376 | https://arxiv.org/pdf/2612.01376v1
- **Abstract (condensed):** Releases ~25,000 player-view hours of professional Counter-Strike 2 gameplay across ~7,000 matches and ~130,000 rounds, including ~1,250 hours of synchronized all-10 first-person views (~3,250 hours with >=2 views). Includes audio, replay-derived controls, game state/events, segmentation masks, camera params/bounding boxes, and selected ground-truth depth/3D poses.
- **Key innovations:** Large synchronized multi-view real human gameplay dataset; action/state/world-model-aligned supervision across competing/cooperating agents.
- **Relevance:** High-value data substrate for imitation learning, multi-agent behavior modeling, and shared world models in FPS games.

### 12. GameRecreationBench: Can Multimodal Coding Agents Recreate Games through Interactive Play?
- **Title (EN):** GameRecreationBench: Can Multimodal Coding Agents Recreate Games through Interactive Play?
- **Authors:** Lidong Lu, Lidong Zou, Tong Lu, Guo Chen
- **Affiliation:** Nanjing University; NVIDIA (per PDF front matter)
- **Venue:** arXiv preprint
- **arXiv / PDF:** https://arxiv.org/abs/2611.41733 | https://arxiv.org/pdf/2611.41733v1 | Project: https://GameRecreationBench.github.io
- **Abstract (condensed):** Benchmark of 100 open-source games (48 in 3D). Agents play via screen frames + keyboard/mouse, then deliver standalone Godot recreations without source/rubric access. Scoring compares same scenarios in original/recreation via video judge over mechanics, visual fidelity, flow, interaction, runtime stability. Best system scores 55.12/100; missing behavior is concentrated beyond game openings.
- **Key innovations:** Interactive-play-to-code recreation evaluation; 3D-inclusive game set; scenario/video-judge rubric scoring.
- **Relevance:** Measures agent ability to infer latent game mechanics from play and implement them—close to real game reverse-engineering/AI bot development loops.

---

## Coverage Notes / Gaps (honest)

- **No websearch:** could not include non-arXiv industry announcements, conference-program-only items, or studio blog posts unless they appeared in arXiv metadata.
- **Freshness gap:** the live API window sampled here had no visible 2026-12-30/31/2027-01-01 game-specific submissions in targeted queries; newest game-specific items were Dec 27–29.
- **Not fully covered this run:** no fresh StarCraft II / Dota 2 / NetHack RL training breakthrough surfaced in the sampled window; Open-ended/PBT/curriculum learning signals were thin outside broader agent/game-benchmark work.
- **Cross-listed items:** GG Agents, GMAtari, MAS-World, Two Birds One Token, Self-Taught Policy Improvement, Xatu, Minecraft-CoT and several Dec 2026 game papers were already represented in prior wiki digests; listed only for context.
- **Affiliation limits:** some entries have partial/ambiguous affiliation metadata in arXiv; where uncertain, the report uses PDF front matter or states "see PDF".
- **Metrics:** all performance numbers are author-reported.

## Suggested Follow-up (next run)

- Re-run arXiv API for the same queries after index refresh to catch Dec 30/31/Jan 1 postings delayed by announcement lag.
- Add websearch pass (when available) for NeurIPS/ICLR workshop pages, GDC/industry game-AI posts, and major-studio tech reports (Riot, EA, Ubisoft, Tencent, NetEase, miHoYo, Sony, Microsoft/Xbox).
- Pull PDFs for TeamworkBench/CounterStrike-25K if deeper method/benchmark details are needed (large PDFs were only partially inspected).
