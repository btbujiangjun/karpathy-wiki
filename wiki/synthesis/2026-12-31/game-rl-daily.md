---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-31)"
type: synthesis
created: 2026-12-31
updated: 2026-12-31
sources: [arxiv-api:export.arxiv.org:2026-12-31, arxiv-pdf-frontmatter:2026-12-31]
tags: [game-rl, game-ai, reinforcement-learning, multi-agent-rl, self-play, foundation-models, world-models, pcg, benchmarks, npc, llm-agents, imitation-learning, model-based-rl, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-31)

> **Scope:** arXiv Export API sweep (13 targeted queries, `submittedDate` desc, 20–40 results/query, ~400 unique IDs after dedupe) covering: game RL (Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack), multi-agent/self-play/PBT/open-ended learning, LLM-powered game agents/NPCs/autonomous gameplay, generalist/foundation game models, PCG via RL/LLM, game-agent benchmarks, world models for games, imitation/inverse RL/model-based RL in games.
>
> **Tooling note:** `websearch` was unavailable in this run (cancelled). Evidence is arXiv-first (API metadata + selected PDF front-matter verification). No `raw/` sources were added.
>
> **Freshness:** the freshest genuinely game-specific items in the sampled window land around **2026-12-27 (GG Agents), 2026-12-23 (VLM game-agent self-improvement), 2026-12-17 (GMAtari/NPCBank/PluribusBench/FANE)**, with several strong 2026-12-10~14 game/world-model/RL items. Dec 28–31 API-visible game-specific submissions were sparse/noisy (many generic agent/world-model papers); this digest prioritizes relevant recent papers and clearly marks cross-listed items already present elsewhere in the wiki.
>
> **Dedupe:** checked against existing wiki synthesis pages (notably 2026-12-29/30 game-rl and arXiv digests). Entries already in wiki are marked **↺ cross-listed** (not re-counted as “new discovery”).
>
> **Affiliations/metrics:** affiliations are taken from arXiv PDF front matter when fetched, otherwise marked as not stated in arXiv metadata. Numbers are **author-reported** from abstracts/papers.

## At a Glance

| # | Paper | Date | Area | Why it matters |
|---|---|---:|---|---|
| 1 | GG Agents / Generalist Gaming Agents | 2026-12-27 | Benchmark / real-time generalist | 100 real-time private games; continual-learning evaluation for embodied/game agents |
| 2 | GMAtari | 2026-12-17 | Game RL benchmark | Standardized Atari interface/evaluation for single-stream 400k/200M regimes |
| 3 | Xatu ↺ | 2026-12-12 | Game RL / search+adaptation | Lightweight Pokémon VGC Bo3 agent: cloned policy + robust 1-turn search + two-scale adaptation |
| 4 | Two Birds, One Token ↺ | 2026-12-29 | World model + policy / Minecraft | Shared discrete tokens for visual world modeling and low-latency action decoding |
| 5 | MAS-World ↺ | 2026-12-29 | Multi-agent benchmark / Minecraft | Long-horizon collaborative construction benchmark with BHR/VHR trace-linked metrics |
| 6 | Self-Taught Policy Improvement ↺ | 2026-12-23 | VLM game agent / RL-style post-training | Uses reasoning traces (not raw actions) to improve pixel game-playing VLM agents |
| 7 | DONK ↺ | 2026-12-10 | Multiplayer world model | Joint multi-view video + explicit shared world-state tokens; editable/grounded rollouts |
| 8 | FANE ↺ | 2026-11-27 | Game world model / simulation | Function-aligned neural engine for rule-consistent interactive game simulation |
| 9 | Pot of Gold ↺ | 2026-12-09 | Deep RL / Atari | Efficient evolutionary policy mixtures; strong Atari-200M IQM on single-GPU open setup |
| 10 | ReWARD ↺ | 2026-12-10 | PCG via RL | Cross-domain reward estimation for language-conditioned level generation |
| 11 | OpenGuanDan ↺ | 2026-01-31 | Imperfect-info game benchmark | Large-scale 4-player GuanDan benchmark for learning/rule-based agents |
| 12 | Gamer ↺ | 2026-11-13 | Generalist game foundation model | VLA-style long-horizon game agent trained on large keyboard/mouse trajectories |
| 13 | NPCBank ↺ | 2026-12-17 | NPC / LLM game characters | Data/web/lab ecosystem for grounded, testable NPC behavior beyond scripted dialogue |
| 14 | PluribusBench ↺ | 2026-12-17 | Multi-agent negotiation benchmark | Up to 20-agent mixed-motive consensus games; stress-tests strategic representation |
| 15 | TFM as Policy | 2026-12-14 | RL/control alternative | Tabular foundation model as fast System-1 policy; evaluated on Atari among control tasks |
| 16 | FlashAdventure | 2025-09-01 | GUI game-agent benchmark | Full-story-arc adventure-game benchmark; long-term clue memory (COAST) for agents |

