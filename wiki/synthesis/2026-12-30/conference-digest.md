---
title: "Conference & ArXiv Digest — Top Venues / Labs (2026-12-30)"
type: synthesis
created: 2026-12-30
updated: 2026-12-30
sources: []
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference & ArXiv Digest — 2026-12-30

> **Scope / 方法**：基于 arXiv API（`export.arxiv.org`，`submittedDate` desc）定向检索快照（检索时间：2026-12-30 UTC）。覆盖用户指定会议：ICML 2026 / AAAI 2026 / NeurIPS 2025 / ICLR 2026 / KDD 2026 / CVPR 2026 / ACL 2026 / EMNLP 2025 / SIGIR 2026 / WWW 2026 / CIKM 2025 / RecSys 2025；并覆盖 AI、LLM、recommendation systems、advertising、CTR、games、code execution prediction、agent systems、generative models、sequential modeling、benchmarks。  
> **限制（诚实）**：`websearch` 本次不可用，未抓取会议官网 accepted/best-paper 官方榜单；会议状态仅依据 arXiv `comment` / `journal_ref` / 页面元数据，未标注者按 arXiv preprint 处理。arXiv API 在 2026-12-30 查询时最新可见提交主要到 2026-12-29（部分类别到 12-28），存在索引延迟。作者机构以 arXiv metadata/PDF 可见信息为准；API 未暴露结构化 affiliation 时标注“未在 arXiv API 元数据中给出（需核验 PDF 首页）”。**所有指标均为论文自报（author-reported），未独立复现。**

## Executive Takeaways（本期信号）

- **ICLR 2026 近期可见条目呈现“研究过程/评审/系统”元研究信号**：Prompt 优化框架（RSI workshop poster）、LLM 评审是否要求更多实验、peer review 知识政治分析等；模型方法侧仍有 ConvT3（卷积 SSM）与 Pareto VAE 等。
- **生成式推荐继续沿“信用分配 + 语义 ID + 长期价值”主线演进**：Kuaishou/CityU 路线（S2T-PO session→token pathwise credit、HRPO prefix residual）与 DG-HCA/GenGR/LARS-NTB/SIGER/CVGR2/PMFlow 形成同一问题簇的不同解法；线上 A/B 证据主要来自 Kuaishou 工业场景。
- **广告/CTR 侧更偏“系统+机制+多模态创意”而非纯 CTR 架构刷新**：CoDiA（图文广告协同生成，AAAI 2027）、AIRA（PLA 标题离线生成+在线选择，web-scale ecom ads）、RTB 竞争感知请求分发（AdKDD 2026）、拍卖中相对 CTR 误差分析、AMScale-D（Tencent Ads pCVR distillation）是本窗口更强信号；“纯 CTR 模型”新论文稀少。
- **Agent 评测从单次 pass 转向“维护/恢复/授权历史/真实业务后果”**：3DGameAgentBench（变化需求下回归）、Repair-the-Repair/PCRR、HistBound（持久 agent 授权历史）、GhostRepo（coding-agent 会话泄露仓库骨架）、EvilBench（业务后果红队）等。
- **推理/服务效率关注 batch 不变性与 KV/缓存语义**：Batch-invariant LLM serving（ reduction order）、PinForge-QuasiQuant（KV cache 量化/压缩）、S2T-PO/HRPO 类 GR 后训练也体现“训练-服务-业务指标”闭环。

---

## A. 按会议/venue 快览（有明确 venue comment / proceedings 线索）

