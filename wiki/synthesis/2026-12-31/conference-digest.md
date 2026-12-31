---
title: "Conference & ArXiv Digest — Top Venues / Labs (2026-12-31)"
type: synthesis
created: 2026-12-31
updated: 2026-12-31
sources: []
tags: [conference-digest, arxiv, iclr-2026, iclr-2027, aaai-2026, aaai-2027, kdd-2026, kdd-2027, www-2026, cvpr-2026, icml-2026, neurips-2026, llm, agents, recommendation, ctr, advertising, generative-recommendation, sequential-modeling, auctions, games, code-agents, multimodal, daily-digest]
---

# Conference & ArXiv Digest — 2026-12-31

> **Scope / method**: arXiv API snapshot (queried 2026-12-31, `export.arxiv.org`, sorted by submittedDate desc) across cs.AI/LG/CL/IR/CV/DB/RO and targeted venue/lab keyword queries (ICLR/ICML/AAAI/KDD/WWW/CVPR/NeurIPS/RecSys/SIGIR/ACL/EMNLP; Google DeepMind/OpenAI/Meta AI/Microsoft Research/ByteDance/Alibaba/Tencent/Kuaishou/Baidu/NVIDIA/Anthropic/Apple/Amazon/Netflix). `websearch` was unavailable in this run, so **no official conference program/accepted-list/best-paper pages were scraped**. Venue status is reported only when present in arXiv comments/journal_ref metadata; otherwise items are treated as arXiv preprints. **Affiliations are not reliably exposed in arXiv Atom metadata**; affiliation is listed only when explicitly evidenced (e.g., author comment/PDF-confirmed in-source note) and otherwise marked `not stated in arXiv API metadata (verify PDF)`. Metrics/results are **author-reported** from abstracts/comments and should be read as preliminary unless independently reproduced.
>
> **Indexing note**: arXiv API freshest visible submissions at query time were 2026-12-30 (cs.AI/LG/CL) / 2026-12-29 (cs.IR); no 2026-12-31 submissions were visible. This is likely indexing/announcement lag, not evidence of absence.

## Executive takeaways

- **Ads/recommendation is shifting from pointwise CTR to system-level objectives**: Tencent's AMScale-D distills stronger pCVR teachers into serving models (+0.6–4.3% GMV in 5 production scenarios, author-reported), while auction work warns that relative CTR errors (not just global RMSE) drive winner/price distortions.
- **Generative recommendation credit assignment is getting finer-grained**: Kuaishou/KDD-line work (S2T-PO, HRPO, GR-MARC) pushes session→token/path/prefix credit for long-term engagement/retention; this is closer to production reward-shaping than generic LLM preference tuning.
- **Creative generation for ads is becoming context- and CTR-aware**: AAAI 2027-tagged ContextAd/CoDiA and AdMuse Image optimize ad images/titles with competitive context, multimodal synergy, and CTR/quality reward loops rather than isolated image generation.
- **Agent action spaces and post-hoc recovery are practical bottlenecks**: SQLAct uses SQL as a compact expressive web-agent action space; CUAs gain from lossless speculation (EchoCUA); separate work audits whether LLM agents actually recover from silent tool failures (often memorization, not recovery).
- **Diffusion LLM inference is moving to token-level calibration**: TELL (ICLR 2027 comment) estimates per-token confidence thresholds from offline denoising traces, improving parallel-decoding speed/quality trade-offs without extra training.

## Coverage map (requested venues/categories)

| Requested area | What was found in this snapshot | Evidence strength |
|---|---|---|
| ICML 2026 | Workshop/accepted-tagged arXiv papers (e.g., CARE/Adaptive Calibration, CLOUDSPLAT, 3DPoV) | arXiv comments |
| AAAI 2026/2027 | AAAI 2026 workshop/accepted comments; AAAI 2027 ad-generation papers (ContextAd/CoDiA) | arXiv comments |
| NeurIPS 2025/2026 | NeurIPS 2026-tagged rec/ads/mechanism papers in recent window (e.g., CURE, LLM personas stress test) | arXiv comments / prior digest context |
| ICLR 2026/2027 | CaPPO/ConvT3/Pareto VAE (ICLR 2026), TELL/DG-HCA etc. (ICLR 2027 comments) | arXiv comments |
| KDD 2026/2027 | HRPO KDD 2026 Research Track; S2T-PO accepted KDD 2027 comment; RTB/AdKDD ecosystem in adjacent reports | arXiv comments |
| CVPR 2026 | CVPR 2026 workshop/main-paper comments (SpeeDiff/RoSAMDepth/scene-coordinate reconstruction etc.) | arXiv comments |
| ACL/EMNLP/SIGIR/WWW/CIKM/RecSys 2025-2026 | WWW 2026 oral/accepted tags (GenAIR, MCLMR, CIVER); SIGIR/RecSys/CIKM/ACL/EMNLP official accepted lists not scraped this run | partial (websearch unavailable) |
| LLMs/agents/games/CTR/seq rec/ads/benchmarks | covered below with arXiv links | mixed |

