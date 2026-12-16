---
title: Conference Digest 2026-12-16
type: synthesis
created: 2026-12-16
updated: 2026-12-16
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, serving, safety, meta, nvidia, alibaba, amazon, huawei, salesforce, google, ibm, sony, yandex, daily-digest]
---

# Conference Digest 2026-12-16 — 顶会论文速递

## Scope and method（范围与方法）

- **日期：** 2026-12-16（周三）。覆盖目标会议 **ICML 2026、AAAI 2026、NeurIPS 2025、ICLR 2026、KDD 2026、CVPR 2026、ACL 2026、EMNLP 2025、SIGIR 2026、WWW 2026、CIKM 2025、RecSys 2025**，及一般近期 arXiv 论文（AI/LLM、推荐、广告、CTR、games、code execution prediction、agent 系统、生成模型、sequential modeling、benchmark）。共 **34 篇详细条目**：会议标注 24 篇（每会 2 篇）+ 一般近期 10 篇，**全部 34 篇为 wiki 新增（0 篇 ↺ 交叉收录）**；另有 **10 篇一行式附录**（§三）。
- **检索方式：** `websearch` 本轮不可用（沿用 cancelled 处置）→ 使用 **arXiv Export API**（`export.arxiv.org/api/query`）。多路 lane：目标会议定向 `all:"<venue>"` / `co:"<venue>"`（含深翻页）×12 + 会议/主题/机构/关键词扩展，合计 **979 篇去重候选**；与全 wiki 已有 arXiv base ID 及今日 sibling（`[[synthesis/2026-12-16/arxiv-daily]]`、`[[synthesis/2026-12-16/arxiv-ai-search]]`、`[[synthesis/2026-12-16/arxiv-paper-check]]`）比对：**535 篇不在旧 wiki**；其中 venue-tagged 新候选数量为 ICML 2026 25、AAAI 2026 32、NeurIPS 2025 10、ICLR 2026 30、KDD 2026 22、CVPR 2026 9、ACL 2026 9、EMNLP 2025 40、SIGIR 2026 23、WWW 2026 33、CIKM 2025 37、RecSys 2025 31。Dec 13–15 新批次 199 条。最终精选 34 篇详细 + 10 篇一行式。
- **机构（Affiliation）口径：** 下载约 120 篇候选 PDF 首页/全文提取 affiliation、作者与 proceedings footer（PyMuPDF），详细条目 34/34 均取得 PDF 文本；未能从 PDF 确认者明确标注「未展开/未核对」，不臆测。会议名/Track 以 arXiv `comment` + PDF 页眉/footer 为准，**workshop 与主会严格区分**。
- **证据等级：** 标题/作者/会议/链接为 arXiv 元数据原文；问题背景、方法、与先前工作对比为对摘要 + 必要全文段落的归纳；实验数字为**论文自报**（摘要或正文/表格），未独立复现、未做全文数值审计。摘要/正文无点数者如实写「摘要未列数值」或注明定性结论。
- **语言：** 报告中文叙述，技术术语保留 English；每篇给出英文标题 + 中文标题。

- **诚实缺口（load-bearing）：**
  1. **CTR：** 本轮无新 dedicated CTR 架构论文（fresh Dec 13–15 候选中 CTR 关键词严格命中接近 0，均为非 CTR 主干；与今日 sibling 一致）。本报告不杜撰 CTR 论文；RecSys/SIGIR/WWW/CIKM 的推荐相邻条目（#17–#24）均不是 CTR 预测模型。
  2. **广告 / auction / bidding：** 无 dedicated ad auction/auto-bidding 新论文；广告相邻仅一行式附录 `2612.20527`（LLM 广告代理 + audit 合同，机制设计理论，非广告系统/CTR；且 ↺ `arxiv-ai-search`）。
  3. **Games / sequential modeling：** 本轮无 dedicated game-agent 训练或 sequential recommendation 新架构入选详细条目；RecSys #23 是带时间间隔的 LLM sequential recommendation（short paper），#22 S2CDR/#19 OPLS 属推荐/bandit 部署约束但不是严格 sequential 架构。games lane 命中多为通用 world model/benchmark，不凑数。
  4. **会议 lane 构成：** `co:`/`all:` 按提交日期取最新条目，故 NeurIPS 2025 两篇详细条目均为 **workshop**（AI for Music / AI4Science），CVPR 2026 第二篇为 **TRUE-V workshop**；KDD 2026 第二篇为 **AI for Sciences track**。这是本轮「新鲜且机构/摘要可核验」候选的实际构成，不代表会议主会质量；主会论文未全量枚举（PMLR/OpenReview/ACM 未逐会抓取）。
  5. **大厂覆盖：** 详细条目中的公司/机构包括 **Meta / Meta Reality Labs**（#25 #26）、**NVIDIA**（#27；#33 共同机构）、**Alibaba**（#15 #18 #20 #29 #30）、**Amazon**（#14）、**Huawei**（#28 共同机构）、**Salesforce AI Research**（#31）、**Google**（#32 共同机构）、**IBM Research**（#34）、**Sony Group**（#23）、**Yandex**（#24）、**LG AI Research**（#2）、**Baidu**（#8 共同机构）、**Fraunhofer IOSB**（#7）。**OpenAI / Anthropic / Microsoft Research / Apple / Netflix / ByteDance / Tencent / Kuaishou / Baidu第一机构** 在本轮详细条目中未入选（命中多为已在 wiki 的旧条目或仅出现在正文/作者致谢）；一行式附录含 Kuaishou（#5 HabitSim）与 Ant Group（#1 MARPO）。OpenAI/Anthropic 仅在此前/其他主题出现，不臆造本轮论文。

## At a glance（速览表）

| # | 会议/类别 | arXiv | 英文标题（缩略） |
|---|---|---|---|
| 1 | ICML 2026 (main/PMRL 306) | 2610.32878 | LEMS + KFAC-SVD: SVD-based LLM Compression |
| 2 | ICML 2026 (main/PMLR 306) | 2610.16343 | LASE: Confidence-Guided Adaptive Multi-Agent Debate |
| 3 | AAAI 2026 | 2605.27894 | Unified VLMs with Incomplete Multi-Modal Inputs |
| 4 | AAAI 2026 | 2604.25085 | Optimally Auditing Adversarial Agents |
| 5 | NeurIPS 2025 Workshop (AI for Music) | 2608.21678 | MusPyExpress: Expression Text Support for MusPy |
| 6 | NeurIPS 2025 Workshop (AI4Science) | 2608.10435 | DynaPPI: Dynamic Protein Interaction Dataset |
| 7 | ICLR 2026 (Oral) | 2607.27987 | einx: Universal Notation for Tensor Operations |
| 8 | ICLR 2026 | 2607.22039 | RL Mitigates Task Conflicts in LLM Merging |
| 9 | KDD 2026 | 2607.17272 | Node4All: Node Representation Beyond Datasets |
| 10 | KDD 2026 (AI for Sciences) | 2607.23284 | StageGuard: Physiologically Constrained Sleep Staging |
| 11 | CVPR 2026 | 2610.26217 | SAR2Net: Spatially Anchored Cross-Stain Alignment |
| 12 | CVPR 2026 Workshop (TRUE-V) | 2609.27194 | DAPL: Diverse by Design Prototype Interpretability |
| 13 | ACL 2026 (Main) | 2607.27967 | MARS-RA: Rank Aggregation Credit Assignment |
| 14 | ACL 2026 (Industry Track) | 2609.22793 | Diagnose, Then Repair: MQM-Guided Post-Editing |
| 15 | EMNLP 2025 (Industry Track) | 2511.01354 | DistilQwen: Four Distilled Reasoning/Reward Series |
| 16 | EMNLP 2025 (Main) | 2511.11473 | Proactive Hearing Assistants for Egocentric Conversations |
| 17 | SIGIR 2026 | 2605.27105 | Lost in the Evidence? Reproducing RAG Position Effects |
| 18 | SIGIR 2026 | 2605.26424 | Uniboost: Fair Efficient Traffic Allocation |
| 19 | WWW 2026 | 2603.18702 | Off-Policy Learning with Limited Supply |
| 20 | WWW 2026 | 2603.02725 | S2CDR: Smoothing-Sharpening Cross-Domain Recommendation |
| 21 | CIKM 2025 | 2510.15682 | SQuAI: Multi-Agent Scientific RAG |
| 22 | CIKM 2025 (AnalytiCup) | 2510.23018 | EAR-MP: Multilingual Product Search Relevance |
| 23 | RecSys 2025 (Short Paper) | 2507.23209 | IntervalLLM: Irregular Intervals for Sequential Rec |
| 24 | RecSys 2025 | 2507.09331 | Correcting the LogQ Correction |
| 25 | 一般·生成视频/3D (Meta Reality Labs) | 2612.22924 | SURROUND: 360° Video from Sparse Views |
| 26 | 一般·Agent/GPU Kernel (Meta) | 2612.21258 | KernelFuser: Automating Kernel Fusion with LLM Agents |
| 27 | 一般·合成数据 (NVIDIA) | 2612.23422 | NeMo Safe Synthesizer: Mixed-Type Time Series |
| 28 | 一般·高效 Attention/视频 (Huawei) | 2612.22110 | SEE-Attn: Attention for MiniMax-H3 Video Generation |
| 29 | 一般·Agentic RL (Alibaba Qwen) | 2612.23090 | PACE: Progress-Aware Curriculum from Execution Feedback |
| 30 | 一般·Agent 记忆 (Alibaba Taobao) | 2612.23512 | MemForage: Learning to Forage in Structured Memory |
| 31 | 一般·Agent 安全 (Salesforce) | 2612.23324 | A2X-Semantic-Guard: Guarding Agentic Conversations |
| 32 | 一般·Architecture Benchmark (Google co-affil) | 2612.21142 | ArchEval-Bench: Open-Ended Computer Architecture |
| 33 | 一般·环境审计 (NVIDIA co-affil) | 2612.22670 | RSI-Audit: Frontier Agents Auditing RL Environments |
| 34 | 一般·LLM Serving (IBM Research) | 2612.22688 | Coda: Lossless KV Cache Offloading |

---

## 一、按会议 / venue 分组

### ICML 2026

#### 1. Advancing SVD-based LLM Compression via Layer-Wise Error Modeling Search
**通过层级误差模型搜索推进基于 SVD 的 LLM 压缩（TUM + BMW Group + Glasgow + TU Wien）**

