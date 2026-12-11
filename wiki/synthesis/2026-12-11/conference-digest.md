---
title: Conference Digest 2026-12-11
type: synthesis
created: 2026-12-11
updated: 2026-12-11
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, meta, apple, tencent, baidu, huawei, microsoft, daily-digest]
---

# Conference Digest 2026-12-11 — 顶会论文速递

## Scope and method（范围与方法）

- **日期：** 2026-12-11（周五）。覆盖目标会议 **ICML 2026、AAAI 2026、NeurIPS 2025、ICLR 2026、KDD 2026、CVPR 2026、ACL 2026、EMNLP 2025、SIGIR 2026、WWW 2026、CIKM 2025、RecSys 2025**，及一般近期 arXiv 论文（AI/LLM、推荐、广告、CTR、游戏、code execution prediction、agent 系统、生成模型、sequential modeling、benchmark）。共 **39 篇**：会议标注 24 篇（每会 2 篇）+ 一般近期 15 篇。
- **检索方式：** `websearch` 多次返回 cancelled → 改用 **arXiv Export API**（`export.arxiv.org/api/query`）。三路 lane：(1) 会议定向 `co:"<venue>"` ×15（每 lane 取 submittedDate 最新 25 条）；(2) 近期类别 `cat:{cs.AI,cs.LG,cs.CL,cs.IR,cs.CV}` × `submittedDate:[2026-12-08 TO 2026-12-11]`；(3) 主题词 ×15（recommendation / click-through rate / advertising / CTR prediction / sequential recommendation / LLM agent / multi-agent / generative recommendation / code execution / benchmark / video generation / diffusion model / reinforcement learning / time series forecasting / game，窗口 2026-11-15→12-11）+ 机构名 ×15（ByteDance … OpenAI，窗口 2026-11-01→12-11）。合计 **1,174 篇去重候选**，与全 wiki 已收 **11,631 个 arXiv ID**（含今日 sibling `arxiv-daily` / `arxiv-ai-search` / `arxiv-paper-check` 未提交文件）比对后 **868 篇为新条目**，本文精选 39 篇。
- **机构（Affiliation）口径：** 下载每篇 arXiv PDF 首页提取 affiliation（best-effort；39/39 均取得首页文本，38 篇首页明确列出机构，1 篇 DcuRAGONs 仅见 `@mail.dcu.ie` 邮箱已 flagged）。会议名/Track 以 arXiv `comment` 字段为准，workshop 与主会严格区分标注。
- **证据等级：** 标题/作者/会议/链接为 arXiv 元数据原文；问题背景、创新、与先前方法对比为本文对摘要的归纳；实验数字为**论文自报**（多出自摘要），未独立复现、未做全文数值审计。摘要未列数值者如实写「摘要未列数值」。
- **语言：** 报告中文叙述，技术术语保留 English；每篇给出英文标题 + 中文标题。
- **诚实缺口（load-bearing）：**
  1. **CTR：** `click-through rate` / `CTR prediction` lane 无新 dedicated CTR 架构论文（命中均已在 wiki）。最接近者：RankGraph（在线 click +0.92%）、CRAFTS（candidate-ranking agent）、RAVEN++（广告视频审核）、PLAID-PRF（检索排序）。不杜撰 CTR 论文。
  2. **Code execution prediction：** 无新 strict-titled 论文；最接近为代码执行/验证相邻工作 — UNAGI（test-verified milestones 下的 agentic coding 度量）、OfficeRL（675 条可执行规则验证编辑结果）、Tracing the Messy Middle（coding agent runtime transaction）、Skeletons Matter（text-to-query）。均标注为相邻类别。
  3. **会议 lane 构成：** `co:` 查询按提交日期取最新 25 条/会，故多为 workshop / extended version 条目（如 ICLR/CVPR/KDD 若干条）；主会论文（ICML main track、ACL main、CVPR 标注 Accepted by CVPR 2026、SIGIR/WWW/EMNLP 主会等）逐篇标注 track。NeurIPS 2025 / CIKM 2025 / RecSys 2025 为 2025 年 proceedings 论文，本轮以 lane 命中的未收录条目入选，非 2026 年新投稿。
  4. **大厂覆盖：** org lane 噪声大（`all:` 命中多为正文提及机构名的数学/他域论文，已剔除）；本轮精选真实大厂作者论文为 Meta（RankGraph）、Apple（CapQuiz）、Tencent（RAVEN++、SafeGuide）、Baidu（OfficeRL）、Huawei（Cob/Kernel 生成推荐推理）、Microsoft（UNAGI）、eBay、NC AI 等。未入选 DeepMind/OpenAI/Anthropic/ByteDance/Alibaba/Kuaishou/NVIDIA 第一作者新论文——相关 lane 命中经筛查多为提及而非作者机构，如实标注（Refit 实验在 NVIDIA+AMD GPU 集群上进行，作者为 Cambridge/Berkeley/Meta 等，已在文中澄清）。

## At a glance（速览表）