## 1) Recommendation / Sequential Modeling / Generative Rec

### 1.1 From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation
- **中文**：从会话到 Token：面向生成式推荐长期用户参与的路径级信用分配
- **Authors**: Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao, Wenlin Zhang, Xialong Liu, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation**: not stated in arXiv API metadata (verify PDF); deployment reported on Kuaishou advertising/recommendation stack.
- **Venue/status**: arXiv 2026-12-21; comment: *Accepted at KDD 2027*.
- **Link**: https://arxiv.org/abs/2612.35210 (PDF: https://arxiv.org/pdf/2612.35210)
- **Problem**: Generative recommenders emit semantic-ID (SID) tokens autoregressively, but long-term engagement reward is session-level; uniform token credit misattributes outcomes.
- **Method/innovation**: **S2T-PO (Session-to-Token Policy Optimization)** traces how each SID-token decision contributes to page/session long-term value estimate, giving pathwise token credit while preserving page-level advantage.
- **Results (author-reported)**: KuaiSim 3 benchmarks Total Reward +2.38%~3.94%; Agent4Rec Exit Page +1.69%~3.46%; Kuaishou 7-day A/B advertiser value +2.56% (mini-game ads) / +9.36% (novel-reading ads); full deployment from 2026-09, >300M ad retrieval requests/day, >RMB 10M daily ad spend.
- **Vs prior**: improves over broadcasting terminal session reward to all tokens; complements prefix/token-credit GR post-training methods (e.g., HRPO/RRPO family) by making credit pathwise over SID decisions.

### 1.2 Hierarchical Residual Policy Optimization for Generative Recommendations
- **中文**：面向生成式推荐的层次残差策略优化
- **Authors**: Kaifeng Guo, Yiming Yang, Jingtong Gao, Guolei Zeng, Fukang Yang, Yukang Liang, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-08-01 (v1 date on API record); comment: *Accepted at KDD 2026 Research Track*.
- **Link**: https://arxiv.org/abs/2608.00750
- **Problem**: SID generation is coarse-to-fine but feedback is observed only at final exposed item; token credit is sparse/high-variance/layer-dependent.
- **Method/innovation**: **HRPO** estimates SID-prefix utilities via group-wise reward smoothing over feature-based user clusters, decomposes into residual token credits/cumulative credit-to-go; **RRPO** applies clipped updates + group-normalized advantages + KL regularization.
- **Results**: reports consistent gains on public datasets and large-scale commercial online A/B (detailed metrics in PDF).
- **Vs prior**: denser, hierarchy-aware credit than item-level terminal reward assignment.

### 1.3 GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation
- **中文**：GR-MARC：面向短视频推荐长期留存的群体鲁棒多归因奖励校准
- **Authors**: Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-25 preprint.
- **Link**: https://arxiv.org/abs/2612.41843
- **Problem**: Retention optimization is noisy because user groups have different engagement pathways; same interaction can imply different long-term value.
- **Method/innovation**: group-robust multi-attribution reward calibration (per title/abstract): calibrates retention rewards across behavior-pattern groups to reduce mis-crediting.
- **Results**: abstract reports improved long-term retention optimization in short-video recommendation; production A/B evidence referenced in same-day wiki search report context (verify PDF for numbers).
- **Vs prior**: addresses heterogeneous retention pathways vs single global reward model.

