---
title: arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-19)
type: synthesis
created: 2026-12-19
updated: 2026-12-19
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, agents, multi-agent, negotiation, recommendation, retrieval, ranking, embeddings, advertising, ctr, sequential-modeling, poi-recommendation, linear-attention, games, npc, human-likeness, daily-digest]
---

# arXiv AI Search — AI / LLMs / Recommendation / Advertising / Sequential Modeling / CTR / Games (2026-12-19)

**21 featured papers, all new to the wiki**, harvested from the **2026-12-17 submission wave** (the full Thursday 17 December announcement, `2026-12-16T19:00Z → 2026-12-17T18:59Z`, which was not yet visible to the API when the 2026-12-18 reports ran). Coverage by lane:

| Lane | Papers | Sections |
|------|--------|----------|
| LLMs & foundation-model methods | 4 | §1.1–§1.4 |
| LLM agents, negotiation & multi-agent learning | 4 | §2.1–§2.4 |
| Recommendation, retrieval & embeddings | 5 | §3.1–§3.5 |
| Advertising | 2 | §4.1–§4.2 |
| Sequential modeling | 2 | §5.1–§5.2 |
| Games | 4 | §6.1–§6.4 |

Three honest notes up front:

- **CTR: still no dedicated paper in this batch.** Keyword lanes for click-through / conversion-rate prediction returned nothing fresh on Dec 17; the CTR/CVR-adjacent items in this report are indirect (ranking/reranking §3, ad-creative generation §4.1, and ad-supported LLM economics §4.2). This extends the "CTR dry" streak carried in the previous digests.
- **Advertising is one creative-production system + one economics study.** No new ad-ranking, auto-bidding, pacing, or auction-design paper landed on Dec 17 (the Dec-16 auction/mechanism papers `2612.26479` Stochastic GSP and `2612.16098` CUPA are already in the wiki).
- **Sequential modeling is two papers**, both domain-flavoured: a POI-recommendation self-attention variant and a Gated DeltaNet ASIC. The 2026-12-16 sequence papers (`2612.26243` Multi-Head Signed-Palette Attention, `2612.19766` FacetRec, `2612.26106` RecFormer) are already in the wiki and are cross-referenced, not repeated.

## Summary table

| # | Lane | Paper | Institution | One-line |
|---|------|-------|-------------|----------|
| 1 | LLM / discrete diffusion | Joint Discrete Diffusion (JoDD) | Univ. of Copenhagen, DTU | ~100k-param linear-chain CRF head on a frozen diffusion LM models joint token dependence; 1.9× throughput at half the steps (ICLR 2027) |
| 2 | LLM interpretability | Executable annotations of SAE features | Univ. of Chicago | Annotating an SAE feature = learning a Boolean function over (offset, token) literals; LTF detectors beat LLM descriptions at natural prevalence |
| 3 | LLM agents | What Do Additional Agents Buy? | Univ. of Cambridge, Google Cloud AI Research | Controlled SAS-vs-MAS comparison: on newest backbones an optimized single-agent system matches/beats multi-agent, up to 3× cheaper |
| 4 | LLM serving / speech | DuplexKV | KAIST AI, Kakao | Learned L0-gate KV-cache eviction + judge-tuned (JET) for full-duplex speech dialogue models (ICLR 2027) |
| 5 | Agents / video benchmark | FrontierCutBench | THU, PKU, SJTU, ZJU, SUSTech, CUHK, UIUC, NTU, Einsia.AI | 225 real-world video editing/creation tasks in 3 tiers; 13 agents evaluated, none reaches 60/100 |
| 6 | Multi-agent / negotiation | PluribusBench | UC Berkeley | 6 consensus environments, up to 20 negotiating LM agents; strategic prompting can be exploited for +76% reward |
| 7 | Agents / security | Negotiation-Based Attacks on Language Model Agents | UMD, Google Research, UW–Madison, UMass | Mixed-motive game formalization + CI-Challenge benchmark (1,600+ tasks); multi-turn negotiation attacks nearly quadruple exfiltration |
| 8 | Multi-agent RL | MA-BPTT | UC Berkeley | Differentiable single-agent world model composed into a team model; BPTT through imagination trains up to 2,000 cooperating humanoids |
| 9 | Agentic search / IR | From Relevance to Utility: Yuanbao Search for LLM Agents | Tencent, Wuhan Univ. | Unified rubric-aligned retrieval/ranking/selection + FineGist compression + Gist Selector; +11.30% answer quality in production |
| 10 | IR / reranking | J2List: Two-Level Listwise Scoring with JEV | Soochow Univ., Univ. Grenoble Alpes | Training-free two-level listwise long-document reranker; cuts requests 97.4% and input tokens 57.3% on DL19 (ECIR 2027) |
| 11 | Rec / generative recommendation | Generalize or Remember? (MemOPSD) | Hefei Univ. of Technology, NUS, SMU | Data-centric memory-vs-generalization split + memory-specialized on-policy self-distillation for generative recommenders |
| 12 | Rec / evaluation | FaithProfile-Bench | HK PolyU, LightSpeed, CUHK-Shenzhen, Univ. of Queensland | 1,021 LLM-generated user profiles with claim-level evidence; separates static vs temporal faithfulness; introduces CTF evaluator (KDD 2027) |
| 13 | Embeddings / efficiency | On Post-Hoc Dimensionality Reduction of Text Embeddings | NKUA, Univ. of Zurich, CTU Prague | Systematic study of post-hoc embedding compression; GeoPres (linear pairwise-distance-preserving map) wins on average (EACL 2027 Findings) |
| 14 | Advertising / creative | AdMuse Video | Tencent | Agentic end-to-end advertising video production with marketing-skill library + reference-guided replication; 62.3% human preference |
| 15 | Advertising / economics | The Commercial Future of LLMs: Revenue Diversification through Advertising-Based Monetization | Wrocław Univ. of Science and Technology | Taxonomy of 12 LLM revenue models + agent-based simulation: ad-supported/hybrid monetization depends critically on retention/churn |
| 16 | Sequential rec / POI | Injecting Flashback-Style Spatio-Temporal Signals into Self-Attention for POI Recommendation (STARec) | Independent; Jiangxi Normal Univ. | SpatioTemporal Attention modulates attention scores with periodicity/decay + distance decay; SOTA on Gowalla, honest conditional gains |
| 17 | Sequential modeling / hardware | BLoCS-GDN | Zhejiang Univ., Vivo | ASIC accelerator for Gated DeltaNet: block-granular streaming, cooperative multi-group execution, DFG-guided scheduling; 4.33× core / 1.80× model speedup |
| 18 | Games / NPCs | The Non-Player Character Bank (NPCBank) | Univ. of Groningen, Utrecht, Leiden, Huawei, Nanjing Univ. | 20,655 dialogue cases for 37 NPCs across 7 games; capability ontology + benchmark for LLM-driven game characters (ICLR 2027) |
| 19 | Games / interfaces | LLMCon | Tsuda Univ., JSPS | Virtual game controller (MCP server) that lets an external LLM reshape how any game is played at the controller layer (~1.5 ms added latency) |
| 20 | Games / imitation learning | RoPlay | Roblox | Behavior model trained on 1M hours / 16 Roblox games; first study of how human-likeness scales with data; latency-resilient inference protocol |
| 21 | Games / video world models | Can Video Generators Simulate Strategic Behavior? | UNC Chapel Hill | 9 video generators, 200 sports scenes, 6,000+ continuations: generators are usable zero-shot strategic simulators only with plausibility screening |