| # | 会议/类别 | arXiv | 英文标题（缩略） |
|---|---|---|---|
| 1 | ICML 2026 (main) | 2612.03084 | MoE Framework for Robust Multi-Modal Continual Learning |
| 2 | ICML 2026 | 2611.37917 | Training with Honeypots (LLM safety) |
| 3 | AAAI 2026 | 2612.08641 | Neural Collapse-Informed Initialization (Metric Learning) |
| 4 | AAAI 2026 | 2611.39443 | PeriUn: Selective Forgetting for Unlearning |
| 5 | NeurIPS 2025 | 2609.18413 | Vocabulary-Guided Gait Recognition (α-Gait) |
| 6 | NeurIPS 2025 | 2608.30400 | Real-Time Scene-Adaptive Tone Mapping (HDR→Detection) |
| 7 | ICLR 2026 (ext.) | 2612.10504 | IVC-Prune: Implicit Coordinates in LVLMs |
| 8 | ICLR 2026 Workshop | 2610.00571 | SLIDER: Reasoning Interpretability via PID |
| 9 | KDD 2026 Workshop | 2608.11560 | Offline Evaluation Misleads (Delayed-Feedback Bandits) |
| 10 | KDD 2026 Workshop | 2611.23234 | Runtime Transaction Schema for AI Coding Agents |
| 11 | CVPR 2026 Workshop (ext.) | 2612.00656 | Visibility-Aware Contrastive Learning (VLM Hallucination) |
| 12 | CVPR 2026 | 2610.26271 | TIM: Longitudinal Radiology Report Generation |
| 13 | ACL 2026 | 2609.08267 | Evidence-Aligned Entity Verification (EAEV) |
| 14 | ACL 2026 (main) | 2609.09973 | CapQuiz: Video Caption Quality via MCQ (Apple) |
| 15 | EMNLP 2025 (Oral, Industry) | 2511.19168 | RAVEN++: Ad Video Violation Localization (Tencent) |
| 16 | EMNLP 2025 | 2511.18934 | Skeletons Matter: Text-to-Query Augmentation |
| 17 | SIGIR 2026 | 2607.18626 | PLAID-PRF: Pseudo-Relevance Feedback |
| 18 | SIGIR 2026 | 2607.06765 | When and How to Ask (Conversational Recommendation) |
| 19 | WWW 2026 | 2603.17315 | Federated Continual Recommendation (FCUCR) |
| 20 | WWW 2026 | 2603.25500 | Resilience of LLM Search Engines vs Black-Hat SEO |
| 21 | CIKM 2025 (Competition) | 2510.25428 | Alibaba Intl. E-commerce Product Search (DcuRAGONs) |
| 22 | CIKM 2025 Workshop | 2511.02358 | M-Solomon: Adaptive Query Augmentation (NC AI) |
| 23 | RecSys 2025 | 2509.02942 | RankGraph: Cross-Domain Graph Learning (Meta) |
| 24 | RecSys 2025 Workshop | 2510.01198 | Optimal Signals Assignment for eBay View Item |
| 25 | 一般·Code Agent | 2612.13448 | OfficeRL: Office-Editing Agents via Verified Synthesis (Baidu) |
| 26 | 一般·Agent 安全 | 2612.13381 | MemSurgeon: Poisoned-Memory Tracing & Repair |
| 27 | 一般·生成/Agent | 2612.16083 | ShotFix: Agentic Tree Search for Video Generation |
| 28 | 一般·Sequential | 2612.16007 | DReS: Spectral Supervision for Time-Series Forecasting |
| 29 | 一般·Sequential | 2612.15218 | ManiDF: Irregular Multivariate TS Forecasting (AAAI'27) |
| 30 | 一般·Games | 2612.13841 | Cloning Atari Worlds (Claws World Model) |
| 31 | 一般·推荐 Agent | 2611.39730 | CRAFTS: Candidate-Ranking Agent (WSDM'27 Findings) |
| 32 | 一般·推荐安全 | 2611.22274 | GuardAgent: Adversarial Promotion Detection (WSDM'27) |
| 33 | 一般·生成推荐推理 | 2611.23339 | Optimize the Cob, Then the Kernel (Huawei) |
| 34 | 一般·LLM 安全数据 | 2612.15066 | SafeGuide: Bilingual Safety Alignment Dataset (Tencent) |
| 35 | 一般·Code 执行度量 | 2612.16094 | UNAGI: Developer Performance in Agentic Coding (Microsoft) |
| 36 | 一般·广告/零售决策 | 2612.15411 | Causal Agentic Framework for Retail Interventions (SumUp) |
| 37 | 一般·推荐 | 2612.13931 | Text-Attentive GCN for Scholarly Paper Recommendation |
| 38 | 一般·生成/世界模型 | 2612.15307 | WorldScape 3.0: Agentic World Models |
| 39 | 一般·LLM Serving | 2612.15982 | Refit: Cross-Vendor Cluster Reconfiguration |

---

## 一、按会议 / venue 分组

### ICML 2026

#### 1. Mixing Expertise with Confidence: A Mixture of Experts Framework for Robust Multi-Modal Continual Learning
**以置信度混合专家：面向鲁棒多模态持续学习的 Mixture of Experts 框架**

- **Authors:** Md Abdullah Al Forhad, Yuansheng Zhu, Abhinab Acharya, Xumin Liu, Qi Yu, Weishi Shi
- **Affiliation:** University of North Texas; Rochester Institute of Technology (PDF p.1)
- **Venue:** ICML 2026 (main track), PMLR 306（arXiv comment 给出 proceedings 链接）
- **Problem background:** MoE 用于持续学习抗灾难性遗忘，但「小共享空间 + 独立专家」在任务增多时共享空间成瓶颈、遗忘回归；全独立专家则需显式 task-ID predictor（router），复杂且脆弱。
- **Method / innovations:** 取消任务间共享参数空间与 task-ID predictor；专家间动态通信，借多模态基础模型（e.g. CLIP）的 open-set 能力提供 "expert priors"，专家在 prior 引导下学习 calibrated inter-task posteriors；对 posteriors 建 multivariate Gaussians 促进专家互补分化。提出仿真真实持续学习场景的新 benchmark。
- **Comparison:** 对比共享空间 MoE 与独立专家+router 两范式；prior-conditioned 策略「consistently outperforms existing methods」，且不依赖 reference dataset / replay memory。
- **Results（自报）：** 摘要未列具体数值（多设置一致占优的定性结论）。
- **Link:** https://arxiv.org/abs/2612.03084

#### 2. Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks
**蜜罐训练：重塑 LLM 在对抗攻击下的失败方式**

- **Authors:** Samuel Simko, Punya Syon Pandey, Zhijing Jin, Bernhard Schölkopf
- **Affiliation:** ETH Zürich; University of Toronto & Vector Institute; EuroSafeAI; Max Planck Institute for Intelligent Systems; ELLIS Institute Tübingen (PDF p.1)
- **Venue:** ICML 2026（arXiv comment 标注）
- **Problem background:** 自动 red-teaming 以 attack success rate (ASR) 作真实危害代理，但 safety judge 本身不Perfect——被判「有害」的输出在实际可操作性（actionability）上差异巨大，ASR 与真实风险不对齐。
- **Method / innovations:** 借网络安全 honeypot 思想：构造「易被 judge 标记有害、但真实操作价值低」的响应作为 hard negatives 放入安全训练管线，使模型防御失效时优先产出低可操作性输出而非高可操作性危害。
- **Comparison:** 传统 refusal 型防御（目标是零 ASR）；本文不追求绝对拒绝，而是重塑 failure mode，作 ASR 评估的互补维度。
- **Results（自报）：** 摘要称同时降低 harmful failures 的真实影响与频率；未列数值。Code: github.com/samuelsimko/training_with_honeypots
- **Link:** https://arxiv.org/abs/2611.37917

### AAAI 2026

#### 3. Neural Collapse-Informed Initialization with Perturbation Injection in Classification-based Metric Learning
**Neural Collapse 引导初始化 + 扰动注入的分类式度量学习**

- **Authors:** Jinhee Park, Hee Bin Yoo, Minjun Kim, Byoung-Tak Zhang, Junseok Kwon
- **Affiliation:** Chung-Ang University; Seoul National University; Korea Electronics Technology Institute (PDF p.1)
- **Venue:** AAAI 2026 (Accepted, arXiv comment)
- **Problem background:** 深层分类器出现 Neural Collapse（NC）：末层权重/特征对齐为 equiangular tight frame (ETF)。但常规 fine-tuning 随机初始化新 classifier head，丢弃预训练模型已涌现的 NC 结构。
- **Method / innovations:** (1) 用预训练模型每类的 NC 方向初始化 classifier head 以保留结构；(2) fine-tuning 时注入小幅 isotropic Gaussian noise 提升泛化。给出理论界证明该法相对标准 fine-tuning 显式降低 cumulative weight drift。
- **Comparison:** 标准随机初始化 fine-tuning；以 weight drift ↓ 与 NC1 度量 ↓（类内更紧凑）作机制证据。
- **Results（自报）：** Recall@K 提升（摘要未给点数）；在 class-imbalanced benchmark 上验证有效。
- **Link:** https://arxiv.org/abs/2612.08641

#### 4. PeriUn: Enhancing Unlearning by Selectively Forgetting Peripheral Samples
**PeriUn：只遗忘外围样本的选择性机器遗忘**

- **Authors:** Hee Bin Yoo, Dong-Sig Han, Jaein Kim, Byoung-Tak Zhang
- **Affiliation:** Seoul National University; Imperial College London (PDF p.1)
- **Venue:** AAAI 2026 (Accepted, arXiv comment)
- **Problem background:** 机器遗忘以「重训练（排除待删数据）」为 gold standard，但重训练行为未被充分理解；既有方法整单删除请求，与重训练的实际扰动范围不匹配。
- **Method / innovations:** 对比原模型 vs 重训练模型后发现预测变化主要发生在决策边界附近的 peripheral samples；PeriUn 只对这类样本做遗忘（selective），与其 Random-Label 方法组合，以最小扰动模仿重训练行为。
- **Comparison:** 先前整请求删除法；PeriUn 在保持 feature space 上更接近重训练模型。
- **Results（自报）：** TinyImageNet + VGG16：Tug-of-War 分数较最强基线 **+22 点**；MIA gap 超 SOTA **+8.7 点**。
- **Link:** https://arxiv.org/abs/2611.39443

### NeurIPS 2025

#### 5. Vocabulary-Guided Gait Recognition
**词汇引导的步态识别（Gait-World / α-Gait）**

- **Authors:** Panjian Huang, Saihui Hou, Chunshui Cao, Xu Liu, Yongzhen Huang
- **Affiliation:** School of Artificial Intelligence, Beijing Normal University; WATRIX.AI (PDF p.1)
- **Venue:** NeurIPS 2025 (Accepted, arXiv comment)
- **Problem background:** 外观式步态网络（形+运动）与模型式步态网络（骨骼点结构）对「什么是步态」的定义含糊，且仅在有限步态库上学习难以得到通用特征；VLM 对步态模态的认知能力亦有限。
- **Method / innovations:** 提出 Vocabulary-Guided 范式 Gait-World：以 gait cycle 动作词为 Vocabulary Base 桥接词汇空间与步态空间；模型 α-Gait 含 Vocabulary Relation Mapper 与 Gait Fine-grained Detector，把词汇关系映射进 gait space 引导步态网络学习。
- **Comparison:** 纯步态模态学习的既有 gait networks；摘要称在 5 个库上验证了词汇信息的潜在价值（未列点数）。
- **Results（自报）：** 实验覆盖 CASIA-B、CCPG、SUSTech1K、Gait3D、GREW；摘要未列数值增益。
- **Link:** https://arxiv.org/abs/2609.18413

#### 6. Real-Time Scene-Adaptive Tone Mapping for High-Dynamic Range Object Detection
**面向 HDR 目标检测的实时场景自适应色调映射**

- **Authors:** Gongzhe Li, Linwei Qiu, Peibei Cao, Fengying Xie, Xiangyang Ji, Qilin Sun
- **Affiliation:** The Chinese University of Hong Kong, Shenzhen; Tianmushan Laboratory / Beihang University; Nanjing University of Information Science and Technology; Tsinghua University; Point Spread Technology (PDF p.1)
- **Venue:** NeurIPS 2025 (Accepted, arXiv comment)
- **Problem background:** 嵌入式检测网络多为 LDR sRGB 训练，面对高位深 HDR 输入因极端动态范围显著退化（自动驾驶场景尤甚），传统 ISP 管线与下游任务脱节。
- **Method / innovations:** 神经光度校准（neural photometric calibration）正则动态范围 + scaling-invariant 局部色调映射保细节，端到端对齐下游检测；支持 performance transfer finetuning，以小成本从 LDR sRGB 适配 HDR RAW。
- **Comparison:** 传统 tone mapping 算法与 advanced AI-ISP 方法。
- **Results（自报）：** 在挑战性汽车 HDR 场景占优；在 NVIDIA Jetson 平台实现 4K 高位深 HDR 实时处理（摘要未列检测精度点数）。
- **Link:** https://arxiv.org/abs/2608.30400

### ICLR 2026

#### 7. Revealing Object Localization Mechanisms via Implicit Coordinates and Scale in LVLMs
**揭示 LVLM 目标定位机制：隐式坐标与尺度（IVC-Prune）**

- **Authors:** Zhichao Sun, Yidong Ma, Gang Liu, Feilong Chen, Fenglong Xie, Yibo Chen, Xu Tang, Yao Hu, Yongchao Xu
- **Affiliation:** School of Computer Science, Wuhan University; Xiaohongshu Inc. (PDF p.1 脚注)
- **Venue:** ICLR 2026 会议论文 arXiv:2602.03060 的扩展版（本文 PDF 为 TPAMI 投稿格式，comment 标注 extended version）
- **Problem background:** LVLM 做目标定位时，位置与尺度如何被编码未知：视觉 token 冗余与高分辨率成本迫使 token pruning，而既有 pruning 多按语义相关性删 token，可能误删定位所需的空间信息。
- **Method / innovations:** 发现双机制解耦——(1) 位置由 RoPE 诱导的稀疏 Implicit Visual Coordinates (IVC) token 子集编码：删背景 token 严重伤 grounding，仅恢复 10% IVC token 即基本恢复精度；(2) 尺度由 vision encoder 的 absolute position embeddings (abs-PE) 编码：padding 使预测框系统收缩，去 padding token 后仍残留，remap abs-PE 回原网格可恢复。据此提出 training-free、prompt-aware 的 IVC-Prune（同时保留语义前景 token 与 IVC token），及视频版 IVC-Prune+（帧间自适应预算）。
- **Comparison:** vanilla 全 token LVLM 与既有 pruning；机制上以 break-and-repair 因果干预验证。
- **Results（自报）：** 5 个 LVLM × 20 个 benchmark：删 **50%** visual tokens 仍保留 **>99%** vanilla 性能；IVC-Prune+ 以 **10%** token 达 vanilla 精度。Code: github.com/sunzc-sunny/IVC-Prune-Plus
- **Link:** https://arxiv.org/abs/2612.10504

#### 8. Interpreting Reasoning of Large Language Models via Partial Information Decomposition
**用部分信息分解解读大推理模型的推理质量（SLIDER / Step-RRI）**

- **Authors:** Barproda Halder, Qiuyi Zhang, Sanghamitra Dutta
- **Affiliation:** University of Maryland, College Park; Elorian AI (PDF p.1)
- **Venue:** ICLR 2026 Workshop on Logical Reasoning of Large Language Models（workshop，非主会）
- **Problem background:** 大推理模型（LRM）推理长、重复、易出错；embedding similarity 等启发式难以区分「复述」与「推进」。
- **Method / innovations:** SLIDER 框架用 Partial Information Decomposition 把相邻推理步间关于最终答案的信息拆为 unique / redundant / synergistic 三类非负成分；提出 Step-wise Repetitive Reasoning Index (Step-RRI) 度量当前步信息是否以冗余为主，并以 Trajectory-RRI 聚合整条轨迹；用 Trajectory-RRI 做数据选择微调以提升推理效率。
- **Comparison:** embedding-similarity 与 information-gain 基线；Step-RRI 在 PRMBench redundancy 类上步级识别精度高 **10+ 点**。
- **Results（自报）：** Trajectory-RRI 与 QwQ-32B、DeepSeek-R1-Distill-Qwen-32B、GPT-4.1 的实际推理长度强相关；以其选数据微调可在基本保持任务性能下改善效率（摘要未列精度点数）。
- **Link:** https://arxiv.org/abs/2610.00571

### KDD 2026

#### 9. When Offline Evaluation Misleads: A Diagnostic Protocol for Reward and Policy Selection in Delayed-Feedback Contextual Bandits
**离线评估何时误导：延迟反馈上下文 Bandit 的奖励与策略诊断协议**

- **Authors:** Sang Su Lee, Vineeth Loganathan, Shishir Dash, Vijay Raghavan
- **Affiliation:** Thumbtack, Inc., San Francisco (PDF p.1)
- **Venue:** KDD 2026 Workshop on End-to-End Customer Journey Optimization (CJOO)（workshop）
- **Problem background:** 营销个性化（CMAB）的真实目标——下游转化——数周后才观测，团队被迫用 fast proxy reward 训练并以常规 offline checks 判优；在延迟反馈下这些检查可系统性误判。
- **Method / innovations:** 有序诊断协议，先在 alignment（优化 proxy 是否推动 north-star）与 learnability（bandit 能否识别 reward-optimal policy）两轴筛查 reward-and-policy 候选，再采信任何 lift。
- **Comparison:** 常规 batch off-policy estimate / arm-discrimination test / CI 三件套。两条规律：(N1) 单一离线数可误排 reward——密 reward 在线学习后拉开差距；(N2) 若事前分不出最佳单条消息，per-user policy 的收益多为「不敢押错」的 robustness 而非真personalization，premium 易被高估。
- **Results（自报）：** 在有真值的 public OPE benchmark 与可控 synthetic generator 上验证;部署例为 Thumbtack 大市场 push 系统（5 arms、1 split，证据为 directional 非 powered，摘要已自陈）。贡献为方法论而非算法。
- **Link:** https://arxiv.org/abs/2608.11560

#### 10. Tracing the Messy Middle: A Runtime Transaction Schema for AI Coding Agents
**追踪「中间的乱局」：AI Coding Agent 的运行时事务 Schema**

- **Authors:** Yuelin Hou, Haorui Li, Lu Chen, Zhen Chen
- **Affiliation:** QingCheng.AI, Shanghai; Duke University; Fudan University; University of Science and Technology of China (PDF p.1)
- **Venue:** KDD 2026 Workshop on Agentic Software Engineering (SE 3.0)（workshop）
- **Problem background:** 既有 artifact 数据集只记录最终 patch/commit/benchmark 结果，遗漏失败重试、fallback、routing 决策、废弃会话这些决定成本与可靠性的「中间过程」。
- **Method / innovations:** 把 runtime 行为捕获为结构化 transaction records 的可观测框架，支撑基于行为证据的 engineering coaching、定位任务崩坏环节的工作流优化、以及以 total task cost（而非 per-request 价格）迭代 routing policy；local-first 原型 Agent Token Manager (Atm) 对账 gateway 记录与 transcript 证据且不外泄 prompt 内容。
- **Comparison:** 只看最终 artifact 的评测范式；提出三大待解难题：无共享 request ID 下的 trace reconciliation、异步系统 outcome linking、intervention causality。
- **Results（自报）：** 初步可行性演示（1 figure / 1 table），摘要未列效率数值。
- **Link:** https://arxiv.org/abs/2611.23234

### CVPR 2026

#### 11. Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models
**只看见存在的：面向 VLM 概念级幻觉的可见性感知对比学习**

- **Authors:** Hikaru Shijo, Yutaka Yoshihama, Yasunori Ishii, Takayoshi Yamashita
- **Affiliation:** Panasonic Automotive Systems Co., Ltd.; Panasonic Holdings Corporation; Chubu University (PDF p.1)
- **Venue:** Third Workshop on Visual Concepts (VisCon), CVPR 2026 的扩展版（workshop）
- **Problem background:** CLIP 等 VLM 常对图中不存在的属性给高置信幻觉；常规 contrastive learning 只优化正负对相对相似度，不显式惩罚与缺失概念的对齐。
- **Method / innovations:** 用 LVLM 预测 concept visibility scores，构造带 soft concept visibility 的对比目标：embedding 向视觉支持的概念靠近、向 likely invisible 概念远离。
- **Comparison:** 常规无可见性权重的 contrastive fine-tuning。
- **Results（自报）：** CUB 与 Oxford-IIIT Pet 上同时减少幻觉属性并提升分类性能（摘要未列数值）。
- **Link:** https://arxiv.org/abs/2612.00656

#### 12. TIM: Temporal Decoupling with Iterative Mutual-Refinement Model for Longitudinal Radiology Report Generation
**TIM：时间解耦 + 迭代互精炼的纵向放射报告生成**

- **Authors:** Yiheng Dong, Yi Lin, Shilong Huang, Xiyan Yang, Xin Yang
- **Affiliation:** Huazhong University of Science and Technology; Hong Kong University of Science and Technology (PDF p.1)
- **Venue:** CVPR 2026 (Accepted, arXiv comment)
- **Problem background:** 单时间点 RRG 无法刻画疾病演变；既有纵向 RRG 把不同时间点图像塞进同一表示空间导致语义模糊、时序推理不一致。
- **Method / innovations:** 两阶段 — Stage I temporal decoupling 表征学习（分离时间演变模式与疾病特异特征，分别为先前与当前检查生成报告）；Stage II mutual report refinement，用 error-sensitive feedback 识别先前报告的诊断不一致并迭代修正先前与当前报告。
- **Comparison:** single-image 与既有 longitudinal baselines。
- **Results（自报）：** Longitudinal-MIMIC 上 language 与 clinical metrics 均达新 SOTA（摘要未列数值）。Code: github.com/yihengd/TIM
- **Link:** https://arxiv.org/abs/2610.26271

### ACL 2026

#### 13. Evidence-Aligned Entity Verification for Hallucination Detection in Retrieval-Augmented Generation
**证据对齐的实体验证：RAG 幻觉检测（EAEV）**

- **Authors:** Runsong Jia, Zhen Fang, Mengjia Wu, Jie Lu, Yi Zhang
- **Affiliation:** University of Technology Sydney (PDF p.1)
- **Venue:** ACL 2026（arXiv comment 标注会议）
- **Problem background:** 既有幻觉检测依赖 uncertainty / self-consistency 等内部信号与预训练知识，知识过期且覆盖有限；RAG-based hallucination detection (RHD) 以推理时证据补齐短板，但实体级对齐仍缺方法。
- **Method / innovations:** EAEV 在实体粒度做 entity-evidence alignment（三维度互补评估）+ counterfactual stability analysis，保证证据扰动下对齐稳健。
- **Comparison:** 内部信号检测法与既有 RAG 检测法。
- **Results（自报）：** 多个 RAG benchmark 一致改进且泛化强（摘要未列数值）。
- **Link:** https://arxiv.org/abs/2609.08267

#### 14. Putting Captions to the Test: Evaluating Video Caption Quality through Multiple-Choice Question Answering
**以选择题考查 Caption：CapQuiz 视频理解质量评测（Apple）**

- **Authors:** Zizhen Wang, Bo Feng, Zhengfeng Lai, Shiyu Li, Yang Lu, Meng Cao, Ping Huang, Xiaoming Simon Wang
- **Affiliation:** Apple (PDF p.1, 全部作者 @apple.com)
- **Venue:** ACL 2026 main conference (Accepted, arXiv comment)
- **Problem background:** 传统 caption 指标与单一 reference 文本匹配，受「一对多」描述本质所累——好 caption 因词面差异/视角偏移被罚，且一维评分缺乏细粒度诊断。
- **Method / innovations:** 以 information fidelity 重定义质量（覆盖显著视觉信息 + 严格事实性）；reference-free benchmark CapQuiz：用人工核验的细粒度 MCQ 能否被 caption 回答来测质量，含 Descriptive/Inferential 两大类 10 种题型、24 个视频域，配 composite CapF1。
- **Comparison:** reference-matching 类既有指标。
- **Results（自报）：** 与人工判断的相关性显著优于既有指标，并给出可解释的模型性能洞察（摘要未列相关系数）。
- **Link:** https://arxiv.org/abs/2609.09973

### EMNLP 2025

#### 15. RAVEN++: Pinpointing Fine-Grained Violations in Advertisement Videos with Active Reinforcement Reasoning
**RAVEN++：广告视频细粒度违规定位与主动 RL 推理（Tencent）**

- **Authors:** Deyi Ji, Yuekui Yang, Liqun Liu, Peng Shu, Haiyang Wu, Shaogang Tang, Xudong Chen, Shaoping Ma, Tianrun Chen, Lanyun Zhu
- **Affiliation:** Tencent; Tsinghua University (CS); Zhejiang University; Nanyang Technological University (PDF p.1)
- **Venue:** EMNLP 2025 (Oral, Industry Track；arXiv comment)
- **Problem background:** 视频广告审核需细粒度违规定位与可解释，初代 RAVEN 只做到 coarse-grained detection，细粒度理解、explainability 与泛化不足。
- **Method / innovations:** 三创新 — (1) Active RL 按样本难度动态适配训练；(2) hierarchical reward + reasoning distillation 实现细粒度违规理解；(3) progressive multi-stage training（knowledge injection → curriculum passive RL → active RL）。
- **Comparison:** general-purpose LLMs 与专用模型 RAVEN。
- **Results（自报）：** public 与 proprietary 数据集 offline + online A/B 均占优（细粒度理解/推理/泛化；摘要未列数值）。⚠️ 与本 digest 的广告类直接相关，是本轮最接近「广告审核」而非 CTR 预测的工作。
- **Link:** https://arxiv.org/abs/2511.19168

#### 16. Skeletons Matter: Dynamic Data Augmentation for Text-to-Query
**骨架至关重要：Text-to-Query 的动态数据增强**

- **Authors:** Yuchen Ji, Bo Xu, Jie Shi, Jiaqing Liang, Deqing Yang, Yu Mao, Hai Chen, Yanghua Xiao
- **Affiliation:** Fudan University; Donghua University; Ant Group; Shanghai Key Laboratory of Data Science (PDF p.1)
- **Venue:** EMNLP 2025 (Accepted, arXiv comment)
- **Problem background:** Text-to-SQL 等语义解析任务历来按单一 query language 分治，方法跨语言泛化差且缺乏统一任务定义。
- **Method / innovations:** 形式化统一 Text-to-Query 范式，提出 query skeletons 为共享优化目标；框架先诊断模型在各 skeleton 上的特异弱点，再合成针对性训练数据做动态 augmentation。
- **Comparison:** 按单语言设计的方法/数据增强。
- **Results（自报）：** 4 个 Text-to-Query benchmark 上以少量合成数据达 SOTA（摘要未列数值）。Code: github.com/jjjycaptain/Skeletron
- **Link:** https://arxiv.org/abs/2511.18934

### SIGIR 2026

#### 17. PLAID-PRF: Pseudo-Relevance Feedback with Centroid-like Tokens in PLAID
**PLAID-PRF：用 Centroid-like Token 做伪相关反馈**

- **Authors:** Xiao Wang, Sean MacAvaney, Craig Macdonald
- **Affiliation:** University of International Business and Economics; University of Glasgow (PDF p.1)
- **Venue:** SIGIR 2026 (arXiv comment)
- **Problem background:** ColBERT/PLAID 多向量检索强在 token 级细粒度交互，但对多向量模型做 PRF 需贵价的 query-time document-token clustering，扩展向量成本高。
- **Method / innovations:** 直接用 PLAID 内部 centroid vectors 冒充传统 PRF 的「词项」做反馈：选小而多样、高效用的 expansion vectors 追加到原 query，重跑 PLAID 同时精炼 candidate generation 与 final scoring。
- **Comparison:** 无 PRF 的 PLAID 与既有（高开销）multi-vector PRF 方法。
- **Results（自报）：** MS MARCO（in-domain）+ 4 个 BEIR OOD：较 PLAID 提升至多 **nDCG@10 +4.3% / MRR@10 +7.3%**，计算开销显著更低。
- **Link:** https://arxiv.org/abs/2607.18626

#### 18. When and How to Ask: Dynamic Preference Elicitation Strategies for Conversational Recommendation
**何时问、如何问：对话推荐的动态偏好诱导策略**

- **Authors:** Feng Xia, Shuo Zhang, Xi Wang
- **Affiliation:** University of Sheffield; Bloomberg, London (PDF p.1)
- **Venue:** SIGIR 2026 (Accepted, arXiv comment)
- **Problem background:** CRS 靠 preference elicitation 收集偏好线索，但「何时用哪种策略」少有研究；既有工作多静态只问显式属性，item-based 诱导及其阶段差异被忽视。
- **Method / innovations:** stage-aware 系统分析 + 带细粒度 elicitation-necessity/strategy 标注的数据集 InPE + MoE 架构 COPE 建模策略选择（何时问、问属性还是问 item）。
- **Comparison:** 静态 elicitation 策略。
- **Results（自报）：** 实证结论——attribute-based 提问在早期有效、item-based 在偏好精细化后更优，存在一致的 stage-wise 规律；offline 评测支持 context-aware 策略（摘要未列推荐精度数值）。Dataset: github.com/juanfacabian/InPE
- **Link:** https://arxiv.org/abs/2607.06765

### WWW 2026

#### 19. Learning Evolving Preferences: A Federated Continual Framework for User-Centric Recommendation
**学习演化偏好：用户中心的联邦持续推荐框架（FCUCR）**

- **Authors:** Chunxu Zhang, Zhiheng Xue, Guodong Long, Weipeng Zhang, Bo Yang
- **Affiliation:** Jilin University; Hong Kong Polytechnic University (PolyU Academy for AI); University of Technology Sydney (PDF p.1)
- **Venue:** WWW 2026 (Accepted, arXiv comment)
- **Problem background:** 联邦推荐兼顾隐私与个性化，但既有方法忽视用户行为的时间动态，导致 temporal forgetting 与协同个性化弱化。
- **Method / innovations:** time-aware self-distillation 在本地更新时隐式保留历史偏好；inter-user prototype transfer 借相似用户知识丰富各 client 表示，同时保留个体决策逻辑。
- **Comparison:** 忽视时间维度与异构协同的既有联邦持续推荐方法。
- **Results（自报）：** 4 个 public benchmark 占优且兼容性强（摘要未列数值）。Code available（摘要）。
- **Link:** https://arxiv.org/abs/2603.17315

#### 20. Unveiling the Resilience of LLM-Enhanced Search Engines against Black-Hat SEO Manipulation
**LLM 搜索引擎抗黑帽 SEO 操纵的韧性**

- **Authors:** Pei Chen, Geng Hong, Xinyi Wu, Mengying Wu, Zixuan Zhu, Mingxuan Liu, Baojun Liu, Mi Zhang, Min Yang
- **Affiliation:** Fudan University; Zhongguancun Laboratory; Tsinghua University (PDF p.1)
- **Venue:** WWW 2026 (ACM Web Conference 2026, Accepted；arXiv comment)
- **Problem background:** LLMSE（ChatGPT/Gemini 等检索+总结式搜索）大幅提升效率，但对成熟黑帽 SEO 攻击的安全含义未被系统研究。
- **Method / innovations:** 构建 SEO-Bench（1,000 个真实黑帽 SEO 网站）评测 10 款代表性 LLMSE（开/闭源）；进而提出 7 种 LLMSEO 攻击策略验证新攻击面。
- **Comparison:** 传统搜索引擎的 SEO 防御（retrieval 阶段过滤）。
- **Results（自报）：** LLMSE 拦截 **>99.78%** 传统 SEO 攻击，retrieval phase 为主过滤器；但 rewritten-query stuffing 与 segmented texts 使操纵率较基线**翻倍**，现成 LLMSE 对 LLMSEO 脆弱。已向各大厂商负责任披露。
- **Link:** https://arxiv.org/abs/2603.25500

### CIKM 2025

#### 21. Alibaba International E-commerce Product Search Competition DcuRAGONs Team Technical Report
**Alibaba 国际电商商品搜索竞赛 DcuRAGONs 队技术报告**

- **Authors:** Thang-Long Nguyen-Ho, Minh-Khoi Pham, Hoang-Bao Le
- **Affiliation:** PDF p.1 未展开机构脚注；三位作者邮箱均为 `@mail.dcu.ie`（据此推断 Dublin City University，best-effort）
- **Venue:** Alibaba International E-commerce Product Search Competition @ CIKM 2025（竞赛技术报告，非主会论文；赛事主办方为 Alibaba International，作者为参赛队）
- **Problem background:** 多语言电商搜索需判 query 与商品/类目相关性（任务一 Multilingual Query-Category Relevance、任务二 Query-Item Relevance），数据含拼写/缩写噪声、混语 token 与层级类目结构。
- **Method / innovations:** data-centric 路线：系统比较小到大 multilingual LLM 选架构；translation augmentation (TA) 促跨语言对齐；两阶段训练中 task-adaptive pre-training (TAPT)（相关大规模数据上继续预训练再任务微调，优于直接微调）；category-aware query-grouped cross-validation split (CA split) 防止同 query 跨 fold 泄漏并平衡层级类目分布。
- **Comparison:** 竞赛其他方案（leaderboard 比较）。
- **Results（自报）：** 取得竞赛最高分（摘要与正文称 final leaderboard 第一，链接 alibaba-international-cikm2025.github.io）；摘要未列分数值。Code: github.com/nhtlongcs/e-commerce-product-search
- **Link:** https://arxiv.org/abs/2510.25428

#### 22. Let Multimodal Embedders Learn When to Augment Query via Adaptive Query Augmentation
**让多模态 Embedder 学会何时增强 Query：M-Solomon**

- **Authors:** Wongyu Kim, Hochang Lee, Sanghak Lee, Yoonsung Kim, Jaehyun Park
- **Affiliation:** NC AI, Seongnam, Rep. of Korea (PDF p.1，NCSoft AI 机构)
- **Venue:** CIKM 2025 Workshop MMGenSR (Multimodal Generative Search & Recommendation)（workshop）
- **Problem background:** LLM-based embedder 多任务联合学「embedding + 生成式 query augmentation」，推理时无条件先增强后嵌入：延迟高、且对部分 query 增强反而伤性能；多模态场景未被探索。
- **Method / innovations:** 数据集级先分「需要增强/不需要」两组，用强 MLLM 为前者合成恰当 augmentation；训练 embedder 以 `/augment` 前缀生成合成文本、以 `/embed` 简单串直接嵌入，自适应决定是否增强，统一为 universal multimodal embedder M-Solomon。
- **Comparison:** 不增强基线与 always-augment 基线。
- **Results（自报）：** 大幅超过不增强基线，并胜过 always-augment 基线且 embedding 延迟显著更低（摘要未列数值）。
- **Link:** https://arxiv.org/abs/2511.02358

### RecSys 2025

#### 23. RankGraph: Unified Heterogeneous Graph Learning for Cross-Domain Recommendation
**RankGraph：跨域推荐的统一异构图学习（Meta）**

- **Authors:** Renzhi Wu, Junjie Yang, Li Chen, Hong Li, Li Yu, Hong Yan
- **Affiliation:** Meta MRS; Facebook Monetization, Menlo Park (PDF p.1) — **Meta AI / Meta**
- **Venue:** RecSys 2025 (arXiv comment 标注会议)
- **Problem background:** 跨域推荐需整合多产品域间细粒度 user/item 关系（users、posts、ads 等异构实体），图学习需可扩展且能直接喂入推荐基础模型 (FM)。
- **Method / innovations:** GPU 加速 GNN + contrastive learning 构建跨产品异构图，动态抽取 item-item / user-user 子图支持 similarity retrieval 与 real-time clustering；图预训练表示以 contextual tokens 形式注入 FM sequence models，补结构性关系知识。
- **Comparison:** 无图上下文的 FM 序列模型 / 域内训练。
- **Results（自报）：** online A/B：click **+0.92%**、conversion **+2.82%**。本轮唯一有在线业务数字的推荐基础模型工作，与 CTR 相邻（click 指标，非 CTR 架构论文）。
- **Link:** https://arxiv.org/abs/2509.02942

#### 24. Optimal Signals Assignment for eBay View Item page
**eBay 商品详情页信号最优分配**

- **Authors:** Matan Mandelbrod, Biwei Jiang, Gilad Wagner, Tal Franji, Guy Feigenblat
- **Affiliation:** eBay BX-AI Research Israel; eBay Buyer Success Israel (PDF p.1)
- **Venue:** RecSys 2025 CONSEQUENCES Workshop（workshop）
- **Problem background:** eBay View-Item 页是流量最大的页面（日均数亿次曝光），可选展示的 textual/visual「signals」（urgency、conversational 等短片段）需在固定 placements 上从候选集中选优以促进购买与互动；信号选择本质是 uplift/causal 问题（关键词含 Uplift Modeling, Causal Inference）。
- **Method / innovations:** 两种统计建模路线为 VI 页每个 placement 最优填充 signals。
- **Comparison:** 既有固定/启发式 signal 展示。
- **Results（自报）：** 两法均经 A/B 测试且 business metrics 显著提升（摘要未列数值）。
- **Link:** https://arxiv.org/abs/2510.01198

---

## 二、一般近期论文（General Recent arXiv）

### Agent 系统 / LLM

#### 25. OfficeRL: Training Office-Editing Agents via Verified Task Synthesis
**OfficeRL：经可验证任务合成训练办公编辑 Agent（Baidu）**

- **Authors:** Mingxuan Li, Jingbo Zhou, Le Zhang, Dejing Dou, Hua Wu
- **Affiliation:** Fudan University; Large Model Frontier Research Department, Baidu Inc.; BEDI Cloud (PDF p.1) — **Baidu**
- **Venue:** 一般近期 arXiv（2026-12-08 提交；无会议标注）
- **Problem background:** LLM agent 做 Word/Excel/PowerPoint 的精确用户指定编辑尚无系统 RL 训练范式；核心难关是把各类 Office 操作的预期效果翻译为可在保存文件上可靠验证的条件。
- **Method / innovations:** 首个跨三应用的 open RL 环境：675 条针对 OOXML 的可执行规则编码编辑预期；合成管线组合规则生成 multi-goal 任务（文档源自 Common Crawl 检索或 LLM 生成）；deterministic scorer 执行相关规则 + 全文件完整性检查。用 DPPO-TV（group-relative RL）训练 Qwen3.5-9B 得 OfficeRL-9B。
- **Comparison:** 仅做应用专用任务（生成 slides / spreadsheet 计算）的既有 agent 训练；以 verifiable reward 跨应用统一。
- **Results（自报）：** 四个外部专业 benchmark（SpreadsheetBench Verified、PPT-Eval、WordEval、OmegaUse-OfficeVal）均胜 base，且每项 primary metric 胜更大的 Qwen3.5-35B-A3B；相对 Qwen3.5-9B，PPT-Eval 成功率 **+20.0pp**、SpreadsheetBench Verified 通过率 **+18.8pp**。全资产开源: github.com/baidu-frontier-research/OfficeRL
- **Link:** https://arxiv.org/abs/2612.13448

#### 26. One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents
**一颗坏苹果坏一筐：LLM Agent 被投毒长期记忆的追踪与修复（MemSurgeon）**

- **Authors:** Hao Sui, Xiaojun Jia, Jiale Zhang, Bing Chen, Yang Liu
- **Affiliation:** Nanjing University of Aeronautics and Astronautics; Nanyang Technological University; Yangzhou University (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-08 提交）
- **Problem background:** 长期记忆是 LLM agent 跨会话知识载体，攻击者可经普通邮件/网页输入投毒并持续操纵后续行为；拦截型防御查到也删不掉存量毒，修复型逐条判毒既漏检伪装/冗余毒又误删良性记忆。
- **Method / innovations:** 观察：毒常跨一组条目（copy/fragment/derived 共同维持攻击）。MemSurgeon 从单次警报出发扩展追踪关联条目只锁定「供给攻击所需的」条目，选 benign loss 最小的修复并用 held-out queries 统计界定残余 ASR。
- **Comparison:** interception-based 与逐条 repair-based 既有方法。
- **Results（自报）：** 3 testbeds × 5 attacks：ASR 降至 **0%** 且 benign 条目删除 **≤0.3%**；对比既有修复或残留至多 31.6% ASR 或误删至多 75% benign 条目。
- **Link:** https://arxiv.org/abs/2612.13381

#### 27. ShotFix: Agentic Tree Search for Multi-Shot Video Generation
**ShotFix：多镜头视频生成的 Agent 树搜索纠错**

- **Authors:** Hyomin Kim, Seohwan Yun, Ye Rin Kim, Donghwan Chi, Yongjin Kim, Doyup Lee, Sungwoong Kim
- **Affiliation:** Department of Artificial Intelligence, Korea University; Runway (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-10 提交）
- **Problem background:** 视频生成 agent 把剧本拆镜头逐个生成，单次通过常漏对象、动作不完整、角色漂移；且同一失败可能源于 prompt / reference image / keyframe 任一输入，clip 本身不揭示归因。既有纠错或盲目重采样或只保留单候选迭代。
- **Method / innovations:** training-free 四 VLM agent 树搜索：Evaluator 报失败、Proposer 针对不同可疑输入扩展多候选纠正、Selector 基于全局树记录决定跑哪些纠正、Connector 把新对象/场景/持续状态变更带到后续镜头。
- **Comparison:** 无修订重采样与单候选迭代的既有 video generation agents。
- **Results（自报）：** 30 个 multi-shot scripts 上 script following、cross-shot consistency、motion quality 均胜既有 agents（摘要未列数值）。
- **Link:** https://arxiv.org/abs/2612.16083

### Sequential Modeling / Time Series

#### 28. DReS: Balancing Dominant and Residual Spectral Supervision for Time-Series Forecasting
**DReS：平衡主导与残差频谱监督的时序预测损失函数**

- **Authors:** Meng Zhaotong（PDF 作 Zhaotong Meng）, Wang Enshuang, Peng Furong, Lu Xuan
- **Affiliation:** Institute of Big Data Science and Industry, Shanxi University; School of Physics and Electronic Engineering, Shanxi University (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-10 提交）
- **Problem background:** 真实序列频谱少数高能频率主导趋势/周期，残余频率含弱局部变化与细粒度预测线索；主流模型用 MSE 等 pointwise loss 无频率区分意识，出现 dominant-gradient bias 致残差分量欠拟合。
- **Method / innovations:** frequency-aware loss：以目标谱幅构造 dominant-frequency mask 无损拆分预测/目标为 dominant 与 residual，dominant 用 L1 限梯度尺度、residual 用 MSE 保细节敏感度，再加轻量 spectral-consistency regularizer 稳全局频率对齐。
- **Comparison:** 纯 MSE/MAE pointwise 损失训练的同一批 forecasting 模型（120 配置对照）。
- **Results（自报）：** 120 配置中 MSE 在 **103** 个降低、MAE 在 **109** 个降低，平均 MSE **−4.94%**、MAE **−4.48%**，且低能量残差优化增强。
- **Link:** https://arxiv.org/abs/2612.16007

#### 29. ManiDF: A Manifold Distortion Field for Irregular Multivariate Time Series Forecasting
**ManiDF：面向不规则多变量时序的流形畸变场（AAAI 2027）**

- **Authors:** Weijie Zhu, Bin Xu, Zezhi Shao, Chengqing Yu, Yongjun Xu, Fei Wang
- **Affiliation:** State Key Laboratory of AI Safety, Institute of Computing Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences (PDF p.1)
- **Venue:** 一般近期 arXiv，Accepted to AAAI 2027（arXiv comment，下届会议，非本轮 AAAI 2026 组）
- **Problem background:** IMTS 大面积缺失使时间均匀性被破坏、流形几何畸变（作者正式定义 Series-Level Manifold Distortion）；既有 Temporal Representation Construction 靠 interpolation/alignment 硬塞统一网格，理论上大采样间隔下有限步 TRC 不能保持语义一致。
- **Method / innovations:** 范式从 implicit masking 转 explicit distortion-aware restoration：Step-level Distortion（全局切片完整性）+ Variable-level Distortion（通道可靠性）双粒度估计；前者注入 temporal embeddings 引导 manifold restoration，后者加权变量聚合抑制不可靠观测。
- **Comparison:** interpolation / alignment 型 TRC 基线。
- **Results（自报）：** 真实 benchmark 显著胜 SOTA baselines（摘要未列数值）。Code: github.com/ICT-Weijie/ManiDF
- **Link:** https://arxiv.org/abs/2612.15218

### Games / World Models

#### 30. Cloning Atari Worlds: Learning Games in the Weights
**克隆 Atari 世界：在权重里学游戏（Claws）**

- **Authors:** Zaishuo Xia, Shawheen Naderi, Weyl Lu, Yubei Chen
- **Affiliation:** University of California, Davis (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-08 提交；project page sailab.ai/claws）
- **Problem background:** 世界模型能否把 Atari 游戏逼真克隆进权重以替代原始模拟器？若可，交互数据即变为可复用环境供持续游玩与策略学习；但单步预测误差会滚雪球使长 rollout 崩坏。
- **Method / innovations:** Claws 直接从交互数据学神经游戏模拟器；关键是每步把预测状态 commit 到离散值——正确恢复的状态不带残余近似误差进入后续转移，使单步训练的模型能做数千步 exact rollout。
- **Comparison:** 连续状态预测的世界模型；评测用训练期未见的 agents。
- **Results（自报）：** 26 款 Atari 游戏、17,290 个完整 episodes（最长 20,000 帧）：1.19 亿帧上 exact next-state prediction **99.999%**，**93.4%** 完整 episodes 从首帧到尾帧零错误状态；纯在 Claws 内训练的 agents 直接迁移原游戏且与原游戏训练的 agents 性能匹配。
- **Link:** https://arxiv.org/abs/2612.13841

#### 38. WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction
**WorldScape 3.0：现实锚定的 Agent 世界模型**

- **Authors:** Jianjie Fang, Xin Zhang, Peizhi Tang, Zhiheng Zheng, Ziyou Wang, Liangwei Qin, Lizhi Sun, Rongze Tang, Yuhao Shi, Jiacheng Xu, Xuyuan Liu, Honglin Zhang, Hongjin Chen, Haisheng Su, Chen Gao, Xinlei Chen, Wei Wu, Yong Li
- **Affiliation:** Tsinghua University; Manifold AI; Zhongguancun Academy; Harbin Institute of Technology; Zhejiang University (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-09 提交；PDF 尾注 December 10, 2026）
- **Problem background:** 把真实观测/用户指令变成持久可交互世界，需统一空间结构、物理因果、持续编辑与实时照片级合成于单一演化状态，黑盒生成模型难保证跨视角一致与可编辑。
- **Method / innovations:** 四能力 — (1) open-ended agentic world construction：可执行、版本化、可扩展的 white-box 场景表示，基础多模态模型配几何感知与 deterministic verification 工具从单照片/单目视频/语言构建物理锚定 3D 世界；(2) live in-process interactive editing（仿真中途版本更新、guarded language control、实时 articulated/embodiment 操作）；(3) data-aligned real-time neural rendering：多源数据引擎（3D 引擎捕获、video-to-3D 重建、多模态过滤、evidence-grounded recaptioning）训练的 geometry-conditioned Render World Model 蒸馏为 few-step causal streaming renderer；(4) scalable multi-agent interaction & memory（中央权威仿真 + per-view 并行渲染 + 分层结构化记忆保跨视角一致）。
- **Comparison:** 黑盒生成式世界模型（摘要定位为可执行白盒表示的差异路线）。
- **Results（自报）：** 自适应 KV-cache 管理下渲染 **>30 FPS**，在 unbounded-horizon rollouts 与单照片重建上端到端验证（摘要未列重建精度数值）。
- **Link:** https://arxiv.org/abs/2612.15307

### Recommendation / Advertising / CTR 相邻

> 本组无 dedicated CTR 架构新论文（见 Scope 诚实缺口 1）；按与 CTR/广告排序的距离排序：在线业务指标的 RankGraph 已在 RecSys 组（#23），以下为 ranking agent、推荐安全、生成推荐推理与广告审核/决策相邻工作。

#### 31. CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills
**CRAFTS：反馈精炼可迁移技能的候选排序 Agent（WSDM 2027 Findings）**

- **Authors:** Jiayin Feng, Min Gao, Zongwei Wang, Bincheng Gu, Junliang Yu
- **Affiliation:** Chongqing University; Griffith University (PDF p.1)
- **Venue:** 一般近期 arXiv，Accepted at WSDM 2027 (Findings)（下届，非本轮目标会议）
- **Problem background:** LLM 推荐 agent 多靠 instance-specific 上下文或 case-level 外部记忆建模偏好，信息冗余且与上下文绑定，对候选比较几乎无可复用指导。
- **Method / innovations:** 从历史推荐经验抽象「偏好判断与候选比较」的 recurring patterns 为 transferable decision skills 存入 Skill Bank；新实例按上下文检索技能，高容量 teacher 生成 skill-guided trajectories 教轻量 agent 何时/如何用技能做 candidate-level ranking；由失败轨迹驱动 Skill Bank evolution 补缺失决策模式。
- **Comparison:** instance-context / case-memory 型 LLM 推荐 agents（多 benchmark + ablation）。
- **Results（自报）：** 多推荐 benchmark 上有效，消融验证可迁移技能学习与自适应利用的贡献（摘要未列数值）。Code: github.com/ooYooYoo/CRAFTS_code
- **Link:** https://arxiv.org/abs/2611.39730

#### 32. GuardAgent: A Memory-Augmented Agentic Framework for Adaptive Detection of Adversarial Promotions in LLM-Based Recommendation
**GuardAgent：LLM 推荐中对抗推广的记忆增强自适应检测**

- **Authors:** Shiyi Yang, Xinshu Li, Chen Wang, Xiwei Xu, Liming Zhu, Lina Yao
- **Affiliation:** University of New South Wales; CSIRO; Monash University; Macquarie University (PDF p.1)
- **Venue:** 一般近期 arXiv，Accepted by WSDM 2027
- **Problem background:** 传统推荐中文本只是辅助表示信号，LLM 推荐中文本成为生成本身的主介质，promotion 操纵的攻击面根本改变、更易行且更难检；该方向此前基本未被系统研究。
- **Method / innovations:** 自称首个系统研究：GuardAgent 以 Perception–Action–Reflection–Memory 闭环运行，持续学习自演化以适配未见威胁模式，并产出可解释推理轨迹（对比传统静态、一次性、不透明的 LLM detector）。
- **Comparison:** 常规 LLM-based detectors。
- **Results（自报）：** 真实数据集上达 SOTA 泛化性能（摘要未列数值）。
- **Link:** https://arxiv.org/abs/2611.22274

#### 33. Optimize the Cob, Then the Kernel: Optimizing Beam Search for Generative Recommendation Inference
**先优化玉米芯再优化核：生成式推荐 Beam Search 推理优化（Huawei）**

- **Authors:** Shing Wai Pun, Kai Wu, Pengfei Xia, Hui Zang, Wei Guo, Yong Liu
- **Affiliation:** Huawei Technologies Co., Ltd. (PDF p.1) — **Huawei**（非本轮点名清单的 Alibaba/Tencent 等，属国内大厂补充）
- **Problem background:** 生成式推荐 (GR) 推理异于常规 LLM serving（长输入、宽 beam、仅少数固定输出 token）；vLLM 把每条 beam 当独立序列重复访问共享 prefix 的 KV cache，且每步 beam generation 都是一次独立 engine invocation，host 侧与 PagedAttention 有大量运行时开销。
- **Method / innovations:** Tree Attention 把 beams 沿 sequence 维拼接消除冗余 KV 访问；再叠加 pre-generated partial-attention masks、static KV cache allocation、loop-unrolled generation dispatch、TorchAir graph compilation、automatic operator fusion 与 vocabulary-constrained decoding——全程不用 custom kernels。
- **Comparison:** vLLM on Ascend NPU 与用 custom kernels 的 SOTA 方案。
- **Results（自报）：** 端到端延迟较 vLLM 降低至多 **25×**（Ascend NPU），且与 custom-kernel SOTA 延迟相当；主张应先整体优化 generation pipeline 再考虑自研 kernel。
- **Link:** https://arxiv.org/abs/2611.23339

#### 36. From Predicting to Deciding: A Causal Agentic Framework for Conversational Intervention Analysis in Retail
**从预测到决策：零售对话干预分析的因果 Agent 框架（SumUp）**

- **Authors:** Sourish Dey
- **Affiliation:** Machine Learning and Artificial Intelligence, SumUp (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-09 提交；PDF 署期 June 29, 2026）
- **Problem background:** LLM agent 作业务数据自然语言接口时调用的分析多为 predictive 而非 interventional；「该拉哪个杠杆、拉多少」类问题不能靠历史相关（如促销恰逢假日）回答。
- **Method / innovations:** inference layer 估干预效应随上下文的变化并给置信限定的建议，agentic layer 解读问题、调用正确分析并审计自身答案；另贡献评估方法（causal refutation + golden-set/ablation/adversarial testing，含 null 结果与 bug 原样报告）。
- **Comparison:** 纯相关性 dashboard/预测式 analytics；两个 markdown lever 初看显著但一过 fixed-effects check 一不过 independent backdoor estimator，效应具 specification-dependence。
- **Results（自报）：** 大型公开零售数据上两 lever 平均效应均显著，但进一步检验均不成立；另发现 LLM-as-judge groundedness 分在两个真实 tool-level bug 存在时纹丝不动——提示常用自动评估会漏掉关键正确性失败（摘要未列效应量数值）。
- **Link:** https://arxiv.org/abs/2612.15411

#### 37. A Text-Attentive GCN for Scholarly Paper Recommendation on the AMiner Citation Network
**AMiner 引用网络上的文本注意力 GCN 学术论文推荐**

- **Authors:** Naman Chawla, Rachna Jain
- **Affiliation:** Department of Computer Science and Engineering, BPIT, GGSIPU, Delhi, India (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-08 提交）
- **Problem background:** 语料无 relevance judgements（label-free 场景），论文推荐需同时用文本与关系信号。
- **Method / innovations:** 论文成图（边来自共著与引用），节点特征为摘要 TF-IDF + 书目元数据；GCN 编码图、text attention 分支重加权摘要词、两输出融合为 paper embedding；以 cluster-derived pseudo-labels 训练，cosine similarity 排序推荐。
- **Comparison:** 纯文本或纯图的基线（摘要未逐一列名）。
- **Results（自报）：** AMiner 子集上 pseudo-label 验证精度 **92.2%**；若「同簇即相关」，ranking 的 MRR **0.902**、NDCG **0.927**、AUC-ROC **0.882**。⚠️ 结果建立在 pseudo-label/同簇定义上，属结构保持的代理指标，非真实相关性评测。
- **Link:** https://arxiv.org/abs/2612.13931

### AI / LLM 安全与系统

#### 34. SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment
**SafeGuide：从拒绝到正向引导的大规模双语安全对齐数据集（Tencent）**

- **Authors:** Qingyuan Zhong, Zhan Yu, Jing Zhao, Hao Li, Zhe Zhao, Yanlin Wang, Zhenxiang Yan, Jiachi Chen
- **Affiliation:** Sun Yat-sen University; Tencent AI Lab (Shenzhen/Beijing); Zhejiang University (PDF p.1) — **Tencent**
- **Venue:** 一般近期 arXiv（2026-12-09 提交）
- **Problem background:** 安全对齐研究重 benchmark/classifier、轻训练数据；公开安全数据集类别覆盖窄、响应多为拒绝/回避、低质量且以英文单语为主，共同造成 alignment tax。
- **Method / innovations:** 两级细粒度 taxonomy（10 域 56 类）+ improved self-instruct 扩覆盖；双阶段 rejection sampling（统一 3H: Helpful/Honest/Harmless Quality Assessment Model 把关）构建 150,558 条中英双语 SFT 数据，目标是给正向引导而非简单 refusal。
- **Comparison:** 既有公开安全对齐数据集与 refusal 型响应。
- **Results（自报）：** Llama-3.1 与 Qwen3 上微调后安全与正向引导能力提升、缓解 alignment tax 并泛化到 adversarial jailbreak；已部署于 Tencent 安全可信 LLM 生产环境，降低 refusal、提升 positive guidance（摘要未列数值）。数据/代码: github.com/qing-yuan233/SafeGuide
- **Link:** https://arxiv.org/abs/2612.15066

#### 35. UNAGI: An Operational Framework for Measuring Developer Performance in Agentic Coding
**UNAGI：Agentic Coding 中开发者表现的操作化度量框架（Microsoft）**

- **Authors:** Alexandra Savelieva, Dimitra Emmanouilidou, Billy Dickson, Ivan Tashev
- **Affiliation:** Microsoft, Redmond; Indiana University Bloomington (PDF p.1) — **Microsoft**
- **Venue:** 一般近期 arXiv（2026-12-10 提交）
- **Problem background:** 评 agentic software engineering 应测工程师如何定目标、协调 agent、验证结果，而非只看生成代码；功能进展、感知努力、并行工作追踪是不同维度。
- **Method / innovations:** 形式化度量方法论（observation unit、context variables、executable progress criteria、自评 vs 实测对照）+ 可配置实验工具（task bundles、并发 agent workspaces、sequential test-verified milestones、event logging、自评问卷）。此为本轮 code-execution 相邻类：以 test-verified milestones 作可执行进展判据。
- **Comparison:** 只看最终代码/benchmark 结果的评测。
- **Results（自报）：** 24 人实验比较不同并行 coding sessions 数下感知可持续工作量与任务表现：多数人实际得分最高的并行会话数多于其自认为不降质的上限，自报上限从 1 到 10+ 差异极大，主张 sustainable workload 与短期产出增益须分别评估（摘要未列任务通过率数值）。
- **Link:** https://arxiv.org/abs/2612.16094

#### 39. Refit: Model- and Workload-Driven Reconfiguration of Cross-Vendor Clusters for Cost-Efficient LLM Serving
**Refit：面向成本效率的跨厂商集群模型-工作负载驱动重构**

- **Authors:** Youhe Jiang, Ziming Mao, Jiayi Nie, Zeyu Cao, Taiyi Wang, Haoran Wu, Hanzhang Shen, Rika Antonova, Robert Mullins, Yi Xu, Binhang Yuan, Fangcheng Fu, Aakanksha Chowdhery, Adnan Aziz, Ion Stoica, Eiko Yoneki
- **Affiliation:** University of Cambridge; UC Berkeley; Reflection AI; University of Illinois Urbana-Champaign; Meta; HKUST; Shanghai Jiao Tong University; Stanford University (PDF p.1) — 注：NVIDIA/AMD 为实验所用 GPU 硬件厂商，非作者机构
- **Venue:** 一般近期 arXiv（2026-12-10 提交，cs.DC）
- **Problem background:** 跨厂商 LLM serving 集群多按既有配置部署、罕按所服务模型与工作负载配置，即使 deployment 优化也难达成本效率上限；重构有两条投资路径（增减加速卡、升降互联链路），收益随 model/workload 变化且两路交互。
- **Method / innovations:** Refit 框架：以单一货币 cost model 为两路径定价，模拟每个候选重构，经 two-level scheduling 同时选出重构方案及其 model deployment，输入为目标模型+工作负载+现有集群+投资预算。
- **Comparison:** 既有集群上的 optimized model deployment；仅调芯片、仅调互联两个单路径方案。
- **Results（自报）：** 2 模型 × 3 工作负载、两组 NVIDIA/AMD GPU 跨厂商集群：serving cost-efficiency 平均 **+45%**（最高 +70%）vs 既有集群优化部署；vs 仅调芯片平均 +12%（最高 +38%）；vs 仅调互联平均 +34%（最高 +64%）。
- **Link:** https://arxiv.org/abs/2612.15982

---

## 三、分类索引（Category Index）

| 类别 | 条目（# arXiv） |
|---|---|
| AI / LLMs | #2 Honeypots (ICML'26)、#8 SLIDER (ICLR'26W)、#13 EAEV (ACL'26)、#34 SafeGuide (Tencent) |
| Recommendation | #18 COPE (SIGIR'26)、#19 FCUCR (WWW'26)、#21 DcuRAGONs (CIKM'25 竞赛)、#22 M-Solomon (CIKM'25W)、#23 RankGraph (RecSys'25, Meta)、#24 eBay Signals (RecSys'25W)、#31 CRAFTS、#32 GuardAgent、#37 AMiner GCN |
| Advertising | #15 RAVEN++ (EMNLP'25, Tencent)、#36 Causal Retail (SumUp)、#9 Delayed-Feedback Bandits (KDD'26W, Thumbtack 营销) |
| CTR | ⚠️ 无新 dedicated CTR 架构论文；相邻：#23 RankGraph click +0.92% / conversion +2.82%、#31 CRAFTS ranking、#17 PLAID-PRF 检索排序 |
| Games | #30 Claws Atari World Cloning |
| Code Execution Prediction（相邻） | ⚠️ 无 strict 新论文；相邻：#35 UNAGI test-verified milestones (Microsoft)、#25 OfficeRL 675 条可执行验证规则 (Baidu)、#10 Messy Middle runtime schema、#16 Text-to-Query |
| Agent Systems | #10 Messy Middle、#25 OfficeRL、#26 MemSurgeon、#27 ShotFix、#31 CRAFTS、#32 GuardAgent、#36 Causal Agentic Retail |
| Generative Models | #27 ShotFix、#38 WorldScape 3.0、#33 Cob/Kernel（生成推荐推理）、#12 TIM（生成报告） |
| Sequential Modeling | #28 DReS、#29 ManiDF、#19 FCUCR（持续偏好序列） |
| Benchmarks | #8 SLIDER/PRMBench、#14 CapQuiz (Apple)、#20 SEO-Bench、#1 ICML 新 continual benchmark、#35 UNAGI |

## 四、本日要点（Takeaways）

1. **大厂一手论文仍在增产但分布不均：** 本轮可核验的大厂作者工作集中于 Meta 的推荐图基础（RankGraph 在线 +0.92% click / +2.82% conversion）、Apple 的评测基准（CapQuiz）、Tencent 的广告审核（RAVEN++）与安全数据（SafeGuide，上生产）、Baidu 的可验证 RL 环境（OfficeRL，9B 胜 35B-A3B 于四项办公 benchmark）、Huawei 的生成推荐推理优化（25× vLLM）、Microsoft 的 agentic coding 度量（UNAGI）。DeepMind/OpenAI/Anthropic/ByteDance 等在本轮 arXiv lane 中无可核验第一作者新入选条目，已如实标注未杜撰。
2. **评测与诊断成为独立贡献类型：** KDD'26W 的延迟反馈诊断协议、CapQuiz 的 reference-free MCQ、SLIDER 的 Step-RRI、SEO-Bench 对 LLM 搜索的攻防测量——共同主题是「旧指标（ASR、reference matching、offline estimate、MTL 式 proxy reward）在真实目标上系统性失真」。
3. **Agent 可靠性从能力转向可观测与可修复：** MemSurgeon（记忆投毒组级追踪，ASR→0% 且误删 ≤0.3%）、Messy Middle（runtime transaction 而非最终 artifact）、Honeypots（重塑失败模式而非只求拒绝）、OfficeRL（675 条规则把编辑成败变为可验证 reward）——四篇构成「agent 工程闭环」的方法论拼图。
4. **视频/世界模型进入可执行白盒阶段：** IVC-Prune 的机制发现直接导出 50% token 剪枝（>99% 性能保留）；WorldScape 3.0 以白盒场景表示 + 30 FPS 以上流式渲染区别于黑盒生成；ShotFix 以 tree search 归因纠错解决多镜头一致性。Claws 的「离散 commit」则给出世界模型做模拟器的最简充分条件（99.999% 单步 exact、93.4% 长 episode 零错误）。
5. **CTR 与 code-execution-prediction 本轮诚实缺席：** 两条 lane 在严格窗口内无新 dedicated 论文；最接近 CTR 的是 RankGraph/CRAFTS/RAVEN++，最接近代码执行预测的是 UNAGI/OfficeRL 的「可验证里程碑/规则」路径。若后续日报需这两类，须放宽窗口或改以相邻类别跟踪，已在文中显式标注。
