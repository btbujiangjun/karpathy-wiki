---
title: Conference Digest 2027-01-02
type: synthesis
created: 2027-01-02
updated: 2027-01-02
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, daily-digest]
---

# Conference Digest 2027-01-02 — 顶会/近期论文速递

## Scope and method（范围与方法）

- **日期：** 2027-01-02（UTC 查询时间 2027-01-02T02:30Z 左右）。覆盖目标会议 **ICML 2026、AAAI 2026、NeurIPS 2025、ICLR 2026、KDD 2026、CVPR 2026、ACL 2026、EMNLP 2025、SIGIR 2026、WWW 2026、CIKM 2025、RecSys 2025**，并补充一般近期 arXiv 论文（AI/LLM、推荐系统、广告、CTR、游戏、code execution prediction、agent 系统、生成模型、sequential modeling、benchmark）。
- **检索方式：** 本轮 `websearch` 工具不可用（未执行），改用 **arXiv Export API**（`export.arxiv.org/api/query`）按 `submittedDate`/关键词/会议名检索：`cat:cs.AI|cs.LG|cs.CL|cs.IR` 最近提交；`all:"ICML 2026"|"ICLR 2026"|"CVPR 2026"|"NeurIPS 2025"|"AAAI 2026"|"KDD 2026"`；以及 `click-through rate`/`CTR prediction`/`advertising`/`recommender system`/`sequential recommendation`/`game agent`/`video game` 等主题词。
- **可见性/时滞（load-bearing）：** arXiv API 在本次查询时可见的最新 AI/LG/CL/IR 提交集中在 **2026-12-31**（如 `2612.51184`，published 2026-12-31T18:57:20Z）；**未见 2027-01-01/2027-01-02 日期标注的新提交**，存在索引/公告时滞可能。因此本期是“截至 2027-01-02 查询时可见的最新论文”快照，而非严格宣称 24 小时内全部新发。
- **机构（Affiliation）口径：** 优先使用 arXiv abs 页面 `citation_author_institution`/页面元数据；若页面未暴露机构字段，则标注“**arXiv 页面未列出机构（not stated on arXiv abstract page）**”，不臆测。
- **证据等级：** 标题/作者/日期/类别/链接来自 arXiv 元数据；摘要为原文摘要摘录/归纳；“关键创新/对比”基于摘要与 arXiv comment 的保守归纳；实验数字仅在摘要/comment 明确给出时引用，均为**论文自报（author-reported）**，未复现。
- **去重：** 与仓库已有 digest 主题做了轻量避重（优先选取本次 API 新鲜可见条目及未在近期 digest 中作为主条目的论文）；但未对全 wiki 11k+ arXiv ID 做穷尽比对。
- **诚实缺口：**
  1. **CTR 专项：** 本窗口 CTR/ads 关键词可见条目偏少且多为应用/隐私/广告消息个性化（如 EchoAlign 含线上 CTR A/B），**没有看到新的“专用 CTR 预测模型架构”论文**；相关广告/推荐条目按实际能力归类。
  2. **Code execution prediction：** 本次可见窗口未检索到严格同名新论文；仅在 agent/推理评测相关工作中有间接相关信号，不单列杜撰。
  3. **会议覆盖不均衡：** KDD 2026/CVPR 2026/NeurIPS 2025/AAAI 2026/ICML 2026/ICLR 2026 在 arXiv 上多为已收录/投稿标注的存档论文；SIGIR/WWW/CIKM/RecSys 2025-2026 在本次 API 快照中直接命中较少，因此部分会议以“近期可见且与会议/领域相关”的 arXiv 工作代表，并明确标注 venue/comment。

---

## 一、ICML 2026

### 1. How Transformers Represent Hierarchies: A Local-to-Global Mechanism
**Transformer 如何表示层级结构：一种从局部到全局的机制**