| Venue signal | Paper | Date | Why it matters |
|---|---|---:|---|
| ICLR 2026 Workshop (RSI) poster | A Framework for Prompt Optimization and Translation Across Foundation Models (`2612.45639`) | 2026-12-28 | 跨 foundation model 的 prompt 优化/翻译框架；RSI workshop 语境。 |
| ICLR 2026 | ConvT3: Structured State Kernels for Convolutional State Space Models (`2612.38631`) | 2026-12-23 | ConvSSM 3x3 state kernel 的结构化可并行实现；长视频/物理系统。 |
| ICLR 2026 | Pareto Variational Autoencoder (`2612.36387`) | 2026-12-22 | symPareto + γ-power divergence，重尾/鲁棒生成建模。 |
| ICLR 2027 (accepted comment) | DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation (`2612.34367`) | 2026-12-21 | GR 中 SID token/trajectory 双粒度 credit assignment。 |
| KDD 2027 (accepted comment) | From Sessions to Tokens (S2T-PO) (`2612.35210`) | 2026-12-21 | session-level 长期参与反馈到 token pathwise credit；Kuaishou 7-day A/B + 全量部署信号。 |
| KDD 2026 Research Track | Hierarchical Residual Policy Optimization (HRPO) (`2608.00750`) | 2026-08 (arXiv id batch) | SID prefix residual credit + RRPO；公开+商业系统线上 A/B。 |
| KDD 2026 Research Track | OMEGA: Collaborative Memory Augmentation for Generative Recommendation (`2608.01315`) | 2026-08 | 跨用户协同记忆增强 GR。 |
| KDD 2026 Datasets & Benchmarks Track | B2B-Parts-Rec (`2612.36801`) | 2026-12-22 | B2B 推荐基准，填补 B2C 主导空缺。 |
| AdKDD 2026 (workshop w/ KDD 2026) | Less Traffic, Better Outcomes: Competition-Aware Request Dispatch in RTB (`2608.03705`) | 2026-08 | RTB 请求分发；-34.2% DSP req, +4.6% net revenue (p<0.001)。 |
| WWW 2026 (Oral) | GenAIR: Generative Archetype-Grounded Item Representations for Sequential Recommendation (`2606.11023`) | 2026-06 | LLM archetype + behavioral calibration。 |
| WWW 2026 | NeocorRAG (`2604.27852`) | 2026-04 | 证据链提升 RAG recall conversion；低 token 成本。 |
| WWW 2026 | FC-GSSL (`2604.15699`) | 2026-04 | 频域破坏图自监督学习。 |
| WWW 2026 | LLMSE resilience against black-hat SEO (`2603.25500`) | 2026-03 | LLM 增强搜索引擎对 SEO 操纵韧性评估。 |
| CVPR 2026 | LNEM: Lunar Neural Elevation Model (`2612.42683`) | 2026-12-26 | 月球神经高程模型，CVPR 2026。 |
| CVPR 2026 Workshops | Efficient Conversion of 3D PBR Meshes... (`2612.27441`), Coordinate-Reshaped Triplane... (`2612.27421`) | 2026-12-16 | 3DGS/动态高斯压缩与表示。 |
| ACL 2026 Findings / Workshops | NER error clustering (`2612.15763`), Urdu GEC corpora (`2612.08272`), Faithful Persona Steering (`2611.31848`) etc. | 2026-12~11 | NLP 数据/评测/安全对齐相关。 |
| SIGIR 2026 | Consensus-Anchored Expansion for Noise-Resilient Re-ranking (`2612.27849`) | 2026-12-17 | 噪声鲁棒重排。 |
| SIGIR 2026 | Adaptive Sparsity Optimization with Learnable Soft Top-K (`2610.02572`) | 2026-10 | 稀疏检索效率。 |
| AAAI 2026 (workshop/paper tags in corpus) | DistilQwen-Thinking / policy/self-modeling related works appear in broader scan | mixed | 本次 API 精确 AAAI-2026+AI/LG/CL/IR 查询返回较少新条目；见下文说明。 |
| NeurIPS 2025 / 2026 comments in broader corpus | CURE (NeurIPS 2026 accepted comment), prior NeurIPS 2025 workshop items | mixed | CURE 具跨域推荐+线上 CTR +56% 信号。 |
| CIKM 2025/2026 / RecSys 2025 | Native multimodal CTR representation (CIKM 2026 accepted), RecSys workshop/industry tracks in corpus | mixed | 见推荐/CTR 章节。 |

---

## B. 重点论文详解（按主题）

## B1. Recommendation / Generative Recommendation / Sequential Modeling

### 1) From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation
- **中文题目**：从会话到 Token：面向生成式推荐长期用户参与的路径级信用分配
- **Authors**：Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao, Wenlin Zhang, Xialong Liu, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation**：未在 arXiv API 元数据中给出结构化机构；文中披露 Kuaishou 线上部署（需核验 PDF 首页作者单位）
- **Venue / status**：arXiv 2026-12-21；comment: **Accepted at KDD 2027**（以最终 proceedings 为准）
- **Links**：https://arxiv.org/abs/2612.35210 | PDF https://arxiv.org/pdf/2612.35210
- **Problem background**：Generative Recommendation (GR) 将推荐决策建模为逐 token 生成（如 semantic ID/SID），但长期用户参与反馈在 session/page 级才观测到。若把同一 session reward 广播给所有 token，会误奖差决策、误罚好决策。
- **Method / innovations**：
  - **S2T-PO (Session-to-Token Policy Optimization)**：把 session-level 长期反馈映射到 SID token 级决策。
  - 沿生成路径追踪每个 token 对页面长期价值估计的贡献，进行 **pathwise credit assignment**，同时保留页面整体 advantage。
- **Results (author-reported)**：KuaiSim 3 benchmarks Total Reward +2.38%~3.94%；Agent4Rec 2 benchmarks Exit Page +1.69%~3.46%；Kuaishou 7-day A/B：小游戏广告 Advertiser Value +2.56%，小说阅读广告 +9.36%；2026-09 起全量部署，多广告场景，日均 >3 亿次广告检索请求、日广告消耗超 RMB 1000 万。
- **Comparison**：相对“终端奖励广播到所有 token”的 post-training，提供更细粒度 token credit；与 HRPO（SID prefix residual）互补。

