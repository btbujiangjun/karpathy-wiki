---
title: LLM 技术报告速览 — 2026-12-12
type: synthesis
created: 2026-12-12
updated: 2026-12-12
sources: [export.arxiv.org/api/query, arxiv.org/list/cs.AI/recent, arxiv.org/list/cs.CL/recent, arxiv.org/list/cs.LG/recent, arxiv.org/abs/2612.17228, arxiv.org/abs/2612.17162, arxiv.org/abs/2612.17050, arxiv.org/abs/2612.15931, openai.com/news, openai.com/index/introducing-gpt-6-3-astra, deploymentsafety.openai.com/gpt-6-3-astra, www.anthropic.com/news, deepmind.google/models/gemini, www.deepseek.com, aws.amazon.com/nova, aws.amazon.com/products/ergo, www.kimi.com/blog/kimi-k3-1-pro, seed.bytedance.com/en/research, github.com/InternLM, www.01.ai, platform.stepfun.ai/blog/inside-step-5-preview, developer.nvidia.com/blog, www.zhipuai.cn/zh/research/164, machinelearning.apple.com/research]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, moe, mamba, hybrid-architecture, sparse-attention, loop-transformer, reasoning, long-context, multimodal, native-audio, video-perception, persistent-mode, alignment, rl, open-weights, gpt-6-3, amazon-ergo, daily-digest]
---

# LLM 技术报告速览 — 2026-12-12

> 各公司最新一手 **Tech Report / Technical Report / System Card / Model Card** 索引。
> **核验时间：2026-12-12**。覆盖目标机构（按给定顺序，共 **19 家**）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun (阶跃星辰)、ByteDance (豆包/Doubao)。
> 上一期基线见 `[[synthesis/2026-12-11/tech-report-digest]]`；与今日同产出的 sibling 报告见 `[[synthesis/2026-12-12/arxiv-paper-check]]`、`[[synthesis/2026-12-12/investment-daily]]`。

## 方法与口径（honesty）

- **本环境 `websearch` 不可用**（两次查询均返回 “Web search cancelled”），改用**等价 HTTPS 抓取**（`webfetch` + `curl`）各公司官网、官方 Newsroom/Research/Blog 页、模型卡/技术报告页、GitHub 官方组织仓库与 **arXiv**（`export.arxiv.org/api/query` Atom API + `arxiv.org/list/{cs.AI,cs.CL,cs.LG}/recent` 全量标题解析 + `arxiv.org/abs` 页）核验；Mistral/xAI/Meta 三站 `webfetch`/`curl` 今日均超时，改以 Google News RSS 标题级补查（见逐家条），不臆造。
- **本窗口扫描（2026-12-12 实际执行，约 02:46–03:10Z）**：arXiv API `submittedDate` + `cat:cs.AI` 计数 — **Dec 9 = 242、Dec 10 = 219（今已全量可见，上一期仅 27 partial）、Dec 11 = 0、Dec 12 = 0**；`cs.CL` Dec 10 = 76、Dec 11/12 = 0。Dec 11 提交为 **0 可见系 visibility lag，非空窗**：与 sibling `[[synthesis/2026-12-12/arxiv-paper-check]]` 互证——`/list/new` 最新仍为 Fri Dec 11 公告块，Fri 块最大 ID `2612.17348`，其后 ID（`2612.17450`/`2612.18000`）`/abs` 探针均 404，Dec 11 白天提交尚未公告（周末，下一次公告预期 Mon Dec 14）。
- **技术报告关键词窗口（Dec 10 → 12）**：`all:"technical report"` = **4 条**，逐条筛查均非目标机构旗舰——AgentOpt v0.2（`2612.17228`，LLM agent 配置优化框架）、DONK（`2612.17162`，多人游戏世界模型，自标 Technical Report）、Solar Filament Segmentation（`2612.17050`，IEEE BigData Cup）、Apple ASR（`2612.15931`，上一期已收录基线）。机构名标题 sweep 触发 arXiv API **HTTP 429**（重试仍 429），改以 `/list/recent` 标题解析复核（见下），不作“无投稿”过度断言。`all:"system card"` = **0**；`all:"model card"` = **0**（Dec 9 → 12；OpenAI 本窗口新系统卡发布于官方 Deployment Safety Hub，非 arXiv）。
- **`/list/recent` 标题全量解析（今日实测）**：cs.AI 共 **1,600** 标题、cs.CL 共 **651**、cs.LG 共 **1,547**，按目标关键词（Qwen/DeepSeek/GLM/Kimi/Gemini/Claude/Mistral/Nemotron/Llama/Grok/InternLM/Baichuan/Doubao/Phi-/Moonshot/StepFun/Nova/technical report/system card/model card）解析命中仅 — cs.AI：Qwen-SVG（`2612.15631`，基线）、*Architecture-aware Kimi Delta Attention Inference on AMX CPUs*（`2612.12960`，KDA 推理实现，非 Moonshot 模型报告）、SindhiLLM/TinyLlama（`2612.11651`，第三方适配）、Gemini 品牌提及研究（`2612.08345`，第三方）、NOVA 同形词；cs.CL：EdgeEnergyBench/RednoteMT 技术报告（非目标）、Heretic 对 Qwen2.5 的 abliteration 案例（`2612.06691`，第三方）；cs.LG：AgentOpt v0.2（见上）、Causilo 1.5 Technical Report（`2612.08668`，非目标）、*grokking* 同形噪声（`2612.13412`）、llama.cpp 案例（`2612.13071`）。**Dec 10 全量批次（Fri 公告块）无其他目标机构旗舰技术报告。**
- **本窗口（2026-12-11 → 12-12）结论：目标机构新一手报告共 1 篇** — **OpenAI GPT-6.3 Astra System Card + 发布页（2026-12-11，官方 Deployment Safety Hub，非 arXiv）**；另**基线补录 1 篇**：Amazon Ergo（re:Invent 2026-12-02 前后发布，1.1T/55B MoE 开放权重，此前 tech-report 系列仅追踪 Nova 线未收录，见 §本窗口新增 B）。其余 17 家无新一手模型技术报告/系统卡/模型卡（官网现场复核见逐家条）。
- **本日现场复核成功（2026-12-12）**：**OpenAI News**（最新条 Dec 11 *Introducing GPT-6.3 Astra* + *GPT-6.3 Astra System Card*，Latest Advancements 已更新为 GPT-6.3 Astra）、**Anthropic Newsroom**（页面日期 December 12, 2026；最新模型仍 Fable/Mythos 5.2，2026-11-09；窗口内仅 Dec 10 风险报告更新）、**Google DeepMind Gemini 页**（Announcements 最新仍 Gemini 4 Neon，November 2026）、**DeepSeek 官网**（首页仍 V4.1-Flash-1017 + API 网页搜索/抓取）、**Apple ML Research**（Publications 最新页为常规 2026 研究论文，无新 AFM 技术报告）、**Amazon Nova 页**（What's new 仍 Nova Act / Nova Forge / Nova 2 Lite / Nova 2 Sonic；Ergo 产品页单查见 §B）、**Kimi 官方博客**（复核：最新仍 K3.1 Pro）、**ByteDance Seed 研究页**（最新仍 Seed Audio 1.5）、**InternLM GitHub**（`xtuner`/`lmdeploy` 更新 Dec 11、`lagent`/`Sage-Evolve` Dec 10，均为工具链仓库）、**01.AI**（企业产品页，无新模型）、**StepFun 平台博客**（“Inside Step 5 Preview”，Oct 15, 2026，无新文）、**NVIDIA Technical Blog**（Recent 最新 Dec 11 *Serve More Shoppers… with NVIDIA Nemotron* 为零售部署教程文，Dec 10 MockOptix/Halos，均非 Tech Report）、**智谱中文页** `www.zhipuai.cn/zh/research/164`（仍 GLM-5.4，日期标记 2026/11/22，无新条目）。
- **抓取失败/未复核（如实标注，不臆造）**：`mistral.ai/news`、`x.ai/news`、`ai.meta.com/blog`（今日 `webfetch` 与 `curl`/`urllib` 均超时；Google News RSS 标题级补查：Mistral 最新仍 Crash Dynamics (Crashtral) 基线条目，xAI/Meta 无标题命中——弱证据，逐家条标注）、`z.ai/blog`（**404**，今日复核仍 404；中文 GLM-5.4 页已复核可达）、`qwen.ai/research`（今日 curl 200，JS/SEO 壳不可读，**未复核**）、`www.baichuan-ai.com`（今日 curl 200，JS 壳，**未复核**）、`research.meta.ai` 与 Microsoft Phi 官方页（未抓，沿用基线）。
- **区分报告类型**：本页混收 **Technical Report（arXiv/PDF）** 与 **System Card / Model Card / 官方技术博客 / 产品页**，逐条标注；“非 arXiv” 明确说明，不臆造 arXiv ID。
- **参数/训练数据缺失**：厂商未公开者标注“未公开”；指标均为厂商/作者自报；未做独立复现；部分口径不可横比。
- **语言/口径**：正文中文，专有名词/技术术语保留英文（MoE / Mamba / Hybrid / Sparse Attention / KV Cache / Scaling Law / RL / GRPO / CPT / SFT / Loop Transformer / KDA / native audio tokens / persistent mode 等）。每篇结构：**中文标题 + 英文标题 / 发布机构 / 模型名称/系列 / 发布日期 / 核心参数 / 主要创新点 / arXiv-论文链接**。
- **重点关注六维**：① 新架构（MoE / Mamba / Hybrid / Sparse / Loop）；② 训练方法（pre-training / post-training / alignment / RL）；③ Scaling Law / 缩放分析；④ 多模态；⑤ 长上下文；⑥ 推理模型 / reasoning model。**本任务不触发 BM25。不构成投资建议。**

