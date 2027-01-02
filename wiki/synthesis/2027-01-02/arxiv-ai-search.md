---
title: arXiv AI/LLM/RecSys/CTR/Games 搜索报告（2026-12-28 至 2026-12-31）
type: synthesis
created: 2027-01-02
updated: 2027-01-02
sources: []
tags: [arxiv, llm, recommendation, ctr, advertising, sequential-modeling, agents, games, retrieval]
---

# arXiv AI/LLM/RecSys/CTR/Games 搜索报告（2026-12-28 至 2026-12-31）

> 数据来源：arXiv Atom API（`cs.AI` / `cs.CL` / `cs.IR` / `cs.LG` 近期提交，按 `submittedDate` 降序抓取；2027-01-02 执行）。  
> 说明：arXiv feed 通常不返回机构/公司 affiliation 字段；下文“机构/公司”栏标注为“(feed 未提供)”时，表示 API 未暴露该信息，需点开 arXiv 页面确认作者单位。选取覆盖用户关注领域：AI、LLM、Recommendation、Advertising/CTR/CVR、Sequential Modeling、Games/Agent。

## 总览

- 抓取窗口：2026-12-28 ~ 2026-12-31（共去重 85 篇候选，精选 18 篇）
- 主题分布（精选）：LLM Agent/推理/记忆 8 篇；Recommendation/Retrieval 6 篇；CTR/Advertising/成本攻击 2 篇；Sequential/时序行为建模 2 篇
- 观察：
  - Agent 方向从“能做事”转向“何时等待/何时自主/如何审计证据”，开始显式建模 autonomy-risk tradeoff。
  - RecSys 与 LLM 的交汇点集中在：长周期用户记忆（latent memory）、weight-space 编程改推荐目标、生成式搜索中的曝光/引用偏差。
  - CTR/广告相关工作在本窗口更偏“推理成本攻击/鲁棒评测/位置偏差”而非传统 CTR 模型结构；经典 CTR 排序建模论文在该窗口样本中较少。

## 精选论文

### 1) LLM / Agent / Reasoning