### 1.4 UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders
- **中文**：UniMixer-V2：推荐系统中特征交互与序列建模的协同扩展
- **Authors**: Mingming Ha, Jianxi Feng, Linxun Chen, Lei Liang, Guanchen Wang, Zhaojie Liu, Baolin Ye, Xiao Liang
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-21 (v3).
- **Link**: https://arxiv.org/abs/2612.34300
- **Problem**: Feature-interaction and sequence-modeling stacks evolved separately, making joint scaling/optimization hard.
- **Method/innovation**: unified architecture co-scaling interaction and sequence modules (details in PDF).
- **Results**: author-reported gains over separated baselines (see PDF).
- **Vs prior**: joint co-scaling instead of independent module scaling.

### 1.5 CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users
- **中文**：CURE：面向无重叠用户跨域推荐的耦合用户分组强化学习
- **Authors**: Hyeongjun Yun, Taesan Kim, Dongjoon Hong, Junui Hong, Jihoon Oh, Kijung Park, MinCheol Cho, Kihyuk Song
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-03; comment: *Accepted at NeurIPS 2026*.
- **Link**: https://arxiv.org/abs/2612.04785
- **Problem**: Cross-domain recommendation lacks user overlap and cross-service data sharing, causing weak/no ground-truth supervision.
- **Method/innovation**: coupled user-grouped RL to transfer policy/value signals across domains without direct user overlap.
- **Results**: author-reported cross-domain gains (see PDF).
- **Vs prior**: RL/group coupling for non-overlapping-user setting where embedding alignment methods are weak.

## 2) Advertising / CTR / CVR / Auction / Creative Generation

### 2.1 AMScale-D Technical Report
- **中文**：AMScale-D 技术报告：面向广告推荐的知识蒸馏模型扩展
- **Authors**: Jiahua Luo, Liangbo Ning, Jushuo Chen, Shuo Yang, Lingyu Wu, Feng Zhang, Bo Fu, Anduin Jiang, Shijie Quan, Yafei Wang, Linghan Zhang, Jieying Lin (+29 more)
- **Affiliation**: not stated in arXiv API metadata (verify PDF); author list/production context indicates Tencent Ads industrial setting.
- **Venue/status**: arXiv 2026-12-25 technical report.
- **Link**: https://arxiv.org/abs/2612.41739
- **Problem**: Serving-constrained ad models need stronger pCVR/recommendation capability despite label sparsity and online latency/cost limits.
- **Method/innovation**: **AMScale-D** (Advertising Model Scaling for Knowledge Distillation) builds three teachers: (1) In-Domain Teacher (scale params/data/features, keep serving architecture/training paradigm); (2) Streaming LFM Teacher (multi-scenario data/scenario scaling to ease label sparsity); (3) Stationary LFM Teacher (multi-epoch training to capture long-term preferences). Distills into serving student.
- **Results (author-reported)**: 5 production scenarios, GMV +0.6–4.3%; AUC +0.344 to +0.745 pp; transfer/knowledge utilization reported up to ~73% (from same-day search summary; verify PDF tables).
- **Vs prior**: combines in-domain scaling + cross-scenario/long-horizon teachers instead of single teacher distillation.

### 2.2 When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- **中文**：当图像与标题共语：面向多模态广告生成的扩散-自回归协同模型
- **Authors**: Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, Yuhao Luo, Jinyuan Zhao (+4 more)
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-28; comment: *AAAI 2027*.
- **Link**: https://arxiv.org/abs/2612.44930
- **Problem**: Decoupled ad image/title generation has weak multimodal synergy and unimodal reward bias.
- **Method/innovation**: **CoDiA** cooperative Diffusion+Autoregressive paradigm: AR semantic planner jointly predicts title + visual priors in shared multimodal space; diffusion renderer synthesizes aligned high-fidelity ad image conditioned on those signals; includes self-evaluation/cooperative optimization (per abstract).
- **Results**: targets high-CTR image-text ad generation; quantitative metrics in PDF.
- **Vs prior**: joint planner+renderer with multimodal conditioning vs independently optimized image/text pipelines.

### 2.3 The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- **中文**：同场竞品亦是上下文：面向搜索广告图生成的商品上下文建模
- **Authors**: Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-28; comment: *AAAI 2027*.
- **Link**: https://arxiv.org/abs/2612.44931
- **Problem**: Search ad images are shown beside competing products, but existing generators use only target product.
- **Method/innovation**: context-aware advertising image generation that models surrounding product context ("company it keeps") during generation.
- **Results**: author-reported improvements over context-free generation (PDF).
- **Vs prior**: product-context-aware generation vs isolated product-only image synthesis.

