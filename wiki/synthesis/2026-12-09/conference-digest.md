---
title: Conference Digest 2026-12-09
type: synthesis
created: 2026-12-09
updated: 2026-12-09
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, bytedance, tencent, kuaishou, alibaba, daily-digest]
---

# Conference Digest 2026-12-09 — 顶会论文速递

## Scope and method（范围与方法）

- **日期：** 2026-12-09（周三）。覆盖目标会议 **ICML 2026、AAAI 2026、NeurIPS 2025、ICLR 2026、KDD 2026、CVPR 2026、ACL 2026、EMNLP 2025、SIGIR 2026、WWW 2026、CIKM 2025、RecSys 2025**，及一般近期 arXiv 论文（AI/LLM、推荐、广告、CTR、游戏、code execution prediction、agent 系统、生成模型、sequential modeling、benchmark）。共 **30 篇**：会议标注 15 篇 + 一般近期 15 篇（部分跨类重复标注不重复计数时以正文编号为准）。
- **检索方式：** `websearch` 多次返回 cancelled → 改用 **arXiv Export API**（`export.arxiv.org/api/query`，`sortBy=submittedDate`）+ `arxiv.org/abs` 核验。12 条主题/机构查询（cs.IR 推荐/CTR、cs.CL agent/LLM、cs.LG 生成/序列、cs.AI benchmark/code/game、cs.CV 生成、ByteDance/Google DeepMind/Meta/Microsoft/Tencent/Alibaba/Kuaishou/Baidu 机构名、会议名组合）共得 254 篇去重候选，另做 8 条会议定向查询（AAAI/CVPR/ACL/EMNLP/WWW/CIKM/NeurIPS/RecSys/SIGIR/code-execution/CTR-ads）。最新提交批次为 2026-12-08（cs.LG 当日 562 条）。
- **机构（Affiliation）口径：** arXiv API/abs 元数据通常不含 affiliation。仅当摘要/代码明确写明部署公司（如 ByteDance、Tencent、Kuaishou、Alibaba-VELLDEPTH 仓库）时标注该公司；其余写「未在 arXiv 元数据披露」，不臆测。会议名以 arXiv `comment` 字段为准。
- **证据等级：** 标题/作者/会议/链接为 arXiv 元数据原文；问题背景、创新、与先前方法对比为本文摘要；实验数字为**论文自报**（多出自摘要），未独立复现、未做全文数值审计。
- **语言：** 报告以中文叙述，技术术语保留 English；每篇给出英文标题 + 中文标题。
- **诚实缺口：** 本轮定向查询未找到可核验的新 **EMNLP 2025 / CIKM 2025 / RecSys 2025** 论文条目（RecSys 仅 DaQuaMRec workshop 条目质量说明，不展开）；同期 2026-12-06 conference-digest 已覆盖这三个会议，不在此重复。NeurIPS 2025 以 camera-ready 重传条目入选；另有 NeurIPS 2026 新论文（SADrift、test-time scaling）按当前投稿标注。dedicated CTR 论文本轮无新强条目，LiveCast（watch-time）、LTV-GPT、Moira/OmniPreRank（ad ranking）为最接近的 CTR/广告排序工作。

## At a glance（速览表）

