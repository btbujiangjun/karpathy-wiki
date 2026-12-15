---
title: Conference Digest 2026-12-15
type: synthesis
created: 2026-12-15
updated: 2026-12-15
sources: [arxiv.org]
tags: [conference-digest, arxiv, icml-2026, aaai-2026, neurips-2025, iclr-2026, kdd-2026, cvpr-2026, acl-2026, emnlp-2025, sigir-2026, www-2026, cikm-2025, recsys-2025, llm, recommendation, advertising, ctr, games, code-execution, agents, generative-models, sequential-modeling, benchmarks, microsoft, bytedance, alibaba, tencent, kuaishou, google, jd, samsung, daily-digest]
---

# Conference Digest 2026-12-15 — 顶会论文速递

## Scope and method（范围与方法）

- **日期：** 2026-12-15（周二）。覆盖目标会议 **ICML 2026、AAAI 2026、NeurIPS 2025、ICLR 2026、KDD 2026、CVPR 2026、ACL 2026、EMNLP 2025、SIGIR 2026、WWW 2026、CIKM 2025、RecSys 2025**，及一般近期 arXiv 论文（AI/LLM、推荐、广告、CTR、games、code execution prediction、agent 系统、生成模型、sequential modeling、benchmark）。共 **34 篇详细条目**：会议标注 24 篇（每会 2 篇）+ 一般近期 10 篇，其中 **29 篇为 wiki 新增、5 篇 ↺ 为交叉收录**（今日 sibling `arxiv-daily` / `arxiv-ai-search` 或往期 digest 已报道，本报告按公司/主题 lane 完整给出并标注）；另有 **15 篇一行式附录**（§三）。
- **检索方式：** `websearch` 本轮多次返回 cancelled（重试仍然）→ 改用 **arXiv Export API**（`export.arxiv.org/api/query`）。三路 lane：(1) 会议定向 `all:"<venue>"` ×12（每 lane submittedDate 最新 10 条）；(2) 会议定向 `co:"<venue>"` ×12（每 lane 最新 25 条）+ 其中 6 会加 `start=10` 深翻页（再 25 条）；(3) 主题/机构词 ×17（recommendation / click-through rate / advertising / LLM agent / diffusion / sequential recommendation / code execution / benchmark / game agent + ByteDance / Alibaba / Tencent / Kuaishou / Google DeepMind / Meta AI / Microsoft Research / Netflix / NVIDIA）。合计 **518 篇去重候选**，与全 wiki 已有 arXiv ID 比对：**277 篇已在 wiki、241 篇为新条目**，本文精选 34 篇详细 + 15 篇一行式。PMLR v306（ICML 2026）官网目录页因体积超限未能整页枚举（页面存在性已确认），故会议归属以 arXiv `comment` 字段 + PDF 首页 proceedings footer 为准。
- **机构（Affiliation）口径：** 下载每篇详细条目 arXiv PDF 首页提取 affiliation（34/34 均取得首页文本；33 篇首页明确列出机构，RESPOND 仅列作者名未展开机构，已 flagged）。会议名/Track 以 arXiv `comment` 与 PDF 页眉/footer 为准，workshop 与主会严格区分标注。
- **证据等级：** 标题/作者/会议/链接为 arXiv 元数据原文；问题背景、创新、与先前方法对比为本文对摘要的归纳；实验数字为**论文自报**（多出自摘要），未独立复现、未做全文数值审计。摘要未列数值者如实写「摘要未列数值」。
- **语言：** 报告中文叙述，技术术语保留 English；每篇给出英文标题 + 中文标题。

- **诚实缺口（load-bearing）：**
  1. **CTR：** 本轮无新 dedicated CTR 架构论文。最接近者为广告系统/决策相邻工作——Google AIRA（PLA 广告标题离线生成，pCTR 仅为内部排序信号，在线 click 幅度 withheld，§二 #28 ↺）、JD CUPA（广告主侧 uplift 而非 CTR 预测，#29 ↺）。不杜撰 CTR 论文。
  2. **Code execution prediction：** 无 strict-titled（预测代码执行结果/输出）新论文；最接近为代码执行相邻工作——VideoPkg（code-as-action 视频 agent，#32）、EffiAPI（LLM 生成代码的 API 级效率 benchmark，#33）、ARuleCon（SIEM 规则跨厂商转换 + 执行一致性校验，#20）。均标注为相邻类别。
  3. **Sequential modeling：** 本轮无新 dedicated sequential recommendation 架构；sequential lane 在 Dec 窗口偏薄（与今日 sibling 三报告结论一致）。Graph SSL 的 FC-GSSL（#19，WWW 2026）为推荐相邻的 sequential/graph 表示工作，列在 WWW 组。
  4. **会议 lane 构成：** `co:` 查询按提交日期取最新条目，故多为 workshop / extended version；且 NeurIPS 2025 / EMNLP 2025 / CIKM 2025 / RecSys 2025 / KDD 2026 的主会论文在本 lane 中大多已在 wiki（518 候选中 277 篇已收录），本期 NEW 精选在这几会偏重 workshop。请勿把「workshop 占比高」读作会议质量信号——主会论文逐篇标注 track，并非本 lane 的新投稿发现。
  5. **大厂覆盖：** 本期详细条目中的大厂工作为 Microsoft Research（RcRL 共同机构）、Samsung Research UK（视频 DiT 3D）、ByteDance（#25 ↺）、Alibaba（#26）、Kuaishou（#30）、Google（#28 ↺）、Tencent（#27 ↺ + VideoPkg 共同机构 #32）、JD.com（#29 ↺）。OpenAI / Anthropic / Meta AI / Apple / Amazon / NVIDIA / Baidu / Netflix 在本轮机构 lane 中无新增第一机构论文入选——命中经筛查多为正文提及机构名或已在 wiki 的往期条目（如 Baidu OfficeRL、Netflix GenRec、Meta Muse Spark 安全报告均在往期 digest），如实标注，不凑数。

## At a glance（速览表）

| # | 会议/类别 | arXiv | 英文标题（缩略） |
|---|---|---|---|
| 1 | ICML 2026 (main) | 2611.06244 | Rubric Curriculum RL (RcRL, Microsoft Research) |
| 2 | ICML 2026 (main) | 2610.42028 | CausalXRL: Causal Graph Reasoning for XRL |
| 3 | AAAI 2026 | 2612.08022 | TG-CLIP: Training-Free Open-Vocab Segmentation |
| 4 | AAAI 2026 (Demo) | 2612.06788 | RESPOND: LLM-Driven Disaster Simulation |
| 5 | NeurIPS 2025 Workshop | 2612.19511 | PersianClevr: Bilingual 3D Visual Reasoning |
| 6 | NeurIPS 2025 Workshop | 2608.17678 | Conformal Prediction under Label Shift (Molecular) |
| 7 | ICLR 2026 (Poster) | 2610.35203 | OrthoRF: Orthogonality in Object-Centric Representations |
| 8 | ICLR 2026 Workshop | 2611.32815 | E(n)-Equivariant Spherical Decision Surfaces |
| 9 | KDD 2026 Workshop | 2609.23102 | When Does Adversarial Refinement Help? (Negative Result) |
| 10 | KDD 2026 Workshop | 2608.14329 | Principle-Bench: Four-Axis LLM-as-Judge Benchmark |
| 11 | CVPR 2026 | 2610.33852 | AdaDexTrack: Modulated Dexterous Manipulation Tracking |
| 12 | CVPR 2026 Workshop | 2612.16999 | Unlocking 3D in Video DiTs (Samsung Research UK) |
| 13 | ACL 2026 (Main Oral) | 2612.18817 | Sparse Speech Representations vs Task Performance |
| 14 | ACL 2026 Findings | 2612.08272 | Urdu GEC Corpora Generation |
| 15 | EMNLP 2025 Industry | 2602.22696 | Persuasive Dialogue Agents via Cross-Disciplinary Strategies |
| 16 | EMNLP 2025 | 2603.07294 | MAviS: Multimodal Assistant for Avian Species |
| 17 | SIGIR 2026 | 2607.27654 | MiGUE-Bench: Multi-Granularity Event Analysis |
| 18 | SIGIR 2026 Workshop | 2608.08467 | LLM within MCP Matters: Behavioral Preference |
| 19 | WWW 2026 | 2604.15699 | FC-GSSL: Frequency-Corrupt Graph SSL |
| 20 | WWW 2026 | 2604.06762 | ARuleCon: Agentic SIEM Rule Conversion |
| 21 | CIKM 2025 | 2511.01318 | CSMD: Chinese Stock Multimodal Dataset |
| 22 | CIKM 2025 | 2510.27136 | FairAD: Fair Graph Clustering via Algebraic Distance |
| 23 | RecSys 2025 Industry | 2510.01196 | Location Matters: Geo-Embeddings for Housing Search |
| 24 | RecSys 2025 | 2508.21180 | Hidden Cost of Defaults in RecSys Evaluation |
| 25 | 一般·Agent (ByteDance) ↺ | 2612.10222 | Contract-Guided Big-Data Agent at ByteDance |
| 26 | 一般·Agent (Alibaba) | 2612.10717 | Alibaba Cloud DMS: Agent-Native DB Governance |
| 27 | 一般·Agent (Tencent) ↺ | 2612.05953 | TraceMetis: Agent Comprehensibility |
| 28 | 一般·广告 (Google) ↺ | 2612.19625 | AIRA: LLM-Generated PLA Titles at Web Scale |
| 29 | 一般·广告 uplift (JD) ↺ | 2612.16098 | CUPA: Advertiser Rebate Uplift Learning |
| 30 | 一般·生成视频 (Kuaishou) | 2612.19171 | KwaiMuse Technical Report |
| 31 | 一般·生成模型 | 2612.19733 | DuoCache: Sparse-Grid Caching for Diffusion |
| 32 | 一般·Code-as-Action | 2612.06392 | VideoPkg: Code-as-Action for Small Video Agents |
| 33 | 一般·Code Benchmark | 2612.19722 | EffiAPI: API-Level Efficiency in LLM Code |
| 34 | 一般·Games/MARL ↺ | 2612.18577 | ATLAS: Per-Agent Latent Inference-Time Search |