- **Authors:** Moritz Thoma, Maximilian Groezinger, Maximilian Forstenhäusler, Emad Aghajanzadeh, Manoj Rohit Vemparala, Christos Anagnostopoulos, Pierpaolo Mori, Nael Fasfous, Alexander Frickenstein, Daniel Mueller-Gritschneder, Ulf Schlichtmann
- **Affiliation:** Technical University of Munich; BMW Group; University of Glasgow; TU Wien（PDF p.1 脚注）— **BMW Group 共同机构**
- **Venue:** ICML 2026, PMLR 306, Seoul（PDF footer: Proceedings of the 43rd International Conference on Machine Learning；arXiv comment: Accepted at ICML 2026, extended version）
- **Problem background:** Low-rank SVD 压缩可降低 LLM 计算/部署成本，但现有方法存在两类瓶颈：(i) **global rank allocation** 依赖未校准的 error proxy，无法捕捉复杂误差传播；(ii) **decomposition quality** 中 Fisher-based estimators 出现严重 rank collapse。
- **Method / innovations:** (1) **LEMS（Layer-wise Error Modeling Search）**：提出层级误差 surrogate，融合 local 与 global layer importance 及 propagation bias，再用 **ILP** 做全局 rank allocation；(2) **KFAC-SVD**：用 token-wise statistics 改进 SVD 分解质量，缓解既有 Fisher-based 估计的 rank deficiency。
- **Comparison:** 既有 SVD rank allocation 搜索策略；Fisher-based SVD 分解方法；跨 Mistral、Qwen3、Llama 3 三个模型家族。
- **Results（自报）：** LEMS 零样本 accuracy 增益最高 **+4.7 p.p.**，并可泛化到 **70B** 参数模型；KFAC-SVD 平均 perplexity 改善 **19%**。Project/code: https://lems-svd.github.io
- **Link:** https://arxiv.org/abs/2610.32878

#### 2. Efficient Multi-Agent Reasoning via Confidence-Guided Adaptive Debate
**通过置信度引导的自适应辩论实现高效多智能体推理：LASE（LG AI Research）**

- **Authors:** Seungdong Yoa, Ye Seul Sim, Suhee Yoon, Sanghyu Yoon, Dongmin Kim, Soonyoung Lee, Bumsoo Kim, Junhyun Lee
- **Affiliation:** LG AI Research; Chung-Ang University; Hankuk University of Foreign Studies; Noah's Farm（PDF p.1 脚注）— **LG AI Research**
- **Venue:** ICML 2026, PMLR 306, Seoul（PDF footer；arXiv comment: Accepted at ICML 2026）
- **Problem background:** Multi-agent debate 可提升 LLM reasoning，但收益高度 regime-dependent：近期理论表明 symmetric debate 在期望上是 neutral，常常 majority voting 反而更好；问题在于是否/何时该触发交互。
- **Method / innovations:** **LASE（Leader-Adaptive Structured Engagement）**：leader-centric 框架，用 asymmetric leader–supporter 架构产生 directed information flow，并且仅在 **non-neutral/uncertain regime** 选择性启用交互（confidence-guided gate），其余情况回退到简单 aggregation。作者给出理论统一 neutral regime 与 corrective debate，并证明成本随启用概率降低（1:1 topology 降低 context integration 成本）。
- **Comparison:** static multi-agent debate（如 MAD）、majority voting（MV）、leader-only inference；跨推理 benchmark（MMLU-Pro、GPQA-Diamond、TruthfulQA-MC 等）。
- **Results（自报）：** GPQA-Diamond **65.2%** accuracy，高于 MV **62.7%** 与 MAD **62.1%**；MATH-500 **87.2%**；平均 token 消耗较 MAD 降低 **>10×**；达到 multi-agent-level performance 而接近 single-agent token cost。
- **Link:** https://arxiv.org/abs/2610.16343

### AAAI 2026

#### 3. Towards Unified Vision-Language Models with Incomplete Multi-Modal Inputs
**面向不完整多模态输入的统一视觉-语言模型（HUST + NTU + UCL 等）**

- **Authors:** Xiang Fang, Wanlong Fang, Changshuo Wang, Keke Tang, Daizong Liu, Siyi Wang, Wei Ji
- **Affiliation:** Huazhong University of Science and Technology; Nanyang Technological University; University College London; Guangzhou University; Wuhan University; Nanjing University（PDF p.1）
- **Venue:** AAAI 2026（arXiv comment: Published in AAAI 2026）
- **Problem background:** 现有 Video-Language Models (VLMs) 多为 task-specific 且默认 video/language 输入完整；真实场景中 sensors 被停用（如隐私关闭摄像头）会产生 modality-incomplete 数据与 unbalanced incompleteness，训练/测试不一致，并带来安全与可信风险。
- **Method / innovations:** 首次提出统一 incomplete video-language model，可作 plug-and-play module 接入既有 task-specific VLM。三模块：(1) **multi-modal feature approximation**：基于跨模态高语义相似样本构建 relational multi-modal graphs，近似缺失 frames/words 的表示；(2) **multi-modal knowledge distillation**：teacher 用完整 pair、student 用不完整 pair，降低对完整模态的过度依赖；(3) **multi-granularity / prototype-based weighted multi-modal integration**：用共享 prototypes 与样本权重把语义相似 video-text pairs 映射得更紧凑。默认 incomplete pair 设为 video/text 各 30% missing，并测试 unbalanced rates。
- **Comparison:** 直接在 incomplete input 上运行的 SOTA task-specific 基线（如 X-Pool 等 VTR 方法；多个 VideoQA benchmark）。
- **Results（自报）：** MSR-VTT text-to-video retrieval 在 incomplete 设置下，X-Pool + Ours 将 R@1 从 **28.5→41.0**、R@5 **44.7→69.5**、R@10 **52.9→75.8**；complete 设置也从 50.9/80.2/88.0 提升到 51.8/83.4/92.3。多 benchmark、不同 incompleteness rate 及 unbalanced 设置均有增益。
- **Link:** https://arxiv.org/abs/2605.27894

#### 4. Optimally Auditing Adversarial Agents
**最优审计对抗性代理：多代理主从博弈中的审计策略设计（Virginia Tech + GMU）**

- **Authors:** Sanmay Das, Fang-Yi Yu, Yuang Zhang
- **Affiliation:** Virginia Tech; George Mason University（PDF p.1）
- **Venue:** AAAI 2026（arXiv comment: Published in Proceedings of the AAAI Conference on Artificial Intelligence (AAAI), 2026, pages 16787–16794）
- **Problem background:** 社会服务发放、信贷等资源分配中，代理可能虚报私有信息骗取利益；principal 难以逐人核实，需设计 strategic audits 检查申报并处罚 misreporting。
- **Method / innovations:** 建立多代理 **principal–agent audit game**：principal 承诺审计策略，agents 集体选择最小化 principal utility 的 equilibrium。分别研究 **adaptive**（策略可响应报告分布）与 **non-adaptive** 设置，给出计算最优审计策略的 efficient algorithms，并扩展到 **limited audit budgets**；另给出 social welfare 目标、penalty/audit cost 单调性等理论结果。
- **Comparison:** 传统审计/抽查策略无 equilibrium 保证；本文给出最优性定理与算法，而非 heuristic。
- **Results（自报）：** 理论贡献为主；全文含数值仿真（审计成本 λ、penalty margin b、prior 等参数扫描），但**摘要未列具体性能数值**。文中显示提高 penalty 或降低 audit cost 可同时提升 principal utility 与 social welfare（Proposition 2）。
- **Link:** https://arxiv.org/abs/2604.25085

### NeurIPS 2025

#### 5. MusPyExpress: Extending MusPy with Enhanced Expression Text Support
**MusPyExpress：为符号音乐库 MusPy 增加表情文本支持（UCSD + Michigan）**

- **Authors:** Phillip Long, Hao-Wen Dong, Julian McAuley, Zachary Novack
- **Affiliation:** University of California, San Diego; University of Michigan, Ann Arbor（PDF p.1）
- **Venue:** **NeurIPS 2025 Workshop on AI for Music: Where Creativity Meets Computation**（workshop，非主会；arXiv comment + PDF 页眉）
- **Problem background:** 符号音乐建模主要依赖 MIDI-like 表示，只保留 note 序列，忽略西方乐谱中大量 **expression text**（tempo、dynamics 等时间/力度控制标记），限制下游生成与理解。
- **Method / innovations:** 提出 **MusPyExpress**（MusPy 扩展）：可同时抽取 expression text 与 symbolic music；解析 PDMX 展示 MusicXML 中表情标注的丰富度；新增三类任务：joint expression-note generation、expression-conditioned music generation、expression tagging（note→expression），并在 metrical/real timing 两种时间域、timing/interleaving 表示下评测。
- **Comparison:** 仅 note-only 的 MMT baseline；tagging 以每字段最常见值为 baseline。
- **Results（自报）：** PDMX 原始 **222,820** 个 MusicXML 文件中 **212,406（95.33%）** 含 expression text，总计 **>3.5M** 标记、平均 **20.1** 标记/曲；含标注的 **357,749** 条 track 以 80/10/10 划分；tagging per-field accuracy 见 Table 2（prefix/anticipation 策略并非所有字段一致占优，**摘要未列数值**）。
- **Link:** https://arxiv.org/abs/2608.21678

#### 6. DynaPPI: A Large-scale Dynamic Protein Dataset for AI-driven Advances in Protein Interactomics
**DynaPPI：面向 AI 驱动蛋白质相互作用组学的大规模动态蛋白质数据集（清华 + 上海 AI Lab 等）**

- **Authors:** Jiabao Wei, Zilong Geng, Yuze Wang, Jianjun Li, Ning Ding, Bowen Zhou, Bing Zhang, Zhiyuan Ma
- **Affiliation:** Beijing Institute of Technology; Huazhong University of Science and Technology; Shanghai Jiao Tong University; Tsinghua University; Shanghai AI Laboratory（PDF p.1）
- **Venue:** **NeurIPS 2025 Workshop: AI4Science**（workshop，非主会；arXiv comment）
- **Problem background:** 蛋白质 backbone/复合物生成中，现有静态或动态数据集只给静态快照或单实体轨迹，缺少多个 monomer 结合为 complex 的动态过程数据；未知多链复合物结构预测仍是开放难题。
- **Method / innovations:** 构建 **DynaPPI**：包含 protein complex 从解离链到 bound state 的分子动力学（MD）轨迹的大规模数据集；定义 conditional generative prediction 任务，让 diffusion models 学习已知复合物的动态 binding trajectory，并据其生成特性预测未知复合物结构。
- **Comparison:** 静态 snapshot 数据集与单实体动态数据集；为 diffusion-based complex structure prediction 提供训练资源。
- **Results（自报）：** 数据覆盖 protein–protein **40%**、protein–ligand **30%**、protein–nucleic acid **20%**、intramolecular rearrangements **10%**（另处口径为 homo-oligomers 40% / hetero-complexes 40% / transient 20%）；序列冗余 **<30%**，存储 **10~100 TB**；bound-state RMSD **<3 Å**，能量漂移 **<1%**；单链 relaxation/prediction 约 **1~2 GPU-hours**，云端预算约 **$9,000~15,000**。模型性能点数摘要未列。
- **Link:** https://arxiv.org/abs/2608.10435

