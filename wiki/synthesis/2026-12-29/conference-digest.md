---
title: "Conference & ArXiv Digest — Top Venues / Labs (2026-12-29)"
type: synthesis
created: 2026-12-29
updated: 2026-12-29
sources: []
tags: [conference-digest, arxiv, iclr, kdd, www, aaai, neurips, recsys, cikm, sigir, icml, cvpr, acl, emnlp, llm, agents, recommendation, ctr, advertising, generative-models, sequential-modeling, world-models, games, code-agents, daily-digest]
---

# Conference & ArXiv Digest — 2026-12-29

> **Scope / 方法**：本期为基于 arXiv API（`export.arxiv.org`，按 submittedDate desc）的定向检索快照（检索时间：2026-12-29 UTC），覆盖用户指定的会议/方向关键词：ICLR/AAAI/KDD/WWW/NeurIPS/RecSys/CIKM/SIGIR/ICML/CVPR/ACL/EMNLP 相关近期待发表/已标注论文，以及 LLM/agent/recommendation/advertising/CTR/games/code execution prediction/generative/sequential/benchmark 方向。`websearch` 工具本次不可用，未能直接抓取会议官网“accepted/best paper”官方榜单；凡会议状态均以论文 arXiv comment / journal_ref / 页面元数据为准，未标注者按 arXiv preprint 处理。**指标均为论文自报（author-reported），不构成投资/产品结论。**

## Executive Takeaways（本期信号）

- **Generative Recommendation 正在从“能生成 SID”转向“信用分配/层次化后训练/多视图信息利用”**：Kuaishou/CityU 等在 KDD 2026 Research Track 语境下给出 HRPO（层次残差策略优化）与 S2T-PO（session→token 路径信用分配），并报告线上 A/B 增益（详见 §KDD/RecSys）。
- **广告/RTB 系统论文更强调“机制+系统约束”而非单点 CTR 模型**：RTB 请求分发（AdKDD 2026/KDD workshop context）、PLA 标题生成的离线-在线解耦（AIRA）、拍卖校准误差对竞价结果的相对误差分析，反映 production ad stack 的真实瓶颈（延迟/预算/拍卖外部性）。
- **LLM agent 评测从“能不能修 bug”转向“中间状态可恢复性/委派是否划算/评测者是否被 agent 污染”**：Repair-the-Repair（PCRR）、Solo or Spawn、Who Verifies the Agent、3DGameAgentBench 体现 agentic engineering 的二阶问题。
- **Diffusion LLM 加速进入“token-level 校准/并行解码调度”细粒度阶段**：TELL（ICLR 2027 comment）用离线轨迹估计 per-token 置信阈值，避免全局阈值对不同 token 的过度/不足并行。
- **World model / video generation 继续向“可交互、可编辑、流式”演进**：WorldShop（training-free in-rollout 编辑）、SpecAhead（autoregressive video diffusion 推测解码）、HyLin（长上下文 VLM 线性/softmax 混合注意力）等。

## 1) ICLR 2026/2027 相关（arXiv comment 标注）

### 1.1 Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models
- **中文题目**：超越全局阈值：面向 Diffusion Language Model 的 Token 级校准自适应并行解码
- **Authors**：Mingyu Cao, Liang He, Lingfei Qian, Yan Wang, Da Li, Xilu Wang, Lu Yin
- **Affiliation**：未在 arXiv API 摘要元数据中完整给出机构字段（页面作者栏未抓取到结构化 affiliation；需以 PDF 首页为准）— *affiliation not confirmed from API metadata*.
- **Venue**：arXiv preprint; comment: **Accepted at ICLR 2027** (per arXiv)
- **Links**：https://arxiv.org/abs/2612.41959 | PDF https://arxiv.org/pdf/2612.41959v1
- **Abstract / Problem**：Diffusion LLM（DLM）可并行生成 token，但实际推理慢，因需要多步 denoising。现有加速常用固定 confidence threshold 决定哪些 token 可并行解码，隐含假设“不同 token 的 confidence 含义相同”。
- **Key innovations**：
  - 发现不同 token 在相近 confidence 下 final-consistency rate 显著不同，confidence-stability 关系存在 token-dependent 系统性差异。
  - 提出 **TELL (TokEn-Level caLibrated Adaptive Parallel Decoding)**：离线从 denoising traces 估计每个 token 的独立 confidence threshold；推理时 token-level lookup 指导自适应并行解码。
  - 无额外训练、无神经组件、无额外模型 forward pass。
- **Comparison / Results**：在 math reasoning 与 code generation 任务上，相比 fixed-threshold baselines 改善 speed-quality trade-off，同时保持可比任务性能（具体数值见论文，API 摘要未给出完整表格）。
- **Why it matters**：把 DLM 并行解码从“全局启发式”推进到“token 粒度校准”，对低延迟生成/代码生成有直接工程价值。

