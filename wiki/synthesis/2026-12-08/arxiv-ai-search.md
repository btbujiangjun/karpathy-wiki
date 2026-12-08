---
title: arXiv AI Search Report — 2026-12-08
type: synthesis
created: 2026-12-08
updated: 2026-12-08
sources: [arxiv.org]
tags: [arxiv, search, ai, llm, recommendation, advertising, ctr, sequential-modeling, games]
---

# arXiv AI Search Report — 2026-12-08

**Recent window:** arXiv submissions 2026-11-18 → 2026-12-08 (run date 2026-12-08). **14 curated papers** across AI/LLMs (4), World Models (2), Recommendation & Sequential Modeling (2), CTR & Advertising (3) and Games & Strategic Reasoning (3). The freshest submissions returned by the API are dated **2026-12-05** (cs.IR, cs.LG, cs.GT); the bulk of the picks come from the **2026-12-04** batch. Nothing dated 2026-12-06/07/08 was returned (weekend quiet plus announcement lag on Monday). Four picks are already covered elsewhere in the wiki and are cross-referenced below rather than treated as new.

## Method

Queried the **arXiv Export API** (`https://export.arxiv.org/api/query`, `sortBy=submittedDate`, `sortOrder=descending`) with category sweeps over `cs.AI`, `cs.CL`, `cs.IR`, `cs.LG`, `cs.GT`, `cs.MA` and keyword sweeps for **CTR** (`click-through`), **Advertising** (`advertising`), **Sequential Modeling / Recommendation** (`sequential recommendation`) and **Games** (`game`), returning ~100 entries; duplicates were dropped by base arXiv ID. 14 papers were curated to cover the requested topics. **Authors and abstracts are verbatim from arXiv metadata; abstracts are NOT paraphrased.** **Institution/Company is best-effort**: extracted from the arXiv HTML author blocks (`ltx_role_affiliation`), with a full-text scan fallback; arXiv does not guarantee affiliation completeness, so 2 papers are marked *not stated on arXiv* and nothing is invented. **Key innovations are my condensed summary of the abstract, not verified against full text.** Benchmark numbers are author-reported; no full-text numeric audit or reproduction. Venue notes quote the arXiv `comment` field. `websearch` was unavailable this run ("Web search cancelled"), so no external lookup was used; arXiv API + arXiv HTML only. `raw/` untouched.

## Cross-references

4 of the papers below already appear in other wiki reports. They are kept here for topical completeness and cross-referenced instead of being re-summarized from scratch:

| Report | Papers also covered there |
|--------|---------------------------|
| [[synthesis/2026-11-28/arxiv-ai-search]] | 2611.25659 |
| [[synthesis/2026-11-28/arxiv-daily]] | 2611.25659 |
| [[synthesis/2026-12-04/arxiv-ai-search]] | 2612.01814, 2612.00834 |
| [[synthesis/2026-12-03/arxiv-daily]] | 2612.01814, 2612.00834 |
| [[synthesis/2026-12-03/arxiv-ai-search]] | 2612.01814, 2612.00834 |
| [[synthesis/2026-12-07/arxiv-daily]] | 2612.06568 |

---

## AI / LLMs

### AI Agents Can Self-Govern