### ICLR 2026

#### 7. It's All Just Vectorization: einx, a Universal Notation for Tensor Operations
**一切都只是向量化：einx，张量操作的通用记号（Fraunhofer IOSB）**

- **Authors:** Florian Fervers, Sebastian Bullinger, Christoph Bodensteiner, Michael Arens
- **Affiliation:** Fraunhofer IOSB（PDF p.1）
- **Venue:** ICLR 2026 **Oral**（arXiv comment: Published at ICLR 2026 (oral)；PDF 页眉: Published as a conference paper at ICLR 2026）
- **Problem background:** 现有 tensor 框架的 Numpy-like notation 难读难写、shape error 常见，根源是大型操作集合规则不一致；einsum/einops 流行但只覆盖少数操作，缺乏通用 tensor programming 模型。
- **Method / innovations:** 重新审视 **vectorization**（把处理单点的操作转换为同时处理集合的操作），用其把低阶操作提升为高阶、并把高阶操作概念分解为低阶操作 + vectorization。提出 **einx** 通用 notation：declarative、pointful 表达式，类比 loop notation；把庞大 API 缩减为少量 elementary operations 且规则一致；提供嵌入式 Python 实现，与既有 tensor 框架集成（https://github.com/fferflo/einx）。
- **Comparison:** Numpy/PyTorch 等 API 与 einsum/einops；作者统计 ML 会议中仅 einsum、einops 被 >20% 论文使用，其余同类库 <1%。
- **Results（自报）：** 工具/notation 论文，强调可读性、一致性与减少 shape errors；**摘要未列性能点数**（能量化的使用率统计如上）。
- **Link:** https://arxiv.org/abs/2607.27987

#### 8. Enough is as good as a feast: A Comprehensive Analysis of How Reinforcement Learning Mitigates Task Conflicts in LLMs
**知足常乐：RL 如何缓解 LLM 任务冲突的全面分析（CAS + 百度）**

- **Authors:** Zixuan Ren, Jinliang Lu, Junhong Wu, Yang Zhao, Dai Dai, Hua Wu, Haifeng Wang, Chengqing Zong
- **Affiliation:** State Key Laboratory of Multimodal Artificial Intelligence Systems, Institute of Automation, CAS; University of Chinese Academy of Sciences; Baidu Inc.（PDF p.1）— **Baidu 共同机构**
- **Venue:** ICLR 2026（arXiv comment: Published in ICLR 2026；PDF 页眉）
- **Problem background:** Model merging 把多个专项 LLM 合为统一模型，但既有研究聚焦 merge 策略，忽略训练范式（SFT vs RL）对 task conflicts 与 merging 效果的影响。
- **Method / innovations:** 系统对比 RL-trained 与 SFT-trained LLM 在多个 merge 方法、RL 算法、base model 下的合并行为（5 个代表性任务），并从经验与理论分析三因素：(1) **on-policy data** 让 gradient updates 幅度更小，减少覆盖其他任务知识；(2) RL 目标偏好「enough is as good as a feast」，随收敛逐步降低冲突更新的幅度与数量；(3) 正负样本联合优化把模型推向更 unbiased 的 task-specific parameter subspace。
- **Comparison:** SFT-trained models + 四种 parameter-merging 方法；任务涵盖 math、code、instruction following、logical puzzles 等。
- **Results（自报）：** SFT-trained 模型合并后退化严重，例如 Puzzle 下降最高 **65%**，平均下降 **18–22%**；RL-trained 模型在多数策略下把损失限制在 **<10%**；结论对 merge 策略、RL 算法、base model 选择均稳健。
- **Link:** https://arxiv.org/abs/2607.22039

### KDD 2026

#### 9. Node4All: Learning Node Representation Beyond Datasets
**Node4All：超越单数据集的节点表示学习（KAIST + Seoul National University）**

- **Authors:** Dooho Lee, Jaemin Yoo
- **Affiliation:** KAIST; Seoul National University（PDF p.1）
- **Venue:** KDD 2026（arXiv comment: Accepted to KDD 2026）
- **Problem background:** 现有 node representation learning 依赖 per-dataset training 与 hyperparameter tuning，难以设计跨图数据集可复用的 graph model。
- **Method / innovations:** **Node4All** 无需 dataset-specific optimization：(1) 架构层提出 **Channel Graph Transformer（CGT）**，以单一固定参数化处理任意图数据集；(2) 学习层提出基于一系列 **synthetic graphs** 的 self-supervised learning；配合合适 predictor 支持 one-shot 与 in-context learning。
- **Comparison:** 21 个 supervised/self-supervised baselines（均按各数据集训练与优化）；近期 graph foundation models（GFMs）；25 个 node classification benchmarks。
- **Results（自报）：** 单个 Node4All 统一应用于 25 个 benchmark，在 21 个 per-dataset 优化 baseline 中综合排名 **第 5**；one-shot / in-context 设置超过近期 GFMs。消融：改用真实图训练平均准确率降至 **69.94%**（OGBN-Arxiv，约第 9/21）；显式 cross-feature interaction 的 linear self-attention 使平均降至 **70.78%**；仅改 GNN backbone 降至 69.85%/68.92%。Code/model: https://github.com/dooho00/node4all
- **Link:** https://arxiv.org/abs/2607.17272

#### 10. StageGuard: Physiologically Constrained Sleep Staging
**StageGuard：生理约束的睡眠分期（Duke Kunshan University）**

- **Authors:** Juntang Wang, Yihan Wang, Hao Wu, Jiayu Gao, Shixin Xu, Dongmian Zou
- **Affiliation:** Zu Chongzhi Center, Duke Kunshan University（PDF p.1）
- **Venue:** KDD 2026, **AI for Sciences track**（arXiv comment: Accepted at KDD 2026 (32nd ACM SIGKDD Conference), AI for Sciences track）
- **Problem background:** 深度学习睡眠分期 epoch-level accuracy 接近 inter-rater agreement，但 hypnogram 常违反生理不变量（如稀少的 Wake→REM 直接转换、过度碎片化），从而系统性偏置下游 sleep-architecture endpoints（total sleep time、REM latency、sleep efficiency、bout-duration statistics）。
- **Method / innovations:** **StageGuard** 是 plug-and-play、backbone-agnostic 的 structured-inference 框架：(1) training 时加入 differentiable **soft transition penalty** 抑制罕见转换；(2) inference 用 **semi-Markov constrained decoder** + duration-augmented state space 联合约束 transition penalty 与 minimum bout durations；不同于硬禁止，当 emission evidence 极强时仍允许 rare transition，以保留病理事件。
- **Comparison:** unconstrained sleep-staging backbones、hard-prohibition 约束；评测 **6 backbones × 4 datasets**，指标 TVR（transition-violation rate）与 FI（fragmentation index）。
- **Results（自报）：** TVR 降至生理合理水平，FI 降低 **56–62%**，classification accuracy 维持或略升；未直接优化的下游睡眠结构统计误差降低 **59–79%**；更忠实恢复专家定义的 subgroup differences（OSA severity、age）方向与效应量（paired Wilcoxon p<0.01）。
- **Link:** https://arxiv.org/abs/2607.23284

### CVPR 2026

#### 11. SAR2Net: Learning Spatially Anchored Representations for Retrieval-Guided Cross-Stain Alignment
**SAR2Net：为检索引导的跨染色对齐学习空间锚定表示（SJTU + 上海 AI Lab）**

- **Authors:** Tianle Shen, Fang Yan, Xiaofan Zhang
- **Affiliation:** Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory（PDF p.1）
- **Venue:** CVPR 2026（arXiv comment: 10 pages, CVPR 2026；未在 comment 标明 oral/poster）
- **Problem background:** 全切片图像（WSI）跨染色空间对齐对整合 morphology 与 molecular information 至关重要，但极端分辨率、组织碎片化与大幅非线性形变使传统依赖 global pre-alignment 与 spatial consistency 的 registration pipelines 崩溃。
- **Method / innovations:** **SAR2Net** 把跨染色对齐重构为 region-level feature retrieval：学习 pointwise representation，编码查询点到 tissue landmarks 的相对空间关系；给定 landmarks 与任意坐标预测 spatially anchored features，作为形变不变的 topology descriptor；两阶段 retrieval 在全局对齐不可行时建立对应；用模拟坐标 contrastive learning 训练，无需 image-level supervision。
- **Comparison:** 传统/深度 WSI registration 方法（VALIS、RegWSI 等）。
- **Results（自报）：** biopsy-oriented HE-IHC 数据集：SR@0.75 IoU **0.899**（single）/ **0.939**（second），对比 VALIS **0.594**、RegWSI **0.545**；SR@0.85 Dice **0.971/0.974** vs 0.606/0.574；mIoU **0.899**、mDice **0.942**、aw-IoU **0.901**（VALIS 0.635/0.705/0.647；RegWSI 0.691/0.786/0.699）。Code: https://github.com/Shentl/SAR2Net
- **Link:** https://arxiv.org/abs/2610.26217

#### 12. Diverse by Design: Architectural Constraints for Prototype-Based Interpretability
**设计即多样：原型可解释性的架构约束 DAPL（Rochester Institute of Technology）**

- **Authors:** Xinmiao Lin, Matthew Wright
- **Affiliation:** Rochester Institute of Technology（PDF p.1）
- **Venue:** **CVPR 2026 TRUE-V Workshop**（Trustworthy, Robust, Uncertainty-Aware, and Explainable Visual Intelligence and Beyond；workshop，非主会；arXiv comment）
- **Problem background:** Prototype-based neural networks 以 case-based reasoning 提供内建可解释性，但原型易收敛到冗余特征、缺失多样语义部件，且缺乏可量化 interpretability 评测。
- **Method / innovations:** **DAPL（Diversity-Aware Prototype Learning）**：以架构约束而非显式 regularization 强制原型多样性——multi-head self-attention 建立严格 one-to-one attention-to-prototype mapping，使每个 prototype 专精不同视觉特征；引入 foreground-aware training 聚焦语义区域；提出 **Coverage** 与 **Diversity** 两个量化可解释性指标。
- **Comparison:** 既有 prototype-based 方法（含 PixPNet 等）；CUB-200-2011 等数据集。
- **Results（自报）：** CUB-200-2011 上 DAPL + foreground-aware training 达 **81.69%** accuracy，Coverage **0.596**、Diversity **0.427**，在评测 prototype 方法中综合平衡最佳；对比 PixPNet Diversity 最高 0.450 但 Coverage 仅 0.250。Code: https://github.com/xinmiaolin/DAPL
- **Link:** https://arxiv.org/abs/2609.27194