### 1.2 ConvT3: Structured State Kernels for Convolutional State Space Models
- **中文题目**：ConvT3：用于卷积状态空间模型的结构化状态核
- **Authors**：Jaeyoung Hong, Yun Young Choi, Joohwan Ko, Minseon Gwak
- **Affiliation**：未在 API 元数据中给出（affiliation not confirmed）
- **Venue**：**ICLR 2026** (arXiv comment)
- **Links**：https://arxiv.org/abs/2612.38631
- **Abstract / Problem**：长时空序列建模需同时捕捉空间相关性与时间依赖。ConvSSM 用 tensor-valued states/kernels 引入空间建模，但既有实现多限于 1x1 state kernels。
- **Key innovations**：提出 **ConvT3**，用 structured SSM matrix（hidden state dims）+ constrained tridiagonal Toeplitz tensor（spatial dims）等价实现扩展 3x3 state kernels；结构化张量可对角化，支持高效并行训练同时利用 3x3 state convolutions。
- **Results**：在 long-range video generation 与 physical system modeling 多数指标 SOTA（author-reported）。

### 1.3 CaPPO: Contraction-Aware PPO for Stable Language Model Fine-Tuning
- **中文题目**：CaPPO：面向稳定 LLM 微调的收缩感知 PPO
- **Authors**：Dun Yuan, Di Wu, Xue Liu
- **Affiliation**：未在 API 元数据中给出
- **Venue**：**ICLR 2026 conference paper** (arXiv comment)
- **Links**：https://arxiv.org/abs/2612.08568
- **Abstract / Problem**：RLHF+PPO 常比 SFT 输出多样性更低，存在 policy support contraction。
- **Key innovations**：定义 **Support Retention Ratio (SRR)** 等指标；提出 **CaPPO**，最小范数 multi-gradient 同时优化 reward/entropy/KL，并用 controller 将 token entropy 引导到目标值。
- **Results**：在 HH-RLHF、Summarize-from-Feedback、UltraFeedback 上（Qwen2-7B/2.5-14B/Mistral-7B-Instruct/Llama-3-8B-Instruct）win rate +2~4 pts over PPO，SRR +0.2~0.3（author-reported）。

### 1.4 Other ICLR-tagged papers (from API sweep)
| Title (EN / ZH) | Authors | Venue tag | Link | One-line note |
|---|---|---|---|---|
| Pareto Variational Autoencoder / Pareto 变分自编码器 | Mincheol Cho, Yedarm Seong, Joong-Ho Won | ICLR 2026 | https://arxiv.org/abs/2612.36387 | symPareto 分布 + γ-power divergence；重尾/鲁棒去噪。 |
| PaperPush / PaperPush：科研发表 AI 助手工具包 | Joseph Rich, Lior Pachter | arXiv (ICLR 2026 desk-rejection analysis mentioned) | https://arxiv.org/abs/2612.19299 | MCP+CLI+网站；声称可标记 97% 可见原因的 ICLR 2026 desk rejections（工具评估，非论文方法）。 |
| Minimally Conservative Adversarially Robust Reinforcement Learning / 最小保守对抗鲁棒 RL | (see arXiv 2612.15966) | ICLR 2026 | https://arxiv.org/abs/2612.15966 | worst-kernel 安全但过保守，提出更小保守集合。 |
| DG-HCA for Generative Recommendation / 生成式推荐的双粒度层次信用分配 | Yuqi Lu et al. | **ICLR 2027** (comment) | https://arxiv.org/abs/2612.34367 | reasoning+SID GR 的 token/trajectory 双粒度 credit assignment。 |
| SLED: Structured Latent Evolution / SLED：结构化潜变量演化 | (UMass Dartmouth/JHU et al., per earlier digest context) | ICLR 2027 (comment in full record) | https://arxiv.org/abs/2612.38293 | DeepONet 潜变量演化，外推误差降 59.2–95.7%。 |

## 2) KDD 2026 / AdKDD 2026（推荐/广告/系统）

### 2.1 From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation
- **中文题目**：从会话到 Token：面向生成式推荐长期用户参与的路径级信用分配
- **Authors**：Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao, Wenlin Zhang, Xialong Liu, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation**：作者单位未在 arXiv 摘要页结构化字段完整暴露（API 页面仅 author list）；论文含 Kuaishou 线上 A/B（文中披露 Kuaishou deployment）— *institution details require PDF confirmation*.
- **Venue**：**Accepted at KDD 2027** (arXiv comment) — 注：文件名/编号语境接近 KDD cycle；请以最终 proceedings 为准。
- **Links**：https://arxiv.org/abs/2612.35210 | PDF https://arxiv.org/pdf/2612.35210
- **Problem**：生成式推荐逐 token 决策，但长期参与反馈在 session 级展开；给所有 token 同等信用会误奖/误罚。
- **Key innovations**：
  - **S2T-PO (Session-to-Token Policy Optimization)**：将 session-level 反馈连接到 item semantic identifier (SID) 的每个 token 决策。
  - 沿路径追踪 token 对页面长期价值估计的贡献，进行 pathwise credit assignment；保留页面整体 advantage。