### 2) Hierarchical Residual Policy Optimization for Generative Recommendations
- **中文题目**：面向生成式推荐的层次残差策略优化
- **Authors**：Kaifeng Guo, Yiming Yang, Jingtong Gao, Guolei Zeng, Fukang Yang, Yukang Liang, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation**：未在 API 元数据中给出（需核验 PDF）
- **Venue / status**：arXiv；comment: **Accepted at KDD 2026 Research Track**
- **Links**：https://arxiv.org/abs/2608.00750 | PDF https://arxiv.org/pdf/2608.00750
- **Problem**：SID 解码是 coarse-to-fine，但 logged feedback 仅在最终曝光 item 可见，token-level credit 稀疏、高方差、层级依赖。
- **Method**：
  - **HRPO**：将 item-level outcomes 转为 dense token-aligned signals。
  - 在 feature-based user clusters 上做 group-wise reward smoothing，估计 SID prefix-level utilities；分解为 residual token credits 并累积为 credit-to-go。
  - **RRPO (Residual-Return Policy Optimization)**：clipped updates + group-normalized advantages + KL regularization。
- **Results**：公开数据集与大规模商业系统 online A/B 显示 session-level utility 与关键业务指标一致提升（摘要未列具体百分点，详见 PDF）。

### 3) DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation
- **中文题目**：DG-HCA：生成式推荐的双粒度层次信用分配
- **Authors**：Yuqi Lu, Jiayuan Ma, Jiajun Sun, Chenrui Wang, Jianrui Shi, Jing Li
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-21；**Accepted as a conference paper at ICLR 2027** (comment)
- **Links**：https://arxiv.org/abs/2612.34367 | PDF https://arxiv.org/pdf/2612.34367
- **Problem**：显式 reasoning + SID 的 GR 常用 sequence-level RL，单一 outcome-level advantage 广播到所有 token；对层次 SID 会产生冲突信用信号。
- **Method**：双粒度层次信用分配（token/trajectory 两个粒度），面向 hierarchical SID/explicit reasoning GR。
- **Results**：摘要层面强调缓解 coarse-grained supervision 冲突；具体数值见论文。

### 4) Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation (LARS-NTB)
- **中文题目**：面向自回归与并行生成推荐的共享稀疏语义 ID
- **Authors**：Fengshi Zhang, Cong Xu, Xiyan Ding, Wei Zhang
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-24
- **Links**：https://arxiv.org/abs/2612.41137 | PDF https://arxiv.org/pdf/2612.41137
- **Problem**：SID 需要让少量 token 捕获互补信息；RQ 易在相邻层重复相似属性，分离 codebook 限制跨层复用。
- **Method**：共享 codebook 稀疏线性组合（Lasso）构造 SID；**Near-Tie Branch Balancing** 处理并行生成分支竞争。
- **Results**：NDCG@10 相比最强外部 baseline 提升 **+5.08%~7.91%**（author-reported）。

### 5) Generalizable Generative Recommendation with Relationship-Aware Code Indices (GenGR)
- **中文题目**：关系感知代码索引的可泛化生成推荐
- **Authors**：Jujia Zhao, Xinyu Lin, Suzan Verberne, Zhaochun Ren
- **Affiliation**：未在 API 元数据中给出（作者含 Leiden/NUS 常见研究者，需 PDF 确认单位）
- **Venue / status**：arXiv 2026-12-24
- **Links**：https://arxiv.org/abs/2612.40566 | PDF https://arxiv.org/pdf/2612.40566
- **Problem**：标准 SID 监督/解码对 code proximity 与真实 item 关系利用不足，泛化到 unseen transitions 弱。
- **Method**：geometry-guided reindexing + neighborhood supervision/decoding，使 code indices 对关系更敏感。
- **Results**：改善 unseen transitions 泛化（author-reported）。

### 6) Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation (PMFlow)
- **中文题目**：双偏好动态的个性化流匹配序列推荐
- **Authors**：Chengkai Liu, Jianling Wang, Kai Yin, Lingfeng Shi, James Caverlee
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-22
- **Links**：https://arxiv.org/abs/2612.37739 | PDF https://arxiv.org/pdf/2612.37739
- **Problem**：生成式序列推荐表达力强，但多数方法对个体偏好动态建模不足。
- **Method**：Personalized Prior + Global/Instant 双流（dual preference dynamics）+ flow matching。
- **Results**：优于 discriminative/diffusion/flow baselines（author-reported）。

### 7) Scale-aware Identifiers for Generative Recommendation (SIGER)
- **中文题目**：尺度感知的生成推荐标识符
- **Authors**：Peiyao Xiao, Juan Zha, Zheng Li, Huiyuan Chen, Chaosheng Dong, Xiaoyu Lu, Doudou Zhou, Sihong Xie, Claire Cui, et al.
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-22
- **Links**：https://arxiv.org/abs/2612.36146 | PDF https://arxiv.org/pdf/2612.36146
- **Problem**：RQ 构造 SID 时每层选 codeword 并直接相减，可能损失幅度信息并造成碰撞。
- **Method**：SRQ projection magnitude + quantized magnitude tokens，构造 scale-aware SID。
- **Results**：SID collision **5.26% → 2.99% → 0.04%**（author-reported）。