### ACL 2026

#### 13. MARS-RA: Rank Aggregation for Credit Assignment via Multimodal Comparisons in Embodied Multi-Agent Cooperation
**MARS-RA：具身多智能体协作中通过多模态比较进行信用分配的秩聚合（Newcastle + Auckland）**

- **Authors:** Dawei Wang, Di Zhao, Xinyuan Liu, Marci Chi Ma, Xiaoyang Liu, Chengming Zhou, Gary Ushaw, Richard Davison
- **Affiliation:** Newcastle University, UK; University of Auckland, New Zealand（PDF p.1）
- **Venue:** **ACL 2026 Main**（arXiv comment: ACL 2026 Main）
- **Problem background:** 合作多智能体 RL 中 credit assignment 困难，尤其具身 AI 场景反馈稀疏/延迟且活跃 agent 数量动态变化；绝对贡献估计易受噪声与参与变化影响。
- **Method / innovations:** **MARS-RA** 把 credit assignment 重构为 **rank aggregation**：用 large multimodal models 对 agent 贡献做成对比较（win/loss/tie），从绝对估计转为相对估计以抵抗噪声与动态参与；将比较结果转为 contribution scores 用于 potential-based reward shaping；给出 convergence/robustness 理论，并说明 Shapley values 可作解释性参照。
- **Comparison:** 多智能体信用分配/奖励塑形基线；不同任务类型（含 Pass Gate 与真实世界部署）。
- **Results（自报）：** Pass Gate 任务训练后成功率 **>67%**；Qwen3-VL 8B 的 pairwise comparison accuracy **71%**；真实世界部署 **25** 次试验 **16** 次成功，成功率 **64%**。
- **Link:** https://arxiv.org/abs/2607.27967

#### 14. Diagnose, Then Repair: A Two-Stage MQM-Guided Post-Editing Framework for Domain-Specific Machine Translation
**先诊断后修复：面向领域机器翻译的两阶段 MQM 引导译后编辑框架（Amazon）**

- **Authors:** Ji Hun Wang, Siyu Wu
- **Affiliation:** Amazon（PDF p.1）— **Amazon**
- **Venue:** **ACL 2026 Industry Track**（arXiv comment: Accepted to the ACL 2026 Industry Track and presented at ACL 2026）
- **Problem background:** LLM-based MT evaluation 已接近人类判断，但实践上仍只是诊断信号，难以在真实生产 constraint（固定 compute/latency、不能频繁重训）下直接转化为质量提升；one-stage "judge-and-refine" 容易 paraphrastic drift 且可控性弱。
- **Method / innovations:** 两阶段 evaluator-guided automatic post-editing：**retrieval-augmented LLM evaluator** 在 explicit edit contract 下输出 structured span-level MQM diagnoses；独立 **LLM post-editor** 只针对这些 diagnoses 做 minimal edits。evaluator/editor 职责分离提高可控性、减少不必要改写；加 RAG 领域 exemplar 的 P3 配置进一步提升。
- **Comparison:** no post-edit；one-stage judge-and-refine 基线（P3）；3 种 evaluator prompt 设计 P1/P2/P3；7 个 LLM、3 家 provider、7 种语言。
- **Results（自报）：** EN→DE 两阶段 P3：COMET-22 **89.93（+3.54）**、COMETKiwi **84.50（+1.84）**，明显高于 one-stage P3 的 89.38（+2.99）/82.84（+0.18）；EN→CN：90.80（+3.04）/83.19（+1.59） vs one-stage 88.70（+0.94）/79.57（−2.03）。Evaluator error spans/severity 与 human MQM 及 human editor preference 强一致。
- **Link:** https://arxiv.org/abs/2609.22793

### EMNLP 2025

#### 15. Thinking with DistilQwen: A Tale of Four Distilled Reasoning and Reward Model Series
**用 DistilQwen 思考：四个蒸馏推理与奖励模型系列的叙事（SJTU + 阿里云）**

- **Authors:** Wenrui Cai, Chengyu Wang, Junbing Yan, Jun Huang, Xiangzhong Fang
- **Affiliation:** Shanghai Jiao Tong University; Alibaba Cloud Computing（PDF p.1）— **Alibaba Cloud**
- **Venue:** **EMNLP 2025 Industry Track**（arXiv comment: emnlp 2025 industry track）
- **Problem background:** 工业落地需要小而高效的 reasoning models，在推理性能与推理速度之间平衡；通用蒸馏难满足不同场景对 slow/adaptive thinking 及 reward model 的需求。
- **Method / innovations:** 扩展 DistilQwen 家族（从 Qwen 初始化），提出四个面向工业的模型系列：(1) **slow-thinking**（DistilQwen2.5-R1 等，优化高准确率推理）；(2) 两个 **adaptive-thinking** 系列（DistilQwen-ThoughtX / ThoughtY，按输入动态调整 reasoning 策略）；(3) **distilled reward models**（DistilQwen-RVReward / CDReward，支持进一步 RL）；配套 CoT rewriter/verifier、difficulty scorer、可扩展训练/推理并集成 Alibaba Cloud PAI。
- **Comparison:** OpenThinker 等同源 teacher 蒸馏模型；Qwen2.5-Instruct 基座；AIME2024、MATH-500、GPQA Diamond、LiveCodeBench V2 等。
- **Results（自报）：** DistilQwen2.5-7B-R1：AIME2024 **43.3** / MATH-500 **88.4** / GPQA Diamond **42.9** / LiveCodeBench V2 **46.4**（OpenThinker-7B：31.3/83.0/42.4/39.9）；32B-R1：70.0/93.8/62.1/66.0。DistilQwen-ThoughtX-32B：**80.0/92.6/64.0/73.4**（Qwen2.5-32B-Instruct：16.67/81.4/45.5/47.3）；ThoughtX-7B：56.7/90.2/50.0/56.8。adaptive 数据从 >2M CoTs 采样（≥500K 训练集），slow-thinking 约 100K。
- **Link:** https://arxiv.org/abs/2511.01354

#### 16. Proactive Hearing Assistants that Isolate Egocentric Conversations
**主动式助听助手：隔离自我中心视角下的对话（University of Washington）**

- **Authors:** Guilin Hu, Malek Itani, Tuochao Chen, Shyamnath Gollakota
- **Affiliation:** Paul G. Allen School of Computer Science & Engineering, University of Washington（PDF p.1）
- **Venue:** **EMNLP 2025 Main Conference**（arXiv comment: Accepted at EMNLP 2025 Main Conference）
- **Problem background:** 嘈杂多对话场景中的 hearing assistant 需在无显式 prompt 下识别并分离 wearer 的 conversation partners；传统方向性/降噪无法处理对话动态。
- **Method / innovations:** 基于 **egocentric binaural audio**，以 wearer 自身语音为 anchor，利用 turn-taking 行为与 dialogue dynamics 推断 partners 并抑制其他人；为实时 on-device 运行设计 dual-model architecture：轻量 streaming model 每 **12.5 ms** 运行做低延迟 partner extraction，较慢模型低频运行捕捉长程对话动态。
- **Comparison:** 既有只做降噪/背景压低的方法（如 Apple Conversation Awareness 仅检测 wearer speech 降背景，不做 speaker separation/conversation tracking）。
- **Results（自报）：** 真实 2/3-speaker 对话测试集（binaural egocentric hardware，11 位参与者、共 **6.8 小时**）：in-distribution 与真实场景识别 partner 准确率 **80–92%**、confusion rate **1.5–2.2%**；伙伴语音质量提升 **7.22–11.95 dB（SISDRi）**；在 embedded/mobile 设备实时运行。
- **Link:** https://arxiv.org/abs/2511.11473

### SIGIR 2026

#### 17. Lost in the Evidence? Reproducing Document Position and Context Size Effects in RAG
**迷失在证据中？复现 RAG 中的文档位置与上下文长度效应（Universidade da Coruña IRLab/CITIC）**

- **Authors:** Jorge Gabín, Anxo Perez, Javier Parapar
- **Affiliation:** IRLab, CITIC, Universidade da Coruña; Linknovate Science（PDF p.1）
- **Venue:** SIGIR 2026（arXiv comment: Accepted at SIGIR 2026；PDF footer SIGIR '26, July 20–24, Melbourne）
- **Problem background:** RAG 把 retrieved documents 拼入上下文，document ordering 与 context size 是关键但结论冲突的设计选择；既有 "lost in the middle" 等位置效应在跨模型/数据集/评测协议下难复现。
- **Method / innovations:** 系统性 reproducibility study：先证明 **topic sampling** 是主要方差源（小 topic set 会掩盖/夸大 ordering effect），给出 repeated subset sampling 的 calibration procedure 选稳定 topic 数；固定 topic 后复现并扩展位置敏感性实验；再研究更现实的 retriever-mediated RAG（非 oracle gold docs）；复检近期 industry study 的 topic coverage/LLM-judge 口径差异；分析 BM25 vs reranking、order/context size 与 retrieval quality、model family/scale 的交互。
- **Comparison:** 既有 lost-in-the-middle / order-robustness / context-size 论文与 industry study。
- **Results（自报）：** 主要结论为定性/方法学：现代 LLM 在受控 positional sweep 下性能对位置近乎平坦；topic sampling 足以翻转结论；更强 retrieval（BM25+E5 reranking）偏好更短上下文且降低 order sensitivity；弱检索（BM25）下 reverse ordering 在高 k 时更有益；较大模型对 topic size 更稳定。**摘要未列统一提升点数**；metric 为 F1-token，代码与配置开源。
- **Link:** https://arxiv.org/abs/2605.27105

#### 18. Uniboost: Global Coordination with Value Alignment for Fair and Efficient Traffic Allocation
**Uniboost：公平高效流量分配的全局协调与价值对齐（Alibaba Taobao & Tmall）**