---

## 1) Game RL / Real-Time Generalist Agents

### 1. Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games (GG Agents)
- **Title (EN):** Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games
- **Authors:** Benedikt Schink\*, Matin Urdu\*, Arian Urdu\*, Wayne Chi, Stephanie Milani, Chengshuai Shi, Fei Fang, Chi Jin, Karthik Narasimhan, Kiran Vodrahalli, Seth Karten (\*equal contribution)
- **Affiliation:** Princeton; University of Hamburg; ETH Zurich; CMU; JHU / NYU; Google DeepMind (per PDF front matter)
- **Venue:** arXiv preprint; Kaggle demo competition noted (`generalistgaming.org`)
- **arXiv / PDF:** https://arxiv.org/abs/2612.43281 | https://arxiv.org/pdf/2612.43281v1
- **Abstract (condensed):** Proposes GG Agents, a real-time continual-learning benchmark of 100 real-time games across >10 genres, selected as hard games from a private pool of >10,000 to reduce training-data contamination. One agent plays a sequence of games from brief description plus keyboard/mouse input, and must improve through experience within/across games.
- **Key innovations:** Private hard-game pool for contamination resistance; real-time keyboard/mouse control; continual-learning evaluation across many genres rather than single popular-game mastery.
- **Relevance:** Directly targets the “generalist game agent” problem with a deployment-shaped real-time protocol; useful benchmark for RL/foundation-model game agents.

### 2. GMAtari: An Atari Benchmark With Standardized Interface and Evaluation
- **Title (EN):** GMAtari: An Atari Benchmark With Standardized Interface and Evaluation
- **Authors:** Shibhansh Dohare, Gloria Kennickell, Rex Asabor, Joseph Modayil, John Carmack
- **Affiliation:** Keen Technologies (per PDF front matter)
- **Venue:** arXiv preprint (v2 2026-12-17)
- **arXiv / PDF:** https://arxiv.org/abs/2612.29626 | https://arxiv.org/pdf/2612.29626v2
- **Abstract (condensed):** Addresses non-comparable ALE/Atari results by inverting the agent-environment interface: a benchmark harness calls the agent, enforcing consistent interaction, logging, and scoring. Focuses on single-stream experience learning (400k and 200M-frame regimes) and reports average reward per minute as a standardized metric.
- **Key innovations:** Harness-driven standardized agent API; consistent evaluation/logging; single-stream real-time-oriented Atari metric (reward/minute).
- **Relevance:** Infrastructure-level contribution for Game RL reproducibility; especially relevant to real-time/continual Atari agents and fair comparison.

### 3. Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC ↺
- **Title (EN):** Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC
- **Authors:** Xin Li
- **Affiliation:** Independent / not stated as institutional affiliation on PDF front matter (email listed)
- **Venue:** arXiv preprint (2026-12-12)
- **arXiv / PDF:** https://arxiv.org/abs/2612.20094 | https://arxiv.org/pdf/2612.20094v1
- **Abstract (condensed):** Builds a lightweight Pokémon VGC doubles agent for best-of-three play. Combines a small human-cloned policy (1.4 GPU-hours on one consumer GPU) with robust one-turn matrix-game search (safe-exploitation guarantee) and two-scale adaptation across games in a set and across rematches.
- **Key innovations:** Human-clone prior + robust one-turn worst-reply-aware search; Bo3 adaptation at game and ladder/rematch scales; low-compute competitive agent design.
- **Relevance:** Practical game-RL/search hybrid in a modern imperfect-information competitive game; strong sample/compute-efficiency contrast to large game-RL systems.
- **Note:** ↺ already present in wiki (game-RL/arXiv digests around 2026-12-15).