---

## 一、按会议 / venue 分组

### ICML 2026

#### 1. Rubric Curriculum RL: Exploiting the Generation-Verification Gap in Non-Verifiable Domains
**Rubric 课程式 RL：利用生成-验证鸿沟攻克不可验证领域（Oxford + Microsoft Research）**

- **Authors:** Sumeet Ramesh Motwani, Tejas Krishnan, Alistair Letcher, Charles London, Suhaas Bhat, Huitian Jiao, Philip Torr, Riashat Islam, Christopher Summerfield, Jakob Foerster, Christian Schroeder de Witt, Qilong Gu, Shital Shah
- **Affiliation:** University of Oxford (1); Microsoft Research (2) (PDF p.1 脚注) — **Microsoft Research**
- **Venue:** ICML 2026, PMLR 306, Seoul（PDF footer: Proceedings of the 43rd International Conference on Machine Learning；arXiv comment: Accepted at ICML 2026）
- **Problem background:** RLVR 在数学/代码等可验证领域大获成功，但开放式任务（创意写作、建议、头脑风暴等，作者引 Chatterji et al. 2025 称占真实 LLM 用量 56.4%）无 ground truth：人工标注贵、reward model 易被 reward hacking，而 rubric-based judge 又不精确且静止，policy 会过拟合/钻空子。
- **Method / innovations:** RcRL 利用 generation-verification gap（判好坏比生成容易）但不加新数据、不加人工标注、不用更强 teacher：(1) rollout 间 pairwise preferences 给出比绝对打分更具判别力的信号；(2) rubric criteria 上的 curriculum 使目标非静止。无需新数据/标注/强 teacher。
- **Comparison:** 静态 rubric / 绝对打分基线（含 instance-specific rubrics）；基线数百步后 plateau，RcRL 保持 output entropy 并持续改进至 1000+ 步。
- **Results（自报）：** 创意写作对 base model 的 human win rate **70.5%**；HealthBench 相对 base 提升 **14.6%**（full set）/ **25.4%**（consensus subset），超过全部训练基线；PDF 图 1（FictionBench，Qwen3-4B，5 seeds）：RcRL 至 step 1300 约 **75%** win rate 并仍上升，RaR 基线早期 plateau 在约 55–65%。Code/细节见论文。
- **Link:** https://arxiv.org/abs/2611.06244

#### 2. CausalXRL: Explainable Reinforcement Learning through Causal Graph Reasoning
**CausalXRL：用因果图推理实现可解释 RL**

- **Authors:** Yanming Zhang, Eric Papenhausen, Klaus Mueller
- **Affiliation:** Department of Computer Science, Stony Brook University (PDF p.1 脚注)
- **Venue:** ICML 2026 (full paper, main track；arXiv comment)
- **Problem background:** DRL 在复杂环境（作者引 AlphaGo 胜李世石为标志）强大但不透明，损害信任与调试；既有 XRL 多为 post-hoc，缺乏透明、结构化、多层级的决策解释。
- **Method / innovations:** CausalXRL 以 causal graph reasoning 提供结构化多层解释：既给出可核查的 explanation fidelity，也显式学习因果结构。两段评估——(1) benchmark RL 环境上 explanation fidelity 与 causal-structure learning efficiency 的定量分析；(2) RTS benchmark MicroRTS 上的专家定性研究。
- **Comparison:** post-hoc XRL 方法（model/reward/state/task-level 四类，作者综述定位）；摘要未逐一列基线名。
- **Results（自报）：** 定量上能给出忠实解释且高效学习因果结构；定性上专家认为对 inspection 高层 RTS 策略有用。**摘要未列数值。**
- **Link:** https://arxiv.org/abs/2610.42028

### AAAI 2026

#### 3. Decoupled Semantic Transport and Canonical Evidence Consensus for Training-Free Open-Vocabulary Segmentation
**解耦语义传输 + 规范证据共识：免训练开放词汇分割 TG-CLIP**

- **Authors:** Wuqi Su, Wenjian Wang, Yuliang Wu
- **Affiliation:** Zhejiang University; Huazhong University of Science and Technology (PDF p.1)
- **Venue:** AAAI 2026 (accepted, arXiv comment)
- **Problem background:** CLIP 提供可迁移图文嵌入空间，但其 token 级证据并非为稠密、边界敏感识别优化；开放词汇语义分割需要预训练后才指定词汇的 dense labeling。
- **Method / innovations:** 在 strict training-free 约束下提出 TG-CLIP，语义-几何解耦的双算子推理：(1) text-bank barycentric refinement——把每个局部视觉 token 投影到类别描述子的 soft barycentric mixture 上作 norm-preserving residual correction；(2) canonical evidence consensus——在小集合 patch-grid 兼容分辨率与镜像视图上评冻结 encoder，logits 对齐回同一坐标系后平均再解码。方法刻意置于 CLIP 计算图外部（不改 self-attention、不引入第二个视觉 backbone，词汇固定后全确定性）；作者明确声明不主张 soft assignment / residual norm / TTA 单项新颖性，贡献在语义-几何因子化与规范排序。
- **Comparison:** ProxyCLIP 等 training-free 基线。
- **Results（自报）：** 8 个 benchmark 平均 mIoU **45.5**，对比 ProxyCLIP **40.1**；消融：consensus 推理把均分从 43.9 抬到 **45.1**，barycentric refinement 进一步到 **45.5**。
- **Link:** https://arxiv.org/abs/2612.08022

#### 4. RESPOND: Realistic Environment Simulation of Population and Natural Disasters with LLM-Driven Agents
**RESPOND：LLM 驱动的灾害与人群行为联合仿真平台**

- **Authors:** Roman Sultimov, Mikhail Mozikov, Dmitrii Abramov, Maria Kovalchuk, Maksim Malykh, Ilya Makarov, Andrei Osiptsov, Aleksandr Volkov, Yury Maximov
- **Affiliation:** PDF p.1 仅列作者名、未展开机构（not stated on p.1）
- **Venue:** AAAI 2026 Demonstration Track（arXiv comment: author version，3 页）
- **Problem background:** 气候变化使灾害更频更重；既有仿真器或简化人类行为、或缺实时环境数据，无法同时刻画灾害动力学与极端条件下人群行为。
- **Method / innovations:** 多智能体 LLM 增强平台：高保真洪水 AI forecasting 与 agent-based 人类行为模型耦合；LLM 模块让每个 agent 对 alerts、road closures、social signals、水位变化做 context-aware 推理；支持 what-if / 预测情景实时运行，输出 evacuation flows、resource seeking、communication patterns，供应急管理、城市规划与政策使用。
- **Comparison:** 碎片化工具（灾害预报与行为仿真分离的既有做法）。
- **Results（自报）：** 演示系统论文，**摘要未列数值**。
- **Link:** https://arxiv.org/abs/2612.06788

### NeurIPS 2025

#### 5. From Scenes to Semantics: PersianClevr for Bilingual 3D Visual Reasoning
**从场景到语义：面向双语 3D 视觉推理的 PersianClevr 基准**

- **Authors:** Kianoosh Vadaei, Melika Shirian, Arshia Hemmat, Mohammad Hassan Heydari, Ali Mamanpoosh, Afsaneh Fatemi
- **Affiliation:** University of Isfahan（计算机工程系）；University of Oxford（Hemmat，PDF p.1）
- **Venue:** NeurIPS 2025 VLM4RWD Workshop, Spotlight（workshop，非主会；arXiv comment）
- **Problem background:** VLM 在 2D 视觉推理上进展快，但稳健 3D 理解与多语言泛化（尤其中低资源 Persian）仍被低估，缺少受控的双语 3D 诊断基准。
- **Method / innovations:** PersianClevr 统一 CLEVR、Super-CLEVR、ClevrTex 三源：用 instruction-tuned vision LLM 合成 ClevrTex 缺失 QA、自动 pipeline 分类条目，再翻译平衡为英-波斯平行 splits；覆盖五项推理技能（attribute identification、counting、comparison、spatial relationships、logical operations）；评测协议含 zero-shot 与 in-context learning，并以 BLEU/METEOR/ROUGE 评翻译质量。作者明确定位为 evaluation resource 而非 modeling technique。
- **Comparison:** 既有 monolingual 2D/3D VLM 评测（CLEVR 系列）。
- **Results（自报）：** 给出 baseline 实验与 failure-mode 分析；**摘要未列数值。** Dataset: huggingface.co/datasets/PrismaticLab/PersianClevr
- **Link:** https://arxiv.org/abs/2612.19511