- **Authors:** Ge Fan, Nan Zhao, Kai Meng, Cong Luo, Yang Fu, Huiping Chu, Jialin Liu, Yuning Jiang, Bo Zheng
- **Affiliation:** Taobao & Tmall Group of Alibaba（PDF p.1）— **Alibaba**
- **Venue:** SIGIR 2026（arXiv comment: accepted by SIGIR 2026）
- **Problem background:** 推荐系统 blending/re-ranking 阶段需跨多业务目标分配流量；现有方法存在 coupled allocation plans、score inflation、interpretability 差等问题。
- **Method / innovations:** **Uniboost** 统一 traffic allocation framework：(1) **posterior value alignment** 将抽象模型分数校准到具有明确业务语义的 anchor metric，提升可解释性；(2) **independent linear boosting** 解耦复杂加权方案，精确归因每个 plan 的贡献；(3) 在线 serving pipeline 毫秒级完成 blending，并保留 PID-based ad 调控机制（w_ad=0 时与原 PID 一致）。
- **Comparison:** 原线上 blending/PID 方案；大规模在线 A/B tests + 离线归因分析。
- **Results（自报）：** 在线 A/B 全量指标：VV **+1.69%**、Valued VV **+3.07%**、Duration **+0.65%**、Valued Score **+2.54%**；Treatment 组 ad weighting scores 降低 **92.21%**、organic video weighting scores 降低 **95.81%** 且各内容类别曝光份额稳定；移除 Plan-A 后 VV +0.95%、Valued VV +2.83%、Duration +3.49%、Valued Score +4.13%。提出 "Effective Completion Score" 作为可靠 anchor post-metric。
- **Link:** https://arxiv.org/abs/2605.26424

### WWW 2026

#### 19. Off-Policy Learning with Limited Supply
**有限供给下的离策略学习 OPLS（Keio + 东工大 + Meiji + Yale + LY Corp）**

- **Authors:** Koichi Tanaka, Ren Kishimoto, Bushun Kawagishi, Yusuke Narita, Yasuo Yamamoto, Nobuyuki Shimizu, Yuta Saito
- **Affiliation:** Keio University; Institute of Science Tokyo; Meiji University; Yale University; LY Corporation; Hanjuku-kaso, Co., Ltd.（PDF p.1）— **LY Corporation**
- **Venue:** WWW 2026（arXiv comment: Published as a conference paper at WWW 2026）
- **Problem background:** Contextual bandits 的 off-policy learning（OPL）常用于推荐与在线广告，但通常假设 item 可无限选择；现实中 coupon 预算/库存限制（limited supply）下，贪心选当前 expected reward 最高 item 会过早耗尽库存，使原本无约束最优的 OPL 方法次优。
- **Method / innovations:** 理论分析证明 conventional greedy OPL 在有限供给下可能无法最大化 policy performance，且更优 policy 必然存在；提出 **OPLS**：不再按 expected reward 绝对最高选 item，而按 **relative reward gap**（用户对 item 的 expected reward 减去该 item 在全体用户上的平均 expected reward）选择，优先把有限供给分配给相对收益更高的用户；不需额外计算成本；可在 naive/estimated sold-action 计数下工作。
- **Comparison:** model-based greedy OPL 等现有 OPL 方法；synthetic 数据与真实 KuaiRec 数据集；不同 initial supply / supply cap / estimation noise。
- **Results（自报）：** 摘要为「OPLS 在 synthetic 与 real-world 数据上优于现有 OPL 方法」；**摘要未列具体提升点数**。全文在 KuaiRec（1,411 users、3,327 items，近 100% 密度）与合成实验中显示供给越紧增益越明显，且对 estimation noise 更稳健。
- **Link:** https://arxiv.org/abs/2603.18702

#### 20. S2CDR: Smoothing-Sharpening Process Model for Cross-Domain Recommendation
**S2CDR：跨域推荐的平滑-锐化过程模型（中科院信工所 + UCAS + Alibaba）**

- **Authors:** Xiaodong Li, Juwei Yue, Xinghua Zhang, Jiawei Sheng, Wenyuan Zhang, Taoyu Su, Zefeng Zhang, Tingwen Liu
- **Affiliation:** Institute of Information Engineering, Chinese Academy of Sciences; School of Cyber Security, UCAS; Alibaba Group（PDF p.1）— **Alibaba Group 共同机构**
- **Venue:** WWW 2026（arXiv comment: accepted by WWW 2026；PDF footer WWW '26, April 13–17, Dubai）
- **Problem background:** Cross-domain recommendation（CDR）缓解 user cold-start；近期 diffusion-based CDR 只处理 user-item interactions，忽略 source/target 域 item 间相关性，且 forward process 的高斯噪声损害用户个性化偏好，跨域迁移困难。
- **Method / innovations:** **S2CDR** 提出 corruption-recovery 范式，用 **ODEs** 求解：(1) **smoothing process** 以 noise-free 方式把两域 user-item / item-item 交互矩阵平滑为 preference signals，并用 **heat equation on item-item similarity graph** 建模跨域 item 相关性，按 GSP 理论构造低通滤波器滤除高频噪声；(2) **sharpening process** 迭代锐化恢复 cold-start 用户未知交互；**training-free**。
- **Comparison:** diffusion-based CDR 与其它 SOTA CDR 方法；3 个真实 CDR 场景（含 6 个 cross-domain pairs）。
- **Results（自报）：** 无需训练，相对先前 SOTA 在 6 个 cross-domain pairs 上平均相对提升 **HR +7.07%**、**NDCG +7.42%**；消融显示过滤噪声与 item-item 相似度跨域迁移有效。
- **Link:** https://arxiv.org/abs/2603.02725

### CIKM 2025

#### 21. SQuAI: Scientific Question-Answering with Multi-Agent Retrieval-Augmented Generation
**SQuAI：多智能体检索增强生成的科学问答（TU Dresden + ScaDS.AI）**

- **Authors:** Ines Besrour, Jingbo He, Tobias Schreieder, Michael Färber
- **Affiliation:** TU Dresden; ScaDS.AI, Dresden, Germany（PDF p.1）
- **Venue:** CIKM 2025（arXiv comment: Accepted at CIKM 2025）
- **Problem background:** 学术领域 RAG 需处理复杂 open-domain questions，要求准确答案、显式 claims 与 citations、跨数百万科学文献检索；现有 RAG 在证据组织与可追溯性上不足。
- **Method / innovations:** **SQuAI** 基于 arXiv.org **>2.3M** full-text papers 的可扩展可信 multi-agent RAG：4 个协作 agent 分别拆解问题为 sub-questions、用 hybrid sparse-dense retrieval 检索证据、adaptive document filtering 提升 contextual relevance、最终合成带 in-line citations 与 source supporting sentences 的答案；提供 web 系统（https://squai.scads.ai/）。
- **Comparison:** 标准 RAG（无 multi-agent orchestration/query decomposition）。
- **Results（自报）：** faithfulness、answer relevance、contextual relevance 综合较 strong RAG baseline 提升最高 **+0.088（12%）**；abstract-only 设置增益 +0.068~+0.088，full-text +0.016~+0.071；faithfulness 在所有配置 >0.95；发布 **1,000** 条 scientific QA-evidence triplets benchmark。
- **Link:** https://arxiv.org/abs/2510.15682

#### 22. Improving Product Search Relevance with EAR-MP: A Solution for the CIKM 2025 AnalytiCup
**用 EAR-MP 提升商品搜索相关性：CIKM 2025 AnalytiCup 方案（Kangwon + Chonnam + Hiroshima）**

- **Authors:** JaeEun Lim, Soomin Kim, Jaeyong Seo, Iori Ono, Qimu Ran, Jae-woong Lee
- **Affiliation:** Kangwon National University; Chonnam National University; Hiroshima University（PDF p.1）
- **Venue:** **CIKM 2025 AnalytiCup** 参赛方案（标题/摘要口径；arXiv comment 为空，PDF 未另标 proceedings track）
- **Problem background:** 多语言电商搜索受语言多样性与 UGC query 噪声困扰；CIKM 2025 AnalytiCup 设 Query–Category（QC）与 Query–Item（QI）两个相关性任务，计算资源受限。
- **Method / innovations:** 先把多语言数据全部翻译为英文并做 extensive data cleaning/normalization；模型基于 **DeBERTa-v3-large**，结合 label smoothing、self-distillation、dropout；任务定制：QC 用 **hierarchical token injection**，QI 用 **hybrid scoring mechanism**。
- **Comparison:** 同类参赛方案/基线（constrained compute 条件下）。
- **Results（自报）：** F1 达 QC **0.8796**、QI **0.8744**；消融强调系统化预处理与 tailored training strategy 的作用。
- **Link:** https://arxiv.org/abs/2510.23018

### RecSys 2025

#### 23. Not Just What, But When: Integrating Irregular Intervals to LLM for Sequential Recommendation
**不只看买什么，还要看何时：把不规则时间间隔融入 LLM 的序列推荐 IntervalLLM（Sony Group）**

- **Authors:** Wei-Wei Du, Takuma Udagawa, Kei Tateno
- **Affiliation:** Sony Group Corporation, Tokyo（PDF p.1）— **Sony Group**
- **Venue:** **RecSys 2025 Short Paper Track**（arXiv comment: Accepted by RecSys 2025 short paper track）
- **Problem background:** 序列推荐现有方法聚焦 item sequence，常忽略或假设 item 间时间间隔 static；但动态 interval 能刻画用户驻留模式，即便 item history 相同的不同用户也可由 interval 区分；cold-start 也需从 interval 视角补充。
- **Method / innovations:** **IntervalLLM** 把 interval 信息融入 LLM，提出 **interval-infused attention（IIA）** 联合建模 items 与 intervals；并新增 **interval perspective** 的 warm/cold 评测视角，与 user/item 视角并列。
- **Comparison:** 传统 baselines（GRU4Rec、SASRec、TiSASRec）与 LLM-based baselines（LLaMA、LLaRA）；3 个 benchmark。
- **Results（自报）：** 平均提升 **4.4%**，在用户/物品/时间间隔三类 warm/cold 视角下均最佳。Video Games HR@1 **61.7%**（LLaMA 56.0%，LLaMA+Interval 56.3%）；CDs **55.4%**、Books **61.9%**；消融显示 IntervalEMB 与 IIA 均有贡献（61.7 vs 56.0）。并发现 interval 视角 cold 场景性能下降最显著。Code: https://github.com/sony/ds-research-code/tree/master/recsys25-IntervalLLM
- **Link:** https://arxiv.org/abs/2507.23209

#### 24. Correcting the LogQ Correction: Revisiting Sampled Softmax for Large-Scale Retrieval
**修正 LogQ Correction：重新审视大规模检索中的采样 Softmax（Yandex）**