| # | 会议/类别 | arXiv | 英文标题（缩略） |
|---|---|---|---|
| 1 | ICML 2026 | 2611.41116 | Reranker Helps, but Not Enough: P³A RAG Poisoning |
| 2 | ICLR 2026 | 2612.08568 | Escaping Policy Contraction: CaPPO |
| 3 | ICLR 2026 (ext.) | 2612.03255 | Grasp Any Region v2 / GAR-Lite |
| 4 | NeurIPS 2025 | 2612.03658 | Temporal GFNs for Probabilistic Sequential Prediction |
| 5 | AAAI 2026 | 2609.08162 | WorldAgen: Test-Time World Model Training |
| 6 | KDD 2026 | 2608.01315 | OMEGA: Collaborative Memory for Generative Rec. |
| 7 | KDD 2026 | 2608.00750 | HRPO for Generative Recommendations |
| 8 | CVPR 2026 | 2610.36419 | SpeeDiff: End-to-End Latent Diffusion |
| 9 | ACL 2026 | 2610.17767 | Root-token Policy Optimization (RPO) |
| 10 | ACL 2026 | 2609.32684 | Focusing Condition / Self-Contrastive Steering |
| 11 | SIGIR 2026 | 2610.02572 | Adaptive Sparsity for Sparse Retrieval (Lion-SP) |
| 12 | SIGIR 2026 | 2608.06947 | D-SCAN: Detecting RAG Poisoning via Attention Collapse |
| 13 | WWW 2026 | 2606.11023 | GenAIR: Archetype-Grounded Item Representations |
| 14 | WWW 2026 | 2603.25126 | MCLMR: Causal Multi-Behavior Recommendation |
| 15 | SIGIR 2026 Challenge | 2609.39828 | Kuaishou Explorer LLM-Rec Challenge 2026 |
| 16 | 一般·推荐基础模型 | 2611.10356 | SepLRM (ByteDance) |
| 17 | 一般·广告序列 | 2608.07055 | TM20K (ByteDance) |
| 18 | 一般·广告排序 | 2612.00834 | Moira (Tencent Ads) |
| 19 | 一般·推荐系统 | 2611.02618 | USDB (ByteDance) |
| 20 | 一般·I2I 推荐 | 2612.10396 | Semantic & Co-engagement Embedding (KDD'27 ADS) |
| 21 | 一般·序列推荐 | 2612.12107 | RecScale: Loop More, Stack Less |
| 22 | 一般·统一排序 | 2612.10205 | RISE: State-Informed Attention |
| 23 | 一般·CTR/Watch-time | 2612.11107 | LiveCast |
| 24 | 一般·广告标注 Agent | 2612.03806 | REAL (Kuaishou Search Ads) |
| 25 | 一般·Agent 系统 | 2612.10222 | Contract-Guided Big-Data Agent (ByteDance) |
| 26 | 一般·Agent 系统 | 2612.04441 | SkillTide (Tencent ML Platform) |
| 27 | 一般·Agent 记忆/推理 | 2612.11982 | FlashMEM |
| 28 | 一般·Code Agent Benchmark | 2611.02440 | SessionFarmer / CropChat (ByteDance) |
| 29 | 一般·Benchmark | 2612.11965 | Mortgage-Bench |
| 30 | 一般·生成模型 | 2612.11580 | SADrift (NeurIPS 2026) |

其余在正文「一般近期」中展开但不计入上表 30 篇编号的补充条目：LTV-GPT `2612.11153`、跨域 LLM 诊断 `2612.09812`、BASIS `2612.01761`、UniDot `2608.16797`、OmniPreRank `2611.40289`、AdLoop `2612.01814`、LLM Capability `2612.12138`、Coding Agents Process `2612.12229`、EconSecBench `2612.12320`、Imitation vs Selection `2612.11691`、HaFT `2612.11315`、CurveK (Alibaba) `2612.05252`、Test-Time Visual Scaling `2612.11710`、ARMem `2612.12341`、Pokémon VGC `2612.12357`、TraceForge (code execution) `2612.10029`、LookAgain-CUA `2612.12163`、DNF-SR (CVPR 2026) `2609.15120`。

---

## 一、按会议 / venue 分组

### ICML 2026

#### 1. Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation
**Reranker 有帮助，但还不够：面向 RAG 的强投毒攻击**

- **Authors:** Xiaokun Yang, Jian Liang, Yesheng Liu, Xin Xiong, Ran He, Tieniu Tan 等
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** ICML 2026 (Poster)，arXiv comment 标注
- **Problem background:** RAG 把外部知识接入 LLM，检索语料成为投毒攻击面。已有攻击对带 reranker 的 RAG 效果有限——仅在良性同域语料微调的 reranker 就能过滤恶意内容，是一个无需对抗训练的现成防御。
- **Method / innovations:** 提出 **P³A (Prompt-Perturbation Poisoning Attack)**：先用规则化 prompt engineering 构造初始毒文档，再注入细粒度字符级扰动（约 1% 文本变化）提升其在 reranker 中的排名，同时保持对抗有效性与可读性；论文总结了揭示 reranker 盲点的实用 prompt 设计原则。
- **Comparison:** 先前投毒方法在有 reranker 时失效；P³A 专为绕过 reranker 设计，强调真实红队场景。
- **Results（自报）：** 摘要称攻击有效性与迁移性强，「even when constrained to poisoning a single document」；具体数值未在摘要给出。Code: github.com/YyyxKun/P3A
- **Link:** https://arxiv.org/abs/2611.41116

### ICLR 2026

#### 2. Escaping Policy Contraction: Contraction-Aware PPO (CaPPO) for Stable Language Model Fine-Tuning
**逃离策略收缩：用于稳定 LLM 微调的收缩感知 PPO**

- **Authors:** Dun Yuan, Di Wu, Xue Liu
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** ICLR 2026 (conference paper)
- **Problem background:** RLHF/PPO 常使输出多样性低于 SFT，暗示 on-policy 优化中 policy support 收缩。论文以 **Support Retention Ratio (SRR)**（SFT 补全在 RL 策略下仍保留不可忽略概率的比例）形式化该问题，并跟踪 token entropy、KL、重复率。
- **Method / innovations:** **CaPPO**：minimum-norm multi-gradient 更新同时优化 reward、entropy、KL，配合把探索推向目标 token entropy 的控制器。
- **Comparison:** 标准 PPO（单一 reward 目标，易收缩）；CaPPO 把 diversity 与 stability 作为一等目标。
- **Results（自报）：** HH-RLHF / Summarize-from-Feedback / UltraFeedback，Qwen2-7B、Qwen2.5-14B、Mistral-7B-Instruct、Llama-3-8B-Instruct 上 win rate 比 PPO 高 **2–4 点**，SRR 高 **0.2–0.3**，解码扫描与 reward scaling / critic variance 下稳健。
- **Link:** https://arxiv.org/abs/2612.08568

#### 3. Grasp Any Region v2: Generalist Multimodal Region Experts at Scale
**Grasp Any Region v2：大规模通用多模态区域专家**

- **Authors:** Yuhao Wang, Haobo Yuan, Haochen Wang, Yueyi Sun, Yunhai Tong, Lu Qi, Zhaoxiang Zhang, Ming-Hsuan Yang, Jason Li
- **Affiliation:** 未在 arXiv 元数据披露（项目页 msalab-pku）
- **Venue:** ICLR 2026 会议版的扩展版（Grasp Any Region）
- **Problem background:** MLLM 擅长整图描述，但在杂乱/交互场景中区域级理解不可靠。会议版 GAR 需自定义视觉模块、训练数据有噪声 caption、且有灾难性遗忘。
- **Method / innovations:** 两步：(1) **GAR-v2 专家**在 2M 区域数据集（过滤 mislabeled/out-of-mask caption）上训练 mask-based region understanding；(2) 通过 privileged dual-teacher on-policy distillation 把 GAR-v2 蒸馏进原始通用 MLLM 得到 **GAR-Lite**（只用 box/crop 输入，冻结 GAR-v2 用 mask+RoI 特征监督区域输出，原 MLLM 监督通用 prompt）。
- **Comparison:** 会议版 GAR-8B；GAR-Lite 对比其 Qwen3.5-9B backbone。
- **Results（自报）：** GAR-Bench 上 GAR-v2-9B 在 VQA 与 captioning 均为 **75.0%**，比 GAR-8B 高 15.1% / 8.3%；11 个通用 benchmark 上 GAR-Lite-9B **81.4%**（backbone 81.7%），区域 benchmark 提升 12.4%–21.7% 并接近教师。
- **Link:** https://arxiv.org/abs/2612.03255

### NeurIPS 2025（camera-ready）

#### 4. Adaptive Quantization in Generative Flow Networks for Probabilistic Sequential Prediction（Temporal GFNs）
**生成流网络的自适应量化：概率序列预测**

- **Authors:** Nadhir Hassen, Zhen Zhang, Johan Verjans
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** NeurIPS 2025 (camera-ready version, 本条为 2026-12 重传)
- **Problem background:** 概率时序预报需校准的不确定性分布，连续值域与 GFN 离散动作空间不匹配。
- **Method / innovations:** **Temporal GFNs**：以时序片段为 state、前向策略逐步生成未来值；创新 (1) 基于 reward 改善与 policy entropy 的 curriculum 自适应量化（动态调整离散 bins）；(2) straight-through estimator 同时输出离散（hard）样本构造轨迹与连续（soft）样本传梯度；trajectory balance loss + entropy 正则，并给出量化误差理论界。
- **Comparison:** 直接把 GFN 用于连续时序需解决离散化与可微性；本文是结构化的概率预报路径，摘要未给与深度时序基线的数值对比。
- **Results（自报）：** 给出量化误差与 adaptive factor 范围的理论界；实验数值需看正文，摘要未列。
- **Link:** https://arxiv.org/abs/2612.03658

### AAAI 2026

#### 5. WorldAgen: Unified State-Action Prediction with Test-Time World Model Training
**WorldAgen：带测试时训练的统一状态-动作预测**

- **Authors:** Chi Wan, Kangrui Wang, Yuan Si, Pingyue Zhang, Manling Li
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** AAAI 2026
- **Problem background:** VLA（vision-language-action）模型靠静态数据预训练结合 world modeling 与 action prediction，部署到 dynamics 变化的新环境时泛化差。
- **Method / innovations:** 共享 Transformer backbone + 双头（world model head 预测未来状态、agent head 按指令预测动作），Mixed Unidirectional Attention Mask 分离两任务；**Test-Time Training (TTT)**：测试时采样探索动作、收集真实状态转移、轻量更新 world model head，再改进动作预测。
- **Comparison:** 静态预训练的 world-model+VLA 方法；WorldAgen 在部署时主动适应。
- **Results（自报）：** CALVIN 与 LIBERO 上基线已达或超过当前 SOTA；少量样本 TTT 后进一步超过现有 SOTA（具体分数见正文）。
- **Link:** https://arxiv.org/abs/2609.08162

### KDD 2026

#### 6. Collaborative Memory Augmentation for Generative Recommendation（OMEGA）
**生成式推荐的协同记忆增强**

- **Authors:** Enze Liu, Zhen Tian, Wayne Xin Zhao
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** KDD 2026 Research Track
- **Problem background:** Generative Recommendation（GR）把 next-item 建为 seq-to-seq，但只用单用户序列内部参数知识，不显式利用跨用户协同信号。
- **Method / innovations:** **OMEGA**：learnable query tokens 做 latent context compression 把用户行为蒸馏为紧凑表示，汇聚为 collaborative memory bank（全局行为模式显式仓库）；target-aware 轻量检索（同时考虑 sequence 级与 target 级相似度）；gated cross-attention 的 context-aware integration 融合检索记忆与本地上下文并抑制噪声。
- **Comparison:** 先前先进 GR 模型（仅内部参数、无显式跨用户记忆）。
- **Results（自报）：** 多个真实数据集「significantly outperforms existing advanced GR models」（摘要未列具体数值）。
- **Link:** https://arxiv.org/abs/2608.01315

#### 7. Hierarchical Residual Policy Optimization for Generative Recommendations（HRPO）
**生成式推荐的分层残差策略优化**

- **Authors:** Kaifeng Guo, Yiming Yang, Jingtong Gao, Guolei Zeng, Fukang Yang, Yukang Liang, Peng Jiang, Qingpeng Cai, Xiangyu Zhao
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** KDD 2026 Research Track
- **Problem background:** GR 自回归解码 Semantic ID（SID），token 位置构成 coarse-to-fine 层级。监督式 next-token 训练只模仿日志轨迹；outcome feedback 只观测到最终曝光 item，把同一 terminal 信号广播到所有 SID token，导致 credit assignment 稀疏、高方差、layer-dependent。
- **Method / innovations:** **HRPO** 后训练框架：先按 feature-based user clusters 做 group-wise reward smoothing 估计 SID prefix 级效用；再分解为 residual token credits 并累积为 credit-to-go；**RRPO** 用 clipped updates、group-normalized advantages、KL 正则做保守 token-wise 改进。
- **Comparison:** 既有 post-training 方法多在 item 级操作、广播 terminal 信号；HRPO 给出 dense、token-aligned 的学习信号。
- **Results（自报）：** 公开数据集 + 大规模商业系统在线 A/B，session-level utility 与关键业务指标一致提升（数值见正文，含代码/artifact）。
- **Link:** https://arxiv.org/abs/2608.00750

### CVPR 2026

#### 8. SpeeDiff: Scalable Pixel-Anchored End-to-End Latent Diffusion Model
**SpeeDiff：可扩展的像素锚定端到端潜扩散模型**

- **Authors:** Bingliang Zhang, Wenda Chu, Yizhuo Li, Linjie Yang, Yisong Yue, Katherine L. Bouman, Yang Song, Qiushan Guo
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** CVPR 2026
- **Problem background:** 常规 latent diffusion 两阶段训练（冻结预训练 VAE），收敛慢。端到端联合训练可让 diffusion loss 梯度塑造 generation-friendly latent，但无约束回传会 latent collapse。
- **Method / innovations:** VAE 与 diffusion 从零联合训练；核心 **Tweedie Pixel Reconstruction (TPR) loss**：用 Tweedie 公式从中间 noisy state 解码 predicted clean latent 提供像素级反馈防坍缩；全 Transformer 架构联合扩展并增强 representation alignment。
- **Comparison:** Vanilla SiT、REPA（两阶段）等。
- **Results（自报）：** SpeeDiff-XL 训练比 Vanilla SiT 快 **>140x**、比 REPA 快 **61x**，ImageNet 256×256 无 guidance FID **1.50**；32x 压缩 VAE 下 ImageNet 512×512 FID **1.53**。
- **Link:** https://arxiv.org/abs/2610.36419

> 补充（CVPR 2026）：**DNF-SR**（Dual-Input and Negative-Aware Feature Fine-Tuning for Real-World Image Super-Resolution，Han et al.，`2609.15120`）——双输入（原 LR + noisy LR）拼接入 diffusion-based editing model 做 one-step Real-ISR，并用 positive/negative 子集在图像与特征空间定义 implicit policy（NF²T）后训练，摘要称 outperform 其他方法。https://arxiv.org/abs/2609.15120

### ACL 2026

#### 9. Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking（RPO）
**高效学习「推理或不推理」：自适应思考的 root-token 策略优化**

- **Authors:** Taehyeon Kim, Hyunsoo Lee, Youngsoo Jang, Moontae Lee
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** ACL 2026 (Oral)
- **Problem background:** LRM 对所有 query 均匀重推理，overthinking；专有模型靠不透明 routing，open-source LRM 缺内化自适应推理的低成本机制。
- **Method / innovations:** **RPO** 只训练初始 root token（如是否触发 `<think>`），用 group relative reward + group-wise advantages 学「何时推理」，大幅降低训练开销与 VRAM。
- **Comparison:** 先前 adaptive-reasoning 方法全序列训练；RPO 聚焦 pivotal branching point。
- **Results（自报）：** 多模型家族/规模上以先前方法约 **2%** 的训练算力学到 difficulty-aware adaptive thinking。
- **Link:** https://arxiv.org/abs/2610.17767

#### 10. Focusing Condition: Inference-Time Self-Contrastive Steering Elicits Better Conditional Text Embeddings in LLMs（SCS）
**Focusing Condition：推理时自对比 steering 改善 LLM 条件文本 embedding**

- **Authors:** Zifeng Cheng, Lingyun Qian, Zhiwei Jiang, Cong Wang, Yafeng Yin, Fei Shen, Ao Zhou, Qing Gu
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** ACL 2026 (Oral)
- **Problem background:** prompt-based 条件 embedding 无需训练/微调，但条件信息与通用文本 embedding 纠缠，质量受损。
- **Method / innovations:** **Self-Contrastive Steering (SCS)**：构造 unconditional general embedding 减去/校正 conditional embedding 使其更聚焦目标条件；通过修改 attention mask 与 positional encoding mask 掉 condition 得到 unconditional 版本，干预 multi-head self-attention；仅多一次 MHSA 计算，training-free、plug-and-play。
- **Comparison:** 纯 prompt 方法。
- **Results（自报）：** clustering、STS、triplet alignment 数据集上跨不同 LLM 无缝改进既有 prompt 方法（具体数值见正文）。
- **Link:** https://arxiv.org/abs/2609.32684

### SIGIR 2026

#### 11. Adaptive Sparsity Optimization with Learnable Soft Top-K and Per-Term Thresholding for Efficient Retrieval
**面向高效检索的自适应稀疏优化：可学习 soft top-K 与逐词阈值**

- **Authors:** Wentai Xie, Parker Carlson, Shanxiu He, Tao Yang
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** SIGIR 2026
- **Problem background:** LLM 做 semantic term expansion 的 neural sparse retrieval 相关性强，但大词表使 query/document 向量过长，检索时延与存储成本高。
- **Method / innovations:** learnable soft top-K + per-term thresholding + FLOPs regularization 协同优化稀疏度。
- **Comparison:** 先前 sparsification 技术（Lion-SP 基线系）。
- **Results（自报）：** MS MARCO 与 BEIR 上显著缩短平均 query/document 长度，检索时延与存储更低而相关性具高度竞争力（数值见正文）。
- **Link:** https://arxiv.org/abs/2610.02572

#### 12. When Context Bites: Detecting RAG Poisoning via Document-Level Attention Collapse（D-SCAN）
**当上下文反噬：用文档级注意力坍缩检测 RAG 投毒**

- **Authors:** Yingtao Ren, Ziyi Zhao, Yiwei Fu, Xiao Luo, Yu-Cheng Chang, Chin-Teng Lin
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** SIGIR 2026
- **Problem background:** 既有检测靠 perplexity/consistency 等输出侧信号；但攻击常诱导 false confidence，毒输出 perplexity 甚至低于良性，使不确定性检测失效。
- **Method / innovations:** 发现攻击生成时 **Attention Collapse** 签名（注意力熵下降、集中到毒文档）；**D-SCAN** 监控文档级 attention dynamics 做轻量检测，甚至在攻击未改变最终答案时也能检出。
- **Comparison:** 输出侧不确定性方法（perplexity/consistency checks）。
- **Results（自报）：** 多个 attack benchmarks 上有效（数值见正文）。Code: github.com/yingtaoren/D-Scan
- **Link:** https://arxiv.org/abs/2608.06947

### WWW 2026

#### 13. Generative Archetype-Grounded Item Representations for Sequential Recommendation（GenAIR）
**生成式原型 grounding 的 item 表示：序列推荐**

- **Authors:** Yifan Li, Jiahong Liu, Xinni Zhang, Hao Chen, Yankai Chen, Wenhao Yu, Jianting Chen, Irwin King
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** WWW 2026 (Oral)
- **Problem background:** 预训练 LLM 提供静态 item 语义，但忽略目标受众定义 item 身份，语义空间与真实行为差距大。
- **Method / innovations:** **GenAIR**：用 LLM 分析 item metadata 推断其「理想目标受众」的 archetype 文本描述，一次 forward 提取 embedding；再用 behavioral calibration objective 把生成原型 grounding 到真实交互行为；可与多数既有 seqrec 模型无缝集成且高效。
- **Comparison:** 仅静态属性编码的 LLM 表示方法与 SOTA baseline。
- **Results（自报）：** 三个真实数据集上显著改进多种序列推荐模型并持续超过 SOTA（数值见正文）。Code: github.com/AI-Santiago/GenAIR
- **Link:** https://arxiv.org/abs/2606.11023

#### 14. MCLMR: A Model-Agnostic Causal Learning Framework for Multi-Behavior Recommendation
**MCLMR：模型无关的因果多行为推荐框架**

- **Authors:** Ranxu Zhang, Junjie Meng, Ying Sun, Ziqi Xu, Bing Yin, Hao Li, Yanyong Zhang, Chao Wang
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** WWW 2026 (Oral)
- **Problem background:** 多行为推荐（view/click/purchase）既有方法缺处理混杂效应的原则框架、异构辅助行为聚合粗糙、跨行为语义鸿沟未对齐且偏置扭曲未处理。
- **Method / innovations:** **MCLMR**（可插入多种 MBR 架构）：构造因果图 + 干预做无偏偏好估计；Mixture-of-Experts Adaptive Aggregation 动态融合辅助行为；Bias-aware Contrastive Learning 对齐跨行为表示。
- **Comparison:** 多种既有 MBR baseline 架构。
- **Results（自报）：** 三个真实数据集上对多种 baseline 均有显著提升（数值见正文）。
- **Link:** https://arxiv.org/abs/2603.25126

### SIGIR 2026 Challenge / Generative Recommendation

#### 15. KUAISHOU Explorer LLM-Rec Challenge 2026: Reasoning Generative Recommendation
**快手 Explorer LLM-Rec Challenge 2026：推理生成式推荐**

- **Authors:** Jiangxia Cao, Hao Peng, Wenlong Xu, Jiaxin Deng, Zhixin Ling, Xingmei Wang, Kun Shang, Can Tang, Zhihuai Cai, Jun Du, Fang Su, Xiaojuan Liu 等（Kuaishou 团队）
- **Affiliation:** Kuaishou（标题与摘要中 OneRec 团队自述；与 SIGIR 2026 社区共同组织）
- **Venue:** SIGIR 2026 community challenge（KUAISHOU Explorer LLM-Rec Challenge 2026）
- **Problem background:** 生成式推荐向「Semantic ID + 自然语言 CoT 推理」演进（OneRec / OneRec-V2 已大规模生产部署，OneRec-Think/OpenOneRec/OneReason），但Preliminary 工作发现引入 reasoning CoT 并不总提升效果。
- **Method / innovations:** **OneReason** 方向：强化 item 与语言的 semantic alignment、引入 structured template-based supervision 做兴趣推理、先进 RL 使推理真正有益于推荐；challenge 旨在推动该前沿问题研究。
- **Comparison:** OneRec/OneRec-V2（自回归 next-item、无自然语言推理）与早期加 CoT 但不稳定获益的工作。
- **Results（自报）：** 摘要为 challenge 介绍，未列数值；强调 scaling potential 已在生产验证、CoT 收益需结构化监督+RL。
- **Link:** https://arxiv.org/abs/2609.39828

### EMNLP 2025 / CIKM 2025 / RecSys 2025 — 本轮诚实缺口

定向查询（会议名 + recommendation/agent/LLM）未返回可核验的新 EMNLP 2025、CIKM 2025、RecSys 2025 正式论文（仅 RecSys 2025 DaQuaMRec workshop 的数据质量短文）。这三个会议已在 2026-12-06 conference-digest 覆盖（EMNLP AAO-DPO、CIKM Zipf-Gramming/CAGED、RecSys Teads rare-conversion），本轮不重复、不臆测。

### NeurIPS 2026（当前投稿，前瞻标注）

> **SADrift**（Inference-Time Self-Aligned Drift for Few-Step Flow Matching，Li et al.，NeurIPS 2026 comment，`2612.11580`）：粗 ODE 步进会压抑生成分布方差，简单加各向同性噪声无法恢复协方差。SADrift 用 velocity-history drift correction（current velocity − past moving average）+ 精确局部 Ornstein-Uhlenbeck 转移的随机精炼，noise scale 由模型对先前扰动的响应校准；**无需重训练/额外 guidance/NFE**。ImageNet-256 SiT-XL/2 上 Euler FID 8.35→**3.82**（10 NFE），Heun2 20 步 **2.00**，VBench 时序一致性在 Wan2.1 蒸馏管线提升。https://arxiv.org/abs/2612.11580
>
> **Test-Time Visual Scaling**（How Should We Scale Visual Generation at Test Time?，Jaiswal et al.，NeurIPS 2026 Evaluations & Datasets，`2612.11710`）：系统评估 sampler-depth、breadth parallel sampling、step-by-step、iterative refinement、hybrid 策略。结论：简单 prompt 与高吞吐场景 parallel sampling 有竞争力，复杂绑定（object/spatial/numeric/relational）下 refinement 更优，step-by-step 不必然继承语言模型的收益；8-step Qwen-Image-2.1-Turbo 的 best hybrid 在 GenEval2/T2I-CoReBench 超 GPT-Image-2.6 (flare) 且与 Nano Banana 2/Pro 相当（某 bench）。https://arxiv.org/abs/2612.11710

---

## 二、一般近期论文（重点机构）

### 推荐 / 广告 / CTR / Sequential Modeling

#### 16. SepLRM: A Foundation Model Paradigm for Recommendation【ByteDance】
**SepLRM：推荐基础模型范式**

- **Authors:** Di Chen, Xijun Xiao, Qin Ren, Weijiang Lai, Zhijian Pan, Zhentao Pan 等
- **Affiliation:** ByteDance（摘要明示两个工业场景部署于 ByteDance）
- **Venue:** arXiv preprint（2026-11）
- **Problem background:** LRM 靠拉长序列/扩容/加算力提升，但边际 ROI 递减、长序列编码成本高，且各阶段/场景重复执行。
- **Method / innovations:** **SepLRM** 把可复用序列编码分离：一个 RFM（encoder-decoder）导出末层 encoder state 作为与候选无关的共享 **KV cache**（保留细粒度行为信息，不同于 candidate-specific logits/聚合 user embedding）；多个 vertical models (VMs) 独立优化，用 candidate-conditioned query 与同一 KV 交互实现高保真迁移；协同设计 cache compression、训练/serve workflow 与分布式 LG-Store。
- **Comparison:** 多个 end-to-end (E2E) LRM 各自全量编码。
- **Results（自报）：** 三个大规模数据集 offline SOTA、transfer rate 约 **100%**；跨模型迭代/推荐阶段/业务场景强迁移；ByteDance 两大工业场景线上 A/B 一致增益，显著改善序列 scaling ROI（数值见正文）。
- **Link:** https://arxiv.org/abs/2611.10356

#### 17. Teacher Retains Full Tokens, Student Merges Efficiently: TM20K【ByteDance】
**教师保留全 token、学生高效合并：20K 超长序列电商广告推荐**

- **Authors:** Xinchun Li, Duoru Zheng, Wenlin Zhao, Haoran Ding, Ziyi Zhou 等
- **Affiliation:** ByteDance（摘要明示部署于字节电商广告推荐系统）
- **Venue:** arXiv preprint（2026-08；comment: ByteDance 20K）
- **Problem background:** 超长行为序列同时建模长期/短期兴趣，但 search/cluster 压缩丢细粒度信息、轻量 target attention 序列提取不足，训练与 serving 成本高。
- **Method / innovations:** **TM20K**：teacher 与 student 都用 full attention（而非纯 target-sequence attention）做有效 scaling；student 侧提出简单 token merge 压缩序列；一次性 heavily trained full-token teacher 通过两阶段 knowledge distillation 提升 student。
- **Comparison:** 既有 search-based/cluster-based 压缩与轻量 target attention；在保持成本近似的前提下把电商序列扩到 20K。
- **Results（自报）：** ByteDance 电商广告部署 **ADSS +1.036%**，training/serving 成本近似在线 SOTA，serving latency 仅 **+5.6%**。
- **Link:** https://arxiv.org/abs/2608.07055

#### 18. Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic（Moira）【Tencent】
**异构流量下场景与价值感知的广告排序扩展**

- **Authors:** Cuiwen Che, Wangbin Sun, Xiaolong Zhai, Xin Shi, Hao Chen, Zijin Yang, Shijie Quan, Shudong Huang, Haijie Gu
- **Affiliation:** Tencent（摘要明示腾讯广告系统：>10,000 ad slots，top 20% 请求占 >80% 收入）
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 均匀扩 dense 参数成本高（全部请求推理成本上升、增量收入集中在少数 slot）、效果差（弱场景信号被稀释）。
- **Method / innovations:** **Moira** 联合设计表达力与推理资源分配：Multi-Scenario Mixer (MoMixer) 在 tokenization 与每个 block 注入场景信息（scenario-aware gating + token prefixes）并稀疏化 token mixing；full/lite 双分支共享 embedding，按 ad slot 商业价值路由（full 分支留给高价值请求）。
- **Comparison:** RankMixer、RankUp（同参数/FLOPs 离线对比）；生产 baseline（线上）。
- **Results（自报）：** 离线 MoMixer 超 RankMixer/RankUp 且 token representation effective rank 更高；线上模型扩到生产 baseline 的 **16.7x 参数**而总 serving 资源仅 **+11.7%**，12 天 A/B **GMV +1.96%**，已全量生产部署。
- **Link:** https://arxiv.org/abs/2612.00834

#### 19. USDB: Scaling Storage for Next-Generation Recommender Systems at ByteDance【ByteDance】
**USDB：字节下一代推荐系统存储扩展**

- **Authors:** Xiaoran Zhu, Jieming Cai, Weiping Yu, Xi Chen, Shu Cai 等
- **Affiliation:** ByteDance
- **Venue:** arXiv preprint（2026-11）
- **Problem background:** 推荐模型消耗越来越长、属性丰富的用户历史，形成「small continuous updates + repeated large reads」的存储不对称。
- **Method / innovations:** **USDB** 统一序列存储（streaming+batch）：CascadeLSM 按时间分级 compaction 物化应用历史；差异化 replica 共享持久文件；partial dumps 从最近状态+versioned history 重构推理输入；hybrid columnar format加速 projection reads；ingestion/inference/training 复用维护结果。
- **Comparison:** Optimized RocksDB sequence baseline（受控对比）。
- **Results（自报）：** 生产迁移记录 mean write latency **−85.8%**、normalized 基础设施成本 **−42.1%**；长历史读取在各 projection/负载下更快；aggregation pushdown 在受限 receive budget 下达普通读 **8.5x** 吞吐。
- **Link:** https://arxiv.org/abs/2611.02618

#### 20. Learning Semantic and Co-engagement Aware Embedding for Item-to-Item Recommendation
**语义与共参与感知的 item-to-item 推荐 embedding**

- **Authors:** Jingbing Wang, Zihan Liu, Yan Yan, Hongwei Wang, Guangtao Wang, Xia Zhang, Rui Luo, Yang Gao 等
- **Affiliation:** 未在 arXiv 元数据披露（摘要称「our short video platform」未具名）
- **Venue:** KDD 2027 Applied Data Science Track（arXiv comment；已标注的未来会议归属）
- **Problem background:** I2I item embedding 既要懂内容语义，也要把「易吸引相似参与」的 item 放近——即使内容不相似。
- **Method / innovations:** 基于 MLLM 的多任务 embedding：主任务 in-batch contrastive（精心筛选的 positive pairs）；辅助任务让模型对 item pair 推理（语义关系+其他信号）预测是否强 co-engagement，促使基座 MLLM 内化参与结构。比较两种辅助实现：大 teacher MLLM 蒸馏行为推理 vs RL 对齐真实 co-engagement。
- **Comparison:** 强多模态 baseline，尤其 cold-start。
- **Results（自报）：** 离线+线上大胜，冷启动尤甚；线上 A/B：I2I retrieval traffic **watch time +31.5%**、整体 **+3.6%**。
- **Link:** https://arxiv.org/abs/2612.10396

#### 21. RecScale: Stack Less, Loop More for Parameter-Efficient Scaling in Sequential Recommendation
**RecScale：少堆叠、多循环的参数高效序列推荐扩展**

- **Authors:** Yuqing Liu, Huiyuan Chen, Jingru Cheng, Geo Zhang, Philip S. Yu
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 加深 stack 时计算深度与参数量同步增长，问：保持性能需要多少独立参数化？
- **Method / innovations:** **RecScale** = recursive parameter sharing + depth-specific low-rank specialization，解耦计算深度与独立 encoder block 数；在 attention HSTU 与 state-space Mamba-2 两种 encoder 上从零联合训练共享权重+adapters。
- **Comparison:** 独立深度扩展的同等 effective depth 模型。
- **Results（自报）：** 四个 Amazon 数据集，effective depth 16、2 blocks × 8 loops 时 encoder 参数 **−87.5%**，平均相对性能损失约 3–4%；加 depth-specific specialization 后 HSTU NDCG@10 平均损失收窄到 **0.94%**、Mamba-2 反而 **+1.50%**，参数仍减 ≥57.7% / 59.0%。Code: github.com/KevinC2015/RecScale
- **Link:** https://arxiv.org/abs/2612.12107

#### 22. More Than a Match: State-Informed Attention for Unified Ranking（RISE）
**不止匹配：统一排序的状态感知注意力**

- **Authors:** Yuwen Hao, Junwei Pan, Jin Chen, Shangyu Zhang, Chao Zhou, Jinchang Zhu, Menglin Yang
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 统一排序中标准 attention 用同一 score 同时表达内容匹配与预测有用性，无法区分 contextual importance。
- **Method / innovations:** **RISE** 插件模块给出显式 score 级通道：Amplitude Modulation（输入依赖衰减控制调节辅助交互强度）+ Phase Alignment（输入依赖相位控制调整低维辅助投影相对方向），产生 signed、query-specific 的 attention score correction，保留 backbone 原生 score-to-weight 规则与 value aggregation。
- **Comparison:** 对应 backbone 基线（多 backbone/多数据集）。
- **Results（自报）：** 平均 AUC 超对应 baseline（数值见正文/表格）。
- **Link:** https://arxiv.org/abs/2612.10205

#### 23. LiveCast: Probabilistic Future-State Forecasting for Survival-Based Watch-Time Prediction
**LiveCast：面向生存分析观看时长预测的概率未来状态预报**

- **Authors:** Xiaolan Zhu, Yuchen Wang, Xueliang Wang, Yifan Wang, Chengwen Fan, Xiaoyu Zhang, Shijun Wang, Lantao Hu
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 直播推荐中用户进房后内容/热度/互动强度快速变化，主流 watch-time 模型只用历史/曝光时观测，忽略入房后直播状态演变的不确定性。
- **Method / innovations:** **LiveCast** 把 probabilistic future-state forecasting 与 discrete-time survival analysis 统一：对 latent future trajectories 边际化 watch-time 分布；multi-scale encoder（long-term baseline + short-term evolution）；probabilistic forecaster 生成多条带置信度的候选未来轨迹；survival predictor 用 stage-specific exit hazards 建模，含 intra-trajectory temporal correspondence 与 inter-trajectory distributional correspondence 两模块；asynchronous dual-stream 训练保持监督与可用信息一致。
- **Comparison:** 仅历史/曝光时观测的既有 watch-time 模型（摘要未列数值对比表）。
- **Results（自报）：** 摘要未给具体数值（见正文实验）；定位为 CTR-adjacent（watch-time 而非 click）。
- **Link:** https://arxiv.org/abs/2612.11107

#### 24. REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance【Kuaishou】
**REAL：rubric 与证据驱动的搜索相关性 agentic 标注框架**

- **Authors:** Yuansu Hao, Yi Lu, Li Wang, Xialong Liu, Peng Jiang
- **Affiliation:** Kuaishou（摘要明示在其 search advertising platform 做线上 A/B；机构以部署上下文标注）
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 工业搜索广告相关性标注人力昂贵、分歧大；既有 LLM 标注只做单阶段，缺整体建模与人工流程协同优化。
- **Method / innovations:** **REAL** 集成 evidence gathering、judgment、review、rubric updating：Judge Agent 用 Analyzers 增强知识判断；Review Agent 对低置信样本做 selective counterfactual verification；Feedback Agent 诊断错误模式找 rubric 缺口，Rubric Agent 提修订并评测后并入后续批次（闭环）。
- **Comparison:** 四个数据集最强 baseline；线上 vs 既有标注流程。
- **Results（自报）：** 离线准确率最高 **+10.7pp**；快手搜索广告线上 A/B **收入 +1.11%**、人工评估 top-8 bad-case 率 **−3pp**。
- **Link:** https://arxiv.org/abs/2612.03806

> 推荐/广告补充条目（摘要级）：
> - **LTV-GPT**（`2612.11153`，WSDM 2027）：生成式 any-horizon customer LTV——order-preserving tokenization（ordinal boundary losses + in-bin offset）、distribution-aware RL（解耦 zero occurrence 与 positive amount）缓解曝光偏差、aggregated value generation 使 block 内购买时点平移不变；公开 benchmark + 两工业数据集上 aggregate LTV 与 user-level accuracy/ranking 平衡最佳。https://arxiv.org/abs/2612.11153
> - **跨域 LLM 诊断**（`2612.09812`）：固定 LLM item embedding 后，identity/semantic permutation、inference-time source removal 等控制显示跨域额外增量「no detectable effects」于 user matching/semantic correspondence；LLM-enhanced 对 SASRec 高 7.85–10.40pp、长尾获益，提醒慎归因于 preference transfer。https://arxiv.org/abs/2612.09812
> - **BASIS**（`2612.01761`）：KG-guided hierarchical SID，frozen-adaptive dual interface（hard codes 转 typed edges + SoftSID residual feature），在 MIND-F / Alibaba-iFashion-small / KGRec-Sound 上对三种 knowledge-aware backbone 一致提升，MIND-F（稀疏 KG）增益最大。https://arxiv.org/abs/2612.01761
> - **UniDot**（`2608.16797`）：FM 内积视角统一 feature interaction 与 sequence modeling（共享 token 空间 + token-mixing bus ∥ sequence-retrieval bus + FM Highway），dual sparse/dense (Adagrad+Muon) + conversion-delay head；TAAC KDD Cup 2026 Industrial track runner-up。https://arxiv.org/abs/2608.16797
> - **OmniPreRank**（`2611.40289`）：多任务 Transformer 在 pre-ranking 内 progressive computation reuse（Shallow/Deep 双头共享 backbone，deep round 从缓存中间状态续算），16,000→2,000→400 funnel，RPM **+2.14%**、保留 full-candidate deep scoring 的 91.1% RPM 增益、prediction machines **−36.7%**，全量生产。https://arxiv.org/abs/2611.40289
> - **AdLoop**（`2612.01814`）：本地生活广告闭环 post-training，四 agent 从原始业务信号构造监督/诊断 benchmark，Ad Understanding Card 做语义接口、Card-Chain Learning 做中间监督；LocalAds-Bench 上 Qwen3-8B 60.24%→**69.67%**，五通用 benchmark 平均仅 −0.44%。https://arxiv.org/abs/2612.01814

### AI / LLM / Agent 系统 / Benchmark

#### 25. Building a Contract-Guided Agent for Big Data at ByteDance【ByteDance】
**为字节大数据构建契约引导的 Agent：证据、计划与可验证结果**

- **Authors:** Bin Liu, Yilei Wang, Yifeng Lu, Yingchao Li, Xiaoyu Li, Yuanpu Ding, Jun Guo
- **Affiliation:** ByteDance
- **Venue:** arXiv preprint（2026-12，领域专用 agent 生产部署）
- **Problem background:** 大数据 agent 须区分「看似合理的诊断 vs 有支撑的原因」「工具调用成功 vs 任务完成」。
- **Method / innovations:** evidence / plan / outcome 三类 contracts（由 versioned domain knowledge 实例化）：engine-aware adapters 保留有界观测与来源；condition-linked feedback 把缺证据路由到 acquisition、缺陷 claim/plan 路由到 bounded revision；scoped human decisions 授权效果/裁决 policy-eligible 未决项，outcome predicates 唯一决定 closure。计划用 DSL **Pacta** 表达，compiler 在 typed schemas + trusted metric/dimension/grain 下确定性降为 SQL，bounded catalog views + dependency closure 约束生成。
- **Comparison:** general-purpose agent（共享 suites）；Spider 上 text-to-SQL baselines。
- **Results（自报）：** 生产 500-case cohort 中事后补上下文使诊断接受率 84.6%→**98.4%**，492 个 outcome-evaluable runs 中确认 recovery **462**；Spider 2,147 题 **88.03%** execution accuracy（无任务特化训练），超所评 text-to-SQL baselines；受控 replay 显示 false completion 更少。
- **Link:** https://arxiv.org/abs/2612.10222

#### 26. SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills【Tencent】
**SkillTide：用演进的技能管理腾讯 ML 平台 Agent**

- **Authors:** Xiaokai Zhou, Qihang He, Keyao Ding, Zhongtao He, Yiwu Ren, Xirui Li, Yang Li, Peng Chen, James Cheng, Xiao Yan, Jiawei Jiang
- **Affiliation:** Tencent
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 企业 ML 平台上 LLM agent 自动完成 train/eval/deploy，其 skills 须随工具/资源/需求在生产中持续适应；既有 skill optimization 假设干净 case、可直接执行反馈、固定评测集，生产中皆不成立。
- **Method / innovations:** **SkillTide**：evidence-based case construction（从多轮 session 恢复任务边界、用 execution records 判定完成）；governed skill evolution（标准化结构、归因、局部修正）；continual evaluation（read-only replay、state-changing 模拟、历史回归检查），形成 data flywheel。
- **Comparison:** 无 SkillTide 时的生产 agent 流程；10 名工程师一周对比。
- **Results（自报）：** 六个月部署（1,277 monthly active users / 30 teams）：skill-deficiency 任务占比 15.29%→**3.05%**（近三月），无缺陷任务占比六周内 68.75%→**89.19%** 并保持 >87%；一周对比平均修复工作量 **−89.8%**，production-confirmed repair >97%。
- **Link:** https://arxiv.org/abs/2612.04441

#### 27. FlashMEM: Bridging Agent Memory and Efficient LLM Inference
**FlashMEM：打通 Agent 记忆与高效 LLM 推理**

- **Authors:** Huanming Shen, Mengyao Xu, Jiahao Wang, Yifan Zhang, Hongtao Chen, Chen Lin, Peilin LI, Ziwei Yuan, Yongwei Wu, Mingxing Zhang
- **Affiliation:** 未在 arXiv 元数据披露（代码 kvcache-ai/FlashMEM）
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 长时程 agent 需要记忆，但「未来会问什么」未知 → 系统越存越多，构造与推理成本双高。洞见：保留访问历史 ≠ 在构造记忆中保留全部历史。
- **Method / innovations:** memory 与 serving 协同设计：memory organization 提供 ready-to-use context 并引导按需访问原始证据；serving 侧利用「相同文本段在不同 prompt 组合中重复处理」做超前缀的 efficient KV reuse。
- **Comparison:** SOTA PIC methods、RAG-with-PIC。
- **Results（自报）：** LoCoMo / LME-S / HaluMem 性能提升 **10.9% / 33.1% / 62.3%**，推理成本降低 **93.4% / 91.1% / 83.2%**；TTFT 比 SOTA PIC 低 30.2%，持久 KV 存储比 RAG-with-PIC 少 84.6%。
- **Link:** https://arxiv.org/abs/2612.11982

#### 28. Harvesting SWE Benchmarks from Wild Vibe Coding Sessions（SessionFarmer）【ByteDance】
**从真实 vibe coding 会话收获 SWE Benchmark**

- **Authors:** Ao Lu, Yuanhao Zeng, Shaocheng Lan, Sijie Xu, Jiacheng Bao, Kuang Yan, Heng Lin, Kan Ren
- **Affiliation:** ByteDance（代码 github.com/bytedance/SessionFarmer；数据 HuggingFace ByteDance/SessionFarmer-CropChat）
- **Venue:** arXiv preprint（2026-11）
- **Problem background:** vibe coding 会话需求跨回合演变、无关会话与 commit 共存、工程努力可跨多 session，难以直接变可复现评测任务。
- **Method / innovations:** **SessionFarmer**：分析 dialogue+commit 历史过滤无关 session、按单一工程目标聚为 work episode；重构 hermetic container、由全上下文合成 task statement、撰写 repo-grounded rubrics 与 unit tests；closed-loop test refinement 用 requirement-breaking mutants + blind solver 降低误拒/误纳。
- **Comparison:** 单回合/单 session 上下文；12 种 model-harness 配置。
- **Results（自报）：** 开放 benchmark **CropChat** 242 tasks / 61 repos / 14 languages + 企业版 CropEnterprise；test refinement 使 balanced accuracy 对 reference patch labels **+7–9pp**；最强配置 Pass@1 **39.3%**，同一模型仅换 harness 就差达 8.4pp（code execution prediction / coding agent 评测的 harness 敏感性证据）。
- **Link:** https://arxiv.org/abs/2611.02440

#### 29. Mortgage-Bench: A Benchmark for End-to-End Mortgage Loan Processing Agents
**Mortgage-Bench：房贷处理端到端 Agent 基准**

- **Authors:** Nathan Sekar, João Aires de Matos, Michael Vandi
- **Affiliation:** 未在 arXiv 元数据披露
- **Venue:** arXiv preprint（2026-12）
- **Problem background:** 既有评测只测孤立 extraction/QA，不测「多文档取证→冲突调和→规则应用→决策 justify」的完整房贷工作流（引用、风险标记、Approve/Suspend/Deny）。
- **Method / innovations:** 合成 benchmark：150 cases（FHA/VA/USDA/jumbo/DSCR × 三难度）；六权重分量 0–1，错决策封顶 0.50，pass 线 0.80。
- **Comparison:** Claude Sonnet 5.5、GPT-5.6 Luna、Gemini 3.8 Flash（每 case 3 tries）与无 LLM 的文档启发式。
- **Results（自报）：** 标准 prompt（少给阈值、要求 prefer Suspend）下 Sonnet 5.5 与 Luna pass 约 **38%**、Gemini Flash **0%**；启发式选对决策 97/150 却 pass 0。prompt 给全阈值+政策后 Sonnet/Luna pass **74.7% / 70.7%**、决策对 87–88%，Gemini Flash 决策准 91% 仍 pass 0——extraction/citation 强于 readiness。
- **Link:** https://arxiv.org/abs/2612.11965

> Agent/LLM 补充条目（摘要级）：
> - **LLM Capability Is Not a Scalar**（`2612.12138`）：提出 Reasoning Path Consistency (RPC，lexical/structural/semantic) 与 Parametric Sampling Fingerprints (PSF，三参数 Pass@k 曲线)；16 模型 × 4 benchmark 中 Pass@1 相近的模型 semantic RPC 可差 0.17、Pass@4 差达 10pp；释放 14,536 条 reasoning attempts。https://arxiv.org/abs/2612.12138
> - **Coding Agents (Don't) Adhere to Process Requirements**（`2612.12229`）：从 51 个 instruction sources 抽 771 条流程要求并做语义变异，4 模型 × mini-SWE-agent × 100 SWE-bench Pro tasks；原始要求下遵循率仅 **38.4%–52.5%**，删掉要求后仍以 28.2%–42.4% 遵循（说明评测只看 patch-vs-test 测不出流程遵守）。https://arxiv.org/abs/2612.12229
> - **EconSecBench**（`2612.12320`）：48 场景 × 10 模型 = 2,880 episodes 测 agent 经济安全；对抗下 10 模型损失率 **5.6%–74.3%**，良性场景 9/10 模型也会亏钱。https://arxiv.org/abs/2612.12320
> - **Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own**（`2612.11691`）：以 teacher 自然错误为 tracer，证明 imitation 权重 1−p（student 从不给出时最重→导入错误）、selection 权重在 p=0 消失（只强化共有错误）；审计部分同意标签删 79% 额外错误（vs 不同意处 21%），RL 下新问题再多删 5.0 点，跨 GSM8K/MATH/code。https://arxiv.org/abs/2612.11691
> - **HaFT**（`2612.11315`）：138,884 modules / 42 pairs 预训练-后训练 LLM 分析显示 update 本身高秩，但与预训练参数元素幂的 Hadamard division 谱呈 power-law decay（指数 >3、低数值秩）；HaFT 以「预训练参数幂 × 可学低秩矩阵」参数化 update，匹配/超过 full FT 而峰值显存 **−67.13%~−79.95%**、受限显存下吞吐最高 **46.14x**。https://arxiv.org/abs/2612.11315
> - **CurveK【Alibaba】**（`2612.05252`，代码 Alibaba-VELLDEPTH/CurveK）：理论指出 arm-level reward/draft 统计不直接刻画当前 batch 的 position-specific acceptance；CurveK 从 verifier 已返回的 accepted-token depths 估计 batch throughput curve 并选峰值 draft length，无需额外训练/改验证；8B/70B vLLM 混合负载下吞吐超基线。https://arxiv.org/abs/2612.05252
> - **LookAgain-CUA**（`2612.12163`）：把「何时重新看截图」建为 learning observation boundaries，BoundaryTrace 用 step-traced evidence 把单操作示范转为多操作监督 + cost-aware RL；OSWorld strict success 48.2%→**55.0%**、model calls −31%、推理成本 −46%。https://arxiv.org/abs/2612.12163

### 生成模型 / Games / Code Execution（补充）

- **ARMem**（Autoregressive Latent Memory for Streaming Video Generation，Wang et al.，`2612.12341`）：memory 表示为紧凑 latent tokens，与 video tokens 在共享 diffusion transformer 中联合去噪逐步演化（prev memory 引导合成、new content 写入下一 memory），Dual-LoRA Self-Attention 解耦优化冲突，Historical Readout Task 显式监督保留 subject identity 等未来有用信息；LTX/Wan 上长时程与 bounded memory 下质量改善。https://arxiv.org/abs/2612.12341
- **One Agent, Many Teams: Learning Pokémon VGC Doubles from Human Replays**（Xin Li，`2612.12357`，games）：双人、部分可观测、同步联合动作（bring-4/lead-2 preview 不可逆）。行为克隆（人 replay）+ 小 team pool PPO（先 scripted 后 frozen self-play snapshots 混合）+ learned preview model。发现：把 team 留出 BC 几乎不影响表现，PPO 训练过的 team 玩得最好；同人气但未见 PPO 的 team 介于两者之间——PPO 与 replay 频次各解释一部分。https://arxiv.org/abs/2612.12357
- **TraceForge**（What questions can your data answer?，`2612.10029`，code execution prediction 相关）：从 process records 构建可验证 QA——deterministic code 执行事件抽取并记录 evidence sources，规则检查判定每条 record 支持 Direct/Predictive/Counterfactual/Explanatory/Clarification 哪类问题，全程 human review；在 cyber reports、Unitree H2 logs、MuJoCo trajectories、simulated diabetes healthcare 四域做 expert acceptance 分析。定位为「代码执行产生可验证证据」而非 code execution outcome prediction 本身，如实标注。https://arxiv.org/abs/2612.10029

---

## 三、跨论文判断（本文综合，非论文自报）

1. **推荐主线是「序列编码复用」而非单纯堆规模：** SepLRM（KV cache 分离）、TM20K（teacher-full/student-merge 蒸馏）、USDB（存储层复用）、RecScale（loop 复用参数）四篇从模型/训练/存储三个层面回答同一问题——长序列成本如何摊薄。线上数字最硬的是 TM20K（ADSS +1.036%、latency +5.6%）与 Moira（16.7x 参数、资源 +11.7%、GMV +1.96%）。
2. **生成式推荐进入后训练阶段：** KDD 2026 的 OMEGA（协同记忆）与 HRPO（token 级 credit assignment）分别补「跨用户信号缺失」与「item 级信号广播」两块短板；SIGIR'26 Kuaishou challenge 把 CoT 推理的收益条件化（structured supervision+RL）——与「CoT 不总有效」的 preliminary 发现呼应。
3. **Agent 评测从结果转向过程：** Contract-Guided Agent（outcome predicates 定成败）、SkillTide（生产 case 构造+持续评测）、Coding Agents Process（遵循率仅 38–53%）、Mortgage-Bench/EconSecBench（决策对了也可能不及格）共同表明：只看最终通过率会系统性高估 agent 可靠性，process/evidence/outcome 分离是本轮最一致的主题。
4. **训练信号的「归属」问题在多域复现：** Imitation vs Selection（错误谁的）、HRPO（奖励归哪个 SID token）、LiveCast（未来状态不确定性谁负责）本质同构——监督信号的粒度与来源决定能学到什么。
5. **诚实缺口：** EMNLP 2025 / CIKM 2025 / RecSys 2025 本轮无新核验条目；dedicated CTR 无新强论文（最接近者均为 watch-time/LTV/ad-ranking）；多数论文实验数字仅摘要级，完整表格需读全文；affiliation 大量未披露，不以部署公司反推作者机构。

## Sources

- arXiv Export API（`export.arxiv.org/api/query`）12 条主题/机构查询 + 8 条会议定向查询，2026-12-09 检索；`arxiv.org/abs` 逐条核验标题/作者/comment。
- 本报告为 synthesis，无 `raw/` 变更；`sources: [arxiv.org]`。
