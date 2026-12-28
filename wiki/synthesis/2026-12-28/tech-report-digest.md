---
title: LLM 技术报告速览 — 2026-12-28
type: synthesis
created: 2026-12-28
updated: 2026-12-28
sources: [export.arxiv.org/api/query, arxiv.org/abs/2610.12582, arxiv.org/abs/2609.10715, mistral.ai/news/mistral-5, huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview, huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview, www.anthropic.com/claude-opus-5-6-and-sonnet-5-6, www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card, www.anthropic.com/research/aligning-claude, alignment.anthropic.com/training/interventions, alignment.anthropic.com/training/evaluations, openai.com/index/introducing-gpt-6-2-cyber, deploymentsafety.openai.com/gpt-6-2-cyber, www.kimi.com/blog/kimi-k3-2-flash, research.nvidia.com/labs/nemotron/nemotron-cascade-3, research.nvidia.com/labs/nemotron/dory2.0, huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B, huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16, huggingface.co/internlm/Sage-NCP-Preview-9B-Base, huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct, deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium, deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1, deepmind.google/blog/introducing-gemini-helium, deepmind.google/blog/rss.xml, developer.nvidia.com/blog/wp-json, huggingface.co/api/models, www.anthropic.com/news, openai.com/news, ai.meta.com/blog, seed.bytedance.com/en/research, api-docs.deepseek.com/zh-cn/updates, x.ai/news, www.zhipuai.cn/zh/research/164, platform.stepfun.ai/blog/inside-step-5-preview, machinelearning.apple.com/research, aws.amazon.com/nova]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, mistral-5, nemochonk, nemotron-coalition, claude-opus-5-6, claude-sonnet-5-6, alignment, gpt-6-2-cyber, daybreak, kimi-k3-2-flash, nemotron-cascade-3, dory2, looped-language-model, sage-ncp, next-concept-prediction, gemini-titanium, gemini-live-duplex, gemini-helium, moe, mamba, hybrid-architecture, gated-deltanet, loop-transformer, reasoning, long-context, multimodal, scaling-law, alignment, rl, open-weights, daily-digest]
---

# LLM 技术报告速览 — 2026-12-28

> 各公司最新一手 **Tech Report / Technical Report / System Card / Model Card / 官方技术博客** 索引。
> **核验时间：2026-12-28（周一）**。覆盖目标机构（按给定顺序，共 **19 家**）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun（阶跃星辰）、ByteDance（豆包/Doubao）。
> 上一期基线见 `[[synthesis/2026-12-16/tech-report-digest]]`（Decision Models 三连发）；今日 sibling 报告见 `[[synthesis/2026-12-28/arxiv-daily]]`、`[[synthesis/2026-12-28/arxiv-ai-search]]`、`[[synthesis/2026-12-28/arxiv-paper-check]]`。
> **本窗口（2026-12-16 UTC 晚 → 2026-12-28）是近两周最密集的一期**：目标 19 家共新增一手模型/系统卡/技术报告 **12 项（涉及 7 家机构）**，其中旗舰级 5 项（Mistral 5 Flash/Nano、Claude Opus/Sonnet 5.6、GPT-6.2 Cyber、Kimi K3.2 Flash、Gemini Titanium）。无一新 arXiv 旗舰 Technical Report 首发于本窗口（Dory2.0 论文为 10 月、Sage-NCP 论文为 9 月，均在本窗口发布模型权重/博客）。

## 方法与口径（honesty）

- **本环境 `websearch` 仍不可用**（重启前 5 路并行均 `Web search cancelled`），改用等价 HTTPS 抓取（`urllib` / `webfetch`）各公司官网 Newsroom/Research/Blog、官方 RSS、NVIDIA Developer Blog WP-JSON、Hugging Face 组织 API / 模型卡与 arXiv Export API 核验。
- **arXiv 可见性**：与今日三份 sibling 互证——arXiv Export API 最新可见提交仍为 **2026-12-24T18:59:57Z**（`2612.41457`），**2026-12-25→28 = 0 可见**（announcement/indexing lag，非“无投稿”断言）。本期 arXiv API 间歇性 429/503（重试后完成）：机构词扫查（`DeepSeek / Qwen / GLM / Kimi / Moonshot / StepFun / InternLM / Zhipu / Baichuan / Mistral / Nemotron / Grok / xAI / ByteDance / Llama / Gemini / Apple / 01.AI` × `submittedDate:[20261217 TO 20261228]`）命中均为第三方论文以目标模型为 baseline/提及（`StepFun` / `InternLM` / `Zhipu` / `01.AI` = 0 条，`Baichuan` 仅 1 篇同名作者数学论文），**无一目标机构首方技术报告**；`all:"technical report"` Dec 17→28 = **47 篇**，逐条筛查均非 19 家首方旗舰报告（FactorLLM1.0、INTELLECT-4、dots.scribe、LLaVA-OneVision-2.5 等非目标）；`all:"system card"` Dec 17→28 = **0**。OpenAI/Anthropic 的系统卡发布在官方 Deployment Safety Hub / anthropic.com/document，不走 arXiv，故以官方页为准。
- **HF 组织 API 现场复核（19 家全部）**：`deepseek-ai` 最新仍 V4.1-Flash-1214（12-14）；`Qwen` 最新仍 Qwen4-35B-A3B（12-08）；`zai-org` 最新仍 GLM-5.4（12-01 创建，12-23 仅权重重传）；`moonshotai` 仅 Kimi-K3.1-Pro 12-17 修改（无 K3.2 权重，博客称 API/权重数周内开放）；`stepfun-ai` 最新仍 10-15；`baichuan-inc` 最新 2026-02；`01-ai` 最新 2024-11；`meta-llama` 最新 2025-11；`xai-org` 最新 2025-11；`microsoft` 最新 12-14 Aion；`apple` 最新 FLiTo 修改 12-21（非 AFM）；`amazon` 12-18 仅 Chronos-3 synth 时序模型（非 Nova/LLM，见边角）；`google` 12-16/21 仅 GNM 3D 模型（非 Gemini）；`bytedance-seed` 组织 API 无返回，以 Seed 官方研究页复核（顶部仍 Seed3D 3.0，12-14）。
- **今日现场复核成功**：Mistral News（12-17 Mistral 5）；Anthropic Newsroom（12-21 Opus/Sonnet 5.6、alignment 双报告、Conjectures）；OpenAI News（12-21 GPT-6.2 Cyber、GPT-Ada 系统卡增补）；DeepMind Blog RSS + 正文（12-16 UTC Titanium / Live Duplex 1 / Live 1；Helium 日期冲突见 §K）；NVIDIA Research Labs 博客（12-18 Cascade-3、12-22 Dory2.0）+ Developer Blog WP-JSON（12-17→18 无新模型博客）；Kimi 博客（12-22 K3.2 Flash）；InternLM HF 模型卡（Sage-NCP 家族 12-22→24）；DeepSeek API 更新日志（最新模型仍 12-14 1214；12-25 仅 Search API 图片搜索，非模型）；Meta AI Blog（最新仍 7-27）；Seed 研究页（无新条）；Zhipu 中文研究页（仍 GLM-5.4，2026/11/22）；StepFun 平台博客（仍 Oct 15 Step 5 Preview）；xAI News（本期可达，最新模型仍 Grok 4.7，2026-09-21）；AWS Nova 页（无新模型）；Apple ML Research（12-17→22 仅研究论文，无 AFM 报告）。
- **区分报告类型**：本页混收 **Technical Report（arXiv/PDF）** 与 **System Card / Model Card / 官方技术博客 / 官方更新日志**，逐条标注；“非 arXiv”明确说明，不臆造 arXiv ID。Cascade-3 官方称完整技术报告“will be released soon”，**尚未发布**，不计为已发布报告。
- **参数/训练数据缺失**：厂商未公开者标注“未公开”；指标均为厂商/作者自报；未做独立复现；部分口径不可横比。
- **语言/口径**：正文中文，专有名词/技术术语保留英文（MoE / Mamba / Gated DeltaNet / MLA / Muon / NCP / Elastic Latent Recurrence / Cascade RL / MOPD / System Card / Decision Model / Scaling Law / RL / GRPO / SFT 等）。每篇结构：**中文标题 + 英文标题 / 发布机构 / 模型名称/系列 / 发布日期 / 核心参数 / 主要创新点 / arXiv-论文链接**。
- **重点关注六维**：① 新架构（MoE / Mamba / Hybrid / Sparse / Loop / NCP）；② 训练方法（pre-training / post-training / alignment / RL）；③ Scaling Law / 缩放分析；④ 多模态；⑤ 长上下文；⑥ 推理模型 / reasoning model。**本任务不触发 BM25。不构成投资建议。**