#### 1. Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior
- **作者**：Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain et al.
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.51184v1](http://arxiv.org/abs/2612.51184v1) | cs.AI, cs.CL
- **摘要要点**：研究多 Agent 交互中，极少量跨 Agent 上下文是否足以改变后续行为。以评测作为受控行为探针：固定 7B instruction-tuned 模型生成的回复，让评审模型在不同最小上下文条件下打分/判断。
- **关键创新**：把“评审”当作行为探针，隔离“生成内容”与“上下文泄漏/影响”两个变量；关注最小上下文即可诱发的行为偏移，对多 Agent 系统安全与评测可信性有直接意义。

#### 2. The Cost of Autonomy for AI Agents with Hidden Errors
- **作者**：Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.45280v1](http://arxiv.org/abs/2612.45280v1) | cs.AI
- **摘要要点**：面向可自主执行高风险动作（付款、改订等）且错误无即时信号的 Agent，研究如何在全程高概率保证累计伤害不超过预算。分析稳定错误率+完美审稿人场景下的启动测试充分性，以及错误率漂移时的策略问题。
- **关键创新**：将 Agent 自主权形式化为“错误隐藏 + 累计伤害预算”约束下的决策问题，为自治程度与审计/抽检强度的权衡提供可计算框架。

#### 3. Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions
- **作者**：Sabrine Ennaji, Daria Smirnova, Maddie Gibbons, Peter Garraghan
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.45306v1](http://arxiv.org/abs/2612.45306v1) | cs.CR, cs.AI
- **摘要要点**：针对“能力层允许但任务授权层越界”的工具调用，指出现有 policy guard 常依赖 Agent 自选证据，导致证据不完整/选择性呈现时越权动作被放行。提出从 authorization observability 视角审视问题。
- **关键创新**：将安全失效归因于“证据选择权”而非仅规则本身；强调证据采集与执行解耦，对工具型 Agent 的权限系统设计有实用价值。

#### 4. To Wait or Not to Wait: When Timely Replies Matter for Interactive Agents
- **作者**：Qiang Ma, Zhiyuan Wang, Ziyuan Qin, Lequan Yu
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.50894v1](http://arxiv.org/abs/2612.50894v1) | cs.CL, cs.AI
- **摘要要点**：多步任务中人类监督转为高层意图与中途纠偏，Agent 需决定“等反馈”还是“先执行”。论文形式化 Wait-vs-Delay 边界：早提交不会丢弃回复，只会延迟回复，并在 stopping games 与对话场景审计等待收益。
- **关键创新**：把人机交互时机建模为显式决策边界，而非简单超时策略；为交互式 Agent 的延迟-风险控制提供评测视角。

#### 5. Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents
- **作者**：Florin Cuconasu, Kwei-Herng Lai, Mohammad Alqudah
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.50973v1](http://arxiv.org/abs/2612.50973v1) | cs.CL
- **摘要要点**：自进化 Agent 通常依赖单一奖励/测试信号，但面向群体服务时，改进信号分散在多人多轮对话中。论文研究在缺乏显式标量信号时，如何从群体层面发现能力缺口。
- **关键创新**：提出“群体级缺口检测”问题设定，将 self-improvement 的前提从单次反馈扩展到分布式证据聚合。

#### 6. Constant Share: Compute-Optimal Recursive Self-Improvement
- **作者**：Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, Sheng He
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.45343v1](http://arxiv.org/abs/2612.45343v1) | cs.LG, cs.AI
- **摘要要点**：自改进系统（改 prompt/code/agent）共享同一模型调用预算，但何时停止改进转入部署缺乏原则。基于大量 prompt optimizer/GEPA/HyperAgents 运行日志，发现跑到“改进完成”可能比不改进基线更差。
- **关键创新**：用真实运行日志质疑“持续自改进”默认假设，提出计算预算分配的经验/原则问题，对递归自改进的停止准则有警示意义。

#### 7. EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models
- **作者**：Beichen Huang, Zongxi Li, Haoran Xie
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.50633v1](http://arxiv.org/abs/2612.50633v1) | cs.CL, cs.AI, cs.IR
- **摘要要点**：现有对话记忆架构重度依赖强 LLM 做历史改写、检索规划与精确推理，对小模型不友好。在 3 个开源家族、10 种设置中，5 个已发布记忆系统在 50 次对比里有 39 次不如原始轮次检索。
- **关键创新**：用系统性实证揭示“复杂记忆管线”对小模型的负收益；推动面向小模型的低开销记忆设计（与本地/端侧 Agent 强相关）。

#### 8. Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models
- **作者**：Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.45303v1](http://arxiv.org/abs/2612.45303v1) | cs.AI, cs.CL, cs.IR
- **摘要要点**：多跳问答中 Agent 需跨文档组合事实。Q-PAIR 将问题作为预测，用于在构建符号世界模型时引导证据获取与整合，观察预测与记录事实的一致性。
- **关键创新**：把“提问”转化为主动预测信号，连接 evidence acquisition 与 symbolic world model 更新，适合可解释的多跳检索/推理。

### 2) Recommendation / Retrieval / Advertising / CTR

#### 9. LaMR: Latent Memory for Long-Horizon Recommendation Agents
- **作者**：Chengliang Liu, Haohao Qu, Wenqi Fan, Qing Li
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.50101v1](http://arxiv.org/abs/2612.50101v1) | cs.IR
- **摘要要点**：面向长周期 Recommendation Agent，指出文本记忆需要额外 LLM 调用改写、阻断梯度、丢失协同信号；连续 latent memory 可避免解码但在 RecAgent 场景存在障碍。提出 LaMR 解决长历史读取与记忆表达问题。
- **关键创新**：将“latent memory”引入推荐 Agent，试图同时保留协同信号与长上下文效率；是 LLM4Rec 从文本记忆走向连续记忆的代表方向。

#### 10. WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems
- **作者**：Hongxu Ma, Hanchen Yang, Chenghou Jin, Jiaqi Wang, Wenqi Rao, Han Zhou et al.
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.50459v1](http://arxiv.org/abs/2612.50459v1) | cs.IR
- **摘要要点**：探索 Weight-Space Programming（WSP）在推荐中的实用性：让 LLM 直接理解/修改神经网络权重，以快速响应平台目标变化（如缓解 popularity bias），而不必等待大量用户反馈。
- **关键创新**：把“改模型权重”变成可编程接口，用于推荐目标的快速调控；对推荐系统的策略迭代/运营目标对齐提供新思路（也带来可控性与安全性问题）。

#### 11. GainRank: Marginal-Gain Reranking for Deep-Research Agents
- **作者**：Haodong Chen, Shuai Wang, Shengyao Zhuang, Guido Zuccon, Teerapong Leelanupab
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-30 | [2612.49492v1](http://arxiv.org/abs/2612.49492v1) | cs.IR
- **摘要要点**：Deep-research agent 在多轮搜索中需要“新增信息量”而非重复相关文档。GainRank 按 marginal gain 重排，偏好与主问题相关且未被已访问文档覆盖的候选。
- **关键创新**：将信息增益/覆盖度显式引入 agentic retrieval reranking，缓解相关但冗余的证据占位问题。

#### 12. Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation
- **作者**：Chengliang Liu, Liang-Bo Ning, Wenqi Fan, Qing Li
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.50090v1](http://arxiv.org/abs/2612.50090v1) | cs.CL, cs.AI, cs.CR, cs.IR
- **摘要要点**：RAG 给 reasoning LLM 带来推理成本攻击面：单条注入 passage 可诱导超长 CoT。现有攻击在 reward 评估时需完整解码，训练成本与输出长度耦合。本文研究 prefill-only 攻击/防御与冲突诱导犹豫。
- **关键创新**：将“成本攻击”从 decode-time 优化转向 prefill-only，降低攻击训练成本；对部署侧的推理预算/广告计费式成本风险有警示。

#### 13. From Brand Preference to Position Bias: How Marketing Claims Reshape LLM Product Recommendations
- **作者**：Xi Chu
- **机构/公司**：Trine University
- **arXiv**：2026-12-30 | [2612.49494v1](http://arxiv.org/abs/2612.49494v1) | cs.IR
- **摘要要点**：分析 3 个 LLM 的 2,219 次产品选择。无营销文案时 incumbent 全胜；加入营销 claim 且 challenger 排第一时，90 组比较中 44 组 challenger 占优。揭示营销文案与位置偏差对 LLM 推荐的共同作用。
- **关键创新**：用可控对照拆解“品牌偏好/营销话术/位置偏差”对生成式推荐的影响；对 LLM 购物推荐与广告合规评测直接相关。

#### 14. SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with Graph Foundation Models
- **作者**：João Pedro Rodrigues Mattos, Donald Loveland, Shubham Vij, Kyle Montemayor, Matthew Kolodner, Arlei Silva et al.
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.49730v1](http://arxiv.org/abs/2612.49730v1) | cs.IR, cs.AI
- **摘要要点**：面向真实推荐系统中的十亿级 link prediction/retrieval，Graph Foundation Model 需要兼顾跨域结构模式与高效索引检索。SURF 针对检索兼容的结构适配瓶颈提出方法。
- **关键创新**：把 GFM 的表达性结构适配与大规模检索效率约束同时考虑，贴近工业推荐召回/候选检索场景。

### 3) Sequential Modeling / User Behavior / Temporal

#### 15. RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction
- **作者**：Jeremias Shadbolt, Henri Hansen, Juho Kanniainen
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.45357v1](http://arxiv.org/abs/2612.45357v1) | cs.CE, cs.AI
- **摘要要点**：研究 LOB 中价格方向预测的输入表示与时序建模。在 AAPL/TSLA/NVDA 共 94 天 LOBSTER 数据上评测判别力、置信度校准与推理延迟。提出 RISTO：面向订单簿的因子化 tokenization，结合离散化与会话/日内上下文记忆。
- **关键创新**：把订单簿结构做 factored tokenization，并显式加入 session memory；对“高频时序行为序列建模”有方法迁移价值（事件 token 化 + 长短期上下文）。

#### 16. AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving
- **作者**：Yihuan Wang, Zhiqi Xia, Zihe Wang, Yuqi Fan, Junjie Yao, Congliang Li, Chao Lu, Huanran Wang et al.
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-29 | [2612.46243v1](http://arxiv.org/abs/2612.46243v1) | cs.AI
- **摘要要点**：自动驾驶中预测完整未来表征会浪费容量在已知视觉内容上。AlterVLA 用紧凑的多时域 change tokens 预测场景演化，为轨迹规划提供补充信息；在预训练模型自身视觉空间学习，避免外部表征依赖。
- **关键创新**：从“预测未来全状态”转向“预测变化量（latent temporal change）”，是时序建模中高效表征未来的实用路线。

### 4) Games / Interactive Agents

#### 17. Reelvolve: Recursively Self-Evolving Code-Video Agents
- **作者**：Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-28 | [2612.45391v1](http://arxiv.org/abs/2612.45391v1) | cs.AI
- **摘要要点**：Code-video agent 用 3D 程序搭场景并渲染代理视频指导视频基础模型，但存在 under-following/over-following：视频要么偏离代码指定的交互时序，要么过度复刻粗糙代理外观。Reelvolve 研究代码与视频模型的递归自进化协作。
- **关键创新**：把“代码控制什么/控制到什么程度”作为可学习/可进化的策略问题；对游戏/仿真场景生成与可控 agent 环境构建相关。

#### 18. Estimating Chart Difficulty in Vertical Scrolling Rhythm Games: A Case Study of osu!mania
- **作者**：Wenhao Chu
- **机构/公司**：(feed 未提供)
- **arXiv**：2026-12-31 | [2612.50971v1](http://arxiv.org/abs/2612.50971v1) | cs.LG
- **摘要要点**：节奏游戏中难谱面可能因玩家群体选择而出现均分高于易谱面的反直觉现象。作者基于同一玩家在 180 天内对不同谱面的最佳准确率成对比较，训练带 self-attention 的 CNN 从谱面内容预测难度。
- **关键创新**：用同玩家配对比较构造监督信号，规避群体偏差；对游戏难度建模、玩家匹配与内容推荐有直接可用性。

## 面向关注方向的快速结论

- **LLM/Agent**：风险与控制成为主线（autonomy budget、证据边界、等待/延迟决策、群体级缺口检测），比单纯追求能力分数更贴近部署。
- **Recommendation/Advertising**：LLM 正在进入推荐链路的“记忆层/权重层/检索重排层”；同时生成式推荐暴露出营销话术与位置偏差风险，广告/推荐合规评测需要更严格的对照设计。
- **CTR/Sequential**：本窗口直接命名 CTR 的新模型较少，但序列行为建模（LOB tokenization + session memory、latent temporal change）的方法可迁移到用户行为序列/转化预估的表征设计。
- **Games**：一条线是可控生成式环境（code-video agent），另一条线是玩法数据驱动的难度建模（osu!mania），分别对应“内容生产”和“体验校准”。

## 复现/追踪建议

- 对推荐/CTR 方向，建议二次筛查：`cat:cs.IR AND (CTR OR "click-through" OR advertising OR CVR)` 近 30 天，并人工补齐作者机构（arXiv API 不稳定返回 affiliation）。
- 对 sequential modeling，建议补充关键词：`"user behavior sequence"`, `"next-item prediction"`, `"session-based recommendation"`, `"generative recommendation"`。
- 对 games，建议补充：`"game agent"`, `"reinforcement learning game"`, `"procedural content generation"`, `"LLM game"`，并交叉检查 `cs.AI`/`cs.LG`/`cs.MA`。
