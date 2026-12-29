---
title: "Game RL & Game AI Bot — Daily Digest (2026-12-29)"
type: synthesis
created: 2026-12-29
updated: 2026-12-29
sources: []
tags: [game-rl, game-ai, reinforcement-learning, multi-agent-rl, marl, self-play, foundation-models, world-models, pcg, benchmarks, npc, industry-game-ai, vlm, model-based-rl, imitation-learning, daily-digest]
---

# Game RL & Game AI Bot — Daily Digest (2026-12-29)

> **Scope (this run):** arXiv Export API sweep (13 queries, sorted by `submittedDate` desc; 40/30 results per query; deduped to ~300 unique IDs) covering: game RL (Atari/StarCraft/Dota/Go/chess/poker/Minecraft/NetHack), multi-agent/self-play/PBT, LLM game agents/NPCs/autonomous gameplay, generalist/foundation game models, PCG via RL/LLM, game-agent benchmarks, world models for games, imitation/inverse RL in games, model-based RL. **`websearch` was unavailable** (cancelled); this digest is arXiv-first. No new `raw/` sources ingested.
>
> **Freshness / window:** freshest relevant game-specific submissions in this sweep land in **2026-12-23~24** (Dec 25+ items were mostly non-game world-model/robot papers or generic agent papers). Strict "last 24h" would be sparse due arXiv indexing/holiday cadence; this report prioritizes *recent, relevant* game papers not already in the last two game digests.
>
> **Dedupe:** checked against `wiki/synthesis/2026-12-08/game-rl-daily.md` and `wiki/synthesis/2026-12-09/game-rl-daily.md` (and index). Cross-listed items already covered there are **not repeated** (notably `2612.09196` Liar's Poker, `2612.08999` Idea Gap/ARC-AGI-3, `2612.08646` Ad-Hoc Teamwork from Human Demos, `2612.12357` Pokémon VGC, `2612.12333` LLM negotiation semantics). 3DGameAgentBench (`2612.41291`) appears in other 2026-12-29 synthesis logs but is included here as a game-agent benchmark entry (marked ↺ cross-domain).
>
> **Affiliations:** arXiv API metadata often omits affiliations; where possible I used PDF page-1 extraction (PyMuPDF) from arXiv PDFs in a temp dir (`/private/var/folders/.../T/opencode/game-rl-daily-2026-12-29/`), else marked "not stated in arXiv metadata (see PDF)". Metrics are **author-reported**.

## At a Glance

| # | Paper | Date | Area | Why it matters |
|---|---|---:|---|---|
| 1 | RoPlay | 2026-12-17 | Imitation / industry game bot | 1M hours Roblox human gameplay → human-like multiplayer 3D agents at scale |
| 2 | CoGrow | 2026-12-11 | LLM agent / game-like long-horizon | Agentic co-evolution of planner+coder+skills for Minecraft long-horizon tasks |
| 3 | Minecraft-CoT | 2026-12-22 | Embodied/game agent reasoning | Rethinks CoT supervision for embodied Minecraft agents |
| 4 | CardKS | 2026-12-11 | Game AI / card-game planning | Residual key-structure modeling for long-horizon Dou Dizhu-style decisions |
| 5 | FPDou | 2026-12-23 | Self-play / imperfect-info | Fictitious Play mastery for DouDizhu (large combinatorial card game) |
| 6 | Penelope Chess | 2026-12-24 | Self-play / chess | Two training paths to chess victory (self-play/RL framing) |
| 7 | A Lesson Is a Hypothesis | 2026-12-22 | LLM game agents / memory | Gated counterfactual memory for co-evolving LLM game agents (AAMAS 2027 Findings) |
| 8 | DONK | 2026-12-10 | World model / multiplayer games | Multiplayer world models with generative world state |
| 9 | W$^4$Mem | 2026-12-21 | World model memory | Relevance/reliability/timing memory for long-horizon video world models (ICLR 2027) |
| 10 | Cloning Atari Worlds (CLAWS) | 2026-12-08 | World model / Atari | Learns Atari game dynamics "in the weights" (model-based/game cloning) |
| 11 | ReWARD | 2026-12-10 | PCG / RL reward | Cross-domain reward estimation for level generation via RL (AAAI 2027) |
| 12 | RSIGames-PlayBench | 2026-12-10 | Benchmark / evaluation | Versioned real-time game eval data + score recalculation/evidence boundaries |
| 13 | 3DGameAgentBench ↺ | 2026-12-24 | Coding agent benchmark / 3D game | Evaluates coding agents under changing 3D game requirements |
| 14 | Pot of Gold | 2026-12-09 | Deep RL / policy mixtures | Evolutionary policy mixtures for efficient performant deep RL (Atari-57 context) |
| 15 | Balanced Population Evolution | 2026-12-09 | Multi-agent self-play / robot soccer | Population evolution for coordinated teamplay in multi-agent robot soccer |
| 16 | Non-Visual Ego-Centric Predictive WM | 2026-12-08 | World model / RoboCup | Small predictive world model for fast robot soccer decisions |
| 17 | Reservoir Computing plays SMW | 2026-12-14 | Low-compute game agent | Frozen echo-state network plays Super Mario World by imitating save-state planner |
| 18 | Playing the Long Game | 2026-12-15 | Self-play safety / multi-turn | Adversarial self-play for multi-turn safety (relevant self-play training technique) |

---

## 1) Game AI Bot / Imitation / Industry Deployment

### 1. RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments
- **Title (EN):** RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments
- **Authors:** David Durst\*, Yuguang Yue\*, Alex Ustimenko\*, Thomas Lane, Bo Deng, John Wu, Daniel Zhang, Anson Chen, Dian Jia, Kevin Logan, Janet (Yu) Jin, Yongzhen Qiu, Patrick Liu, Ziyu Guo, Chris Green, Samuel Hunt, Karl Rehm, Yunze Zeng, Nameer Hirschkind, AnPhu Dung, David O’Sullivan, Qi Wu, Jack Boever, Jesse Delan, Xiao Yu, Kyle Spence, Wenzhe Shi\* (\*equal contribution)
- **Affiliation:** Roblox (San Mateo, CA, USA; per PDF p.1)
- **Venue:** arXiv preprint (v2 2026-12-17)
- **arXiv / PDF:** https://arxiv.org/abs/2612.29176  |  https://arxiv.org/pdf/2612.29176.pdf
- **Abstract (condensed):** Studies how scaling imitation learning on large-scale human gameplay data produces human-like agents in multiplayer 3D environments. Uses 1M hours of human gameplay across 16 Roblox experiences (per PDF) to train behavior-cloning-style agents for real-time multiplayer control.
- **Key innovations:** Large-scale human-gameplay imitation pipeline (1M hours / 16 experiences); multiplayer 3D setting with real player behavior distribution; scaling evidence for human-likeness in production-relevant game environments.
- **Why relevant:** Direct industry Game AI bot evidence (Roblox) — imitation learning at production scale for NPC/agent behavior in live multiplayer games.

### 2. Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner
- **Title (EN):** Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner
- **Authors:** Felix Köster
- **Affiliation:** Independent researcher (per PDF p.1)
- **Venue:** arXiv preprint (2026-12-14)
- **arXiv / PDF:** https://arxiv.org/abs/2612.21265  |  https://arxiv.org/pdf/2612.21265.pdf
- **Abstract (condensed):** Asks whether reservoir computing (fixed random recurrent network + trained linear readout) can control a game. Trains readout by imitating a save-state planner to play Super Mario World, using minimal trainable parameters and frozen dynamics.
- **Key innovations:** Minimal-control baseline for game playing; planner-to-readout imitation on a frozen echo-state network; low-compute alternative to end-to-end deep RL for platformer control.
- **Why relevant:** Game-agent/control baseline showing how far cheap reservoir+imitation can go on a classic game; useful comparison point against heavy RL/world-model agents.

---

## 2) LLM-Powered Game Agents / Long-Horizon Gameplay

### 3. CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks
- **Title (EN):** CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks
- **Authors:** Kaichen He, Siyuan Cao, Zihao Wang, Yitao Liang, Zilong Zheng, Yiwu Zhong
- **Affiliation:** School of Intelligence Science and Technology, State Key Laboratory of General AI, Peking University; Beijing Institute for General Artificial Intelligence (BIGAI), China (per PDF p.1)
- **Venue:** arXiv preprint (v2 2026-12-11)
- **arXiv / PDF:** https://arxiv.org/abs/2612.18192  |  https://arxiv.org/pdf/2612.18192.pdf
- **Abstract (condensed):** Addresses long-horizon agentic tasks by co-evolving a high-level planner (LLM) with a coding agent and skills. The system improves planning/execution components together rather than freezing one side, targeting complex task decomposition and execution.
- **Key innovations:** Planner-coder-skill co-evolution loop; agentic improvement where code/skills evolve with planner; aimed at long-horizon task mastery (Minecraft-like embodied/game settings appear in project context).
- **Why relevant:** Relevant to autonomous game agents that must plan, write/adjust skills, and survive long horizons; bridges LLM agent scaffolding and game-task competence.

### 4. Minecraft-CoT: Rethinking Reasoning Supervision for Embodied Agents
- **Title (EN):** Minecraft-CoT: Rethinking Reasoning Supervision for Embodied Agents
- **Authors:** (see PDF/authors list on arXiv page)
- **Affiliation:** not stated in arXiv metadata (see PDF)
- **Venue:** arXiv preprint (2026-12-22)
- **arXiv / PDF:** https://arxiv.org/abs/2612.36183  |  https://arxiv.org/pdf/2612.36183.pdf
- **Abstract (condensed):** Re-examines how chain-of-thought/reasoning supervision should be designed for embodied agents in Minecraft. Argues naive CoT supervision can mismatch embodied decision-making and proposes a Minecraft-oriented reasoning supervision strategy.
- **Key innovations:** Embodied-agent-specific reasoning supervision (not generic math/code CoT); Minecraft task grounding for reasoning traces.
- **Why relevant:** Directly targets Minecraft agent decision-making — a core open-ended game benchmark for LLM/VLM embodied agents.

### 5. A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents
- **Title (EN):** A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents
- **Authors:** Guokai Chen, Haoran Li, Yuxin He, et al. (per arXiv/PDF)
- **Affiliation:** Tsinghua University; University of the Chinese Academy of Sciences (per PDF p.1 extraction)
- **Venue:** AAMAS 2027 (Findings), arXiv 2026-12-22
- **arXiv / PDF:** https://arxiv.org/abs/2612.36782  |  https://arxiv.org/pdf/2612.36782.pdf
- **Abstract (condensed):** Proposes treating learned "lessons" in LLM game agents as hypotheses and gating them via counterfactual memory. Designed for co-evolving agents where strategies change over time; memory entries are validated/filtered rather than blindly accumulated.
- **Key innovations:** Gated counterfactual memory; hypothesis-style lesson representation; co-evolution setting for LLM game agents.
- **Why relevant:** Practical memory mechanism for multi-agent/game-agent self-improvement; addresses stale/wrong lessons in evolving game opponents.

---

## 3) Self-Play / Multi-Agent RL in Games

### 6. FPDou: Mastering DouDizhu with Fictitious Play
- **Title (EN):** FPDou: Mastering DouDizhu with Fictitious Play
- **Authors:** (see arXiv author list)
- **Affiliation:** includes Kingsoft/Seayoo and Chinese university collaborators (per PDF p.1: Seayoo, Kingsoft Corporation; East China Normal University; Wuhan University; Harbin Institute of Technology, Shenzhen — see PDF)
- **Venue:** arXiv preprint (2026-12-23)
- **arXiv / PDF:** https://arxiv.org/abs/2612.39450  |  https://arxiv.org/pdf/2612.39450.pdf
- **Abstract (condensed):** Applies fictitious play to master DouDizhu, a large imperfect-information card game with combinatorial actions and multi-player dynamics. Targets strong policy learning in a challenging Chinese card-game domain.
- **Key innovations:** Fictitious-play-based mastery in DouDizhu; handles imperfect information and large structured action space.
- **Why relevant:** Canonical game-RL benchmark (DouDizhu) with self-play/game-theoretic training; useful reference for imperfect-information multi-player game bots.

### 7. Penelope Chess: Two Paths to Victory
- **Title (EN):** Penelope Chess: Two Paths to Victory
- **Authors:** (see arXiv author list)
- **Affiliation:** not stated in arXiv metadata (see PDF)
- **Venue:** arXiv preprint (2026-12-24)
- **arXiv / PDF:** https://arxiv.org/abs/2612.41516  |  https://arxiv.org/pdf/2612.41516.pdf
- **Abstract (condensed):** Presents Penelope Chess and compares two routes to strong chess play. Focuses on training/decision strategies for achieving victory in chess with explicit evaluation of alternative paths.
- **Key innovations:** Two-path comparison for chess agent construction; chess as controlled testbed for self-play/search/learning tradeoffs (see paper for exact method split).
- **Why relevant:** Chess remains a clean benchmark for game RL/search/self-play; comparative design is useful for agent engineering choices.

### 8. CardKS: Residual Key-Structure Modeling for Long-Horizon Decisions
- **Title (EN):** CardKS: Residual Key-Structure Modeling for Long-Horizon Decisions
- **Authors:** Zhenxin Lin, Zhouzheng Xu, Yuchen Zou, Wenhao Chen, et al. (per arXiv/PDF)
- **Affiliation:** per PDF p.1 includes Seayoo/Kingsoft Corporation; East China Normal University; Wuhan University; Harbin Institute of Technology, Shenzhen (collaborative academic+industry team)
- **Venue:** arXiv preprint (2026-12-11)
- **arXiv / PDF:** https://arxiv.org/abs/2612.18124  |  https://arxiv.org/pdf/2612.18124.pdf
- **Code/data:** https://github.com/Calix-L/CardKS (per comment)
- **Abstract (condensed):** For imperfect-information combinatorial card games, models the residual hand structure induced by each legal action. Uses bounded depth-first search with optimistic upper-bound pruning over feasible disjoint covers, plus a linear structural-value function (group burden, preserved combination assets, control potential) calibrated from human-expert decisions to produce a compact Top-K candidate set.
- **Key innovations:** Residual key-structure representation; search+structural value instead of pure return regression; human-expert-calibrated structural scoring for large action spaces.
- **Why relevant:** Game-AI decision method for Dou Dizhu-like card games; offers an interpretable planning/pruning alternative/complement to RL value networks.

### 9. Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer
- **Title (EN):** Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer
- **Authors:** Jiayi Zhao, Haitong He, Kangyu Huang, Pucheng Shao, WenZheng Peng, Jianfeng Liao, Zhongyu Li, Zike Yan
- **Affiliation:** not fully stated in arXiv metadata; PDF p.1 shows multi-institution robotics team (see PDF for full affiliations)
- **Venue:** arXiv preprint (v2 2026-12-09)
- **arXiv / PDF:** https://arxiv.org/abs/2612.14348  |  https://arxiv.org/pdf/2612.14348.pdf
- **Abstract (condensed):** Uses balanced population evolution to improve coordinated teamplay in multi-agent robot soccer. Focuses on maintaining useful policy diversity/balance in population-based training to avoid coordination collapse.
- **Key innovations:** Balanced population evolution for team coordination; population-based self-play/training in robot soccer.
- **Why relevant:** Multi-agent self-play/population training in a competitive team game environment; transferable to game AI team bots.

### 10. Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety
- **Title (EN):** Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety
- **Authors:** Mickel Liu, Arman Zharmagambetov, Liwei Jiang, Jacqueline He, et al. (per arXiv)
- **Affiliation:** not stated in arXiv metadata (see PDF)
- **Venue:** arXiv preprint (2026-12-15)
- **arXiv / PDF:** https://arxiv.org/abs/2612.23707  |  https://arxiv.org/pdf/2612.23707.pdf
- **Abstract (condensed):** Uses adversarial self-play to improve multi-turn safety behavior. Frames safety as a long-horizon adversarial interaction where attacker/defender policies co-evolve over multiple turns.
- **Key innovations:** Multi-turn adversarial self-play objective; long-horizon safety training via game-like opponent interaction.
- **Why relevant:** Not a video game, but a directly reusable self-play RL training pattern for game agents (opponent curriculum, long-horizon adversarial robustness).

---

## 4) Game Foundation / World Models for Games

### 11. DONK: Multiplayer World Models with Generative World State
- **Title (EN):** DONK: Multiplayer World Models with Generative World State
- **Authors:** Guian Fang\*, Dongyue Lu\*, Shengju Qian, Xin Wang, Mike Zheng Shou (\*equal contribution)
- **Affiliation:** National University of Singapore; The Chinese University of Hong Kong (per PDF p.1)
- **Venue:** arXiv technical report (2026-12-10)
- **arXiv / PDF:** https://arxiv.org/abs/2612.17162  |  https://arxiv.org/pdf/2612.17162.pdf
- **Code/project:** https://github.com/Enderfga/DONK | https://enderfga.cn/DONK
- **Abstract (condensed):** Builds a multiplayer world model that maintains a generative world state, supporting multi-agent interactions in a shared environment rather than single-agent video prediction.
- **Key innovations:** Generative world state for multiplayer settings; world-model framing beyond single-player observation prediction.
- **Why relevant:** Multiplayer game world modeling is a key bottleneck for game agents/NPC simulation and learned simulators.

### 12. W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory
- **Title (EN):** W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory
- **Authors:** (see arXiv/PDF)
- **Affiliation:** not stated in arXiv metadata (see PDF)
- **Venue:** ICLR 2027 (accepted), arXiv 2026-12-21
- **arXiv / PDF:** https://arxiv.org/abs/2612.35621  |  https://arxiv.org/pdf/2612.35621.pdf
- **Code/project:** https://github.com/TLDBN/W4Mem | https://tldbn.github.io/W4Mem-page/
- **Abstract (condensed):** Proposes a memory mechanism for long-horizon video world models that scores memory by relevance, reliability, and timing. Targets persistent world generation where naive caches drift or forget critical state.
- **Key innovations:** Explicit memory scoring axes (relevance/reliability/timing); long-horizon persistence for video world models.
- **Why relevant:** Useful primitive for playable/world-model game agents needing persistent state over long episodes.

### 13. Cloning Atari Worlds: Learning Games in the Weights
- **Title (EN):** Cloning Atari Worlds: Learning Games in the Weights
- **Authors:** Zaishuo Xia, Shawheen Naderi, Weyl Lu, Yubei Chen
- **Affiliation:** University of California, Davis (per PDF p.1)
- **Venue:** arXiv preprint (v2 2026-12-08)
- **arXiv / PDF:** https://arxiv.org/abs/2612.13841  |  https://arxiv.org/pdf/2612.13841.pdf
- **Project:** https://sailab.ai/claws
- **Abstract (condensed):** Studies cloning Atari game worlds by encoding game dynamics into model weights, committing predicted states to support playable/consistent rollouts. Frames game learning as internalizing environment dynamics.
- **Key innovations:** "Games in the weights" world cloning; Atari-scale environment dynamics internalization; state-commitment for consistency.
- **Why relevant:** Model-based/game-foundation direction: compact learned simulators for Atari-like games.

### 14. A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games
- **Title (EN):** A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games
- **Authors:** Francesco Petri, Charlotte Primiceri, Emanuele Musumeci, Vincenzo Suriani, Aldo Gangemi
- **Affiliation:** Institute of Cognitive Sciences and Technologies, National Research Council (CNR-ISTC) et al. (per PDF p.1 excerpt)
- **Venue:** HSR workshop @ Humanoids 2026 (per arXiv comment)
- **arXiv / PDF:** https://arxiv.org/abs/2612.13376  |  https://arxiv.org/pdf/2612.13376.pdf
- **Abstract (condensed):** Presents a small non-visual, ego-centric predictive world model for RoboCup soccer robots that must decide quickly in chaotic environments. Prioritizes low-latency local prediction over large remote reasoning.
- **Key innovations:** Ego-centric predictive state model; non-visual/low-latency world model for real-time game decisions.
- **Why relevant:** Real-time game/robot-soccer decision-making under compute/latency constraints; useful design point for deployable game bots.

---

## 5) PCG / Level Generation

### 15. ReWARD: Cross-Domain Reward Estimation with Aligned Representation Directions for Level Generation via Reinforcement Learning
- **Title (EN):** ReWARD: Cross-Domain Reward Estimation with Aligned Representation Directions for Level Generation via Reinforcement Learning
- **Authors:** In-Chang Baek, Geumhwan Hwang, Zehua Jiang, Julian Togelius, KyungJoong Kim
- **Affiliation:** Gwangju Institute of Science and Technology (GIST), Republic of Korea; New York University, Brooklyn, NY, USA (per PDF p.1)
- **Venue:** AAAI 2027 (Main Technical Track), arXiv 2026-12-10
- **arXiv / PDF:** https://arxiv.org/abs/2612.17732  |  https://arxiv.org/pdf/2612.17732.pdf
- **Project:** https://bic4907.github.io/ReWARD/
- **Abstract (condensed):** Addresses reward scarcity in procedural content generation via RL by estimating cross-domain rewards using aligned representation directions. Enables level generation policies to transfer/reuse reward signals across domains under limited supervision.
- **Key innovations:** Cross-domain reward estimation for PCG; aligned representation directions; RL-for-level-generation with limited supervision across target domains.
- **Why relevant:** Direct PCG+RL paper (Julian Togelius group/NYU collaboration) — practical for automated level generation where reward design is expensive.

---

## 6) Game Benchmarks / Evaluation

### 16. RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries
- **Title (EN):** RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries
- **Authors:** Lin Wang\*, YiJun Jiang\*, JunYe Chen\*, Yan Mo, YeYu Su, Shuaiqi Cheng, Zhidian Yuan, ChiHeng Xu (\*equal contribution; per PDF p.1)
- **Affiliation:** Coolnext; Stevens Institute of Technology; Peking University; HKUST (Guangzhou); Tsinghua University (per PDF p.1)
- **Venue:** arXiv preprint (2026-12-10)
- **arXiv / PDF:** https://arxiv.org/abs/2612.17023  |  https://arxiv.org/pdf/2612.17023.pdf
- **Abstract (condensed):** Proposes a versioned real-time game evaluation benchmark/data protocol. Emphasizes score recalculation and evidence boundaries so game-agent results remain comparable as environments/models evolve.
- **Key innovations:** Versioned eval data; score recalculation; evidence-boundary reporting for real-time game agents.
- **Why relevant:** Evaluation infrastructure for game AI bots/agents; addresses reproducibility and benchmark drift in real-time game settings.

### 17. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements ↺
- **Title (EN):** 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
- **Authors:** (see arXiv; multi-institution team)
- **Affiliation:** CUHK + multi-institution (per same-day synthesis notes; see PDF)
- **Venue:** arXiv preprint (2026-12-24)
- **arXiv / PDF:** https://arxiv.org/abs/2612.41291  |  https://arxiv.org/pdf/2612.41291.pdf
- **Project:** https://3dgameagentbench.github.io/
- **Abstract (condensed):** Benchmark for coding agents that must modify/build 3D game behavior under changing requirements. Evaluates whether agents can handle evolving game specs rather than static one-shot tasks.
- **Key innovations:** Requirement-change trajectories in 3D game tasks; coding-agent evaluation in game-dev/gameplay loops.
- **Why relevant:** Bridges code agents and game AI: tests agent adaptation under changing game rules/requirements (useful for game-dev copilots and autonomous game builders). *Cross-listed with 2026-12-29 arXiv daily notes.*

---

## 7) Deep RL / Related Techniques

### 18. Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning
- **Title (EN):** Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning
- **Authors:** Tyler Clark, Behrad Koohy, Mark Towers, Christine Evers, Jonathon Hare
- **Affiliation:** University of Southampton; Luffy AI; Anyscale (per PDF p.1)
- **Venue:** arXiv preprint (2026-12-09)
- **arXiv / PDF:** https://arxiv.org/abs/2612.15047  |  https://arxiv.org/pdf/2612.15047.pdf
- **Abstract (condensed):** Proposes an evolutionary meta-controller that selects which policy (or mixture) to use during data collection, plus reward rescaling. Targets the strong but rarely adopted multi-policy/evolutionary RL regime on Atari-57-style benchmarks.
- **Key innovations:** Evolutionary policy-mixture selection; reward rescaling for multi-policy RL; efficiency/performance tradeoff for Atari-57-class evaluation.
- **Why relevant:** Game-RL training technique (policy populations/mixtures) relevant to Atari and general game-agent training.

---

## Notes / Gaps

- **No fresh dedicated StarCraft II / Dota 2 / full 3D FPS RL paper** surfaced in the top recent arXiv window beyond adjacent robot-soccer/world-model items; recent game-specific hits skew to card games, Minecraft agents, Atari/world-model clones, Roblox imitation, and game benchmarks.
- **PBT/open-ended RL:** no clearly new PBT/open-ended-learning game paper in this Dec 20–25 slice beyond population-evolution robot soccer and self-play card/chess entries; older open-ended lines should be tracked in next sweep.
- **Industry signals:** strongest industry/prod-adjacent items are Roblox RoPlay (imitation, large-scale human data) and Kingsoft/Seayoo-affiliated card-game work (CardKS/FPDou ecosystem). Other papers are mostly academic/preprint.
- **Caveat:** arXiv metadata often lacks affiliations; PDF p.1 extraction used where available. Some Dec-24+ items in broader API results were not game-specific (robotics/traffic/diffusion world models) and were excluded.
- **Metrics:** all performance claims are author-reported; not independently reproduced here.

## Suggested Follow-ups (for next ingest)

- Pull full PDFs for `CardKS`, `FPDou`, `W4Mem`, `DONK` and create `wiki/papers/game-rl/` or `wiki/papers/game-agents/` summaries if they become core references.
- Track AAMAS 2027 / ICLR 2027 / AAAI 2027 camera-ready versions for CardKS-adjacent, W4Mem, ReWARD.
- Re-run with `websearch` when available for non-arXiv signals (Riot/EA/Blizzard/Netease/Tencent game-AI tech blogs, GDC 2026 talks, NeurIPS/ICLR workshop pages).