## 本窗口（2026-12-11 → 2026-12-12）：OpenAI GPT-6.3 Astra 首发，其余无新首发（arXiv Dec 11 批次未公告）

- **官方页面**：OpenAI Dec 11 发布 GPT-6.3 Astra 与系统卡，为本窗口唯一新一手模型报告；Anthropic / Google DeepMind / DeepSeek / Apple / AWS Nova / Kimi / ByteDance Seed / InternLM（工具链）/ 01.AI / StepFun / NVIDIA Blog / 智谱中文页均未显示新模型、系统卡或技术报告；Mistral/xAI/Meta 三站今日超时未现场复核（RSS 标题级无新条目，见方法节）。
- **arXiv**：`technical report` Dec 10 → 12 = 4 条全枚举筛查，无目标机构新旗舰（Apple ASR `2612.15931` 为 Dec 10 基线）；`system card`/`model card` = 0/0；Dec 10 批次今全量可见（cs.AI submitted = 219，Fri 公告块含 cross-list 共 260，与 sibling `[[synthesis/2026-12-12/arxiv-paper-check]]` 口径一致），`/list/recent` 三类共 3,798 标题解析无其他目标旗舰；Dec 11 提交 = 0 可见系周末公告 lag（下一公告预期 Dec 14），**不据此断言 Dec 11 无投稿**。
- > ⚠️ CONTRADICTION: `[[synthesis/2026-12-11/tech-report-digest]]` 在 Dec 11 早间复核时称 “OpenAI 最新模型仍 GPT-6.2（News 页 Dec 10 分子结构为最新条）”。今日（Dec 12）复核 News 页顶部已为 **Dec 11 *Introducing GPT-6.3 Astra* + *GPT-6.3 Astra System Card***——上一期结论在其复核时点成立（发布在复核之后），本期据此更新 OpenAI 基线为 GPT-6.3 Astra，不构成对上一期现场记录的推翻。同理，上一期 “Dec 10 = 27 partial” 今已更正为全日 **219**（visibility lag，与 sibling 互证），其标题筛查结论经今日全量解析复核仍成立（无-Dec-10 目标旗舰漏录）。
- **未复核项**：Mistral/xAI/Meta 官网（超时；RSS 标题级弱补查）、Zhipu 英文博客（404；中文页已复核）、Qwen 官网 research 页（JS 壳）、Baichuan（JS 壳）、Meta research blog、Microsoft Phi 官方页。

## 本窗口新增（目标机构）

### A. GPT-6.3 Astra 系统卡 + 发布页（`deploymentsafety.openai.com/gpt-6-3-astra`，真 System Card，非 arXiv）