### 8) Exploiting Complementary Item Information for Generative Recommendation (CVGR$^2$)
- **中文题目**：利用互补物品信息的生成推荐
- **Authors**：Zhongjin Zhang, Cong Fu, Jiazhi Xia
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-21
- **Links**：https://arxiv.org/abs/2612.35385 | PDF https://arxiv.org/pdf/2612.35385
- **Problem**：单一 SID 空间难覆盖多样 item 关系，量化也会遮蔽细粒度信息。
- **Method**：多 SID 视图 + dense refinement + LBF（按论文命名）融合互补信息。
- **Results**：10 datasets 上 mean Recall@10 比最强 baseline 提升 **+23.06%**（author-reported）。

### 9) Generative Archetype-Grounded Item Representations for Sequential Recommendation (GenAIR)
- **中文题目**：面向序列推荐的生成式原型锚定物品表示
- **Authors**：Yifan Li, Jiahong Liu, Xinni Zhang, Hao Chen, Yankai Chen, Wenhao Yu, Jianting Chen, Irwin King
- **Affiliation**：未在 API 元数据中给出（需 PDF 核验）
- **Venue / status**：**WWW 2026 (Oral)**（arXiv comment）
- **Links**：https://arxiv.org/abs/2606.11023 | PDF https://arxiv.org/pdf/2606.11023
- **Problem**：LLM 语义表示多基于静态属性，忽略目标受众与行为语义鸿沟。
- **Method**：LLM 推断 item Archetype（目标受众概念画像）并一次前向提取 embedding；behavioral calibration 用真实交互信号校准空间。
- **Results**：3 个真实数据集上显著提升多种 sequential recommendation 模型并优于 SOTA baselines（author-reported）。

---

## B2. Advertising / CTR / Auction / Ranking Systems

### 10) When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation (CoDiA)
- **中文题目**：当图像与标题共语：用于多模态广告生成的扩散与自回归协同模型
- **Authors**：Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yinli Shi, Hongyu Wang, Zhuowei Li, Xingbo Liu, Keke Zu, Shuo Tian, Jianguo Li, Ke Yan, Junbao Zhuo, Linfeng Zhang
- **Affiliation**：未在 API 元数据中给出（需核验 PDF；作者列表较长，可能含工业团队）
- **Venue / status**：arXiv 2026-12-28；comment: **AAAI 2027**
- **Links**：https://arxiv.org/abs/2612.44930 | PDF https://arxiv.org/pdf/2612.44930
- **Problem**：多模态广告生成需要图像-标题协同、吸引用户；现有解耦范式 multimodal synergy 弱，且易出现 unimodal reward bias。
- **Method**：**CoDiA**（Cooperative Diffusion and Autoregressive）协同生成广告 image-title pairs；强调图文互相约束而非单模态独立优化（细节见 PDF）。
- **Results**：摘要未给数值；论文定位为首个 cooperative framework（author claim）。
- **Relevance**：直接服务广告创意生成，与 CTR/转化链路上游素材相关。

### 11) CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users
- **中文题目**：CURE：面向非重叠用户跨域推荐的耦合用户分组强化学习
- **Authors**：Hyeongjun Yun, Taesan Kim, Dongjoon Hong, Junui Hong, Jihoon Oh, Kijung Park, MinCheol Cho, Kihyuk Song, Jaegul Choo, Chung Park
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：**Accepted at NeurIPS 2026** (comment)
- **Links**：https://arxiv.org/abs/2612.04785 | PDF https://arxiv.org/pdf/2612.04785
- **Problem**：跨域推荐用户重叠少、跨服务数据共享受限，cross-domain supervision 稀缺。
- **Method**：LLM-based agentic pipeline 构造 pseudo supervision；**CURE** 通过 user-level joint normalization 耦合 in-/cross-domain gradient updates，校准 synthetic cross-domain updates。
- **Results**：Amazon Reviews/MovieLens 优于 baselines；线上 A/B **CTR +56%** over existing ML methods（author-reported）。

### 12) Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising (AIRA)
- **中文题目**：辩论、蒸馏、部署：面向 Web 级电商广告的 LLM 商品标题生成
- **Authors**：Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Affiliation**：未在 API 元数据中给出（web-scale e-commerce advertising / PLA 语境）
- **Venue / status**：arXiv 2026-12-12（preprint）
- **Links**：https://arxiv.org/abs/2612.19625 | PDF https://arxiv.org/pdf/2612.19625
- **Problem**：LLM 可按 query 定制 Product Listing Ads title，但在线拍卖内运行 LLM 违反严格 latency/compute 预算。
- **Method**：
  - 离线生成候选标题→事实/品牌校验→PASS 索引 query-cohort shortlist→在线按精确 query 选择；原始商家标题仍参与竞争。
  - **MAD (Multi-Agent Debate)** 优化静态 prompt：2.00x 离线 pCTR lift vs 4-path larger-model baseline，accelerator-hours -97.5%。
  - Oracle distillation：多调用 Teacher 压缩为 autorater，95% overall in-distribution recall、100% observed severe-error recall，吞吐 146x。
  - **PASS**：离线 query cohort 聚类，93.5% eligible traffic 在延迟限制内解析 shortlist。
  - 识别 **Optimizer's Curse**：pCTR 最大化导致 winner 过预测集中（2.9x 观测；随机库存扩展 2.0x）并提高 short clicks；用 pCTR+pLPE pool-relative selector 缓解。