- **Results (author-reported)**：KuaiSim 3 benchmarks Total Reward +2.38%~3.94%；Agent4Rec 2 benchmarks Exit Page +1.69%~3.46%；Kuaishou 7-day A/B：小游戏广告 Advertiser Value +2.56%，小说阅读广告 +9.36%；2026-09 起全量部署，多广告场景，日均 >3 亿次广告检索请求、日广告消耗超 RMB 1000 万。
- **Comparison vs prior**：相对“同一终端奖励广播到所有 token”的 post-training，提供更细粒度 credit assignment；与 HRPO（下文）同属 SID/GR 后训练信用分配路线。

### 2.2 Hierarchical Residual Policy Optimization for Generative Recommendations
- **中文题目**：面向生成式推荐的层次残差策略优化
- **Authors**：Kaifeng Guo, Yiming Yang, Jingtong Gao, Guolei Zeng, Fukang Yang, Yukang Liang, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation**：同上（需 PDF 确认）；含大规模商业系统线上 A/B。
- **Venue**：**Accepted at KDD 2026 Research Track** (arXiv comment)
- **Links**：https://arxiv.org/abs/2608.00750 | PDF https://arxiv.org/pdf/2608.00750
- **Problem**：SID 解码是 coarse-to-fine hierarchy，但 logged feedback 只在最终曝光 item 观测到，token-level credit sparse/high-variance/layer-dependent。
- **Key innovations**：
  - **HRPO**：将 item-level outcomes 转为 dense token-aligned signals。
  - 用 feature-based user clusters 上 group-wise reward smoothing 估计 SID prefix-level utilities；分解为 residual token credits 并累积为 credit-to-go。
  - **RRPO (Residual-Return Policy Optimization)**：clipped updates + group-normalized advantages + KL regularization。
- **Results**：公开数据集与大规模商业系统 online A/B 显示 session-level utility 与关键业务指标一致提升（摘要未给具体百分点，需看 PDF 表格）。

### 2.3 Collaborative Memory Augmentation for Generative Recommendation (OMEGA)
- **中文题目**：面向生成式推荐的协同记忆增强
- **Authors**：Enze Liu, Zhen Tian, Wayne Xin Zhao
- **Affiliation**：未在 API 元数据中给出（Wayne Xin Zhao 常见单位 Renmin University of China，但此处不臆断为论文署名单位，需 PDF 确认）。
- **Venue**：**Accepted by KDD 2026 Research Track** (arXiv comment)
- **Links**：https://arxiv.org/abs/2608.01315
- **Problem**：GR 多在单用户序列的 parametric space 内建模，缺少跨用户协同信号。
- **Key innovations**：latent context compression（learnable query tokens）+ collaborative memory bank + target-aware retrieval（sequence+target similarity）+ gated cross-attention 融合。
- **Results**：多真实数据集上显著优于先进 GR 模型（author-reported）。

### 2.4 Less Traffic, Better Outcomes: Competition-Aware Request Dispatch in Real-Time Ad Exchanges
- **中文题目**：更少流量、更好结果：实时广告交易中的竞争感知请求分发
- **Authors**：Jonaid Shianifar, Blaz Mramor, Fangda Zou, Matthieu C. Martin, Xingsheng Guo, Zhihua Zhu, Rong Zhou, Bichen Shi
- **Affiliation**：未在 API 元数据中给出（production platform serving 20B+ daily requests；机构需 PDF 确认）。
- **Venue**：**AdKDD 2026** workshop (in conjunction with KDD 2026), per arXiv comment
- **Links**：https://arxiv.org/abs/2608.03705 | PDF https://arxiv.org/pdf/2608.03705
- **Problem**：RTB exchange 把几乎所有请求转发给 DSP，但只有少量收到 bid；过度分发导致 DSP 在算力/预算约束下 throttle，削弱拍卖有效竞争。
- **Key innovations**：distributional bid prediction + probabilistic forwarding；per-DSP thresholds 轻量策略优化动态调整。
- **Results (author-reported)**：生产平台（>200 亿日请求）四次顺序在线实验；全量 multi-DSP 部署在 DSP request volume（policy 下）-34.2%，net revenue +4.6%（p<0.001，14-day window after adaptation）。