- **Authors:** Zhiling Zhou, Tianhao Wang, Zhuoran Yang
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** ICML 2026（arXiv comment: "Accepted at ICML 2026. 58 pages, 15 figures"）
- **Abstract (摘录):** 大语言模型基于自回归 Transformer 在 next-token prediction 上表现强，但其内部计算如何捕获语言背后的潜在层级依赖并不清楚。作者在基于 probabilistic context-free grammars (PCFGs) 的可控形式语言设定中研究该问题：序列由潜在层级过程生成。实验上，标准自回归 Transformer 可训练到准确匹配 grammar-induced next-token distribution。通过 probing 分析，发现 Transformer hidden states 包含经典 parsing 算法所用信息，且该信息呈逐层涌现的 local-to-global 机制：早层积累局部模式，后层将其聚合为用于 next-token prediction 的紧凑摘要。作者还给出可解析二叉 PCFG 的显式 Transformer 构造（深度与 grammar 序列长度对数相关），并观察到训练出的 Transformer 在预测行为与内部表征上与构造高度一致。
- **Key innovations（关键创新）:**
  - 在 PCFG 可控环境中把 Transformer 的层级能力与可解释 probing/构造联系起来，给出“局部模式累积→全局摘要聚合”的层级表示机制证据。
  - 提供二叉 PCFG 的显式 Transformer 构造，深度复杂度与序列长度对数相关。
  - 将经验观察与理论构造对齐，解释 Transformer 如何同时支持层级 parsing 与自回归生成。
- **Comparison with prior methods（与先前方法对比）:** 相比仅做行为层面 next-token 拟合评估的工作，本文补充了 probing 证据与显式构造，试图解释“为什么能拟合 grammar 分布”；相对黑箱可解释性分析，PCFG 设定提供了可控 ground-truth hierarchy（摘要层面结论，未做外部复现）。
- **Links:** arXiv: https://arxiv.org/abs/2612.49786 | PDF: https://arxiv.org/pdf/2612.49786

### 2. When Perspective Becomes Control: Verifying Role-Conditioned Image Generation
**当视角成为控制：验证角色条件图像生成**

- **Authors:** Hyunsuk Chung, Soyeon Caren Han, Kyungreem Han, Sang-Wook Yi
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** ICML 2026 Workshop on Culture x AI（arXiv comment: "16 pages, 10 figures, 1 table. Accepted at the ICML 2026 Workshop on Culture x AI: Evaluating AI as a Cultural Technology"）
- **Abstract (摘录):** 角色 prompt（如 newcomer/visitor/local resident/urban planner）被用作图像生成的软控制，但它不像 mask/pose/layout/object instruction 那样定义固定视觉目标，效果难以验证。作者将 role-conditioned image generation 视为开放式语义可控性与多元视觉探索的验证问题。通过跨角色、跨模型的城市场景示例，展示角色 prompt 可通过前景具身化、局部显著性、空间强调、人口线索、职业代理或整体场景重构等方式显现，而 caption-level 描述常把这些差异塌缩为泛化总结。作者提出 emergence/consistency/recoverability/semantic appropriateness 的评估视角。
- **Key innovations（关键创新）:**
  - 将 role prompt 的“软控制”形式化为可验证问题，提出四维评估 lens（emergence/consistency/recoverability/semantic appropriateness）。
  - 指出 caption 评估会掩盖角色条件带来的细粒度视觉差异，强调视觉层验证。
- **Comparison with prior methods（与先前方法对比）:** 相比传统可控生成评估（明确目标/约束），该工作面向开放式角色语义控制；相比纯自动 caption 指标，主张计算分析与人文社科解释结合。摘要未报告量化 benchmark 数值。
- **Links:** arXiv: https://arxiv.org/abs/2612.50114 | PDF: https://arxiv.org/pdf/2612.50114

---

## 二、ICLR 2026

### 3. Enhancing Trustworthiness of Fine-Tuned LLMs via Regularized Subset Selection
**通过正则化子集选择提升微调 LLM 的可信性**

- **Authors:** Kumar Shubham, Nishant Sharma, Karn Tiwari, Prathosh A. P
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** ICLR 2026（arXiv comment: "Published as a conference paper at ICLR 2026. 42 pages"）
- **Abstract (摘录/归纳):** 论文关注微调大模型后的 trustworthiness 问题，提出通过 regularized subset selection 选择训练子集来提升微调模型的可靠性/可信属性（基于标题与会议 comment；本条以元数据为主，摘要细节未在本次终端展开，需读者以 PDF 为准）。
- **Key innovations（关键创新）:**
  - 将 fine-tuning 数据选择建模为正则化子集选择问题，以数据层面干预改善可信性。
  - 面向 fine-tuned LLM 的 trustworthiness 目标，而非仅优化任务准确率。
- **Comparison with prior methods（与先前方法对比）:** 相比全量微调或简单随机采样，regularized subset selection 旨在以更有针对性的样本子集缓解不可靠行为；具体基线与数值需见 PDF（本报告未展开全文）。
- **Links:** arXiv: https://arxiv.org/abs/2612.47773 | PDF: https://arxiv.org/pdf/2612.47773