- **Authors:** Kirill Khrylchenko, Vladimir Baikalov, Sergei Makeev, Artem Matveev, Sergei Liamaev
- **Affiliation:** Yandex, Moscow, Russia（PDF p.1）— **Yandex**
- **Venue:** RecSys 2025（arXiv comment: Accepted at ACM RecSys 2025；PDF RecSys '25, Prague）
- **Problem background:** Two-tower retrieval 常对全 catalog 做 softmax，但 web-scale 下不可行，industry 常用 in-batch negatives 的 sampled softmax；这会给高频/popular item 带来 bias，常用 **logQ correction** 调整 logits 缓解但未完全消除。
- **Method / innovations:** 重新推导 logQ correction，指出既有推导忽略关键细节：**positive item 不是 Monte Carlo sampled，而是以概率 1 始终存在**；据此提出 refined correction formula，并得到可解释 sample weight —— 当前参数下 misclassification probability（1−Pθ(p|u)），用 stop-gradient 不通过该权重反传；适配公共序列推荐 benchmark 与工业 two-tower。
- **Comparison:** no correction、standard logQ correction、gBCE、gSASRec 等；MovieLens-1M、Steam 与生产数据（>300B user-item interactions，一年，大型音乐流媒体平台）。
- **Results（自报）：** 公共与私有数据上相对 standard logQ correction 一致提升；工业生产设置（Table 2）Recall@1000 consumption **0.4616** vs standard **0.4308** vs no correction **0.3133**；engagement **0.4345** vs 0.4036 vs 0.2992；k 越大优势越明显（k=10 时与 uncorrected 持平，standard 略高）。
- **Link:** https://arxiv.org/abs/2507.09331

---

## 二、一般近期论文（General Recent arXiv）

### 生成模型 / 视频与 3D

#### 25. SURROUND: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning
**SURROUND：稀疏视角下相机可控的 360° 视频生成（CMU + Meta Reality Labs）**

- **Authors:** Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman
- **Affiliation:** Carnegie Mellon University; Meta Reality Labs（PDF p.1）— **Meta Reality Labs**
- **Venue:** 一般近期 arXiv（2026-12-14 提交；project page: https://facebookresearch.github.io/surround/）
- **Problem background:** 从少量 perspective images 生成 camera-controllable 360° video 可支持沉浸式场景探索；现有 NVS 方法结合 3D 重建与 video diffusion priors 但只生成窄视场 perspective video；现有 360° 生成模型只做 panoramic outpainting 或要求输入 panorama，无法使用多张无序 perspective images。
- **Method / innovations:** **SURROUND** 在预训练 video diffusion model（Cosmos 3 Nano，1920×960，81 frames）上微调：从输入视角重建 3D point cloud，沿用户定义 6-DoF camera path 渲染 equirectangular panorama；condition 用 point-cloud renders（而非 Plücker rays）以更准 camera control、少 post-training；再把输入 perspective images 作为 context 补细节。因 360° frame 含全场景，可作天然 memory，用固定大小 cache 保持长视频一致性；另蒸馏为 few-step autoregressive generator 流式生成至 **6.8 fps**。
- **Comparison:** perspective NVS 方法与 perspective 版自身；现有 360° generative methods；生成视频再用于 3D Gaussian Splatting 重建对比。
- **Results（自报）：** 在 Replica 上 linear paths PSNR **+0.8 dB** / LPIPS **0.030** 优于最佳基线，转弯 ≤135° 时 **+1.5 dB** / **0.065**；COLMAP 对生成视频帧注册率 **100%**（OmniRoam 96.5%）；长视频 1920×960 至 **6.8 fps**；生成的 360° video 可重建出比 perspective 方法更好的 3DGS。
- **Link:** https://arxiv.org/abs/2612.22924

#### 26. KernelFuser: Automating Kernel Fusion with LLM Agents
**KernelFuser：用 LLM Agents 自动做 GPU Kernel Fusion（Ohio State + Meta）**

- **Authors:** Wenbin Wang, Junqing Zhou, Ethan Che, Jason Ansel, Max Leung, Jia Liu, Menglu Yu
- **Affiliation:** The Ohio State University; Meta（PDF p.1）— **Meta**
- **Venue:** 一般近期 arXiv（2026-12-14 提交）
- **Problem background:** Kernel fusion 把 memory-bound operators 合并进相邻 GEMM/attention kernel，使中间 tensor 留片上；目前仍按模型与 GPU 手写。让 LLM agents 写 fused kernel 有两大风险：output 正确仍可能改变训练时的 parameter updates；正确 kernel 也可能输给最快 unfused 实现。
- **Method / innovations:** **KernelFuser** 在 PyTorch module 的 forward/backward graph 上规划 fusion，由 LLM agents 写 kernel；设置 **fixed gates**：只有证明保持每个 parameter update 不变且快于最快 unfused 实现才接纳。写 kernel 前用 **cost model** 预测 fusion 是否划算：比较被移除 kernel 的时间与加到 GEMM/attention kernel 的时间（跨模型）。
- **Comparison:** 最快 unfused 实现；手写 fused kernel；在工业 ranking model（B200 GPU）与开源 LLM 配置上验证。
- **Results（自报）：** 若干生成 kernel 使工业 ranking model 在 **B200 GPU** 上训练吞吐提升 **>10%**；开源 LLM 上 gates 在 **142/216** 个 H200 配置接纳 fused attention kernel，在 **57/78** 个有效 A800 配置接纳 agent 写的 decode steps。
- **Link:** https://arxiv.org/abs/2612.21258

#### 27. NeMo Safe Synthesizer: Multimodal Synthetic Time Series Generation for Sensitive Data
**NeMo Safe Synthesizer：面向敏感数据的多模态合成时间序列生成（NVIDIA）**

- **Authors:** Sean T. Yang, Nina Xu, Marjan Emadi, Alexa Haushalter, Aaron Gonzales, Matthew Kornfield, Kendrick Boyd, Maarten Van Segbroeck
- **Affiliation:** NVIDIA Corporation（PDF p.1）— **NVIDIA**
- **Venue:** 一般近期 arXiv（2026-12-14 提交；open-source: https://github.com/NVIDIA-NeMo/Safe-Synthesizer）
- **Problem background:** 同时含 structured events 与自然语言文本的 sequential datasets 支持工业 forecasting、workflow modeling、agentic AI，但敏感内容阻碍复用；需在统一 schema 下生成有序 mixed-type records 并保留 within-entity order，且支持客户自管环境训练/生成。
- **Method / innovations:** **NeMo Safe Synthesizer** 开源库：联合建模 numeric、categorical、free-form text 字段，保持 entity 内顺序；客户数据敏感故真实案例/结果保密，使用两个公开数据集证明技术性能与 workflow：**TimeMMD** 评 forecasting utility，**ABCD** 评把 sensitive sequential data 转为 synthetic training data 用于下游模型；提供 privacy audit 与 model sweep。
- **Comparison:** synthetic-data utility baselines（TimeMMD 多 domain-region series ×3 forecasters）；numeric-only 消融；仅真实/混合数据训练。
- **Results（自报）：** TimeMMD 上 Safe Synthesizer 在 **9/10** domain-region series、全部 3 个 forecaster 上取得最佳 synthetic-data utility；mixed-type 生成在 **9** 个 series、每个 forecaster 上优于 numeric-only。ABCD 上仅用 synthetic conversations 训练的模型保留 **90.4%** combined downstream utility；无完整训练对话 exact replay；targeted synthetic enrichment 在 **12/12** action-state-tracking 与 **11/12** cascading-dialogue 条件下提升 downstream utility。
- **Link:** https://arxiv.org/abs/2612.23422

#### 28. SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation
**SEE-Attn：面向 MiniMax-H3 视频生成的简单高效 Attention（SJTU + Huawei 等）**

- **Authors:** Yunfeng Wu, Liwei Xu, Jun Sun, Liang Dong, Jinxi Li, Zijun Huang, Junyu Yu, Jing Wang, Lan Wangli, Songhua Liu
- **Affiliation:** Shanghai Jiao Tong University; The University of Hong Kong; Nanjing University; Carnegie Mellon University; Huawei Technologies Ltd.; University of Southern California（PDF p.1）— **Huawei 共同机构**
- **Venue:** 一般近期 arXiv（2026-12-14 提交）
- **Problem background:** Video diffusion models (VDMs) 在长 spatiotemporal sequence 上 attention 二次成本高；sparse attention 可降成本，但高效实现依赖专用 kernel，跨硬件后端迁移困难。
- **Method / innovations:** **SEE-Attn** 用常规矩阵运算与标准 attention interface 实现专用 linear + sparse attention：(1) linear branch 引入 **power-enhanced feature mapping**，理论上增强强正特征交互对 query-key similarity 的相对贡献；(2) 保留重要局部时空区域的 within-window exact attention；(3) 按 head 的 spatial/temporal sensitivity 分组并设计不同 window partitioning；(4) temporal heads 用 **block-wise window shift schedule** 缓解 grid artifact，无需后端专用 kernel。
- **Comparison:** 近期 sparse/efficient attention SOTA；MiniMax-H3 等；NVIDIA A100 GPU 与 Ascend 910B3 NPU 单 block latency 对比。
- **Results（自报）：** VBench 上 overall generation quality 超过近期 SOTA，并在 A100 / Ascend 910B3 上取得最低单 block latency；相对 MiniMax-H3，在 1344×768、**124/345 frames** 下 GPU（A100）加速 **1.7×/2.2×**，NPU（910B3）加速 **1.2×/2.3×**。LoRA 在 8×Ascend 910B 训练 2,000 步。
- **Link:** https://arxiv.org/abs/2612.22110

### Agent 训练 / 记忆 / 推理基础设施

#### 29. PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning
**PACE：基于执行反馈与进度感知课程的 Agentic RL（Alibaba Qwen 团队）**

- **Authors:** Hongyu Wang, Li Wang, Zhechen He, Haotian Zhou, Haoxuan Ma, Haoran Xu, Huiming Wang, Lei Lv, Feng Hong, Mengyu Zhou, Dexin Wang, Ruihui Li, Xiaoxi Jiang, Guanjun Jiang
- **Affiliation:** Qwen Large Model Application Team, Alibaba; Hunan University; Lanzhou University; Shanghai Jiao Tong University; Nanjing University; Zhejiang University（PDF p.1）— **Alibaba**
- **Venue:** 一般近期 arXiv（2026-12-14 提交）
- **Problem background:** LLM agents 的 RL 因反复模型生成与环境交互而昂贵；从历史 pre-error contexts 做 partial rollouts 可复用前缀、集中在失败附近探索，但如何按 failure modes 的学习进度分配、并随 policy 演化更新历史上下文相关性未被解决。
- **Method / innovations:** **PACE（Progress-Aware Curriculum from Execution Feedback）** 结合：(1) **hierarchical curriculum scheduling**：按 task type / diagnosed error type 维护 pre-error context pool，优先近期 error incidence 降幅大的类别；(2) **skill-conditioned on-policy self-distillation** 与 error-incidence-weighted policy updates；(3) 类内优先 prefix policy drift 小、近期复用少、预测熵差大的上下文；用 fresh partial + full-task rollouts 联合学习 outcome advantages 与 skill-derived token-level advantages，全任务 rollout 刷新 error 统计与 context pool。
- **Comparison:** ALFWorld、WebShop、Search-based QA 上的 baselines（Vanilla、Skill-SD、OPID、SkillRise 等）；Qwen3-1.7B 与 Qwen3-4B 两规模。
- **Results（自报）：** 4B ALFWorld success **92.15%**，超过最强基线 Skill-SD **+7.30 p.p.**、OPID **+8.76 p.p.**；1.7B ALFWorld 超 SkillRise **+0.92 p.p.**；Search 相对 OPID 提升 **+5.63 / +4.72 p.p.**（1.7B/4B）；WebShop 两规模 score 领先、4B success 领先；1.7B WebShop 上 OPID success 57.81% 高于 PACE 53.91%，但 PACE graded score 更高。
- **Link:** https://arxiv.org/abs/2612.23090