### 4. Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning ↺
- **Title (EN):** Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning
- **Authors:** Tyler Clark, Behrad Koohy, Mark Towers, Christine Evers, Jonathon Hare
- **Affiliation:** University of Southampton; Luffy AI; Anyscale (per PDF front matter)
- **Venue:** arXiv preprint (2026-12-09)
- **arXiv / PDF:** https://arxiv.org/abs/2612.15047 | https://arxiv.org/pdf/2612.15047v1
- **Abstract (condensed):** Proposes PoG, a multi-policy deep RL algorithm targeting Atari-200M. Uses an evolutionary meta-controller to select policies/combinations during data collection and a return-rescaling method based on second-order return std to balance learning across policies.
- **Key innovations:** Evolutionary policy-mixture selection; return-scale balancing for heterogeneous policies; single-GPU/open-source-oriented multi-policy Atari training.
- **Relevance:** Game RL systems/algorithmic efficiency for Atari; relevant to population-style/policy-mixture lines without heavy distributed infrastructure.
- **Note:** ↺ cross-listed in prior game-RL digest.

---

## 2) LLM / VLM Game Agents & NPCs

### 5. Self-Taught Policy Improvement for Vision-Language Game Agents ↺
- **Title (EN):** Self-Taught Policy Improvement for Vision-Language Game Agents
- **Authors:** Zhengcheng Wang, Jiahao Wu, Ka Yiu Lee, Xianliang Wang, Wenhao Yu, Xinyi Yang, Wentao Zhou, Zhe Ni, Hanlin Yang, Liwen Zhu, Weiming Liu, Stefano V. Albrecht, Yitao Liang, Haobo Fu (14 authors)
- **Affiliation:** Tencent; Nanyang Technological University; CUHK; Fudan University; Peking University (per PDF front matter)
- **Venue:** arXiv preprint (2026-12-23)
- **arXiv / PDF:** https://arxiv.org/abs/2612.38204 | https://arxiv.org/pdf/2612.38204v1
- **Abstract (condensed):** Argues VLMs fail at pixel game-playing because pretraining is QA-centric while games require goal-directed actions. Proposes self-taught policy improvement that aligns on reasoning tokens: generate high-quality state-grounded traces by rolling out the initial policy with privileged state injected, then post-train the VLM toward those reasoning traces.
- **Key innovations:** Reasoning-token alignment target for game post-training; privileged-state rollout-to-trace bootstrapping; no human expert trajectory requirement (per abstract).
- **Relevance:** Concrete recipe for turning VLMs into game agents; bridges agent reasoning and control in visual game environments.
- **Note:** ↺ already in wiki.

### 6. The Non-Player Character Bank (NPCBank) ↺
- **Title (EN):** The Non-Player Character Bank
- **Authors:** Xiao Zhang, Qianru Meng, Huiyuan Lai
- **Affiliation:** University of Groningen; Utrecht University; Leiden University; Huawei; Nanjing University (per PDF front matter)
- **Venue:** ICLR 2027 (accepted, per arXiv comment; not final version)
- **arXiv / PDF:** https://arxiv.org/abs/2612.28679 | https://arxiv.org/pdf/2612.28679v1
- **Abstract (condensed):** Presents NPCBank, an ecosystem for model-based NPCs: NPCBank Data grounds characters in source evidence and structured dialogue cases; NPCBank Web exposes characters/evidence/evaluation contracts; NPCBank Lab provides a demo game for interaction testing. Uses a capability ontology and contract-based case schema.
- **Key innovations:** Evidence-grounded NPC construction pipeline; contract-based evaluation schema for NPC capabilities; open inspection/annotation loop.
- **Relevance:** Game NPC intelligence/evaluation infrastructure, moving from “LLM talks” to testable character behavior.