#### 6. Conformal Prediction for Molecular Properties under Label Shift
**Label Shift 下的分子性质 Conformal Prediction**

- **Authors:** Hyeonsu Lee, Juyeon Kim, Erkhembayar Jadamba, Seungjin Choi, Hyunjin Shin
- **Affiliation:** Mogam Institute for Biomedical Research；Intellicode (Choi) (PDF p.1)
- **Venue:** NeurIPS 2025 Workshop on Reliable ML from Unreliable Data（workshop；arXiv comment）
- **Problem background:** 药物发现中 solubility/potency/toxicity 预测决定候选能否进入临床，但实验条件常偏离训练分布（distribution shift），且常规 point prediction 只给单值、无从支撑高风险实验设计与监管透明度要求。
- **Method / innovations:** 面向 label shift 的 conformal prediction 框架：用 marginal label probability ratios 对 conformal scores 加权，无需 retraining 即在性质分布漂移下给出统计严谨的 prediction intervals，把不确定性从「更准」升级为可行动的置信度量。
- **Comparison:** 无漂移校正的常规 conformal / point prediction。
- **Results（自报）：** 摘要称可达稳健不确定性量化；**摘要未列数值**（无覆盖率/区间宽度的点数）。
- **Link:** https://arxiv.org/abs/2608.17678

### ICLR 2026

#### 7. OrthoRF: Exploring Orthogonality in Object-Centric Representations
**OrthoRF：以正交性探索对象中心表征**

- **Authors:** Despoina Touska, Bastiaan Onne Fagginger Auer, Alexandru Onose, Tejaswi Kasarla, Luis Armando Pérez Rey, Maximilian Lipp, Lyubov Amitonova, Martin R. Oswald, Pascal Cerfontaine
- **Affiliation:** University of Amsterdam (Faculty of Science); ASML Netherlands B.V.; Advanced Research Center for Nanolithography (ARCNL); TH Köln (Faculty of Information, Media and Electrical Engineering) (PDF p.1)
- **Venue:** ICLR 2026 (Poster；PDF 页眉 "Published as a conference paper at ICLR 2026")
- **Problem background:** 神经同步假说认为大脑用同步组织多对象表征；机器学习中的 synchrony-based 模型（Rotating Features, RF）用复值特征的相位存 binding（magnitude 存 presence、orientation 存 affiliation），但 orientation 空间对齐不够锐利，grouping 可靠性不足。
- **Method / innovations:** Orthogonal Rotating Features 在 RF 的 orientation 空间施加 orthogonality（inner-product loss + 架构改造），得到更锐利的 phase alignment 与更可靠 grouping；免去许多 synchrony 方法所需的 post-hoc clustering，并能恢复被遮挡对象部件。
- **Comparison:** 现有 synchrony-based object-centric 模型（评测含 overlapping objects、noise、OOD 设置）。
- **Results（自报）：** 无监督 object discovery 上 match 或超过当前模型且表征更可解释；**摘要未列数值。**
- **Link:** https://arxiv.org/abs/2610.35203

#### 8. E(n)-Equivariant Spherical Decision Surfaces
**E(n)-等变球面决策曲面**

- **Authors:** Pavlo Melnyk, Michael Felsberg, Kostas Daniilidis
- **Affiliation:** Linköping University; University of Pennsylvania (PDF p.1)
- **Venue:** ICLR 2026 GRaM Workshop, Proceedings Track（workshop；arXiv comment + PDF 页眉）
- **Problem background:** 既有 O(n)-等变方法靠 input centring 或显式 pairwise differences 才能实现平移等变，限制了超球面神经元的直接应用。
- **Method / innovations:** 把 O(n)-等变 hypersphere neurons 扩展到含平移的 E(n) 群：分解特征并给出 translation 与 E(n) 变换的显式表示；所得决策曲面**精确** E(n)-等变、无需 input centring 或 pairwise differences，并有闭式矩阵表示；数值验证推导正确性并做下游 geometric primitives 检查。
- **Comparison:** 需 centring/differences 的 O(n)-等变前作（Esteves、Deng、Assaad、Ruhe、Thomas 等，作者引言定位）。
- **Results（自报）：** 数值验证通过 + 下游检查；**摘要未列数值。**
- **Link:** https://arxiv.org/abs/2611.32815

### KDD 2026

#### 9. When Does Adversarial Refinement Help? A Negative Result and Open Problem in Adapting R3GAN to Time Series Imputation
**对抗式精炼何时有用？R3GAN 时序插补适配的负结果与开放问题**

- **Authors:** Yufeng He
- **Affiliation:** The University of Hong Kong (PDF p.1)
- **Venue:** KDD 2026 MiLeTS Workshop（第 12 届 Workshop on Mining and Learning from Time Series，与 KDD 2026 同期；workshop）
- **Problem background:** Diffusion 与 Transformer 已凭 GAN 训练不稳定取代 GAN 做多变量时序插补；R3GAN（NeurIPS 2024）以 regularized relativistic losses + 可证收敛消除不稳定，自然问题是：稳定现代 GAN 能否复兴对抗式插补？
- **Method / innovations:** 把 R3GAN 适配到 1D 时序（coarse-to-fine refinement + frequency-domain discriminator），并对 14 个 saved configurations × 3 datasets 做 audit（含 post-workshop reproducibility audit）。作者强调已存 runs 为异质 single runs，证据为 descriptive 而非 matched causal ablation。
- **Comparison:** BRITS 等插补基线；以及「GAN 优化分布目标而非逐点目标」的常见解释——作者指出这不能单独解释失败，因为 diffusion 同样优化分布目标却达 SOTA 插补。
- **Results（自报）：** 负结果——5 个 mean/zero-start 配置改善 **48.4–70.2%**；8 个 eligible non-legacy linear-start 配置平均变化 **−0.7%**（range −3.0% 至 +1.1%），另有 −21.9% legacy logging anomaly 保留溯源但剔出聚合；Weather 上 standalone R3GAN-1D 被 BRITS 超过 **5.8×**。作者把「为何 learned discriminator 给不出有用 refinement gradients 而 diffusion denoiser 能」列为开放问题，建议 discriminator-removed matched ablation 为关键下一步。Code: github.com/he-yufeng/adversarial-refinement-imputation
- **Link:** https://arxiv.org/abs/2609.23102

#### 10. A Four-Axis Trustworthiness Benchmark for LLM-as-Judge in Principle-Based Regulation
**原则型监管下 LLM-as-Judge 的四轴可信基准（Principle-Bench / Ceca）**

- **Authors:** Dipankar Sarkar
- **Affiliation:** Independent Researcher (Skelf Research) (PDF p.1)
- **Venue:** KDD 2026 SeT-LLM Workshop (Secure and Trustworthy LLMs), Poster（workshop）
- **Problem background:** 原则型监管标准（"fair, clear, and not misleading"、"deliver good outcomes"）无法化约为二值谓词，LLM-as-judge 正成为替代裁判；但只报 aggregate accuracy 会掩盖对抗操纵与校准失败。
- **Method / innovations:** 立场文 + 基准：任何 judge 须在 accuracy、paraphrase robustness、adversarial robustness、calibration 四轴评测。发布 Principle-Bench——168 个 cryptoasset financial-promotion 场景映射两个 UK FCA 原则，paraphrase / adversarial keyword-stuffing / boundary perturbations 按 pre-registered rubric 编写；另提出 Ceca（Calibrated Exemplar-Cluster Assessment）给出 calibrated、可审计、逐 exemplar 的 counterfactual attributions。
- **Comparison:** keyword counting、三种 sentence-transformer embedder、open-weight LLM-judge 与 calibrated cascade。
- **Results（自报）：** 无一方法四轴全占优；120B LLM-judge 在 benign 输入最强，却在 keyword-stuffed Consumer Duty 输入上从 **0.74 掉到 0.27（−47 点）**——作者称之为 "compliance theatre"；另一模型家族 judge 在该 split 上与之仅 **Cohen's κ = 0.16** 一致，定位失败在模型而非语料。
- **Link:** https://arxiv.org/abs/2608.14329

### CVPR 2026

#### 11. AdaDexTrack: Dynamic Modulation for Adaptive and Generalizable Dexterous Manipulation Tracking
**AdaDexTrack：回路内调制实现自适应可泛化灵巧操作跟踪**