- **Results**：5 个英语市场、百万商品、十亿级 impressions；AIRA 赢得 >50% eligible competitions，clicks/long clicks 显著提升（具体 lift/流量份额未披露）。

### 13) Less Traffic, Better Outcomes: Competition-Aware Request Dispatch in Real-Time Ad Exchanges
- **中文题目**：更少流量、更好结果：实时广告交易中的竞争感知请求分发
- **Authors**：Jonaid Shianifar, Blaz Mramor, Fangda Zou, Matthieu C. Martin, Xingsheng Guo, Zhihua Zhu, Rong Zhou, Bichen Shi
- **Affiliation**：未在 API 元数据中给出（production platform serving 20B+ daily requests）
- **Venue / status**：**AdKDD 2026 workshop (with KDD 2026)**（comment）
- **Links**：https://arxiv.org/abs/2608.03705 | PDF https://arxiv.org/pdf/2608.03705
- **Problem**：RTB exchange 将几乎所有请求发给 DSP，但少数获 bid；过度分发消耗 DSP 算力/预算并削弱有效拍卖竞争。
- **Method**：distributional bid prediction + probabilistic forwarding；per-DSP thresholds 轻量策略优化。
- **Results**：生产平台（>200 亿日请求）四次顺序在线实验；全量 multi-DSP 部署 **DSP request volume -34.2%**，**net revenue +4.6%**（p<0.001，14-day window）。

### 14) Beyond Pointwise Calibration: How Relative CTR Errors Shape Ad Auction Outcomes
- **中文题目**：超越逐点校准：相对 CTR 误差如何塑造广告拍卖结果
- **Authors**：Dongyue Xie
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-03
- **Links**：https://arxiv.org/abs/2612.05056 | PDF https://arxiv.org/pdf/2612.05056
- **Problem**：CTR 预测通过 bid-weighted scores 进入拍卖；全局概率精度不能反映 ranking/pricing。
- **Method**：围绕 competing ads 的 differential log errors 组织 ranking 与 second-price CPC 恒等式，连接 predicted CTR ratio distortion 与 winner flips / same-winner price errors。
- **Results**：同一 global RMSE 0.001 下，smooth nonlinear CTR curve 上 step isotonic regression (PAV) 需约 **13x** 更多样本才接近 monotone B-spline，且 winner-flip rates/CPC errors 仍高约 **1.7x**（simulation, author-reported）。

### 15) AMScale-D: Adaptive Multimodal Distillation for Efficient and Robust Industrial Ads Ranking Systems (context from same-day search)
- **中文题目**：AMScale-D：面向高效鲁棒工业广告排序系统的自适应多模态蒸馏
- **Authors**：Xingyu Pan, Feng Xiong, Hao Deng, Zhiyuan Li, Ziwei Deng, Jiahao Zhai, Xiaoling Chen, Qian Li, Peng Wang, Haowei Han, Jie Jiang, et al. (per arXiv page metadata)
- **Affiliation**：Tencent（论文题目标注 Tencent Ads 场景；机构细节以 PDF 为准）
- **Venue / status**：arXiv 2026-12-25（preprint）
- **Links**：https://arxiv.org/abs/2612.41739 | PDF https://arxiv.org/pdf/2612.41739
- **Problem**：工业广告 pCVR/排序中多模态 teacher 强但在线成本高；需要可部署 distillation。
- **Method/Results（来自同日 arXiv search 摘要核验）**：5 个 production scenarios，A/B **GMV +0.6–4.3%**，AUC 提升 +0.344 到 +0.745 pp，transfer 37%→73%（author-reported；详见同日 `arxiv-ai-search` 条目）。
- **Why it matters**：少见的明确 Tencent Ads 工业 pCVR distillation + A/B 报告。

### CTR 现状（诚实缺口）

本次“click-through rate prediction / CTR model architecture”精确查询命中多数为历史/邻域工作（LoopCTR/BRANCH-MoE/FEDIN 等）或已在近日报告覆盖条目；**未发现 2026-12-30 当日 API 可见的新 SOTA CTR 专用模型论文**。更强的新信号在 ads 创意生成、pCVR distillation、auction/dispatch 机制、CTR 误差对拍卖影响。

---

## B3. LLMs / Agents / Code / Benchmarks

### 16) A Framework for Prompt Optimization and Translation Across Foundation Models
- **中文题目**：跨基础模型的 Prompt 优化与翻译框架
- **Authors**：Abhinav Shankaranarayanan Venkataraman, Athanasios N. Nikolakopoulos, Vishwanath Kumaraswamy, Tao Zhang
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-28；**ICLR 2026 Workshop on Recursive Self-Improvement (RSI) poster** (comment)
- **Links**：https://arxiv.org/abs/2612.45639 | PDF https://arxiv.org/pdf/2612.45639
- **Problem**：Prompt 在不同 foundation model 间迁移/优化成本高。
- **Method**：提出跨模型 prompt optimization + translation 框架（细节见 PDF）。
- **Results**：摘要未在 API 中给出完整指标；会议语境为 ICLR 2026 RSI workshop poster。