### 2.4 AdMuse Image: Image Ads Agent with Dual-Loop Optimisation
- **中文**：AdMuse Image：双环优化的图像广告智能体
- **Authors**: Xinru Zhang, Wenzhe Zhao, Shiyu Tian, Hanqian Wu, Tianyu Chang, Zining Chen, Hang Chen, Zixin Ding, Xiaojian Li, Zhiyuan Zhao, Tong Guo, Peng Shi (+8 more)
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-25 preprint (36 pages).
- **Link**: https://arxiv.org/abs/2612.42008
- **Problem**: Merchants often have one product photo but need placement-tailored ads, especially 9-grid coordinated panels.
- **Method/innovation**: agentic planner for reference selection, brief composition, layout retrieval, and joint 9-panel planning. **Dual-loop optimization**: outer loop updates creative library daily from delivery logs; inner loop trains planner with Quality Critic + CTR reward feedback on rendered grids. Post-SFT uses DPO and GRPO.
- **Results**: author-reported gains in ad quality/CTR-oriented optimization (metrics in PDF).
- **Vs prior**: end-to-end agent + deployment-feedback loops vs one-shot creative generation.

### 2.5 Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising
- **中文**：辩论、蒸馏、部署：面向 Web 级电商广告的 LLM 商品标题生成
- **Authors**: Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-12 preprint.
- **Link**: https://arxiv.org/abs/2612.19625
- **Problem**: LLMs can write query-relevant PLA titles but cannot run in live ad auction latency/compute budgets.
- **Method/innovation**: **AIRA** pipeline: offline candidate title generation; factual/brand integrity validation; compact query-cohort shortlists indexed via **PASS (PLA Asset-Centric Storage and Selection)**; online selection against exact query; original merchant title always competes (serve generated only if it wins).
- **Results (author-reported)**: 5 English-speaking markets, millions of products, billions of impressions; wins >50% eligible competitions with statistically significant gains in clicks and long clicks.
- **Vs prior**: production-safe offline-generate/online-select architecture vs direct online LLM generation.

### 2.6 Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes
- **中文**：超越逐点校准：相对 CTR 误差如何塑造广告拍卖结果
- **Authors**: Dongyue Xie
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-03 preprint.
- **Link**: https://arxiv.org/abs/2612.05056
- **Problem**: Global CTR calibration metrics (e.g., RMSE) poorly predict auction ranking/pricing impact because auctions use bid-weighted CTR ratios.
- **Method/innovation**: derives ranking and second-price CPC identities around differential log errors between competing ads; shows relative CTR ratio distortions drive winner flips and same-winner price errors; compares calibrators under controlled equal-RMSE shapes.
- **Results (author-reported)**: at same global RMSE 0.001 on smooth nonlinear CTR curve, step isotonic regression (PAV) needs ~13x more samples than monotone B-spline yet incurs ~1.7x higher winner-flip rate.
- **Vs prior**: auction-outcome-aware calibration evaluation vs pointwise/global calibration only.

### 2.7 DNA: Unlocking Depth Scaling in CTR Models
- **中文**：DNA：解锁 CTR 模型的深度扩展
- **Authors**: Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, Hanmo Xu, Chaoqun Song, Hua Zong, Zongyuan Wu (+5 more)
- **Affiliation**: not stated in arXiv API metadata (verify PDF); experiments include Taobao search.
- **Venue/status**: arXiv 2026-11-19 preprint.
- **Link**: https://arxiv.org/abs/2611.25659
- **Problem**: Cross-attention CTR stacks scale linearly in sequence length but depth gains saturate (16→28 layers only +0.02 AUC pt on Taobao search) because KV side is static.
- **Method/innovation**: **DNA (Dual-stream Nexus Attention)** evolves behavior-sequence representation with depth: request reads sequence, then each behavior token attends to updated request representation (dual-stream evolution).
- **Results**: addresses depth-scaling plateau in long-behavior CTR (details in PDF).
- **Vs prior**: evolving sequence/KV representations vs repeatedly reading fixed projected sequence.