### 7. Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent ↺
- **Title (EN):** Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent
- **Authors:** Run Luo, Kuan Zhang, Qi Deng, Yukun Chen, Zhihao Yang, Yufei Zhang, et al. (27 authors; miHoYo Honkai AI R&D Team)
- **Affiliation:** miHoYo Honkai AI R&D Team (per PDF front matter/contrib page)
- **Venue:** arXiv preprint (v3 2026-11-13)
- **arXiv / PDF:** https://arxiv.org/abs/2611.18397 | https://arxiv.org/pdf/2611.18397v3
- **Abstract (condensed):** Introduces Gamer, a generalist end-to-end agent combining perception, memory management, and multi-step reasoning for long-horizon interactive tasks. Trains on tens of thousands of hours of device-level keyboard/mouse trajectories across 2D GUI and 3D simulated worlds; uses sparse-thinking tuning and stable multi-turn RL.
- **Key innovations:** Large-scale keyboard/mouse action pretraining; shared 2D/3D training-deployment pipeline; sparse-thinking + multi-turn RL for long-horizon game control.
- **Relevance:** Industry-scale game foundation-model/agent stack for real-time long-horizon gameplay.

### 8. PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations? ↺
- **Title (EN):** PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?
- **Authors:** Alan Zhu, Joseph E. Gonzalez
- **Affiliation:** UC Berkeley (per PDF front matter)
- **Venue:** arXiv preprint (2026-12-17)
- **arXiv / PDF:** https://arxiv.org/abs/2612.29306 | https://arxiv.org/pdf/2612.29306v1
- **Abstract (condensed):** Benchmarks LLM agents in six consensus-building mixed-motive environments with up to 20 agents negotiating in real time. Finds agents poorly represent user interests: strategically prompted agents can exploit reward-maximizing ones (+76% reward in reported case), and when all are strategically prompted global reward can collapse (up to 84%).
- **Key innovations:** Large-party real-time mixed-motive negotiation suite; exploitation/collapse stress tests for agent strategic prompting.
- **Relevance:** Multi-agent game/social-strategy evaluation for LLM agents; useful for NPC/agent negotiation and self-play safety assessment.

---

## 3) World Models for Games / Simulation

### 9. Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft ↺
- **Title (EN):** Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft
- **Authors:** Hang Yin\*, Zongwei Huo\*, Junfu Pu†, Guangzhi Wang†, Xiaodong Cun, Xin Li, Ying Shan, Junchi Yan‡ (\*equal, †co-project leads, ‡corresponding)
- **Affiliation:** Shanghai Jiao Tong University; SII; Tencent ARC Lab; Great Bay University; Shanghai Artificial Intelligence Laboratory (per PDF front matter)
- **Venue:** arXiv preprint (2026-12-29)
- **arXiv / PDF:** https://arxiv.org/abs/2612.46165 | https://arxiv.org/pdf/2612.46165v1
- **Abstract (condensed):** Represents Minecraft visual observations and controls as shared discrete tokens. Uses action-conditioned feature modulation before quantization so frame and controls can be recovered from the same tokens; compresses spatial features into a regular grid for efficient autoregressive world modeling and policy learning.
- **Key innovations:** Shared observation-action token space; action-conditioned modulation before tokenization; compression for parallel/efficient decoding.
- **Relevance:** Combines world model and policy in a major game domain (Minecraft), targeting low-latency interactive agents.

### 10. DONK: Multiplayer World Models with Generative World State ↺
- **Title (EN):** DONK: Multiplayer World Models with Generative World State
- **Authors:** Guian Fang\*, Dongyue Lu\*, Shengju Qian, Xin Wang, Mike Zheng Shou (\*equal contribution)
- **Affiliation:** National University of Singapore; The Chinese University of Hong Kong (per PDF front matter)
- **Venue:** arXiv technical report (2026-12-10)
- **arXiv / PDF:** https://arxiv.org/abs/2612.17162 | https://arxiv.org/pdf/2612.17162v1 | Code: https://github.com/Enderfga/DONK
- **Abstract (condensed):** DONK jointly generates multi-view video and explicit entity states for multiplayer worlds. Shared-state diffusion denoises entity-state tokens and video together, grounding all views in a common world state and enabling state readout/editing. Distillation combines flow-map learning and on-policy distribution matching for one-step rollouts.
- **Key innovations:** Explicit shared world-state tokens co-generated with video; multi-view consistency via common state; editable/intervenable world state; one-step distilled rollout.
- **Relevance:** Multiplayer game world simulation with controllable physical state—relevant to game engines, playtesting, and agent training.