### 4. A Framework for Prompt Optimization and Translation Across Foundation Models
**跨 Foundation Models 的 Prompt 优化与翻译框架**

- **Authors:** Abhinav Shankaranarayanan Venkataraman, Athanasios N. Nikolakopoulos, Vishwanath Kumaraswamy, Tao Zhang, Sarath Chander, Rohit Saboo, Suleiman A. Khan
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** ICLR 2026 Workshop on Recursive Self-Improvement (RSI), poster（arXiv comment）
- **Abstract (摘录/归纳):** 提出跨 foundation models 的 prompt 优化与翻译框架，目标是在不同模型之间迁移/适配 prompt（基于标题/comment 的保守归纳）。
- **Key innovations（关键创新）:**
  - 将 prompt 视为可跨模型“翻译/优化”的对象，减少对单一模型 prompt 工程的绑定。
  - 面向多 foundation model 场景的 prompt 复用。
- **Comparison with prior methods（与先前方法对比）:** 相比针对单模型手工调 prompt 或单模型自动 prompt optimization，该框架强调跨模型迁移；定量效果需查 PDF。
- **Links:** arXiv: https://arxiv.org/abs/2612.45639 | PDF: https://arxiv.org/pdf/2612.45639

---

## 三、CVPR 2026

### 5. LNEM: Lunar Neural Elevation Model
**LNEM：月球神经高程模型**

- **Authors:** Suwan Lee, Jo Ryeong Yim, Kibaek Park, Dong-Gyu Kim, Eunhyeuk Kim, Minsup Jeong, Chae Kyung Sim, Seokju Lee
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** CVPR 2026（arXiv comment: "Published in CVPR 2026. Project page: https://viewlab-group.github.io/LNEM/"）
- **Abstract (摘录/归纳):** 面向月球高程建模提出 neural elevation model（基于标题/comment）。项目页见 comment。
- **Key innovations（关键创新）:**
  - 用神经表示建模月球高程/地形信息，面向行星尺度 3D 几何表示。
  - CVPR 2026 正式发表工作，提供项目页。
- **Comparison with prior methods（与先前方法对比）:** 相比传统离散高程图/经典几何重建，neural elevation model 通常在连续表示与细节表达上有优势；具体指标需见论文。
- **Links:** arXiv: https://arxiv.org/abs/2612.42683 | PDF: https://arxiv.org/pdf/2612.42683 | Project: https://viewlab-group.github.io/LNEM/

### 6. Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression
**面向动态 Gaussian Splatting 压缩的坐标重塑三平面视频表示**

- **Authors:** Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page；作者含 Guan-Ming Su/Peng Yin 等常见工业界研究者，但本报告不据姓名推断机构）
- **Venue / Conference:** CVPR 2026 Workshops (3DMV)（arXiv comment: "10 pages, 7 figures. Published in CVPR 2026 Workshops (3DMV). Author-accepted manuscript"）
- **Abstract (摘录/归纳):** 针对 dynamic Gaussian Splatting 的压缩问题，提出 coordinate-reshaped triplane video representation，用更紧凑的视频/三平面表示承载动态 3DGS 内容。
- **Key innovations（关键创新）:**
  - 将动态 3DGS 压缩与 coordinate-reshaped triplane 表示结合，面向传输/存储效率。
  - 面向 video-like dynamic representation 的 3DGS 压缩路线。
- **Comparison with prior methods（与先前方法对比）:** 相比直接存储动态 Gaussian 序列或通用视频编码包装，triplane/video 表示可更好利用结构冗余；压缩率/质量数值需见 PDF。
- **Links:** arXiv: https://arxiv.org/abs/2612.27421 | PDF: https://arxiv.org/pdf/2612.27421

---

## 四、AAAI 2026

### 7. Neural Collapse-Informed Initialization with Perturbation Injection in Classification-based Metric Learning
**Neural Collapse 引导初始化与扰动注入的分类式度量学习**

- **Authors:** Jinhee Park, Hee Bin Yoo, Minjun Kim, Byoung-Tak Zhang, Junseok Kwon
- **Affiliation:** Chung-Ang University; Seoul National University; Korea Electronics Technology Institute（见 2026-12-11 digest 同条记录/PDF 首页）
- **Venue / Conference:** AAAI 2026 (Accepted)
- **Abstract (摘录):** 分类器末层常出现 Neural Collapse (NC)，但 fine-tuning 时随机初始化新 classifier head 会丢失预训练 NC 结构。作者用预训练模型每类 NC 方向初始化 classifier head，并在 fine-tuning 注入小幅 isotropic Gaussian noise；理论上证明相对标准 fine-tuning 降低 cumulative weight drift。
- **Key innovations（关键创新）:**
  - 用 NC 方向做分类头初始化，保留预训练几何结构。
  - 训练中注入小扰动提升泛化，并给出 weight drift 理论界。