- **Authors:** Jianibieke Adalibieke, Qianwei Han, Xueyi Liu, Yuzhe Qin, Li Yi
- **Affiliation:** Shanghai Qi Zhi Institute; Tsinghua University; UC San Diego (PDF p.1)
- **Venue:** CVPR 2026（PDF 页眉 "Published as a conference paper at CVPR 2026"；arXiv comment: CVPR 2026）
- **Problem background:** 用语言指挥机器人做长时、接触丰富的 hand-object interaction 难：合成 reference 有噪声、human-to-robot retargeting 有 embodiment bias、fixed-reference tracking 让小误差雪球放大。
- **Method / innovations:** modulator-in-the-loop 框架：distilled generalist tracker 作 skill carrier，tightly aligned modulator 做三路反馈校正——reference modulation（持续调整跟踪目标）、object-latent modulation（在线适配物体表征以招募合适技能）、positional-target modulation（状态依赖的执行微调）。Tracker 由大规模 specialist→generalist distillation 学习（语言条件 hand-object 轨迹语料），modulator 以同一任务目标 RL 训练保证紧耦合。
- **Comparison:** prior SOTA 与 tracker-only（无 modulator）变体。
- **Results（自报）：** unseen-trajectory 与 unseen-object 集上平均 tracking error 与 success rate 持续超过 prior SOTA（**摘要未列数值**）；真机 zero-shot sim-to-real 转移中加 modulator 相对 tracker-only 有大幅增益。Project: janebek.github.io/AdaDexTrack
- **Link:** https://arxiv.org/abs/2610.33852

#### 12. Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision
**解锁视频 DiT 的 3D：SfM 监督的相机适配器（Samsung Research UK）**

- **Authors:** Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay
- **Affiliation:** CVSSP, University of Surrey; Télécom Paris, Institut Polytechnique de Paris; Samsung Research, UK (PDF p.1) — **Samsung**
- **Venue:** CVPR 2026 OpenSUN3D Workshop（workshop；arXiv comment + OpenReview 链接）
- **Problem background:** Video DiT 在大规模视频上训练已编码丰富 3D 空间先验，但该理解潜伏在表征里，未被显式用于 novel view synthesis (NVS)。
- **Method / innovations:** 两项轻量干预：(1) parallel camera attention adapters——通过 camera-aware positional encoding 把 relative camera geometry 直接注入 attention；(2) sparse correspondence loss——用经 known-camera epipolar geometry 验证的 sparse SIFT correspondences 以 InfoNCE 直接监督 adapter 的 query-key projections。只给冻结 1.3B video DiT 加 **2.7%** 可训练参数即可单次生成至多 **20** 个几何一致新视角。
- **Comparison:** dedicated NVS 模型与 SeVA benchmark 上的 prior methods。
- **Results（自报）：** SeVA 三个评测 splits 中在 **2 个**上超过全部 prior methods，最高 **28.1 dB PSNR**；生成视角足够几何自洽，可供 downstream 3D Gaussian Splatting 从单张照片重建 3D 场景。
- **Link:** https://arxiv.org/abs/2612.16999

### ACL 2026

#### 13. Difference in Task Performance on Sparse Speech Representations
**稀疏语音表征的任务性能差异（ACL 2026 Main Oral，获奖提名）**

- **Authors:** Wenjie Peng, Chen Chen, Thomas Hain
- **Affiliation:** School of Computer Science, The University of Sheffield, UK (PDF p.1)
- **Venue:** ACL 2026 Main Conference (Oral); Award nomination（arXiv comment）
- **Problem background:** SSL 语音表征对多任务有用，但稀疏程度如何改变不同任务性能、机理为何，理解有限；作者以 no-free-lunch 与语音产生为动机，在 Information Bottleneck (IB) 框架下分析。
- **Method / innovations:** 对三种 SSL features 训练 varying sparsity levels 的 autoencoders，在 SUPERB 六任务（Speech Enhancement、Speaker Identification、Speech Emotion Recognition、Phone Recognition、ASR、Slot Filling）评测，给出 IB 解释：PR/ASR 需要更多保留与标签相关信息，SID/SER 要求更多压缩无关信息，input quality 可移动该 trade-off。
- **Comparison:** 不同 sparsity 水平与不同 SSL feature 的横向对照（非单一基线胜负）。
- **Results（自报）：** 四点结论——(1) 任务对 sparsity 敏感度不同；(2) 最优 sparsity 因任务而异；(3) SSL feature 选择对多数任务影响有限，PR 例外；(4) 上述 retain-vs-compress 分工。**摘要未列数值。**
- **Link:** https://arxiv.org/abs/2612.18817

#### 14. Corpora Generation for Urdu Grammatical Error Correction
**乌尔都语语法纠错语料生成（ACL 2026 Findings）**

- **Authors:** Syed Ahad, Burhanuddin Ezzi, Arsalan Hussain, Sandesh Kumar, Abdul Samad
- **Affiliation:** Habib University, Karachi, Pakistan (PDF p.1)
- **Venue:** ACL 2026 Findings（arXiv comment）
- **Problem background:** Urdu GEC 因缺标注数据集而长期停滞。
- **Method / innovations:** 从 Urdu WikiEdits 编辑历史收集真实错误、学习错误模式、再把相似错误插入语法正确句中生成错误句，构成 correct-incorrect pairs；产出 UrduGEC-Synthetic（合成集）与 UrduGEC-Gold（学生考卷抽取的黄金集）；微调多种模型在 Synthetic 上训练、Gold 上评测以验证合成数据质量。
- **Comparison:** 以 Gold 集为参照评测合成数据训练效果。
- **Results（自报）：** 双数据集公开发布（HuggingFace: Kagura-Ahad-123/UrduGEC-Synthetic 与 .../UrduGEC-Gold）；**摘要未列数值。** Code: github.com/burhanuddin6/gec_pipeline
- **Link:** https://arxiv.org/abs/2612.08272

### EMNLP 2025

#### 15. Enhancing Persuasive Dialogue Agents by Synthesizing Cross-Disciplinary Communication Strategies
**综合跨学科传播策略增强说服型对话 Agent（EMNLP 2025 Industry）**

- **Authors:** Shinnosuke Nozue, Yuto Nakano, Yotaro Watanabe, Meguru Takasaki, Shoji Moriya, Reina Akama, Jun Suzuki
- **Affiliation:** Tohoku University; PKSHA Technology Inc.; NINJAL (PDF p.1)
- **Venue:** EMNLP 2025 Industry Track（arXiv comment）
- **Problem background:** 既有说服对话多依赖少量预定义策略，覆盖不了真实交互复杂度。
- **Method / innovations:** 跨学科框架：从 social psychology、behavioral economics、communication theory 引入 proven strategies 设计说服 Agent；在 Persuasion for Good（in-domain）与 DailyPersuasion（宽场景）双数据集验证。
- **Comparison:** 有限预定义策略的既有说服 Agent。
- **Results（自报）：** 双数据集均取得强结果，persuasion success rate 明显提升且泛化好；尤其在初始 intent 低的个体上也能说服（作者称这是关键难点）。**摘要未列数值。**
- **Link:** https://arxiv.org/abs/2602.22696

#### 16. MAviS: A Multimodal Conversational Assistant For Avian Species
**MAviS：鸟类物种多模态对话助手（EMNLP 2025）**

- **Authors:** Yevheniia Kryklyvets, Mohammed Irfan Kurpath, Sahal Shaji Mullappilly, Jinxing Zhou, Fahad Shabzan Khan, Rao Anwer, Salman Khan, Hisham Cholakkal
- **Affiliation:** Mohamed bin Zayed University of Artificial Intelligence (MBZUAI) (PDF p.1)
- **Venue:** EMNLP 2025（arXiv comment）
- **Problem background:** 通用 MLLM 在鸟类等专业物种上细粒度理解与多模态 QA 弱，妨碍生物多样性保护与生态监测。
- **Method / innovations:** MAviS-Dataset（整合 image/audio/text、覆盖 **1,000+** 鸟种，含 pretraining 与 instruction-tuning 子集及结构化 QA）→ MAviS-Chat（audio+vision+text 多模态 LLM，做细粒度物种理解、多模态 QA 与场景描述生成）→ MAviS-Bench（**25,000+** QA 的定量评测）。
- **Comparison:** baseline MiniCPM-o-2.6 及开源同类。
- **Results（自报）：** MAviS-Chat 以大幅优势超过 MiniCPM-o-2.6，达 open-source SOTA（**摘要未列数值**）；结论为领域自适应多模态 LLM 对生态应用的必要性。
- **Link:** https://arxiv.org/abs/2603.07294

### SIGIR 2026

#### 17. From Single- to Cross-Document: Benchmarking Multi-Granularity Event Analysis of Large Language Models
**从单文档到跨文档：LLM 多粒度事件分析基准 MiGUE-Bench（SIGIR 2026）**

- **Authors:** Tao Wen, Shuai Shao, Pei Ke, Xu Han, Jie Zou, Guannan Li, Tao Tian, Jinjie Qiu, Lan Wang, Ke Qin
- **Affiliation:** University of Electronic Science and Technology of China (Laboratory of Intelligent Collaborative Computing / School of CS&E); Tsinghua University (CS&T)（PDF p.1 已见部分；其余作者机构未逐一展开）
- **Venue:** SIGIR 2026（Proceedings of the 49th International ACM SIGIR Conference；arXiv comment）
- **Problem background:** 事件分析（信息抽取核心）已有工作多局限于单文档粒度或单任务，LLM 在跨文档、多粒度事件任务上的能力边界缺乏系统评测。
- **Method / innovations:** MiGUE-Bench + MiGUE-Pipeline：LLM-driven self-correcting annotation 框架可扩展产出带自动标签的高质量事件源数据；四核心任务——event detection、relation reasoning、structure induction、future prediction，从原子事件细节探到跨文档复杂叙事；对 SOTA LLM 与 RAG 方法做大规模评测。
- **Comparison:** 既有 benchmark 的单粒度/单任务设计。
- **Results（自报）：** 划定当前能力边界并定位关键短板（**摘要未列数值**）。
- **Link:** https://arxiv.org/abs/2607.27654