### 2.5 UniDot: Unified Network for Sequence Modeling and Feature Interaction
- **中文题目**：UniDot：大规模推荐中序列建模与特征交互的统一网络
- **Authors**：Rongcheng Lin, Yan Sun, Jamey Zhang, Guanglei Xiong, Ivan Ji, Xianjie Chen, Shujian Bu
- **Affiliation**：未在 API 元数据中给出
- **Venue**：TAAC KDD Cup 2026 Industrial track (runner-up, per arXiv comment)
- **Links**：https://arxiv.org/abs/2608.16797
- **Problem**：特征交互模型与序列模型在工业系统中松耦合。
- **Key innovations**：把 FM inner product 与 attention dot-product 统一为同一 primitive；tokenize 非序列字段+多域行为序列到共享 token space；token-mixing bus + sequence-retrieval bus 并行并经 MLP-Mixer fusion；FM Highway 直连 classifier；sequence side 一次编码共享。
- **Results**：TAAC KDD Cup 2026 Industrial track runner-up。

### 2.6 Think2Go / RECITE / PinEqualizer (KDD/WWW adjacent)
| Title (EN / ZH) | Authors | Affiliation | Venue | Link | Key point |
|---|---|---|---|---|---|
| Think2Go: Generative Next POI Recommendation with LLM Reasoning / Think2Go：基于 LLM 推理的生成式下一 POI 推荐 | Zhuang Zhuang et al. | not confirmed | **KDD 2026 Research Track Cycle 1 (Oral)** | https://arxiv.org/abs/2607.28997 | SFT+RL 统一；epistemic uncertainty + reward-informed advantage scaling。 |
| RECITE: Revising Eligibility Criteria Incorporating Textual Evidence / RECITE：融合文本证据修订临床试验入排标准 | Russell Ro, Reza Abbasi-Asl | not confirmed | KDD 2026 (extended version) | https://arxiv.org/abs/2610.41368 | 11,913 curated instances；LLM-as-judge 与专家 $κ_{qw}=0.694±0.096$。 |
| Comparative Analysis of Agent Evaluation Frameworks / 企业分析 Agent 评测框架对比 | Howard Zhang et al. | not confirmed | KDD 2026 | https://arxiv.org/abs/2611.14493 | trace-based F1=0.90；功能与安全红队互补。 |

## 3) WWW 2026（推荐/广告/检索/安全）

### 3.1 A Truthful-in-Expectation 2-Approximation for Pair-Specific Cascade Auctions in AI-Generated Content
- **中文题目**：AI 生成内容中成对特异级联拍卖的期望诚实 2-近似
- **Authors**：Tao Jiang, Minbo Gao, Shaowei Cai
- **Affiliation**：未在 API 元数据中给出（Shaowei Cai 常见 CAS/相关机构，但需 PDF 确认）
- **Venue**：arXiv 2026-10-25（与 WWW 2026 cascade-auction line related; abstract mentions Balseiro et al. WWW 2026 baseline）— **venue status: arXiv preprint; contextual to WWW 2026**.
- **Links**：https://arxiv.org/abs/2610.34236
- **Problem**：GenAI 界面可在答案多个位置插入赞助内容，CTR 依赖 advertiser-position pair；cascade 模型下用户顺序阅读并在首次点击后停止。任意 pair-specific CTR 下，已有 4/(1-ε) 近似未证 monotonicity，单调算法只有 O(log m)。
- **Key innovation**：给出 truthful-in-expectation 2-approximation（摘要信息），回应“常数因子近似与单调性是否可兼得”的开放问题。
- **Significance**：直接关系 LLM answer 中原生广告位分配的机制设计。

### 3.2 Generative Archetype-Grounded Item Representations for Sequential Recommendation (GenAIR)
- **中文题目**：面向序列推荐的生成式原型锚定物品表示
- **Authors**：Yifan Li, Jiahong Liu, Xinni Zhang, Hao Chen, Yankai Chen, Wenhao Yu, Jianting Chen, Irwin King
- **Affiliation**：未在 API 元数据中结构化给出（Irwin King 常见 CUHK；需 PDF 确认）
- **Venue**：**Accepted by WWW 2026 (Oral)** (arXiv comment)
- **Links**：https://arxiv.org/abs/2606.11023
- **Problem**：LLM 语义表示多基于静态属性编码，忽略目标受众对 item identity 的作用，且语义空间与真实行为模式存在 gap。
- **Key innovations**：LLM 推断 item Archetype（理想目标受众概念画像）并一次前向提取 embedding；behavioral calibration objective 用真实交互信号调整 embedding 空间。
- **Results**：3 个真实数据集上显著提升多种 sequential recommendation 模型并优于 SOTA baselines（author-reported）。