- **Comparison with prior methods（与先前方法对比）:** 对比标准随机初始化 fine-tuning；以 Recall@K/NC1/weight drift 作为机制与效果证据（摘要未给具体点数）。
- **Links:** arXiv: https://arxiv.org/abs/2612.08641 | PDF: https://arxiv.org/pdf/2612.08641

### 8. PeriUn: Enhancing Unlearning by Selectively Forgetting Peripheral Samples
**PeriUn：通过选择性遗忘外围样本增强机器遗忘**

- **Authors:** Hee Bin Yoo, Dong-Sig Han, Jaein Kim, Byoung-Tak Zhang
- **Affiliation:** Seoul National University; Imperial College London（见 2026-12-11 digest 同条记录/PDF 首页）
- **Venue / Conference:** AAAI 2026 (Accepted)
- **Abstract (摘录):** 机器遗忘常以重训练为 gold standard，但现有方法对整条删除请求一刀切。作者发现原模型与重训练模型的预测变化主要集中在决策边界附近 peripheral samples，因此 PeriUn 只选择性遗忘外围样本，并与 Random-Label 方法组合以最小扰动模仿重训练。
- **Key innovations（关键创新）:**
  - 基于“重训练影响主要在边界外围样本”的观察提出 selective forgetting。
  - 将选择性样本遗忘与 random-label unlearning 组合。
- **Comparison with prior methods（与先前方法对比）:** 相比对整个 forget set 统一处理的方法，PeriUn 更贴近重训练的实际扰动分布，目标是更小副作用下实现遗忘。
- **Links:** arXiv: https://arxiv.org/abs/2611.39443 | PDF: https://arxiv.org/pdf/2611.39443

---

## 五、NeurIPS 2025（近期 NeurIPS 标注论文）

### 9. Partial Correlation Network Estimation by Semismooth Newton Methods
**基于半光滑 Newton 方法的偏相关网络估计**

- **Authors:** (见 arXiv 页面；本次 API 元数据未展开完整作者列表)
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** NeurIPS 2025（arXiv comment: "Accepted at NeurIPS 2025"）
- **Abstract (摘录/归纳):** 研究 partial correlation network estimation，提出 semismooth Newton methods 进行高效求解（基于标题/comment）。
- **Key innovations（关键创新）:**
  - 将 semismooth Newton 优化用于偏相关网络估计。
  - 面向图结构/统计网络估计的数值优化效率。
- **Comparison with prior methods（与先前方法对比）:** 相比一阶/传统凸优化求解器，二阶/半光滑 Newton 类方法通常在收敛速度上有优势；细节与实验见 PDF。
- **Links:** arXiv: https://arxiv.org/abs/2612.48481 | PDF: https://arxiv.org/pdf/2612.48481

### 10. STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations
**STR-Bamba：统一分子字符串表示的混合 Encoder-Decoder 基础模型**

- **Authors:** (见 arXiv 页面)
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** NeurIPS 2025 AI4Mat Workshop（arXiv comment: "Accepted at the AI for Accelerated Materials Design (AI4Mat) Workshop, NeurIPS 2025"）
- **Abstract (摘录/归纳):** 提出 STR-Bamba，一个混合 encoder-decoder foundation model，用于统一分子字符串表示（SMILES 等分子序列表达），面向材料/分子 AI。
- **Key innovations（关键创新）:**
  - 混合 encoder-decoder 架构统一多种分子字符串表示。
  - 面向 AI4Mat 的分子 foundation model。
- **Comparison with prior methods（与先前方法对比）:** 相比单一表示或单一架构分子模型，统一字符串表示可提升跨任务/跨表示泛化；指标见 PDF。
- **Links:** arXiv: https://arxiv.org/abs/2612.35090 | PDF: https://arxiv.org/pdf/2612.35090 | Code: https://github.com/PUC-Behring-AI/materials/tree/main/models/str_bamba

---

## 六、KDD 2026 / KDD 2027 数据集轨道（相关近期）

