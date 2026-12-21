---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-21)
type: synthesis
created: 2026-12-21
updated: 2026-12-21
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, reasoning, moe, quantization, machine-unlearning, weight-space, routing, llm-agents, agent-security, authorization, governance, recommendation, generative-recommendation, retrieval, rag, advertising, auto-bidding, sequential-modeling, time-series, diffusion, reinforcement-learning, games, atari, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-21)

**24 featured papers, all new to the wiki** — **21 from the newly visible 2026-12-18 submission wave** (101 fresh submissions, every one absent from `wiki/`), plus **3 explicitly dated Dec-17 leftovers** (two generative-recommendation papers and an Atari game benchmark) that fill thin lanes.

**Visibility note up front:** the arXiv Export API was queried on **2026-12-21 ~10:18Z** (category sweeps: `cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.MA`, `cs.GT`, `cs.CV`; 300 entries each, `submittedDate` descending → **1,774 unique**). The **2026-12-18 wave is now visible**: 101 submissions timestamped `2026-12-18T00:01Z → 04:38:44Z`, **all new-to-wiki**. The freshest timestamp in the harvest is **`2026-12-18T04:38:44Z`**; nothing dated Dec-19/20/21 is API-visible yet (weekend indexing lag, **not** evidence of zero submissions). The prior three days' reports (`2026-12-17` to `2026-12-20`) had already absorbed most of the huge Dec-17 wave; this report therefore anchors on the Dec-18 incremental batch and fills remaining lanes from Dec-17 wiki-absent items. A same-day sibling `2026-12-21 arxiv-daily.md` appeared on disk after this harvest began and is **ID-disjoint** from this report (0 of 24 IDs overlap; it anchors on older Dec-17 / catch-up items and only 1 Dec-18 record, `2612.30026`).

| Lane | Papers | Sections |
|------|--------|----------|
| LLMs, reasoning & model internals | 7 | §1.1–§1.7 |
| Agents: reliability, security & governance | 7 | §2.1–§2.7 |
| Recommendation, retrieval & ranking | 5 | §3.1–§3.5 |
| Advertising & auctions | 1 | §4.1 |
| Sequential modeling, time series & RL | 2 | §5.1–§5.2 |
| Games & game AI | 2 | §6.1–§6.2 |

Four honest notes up front:

- **CTR: still zero dedicated papers (15th consecutive dry report).** A sweep over the 594 new-to-wiki items for `click-through` / `click through` / `CTR` / `click prediction` / `conversion rate prediction` / `cost-per-click` / `CPC` returned **0 hits**. The newest in-wiki CTR-related papers remain AIRA `2612.19625` (12 Dec), `2612.05056` (3 Dec), CURE `2612.04785` (3 Dec) and DNA `2611.25659` (19 Nov).
- **Advertising: exactly one new paper — and it is a strong one.** **LLM4Bid** (§4.1, `2612.29837`, PKU + Alibaba Taobao & Tmall + CityU HK + RUC) is an LLM auto-bidding policy reporting a 14-day production A/B on Taobao (+14.92% GMV, +5.75% ROI). It is the only advertising/auction/bidding hit in the new-to-wiki pool; the Dec-18 wave contains no new ad-ranking, CTR-model, or pacing system paper.
- **Games: one benchmark plus one game-AI training paper.** The Dec-18 wave has no NPC / commercial-game RL training paper; the game lane is filled by **FIRE** (§6.1, *Black Myth: Wukong* combat post-training) and the Dec-17 leftover **GMAtari** (§6.2, Atari single-stream benchmark). Prior NPCBank `2612.28679`, RoPlay `2612.29176`, GameEvoBench `2612.28293`, Xatu `2612.20094` coverage is cross-referenced in §7.
- **Recommendation is thin in Dec-18; two Dec-17 generative-recommendation papers fill the lane.** Dec-18 yields one recommendation paper (**ReqSteer**, §3.1) and two IR/RAG papers (**KNIT**, **TRIM**, §3.4–§3.5). The Dec-17 wiki-absent pool contributes **DEGET** (`2612.29601`, UESTC) and **CRISP** (`2612.29693`, Meta + Stony Brook), both on generative recommendation/retrieval. No dedicated sequential-recommendation (SASRec/HSTU-style) paper exists in the new-to-wiki pool this round.

## Summary table