### 2.8 X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction
- **中文**：X-split Argus：学习可复用历史 Token 的高效 CTR 预测
- **Authors**: Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-11-18 preprint.
- **Link**: https://arxiv.org/abs/2611.24283
- **Problem**: Full behavioral history per ranking request is expensive under production latency/compute constraints.
- **Method/innovation**: end-to-end trained history compressor + online ranker; compress past interactions into reusable offline tokens; online ranker cross-attends to compressed tokens and recent-event representations. Training uses autoregressive click-feedback loss + distillation from larger teacher with uncompressed history.
- **Results**: efficiency-oriented CTR prediction with reusable history representation (metrics in PDF).
- **Vs prior**: reusable compressed history tokens + teacher distillation vs per-candidate full-history scoring.

## 3) LLMs / Reasoning / Post-training / Diffusion LLMs

### 3.1 Escaping Policy Contraction: Contraction-Aware PPO (CaPPO) for Stable Language Model Fine-Tuning
- **中文**：逃离策略收缩：面向稳定语言模型微调的收缩感知 PPO
- **Authors**: Dun Yuan, Di Wu, Xue Liu
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-05; comment: *Published as a conference paper at ICLR 2026*.
- **Link**: https://arxiv.org/abs/2612.08568
- **Problem**: PPO/RLHF can reduce output diversity vs SFT due to policy support contraction.
- **Method/innovation**: defines **Support Retention Ratio (SRR)** and tracks entropy/KL/repetition; **CaPPO** uses minimum-norm multi-gradient update co-optimizing reward, entropy, KL, plus controller steering token entropy to target.
- **Results (author-reported)**: on HH-RLHF/Summarize-from-Feedback/UltraFeedback with Qwen2-7B/Qwen2.5-14B/Mistral-7B-Instruct/Llama-3-8B-Instruct, win rate +2~4 pts over PPO, SRR +0.2~0.3.
- **Vs prior**: explicit support-contraction control vs reward-only PPO.

### 3.2 Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models
- **中文**：超越全局阈值：面向扩散语言模型的 Token 级校准自适应并行解码
- **Authors**: Mingyu Cao, Liang He, Lingfei Qian, Yan Wang, Da Li, Xilu Wang, Lu Yin
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-25; comment: *Accepted at ICLR 2027*.
- **Link**: https://arxiv.org/abs/2612.41959 (code: https://github.com/duterscmy/TELL)
- **Problem**: DLM parallel decoding uses fixed global confidence threshold, wrongly assuming confidence means same stability across tokens.
- **Method/innovation**: **TELL** estimates per-token confidence thresholds from offline denoising traces; inference does token-level lookup for adaptive parallel decoding. No extra training/model forward pass.
- **Results**: better speed-quality trade-off on math reasoning and code generation while preserving comparable task performance (author-reported).
- **Vs prior**: token-calibrated thresholds vs global fixed threshold.

### 3.3 ConvT3: Structured State Kernels for Convolutional State Space Models
- **中文**：ConvT3：卷积状态空间模型的结构化状态核
- **Authors**: Jaeyoung Hong, Yun Young Choi, Joohwan Ko, Minseon Gwak
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-23; comment: *ICLR 2026*.
- **Link**: https://arxiv.org/abs/2612.38631
- **Problem**: ConvSSMs model spatiotemporal data but practical designs often limit to 1x1 state kernels.
- **Method/innovation**: **ConvT3** uses structured SSM matrix and constrained tridiagonal Toeplitz tensor to realize effective 3x3 state kernels with diagonalizable structure for parallel training.
- **Results**: SOTA on most metrics for long-range video generation and physical system modeling (author-reported).
- **Vs prior**: larger structured spatial kernel with efficient parallelism vs 1x1 ConvSSM kernels.

## 4) Agents / Code / Tool Use / Benchmarks

### 4.1 SQLAct: SQL as the Action Space for Web Agents
- **中文**：SQLAct：将 SQL 作为 Web Agent 的动作空间
- **Authors**: Renjie Liu, Jinkun Lin, Ding Ding, Zhuohan Gu, Jinyang Li, Michael Cafarella, Samuel Madden
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-30 preprint.
- **Link**: https://arxiv.org/abs/2612.47759 (code: https://github.com/Liu-rj/SQLAct)
- **Problem**: Existing web-agent action spaces (UI/code/tools/compiled programs) are not both expressive and succinct, causing long trajectories/failures/cost.
- **Method/innovation**: model websites as virtual web tables via auto-built table spec; agent emits SQL actions executed by web SQL engine with predicate/order pushdown and incremental replay.
- **Results (author-reported)**: on 1,344 tasks across WebArena/WebChoreArena with 5 LLMs, highest success rate on both benchmarks; up to +5.2 pp success over strongest baselines, 2.5x–3x faster, as little as 1/5 cost.
- **Vs prior**: compact declarative action space grounded in site DB semantics vs low-level UI/code actions.

