---
title: arXiv Daily - 2027-01-01
type: synthesis
created: 2027-01-01
updated: 2027-01-01
sources: []
tags: [arxiv, daily, llm, recommendation, advertising, agents, sequential-modeling]
---

# arXiv Daily（2027-01-01）

> 覆盖窗口：基于 arXiv cs.CL / cs.IR / cs.LG / cs.AI recent 列表（2026-12-30 至 2026-12-31 提交批次）人工筛选。
> 说明：以下为摘要级整理，未阅读全文；“机构/公司”以论文作者公开署名信息为准，未显式标注机构的条目记为“未在摘要页显式标注”。

## 1. LLM / Reasoning / Efficiency

### 1.1 Reprise: Adapting Post-Trained Reasoning Language Models for Looping
- **Authors**: Miles Williams, Rui Li, Young D. Kwon, Stylianos I. Venieris
- **Institution/Company**: 未在摘要页显式标注（作者署名见 arXiv 页面）
- **arXiv**: https://arxiv.org/abs/2612.48999 (cs.CL, 2026-12-30)
- **Abstract (摘要要点)**: Looping 通过在 latent space 重复应用部分层来扩展计算深度，但已有工作多为从头训练 looped LM 或改造 base model，前者成本高、后者难匹敌 post-trained reasoning model。论文提出 Reprise，将已有 post-trained reasoning LM 改造成 looped model。
- **Key innovations**:
  - **Loop Residual Injection**：在现有模型中引入循环的架构机制。
  - **Initial-policy Distillation**：用模型自身 reasoning traces 做蒸馏来适配循环结构。
  - 在多项 reasoning benchmarks 上，相比 Qwen3-0.6B 平均提升 10.5 分，相比 Qwen3-1.7B 提升 5.0 分。

### 1.2 CD-Spec: Lossless Cross-Block Self-Speculative Decoding for Continuous Diffusion Language Models
- **Authors**: Keyi Li, Ziao Xiao, Yufei Ma
- **Institution/Company**: 未在摘要页显式标注
- **arXiv**: https://arxiv.org/abs/2612.49068 (cs.CL/cs.LG, 2026-12-30)
- **Abstract (摘要要点)**: Continuous diffusion / flow LM (CDLM) 通过迭代双向 refine 获得强推理与代码能力，但 blockwise 生成中每个 block 必须等 T 步完成才启动下一块，限制解码速度。作者观察到 block 的中间预测 token 序列常在 T 步前就与最终输出一致。
- **Key innovations**:
  - **CD-Spec**：training-free、算法上 lossless 的跨 block self-speculative 解码流水线，用中间预测作为 provisional prefix 并行推进当前及后续多个 block。
  - 支持 prefix 确认后复用下游已完成步骤、prefix 变化时 hot-swap、以及用 bounded Vault 缓存/恢复轨迹。
  - 引入 marginal-cost gate 控制 speculative depth，避免宽 block 计算饱和。
  - 在 4 个模型（Lafa/LLaCO/Sigma）6 种配置、4 个 benchmark 上实现 **1.50×–4.94×** 平均解码加速，且不改变原生采样规则。

### 1.3 CoTs as Probabilistic Programs: A Programmatic View of Thinking Step-by-Step in Language Models
- **Authors**: Kyle Richardson, Yu Feng, Poorva Garg, Junyan Cheng, Guy Van den Broeck, Dan Roth
- **Institution/Company**: 未在摘要页显式标注（作者含 UCLA/UPenn 等常见机构背景，但页面未结构化给出；以页面为准记为未显式标注）
- **arXiv**: https://arxiv.org/abs/2612.48746 (cs.CL, 2026-12-30; comments: NeurIPS 2026)
- **Abstract (摘要要点)**: Chain-of-Thought (CoT) 已广泛用于 prompting、test-time inference、tuning、interpretability，但缺乏统一形式化框架。论文提出用 probabilistic programs 建模 CoT 推理。
- **Key innovations**:
  - 提出 **Copper**：小型离散 probabilistic programming language，将推理步骤建模为随机选择、分支编码依赖、trace likelihood 评分执行、答案作为返回值。
  - 通过可达性语义分析 trace likelihood，指出仅靠 likelihood 可能误导推理评估。
  - 增加可微算子用于组合 score/feedback，统一 CoT scoring、evidence aggregation、feedback propagation、model tuning、step-level sensitivity analysis。
  - 给出新的 test-time inference 与分析方法案例。

### 1.4 Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts
- **Authors**: William Watson, Nicole Cho
- **Institution/Company**: 未在摘要页显式标注
- **arXiv**: https://arxiv.org/abs/2612.48925 (cs.CL/cs.AI/cs.IR, 2026-12-30)
- **Abstract (摘要要点)**: 长时程 LLM agent 持续累积交互历史，但 active context 有限；在未来任务未知时，必须决定上下文压缩时保留什么。论文将其形式化为 bounded online semantic retention（固定预算 B 下的在线 admit/evict 决策）。
- **Key innovations**:
  - **SAVOR**（Slate-Aware Valuation for Online Retention）：联合评分 B+1 个候选移除项。
  - 用 trajectory 结束后的 one-step hindsight judge 生成 pairwise supervision，保持推理时 causal。
  - 在 LoCoMo / PersonaMem-v2 / PerLTQA 上分别缩小 random-to-oracle gap 的 37.8%/39.3%/59.4%，优于最佳 heuristic 与 Gemini rater。
  - CPU 上决策延迟 8-12 ms，可在噪声流中 gatekeep、在高证据流中 curate。