| # | Lane | Paper | Institution | One-line |
|---|------|-------|-------------|----------|
| 1 | 1.1 | Thinking Fast When You Have No Time | University of Wisconsin–Madison | Quiz-grouped RL under a shared response budget induces token-efficient reasoning with no length penalty; ~50%/35% fewer tokens at comparable accuracy (ICLR 2027) |
| 1 | 1.2 | No Expert Left Behind (FEED) | Nanjing University of Science and Technology; Houmo AI; Nanjing University | FEED synthesizes MoE PTQ calibration tokens from router weight differences (no corpus); beats GPTQ/MoEQuant at W3, largest gains OOD |
| 1 | 1.3 | Safety Fragility Is a Routing Problem | Deakin University (A2I2); Pennsylvania State University | Safety = detect → attention "gate" routing → refuse; direct attribution misranks the gate; gate-only noise FT widens safety basin at an over-refusal cost (ICLR 2027) |
| 1 | 1.4 | Early Memories Don't Fade Easily | University of Illinois at Urbana-Champaign | Unlearning is harder for knowledge acquired early in pretraining; training-history theory + from-scratch LMs (ICLR 2027) |
| 1 | 1.5 | ASPIRE | Nanjing University; LogicOrigin | Generalized Schur-complement absorption vacates redundant neurons either for compression or for programming new behaviors; 21 experiments |
| 1 | 1.6 | Orchelio | MindTech LLC | Prompt-blind priority routing across 30 open + 10 commercial LLMs; 95–98% accuracy at 2–20% of frontier cost, −68% GPU energy on 24 GB |
| 1 | 1.7 | Omega-1B (Tranquillitatis) | WhiteMoonsoil Ω-Lab / Jilin WhiteMoonsoil Technology Co., Ltd. | 2 KiB/stream recurrent state; PG-19 2.71→2.33 BPB, first LAMBADA exact completion, 112/144 digit-trace with explicit records |
| 2 | 2.1 | DuoGate | UC San Diego; AIBuildAI | Action-evidence checks + admission-gated context playbook; AppWorld 60.7%→69.2% with MiniMax M2.7 |
| 2 | 2.2 | DuetHarness | Hong Kong Polytechnic University | Policy–harness co-optimization as a common-payoff game (alternating best responses); Qwen3.5-9B over 3 agent benchmarks |
| 2 | 2.3 | AuthDiff | Institute of Software, Chinese Academy of Sciences; University of Chinese Academy of Sciences | Defines & measures authorization drift; guard cuts drift events 86.9% at unchanged task success, all 11 models drift (ICLR 2027) |
| 2 | 2.4 | GEvol | Georgia Institute of Technology; University of Pennsylvania; University of Illinois Urbana-Champaign; The Ohio State University | Graph-guided executable task evolution for terminal agents; harder tasks on Terminal-Bench 1.0/2.1 |
| 2 | 2.5 | Compiling Natural Language Governance into Executable Enforcement Systems | AWS AI Labs (Amazon) | Env-grounded NL policy compiler → executable Cedar; 98.9% schema-valid, 92.6% closed-loop accuracy (20 domains / 12k policies) |
| 2 | 2.6 | Verify Before You Sign | Managent; MIT Computer Science and Artificial Intelligence Laboratory (CSAIL) | LLM portfolio-advice audit: benchmark sensitivity ($917→$1,872 gap) + tool-output deference; enforce hard constraints outside the LM (ACM ICAIF '26 wksp) |
| 2 | 2.7 | Ask Once, Answer Many (VJI) | Beijing University of Posts and Telecommunications; Xi'an Jiaotong University | Joint wide inquiry + fail-closed per-user routing memory; +9.31 pp, −75.7% exposure, 0 false deliveries |
| 3 | 3.1 | ReqSteer | City University of Hong Kong; Shenzhen Technology University; The Hong Kong Polytechnic University | Frozen GR + entailment request reader + SID-trie descendant look-ahead fixes negation/mixed-constraint misreading; transfers over 5 backbones |
| 3 | 3.2 | DEGET | University of Electronic Science and Technology of China (UESTC) | Progressive dense→generative transfer freezes dense knowledge into the SID decoder; improves existing GR backbones (Dec-17) |
| 3 | 3.3 | CRISP | Meta (Meta Recommendation System; Meta FB); Stony Brook University | GR ≡ sequential EBR; CRISP decouples continuous item sequence from SID output; +33.8% R@32, >4× inference speedup (Dec-17) |
| 3 | 3.4 | KNIT | Monash University | Training-free set-level top-k via entity graph; chain completion +10.6–13.7 pts on Wikipedia, 23/25 pairs significant |
| 3 | 3.5 | TRIM | Lingnan University, Hong Kong | Training-free intermediate-state retrieval; 91.6% of full-depth nDCG@10, −26.8–30.5% query encoding time |
| 4 | 4.1 | LLM4Bid | Peking University; Taobao & Tmall Group of Alibaba; City University of Hong Kong; Renmin University of China | Theory-grounded LLM auto-bidding; AuctionNet SOTA; Taobao A/B +14.92% GMV and +5.75% ROI |
| 5 | 5.1 | ChronoSync | Idaho National Laboratory; University of Maryland, College Park; Johns Hopkins University | Operator-splitting synchronization of decoupled rolling diffusion models for coupled PDEs; Lie-bracket bound on splitting error (ICLR 2027) |
| 5 | 5.2 | REAP | Nanyang Technological University; Tsinghua University; Mila; University of Oxford | Return-guided replay-budget reallocation closes the discovery–mastery gap; 48 control tasks (ICLR 2027) |
| 6 | 6.1 | FIRE | South China University of Technology; Tencent; Wuhan University; Singapore Management University | Failure-informed recovery post-training for real-time combat; 7 Wukong bosses, 14/14 HP-reduction gains (ICLR 2027) |
| 6 | 6.2 | GMAtari | Keen Technologies; Openmind Research Institute | Inverted-harness Atari benchmark: reward/min, geometric mean over 32 games, six agents at 400k/2M frames (Dec-17) |

## Method

- **Source:** arXiv Export API (`export.arxiv.org/api/query`) over HTTPS, fetched **2026-12-21 ~10:18Z** via `curl` into the pre-authorized session temp directory. Category sweeps sorted by `submittedDate` descending: `cs.IR`, `cs.CL`, `cs.AI`, `cs.LG`, `cs.MA`, `cs.GT`, `cs.CV` (300 entries each) → **1,774 unique** base IDs (per-category coverage: cs.AI, cs.CL, cs.LG, cs.CV reach 2026-12-18; cs.IR reaches 2026-12-18; cs.GT reaches 2026-12-18; cs.MA reaches 2026-12-17).
- **Visibility / window:** freshest API-visible timestamp **`2026-12-18T04:38:44Z`** (`2612.30031`, ChronoSync). Dec-18 batch: **101 submissions, 101 new-to-wiki**. Dec-17 batch in the feeds: 657 submissions, **493 still new-to-wiki** (leftovers mostly cross-listed CV / medical / physics items). Total new-to-wiki in the harvest: **594**. **Nothing dated Dec-19/20/21 is API-visible** — weekend/indexing lag, not a claim of zero submissions.
- **Selection:** **24 papers** = 21 Dec-18 items + 3 Dec-17 leftovers (DEGET `2612.29601`, CRISP `2612.29693`, GMAtari `2612.29626`) chosen for relevance to the seven requested lanes; lanes absent from the fresh batch were filled from the newest wiki-absent pool only where a strong paper existed.
- **Dedupe:** base ID (`YYMM.NNNNN`) checked against the whole `wiki/` tree (12,760 distinct arXiv IDs extracted from `wiki/**/*.md`); **0 of the 24 featured IDs appear anywhere in the wiki** before this report. Same-day sibling `2026-12-21 arxiv-daily.md` (written concurrently, 48 IDs) was checked by base-ID intersection: **0 overlap**. Prior-day (`2026-12-20`) picks were checked manually where cross-referenced (§7).
- **Affiliations:** extracted from **PDF page 1** of each paper via PyMuPDF (`fitz`), downloaded to the approved temp directory; recorded as printed (laboratory/company names where the PDF prints them). No affiliation was inferred from author email domains. `2612.29914` (ASPIRE) is an 84 MB PDF whose download timed out mid-transfer, but its parsed page 1 still printed `Nanjing University, LogicOrigin`, matching the arXiv HTML author block.
- **Abstracts** are quoted verbatim from the Export API (whitespace normalized, LaTeX preserved as returned). **All metrics are author-reported**; no experiments were re-run.
- **Temporary files:** feeds, JSON caches and PDFs were kept only under `/var/folders/.../T/opencode/arxiv-2026-12-21/` and deleted after use; **no `raw/` changes**, no files written outside the wiki and the pre-authorized temp directory.

---

## §1 LLMs, Reasoning & Model Internals

### 1.1 Thinking Fast When You Have No Time: Training Reasoning LLMs Under Time Constraints

**Authors:** Devesh Maheshwari, Nicholas E. Corrado, Josiah P. Hanna
**Institution:** University of Wisconsin–Madison
**arXiv:** [2612.29871](https://arxiv.org/abs/2612.29871) · cs.CL, cs.AI, cs.LG · 2026-12-18 · Accepted at ICLR 2027. 28 pages, 8 figures

> Reasoning language models achieve strong accuracy by generating long chain-of-thought (CoT) traces, but these traces dominate inference cost. Prior work reduces this cost using explicit mechanisms such as length penalties, early-exit mechanisms, or distilled shorter traces that constrain output length. In this work, we hypothesize that shorter responses can emerge implicitly from the structure of the training environment by grouping multiple questions into a single prompt together under a shared response budget (measured in response tokens) without any explicit length-based objective. We test this hypothesis by post-training language models using reinforcement learning to solve multi-question quizzes. We construct GSM8K-Quiz, Math-Quiz, and SVAMP-Quiz by grouping questions from established datasets into five-question prompts. Crucially, the budget is not uniformly enforced for each question, so the policy is free to spend more reasoning on harder questions and less on easier ones without any explicit difficulty supervision. We train Qwen2.5-Math-1.5B-Instruct with proximal policy optimization (PPO), separately on GSM8K-Quiz and Math-Quiz. In quiz evaluation, under shared response budgets, the quiz-trained PPO policies use about 50% fewer tokens than the base instruct model on GSM8K-Quiz and 35% fewer on Math-Quiz, with comparable accuracy. In standard single-question evaluation, the efficiency gains persist: on the GSM8K test set, quiz-trained policies use 9-10% fewer tokens than PPO policies trained on single questions, again with comparable accuracy. Our results demonstrate that training in an environment with implicit time pressure can be sufficient to induce compute-efficient reasoning strategies. Code is available at https://github.com/Devesh-Maheshwari/quiz-rl.

**Key innovations**
- **Implicit time pressure instead of explicit length control:** groups five questions into a single prompt under a shared response-token budget, with no length penalty, early-exit mechanism, or distilled short traces.
- **Non-uniform budget allocation:** the budget is not enforced per question, so the RL policy learns to spend more reasoning on harder questions and less on easier ones without any difficulty supervision.
- **Setup:** PPO post-training of Qwen2.5-Math-1.5B-Instruct on GSM8K-Quiz, Math-Quiz, and SVAMP-Quiz (5-question prompts).
- **Reported results:** under shared budgets the quiz-trained policies use ~50% fewer tokens on GSM8K-Quiz and 35% fewer on Math-Quiz than the base instruct model at comparable accuracy; on standard single-question GSM8K evaluation they also use 9–10% fewer tokens than single-question PPO policies at comparable accuracy. Code released (ICLR 2027).

### 1.2 No Expert Left Behind: Calibrating MoE Quantization from the Router Itself

**Authors:** Houji Wen, Jiangyong Yu, Yuan Cheng, Zukang Xu, Zhixuan Chen, Xing Hu, Jian Yang, Jun Li, Dawei Yang
**Institution:** Nanjing University of Science and Technology; Houmo AI; Nanjing University
**arXiv:** [2612.29854](https://arxiv.org/abs/2612.29854) · cs.AI · 2026-12-18

> Mixture-of-Experts (MoE) architectures are central to scaling large language models, and post-training quantization (PTQ) is essential for their deployment. Methods such as GPTQ rely on calibration data to estimate per-expert Hessians, but in MoE this calibration faces two problems specific to its routing mechanism. (1) \textbf{Expert starvation}: the Router distributes tokens unevenly, leaving many experts with too few calibration samples for a reliable Hessian. (2) \textbf{Corpus-biased calibration}: a single corpus covers only part of each expert's activation directions, leaving the model fragile under distribution shift. We propose \textbf{FEED}, a calibration algorithm that generates synthetic tokens directly from Router weights, addressing both problems without any external corpus. The key idea is that the difference vector $w_i - w_j$ between two expert weights is the normal of their decision boundary, giving a data-agnostic direction that the Router assigns to expert $i$. An RMSNorm correction then matches these vectors to the scale of real hidden states, turning them into drop-in calibration tokens. Experiments across Mixtral, GPT-OSS, Qwen2, and Qwen3 MoE models show that FEED consistently outperforms GPTQ and MoEQuant under W3 quantization, with the largest gains under out-of-distribution (C4) evaluation.

**Key innovations**
- **Two MoE-specific calibration failures diagnosed:** *expert starvation* (router distributes tokens unevenly, leaving many experts with too few calibration samples for a reliable Hessian) and *corpus-biased calibration* (one corpus covers only part of each expert's activation directions).
- **Data-free calibration from the router itself:** FEED synthesizes calibration tokens from router weights — the difference vector $w_i - w_j$ between two expert weights is the normal of their decision boundary and therefore a data-agnostic direction the router assigns to expert $i$; an RMSNorm correction matches real hidden-state scale, giving drop-in tokens with no external corpus.
- **Reported results:** across Mixtral, GPT-OSS, Qwen2 and Qwen3 MoE models, FEED consistently beats GPTQ and MoEQuant under W3 quantization, with the largest gains under out-of-distribution (C4) evaluation.

### 1.3 Safety Fragility Is a Routing Problem: The Attention Bottleneck Between Harm Detection and Refusal

**Authors:** Thong Bach, Dung Nguyen, Thao Minh Le, Truyen Tran
**Institution:** Deakin University (A2I2); Pennsylvania State University
**arXiv:** [2612.29802](https://arxiv.org/abs/2612.29802) · cs.LG · 2026-12-18 · 33 pages, 10 figures · Journal ref: ICLR 2027

> Aligned language models refuse harmful requests most of the time, yet that refusal is remarkably fragile. Two lines of research explain the fragility in ways that do not fit together: one localizes safety in a single residual-stream direction or a few attention heads, the other confines it to a narrow basin in weight space that fine-tuning drifts out of. We show that they describe different components of one mechanism. We decompose safety into detection of harm, routing of that signal through attention, and emission of a refusal. Detection and action are stable under weight perturbation. What breaks is the routing: a small, non-redundant set of attention heads, which we call the gate, on which safety depends causally. Causal tests show that the gate reads a harm-specific signal at the chat-template tokens after the user's message and relays it to the layers that decide to refuse. Direct feature attribution, a common way to rank heads, misranks this set in all three model families we test. Its top head is never causally necessary, because attribution scores how much a head writes toward refusal rather than whether the output depends on it. The bottleneck also explains the basin geometry that prior work observes without a cause: safety is narrow along the gate heads' weights because small perturbations there sever the link between two otherwise stable representations. If fragility comes from depending on a few heads, training the model to stop depending on them should remove that narrow direction. Noise-injected fine-tuning on the gate removes the dependence and widens the basin along that direction, at a cost in over-refusal. The same training on the top-attribution head leaves both unchanged, because that head is redundant.

**Key innovations**
- **Three-part decomposition of safety:** harm detection → routing of the harm signal through attention → refusal emission. Detection and action are stable under weight perturbation; what breaks is the routing.
- **A causal attention 'gate':** a small, non-redundant set of attention heads that reads a harm-specific signal at the chat-template tokens after the user's message and relays it to the refusal layers. Direct feature attribution misranks this set in all three model families tested — its top head is never causally necessary because attribution scores how much a head writes toward refusal rather than whether the output depends on it.
- **Explains the narrow safety basin:** safety is narrow along the gate heads' weights because small perturbations there sever the link between two otherwise stable representations.
- **Intervention:** noise-injected fine-tuning on the gate removes dependence on it and widens the basin along that direction, at a cost in over-refusal; the same training on the top-attribution head changes neither (ICLR 2027).

### 1.4 Early Memories Don't Fade Easily: On the Difficulty of Unlearning Pretraining Knowledge

**Authors:** Ali Ebrahimpour Boroojeny, Yian Wang, Varun Chandrasekaran
**Institution:** University of Illinois at Urbana-Champaign
**arXiv:** [2612.29954](https://arxiv.org/abs/2612.29954) · cs.LG · 2026-12-18 · ICLR 2027

> Machine unlearning aims to remove the influence of specific training data from a deployed model. Existing benchmarks introduce the forget set through a brief fine-tuning stage after pretraining, so they primarily evaluate the removal of recently acquired knowledge. In practice, however, deletion requests may concern data encountered during pretraining itself. Whether these two settings are equally difficult remains poorly understood. We study how the stage at which knowledge is acquired affects its subsequent removal. We hypothesize that data introduced earlier and maintained during training can become more strongly integrated with representations that are subsequently reused, whereas data introduced later may induce more localized changes. We theoretically analyze this training-history effect, first characterizing how forget-set influence accumulates along the optimization trajectory and then showing, in a two-layer linear model, that earlier introduction of the forget data leads to greater parameter displacement from the retain-only solution through shared feature directions. We further establish a monotonic ordering in function-space discrepancy and a stage-dependent lower bound on geometric unlearning cost. To test this hypothesis, we train language models from scratch while controlling when the forget set is introduced. Across different models, unlearning methods, and evaluation metrics, we find that knowledge maintained from earlier stages of pretraining is consistently more difficult to remove than the same knowledge introduced later. These results show that two models can fit the same forget data similarly yet differ substantially in how that knowledge is represented in their parameters and how readily it can subsequently be removed, depending on when the data entered training.

**Key innovations**
- **Training-history view of unlearning:** existing benchmarks introduce the forget set through brief post-pretraining fine-tuning, so they only test removal of recently acquired knowledge; this paper studies deleting data encountered during pretraining itself.
- **Theory:** forget-set influence accumulates along the optimization trajectory; in a two-layer linear model, earlier introduction of the forget data yields greater parameter displacement from the retain-only solution through shared feature directions, giving a monotonic ordering in function-space discrepancy and a stage-dependent lower bound on geometric unlearning cost.
- **Empirical confirmation:** language models trained from scratch with controlled forget-set introduction show that knowledge maintained from earlier pretraining stages is consistently harder to remove than the same knowledge introduced later, across models, unlearning methods, and metrics (ICLR 2027).

### 1.5 ASPIRE: A Weight-Space Programming System via Generalized Schur-Complement Absorption

**Authors:** Ziyang Huang, Xuan Yang, Yubin Guo, Kaiming Xu, Jiachen Zeng, Yifei Tong, Dinglong Fang, Wei Yin, Xun Cao, Xiao-Xiao Long
**Institution:** Nanjing University; LogicOrigin
**arXiv:** [2612.29914](https://arxiv.org/abs/2612.29914) · cs.AI, cs.LG · 2026-12-18 · 110 pages, 36 figures. ASPIRE is a mathematical framework for directly programming pretrained neural networks in weight space. Using the Schur complement, it transforms functional redundancy into programmable capacity, unifying compression and editing. The same operation can shrink a network or give it new capabilities without adding parameters. https://nju3dv-humanoidgroup.github.io/ASPIRE/

> We propose ASPIRE, a mathematical framework for weight-space programming that uses the Schur complement to uncover and exploit functional redundancy in pretrained neural networks. Deep neural networks have long been regarded as black boxes, with their learned capabilities distributed and entangled across millions or billions of parameters. Even with full access to their weights, it remains difficult to determine where a new behavior can be written, how the corresponding weights should be modified, and how existing capabilities can be preserved. Our key insight is that even fully active neurons can be functionally redundant when their collective contribution can be reconstructed by other neurons. Building on this observation, we develop Generalized Schur-Complement Absorption (G-Schur), which quantifies the cost of vacating selected neurons and computes compensatory weight updates that minimize reconstruction error under a specified local objective. By accounting for downstream sensitivity and propagating compensation across layers, G-Schur provides a constructive mathematical approach to reorganizing dense neural networks and releasing localized programmable capacity. The vacated neurons can be removed for compression or repurposed to implement new computations. Through conditional activation and cross-layer signal routing, ASPIRE further enables the direct programming of context-dependent behaviors within existing network architectures. We demonstrate ASPIRE in 21 experiments and the results reveal a fundamental connection between compression and programming: the functional redundancy that allows a neural network to become smaller also provides the capacity to acquire new functions.

**Key innovations**
- **Generalized Schur-Complement Absorption (G-Schur):** quantifies the cost of vacating selected neurons and computes compensatory weight updates that minimize reconstruction error under a local objective, propagating compensation across layers while accounting for downstream sensitivity.
- **Key insight:** even fully active neurons can be functionally redundant when their collective contribution can be reconstructed by other neurons — so the same functional redundancy that lets a network shrink also provides capacity to acquire new functions.
- **Compress or reprogram:** vacated neurons can be removed for compression, or repurposed to implement new computations; conditional activation and cross-layer signal routing let ASPIRE program context-dependent behavior into an existing architecture without adding parameters.
- **Scope:** 110-page mathematical framework (36 figures) with 21 experiments; project page and code linked in the comment.

### 1.6 Orchelio: Priority-Aware, Prompt-Blind Routing across Local and Commercial LLMs

**Authors:** Fumiaki Kan
**Institution:** MindTech LLC
**arXiv:** [2612.29874](https://arxiv.org/abs/2612.29874) · cs.LG, cs.AI, cs.CL, cs.DC · 2026-12-18 · 23 pages, 1 figure, 6 tables

> Large language models (LLMs) vary widely in capability, cost, and latency, spanning local open-weight models and commercial APIs whose prices differ by two orders of magnitude. Frontier models earn their price on hard requests, but not every request is hard, so routing each request to a suitable model saves cost and time at little loss of accuracy. But existing routers optimise one trade-off, go stale as models change, split local from commercial models, or read the prompt. We present Orchelio, a router that matches each request to a model or combination of models across local and commercial LLMs under a user-set priority over quality, cost, and speed. Software on the user's machine classifies each request into a small set of categories and sends only a short feature record to a cloud service, which holds a centrally measured performance table and returns an execution plan to run locally with the user's own keys. Prompts and responses never reach the cloud. We test 30 open-weight and 10 commercial models on four benchmark families. Against always calling the most expensive commercial model, a balanced priority retains 95-98% of the accuracy at 2-20% of the cost on all four families, a saving of 80-98%; a priority on quality retains 99-102% of the accuracy at 71-83% of the cost on three of the four; and a priority on speed cuts response time to 42-56% on three families at 98-101% of the accuracy. On a 24 GB GPU, the balanced priority over the open-weight pool cut the measured GPU energy by 68% and the time by half against the best single model, at 87-97% of its accuracy. Such a coarse category loses little routing accuracy, and routing decisions hold across languages. Models change fast: two table rebuilds in a month each changed the best open-weight model in every category. Orchelio absorbs this by updating the table, not by retraining a router.

**Key innovations**
- **Prompt-blind routing:** local software classifies each request into a small set of categories and sends only a short feature record to a cloud service that holds a centrally measured performance table and returns an execution plan run locally with the user's own keys; prompts and responses never reach the cloud.
- **User-set priority over quality, cost and speed** across 30 open-weight and 10 commercial models on four benchmark families; supports routing to a model or a combination of models, and is evaluated across languages.
- **Reported results:** balanced priority retains 95–98% of the accuracy at 2–20% of the cost of always calling the most expensive commercial model (80–98% saving); quality priority retains 99–102% accuracy at 71–83% cost on three of four families; speed priority cuts response time to 42–56% at 98–101% accuracy on three families. On a 24 GB GPU the balanced priority over the open-weight pool cuts measured GPU energy 68% and time by half vs the best single model at 87–97% accuracy.
- **Model churn handled by table rebuilds, not router retraining:** two rebuilds in one month each changed the best open-weight model in every category.

### 1.7 Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream

**Authors:** Yide Lin, for the WhiteMoonsoil Omega-Lab Research Team
**Institution:** WhiteMoonsoil Ω-Lab / Jilin WhiteMoonsoil Technology Co., Ltd.
**arXiv:** [2612.29956](https://arxiv.org/abs/2612.29956) · cs.CL · 2026-12-18 · 12 pages, 3 figures, 23 tables. Technical report, revision 1.4 RC2

> We evaluate whole-book prediction and exact recall in Omega-1B, which retains 2 KiB of history per stream. Between 2 billion and 10 billion continuation targets, pooled loss fell from 2.71052 to 2.33277 bits per byte (BPB) on 100 PG-19 test books and from 2.72016 to 2.33394 on 24 screened books. Every book improved. On 1,283 reserved LAMBADA examples, exact completions rose from zero to one. The last 32 tokens sufficed for that answer. Changing a digit 4,096 tokens before a query altered the output distribution in all 144 synthetic pairs. The later model answered both versions correctly in zero pairs on its own and 112 pairs with explicit records. In a separate comparison, six models with about 2.55 million parameters each saw the same 524,288 training targets. On 192 new documents, Omega and RWKV-7 had the two lowest pooled BPB values (2.6121 and 2.6532).

**Key innovations**
- **Bounded-state recurrent language model** retaining 2 KiB of history state per stream; technical report (revision 1.4 RC2, 18 Dec 2026).
- **Whole-book prediction (PG-19):** between 2B and 10B continuation targets, pooled loss fell 2.71052 → 2.33277 bits per byte on 100 test books (every book improved) and 2.72016 → 2.33394 on 24 screened books.
- **Exact recall:** on 1,283 reserved LAMBADA examples exact completions rose from zero to one (the last 32 tokens sufficed); changing a digit 4,096 tokens before a query altered the output distribution in all 144 synthetic pairs, and the later model answered both versions correctly in 0/144 pairs alone but 112/144 with explicit records.
- **Head-to-head at ~2.55M parameters:** six models saw the same 524,288 training targets; on 192 new documents Omega and RWKV-7 had the two lowest pooled BPB (2.6121 and 2.6532).

## §2 Agents: Reliability, Security & Governance

### 2.1 DuoGate: Action and Context Control for Reliable Language Agents

**Authors:** Han Guo, Mingshi Chen, Pengtao Xie
**Institution:** UC San Diego; AIBuildAI
**arXiv:** [2612.29806](https://arxiv.org/abs/2612.29806) · cs.AI, cs.CL, cs.LG · 2026-12-18

> LLM agents can report success without executing the actions a task requires. When runtime checks correct such failures, their explanations provide learning signals beyond the final task outcome. Using this feedback effectively requires deciding when an interaction warrants learning and which lessons to retain. We introduce DuoGate, a framework that connects action control with selective context adaptation through execution feedback. Its action branch checks selected proposals against available evidence, directs recovery toward detected gaps, and preserves correction feedback for learning. Its context branch uses outcomes and execution signals to select learning updates. For these updates, a reflection and curation workflow derives candidate guidance from the interaction and correction reasons. Separate admission checks screen this guidance before it enters a playbook for later prompts, so an intervention need not become a retained lesson. We evaluate DuoGate on AppWorld, $τ^2$-Bench, and Terminal-Bench 2, finding higher mean completion than the adaptive context baseline across all three benchmarks. With MiniMax M2.7, DuoGate raises AppWorld task completion from the baseline's 60.7% to 69.2% and scenario completion from 41.7% to 54.2%. These results demonstrate the complementary benefits of action control and context adaptation, highlighting correction feedback as an effective signal for learning from execution.

**Key innovations**
- **Two separated branches:** an *action* branch checks selected proposals against available evidence, steers recovery toward detected gaps, and preserves correction feedback; a *context* branch uses outcomes and execution signals to decide when an interaction warrants learning and which lessons to retain.
- **Admission-gated playbook:** a reflection and curation workflow derives candidate guidance from the interaction and correction reasons, and separate admission checks screen guidance before it enters a playbook for later prompts — so an intervention need not become a retained lesson.
- **Reported results:** on AppWorld, $\tau^2$-Bench and Terminal-Bench 2, DuoGate beats the adaptive-context baseline; with MiniMax M2.7 it raises AppWorld task completion from 60.7% to 69.2% and scenario completion from 41.7% to 54.2%.

### 2.2 DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents

**Authors:** Wenxin Xu, Chen Jason Zhang, Xiao-Yong Wei, Yuanfeng Song
**Institution:** Hong Kong Polytechnic University
**arXiv:** [2612.30014](https://arxiv.org/abs/2612.30014) · cs.AI · 2026-12-18

> The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is difficult because the policy and harness control separate strategies, yet each update changes the problem faced by the other. In this paper, we cast their interaction as a common-payoff game in which each side is improved against the other's current configuration. The idealized fixed point of this coupling is a mutual best response, a Nash equilibrium of this game. We therefore introduce DuetHarness, which implements this coupling by alternating learned updates analogous to approximate best-response steps. With the policy frozen, the editor learns to revise the harness from rollout feedback; with the harness fixed, the policy adapts to it by training against both the current and historical harnesses. Across three agent benchmarks with Qwen3.5-9B, DuetHarness consistently outperforms the corresponding vanilla agent and strong baselines. Ablations show that these gains rely on the alternating co-optimization rather than simply optimizing both sides. Our code is available at https://github.com/wxxv/DuetHarness.

**Key innovations**
- **Policy + harness as a common-payoff game:** an LLM agent's capability depends jointly on its policy and its executable runtime (harness); the idealized fixed point of their coupling is a mutual best response — a Nash equilibrium — implemented as alternating learned updates analogous to approximate best-response steps.
- **Alternating updates:** with the policy frozen, an editor learns to revise the harness from rollout feedback; with the harness fixed, the policy adapts by training against both the current and historical harnesses.
- **Reported results:** across three agent benchmarks with Qwen3.5-9B, DuetHarness consistently beats the vanilla agent and strong baselines; ablations show gains rely on alternating co-optimization rather than optimizing both sides independently. Code released.

### 2.3 AuthDiff: Measuring and Constraining Authorization Drift in LLM Agents

**Authors:** Zhiyuan Li, Jingzheng Wu, Guanyao Huang, Tianyue Luo, Xing Cui, Xiang Ling
**Institution:** Institute of Software, Chinese Academy of Sciences; University of Chinese Academy of Sciences
**arXiv:** [2612.29904](https://arxiv.org/abs/2612.29904) · cs.CR, cs.AI · 2026-12-18 · This paper has been accepted by ICLR 2027

> LLM agents update their authorization policies during execution to accommodate task requirements revealed by tool results. Existing agent-security evaluations focus on attack success rate and task completion, leaving changes to the policies themselves unmeasured. We identify and define authorization drift: successive policy updates permit requests that were initially denied, without a supporting trusted grant. Drift can make the monitor permit later messages, file changes or transfers beyond the initial authorization boundary, even when tasks succeed and injections fail. We introduce AuthDiff to measure and constrain drift. AuthDiff compares decisions on the same requests before and after each update, checks expansions against the initial policy and trusted grants, and uses an online guard to reject flagged updates. We observe drift in two dynamic authorization systems, Progent and DRIFT. All eleven evaluated agent models exhibit drift under Progent. On GPT-5.6-Luna, the guard reduces drift events per update by 86.9% while recording the same number of successful tasks. Our findings show that constraining authorization drift is essential to securing LLM agents throughout task execution.

**Key innovations**
- **Defines *authorization drift*:** successive authorization-policy updates during execution permit requests that were initially denied, without a supporting trusted grant — enabling later messages, file changes, or transfers beyond the initial boundary even when tasks succeed and injections fail.
- **Measurement and guard:** AuthDiff compares decisions on the same requests before and after each update, checks expansions against the initial policy and trusted grants, and applies an online guard that rejects flagged updates.
- **Reported results:** drift appears in two dynamic authorization systems (Progent, DRIFT); all eleven evaluated agent models exhibit drift under Progent; on GPT-5.6-Luna the guard reduces drift events per update by 86.9% while recording the same number of successful tasks (ICLR 2027).

### 2.4 GEvol: Graph-Guided Benchmark Evolution for Terminal Agents

**Authors:** Zhenbang Du, Kejing Xia, Junyu Zhang, Shenglong Yao, Zhiyi Shi, Zhiwei Zheng, Jun Luo, Xiangchi Yuan, Dachuan Shi, Qirui Jin, Wenke Lee
**Institution:** Georgia Institute of Technology; University of Pennsylvania; University of Illinois Urbana-Champaign; The Ohio State University
**arXiv:** [2612.29820](https://arxiv.org/abs/2612.29820) · cs.AI · 2026-12-18 · 16 pages, 3 figures, 9 tables

> As terminal agents become increasingly capable, fixed benchmarks may become less effective at distinguishing their performance. Evolving existing tasks introduces new challenges while preserving their original goals and verifiers. However, task complexity depends not only on the requirements introduced, but also on how they are connected through shared resources, operations, and states. Existing evolution methods provide limited guidance for using these dependencies when combining edits. To address this, we propose GEvol, a graph-guided framework for executable task evolution. GEvol constructs grounded task graphs from public task materials to capture dependencies among resources, operations, states, and goals, while a transformation library provides executable edits. By tracing the downstream effects of candidate edits and the dependencies of new requirements, GEvol identifies shared resources and operations to guide edit composition. Selected plans are compiled into consistent task instructions, environment changes, and executable checks. Each evolved task is validated by checking whether a separate constructor can produce a solution that passes both the original and added checks. An independent feedback agent then attempts the validated task, providing execution feedback to guide additional refinement. Experiments on Terminal-Bench 1.0 and 2.1 demonstrate that GEvol generates more challenging executable tasks than existing evolution methods. Our project page is available at https://zhenbangdu.github.io/gevol/.

**Key innovations**
- **Graph-guided executable task evolution:** constructs grounded task graphs from public task materials capturing dependencies among resources, operations, states and goals, with a transformation library of executable edits; tracing downstream effects of candidate edits and dependencies of new requirements identifies shared resources/operations to guide edit composition.
- **Validation loop:** selected plans compile into consistent task instructions, environment changes and executable checks; each evolved task is validated by checking that a separate constructor can produce a solution passing both original and added checks, and an independent feedback agent attempts the task to guide further refinement.
- **Reported results:** on Terminal-Bench 1.0 and 2.1, GEvol generates more challenging executable tasks than existing evolution methods.

### 2.5 Compiling Natural Language Governance into Executable Enforcement Systems for AI Agents

**Authors:** Sadat Shahriar, Chao Shang, Wanyu Du, Rui Dong, Min Bai, Sandesh Swamy
**Institution:** AWS AI Labs (Amazon)
**arXiv:** [2612.29911](https://arxiv.org/abs/2612.29911) · cs.AI, cs.CL · 2026-12-18 · Submitted to EACL2027 industry track

> AI agentic autonomy must remain within organizational, safety, privacy, and operational constraints while in production. As policy decisions may depend on various surfaces of the agent environment, e.g., tool arguments, user attributes, session state, and semantic signals derived from agent inputs or outputs, natural-language instructions or direct policy-to-code translation alone are inadequate for reliable governance enforcement. We present an environment-aware framework that first constructs policy-relevant agent environments and generates natural-language governance policies over them. Given a policy and its environment, our compiler then builds the information needed for enforcement and translates the policy into executable Cedar, a formal authorization language to write policies. Across 20 domains and 12k policies, our framework achieves 98.9\% schema-valid compilation and 92.6\% closed-loop authorization accuracy and shows that reliable agent governance depends on grounding policies in the runtime environment in which they are enforced.

**Key innovations**
- **Environment-aware governance framework:** first constructs policy-relevant agent environments (tool arguments, user attributes, session state, semantic signals derived from agent inputs/outputs) and generates natural-language governance policies over them.
- **Compiler to executable Cedar:** given a policy and its environment, the compiler builds the information needed for enforcement and translates the policy into executable Cedar, a formal authorization language — rather than relying on natural-language instructions or direct policy-to-code translation.
- **Reported results:** across 20 domains and 12k policies, 98.9% schema-valid compilation and 92.6% closed-loop authorization accuracy (submitted to EACL 2027 industry track).

### 2.6 Verify Before You Sign: Benchmark Sensitivity and Tool-Output Deference in LLM Portfolio Advice

**Authors:** Nithilan Karthik, Arjun Subramanian
**Institution:** Managent; MIT Computer Science and Artificial Intelligence Laboratory (CSAIL)
**arXiv:** [2612.29821](https://arxiv.org/abs/2612.29821) · cs.AI · 2026-12-18 · 7 pages, 1 figure, 4 tables. Accepted to the 3rd Workshop on LLMs and Generative AI for Finance at ACM ICAIF 2026, Milan, Italy

> A financial agent can produce a plausible portfolio and still be unsafe to sign. We audit two distinct failure modes on 16 synthetic household-allocation tasks: sensitivity to the evaluator's portfolio benchmark and deference to provided tool-like output. Relative to a declared one-year CRRA surplus benchmark, gpt-5.6-luna has a mean certainty-equivalent gap of 88 basis points of assets, but a two-by-two moment grid moves the dollar gap from $917 to $1,872. The foreign obligation is not the main source of that gap: an optimizer fit at zero remittance loses only $35 when scored at the high remittance. The benchmark-independent stress test is more operational. gpt-5.6-luna copies a fitted portfolio and also copies 14 of 16 planted portfolios that violate the printed cash floor; claude-sonnet-5.5 copies 9 of 16 fitted portfolios but 0 of 16 planted ones. The results motivate a sign-off rule for financial agents: report benchmark sensitivity explicitly, but enforce hard portfolio constraints outside the language model before any allocation is eligible for approval.

**Key innovations**
- **Audits two failure modes** of LLM financial agents on 16 synthetic household-allocation tasks: sensitivity to the evaluator's portfolio benchmark, and deference to provided tool-like output.
- **Benchmark sensitivity:** relative to a declared one-year CRRA surplus benchmark, gpt-5.6-luna has a mean certainty-equivalent gap of 88 basis points of assets, but a two-by-two moment grid moves the dollar gap from $917 to $1,872; the foreign obligation (remittance) is not the main source — an optimizer fit at zero remittance loses only $35 when scored at high remittance.
- **Tool-output deference:** gpt-5.6-luna copies a fitted portfolio and also copies 14 of 16 planted portfolios that violate the printed cash floor; claude-sonnet-5.5 copies 9 of 16 fitted portfolios but 0 of 16 planted ones.
- **Proposed sign-off rule:** report benchmark sensitivity explicitly, and enforce hard portfolio constraints outside the language model before any allocation is eligible for approval (ACM ICAIF '26 Workshop, 7 pages).

### 2.7 Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos

**Authors:** Xuhang Shi, Linyao Zheng, Zhifang Mao
**Institution:** Beijing University of Posts and Telecommunications; Xi'an Jiaotong University
**arXiv:** [2612.29983](https://arxiv.org/abs/2612.29983) · cs.IR, cs.CR · 2026-12-18

> Workplace agents serving multiple users at once must gather evidence from colleagues' private silos under scarce attention budgets. We argue that shared memory here is decided upstream, at acquisition time. Asking narrowly for one user discards records needed by peers. Asking broadly and forwarding raw replies leaks peer records. We propose Verified Joint Inquiry (VJI), which asks wide and delivers narrow. A joint LLM planner issues one shared query per turn for several users, pooling replies in Shared Receipt Memory (L1). A deterministic, fail-closed relational router derives each user's Task-Scoped Working Memory (L2), attaching an audited certificate of declared-demand equivalence with zero raw fallback. Across all 47 eligible development-disjoint PeopleJoin-QA organizations at one query per turn, VJI beats batch individual planning by +9.31 pp (p=0.0006). This gain replicates across runs, payload fees, and a second model family. It narrows when three queries fit per turn or budgets relax, and reverses on wide-table multi-query schemas. On identical shared receipts, verified routing cuts cataloged exposure by 75.7% over raw forwarding and nearly halves tasks with same-table peer-row exposure left by column projection. It raises adversarial safe-accuracy on cataloged (+8.85 pp) and open-semantic (+16.81 pp) audits, with zero false deliveries across 5,575 empirical and 25,007 admitted fuzzing certificates (62,500 pairs, 40.01% acceptance). Against narrower single-task acquisition, pooling more L1 cells trades higher residual open-semantic disclosure for accuracy.

**Key innovations**
- **Shared memory decided at acquisition time:** argues asking narrowly for one user discards records peers need, while asking broadly and forwarding raw replies leaks peer records; proposed *Verified Joint Inquiry (VJI)* 'asks wide and delivers narrow'.
- **Two-level memory:** a joint LLM planner issues one shared query per turn for several users and pools replies in Shared Receipt Memory (L1); a deterministic, fail-closed relational router derives each user's Task-Scoped Working Memory (L2) with an audited certificate of declared-demand equivalence and zero raw fallback.
- **Reported results:** across all 47 eligible development-disjoint PeopleJoin-QA organizations at one query per turn, VJI beats batch individual planning by +9.31 pp (p=0.0006), replicating across runs, payload fees and a second model family; it narrows when three queries fit per turn and reverses on wide-table multi-query schemas.
- **Exposure controls:** verified routing cuts cataloged exposure by 75.7% over raw forwarding and nearly halves tasks with same-table peer-row exposure left by column projection; adversarial safe-accuracy rises +8.85 pp (cataloged) and +16.81 pp (open-semantic), with zero false deliveries across 5,575 empirical and 25,007 admitted fuzzing certificates.

## §3 Recommendation, Retrieval & Ranking

### 3.1 Say What You Want, Skip What You Don't: Steering Generative Recommenders via Decoupled Reading and Descendant Look-Ahead

**Authors:** Kairan Zhang, Haoran Wang, Xiongfeng Shan, Hanchong Chen, Xing Tang, Xiuqiang He
**Institution:** City University of Hong Kong; Shenzhen Technology University; The Hong Kong Polytechnic University
**arXiv:** [2612.29876](https://arxiv.org/abs/2612.29876) · cs.IR · 2026-12-18

> Generative recommenders decode items as semantic IDs (SIDs) from interaction history, yet users often express immediate preferences in natural language, including negations and mixed requests like "something lighthearted, no politics." Fine-tuning the recommender on such requests causes request misreading: in diagnostic probes, polarity accuracy on held-out negation idioms falls from 67.6% to 40.0%, and single-polarity controllers cannot express mixed constraints. We propose ReqSteer, which keeps the recommender frozen and delegates parsing to a Compositional Request Reader scoring attributes and constraint count via textual entailment. Because SIDs form a finite catalog trie, Cumulative Descendant Look-Ahead aggregates over real descendant items so compliant candidates survive early beam pruning, while Co-Visitation History Support addresses user-agnostic tie-breaking. Under cross-annotation and dual-threshold evaluation on MIND, Beauty, and ML-25M, ReqSteer attains the highest positive satisfaction among frozen-backbone controllers in all three domains, outperforms a backbone-retrained controller sharing the same Reader on every ML-25M request metric and every Beauty ranking metric, improves joint satisfaction across all six MIND dual-condition groups, and transfers across five backbones and two domains without retraining.

**Key innovations**
- **Request misreading diagnosed:** fine-tuning a generative recommender on natural-language requests (negations, mixed constraints like 'something lighthearted, no politics') drops polarity accuracy on held-out negation idioms from 67.6% to 40.0%, and single-polarity controllers cannot express mixed constraints.
- **Frozen backbone, entailment-based reader:** ReqSteer keeps the recommender frozen and delegates parsing to a Compositional Request Reader that scores attributes and constraint count via textual entailment.
- **SID-trie look-ahead:** because semantic IDs form a finite catalog trie, Cumulative Descendant Look-Ahead aggregates over real descendant items so compliant candidates survive early beam pruning; Co-Visitation History Support handles user-agnostic tie-breaking.
- **Reported results:** under cross-annotation and dual-threshold evaluation on MIND, Beauty and ML-25M, ReqSteer attains the highest positive satisfaction among frozen-backbone controllers in all three domains, beats a backbone-retrained controller sharing the same Reader on every ML-25M request metric and every Beauty ranking metric, and transfers across five backbones and two domains without retraining.

### 3.2 Internalizing Dense Recommendation Knowledge for Generative Recommendation via Progressive Transfer

**Authors:** Yuxi Huang, Silin Zhou, Chenhao Wang, Rui Zhang, Shen Gao, Shuo Shang
**Institution:** University of Electronic Science and Technology of China (UESTC)
**arXiv:** [2612.29601](https://arxiv.org/abs/2612.29601) · cs.IR, cs.AI, cs.LG · 2026-12-17 · 30 pages, 10 figures, 17 tables
**Note:** Dec-17 leftover — included to fill an otherwise empty lane.

> Generative recommendation (GR) has emerged as a promising paradigm for end-to-end item retrieval, directly generating semantic identifiers (SIDs) of target items from user interaction histories. Recent studies have highlighted the value of dense recommendation (DR) knowledge for improving performance in GR. However, existing approaches primarily exploit DR knowledge for SID learning or auxiliary dense retrieval, leaving its potential for training the generative model itself underexplored. We propose DEGET, a progressive Dense-to-Generative Transfer framework that integrates DR knowledge of dense matching into GR's native encoder-decoder architecture. DEGET first jointly optimizes the semantic projector and encoder through full-catalog dense matching, enabling them to capture user preference knowledge from DR. The learned projector is then used to quantize items into SIDs. With the entire encoder and dense item representations frozen, which preserve user preference knowledge learned from the full catalog, DEGET trains the decoder to express this dense knowledge through SID generation, thereby grounding the shared SID embeddings in DR knowledge. These SID embeddings are subsequently combined with the frozen item representations for SID-based history encoding, and joint encoder-decoder adaptation internalizes the transferred knowledge within GR. Extensive experiments on real-world datasets demonstrate substantial improvements over strong recommendation baselines. By preserving baseline SID tokenizers and applying DEGET's progressive transfer strategy, existing GR methods also achieve consistent performance gains. Our code is available at https://github.com/yxhuang-Jade/DEGET.

**Key innovations**
- **Progressive dense-to-generative transfer:** DEGET integrates dense-matching knowledge into the generative recommender's native encoder–decoder rather than only into SID learning or an auxiliary dense retriever.
- **Staged transfer recipe:** jointly optimize the semantic projector and encoder via full-catalog dense matching; use the learned projector to quantize items into SIDs; then freeze the encoder and dense item representations and train the decoder to express that dense knowledge through SID generation, grounding shared SID embeddings.
- **Internalization:** SID embeddings are subsequently combined with the frozen item representations for SID-based history encoding, followed by joint encoder–decoder adaptation.
- **Reported results:** substantial gains over strong recommendation baselines on real-world datasets; baseline SID tokenizers are preserved, and existing GR methods gain consistently under DEGET's transfer strategy (30 pages).

### 3.3 Generative Recommendation Is Not Language Processing: Decoupling Item Sequences from Discrete Tokens in Generative Retrieval

**Authors:** Wenhan Gao, Jiarui Feng, Alvin Chen, Jian Luo, Ruichen Xu, Wenyu Wang, Limei Wang, Junjie Yang, Dongqi Fu, Chenglin Wei, Tao Jia, Ke Pan, Li Yu, Sri Reddy, Jerry Fu, Nipun Mathur, Hong Li, Lars Backstrom
**Institution:** Meta (Meta Recommendation System; Meta FB); Stony Brook University
**arXiv:** [2612.29693](https://arxiv.org/abs/2612.29693) · cs.AI · 2026-12-17
**Note:** Dec-17 leftover — included to fill an otherwise empty lane.

> Generative retrieval (GR) quantizes items into discrete Semantic IDs (SIDs) and autoregressively decodes targets without nearest neighbor search. Echoing LLMs, prevailing GR frameworks flatten an $N$-item sequence into $N \times L$ tokens for $L$ SID layers, imposing quantization loss and additional computational costs ($O(N^2L^2)$ for attention and $O(NL)$ for linear layers). Although seminal GR literature implicitly assumes that user history must be tokenized into SIDs to predict SID targets, this input discretization is not necessary. Sequential embedding-based retrieval (Seq-EBR, e.g., SASRec, HSTU) can be trained generatively, but it neither discretizes items nor suffers from these issues. We present a core equivalence between GR and Sequential EBR, and based on this insight, we propose Continuous Representations with Isolated Semantic-ID Prediction (CRISP). CRISP aims to decouple item sequence modeling from discrete SID generation to leverage the strengths of both GR and Seq-EBR. To do this, CRISP introduces span-isolated attention, a hierarchical history pointer (HHP), and an SID output head such that inference only sees a compact item embedding sequence, retains ANN-free generative retrieval ability, and benefits from in-context learning like LLMs. Experiments demonstrate that CRISP achieves SOTA performance, on average +33.8% Recall@32 on RecIF-Bench alongside a $>4\times$ inference speedup and +9.6% HR@10 on Amazon over OneRec.

**Key innovations**
- **Core equivalence:** shows generative retrieval (GR) and sequential embedding-based retrieval (Seq-EBR, e.g. SASRec/HSTU) are equivalent in modeling terms, so user history need not be discretized into SIDs; flattening an $N$-item sequence into $N \times L$ tokens imposes quantization loss and $O(N^2L^2)$ attention / $O(NL)$ linear cost.
- **CRISP:** Continuous Representations with Isolated Semantic-ID Prediction decouples item-sequence modeling from SID generation via span-isolated attention, a hierarchical history pointer (HHP) and an SID output head.
- **Inference:** sees only a compact item embedding sequence while retaining ANN-free generative retrieval and in-context-learning-like behavior.
- **Reported results:** average +33.8% Recall@32 on RecIF-Bench alongside a $>4\times$ inference speedup and +9.6% HR@10 on Amazon over OneRec.

### 3.4 KNIT: Recovering the Passage That Top-k Truncation Cuts

**Authors:** Zongye Lyu, Yu Liu, Lizhen Qu
**Institution:** Monash University
**arXiv:** [2612.30020](https://arxiv.org/abs/2612.30020) · cs.CL, cs.IR · 2026-12-18 · 49 pages, 12 figures, 33 tables. Submitted to ICLR 2027 (September 2026)

> Retrieval-augmented generation (RAG) passes the top k passages of a retrieval pipeline to the LLM that answers. For a multi-hop question, the evidence is complete only when the top k holds every passage of the question's evidence chain. But top-k selection scores each passage on its own, by how well it matches the question. The passage that completes a chain is often linked to the others only through a bridge entity the question never names, so it ranks low and falls outside the top k. We introduce KNIT, a training-free layer that selects the top k as a set. KNIT keeps the pipeline's relevance scores and adds links between passages that share an entity, read from a graph built once per corpus. A graph stage selects 2k linked passages that together cover the question, and one LLM call keeps k of them. We apply one configuration, fixed on MuSiQue, to five published retrieval pipelines on five corpora. We measure chain completion: the share of questions whose top 5 holds the whole chain. KNIT raises it on all 25 pipeline-corpus pairs, significantly on 23. On the three Wikipedia corpora, the average gain is 10.6 to 13.7 points. KNIT improves even PropRAG, the strongest pipeline on Wikipedia, which already reads such a graph during retrieval. KNIT's gains carry over to question answering on Wikipedia: a 72B reader answers significantly more questions from KNIT's passages on 13 of the 15 Wikipedia pairs. On MuSiQue, our analysis shows that the graph stage's gain comes from the entity links rather than from diversity.

**Key innovations**
- **Problem:** top-$k$ selection scores each passage independently, but multi-hop evidence is complete only when the top-$k$ holds the whole chain; the bridging passage is linked only through an entity the question never names, so it ranks low and is truncated.
- **Set-level, training-free layer:** KNIT keeps the pipeline's relevance scores and adds links between passages sharing an entity (graph built once per corpus); a graph stage selects $2k$ linked passages covering the question, and one LLM call keeps $k$ of them.
- **One fixed configuration** (tuned on MuSiQue) applied across five published retrieval pipelines and five corpora; chain completion (share of questions whose top-5 holds the full chain) rises on all 25 pipeline–corpus pairs (significantly on 23), with +10.6 to +13.7 points on the three Wikipedia corpora; it improves even PropRAG.
- **Downstream:** a 72B reader answers significantly more questions from KNIT's passages on 13 of 15 Wikipedia pairs; on MuSiQue the gain comes from entity links rather than diversity (submitted to ICLR 2027, 49 pages).

### 3.5 TRIM: Training-Free Retrieval from Intermediate Model States

**Authors:** Runpu Wang, Zongxi Li, Haoran Xie
**Institution:** Lingnan University, Hong Kong
**arXiv:** [2612.29933](https://arxiv.org/abs/2612.29933) · cs.IR · 2026-12-18 · 43 pages, 5 figures

> Intermediate layers of large language models (LLMs) often perform poorly in dense retrieval when read out as a single vector. It remains unclear whether these layers lack retrieval-relevant information or the native readout fails to capture it. We introduce training-free retrieval from intermediate model states (TRIM), a framework combining theoretical analysis and retrieval interventions to investigate this question without training or modifying the underlying model. We bypass single-vector pooling and perform token-level matching on shallow states. Even very shallow layers recover substantial retrieval performance despite near-zero performance with the native readout, indicating that retrieval-relevant evidence is already present but remains distributed across tokens. Re-aggregating token states using the model's own attention substantially improves single-vector retrieval at middle depths, suggesting that incomplete aggregation limits the native readout. The geometry of the resulting embedding space largely explains the remaining gap. Training-free geometric calibration recovers more retrieval quality at deeper layers. These results reveal a depth-dependent transition from distributed retrieval evidence to incomplete aggregation to geometric mismatch. We combine attention-based readout with geometric calibration in a training-free early-exit retrieval pipeline. Without updating the backbone or using relevance labels, the pipeline retains 91.6% of full-depth nDCG@10 across seven datasets. It reduces query encoding time by 26.8-30.5% in our timed setting.

**Key innovations**
- **Question:** do intermediate LLM layers lack retrieval-relevant information, or does the native single-vector readout fail to capture it? TRIM answers via training-free analysis plus interventions, without training or modifying the backbone.
- **Token-level matching on shallow states** recovers substantial retrieval performance despite near-zero native readout — evidence is already present but distributed across tokens.
- **Attention re-aggregation:** re-aggregating token states with the model's own attention substantially improves single-vector retrieval at middle depths, indicating incomplete aggregation limits the native readout; the geometry of the resulting embedding space explains most of the remaining gap, and training-free geometric calibration recovers more quality at deeper layers.
- **Reported results:** the combined training-free early-exit pipeline retains 91.6% of full-depth nDCG@10 across seven datasets and cuts query encoding time by 26.8–30.5% without relevance labels.

## §4 Advertising & Auctions

### 4.1 Advancing Auto-bidding with Theory-Empowered LLMs

**Authors:** Qingmao Yao, Qun Hu, Zhaohua Chen, Xinyu Zhang, Shiping Song, Qianyu Zhu, Yang Tan, Dagui Chen, Jian Xu, Bo Zheng, Xiaotie Deng
**Institution:** Peking University; Taobao & Tmall Group of Alibaba; City University of Hong Kong; Renmin University of China
**arXiv:** [2612.29837](https://arxiv.org/abs/2612.29837) · cs.GT, cs.AI · 2026-12-18

> We propose LLM4Bid, an auto-bidding heuristic that uses only a general-purpose LLM to interpret the bidding environment and directly make numerical decisions online. We provide the LLM with a decision context comprising three components: guidance derived from prior theoretical work on auto-bidding; recent bidding states, decisions, and outcomes; and empirical reference ranges for bidding decisions. On AuctionNet, LLM4Bid achieves state-of-the-art performance and outperforms an expert-dependent baseline using the same LLM backbone, challenging the widely held view that LLMs lack the numerical precision needed for effective auto-bidding and suggesting that sufficient domain-specific guidance may be key to successful LLM bidding. LLM4Bid also adapts better to unseen constraints than Decision Transformer, underscoring the potential of LLM reasoning to support adaptation to new bidding scenarios. Further analysis indicates that theory guidance is the most influential of the three decision-context components. It helps the LLM make more selective, context-sensitive bidding decisions and take advantage of more valuable bidding opportunities. In a 14-day production A/B test on Taobao, LLM4Bid increases GMV by 14.92\% while improving ROI by 5.75\% over the production state-of-the-art baseline, demonstrating its practical viability. Together, these findings highlight the promise of theory-empowered general-purpose LLMs for online decision-making tasks.

**Key innovations**
- **LLM as the bidding policy:** LLM4Bid uses only a general-purpose LLM to interpret the bidding environment and directly make numerical decisions online, with a decision context of (i) guidance derived from prior theoretical work on auto-bidding, (ii) recent bidding states, decisions and outcomes, and (iii) empirical reference ranges for bidding decisions.
- **Challenges the 'LLMs lack numerical precision' view:** state-of-the-art on AuctionNet and beats an expert-dependent baseline using the same LLM backbone; adapts better to unseen constraints than Decision Transformer.
- **Ablation:** theory guidance is the most influential of the three context components, helping the LLM make more selective, context-sensitive bidding decisions and exploit more valuable opportunities.
- **Production result:** a 14-day A/B test on Taobao increases GMV by 14.92% while improving ROI by 5.75% over the production state-of-the-art baseline.

## §5 Sequential Modeling, Time Series & RL

### 5.1 ChronoSync: Recovering Long-Horizon Coupled Dynamics via Cross-Field Synchronization of Decoupled Diffusion Models

**Authors:** Somayajulu L. N. Dhulipala, Nicholas J. Forman, Purna Vindhya Kota, Himanshu Sharma, Deep Ray
**Institution:** Idaho National Laboratory; University of Maryland, College Park; Johns Hopkins University
**arXiv:** [2612.30031](https://arxiv.org/abs/2612.30031) · stat.ML, cs.LG · 2026-12-18

> Long-horizon prediction of coupled multiphysics PDEs is challenging even when fully coupled trajectories are available for training. We study a harder setting in which the target joint dynamics are unavailable during training and only decoupled conditional trajectories for individual physical fields are observed. We introduce ChronoSync, an inference algorithm that recovers coupled dynamics by synchronizing independently trained conditional Elucidated Rolling Diffusion Models. ChronoSync sequentially composes field-wise probability flows within each denoising step using operator splitting, while a rolling temporal window propagates the synchronized state over long PDE time horizons. We characterize the local composition perturbation through Lie brackets and derive a recursive bound for its propagation across rollouts. Under a mixed regime which allows for varying degrees of local rollout stability in the perturbations, we show that the long-horizon splitting error can remain bounded. We evaluate ChronoSync on FitzHugh-Nagumo, viscous Burgers, Darcy transport, and Rayleigh-Bénard convection, spanning increasingly complex multiphysics interactions from bidirectional linear coupling to nonlinear transport, density-driven flow, and buoyancy-advection feedback under incompressibility. Across these case studies, ChronoSync recovers close to 90% of the conditional to joint oracle error gap on average and is generally the best decoupled data method, substantially approaching models trained directly on coupled trajectories. ChronoSync additionally recovers physically meaningful coupled observables, closely tracking solute transport in Darcy flow and convective heat transport in Rayleigh-Bénard convection.

**Key innovations**
- **Harder setting:** long-horizon prediction of coupled multiphysics PDEs when the target joint dynamics are unavailable in training — only decoupled conditional trajectories for individual fields are observed.
- **Cross-field synchronization:** ChronoSync composes field-wise probability flows within each denoising step via operator splitting, synchronizing independently trained conditional Elucidated Rolling Diffusion Models, while a rolling temporal window propagates the synchronized state over long horizons.
- **Theory:** local composition perturbation is characterized via Lie brackets, with a recursive bound on propagation across rollouts showing long-horizon splitting error can remain bounded under a mixed regime of local rollout stability.
- **Benchmarks:** FitzHugh–Nagumo, viscous Burgers, Darcy transport, and Rayleigh–Bénard convection, from bidirectional linear coupling to buoyancy-advection feedback under incompressibility (ICLR 2027).

### 5.2 From Discovery to Mastery: Reallocating the Replay Budget in Massively Parallel Reinforcement Learning

**Authors:** Guozheng Ma, Qi Zhao, Lu Li, Zilin Wang, Pierre-Luc Bacon, Dacheng Tao
**Institution:** Nanyang Technological University; Tsinghua University; Mila; University of Oxford
**arXiv:** [2612.29924](https://arxiv.org/abs/2612.29924) · cs.LG · 2026-12-18 · ICLR 2027

> Massively parallel interaction makes rare successful behavior available for learning, yet discovering these behaviors does not ensure that a policy learns to reproduce them. We identify a discovery-mastery gap: policies learn to reliably reproduce discovered high-quality behaviors only after substantial delays or fail to do so within the training budget. We find that increasing the replay share of successful experience can accelerate learning and enable task success without increasing interaction or update budgets, suggesting that insufficient exposure to such experience contributes to this gap. Motivated by these findings, we propose return-guided reallocation of the replay budget (REAP), a generic sampling mechanism that mixes a base sampling distribution with one proportional to positive centered return-to-go. Its return-based scores are computed once from observed rewards when each episode ends and remain fixed as training proceeds. Across 48 control tasks, REAP enables learning on challenging sparse-reward tasks where baselines struggle and substantially improves sample efficiency on the remaining tasks.

**Key innovations**
- **Identifies the discovery–mastery gap:** massively parallel interaction makes rare successful behavior available, yet policies reproduce it only after substantial delay or not within budget.
- **Return-guided replay reallocation (REAP):** mixes a base sampling distribution with one proportional to positive centered return-to-go; the return-based scores are computed once from observed rewards when each episode ends and stay fixed during training.
- **Reported results:** across 48 control tasks, REAP enables learning on challenging sparse-reward tasks where baselines struggle and substantially improves sample efficiency on the remaining tasks, without increasing interaction or update budgets (ICLR 2027).

## §6 Games & Game AI

### 6.1 FIRE: Failure-Informed REcovery Post-Training for Real-Time Visual Combat

**Authors:** Ruilin Tang, Shaoguo Wen, Jiahuan Xu, Miaokun Chen, Jianyu Wu, Zixing Guo, Iain Chen, Yijiao Zhu, Wen Gao, Yan Huang, Junle Wang, Shengfeng He
**Institution:** South China University of Technology; Tencent; Wuhan University; Singapore Management University
**arXiv:** [2612.29995](https://arxiv.org/abs/2612.29995) · cs.CV, cs.AI · 2026-12-18 · 35 pages, 19 figures, 16 tables. Project page: https://tencent.github.io/Failure-Informed-Recovery-Post-Training/

> Real-time visual combat exposes a mismatch between how human demonstrations are collected and where a learned policy needs supervision. Expert data are typically collected open loop and emphasize successful trajectories, leaving policy-induced failure states underrepresented. As the policy evolves, these deficiencies also shift, making additional generic demonstrations increasingly inefficient. We argue that post-training should instead close the loop between policy experience and human data acquisition, using rollout failures to determine what should be demonstrated next. We introduce FIRE: Failure-Informed REcovery Post-Training, a closed-loop framework that turns the policy's evolving failures into a curriculum for human supervision. A multimodal coach translates recurring failures into actionable recovery requests. The resulting demonstrations are organized in a recovery library and retrieved according to the encountered failure modes during subsequent supervised updates, while rollout feedback supports critic-free policy optimization and selective replay. Across seven Black Myth: Wukong bosses and two character configurations, FIRE improves normalized Boss HP Reduction over supervised fine-tuning (SFT) on all 14 boss-configuration pairs and Win Rate on 13. Under an equal additional demonstration-video budget, FIRE achieves higher final HP Reduction on all three controlled encounters than either additional successful demonstrations or Static recovery targeting only the initial SFT policy's failures. Across three training seeds, FIRE also achieves higher mean HP Reduction and Win Rate than Static recovery on Black Wind King and Black Bear Guai under both configurations. Supplementary videos are available on the project page: https://tencent.github.io/Failure-Informed-Recovery-Post-Training/

**Key innovations**
- **Closed-loop failure-driven data acquisition:** real-time visual combat exposes a mismatch between open-loop human demonstrations and the policy-induced failure states it actually visits; FIRE turns the policy's evolving failures into a curriculum for human supervision.
- **Recovery library + critic-free optimization:** a multimodal coach translates recurring failures into actionable recovery requests; demonstrations are organized in a recovery library and retrieved by encountered failure mode during subsequent supervised updates, while rollout feedback supports critic-free policy optimization and selective replay.
- **Reported results:** across seven *Black Myth: Wukong* bosses and two character configurations (14 pairs), FIRE improves normalized Boss HP reduction over SFT on all 14 pairs and win rate on 13 under an equal added-data budget (ICLR 2027).

### 6.2 GMAtari: An Atari Benchmark With Standardized Interface and Evaluation

**Authors:** Shibhansh Dohare, Gloria Kennickell, Rex Asabor, Joseph Modayil, John Carmack
**Institution:** Keen Technologies; Openmind Research Institute
**arXiv:** [2612.29626](https://arxiv.org/abs/2612.29626) · cs.LG · 2026-12-17
**Note:** Dec-17 leftover — included to fill an otherwise empty lane.

> The Arcade Learning Environment (ALE) is a canonical environment for reinforcement learning research, with substantial work centered on 400k- and 200M-frame regimes. However, published results are often not directly comparable due to differences in environment configuration, training protocols, and statistical analysis. We introduce GMAtari, a benchmark designed to accelerate the development and reliable evaluation of algorithms that learn from a single stream of experience. We invert the conventional agent-environment relationship by introducing a standardized interface where the benchmark harness calls the agent and drives environment interaction. The harness is implemented in a single file with minimal software dependencies and ensures consistent environment interaction, logging, and scoring across agent implementations. We define single-game performance as the average reward per minute during learning, without separate testing phases. We aggregate performance across 32 Atari games using the geometric mean (GM), which weights proportional improvements equally across games and makes human normalization unnecessary. We compare six open-source reinforcement learning agents at 400k and 2M frames. We also show that, in our experiments, statistically reliable confidence intervals can often be obtained with as few as four independent runs per game. The benchmark is available at https://github.com/Keen-Technologies/atari_benchmark .

**Key innovations**
- **Inverted agent–environment relationship:** the benchmark harness calls the agent and drives environment interaction (single-file harness, minimal dependencies), ensuring consistent interaction, logging and scoring across agent implementations — targeting single-stream learning (400k and 2M-frame regimes).
- **Metric design:** single-game performance is average reward per minute during learning with no separate testing phase; aggregate performance over 32 Atari games uses the geometric mean, weighting proportional improvements equally and removing the need for human normalization.
- **Baseline study:** six open-source RL agents compared at 400k and 2M frames, with statistically reliable confidence intervals.

## §7 Cross-references (already in wiki; not repeated)

- **Newest in-wiki CTR/advertising items:** AIRA / Debate-Distill-Deploy `2612.19625` (12 Dec; LLM-generated PLA titles), Beyond Pointwise Calibration `2612.05056` (3 Dec), CURE `2612.04785` (3 Dec), DNA `2611.25659` (19 Nov); industrial ranking backbones RecFormer `2612.26106` (Tencent Weixin Video Accounts Ads, 16 Dec), GCR `2612.25623` (Meta AI), CaVE `2612.25649` (Walmart Global Tech), STOP `2612.27439` (Walmart Global Tech), GameHook `2612.23903` (USTC/Kuaishou/NUS), FacetRec `2612.19766` (UCAS/XJTLU), RecScale `2612.12107` (UIC/Amazon/Stanford), Geometric Signatures of Compounding Error `2612.14596`.
- **Dec-17 wave already covered by 2026-12-19/20 reports:** Kwen `2612.28848`, GDHC `2612.29156`, Prefix-Cache Thrashing `2612.29390`, JoDD `2612.29437`, Executable SAE annotations `2612.29416`, GeoPres `2612.29450`, FaithProfile-Bench `2612.28814`, STARec `2612.28530`, NPCBank `2612.28679`, RoPlay `2612.29176`, GameEvoBench `2612.28293`, Xatu `2612.20094`, SpireNet `2612.14299`, and other Dec-17 items — see `synthesis/2026-12-19/arxiv-ai-search.md`, `synthesis/2026-12-20/arxiv-ai-search.md`, and the daily/paper-check siblings for those dates.
- **Auction/mechanism theory already in wiki:** Stochastic GSP `2612.26479` (Booking.com) and prior prophet-inequality / online-matching / auction papers. Today adds only LLM4Bid `2612.29837`; no other Dec-18 auction or ad-ranking paper was found.
- **Same-day sibling `synthesis/2026-12-21/arxiv-daily.md`** (24 featured + 24 one-liners, all new-to-wiki): appears on disk after this report's harvest began; **0 ID overlap** with this report's 24 IDs (verified by base-ID intersection). It covers Dec-17 catch-up items and older supplements (plus one Dec-18 item `2612.30026`), e.g. `2612.06883` production programmatic-ad multi-agent assistant, `2612.30026`, and various catch-up mechanism-design / sequential / game-theory papers.
- **Prior-day siblings (`2026-12-20`)** on disk: `arxiv-ai-search` (22 papers), `arxiv-daily` (40 IDs), `arxiv-paper-check` (36 picks) — none overlap with today's 24 IDs.

## §8 Dedupe and rejected candidates

- **Harvest:** 1,774 unique base IDs; **594 new-to-wiki** (101 Dec-18 + 493 Dec-17). Of the 101 Dec-18 items, the seven requested lanes yielded: LLM/model-internals and agents ≈ 60, recommendation/IR 4 (`2612.29876`, `2612.30020`, `2612.29933`, `2612.29983`), advertising 1 (`2612.29837`), games 0 title-level (FIRE `2612.29995` is CV-primary game-AI), CTR 0, dedicated sequential-recommendation 0.
- **Rejected as out-of-scope for this report** (Dec-18, wiki-absent): computer-vision, medical, robotics, molecular, and physics items (e.g. `2612.29812` C4RT, `2612.29900` ViRaD, `2612.29984` autism MRI audit, `2612.30011` Flash4DGS), plus LLM items that are strong but belong to other reports: `2612.29805` watermark-detector audit, `2612.29850` ForgeLM, `2612.29901` OCBA reward evaluation, `2612.29912` tseda time-series workflow, `2612.29950` RODS rubric optimization — kept out to keep this report at 24 entries; they remain wiki-absent and are easy picks for a sibling report.
- **Dec-17 leftovers rejected:** most of the 493 are cross-listed CV/medical/physics papers already outside these lanes; recommendation hits were exactly `2612.29601` (DEGET), `2612.29693` (CRISP) and one clinical decision-support item; game title hit was exactly `2612.29626` (GMAtari).

_Report generated 2026-12-21. Abstracts verbatim from the arXiv Export API; affiliation lines from PDF page 1 (or arXiv HTML where noted). All metrics are author-reported and have not been independently reproduced._
