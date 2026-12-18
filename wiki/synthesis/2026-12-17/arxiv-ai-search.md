---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-17)
type: synthesis
created: 2026-12-17
updated: 2026-12-17
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, agents, recommendation, ranking, retrieval, advertising, auctions, mechanism-design, ctr, sequential-modeling, games, game-theory, self-play, memory, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-17)

**22 featured papers and 10 one-liners, all new to the wiki**, across LLMs/foundation models, agents & memory, recommendation/ranking, advertising, auctions & mechanism design, retrieval/IR, and games/game-theoretic agents. They span submissions of **2026-12-14 → 2026-12-16** (freshest visible submission 2026-12-16T03:33Z, 2612.25824). Every entry was checked against the whole `wiki/` (11,540 distinct `YYMM.NNNNN` IDs) by base ID: none appears in an earlier report.

Two honest gaps are recorded rather than papered over:

- **CTR: 10th consecutive dry report.** `all:"click-through rate"`, `all:"CTR prediction"`, `all:"conversion rate prediction"`, `all:"ad ranking"` and `all:"auto-bidding"` return **zero** hits in the 13–16 Dec window. The freshest dedicated CTR work remains in-wiki: [[synthesis/2026-12-08/arxiv-ai-search|DNA `2611.25659`]] (2026-11-19, Alibaba/Taobao) and `2612.05056` (2026-12-03). **CaVE** (§1.2) is heterogeneous *conversion* ranking, not a click model; **GameHook** (§2.1) is advertising creative generation, not CTR prediction.
- **Sequential modeling is thin and architectural, not sequential-recommendation.** No new dedicated sequential-recommendation paper landed in this window (`all:"sequential recommendation"` sweep: 0 new hits; freshest remains in-wiki `2612.14596`, 9 Dec). The closest new sequential-adjacent item is **GCR** (§1.1), which turns slate ranking into autoregressive, request-level sequential construction.

## Summary table

| # | Lane | Paper | Institution | One-line |
|---|------|-------|-------------|----------|
| 1 | Rec / slate ranking | Generative Contextual Ranking (GCR) | Meta AI | Autoregressive request-level slate construction; ~10× serving throughput recovery, online A/B gains |
| 2 | Rec / conversion ranking | CaVE | Walmart Global Tech | Comparable-value MoE for heterogeneous conversion types; +0.48% 30-day lifetime revenue online |
| 3 | Advertising / games | Hook First, Play Real (GameHook) | USTC, Kuaishou, NUS | Personalized generative hooks + real gameplay footage; 14M-interaction reward model; online A/B gains |
| 4 | Advertising / auctions | Delegated Bidding | ANU, Yale, Wisconsin | Principals hire agents to bid under moral hazard; equilibrium existence and bid distortions |
| 5 | Auctions / online | Prophet Secretary with One Special Item | Nanjing University | Single-threshold Γ−O(1/n), optimal asymptotic Γopt≈0.72263538 via LP duality |
| 6 | Pricing / revenue mgmt | Envy-Free Pricing under Monotone Decay Valuations | Maastricht, Hamburg | Geometric envy-free pricing; FPTAS for continuous, exact pseudo-poly DP for discrete |
| 7 | IR / RAG survey | Form Bias in Information Retrieval and RAG | CUHK-Shenzhen | Organizes how retrievers reward presentation over content; mitigations and open problems |
| 8 | IR / LLM evaluation | Disagree to Deploy (DiscoRD) | Nanjing Univ., Shanghai AI Lab, Suzhou Lab | Retrieves *discordance* of similar past models for sparse LLM evaluation |
| 9 | IR / ranking | Are LLM Rankers Worth It? | University of Houston | Compact MiniLM rankers rival LLM rerankers when labels are obtainable; 2nd/50 in FinAgentBench |
| 10 | LLM agents / RSI | NavRSI | UCSB, UCSC, Emory, UPenn | Pareto-guided multi-objective harness self-improvement with evolving NavSkill base |
| 11 | LLM agents / post-training | Apriel Agent Preview | ServiceNow CoreAI | Gemma4-26B-A4B enterprise agent, ~12.5k GPU-hours, AutoSynthData + staged training, MIT weights |
| 12 | LLM RL / agents | Hindsight Process Reward Modeling (HPRM) | KAIST, Microsoft Research | One-forward-pass full-trajectory scoring token via modified attention mask; robust to reward overoptimization |
| 13 | LLM reasoning | SkipStop | UT Austin, Virginia Tech | Verifier-free self-distillation of whether/how long to think; 40% fewer tokens at near-equal accuracy |
| 14 | LLM interpretability | Do Loops Count as Reasoning Steps? | UIUC, Princeton | Loops mostly refine not change predictions; longer CoT beats extra loops at matched compute |
| 15 | LLM architecture | Knowing the Questions before the Exam | Huawei Technologies (Switzerland) | Question-first recall paradox in linear attention; LoRA induces selective memory beyond context window |
| 16 | LLM architecture | Towards Pretraining and Scaling Pure Boolean Language Models (BoolGPT) | Transfinis Quantum AI | LUT-4 Boolean-gate Transformer trunk, zero float weights; 20M tokens / 155M gates, −72.5% peak memory |
| 17 | Agent memory | My Mom Is Not Your Mom | Jar | Speaker-relative references cause false person merges in 3 memory systems; Graphiti +30.0 pts |
| 18 | Agents / fine-tuning | Model Specializer | Google | State-gated agentic system for domain experts; 76% runs improve, matches human ML expert configs |
| 19 | Games / RL | Pokemon Red multimodal JEPA | University of Trento, Amazon AGI | Frozen JEPA(pixels+RAM) beats DINOv3/scratch/fine-tune by 2–8× reward; diversity > expertise |
| 20 | Games / esports prediction | RAAP | HSE University, Ural Federal Univ. | Apex Legends fight prediction: event-aware correction + distilled TabM + confidence-gated wait policy |
| 21 | Games / self-play safety | PARRY (Playing the Long Game) | Meta FAIR, University of Washington | Online multi-turn adversarial self-play with non-interfering LoRA attacker; ASR −31 to −47 pts |
| 22 | Games / LLM negotiation | When Theory of Mind Becomes Bargaining Power | University of Groningen, NVIDIA Research | Shadow-agent Bayesian model selection; ToM-like profiles predict bargaining power in Colored Trails |

## Method

- **Source:** arXiv Export API, queried 2026-12-17 from 02:10 UTC. Per-category sweeps of `cs.IR` (120 returned), `cs.CL` (120), `cs.AI` (120), `cs.LG` (120), `cs.MA` (120), `cs.GT` (120), plus dated window queries `submittedDate:[202612151850 TO 202612170300]` for the six categories and targeted phrase lanes (`click-through rate` / `CTR prediction` / `conversion rate prediction`, `recommendation`, `sequential recommendation` / `sequential modeling` / `user behavior`, `advertising` / `ad auction` / `auto-bidding` / `bidding` / `auction`, `game`).
- **Window:** yesterday's report covered submissions up to 2026-12-15 18:57Z. This report picks up the **late 2026-12-15 batch and the partial 2026-12-16 batch**: 126 unique entries submitted 2026-12-15T18:44Z → 2026-12-16T03:33Z, all 126 new to the wiki. Targeted keyword sweeps also surfaced new Dec 14–15 items missed by the previous window (e.g. GameHook, Pokemon Red JEPA, ToM Bargaining, Delegated Bidding, PARRY, Are LLM Rankers Worth It?). Union pool 925 unique candidates (632 absent from the wiki at harvest; 381 submitted Dec 14+).
- **Dedupe:** base-ID dedupe against every `YYMM.NNNNN` string in `wiki/` (11,540 IDs). Selection prioritized domain coverage across rec/ads/CTR/sequential/LLM/games and substantive abstracts, not venue prestige.
- **Affiliations:** taken from the arXiv HTML author blocks; for nine papers whose HTML title page lacked a readable author-affiliation block (NavRSI, Apriel Agent Preview, Model Specializer, BoolGPT, Delegated Bidding, Skill Gap Training Recommendation, AgentOrdeal, Knowing the Questions before the Exam, Form Bias), from PDF page 1. Where the PDF prints no affiliation (AgentOrdeal), the report says **not printed on arXiv** rather than inferring one. Affiliations were never inferred from email domains.
- **Abstracts** are verbatim from the Export API (LaTeX→Unicode as returned, whitespace normalized only). **All metrics are author-reported**; no experiments were re-run and no full text was audited beyond HTML/PDF title pages.

---

## §1 Recommendation / Sequential Modeling / CTR


### 1.1 Generative Contextual Ranking: Request-Level Global Optimization of Recommendation Slates