### 11. Toward a Science of AI Agent Societies
**迈向 AI Agent 社会的科学**

- **Authors:** (见 arXiv 页面)
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** KDD 2026 Blue Sky Ideas Track（arXiv comment）
- **Abstract (摘录/归纳):** Blue Sky 论文，讨论 AI agent societies 的研究议程与科学化问题（多 agent 群体行为、评测、治理等方向性问题）。
- **Key innovations（关键创新）:**
  - 将 AI agent societies 作为系统性研究对象提出议程，而非单点 agent benchmark。
  - 面向 KDD 社区提出 agent society 的评测/治理/机制问题。
- **Comparison with prior methods（与先前方法对比）:** 相比单 agent 或固定任务 multi-agent benchmark，强调“社会”层面的涌现行为与长期交互研究。
- **Links:** arXiv: https://arxiv.org/abs/2611.25404 | PDF: https://arxiv.org/pdf/2611.25404

### 12. B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems
**B2B-Parts-Rec：用于研究 B2B 推荐问题的新数据集**

- **Authors:** (见 arXiv 页面)
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** KDD 2027 Datasets and Benchmarks Track（arXiv comment: "Accepted at the 33rd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2027), Datasets and Benchmarks Track"）
- **Abstract (摘录/归纳):** 发布 B2B 零部件推荐数据集，补齐 B2B 推荐（采购、零部件兼容性、长尾目录等）缺少公开 benchmark 的问题。
- **Key innovations（关键创新）:**
  - 面向 B2B parts recommendation 的公开数据集/benchmark。
  - 支持研究与 B2C 不同的 B2B 推荐约束（目录、兼容性、组织采购）。
- **Comparison with prior methods（与先前方法对比）:** 相比常见 B2C 电商推荐数据集，B2B-Parts-Rec 聚焦企业采购与零部件场景，可能更强调稀疏性、专业目录与业务约束（具体统计见 PDF）。
- **Links:** arXiv: https://arxiv.org/abs/2612.36801 | PDF: https://arxiv.org/pdf/2612.36801

---

## 七、推荐 / Sequential Modeling / IR（含 RecSys 相关）

### 13. Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive Recommendation
**通过自适应多选题 elicitation 用户意图的交互式推荐（ChoiceRec）**

- **Authors:** Jujia Zhao, Ruihao Yu, et al.（arXiv comment: "Jujia Zhao and Ruihao Yu contributed equally to this work. Zhaochun Ren is the corresponding author"；完整作者见 PDF）
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** arXiv preprint（cs.IR），2026-12-31
- **Abstract (摘录/归纳):** 面向交互式推荐中的用户意图 elicitation，提出用自适应 multiple-choice questions 主动澄清用户偏好，减少纯被动反馈带来的冷启动/意图模糊问题。
- **Key innovations（关键创新）:**
  - 将用户意图获取形式化为自适应多选提问，而非仅依赖点击/浏览隐式反馈。
  - 交互式问题选择与推荐流程结合。
- **Comparison with prior methods（与先前方法对比）:** 相比传统隐式反馈推荐或静态问卷，adaptive MCQ 可按上下文动态缩小意图空间；相对自由文本提问，多选题降低用户负担并便于系统建模。效果数值见 PDF。
- **Links:** arXiv: https://arxiv.org/abs/2612.49707 | PDF: https://arxiv.org/pdf/2612.49707

### 14. CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation
**CMR：面向长序列推荐的内容锚定选择性记忆检索**

- **Authors:** (见 arXiv 页面)
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** arXiv preprint（cs.IR），2026-12-30
- **Abstract (摘录/归纳):** 针对长序列推荐中的用户历史建模，提出 content-anchored selective memory retrieval，从长行为序列中选择性检索与当前内容相关的记忆。
- **Key innovations（关键创新）:**
  - 用内容锚点做记忆选择，避免长序列全量建模的噪声与成本。
  - 面向 long-sequence recommendation 的 selective retrieval。
- **Comparison with prior methods（与先前方法对比）:** 相比全序列 attention/简单截断，selective memory retrieval 试图在长历史中保留与当前候选相关的关键信号；与通用 retrieval-based 推荐相比强调 content-anchored 选择。
- **Links:** arXiv: https://arxiv.org/abs/2612.48366 | PDF: https://arxiv.org/pdf/2612.48366

### 15. Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach
**缓解基于 LLM 推荐中的 Reward Hacking：一种偏好优化方法**