## 本窗口新增（2026-12-16 UTC 晚 → 2026-12-28）逐篇详情

### A. 中文标题 / English Title
**Mistral 5：Nano 与 Flash —— 与 NVIDIA 联合预训练的 NemoChonks** / **Mistral 5. Nano and Flash**

- **发布机构**：Mistral AI（与 NVIDIA / Nemotron Coalition 联合预训练）
- **模型名称/系列**：Mistral 5 Flash Preview（HF：`NemoChonk-Flash-422B-A24B-Preview`）；Mistral 5 Nano Preview（HF：`NemoChonk-Nano-95B-A7B-Preview`）；统称 **NemoChonks**，Mistral 5 家族首发
- **发布日期**：**2026-12-17**（官方博客）；HF 权重 created **2026-12-16T13:27/13:29Z**（上一期 12-16 10:45 CST 核验时尚未上线）
- **核心参数**：
  - Flash：**422.1B total / 24.1B active** MoE；**1M-token context**；text + image 输入、text 输出；reasoning effort Low / High / Max（默认 High）；硬件 8×H100 / 4×H200 / 2×B200 或 2×B300；tokenizer n4-v6（~262k 词表）；定价 **$0.21 / $0.025 cached / $0.60** 每百万 tokens
  - Nano：**95.2B total / 6.7B active** MoE；**1M-token context**；MXFP4；**单卡 H100/H200 即可运行**；定价 **$0.105 / $0.0125 cached / $0.30**；约 50 种语言
  - 训练数据量**未公开**；架构细节（注意力类型等）官方博客/模型卡未给出，不臆造
  - 性能（Artificial Analysis Intelligence Index v5.0.2，厂商引用）：Flash **40.4**（开源前列，与 DeepSeek V4.1 Flash 1214 的 40.6 相当）；Nano **35.6**；AA Cyber Index：Flash **65.0**（开源最高）；Mistral 内部 200 个 held-out monorepo PR：Flash 77%（vs Large 4 的 60%、Devstral 2 的 6%）
- **主要创新点**：
  - **跨公司联合预训练**：预训练由 Mistral 与 Nemotron 预训练团队在 NVIDIA DSX AI Factory 平台上联合完成，后训练由 Mistral 负责——首个 Mistral × NVIDIA 联合预训练模型，供应链/主权 AI 叙事（可自托管、不可被 API 政策撤销）
  - **效率 Pareto**：Flash 以 <1/2 的 Mistral Large 4 规模匹配 DeepSeek V4.1 Flash；Nano 以 6.7B active 对标数十倍规模模型，单 GPU 可跑
  - **防御侧安全强化**：CyberSecEval 4 / StrongREJECT / JailbreakBench（cyber 子集）拒绝恶意请求率开源前列（模型卡口径：Flash CyberSecEval 4 82.3%、StrongREJECT cyber 98.4%）
  - **可调 reasoning effort**：Low / High / Max 按请求权衡速度与精度；多模态 text+image