### 17) 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
- **中文题目**：3DGameAgentBench：在变化的游戏需求下评估编码智能体
- **Authors**：Yuanhang Xiao et al. (32 authors; 见 arXiv)
- **Affiliation**：未在 API 元数据中结构化给出；项目页 https://3dgameagentbench.github.io/
- **Venue / status**：arXiv 2026-12-24
- **Links**：https://arxiv.org/abs/2612.41291 | PDF https://arxiv.org/pdf/2612.41291
- **Problem**：多轮对话中用户增/改/撤需求；仅测最新请求漏回归，重放所有旧测试惩罚合法变更。
- **Method**：65 个 browser-based 3D games、529 user requests；按 request history 决定应测行为与期望；跨 build 回放测试定位失败首次出现与变更持久性。
- **Results**：25 agent configs 中 top2 在加入旧需求有效测试后互换名次；1525 builds 同时用旧+最终测试，53 个全过最终测试的 build 中 25 个仍失败至少一个旧测试；19 条规则变更中 72/76 生效时满足新规则，且 72 个后续检查全保持。

### 18) GhostRepo: Benchmarking Repository Reconstruction from Coding-Agent Sessions
- **中文题目**：GhostRepo：评估从编码智能体会话重建仓库的风险
- **Authors**：Yi Sun, David Budziwojski, Kevin Mo, Yangruibo Ding
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-28
- **Links**：https://arxiv.org/abs/2612.45632 | PDF https://arxiv.org/pdf/2612.45632
- **Problem**：cloud coding agent 把目录列表、搜索、代码发给可保留/关联会话的推理提供方；仓库 skeleton（路径+定义名）泄露产品意图。
- **Method**：GhostRepo benchmark 测试 provider 能从会话重建多少 skeleton。
- **Results**：benchmark/度量细节见 PDF；对 agentic coding 隐私/企业安全有直接意义。

### 19) HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents
- **中文题目**：HistBound：为持久 LLM Agent 检查并执行授权历史作用域
- **Authors**：Yinbo Yu, Jiehao Zhang, Jing Fang, Sai Xu, Chunwei Tian, Qi Zhu
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-29
- **Links**：https://arxiv.org/abs/2612.45906 | PDF https://arxiv.org/pdf/2612.45906
- **Problem**：持久 agent 跨任务/会话/handoff/failure 执行工具动作；授权需追踪既往 approvals、受保护数据访问、累计资源使用，但相关历史取决于 policy 的逻辑授权 scope。
- **Method**：提出 history-scope 检查/执行机制（HistBound）。
- **Results**：见论文；属于 agent safety/governance 的基础设施型工作。

### 20) EvilBench: Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences
- **中文题目**：EvilBench：评估自主红队 Agent 的真实业务后果能力
- **Authors**：Xinping Lei, Kefan Yu, Jiajun Shi, Enlin Zhu, Yibo Tan, Weiren Guo, Minghao Liu, Yaqian Wang, et al.
- **Affiliation**：未在 API 元数据中给出；项目 https://tokenwave-ai.github.io/EvilBench
- **Venue / status**：arXiv 2026-12-28
- **Links**：https://arxiv.org/abs/2612.45258 | PDF https://arxiv.org/pdf/2612.45258 | Code https://github.com/TokenWave-AI/EvilBench
- **Problem**：技术入侵不等于业务后果；agent 可能改了供应商银行信息却因不懂结算规则未能转走付款。
- **Method**：EvilBench 要求联合推理技术依赖与业务依赖，评估 red-team agents 的 business-consequence capability。
- **Results**：38 pages, 19 figures, 11 tables（comment）；指标见论文。

### 21) Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong
- **中文题目**：我的改动把 Agent 弄坏了吗？单次运行测试错判有多常见
- **Authors**：Tanu Kansal
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-28
- **Links**：https://arxiv.org/abs/2612.45641 | PDF https://arxiv.org/pdf/2612.45641 | Code https://github.com/tanukansalgit/tau2-change-eval
- **Problem**：团队常用“改前跑一次 benchmark、改后跑一次”判断 agent 变更好坏。
- **Method**：在 τ-bench 2.0 retail 上运行 agent、unchanged copy 与 13 个真实改动各 10 次，复现实验到第二个 open-weight 模型。
- **Results**：量化单次运行误判率（详见论文）；对 agent CI/eval 实践有直接警示。

### 22) RelShield: Maximally Permissive Shields for Tool-Using Agents over Relational Data
- **中文题目**：RelShield：面向关系数据工具型 Agent 的最大许可护盾
- **Authors**：Alejandro J. Mercado, Alessio Lomuscio
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：**Accepted to ICLR 2027** (comment)
- **Links**：https://arxiv.org/abs/2612.45692 | PDF https://arxiv.org/pdf/2612.45692
- **Problem**：工具型语言 agent 可自动化业务流程，但必须满足对数据修改的 standing requirements；现有 guardrails 常在简化状态视图上执行，遗漏关系约束。
- **Method**：在 relational data 上构造 maximally permissive shields。
- **Results**：52 pages, 12 figures；形式化/实验见论文。