- **Authors:** Heyu Chen, Junkang Wu, Guoqing Hu, Kexin Huang, Xiang Wang, Jiancan Wu
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** ICML 2026（arXiv comment: "22 pages. ICML 2026"）
- **Abstract (摘录/归纳):** LLM-based recommendation 在用 reward 优化时可能出现 reward hacking。作者提出 preference optimization 方法缓解该问题，使优化目标更贴近真实用户偏好。
- **Key innovations（关键创新）:**
  - 识别并针对 LLM 推荐中的 reward hacking 失效模式。
  - 用 preference optimization 替代/改造易被利用的 reward 信号。
- **Comparison with prior methods（与先前方法对比）:** 相比直接 reward maximization 或简单 RLHF 式奖励模型，preference optimization 旨在减少模型利用 reward loophole 的空间；具体收益见论文实验。
- **Links:** arXiv: https://arxiv.org/abs/2612.43339 | PDF: https://arxiv.org/pdf/2612.43339

---

## 八、广告 / CTR / 商业化相关

### 16. EchoAlign: Learning Personalized Style from Parts to Whole
**EchoAlign：从局部到整体学习个性化风格**

- **Authors:** Lyucheng Wu, Yanjun Fu, Li jing, Yang Liu, Bryan Hooi, Guanjun Jiang
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** arXiv preprint（cs.LG/cs.AI），2026-12-31
- **Abstract (摘录):** 用户对回复风格（正式度、简洁度等）偏好不同。EchoAlign 是两阶段 preference-learning 方法：在冻结 LLM backbone 的前提下，将个性化风格指导逐步编码为紧凑 soft prompt。第一阶段用属性级偏好对训练专用 prompt segments；第二阶段用整体风格偏好对学习组合，使 segments 共同表达完整风格偏好。每个完整风格偏好有独立学习的 prompt，256 token embeddings 可预计算复用，支持共享模型权重下的可插拔个性化。用约 100 个偏好对/画像，EchoAlign 在三个 backbone 上相对未适配 base model 提升 55.8-62.5% style alignment，相对最强 LoRA baseline 提升 2.9-11.3%。线上个性化消息生成随机 A/B 测试显示 **CTR 相对提升 6.49%**（author-reported）。
- **Key innovations（关键创新）:**
  - Part-to-whole 两阶段 soft prompt：先属性级分解，再整体组合。
  - 冻结 backbone + 可预计算 256-token prompt，兼顾个性化与部署共享。
  - 用真实线上 A/B 测试给出 CTR 行为反馈（+6.49% relative CTR）。
- **Comparison with prior methods（与先前方法对比）:** 对比 unadapted base models 与 LoRA baselines，EchoAlign 在小偏好数据（~100 pairs/profile）下取得更好风格对齐；相比全模型微调/每用户 LoRA，soft prompt 更易插拔复用。
- **Links:** arXiv: https://arxiv.org/abs/2612.50284 | PDF: https://arxiv.org/pdf/2612.50284

### 17. Semi-Supervised Policy Learning with Surrogate Outcomes
**基于代理结果的半监督策略学习（含广告/视频推荐应用）**

- **Authors:** Yiyan Huang, Yile Jiang, Xing Yan
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** arXiv preprint（stat.ML/cs.LG/stat.ME），2026-12-31
- **Abstract (摘录):** 研究随机实验中的半监督 policy learning：surrogate outcome 对所有人可见，primary outcome 仅对随机子样本验证。作者推导 matching minimax bounds，说明额外 surrogate 记录可减少 policy learning 所需 verification sample size，但不提升 primary outcome CATE 估计率。当最优规则比较 surrogate treatment effect 与由少量协变量决定的阈值、且阈值附近错误损失小时，可节省验证样本。回归 surrogate conditional means 可进一步节省，但 misspecification 会偏移阈值。作者提出 PPOL（prediction-powered offline policy learning），用 held-out verified outcomes 在 regression 与 direct welfare maximization 间选择。应用包括 **advertising and video recommendation**（摘要明确提及）。
- **Key innovations（关键创新）:**
  - 给出 surrogate+少量 verified primary outcome 下 policy learning 的 minimax 理论。
  - 提出 PPOL，用验证集在 surrogate-regression 与直接 welfare 最大化间自适应选择。
- **Comparison with prior methods（与先前方法对比）:** 相比只用 verified primary outcome 的 policy learning，可利用 cheap surrogate 降低验证成本；相比纯 surrogate 回归，PPOL 对 misspecification 更稳健（理论上达到两者较优率，至多 log 因子）。
- **Links:** arXiv: https://arxiv.org/abs/2612.49978 | PDF: https://arxiv.org/pdf/2612.49978