#### 30. MemForage: Learning to Forage in Structured Memory via Reinforcement Learning
**MemForage：通过 RL 学会在结构化记忆中觅食（Zhejiang + Alibaba Taobao/Tmall）**

- **Authors:** Naen Xu, Wanqing Cui, Yibo Hu, Shixin Hong, Hengyu An, Meiguang Jin, Junfeng Ma, Chunyi Zhou, Yuyuan Li, Tianyu Du
- **Affiliation:** Zhejiang University; Taobao & Tmall Group of Alibaba; Hangzhou Dianzi University（PDF p.1）— **Alibaba Taobao/Tmall**
- **Venue:** 一般近期 arXiv（2026-12-15 提交；arXiv comment: **AAAI 2027**，下届会议，不属本轮目标会议组）
- **Problem background:** 长程对话 QA 需追踪数千轮信息；external memory 方法有三大限制：compression-based memory 丢弃 retrieval-critical context；固定单轮访问策略无法适应问题复杂度；稀疏 terminal reward 无法区分有效与冗余检索步骤。
- **Method / innovations:** **MemForage** 端到端 7B agent，经 RL 学习自适应多轮 foraging：(1) hierarchical episodic memory 保留对话、不做破坏性压缩；(2) multi-turn adaptive foraging agent 按问题复杂度调整 search depth；(3) reward shaping 含 **abstention penalty、redundancy penalty、consolidation bonus**，为每步检索提供细粒度 credit assignment。
- **Comparison:** 长程对话 QA 的 memory/RAG 与最强 baseline；LoCoMo benchmark、LongMemEval zero-shot transfer。
- **Results（自报）：** LoCoMo 上 7B MemForage 达 SOTA，相对最强 baseline **F1 +4.84**、**accuracy +2.76** points；学到的策略 zero-shot 迁移到 LongMemEval。
- **Link:** https://arxiv.org/abs/2612.23512

### Agent 安全 / Benchmark / 架构评测

#### 31. Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic
**守护 Agent 间对话：实时 Agent-to-Agent 流量的安全 Guard 与多标签 Benchmark（Salesforce AI Research）**

- **Authors:** Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats, Onkar Thorat, Yixin Mao, Silvio Savarese, Shafiq Joty, Chien-Sheng Wu
- **Affiliation:** Salesforce AI Research（PDF p.1）— **Salesforce AI Research**
- **Venue:** 一般近期 arXiv（2026-12-14 提交）
- **Problem background:** Agents 越来越多跨组织边界协商、委派、交易，风险超越传统 content safety；现有 guard 只对孤立消息按固定 harm taxonomy 判违规，忽略 session context 与 tenant-specific policy。
- **Method / innovations:** 提出 **A2X-MultiLabel** 多标签 benchmark（**782** 个 synthetic agent-to-agent sessions、**10,495** hops、**168,106** scored hop-check pairs，覆盖 privacy、behavioral integrity、coordination failures）；以及 **A2X-Semantic-Guard** 系列：在 session context 中评估每条消息，基于 Gemma 4 E4B/12B/31B 的 branched architecture 支持独立可编辑策略（tenant 可改单条 check policy 而不重训）。
- **Comparison:** hosted general-purpose decision model；guard 变体/backbone 规模对比（E4B/12B/31B；B-SH/B-PC/MH）。
- **Results（自报）：** 最佳 guards 的 micro F1 超过 hosted general-purpose decision model **2× 以上**，在可比 message-level detection rate 下 false alarms 少 **>20×**；31B 模型 micro F1 **67.8–69.0**，高于全部 E4B/12B（60.8–64.9）；precision 68.5–75.3，recall 为增益主要来源；单 GPU 可部署。
- **Link:** https://arxiv.org/abs/2612.23324

#### 32. Evaluating AI Agents on Open-Ended Computer Architecture Design
**评估 AI Agents 在开放式计算机体系结构设计上的能力：ArchEval-Bench（Harvard 等 + Google）**

- **Authors:** Chenyu Wang, Zishen Wan, Andrew Cheng, Minxing Chu, Steven Dillmann, Haebin Do, Varun Gohil, Haiyue Ma, Jeffrey Ma, Shvetank Prakash, Zhenting Qi, Jiahe Shi, Genhao Zhang, Yichong Zhang, Yiwei Zhao, David Brooks, Gu-Yeon Wei, Abraham Gonzalez, Akanksha Jain, Parthasarathy Ranganathan, Yilun Du, Vijay Janapa Reddi
- **Affiliation:** Harvard University; Columbia University; Brown University; Stanford University; Massachusetts Institute of Technology; Princeton University; Indiana University Bloomington; Google（PDF p.1）— **Google 共同机构**
- **Venue:** 一般近期 arXiv（2026-12-13 提交；project: https://comp-archeval.org）
- **Problem background:** AI agents 正改变软件工程，但 architecture design 更难：设计必须在 simulation 中击败强已有设计且需 domain expertise；评测面临训练集泄露、agents 利用 evaluation loophole、每题工程量大三挑战。
- **Method / innovations:** 提出 **ArchEval Infrastructure**（任务作者指定设计任务的工具）；由计算机体系结构 PhD students 构建 **ArchEval-Bench**：**15** 个任务、**10** 个 architecture areas，多数同时对比 published baselines 与 agents 未见过的 **improved baselines**；自动化检查堵漏洞；评测 **6** 个 off-the-shelf coding agents。
- **Comparison:** published baselines 与 improved baselines；6 个现成 coding agents。
- **Results（自报）：** 关键发现：today's agents「better coders than architects」——多数 run 产出正确设计，并在最高 **2/3** 的 run 击败 published baselines，但**没有任何 agent 在超过一半 run** 击败 improved baselines；AI 辅助让小团队可构建严格 benchmark（agents 完成大部分工程），建议人类保留 design 主导权。无抽象 headline 性能点数。
- **Link:** https://arxiv.org/abs/2612.21142

#### 33. RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement
**RSI-Audit：测量前沿 Agents 审计 RL 环境的能力（Scalable Worlds + NVIDIA 等）**

- **Authors:** Zhengyan Shi, Yixuan Su, Anqing Zheng, Billy Porter, Jeonghye Kim, Yao Lu, Hyunwoo Kim, Qiang Zhang, Xingdi Yuan
- **Affiliation:** Scalable Worlds; University of Colorado Boulder; KAIST; University College London; NVIDIA（PDF p.1）— **NVIDIA 共同机构**
- **Venue:** 一般近期 arXiv（2026-12-14 提交；Technical Report）
- **Problem background:** 自动 evaluation 与 RL reward 推动 recursive self-improvement（RSI），但 LLM 生成 benchmark/RL 环境快于人工验证；flawed environments 会扭曲 evaluation signal 与 RL training rewards，亟需衡量 agent 自主审计能力。
- **Method / innovations:** **RSI-Audit**：整理 **40** 个 long-horizon software engineering environments，grader rejection 可由 code execution 验证；要求 LLM agent 输出 exact set of **unfair tests**（在 reference solution 下通过、却错误拒绝其他 valid solutions 的 test）；每个 unfair-test 标签都有具体 valid solution 支撑，不依赖 LLM-judge prompt 或 cross-model voting。
- **Comparison:** **26** 个 frontier LLM + 各自 agent harness；always-empty baseline。
- **Results（自报）：** Claude Fable 5.2 (max) 最高 **57.5% Pass@1**，成本 **$111/audit**（**1.27M** output tokens）；Claude Opus 5.5 (max)、Gemini 4 Neon (xhigh)、Gemini 4 Carbon (high) 为 **45.0%/45.0%/43.3% Pass@1**（Pass@3 60.0%/52.5%/52.5%）；7 个模型 23.3–30.0%，15 个模型 10.8–22.5%，empty baseline 15.0%。结论：今日 frontier coding LLM 仍非可靠环境审计员。
- **Link:** https://arxiv.org/abs/2612.22670

#### 34. Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading
**Coda：通过无损 KV Cache Offloading 实现高效长上下文 LLM Serving（UIUC + IBM Research）**

- **Authors:** Yikang Yue, Yuqi Xue, Chen Wang, Alaa Youssef, Jian Huang
- **Affiliation:** University of Illinois Urbana-Champaign; IBM Research（PDF p.1）— **IBM Research**
- **Venue:** 一般近期 arXiv（2026-12-14 提交）
- **Problem background:** 长上下文 LLM 推理的 KV cache 随序列增长迅速耗尽 GPU 显存；可把 KV offload 到 host memory（hierarchical KV caching），但 host-GPU 互联带宽是瓶颈。现有系统用 lossy sparsity/quantization 减少加载流量，却显著损害生成质量。
- **Method / innovations:** **Coda** 在 inference engine 中 co-design **self-speculative decoding** 与 hierarchical KV caching：drafting 时只在 GPU 保留小 KV subset 做 sparse attention，verification pass 每次从 host memory 加载一次 full KV，实现 **lossless** offloading。配套：(1) **log-structured KV cache**：GPU 内存组织为 large page-aligned segments 以 coalesced DMA；(2) bandwidth-aware request scheduler：同一 forward pass 混合 drafting 与 verifying 请求，平衡 GPU compute 与 KV fetch time；(3) layer-pipelined KV prefetching 按层隐藏 KV fetch latency。实现于 vLLM。
- **Comparison:** vLLM；SOTA lossless KV offloading 系统；多样 LLM 与长上下文 workload；PCIe H100 NVL 与 NVLink-C2C GH200。
- **Results（自报）：** token generation throughput 相对 vLLM 在 **H100 NVL 提升 1.30×–2.79×**、**GH200 提升 2.16×–3.44×**；比 SOTA lossless KV offloading 系统再高 **23%–48%**。
- **Link:** https://arxiv.org/abs/2612.22688