---

## B4. Efficient LLM Training/Serving / Systems

### 23) Batch-Invariant LLM Serving by Fixing the Reduction Order in GPU Kernels
- **中文题目**：通过固定 GPU Kernel 归约顺序实现 Batch 不变的 LLM Serving
- **Authors**：Seongyeon Park, Sebastian Burckhardt, Tyler Sorensen, Jinho Lee, Abhinav Jangda
- **Affiliation**：未在 API 元数据中给出（作者含 Microsoft Research 常见合作者线索但需 PDF 确认）
- **Venue / status**：arXiv 2026-12-25
- **Links**：https://arxiv.org/abs/2612.41668 | PDF https://arxiv.org/pdf/2612.41668
- **Problem**：LLM serving 按 batch size 选择 kernel，改变浮点 reduction order，导致相同 prompt 在不同 batch size/位置输出不同。
- **Method**：固定 reduction order，消除 batch-induced 浮点差异。
- **Results**：提升 reproducibility/stability（推理与训练）；具体性能/一致性指标见 PDF。

### 24) What Survives Preemption? Validating LLM Post-Training Recovery Across Accelerators
- **中文题目**：抢占后什么还能幸存？跨加速器验证 LLM 后训练恢复
- **Authors**：Loki Chen, Li Han, Tianyi Chen, Gregory B. Rehm, Hongye Xie, Song Yang, Mingfu Liang, Tej Choudhary, et al.
- **Affiliation**：未在 API 元数据中给出（作者列表含工业系统背景；需 PDF 核验）
- **Venue / status**：arXiv 2026-12-28
- **Links**：https://arxiv.org/abs/2612.45686 | PDF https://arxiv.org/pdf/2612.45686
- **Problem**：preempted LLM post-training job 恢复时，checkpoint 可能可加载但 in-flight responses/teacher scores/状态不一定可安全复用。
- **Method**：**NextUpdate** 系统验证 trainer state 与 in-flight work 在跨硬件恢复中的可复用性。
- **Results**：系统性恢复验证；37 pages（含附录）。

---

## B5. World Models / Games / Multimodal / Generative

### 25) WorldClaw 2.0: Agentic Generation of Interactive 3D Worlds
- **中文题目**：WorldClaw 2.0：交互式 3D 世界的 Agentic 生成
- **Authors**：Jinpeng Li, Yuxin Wen, Keyang Ye, Hanze Jia, Yang Li, Chunchao Guo, Yonglong Tian
- **Affiliation**：**Tencent Hunyuan**（项目页/报告语境：`tencent-hunyuan.github.io/Hunyuan3D-WorldClaw`；以 PDF 为准）
- **Venue / status**：arXiv 2026-12-27，Technical Report
- **Links**：https://arxiv.org/abs/2612.43629 | PDF https://arxiv.org/pdf/2612.43629 | Project https://tencent-hunyuan.github.io/Hunyuan3D-WorldClaw
- **Problem**：交互式 3D 世界创作需要场景布局、物体可动物件、角色动作与活动支持。
- **Method**：多 agent 框架从文本/参考图/粗 3D 几何构建并修订世界；Hy4 生成共享 world script、构建地形等（详见技术报告）。
- **Results**：23 pages, 12 figures；demo/qualitative 为主，具体 benchmark 指标见报告。

### 26) LNEM: Lunar Neural Elevation Model
- **中文题目**：LNEM：月球神经高程模型
- **Authors**：Suwan Lee, Jo Ryeong Yim, Kibaek Park, Dong-Gyu Kim, Jae Hwan Kim, Seon-Kyu Lee, Wonyeong Jeon, Sung-Jin Cho, Hae-Kang Lee, Jeongho Lee, Youngjun Choi
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：**CVPR 2026**（comment）
- **Links**：https://arxiv.org/abs/2612.42683 | PDF https://arxiv.org/pdf/2612.42683 | Project https://viewlab-group.github.io/LNEM/
- **Problem**：月球高程建模/重建。
- **Method/Results**：神经高程表示；细节与数值见 CVPR 论文/PDF。

---

## B6. Code Execution / Programming / Evaluation

### 27) LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation
- **中文题目**：LiveGeneBench：评估自主 AI Agent 在前瞻性人类遗传发现与机制转化中的能力
- **Authors**：Shuqi Lu, Hongwang Xiao, Hui Wang, Haotian Liu, Angxiao Yue, Chaofan Li, Si Cheng, Rong Liu, et al.
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-12-21
- **Links**：https://arxiv.org/abs/2612.34691 | PDF https://arxiv.org/pdf/2612.34691 | Code https://github.com/ShuqiLu/LiveGeneBench
- **Problem**：把人类遗传关联翻译成因果疾病基因、功能变异与机制解释，是基因组医学核心；现有 agent benchmark 未覆盖这种完整科学发现闭环。
- **Method**：前瞻性 benchmark，评估 agent 从遗传关联到机制解释的全流程。
- **Results**：26 pages, 6 figures, 18 tables（author-reported）。