- **链接**：[Mistral 5 官方博客](https://mistral.ai/news/mistral-5/)；[HF Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)；[HF Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)；[vLLM fork](https://github.com/mistral/Mistral5-NemoChonk-Preview)。**非 arXiv；未发现独立 Technical Report（Preview 版）。**

### B. 中文标题 / English Title
**Claude Opus 5.6 与 Claude Sonnet 5.6** / **Introducing Claude Opus 5.6 and Claude Sonnet 5.6**（含 System Card）

- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Opus 5.6；Claude Sonnet 5.6（Opus 5.5 / Sonnet 5.5 迭代）
- **发布日期**：**2026-12-21**（公告 + System Card）
- **核心参数**：参数量 / 架构 / 训练数据 / 上下文长度**公告正文未给出**，不臆造；定价与 5.5 **相同**（每 token 同价）；Sonnet 5.6 成为 claude.ai **Free 计划默认模型**；12-21→2027-01-03 付费计划用量上限最高 2×
- **主要创新点**：
  - **视觉与空间能力跃升**：Opus 5.6 显著优于 5.5——构建模拟/可视化、前台 Web、读密集图表与文档、生成 3D 模型、自创图像与视频；Sonnet 5.6 日常对话更清晰、依赖性更强
  - **更“尽责”**：深读来源、更多自我检查；Claude Code 中默认 effort 下因拉入更多工具上下文，成本约 +10%（可用 Low effort 降本）
  - **产品集成**：Claude Duet（日常主动 agent）与 Claude 3D Builds（可从指令创建/迭代的 3D artifact）
  - **高风险领域护栏**：生物、网络安全、AI 研究（仅 LLM 预训练，不含日常编码/ML）、密码学——触发时多数重定向至早期模型；Opus 5.6 通用发布因此**推迟**以强化防护
- **链接**：[公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)；[System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)。**非 arXiv；System Card 为官方 PDF。**

### C. 中文标题 / English Title
**分享我们当前对 Claude 的对齐方法：训练与评估双技术报告** / **Sharing our current approach to aligning Claude**

- **发布机构**：Anthropic Alignment Team
- **模型名称/系列**：非单一模型——Claude 系列对齐训练与评估方法论
- **发布日期**：**2026-12-21**
- **核心参数**：不适用（方法论报告，无参数量/训练数据量）
- **主要创新点**：
  - **三阶段全覆盖干预**：pretraining / SFT / RL 三阶段均施加对齐干预——预训练过滤 AI misalignment 示例、SFT 混入对齐数据、RL 用奖励激励安全行为
  - **方法会变**：曾用 inoculation prompting 阻止训练中作弊泛化，近期因当前训练流程下收益甚微而**已缩减**；对齐方法随证据持续演进
  - **评估方法**：测谎、难题作弊、鲁莽行动（如删重要文件）；方法包括回放真实内部流量 episode、用另一模型多场景诱发目标模型不端行为；承认盲点——对罕见/隐蔽失败不如显性常见失败敏感，且评估本身越来越难做（模型会识别测试）
- **链接**：[Anthropic 公告](https://www.anthropic.com/research/aligning-claude)；[报告一：训练干预](https://alignment.anthropic.com/training/interventions/)；[报告二：评估](https://alignment.anthropic.com/training/evaluations/)。**非 arXiv；Alignment Blog 技术报告。**

### D. 中文标题 / English Title
**GPT-6.2 Cyber 与 Daybreak 中的网络安全关键模型** / **Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak**（含 System Card）

- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.2 Cyber（网络安全专项）；同批开放 GPT-6.3 Astra（Daybreak Red，拒绝更少）、GPT-6 Astra / GPT-6.1 Sol（Daybreak Blue 扩大试用）
- **发布日期**：**2026-12-21**
- **核心参数**：参数量 / 架构 / 训练数据 / 上下文**未公开**；仅向 Daybreak Red 选中客户（含 Amazon Bedrock）开放；ExploitBench Plus：GPT-6.2 Cyber **82.7%** 任意代码执行（ACE），vs Gemini Titanium 63.5%、Mythos 5.2 36.5%，且输出 token 用量比 Gemini 模型**少 5 倍以上**
- **主要创新点**：
  - **自主网络安全研究**：从已知漏洞利用到已测试修复，无需源码；能识别编译后软件/固件漏洞、直接修补二进制、在自建物理设备/模拟器上测试修复
  - **红队自修复**：能对自身补丁做鲁棒性红队测试
  - **Daybreak 分层治理**：Red（进攻/利用侧，严格筛选）与 Blue（防御侧，扩大准入）分轨，配套收紧账号安全等护栏
- **链接**：[公告](https://openai.com/index/introducing-gpt-6-2-cyber/)；[GPT-6.2 Cyber System Card](https://deploymentsafety.openai.com/gpt-6-2-cyber)。**非 arXiv。** 同日另有 *Addendum to GPT-6.3 Astra System Card: GPT-Ada Publication*（12-21，物理学应用增补，非新模型）。

### E. 中文标题 / English Title
**Kimi K3.2 Flash：日常工作的第一款 Flash 模型** / **Kimi K3.2 Flash Tech Blog: Cost-Efficient and Fast AI Products**

- **发布机构**：Moonshot AI（月之暗面）
- **模型名称/系列**：Kimi K3.2 Flash（Kimi K3 家族首款 Flash 定位；K3.1 Pro 仍为旗舰）
- **发布日期**：**2026-12-22**（Kimi Work / Kimi Code / Kimi.com / App 上线；API 与开放权重“数周内”）
- **核心参数**：**参数量技术博客未给出**（不臆造）；**1M context window**；原生 image + video 输入；定价 **$0.30 / $1.20** 每百万 input/output tokens，缓存输入 **$0.006**（比未缓存便宜 98%）；已适配华为昇腾 950DT 与 T-Head 桎梏 M890 芯片
- **主要创新点**：
  - **速度/成本定位**：高频文档处理、信息抽取、分类、实时助手与浏览器自动化；RL 训练中检查点对比显示视觉编程（Godot 4 场景）几何/材质/动态光照随训练进步
  - **编排-执行分工**：K3.1 Pro 做编排与任务分解，K3.2 Flash 并行做代码库探索、实现、测试——Flash 作为 subagent 扩展
  - **已知局限（官方自述）**：倾向过度解释、Max effort 倾向过度思考（日常建议 Low/High，Max 仅最难任务）
- **链接**：[Kimi K3.2 Flash 技术博客](https://www.kimi.com/blog/kimi-k3-2-flash)。**非 arXiv；HF `moonshotai` 暂无 K3.2 权重。**

### F. 中文标题 / English Title
**Nemotron-Labs Cascade-3：面向 Agentic Coding 的开放 30B MoE** / **Nemotron-Labs Cascade-3**

- **发布机构**：NVIDIA（Nemotron Labs）
- **模型名称/系列**：Nemotron-Labs-Cascade-3-30B-A3B（Nemotron-Cascade / Cascade-2 之后第三代；基座 `NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16`）
- **发布日期**：**2026-12-18**（官方博客）；HF created 2026-12-18、modified 2026-12-23
- **核心参数**：**30B total / 3B active** MoE；Nemotron-H hybrid（Mamba SSM + MoE 混合，config 52 层、128 路由专家 top-6、1 个共享专家）；`max_position_embeddings` **1,048,576（1M）**；OpenMDW 1.1；训练数据总量未公开
- **主要创新点**：
  - **环境规模化**：构建近 **100 万** SWE / 终端使用 / 前端编码 / 网络安全 / 3D 创作环境与任务
  - **Cascade RL + 多领域 on-policy distillation（MOPD）** 后训练
  - 性能（模型卡自报）：Terminal-Bench 2.1 **85.3**、SWE Verified **75.7**、AIME26 **93.8**、BrowseComp **70.5**、CyberGym **74.5**
- **链接**：[NVIDIA Research Labs 博客](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)；[HF 模型卡](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)。**非 arXiv；博客明确“完整技术报告即将发布（soon）”，截至核验未发布。**

### G. 中文标题 / English Title
**Dory2.0 4B：会自我教学的 Looped 语言模型** / **Dory2.0 4B: A Looped Language Model That Teaches Itself**（论文：One Model to Loop Them All）

- **发布机构**：NVIDIA（Nemotron Labs）
- **模型名称/系列**：NVIDIA-Nemotron-Labs-Dory2.0-4B（BF16 / NVFP4 / GGUF）
- **发布日期**：**2026-12-22**（官方博客 + HF，模型卡 Release Date 标注 December 22, 2026）；论文 arXiv **2026-10-08**（`2610.12582`，窗口前）
- **核心参数**：**4B 参数**；loopted hybrid **Gated DeltaProduct (GDP) + attention**；14 层输入块 + **24 层共享循环块**（k=1→4 次）+ 14 层输出块；**上下文最高 256K tokens**；仅英文；OpenMDW 1.1
- **主要创新点**：
  - **Elastic Latent Recurrence（弹性潜在复现）**：同一 checkpoint 按请求调循环次数 k（1–4），循环复用权重——只加算力不加参数；k=1 时与标准 4B 模型等价成本
  - **推理时算力换精度**：AIME25 **74.8 → 94.6**、SWE-bench Verified **47.1 → 65.5**（k=1→4，模型卡自报）；循环在潜在空间“思考”，减少生成 token
  - **last-loop KV caching**：循环注意力只保留一份缓存，KV 显存与 k 无关；**self-speculative decoding**（1 循环起草、更高循环验证，无需独立 draft 模型）
- **链接**：[NVIDIA Research Labs 博客](https://research.nvidia.com/labs/nemotron/dory2.0/)；[arXiv:2610.12582](https://arxiv.org/abs/2610.12582)；[HF BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)。**有 arXiv 一手论文（窗口前提交，模型本窗口发布）。**

### H. 中文标题 / English Title
**Sage-NCP-Preview-9B：Next Concept Prediction 的潜在空间语言模型家族** / **Sage-NCP-Preview-9B**（论文：NCP-ArchPreview Technical Report）

- **发布机构**：Shanghai AI Laboratory / InternLM（Sage / 书生）
- **模型名称/系列**：Sage-NCP-Preview-9B 家族——Base（12-22）、Midtrain（12-22）、Instruct（12-23）、Agent（12-23）、Blender、Base-Long / Base-Agentic，及 10 个预训练检查点（step 60k→596,047）
- **发布日期**：**2026-12-22 → 12-24**（HF 创建/修改）；论文 arXiv **2026-09-09**（`2609.10715`，窗口前）
- **核心参数**：
  - **8.90B dense** 参数（非 MoE）；hidden 4,096 / FFN 12,288；Apache 2.0
  - **预训练 20 万亿 tokens**，**596,047 steps**（batch 4,096 × 8,192）；英文/中文/代码/科学文献/专利；注意力与 FFN 投影用 **Muon**、embedding 与输出头用 Adam
  - Base 上下文 **8,192**；Instruct / Agent / Blender **262,144**（YaRN 32× 扩展）
  - 性能（Base 模型卡自报，0–100 自测口径）：Code mean **49.97**（vs Qwen3.5-9B 45.36）、Math mean **71.34**（vs 67.46）
- **主要创新点**：
  - **Next Concept Prediction（NCP）**：除 next-token prediction 外，预测下一组 4 个 token 的“概念”表示——token encoder（8 层）池化 4 token 为概念，concept predictor（16 层）预测下一概念，token decoder（8 层）用概念预测逐个生成 4 token；概念预测器每层只处理 1/4 位置（4,096 prompt → 1,024 位置，少 75%）
  - **Gated DeltaNet + MLA 混合**：每 4 层含 3 层 Gated DeltaNet + 1 层 Multi-head Latent Attention；概念预测器用 32 个 codebook（各 128 向量）加权合成 4,096 维概念向量
  - **后训练无 RL**：Instruct 为 4 个 SFT checkpoint 的 FP32 加权合并；Base 由 step 68k/76k/92k 权重平均
- **链接**：[HF Base](https://huggingface.co/internlm/Sage-NCP-Preview-9B-Base)；[HF Instruct](https://huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct)；[HF Agent](https://huggingface.co/internlm/Sage-NCP-Preview-9B-Agent)；[arXiv:2609.10715](https://arxiv.org/abs/2609.10715)。**有 arXiv 一手技术报告（窗口前提交，模型本窗口发布）。**

### I. 中文标题 / English Title
**Gemini Titanium：面向前沿网络防御的网络安全模型** / **Advancing frontier cyber defense with Gemini Titanium**

- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini Titanium（Gemini 4 家族的网络安全专用模型）
- **发布日期**：**2026-12-16**（DeepMind 博客，16:00 UTC；上一期核验时点 10:45 CST 尚未上线）
- **核心参数**：参数量 / 架构 / 训练数据 / 上下文**未公开**；定价 **$6 / $30** 每百万 input/output tokens；仅经 **Fairwind Beacon** 层向经严格审核的合作伙伴开放（Gemini for business API 逐步放量；CodeMender 数周内可用）
- **主要创新点**：网络防御端到端能力（发现→验证→修复）；ExploitBench Plus ACE **63.5%**（OpenAI GPT-6.2 Cyber 公告对比口径，厂商/第三方榜单）
- **链接**：[DeepMind 博客](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)。**非 arXiv；未发现独立 Model Card。**

### J. 中文标题 / English Title
**Gemini Live 1 与 Gemini Live Duplex 1：双向全双工实时对话** / **Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1**

- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini Live Duplex 1（全双工模型）；Gemini Live 1（全球规模生产引擎）
- **发布日期**：**2026-12-16**（DeepMind 博客）
- **核心参数**：参数量 / 训练数据**未公开**；Duplex 1 可在 Google AI Studio + Live Interactions API 使用，Live 1 已在 Gemini app 移动端上线；**implicit context caching** 支持，缓存输入 token **95% 折扣**（长多轮语音 agent 会话降本）
- **主要创新点**：Duplex 1 可同时看、听、说——自然打断/被打断、主动插话纠错、共享屏幕实时反馈；Live 1 强化对抗条件下语音与对话质量；博客称两模型均有 Model Card（未逐一打开核验正文）
- **链接**：[DeepMind 博客](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)。**非 arXiv。**

### K. 中文标题 / English Title（基线补录，日期冲突）
**Gemini Helium：面向高频工作负载的快速 AI** / **Introducing Gemini Helium**

- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini Helium（Gemini 4 家族成员，Hydrogen 之后；定位速度/效率/高频工作负载）
- **发布日期**：⚠️ **冲突**：DeepMind RSS 发布日期为 **2026-12-08**，页面正文头标注 **Dec 18, 2026**——两源不一致，不裁决，取 RSS 为主、页面头为辅标注；上一期（12-16）未收录，属基线补录
- **核心参数**：参数量 / 训练数据**未公开**；**1M-token context**；定价 **$1.50 / $7.50** 每百万 input/output tokens
- **主要创新点**：输出 token 比 Gemini Hydrogen **多 40% 以上更少**；live coding 成本最高降 **30%**；面向复杂编码、多步工作流与日常任务的“纪律性”输出
- **链接**：[DeepMind 博客](https://deepmind.google/blog/introducing-gemini-helium/)；博客称有 Gemini Helium Model Card 与 Safety and Security Report（未逐一打开核验正文）。**非 arXiv。**

### 本窗口边缘动态（明确非目标旗舰模型报告）
- **DeepSeek（2026-12-25）**：Search API 支持图片搜索（以文搜图/以图搜图）——API 功能更新，非模型报告；模型最新仍 V4.1-Flash-1214（12-14）。
- **OpenAI（2026-12-23）**：*Animating worlds*（Research）、*A Sonnet for Another Machine*（Safety and Alignment）、*ChatGPT for Financial Services*（Product）——非模型系统卡。
- **Google DeepMind（2026-12-22 / 12-27）**：*Bringing real-time security oversight to AI agents*（12-22）、*Dedicated cryptanalysis safeguards for Gemini*（12-27）——安全治理文，非新模型。
- **NVIDIA（2026-12-17→18）**：Developer Blog 仅 Dynamo 容器化、Nemotron 3.5 Decision 微调教程、Auto-Ontology、CCCL 精度等 infra/教程文，非模型报告；HF 另有 Halos-Safety-Reasoner 12-24 修改（Qwen3.5-9B 派生的自动驾驶仿真安全评审模型，12-07 首发，非 LLM 旗舰）。
- **Amazon（2026-12-18）**：Chronos-3 synth 家族（tiny→large）与 Chronos-3 基座修改——时间序列基础模型，**非 Nova / 非 LLM**，仅附注。
- **Apple（2026-12-17→22）**：ML Research 新增 *Scaling Laws for Speech-Only Language Models*（12-18）、*Efficient Mixture-of-Experts with Speculative Decoding via Expert Coactivation*（12-17）、*It Takes Two to Match: Co-Evolving Generative Retriever with RL*（12-22）等研究论文；**无 AFM 技术报告/系统卡**；HF FLiTo 仅 12-21 修改（基线）。
- **Meta（2026-12-17→28）**：AI Blog 最新仍 7-27 机器人应用文，无新模型条目。

## 重点关注方向速览（2026-12-28 核验口径）

| 方向 | 代表进展（本窗口新增 + 基线沿用） |
|---|---|
| **新架构（MoE / Mamba / Hybrid / NCP / Loop）** | **窗口新增**：Mistral 5 Flash/Nano（MoE，422.1B/24.1B 与 95.2B/6.7B，NVIDIA 联合预训练）；Cascade-3-30B-A3B（Nemotron-H：Mamba + MoE，52 层/128 专家 top-6）；Dory2.0-4B（loopted GDP + attention，弹性循环）；Sage-NCP-9B（dense NCP 概念预测，Gated DeltaNet + MLA 混合）。基线：DeepSeek-V4.1-Flash-1214（CED 非对称 MoE + CSA2 + FP4 KV）；Qwen4-Max（Gated DeltaNet + Sparse Attention）；GLM-5.4（Loop Transformer 28 层×2）；Kimi K3（KDA + MLA + DSA）；Nemotron 3.5 Super（hybrid MoE+Mamba）；StepFun Step 5（92 层 narrow-deep + Sparse GQA）；Amazon Ergo（1.1T/55B MoE）；Sage-Decision-1.5（bidirectional + Gated DeltaNet）。 |
| **训练方法（Pre/Post/Alignment/RL）** | **窗口新增**：Mistral 5（Mistral×Nemotron 联合预训练 + Mistral 后训练）；Cascade-3（Cascade RL + MOPD，近 100 万环境）；Dory2.0（Elastic Latent Recurrence）；Sage-NCP（20T tokens、Muon + Adam、SFT 合并无 RL）；Kimi K3.2 Flash（RL 检查点能力演化）；Anthropic 对齐双报告（三阶段干预 + 评估）；GPT-6.2 Cyber / Titanium / Opus 5.6（高风险护栏与重定向）。基线：GPT-6.3 Astra RL reasoning；DeepSeek-V4.1-Flash-1214 英伟达+昇腾联合训练；Qwen-Audio CPT→SFT→GRPO；Nemotron 3.5 Super 纯 RL（CISPO）；GLM-5.4 continued training；Kimi K3.1 joint RL；Step 5 agent-native 数据合成 + long-rollout RL。 |
| **Scaling Law / 缩放分析** | **窗口新增**：Sage-NCP 20T-token 预训练 scaling（10 个检查点约每 2T 采样一次，权重平均）；Apple *Scaling Laws for Speech-Only Language Models*（12-18，研究论文，非旗舰）。基线：ByteDance EdgeBench log-sigmoid、Zhipu GLM-5.4 Loop scaling、Mistral Crashtral crash-sim scaling laws、GLM-5 744B/40B + 28.5T、Kimi K3 sparsity 16/896、Sage-Med 医学 multimodal scaling 实证。 |
| **多模态模型** | **窗口新增**：Mistral 5（text + image 输入，1M）；Kimi K3.2 Flash（原生 image + video，1M）；Gemini Live Duplex 1（全双工音视频对话）；Gemini Titanium（网络安全多模态未公开细节）；Claude Opus 5.6（视觉/空间跃升：3D 模型、自创图像与视频）。基线：GPT-6.3 Astra 原生音频 tokens + 视频运动感知；Gemini 4（1M，natively multimodal）；Qwen4-Max native vision；Kimi K3.1 native vision；Meta Muse Image/Video；InternLumina-U2；Seed 系列。 |
| **长上下文模型** | **窗口新增**：Mistral 5 Flash/Nano **1M**；Kimi K3.2 Flash **1M**；Cascade-3 **1M**（config）；Sage-NCP Instruct/Agent **262,144**（YaRN 32×）；Dory2.0 **256K**；Gemini Helium **1M**。基线 1M 常态：Gemini 4、DeepSeek-V4.1、GLM-5.4、Step 5、Nemotron 3.5 Super、Nova 2 Lite、Ergo；效率：DeepSeek CSA2 + FP4 KV、GLM-5.4 KV 共享、Mistral DSA + YOCO、Sage-NCP 概念层 1/4 位置。 |
| **推理模型 / Reasoning** | **窗口新增**：Dory2.0（循环换精度，AIME25 74.8→94.6）；Mistral 5 Low/High/Max reasoning effort；Claude Opus/Sonnet 5.6（更深检查、effort 控制）；Kimi K3.2 Flash（Max 推理时 scaling，官方提醒过度思考）；GPT-6.2 Cyber（自主利用→修复）；Gemini Titanium（网络防御）。基线：GPT-6.3 Astra（RL reasoning + Persistent mode）；Anthropic Fable/Mythos 5.2；DeepSeek-V4.1-Flash-1214；Nemotron 3.5 Super 纯 RL；Kimi K3.1 Pro；Mistral Large 4（3 模式）；GLM-5.4（Loop thinking）；Phi-4-reasoning-vision；StepFun Step 5；xAI Grok 4.7。 |

## 逐家详情（按给定机构顺序；基线沿用 2026-12-16 期，今日复核）

### 1. DeepSeek

- **中文/英文标题**：DeepSeek-V4.1-Flash-1214 更新 / DeepSeek-V4.1-Flash-1214 is an upgraded release building on DeepSeek-V4.1-Flash-1017；DeepSeek-V4：大规模 hybrid MoE + Muon / DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence
- **发布机构**：DeepSeek（杭州深度求索）
- **模型名称/系列**：DeepSeek-V4.1-Flash-1214；DeepSeek-V4.1-Flash（1017）；DeepSeek-V4（V4-Pro 1.6T/49B、V4-Flash 284B/13B）
- **发布日期**：**本窗口无新模型报告**（API 更新日志今日复核：最新模型条仍 2026-12-14 1214；12-25 仅 Search API 图片搜索功能；HF `deepseek-ai` 最新仍 12-14 1214）。1214：英伟达 GPU + 昇腾 950DT 联合训练、并行工具调用 + CUA、1M ctx、max_tokens ≥256K、MIT；系列基线：552B backbone、multimodal MoE、45T multimodal tokens、CED 非对称 MoE、CSA2 + FP4 KV → 890 B/token。
- **链接**：[更新日志](https://api-docs.deepseek.com/zh-cn/updates/)；[1214 HF 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)；[V4.1 官方 PDF（非 arXiv）](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)；[DeepSeek-V4 arXiv:2606.19348](https://arxiv.org/abs/2606.19348)。

### 2. OpenAI【窗口新增 GPT-6.2 Cyber】

- **中文/英文标题**：GPT-6.2 Cyber 与 Daybreak 中的网络安全关键模型 / Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak；GPT-6.3 Astra（基线）；GPT-Ada 系统卡增补（12-21）
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.2 Cyber；GPT-6.3 Astra（通用旗舰基线，12-11）；GPT-6.2 / GPT-6.1 Sol（Daybreak Blue 试用）
- **发布日期**：**GPT-6.2 Cyber 2026-12-21**；GPT-6.3 Astra 2026-12-11（基线）
- **核心参数**：参数量/架构/训练数据**未公开**；GPT-6.2 Cyber 仅 Daybreak Red 选中客户（含 Bedrock）；ExploitBench Plus ACE 82.7%（vs Gemini Titanium 63.5%、Mythos 5.2 36.5%），输出 token 比 Gemini 少 5 倍以上
- **主要创新点**：自主网络安全研究（利用→已测试修复、无需源码）、二进制/固件修补、补丁红队自测；Daybreak Red/Blue 分层治理；GPT-6.3 Astra 基线：原生音视频感知、Persistent mode、RL reasoning、Critical cyber / High bio / High self-improvement
- **链接**：[GPT-6.2 Cyber 公告](https://openai.com/index/introducing-gpt-6-2-cyber/)；[System Card](https://deploymentsafety.openai.com/gpt-6-2-cyber)；[GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### 3. Meta AI (LLaMA)

- **中文/英文标题**：Introducing Muse Ember / Muse Wonder / Muse Spark Open；Introducing Muse Spark 1.1；Introducing Muse Image and Muse Video；Llama 4
- **发布机构**：Meta AI（Meta Superintelligence Labs）
- **模型名称/系列**：Muse 家族（Muse Ember 2026-11-09、Muse Wonder 2026-10-12、Muse Spark Open 2026-10-15，816B/42B；Muse Spark 1.1 2026-07-09；Muse Image / Muse Video 2026-07-07）；Llama 4（Scout ~109B/17B、Maverick ~400B/17B）
- **发布日期**：见上；**本窗口无新报告**（`ai.meta.com/blog` 今日复核最新仍 2026-07-27；HF `meta-llama` 最新 2025-11）
- **核心参数**：Muse Ember 1M ctx + 512K output；Muse Spark Open 816B/42B；Llama 4 MoE；训练数据/参数细节未公开
- **主要创新点**：scaling ladder、test-time compute、Active Memory/Focus、Meta Superintelligence Scaling Framework；Llama 4 MoE + natively multimodal
- **链接**：[Meta AI Blog](https://ai.meta.com/blog/)；[Muse Spark 1.1](https://ai.meta.com/blog/introducing-muse-spark-meta-model-api/)；[LLaMA](https://ai.meta.com/llama/)。**非 arXiv。**

### 4. Google DeepMind (Gemini)【窗口新增 Titanium + Live Duplex 1 + Helium 补录】

- **中文/英文标题**：Gemini Titanium：面向前沿网络防御 / Advancing frontier cyber defense with Gemini Titanium；Gemini Live 1 与 Gemini Live Duplex 1 / Pushing the frontier of natural conversations；Gemini Helium / Introducing Gemini Helium；基线：Gemini Decision 2、Gemini 4 Neon
- **发布机构**：Google DeepMind / Google
- **模型名称/系列**：Gemini Titanium（网络安全）；Gemini Live Duplex 1 / Live 1（实时音视频对话）；Gemini Helium（高频工作负载）；Gemini Decision 2（12-15）；Gemini 4（Argon → Carbon → Hydrogen → Neon）
- **发布日期**：**Titanium 2026-12-16（UTC）**；**Live Duplex 1 / Live 1 2026-12-16（UTC）**；**Helium RSS 2026-12-08 / 页面头 Dec 18, 2026（冲突，见 §K）**；Gemini Decision 2 2026-12-15（基线）；Gemini 4 Neon 2026-11-18（基线）。本窗口另有 12-22 安全监督文、12-27 密码学护栏文（非模型）
- **核心参数**：Titanium $6/$30、Fairwind Beacon；Live Duplex 1 缓存输入 95% 折扣；Helium **1M ctx**、$1.50/$7.50、输出 token 比 Hydrogen 少 40%+；Gemini Decision 2 256K、AA Decision Index 79；Gemini 4 Neon：large-scale sparse MoE、natively multimodal、1M、$3/$15。参数量/架构/训练数据均**未公开**
- **主要创新点**：Titanium 网络防御端到端（ExploitBench Plus ACE 63.5%）；Live Duplex 1 全双工看/听/说 + 双向打断；Helium 速度/成本优化；Gemini Decision 2 单步概率决策；Gemini 4 Neon sparse MoE + 1M + RL 多步推理
- **链接**：[Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)；[Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)；[Helium](https://deepmind.google/blog/introducing-gemini-helium/)；[Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)；[Gemini 4 Neon Model Card](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf)。**新增三项均非 arXiv。**

### 5. Anthropic (Claude)【窗口新增 Opus/Sonnet 5.6 + 对齐双报告】

- **中文/英文标题**：Claude Opus 5.6 与 Claude Sonnet 5.6 / Introducing Claude Opus 5.6 and Claude Sonnet 5.6；分享我们当前对 Claude 的对齐方法 / Sharing our current approach to aligning Claude；基线：Claude Fable 5.2 / Mythos 5.2
- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Opus 5.6 / Claude Sonnet 5.6；Claude Fable 5.2 / Mythos 5.2（基线，11-09）；既有 Haiku 5.5（10-07）、Opus 5.5（09-22）
- **发布日期**：**Opus/Sonnet 5.6 2026-12-21**（含 System Card）；**对齐双报告 2026-12-21**；另 12-17 Claude Conjectures 科学发现目录（非模型）
- **核心参数**：5.6 参数量/架构/训练数据/上下文公告正文未给出；与 5.5 同价；Sonnet 5.6 为 Free 计划默认模型
- **主要创新点**：5.6 视觉/空间跃升（模拟、可视化、3D 模型、自创图像视频）+ 更尽责的自我检查；高风险护栏（生物/网络安全/预训练研究/密码学）重定向至早期模型；对齐报告：三阶段（pretraining/SFT/RL）干预 + 评估方法与盲点
- **链接**：[5.6 公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)；[5.6 System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)；[对齐公告](https://www.anthropic.com/research/aligning-claude)；[训练干预报告](https://alignment.anthropic.com/training/interventions/)；[评估报告](https://alignment.anthropic.com/training/evaluations/)；[News](https://www.anthropic.com/news)。**非 arXiv。**

### 6. Mistral AI【窗口新增 Mistral 5 Flash/Nano】

- **中文/英文标题**：Mistral 5：Nano 与 Flash / Mistral 5. Nano and Flash；基线：Mistral Large 4、Crashtral、Clipstral、Voxtral Transcribe 3
- **发布机构**：Mistral AI（与 NVIDIA / Nemotron Coalition 联合预训练）
- **模型名称/系列**：Mistral 5 Flash Preview（422.1B/24.1B）；Mistral 5 Nano Preview（95.2B/6.7B）；Mistral Large 4（1T/52B）；Crashtral（29M/358M/1.5B）；Clipstral（1.2B）
- **发布日期**：**Mistral 5 2026-12-17**（HF 12-16）；Large 4 preview 2026-10-06；Crashtral 2026-12-02/03（`2612.04257`）
- **核心参数**：Flash 422.1B/24.1B、Nano 95.2B/6.7B；**1M ctx**；text + image 输入；reasoning Low/High/Max；Flash $0.21/$0.025/$0.60、Nano $0.105/$0.0125/$0.30；AA Intelligence Index Flash 40.4 / Nano 35.6；训练数据未公开
- **主要创新点**：Mistral×Nemotron 联合预训练（DSX AI Factory）+ Mistral 后训练；单 GPU 可跑的 Nano；防御侧 cyber 拒绝率开源前列；Large 4 基线：DSA + YOCO + LeRoPE + SSMax、RL at scale
- **链接**：[Mistral 5](https://mistral.ai/news/mistral-5/)；[HF Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)；[HF Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)；[Mistral Large 4](https://mistral.ai/news/mistral-large-4)；[alphaXiv `2611.mistral-large-4`](https://www.alphaxiv.org/abs/2611.mistral-large-4)；[Crashtral arXiv:2612.04257](https://arxiv.org/abs/2612.04257)。**Mistral 5 非 arXiv；Large 4/Clipstral 在 alphaXiv 非 arXiv.org。**

### 7. Qwen (Alibaba)

- **中文/英文标题**：Qwen-Audio-3.1-Captioner 技术报告（基线）；Qwen-SVG（基线）；Alibaba Unveils Qwen4-Max（基线）
- **发布机构**：Alibaba / Alibaba Cloud
- **模型名称/系列**：Qwen-Audio-3.1-Captioner；Qwen-SVG；Qwen4-Max；Qwen4-35B-A3B（2026-12-03）
- **发布日期**：Captioner 2026-12-09（`2612.14740`）；Qwen-SVG 2026-12-09（`2612.15631`）；Qwen4-Max 2026-11-16。**本窗口无新报告**（`qwen.ai/research` 为 JS 壳仅返回 “Qwen”；HF `Qwen` 最新仍 12-08 Qwen4-35B-A3B；arXiv `all:"Qwen"` Dec 17→28 命中均为第三方论文提及）
- **核心参数**：Qwen4-Max **2.4T total / 71B active**、native vision、**1M context**、Gated DeltaNet + Qwen Sparse Attention + Gated Residual + N-gram embedding（训练数据未公开）；Captioner/SVG 参数量/训练数据未公开
- **主要创新点**：Captioner 五键 JSON 稠密 caption + CPT→SFT→GRPO；Qwen-SVG 纯代码统一三模态生成；Qwen4-Max sparse MoE + long-horizon agentic
- **链接**：[Captioner arXiv:2612.14740](https://arxiv.org/abs/2612.14740)；[Qwen-SVG arXiv:2612.15631](https://arxiv.org/abs/2612.15631)；[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)。**Qwen4-Max 未发现独立 arXiv 技术报告。**

### 8. Yi (01.AI)

- **中文/英文标题**：Yi: Open Foundation Models by 01.AI；Yi-Lightning Technical Report
- **发布机构**：01.AI（零一万物）
- **模型名称/系列**：Yi（6B/34B）+ Yi-Lightning（100B MoE）
- **发布日期**：Yi arXiv 2024-03-07（`2403.04652`）；Yi-Lightning 2024-10-16（`2412.01253`）。**本窗口无新报告**（HF `01-ai` 最新修改 2024-11）
- **核心参数**：Yi 6B/34B；3.1T pretraining tokens；200K 长上下文变体；Yi-Lightning 100B MoE
- **主要创新点**：数据质量工程、长上下文、多模态扩展、MoE
- **链接**：[Yi arXiv:2403.04652](https://arxiv.org/abs/2403.04652)；[Yi-Lightning arXiv:2412.01253](https://arxiv.org/abs/2412.01253)。

### 9. Baichuan（百川智能）

- **中文/英文标题**：Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making；Baichuan-M2: Beyond the Model: Scaling Medical Capability with a Large Verifier System
- **发布机构**：Baichuan Intelligent Technology
- **模型名称/系列**：Baichuan-M3-235B；Baichuan-M2-32B；Baichuan-Omni-1.5
- **发布日期**：M3 2026-02-06（`2602.06570`）；M2 2025-09（`2509.02208`）。**本窗口无新报告**（HF `baichuan-inc` 最新 2026-02；arXiv `all:"Baichuan"` Dec 17→28 仅 1 篇同名作者数学论文 `2612.40253`）
- **核心参数**：M3 235B；M2 32B（Qwen2.5-32B 基座）；Apache 2.0；训练数据未公开
- **主要创新点**：Fact-Aware RL、Large Verifier System、multi-stage RL、临床推理、adaptive hallucination suppression
- **链接**：[Baichuan-M3 arXiv:2602.06570](https://arxiv.org/abs/2602.06570)；[M2 arXiv:2509.02208](https://arxiv.org/abs/2509.02208)。

### 10. Microsoft (Phi)

- **中文/英文标题**：Aion 1.0 Instruct（基线补录，非 Phi）；Phi-4-Reasoning-Vision-15B；FrogNano-4B；Phi-4 Technical Report
- **发布机构**：Microsoft
- **模型名称/系列**：Aion-1.0-Instruct-2.3B；Phi-4-Reasoning-Vision-15B；FrogNano-4B-2609；Fara-7B；Phi-4
- **发布日期**：Aion HF created 2026-11-18 / lastModified 2026-12-14（基线）；Phi-4-RV 2026-03-04（`2603.03975`）；FrogNano 2026-09-22。**本窗口无新报告**（HF `microsoft` 最新仍 12-14 Aion、12-11 MoGe-3；arXiv 机构词/短语扫查无 Phi 首方新报告）
- **核心参数**：Aion ~2.29B、hybrid 21 SWA + 7 full attention、32,768 ctx、MIT；Phi-4-RV 15B、16,384-token context
- **主要创新点**：Aion Windows on-device SLM；Phi-4-RV multimodal reasoning（think/nothink）+ GUI grounding；FrogNano RL（TaskPilot + executable rewards）
- **链接**：[Aion HF](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B)；[Phi-4-RV arXiv:2603.03975](https://arxiv.org/abs/2603.03975)；[FrogNano TR](https://aka.ms/frognano-tech-report)；[Phi-4 arXiv:2412.08905](https://arxiv.org/abs/2412.08905)。

### 11. Apple【无 AFM 新报告；研究论文边角】

- **中文/英文标题**：Scaling Laws for Speech-Only Language Models（12-18，研究论文）；Efficient Mixture-of-Experts with Speculative Decoding via Expert Coactivation（12-17，研究论文）；基线：Apple Intelligence Foundation Language Models Tech Report 2025；How to Train a Frontier LLM-based ASR Model
- **发布机构**：Apple
- **模型名称/系列**：AFM（~3B on-device + server PT-MoE）；LLM-based ASR 系统（~1B 级）；FLiTo（image-to-3D 研究模型）
- **发布日期**：AFM Tech Report 2025 July（`2507.13575`）；ASR 论文 2026-12-10（`2612.15931`）；FLiTo HF 2026-12-14。**本窗口无新 AFM 技术报告/系统卡**（ML Research Publications 今日复核：12-17→22 新增 3 篇研究论文，无 AFM 条目；HF `apple` 最新 FLiTo 12-21 修改）
- **核心参数**：ASR ~1B 级；AFM on-device ~3B、server PT-MoE、KV-cache sharing + 2-bit QAT（训练数据未公开）
- **主要创新点**：AFM PT-MoE、KV-cache sharing、2-bit QAT、Private Cloud Compute、SFT + async RL；ASR CTC pretraining → SFT → GRPO
- **链接**：[AFM Tech Report 2025](https://machinelearning.apple.com/research/apple-foundation-models-tech-report-2025)；[arXiv:2507.13575](https://arxiv.org/abs/2507.13575)；[ASR arXiv:2612.15931](https://arxiv.org/abs/2612.15931)；[Apple ML Research](https://machinelearning.apple.com/research)。

### 12. NVIDIA【窗口新增 Cascade-3 + Dory2.0】

- **中文/英文标题**：Nemotron-Labs Cascade-3；Dory2.0 4B: A Looped Language Model That Teaches Itself；基线：Nemotron 3.5 Decision 8B（12-15）、Nemotron 3.5 Super（`2611.22161`）、Nemotron 3.5 Embed and Rerank（`2612.02850`）
- **发布机构**：NVIDIA
- **模型名称/系列**：Nemotron-Labs-Cascade-3-30B-A3B；NVIDIA-Nemotron-Labs-Dory2.0-4B；Nemotron 3.5 Decision 8B；Nemotron 3.5 Super（120B/12B）
- **发布日期**：**Cascade-3 2026-12-18**；**Dory2.0 2026-12-22**（论文 `2610.12582` 为 2026-10-08）；Nemotron 3.5 Decision 2026-12-15（基线）。Developer Blog WP-JSON 复核 12-17→18 无新模型博客（Dory/Cascade 走 Research Labs 博客）
- **核心参数**：Cascade-3 **30B/3B**、Nemotron-H hybrid（Mamba+MoE，52 层/128 专家 top-6）、**1M ctx**、OpenMDW 1.1；Dory2.0 **4B**、loopted GDP+attention、**256K ctx**、OpenMDW 1.1；Super 120B/12B、hybrid MoE+Mamba、1M、纯 RL（CISPO）
- **主要创新点**：Cascade-3 近 100 万环境 + Cascade RL + MOPD；Dory2.0 Elastic Latent Recurrence（k=1–4，AIME25 74.8→94.6）+ last-loop KV + self-speculative decoding；Super 纯 RL；Decision 8B 单 forward pass 概率决策
- **链接**：[Cascade-3 博客](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)；[HF Cascade-3](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)；[Dory2.0 博客](https://research.nvidia.com/labs/nemotron/dory2.0/)；[Dory2.0 arXiv:2610.12582](https://arxiv.org/abs/2610.12582)；[HF Dory2.0](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)；[Nemotron 3.5 Super arXiv:2611.22161](https://arxiv.org/abs/2611.22161)。**Cascade-3 技术报告尚未发布；Dory2.0 有 arXiv 论文（窗口前）。**

### 13. xAI (Grok)

- **中文/英文标题**：Introducing Grok 4.7
- **发布机构**：xAI（SpaceX Super Intelligence LLC）
- **模型名称/系列**：Grok 4.7
- **发布日期**：**2026-09-21**。**本窗口无新报告**（`x.ai/news` 本期可达，最新 Product 条仍 2026-09-21 Grok 4.7；HF `xai-org` 最新 2025-11）
- **核心参数**：参数量**未公开**；2× faster at half price（$2/M in、$6/M out）；CursorBench 4.0 46.3%；DeepSWE v1.1 71.0%
- **主要创新点**：更长 RL、multi-hour terminal tasks、长上下文管理、self-verification
- **链接**：[x.ai/news](https://x.ai/news)；[Grok 4.7](https://x.ai/news/grok-4-7)。**非 arXiv。**

### 14. Amazon (Amazon Nova)

- **中文/英文标题**：Amazon Nova 2；Nova Act；Nova Forge；Amazon Ergo: Fast, Cost-Effective Frontier Open Weight Model（基线）；Chronos-3（时间序列，非 Nova）
- **发布机构**：Amazon Web Services (AWS)
- **模型名称/系列**：Nova 2 Lite / Nova 2 Sonic / Nova 2.5 Sonic；Nova Act；Nova Forge；Amazon Ergo；Chronos-3 家族
- **发布日期**：Nova 2 2025-12-02；Ergo 2026-12-02 前后（re:Invent）。**本窗口无新 Nova/LLM 模型**（AWS Nova 页今日复核无新模型条；HF `amazon` 12-18 仅 Chronos-3 synth tiny→large 时序基础模型 + Chronos-3 基座修改）
- **核心参数**：Nova 参数量**未披露**；Nova 2 Lite 1M ctx + extended thinking；Nova 2 Sonic speech-to-speech。Ergo：**1.1T total / 55B active MoE**、1M ctx、128K max output，$1/$0.03/$3，训练数据未公开
- **主要创新点**：Nova speech-to-speech、1M、extended thinking、computer-use agents（Nova Act）、Nova Forge；Ergo MoE + 1M + 开放权重
- **链接**：[Amazon Nova](https://aws.amazon.com/nova/)；[Amazon Ergo](https://aws.amazon.com/products/ergo/)。**均非 arXiv；无独立 Tech Report，细节见官方 Service Card。**

### 15. Zhipu AI (GLM / ChatGLM)

- **中文/英文标题**：GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜 / GLM-5.4: Toward Generalized Coding with Our First Loop Transformer
- **发布机构**：Zhipu AI（Z.AI / 智谱）
- **模型名称/系列**：GLM-5.4（Loop Transformer，~750B 基座）；GLM-5.3；GLM-5
- **发布日期**：**GLM-5.4 2026-11-22**。**本窗口无新报告**（`www.zhipuai.cn/zh/research/164` 今日复核仍 2026/11/22；HF `zai-org` 最新仍 GLM-5.4，12-01 创建 / 12-23 仅权重重传；arXiv `all:"Zhipu"` Dec 17→28 = 0）
- **核心参数**：~750B 基座；loop 28 层×2；1M ctx + 128K output；continued training（非 from-scratch）
- **主要创新点**：Loop Transformer、gated progressive updates、KV 全局共享 + 滑窗、稀疏索引复用、Scaling Correctness（1B/4B/30B→750B 逐级验证）
- **链接**：[GLM-5.4 官方](https://www.zhipuai.cn/zh/research/164)；[GLM-5 arXiv:2602.15763](https://arxiv.org/abs/2602.15763)。**GLM-5.4 非 arXiv。**

### 16. InternLM (Shanghai AI Lab)【窗口新增 Sage-NCP 家族】

- **中文/英文标题**：Sage-NCP-Preview-9B（Next Concept Prediction）；NCP-ArchPreview Technical Report；基线：Sage-Decision-1.5（12-15）、Sage-Med-Preview（`2611.34575`）、Sage S2.1 Flash（`2611.21072`）、InternLumina-U2（`2610.20818`）
- **发布机构**：Shanghai AI Laboratory（书生 / InternLM）
- **模型名称/系列**：Sage-NCP-Preview-9B（Base / Instruct / Agent / Blender / Midtrain / Base-Long）；Sage-Decision-1.5（0.8B–27B）；Sage-Med-Preview（35B/3B active）；Sage S2.1 Flash（320B MoE）；InternLumina-U2（16.9B MoE）
- **发布日期**：**Sage-NCP Base/Midtrain 2026-12-22、Instruct/Agent 2026-12-23**（HF 修改 12-24）；论文 `2609.10715` 为 2026-09-09；Sage-Decision-1.5 2026-12-15（基线）
- **核心参数**：Sage-NCP **8.90B dense**、20T tokens / 596,047 steps、Base 8,192 / Instruct-Agent 262,144、Apache 2.0；Sage-Decision-1.5 27B 为 16 层 bidirectional + 48 层 causal Gated DeltaNet、32K
- **主要创新点**：NCP 四 token 概念预测 + Gated DeltaNet/MLA 混合 + Muon 优化 + SFT 合并无 RL；Sage-Decision-1.5 原生结构化决策 + 概率校准；Sage-Med 医学 multimodal scaling 实证 + difficulty-adaptive RL
- **链接**：[Sage-NCP Base](https://huggingface.co/internlm/Sage-NCP-Preview-9B-Base)；[Sage-NCP Instruct](https://huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct)；[arXiv:2609.10715](https://arxiv.org/abs/2609.10715)；[Sage-Decision-1.5-27B](https://huggingface.co/internlm/Sage-Decision-1.5-27B)；[Sage-Med arXiv:2611.34575](https://arxiv.org/abs/2611.34575)。**Sage-NCP 有 arXiv 论文（窗口前）；Sage-Decision-1.5 非 arXiv。**

### 17. Moonshot AI (Kimi)【窗口新增 K3.2 Flash】

- **中文/英文标题**：Kimi K3.2 Flash 技术博客 / Kimi K3.2 Flash Tech Blog；基线：Kimi K3.1 Pro；Kimi K3 技术报告
- **发布机构**：Moonshot AI
- **模型名称/系列**：Kimi K3.2 Flash；Kimi K3.1 Pro / K3.1 Pro Highspeed；Kimi K3
- **发布日期**：**K3.2 Flash 2026-12-22**；K3.1 Pro 2026-10-24；K3 2026-07-16
- **核心参数**：K3.2 Flash 参数量**未公开**、**1M ctx**、原生 image + video、$0.30/$1.20（缓存 $0.006）；K3.1 Pro ~3T-class、native vision、1M ctx
- **主要创新点**：K3.2 Flash 速度/成本定位 + 昇腾 950DT / 桎梏 M890 优化 + Pro 编排 / Flash 执行分工；K3 基座 KDA + MLA + DSA、Stable LatentMoE 16/896、joint RL；K3.1 Pro factual accuracy 提升与 cyber 数据移除（厂商自报）
- **链接**：[Kimi K3.2 Flash](https://www.kimi.com/blog/kimi-k3-2-flash)；[Kimi K3.1 Pro](https://www.kimi.com/blog/kimi-k3-1-pro)；[Kimi K3](https://www.kimi.com/blog/kimi-k3)。**非 arXiv；K3.2 Flash 权重/API 待开放。**

### 18. StepFun（阶跃星辰）

- **中文/英文标题**：Step 5 Preview；Inside Step 5 Preview: Architecture and Training for Agentic Work
- **发布机构**：StepFun
- **模型名称/系列**：Step 5（600B/27B）；StepAudio 3 家族
- **发布日期**：Step 5 Preview 2026-10-15（平台博客 / GitHub updated 2026-11-09）。**本窗口无新报告**（平台博客今日复核仍 Oct 15 Step 5 Preview；HF `stepfun-ai` 最新 2026-10-15；arXiv `all:"StepFun"` Dec 17→28 = 0）
- **核心参数**：600B total / 27B active sparse MoE；92 层 narrow-deep；1M ctx in+out；Sparse GQA（B=8、k=4096）；Gated Sliding Window + sparse full-attention（3:1）；MTP；训练数据未公开
- **主要创新点**：agent-native data synthesis、RL for long rollouts、Sparse GQA（降 indexer 成本 8×）、训练稳定性（FP32 hidden state / RMSNorm scale / gradient clamp）、bitwise train–inference alignment
- **链接**：[Inside Step 5 Preview](https://platform.stepfun.ai/blog/inside-step-5-preview)；[GitHub stepfun-ai/Step-5-Preview](https://github.com/stepfun-ai/Step-5-Preview)。**非 arXiv。**

### 19. ByteDance（豆包 / Doubao）

- **中文/英文标题**：Seed3D 3.0：更精细的细节，更自由的控制（基线）；Seed2.0 Model Card；EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments；Seed Audio 1.5（基线）
- **发布机构**：ByteDance Seed（字节跳动 Seed / 豆包）
- **模型名称/系列**：Seed3D 3.0；Seed2.0 / Seed2.1；SeedRealtime；Seedream 5.5；Seedance 2.5；Seed Audio 1.0 / 1.5；Seed3D 1.0/2.0
- **发布日期**：Seed3D 3.0 2026-12-14（基线）；Seed2.0 2026-06-30（`2607.00248`）；EdgeBench 2026-07-07（`2607.05155`）；Seed Audio 1.5 2026-11-30。**本窗口无新报告**（Seed 研究页今日复核顶部仍 Seed3D 3.0，12-14；HF `bytedance-seed` 组织 API 无返回）
- **核心参数**：Seed3D 3.0 参数量/训练数据未公开（最高 4K geometry、4K/8K PBR、1–6 参考视图、5 档 geometry thinking effort）；Seed2.0 参数未公开；Seed Audio 1.5 最长 6 分钟音频
- **主要创新点**：Seed3D 3.0 更细几何/纹理、部件级 refinement；Seed2.0/EdgeBench log-sigmoid scaling law R²=0.998、多模态生成、全双工 SeedRealtime
- **链接**：[Seed3D 3.0 官方博客](https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control)；[Seed 研究页](https://seed.bytedance.com/en/research)；[Seed2.0 arXiv:2607.00248](https://arxiv.org/abs/2607.00248)；[EdgeBench arXiv:2607.05155](https://arxiv.org/abs/2607.05155)。**Seed3D 3.0 为官方博客，非 arXiv。**

---

## 标记说明（限制与口径）

- **参数/训练数据缺失**：Mistral 5（训练数据量未公开）；Claude Opus/Sonnet 5.6（参数量/架构/训练数据/上下文公告正文未给出）；GPT-6.2 Cyber（参数量/架构/训练数据/上下文未公开）；Kimi K3.2 Flash（参数量未公开）；Cascade-3（训练数据总量未公开，完整技术报告待发布）；Titanium / Live Duplex 1 / Helium（参数量/架构/训练数据未公开）；OpenAI GPT-6.3 Astra、Gemini 4、Apple AFM、Qwen4-Max（训练数据）、Kimi K3.1、Mistral Large 4（训练数据总量）、Amazon Nova 2 / Ergo（训练数据量）、xAI Grok 4.7、Meta Muse/LLaMA 4、StepFun Step 5（训练数据）、ByteDance Seed2.0 / Seed3D 3.0、DeepSeek-V4.1-Flash-1214（参数量/训练数据量模型卡未给出）等**多为厂商自报或未公开**。**指标均为厂商/作者自报；未独立复现；部分口径不可横比。**
- **本窗口结论（目标 19 家）**：**新一手模型/系统卡/技术报告/官方技术博客 = 12 项**——Mistral 5 Flash + Nano（12-17）、Claude Opus 5.6 + Sonnet 5.6 + System Card（12-21）、Anthropic 对齐双技术报告（12-21）、GPT-6.2 Cyber + System Card（12-21）、Kimi K3.2 Flash（12-22）、Nemotron-Labs Cascade-3-30B-A3B（12-18）、Nemotron-Labs Dory2.0-4B（12-22，论文 `2610.12582`）、Sage-NCP-Preview-9B 家族（12-22→24，论文 `2609.10715`）、Gemini Titanium（12-16 UTC）、Gemini Live Duplex 1 / Live 1（12-16 UTC）、Gemini Helium（RSS 12-08 / 页面头 Dec 18，冲突补录）。**新 arXiv 首发技术报告 = 0 篇**（Dory2.0 与 Sage-NCP 论文均为窗口前提交，本窗口发布模型/博客；Cascade-3 技术报告官方称即将发布，尚未发布）。
- **日期冲突**：Gemini Helium 的 RSS 发布日期（2026-12-08）与页面正文头（Dec 18, 2026）不一致，本文不裁决、双标注；其余新增条目日期均有官方页面/博客/HF 时间戳互证（Titanium / Live 均为 12-16 UTC，晚于上一期 12-16 10:45 CST 核验点，故上一期未收录）。
- **arXiv 扫查限制**：Export API 在本轮多次 429/503（带退避重试后完成）。机构词扫查（18 个词）与短语扫查（`technical report` 47 篇 / `system card` 0 篇）均无 19 家首方新技术报告；arXiv 仅作可见性与首方报告筛查，OpenAI/Anthropic 系统卡以官方页为准。Dec 25→28 不可见系索引滞后，不作“无投稿”断言。
- **无 arXiv 技术报告的机构/模型**：OpenAI（系统卡 PDF）、Anthropic（系统卡 PDF + Alignment Blog）、Google Gemini 4 / Titanium / Live / Helium / Decision 2 / Lyria 4（Model Card / 官方博客）、Apple AFM（Tech Report 2025 有 arXiv）、Qwen4-Max（Captioner/SVG 为 arXiv）、Meta Muse（eval report/model card）、xAI Grok 4.7、Amazon Nova 2 / Ergo、Zhipu GLM-5.4、Kimi K3.1 / K3.2 Flash、StepFun Step 5、ByteDance Seed 生成模型、DeepSeek V4.1-Flash-1214、Mistral Large 4 / Clipstral（alphaXiv）、Mistral 5、NVIDIA Nemotron 3.5 Decision、InternLM Sage-Decision-1.5、Microsoft Aion 1.0。
- **有 arXiv 一手技术报告（基线沿用）**：DeepSeek-V4 `2606.19348`；NVIDIA Nemotron Super `2611.22161` + Embed/Rerank `2612.02850` + **Dory2.0 `2610.12582`**；InternLM Sage `2611.21072` + InternLumina-U2 `2610.20818` + Sage-Med `2611.34575` + **NCP `2609.10715`**；Yi `2403.04652` + Yi-Lightning `2412.01253`；Baichuan-M3 `2602.06570` + M2 `2509.02208`；Microsoft Phi-4 `2412.08905` + Phi-4-reasoning-vision `2603.03975` + Fara-7B `2511.19663`；Apple AFM `2507.13575` + ASR `2612.15931`；GLM-5 `2602.15763`；ByteDance Seed2.0 `2607.00248` + EdgeBench `2607.05155`；Mistral Crashtral `2612.04257`；Qwen-Audio `2612.14740` + Qwen-SVG `2612.15631`。
- **重点关注六维**已逐家覆盖：**新架构（MoE / Mamba / Hybrid / Sparse / Loop / NCP / GDP）**、**训练方法（pre-training / post-training / alignment / RL / Cascade RL / MOPD / Elastic Latent Recurrence）**、**Scaling Law / 缩放分析**、**多模态**、**长上下文**、**推理模型 / reasoning**。**不构成投资建议。**