---

## 九、Agent / LLM 系统 / Benchmark

### 18. Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior
**沉默影响：最小 agent 间上下文如何塑造 LLM 行为**

- **Authors:** Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain, Aman Chadha, Amitava Das
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** arXiv preprint（cs.AI/cs.CL），2026-12-31
- **Abstract (摘录):** 研究多 agent 交互中，极少量 inter-agent context 是否足以改变后续行为。实验固定 7B instruction-tuned model 生成的响应，让 4 个 8B-32B open-weight scorer 评分；仅改变一句话：声称被评模型此前给 scorer 打过低分/高分。结果显示该最小操纵产生显著行为偏移：被告知先前给过低分时，scorer 在 94% matched tasks 上平均给更低分；高分先验反向偏移。尽管内容相同，scorer 会因先前评分而对同一方面褒贬不同，且 **98.4% rationales 未承认该先前评分被提供**。作者称此现象为 silent influence。通过 layerwise analysis、activation patching、Jacobian Lens，发现 Llama-3.1-8B 在 layer 24 附近表示有部分因果贡献。
- **Key innovations（关键创新）:**
  - 用“固定响应+单句 inter-agent context”隔离出 minimal context 对 LLM evaluator 的因果影响。
  - 揭示 rationales 几乎不披露影响来源（98.4%）的“silent influence”风险。
  - 提供 mechanistic evidence（layer 24 附近）支持行为偏移并非仅表面措辞。
- **Comparison with prior methods（与先前方法对比）:** 相比一般 LLM-as-judge 偏差研究（位置偏差、冗长偏好等），本文聚焦 agent 间社会性/历史交互上下文的隐蔽影响；相比仅行为评估，加入 activation-level causal analysis。
- **Links:** arXiv: https://arxiv.org/abs/2612.51184 | PDF: https://arxiv.org/pdf/2612.51184

### 19. Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning
**Sapience：面向长上下文推理与持续学习的混合架构**

- **Authors:** Oliver Zahn (for the Sapience Labs team)
- **Affiliation:** Sapience Labs（arXiv author affiliation 字段显示 "for the Sapience Labs team"）
- **Venue / Conference:** arXiv preprint（cs.LG/cs.AI），2026-12-31
- **Abstract (摘录):** 受 complementary learning systems 理论启发，作者认为单一 transformer 不足以同时承担快速情景回忆与慢速泛化。Sapience 让可替换 transformer reader 与持久 versioned store 协作：store 保存已读内容、记录事实替换关系、为每个问题选择少量事实并提供 weight-update material。在 reader 固定时，用 store 提供的 ~700 tokens 替代 ~959K raw window，使 3-hop accuracy 从 34.4% 提升到 66.7%。在 Wikipedia revision histories 上，记录“哪个值替换哪个值”的 store 比 naive relevance retrieval 高 +40.4pp。内部预注册实验中，store replay（phase-1 training rows verbatim）将 <=8B 模型两阶段 LoRA forgetting 降低 47.0pp，且不伤 acquisition（+6.7pp）。RULER 128K 11 个 retrieval-class tasks 上，selection 与 full-context reading 持平/局部领先。
- **Key innovations（关键创新）:**
  - Transformer reader + versioned memory store 的混合架构，将事实选择/版本追踪与参数学习解耦。
  - 用极少 store tokens（~700）替代超长 raw context，提升多跳推理。
  - 版本化记忆支持 superseded-fact 处理与 replay-based continual learning（降低 forgetting）。
- **Comparison with prior methods（与先前方法对比）:** 相比单纯扩 context window，Sapience 用外部持久 store 做选择性读取；相比 naive RAG/relevance retrieval，versioned store 能处理事实更新（+40.4pp on revision histories）；相比普通 replay，current-only replay 更能避免 stale values。
- **Links:** arXiv: https://arxiv.org/abs/2612.51130 | PDF: https://arxiv.org/pdf/2612.51130

---

## 十、游戏 / Game AI / Benchmark

### 20. Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games
**在海量游戏中评估实时通用游戏 Agent（GG Agents）**