**Authors:** Lawrence Liu, Wenjie Hu, Renjie Jiang, Bin Kuang, Xuezhu Tian, Li Yu, Bin Ren, Maggie Wu, Songbin Liu, Peng Wu, Linna Du, Tianqi Lu, Ziliang Zhao, Xuhang He, Yuting Zhang, Rui Li, Qunshu Zhang, Ji Liu
**Institution:** Meta AI, Menlo Park, USA
**arXiv:** [2612.25623](https://arxiv.org/abs/2612.25623) · cs.IR, cs.LG · 2026-12-15

> Modern recommender systems typically score user-item pairs independently, even though users consume recommendations as ordered slates. This mismatch prevents rankers from modeling how an item's utility depends on earlier recommendations and can place redundant content close together, reducing diversity and degrading user experience. To solve this problem, we propose Generative Contextual Ranking (GCR), which replaces independent scoring with autoregressive, request-level slate construction. At each step, GCR selects an item conditioned on the user's history and the items already placed, capturing inter-item effects such as topical redundancy, complementarity and position dependence. GCR is a lightweight architectural change that can be inserted at any ranking stage without a full-stack rewrite. Its principal cost is the serving overhead of autoregressive decoding, which we offset with a set of serving optimizations that improve throughput by approximately 10x. Experiments on a large-scale short-form video platform and on a public benchmark demonstrate GCR can improve offline prediction quality and deliver statistically significant online gains.

**Key innovations**
- Replaces independent user-item scoring with **autoregressive, request-level slate construction**: at each step an item is selected conditioned on the user's history *and the items already placed*, explicitly modeling redundancy, complementarity, and position dependence.
- Designed as a lightweight architectural change that can be inserted at any ranking stage without a full-stack rewrite; the main cost is autoregressive decoding, offset by serving optimizations the authors report improve throughput by ~10×.
- Evaluated on a large-scale short-form video platform plus a public benchmark: improves offline prediction quality and delivers statistically significant online gains (no magnitudes given in the abstract).

### 1.2 CaVE: Comparable-Value Mixture-of-Experts for Ranking Heterogeneous Conversions

**Authors:** Keerthi Gopalakrishnan, Aysenur Inan, Abhinav Prakash, Yokila Arora, Sushant Kumar, Kannan Achan
**Institution:** Walmart Global Tech, Sunnyvale, CA, USA
**arXiv:** [2612.25649](https://arxiv.org/abs/2612.25649) · cs.IR · 2026-12-15

> A promotional slot often has to pick one action among unlike conversions: signing up for a subscription or credit product (binary), taking a delivery or completing transactions (counts), or redeeming cash rewards (continuous dollars). These labels do not share a relevance scale, and they are not worth the same. Standard learning-to-rank assumes they do, so richer label spaces produce more dispersed pairwise label differences and a shared optimizer can allocate capacity by label resolution rather than user affinity. Scalar per-type reweighting cannot compress that within-type dispersion. We formalize this as heterogeneous entity ranking and present CaVE, a comparable-value mixture-of-experts that makes expected-value ranking well-defined across types. CaVE maps each raw label to a common conversion event so per-type probabilities are comparable, pairs them with an externally estimated causal value term, and routes a shared expert pool with a type-conditioned gate so representations do not collapse. Two heads on the same representation give a controllable value-coverage choice. CaVE-M keeps value out of training, ranks by p*V at scoring, attains the highest value-weighted NDCG (0.762) and expected-value capture (0.870), and can retarget without retraining, but concentrates (coverage 0.332). CaVE-V folds value into training; it trades a little value quality (vNDCG 0.691) for broader coverage (0.622) and is what we deploy. In a large-scale online A/B test against a conversion-optimized production ranker, CaVE-V lifted 30-day customer lifetime revenue by 0.48%. High-value conversions rose, the low-value binary type fell, and click-through per user rose 16%, without collapsing onto a single type.

**Key innovations**
- Formalizes **heterogeneous entity ranking** when a promotional slot must choose among unlike conversions (binary signup, count-type delivery/transactions, continuous dollar rewards) whose labels share no relevance scale and differ in value; standard learning-to-rank disperses pairwise differences by label resolution, and scalar per-type reweighting cannot compress within-type dispersion.
- CaVE maps each raw label to a **common conversion event**, pairs per-type probabilities with an externally estimated causal value term, and routes a shared expert pool with a type-conditioned gate; two heads on the same representation give a controllable value-coverage choice.
- Author-reported offline: CaVE-M (rank by p·V at scoring) hits 0.762 value-weighted NDCG / 0.870 expected-value capture but 0.332 coverage; deployed CaVE-V folds value into training (0.691 vNDCG, 0.622 coverage). Online A/B vs a conversion-optimized production ranker: **+0.48% 30-day customer lifetime revenue**, high-value conversions up, low-value binary type down, clicks per user **+16%** without collapsing onto one type.

### CTR / sequential honest note
- **CTR:** no new dedicated click-through-rate / CTR-prediction paper (see §7 for query counts and the 10th-consecutive-dry statement). CaVE (§1.2) predicts comparable conversion values, not clicks.
- **Sequential recommendation:** no new dedicated paper; GCR (§1.1) is the nearest sequence-modeling-adjacent work (autoregressive slate construction at inference). The freshest sequential-recommendation paper remains in-wiki `2612.14596` (2026-12-09).

---

## §2 Advertising / Auctions / Mechanism Design


### 2.1 Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising (GameHook)

**Authors:** Ruoxuan Xia, Yiyan Xu, Xinting Hu, Xiaoyou Zhou, Jiayi Lyu, Haodong Chen, Wei Jiang, Jiaming Zhang, Liu Zhaojie, Wenwu Ou, Wenjie Wang, Fuli Feng
**Institution:** University of Science and Technology of China; Kuaishou Technology; National University of Singapore
**arXiv:** [2612.23903](https://arxiv.org/abs/2612.23903) · cs.CV, cs.IR · 2026-12-15
**Note:** Cross-lane: advertising × games × generative recommendation; the only advertising production-system paper in this window.

> Game video advertising plays an important role in attracting potential players on short-video platforms. Existing rule-based editing approaches preserve gameplay fidelity but offer limited personalization and diversity, whereas directly generating video ads may introduce hallucinated game visuals and mechanics, potentially misleading users. To balance these objectives, we introduce a hybrid generation paradigm that combines personalized generative hooks with authentic gameplay footage, enabling engaging, interest-aligned advertising without compromising gameplay fidelity. To achieve this, we propose GameHook, a hook-centric multi-agent framework that coordinates personalized hook generation and its seamless integration with authentic gameplay. Specifically, GameHook models user preferences at the group level and employs specialized agents to jointly plan ad narratives, generate and refine personalized hooks, and compose coherent audiovisual ads grounded in real gameplay. Furthermore, we develop a two-stage optimization strategy that combines supervised fine-tuning for personalized hook planning with reinforcement learning guided by a reward model trained on 14 million real-world user interaction records. Real-world online A/B experiments demonstrate significant improvements in advertising engagement and game participation, validating the effectiveness of GameHook at industrial scale.

**Key innovations**
- Targets a concrete advertising trade-off: rule-based game-ad editing preserves gameplay fidelity but limits personalization/diversity, while pure generation can hallucinate game visuals and mechanics and mislead users. The proposed **hybrid paradigm** pairs personalized generative hooks with authentic gameplay footage.
- **GameHook** is a hook-centric multi-agent framework: models user preferences at group level, then specialized agents plan ad narratives, generate/refine personalized hooks, and compose coherent audiovisual ads grounded in real gameplay.
- Two-stage optimization combines SFT for personalized hook planning with RL guided by a reward model trained on **14 million real-world user interaction records**; real-world online A/B experiments show significant improvements in advertising engagement and game participation (no headline numbers in abstract).

### 2.2 Delegated Bidding

**Authors:** Idione Meneghel, Larry Samuelson
**Institution:** Idione Meneghel — Australian National University (Research School of Economics); Larry Samuelson — Yale University / University of Wisconsin
**arXiv:** [2612.21464](https://arxiv.org/abs/2612.21464) · econ.TH · 2026-12-14
**Note:** Theoretical econ.TH paper (no experiments); directly relevant to agentic/proxy bidding and ad-auction delegation.

> We study a situation in which principals hire agents to bid in an auction. The principals must induce their agents to (unobservably) acquire costly information about the value of the object, and then appropriately condition their bids on this information. The principals thus face a competing-mechanisms problem with interdependent valuations among agents subject to moral hazard. We establish the existence of an equilibrium. We characterize the distortions induced in the agents' bids by the principals' efforts to reduce the agents' rents, identifying circumstances under which these distortions induce underbidding and overbidding.

**Key innovations**
- Studies principals who hire agents to bid in an auction: principals must induce agents to (unobservably) acquire costly information about the object's value and then condition bids appropriately.
- Formulates a **competing-mechanisms problem with interdependent valuations and moral hazard** among agents; establishes existence of an equilibrium.
- Characterizes distortions in agents' bids induced by principals' efforts to reduce agent rents, identifying circumstances under which these induce **underbidding or overbidding** — a mechanism-theory caution for delegated/proxy bidding.

### 2.3 Prophet Secretary with One Special Item

**Authors:** Shi Li, Zihao Liang, Jia Ye
**Institution:** School of Computer Science, Nanjing University, China
**arXiv:** [2612.24472](https://arxiv.org/abs/2612.24472) · cs.GT · 2026-12-15 · 48 pages

> We study the prophet secretary problem with $n$ i.i.d. ordinary items and one special item with a known deterministic value, all arriving in uniformly random order. This model differs from the i.i.d. setting by a single item, yet the strongest known upper bounds for prophet secretary come from instances of this form. For the bounded sparse regime, where ordinary values are bounded and exceed the special value with probability $O(1/n)$, we give an explicit single-threshold policy with competitive ratio $Γ-O(1/n)$, where $Γ\approx0.7222818$. Its analysis reduces, through a Bernoulli representation of the ordinary items, to a scalar inequality that we verify with computer assistance. Assuming only a positive finite expected maximum, we determine the optimal asymptotic competitive ratio $Γ^{\mathrm{opt}}$ of the model. Using LP duality, we show that two-threshold policies attain $Γ^{\mathrm{opt}}-o(1)$ uniformly over all inputs, and hard instances show that no online algorithm does better. We characterize $Γ^{\mathrm{opt}}$ by a variational formula, and computer-assisted bounds give $Γ^{\mathrm{opt}}\approx0.72263538$. Since the hard instances are prophet secretary instances, $Γ^{\mathrm{opt}}$ also bounds the competitive ratio for prophet secretary, and this upper bound lies below the earlier bound of $0.7235$.

**Key innovations**
- Solves the prophet-secretary variant with **n i.i.d. ordinary items plus one special item of known deterministic value** in uniformly random order — a single-item perturbation that nonetheless supplies the strongest known upper bounds for prophet secretary.
- In the bounded sparse regime (ordinary values exceed the special value with probability O(1/n)), an explicit **single-threshold policy** achieves $\Gamma - O(1/n)$ with $\Gamma \approx 0.7222818$; the analysis reduces via a Bernoulli representation to a scalar inequality verified by computer assistance.
- Assuming only positive finite expected maximum, determines the optimal asymptotic competitive ratio $\Gamma^{\mathrm{opt}} \approx 0.72263538$ via an LP-duality variational formula; **two-threshold policies** attain $\Gamma^{\mathrm{opt}}-o(1)$ uniformly, hard instances also upper-bound standard prophet secretary below the earlier 0.7235.

### 2.4 Envy-Free Pricing under Monotone Decay Valuations

**Authors:** Freija van Lent, Julian Golak, Alexander Grigoriev
**Institution:** Maastricht University (Department of Data Analytics and Digitalisation); University of Hamburg Business School
**arXiv:** [2612.24435](https://arxiv.org/abs/2612.24435) · cs.GT, cs.DS · 2026-12-15
**Note:** Revenue-management/pricing theory; relevant to ad-slot/pricing design rather than ranking systems.

> We study envy-free pricing with unit demand under a structured class of valuations in which each customer's value decreases monotonically with a one-dimensional parameter, such as distance or time. This monotone decay induces a natural geometric representation and yields strong structural properties of optimal solutions. We consider a model in which all customers share a preferred location and each customer's valuation decreases linearly with the Euclidean distance from it, where customers who value this location more are also more sensitive to distance. The operator assigns prices to locations and seeks an envy-free allocation that maximizes revenue under distance-uniform pricing. This setting can be interpreted geometrically, but also captures temporal decay models common in revenue management, where willingness to pay decreases over time. For the continuous uncapacitated variant, we show that optimal pricing curves are upper envelopes of the winners' envy-freeness thresholds and we obtain a fully polynomial-time approximation scheme based on dynamic programming. For the discrete variant, where locations have capacities induced by regular layouts, we obtain an exact pseudo-polynomial-time dynamic program. Finally, we establish a connection between the discrete model and lattice-based counting, linking feasible allocations to geometric properties of underlying seat arrangements. Our results highlight a structured subclass of envy-free pricing induced by one-dimensional monotone decay, in which strong geometric properties can be exploited algorithmically. While the precise complexity of this class remains open, our findings demonstrate that it admits efficient approximation and structured solution methods, unifying geometric and temporal interpretations within a common framework.

**Key innovations**
- Introduces a structured unit-demand envy-free pricing model where each customer's value decreases monotonically with a one-dimensional parameter (distance or time) — specifically linear Euclidean distance from a shared preferred location, with higher-valuation customers more distance-sensitive. Also captures temporal decay in revenue management.
- Continuous uncapacitated variant: optimal pricing curves are **upper envelopes of the winners' envy-freeness thresholds**, yielding an FPTAS based on dynamic programming.
- Discrete capacitated variant (capacities from regular layouts): exact pseudo-polynomial-time DP and a connection to lattice-based counting / seat arrangements; exact complexity remains open. No experiments.

**Honest note on ads systems:** this window has one production-adjacent advertising paper (GameHook, §2.1) and three auction/mechanism/pricing papers (§2.2–§2.4), plus game-theory and robust-allocation one-liners (§8). There is **no new ad-ranking, auto-bidding, or pacing system paper**; ad-auction/CTR-adjacent work is mechanism theory and revenue management, not serving infrastructure.

---

## §3 Search / Retrieval / Ranking and IR


### 3.1 Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges

**Authors:** Peichun Hua
**Institution:** The Chinese University of Hong Kong, Shenzhen (single author)
**arXiv:** [2612.24877](https://arxiv.org/abs/2612.24877) · cs.IR · 2026-12-15 · Accepted by AAAI 2027 Workshop on New Frontiers in Information Retrieval (FrontierIR)
**Note:** Single-author survey; no new experiments or headline numbers — included as the IR/RAG framing piece for this window.

> Retrievers decide which documents reach a user or a language model in search and retrieval-augmented generation (RAG). A growing body of work shows that retrievers also score documents by how they are written or presented, a tendency we call form bias. They may favor model-generated text over human text, short passages over long ones, evidence placed early in a document, literal term overlap, and particular surface formats. These preferences propagate downstream: they shape which sources a generator reads and cites, how much human-written content remains visible as generated pages enter the corpus, and what an evaluation concludes about a system. Although the empirical evidence is extensive, it remains scattered across studies that test isolated signals on different corpora and metrics, while rewriting a page with a language model simultaneously alters its provenance, length, style, and fluency. This survey organizes the literature by the manipulated signal, the pipeline stage that responds to it, and the outcome used to establish bias. We review evidence for each preference across model families, compare competing causal accounts, show that exposure, ranking quality, citations, and answer accuracy can diverge, and organize mitigations by their point of intervention. We conclude with open problems that existing work has not resolved, including retrievers retrained on polluted corpora, multi-step retrieval agents, adaptive content producers, and what a fair retriever should normatively prefer. A continuously maintained paper list is available at https://github.com/sarendis56/Awesome-Form-Bias-IR-RAG.

**Key innovations**
- Names and surveys **form bias**: retriever preferences for how documents are written/presented (model-generated vs human text, short vs long passages, early-positioned evidence, literal term overlap, surface formats) that propagate into citations, exposure, and evaluation conclusions.
- Organizes scattered evidence by **manipulated signal × pipeline stage × outcome**; compares competing causal accounts (e.g., rewriting simultaneously changes provenance, length, style, fluency) and shows exposure, ranking quality, citations, and answer accuracy can diverge.
- Maps mitigations by intervention point; flags open problems including retrievers retrained on polluted corpora, multi-step retrieval agents, adaptive content producers, and what a fair retriever should normatively prefer. Accepted to the AAAI 2027 Workshop on New Frontiers in IR.

### 3.2 Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs (DiscoRD)

**Authors:** Yanchao Li, Jiaqing Xie, Yusu Zhang, Yi Ban, Ben Gao, xin chen, Bo Chen, Tianfan Fu, Zhongyu Huang
**Institution:** Nanjing University; Shanghai Artificial Intelligence Laboratory; Suzhou Laboratory
**arXiv:** [2612.25779](https://arxiv.org/abs/2612.25779) · cs.IR, cs.CL, cs.LG · 2026-12-16

> Evaluating every new LLM on every benchmark is costly. Sparse evaluation instead estimates a model's full score from a few answers, learning from public leaderboard records of past models. These estimates lean towards past models and underestimate strong new models in particular. We trace this bias to retrieving the scores of similar past models, and show theoretically and empirically that retrieving their corrections, or discordance, reduces it. We propose DiscoRD (Discordance Retrieval for Deployment), a framework that reads these records as an evaluation memory and learns how far to trust the discordance of similar past models. Across the Open LLM Leaderboard, WILD, DataDecide and AlpacaEval benchmark collections, DiscoRD is more accurate than the baselines in nearly all settings and ranks strong models more reliably. Trusting discordance also improves some other published methods. We also find that combining methods that choose their own questions costs several times the reported budget, while DiscoRD is more accurate at equal cost. These results show that public leaderboards can serve as an evaluation memory, where discordance helps sparse evaluation recognise models that move beyond the past. Code is available at https://github.com/LiZaiyuan0619/DiscoRD.

**Key innovations**
- Sparse LLM evaluation from public leaderboard records: traces the lean-toward-past-models bias to **retrieving the scores of similar past models**, and shows theoretically and empirically that retrieving their **corrections (discordance)** reduces it.
- Treats leaderboard records as an **evaluation memory** and learns how far to trust the discordance of similar past models; across the Open LLM Leaderboard, WILD, DataDecide, and AlpacaEval collections, DiscoRD is more accurate than baselines in nearly all settings and more reliably ranks strong new models.
- Shows that combining question-selection methods can cost several times the reported budget, while DiscoRD is more accurate at equal cost; trusting discordance also improves some other published methods. Code released.

### 3.3 Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval Tasks

**Authors:** Yuzhen Hu, Duy Tuong Phuoc Pham, Kikwang Kim
**Institution:** Department of Electrical and Computer Engineering, University of Houston, TX, USA
**arXiv:** [2612.23681](https://arxiv.org/abs/2612.23681) · cs.IR · 2026-12-15 · 2nd place (of 50 teams), ACM ICAIF 2025 Agentic Retrieval Grand Challenge

> Large language models (LLMs) offer flexible relevance ranking but impose substantial inference costs. Is this cost justified, or can supervised learning offer a more economical alternative? We study two financial retrieval settings. On FiQA, an open-corpus benchmark, fine-tuning a compact MiniLM reranker yields limited gains over its pretrained starting point (at most 0.351 versus 0.347 nDCG@10), consistent with limits on both evidence accessibility and supervision: a quarter of test queries have no labeled relevant passage among their BM25 top-100 candidates, and 98.7% of those candidates are unlabeled. PRISM, a published LLM pipeline, derives most of its FiQA gain from a stronger retriever (OpenAI text embeddings) rather than GPT-5 reranking. On FinAgentBench, where the search is confined to a single filing and experts label every passage, our three-model MiniLM pipeline placed second among 50 teams (0.723 nDCG@5), above PRISM (0.712), with deterministic rankings and without its $0.146 per-query API cost. These findings suggest that the value of LLM-based ranking depends on evidence accessibility and supervision quality: when reliable labels are obtainable, learning relevance offline can offer a competitive alternative to costly query-time reasoning. Code for our FinAgentBench pipeline is available at https://github.com/hutuhehe/icaif25-agentic-retrieval-pipeline

**Key innovations**
- Asks when LLM relevance ranking is worth its inference cost vs compact supervised rerankers. On **FiQA**, fine-tuning MiniLM yields limited gains over its pretrained start (at most 0.351 vs 0.347 nDCG@10): 25% of test queries have no labeled relevant passage among BM25 top-100 and 98.7% of candidates are unlabeled; PRISM's FiQA gain comes mostly from a stronger retriever, not GPT-5 reranking.
- On **FinAgentBench** (single filing, every passage expert-labeled), a three-model MiniLM pipeline places **2nd of 50 teams** (0.723 nDCG@5), above PRISM (0.712), with deterministic rankings and without its $0.146/query API cost.
- Takeaway: the value of LLM rankers depends on **evidence accessibility and supervision quality** when reliable labels are obtainable, offline learned relevance is a competitive alternative to query-time reasoning.

**Honest note on retrieval:** three IR papers in this window span survey (Form Bias), evaluation (DiscoRD), and practical reranking economics (Are LLM Rankers Worth It?); **no new embedding model or retriever architecture** was featured. One-liners include a domain-specific Turkish legal retrieval benchmark (§8).

---

## §4 LLMs and Foundation Models


### 4.1 NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

**Authors:** Chengzhi Liu, Zhuo Liu, Yichen Guo, Yanqing Liu, Yuxiang Lai, Zhen Zhang, Xin Yu, Yuzhe Yang, Xin Eric Wang
**Institution:** University of California, Santa Barbara; University of California, Santa Cruz; Emory University; University of Pennsylvania
**arXiv:** [2612.25663](https://arxiv.org/abs/2612.25663) · cs.AI, cs.CL · 2026-12-16

> Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.

**Key innovations**
- Frames agent recursive self-improvement as **multi-objective harness optimization without weight updates**, balancing task utility, safety, token consumption, and tool-call cost; asks whether existing Agent RSI identifies the right direction and can reliably modify the harness.
- **NavRSI** is a closed-loop framework using an evolving **Pareto frontier** to dynamically guide search toward underperforming objectives and under-covered trade-off regions; **NavSkill**, a lightweight evolving skill base, distills per-objective success/failure experience into targeted hook modifications that preserve previous gains.
- Across 4 agent benchmarks and 5 backbone models at matched optimization token budgets, reports better best-harness overall score and Pareto hypervolume than representative baselines, with cross-benchmark generalization and robustness to alternative proposers/harnesses (no numbers in abstract).

### 4.2 Apriel Agent Preview: Efficient Post-Training for Enterprise Agents

**Authors:** Shruthan Radhakrishna, Esakkivel Esakkiraja, Masoud Hashemi, Khalil Slimi, Akintunde Oladipo, Pulkit Pattnaik, Kelechi Ogueji, Jagath Sai Narayana Kakaraparty, Shashank Maiya, Saloni Mittal, Avi Bhattacharya, Dhruv Jhamb, Sagar Davasam, Aman Tiwari, Akshay Kalkunte, Jash Shah, Tara Bogavelli, Hoang Nguyen, Nishanth Madhusudhan, Vishal Juneja, Anusha Nadigepu, Graciella Hu, Sai Rajeswar Mudumba, Nitin Aggarwal, Sridhar Krishna Nemala, Srinivas Sunkara
**Institution:** ServiceNow CoreAI
**arXiv:** [2612.25636](https://arxiv.org/abs/2612.25636) · cs.AI, cs.LG · 2026-12-15

> We introduce Apriel Agent Preview, an open-weight enterprise agent post-trained from google/gemma4-26B-A4B-it. Our post-training recipe strengthens enterprise performance on a modest compute budget (approximately 12,500 GPU-hours) while retaining the base model's broader capabilities. Our approach focuses on choosing the right tasks and maximizing their supervision signal. We use AutoSynthData, an agentic task generation pipeline that creates verifiable problems targeting specific capability gaps, prioritizing tasks with controlled difficulty to maximize the learnable signals. Using tasks with different difficulties, we stage training so that harder and more specialized tasks build on a shared foundation. Distillation and merging then combine specialist improvements into one model. Apriel Agent outperforms Gemma on single- and cross-application workflows, policy-governed customer service, knowledge-grounded technical support, and spreadsheet analysis. Across workflow automation, enterprise operations, and customer service benchmarks, it surpasses both a peer-sized and a much larger Western open-weight model while retaining Gemma's broader capabilities on control evaluations. We release the model weights under the MIT license alongside an interactive playground for testing Apriel Agent on enterprise applications.

**Key innovations**
- Open-weight enterprise agent post-trained from `google/gemma4-26B-A4B-it` on a modest (~12,500 GPU-hour) compute budget while retaining the base model's broader capabilities; weights released under MIT with an interactive playground.
- **AutoSynthData** agentic task-generation pipeline creates verifiable problems targeting specific capability gaps, prioritizing controlled difficulty; staged training builds harder/specialized tasks on a shared foundation, then distillation and merging consolidate specialist improvements into one model.
- Reports gains over Gemma on single- and cross-application workflows, policy-governed customer service, knowledge-grounded technical support, and spreadsheet analysis, surpassing a peer-sized and a much larger Western open-weight model on workflow automation/enterprise operations/customer-service benchmarks while preserving control-evaluation capability.

### 4.3 Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents

**Authors:** Woogyeol Jin, Juyong Lee, Zhiyuan He, Yuqing Yang, Kimin Lee
**Institution:** KAIST; Microsoft Research
**arXiv:** [2612.25436](https://arxiv.org/abs/2612.25436) · cs.LG, cs.CL · 2026-12-15 · 25 pages, 10 figures, 16 tables

> Process reward models (PRMs) are commonly employed to provide step-level rewards for training multi-turn LLM agents with reinforcement learning (RL). In this work, we show that process rewards are more effective for RL when labeled in hindsight by observing the full trajectory, including how it unfolds after the current step. However, prior PRM approaches observe only part of the trajectory or read it in the reverse direction, creating a mismatch between how the trajectory is observed when assigning labels and how the PRM reads it, which makes it hard to leverage such labels effectively. To address this, we propose the Hindsight Process Reward Model (HPRM), which resolves this mismatch efficiently by letting the scoring token at each step read the entire trajectory as the labeler does within a single forward pass via a modified attention mask. Across various agentic domains and model backbones, HPRM improves label prediction over other PRM approaches, provides a more effective reward signal for RL, and is more robust to reward overoptimization.

**Key innovations**
- Diagnoses a label–read mismatch in prior PRMs: process rewards are more effective for RL when labeled in hindsight from the full trajectory, but prior PRMs read only part of the trajectory or read it in reverse.
- **HPRM** lets the scoring token at each step read the **entire trajectory in a single forward pass via a modified attention mask**, matching how the labeler observes the trajectory.
- Across agentic domains and backbones, improves label prediction over other PRM approaches, provides a more effective RL reward signal, and is more robust to reward overoptimization (no headline numbers in abstract).

### 4.4 SkipStop: Self-Distilling Whether and How Long to Think without a Verifier

**Authors:** Lang Lin, Xinyang Liu, Chengzhong Wang, Tianyu Chen, Shengwei An, Mingyuan Zhou
**Institution:** The University of Texas at Austin; Virginia Tech
**arXiv:** [2612.25461](https://arxiv.org/abs/2612.25461) · cs.CL, cs.AI, cs.LG · 2026-12-15 · 22 pages, 3 figures, 11 tables

> Hybrid reasoning models leave it to the user whether to think, and once thinking, they often think far longer than a problem requires. Existing methods learn the choice by reinforcement learning against a verifier of final answers, which scores only complete responses and must be built for each domain. We observe that the model can supervise itself: thinking that leaves its answer distribution unchanged cannot change its expected accuracy, so a frozen copy of the model can act as a teacher that tells, without reference answers, whether to think and where in the thinking the answer settles. We introduce SkipStop, which treats the thinking length as a stopping time and learns it by self-distillation from this teacher: a cross-entropy loss fits the probability of not thinking to a soft label, a survival loss places the end of the thinking at the settled point, and two on-policy KL losses distill the teacher's answers after thinking into the no-think responses and keep the thinking close to the teacher. Trained jointly on mathematics, code, science, and function calling, a single model generates 40% fewer tokens than thinking mode at nearly the same accuracy, a larger saving than that of any baseline within one point of it, and halves the wait for an answer on easy problems. In multi-turn code and tool use, only SkipStop saves more than 20% of the thinking tokens on every test while staying within 3 points of thinking mode.

**Key innovations**
- Removes the need for an external verifier: a frozen copy of the model acts as its own teacher, telling **without reference answers** whether to think and where in the thinking the answer settles (thinking that leaves the answer distribution unchanged cannot change expected accuracy).
- Treats thinking length as a **stopping time** learned by self-distillation: cross-entropy fits probability of not thinking to a soft label, a survival loss ends thinking at the settled point, and two on-policy KL losses distill teacher answers after thinking into no-think responses and keep thinking close to the teacher.
- Jointly trained on math/code/science/function calling: single model generates **40% fewer tokens** than thinking mode at nearly the same accuracy and halves wait on easy problems; in multi-turn code/tool use only SkipStop saves >20% thinking tokens on every test while staying within 3 points of thinking mode.

### 4.5 Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models

**Authors:** Siqi Zhu, Zhanyang Jin, Suozhi Huang, Jiaxuan You
**Institution:** University of Illinois Urbana-Champaign; Princeton University
**arXiv:** [2612.25599](https://arxiv.org/abs/2612.25599) · cs.LG, cs.AI · 2026-12-15

> Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. What does each loop compute in a pretrained language model? We examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. We find that loops do not generally correspond one-to-one to reasoning steps. A later loop refines an existing prediction far more often than it changes it: in every model it keeps the top-ranked token and raises its probability for 42\% to 68\% of generated tokens and replaces it for 3\% to 22\%. Gains in reasoning accuracy saturate near the default loop count, and the most likely next token stabilizes whether the hidden state converges, drifts, or cycles. Late loops still build representations for later tokens, which non-looped models build in their early layers. In our experiments, extending a chain of thought (CoT) raises reasoning accuracy more than adding loops at matched compute. Recurrence remains effective when reasoning length is constrained, and it allows the model to generate fewer tokens without losing accuracy. As predictions stabilize early, speculative decoding from early loops reduces latency, and cross-loop KV sharing increases throughput under a memory limit.

**Key innovations**
- Mechanistic study of open-weight looped LMs: loops do **not** correspond one-to-one to reasoning steps; later loops refine an existing prediction far more often than changing it (keep top token and raise its probability for 42–68% of generated tokens; replace it for 3–22%).
- Reasoning-accuracy gains saturate near the default loop count and the most likely next token stabilizes whether hidden states converge, drift, or cycle; late loops still build representations for later tokens that non-looped models build in early layers.
- At matched compute, extending a chain of thought raises accuracy more than adding loops; recurrence still helps when reasoning length is constrained and enables fewer tokens. Practical offshoots: speculative decoding from early loops reduces latency, and cross-loop KV sharing increases throughput under a memory limit.

### 4.6 Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers

**Authors:** Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang, Lukas Cavigelli
**Institution:** Computing Systems Laboratory, Huawei Technologies, Switzerland
**arXiv:** [2612.25687](https://arxiv.org/abs/2612.25687) · cs.CL, cs.AI, cs.LG · 2026-12-16 · Accepted at SLM-Agents: 1st Workshop on SLMs for Agentic Systems, NeurIPS 2026. 10 pages, 9 figures, 2 tables

> Linear-attention language models compress their input into a fixed-size state and while processing tokens must decide what information to retain. Such compressed attention models are particularly attractive for long form generation as in agentic workloads. An advance hint or question, as is available in many practical agentic tasks, should facilitate this selection. We test this hypothesis on multi-document question answering by placing the question before or after contexts containing relevant and irrelevant information. Contrary to expectation, both a recurrent model (RWKV-7 7.2B) and a hybrid model (Qwen3.5 0.8B) recall less when the question appears first. Low-rank adaptation on question-first data reverses this result, enabling selective retention at lengths far beyond fine-tuning and even beyond the pretrained context window. Fine-tuning makes state writing, erasing, and decay depend on question relevance, a behavior we call selective memory. Varying question reliability during training controls the trade-off between selectivity and breadth. Thus, linear-attention architectures support selective memory, but targeted adaptation is required to enable it.

**Key innovations**
- Tests whether knowing the question in advance helps linear-attention models retain relevant context in multi-document QA: contrary to expectation, both RWKV-7 7.2B and hybrid Qwen3.5 0.8B **recall less when the question appears first**.
- Low-rank adaptation on question-first data reverses the result, enabling selective retention at lengths far beyond fine-tuning and even beyond the pretrained context window.
- Fine-tuning makes state writing, erasing, and decay depend on question relevance (**selective memory**); varying question reliability during training controls the selectivity–breadth trade-off. NeurIPS 2026 SLM-Agents workshop.

### 4.7 Towards Pretraining and Scaling Pure Boolean Language Models (BoolGPT)

**Authors:** Huzi Cheng, Jiachen Zhao
**Institution:** Transfinis Quantum AI
**arXiv:** [2612.25444](https://arxiv.org/abs/2612.25444) · cs.AI, cs.CL · 2026-12-15

> Language models normally store real-valued weight matrices in every layer and update them by gradient descent. Training a Boolean logic circuit instead requires choosing the input wires and truth table of each gate while earlier layers are also changing. We ask whether next-token prediction can guide these discrete choices directly, without keeping a floating-point copy of the gate parameters. We introduce BoolGPT, an autoregressive language model whose Transformer trunk replaces all dense linear layers with four-input Boolean gates (LUT-4) and runs with multiplier-free integer and bitwise operations. During training, one backward pass propagates approximate gradients across layer activations, while each layer accumulates evidence across token chunks to rewire gates and update truth tables in place and the trunk itself contains zero trainable floating-point parameters. Pretraining from scratch on FineWeb up to 20M tokens and 155M gates, BoolGPT scales consistently with both data and circuit size, with learned gates substantially outperforming frozen-circuit baselines, especially at larger scales. Compared to floating-point training, BoolGPT surpasses standard SGD entirely and Adam in early stages, while cutting peak training memory by 72.5% to 4.18 GiB at 155M gates. Together, these results take a step toward pretraining and scaling pure Boolean language models directly in discrete logic, without floating-point weights.

**Key innovations**
- **BoolGPT** replaces every dense linear layer in the Transformer trunk with four-input Boolean gates (LUT-4) and runs on multiplier-free integer/bitwise operations; the trunk contains **zero trainable floating-point parameters**.
- Training propagates approximate gradients across layer activations while each layer accumulates evidence across token chunks to rewire gates and update truth tables in place.
- Pretraining from scratch on FineWeb up to 20M tokens and 155M gates: scales with data and circuit size, learned gates substantially beat frozen-circuit baselines (especially at larger scale), surpasses SGD entirely and Adam in early stages, and cuts peak training memory **72.5% to 4.18 GiB** at 155M gates vs floating-point training.

**Honest note on LLMs:** the window's LLM work concentrates on post-training and inference-time control (HPRM, SkipStop, NavRSI, Apriel, selective memory) and architecture mechanics (looped recurrence, Boolean gates). One-liner adds a multi-LoRA serving-baseline audit (§8).

---

## §5 Agents, Memory and Evaluation


### 5.1 My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory

**Authors:** Ali Rahbar
**Institution:** Jar (single author)
**arXiv:** [2612.25673](https://arxiv.org/abs/2612.25673) · cs.CL, cs.AI · 2026-12-16 · 16 pages, 11 tables. Code and data: https://github.com/jarkeeper/my-mom-is-not-your-mom

> Memory systems for assistants extract facts about people from conversations, and many of the words that pick out those people take their referent from the speaker: "my mom is a nurse", said by two people, is two facts about two women. We ask whether memory systems keep such referents apart. In 50,793 annotated person mentions from a television corpus, 63.6% are first or second person, and grouping "my" plus a relational noun by the phrase alone puts the same person in only 14.5% of grouped pairs. We then build a preregistered benchmark of 120 paired two-speaker histories in which each speaker's same-relation referent gets two attributes, once in speaker-relative wording ("my brother") and once in an explicit twin ("Kira's brother"). We run three open-source memory systems under one shared-transcript protocol and one fixed reader, read what each system stores, and score the answers. All three systems store more merged or misfiled facts under the relative wording. Graphiti does so in 39 of 120 relative histories against 3 of 120 explicit (+30.0 points, 95% interval +21.7 to +39.2), 33 against 3 counting merges alone, and answers with the other person's value in 24 against 2; Cognee's write-error difference is +13.3 points and Mem0's +6.7. A post hoc check that removes one known false-positive pattern of our store reader leaves Graphiti at 29 against 0. The reader alone, given the whole history, also gives the other person's value (8 against 0). The explicit twin adds names as well as removing the possessive, so the effect belongs to the whole wording change. We release the generator, the frozen sets, the scorers, every model output the tables are computed from, and a ledger of every paid call.

**Key innovations**
- Shows speaker-relative references break assistant memory: in 50,793 annotated person mentions from a TV corpus, 63.6% are first/second person, and grouping "my" + relational noun by phrase alone puts the same person together in only **14.5%** of grouped pairs.
- Builds a preregistered benchmark of 120 paired two-speaker histories where each speaker's same-relation referent gets attributes once via speaker-relative wording ("my brother") and once via an explicit twin ("Kira's brother"); runs three open-source memory systems under one transcript protocol and fixed reader.
- All three store more merged/misfiled facts under relative wording: Graphiti 39/120 vs 3/120 (**+30.0 pts**, 95% CI +21.7 to +39.2; 24 vs 2 wrong-person answers), Cognee +13.3 pts, Mem0 +6.7 pts. The reader alone also errs (8 vs 0); authors note the wording change adds names as well as removing the possessive. Releases generator, sets, scorers, outputs, and paid-call ledger.

### 5.2 Model Specializer: An Agentic System to Democratize LLM Fine-Tuning

**Authors:** Chufan Gao, Timo Kohlberger, Tiffany Chen, Maddie Traverse, Fayaz Jamil, Liron Yatziv, Dave Steiner, Mike Schaekermann, Yun Liu, Tiya Tiyasirichokchai, Shravya Shetty, Kavi Goel, Dale Webster, Avinatan Hassadim, Yossi Matias, Katherine Chou, Quang Duong, Daniel Golden, Peggy Bui
**Institution:** Google
**arXiv:** [2612.25603](https://arxiv.org/abs/2612.25603) · cs.AI · 2026-12-15

> Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise to train and evaluate models. Beyond configuring fine-tuning, there are critical machine learning methodological design decisions that existing low-code solutions do not address, such as selecting appropriate data splits, metrics, and optimization strategies. To study whether an agentic system can make this process both accessible and methodologically sound, we developed Model Specializer, an agentic system that enables domain experts to specialize LLMs on their own data through natural language interaction. Operating through state-gated verification steps, the system automates data analysis, partitioning, metric selection, and baseline evaluation before routing to Supervised Fine-Tuning (SFT) or Automated Prompt Optimization (APO). We evaluate across 14 datasets spanning biosciences, clinical medicine, online safety, and more, adapting both API-based and open-weight models. Under stress testing with 150 adversarial simulated-user runs, built-in preconditions block unsound requests while response auditing cuts failures from 15% to 5%. Across 50 runs on 5 primary tasks, the system improves held-out performance in 76% of runs. Open models gain 11.7 percentage points on average and API-based models gain 7.5, matching human ML expert configurations in controlled sweeps. Taken together, these results in a simplified simulated environment show that verification-guided agents can outperform naive baselines and match human ML expert setups--establishing a foundation for scaling to more complex workflows and empowering domain experts to train effective models at scale.

**Key innovations**
- Agentic system that lets domain experts specialize LLMs on their own data through natural-language interaction, addressing methodological decisions low-code tools omit (data splits, metrics, optimization strategy).
- Runs through **state-gated verification steps**: automates data analysis, partitioning, metric selection, and baseline evaluation before routing to Supervised Fine-Tuning (SFT) or Automated Prompt Optimization (APO).
- Evaluated on 14 datasets (biosciences, clinical medicine, online safety, more) with API-based and open-weight models: in 150 adversarial simulated-user runs built-in preconditions block unsound requests and response auditing cuts failures 15%→5%; across 50 runs on 5 primary tasks held-out performance improves in **76%** of runs (+11.7 pp average open, +7.5 pp API), matching human ML expert configurations in controlled sweeps (simplified simulated environment).

**Honest note on agents:** both papers concern reliability of applied LLM systems — referent correctness in long-term memory and verification-gated domain fine-tuning — rather than new agent scaffolds. One-liner AgentOrdeal (§8) adds a reproducible security benchmark.

---

## §6 Games and Game-Theoretic Agents


### 6.1 From Offline Trajectories to Online Adaptation: A Multimodal JEPA Pretraining Study on Pokemon Red

**Authors:** Stefano Campese, Alessandro Moschitti
**Institution:** University of Trento; Amazon AGI
**arXiv:** [2612.24160](https://arxiv.org/abs/2612.24160) · cs.LG, cs.AI, cs.CV · 2026-12-15 · 10 pages, 2 figures. Accepted at the ICML 2026 Workshop on Decision-Making from Offline Datasets to Online Adaptation: Black-Box Optimization to Reinforcement L

> We study self-supervised pretraining for reinforcement learning in a long-horizon, partially-observable environment (Pokemon Red). A multimodal JEPA encoder fusing pixels and game RAM is pretrained on offline trajectories and used as a frozen feature extractor for downstream PPO. On 48 held-out starting states never seen during training, frozen JEPA outperforms generic vision pretraining (DINOv3), random initialization, and full-encoder fine-tuning by 2--8$\times$ in cumulative reward. Initializing JEPA from DINOv3 weights yields OOD performance comparable in mean to end-to-end DreamerV3 ($4.48 \pm 0.15$ vs $4.19 \pm 0.80$), with $\sim 5\times$ lower cross-seed standard deviation, indicating substantially higher reproducibility under a simpler two-stage pipeline. Linear probes show fine-tuning catastrophically degrades the pretrained representation: event-progression MSE rises $3.7\times$ while map and party-HP probes lose 5--68\%. A data ablation reveals that data diversity matters more than data expertise: trajectories collected by a biased-random policy from diverse starting states yield strictly better pretraining data than trajectories from a trained expert policy on the same start distribution.

**Key innovations**
- Pretrains a multimodal **JEPA encoder fusing pixels and game RAM** on offline trajectories for long-horizon partially observable Pokemon Red, then uses it as a frozen feature extractor for downstream PPO.
- On 48 held-out starting states, frozen JEPA beats DINOv3, random init, and full-encoder fine-tuning by **2–8× cumulative reward**; initializing from DINOv3 yields OOD mean comparable to DreamerV3 (4.48±0.15 vs 4.19±0.80) with ~5× lower cross-seed standard deviation.
- Fine-tuning catastrophically degrades the pretrained representation (event-progression MSE 3.7×; map/party-HP probes lose 5–68%); data ablation shows **diversity matters more than expertise** (biased-random policy over diverse start states beats a trained expert policy on the same starts). ICML 2026 workshop.

### 6.2 RAAP: A Resource-Aware Adaptive Prediction System for Event-Structured Dynamic Interactions — Evidence from Battle-Royale Fight Prediction

**Authors:** Minxing Wang, Pavel Braslavski, Dmitry I. Ignatov
**Institution:** HSE University, Moscow; Ural Federal University, Yekaterinburg
**arXiv:** [2612.25746](https://arxiv.org/abs/2612.25746) · stat.AP, cs.AI, cs.LG · 2026-12-16 · 49 pages, 5 figures, 18 tables

> Event-structured dynamic interactions--focal interactions repeatedly perturbed by external events--pose a system problem: represent the perturbation, deploy cheaply, and decide when another observation is worth its wait. We present RAAP, evaluated on Apex Legends Global Series battle-royale fight prediction: an open setting with directional third-party intervention and informative censoring. Stage I introduces R2e, an event-aware log-odds correction on the focal bilateral predictor that adds about +0.014 AUC on HGB, where static third-party features are not established. Stage II distils an R2e-corrected TabICLv2 teacher into 32-dimensional TabM students; at $k=4$ it matches the teacher (AUC 0.9200 vs 0.9198; Brier 0.1138 vs 0.1143), non-inferior within margins of AUC 0.005 and Brier 0.003. Stage III uses a confidence-gated policy with a continuation guardrail under a Brier-equivalent waiting penalty. At $λ=0.0025$, $J=0.0160$ and $0.0196$ on Storm Point and E-District (+0.0047/+0.0047 over fixed $k=12$); at $λ=0.005$, $0.0084$ and $0.0099$ (+0.0144/+0.0119). Over the $λ$ grid (0.0005-0.01), paired 95% intervals exclude zero against $k=12$ at 17/20 (Storm Point) and 19/20 (E-District), and against $k=8$ at 20/20 on both maps. A confidence-only ablation is within 0.0008/0.0002 in $J$, identifying the confidence margin as first-order; the continuation term is a guardrail and router. A sealed 366-game holdout confirms the R2e gain, capability transfer, and Stage III frontier.

**Key innovations**
- Frames event-structured dynamic interactions (repeated focal interactions perturbed by external events) as a system problem: represent the perturbation, deploy cheaply, and decide when another observation is worth its wait; evaluates on Apex Legends Global Series battle-royale fight prediction with directional third-party intervention and informative censoring.
- Stage I **R2e** event-aware log-odds correction on the focal bilateral predictor (+0.014 AUC on HGB). Stage II distills an R2e-corrected TabICLv2 teacher into 32-dimensional TabM students; at k=4 matches teacher (AUC 0.9200 vs 0.9198, Brier 0.1138 vs 0.1143, non-inferior within margins 0.005/0.003).
- Stage III confidence-gated waiting policy with continuation guardrail under a Brier-equivalent waiting penalty: J=0.0160/0.0196 on Storm Point/E-District at λ=0.0025 (+0.0047 over fixed k=12), paired 95% intervals exclude zero vs k=12 at 17/20 and 19/20 and vs k=8 at 20/20; confidence margin is first-order in ablation; sealed 366-game holdout confirms gains.

### 6.3 Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety (PARRY)

**Authors:** Mickel Liu, Arman Zharmagambetov, Liwei Jiang, Jacqueline He, Luke Zettlemoyer, Natasha Jaques
**Institution:** FAIR at Meta; University of Washington
**arXiv:** [2612.23707](https://arxiv.org/abs/2612.23707) · cs.LG · 2026-12-15

> Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play eliminates this distribution shift by generating attacks against the current model throughout training, yet existing safety self-play methods are restricted to single-turn interactions and often share weights across roles, allowing attacker updates to directly modify the defender. We introduce PARRY, the first framework to apply online self-play to multi-turn safety alignment, in which an attacker and a defender derived from the same language model are co-trained with multi-agent reinforcement learning (RL) on multi-turn games. In our default variant, PARRY-Shared, the attacker is a low-rank adapter on the defender's current weights, allowing it to co-evolve with the defender, with the guarantee that attacker gradients never alter the defender's weights. A turn-level guard reward with a discounted reward-to-go penalizes the early concessions that enable a later jailbreak, and a trajectory-level LLM judge penalizes over-refusal. Against X-Teaming, an adaptive multi-turn attack framework whose conversations are more than twice as long as our training games, PARRY-Shared reduces attack success rates by 31 to 47 percentage points across Qwen3-8B, Qwen3.5-9B, and Qwen3.8-27B while preserving general capability and the benign answer rate. It substantially outperforms single-turn adversarial RL and multi-turn supervised fine-tuning baselines, establishing a new state of the art in multi-turn safety as measured by X-Teaming. These results show that online self-play can train robustness to adaptive multi-turn attacks without pre-collected attack conversations or a more capable attacker model.

**Key innovations**
- **PARRY** is presented as the first framework applying online self-play to **multi-turn** safety alignment: attacker and defender derived from the same LM are co-trained with multi-agent RL on multi-turn games, eliminating distribution shift from static multi-turn datasets.
- Default **PARRY-Shared** uses a low-rank adapter on the defender's current weights as attacker, allowing co-evolution with the guarantee that attacker gradients never alter defender weights; a turn-level guard reward with discounted reward-to-go penalizes early concessions that enable later jailbreaks, while a trajectory-level LLM judge penalizes over-refusal.
- Against adaptive multi-turn attack framework X-Teaming (conversations >2× longer than training games), reduces attack success rate by **31–47 percentage points** across Qwen3-8B, Qwen3.5-9B, and Qwen3.8-27B while preserving general capability and benign answer rate; substantially beats single-turn adversarial RL and multi-turn SFT baselines.

### 6.4 When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators

**Authors:** Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd, Yftah Ziser
**Institution:** University of Groningen; NVIDIA Research
**arXiv:** [2612.24649](https://arxiv.org/abs/2612.24649) · cs.CL, cs.AI, cs.GT · 2026-12-15 · Accepted to EACL 2027 (main conference). 16 pages, 7 figures, 10 tables

> As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-board exclusions, Gemini reaches the high-payoff trade in 84/94 valid games against a ToM1 baseline, compared to 35/94 for Claude. In direct Gemini-Claude diagnostic matchups, Gemini obtains 383.23 average utility gain, while Claude obtains only 79.66. These results show that ToM-like behavioral profiles can predict bargaining power between LLM negotiators. Our code is publicly available at https://github.com/petervdbempt/Theory-of-Mind-in-LLMs

**Key innovations**
- Studies LLM negotiation in **Colored Trails**, a controlled mixed-motive game with private goals, observable resources, and an established hierarchy of computational ToM agents; passive shadow agents (ToM0/ToM1/ToM2/random) score each LLM action trace and Random-Effects Bayesian Model Selection identifies the best-fitting recursive profile.
- Finds consequential asymmetries: GPT-OSS and Claude-Sonnet-4.6 are best explained by **first-order** ToM-like strategies, while Gemini-2.5-Pro is consistently **second-order**.
- On diagnostic boards (after paired invalid-board exclusions), Gemini reaches the high-payoff trade in 84/94 valid games vs 35/94 for Claude against a ToM1 baseline; in direct Gemini–Claude matchups Gemini averages 383.23 utility gain vs 79.66 for Claude — ToM-like profiles predict bargaining power. EACL 2027 main conference.

**Honest note on games:** the window's games coverage is game-adjacent RL (Pokemon Red), esports prediction (Apex Legends), multi-turn game self-play safety, and LLM negotiation behavior — **no new classic Atari/StarCraft/Dota/Go training paper** and no PCG paper. GameHook (§2.1) is the game-advertising cross-lane item.

---

## §7 CTR: the honest gap (10th consecutive)

No new dedicated CTR-prediction paper in the 13–16 Dec window:

| Query | Window | New hits |
|-------|--------|----------|
| `all:"click-through rate"` | 2026-12-13 → 12-16 | **0** |
| `all:"CTR prediction"` | 2026-12-13 → 12-16 | **0** |
| `all:"conversion rate prediction"` | 2026-12-13 → 12-16 | **0** |
| `all:"ad ranking"` | 2026-12-13 → 12-16 | **0** |
| `all:"auto-bidding"` | 2026-12-13 → 12-16 | **0** |

The `all:"click-through rate" OR all:"CTR prediction" OR all:"conversion rate prediction"` query's newest hits remain in-wiki: AIRA `2612.19625` (2026-12-12), `2612.05056` (2026-12-03), CURE `2612.04785` (2026-12-03); the freshest dedicated CTR architecture remains DNA `2611.25659` (2026-11-19, Alibaba/Taobao). CTR-adjacent work this window is conversion ranking (CaVE, §1.2) and creative generation (GameHook, §2.1), not click modeling.

---

## §8 One-liners (additional new papers in the window)

| Paper | Authors / Institution | arXiv | What it says (from abstract) |
|-------|-----------------------|-------|------------------------------|
| Last-Iterate Convergence with Optimal Regret from Action Counts Alone | Yilin Cheng, Jie Sun, Bichuan Feng — Fudan Univ. / Zhongguancun Academy; USTC; Nankai Univ. | [2612.22793](https://arxiv.org/abs/2612.22793) · cs.GT/cs.LG · Dec 14 | Two players converge almost surely to a mixed equilibrium in current strategies with O(√T) regret against every opposing action sequence while observing only the date and opponent's cumulative action count; disproves a conjecture of Muthukumar–Phade–Sahai; sharp rate O(t^{-1/8}√log log t) for fixed competitive two-action games; Lean 4 proofs included. |
| Learning Robust Allocations from Incomplete Payoff Matrices | Li Chen, Zhongyuan Lyu — University of Sydney Business School | [2612.25824](https://arxiv.org/abs/2612.25824) · stat.ML/cs.LG · Dec 16 | Learns worst-case robust allocations from incomplete noisy payoff matrices by pooling evaluations via a common low-rank action subspace; finite-sample regret matches the unprojected bound up to a universal constant and is minimax optimal up to logs for a class of low-rank allocation problems; synthetic gains largest when evaluations per action are scarce. |
| Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling | Qiankun Zhong, Hiromu Yakura, Prateek Gupta, Thomas Eisenmann, Iyad Rahwan — Max Planck Institute for Human Development; NYU | [2612.24593](https://arxiv.org/abs/2612.24593) · cs.MA/cs.AI · Dec 15 | Theory-driven pipeline combining cultural-evolution ABM with LLM simulations; in a common-pool resource game social learning and collective norm formation support cooperation, while in a job-market signaling game LLM agents adapt strategies but effects diverge from ABMs in some models. |
| Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering | Omala Koralage, Damiano Spina — RMIT University | [2612.25581](https://arxiv.org/abs/2612.25581) · cs.IR/cs.CL · Dec 15 | Compares within-passage (WPSF) vs cross-passage (CPSF) sentence filtering inside uncertainty-based adaptive RAG (SeaKR) on HotpotQA/2WikiMultiHopQA: WPSF significantly better than CPSF, but neither differs significantly from unfiltered SeaKR; qualitative failure modes are integration (filtered text not kept) and fixed sentence budgets. ALTA 2026 non-archival. |
| From general benchmarks to domain-specific retrieval: evaluating Bilge-embedding-1B and competing models on Turkish financial legislation | Mehmet Murat Huyut — Kuveyt Türk Participation Bank / İstanbul Bilgi University | [2612.25729](https://arxiv.org/abs/2612.25729) · cs.CL/cs.IR · Dec 16 | TR-FinReg benchmark: 1,305 generated questions, 5,795 articles, 173 legal instruments; ten embedding models + BM25. Qwen3-Embedding-8B 87.6 article-level nDCG@10 vs BM25 82.7 and Bilge-embedding-1B 77.2 (10.4-pt gap, reversing a general-benchmark order); Bilge ranked first on heading-to-body matching; max-article scoring improves Recall@1 for all ten models. |
| CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers | Kerry Yi — Independent Researcher | [2612.25814](https://arxiv.org/abs/2612.25814) · cs.AI · Dec 16 | Token-level sparse attention for pretrained DiTs: groups local spatiotemporal queries into cubes sharing a dynamically selected individual-key list, amortizing KV memory traffic; low-rank online indexer calibrated by layerwise self-distillation; 1.40–1.63× measured DiT speedups and +2.7–5.7 dB audiovisual PSNR over dynamic BF16 block sparsity, winning 119/128 held-out clips. |
| A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning | Cédric Pruski, Célia da Costa Pereira, Marcos Da Silveira, Gabriele Marconi, Marie Gallais, Andrea G. B. Tettamanzi — Luxembourg Institute of Science and Technology; Université Côte d'Azur/I3S/CNRS; Agence pour le développement de l'emploi | [2612.24647](https://arxiv.org/abs/2612.24647) · cs.IR · Dec 15 | Hybrid generative + symbolic pipeline: LLMs annotate job/training documents with ESCO concepts, graph-based disambiguation aligns them to the taxonomy, and a logic-based recommendation engine selects pedagogically relevant training per learner competencies/career paths; evaluated on real-world data with a manually annotated corpus and HR expert assessment (no headline numbers in abstract). |
| AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents | Saloni Garg, Amit Sagtani — affiliation not printed on arXiv | [2612.25601](https://arxiv.org/abs/2612.25601) · cs.CR/cs.AI · Dec 15 | Spec-first benchmark: 91 security scenarios in six categories, deterministic detector over text/tool calls/memory writes, severity-weighted score, citation bound to spec/battery/seed; scores 11 agent targets at 75.8–93.5 on battery 1.2.0; revises a vacuous MCP probe model; rule-based incident replay catches 45/45 (authors call it near-tautological) while an LLM-backed replay catches 3/45 (6.7%). |
| Which vLLM? Baseline Identity and Version Sensitivity in Multi-LoRA Serving Evaluations | Georgii Kliukovkin — Independent Researcher | [2612.25800](https://arxiv.org/abs/2612.25800) · cs.DC/cs.LG · Dec 16 | Executes vLLM baselines from two widely cited multi-LoRA systems and reads a third: three different stand-ins for "vLLM", version-bound launcher breakage on vLLM 0.2.5, and streaming/non-streaming asymmetry (baseline attainment 5–10× lower); on a fixed Qwen3-8B/A100 workload baseline configuration alone moves goodput up to 1.4× among 16–128 slots, >7× vs default one slot, 2.6–3.7× bare base vs native multi-adapter serving. Releases scripts/logs and a baseline-reporting protocol. |
| Betting on Truth: Shaping LLM Metacognitive Confidence through Game-Theoretic Incentives and Batch Contrast | Hang Gao, Dimitris N. Metaxas — Rutgers University | [2612.23649](https://arxiv.org/abs/2612.23649) · cs.CL · Dec 15 | Treats confidence elicitation as game-theoretic mechanism design: correctness-enhanced Brier payoff (training-free protocol whose optimum is truthful probability reporting) plus batch-contrastive elicitation over multiple questions; improves confidence calibration, correct-vs-incorrect discrimination, and high-confidence reliability on 4 benchmarks and 5 open-weight/proprietary LLMs without parameter updates. |

---

## §9 Cross-references and sibling overlap

- **Today's sibling [[synthesis/2026-12-17/arxiv-daily]]** independently harvested the same late Dec-15/partial Dec-16 window and also features GCR, CaVE, GameHook, Are LLM Rankers Worth It?, BoolGPT, Do Loops Count as Reasoning Steps?, selective memory in linear attention, DiscoRD, RAAP, PARRY, Pokemon Red JEPA, etc. This report was harvested and written independently from the same arXiv API abstracts; include the other report for complementary one-liners (e.g. Bienenelfe-Mini, SpillKV, HelixLoop, Graph-Looped Transformer).
- **Already in the wiki** from earlier reports and therefore not re-featured: `2612.19625` (AIRA, Dec 12), `2612.05056` (Dec 3), `2612.04785` (CURE, Dec 3), `2612.14596` (geom. signatures of compounding error, Dec 9), `2611.25659` (DNA, Nov 19), and all 2026-12-16 report items (e.g., `2612.23488` SPECTER3, `2612.22238` Sumeru-4B, `2612.22924` SURROUND).
- **Pool hygiene:** the 632 wiki-absent harvest candidates include many pure-theory, benchmark, and non-domain entries outside the report's lanes. Selection favored domain coverage across rec/ads/IR/LLM/games and substantive abstracts over venue prestige or citation signals. `2612.22656` CMO-Bench (already covered 2026-12-16) was excluded by base-ID dedupe.

## §10 Caveats and flags

- **Author-reported only.** Every number is from the abstract. I did not read full texts beyond HTML/PDF title pages, re-run experiments, or verify production A/B claims (GCR, GameHook, CaVE figures are vendor/author-reported).
- **Affiliations are not inferred.** AgentOrdeal (`2612.25601`) prints no affiliation on arXiv; Form Bias (`2612.24877`) is a single-author survey from CUHK-Shenzhen; CubeSA and Which vLLM? are independent-researcher papers.
- **Window boundary.** Queried 2026-12-17 02:10 UTC. The 2026-12-16 batch is partial (newest submission 2026-12-16T03:33Z, `2612.25824`); more Dec-15/16 submissions will become visible after the arXiv announcement cycle. Do not treat this window as closed; re-sweep 2026-12-17/18 for the full Dec-16 daylight submission volume.
- **Weak-signal entries flagged in-text:** NavRSI, Apriel Agent Preview, HPRM, SkipStop, GCR, GameHook, CaVE (online), and Form Bias give no (or partial) magnitude in the abstract; Skill Gap paper reports no headline numbers. The ToM Bargaining paper's effect sizes are diagnostic-board counts from small curated sets; My Mom's authors note their wording change also adds names, and the reader-alone baseline also errs (8 vs 0).
- **CTR lane:** 10th consecutive dry report is a real absence of new dedicated CTR papers, not a claim that no ad/ranking work exists; conversion ranking (CaVE) and creative generation (GameHook) are explicitly labelled adjacent.
- **No `raw/` changes.** Temp downloads (API XML, HTML/PDF title pages) were written only to the pre-authorized session temp directory and deleted after use.