#### 18. LLM within MCP Matters: Measuring Inefficient Resource Utilization Driven by LLMs
**MCP 中的 LLM 很关键：指令内嵌数据被行为偏好浪费的实证（SIGIR 2026 Workshop）**

- **Authors:** Minhan Cho, Soyoung Park, Kihyeon Jeong, Byeongkyu Jeon, Daejin Choi, Jinyoung Han
- **Affiliation:** Remember & Company AI Lab / Sungkyunkwan University; National Assembly Research Service; AlphaBridge; Ewha Womans University (PDF p.1)
- **Venue:** AgentSearch Workshop @ SIGIR 2026, Melbourne（workshop, non-archival；arXiv comment）
- **Problem background:** MCP server 常把高频 reference data（如 identifier lookup tables）直接嵌进 server instructions（system-prompt 文本），期望 LLM 免搜索直接用；但 client LLM 是否真读，少有测量。
- **Method / innovations:** 在生产级 legal-information MCP server 上做 **54,000-trial** 研究，覆盖 **24 个 LLM**（9 Claude、6 Gemini、9 GPT）；diagnostic condition 移除 search tool 以区分「不会」与「不愿」；再做 2^3 factorial 的三项 instruction-level 干预。
- **Comparison:** 有/无 competing search tool 两种条件；单干预 vs 三项组合。
- **Results（自报）：** 无搜索工具时 **23/24** 模型可靠读取内嵌数据（hit ratio ≥98%）；搜索工具仅存在时 **9 个模型跌破 15%**——失败主因是 behavioral preference 而非能力缺失。三项干预全组合可让 **20/24** 恢复到 ≥86%，但单项干预对特定模型家族会 backfire。结论：per-server prompt engineering 是 workaround 而非修复，MCP host 应提供让 server instructions 先于 tool selection 进入 deliberation 的显式机制。Code/data: github.com/rabqatab/llm-in-mcp-matters
- **Link:** https://arxiv.org/abs/2608.08467

### WWW 2026

#### 19. Frequency-Corrupt Based Graph Self-Supervised Learning
**基于频率腐蚀的图自监督学习 FC-GSSL（推荐相邻）**

- **Authors:** Haojie Li, Mengjiao Zhang, Guanfeng Liu, Qiang Hu, Yan Wang, Junwei Du
- **Affiliation:** Qingdao University of Science and Technology (School of Data Science / School of Information Science and Technology); Macquarie University (PDF p.1)
- **Venue:** WWW 2026 (The ACM Web Conference 2026；arXiv comment)
- **Problem background:** Graph SSL 已广泛用于推荐、社交网络等 Web 应用，但既有方法常低用 high-frequency signals 且过拟合特定 local patterns，限于表征质量与泛化。
- **Method / innovations:** FC-GSSL 按节点的 low-frequency contributions 腐蚀 node/edge 构建偏 high-frequency 的 corrupted graphs，输入 autoencoder 重建 low-frequency 与 general features 为监督目标，迫使模型融合多频段信息；多采样策略生成 corrupted graphs（采样结果的 intersection/union），对齐不同 views 的 node representations 以发现有用频率组合、降低对特定高频分量的依赖。
- **Comparison:** 既有 GSSL 方法。
- **Results（自报）：** **14 个数据集**（node classification、graph prediction、transfer learning）上持续提升性能与泛化（**摘要未列数值**）。
- **Link:** https://arxiv.org/abs/2604.15699

#### 20. ARuleCon: Agentic Security Rule Conversion
**ARuleCon：SIEM 安全规则的 Agent 跨平台转换（WWW 2026）**

- **Authors:** Ming Xu, Hongtai Wang, Yanpei Guo, Zhengmin Yu, Weili Han, Hoon Wei Lim, Jin Song Dong, Jiaheng Zhang
- **Affiliation:** National University of Singapore; Fudan University; Cyber Special Ops-R&D, NCS Group, Singapore (PDF p.1)
- **Venue:** WWW 2026 (accepted for publication；arXiv comment)
- **Problem background:** SIEM 靠厂商规则（Splunk SPL、Microsoft KQL、IBM AQL、Google YARA-L、RSA ESA 等）实时检测入侵，但规则异质使跨平台复用极难、需深领域知识，规则价值被锁死。
- **Method / innovations:** Agentic 转换框架：专业人员无需先蒸馏源规则逻辑与目标文档，ARuleCon 目的性地转换到目标厂商；配备 conversion/schema mismatches 处理与 Python-based consistency check——在受控测试环境同时运行源/目标规则以缓解 subtle semantic drifts。
- **Comparison:** baseline LLM 直接转换。
- **Results（自报）：** textual alignment 与 execution success 综合评测高保真，平均超过 baseline LLM **15%**；与 Singtel Singapore 行业合作者的 case studies 与访谈显示可显著节省理解跨 SIEM 文档与 remap 逻辑的专家时间。⚠️ 本条为 code execution **相邻**类（规则执行一致性校验），非 code execution prediction。
- **Link:** https://arxiv.org/abs/2604.06762

### CIKM 2025

#### 21. CSMD: Curated Multimodal Dataset for Chinese Stock Analysis
**CSMD：中国股票市场多模态数据集 + LightQuant 框架**

- **Authors:** Yu Liu, Zhuoying Li, Ruifeng Yang, Fengran Mo, Cen Chen
- **Affiliation:** East China Normal University; University of Montreal (PDF p.1)
- **Venue:** CIKM 2025 (Accepted；arXiv comment)
- **Problem background:** 股票分析高度依赖数据质量，但现有资源多为美国市场英文数据，难迁到中国市场；多模态（价格/新闻/公告等）因子提取缺乏本土高质量集。
- **Method / innovations:** CSMD 为中国股市专门策展的多模态数据集（meticulous processing for validated quality）；配套轻量易用框架 LightQuant 供金融背景研究者使用；多 backbone 在其上实验、与既有 datasets 对照。
- **Comparison:** 既有（美股/英文）数据集训练同批 backbone。
- **Results（自报）：** 在 CSMD + LightQuant 上的结果优于用既有数据集（**摘要未列数值**）。Datasets & code: github.com/ECNU-CILAB/LightQuant
- **Link:** https://arxiv.org/abs/2511.01318

#### 22. FairAD: Computationally Efficient Fair Graph Clustering via Algebraic Distance
**FairAD：代数距离的高效公平图聚类**

- **Authors:** Minh Phu Vuong, Young-Ju Lee, Iván Ojeda-Ruiz, Chul-Ho Lee
- **Affiliation:** Texas State University; Lamar University (PDF p.1)
- **Venue:** CIKM 2025 (ACM；arXiv comment)
- **Problem background:** 公平图聚类要求每个 cluster 内各 protected group 比例与全局一致；把 fairness constraints 塞进既有聚类算法计算代价高，大图尤甚。
- **Method / innovations:** 三步：(1) 基于 algebraic distance 构建 imposed 公平约束的新 affinity matrix；(2) 在该矩阵上 graph coarsening 找对应 k 个 clusters 的 representative nodes；(3) constrained minimization 求公平聚类解。
- **Comparison:** state-of-the-art fair graph clustering algorithms。
- **Results（自报）：** modified stochastic block model + **6 个 public datasets** 上实现公平聚类的同时速度最快达 SOTA 的 **40 倍**（公平性数值摘要未列）。
- **Link:** https://arxiv.org/abs/2510.27136

### RecSys 2025

#### 23. Location Matters: Leveraging Multi-Resolution Geo-Embeddings for Housing Search
**位置很重要：多分辨率地理嵌入提升住房搜索推荐（QuintoAndar）**

- **Authors:** Ivo Silva, Pedro Nogueira, Guilherme Bonaldo
- **Affiliation:** QuintoAndar (PDF p.1; 地址 Lisbon, Portugal) — 工业界作者
- **Venue:** RecSys 2025 Industry Track（arXiv comment）
- **Problem background:** 租房/买房平台每城房源数千，用户找房时 location 决定房产价值、生活便利与生活质量；推荐必须建模位置，但存在 sparsity 与空间细粒度问题。
- **Method / innovations:** geo-aware embedding 框架：把 hierarchical H3 grid 多层级整合进 two-tower 神经架构，针对稀疏与空间 nuanced 结构。
- **Comparison:** traditional matrix factorization baseline 与 single-resolution 变体。
- **Results（自报）：** embedding-specific 评测显示更丰富更均衡的表征；offline ranking simulations 显示推荐质量 substantial uplift（**摘要未列数值**）。
- **Link:** https://arxiv.org/abs/2510.01196

#### 24. The Hidden Cost of Defaults in Recommender System Evaluation
**推荐系统评测中默认值的隐性成本（RecSys 2025）**