### 4.2 CIVER: Causal Intervention Verification for Reliable Code Review
- **中文**：CIVER：面向可靠代码审查的因果干预验证
- **Authors**: Xinyuan Song, Hasibul Haque, Jay Somasundaram, Ryan Turner, Bowen Zhu, Liang Zhao
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-10-26; comment: *WWW 2026*.
- **Link**: https://arxiv.org/abs/2610.36010
- **Problem**: LLM code review can be unreliable/unverified; need evidence-aware verification.
- **Method/innovation**: causal intervention verification for code review decisions (see PDF for mechanism).
- **Results**: author-reported reliability improvements (PDF).
- **Vs prior**: causal/intervention-based verification vs plain LLM review judgments.

### 4.3 EchoCUA: Building Computer-Use Agents with Lossless Token and Screenshot Speculation
- **中文**：EchoCUA：通过无损 Token 与截图推测构建计算机使用智能体
- **Authors**: listed in arXiv record (see PDF/API page).
- **Affiliation**: not stated in arXiv API metadata (verify PDF); includes Waterloo-affiliated author metadata in ecosystem summaries (verify).
- **Venue/status**: arXiv 2026-12-29 preprint.
- **Link**: https://arxiv.org/abs/2612.47105
- **Problem**: CUA latency/cost from long multimodal trajectories.
- **Method/innovation**: lossless token/screenshot speculation for faster CUA execution.
- **Results**: author-reported speedups with preserved behavior (PDF).
- **Vs prior**: lossless speculative execution vs naive full-step inference.

### 4.4 LLM Agents Recover from Silent Tool Failures — (audit)
- **中文**：LLM Agent 能否从静默工具失败中恢复？（审计研究）
- **Authors**: see arXiv record.
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-30 preprint.
- **Link**: https://arxiv.org/abs/2612.47719
- **Problem**: tool failures may be silent; agents may appear to recover by memorized answers rather than true tool-based recovery.
- **Method/innovation**: audit/benchmark separating memorization from real recovery behavior.
- **Results**: highlights memorization-vs-recovery gap (author-reported).
- **Vs prior**: explicit silent-failure recovery audit vs aggregate task success.

## 5) Vision / Generative / World Models (CVPR/ICML-adjacent)

### 5.1 SpeeDiff: Scalable Pixel-Anchored End-to-End Latent Diffusion Model
- **中文**：SpeeDiff：可扩展的像素锚定端到端潜扩散模型
- **Authors**: Bingliang Zhang, Wenda Chu, Yizhuo Li, Linjie Yang, Yisong Yue, Katherine L. Bouman
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-10-26; comment: *Accepted to CVPR 2026*.
- **Link**: https://arxiv.org/abs/2610.36419
- **Problem**: latent diffusion efficiency/scalability trade-offs.
- **Method/innovation**: pixel-anchored end-to-end latent diffusion design.
- **Results**: reported 140x/61x speed-related gains in prior digest context; confirm exact benchmark definition in PDF.
- **Vs prior**: faster latent diffusion pipeline with pixel anchoring.

### 5.2 RoSAMDepth: Robust Self-supervised Depth Estimation Leveraging Segment Anything Model
- **中文**：RoSAMDepth：利用 SAM 的鲁棒自监督深度估计
- **Authors**: Xuanang Gao, Zhiwei Ning, Gengming Zhang, Jiaxi Cao, Runze Yang, Zhonglong Zheng
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-10-28; comment: *Published in CVPR 2026*.
- **Link**: https://arxiv.org/abs/2610.38587
- **Problem**: self-supervised depth robustness.
- **Method/innovation**: uses SAM-derived signals for robust self-supervised depth estimation.
- **Results**: author-reported robustness/accuracy gains (PDF).

### 5.3 Learning Scene Coordinate Reconstruction from Unposed Images via Pose Graph Optimization
- **中文**：通过位姿图优化从无位姿图像学习场景坐标重建
- **Authors**: Tze Ho Elden Tse, Jizong Peng, Angela Yao
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-10-26; comment: *Accepted to CVPR 2026 (Highlight)*.
- **Link**: https://arxiv.org/abs/2610.35501
- **Problem**: scene coordinate reconstruction/localization from unposed images.
- **Method/innovation**: pose graph optimization-driven training/reconstruction.
- **Results**: CVPR highlight-tagged; metrics in PDF.