### 3.3 NeocorRAG / FC-GSSL / LLMSE SEO resilience
| Title (EN / ZH) | Authors | Venue | Link | Key point |
|---|---|---|---|---|
| NeocorRAG: Evidence Chains for Better RAG Recall Conversion / NeocorRAG：基于证据链提升 RAG 召回转化 | Shiyao Peng et al. | **WWW 2026** | https://arxiv.org/abs/2604.27852 | 提出 Recall Conversion Rate；证据链激活搜索+约束解码；SOTA 且 <20% tokens。 |
| Frequency-Corrupt Based Graph Self-Supervised Learning / 基于频域破坏的图自监督学习 | Haojie Li et al. | **WWW 2026** | https://arxiv.org/abs/2604.15699 | 高频偏置破坏图+多视图对齐；14 数据集。 |
| Unveiling the Resilience of LLM-Enhanced Search Engines against Black-Hat SEO Manipulation / 揭示 LLM 增强搜索引擎对黑帽 SEO 的韧性 | Pei Chen et al. | **WWW 2026** | https://arxiv.org/abs/2603.25500 | 评估 LLMSE 对传统黑帽 SEO 的安全影响。 |

## 4) Advertising / CTR / Auction / Mechanism（近期待发表与 arXiv）

### 4.1 Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising (AIRA)
- **中文题目**：辩论、蒸馏、部署：面向 Web 级电商广告的 LLM 商品标题生成
- **Authors**：Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Affiliation**：未在 arXiv API 元数据中给出（web-scale e-commerce advertising / PLA 语境；机构需 PDF 确认）
- **Venue**：arXiv preprint (2026-12-12)
- **Links**：https://arxiv.org/abs/2612.19625 | PDF https://arxiv.org/pdf/2612.19625
- **Problem**：LLM 可按 query 定制 PLA title，但在线拍卖内运行 LLM 违反严格 latency/compute 预算。
- **Key innovations**：
  - **AIRA**：离线生成候选标题→事实/品牌校验→PASS 索引 query-cohort shortlist→在线按精确 query 选择；原始商家标题参与最终竞争（保守上线）。
  - **MAD (Multi-Agent Debate)** 优化静态 prompt：2.00x 离线 pCTR lift vs 4-path larger-model baseline，accelerator-hours -97.5%。
  - Oracle distillation：多调用 Teacher 压缩为 autorater，95% overall in-distribution recall、100% observed severe-error recall（in/out），吞吐 146x。
  - **PASS**：离线聚类历史 query 为 intent cohorts，93.5% eligible traffic 在延迟限制内解析 shortlist。
  - 识别 **Optimizer's Curse**：最大化 pCTR 使 winner 过预测集中（2.9x 观测；随机库存扩展 2.0x）并提高 short clicks；用 pCTR+pLPE pool-relative selector 缓解。
- **Results (author-reported)**：5 个英语市场、百万商品、十亿级 impressions；AIRA 赢得 >50% eligible competitions，clicks/long clicks 显著提升（具体幅度/流量份额未披露）。

### 4.2 Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes
- **中文题目**：超越逐点校准：相对 CTR 误差如何塑造广告拍卖结果
- **Authors**：Dongyue Xie
- **Affiliation**：未在 API 元数据中给出
- **Venue**：arXiv preprint (2026-12-03)
- **Links**：https://arxiv.org/abs/2612.05056
- **Problem**：CTR 预测进入拍卖通过 bid-weighted scores；全局概率精度不能完整反映 ranking/pricing。
- **Key innovations**：围绕 competing ads 的 differential log errors 组织 ranking 与 second-price CPC 恒等式，显式连接 predicted CTR ratio distortion 与 winner flips / same-winner price errors。
- **Results**：同一 global RMSE 0.001 下，smooth nonlinear CTR curve 上 step isotonic regression (PAV) 需约 13x 更多样本才接近 monotone B-spline，且 winner-flip rates/CPC errors 仍高约 1.7x（author-reported simulation）。

### 4.3 CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation
- **中文题目**：CURE：面向跨域推荐的耦合用户分组强化学习
- **Authors**：Hyeongjun Yun, Taesan Kim, Dongjoon Hong, Junui Hong, Jihoon Oh, Kijung Park, MinCheol Cho, Kihyuk Song, Jaegul Choo, Chung Park
- **Affiliation**：未在 API 元数据中给出
- **Venue**：**Accepted at NeurIPS 2026** (arXiv comment)
- **Links**：https://arxiv.org/abs/2612.04785
- **Problem**：跨域推荐中用户重叠少、跨服务数据共享受限，cross-domain supervision 稀缺。
- **Key innovations**：agentic pipeline 构造 pseudo supervision；**CURE** 通过 user-level joint normalization 耦合 in-/cross-domain gradient updates，校准 synthetic cross-domain updates。
- **Results**：Amazon Reviews/MovieLens 一致优于 baselines；线上 A/B CTR +56% over existing ML methods（author-reported）。

## 5) Sequential / Generative Recommendation（arXiv 近期待发表）