- **Authors:** Hannah Berling, Robin Svahn, Alan Said
- **Affiliation:** University of Gothenburg, Gothenburg, Sweden (PDF p.1)
- **Venue:** RecSys 2025 (Accepted；arXiv comment)
- **Problem background:** 超参优化被当作中性次要环节，但流行框架 RecBole 的内部默认（尤其 undocumented early-stopping policy）会提前终止 Random Search 与 Bayesian Optimization，限制搜索覆盖且用户不可见——评测结论可能被框架逻辑而非模型差异驱动。
- **Method / innovations:** 审计而非刷榜：6 models × 2 datasets 对比 search strategies，量化 performance variance 与 search path instability，并给出对研究者/开发者的 actionable mitigation 与 reproducibility-aware tooling 建议。
- **Comparison:** 不同 search strategies 在有/无隐藏默认时的表现差异。
- **Results（自报）：** 隐藏框架逻辑引入的 variability 与 search strategies 之间的差异**量级相当**（**摘要未列数值**）；主张把 frameworks 当作 experimental design 的active components。
- **Link:** https://arxiv.org/abs/2508.21180

---

## 二、一般近期论文（General Recent arXiv）

### Agent 系统 / 治理（公司一手系统）

#### 25. Building a Contract-Guided Agent for Big Data at ByteDance: Evidence, Plans, and Verified Outcomes ↺
**ByteDance 大数据契约制 Agent：证据、计划与已验证结果**

- **Authors:** Bin Liu, Yilei Wang, Yifeng Lu, Yingchao Li, Xiaoyu Li, Yuanpu Ding, Jun Guo
- **Affiliation:** ByteDance (Hangzhou / Beijing / Shanghai) (PDF p.1) — **ByteDance**
- **Venue:** 一般近期 arXiv（2026-12-07 提交；↺ 今日 sibling 已交叉收录，本条按公司 lane 完整列出）
- **Problem background:** 大数据 agent 须区分「看似合理的诊断」与「有据的根因」、「工具调用成功」与「任务真正完成」；既有 agent 易把 plausible 当 supported、把 tool success 当 task completion。
- **Method / innovations:** 部署于 ByteDance 的领域专用 agent，以 versioned domain knowledge 实例化的三类 contracts（evidence / plan / outcome）做检查：engine-aware adapters 保留 bounded observations 与来源可达；condition-linked feedback 把缺证据路由到 acquisition、把有缺陷 claim/plan 路由到 bounded revision；scoped human decisions 只授权 effects 或裁决 policy-eligible 的未决检查，closure 仅由 outcome predicates 决定；计划用 DSL Pacta 表达，compiler 在 typed schemas 与 trusted metric/dimension/grain declarations 下确定性降为 SQL，bounded catalog views 约束生成、dependency closure 保留 lowering 所需声明。
- **Comparison:** 受控 replay（localised feedback + outcome checks 减少 false completions）；Spider 上对 evaluated text-to-SQL baselines。
- **Results（自报）：** random 500-case cohort 中 post-hoc context supplementation 把 diagnosis acceptance 从 **84.6% 抬到 98.4%**；462/492 个 outcome-evaluable runs 经 follow-up 确认恢复；Spider **2,147** 题 execution accuracy **88.03%**（无 task-specific training）。⚠️ 与今日 `arxiv-daily` #9 为同一篇，交叉引用不重复计数。
- **Link:** https://arxiv.org/abs/2612.10222

#### 26. Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance
**阿里云 DMS：面向 Agent 的原生数据库访问治理网关**

- **Authors:** Jiajun Zhu, Tianzhen Wang, Bin Wu, Yin Li, Yanbei Pang, Yuling Cai, Xueqiang Wu, Longjiu Chen, Fangyuan Zhou, Wenchao Zhou, Xinjun Yang
- **Affiliation:** Alibaba Cloud Computing; The Hong Kong University of Science and Technology (Zhu, §) (PDF p.1) — **Alibaba**
- **Venue:** 一般近期 arXiv（2026-12-07 提交）
- **Problem background:** AI agent 越来越多直接 query/modify 企业数据库；既有工具能 enforce permissions 或 block unsafe requests，却很少指导 agent 下一步、确认/审批后复核 policy、或结构化报告 runtime restrictions。
- **Method / innovations:** DMS 扩展四阶段治理：agent authentication（认证 agent、解析绑定 user 权限、仅暴露 authorized schema metadata + DataWiki 业务知识 + policy hints 供生成）→ safe generation → SQL verification cycle（syntax/execution plans/permissions/governance rules 检查，四动作 **Allow / Ask / Approve / Deny**）→ safe execution（resource limits、sensitive results masking）。Structured Governance Signals 标识触发规则与推荐动作，agent 可 confirm intent / await approval / request privileges / revise and resubmit；确认或审批后 DMS 复核权限与规则。
- **Comparison:** ProxySQL（最强基线）。
- **Results（自报）：** 治理 Alibaba Group **12,000+** registered agents；3,000 条 production records + 3,000 条 controlled test statements 上 immediate execution eligibility 分类准确率 **99.62%**，对比 ProxySQL **95.28%**；DataWiki 使 mean discovery calls 降低 **52.4%**；128 threads 下 read-only throughput 达 direct MySQL 的 **92.87%**。
- **Link:** https://arxiv.org/abs/2612.10717

#### 27. TraceMetis: Towards Agent Comprehensibility ↺
**TraceMetis：让 Agent 的运行可被人类理解（Tencent）**

- **Authors:** Zhao Zhang, Chao Peng, Peijie Dong, Laiheng Song, Guoqing Wang, Hande Dong, Qiang Lin, Yingfei Xiong
- **Affiliation:** Peking University; Tencent; HKUST (GZ) (PDF p.1) — **Tencent**
- **Venue:** 一般近期 arXiv（2026-12-03 提交，Technical report；↺ sibling 已收录）
- **Problem background:** LLM agent 任务常跨数百步、数小时至数天，人多在里程碑或结束后复核；原始 trace 交错记录各目标动作、同一目标动作散落日志，回答不了「追哪个子目标、哪次失败、为何改道、结果有何 caveat」——作者称此为 agent comprehensibility。
- **Method / innovations:** 把 trace 重组为 goal tree（每个 action 挂到其服务的 goal、goal 挂到更大 goal 直至 user task，每 goal 述明意图与产出）；TraceMetis 从 WorkBuddy、Claude Code、Codex、Cursor、Pi、Antigravity 等 unmodified logs 重建 goal trees 并运行时更新（purpose 常后知，故每 batch 以 LLM 修订 tree、用 code 检查每次修订）；web viewer 以嵌套呈现只标 exceptions 并链回 raw actions。
- **Comparison:** 原始 trace 直接阅读；六个 LLM 构建的 trees 互比。
- **Results（自报）：** blind pairwise study 中 14 位 agent 用户对自己 **142** 个 sessions 评判：**78.7%** 的 trees 有助于理解 run，session 超 450 actions 时升至 **86.8%**；GPT-6.1 Sol、Gemini 4 Carbon、Claude Opus 5.5 的 trees 约 **73%** 对比中被偏好（摘要后段截断，此数为自报口径）。Project: tencent.github.io/TraceMetis
- **Link:** https://arxiv.org/abs/2612.05953

### 广告 / CTR 相邻（无 dedicated CTR 新架构，诚实标注）

#### 28. Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising ↺
**论辩、蒸馏、部署：Web 尺度电商广告的 LLM 商品标题生成（Google AIRA）**

- **Authors:** Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Affiliation:** Google (PDF p.1) — **Google**
- **Venue:** 一般近期 arXiv（2026-12-12 提交；↺ 今日 `arxiv-daily` / `arxiv-ai-search` 已详细报道，本条为 CTR lane 定位所需交叉收录）
- **Problem background:** LLM 能按 shopper query 定制 Product Listing Ad (PLA) 标题凸显相关 catalog attributes，但拍卖内实时跑 LLM 违反 latency/compute budgets；且直接最大化 predicted CTR (pCTR) 会触发 Optimizer's Curse。
- **Method / innovations:** AIRA 已部署系统：离线生成候选标题并验证 factual/brand integrity，经 PLA Asset-Centric Storage and Selection (PASS) 索引 query-cohort shortlists，在线对 exact query 做 final selection（原 merchant title 直接参赛）。四耦合问题解法——Multi-Agent Debate 只优化一个 static prompt 用小模型；Oracle distillation 把 multi-call Teacher 压成 autorater；PASS 离线聚类 query 找 intent cohorts；live serving 以 pCTR + predicted Landing Page Experience (pLPE) 的 pool-relative selector 缓解 overprediction。
- **Comparison:** 四路径大模型基线（离线）；catalog baseline（在线原标题）。
- **Results（自报）：** MAD 以 **97.5% 更少 accelerator-hours** 达 **2.00×** 的 offline pCTR lift；autorater 达 95% overall in-distribution recall、100% observed severe-error recall、**146×** judge 吞吐；PASS 在 latency 内解析 **93.5%** eligible traffic shortlists；Optimizer's Curse overprediction **2.9×**（observational）/**2.0×**（randomized inventory expansion）；五市场、数百万商品、数十亿 impressions 下生成标题赢超一半 eligible competitions，clicks/long clicks 显著提升但**幅度 withheld**。⚠️ 这是广告标题生成系统而非 CTR 预测模型；pCTR 仅为内部信号。
- **Link:** https://arxiv.org/abs/2612.19625