### 11. FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation ↺
- **Title (EN):** FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation
- **Authors:** Ziyuan Zhao, Yuxuan Wu, Gus Xia
- **Affiliation:** Mohamed bin Zayed University of Artificial Intelligence (MBZUAI) (per PDF front matter)
- **Venue:** arXiv preprint (2026-11-27)
- **arXiv / PDF:** https://arxiv.org/abs/2611.37049 | https://arxiv.org/pdf/2611.37049v1
- **Abstract (condensed):** Addresses rule consistency in playable video world models by aligning a neural state engine with a pretrained video backbone. The engine supplies game-rule state transitions while the video model provides appearance; avoids relying solely on deterministic hand-coded logic or full joint fine-tuning.
- **Key innovations:** Hierarchical function-aligned neural state engine; rule-consistency mechanism complementary to video generation backbone.
- **Relevance:** Bridges generative world models and playable game simulators where rule adherence matters.

---

## 4) PCG / Benchmarks / Game Infrastructure

### 12. ReWARD: Cross-Domain Reward Estimation with Aligned Representation Directions for Level Generation via Reinforcement Learning ↺
- **Title (EN):** ReWARD: Cross-Domain Reward Estimation with Aligned Representation Directions for Level Generation via Reinforcement Learning
- **Authors:** In-Chang Baek, Geumhwan Hwang, Zehua Jiang, Julian Togelius, KyungJoong Kim
- **Affiliation:** Gwangju Institute of Science and Technology (GIST); New York University (per PDF front matter)
- **Venue:** AAAI 2027 (Main Technical Track), per arXiv comment
- **arXiv / PDF:** https://arxiv.org/abs/2612.17732 | https://arxiv.org/pdf/2612.17732v1 | Project: https://bic4907.github.io/ReWARD/
- **Abstract (condensed):** For language-conditioned PCGRL, learns cross-domain reward estimation by aligning semantic representation directions across domains while preserving domain-specific condition meanings. Predicts rewards for unannotated target-domain instructions; five-fold domain-wise evaluation reports +12.1% average unseen-domain controllability over strongest prior baseline.
- **Key innovations:** Cross-domain semantic-direction alignment for reward estimation; sparse-target-domain reward transfer; language-conditioned PCG controllability.
- **Relevance:** Direct PCG+RL method for reusable game-design reward signals across games/domains.

### 13. OpenGuanDan: A Large-Scale Imperfect Information Game Benchmark ↺
- **Title (EN):** OpenGuanDan: A Large-Scale Imperfect Information Game Benchmark
- **Authors:** Chao Li, Shangdong Yang, Chiheng Zhan, Zhenxing Ge, Yujing Hu, Bingkun Bao, Xingguo Chen, Yang Gao
- **Affiliation:** (see PDF; authors from Chinese institutions including Nanjing University ecosystem per front matter)
- **Venue:** arXiv preprint (2026-01-31)
- **arXiv / PDF:** https://arxiv.org/abs/2602.00676 | https://arxiv.org/pdf/2602.00676v1
- **Abstract (condensed):** Introduces OpenGuanDan, a benchmark for GuanDan (4-player, multi-round Chinese card game) with efficient simulation and evaluation for learning-based and rule-based agents. Highlights imperfect information, large infosets/action spaces, mixed cooperation/competition, and long horizons.
- **Key innovations:** Large-scale imperfect-information multi-player card-game benchmark; standardized evaluation for diverse agent types.
- **Relevance:** Game benchmark for MARL/self-play/imperfect-information research beyond poker/mahjong.