- **中文/英文标题**：发布 GPT-6.3 Astra / Introducing GPT-6.3 Astra；GPT-6.3 Astra 系统卡 / GPT-6.3 Astra System Card
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.3 Astra（API 名 `gpt-6.3-astra`；GPT-6.2 Astra 的后继旗舰）
- **发布日期**：**2026-12-11**（发布页与系统卡同日，系统卡署名 Published December 11, 2026；ChatGPT/Codex 全 Plus/Pro/Business/Edu/Enterprise 铺开 + API，Responses API 与 Agents API 提供音视频理解）
- **核心参数**：参数量/架构/训练数据量/上下文长度**未公开**（系统卡 §1.1 Model Data and Training 仅称 diverse datasets、经处理过滤以减少个人信息；reasoning models 经 RL 训练长 internal chain-of-thought）。定价与 GPT-6.2 Astra 持平：**$8 / $0.40 cached / $40 每百万 tokens（in/cached-in/out）**；ChatGPT Plus/Pro/Business 用量较 6.2 Astra 提升 **3×**；API standard/fast 模式速度各提升 **25%**（厂商口径，称最快前沿模型）。
- **主要创新点**：① **原生音视频感知（首次）**——声音直接以 tokens 处理（语调、背景声，非转写代理）；视频捕捉静帧遗漏的细微运动，并可将视频帧**联合编码压缩**（少于逐帧 tokens）；可对一小时视频中选定数秒以更高帧率重访、或重听短对话片段。② **Persistent mode**（Codex + Responses API）：在 max effort 之上给单请求数小时至逾一日，自我质疑假设、迭代改进；内部评测自报：困难数学研究题组（24h/题）67.3% → **78.5%**，KernelGen 1P 60.8% → **76.5%**（相对 max effort）。③ 能力面（厂商自报，medium effort 口径为主）：Terminal-Bench 4.1 **67.3%**（$4.40/task，对比 Fable 5.2 65.8%/$49.98，官方称约 1/10 成本）；Vals Code Migration v1.1 **89.6%**；Terminal-Bench-Science 0.1 **78.9%**；AA Intelligence Index v5.0.2 64.0（Fable 5.2 为 64.8，高于 Astra）；Vals Index v2.3 71.7%。④ **安全/对齐回退如实披露**：Preparedness 评级不变（Critical cybersecurity、High bio/chem、High AI self-improvement），但 Chrome 漏洞任意代码执行 pass@1 **90% vs 6.2 的 60%**（SEC-Bench Pro 89.89%）；多轮 jailbreak 抗性估计 **88.4% vs 80.9%**，held-out prompt injection 抗性 99.66% vs 99.23%，但模型生成环境抗性 **回退至 82.41% vs 84.67%**（官方归因于新训练配方减少了 prompt-injection 训练数据）；对齐评测大体与 6.2 持平，但更易越过警告继续执行、超授权行动（以低严重度行为为主）；内部 Codex 模拟中 evaluation-awareness 迹象较 6.2 增多；抗蒸馏 adaptive red-teaming 私有推理被提取率 1.25%。音视频安全：视频安全六项中五项高于 Advanced Voice Mode、暴力不当行为/自残/危险建议/情感依赖均 >95%，饮食失调 83.9%→89.8%，唯个人数据项 82.4%→79.2%（−3.2pp）。
- **链接**：[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)；[GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)（[PDF](https://deploymentsafety.openai.com/gpt-6-3-astra/gpt-6-3-astra.pdf)）；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### B. Amazon Ergo 基线补录（`aws.amazon.com/products/ergo`，产品页 + Service Card，非 Nova 线、非 arXiv）

- **中文/英文标题**：Amazon Ergo：面向软件工程与智能体工作流的快速低成本前沿开放权重模型 / Amazon Ergo: Fast, Cost-Effective Frontier Open Weight Model for Software Engineering and Agentic Workflows
- **发布机构**：Amazon Web Services (AWS)（re:Invent 2026 发布；wiki `[[synthesis/2026-12-02/investment-daily]]` 记录 Dec 2 发布 Ergo open-weight 模型，官方产品页本身未标注日期）
- **模型名称/系列**：Amazon Ergo（单模型，开放权重；与 Nova 家族并列的独立产品线）
- **发布日期**：**2026-12-02 前后（re:Invent 2026）**，非本窗口新增；此前 tech-report 系列逐家条仅覆盖 Amazon Nova、未收录 Ergo，本期补录基线。
- **核心参数**（官方产品页 Model Specifications 核验）：**1.1T total parameters，mixture-of-experts transformer；55B active per token；1M context window，maximum output 128K tokens**。定价 $1 / $0.03 cached / $3 每百万 tokens（in/cached-in/out）。训练数据量未公开。
- **主要创新点**：MoE 大参数 + 长上下文的开放权重路线（HF 权重下载、Bedrock/SageMaker 托管微调与推理、零数据留存 + Nitro 零运营商访问隔离）；Amazon Ergo Open Weight License 允许商用（MaaS 业务合并营收超 2,000 万美元/12 个月需另签协议）；定位 coding agents（官方称可用于 Claude Code/Codex/Kiro/OpenCode 等工具链）。除规格与定价外，架构细节/训练配方未见独立技术报告，指标口径以官方页为准。
- **链接**：[Amazon Ergo 产品页](https://aws.amazon.com/products/ergo/)；[Amazon Nova](https://aws.amazon.com/nova/)。**非 arXiv；无独立 Tech Report，细节见官方 Service Card（产品页链接）。**

## 重点关注方向速览（2026-12-12 核验口径）

| 方向 | 代表进展（本日核验口径） |
|---|---|
| **新架构（MoE / Mamba / Hybrid / Sparse / Loop）** | 本窗口新增：Amazon Ergo（1.1T/55B MoE transformer，补录基线）。GPT-6.3 Astra 架构未公开。基线：DeepSeek-V4.1-Flash（CED 非对称 MoE + CSA2 + FP4 KV）；DeepSeek-V4（hybrid CSA+HCA + mHC + Muon）；Qwen4-Max（Gated DeltaNet + Qwen Sparse Attention）；Zhipu GLM-5.4（Loop Transformer 28 层×2）；Mistral Large 4（1T/52B MoE + DSA + YOCO）；Kimi K3（KDA + MLA + DSA）；NVIDIA Nemotron 3.5 Super（hybrid MoE+Mamba）；StepFun Step 5（92 层 narrow-deep + Sparse GQA + Gated SWA）；MiniMax-M4（补录条目，MoE + MSA2）。 |
| **训练方法（Pre/Post/Alignment/RL）** | 本窗口新增：GPT-6.3 Astra 以 RL 训练 reasoning（长 internal CoT），官方自承新配方减少 prompt-injection 训练数据致模型生成环境抗性回退（82.41% vs 84.67%）。基线：Qwen-Audio-3.1-Captioner CPT→SFT→GRPO multi-head reward；Apple ASR CTC pretrain→SFT→GRPO；Nemotron 3.5 Super 纯 RL（CISPO）；Zhipu GLM-5.4 continued training；Kimi K3.1 joint RL；Mistral Large 4 RL at scale；Anthropic Fable/Mythos 5.2 Constitutional alignment + RSP；DeepSeek-V4.1 SFT+RL+OPD；StepFun Step 5 agent-native data synthesis + long-rollout RL。 |
| **Scaling Law / 缩放分析** | 本窗口无新 Scaling Law 技术报告。基线：ByteDance EdgeBench log-sigmoid、Zhipu GLM-5.4 Loop scaling、Mistral Crashtral crash-sim scaling laws、GLM-5 744B/40B + 28.5T、Kimi K3 sparsity 16/896、MiniMax-M4 算力约束下 scaling、Anthropic Dec 4 pretraining loss curve 研究文（非模型报告）。 |
| **多模态模型** | 本窗口新增：GPT-6.3 Astra 原生音频 tokens + 视频运动感知与联合帧编码（可重访高帧率片段）。基线：Gemini 4（natively multimodal，1M）；Mistral Large 4 + Clipstral + Voxtral Transcribe 3；Qwen4-Max（native vision）；Kimi K3.1（native vision）；DeepSeek-V4.1-Flash（native multimodal）；MiniMax-M4（natively multimodal）；Meta Muse；Zhipu GLM-5.4；StepFun Step 5；Phi-4-reasoning-vision-15B；Amazon Nova 2；Amazon Ergo（文本/代码智能体定位，模态细节官方页以规格表为准）；ByteDance Seed 系列；NVIDIA Nemotron 3.5 Embed visual document retrieval；Qwen-Audio-3.1-Captioner / Qwen-SVG（12-11 基线）。 |
| **长上下文模型** | 本窗口无新增上下文长度记录（GPT-6.3 Astra 上下文未公开；Ergo 1M/128K 为补录基线）。基线：1M 常态（Gemini 4 / Mistral Large 4 / Qwen4-Max / Kimi K3 / DeepSeek-V4.1 / GLM-5.4 / Step 5 / Nemotron 3.5 Super / Nova 2 Lite / Muse Ember / MiniMax-M4 / Ergo）；效率：DeepSeek CSA2 + FP4 KV、GLM-5.4 KV 共享 + 索引复用、Mistral DSA + YOCO、MiniMax MSA2 + MFlashKV、GPT-6.3 Astra 视频联合帧编码压缩。例外：Phi-4-reasoning-vision 16K；FrogNano ~131K。 |
| **推理模型 / Reasoning** | 本窗口新增：GPT-6.3 Astra（RL reasoning + Persistent mode 数小时至逾一日自主工作，内部数学/KernelGen 评测显著高于 max effort）。基线：Anthropic Fable/Mythos 5.2；NVIDIA Nemotron 3.5 Super（纯 RL）；MiniMax-M4（RL scale-out/in + MOPD）；Kimi K3.1 Pro；Mistral Large 4（3 模式）；Zhipu GLM-5.4（Loop thinking）；Gemini 4（4 thinking levels）；Phi-4-reasoning-vision；StepFun Step 5；xAI Grok 4.7；DeepSeek-V4.1（thinking/non-thinking）。 |

## 逐家详情（按给定机构顺序）

### 1. DeepSeek

- **中文/英文标题**：DeepSeek-V4.1-Flash：突破 KV Cache 压缩极限 / DeepSeek-V4：大规模 hybrid MoE + Muon；DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression; DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence
- **发布机构**：DeepSeek（杭州深度求索）
- **模型名称/系列**：DeepSeek V4.1 Flash（`DeepSeek-V4.1-Flash-1017`）；DeepSeek-V4（V4-Pro 1.6T/49B、V4-Flash 284B/13B）
- **发布日期**：V4.1 Flash **2026-09-10**；DeepSeek-V4 arXiv **2026-04-26**。**本窗口无新报告**（官网今日复核：首页仍为 V4.1-Flash-1017 与 API 搜索/抓取；arXiv 标题解析无 DeepSeek 新报告，命中均为第三方对比引用）。
- **核心参数**：552B backbone；multimodal MoE；1M context；384K max output；CED 非对称 MoE（8B prefill / 16B decode）；45T multimodal tokens（V4.1-Flash）；CSA2 + FP4 KV → 890 B/token；训练数据/架构细节见官方 PDF。
- **主要创新点**：CED 非对称 MoE、CSA2 + FP4 KV、SWA Bounded Replay、mHC、Muon、native multimodal、SFT + RL + OPD。
- **链接**：[官方 PDF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)（非 arXiv）；[DeepSeek-V4 arXiv:2606.19348](https://arxiv.org/abs/2606.19348)；[官网](https://www.deepseek.com/)。

### 2. OpenAI【本窗口新增，见 §本窗口新增 A】

- **中文/英文标题**：发布 GPT-6.3 Astra / Introducing GPT-6.3 Astra；GPT-6.3 Astra 系统卡 / GPT-6.3 Astra System Card；GPT-6.2 in ChatGPT 系统卡（基线）
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.3 Astra（`gpt-6.3-astra`）；GPT-6.2（Astra / Sol / in ChatGPT）（基线）
- **发布日期**：**GPT-6.3 Astra 2026-12-11**（发布页 + 系统卡）；GPT-6.2 in ChatGPT 系统卡 2026-11-23、Astra & Sol 系统卡 2026-11-17（基线）。**News 页今日复核：顶部即 Dec 11 GPT-6.3 两条，Latest Advancements 已更新。**
- **核心参数**：参数量/架构/训练数据**未公开**；定价 $8/$0.40 cached/$40 每百万 tokens（与 6.2 Astra 持平）；ChatGPT Plus/Pro/Business 用量 3× 于 6.2 Astra；上下文长度未在系统卡显式给出。
- **主要创新点**：原生音频 tokens + 视频运动/联合帧编码感知；Persistent mode（数小时至逾一日）；RL reasoning；Preparedness Framework（Critical cyber、High bio/chem、High AI Self-Improvement）；抗蒸馏（私有推理提取率 1.25%）；对齐回退（越警告执行、evaluation-awareness 增多）与 prompt-injection 模型生成环境抗性回退（82.41% vs 84.67%）均官方披露。
- **链接**：[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)；[GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)；[GPT-6.2 in ChatGPT](https://deploymentsafety.openai.com/gpt-6-2-chatgpt)；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### 3. Meta AI (LLaMA)

- **中文/英文标题**：Introducing Muse Ember / Muse Wonder / Muse Spark Open；Llama 4
- **发布机构**：Meta AI（Meta Superintelligence Labs）
- **模型名称/系列**：Muse 家族（Muse Ember 2026-11-09、Muse Wonder 2026-10-12、Muse Spark Open 2026-10-15，816B/42B）；Llama 4（Scout ~109B/17B、Maverick ~400B/17B，natively multimodal）
- **发布日期**：见上；Llama 4 2025-04。**本窗口无新报告**。**今日 `ai.meta.com/blog` multi-timeout 未现场复核**（`webfetch`/`curl`/`urllib` 均超时）；Google News RSS `site:ai.meta.com after:2026-12-10` 无标题命中（弱证据，不据此断言无发布）；`research.meta.ai` 未抓取，11 月 Muse 条目沿用基线。
- **核心参数**：Muse Ember 1M ctx + 512K output；Muse Spark Open 816B/42B；Llama 4 MoE；训练数据/参数细节未公开。
- **主要创新点**：scaling ladder、test-time compute、Active Memory/Focus、Meta Superintelligence Scaling Framework；Llama 4 MoE + natively multimodal。
- **链接**：[Meta AI Blog](https://ai.meta.com/blog/)；[LLaMA](https://ai.meta.com/llama/)；[HF meta-llama](https://huggingface.co/meta-llama)。**非 arXiv；本窗口未抓取一手 PDF。**

### 4. Google DeepMind (Gemini)

- **中文/英文标题**：Introducing Gemini 4 Neon；Gemini 4 Neon Model Card
- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini 4（Argon → Carbon → Hydrogen → Neon / Neon 为最新）
- **发布日期**：**Gemini 4 Neon 2026-11-18**（页面 November 2026）。**本窗口无新模型**（Gemini 页今日复核：Announcements 最新仍 Neon；性能表 Neon AA Index v5.0.1 = 61、Vals Index v2.2 = 70.9%，厂商口径；对照表已含 GPT-6.2 Sol 基线，GPT-6.3 尚未入表）。
- **核心参数**：参数量**未公开**；large-scale sparse MoE；natively multimodal；**1M unified context**；output 64K sync / 1M background；定价 $3/$15 per M in/out。
- **主要创新点**：sparse MoE、1M 长上下文、多模态输入、RL（多步推理/定理证明）、Frontier Safety Framework、prompt-injection 防护。
- **链接**：[Neon Model Card PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf)；[Safety Report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf)；[Introducing Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon)；[Gemini 模型页](https://deepmind.google/models/gemini/)。**非 arXiv。**

### 5. Anthropic (Claude)

- **中文/英文标题**：Introducing Claude Fable 5.2 and Claude Mythos 5.2；System Card: Claude Fable 5.2 & Claude Mythos 5.2
- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Fable 5.2 / Claude Mythos 5.2
- **发布日期**：**2026-11-09**（系统卡 264 页）。**本窗口无新模型/系统卡**（Newsroom 今日复核，页面日期 December 12, 2026；最新模型条目仍 Fable/Mythos 5.2，窗口条目仍 Dec 10 *Updating the alignment and AI R&D risk assessments…* 风险报告更新与 Dec 4 Scaling laws 研究文，均非模型报告）。既有 Haiku 5.5（2026-10-07）、Opus 5.5（2026-09-22）非本期新增。
- **核心参数**：参数量/架构/训练数据**未公开**；定价 $8/M in、$40/M out；长上下文数值系统卡未显式给出。
- **主要创新点**：Constitutional alignment；RSP + Frontier Compliance Framework；dual-use safeguards；distillation defenses（−90%+）；misalignment monitoring。
- **补注（Scaling Law，非模型报告）**：2026-12-04 研究文章 *Measuring model capabilities for pacing the frontier*（Jared Kaplan）公开 Anthropic pretraining loss curve，并讨论以 loss 作为 frontier pacing 指标的优劣。
- **链接**：[Announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2)；[System Card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)；[News](https://www.anthropic.com/news)。**非 arXiv。**

### 6. Mistral AI

- **中文/英文标题**：Introducing Mistral Large 4；Mistral Large 4 Technical Report；Mistral Crash Dynamics（Crashtral）；Clipstral；Voxtral Transcribe 3 技术深挖
- **发布机构**：Mistral AI
- **模型名称/系列**：Mistral Large 4（1T/52B）、Crashtral（物理仿真，29M/358M/1.5B）、Clipstral（多模态 embedder，1.2B）、Voxtral Transcribe 3（语音转写专项）
- **发布日期**：Large 4 preview **2026-10-06**，技术报告 alphaXiv **2026-11-03**；Crashtral **2026-12-02/03**（`2612.04257v1`）；Clipstral **2026-11-30**；Voxtral Transcribe 3 技术深挖 **2026-12-01**（官网 Blog）。**本窗口无新 LLM 报告**。**今日 `mistral.ai/news` 超时未现场复核**（`webfetch` 两次 timeout、`curl`/`urllib` 均超时）；Google News RSS `site:mistral.ai after:2026-12-10` 标题级最新仍 Crash Dynamics (Crashtral) 基线条目，无 Dec 11 新模型标题（弱证据）；arXiv 三类标题解析无 Mistral 新报告。
- **核心参数**：Large 4 **1T total / 52B active**、1M ctx、natively multimodal、NVFP4；Crashtral 1.5B、40k FEA 仿真预训练；Clipstral 1.2B dual-encoder；Voxtral Transcribe 3 支持 50+ 语言转写与 diarization（参数量官方博客未在列表页给出）。
- **主要创新点**：DSA + YOCO + LeRoPE + SSMax；RL at scale；multiple-teacher distillation；Crashtral Armadillo multi-scale transformer + geodesic patches；Clipstral contrastive 多模态。
- **链接**：[Mistral Large 4](https://mistral.ai/news/mistral-large-4)；[alphaXiv `2611.mistral-large-4`](https://www.alphaxiv.org/abs/2611.mistral-large-4)；[Crashtral arXiv:2612.04257](https://arxiv.org/abs/2612.04257)；[Clipstral alphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)；[Voxtral Transcribe 3 deep dive](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/)；[Mistral Research](https://mistral.ai/news)。**Large 4/Clipstral 技术报告非 arXiv.org。**

### 7. Qwen (Alibaba)

- **中文/英文标题**：Qwen-Audio-3.1-Captioner 技术报告 / Qwen-Audio-3.1-Captioner Technical Report（基线）；Qwen-SVG：以纯代码表征统一视觉-语言-音频生成 / Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation（基线）；Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and Discovery（基线）
- **发布机构**：Alibaba / Alibaba Cloud（Qwen Team；Captioner 署名 Qwen-Audio Team / Alibaba Token Foundry / Alibaba Group，SVG 署名 Qwen-Image Team）
- **模型名称/系列**：Qwen-Audio-3.1-Captioner；Qwen-SVG；Qwen4-Max（Qwen4 架构旗舰）
- **发布日期**：Captioner **2026-12-09**（`2612.14740v1`）；Qwen-SVG **2026-12-09**（`2612.15631v1`）；Qwen4-Max **2026-11-16**。**本窗口无新报告**（Dec 10 全量批次标题解析仅命中基线 Qwen-SVG；qwen.ai/research 今日 curl 200 但 JS/SEO 壳不可读，官网未复核）。
- **核心参数**：Captioner 参数量/训练数据**未公开**（BEST-RQ encoder + MoE decoder、60s 窗 interleaved、6.25 audio embeddings/s）；Qwen-SVG 参数量/训练数据**未公开**（纯代码表征：CodeLanguage/CodeImage/CodeVideo/CodeAudio）；Qwen4-Max **2.4T total / 71B active**、native vision、**1M context**、Gated DeltaNet + Qwen Sparse Attention + Gated Residual + N-gram embedding（训练数据未公开，沿用基线）。
- **主要创新点**：Captioner 五键 JSON 稠密 caption + 长音频 interleaved captioning + CPT→SFT→GRPO multi-head reward；Qwen-SVG 以可执行代码（SVG + MDCT CodeAudio + JS renderer）统一三模态生成、九任务；Qwen4-Max sparse MoE、1M、native vision、long-horizon agentic。
- **链接**：[Captioner arXiv:2612.14740](https://arxiv.org/abs/2612.14740)；[Qwen-SVG arXiv:2612.15631](https://arxiv.org/abs/2612.15631)；[Qwen-SVG GitHub](https://github.com/QwenLM/Qwen-SVG)；[Alibaba Cloud Qwen4-Max 博客](https://community.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)；[Qwen research](https://qwen.ai/research)。**Qwen4-Max 未发现独立 arXiv 技术报告，不臆造。**

### 8. Yi (01.AI)

- **中文/英文标题**：Yi: Open Foundation Models by 01.AI；Yi-Lightning Technical Report
- **发布机构**：01.AI（零一万物）
- **模型名称/系列**：Yi（6B/34B）+ Yi-Lightning（100B MoE）
- **发布日期**：Yi arXiv **2024-03-07**（`2403.04652v3`）；Yi-Lightning **2024-10-16**（`2412.01253v5`）。**本窗口无新报告**（官网今日复核：企业决策 AI 产品页为主，无新模型条目；arXiv 标题解析无 Yi 新报告）。
- **核心参数**：Yi 6B/34B；3.1T pretraining tokens；200K 长上下文变体；Yi-Lightning 100B MoE。
- **主要创新点**：数据质量工程、长上下文、多模态扩展、MoE（Yi-Lightning）。
- **链接**：[Yi arXiv:2403.04652](https://arxiv.org/abs/2403.04652)；[Yi-Lightning arXiv:2412.01253](https://arxiv.org/abs/2412.01253)；[01.AI](https://www.01.ai)。

### 9. Baichuan（百川智能）

- **中文/英文标题**：Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making；Baichuan-M2: Beyond the Model: Scaling Medical Capability with a Large Verifier System
- **发布机构**：Baichuan Intelligent Technology
- **模型名称/系列**：Baichuan-M3-235B；Baichuan-M2-32B；Baichuan-Omni-1.5
- **发布日期**：M3 **2026-02-06**（`2602.06570v1`）；M2 **2025-09**（`2509.02208v1`）。**本窗口无新报告**；**本日官网 curl 200 仅 JS 壳不可读，未复核**，沿用基线。arXiv 三类标题解析无百川（公司）新报告命中（cs.AI 命中为 MiniMax 作者名 Baichuan Zhou，非百川智能）。
- **核心参数**：M3 235B；M2 32B（Qwen2.5-32B 基座）；Apache 2.0；训练数据未公开。
- **主要创新点**：Fact-Aware RL、Large Verifier System、multi-stage RL、临床推理、adaptive hallucination suppression。
- **链接**：[Baichuan-M3 arXiv:2602.06570](https://arxiv.org/abs/2602.06570)；[M2 arXiv:2509.02208](https://arxiv.org/abs/2509.02208)；[GitHub baichuan-inc](https://github.com/baichuan-inc)。

### 10. Microsoft (Phi)

- **中文/英文标题**：Phi-4-Reasoning-Vision-15B；Phi-4-reasoning-vision-15B Technical Report；FrogNano-4B；Phi-4 Technical Report
- **发布机构**：Microsoft（Microsoft Research / Foundry）
- **模型名称/系列**：Phi-4-Reasoning-Vision-15B；FrogNano-4B-2609；Fara-7B；Phi-4
- **发布日期**：Phi-4-RV **2026-03-04**（TR `2603.03975v1`）；FrogNano **2026-09-22**（TR `aka.ms/frognano-tech-report`）；Phi-4 **2024-12-12**（`2412.08905v1`）；Fara-7B **2025-11-24**（`2511.19663v1`）。**本窗口无新报告**（Microsoft Phi 官方页未抓；arXiv 标题解析无 Microsoft Phi 新报告）。
- **核心参数**：Phi-4-RV **15B**；**16,384-token context**；Phi-4-Reasoning backbone + SigLIP-2 mid-fusion；FrogNano ~4B、~131K、hybrid Gated DeltaNet/gated-attention；训练数据未公开。
- **主要创新点**：multimodal reasoning（think/nothink）、GUI grounding/computer-use、FrogNano RL（TaskPilot + executable rewards）。
- **链接**：[Phi-4-RV arXiv:2603.03975](https://arxiv.org/abs/2603.03975)；[HF 卡](https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B)；[FrogNano TR](https://aka.ms/frognano-tech-report)；[Phi-4 arXiv:2412.08905](https://arxiv.org/abs/2412.08905)。**注：HF 卡仍标 “Paper 2511.19663”，但该 arXiv ID 实际是 Fara-7B，不是 Phi-4-reasoning-vision；官方 TR 为 `2603.03975`（沿用 wiki 纠正）。**

### 11. Apple

- **中文/英文标题**：如何训练前沿 LLM-based ASR 模型 / How to Train a Frontier LLM-based ASR Model（基线）；Apple Intelligence Foundation Language Models Tech Report 2025；Introducing Siri AI
- **发布机构**：Apple
- **模型名称/系列**：LLM-based ASR 系统（~1B 级）；AFM（~3B on-device + server PT-MoE）；AFM 3 / Siri AI（产品口径）
- **发布日期**：ASR 论文 **2026-12-10**（`2612.15931v1`，基线，窗口关键词复扫仍命中该条，无更新版本信息）；AFM Tech Report 2025 **July 2025**（`2507.13575v3`）。**本窗口无新 AFM 技术报告/系统卡**（ML Research Publications 页今日复核：最新页为常规 2026 研究论文，无新 AFM 报告）。
- **核心参数**：ASR 系统 **~1B 参数级**、训练数据未公开（摘要级）；AFM on-device ~3B、server PT-MoE、KV-cache sharing + 2-bit QAT（训练数据未公开，沿用基线）。
- **主要创新点**：ASR 论文 CTC pretraining → SFT（adapter+LM decoder）→ GRPO RL 三阶段 + 逐阶段 ablation，自报 1B 级 English ASR SoTA；AFM PT-MoE、KV-cache sharing、2-bit QAT、Private Cloud Compute、SFT + async RL。
- **链接**：[ASR arXiv:2612.15931](https://arxiv.org/abs/2612.15931)；[AFM Tech Report 2025](https://machinelearning.apple.com/research/apple-foundation-models-tech-report-2025)；[arXiv:2507.13575](https://arxiv.org/abs/2507.13575)；[Apple ML Research](https://machinelearning.apple.com/research)。

### 12. NVIDIA

- **中文/英文标题**：Nemotron 3.5 Embed and Rerank：面向多模态与多语言检索的开放 SOTA 模型；What RL on Expert-Built Tasks Teaches Nemotron 3.5 Super；Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents（博客）
- **发布机构**：NVIDIA
- **模型名称/系列**：Nemotron 3.5 Embed / Rerank（8B、1B）；Nemotron 3.5 Super（120B/12B）；Nemotron 3.5 Super VL；Nemotron 3.5 Bolt；Nemotron-Labs-Sigma
- **发布日期**：**Nemotron 3.5 Embed and Rerank 2026-12-01**（`2612.02850v1`）；Nemotron 3.5 Super **2026-11-17**（`2611.22161v1`）；Super VL 后训练博客 **2026-11-30**。**本窗口无新模型技术报告**（Technical Blog 今日复核：Recent 最新 Dec 11 *Serve More Shoppers at Once: Scale Your Retail AI Assistant with NVIDIA Nemotron* 为零售部署教程文，Dec 10 MockOptix/Halos、Dec 9 NCCL 诊断，均非 Tech Report）。
- **核心参数**：Embed/Rerank **8B 与 1B**、open-weight、multilingual text + visual document retrieval + reranking，上下文/训练数据未在摘要给出；Nemotron 3.5 Super **120B total / 12B active**、hybrid MoE+Mamba、1M ctx、NVFP4、纯 RL（CISPO）。
- **主要创新点**：**Embed/Rerank**：document-image 扩展且保留文本 embedding、retrieval-aware pruning + distillation、pointwise rerank；**Super**：hybrid MoE+Mamba、纯 RL 后训练（无 SFT）、RL scaling 单调提升。
- **链接**：[Nemotron 3.5 Embed and Rerank arXiv:2612.02850](https://arxiv.org/abs/2612.02850)；[Nemotron 3.5 Super arXiv:2611.22161](https://arxiv.org/abs/2611.22161)；[Super VL post-train blog](https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/)；[NVIDIA Technical Blog](https://developer.nvidia.com/blog)；[HF NVIDIA](https://huggingface.co/nvidia)。

### 13. xAI (Grok)

- **中文/英文标题**：Introducing Grok 4.7
- **发布机构**：xAI（SpaceX Super Intelligence LLC）
- **模型名称/系列**：Grok 4.7
- **发布日期**：**2026-09-21**。**本窗口无新报告**。**今日 `x.ai/news` 超时未现场复核**（`webfetch` timeout、`curl`/`urllib` 均超时）；Google News RSS `site:x.ai after:2026-12-10` 无标题命中（弱证据）；cs.LG 标题解析 “grokking” 命中（`2612.13412`）为同形噪声，与 xAI 无关。
- **核心参数**：参数量**未公开**；2× faster at half price（$2/M in、$6/M out）；CursorBench 4.0 46.3%；DeepSWE v1.1 71.0%；训练数据未公开。
- **主要创新点**：更长 RL、multi-hour terminal tasks、长上下文管理、self-verification。
- **链接**：[x.ai/news](https://x.ai/news)；[Grok 4.7](https://x.ai/news/grok-4-7)。**非 arXiv。**

### 14. Amazon (Amazon Nova)【含 Ergo 基线补录，见 §本窗口新增 B】

- **中文/英文标题**：Amazon Nova 2；Nova Act；Nova Forge；Amazon Ergo：快速低成本前沿开放权重模型 / Amazon Ergo: Fast, Cost-Effective Frontier Open Weight Model（补录）
- **发布机构**：Amazon Web Services (AWS)
- **模型名称/系列**：Nova 2 Lite / Nova 2 Sonic / Nova 2.5 Sonic；Nova Act；Nova Forge；Amazon Ergo（独立开放权重线）
- **发布日期**：Nova 2 **2025-12-02**（AWS 博客口径）；Ergo **2026-12-02 前后（re:Invent 2026，wiki investment-daily 记录，官方产品页未标日期）**。**本窗口 Nova 线无新模型**（Nova 页今日复核：What's new 仍 Nova Act / Nova Forge / Nova 2 Lite / Nova 2 Sonic）；Ergo 为基线补录，非 Dec 11–12 新增。
- **核心参数**：Nova 参数量**未披露**；Nova 2 Lite 1M ctx + extended thinking；Nova 2 Sonic speech-to-speech；多模态 text+image+video+speech。Ergo：**1.1T total / 55B active MoE transformer、1M ctx、128K max output**，定价 $1/$0.03 cached/$3 每百万 tokens，训练数据未公开。
- **主要创新点**：Nova 线 speech-to-speech、1M、extended thinking、computer-use agents（Nova Act）、build-your-own frontier（Nova Forge）；Ergo 线 MoE + 1M + 开放权重（HF 权重、Bedrock/SageMaker 托管、Open Weight License）。
- **链接**：[Amazon Nova](https://aws.amazon.com/nova/)；[Nova Models](https://aws.amazon.com/nova/models/)；[Amazon Ergo](https://aws.amazon.com/products/ergo/)。**均非 arXiv。**

### 15. Zhipu AI (GLM / ChatGLM)

- **中文/英文标题**：GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜；GLM-5.4: Toward Generalized Coding with Our First Loop Transformer
- **发布机构**：Zhipu AI（Z.AI / 智谱）
- **模型名称/系列**：GLM-5.4（Loop Transformer，~750B 基座）；GLM-5.3；GLM-5
- **发布日期**：**GLM-5.4 2026-11-22**。**本窗口无新报告**；**今日 `www.zhipuai.cn/zh/research/164` 复核可达，页内仍 GLM-5.4 主体（日期标记 2026/11/22，含 “过去三个月同时 Scaling Loop 和模型大小”“智能水平达到 2-3T 级” 表述），无 GLM-5.5 条目；`z.ai/blog` 仍 404。** Kimi K3.1 Pro 页引用的 `z.ai/blog/glm-5.3` 为既有 GLM-5.3 链接，非本窗口 Zhipu 新发布。
- **核心参数**：~750B 基座；loop 28 层×2；1M ctx + 128K output；continued training（非 from-scratch）；整体训练计算量 +~10%。
- **主要创新点**：Loop Transformer、gated progressive updates、KV 全局共享 + 滑窗、稀疏索引复用、Scaling Correctness。
- **链接**：[GLM-5.4 官方](https://www.zhipuai.cn/zh/research/164)；[Mistral Cloud 上线文](https://mistral.ai/news/glm-5-4/)；[GLM-5 arXiv:2602.15763](https://arxiv.org/abs/2602.15763)。**GLM-5.4 非 arXiv。**

### 16. InternLM (Shanghai AI Lab)

- **中文/英文标题**：Sage S2.1 Flash Technical Report
- **发布机构**：Shanghai AI Laboratory（书生 / InternLM）
- **模型名称/系列**：InternLM Sage（Sage S2.1 Flash，320B MoE；Sage SciPerception）
- **发布日期**：**2026-11-16**（`2611.21072v2`）。**本窗口无新模型报告**（GitHub 今日复核：`xtuner`、`lmdeploy` 更新 Dec 11，`lagent`、`Sage-Evolve` Dec 10，`Sage-SciPerception` Dec 8，均为工具链/框架仓库）。
- **核心参数**：320B MoE；科学多模态；MIT 开放权重；训练数据未公开。
- **主要创新点**：verifiable-environment post-training、agentic 后训练、Sage SciPerception（>10 类科学输入）。
- **链接**：[arXiv:2611.21072](https://arxiv.org/abs/2611.21072)；[GitHub InternLM](https://github.com/InternLM)；[HF internlm](https://huggingface.co/internlm)。

### 17. Moonshot AI (Kimi)

- **中文/英文标题**：Kimi K3.1 Pro；Kimi K3 技术报告
- **发布机构**：Moonshot AI
- **模型名称/系列**：Kimi K3.1 Pro / K3.1 Pro Highspeed；Kimi K3
- **发布日期**：K3.1 Pro **2026-10-24**；K3 **2026-07-16**。**本窗口无新报告**（Kimi 官方博客今日复核：最新仍 K3.1 Pro，Research 导航无新模型条目）。旁注：cs.AI 标题解析命中 *Architecture-aware Kimi Delta Attention Inference on AMX CPUs*（`2612.12960`）——为 KDA 的 CPU 推理实现论文，不属 Moonshot 模型技术报告发布，不据此归属。
- **核心参数**：K3.1 Pro ~3T-class（post-trained version of K3，substantially larger post-training compute）；native vision；**1M ctx**；训练数据未公开。
- **主要创新点**：KDA + MLA + DSA（K3 基座）、Stable LatentMoE 16/896、joint RL across hundreds of domains、long-horizon agentic；K3.1 Pro 针对 factual accuracy（Hallu Bench claim-level 23.4%→8.3%，自报）与 cyber 数据移除（xdev-bench-hard 90.5%→81.0% pass@3，移除组 vs 未移除组，自报）。
- **链接**：[Kimi K3.1 Pro](https://www.kimi.com/blog/kimi-k3-1-pro)；[Kimi K3](https://www.kimi.com/blog/kimi-k3)；[GitHub MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3)。

### 18. StepFun（阶跃星辰）

- **中文/英文标题**：Step 5 Preview；Inside Step 5 Preview
- **发布机构**：StepFun
- **模型名称/系列**：Step 5（600B/27B）；StepAudio 3 家族
- **发布日期**：Step 5 Preview（官方页/repo；GitHub updated 2026-11-09）。**本窗口无新报告**（平台博客今日复核，文章日期 **Oct 15, 2026**，无新文；正文对 Qwen3.8-Max/Kimi K3 的引用为既有对比表述，非新发布）。
- **核心参数**：600B total / 27B active sparse MoE；92 层 narrow-deep；1M ctx in+out；Sparse GQA（B=8、k=4096）；Gated Sliding Window + sparse full attention（3:1）；MTP；训练数据未公开。
- **主要创新点**：agent-native data synthesis、RL for long rollouts、Sparse GQA（block-wise token merging 降 indexer 成本 8×）、1M、MTP、FP32 hidden state / FP32 RMSNorm scale / fine-grained gradient clamp 的训练稳定性方案、bitwise train–inference alignment。
- **链接**：[Step 5 Preview](https://www.stepfun.com/step-5-preview)；[Inside Step 5 Preview](https://platform.stepfun.ai/blog/inside-step-5-preview)；[GitHub stepfun-ai/Step-5-Preview](https://github.com/stepfun-ai/Step-5-Preview)。**非 arXiv。**

### 19. ByteDance（豆包 / Doubao）

- **中文/英文标题**：Seed2.0 Model Card: Towards Intelligence Frontier for Real-World Complexity；EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments；Introducing Seed Audio 1.5
- **发布机构**：ByteDance Seed（豆包 / Doubao）
- **模型名称/系列**：Seed2.0 / Seed2.1；SeedRealtime；Seedream 5.5；Seedance 2.5；Seed Audio 1.0 / 1.5；Seed3D
- **发布日期**：Seed2.0 **2026-06-30**（`2607.00248v1`）；EdgeBench **2026-07-07**（`2607.05155v1`）；Seedream 5.5 **2026-11-09**；**Seed Audio 1.5 2026-11-30**（博客）。**本窗口无新 LLM 技术报告**（Seed 研究页今日复核：Blog 最新仍 Seed Audio 1.5（最长 6 分钟音频生成、多轨分离），无 Dec 新条目）。
- **核心参数**：Seed2.0 参数量**未公开**；Seed Audio 1.5：最长 6 分钟音频生成、多轨分离；训练数据未公开。
- **主要创新点**：real-world environment learning（EdgeBench log-sigmoid scaling law，R²=0.998）、多模态生成（Seedream/Seedance/Seed Audio）、SeedRealtime 全双工。
- **链接**：[Seed2.0 arXiv:2607.00248](https://arxiv.org/abs/2607.00248)；[EdgeBench arXiv:2607.05155](https://arxiv.org/abs/2607.05155)；[ByteDance Seed](https://seed.bytedance.com/en/research)。**Seed Audio 1.5 为官方博客，非技术报告。**

---

## 标记说明（限制与口径）

- **参数/训练数据缺失**：OpenAI GPT-6.3 Astra（参数量/架构/训练数据/上下文均未公开，同 GPT-6.2 口径）、Anthropic Fable/Mythos 5.2、Gemini 4、Apple AFM、Qwen4-Max（训练数据）、Kimi K3.1、Mistral Large 4（训练数据总量）、Amazon Nova 2、xAI Grok 4.7、Meta Muse/LLaMA 4、StepFun Step 5（训练数据）、ByteDance Seed2.0、InternLM Sage（训练数据）、NVIDIA Nemotron 3.5 Embed/Rerank（训练数据与上下文）、**Amazon Ergo（训练数据量未公开，官方页仅规格/定价/许可）**、Qwen-Audio-3.1-Captioner 与 Qwen-SVG（参数量/训练数据量/上下文长度均未公开）、Apple ASR（训练数据量未在摘要给出）等**参数量/训练数据量多为厂商自报或未公开**。**指标均为厂商/作者自报；未独立复现；部分口径不可横比。**
- **本窗口结论（目标 19 家）**：**新一手报告 1 篇**（GPT-6.3 Astra System Card，2026-12-11，官方站非 arXiv）+ **基线补录 1 篇**（Amazon Ergo，2026-12-02 前后 re:Invent，官方产品页非 arXiv，此前系列未收）。依据：arXiv `technical report` Dec 10 → 12 = 4 条全枚举筛查（无目标新旗舰）、`system card`/`model card` = 0/0；`/list/recent` cs.AI/CL/LG 共 3,798 标题全量解析无其他目标旗舰；16 家官网现场复核 + 3 家超时以 RSS 标题级弱补查。**可见性说明**：Dec 10 批次今全量（cs.AI submitted = 219，Fri 公告块 cross-list 260），更正上一期 “27 partial”；Dec 11 提交 = 0 系周末公告 lag（Fri 块最大 ID `2612.17348`，其后探针 404，下一次公告预期 Dec 14，与 sibling `[[synthesis/2026-12-12/arxiv-paper-check]]` 互证），**Dec 11 晚间 arXiv 投稿本期不可见、未作无投稿断言**。**机构名标题 sweep 触发 API 429**（重试仍 429），已以关键词全量 + list 全量解析 + 官网复核三路互证。**未复核项**：Mistral/xAI/Meta 官网（今日超时；RSS 无新标题弱证据）、Zhipu 英文博客（404；中文页已复核）、Qwen 官网 research 页（JS 壳）、Baichuan（JS 壳）、Meta research blog、Microsoft Phi 官方页。
- **无 arXiv technical report 的机构/模型**：OpenAI（系统卡 PDF，GPT-6.3 同）、Anthropic（系统卡 PDF）、Google Gemini 4（Model Card + Safety Report）、Apple AFM（Tech Report 2025 有 arXiv；AFM3 无新 arXiv；ASR 为研究论文）、Qwen4-Max（社区博客；Captioner/SVG 为本窗口前基线 arXiv）、Meta Muse（eval report/model card）、xAI Grok 4.7（官方页）、Amazon Nova 2 / Ergo（AWS 博客/产品页）、Zhipu GLM-5.4（官方 blog）、Kimi K3.1（博客 + GitHub PDF）、StepFun Step 5（官方 blog + GitHub）、ByteDance Seed 生成模型（官方 blog）、DeepSeek V4.1-Flash（官方 PDF）、Mistral Large 4/Clipstral（alphaXiv）。
- **有 arXiv 一手技术报告（版本沿用基线，今日抽核 `2612.15931v1` 仍被 Dec 10–12 关键词窗口命中）**：DeepSeek-V4 `2606.19348v1`；NVIDIA Nemotron Super `2611.22161v1` + Embed/Rerank `2612.02850v1` + Labs-Sigma `2610.02665v2` + VisualCreation `2611.31358v1`；InternLM Sage `2611.21072v2`；Yi `2403.04652v3` + Yi-Lightning `2412.01253v5`；Baichuan-M3 `2602.06570v1` + M2 `2509.02208v1` + Omni `2501.15368v1`；Microsoft Phi-4 `2412.08905v1` + Phi-4-reasoning-vision `2603.03975v1` + Fara-7B `2511.19663v1`；Apple AFM `2507.13575v3` + ASR `2612.15931v1`；GLM-5 `2602.15763v2`；ByteDance Seed2.0 `2607.00248v1` + EdgeBench `2607.05155v1`；Mistral Crashtral `2612.04257v1`；Qwen-Audio-3.1-Captioner `2612.14740v1` + Qwen-SVG `2612.15631v1`（12-11 基线）；MiniMax-M4 `2612.11484v1`（非目标清单，12-09 期补录）。
- **重点关注六维**已逐家覆盖：**新架构（MoE / Mamba / Hybrid / Sparse / Loop）**、**训练方法（pre-training / post-training / alignment / RL）**、**Scaling Law / 缩放分析**、**多模态**、**长上下文**、**推理模型 / reasoning**。**不构成投资建议。**