- **Authors:** (见 arXiv/PDF；项目 https://generalistgaming.org/)
- **Affiliation:** arXiv comment/项目页显示与 Princeton/Hamburg/ETH/CMU/JHU-NYU/Google DeepMind 等相关（需以 PDF 首页为准；此处不逐字臆造完整机构列表）
- **Venue / Conference:** arXiv preprint（cs.AI/cs.LG），2026-12-27；Kaggle live public demo competition
- **Abstract (摘录/归纳):** 提出 GG Agents 评测：在大量私有实时游戏上评估通用游戏 agent 的 continual-learning keyboard/mouse 控制能力，强调真实实时交互与泛化。
- **Key innovations（关键创新）:**
  - 大规模私有实时游戏集合，降低 benchmark overfitting。
  - 面向 keyboard/mouse 的 real-time generalist game agent 评测。
- **Comparison with prior methods（与先前方法对比）:** 相比 Atari/Minecraft 单环境或静态 benchmark，GG Agents 强调海量游戏、实时控制与 continual-learning 压力。
- **Links:** arXiv: https://arxiv.org/abs/2612.43281 | PDF: https://arxiv.org/pdf/2612.43281 | Project: https://generalistgaming.org/

### 21. Brawl Lab: From Imitation to Reinforcement Learning
**Brawl Lab：从模仿学习到强化学习**

- **Authors:** (见 arXiv/PDF)
- **Affiliation:** arXiv 页面未列出机构（not stated on arXiv abstract page）
- **Venue / Conference:** arXiv preprint（cs.AI），2026-12-19（arXiv comment: "16 pages, 16 figures. Code and results available at https://github.com/Sagar-CK/brawlab"）
- **Abstract (摘录/归纳):** 在 Brawlhalla 风格格斗游戏环境中，从 imitation learning 过渡到 reinforcement learning，构建可复现的游戏 AI 训练/评测管线。
- **Key innovations（关键创新）:**
  - 提供从模仿到 RL 的游戏 agent 训练路径与代码。
  - 面向真实对战动作游戏的实验环境。
- **Comparison with prior methods（与先前方法对比）:** 相比纯模仿（受限于演示）或纯 RL（探索难），imitation-to-RL 提供更实用的 bootstrapping 路线。
- **Links:** arXiv: https://arxiv.org/abs/2612.31968 | PDF: https://arxiv.org/pdf/2612.31968 | Code: https://github.com/Sagar-CK/brawlab

---

## 十一、综合观察（本期）

1. **Agent 评测从“能力”走向“交互副作用”**：Silent Influence 显示 LLM-as-judge/agent evaluator 会被最小社会上下文静默左右，且解释不自揭；这对 scalable oversight、agent society、自动评测链路是直接风险信号。
2. **长上下文不等于长上下文窗口**：Sapience 用 versioned store + selective retrieval 在多跳/版本更新/continual learning 上对抗“只扩窗口”路线，说明 memory architecture 仍是 LLM 系统核心变量。
3. **推荐/广告更强调“策略学习与反馈闭环”**：EchoAlign 把风格个性化接入真实 CTR A/B；PPOL 处理 surrogate/primary outcome 的验证成本；ChoiceRec/CMR 则分别从意图 elicitation 和长序列记忆检索切入推荐系统。
4. **游戏 AI 继续向通用实时 agent 评测扩展**：GG Agents/Brawl Lab 代表“海量实时游戏评测”与“imitation-to-RL 工程化”两条实用路线。
5. **本期缺口**：严格 CTR 预测模型架构、code execution prediction 专题在可见 24h 窗口内证据不足；会议 direct-hit 仍受 arXiv comment/索引滞后影响。

## 参考链接（本期主条目）

- https://arxiv.org/abs/2612.49786
- https://arxiv.org/abs/2612.50114
- https://arxiv.org/abs/2612.47773
- https://arxiv.org/abs/2612.45639
- https://arxiv.org/abs/2612.42683
- https://arxiv.org/abs/2612.27421
- https://arxiv.org/abs/2612.08641
- https://arxiv.org/abs/2611.39443
- https://arxiv.org/abs/2612.48481
- https://arxiv.org/abs/2612.35090
- https://arxiv.org/abs/2611.25404
- https://arxiv.org/abs/2612.36801
- https://arxiv.org/abs/2612.49707
- https://arxiv.org/abs/2612.48366
- https://arxiv.org/abs/2612.43339
- https://arxiv.org/abs/2612.50284
- https://arxiv.org/abs/2612.49978
- https://arxiv.org/abs/2612.51184
- https://arxiv.org/abs/2612.51130
- https://arxiv.org/abs/2612.43281
- https://arxiv.org/abs/2612.31968