## 6) Games / Game AI / Simulation (recent arXiv signals)

### 6.1 Russian and Brazilian Draughts are solved
- **中文**：俄罗斯跳棋与巴西跳棋已被求解
- **Authors**: see arXiv record.
- **Affiliation**: not stated in arXiv API metadata (verify PDF).
- **Venue/status**: arXiv 2026-12-29 preprint.
- **Link**: https://arxiv.org/abs/2612.47009
- **Problem**: solve draughts variants with verifiable evidence.
- **Method/innovation**: search + >600B solved endgames + Lean-verified certificate verifier (per same-day paper-check summary).
- **Results**: solved-status claim with formal certificate artifact (author-reported; verify proof scope).
- **Vs prior**: moves from empirical strong play to solved/certified outcome.

### 6.2 Game/agent-adjacent notes (from same-day ecosystem)
- MAS-World (2612.47036, Alibaba/Qwen ecosystem per same-day search report), Minecraft shared tokens (2612.47796, Tencent ARC), and FTRL/Nash-solving works appeared in 2026-12-31 search snapshot but were not fully re-fetched in this run; treat as leads for next pass.

## 7) Cross-lab / industry notes (evidence-limited)

- **Tencent / Tencent Ads**: AMScale-D (ads distillation, 2612.41739), AdMuse Image (2612.42008, team includes Tencent-adjacent author names in metadata but affiliation not structured in API; verify PDF), Yuanbao Search-related papers (2612.40698/2612.29115/2612.22634) appeared in company query.
- **Kuaishou**: S2T-PO production deployment evidence (2612.35210) and related GR line (HRPO 2608.00750) indicate active generative-rec post-training deployment.
- **Baidu**: Direction-Stratified Distillation (2612.26111), OfficeRL (2612.13448) in company query.
- **Alibaba/Taobao context**: DNA reports Taobao search CTR depth-scaling experiments (2611.25659); affiliation must be PDF-confirmed.
- **Google/Meta/Microsoft/OpenAI/Anthropic/Apple/Amazon/Netflix/NVIDIA**: no clean first-party official accepted-paper list fetched in this run due websearch unavailability; company-keyword arXiv query returned mixed-author papers, some may only mention companies in text. A follow-up pass should verify author affiliations from PDFs.

## Gaps / next-pass checklist

1. **Official conference lists missing**: ICML/AAAI/NeurIPS/ICLR/KDD/CVPR/ACL/EMNLP/SIGIR/WWW/CIKM/RecSys accepted & best-paper pages not scraped (websearch unavailable).
2. **Affiliation verification needed**: arXiv Atom API did not expose structured affiliations for most papers; confirm top-lab authorship from PDF front matter.
3. **CTR "proper" scarcity**: fresh CTR-keyword hits skew to ad creative/auction analysis; dedicated CTR ranking architecture papers in latest window are older (e.g., DNA/X-split Argus Nov 2026).
4. **No PDF-deep metric extraction**: this digest uses abstracts/comments/API metadata; table-level metrics and experimental settings need PDF pass.
5. **Possible indexing lag**: re-run after arXiv 2026-12-31 postings become visible.

## Source queries (for reproducibility)

- `cat:cs.IR OR cat:cs.LG OR cat:cs.AI OR cat:cs.CL` sorted by submittedDate desc.
- `all:"ICLR 2026" AND cat:cs.LG`, `all:"KDD 2026" AND (cat:cs.IR OR cat:cs.LG OR cat:cs.AI)`, `all:"CVPR 2026" AND cat:cs.CV`, `all:"WWW 2026" AND (cat:cs.IR OR cat:cs.AI OR cat:cs.CL)`, `all:"ICML 2026"`, `all:"AAAI 2026"`.
- `all:"recommender system"`, `all:"click-through rate" OR all:"CTR prediction"`, `all:"advertising" AND (cat:cs.IR OR cat:cs.LG)`.
- Company keyword probes: Tencent/Kuaishou/ByteDance/Alibaba/Baidu and Google DeepMind/Meta AI/Microsoft Research/NVIDIA/Apple/Amazon/OpenAI/Anthropic.