| Title (EN / ZH) | Authors | Affiliation | Venue/status | Link | Key innovations / results |
|---|---|---|---|---|---|
| LARS-NTB: Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation / LARS-NTB：面向自回归与并行生成推荐的共享稀疏语义 ID | Fengshi Zhang, Cong Xu, Xiyan Ding, Wei Zhang | not confirmed | arXiv 2026-12-24 | https://arxiv.org/abs/2612.41137 | 共享 codebook 稀疏线性组合（Lasso）+ Near-Tie Branch Balancing；NDCG@10 +5.08~7.91% over strongest external baselines。 |
| GenGR: Generalizable Generative Recommendation with Relationship-Aware Code Indices / GenGR：关系感知代码索引的可泛化生成推荐 | Jujia Zhao, Xinyu Lin, Suzan Verberne, Zhaochun Ren | not confirmed (Leiden/NUS coauthors in earlier related context? verify PDF) | arXiv 2026-12-24 | https://arxiv.org/abs/2612.40566 | geometry-guided reindexing + neighborhood supervision/decoding；提升 unseen transitions。 |
| PMFlow: Personalized Flow Matching with Dual Preference Dynamics / PMFlow：双偏好动态的个性化流匹配序列推荐 | Chengkai Liu, Jianling Wang, Kai Yin, Lingfeng Shi, James Caverlee | not confirmed | arXiv 2026-12-22 | https://arxiv.org/abs/2612.37739 | Personalized Prior + Global/Instant 双流；优于 discriminative/diffusion/flow baselines。 |
| CVGR$^2$: Exploiting Complementary Item Information for Generative Recommendation / CVGR$^2$：利用互补物品信息的生成推荐 | Zhongjin Zhang, Cong Fu, Jiazhi Xia | not confirmed | arXiv 2026-12-21 | https://arxiv.org/abs/2612.35385 | 多 SID 视图+dense refinement+LBF；mean Recall@10 +23.06% over strongest baseline（10 datasets）。 |
| SIGER: Scale-aware Identifiers for Generative Recommendation / SIGER：尺度感知的生成推荐标识符 | Peiyao Xiao et al. | not confirmed | arXiv 2026-12-22 | https://arxiv.org/abs/2612.36146 | SRQ 投影幅度+量化 magnitude tokens；SID collision 5.26%→2.99%→0.04%。 |
| B2B-Parts-Rec dataset / B2B-Parts-Rec：B2B 推荐数据集 | Francesca Stefano, Francesco Zanichelli, Dietmar Jannach | not confirmed | **KDD 2027 Datasets and Benchmarks Track** | https://arxiv.org/abs/2612.36801 | 24,512 orders / 285,919 lines / 6 years；FASER proof-of-concept。 |

## 6) LLM Agents / Code Agents / Benchmarks

### 6.1 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
- **中文题目**：3DGameAgentBench：在变化的游戏需求下评估编码智能体
- **Authors**：Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, Ruiqi Chen, Yuhang Tian, Haozhe Wang, Haotian Ren, Honglin Lin, Huanxuan Liao, Zichen Xu, Xiatao Sun, Shuo Lu, Yunyi Yang, Juanxi Tian, Runkun Chen, Liyang Li, Jianyong Xia, Guangyue Peng, Cheng Yang, Fanjunduo Wei, Shijie Guo, Ellis Xu, Qiuhe Hong, Yanjie Liang, Chenxin Li, Ming Xu, Shubo Li, Zequn Xie, Haoyang Zhang, Guanyu Jiang
- **Affiliation**：未在 API 元数据中结构化给出（多作者项目页 https://3dgameagentbench.github.io/）
- **Venue**：arXiv preprint (2026-12-24)
- **Links**：https://arxiv.org/abs/2612.41291
- **Problem**：多轮对话中用户增/改/撤需求；只测最新请求会漏回归，重用所有旧测试会惩罚合法变更。
- **Key innovations**：65 个 browser-based 3D games、529 user requests；按 request history 决定哪些行为应测及期望；跨 build 回放测试定位失败首次出现与变更持久性。
- **Results**：25 agent configs 中 top2 在加入仍有效旧需求测试后互换名次；1525 builds 同时用旧+最终测试，53 个全过最终测试的 build 中 25 个仍失败至少一个旧测试；19 条规则变更研究中 72/76 运行在生效时满足新规则，且 72 个后续检查全保持。