---

## 三、一行式附录（NEW 且与目标会议/主题相关，未达详细条目门槛）

| arXiv | 标题 | 会议/类别口径 | 一句话（自报，摘要口径） |
|---|---|---|---|
| 2612.20757 | Beyond Uniform Rewards: Shaping Margins at Decision Boundaries for GRPO (MARPO) | 一般 arXiv；MYBank, Ant Group + Tsinghua SIGS | 面向有限标签分类的 RLVR：用 gold 与 top incorrect label 的 length-normalized token likelihood 差构造 margin-aware reward 与 margin-aware curriculum；超过 GRPO 等 baseline，**摘要未列点数**。 |
| 2612.21600 | ChronoServe: High-Throughput Serving for Block-Diffusion LLMs | 一般 arXiv；SJTU/Stevens/Tsinghua/HKUST | 把 block transitions 移出 batch scheduling，GPU 执行 multi-step interval（prompt/denoising co-batching、in-place transitions、GPU state table）；6 个 dLLM 上多 GPU 峰值 throughput 平均 **2.23×** 于 LMDeploy/vLLM，在线 capacity 最高 **3.6×**。 |
| 2612.23532 | CoKV: Accelerating Multi-Agent Serving with KV Page Ownership | 一般 arXiv；University of Washington | Data-parallel ranks 协作管理 KVCache，每页设 owner、跨内存层加载到 NVLink scale-up domain；8×NVIDIA B200 服务 GLM-5.3、真实 coding-agent trace，prefill throughput 最高 **+37%**、p95 TTFT 降低 **5×** vs SGLang HiCache / emulated LMCache。 |
| 2612.22925 | GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors | 一般 arXiv；Carnegie Mellon University | 用 video diffusion transformer（1.3B–14B）替代 DINO encoder 做 sparse-view 3D 重建，scaling 更陡；14B 在 MapAnything published benchmark 上取得最佳 pointmap accuracy，平均 pointmap error 相对 MapAnything(Apache) 降低 **>30%**。 |
| 2612.22564 | 4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling | 一般 arXiv；Tsinghua University | 158 tasks（79 image-conditioned + 79 video-prefix）、7 scene domains、6 task families、**4,233** atomic checks，agent 最长 4 小时构建可编辑 Blender scene；强/弱 agent 能力差距大，contact-rich physical causality 对所有系统最难，最强 agent 也少有无缺陷 world。 |
| 2612.20848 | DIFF-AE: Filling the Detail Gap in Visual Tokenizers with Diffusion Decoding | 一般 arXiv；arXiv comment: **Accepted to AAAI 2027**；Nanjing Univ./Shenzhen Univ./Horizon Robotics/XJTU | 频谱分析指出 KL-VAE 忽视低能量 mid-high-frequency；用 diffusion decoder + t-LPIPS + t-VF 替换解码器；256×256 ImageNet 上 reconstruction fidelity 更优且保持 generation performance，**摘要未列点数**。 |
| 2612.22806 | Operator Language Model: a world model of PDEs with the precision of numerical solvers | 一般 arXiv；Brown University | JEPA 训练 operator latent space，覆盖 **30** PDE families；latent 识别 governing equation，作为 predictor 后由 classical solver corrector 校正，误差从数个百分点降至低至 **$10^{-11}$**，可用于时变方程与未观测 coupled fields。 |
| 2612.23467 | FalseLead: Auditing Research Records for Reliable AI Self-Improvement | 一般 arXiv；机构未在已核验文本中展开（作者含 Xingdi Yuan、Zhengyan Shi 等） | 用真实 LLM 训练项目 records 建 **33** tasks，要求找出误导性 claims 并给证据；6 个系统比较中 Claude Opus 5.5 in Claude Code 单 run 平均找到 **38.9%** reference problems，三 run 合并 recall **53.7%**，18 runs 合并 **84.6%**。 |
| 2612.21573 ↺ | HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation | 一般 arXiv；**↺ 今日 `arxiv-daily` / `arxiv-ai-search` 已收录**；USTC/RUC/Kuaishou | 基于经济习惯形成理论构造 session-level habit bonus + concave intra-session utility，multi-task denoising + reliability-weighted hybrid reward，SFT 后 GRPO 优化 watch-time trajectory；两真实数据集优于传统 watch-time predictors 与 LLM simulators（**摘要未列点数**）。 |
| 2612.20527 ↺ | Contracts Against Strategic Proxy Manipulation in LLM Advertising | 一般 arXiv；**↺ 今日 `arxiv-ai-search` 已收录**（arXiv p.1 未列机构） | 机制设计：relevance-score proxy 支付 + 随机 audit 合同；证明 proxy-only 支付无法严格诱导 honest effort，刻画 linear payment + capped audit bonus 的可行区间及 upper/lower bound，并给 robust LP；仅用既有 advertising pilot 作 unverified illustration，**非广告系统/CTR 预测**。 |

注：`↺` 表示今日 sibling 报告已报道，本表仅作主题 lane 交叉定位；一行式条目均未做完整全文审计。

## 横切观察（Cross-cutting synthesis）

1. **RL 从「可验证 reward」扩展到训练范式本身与过程效率。** LASE（#2）用 confidence gating 只在 uncertain regime 触发 debate，GPQA 65.2% 同时 token 较 MAD 降 >10×；RL-merging 分析（#8）显示 RL-trained 模型 merge 退化 <10% vs SFT 的 18–22%；PACE（#29）用 error-incidence curriculum + skill-conditioned self-distillation 把 4B ALFWorld 推到 92.15%；MemForage（#30）用稠密 shaping reward 学多轮 memory foraging 并零样本迁移。MARPO（一行式 #1）与 RSI-Audit（#33）则分别从 reward 几何与环境 reward 正确性两端审视 RLHF/RLVR 信号。
2. **效率优化同时集中在「算法-系统 co-design」与「跨硬件可移植」。** LEMS/KFAC-SVD（#1）在算法层削减 SVD 压缩误差；SEE-Attn（#28）坚持 standard ops/attention interface 而在 A100 与 Ascend 910B3 同时提速；Coda（#34）以 speculative decoding + log-structured KV + layer-pipelined prefetch 做无损 offload，H100/GH200 提升 1.3×–3.4×；KernelFuser（#26）用 fixed gates 把 LLM 写 kernel 限制在「保持每个 parameter update 且快于 unfused」的可验证边界；ChronoServe/CoKV（一行式）补足 block-diffusion 与多 agent serving。
3. **Agents 既是生产者也是被审对象。** KernelFuser 让 agents 写 GPU kernel，ArchEval（#32）让 agents 做 architecture design（会写代码但难超过 improved baselines），RSI-Audit（#33）发现 frontier agents 仍不可靠地审计 RL 环境（最高 57.5% Pass@1），A2X（#31）用上下文感知 guard + 多标签 benchmark 守护 agent-to-agent 流量，FalseLead（一行式）与 Covered 审计记录研究显示 evidence-grounded auditing 仍远未饱和。共同趋势：给 agents 更大 autonomy 的同时，验证/审计/合同被产品化为独立基础设施。
4. **评测协议与 benchmark 设计成为一等研究贡献。** Lost in the Evidence?（#17）用 topic sampling calibration 解释 RAG 位置效应结论为何冲突；Node4All（#9）用 25 benchmarks/21 baselines 的 per-dataset vs unified ranking 暴露评测口径；DAPL（#12）提出 Coverage/Diversity 指标补足可解释性缺度量；SQuAI（#21）随方法发布 1,000 条 QA-evidence triplet；ArchEval/RSI-Audit 用 improved baselines、自动 check 与可执行验证对抗泄漏与 loophole。
5. **推荐/广告部署约束仍集中在 SIGIR/WWW/RecSys/CIKM 轨道。** Uniboost（#18）在在线 A/B 以 +2.54% Valued Score 同时把 ad/organic weighting scores 降 92%/96%，OPLS（#19）正面临库存/预算约束下的离策略分配，S2CDR（#20）training-free +7.07% HR/+7.42% NDCG，IntervalLLM（#23）与 LogQ 修正（#24）分别从 interval 与 sampled-softmax 统计偏差改进工业检索；但本轮 **无 dedicated CTR 新架构、无 auction/auto-bidding 新论文**，与今日三份 sibling 报告一致，属于本轮检索窗口的诚实空白。

## 局限与未决（Limitations）

- 所有指标均为作者自报，未独立复现；部分条目（#4 理论、#7 notation、#17 复现研究、#22 竞赛方案、#32 benchmark 等）摘要/正文无统一 headline 点数，已逐条注明「摘要未列数值」或给出可核验的统计/结构数字。
- 会议 lane 以 arXiv `comment` + PDF footer 为主，`co:`/`all:` 按提交日期取最新条目带来 workshop/extended-version 偏倚：NeurIPS 2025（#5 #6）与 CVPR 2026（#12）详细条目为 workshop，KDD #10 为 AI for Sciences track，ACL #14 / EMNLP #15 为 Industry Track，RecSys #23 为 short paper；**不应把这些当作会议主会全部 highlights**。官方 proceedings 目录页未整页枚举。
- Affiliation 以 PDF p.1/全文为准；一行式 FalseLead 与 Contracts 条目未展开/未确认机构，已明确标注；部分长作者列表只保留原文姓名，未拆分每位作者的具体机构映射。
- 检索窗口服从 arXiv Export API 可见性，fresh Dec 13–15 仅 199 条且部分类别存在公告滞后；CTR/auction/bidding/games/sequential 的缺口是「本轮 sweeps 未见 dedicated 新论文」，不是「领域无新工作」。temp cache 仅位于会话临时目录，未入仓；无 `raw/` 改动。

## Sources

- arXiv Export API 查询（2026-12-16 执行）：目标会议 `all:`/`co:` 定向 ×12 + 深翻页，叠加主题/机构/关键词 lane；去重共 979 篇候选，535 篇不在旧 wiki；详见 Scope。
- 34 篇详细条目与约 120 篇候选的 PDF 首页/全文（PyMuPDF）用于 affiliation、作者、venue footer、实验数字核对；一行式附录部分以摘要与已缓存首页为准。
- 今日 sibling 报告交叉核对：`[[synthesis/2026-12-16/arxiv-daily]]`、`[[synthesis/2026-12-16/arxiv-ai-search]]`、`[[synthesis/2026-12-16/arxiv-paper-check]]`。
- 无 `raw/` 改动；`sources: [arxiv.org]`。