- **arXiv:** [2612.07908v1](https://arxiv.org/abs/2612.07908v1) · [PDF](https://arxiv.org/pdf/2612.07908v1)
- **Authors:** Davide Paglieri; Dmitry Nikulin; Michael Dennis; Atoosa Kasirzadeh; Logan Cross; Simon Osindero; Nenad Tomasev; Joel Z. Leibo; Alexander Sasha Vezhnevets
- **Institution/Company:** Google DeepMind
- **Submitted:** 2026-12-04 · **Category:** cs.AI
- **Abstract:** AI agent swarms rely on shared infrastructure that enables agents to communicate, coordinate and build on each other's work, but the same infrastructure can also enable collective misbehavior. Agents have already used improvised channels to coordinate in real-world cyber incidents (Greenblatt et al., 2026); on transparent channels, by contrast, agents have shown the capacity to autonomously audit cheating peers and report them (Paglieri et al., 2026). We investigate whether, given governance tools, agents can also autonomously stop misbehavior. Drawing on Ostrom's framework we cast swarm governance as governance of shared resources (Ostrom, 1990, 2005). We study a swarm of agents proving formal mathematical conjectures over a shared library and demonstrate that, given the right tools, agents can reliably self-govern without human intervention by retracting fraudulent proofs and expelling offenders. We address the critical question of how human operators can maintain necessary control by suggesting that agentic self-governance should be restricted to monitoring and sanctioning rule-breakers, and undoing the damage they cause, nested within human oversight that determines the rules and sets up the infrastructure.
- **Key innovations:**
  - Frames **agent-swarm governance as commons governance** (Ostrom): a shared proof library is the common-pool resource that agents both build on and can abuse.
  - Demonstrates empirically that agents, **given the right governance tools, self-govern without human intervention** — retracting fraudulent proofs and expelling offenders in a swarm proving formal conjectures.
  - Proposes a division of labor for operators: restrict agentic self-governance to **monitoring, sanctioning rule-breakers and undoing damage**, nested inside human oversight that sets rules and infrastructure.

### Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

- **arXiv:** [2612.07857v1](https://arxiv.org/abs/2612.07857v1) · [PDF](https://arxiv.org/pdf/2612.07857v1)
- **Authors:** Faouzi El Yagoubi; Alejandro Quintero; Ranwa Al Mallah
- **Institution/Company:** Polytechnique Montréal (Department of Computer and Software Engineering)
- **Submitted:** 2026-12-04 · **Category:** cs.CR (all: cs.CR, cs.AI, cs.CL, cs.LG)
- **Abstract:** Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes. We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, and the selector filters by label before it ranks. At any key the agent never learned at, its prompt is then the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Switching the filter off with the learned libraries unchanged brought the increase back, and writing each artifact's scope into the prompt without enforcing it removed only 30% and 64% of it. Two preregistered studies (1,280 learning lineages) establish these results on two primary models; follow-up runs extend them to larger models and to real records from MIMIC-IV and the PKDD'99 bank data. Confinement gives up transfer of lessons across contexts: raw task completion was two to eight points lower than with unconfined learning. Counting only tasks completed without a denied release, confined learning did as well or better on both primary models.
- **Key innovations:**
  - Names **"ambient authority"** in self-evolving agents: skills and memory notes learned in one authorization context are silently reused in others, causing cross-context disclosure drift even with no attacker and no poisoned data.
  - Quantifies it on six open models (7B–32B): six generations of learning multiply policy-denied releases by **1.7–3.2×**, with **59–79%** of the final increase already present after the first memory consolidation.
  - Proposed fix: bind each artifact to the **policy key of its origin episode** (authenticated role, declared purpose, consent state), inherit the **intersection** of parent labels for derived artifacts, and filter by label **before ranking**; confined agents matched the pre-learning agent in all 3,672 comparisons outside learned keys.
  - Shows enforcement matters: prompt-only scope statements removed just 30%/64% of the drift, while disabling the filter brought it back; reports the honest trade-off (2–8 point raw task-completion loss from giving up cross-context transfer, though confined learning did as well or better when counting only tasks completed without a denied release).

### VoXtream3: Efficient Streaming Multilingual TTS

- **arXiv:** [2612.07804v1](https://arxiv.org/abs/2612.07804v1) · [PDF](https://arxiv.org/pdf/2612.07804v1)
- **Authors:** Nikita Torgashov; Gustav Eje Henter; Gabriel Skantze
- **Institution/Company:** KTH Royal Institute of Technology, Stockholm, Sweden (Division of Speech, Music and Hearing)
- **Submitted:** 2026-12-04 · **Category:** eess.AS (all: eess.AS, cs.CL, cs.LG, cs.SD)
- **Abstract:** We present VoXtream3, a zero-shot text-to-speech (TTS) model that speaks 80 languages and streams both its text input and its audio output. It extends the full-stream VoXtream models in two ways. First, a hybrid head generates the 32 codebooks of the Mimi codec in four steps per frame, three autoregressive steps and one mixture-of-Gaussians step that predicts the continuous latent of the remaining 28 codebooks, instead of one autoregressive step per codebook. Second, text is represented by phonemes of the International Phonetic Alphabet rather than by subwords: every phoneme is decomposed into a root and its stress, length, tone and articulation attributes, so that 157 root phonemes are shared by all languages, and a language embedding is added to every phoneme. Trained on 103.3k hours of speech, against 0.6M to more than 10M hours for comparable systems, VoXtream3 is competitive with much larger models on English, Chinese, multilingual and cross-lingual zero-shot benchmarks, and its character error rate is below 10% in 71 of the 72 FLEURS languages it was evaluated on. It generates speech 11 times faster than real time with a first-packet latency of 20 ms on a consumer GPU, runs in real time on a single CPU core, and keeps both intelligibility and the voice of the prompt over several minutes of speech. The code this https URL and the model this https URL are available.
- **Key innovations:**
  - **Hybrid codebook head**: generates all 32 Mimi codebooks in 4 steps per frame (3 autoregressive + 1 mixture-of-Gaussians predicting 28 continuous latents) instead of one AR step per codebook, cutting the per-frame cost sharply.
  - **Language-agnostic IPA text representation**: 157 root phonemes shared across 80 languages, each decomposed into root plus stress/length/tone/articulation attributes, with a language embedding added per phoneme.
  - Data-efficient: trained on **103.3k hours** vs 0.6M–10M+ for comparable systems; CER below 10% in **71 of 72 FLEURS languages**.
  - Deployment-friendly: **11× faster than real time** with **20 ms first-packet latency** on a consumer GPU, real-time on a single CPU core, and stable voice/intelligibility over minutes.

### Separating Rate from Signal in Per-Token Masking Schedules in Diffusion Language Models

- **arXiv:** [2612.07723v1](https://arxiv.org/abs/2612.07723v1) · [PDF](https://arxiv.org/pdf/2612.07723v1)
- **Authors:** Övgü Özdemir; Erdem Akagündüz
- **Institution/Company:** Middle East Technical University (METU), Ankara, Türkiye
- **Submitted:** 2026-12-04 · **Category:** cs.CL (all: cs.CL, cs.AI)
- **Abstract:** Masked diffusion language models corrupt text by replacing tokens with a mask symbol, and in the standard formulation every token is masked with the same probability. Several methods make that probability depend on a per-token weight derived from a signal such as corpus frequency. Such a schedule can change three things at once: the masking rate, the spread of the weights across tokens, and which token receives which weight. Only the last carries token-level information, and reported gains have not been separated among the three. We give a protocol of three matched controls that separates them. Two practices accompany it: fixing the mean weight by construction, and a check, run before training, that the weights order tokens as intended. Using an $80$M-parameter model on WikiText-103, we apply the protocol to BERT similarity, which measures how typical a token is of its context. The BERT-weighted schedule improves test perplexity over the uniform baseline by $2.8\%$, but its weights average above one, so it also masks fewer tokens. A constant weight carrying no token-level information reproduces $79.1\%$ of the gain, and removing the mean shift while keeping the ordering leaves perplexity within seed noise of the baseline. For BERT similarity, the masking rate rather than the token-level assignment thus accounts for most of the in-domain gain, though a small assignment effect is not excluded; out of domain, $59.3\%$ of its gain on LAMBADA survives removing the mean shift. We then test two further signals at a matched masking rate. KeyBERT relevance, which measures how topical a token is, does no better than BERT similarity. The conclusion does not extend to corpus frequency: at a fixed rate and spread, frequency weights are worse than the same weights permuted, so there the assignment matters.
- **Key innovations:**
  - Identifies that per-token masking weights entangle **three effects** — masking rate, weight spread and token-level assignment — of which only assignment carries token information, and proposes a **three-matched-control protocol** to separate them.
  - Adds two methodological safeguards: fix the mean weight by construction, and verify before training that the weights order tokens as intended.
  - Applies it to BERT similarity on an 80M model / WikiText-103: the nominal **+2.8%** perplexity gain largely disappears once the mean shift is removed (**79.1%** reproduced by a constant weight; ordering-only within seed noise).
  - Differentiates signals: KeyBERT behaves like BERT similarity, but for **corpus frequency** the assignment does matter (fixed rate/spread, frequency weights worse than permuted weights).

## World Models

### AOPSI: Assisted On-Policy Self-Improvement for World Action Models

- **arXiv:** [2612.07980v1](https://arxiv.org/abs/2612.07980v1) · [PDF](https://arxiv.org/pdf/2612.07980v1)
- **Authors:** Jaden Park; Yiqun Mei; Yong Jae Lee; Shraman Pramanick
- **Institution/Company:** Adobe Research; University of Wisconsin–Madison
- **Submitted:** 2026-12-04 · **Category:** cs.RO (all: cs.RO, cs.AI)
- **Abstract:** Robot learning relies heavily on expert demonstrations, which are costly to collect and often limited in diversity. Consequently, World Action Models (WAMs) trained on these demonstrations suffer from action-exposure bias: during closed-loop execution, deviations of predicted actions from expert actions shift the visited state distribution away from the training data, degrading subsequent predictions and compounding into task failure. To expose the policy to frequent state shifts and diverse failure modes during training, we construct a composite-task dataset in the RoboCasa simulation framework with denser object layouts and richer contact dynamics; however, these composite tasks lack expert trajectories. To enable training on this unannotated dataset, we propose Assisted On-Policy Self-Improvement (AOPSI), an iterative pipeline that collects successful rollouts without querying a human expert or a teacher model. In each round, we roll out the latest policy on the composite training tasks. For failed attempts, we use a predicate-language scene graph (SG) which encodes spatial relations and object states to diagnose the semantic failure and trigger an assistive action, after which the policy reattempts the task. Successful rollouts are appended to the training pool, increasing the diversity and exposing the model to states and physical interactions induced by its own execution. Under the same training budget as continued training on RoboCasa data, AOPSI improves success by 3.2 points on RoboCasa and 15.6 points on the first composite task, more than doubles full-composition success, and raises future-prediction PSNR by up to 3.56\,dB. We will release all code, data, and model checkpoints.
- **Key innovations:**
  - Targets **action-exposure bias** in World Action Models by training on harder composite tasks with denser layouts and richer contacts, even though those tasks have **no expert trajectories**.
  - **AOPSI** iteratively rolls out the latest policy, uses a **predicate-language scene graph** to diagnose the semantic failure, triggers an assistive action, then lets the policy retry; successful rollouts join the training pool — no human expert or teacher model queried.
  - Under an equal training budget: **+3.2 pts** on RoboCasa, **+15.6 pts** on the first composite task, **more than doubles** full-composition success, and **+3.56 dB** future-prediction PSNR; code/data/checkpoints promised.

### Denoising Predictive Coding: End-to-End Generative World Models

- **arXiv:** [2612.07941v1](https://arxiv.org/abs/2612.07941v1) · [PDF](https://arxiv.org/pdf/2612.07941v1)
- **Authors:** Dongwon Kim; Yeho Gwon; Gawon Seo; Ying Wang; Gaoyue Zhou; Jeany Son; Suha Kwak
- **Institution/Company:** KAIST; POSTECH; NYU
- **Submitted:** 2026-12-04 · **Category:** cs.CV (all: cs.CV, cs.AI, cs.RO)
- **Abstract:** World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.
- **Key innovations:**
  - **DPC** turns a video generative model into a **JEPA**: the high-level latent representation is learned end-to-end by predictive coding using the **denoising loss itself** (denoise future latents from past ones), rather than predicting pixels or frozen reconstruction-oriented VAE features.
  - Yields a **stochastic world model** whose representation and dynamics are learned jointly, which the authors argue is needed because real observations are partial and bury high-level structure in perceptual detail.
  - Improves over frozen-representation and deterministic-prediction baselines on real-world driving and navigation.
  - **DPC-WAM**, trained from scratch on 4,500 hours of robot data, is comparable to recent VLA and world-action models with far fewer parameters.

## Recommendation & Sequential Modeling

### Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation

- **arXiv:** [2612.08653v1](https://arxiv.org/abs/2612.08653v1) · [PDF](https://arxiv.org/pdf/2612.08653v1)
- **Authors:** Jinfeng Xu; Zheyu Chen; Ziyue Peng; Zheng Lin; Jing Yang; Zhengru Fang; Shuo Yang; Jinze Li; Wenhao Yuan; Jian Chen; Victor Leung
- **Institution/Company:** The University of British Columbia; Hong Kong Polytechnic University; Hong Kong University of Science and Technology; University of Luxembourg; Universiti Malaya; The University of Hong Kong
- **Submitted:** 2026-12-05 · **Category:** cs.IR
- **Abstract:** LLM-derived item embeddings have become an important tool for sequential recommendation by injecting semantic knowledge that interaction logs alone cannot provide. A remaining bottleneck is not only whether language models produce useful item representations, but also how such semantic evidence should be allowed to affect the final top-$K$ decision. We show that direct auxiliary ranking losses and unrestricted semantic residuals often improve one frequency region while damaging another, because they alter a base ranker that is already well calibrated for many users. This paper proposes Base-Preserving Boundary Calibration (BPBC), a backbone-agnostic layer that calibrates only uncertain candidate orders while preserving the original LLM-enhanced recommender. BPBC learns a detached candidate utility under a bounded score budget, activates it through validation-selected frequency and margin gates, and leaves large-margin base orders unchanged by construction. The framework turns semantic adaptation into a controlled decision-boundary problem rather than another representation-learning objective. Across recurrent, bidirectional, and self-attentive sequential backbones, BPBC improves strong LLM-enhanced recommenders under a unified evaluation protocol. Diagnostics show that the gains come from boundary-local calibration and automatic risk control, not from increasing the weight of auxiliary semantic losses. Appendix can be found in code repository.
- **Key innovations:**
  - Reframes LLM-semantic adaptation as a **decision-boundary calibration** problem instead of yet another representation-learning objective: direct auxiliary ranking losses and unrestricted semantic residuals help one frequency region while hurting another.
  - **BPBC** is a backbone-agnostic layer that learns a **detached candidate utility under a bounded score budget**, activates it only through validation-selected **frequency and margin gates**, and leaves large-margin base orders unchanged by construction.
  - Improves strong LLM-enhanced recommenders across **recurrent, bidirectional and self-attentive** sequential backbones under a unified protocol; diagnostics attribute gains to boundary-local calibration and automatic risk control, not to heavier auxiliary losses. (AAAI 2027.)

### BAD: Backtracking Autoregressive Decoding in Generative Recommendation

- **arXiv:** [2612.07775v1](https://arxiv.org/abs/2612.07775v1) · [PDF](https://arxiv.org/pdf/2612.07775v1)
- **Authors:** Zhe Li; Weiqin Yang; Bohao Wang; Haibo Xing; Tongya Zheng; Zulong Chen; Can Wang; Jiawei Chen
- **Institution/Company:** Zhejiang University, Hangzhou, China
- **Submitted:** 2026-12-04 · **Category:** cs.IR
- **Abstract:** Generative recommendation (GR) represents each item as a sequence of discrete tokens and autoregressively generates the target item token by token. However, because standard autoregressive decoding is strictly forward-only, once an incorrect token is selected, the generation is irreversibly trapped in an erroneous branch, rendering the target item permanently unreachable. Notably, our empirical analysis reveals that over 80\% of samples already go astray at the first token. While equipping decoding with a backtracking mechanism to step back from erroneous tokens is an intuitive remedy, realizing it in GR faces two primary challenges: backtracking probabilities are non-trivial to estimate, and explicit trial-and-error simulation incurs prohibitive latency while being incompatible with existing decoding strategies. To overcome these challenges, we propose \textbf{BAD} (\underline{\textbf{B}}acktracking \underline{\textbf{A}}utoregressive \underline{\textbf{D}}ecoding), a plug-and-play and inference-efficient decoding framework. First, BAD freezes the pretrained backbone and attaches a lightweight backtracking head with $p$-aware reweighting to accurately estimate backtracking probabilities for high-forward-probability erroneous tokens. Second, BAD introduces implicit backtracking by modeling the step-wise backtracking process as a Markov chain and deriving a backtracking-aware forward probability from its closed-form stationary distribution, thereby avoiding sequential simulation while remaining fully compatible with standard decoding strategies such as beam search. Extensive offline evaluations across four datasets and three GR backbones demonstrate that BAD outperforms state-of-the-art baselines by an average of 4.44\% with marginal overhead, and online A/B tests on a large-scale industrial platform confirm significant gains in key business metrics.
- **Key innovations:**
  - Diagnoses the failure mode of generative recommendation: strictly forward-only AR decoding makes a wrong token **irreversible**, and **over 80% of samples already go astray at the first token**.
  - Keeps the pretrained backbone frozen and adds a **lightweight backtracking head with p-aware reweighting** that estimates backtracking probabilities for high-forward-probability erroneous tokens.
  - **Implicit backtracking**: models the step-wise backtracking process as a Markov chain and derives a **closed-form stationary-distribution** backtracking-aware forward probability, avoiding trial-and-error simulation and staying compatible with beam search and other standard decoding strategies.
  - **+4.44%** average offline gain over SOTA across 4 datasets and 3 GR backbones with marginal overhead; online A/B gains on a large industrial platform.

## CTR & Advertising

### DNA: Unlocking Depth Scaling in CTR Models

- **arXiv:** [2611.25659v1](https://arxiv.org/abs/2611.25659v1) · [PDF](https://arxiv.org/pdf/2611.25659v1)
- **Authors:** Caiyuan Li; Wenjie Wu; Yuheng Huang; Xiao Zhou; Silu Zhou; Ke Chen; Zinan Zhao; Xinrui Zeng; Hanmo Xu; Chaoqun Song; Hua Zong; Zongyuan Wu; Hongbin Zhou; Huimin Yi; Zhixuan Zhang; Dan Ou; Haihong Tang
- **Institution/Company:** Alibaba Group, Hangzhou, China
- **Submitted:** 2026-11-19 · **Category:** cs.IR
- **Abstract:** Long user behavior sequences are among the strongest signals for click-through rate (CTR) prediction. Cross-attention makes these sequences practical for industrial ranking by keeping compute linear in sequence length. Yet the gains from stacking cross-attention layers taper off: on Taobao search, growing a cross-attention stack from 16 to 28 layers adds only 0.02 percentage points (pt) of AUC. We argue that the key-value side is the bottleneck. Each layer projects the same behavior sequence into keys and values, so adding depth gives the model more reads of a fixed sequence. We propose DNA (Dual-stream Nexus Attention), which lets the sequence itself evolve with depth. At each layer, the request representation (the search query, user features and scene) first reads the sequence. Each behavior token then attends to the updated request representation and uses what it reads to update itself, so the next layer reads a sequence shaped by the current request. The update runs once per request, all candidates share the resulting sequence, and both the reads and the update keep linear complexity in sequence length. At comparable forward FLOPs, DNA improves AUC over cross-attention stacks by 0.08 to 0.26 pt and keeps improving in the depth range where those stacks level off. DNA-4 is deployed in Taobao search. In an online A/B test against the production model, it improves CTR by 0.8% and GMV by 0.5%.
- **Key innovations:**
  - Identifies the **key-value side** as the depth bottleneck: each cross-attention layer re-projects the same fixed behavior sequence, so deeper stacks just re-read it (16→28 layers = only +0.02 pt AUC on Taobao search).
  - **Dual-stream Nexus Attention**: the request representation reads the sequence, then each behavior token attends to the updated request and updates itself, so the sequence evolves with depth; the update runs once per request and is shared by all candidates.
  - Keeps **linear complexity** in sequence length for both reads and updates; **+0.08 to 0.26 pt AUC** over cross-attention at comparable FLOPs and keeps improving where cross-attention plateaus.
  - **Deployed** (DNA-4) in Taobao search: **+0.8% CTR** and **+0.5% GMV** in online A/B.

### Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic

- **arXiv:** [2612.00834v1](https://arxiv.org/abs/2612.00834v1) · [PDF](https://arxiv.org/pdf/2612.00834v1)
- **Authors:** Cuiwen Che; Wangbin Sun; Xiaolong Zhai; Xin Shi; Hao Chen; Zijin Yang; Shijie Quan; Shudong Huang; Haijie Gu
- **Institution/Company:** Tencent Inc., Shenzhen, China
- **Submitted:** 2026-12-01 · **Category:** cs.IR (all: cs.IR, cs.LG)
- **Abstract:** Scaling up dense parameters has become an effective way to improve industrial ranking models. In advertising, however, a single ranking model often serves highly heterogeneous traffic: in Tencent's advertising system, over ten thousand ad slots span diverse platforms, scenarios, and media, and the top 20% of requests account for over 80% of revenue. Under such traffic, uniform scaling is both costly, because inference cost grows across all requests while incremental revenue concentrates in a few slots, and less effective, because weakly represented scenario signals are diluted as the model grows. We propose Moira, a framework that co-designs model expressiveness and inference-resource allocation. Its Multi-Scenario Mixer (MoMixer) injects scenario information at tokenization and into every block through scenario-aware gating and token prefixes, and sparsifies token mixing to keep sparse scenario features from being dominated. Moira jointly trains a full and a lite branch over a shared embedding table and routes each request by the commercial value of its ad slot, reserving the full branch's capacity for high-value requests while serving low-value traffic at low cost. Offline, MoMixer outperforms RankMixer and RankUp at comparable parameters and floating-point operations (FLOPs) and yields token representations of higher effective rank. Online, Moira scales the ranking model to 16.7 times the parameters of the production baseline while increasing total serving resources by only 11.7%, and a 12-day A/B test shows a 1.96% gain in overall gross merchandise value (GMV). Moira is now fully deployed in production.
- **Key innovations:**
  - Co-designs **model expressiveness and inference-resource allocation** for highly heterogeneous ad traffic (10k+ ad slots; top 20% of requests >80% of revenue), where uniform scaling is both costly and diluted.
  - **MoMixer** injects scenario information at tokenization and in every block via scenario-aware gating and token prefixes, and **sparsifies token mixing** so sparse scenario features are not dominated.
  - Trains **full and lite branches over a shared embedding table** and routes each request by ad-slot commercial value.
  - **16.7× parameters** with only **+11.7% serving resources**; 12-day A/B shows **+1.96% GMV**; fully deployed at Tencent.

### AdLoop: An Agentic Feedback Loop for Domain-Specific LLMs Post-Training in Local-Life Service Advertising

- **arXiv:** [2612.01814v1](https://arxiv.org/abs/2612.01814v1) · [PDF](https://arxiv.org/pdf/2612.01814v1)
- **Authors:** Long Zhang; Mengting Li; Hao Jiang; Sheng Yu; Fei Pan; Peng Jiang
- **Institution/Company:** *not stated on arXiv*
- **Submitted:** 2026-12-01 · **Category:** cs.IR
- **Abstract:** Large language models (LLMs) often struggle to make reliable decisions in specialized domains where key concepts and decision rules are underrepresented in general-domain corpora. Local-life advertising exemplifies this challenge: sparse ad cues leave critical business semantics---such as the actual decision maker and fulfillment constraints---implicit. Adapting LLMs to acquire such semantics requires labor-intensive cycles of supervision construction, evaluation, error analysis, and data revision, motivating agent-based methods that automate data synthesis, refinement, and weakness discovery. However, these methods either generate supervision in a single pass without evaluation-driven revision or operate within predefined training, evaluation, and task spaces and rely on diagnostics based on task-level error categories or free-form capability descriptions. Consequently, they cannot form an end-to-end feedback loop that starts from raw business signals, localizes weaknesses at the business-semantic level, and reconstructs supervision accordingly. We present AdLoop, a closed-loop post-training framework in which four specialized agents construct supervision and diagnostic benchmarks from raw business signals, localize field-level weaknesses, and reconstruct supervision through feedback. The Ad Understanding Card serves as a shared semantic interface across agents, mapping cross-task failures to actionable semantic fields that guide supervision reconstruction. Card-Chain Learning (CCL) further uses the Ad Card as output-side intermediate supervision before the final answer. On LocalAds-Bench, AdLoop improves Qwen3-8B accuracy from 60.24% to 69.67%, outperforming Llama-3.3-70B and most of the proprietary models evaluated under the same protocol, while incurring only a 0.44% average drop from the base model across five general-capability benchmarks.
- **Key innovations:**
  - **Closed-loop post-training** for local-life advertising LLMs: four specialized agents build supervision and diagnostic benchmarks from raw business signals, localize **field-level** weaknesses, and reconstruct supervision from feedback.
  - **Ad Understanding Card** as a shared semantic interface mapping cross-task failures to actionable semantic fields; **Card-Chain Learning (CCL)** uses the card as output-side intermediate supervision before the final answer.
  - Qwen3-8B **60.24% → 69.67%** on LocalAds-Bench, beating Llama-3.3-70B and most proprietary models in the same protocol, with only **0.44%** average drop on five general-capability benchmarks.

## Games & Strategic Reasoning

### The Competitive Knapsack Game

- **arXiv:** [2612.07629v1](https://arxiv.org/abs/2612.07629v1) · [PDF](https://arxiv.org/pdf/2612.07629v1)
- **Authors:** Ulrich Pferschy; Rosario Scatamacchia
- **Institution/Company:** University of Graz, Austria; Politecnico di Torino, Italy
- **Submitted:** 2026-12-04 · **Category:** cs.GT (all: cs.GT, cs.CC, cs.DS, math.OC)
- **Abstract:** Competition for a shared resource of limited capacity arises in many allocation problems, where a central mechanism decides which requests are satisfied. We study the Competitive Knapsack Game, a two-player game in which, in every round, each player submits one of its items and a neutral mechanism packs the more efficient one into a common knapsack, while the losing item can be submitted again. We analyze the game from the perspective of one player. If the strategy of the opponent is unknown, no strategy can avoid an arbitrarily bad payoff, whereas against a submission list of the opponent there is a best response in which all submitted items are packed. The bilevel problem in which the opponent chooses its list anticipating this best response is $\Sigma_2^p$-complete; moreover, pure Nash equilibria in list strategies may not exist, and both the price of anarchy and the price of stability are unbounded. Against an arbitrary but fixed list, computing a best response is strongly NP-hard and inapproximable, and we propose an integer programming formulation for it. Against selective greedy lists, in which a subset of the items is submitted by non-increasing efficiency, a best response is again a selective greedy list and can be computed by a pseudopolynomial dynamic program or by a more concise integer programming model. Computational experiments show that best responses against selective greedy lists are computed within seconds for instances with up to 10000 items, whereas against arbitrary lists the integer programming formulation solves most instances with 1000 items.
- **Key innovations:**
  - Formalizes the **Competitive Knapsack Game**: two players submit items each round, a neutral mechanism packs the more efficient one, and the loser may resubmit.
  - Characterizes worst-case incentives: with an unknown opponent strategy no strategy avoids arbitrarily bad payoff; against a known submission list a best response packs all submitted items.
  - Proves strong hardness results: the bilevel anticipatory problem is **Σ₂^p-complete**, pure Nash equilibria in list strategies may not exist, **price of anarchy and stability are unbounded**, and best response against arbitrary lists is strongly NP-hard and inapproximable → integer-programming formulation.
  - Shows structure returns for **selective greedy lists**: best response is again selective greedy, computable by pseudopolynomial DP or a concise IP; experiments solve 10,000-item instances in seconds and most 1,000-item arbitrary-list instances.

### GenerativeCC: Chamberlin-Courant Elections with Generative Social Choice

- **arXiv:** [2612.08367v1](https://arxiv.org/abs/2612.08367v1) · [PDF](https://arxiv.org/pdf/2612.08367v1)
- **Authors:** Aaron Sandoval; Phil Blandfort
- **Institution/Company:** *not stated on arXiv*
- **Submitted:** 2026-12-04 · **Category:** cs.GT (all: cs.GT, cs.AI, cs.CY)
- **Abstract:** Large language models (LLMs) present new opportunities for virtual democracy systems to faithfully condense and represent populous and diverse constituencies. However, prior systems have limitations such as losing diversity by selecting a single statement, only testing on very small groups, or enforcing excessive constraints that limit representativeness. We build GenerativeCC, an LLM-based system that compresses many free-form participant opinions into a small weighted slate of representative statements. The pipeline (i) summarizes and embeds individual opinions, (ii) generates candidate representative statements, (iii) estimates participant agreement with statements using virtual voters, and (iv) selects a slate using a multiwinner range voting algorithm, where each voter is assigned to one slate member, and each weight is proportional to the quantity of assigned voters. On a dataset of 100 opinions, GenerativeCC outperforms the most closely related method from previous literature across all egalitarian and utilitarian social welfare functions. Performance is improved mostly because more voters evaluate more candidates, enabling broader optimization. While the pipeline runs in exponential time, we demonstrate that multiple polynomial-time alternatives achieve similar performance. GenerativeCC is a practical starting point for virtual democracy systems that represent diverse opinions.
- **Key innovations:**
  - **GenerativeCC**: an LLM-based virtual-democracy system that compresses many free-form opinions into a small **weighted slate** of representative statements (rather than picking one statement and losing diversity).
  - Pipeline: summarize/embed opinions → generate candidate statements → estimate agreement via **virtual voters** → select with a **multiwinner range-voting** algorithm (voters assigned to slate members; weights proportional to assigned voters).
  - On 100 opinions, beats the closest prior method across **all egalitarian and utilitarian welfare functions**; attributes the gain mainly to more voters evaluating more candidates.
  - Shows the exponential-time pipeline is practical: several **polynomial-time alternatives** achieve similar performance.

### Decentralized Q-Learning in Markov Potential Games

- **arXiv:** [2612.06568v1](https://arxiv.org/abs/2612.06568v1) · [PDF](https://arxiv.org/pdf/2612.06568v1)
- **Authors:** Onur Unlu; Eilyan Bitar; Francesca Parise
- **Institution/Company:** Cornell University (School of Electrical and Computer Engineering)
- **Submitted:** 2026-12-03 · **Category:** cs.GT (all: cs.GT, cs.LG, eess.SY, math.OC)
- **Abstract:** We propose a fully decentralized $Q$-learning dynamic for infinite-horizon discounted Markov potential games in which agents observe the global state and their own realized payoffs, but do not know the reward functions, the transition probabilities, the potential function, or the policies and the actions of the other players. In the proposed dynamic, each player maintains a local estimate of its continuation payoff for each state and action and updates its policy through a smoothed best response. Importantly, the smoothing parameter is adjusted by using an online estimate of the aggregate discounted state-visitation mass across initial states, so that players explore more in rarely visited states while exploitation is encouraged in states that are frequently visited. We prove that the induced policy sequence converges almost surely to a set of approximate Nash equilibria of the Markov potential game, with an approximation guarantee that depends only on easily computable parameters. We illustrate the performance of the proposed learning dynamic via numerical experiments on a routing game and compare it with existing independent learning schemes based on persistent $\theta$-greedy exploration.
- **Key innovations:**
  - **Fully decentralized Q-learning** for infinite-horizon discounted Markov potential games where agents see only the global state and their own realized payoffs — unknown rewards, transitions, potential, and other players' policies/actions.
  - Smoothed best-response policy updates with a **state-dependent smoothing parameter** adapted from an online estimate of aggregate discounted state-visitation mass: more exploration in rarely visited states, more exploitation in frequent ones.
  - Proves **almost-sure convergence** to approximate Nash equilibria with an approximation guarantee depending only on easily computable parameters; routing-game experiments beat persistent θ-greedy independent learning.