### 6.2 Patch-Conditioned Regression Recovery from Partial Success in Coding Agents
- **中文题目**：编码智能体部分成功后的补丁条件回归恢复
- **Authors**：Lang Hong Nguyet Anh, Ho Viet Duc Luong
- **Affiliation**：未在 API 元数据中给出
- **Venue**：**AAMAS 2027 Findings** (arXiv comment)
- **Links**：https://arxiv.org/abs/2612.41320
- **Problem**：agent 可能修复目标行为但引入回归；需要在不撤销目标修复的前提下修回归（PCRR）。
- **Key innovations**：Repair-the-Repair benchmark，67 behaviorally verified partial-success states，跨 43 SWE-bench issues。
- **Results**：3 model families × 2 recovery conditions，Recovery@1 仅 11.9%–23.9%；失败多为“保住目标但回归未修”；显式暴露双目标一致提升 regression repair，但对 target preservation/complete recovery 效果模型相关。

### 6.3 Solo or Spawn / AutoSE / Agent-as-Bench
| Title (EN / ZH) | Authors | Venue | Link | Key point |
|---|---|---|---|---|
| Solo or Spawn: Do Coding Agents Delegate When It Pays Off? / 单干还是派生：编码智能体会在划算时委派吗？ | Xingdi Yuan, Zhengyan Shi | arXiv 2026-12-25 | https://arxiv.org/abs/2612.41716 | SoS 基准（15 CI repair tasks）；发现可省时/省钱但 agent 未选的委派机会。 |
| AutoSE: A Local-First Software Engineering Agent for Small Open-Weight Models / AutoSE：面向小开源模型的本地优先软件工程智能体 | Aviral Gupta et al. | **ICSE 2027 Tools & Demos** | https://arxiv.org/abs/2612.41927 | 针对本地小模型上下文/工具调用/假完成问题；SWE-rebench 42 tasks 与 mini-swe-agent/OpenHands 持平，DeepSWE 20 tasks pass 29% target tests。 |
| Who Verifies the Agent? / 谁在验证智能体？ | Elena Udrescu et al. | arXiv 2026-12-25 | https://arxiv.org/abs/2612.41889 | agent 工作伪装成人类 PR 污染 GitHub 研究结论；提出 FOUR-EYES 分解。 |
| Agent as a Bench / 智能体即基准 | Fengshuo Liu et al. | arXiv 2026-12-25 | https://arxiv.org/abs/2612.41635 | 测量 AI 生成测试对 benchmark 的增量；HumanEval/MBPP+/USACO 案例。 |

## 7) World Models / Video / Multimodal Generation

| Title (EN / ZH) | Authors | Affiliation | Venue/status | Link | Key innovations / numbers |
|---|---|---|---|---|---|
| WorldShop: Training-Free Scene Editing for Interactive World Models / WorldShop：交互式世界模型的免训练场景编辑 | Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag | not confirmed | arXiv 2026-12-24 | https://arxiv.org/abs/2612.41455 | 将 context memory 当编辑接口；panorama 编辑后同步 latent history；local/global edit success 97.0%/99.0% vs 80.0%/38.0%。 |
| Strongly Language-Centric Causal World Models / 强语言中心因果世界模型 | Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng, Ceyuan Yang, Zhengzhong Liu, Lvmin Zhang, Maneesh Agrawala, Leonidas Guibas, Gordon Wetzstein | not confirmed (authors include Stanford-affiliated names historically; verify PDF) | arXiv 2026-12-24 | https://arxiv.org/abs/2612.41447 | 每几帧由 LM 生成 dense state，flow-matching video generator 仅渲染文本未覆盖部分；联合训练改善 rollout stability/memory。 |
| SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion / SpecAhead：自回归视频扩散的前瞻调度与推测解码 | Ruiqiang Zhang et al. | not confirmed | arXiv 2026-12-25 | https://arxiv.org/abs/2612.41851 | 小 Drafter + 冻结大 Target；51% latent frames drafted 时生成环路 1.73x 加速。 |
| 3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics / 3DProgramWorld：学习程序化世界模型用于稠密 3D 动力学 | Ali Bahri et al. | not confirmed | arXiv 2026-12-25 | https://arxiv.org/abs/2612.41623 | LLM 写可执行 3D dynamics program + 自写学习算法；BEHAVIOR-1K 上低于 PointWorld（~2M trajectories）均值误差，且用更少数据/CPU。 |

## 8) Games / Game Agents