## 2. Recommendation / Sequential Modeling / CTR / Advertising

### 2.1 CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation
- **Authors**: Pinbo Wang, Zhijie Lai, Yimei Zhang, Ruiji Xu, Linan Zhu, Zhi Liu, Guojiang Shen, Xiangjie Kong, Xiao Han
- **Institution/Company**: 未在摘要页显式标注
- **arXiv**: https://arxiv.org/abs/2612.48366 (cs.IR, 2026-12-30)
- **Abstract (摘要要点)**: 长交互历史存储便宜但读取昂贵；next-item prediction 需要在有限 readout budget 下读取，并且读规则要能跨 catalog 迁移。现有推荐系统难以同时满足“可归因的收益”和“换 catalog 后可存活”。
- **Key innovations**:
  - **CMR**：将固定预算 readout 组织为 controlled comparison，并将最关键的 selective readout 锚定在离线构建、冻结的 content keys 上。
  - 通过 controlled comparison 区分收益来自“读取更多”还是“选择更好”。
  - frozen content keys 使 catalog 变化只需重建 keys，降低对 learned identifier keys 的依赖与退化风险。
  - 在 Amazon Books 与 Yelp18 上优于基线；代码：https://github.com/wpb2007/CMR 。

### 2.2 Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation
- **Authors**: Siran Chen, Songming Zhang, Yunqi Mi, Yuxiao Luo, Beibei Kong, Lei Cheng, Chengxiang Zhuo, Zang Li
- **Institution/Company**: 未在摘要页显式标注
- **arXiv**: https://arxiv.org/abs/2612.48268 (cs.IR, 2026-12-30)
- **Abstract (摘要要点)**: 主流 generative recommenders 依赖 serial decoding（autoregressive SID 或多步 denoising），离散 diffusion 虽提升一致性但推理仍串行、成本随步数/beam 增长。
- **Key innovations**:
  - **SwiftDiff**：one-pass diffusion 框架，把跨位置依赖从 serial denoising depth 转移到 parallel width。
  - **JUMP**（Joint User-Conditioned Mixture Prediction）：用共享单次 backbone evaluation 的并行分支建模 joint SID distribution。
  - **FlashJUMP**：融合 GPU 算子支持高效全目录评分；**HAT**（History-Aware Tilting）用历史行为偏好微调分布。
  - 在 6 个 Amazon benchmarks 上以数量级更低延迟获得更优准确率；JUMP 作为 plug-and-play decoder 可将 3 个 diffusion backbone 加速 23-140× 且无精度损失。

### 2.3 From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency
- **Authors**: Zida Liang, Shuhang Chen, Wencai Ye, Chaoyi Wang, Wenbin Luo, Wenjin Wu, Peng Jiang
- **Institution/Company**: Kuaishou（论文含 Kuaishou App 在线 A/B 测试与部署信息）
- **arXiv**: https://arxiv.org/abs/2612.48404 (cs.IR/cs.AI/cs.CL, 2026-12-30)
- **Abstract (摘要要点)**: 将 pretrained LLM 用于工业 generative retrieval（直接从用户上下文生成 semantic IDs）面临三难：域知识/推荐能力适配且不破坏通用能力、长文本用户画像在有限输入预算下利用、以及高吞吐候选生成。
- **Key innovations**:
  - **KAD** 统一框架：**WideTuning** 扩展 FFN trainable channels；结合 multi-task continued pretraining + retrieval SFT，支持 SID grounding、域知识获取、个性化检索。
  - 长画像压缩为少量 soft tokens，并用 **InterGate**（轻量 interaction-driven gating + intermediate-layer residual fusion）动态加权。
  - **GRBeam**：利用 stateless suffix replay 支持 hybrid-attention LLM 的高效 wide-beam SID 生成，降低 decoding-state 内存开销。
  - Kuaishou 电商广告场景在线 A/B 提升收入 **+2.23%**，已部署服务 4 亿+ DAU。项目页：https://github.com/Greek-Guardian/KADllm 。