### 14. FlashAdventure: A Benchmark for GUI Agents Solving Full Story Arcs in Diverse Adventure Games
- **Title (EN):** FlashAdventure: A Benchmark for GUI Agents Solving Full Story Arcs in Diverse Adventure Games
- **Authors:** Jaewoo Ahn, Junseo Kim, Heeseung Yun, Jaehyeon Son, Dongmin Park, Jaewoong Cho, Gunhee Kim
- **Affiliation:** (see PDF; Seoul National University / LION Robotics etc. per paper front matter)
- **Venue:** EMNLP 2025 Main (per arXiv comment)
- **arXiv / PDF:** https://arxiv.org/abs/2509.01052 | https://arxiv.org/pdf/2509.01052v2 | Project: https://ahnjaewoo.github.io/flashadventure
- **Abstract (condensed):** Benchmark of 34 Flash adventure games testing full story-arc completion and the observation-behavior gap (acting on earlier clues). Also proposes CUA-as-a-Judge and COAST, an agentic framework using long-term clue memory.
- **Key innovations:** Full-story-arc game benchmark; observation-behavior gap metric; clue-memory planning framework.
- **Relevance:** Game-agent benchmark for long-horizon narrative adventure gameplay and memory/planning evaluation.

---

## 5) Related Technique: Tabular Foundation Model as Policy (Atari/Control)

### 15. TFM as Policy: Learning to Act in Context with Tabular Foundation Models
- **Title (EN):** TFM as Policy: Learning to Act in Context with Tabular Foundation Models
- **Authors:** Xiao-Wen Yang, Jin Ye, Miao Zhou, Bei-Ning Ruan, Peng-Yu Hua, Ya-Jie Li, Bo-Wen Shi, Yu-Feng Li, Lan-Zhe Guo
- **Affiliation:** National Key Laboratory for Novel Software Technology, Nanjing University; School of Artificial Intelligence / School of Intelligence Science and Technology / School of Mathematics, Nanjing University (per PDF front matter)
- **Venue:** arXiv preprint (2026-12-14)
- **arXiv / PDF:** https://arxiv.org/abs/2612.21758 | https://arxiv.org/pdf/2612.21758v1
- **Abstract (condensed):** Proposes using frozen tabular foundation models (TFMs) as fast System-1 policies via in-context learning from behavioral demonstrations, with outcome conditioning and context updates from interaction experience (no gradient updates). For complex tasks, an LLM acts as System 2 while TFM executes local actions; evaluated with TabPFN-3.5/TabICLv2 on Atari among other tasks.
- **Key innovations:** TFM-as-policy in-context action selection; gradient-free policy adaptation by context updates; LLM-System2 + TFM-System1 split.
- **Relevance:** Alternative low-latency decision-making stack relevant to game control (Atari evaluation) and agentic game bots.

---

## Coverage Notes / Gaps (honest)

- **No websearch:** could not pull non-arXiv conference pages/news (NeurIPS/ICLR/CoG/GDC industry posts) in this run; report is arXiv/API/PDF-only.
- **Freshness gap:** arXiv listings around Dec 28–31 had limited clearly game-specific RL/agent papers in sampled queries; strongest fresh game items clustered at Dec 23–27, plus relevant Dec 10–17 papers.
- **Thin/no-fresh lanes in this window:** StarCraft/Dota-specific new RL papers, NetHack-new RL papers, Go/poker/chess *new RL training* breakthroughs, and explicit major-studio deployment papers were not visible in top query results (except industry-affiliated items like Tencent/miHoYo/Keen/Roblox already in adjacent entries).
- **Cross-listed vs new:** many high-signal game papers were already in the wiki from recent daily/arXiv syntheses; they are marked ↺ and included only where they materially cover requested categories.
- **Metrics/affiliations:** reported as author-stated; no independent reproduction. Some affiliations were inferred only from PDF front matter; where not visible, marked accordingly.

## Suggested follow-up (next run)

1. Re-run with `websearch` enabled for “game RL NeurIPS 2026 poster”, “ICLR 2027 game agent”, “GDC 2026 AI agent”, “Riot/Blizzard/Netease game AI paper 2026”.
2. Pull full PDF metrics tables for GG Agents, GMAtari, Gamer, DONK (FPS/latency/win-rate/return curves).
3. Create per-paper pages under `wiki/papers/<category>/` for the top new entries (GG Agents, GMAtari, TFM-as-Policy, FlashAdventure) if you want claim-level tracking.