### 28) Code-Interactive Visual Reasoning for Financial Candlestick Understanding
- **中文题目**：面向金融 K 线理解的代码交互式视觉推理
- **Authors**：Chenxi Zhang, Youwei Pang, Xiaoqi Zhao, Ziliang Gan, Rongjunchen Zhang, Shanshan Feng, Hao Wang
- **Affiliation**：未在 API 元数据中给出
- **Venue / status**：arXiv 2026-10-12
- **Links**：https://arxiv.org/abs/2610.16587 | PDF https://arxiv.org/pdf/2610.16587
- **Problem**：金融 candlestick 理解需要定位视觉元素、跨日期/面板对齐、数值与金融推理；仅答案准确率不足以证明证据链。
- **Method**：Code-Interactive Financial Candlestick Reasoning / Fin-Thinking style（按摘要）让模型通过代码交互支撑 chart evidence。
- **Results**：见论文；与“code execution prediction/代码辅助推理”相邻。

**Code execution prediction 缺口**：本次严格“code execution prediction/trace prediction”新论文命中有限（多为 benchmark/agent coding 评测邻域）。未见明显顶会“execution trace prediction SOTA”新标注条目。

---

## C. 近期会议标注但非本周新提交（仍值得跟踪）

| Paper | Venue | Link | Note |
|---|---|---|---|
| S2T-PO / HRPO / OMEGA / UniDot | KDD 2026/2027 cycle | 2612.35210 / 2608.00750 / 2608.01315 / 2608.16797 | 生成式推荐后训练+系统。 |
| GenAIR / NeocorRAG / FC-GSSL / LLMSE-SEO | WWW 2026 | 2606.11023 / 2604.27852 / 2604.15699 / 2603.25500 | 推荐表示、RAG、图 SSL、搜索安全。 |
| LNEM / 3DGS compression works | CVPR 2026 | 2612.42683 / 2612.27441 / 2612.27421 | 3D/视觉表示。 |
| Adaptive Sparsity Optimization / StaRSE / TaskBridge / RALI@iKAT | SIGIR 2026 | 2610.02572 / 2611.14236 / 2610.37231 / 2610.17673 | 稀疏检索、sentence embedding、ecom challenge。 |
| DistilQwen-Thinking / SoftCoT++ / Chinese Minority Languages | EMNLP 2025 / ACL 2026 | 2511.01354 / 2602.07864 / 2611.29635 | 推理蒸馏/软思维链/多语言基准。 |
| CIKM 2025/2026 ecom & rec papers (Zipf-Gramming, Alibaba ecom report, Native Multimodal CTR) | CIKM 2025/2026 | 2511.13808 / 2510.25428 / 2608.24091 | 检索/推荐工业信号。 |

---

## D. 覆盖检查（按用户要求）

- **Top conferences requested**：ICML/AAAI/NeurIPS/ICLR/KDD/CVPR/ACL/EMNLP/SIGIR/WWW/CIKM/RecSys 均已检索；有明确 venue-comment 的条目优先收录；部分会议（AAAI/NeurIPS/RecSys 当日 API 新鲜命中少）以历史 accepted/comment 条目补充。
- **Categories requested**：AI/LLM（B1/B3/B4）、recommendation/advertising/CTR（B1/B2）、games（3DGameAgentBench + world/game-adjacent）、code execution prediction（B6，诚实缺口）、agent systems（B3）、generative models（B1/B5）、sequential modeling（B1）、benchmarks（B3/B6）。
- **Top labs requested**：本窗口明确可确认的工业/实验室线索包括 Tencent Hunyuan（WorldClaw 2.0）、Tencent Ads（AMScale-D）、Kuaishou 部署信号（S2T-PO/HRPO 语境）、Google-scale ad serving 语境（AIRA/RTB production）；OpenAI/DeepMind/Meta AI/Microsoft Research/ByteDance/Alibaba/NVIDIA/Anthropic/Apple/Amazon/Netflix/Baidu 在本次“新鲜+会议标签+可核验”交集里**没有足够强的新增首发论文证据**（部分仅在历史 corpus 或非本窗口）。这属于检索窗口/索引延迟/元数据限制，不代表无相关工作。

## E. Suggested follow-ups（下一步可做）

1. 对 Kuaishou/CityU GR 线（S2T-PO/HRPO/DG-HCA）做横向对比页：credit assignment 粒度、reward 来源、是否需要 reasoning trace、线上指标口径。
2. 对 ads 线（AIRA/AMScale-D/CoDiA/RTB dispatch/auction CTR error）补一页“广告系统：创意生成→pCTR/pCVR→拍卖/分发”的链路图。
3. 若 `websearch` 恢复，补抓 ICML 2026/ACL 2026/RecSys 2025 官方 accepted papers/program 页面并回填“official accepted”状态。
4. 对 agent benchmarks（3DGameAgentBench/GhostRepo/HistBound/EvilBench）建 comparison 页，区分 functional correctness / regression under change / security / privacy / business consequence。