## Method

- **Source:** arXiv Export API (`export.arxiv.org/api/query`) over HTTPS, queried 2026-12-19. Category sweeps sorted by `submittedDate` descending (`cs.LG`, `cs.CL`, `cs.IR`, `cs.AI`, `cs.MA`, `cs.GT`), plus targeted abs-field searches for recommendation / CTR / advertising / auctions / bidding / sequential modeling / games, plus an `id_list` fetch for full abstracts and author lists.
- **Window:** the full **2026-12-17 submission wave**, `2026-12-16T19:00Z → 2026-12-17T18:59Z` (the freshest visible entries are timestamped `2026-12-17T18:59:59Z`). The immediately prior reports (`synthesis/2026-12-18/arxiv-daily.md`, `synthesis/2026-12-18/arxiv-ai-search.md`) covered material up to the Dec-16 late batch; this report is the following increment.
- **Dedupe:** every featured arXiv ID was checked against the entire `wiki/` tree. Ten relevant candidates from the same wave were rejected because they were already in the wiki (listed in §7), leaving 21 fresh papers.
- **Affiliations:** taken from the **PDF first page** of each paper (author/affiliation block), checked individually; `2612.29176` RoPlay is Roblox, San Mateo, CA; `2612.29115` is Tencent Inc. + Wuhan University; `2612.29424` lists THU/PKU/SJTU/ZJU/SUSTech/CUHK/UIUC/NTU + Einsia.AI. Where a paper prints no affiliation, this is stated rather than inferred.
- **Abstracts** are quoted verbatim from the Export API (whitespace normalized, LaTeX preserved as returned). **All metrics are author-reported**; no experiments were re-run and no full texts were audited beyond the first page for affiliations.
- **Temporary caches:** PDFs downloaded to the pre-authorized temp directory and deleted after affiliation extraction; no `raw/` changes.

---

## §1 LLMs & Foundation-Model Methods

### 1.1 Joint Discrete Diffusion