| Title (EN / ZH) | Authors | Venue/status | Link | Key point |
|---|---|---|---|---|
| DCB: Gated Counterfactual Memory for Co-Evolving LLM Game Agents / DCB：面向共演化 LLM 游戏智能体的门控反事实记忆 | Guokai Chen et al. | **AAMAS 2027 Findings** | https://arxiv.org/abs/2612.36782 | counterfactual re-simulation 识别昂贵决策；GuanDan agent 击败 10 个 competition bots，Botzone 第 7。 |
| RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments / RoPlay：扩展模仿学习构建多人 3D 环境类人智能体 | David Durst, Yuguang Yue, Alex Ustimenko, Thomas Lane | arXiv 2026-12-17 | https://arxiv.org/abs/2612.29176 | 1M 小时 Roblox gameplay（16 games）；competency -0.96→+1.23（16k→1M hrs），human-likeness 15%→28%（16k→250k）。 |
| 3DGameAgentBench / 3DGameAgentBench：变化需求下的编码智能体评测 | Yuanhang Xiao et al. | arXiv | https://arxiv.org/abs/2612.41291 | 见 §6.1。 |
| Brawl Lab: From Imitation to Reinforcement Learning / Brawl Lab：从模仿到强化学习 | Sagar Chethan Kumar, Rohith Kanathur | arXiv 2026-12-19 | https://arxiv.org/abs/2612.31968 | Brawlhalla：模仿 Chosen 91% 按键准确但仅赢 2/300；PPO 后对三 hardest bots 赢 290/300。 |

## 9) LLM / Reasoning / Efficiency（精选）

| Title (EN / ZH) | Authors | Venue/status | Link | Key point |
|---|---|---|---|---|
| Token-Level Calibrated Adaptive Parallel Decoding (TELL) / Token 级校准并行解码 | Mingyu Cao et al. | ICLR 2027 | https://arxiv.org/abs/2612.41959 | 见 §1.1。 |
| HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context VLMs / HyLin：模态感知混合注意力 | Xuerui Qiu et al. | arXiv 2026-12-24 | https://arxiv.org/abs/2612.41283 | 视觉线性注意力 + 文本 softmax；7B 在 64K 时 2.1x prefill / 3.6x decode / 3.4x memory reduction。 |
| Ramulus: A Multi-Agent System for Sustained Research / Ramulus：面向持续研究的多智能体系统 | Guanlin Mo, Kangke Cheng, Hu Ding | arXiv 2026-12-24 | https://arxiv.org/abs/2612.41435 | 树结构 claims 维持长期研究；报告 Delaunay triangulations stretch factor 精确值 1.5934986...（author claim, needs domain verification）。 |
| Gated and Higher-Rank Delta Learning / 门控与高秩 Delta 学习 | (Princeton, per earlier digest context) | arXiv 2026-12 | https://arxiv.org/abs/2612.38228 | GDL/DDL-2/GDL-2；singular component 95.8–98.7% correction energy。 |

## 10) Coverage Gaps / Honest Notes

- **未完成项**：NeurIPS 2025 / ICML 2026 / CVPR 2026 / ACL 2026 / EMNLP 2025 / SIGIR 2026 / RecSys 2025 / CIKM 2025 的“官方 accepted/best paper 完整名单”本次未通过官网抓取（`websearch` 不可用；会议站点页面结构不适合盲抓）。本报告用 arXiv comment/journal_ref 中可证实的 venue 标签（KDD 2026, WWW 2026, ICLR 2026/2027, NeurIPS 2026, ICSE 2027, AAMAS 2027 Findings, AdKDD 2026）做了可追溯覆盖。
- **Affiliation 缺失**：arXiv API/摘要页很多论文不暴露结构化机构字段；本报告仅在能从页面元数据确认时写明，否则标注“not confirmed / affiliation not stated in API metadata”，避免编造。
- **“Top labs”命中**：本次检索到明确公司/平台生产信号的是 Kuaishou（S2T-PO/HRPO 生产部署/A-B）、web-scale e-commerce ads（AIRA）、大型 RTB exchange（20B+ daily requests）。未在本次 API 快照中看到带明确 Google DeepMind/OpenAI/Meta AI/Anthropic/Microsoft Research/ByteDance/Alibaba/Tencent/Baidu/Netflix/NVIDIA/Apple/Amazon 一作署名的“新会议论文”条目被稳定检出；可能受索引/查询词限制，建议后续用官网 proceedings + affiliation 过滤补扫。
- **CTR 专项**：近期“专用 CTR prediction model”新论文仍稀薄（本次可见相关更多是 auction/calibration/ads serving/system）。
- **重复控制**：已避免重复写入 wiki 已有 2026-12-29 `arxiv-daily`/`arxiv-ai-search`/`arxiv-paper-check` 的细节条目，仅在主题层汇总。

## Suggested Next Sweep (for follow-up)

1. 用官方 proceedings API/页面补齐：ICML 2026, NeurIPS 2025 awards, SIGIR 2026, RecSys 2025, CIKM 2025, ACL 2026, CVPR 2026。
2. 用 `site:arxiv.org` + affiliation 关键词（DeepMind, Meta, Microsoft Research, ByteDance, Alibaba, Tencent, Kuaishou, Baidu, NVIDIA, Apple, Amazon, Netflix, Anthropic, OpenAI）做作者/机构过滤。
3. 对 Kuaishou S2T-PO/HRPO、AIRA、RTB dispatch 下载 PDF 补全机构、实验表格与 baseline。