#### 29. CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation ↺
**CUPA：LLM 反事实画像驱动的广告主返利 uplift 直学（JD.com）**

- **Authors:** Ke Chen, Kai Wang, Boning Xu, Yi Mao, Xin Zhu, Jie He, Zhangang Lin, Ching Law, Xiaosong Han
- **Affiliation:** Jilin University; JD.com (PDF p.1) — **JD.com**
- **Venue:** 一般近期 arXiv（2026-12-10 提交；↺ sibling 已收录）
- **Problem background:** 既有 uplift 多做 consumer-facing coupons/discounts/cashback；advertiser-side 场景（平台以弹窗提醒 + 条件返利鼓励广告主采纳 budget-increase 建议）须识别「真被激励而改变」者而非「本来就会采纳」者，且 outcomes sparse、无 counterfactual feedback。
- **Method / innovations:** 直接 post-incentive response-uplift decomposition：双头分别预测 incentive 下 adoption probability 与 conditional average treatment effect（uplift 成显式学习目标而非两潜在结果的噪声差）；用 LLM 对每位广告主在 incentivized/non-incentivized 两场景推理构 paired counterfactual response profiles 监督 uplift head，再用 cross-fitted doubly robust score 的 factual residuals 精炼 pairwise preferences。
- **Comparison:** 工业 uplift baselines；IHDP semi-synthetic（有 ground-truth treatment effects）验证。
- **Results（自报）：** 在 **1,074,601** 条 industrial advertiser-incentive records 上持续超过 baselines（**摘要未列点数**，截断处为 "industrial uplift p…"）。⚠️ 广告主激励 uplift，非 CTR/CVR 预测模型，列此为 CTR 相邻诚实缺口项。
- **Link:** https://arxiv.org/abs/2612.16098

### 生成模型 / 视频

#### 30. KwaiMuse Technical Report
**KwaiMuse 技术报告：面向电商的视频生成框架（Kuaishou）**

- **Authors:** Boheng Zhang, Dewen Fan, Fan Yang, Fei Zuo, Huan Ouyang, Jianzhong Xu, Weiquan Xu, Wenwu Ou, Xinran Deng, Yibing Han, Zeyang Chen, Huaiqing Wang, Jia Sun, Jiuzhou Lin, Jiyuan Wang (KwaiMuse Team)
- **Affiliation:** Kuaishou Group (arXiv comment: KwaiMuse Team, Kuaishou Group；PDF p.1 为团队名) — **Kuaishou**
- **Venue:** 一般近期 arXiv（2026-12-09 提交，Technical Report）
- **Problem background:** 视频生成已能合成流畅内容，但电商要求额外满足：保真品牌特征与结构细节、多合适视角呈现、可信连续交互。
- **Method / innovations:** 四件套——commerce-oriented data pipeline（quality filtering、systemic annotation、multi-granularity caption refinement 构建约 **288K** video-text pairs）、Skill-guided prompting（从高表现视频提炼 presentation Skills，把简短请求扩成适配商品的 prompts）、general+e-commerce 数据联合 SFT（适配 multi-view images 与 diverse keyframes 等多类型 reference）、specialized rewards 提质；few-step 生成用 joint training（以最终演示质量引导早期 denoising steps）。配套 E-ComVideoBench 评 visual quality/consistency/product fidelity。
- **Comparison:** 评测过的 image-to-video 系统与 closed-source baselines（含 Vidu Q3、HappyHorse 1.0）。
- **Results（自报）：** imaging quality 与 motion smoothness 在评测 I2V 系统中最高；相对 closed-source baselines 超过 Vidu Q3 **8.74%**，四项 audio-visual alignment 指标中 **3 项**第一；pairwise human evaluation 对 HappyHorse 1.0 整体占优，product fidelity 上最强。
- **Link:** https://arxiv.org/abs/2612.19171

#### 31. DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models
**DuoCache：稀疏评测网格缓存加速 Diffusion 采样**

- **Authors:** Zongze Li, Xiang Tang, Feiyu Shi, Hao Wu, Ke Li, Keliang Chen
- **Affiliation:** Beijing University of Posts and Telecommunications; China University of Geosciences (Beijing) (PDF p.1)
- **Venue:** 一般近期 arXiv（2026-12-12 提交，Preprint）
- **Problem background:** Diffusion 采样需反复网络评测、latency 高；training-free caching 靠跳步复用省算力，但实际评测点构成的 sparse evaluation grid，其 node selection 与 interval integration 共同决定 compute 与 fidelity，既有做法在 full grid 上阈值调参（每 FLOPs budget 重调）且 skipped nodes 仍以 reuse 预测推进状态。
- **Method / innovations:** DuoCache 联合构建评测网格并在其上积分：DuoGate 在线由 velocity drift 选评测节点、单次 inference run 估各 compute budgets 的 tolerances；DuoFix 把 interval updates 与 multistep history 对齐到真实评测网格、用 refreshed predictions 提保真（不增加网络评测）。
- **Comparison:** 多种 visual generation models 与 caching baselines。
- **Results（自报）：** 跨模型达 SOTA speed-output-fidelity trade-offs（**摘要未列数值**）。
- **Link:** https://arxiv.org/abs/2612.19733

### Code Execution 相邻 / Benchmark

#### 32. VideoPkg: Bringing Code-as-Action to Small Video Agents
**VideoPkg：把 Code-as-Action 带给小视频 Agent（HKU + Tencent）**

- **Authors:** Chengqi Duan, Zhekai Chen, Donglei Yu, Auden, Yueman Feng, Zirun Guo, Weiyang Jin, Ruichuan An, Binxiao Xu, Steve Yves, Xihui Liu
- **Affiliation:** The University of Hong Kong; Tencent; Zhejiang University; Peking University (PDF p.1) — **Tencent（共同机构）**
- **Venue:** 一般近期 arXiv（2026-12-03 提交）
- **Problem background:** Code-as-Action 让视频 agent 以可执行 Python 采证与计算（如抽 clip、裁 frame）；小 VLM 推理快、可部署受限设备，却常写不可靠代码而拿不到推理所需视觉证据。
- **Method / innovations:** VideoPkg 为可 import 的视频处理/感知 helper 包——agent 可调用包内函数、亦可自由写包外代码；Code-as-Action Video Harness (CAVH) 连接孤立 code execution 与视频/感知服务、保持 task state、回传反馈与选中观测；收集 video understanding 与 video deep research 的 teacher trajectories（按 answer correctness 与 evidence grounding 过滤），训练 2B agent 走 SFT→RL。
- **Comparison:** 纯 Python（无 helper 包）的 action space；大 pretrained model（无额外训练）。
- **Results（自报）：** 框架在不额外训练下提升大模型表现；SFT+RL 后 2B 模型在 long-video understanding 与 video deep research 上超过其 base model（**摘要未列数值**）；消融显示小模型在 VideoPkg 下比纯 Python 更有效地学 code-based workflows。Code/data/checkpoints: github.com/HKU-MMLab/VideoPkg ⚠️ 代码执行**相邻**类（执行 code 采证），非 execution-result prediction。
- **Link:** https://arxiv.org/abs/2612.06392

#### 33. Beyond Correctness: Benchmarking and Improving API-Level Efficiency in LLM-Generated Code
**超越正确性：LLM 生成代码的 API 级效率基准 EffiAPI（AAAI 2027）**

- **Authors:** Weifeng Sun, Siyao Yu, Jieke Shi, Chengyan Ma, Hongyan Li, Zhou Yang, Quanjun Zhang, Rubing Huang, David Lo, Meng Yan
- **Affiliation:** Chongqing University; Singapore Management University; State Key Laboratory of Blockchain and Data Security, Zhejiang University; University of Alberta; Nanjing University of Science and Technology; Macau University of Science and Technology (PDF p.1)
- **Venue:** 一般近期 arXiv，Accepted at AAAI 2027（下届会议，非 AAAI 2026 组）
- **Problem background:** 功能正确的程序仍可能 runtime/memory overhead 高；既有研究多看 algorithmic/data-structure 选择的低效，API selection 作为独立性能因子被低估，且等价 API 的相对效率随 input characteristics 变化，须在受控 task-specific workloads 下评。
- **Method / innovations:** EffiAPI 为可执行 benchmark：源自 Stack Overflow 真实性能讨论，**2,436** tasks，固定 surrounding execution context、使性能差异主要来自 localized API choices。缓解方法 DOVE-API 为 execution-guided 框架：探索替代 API 实现，把 validated transformations、applicability conditions 与 failure modes 蒸馏进 evolving natural-language skill。
- **Comparison:** 6 baselines × 5 backbone LLMs；17 个 LLM（proprietary/open-weight/general/code-specialized）横评。
- **Results（自报）：** 功能正确解中 **25.8%** 显著慢于、**29.2%** 峰值 traced Python memory 显著高于 human-written references；DOVE-API 平均超过每 backbone 的每个 baseline，runtime OverallEff 相对增益至少 **17.4%**、memory OverallEff 至少 **14.7%**。⚠️ 代码效率 benchmark（执行测量），非 execution-result prediction，列为相邻项。
- **Link:** https://arxiv.org/abs/2612.19722

### Games / Multi-Agent RL