### 2.4 BeyondHit: Training a Reference-Guided Agent for Product Grid Advertising with DC-GRPO
- **Authors**: Peng Shi, Shiyu Tian, Jiajin He, Tong Guo, Tianyu Chang, Shanshan Li, Zining Chen, Zixin Ding, Yafeng Ma, Qinglin Lu
- **Institution/Company**: 未在摘要页显式标注
- **arXiv**: https://arxiv.org/abs/2612.48115 (cs.AI, 2026-12-30)
- **Abstract (摘要要点)**: 商业广告需要为同一商品生成多种九宫格布局并保持事实一致。历史成功广告（hits）可复用创意结构但不可直接复用商品事实。BeyondHit 用历史广告构建“共享创意属性连接的 cluster graph”，为目标商品生成替代九宫格广告。
- **Key innovations**:
  - 训练唯一可学习组件是 language policy：从 graph 选首个 reference，读更新后的菜单，决定是否再选第二个 reference，最后生成给 frozen renderer 的 grounded nine-panel plan。
  - 提出 **DC-GRPO**（distribution-corrected group relative policy optimization）解决 whole-grid outcome 下的稀疏/长程 credit assignment：构造覆盖所有合法 second-turn label 的 groups，做 selection contrast + within-label contrast，并将信号路由到关键决策 token。
  - 50 次更新后，DC-GRPO 在 279 个验证商品中 47 个选择单 reference 停止，而 GRPO 与 action-advantage control 均为 0；在 9 个 held-out 分歧样本中单 reference 覆盖卖点 checklist 9/9 优于双 reference 的 4/9。

### 2.5 From Mind to Action: Reinforcement Fine-Tuning based E-commerce Customer Behavior Prediction with Theory of Mind
- **Authors**: Chunkit Chan, Yifan Gao, Xin Liu, Xiaoman Pan, Jianshu Chen, Weizhi Zhang, Xinyang Zhang, Binxuan Huang, Jingguo Liu, Nasser Zalmout, Xian Li, Yangqiu Song
- **Institution/Company**: 未在摘要页显式标注（作者来自学术/工业混合背景常见，但页面未结构化列出）
- **arXiv**: https://arxiv.org/abs/2612.48600 (cs.CL, 2026-12-30)
- **Abstract (摘要要点)**: 电商场景理解用户心理状态对推荐、情感分析等任务重要，但现有方法多依赖任务特定架构与浅层行为模式。论文引入 ToM 视角建模用户心智状态。
- **Key innovations**:
  - **ECommerceToM**：面向电商用户行为理解的 Theory-of-Mind benchmark，使用 Belief-Desire-Intention (BDI) 框架标注潜在心智状态，覆盖 ECInstruct 衍生的 6 类任务。
  - 提出 **BDI-enhanced reinforcement fine-tuning (RFT)**，把结构化 mental-state supervision 引入训练，提升跨任务推理与迁移。
  - 在 in-domain 与 OOD（未见商品/指令）设置下相对 SOTA 基线均有一致提升。

## 3. Agents / Games / Interactive Simulation

### 3.1 SoulStage: Interactive AI Companions in a Simulated Society
- **Authors**: Zhaoqi Wang, Zijian Zhang, Jiamou Liu
- **Institution/Company**: 未在摘要页显式标注
- **arXiv**: https://arxiv.org/abs/2612.47907 (cs.AI, 2026-12-30)
- **Abstract (摘要要点)**: 面向可持续对话与虚拟环境自治行为的 AI companions，研究不同时间尺度上的相互影响。SoulStage 支持人类持续参与与多 AI companion 共存的社会模拟。
- **Key innovations**:
  - **Dual message loops**：agent 可在完整回复前给出非言语反馈，并在 deliberation 期间根据用户新输入和环境变化调整动作。
  - **Persistent memory hierarchy**：通过 graph 检索相关经验，并通过 consolidation/reflection 更新行为倾向与定向社会关系。
  - 支持插件级 bounded recursive self-improvement：基于运行时故障诊断生成并验证程序补丁。
  - 代码：https://github.com/（论文摘要提及 GitHub repository，具体链接见论文页面/源码）。

## 4. Quick Signals（值得继续跟踪）

- **Long-horizon agent memory/retention**：SAVOR（2612.48925）给出在线记忆保留的可训练方案，与推荐/Agent 长上下文管理相关。
- **Generative retrieval / generative recommendation 工业化**：KAD（2612.48404）与 SwiftDiff（2612.48268）分别代表“LLM 语义ID检索工业落地”和“并行扩散推荐解码”两条路线。
- **Advertising creative agent**：BeyondHit（2612.48115）把“参考广告结构复用 + 事实接地 + RL credit assignment”结合，贴近广告素材自动化。
- **Reasoning efficiency**：Reprise（2612.48999）与 CD-Spec（2612.49068）分别从 looped reasoning 与 diffusion decoding 加速切入。

## 5. Suggested follow-ups

- 对 KAD / SwiftDiff / CMR 做横向对比页：`wiki/comparisons/generative-retrieval-vs-generative-recommendation.md`（关注 ID/序列建模、解码成本、跨 catalog/全库评分）。
- 对 BeyondHit / ECommerceToM 建广告与电商行为建模专题：可补 `wiki/concepts/generative-ad-creative.md`、`wiki/concepts/theory-of-mind-for-ecommerce.md`。
- 对 Reprise / CD-Spec / SAVOR 建“推理与记忆效率”专题：looped reasoning、speculative/diffusion decoding、online memory retention。