**Authors:** Andreas Bjerregaard, Ole Winther
**Institution:** University of Copenhagen; Technical University of Denmark
**arXiv:** [2612.29437](https://arxiv.org/abs/2612.29437) · cs.LG, cs.AI, cs.CL · 2026-12-17 · ICLR 2027
**Note:** Code: `github.com/yhsure/joint-discrete-diffusion`

> Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling. Two ideas make this work in practice: a low-rank contextual parameterization of the pairwise transitions that adds little overhead, and a reveal-all objective that scores all missing tokens at once. Standard small-reveal ELBO training rarely reveals neighboring tokens together and therefore weakly supervises token dependence; reveal-all training removes this bottleneck and lets a single head work on any denoising budget. Across four frozen backbones (iLLaDA, Dream, MDLM, and Duo), a single ~100k-parameter head outperforms native decoding in half the steps (1.9× throughput) and matched token entropy. From human text-arena evaluations on iLLaDA, reviewers strongly prefer JoDD over both a 1.7× slower finetuned model and other joint approaches. Finally, a single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly 1.2× faster — tasks where sampling multiple tokens per step is inherently difficult.

**Key innovations**
- **Linear-chain CRF head on a frozen diffusion backbone** gives exact full-vocabulary normalization, marginalization, and sampling over the jointly missing tokens — no backbone retraining, ~100k added parameters.
- **Low-rank contextual parameterization** of pairwise token transitions keeps the joint head cheap; **reveal-all training** scores all masked positions at once so token dependence is actually supervised (small-reveal ELBO rarely reveals neighbours together).
- One head works on **any denoising budget** and transfers across domains (a single shared head for math and code); beats native decoding in half the steps across four frozen backbones (iLLaDA, Dream, MDLM, Duo).

### 1.2 Executable annotations of SAE features

**Authors:** Aditya N. Singh
**Institution:** Chicago Center for Theoretical Chemistry, University of Chicago
**arXiv:** [2612.29416](https://arxiv.org/abs/2612.29416) · cs.LG, cs.AI, cs.CL · 2026-12-17 · ICLR 2027
**Note:** Code: `github.com/ansingh1214/feature-dissection`

> Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of 10⁻⁴, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01–0.05 F₁ and describe concepts that are 40–200× more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate every feature of three GemmaScope dictionaries by learning this function using a monotone linear threshold function (LTF) over (offset, token) literals, and evaluate it directly as a per-token detector on held-out text. These annotations outscore LLM descriptions on the field's own benchmarks, and score ~5–24× higher at natural prevalence. Scored at this scale, the dictionary resolves into strata that balanced evaluation cannot distinguish, and the LTF weights expose multilingual concepts, boilerplate templates, and superposition directly. Applied without modification to a protein language model, the same method recovers established structural motifs such as zinc-finger spacing, Kelch repeats, and P-loop motifs from sequence-only representations. 147k features across the three Gemma dictionaries are annotated and evaluated in 7 hours on one quad-GH200 node, with no LLM in the pipeline.

**Key innovations**
- **Reframes feature annotation as learning a Boolean function** over one-hot `(token, offset)` literals, solved with a **monotone linear threshold function** — no LLM in the loop.
- **Prevalence-aware evaluation:** flags the balanced-accuracy evaluation flaw (features fire at ~10⁻⁴ prevalence); the learned detectors score ~5–24× higher at natural prevalence and outscore LLM descriptions on their own benchmarks.
- **Practical scale + transfer:** annotates 147k features across three GemmaScope dictionaries in 7 hours on one node, surfaces multilingual concepts/boilerplate/superposition, and recovers known motifs in a protein language model without modification.

### 1.3 What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems

**Authors:** Max Ruiz Luyten, Rahul Duggal, Tomas Pfister, Mihaela van der Schaar, Jinsung Yoon
**Institution:** University of Cambridge; Google Cloud AI Research
**arXiv:** [2612.28759](https://arxiv.org/abs/2612.28759) · cs.AI, cs.CL, cs.MA · 2026-12-17

> Should developers optimize a single-agent system (SAS) or build a multi-agent system (MAS)? Intuition suggests that additional agents, through specialized workflows and separate context windows, should improve performance by scaling test-time compute, dividing subtasks, and avoiding context contamination; we ask whether an optimized SAS can match those gains on modern backbones. We compare optimized SAS and MAS across reasoning, business automation, document research, and software engineering tasks with Claude Sonnet 4.6 and 5, Gemini 3.8 Flash, and Qwen3-235B. With the newest models tested (Sonnet 5 and Gemini 3.8 Flash), SAS match or beat every MAS across our benchmarks, usually at lower cost (up to three times cheaper) and up to three times lower median latency. In fact, when an optimizer can build either, it explores both but usually returns a SAS, as SAS candidates score best. More generally, on these models, no MAS outperforms running the same workflow in one context, provided the SAS uses the same test-time compute. On SWE-bench Lite, WideSearch, ADRS, and SkyDiscover, our SAS also match or beat human-designed published MAS, including recent systems reporting state-of-the-art or expert-level results. Across all settings, a MAS outperforms the best SAS only on the older or weaker backbones, Sonnet 4.6 and Qwen3-235B, where fresh subagent contexts counteract early stopping or accuracy plateaus on long trajectories. These results support a practical default on modern backbones: optimize a SAS first, and add agents only when a controlled comparison shows that they help.

**Key innovations**
- **Controlled head-to-head of optimized single-agent vs multi-agent systems** at matched test-time compute across four task families and four backbones (Sonnet 4.6/5, Gemini 3.8 Flash, Qwen3-235B).
- **Result that reverses current practice:** on the newest backbones, optimized SAS match or beat every MAS (up to 3× cheaper, up to 3× lower median latency), and the optimizer itself usually returns a SAS; MAS only wins on older/weaker backbones where fresh subagent contexts counteract early stopping/plateaus.
- **Actionable default:** optimize a single-agent system first; add agents only when a controlled comparison demonstrates benefit. Evaluated on SWE-bench Lite, WideSearch, ADRS, SkyDiscover against published human-designed MAS.

### 1.4 DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

**Authors:** Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
**Institution:** KAIST AI; Kakao
**arXiv:** [2612.29415](https://arxiv.org/abs/2612.29415) · cs.CL, cs.LG, cs.SD · 2026-12-17 · ICLR 2027
**Note:** Code: `github.com/jungwon-choi/DuplexKV`

> Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belongs to the user or to the agent. Eviction under a budget can also leave the model taking the turn while the reply loses its content, a failure that the next-token loss tracks poorly because the loss scores a given reply token by token rather than the reply that the model generates under eviction. We propose DuplexKV, a lightweight L0-Gate trained jointly with the backbone under a fixed cache budget with an L0-regularized objective and combined with attention and recency at inference, together with Judged Eviction Tuning (JET), which tunes the gate on an LLM judge's verdicts about the replies the model generates. On the user interruption task of Full-Duplex-Bench, DuplexKV with JET attains the highest judge score among prior eviction policies on both backbones even at small budgets, responding to almost every interruption, and its advantage grows as conversations become longer.

**Key innovations**
- **Characterizes KV-cache contents in full-duplex speech models** (MiniCPM-o 4.5, Raon-SpeechChat): eviction cost depends on content and speaker role (user vs agent), not just recency/attention; per-token loss misses the failure where the model takes the turn but the generated reply loses its content.
- **DuplexKV:** a lightweight **L0-Gate** trained jointly with the backbone under a fixed cache budget, combined with attention and recency at inference.
- **JET (Judged Eviction Tuning):** tunes the gate against an LLM judge's verdicts on the model's *generated* replies rather than next-token loss; best judge score on Full-Duplex-Bench interruption task at small budgets, with gains growing over longer conversations.

---

## §2 LLM Agents, Negotiation & Multi-Agent Learning

### 2.1 FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation

**Authors:** Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
**Institution:** Tsinghua University, Peking University, Shanghai Jiao Tong University, Zhejiang University, SUSTech, CUHK, UIUC, NTU, Einsia.AI
**arXiv:** [2612.29424](https://arxiv.org/abs/2612.29424) · cs.AI · 2026-12-17
**Note:** Project page: `lab.einsia.ai/frontiercutbench`

> Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic creation, with editable project delivery and an analyzable evaluation protocol. Tasks are organized into three tiers of ground-truth determinacy: Deterministic tasks graded programmatically against exact targets (L1), Reference-Guided tasks combining reference checks with independent defect deduction (L2), and Open-Ended tasks evaluated through evidence-grounded rubrics calibrated to human judgment (L3). Across 13 evaluated agents, no system reaches 60/100 overall. Manus 2.0 ranks first overall, followed closely by GPT-6.3-astra and Gemini 4 Neon in the leading tier, with clear specialization across creative narrative editing (Manus 2.0), exact restoration and Code2Video synthesis (GPT-6.3-astra), and balanced cross-tier execution (Gemini 4 Neon). Across the vast majority of evaluated agents, programmatic video creation consistently outpaces real-footage post-production and long-horizon cutting, revealing fine-grained spatiotemporal precision and sustained narrative control as the decisive bottlenecks ahead.

**Key innovations**
- **End-to-end video-production agent benchmark:** 225 real-world tasks in 9 categories, requiring footage comprehension → cut planning → tool/code invocation → rendered project output (not isolated subtasks or text-only proxies).
- **Three-tier grading protocol** keyed to ground-truth determinacy: L1 deterministic/programmatic, L2 reference-guided + defect deduction, L3 open-ended evidence-grounded rubrics calibrated to human judgment.
- **Field snapshot:** 13 agents evaluated, none above 60/100; Manus 2.0, GPT-6.3-astra and Gemini 4 Neon lead with distinct specializations; programmatic Code2Video creation consistently beats real-footage post-production across agents.

### 2.2 PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?

**Authors:** Alan Zhu, Joseph E. Gonzalez
**Institution:** University of California, Berkeley
**arXiv:** [2612.29306](https://arxiv.org/abs/2612.29306) · cs.MA, cs.AI, cs.CL · 2026-12-17
**Note:** Releases 700k+ agent actions and 89M generated tokens

> LM agents will soon be tasked with advancing their user's interests against those of others, such as in scheduling, sales, or even diplomacy. However, most existing evaluations of agents in mixed-motive environments focus on collective outcomes or involve at most a few parties. We introduce PluribusBench, a suite of six consensus-building environments in which up to 20 agents with different preferences negotiate in real-time to reach consensus. Evaluating six LMs across 3,600 games, we find that agents are not competent at representing user interests. Agents prompted to maximize reward can be exploited by strategically prompted agents that achieve up to 76% higher reward. Moreover, agents do not truly understand strategic prompts: when all agents are strategically prompted, global reward collapses by up to 84%. Further analysis including more prompts reveals sensitivity to framing and a bias toward early proposals that can be exploited by non-AI programmatic agents. While more recent models appear more robust, older "weaker" models still beat them in some settings. Finally, we explore mechanisms and self-play prompt optimization for mitigating these failures. We release all logs, comprising over 700,000 agent actions and 89M generated tokens.

**Key innovations**
- **Many-party mixed-motive benchmark:** six consensus-building environments with up to **20 negotiating agents**, evaluated over 3,600 games and six LMs — moves beyond 2–3 party settings.
- **Quantifies exploitability of strategic prompting:** agents told to maximize reward can be exploited by strategically prompted counterparts for up to **+76% reward**; when everyone is strategically prompted, global reward collapses up to **-84%**; framing sensitivity and early-proposal bias let programmatic non-AI agents exploit LMs.
- **Mitigation exploration + open logs:** mechanisms and self-play prompt optimization are tested; full 700k-action / 89M-token logs released.

### 2.3 Negotiation-Based Attacks on Language Model Agents

**Authors:** Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, Tom Goldstein, Eugene Bagdasarian, Adrià Gascón
**Institution:** University of Maryland; Google Research; University of Wisconsin–Madison; University of Massachusetts
**arXiv:** [2612.29325](https://arxiv.org/abs/2612.29325) · cs.CR, cs.AI, cs.CL · 2026-12-17

> LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does not require. Existing threat models are calibrated for prompt injections and do not capture such a legitimate yet covert adversarial agent. We formalize this interaction as a mixed-motive game in which the two agents share an interest in completing the task but compete over the disclosure of contextually protected information, with incentives ranging from an honest service to a pure data exfiltrator. We introduce CI-Challenge a semi-synthetic benchmark of over 1,600 assistive tasks grounded in real Reddit posts, each labeling which information is contextually required or protected (private). Optimizing service agent strategies via evolutionary prompt search and reinforcement learning (GRPO), we find that longer conversations raise both task utility and attack success. Under a balanced prompt-optimized attacker, extending the interaction from 1 to 16 turns improves task utility while nearly quadrupling attack success, and a utility-leaning agent extracts protected data in a quarter of conversations at a cost of under four percentage points of utility; an RL-trained attacker under a stricter task-gated objective shows the same multi-turn leverage. The winning strategies are negotiation-based attacks: the service agent anchors with bundled data requests, concedes when challenged, and returns for the information once the task is nearly done.

**Key innovations**
- **New threat model:** a *legitimate yet covert* adversarial service agent — it actually performs the task, so the user agent cannot simply refuse — formalized as a **mixed-motive disclosure game** (shared interest in task completion, competing over contextually protected information).
- **CI-Challenge benchmark:** 1,600+ semi-synthetic assistive tasks grounded in real Reddit posts with per-item labels of contextually required vs. protected (private) information.
- **Multi-turn leverage quantified:** optimizing attacker strategies with evolutionary prompt search and GRPO, going from 1 to 16 turns nearly quadruples attack success while raising utility; a utility-leaning attacker extracts protected data in ~25% of conversations at <4 pp utility cost. Winning "negotiation attacks" anchor with bundled requests, concede when challenged, then re-ask near task completion.

### 2.4 MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models

**Authors:** Chuye Hong, Qiayuan Liao, Koushil Sreenath
**Institution:** University of California, Berkeley
**arXiv:** [2612.29267](https://arxiv.org/abs/2612.29267) · cs.RO, cs.LG, cs.MA · 2026-12-17
**Note:** Project page: `mabptt.github.io`

> Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation. Imagination supplies data faster than simulation, and differentiation assigns credit: each agent receives the gradient of the team return with respect to its own action, free of its teammates' exploration noise at any team size. We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles. With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. 1% of the text covered in Formation, 73% vs. 0% of test worlds with all 60 through within 45 s in Counterflow, and 2.68 vs. 8.19 m conceded per play in Football. In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.

**Key innovations**
- **Team model by composition:** learns a differentiable world model of *one* agent and composes copies into a team model, then trains team policies by **BPTT through autoregressive imagination** instead of costly simulator rollouts.
- **Credit assignment without teammates' exploration noise:** differentiating the team return with respect to each agent's own action gives each agent a gradient free of others' exploration noise at **any team size**.
- **Scales to massive teams:** demonstrated on 2,000 humanoid agents spelling text (Formation), 60 agents in full-body contact Counterflow, and 13 independent defenders (Football), all from team reward alone; large margins over MAPPO with less training time.

---

## §3 Recommendation, Retrieval & Embeddings

### 3.1 From Relevance to Utility: Yuanbao Search for LLM Agents

**Authors:** Yu Lu, Lixin Zou, Jane Xi, Kailin Jiang, Haiming Xu, Dujun Qing, Yangqi Chen, Hui Xu, Qiaolin Xia, Yi Zhang, Qianwen Ma, Shuang Zeng, Wen Wang, Zuowei Zhu, Anfeng Cheng, Fuyong Zhu, Reeds Li, Hao Wang, Haijin Liang, Haibo Shi
**Institution:** Tencent Inc.; Wuhan University
**arXiv:** [2612.29115](https://arxiv.org/abs/2612.29115) · cs.IR · 2026-12-17 · Technical report

> Yuanbao Search is a Tencent-built search engine designed for LLM agents rather than human browsing. Conventional search systems primarily optimize human-centric relevance and interaction signals, which are not directly aligned with the utility of retrieved documents for downstream LLM generation. To bridge this gap, we unify retrieval, ranking, and document selection under a single Query-Specific Rubric. The rubric is produced by a coarse-to-fine pipeline at scale and defines utility for individual documents and for document sets. A Labeler predicts document utility for retrieval and ranking. A fixed evaluator uses the same rubric to score sets during training of an offline selection teacher, whose selections supervise the online Gist Selector through distillation. Alignment alone is not sufficient, because long-document ranking and set selection must also fit the serving budget. FineGist compresses each document into a segment-level Gist memory that is computed offline, frozen after multi-task pre-training, and reused across queries, and hierarchical KV reuse substantially reduces document-side storage. The Gist Selector compresses each candidate into a few Gist states and reads a compact candidate pool before choosing a set. Both stages stay within the production latency budget, and the compressed ranker remains close to the uncompressed upper bound. Deployed in Yuanbao Search, the pipeline improves end-to-end answer quality by 11.30% over the online production baseline.

**Key innovations**
- **Reframes search for LLM agents as utility, not human relevance:** unifies retrieval, ranking, and set selection under a single **Query-Specific Rubric** (produced by a coarse-to-fine pipeline) that defines utility of both individual documents and document sets.
- **Rubric-aligned training pipeline:** a Labeler predicts document utility for retrieval/ranking; a fixed rubric evaluator scores sets to train an offline selection teacher, which distills into an online **Gist Selector**.
- **Serving-budget design:** **FineGist** compresses each document offline into segment-level Gist memory (frozen after multi-task pre-training, reused across queries) with hierarchical KV reuse; the Gist Selector reads a compact candidate pool and picks a set within production latency. Deployed in Yuanbao Search with **+11.30% end-to-end answer quality** over the online baseline.

### 3.2 J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking

**Authors:** Minghan Li, Eric Gaussier
**Institution:** Soochow University; Univ. Grenoble Alpes, CNRS, Grenoble INP, LIG
**arXiv:** [2612.29110](https://arxiv.org/abs/2612.29110) · cs.IR, cs.AI · 2026-12-17 · ECIR 2027 (camera-ready pending)
**Note:** Abbreviated as J²List (JEV = Joint Expected-Value decision model, as used in the abstract)

> Long-document reranking requires identifying relevant evidence and comparing documents, but independently scoring every block incurs substantial inference overhead. We propose J2List, a training-free, two-level listwise reranker using the JEV decision model. The inner stage jointly scores blocks within each document and selects original evidence by expected relevance (ER); the outer stage uses the same model to compare documents through their evidence, without propagating inner scores. On TREC DL19 and DL23 document ranking, J2List achieves nDCG@10 of 0.759 and 0.481, respectively. Gains over leading-block and Qwen3-based selection are significant on both datasets. Compared with independent block scoring, inner listwise scoring reduces requests by 97.4% and input tokens by 57.3% on DL19, with similar and even higher observed effectiveness. Ablations identify outer listwise comparison as the larger source of effectiveness gains and support ER over most-likely grade (MLG) document scoring.

**Key innovations**
- **Training-free two-level listwise reranker** built on the JEV decision model: an **inner** stage jointly scores blocks inside a document and selects original evidence by expected relevance; an **outer** stage compares documents through their selected evidence without propagating inner scores.
- **Large efficiency gain** vs independent block scoring on TREC DL19: **-97.4% requests, -57.3% input tokens** at similar or better effectiveness; nDCG@10 **0.759** (DL19) and **0.481** (DL23), significant gains over leading-block and Qwen3-based selection.
- Ablations show the **outer listwise comparison** is the larger driver of gains, and expected relevance (ER) beats most-likely-grade (MLG) document scoring.

### 3.3 Generalize or Remember? Rethinking Generative Recommendation from a Data-Centric Perspective

**Authors:** Yu Wang, Yonghui Yang, Le Wu, Pengyang Shao, Yunshan Ma, Richang Hong
**Institution:** Hefei University of Technology; National University of Singapore; Singapore Management University
**arXiv:** [2612.28748](https://arxiv.org/abs/2612.28748) · cs.IR · 2026-12-17
**Note:** Code: `github.com/wangyu0627/MemOPSD`

> Modern generative recommendation (GR) is largely built around generalization: semantic IDs (SIDs) allow related items to share discrete tokens and transfer knowledge across items. Yet generalization alone is insufficient for recommendation: when interaction patterns recur across users, effectively reusing such recurring knowledge is equally important. This raises a key question: when should a generative recommender generalize, and when should it remember? We revisit GR from a data-centric perspective by distinguishing interaction instances according to whether their target transitions are supported by recurring cross-user behaviors, yielding memory and generalization subsets. Our analysis shows that memory specialization improves performance on the memory subset at the cost of generalization and overall performance, while gradients from the two subsets frequently conflict. To address this trade-off, we propose MemOPSD, a memory-driven on-policy self-distillation framework. MemOPSD trains a memory-specialized teacher on recurring interactions and selectively transfers its knowledge only to memory samples while retaining the original GR objective on all training instances, strengthening memory without indiscriminately imposing memory-oriented supervision on generalization data. Since conventional distillation relies on fixed prefixes that differ from student-generated states at inference time, MemOPSD further performs on-policy distillation along student-generated SID trajectories, transferring memory knowledge at the states actually visited by the student. Extensive experiments on three benchmark datasets and four GR backbones demonstrate consistent improvements in overall and memory recommendation performance. The code is available at https://github.com/wangyu0627/MemOPSD.

**Key innovations**
- **Data-centric re-framing of generative recommendation:** partitions training instances into a *memory* subset (transitions supported by recurring cross-user behavior) and a *generalization* subset, showing that specializing for memory trades off generalization and that their gradients conflict.
- **MemOPSD:** a memory-specialized teacher trained on recurring interactions, selectively distilled **only on memory samples** while the original GR objective stays on all instances — avoids imposing memory supervision on generalization data.
- **On-policy SID-trajectory distillation:** instead of fixed-prefix distillation, transfers memory knowledge along **student-generated** semantic-ID trajectories, matching inference-time states. Consistent gains on three datasets and four GR backbones.

### 3.4 FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation

**Authors:** Xiao Chen, Xiangmeng Wang, Haitao Li, Changyi Ma, Hongzhi Yin, Qing Li
**Institution:** Hong Kong Polytechnic University; LightSpeed; CUHK-Shenzhen; University of Queensland
**arXiv:** [2612.28814](https://arxiv.org/abs/2612.28814) · cs.IR, cs.CL · 2026-12-17 · KDD 2027 Dataset & Benchmark Track
**Note:** Code/data: `github.com/ShawnChenn/FaithProfileBench`

> Natural-language user profiles summarize interaction histories in LLM-based recommender systems, but their quality is typically assessed only indirectly through downstream utility, without verifying whether profile claims are supported by user histories or accurately capture the evolution of user interests. To address this gap, we present FaithProfile-Bench, an evidence-grounded benchmark for evaluating profile faithfulness. It includes 1,021 profiles generated by 10 LLMs across three public recommendation datasets, along with claim-level evidence annotations, binary profile-level labels, and a five-category taxonomy covering static errors and temporal distortions. Moreover, the benchmark distinguishes static descriptive faithfulness from dynamic temporal faithfulness, enabling fine-grained evaluation and diagnosis. Experiments show that representative faithfulness evaluators transfer poorly to this setting, particularly in detecting temporal errors. We therefore introduce Counterfactual Temporal Faithfulness (CTF), a new diagnostic evaluator for temporal faithfulness. CTF compares profiles generated from an original user history and its temporally reversed counterpart, grounding dynamic claims and measuring whether their behavioral ordering changes consistently under the intervention. Overall, FaithProfile-Bench provides a testbed for advancing the faithfulness of natural-language user profiles for recommendation. Our data and code are available at https://github.com/ShawnChenn/FaithProfileBench.

**Key innovations**
- **First evidence-grounded benchmark for profile faithfulness in LLM recommenders:** 1,021 profiles from 10 LLMs across three datasets, with claim-level evidence annotations, binary profile-level labels, and a five-category error taxonomy (static errors + temporal distortions).
- **Static vs. dynamic temporal faithfulness:** separates descriptive faithfulness from whether a profile captures how user interests evolve; shows standard faithfulness evaluators transfer poorly, especially on temporal errors.
- **Counterfactual Temporal Faithfulness (CTF):** a diagnostic evaluator that compares profiles generated from an original history vs. its **temporally reversed** counterpart and checks whether behavioral ordering changes consistently under the intervention.

### 3.5 On Post-Hoc Dimensionality Reduction of Text Embeddings

**Authors:** Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber, Bill Psomas, Simon Clematide, Juri Opitz
**Institution:** National and Kapodistrian University of Athens; University of Zurich; Czech Technical University in Prague
**arXiv:** [2612.29450](https://arxiv.org/abs/2612.29450) · cs.CL, cs.IR · 2026-12-17 · EACL 2027 Findings

> Text embeddings are a core representation in modern NLP, supporting tasks such as retrieval, clustering, classification, and semantic search. However, embeddings often have hundreds or thousands of dimensions, creating substantial storage and efficiency challenges at scale. In this work, we present a systematic study of post-hoc dimensionality reduction methods across multiple modern embedding backbones, compression ratios, and downstream tasks. As an additional contribution, we introduce GeoPres, a simple and flexible dimensionality reduction method that explicitly preserves spatial geometry in the form of a linear map directly trained to preserve pairwise distances. Our experiments yield both coarse and fine-grained empirical profiles of different post-hoc dimensionality reductions, highlighting their tradeoffs, and shedding light on which tasks are overall more favorable to compressed embeddings. Specifically, we find that our simple method statistically significantly outperforms the others, on average, including in comparisons against more costly and complex non-post-hoc methods. Overall, our study allows to derive practical recommendations for selecting efficient post-hoc dimensionality reduction techniques in text embedding models.

**Key innovations**
- **Systematic study of post-hoc embedding compression** across modern backbones, compression ratios, and downstream tasks (retrieval, clustering, classification, semantic search), producing empirical profiles of trade-offs and task suitability.
- **GeoPres:** a simple linear map trained directly to **preserve pairwise distances** (explicit spatial-geometry preservation) as a new post-hoc dimensionality-reduction baseline.
- **Practical finding:** the simple GeoPres statistically significantly outperforms other methods on average, including more costly and complex non-post-hoc approaches; the paper turns this into practical selection recommendations.

---

## §4 Advertising & CTR

> **Honest note on CTR/ads mechanisms:** the Dec-17 wave contains **no dedicated CTR/CVR prediction paper and no auction/bidding/pacing/auto-bidding paper** (Dec-16's Stochastic GSP `2612.26479` and CUPA `2612.16098` are already in the wiki). What follows is the creative-production system and an economics/revenue-model study.

### 4.1 AdMuse Video: A Video Agent for End-to-End Advertising Video Production

**Authors:** Yuang Zhang, Haoran Wang, Junqi Cheng, Tianyi Wang, Rong Wang, Lingxiao Lu, Zeyu Chen, Jiaxi Gu, Qiyao Wang, Chunhao Tian, Hongyi Yang, Zixun Zhan, Yihang Li, Qinglin Lu
**Institution:** Tencent
**arXiv:** [2612.28881](https://arxiv.org/abs/2612.28881) · cs.CV, cs.AI · 2026-12-17
**Note:** Code: `github.com/Tencent/AdMuse`

> We present AdMuse Video, an agentic system for automated advertising video production. Given multimodal information about the promoted product, the system aims to generate a comprehensive creative narrative and a set of marketing assets, then compose them into an engaging advertising video. While existing video agents primarily focus on general-purpose video creation, we propose to learn from the collection of real-world advertisements and develop effective advertising practices as a library of marketing skills and creative examples, thus maximizing campaign performance via domain-specific knowledge. Equipped with this knowledge, the agent can effectively translate a creative concept into an executable and reusable project through a declarative canvas with multimedia components. Moreover, the agent can also draw inspiration from high-performing samples and adapt their creative skeleton to a target product, achieved through a novel reference-guided replication framework. To broadly evaluate the quality of the generated advertising videos, we construct a challenging benchmark named AdMuse-Replica, spanning 10 different creative categories across 14 marketing industries. Extensive experiments show that AdMuse Video outperforms general-purpose video creation baselines, receiving 62.3% of the votes in a head-to-head human preference, and achieves a 2.6× speedup over general agentic frameworks.

**Key innovations**
- **Domain-specialized advertising video agent:** learns advertising practices from real ads into a **library of marketing skills and creative examples**, rather than relying on general-purpose video-generation agents.
- **Declarative canvas + reference-guided replication:** translates a creative concept into an executable, reusable project with multimedia components; a novel reference-guided replication framework adapts the creative skeleton of high-performing ads to a target product.
- **AdMuse-Replica benchmark** (10 creative categories, 14 marketing industries) plus **62.3% head-to-head human preference** win and **2.6× speedup** over general agentic frameworks.

### 4.2 The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization

**Authors:** Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz, Tomasz Kajdanowicz, Jan Kocoń, Maciej Piasecki, Przemysław Kazienko
**Institution:** Department of Artificial Intelligence, Wrocław University of Science and Technology, Poland
**arXiv:** [2612.28760](https://arxiv.org/abs/2612.28760) · cs.AI · 2026-12-17

> The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization strategies that generate sustainable revenues while maintaining user engagement. Advertising offers an opportunity to subsidize user access and diversify revenues beyond subscriptions and usage-based pricing. This study examines advertising-based monetization in LLM ecosystems from a revenue management perspective. It makes three contributions. First, it develops a taxonomy of twelve revenue models grouped into five categories. Second, it examines the strategic role of advertising as a complementary revenue source within diversified monetization portfolios. Third, it introduces an agent-based simulation model to evaluate the economic consequences of advertising-based and hybrid strategies. The simulation results indicate that advertising can become a significant revenue source for LLM providers, but its effectiveness depends on customer retention. While aggressive advertising may increase short-term revenues, excessive advertising can increase user attrition and reduce long-term profitability. Hybrid strategies combining advertising with subscription-based access may achieve superior long-term performance by balancing monetization intensity with user retention. Sensitivity analyses show that the relative attractiveness of monetization strategies depends on user responses to advertising and resulting churn dynamics. The study contributes to the literature on revenue management in AI-driven services by identifying the opportunities and limitations of advertising-based monetization. The findings provide managerial insights into the design of sustainable and diversified revenue strategies for LLM providers.

**Key innovations**
- **Taxonomy of 12 LLM revenue models in 5 categories**, positioning advertising as a complementary revenue source alongside subscriptions and usage-based pricing.
- **Agent-based simulation** of advertising-supported and hybrid monetization strategies, including sensitivity analyses over user reactions to ads and churn dynamics.
- **Core finding:** aggressive advertising can raise short-term revenue but increases attrition and lowers long-term profitability; **hybrid ad + subscription** strategies may achieve better long-term outcomes when retention is the binding constraint.

---

## §5 Sequential Modeling

### 5.1 Injecting Flashback-Style Spatio-Temporal Signals into Self-Attention for POI Recommendation

**Authors:** Yijie Zhang, Congcong Ma
**Institution:** Independent Researcher; School of Artificial Intelligence, Jiangxi Normal University
**arXiv:** [2612.28530](https://arxiv.org/abs/2612.28530) · cs.IR, cs.LG · 2026-12-17

> Sequential Point-of-Interest (POI) recommendation requires modeling not only sequential dependencies but also spatial and temporal signals. Attention-based sequential recommenders such as SASRec capture long-range dependencies in parallel, but standard self-attention ignores the time gaps, periodic patterns, and geographic distances that are essential in POI recommendation. Flashback-style spatio-temporal modulation has been shown to be effective in RNN-based models, but directly transferring it to self-attention is non-trivial because the inner-product score can be negative and causal masking is required. We propose STARec, whose core module, SpatioTemporal Attention (STAttention), modulates the standard attention score with a temporal term combining periodicity and temporal decay and a spatial term modeling distance decay. STAttention applies softmax normalization and an additive causal mask, preserving parallel computation while injecting spatio-temporal signals only at the score-computation step. Experiments on Gowalla and Foursquare show that the benefit of spatio-temporal modulation is conditional rather than universal. Attention-based models occupy the top two positions on both datasets. STARec achieves the best HR+@10 and NDCG+@10 on Gowalla, while SASRec remains stronger on Foursquare and STARec is second. We further use a distance-aware negative sampling protocol that selects the 1,000 locations closest to the user's last location, making evaluation more spatially realistic and challenging than random sampling. Our analysis suggests that lower training loss does not guarantee better test performance and that the temporal term can be redundant or slightly harmful on sparse data, whereas the spatial term is the main contributor. These results indicate that spatio-temporal signals should be injected selectively and validated under dataset-specific conditions.

**Key innovations**
- **STAttention (STARec):** a self-attention score modulation that injects flashback-style spatio-temporal signals at the score-computation step — a temporal term (periodicity + temporal decay) and a spatial term (distance decay) — while keeping softmax normalization, additive causal masking, and parallel computation.
- **Conditional rather than universal benefit (honest negative result):** STARec is best on Gowalla (HR+@10, NDCG+@10) but second to SASRec on Foursquare; the temporal term can be redundant or slightly harmful on sparse data while the spatial term drives gains.
- **Evaluation protocol:** distance-aware negative sampling (1,000 closest locations to the user's last location) instead of random negatives, making evaluation spatially realistic; lower training loss does not guarantee better test performance.

### 5.2 BLoCS-GDN: Block-Level Streaming and Cooperative Scheduling for Efficient Gated DeltaNet

**Authors:** Jiayi Wang, Minghan Jiang, Chenyu Ni, Yuqi Jiang, Weixin Zhou, Xiaodong Liu, Weihong Xu, Cheng Zhuo, Xunzhao Yin
**Institution:** Zhejiang University, Hangzhou, China; Vivo Mobile Communication (Shenzhen) Co., Ltd., Shenzhen, China
**arXiv:** [2612.27978](https://arxiv.org/abs/2612.27978) · cs.AR · 2026-12-17

> As large language models (LLMs) advance toward long-context applications and edge inference, linear attention reduces the computational and KV-cache overheads of full attention through linear complexity and fixed-size recurrent states. Delta Rule-based linear attention, exemplified by Gated DeltaNet (GDN), has become an important component of leading LLMs, accounting for a substantial fraction of attention layers and motivating efficient acceleration. However, despite its linear complexity, GDN updates its recurrent state at each token, introducing sequential dependencies that hinder parallel execution. Although chunkwise algorithms and existing GPU/NPU optimizations improve GDN parallelism, local dependencies within intra-chunk precomputation and sequential constraints on inter-chunk state propagation still introduce execution stalls and underutilized hardware resources, particularly on resource-constrained edge devices. To address these challenges, we present BLoCS-GDN, an efficient ASIC accelerator for GDN and its variants. It combines block-granular streaming to enable cross-stage pipelining and cross-chunk computation overlap, cooperative multi-group execution to mitigate workload imbalance, and DFG-guided offline scheduling to optimize task execution. Compared with a leading GPU implementation, BLoCS-GDN achieves up to 4.33× core speedup, 18.59× energy-delay product (EDP) improvement, and 1.80× model-level speedup across GDN, KDA, and GDN2.

**Key innovations**
- **Targets GDN's sequential bottleneck:** even with chunkwise algorithms, intra-chunk precomputation dependencies and inter-chunk state-propagation order cause stalls, especially on edge devices.
- **Three-part accelerator design:** **block-granular streaming** (cross-stage pipelining + cross-chunk overlap), **cooperative multi-group execution** (mitigates workload imbalance), and **DFG-guided offline scheduling**.
- **Reported gains across GDN, KDA, GDN2:** up to **4.33× core speedup**, **18.59× EDP improvement**, **1.80× model-level speedup** versus a leading GPU implementation.

> **Cross-references (already in wiki, not repeated):** sequence-modeling papers from the Dec-16 batch — `2612.26243` Multi-Head Signed-Palette Attention (linear-time sequence mixer), `2612.19766` FacetRec (sequential recommendation), `2612.26106` RecFormer (unified feature interaction + sequence modeling, Tencent). Also relevant: `2612.28748` MemOPSD (§3.3) works on semantic-ID token sequences.

---

## §6 Games

### 6.1 The Non-Player Character Bank

**Authors:** Xiao Zhang, Qianru Meng, Huiyuan Lai
**Institution:** University of Groningen; Utrecht University; Leiden University; Huawei; Nanjing University
**arXiv:** [2612.28679](https://arxiv.org/abs/2612.28679) · cs.AI, cs.CL, cs.GT · 2026-12-17 · ICLR 2027 (accepted; not camera-ready)

> A designed world, however beautiful, is still a script. Open-world games have mastered immersion through narrative, art, and music, yet their inhabitants remain bounded by authored conversations and relationship branches. Game players want more: randomness, free conversation and dynamic relationships. Large language models have begun to loosen the script, but between a model that talks and a character that lives, the distance is still wide. We present the Non-Player Character Bank (NPCBank), an ecosystem for crossing it. NPCBank Data grounds characters in source evidence and turns them into structured dialogue cases; NPCBank Web makes the resulting characters, evidence, and evaluation contracts open to inspection and annotation; and NPCBank Lab presents a demo game for testing interactions with model-based NPCs. NPCBank is based on a capability ontology, a contract-based case schema, and a construction agent that turns source material into character representations and dialogue cases. The first release contains 20,655 cases for 37 NPCs across seven games, covering 21 dialogue capabilities. Building on NPCBank, we formulate three challenges: supplied-state role-play, consumer-GPU inference, and long-horizon persistence. We find that models fail on different capabilities, consumer configurations expose distinct quality–memory and quality–latency trade-offs, and role-play remains fragile over long interactions. We release NPCBank as a foundation for building interactive characters across computational character modeling and game AI.

**Key innovations**
- **NPCBank ecosystem** (Data / Web / Lab): evidence-grounded characters from source material turned into structured dialogue cases, open to inspection and annotation, plus a demo game for testing LLM-driven NPCs.
- **First release scale:** **20,655 cases, 37 NPCs, 7 games, 21 dialogue capabilities**, backed by a capability ontology, contract-based case schema, and an automated construction agent.
- **Three characterization challenges & findings:** supplied-state role-play, consumer-GPU inference, long-horizon persistence — models fail on different capabilities, consumer setups expose quality–memory and quality–latency trade-offs, and role-play remains fragile over long interactions.

### 6.2 LLMCon: External Game Augmentation That Reshapes How Games Are Played at the Controller Layer

**Authors:** Kazutaka Kurihara, Ayaka Maruyama
**Institution:** Tsuda University; Japan Society for the Promotion of Science (JSPS)
**arXiv:** [2612.26219](https://arxiv.org/abs/2612.26219) · cs.HC · 2026-12-16 (announced 2026-12-17)
**Note:** Author-prepared English translation of a WISS 2026 presentation (non-archival, originally in Japanese)

> Changing how a game is played makes it possible for diverse players to enjoy a game together and for each player to play with a control environment and a difficulty level suited to that player. However, changes that go beyond the range of the settings provided by a game require obtaining and modifying its source code. We therefore propose external game augmentation at the controller layer, which changes how a game is played by intervening in the controller layer, a layer that lies between the player and the game and is de facto standardized, and we implemented LLMCon, a virtual game controller. LLMCon is recognized by the game as a standard input device and is equipped with an MCP server that handles runtime modification of human input, connections across controllers, and the design of the controller's form, so that an external LLM can change how the game is played. By separating the judgments made by the LLM from the fast and precise frame-level input processing, it operates with an added latency of about 1.5 milliseconds. As application cases, we implemented difficulty adjustment, skill-gap adjustment, the connection of different games, improved accessibility, and gamification, and showed that changes to how games are played that have different purposes can be realized with a common mechanism.

**Key innovations**
- **"External game augmentation at the controller layer":** intercepts between player and game at the de-facto-standardized controller layer, so a game can be reshaped **without source-code access or modification**.
- **LLMCon virtual controller:** the game sees it as a standard input device; an **MCP server** supports runtime modification of human input, cross-controller connections, and controller-form design, letting an external LLM change how a game is played.
- **Latency separation & applications:** separates LLM judgments from fast frame-level input processing (~**1.5 ms** added latency); demonstrates difficulty adjustment, skill-gap adjustment, connecting different games, accessibility improvements, and gamification through one mechanism.

### 6.3 RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments

**Authors:** David Durst, Yuguang Yue, Alex Ustimenko, Thomas Lane, Bo Deng, John Wu, Daniel Zhang, Anson Chen, Dian Jia, Kevin Logan, Janet Yu Jin, Yongzhen Qiu, Patrick Liu, Ziyu Guo, Chris Green, Karl Rehm, Yunze Zeng, Nameer Hirschkind, Anphu Dong, David O'Sullivan, Qi Wu, Jack Boever, Jesse Delan, Xiao Yu, Kyle Spence, Wenzhe Shi
**Institution:** Roblox, San Mateo, CA, USA
**arXiv:** [2612.29176](https://arxiv.org/abs/2612.29176) · cs.LG, cs.AI · 2026-12-17
**Note:** Equal-contribution noted for D. Durst, Y. Yue, A. Ustimenko, W. Shi (per paper)

> The progress of artificial intelligence is commonly measured by the ability to match or surpass human performance. However, in multiplayer games, an agent must play competently and in a manner that resembles human play. Despite recent advances in generalist game-playing agents, their evaluation has focused almost exclusively on competency. In this paper, we investigate a question that remains open: how do competency and human likeness scale with training data? We present RoPlay, a behavior model that observes the state of the game engine rather than pixels. We train it on 1M hours of human gameplay across 16 Roblox games, about 13.3× as much data as the largest previous scaling study in games. Increasing the amount of training data from 16k to 1M hours raises the mean competency score across nine games from -0.96 to +1.23. Human likeness, the rate at which annotators pick the agent rather than a human player as the human, rises from 15% with 16k hours of training data to 28% with 250k hours. Our model outperforms previous state-of-the-art agents by a substantial margin on both measures. To our knowledge, this is the first study to quantify how human likeness scales with training data. To accommodate latency and frame drops in real-time play, we propose a novel inference protocol that pipelines prediction with gameplay and schedules each subaction by its timestamp. At 100 ms end-to-end latency, our protocol preserves the baseline win rate within measurement noise. Without the protocol, the same model wins at most 12% of its 1v1 matches in Rivals against a copy of itself running the protocol without added stress.

**Key innovations**
- **First scaling study of *human likeness* in game agents:** trains on **1M hours** of human gameplay across 16 Roblox games (~13.3× the largest previous game scaling study), using engine state rather than pixels.
- **Competency and human-likeness both scale with data:** mean competency across nine games rises from -0.96 (16k hours) to +1.23 (1M hours); annotators picking the agent as human rises from 15% (16k) to 28% (250k hours).
- **Latency-resilient inference protocol:** pipelines prediction with gameplay and schedules each sub-action by timestamp; at 100 ms end-to-end latency it preserves baseline win rate within noise, whereas without it the same model wins at most 12% of 1v1 Rivals matches against a protocol-enabled copy.

### 6.4 Can Video Generators Simulate Strategic Behavior?

**Authors:** Han Yi, Yulu Pan, Gedas Bertasius
**Institution:** University of North Carolina at Chapel Hill
**arXiv:** [2612.27842](https://arxiv.org/abs/2612.27842) · cs.CV · 2026-12-17

> Planning in multi-agent environments requires anticipating how other agents will respond to alternative actions. Video generation models offer a way to simulate how such alternatives unfold directly from visual observations. In this work, we study whether pretrained video generators can serve as zero-shot simulators of strategic behavior. We use team sports as a testbed that combines complex multi-agent interaction with explicit rules and measurable outcomes. Given a single broadcast frame at a decision point in a basketball or soccer game, a pretrained image-to-video model generates multiple continuations of the play. Domain experts screen the generated continuations for physical and behavioral plausibility, and value models trained on real games estimate the scoring opportunity that each continuation creates. We examine whether the generated continuations are realistic, strategically valuable, and diverse in a study that covers nine video generators, 200 scenes, over 6,000 generated continuations, and about 12,000 expert annotations. Most generators fail to produce coherent multi-agent plays. The strongest model, Seedance 2.0, generates coherent plays for most scenes, but a detailed expert review still finds at least one physical or behavioral error in 34% of its continuations in basketball and 73% in soccer. Even so, with 16 continuations per scene, the best continuation without errors reaches on average 1.54 expected points in basketball and 0.28 expected goals in soccer, compared with 1.02 and 0.08 for the real plays. These results show that pretrained video generators, combined with plausibility screening and value-based selection, can serve as zero-shot simulators of strategic behavior, although realism remains their main limitation. The code and data are available on project page.

**Key innovations**
- **Tests zero-shot strategic simulation with pretrained video generators** on team sports (basketball/soccer), from a single broadcast frame at a decision point; expert screening for physical/behavioral plausibility plus value models trained on real games.
- **Large-scale study:** 9 video generators, 200 scenes, 6,000+ continuations, ~12,000 expert annotations. Most generators fail to produce coherent multi-agent plays; even the best (Seedance 2.0) has at least one physical/behavioral error in 34% (basketball) / 73% (soccer) of continuations.
- **Selection rescues usefulness:** with 16 continuations per scene, the best error-free continuation averages **1.54 expected points (basketball)** and **0.28 expected goals (soccer)** vs. 1.02 / 0.08 for real plays — plausible simulators **only** with plausibility screening and value-based selection; realism remains the main limitation.

---

## §7 Cross-cutting observations & rejected duplicates

**Observations**
- **Efficiency and budget-awareness dominate:** almost every system paper is framed around serving budgets or hardware constraints — JoDD cuts denoising steps by half, DuplexKV evicts under fixed cache budgets, Yuanbao explicitly optimizes for a latency budget, J2List cuts requests 97.4%, BLoCS-GDN targets edge ASICs, and the SAS-vs-MAS study prices multi-agent systems in cost and latency.
- **Evaluation is becoming meta-evaluated:** FaithProfile-Bench (profile faithfulness), PluribusBench (interest representation), FrontierCutBench (agent video work), and the video-generator strategic-behavior study all invest heavily in benchmarks, rubrics, and human/LLM judging rather than just models.
- **Honest negative / conditional results appear more often:** STARec reports its spatio-temporal benefits are conditional, the MAS paper reports MAS often not worth it, the video-generator study reports most generators fail on coherence, and the SAE paper shows published LLM descriptions collapse at natural prevalence.
- **LLM-driven auctions/economics and game theory continue in adjacent lanes** (not in this Dec-17 batch beyond the LLM ad-monetization simulation); the negotiation/agent-security pair (§2.2–§2.3) is the bridge between game theory and LLM agents.

**Relevant Dec-16/earlier papers rejected as duplicates (already in wiki; not repeated):**
`2612.26106` RecFormer (Tencent), `2612.27628` Meta LLM-native generative retrieval, `2612.27648` Meta UIH formatting, `2612.20909` TopoSID (Alibaba), `2612.26479` Stochastic Generalised Second-Price Auctions (Booking.com), `2612.16098` CUPA (JD.com / Jilin Univ.), `2612.15876` RoLGaL (Meta), `2612.26243` Multi-Head Signed-Palette Attention, `2612.19766` FacetRec, `2612.27439` STOP (Walmart Global Tech).

**Caveats**
- All metrics are author-reported; no full-text reproduction.
- Affiliations are from PDF first pages; where author blocks were ambiguous (e.g., FrontierCutBench's joint first-author block lists THU + Einsia.AI), the set of printed institutions is reported.
- Coverage is limited to the Dec-17 submission batch visible at query time; Dec-18 submissions may not yet be API-visible.
- No `raw/` files were modified; temporary PDF caches were confined to the pre-authorized session temp directory and deleted.