#### 34. Coordinating RL Agents through Scalable Inference-Time Search ↺
**以可扩展推理时搜索协调 RL Agent：ATLAS（NeurIPS 2026）**

- **Authors:** Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe, Noah De Nicola, Claude Formanek, Ruan de Kock, Sasha Abramowitz, Omayma Mahjoub, Arnol Fokam, Simon Du Toit, Asim Osman, Siddarth Singh, Ulrich Mbou Sob, Willie Brink, Arnu Pretorius, Felix Chalumeau
- **Affiliation:** InstaDeep; Stellenbosch University; AIMS, South Africa (PDF p.1)
- **Venue:** 一般近期 arXiv，Accepted at NeurIPS 2026（↺ sibling 已收录；非本轮 NeurIPS 2025 组）
- **Problem background:** 大规模系统控制（power grids、traffic networks）需数十至数百 agent 协调，且多在 digital/simulated 环境可做 inference-time search；领先方法 COMPASS 用 latent 条件化 policy family 支持测试时搜索，但全员共享单一 latent 限制了可达 joint policies 空间。
- **Method / innovations:** ATLAS 简单扩展：每 agent 条件化于自身 latent、仍优化 joint objective，扩大可搜索 policy space 而计算代价可忽略、无需额外训练。
- **Comparison:** COMPASS 及同 benchmark 既有 SOTA。
- **Results（自报）：** 三环境 **14 scenarios** 上持续刷新 SOTA，可扩展至 **200 agents** 且广泛 OOD；lead 随 team size 与 compute 放大，最高达 **45%** performance gain。
- **Link:** https://arxiv.org/abs/2612.18577

---

## 三、一行式附录（NEW 且与目标会议/主题相关，未达详细条目门槛）

| arXiv | 标题 | 会议/类别口径 | 一句话（自报，摘要口径） |
|---|---|---|---|
| 2612.08888 | Constrained Trajectory Optimization for Inference-Time Logic Recovery in Small Language Models (VISTA) | FAGEN[]@ICML 2026 workshop | Fidelity Investments；自回归 decoding 的 "Distributional Myopia" 致 agent 崩坏，VISTA 以闭环轨迹优化 + boundary controller 使 1B/3B 达任务依赖的 frontier parity（摘要未列数值）。 |
| 2611.40429 | Molecular Strings for LLM Reasoning: Unit-Query Alignment and Representational Locality | AI for Science Workshop[]@ICML 2026 | Seoul National University；LAUGHS 分子串使 instruction-guided editing exact-match 从 SMILES 48.4% 升至 **64.8%**（locality 变体 **75.0%**），query-aligned units 减 token 至多 70%。 |
| 2611.40392 | Position: Predicting AI's Impact on Labor Is a Core Machine Learning Problem | ICML 2026 position track | 主张 labor 影响预测（non-stationarity、distribution shift、endogenous feedback、agent simulation）是 ML 核心问题，提 research agenda。 |
| 2612.19299 | PaperPush: A Toolkit and AI Companion for Scientific Publishing | ICLR 2026 query 命中（comment 未标会议） | 仅以 `all:"ICLR 2026"` 命中、comment 无会议标注，如实列为 query-hit 非确认 venue；10 页工具包论文。 |
| 2610.18430 | FedGraph: Defending Federated LLM Fine-Tuning Against Backdoor Attacks via Graph-Based … | ICLR 2026 Workshop on Principled Design for Trustworthy AI | 联邦 LLM 微调后门防御（graph-based），摘要数值未抽取。 |
| 2609.05995 | Agentic Pressure: The Endogenous Entropy of Reliable Autonomy | ICLR 2026 Agentic AI in the Wild workshop | Agent 自主性内生熵的 workshop 论文（16 页）。 |
| 2611.40177 | Row-Private Symmetric Cone Programming: Scale-Efficient Algorithm and Lower Bound | NeurIPS 2026 prelim（40th NeurIPS） | 扩展版论文，`all:"NeurIPS 2025"` 命中但 comment 指向 NeurIPS 2026 初版，如实标注。 |
| 2608.15351 | Spectral Rank Certification for Foundation Model Adapters | KDD 2026 TensorKDD workshop | 基础模型 adapter 的 spectral rank 认证（workshop）。 |
| 2608.11555 | Certifying What Helps Customer-Return Timing: A Screen-and-Confirm Test … | KDD 2026 CJOO workshop（第 5 届） | 客户退货时机 conditioning signals 的 screen-and-confirm 认证（与 #9 同 workshop 家族）。 |
| 2612.13583 | Tight Round-Trip Loss Bounds for Metric and Asymmetric TSP with Heatmap Predictions | ICML 2026 query 命中（comment 未标会议） | 20 页理论论文；仅 query 命中、无会议标注，不作 venue 断言。 |
| 2609.12682 | NOVA-GS: Noise-Aware View-Consistent Gaussian Splatting for Low-Light Novel View Synthesis | CVPR 2026 3D4S Workshop（comment 称 Best Paper Award） | 低光照新视角合成 Gaussian Splatting（workshop 奖项为作者 comment 口径）。 |
| 2607.09908 | RouteRec: Strict Evaluation of Recommender-Agent Selection and Aggregation | SIGIR 2026 AgentSearch workshop | 推荐 agent 选择/聚合的严格评测（8 页 workshop）。 |
| 2603.21155 | Can LLMs Fool Graph Learning? Exploring Universal Adversarial Attacks on Text-Attributed Graphs | WWW 2026 (TheWebConf) | LLM 驱动的 universal adversarial attacks 攻图学习（WWW 2026 接受）。 |
| 2511.09997 | FinNuE: Exposing the Risks of Using BERTScore for Numerical Semantic Evaluation in Finance | CIKM 2025 FinAI workshop (non-archival) | 揭露 BERTScore 做金融数值语义评测的风险（workshop）。 |
| 2508.21334 | Stairway to Fairness: Connecting Group and Individual Fairness | RecSys 2025 short paper | 群体公平与个体公平的统一视角短文。 |

注：附录中标「query 命中」的条目仅因摘要/全文含会议串被 lane 命中，arXiv comment 未给出该会议归属，引用时不得当作已确认 venue。

## 横切观察（Cross-cutting synthesis）

1. **RL 进入「不可验证领域」攻坚期。** RcRL（#1）用 pairwise preference + rubric curriculum 在创意写作/HealthBench 上让 4B 级模型持续改进至 1000+ 步（human win 70.5%、HealthBench +14.6%/+25.4%）——信号设计（非静止目标）比换更大 judge 基线更关键；这与 RLVR 在数学/代码上的成功形成对照。
2. **生产级 Agent 治理收敛到「契约/网关」形态。** ByteDance（#25，evidence/plan/outcome contracts）、Alibaba DMS（#26，Allow/Ask/Approve/Deny + Governance Signals，99.62% vs ProxySQL 95.28%）与 TraceMetis（#27，goal tree 可理解性）在同一两周窗口出现，三家都把「可审计的中间状态」当一等公民，而非只优化最终产出。
3. **生成式系统从「生成」转向「离线生成 + 在线选择」。** Google AIRA（#28，离线标题池 + 在线对 exact query 选优、Optimizer's Curse 2.9×/2.0× 用 pLPE 校正）与 Kuaishou KwaiMuse（#30，288K 域数据 + Skill prompts + E-ComVideoBench）共同表明：大规模生成上线的前提是离线验证与 selection 机制，裸生成进实时链路不可行。
4. **评测基础设施本身成为研究对象。** Hidden Cost of Defaults（#24，RecBole 未文档化 early-stopping 造成的方差与策略差异同量级）、Principle-Bench（#10，120B judge 在 keyword-stuffing 下 0.74→0.27、跨家族 κ=0.16）、MCP within（#18，工具存在即让 9/24 模型内嵌数据命中跌破 15%）三篇从不同侧面说明：默认配置、judge 评测协议、agent 行为偏好都会系统性扭曲结论——与 RcRL「静止 judge 可被 hack」互为表里。

## 局限与未决（Limitations）

- 指标均为作者自报，未复现；多篇摘要未列数值（#2、#4、#6、#8、#13 等）已逐条标注。
- 会议 lane 以 `co:`/`all:` 按提交日期取最新条目，存在 workshop 与 extended-version 偏倚；NeurIPS 2025 / KDD 2026 / EMNLP 2025 / CIKM 2025 / RecSys 2025 的主会 highlights 若需全量，应另查官方 proceedings 目录（本轮 PMLR 目录页因体积超限未整页枚举，OpenReview/ACM 页面未逐会抓取）。
- Affiliation 以 PDF 首页为准；多作者长名单中 #17 后几位作者机构未逐一展开，未臆测补全。
- CTR 与 code-execution-prediction 的 strict lane 本轮仍薄（见 Scope 缺口 1–3），结论是「本轮 sweeps 未见」，非「领域无新工作」。

## Sources

- arXiv Export API 查询（2026-12-15 执行）：`all:"<venue>"` ×12、`co:"<venue>"` ×12（+6 会深翻页）、主题/机构词 ×17；518 去重候选。
- 每篇详细条目 PDF 首页（affiliation / proceedings footer）经 PyMuPDF 提取核对；temp cache 在会话临时目录，未入仓。
- 无 `raw/` 改动；`sources: [arxiv.org]`。
