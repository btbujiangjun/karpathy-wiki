---
title: LLM 技术报告速览 — 2026-12-13
type: synthesis
created: 2026-12-13
updated: 2026-12-13
sources: [export.arxiv.org/api/query, arxiv.org/list/cs.AI/new, arxiv.org/list/cs.CL/new, arxiv.org/list/cs.LG/new, openai.com/news, www.anthropic.com/news, deepmind.google/models/gemini, www.deepseek.com, developer.nvidia.com/blog, www.kimi.com/blog/kimi-k3-1-pro, seed.bytedance.com/en/research, github.com/InternLM, api.github.com/orgs/InternLM/repos, www.zhipuai.cn/zh/research/164, machinelearning.apple.com/research, aws.amazon.com/nova, platform.stepfun.ai/blog/inside-step-5-preview]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, moe, mamba, hybrid-architecture, sparse-attention, loop-transformer, reasoning, long-context, multimodal, native-audio, video-perception, persistent-mode, alignment, rl, open-weights, gpt-6-3, amazon-ergo, daily-digest]
---

# LLM 技术报告速览 — 2026-12-13

> 各公司最新一手 **Tech Report / Technical Report / System Card / Model Card** 索引。
> **核验时间：2026-12-13（周日）**。覆盖目标机构（按给定顺序，共 **19 家**）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun (阶跃星辰)、ByteDance (豆包/Doubao)。
> 上一期基线见 `[[synthesis/2026-12-12/tech-report-digest]]`；与今日 sibling 报告见 `[[synthesis/2026-12-13/arxiv-paper-check]]`、`[[synthesis/2026-12-13/arxiv-daily]]`、`[[synthesis/2026-12-13/arxiv-ai-search]]`。

## 方法与口径（honesty）

- **本环境 `websearch` 不可用**（重试仍 “Web search cancelled”），改用等价 HTTPS 抓取（`webfetch` + `curl`/`urllib`）各公司官网 Newsroom/Research/Blog、模型卡/技术报告页、GitHub 官方组织与 **arXiv**（`/list/{cs.AI,cs.CL,cs.LG}/new` + Export API）核验；Mistral/xAI/Meta 三站今日仍超时，改以 Google News RSS 标题级弱补查，不臆造。
- **arXiv 公告状态（今日实测）**：`/list/cs.AI/new`、`/list/cs.CL/new`、`/list/cs.LG/new` 均仍为 **Friday, 11 December 2026** 公告块（cs.AI Total 403 entries、cs.CL 155、cs.LG 363）——与昨日及今日 sibling arxiv-paper-check 互证（Dec 11–13 submitted = 0 visible 系周末 visibility lag，非无投稿；下一公告预期 **Mon Dec 14**）。arXiv Export API `all:"technical report"` Dec 11→13 窗口查询今日触发 **HTTP 429**（与 12-11/12 期同），故以 `/list/new` 三类未更新 + 官网复核三路互证，不作“周末无投稿”过度断言。
- **本窗口（2026-12-12 → 12-13）结论：目标机构新一手模型技术报告 / 系统卡 / 模型卡 = 0 篇**（周日窗口）。昨日首发 **OpenAI GPT-6.3 Astra（2026-12-11）** 仍为 OpenAI 最新基线（今日 News 页复核：顶部仍 Dec 11 *Introducing GPT-6.3 Astra* + *GPT-6.3 Astra System Card*，无 GPT-6.4 条目）；其余 18 家今日复核无新模型条目（逐家见下）。
- **今日现场复核成功**：**OpenAI News**（最新 Dec 11 GPT-6.3 Astra 两条，其后 Dec 10 分子结构研究文）、**Anthropic Newsroom**（页面日期 December 13, 2026；最新条目仍 Dec 10 风险报告更新、Dec 5 后量子密码联合声明、Dec 4 Scaling laws 研究文——均非模型报告；最新模型仍 Fable/Mythos 5.2，2026-11-09）、**NVIDIA Technical Blog**（Recent 最新仍 Dec 11 零售 Nemotron 部署教程文）、**InternLM GitHub**（`api.github.com/orgs/InternLM/repos` 按 updated 排序：`InternLumina-U2`/`OVO-S-Bench`/`Intern-Decision`/`SpatialASM`/`lmdeploy` 更新 Dec 12——经核 `InternLumina-U2` 为 **2026-10 既有模型**（arXiv:2610.20818，16.9B MoE/~1.4B active、多码本 diffusion 多模态），Dec 12 仅仓库活动，非本窗口新报告，不计新增）、**智谱中文页** `www.zhipuai.cn/zh/research/164`（仍 GLM-5.4，日期标记 2026/11/22，无 GLM-5.5）、**ByteDance Seed 研究页**（标题样本仍 Seed Audio 1.5 / Seedream 5.5 / Seed2.0 / Seedance 2.5，无 Dec 12–13 新条目）、**Kimi K3.1 Pro 博客页**（可达，无新模型）、**DeepSeek 官网**（可达，首页无新模型横幅）、**Apple ML Research Publications 页**（可达，无新 AFM 报告）、**AWS Nova 页**（可达，页面更新时间 2026-12-08，无新 Nova 模型）、**StepFun 平台博客**（Inside Step 5 Preview 仍为既有条目）。
- **抓取失败/未复核（如实标注）**：`mistral.ai/news`、`x.ai/news`、`ai.meta.com/blog` 今日 `urllib` 仍超时（与昨日一致）；Google News RSS `site:mistral.ai/x.ai/ai.meta.com after:2026-12-11` 标题级均无新模型条目（Mistral 仅文档页、xAI 仅训练内容公开摘要、Meta 无命中——弱证据）；`deepmind.google/models/gemini` 今日抓取为轻量页（22KB，仅能确认可达，内容沿用昨日基线 Neon）；`qwen.ai/research`、`www.baichuan-ai.com`（JS 壳，沿用基线未复核）、`z.ai/blog`（404，沿用）、`research.meta.ai` 与 Microsoft Phi 官方页未抓（沿用基线）。
- **区分报告类型**：本页混收 **Technical Report（arXiv/PDF）** 与 **System Card / Model Card / 官方技术博客 / 产品页**，逐条标注；“非 arXiv” 明确说明，不臆造 arXiv ID。
- **参数/训练数据缺失**：厂商未公开者标注“未公开”；指标均为厂商/作者自报；未做独立复现；部分口径不可横比。
- **语言/口径**：正文中文，专有名词/技术术语保留英文（MoE / Mamba / Hybrid / Sparse Attention / KV Cache / Scaling Law / RL / GRPO / CPT / SFT / Loop Transformer / KDA / native audio tokens / persistent mode 等）。每篇结构：**中文标题 + 英文标题 / 发布机构 / 模型名称/系列 / 发布日期 / 核心参数 / 主要创新点 / arXiv-论文链接**。
- **重点关注六维**：① 新架构（MoE / Mamba / Hybrid / Sparse / Loop）；② 训练方法（pre-training / post-training / alignment / RL）；③ Scaling Law / 缩放分析；④ 多模态；⑤ 长上下文；⑥ 推理模型 / reasoning model。**本任务不触发 BM25。不构成投资建议。**

## 本窗口（2026-12-12 → 2026-12-13）：无新首发（周日；arXiv 周末未公告，官网复核无新模型条目）

- **arXiv**：三类 `/list/new` 均仍为 Fri Dec 11 公告块（cs.AI 403 / cs.CL 155 / cs.LG 363 entries），Dec 11 提交尚未公告（周末 lag，与今日 sibling arxiv-paper-check/arxiv-daily/arxiv-ai-search 结论一致：strict 24h = 0 visible 是 visibility lag，Mon Dec 14 公告预期）；Export API 今日 429，未据此断言无投稿。
- **官网**：OpenAI（仍 GPT-6.3 Astra，Dec 11）、Anthropic（仍 Fable/Mythos 5.2 基线，窗口条目为 Dec 10 风险报告/Dec 5 PQC 声明/Dec 4 Scaling laws 研究文）、NVIDIA（最新 Dec 11 教程文）、InternLM GitHub（Dec 12 仓库活动为既有 InternLumina-U2 等工具链/实现仓，非新模型报告）、Zhipu 中文页（仍 GLM-5.4）、Seed/Kimi/DeepSeek/Apple/Nova/StepFun 均无新条目；Mistral/xAI/Meta 超时仅 RSS 弱补查。
- **基线不变**：各家最新一手报告沿用 12-12 期核验结论（OpenAI GPT-6.3 Astra 为当前最新首发，见上期 §本窗口新增 A；Amazon Ergo 基线补录见上期 §B），逐家条目下文均标注“本窗口无新报告”并给出基线参数/创新点/链接。

## 重点关注方向速览（2026-12-13 核验口径；本窗口无新增）

| 方向 | 代表进展（基线沿用，本窗口无新增） |
|---|---|
| **新架构（MoE / Mamba / Hybrid / Sparse / Loop）** | 基线：DeepSeek-V4.1-Flash（CED 非对称 MoE + CSA2 + FP4 KV）；DeepSeek-V4（hybrid CSA+HCA + mHC + Muon）；Qwen4-Max（Gated DeltaNet + Qwen Sparse Attention）；Zhipu GLM-5.4（Loop Transformer 28 层×2）；Mistral Large 4（1T/52B MoE + DSA + YOCO）；Kimi K3（KDA + MLA + DSA）；NVIDIA Nemotron 3.5 Super（hybrid MoE+Mamba）；StepFun Step 5（92 层 narrow-deep + Sparse GQA + Gated SWA）；Amazon Ergo（1.1T/55B MoE）；InternLumina-U2（16.9B MoE/~1.4B active + 8-codebook fully-discrete diffusion，2026-10 既有）。GPT-6.3 Astra 架构未公开。 |
| **训练方法（Pre/Post/Alignment/RL）** | 基线：GPT-6.3 Astra RL reasoning（官方自承新配方减少 prompt-injection 训练数据致模型生成环境抗性回退 82.41% vs 84.67%）；Qwen-Audio-3.1-Captioner CPT→SFT→GRPO multi-head reward；Apple ASR CTC pretrain→SFT→GRPO；Nemotron 3.5 Super 纯 RL（CISPO）；Zhipu GLM-5.4 continued training；Kimi K3.1 joint RL；Mistral Large 4 RL at scale；Anthropic Fable/Mythos 5.2 Constitutional alignment + RSP；DeepSeek-V4.1 SFT+RL+OPD；StepFun Step 5 agent-native data synthesis + long-rollout RL。 |
| **Scaling Law / 缩放分析** | 本窗口无新 Scaling Law 技术报告。基线：ByteDance EdgeBench log-sigmoid、Zhipu GLM-5.4 Loop scaling、Mistral Crashtral crash-sim scaling laws、GLM-5 744B/40B + 28.5T、Kimi K3 sparsity 16/896、MiniMax-M4 算力约束下 scaling、Anthropic Dec 4 pretraining loss curve 研究文（非模型报告）。 |
| **多模态模型** | 基线：GPT-6.3 Astra 原生音频 tokens + 视频运动感知/联合帧编码；Gemini 4（natively multimodal，1M）；Mistral Large 4 + Clipstral + Voxtral Transcribe 3；Qwen4-Max（native vision）；Kimi K3.1（native vision）；DeepSeek-V4.1-Flash（native multimodal）；Meta Muse；Zhipu GLM-5.4；StepFun Step 5；Phi-4-reasoning-vision-15B；Amazon Nova 2；Amazon Ergo（文本/代码智能体定位）；ByteDance Seed 系列；NVIDIA Nemotron 3.5 Embed visual document retrieval；InternLumina-U2（omni-visual 理解+生成+编辑，2026-10 既有）；Qwen-Audio-3.1-Captioner / Qwen-SVG（12-11 基线）。 |
| **长上下文模型** | 本窗口无新增上下文长度记录。基线：1M 常态（Gemini 4 / Mistral Large 4 / Qwen4-Max / Kimi K3 / DeepSeek-V4.1 / GLM-5.4 / Step 5 / Nemotron 3.5 Super / Nova 2 Lite / Muse Ember / Amazon Ergo 1M+128K output）；效率：DeepSeek CSA2 + FP4 KV、GLM-5.4 KV 共享 + 索引复用、Mistral DSA + YOCO、GPT-6.3 Astra 视频联合帧编码压缩。例外：Phi-4-reasoning-vision 16K；FrogNano ~131K。 |
| **推理模型 / Reasoning** | 基线：GPT-6.3 Astra（RL reasoning + Persistent mode 数小时至逾一日，内部数学 67.3%→78.5%、KernelGen 60.8%→76.5% vs max effort）；Anthropic Fable/Mythos 5.2；NVIDIA Nemotron 3.5 Super（纯 RL）；Kimi K3.1 Pro；Mistral Large 4（3 模式）；Zhipu GLM-5.4（Loop thinking）；Gemini 4（4 thinking levels）；Phi-4-reasoning-vision；StepFun Step 5；xAI Grok 4.7；DeepSeek-V4.1（thinking/non-thinking）。 |

## 逐家详情（按给定机构顺序；基线沿用 2026-12-12 期，今日复核无新报告）

### 1. DeepSeek

- **中文/英文标题**：DeepSeek-V4.1-Flash：突破 KV Cache 压缩极限 / DeepSeek-V4：大规模 hybrid MoE + Muon；DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression; DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence
- **发布机构**：DeepSeek（杭州深度求索）
- **模型名称/系列**：DeepSeek V4.1 Flash（`DeepSeek-V4.1-Flash-1017`）；DeepSeek-V4（V4-Pro 1.6T/49B、V4-Flash 284B/13B）
- **发布日期**：V4.1 Flash **2026-09-10**；DeepSeek-V4 arXiv **2026-04-26**。**本窗口无新报告**（官网今日可达复核：无新模型横幅；arXiv Fri 公告块无 DeepSeek 新报告）。
- **核心参数**：552B backbone；multimodal MoE；1M context；384K max output；CED 非对称 MoE（8B prefill / 16B decode）；45T multimodal tokens（V4.1-Flash）；CSA2 + FP4 KV → 890 B/token；训练数据/架构细节见官方 PDF。
- **主要创新点**：CED 非对称 MoE、CSA2 + FP4 KV、SWA Bounded Replay、mHC、Muon、native multimodal、SFT + RL + OPD。
- **链接**：[官方 PDF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)（非 arXiv）；[DeepSeek-V4 arXiv:2606.19348](https://arxiv.org/abs/2606.19348)；[官网](https://www.deepseek.com/)。

### 2. OpenAI

- **中文/英文标题**：发布 GPT-6.3 Astra / Introducing GPT-6.3 Astra；GPT-6.3 Astra 系统卡 / GPT-6.3 Astra System Card；GPT-6.2 in ChatGPT 系统卡（基线）
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.3 Astra（`gpt-6.3-astra`）；GPT-6.2（Astra / Sol / in ChatGPT）（基线）
- **发布日期**：**GPT-6.3 Astra 2026-12-11**（发布页 + 系统卡）；GPT-6.2 in ChatGPT 系统卡 2026-11-23、Astra & Sol 系统卡 2026-11-17（基线）。**本窗口无新报告**（News 页今日复核：顶部仍 Dec 11 GPT-6.3 两条，无 GPT-6.4）。
- **核心参数**：参数量/架构/训练数据**未公开**（系统卡 §1.1 仅称 diverse datasets、经处理过滤；reasoning models 经 RL 训练长 internal chain-of-thought）；定价 $8/$0.40 cached/$40 每百万 tokens（与 6.2 Astra 持平）；ChatGPT Plus/Pro/Business 用量 3× 于 6.2 Astra；API standard/fast 速度各 +25%（厂商口径）；上下文长度未在系统卡显式给出。
- **主要创新点**：原生音视频感知（声音直接 tokens 处理；视频运动感知 + 联合帧编码压缩、可高帧率重访片段）；Persistent mode（Codex + Responses API，数小时至逾一日，内部自报困难数学 67.3%→78.5%、KernelGen 60.8%→76.5% vs max effort）；RL reasoning；Preparedness（Critical cyber、High bio/chem、High AI self-improvement）；多轮 jailbreak 抗性 88.4% vs 80.9%，但 prompt-injection 模型生成环境抗性回退 82.41% vs 84.67%（官方归因新配方减少该类训练数据）；抗蒸馏私有推理提取率 1.25%。
- **链接**：[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)；[GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)（[PDF](https://deploymentsafety.openai.com/gpt-6-3-astra/gpt-6-3-astra.pdf)）；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### 3. Meta AI (LLaMA)

- **中文/英文标题**：Introducing Muse Ember / Muse Wonder / Muse Spark Open；Llama 4
- **发布机构**：Meta AI（Meta Superintelligence Labs）
- **模型名称/系列**：Muse 家族（Muse Ember 2026-11-09、Muse Wonder 2026-10-12、Muse Spark Open 2026-10-15，816B/42B）；Llama 4（Scout ~109B/17B、Maverick ~400B/17B，natively multimodal）
- **发布日期**：见上；Llama 4 2025-04。**本窗口无新报告**。**今日 `ai.meta.com/blog` 仍超时未现场复核**（与昨日一致）；Google News RSS `site:ai.meta.com after:2026-12-11` 无标题命中（弱证据）；`research.meta.ai` 未抓取，11 月 Muse 条目沿用基线。
- **核心参数**：Muse Ember 1M ctx + 512K output；Muse Spark Open 816B/42B；Llama 4 MoE；训练数据/参数细节未公开。
- **主要创新点**：scaling ladder、test-time compute、Active Memory/Focus、Meta Superintelligence Scaling Framework；Llama 4 MoE + natively multimodal。
- **链接**：[Meta AI Blog](https://ai.meta.com/blog/)；[LLaMA](https://ai.meta.com/llama/)；[HF meta-llama](https://huggingface.co/meta-llama)。**非 arXiv；本窗口未抓取一手 PDF。**

### 4. Google DeepMind (Gemini)

- **中文/英文标题**：Introducing Gemini 4 Neon；Gemini 4 Neon Model Card
- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini 4（Argon → Carbon → Hydrogen → Neon / Neon 为最新）
- **发布日期**：**Gemini 4 Neon 2026-11-18**（页面 November 2026）。**本窗口无新模型**（Gemini 页今日仅确认可达（轻量页），沿用昨日基线：Announcements 最新仍 Neon，性能表 Neon AA Index v5.0.1 = 61、Vals Index v2.2 = 70.9%，厂商口径；GPT-6.3 尚未入表不能据轻量抓取断言变化）。
- **核心参数**：参数量**未公开**；large-scale sparse MoE；natively multimodal；**1M unified context**；output 64K sync / 1M background；定价 $3/$15 per M in/out。
- **主要创新点**：sparse MoE、1M 长上下文、多模态输入、RL（多步推理/定理证明）、Frontier Safety Framework、prompt-injection 防护。
- **链接**：[Neon Model Card PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf)；[Safety Report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf)；[Introducing Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon)；[Gemini 模型页](https://deepmind.google/models/gemini/)。**非 arXiv。**

### 5. Anthropic (Claude)

- **中文/英文标题**：Introducing Claude Fable 5.2 and Claude Mythos 5.2；System Card: Claude Fable 5.2 & Claude Mythos 5.2
- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Fable 5.2 / Claude Mythos 5.2
- **发布日期**：**2026-11-09**（系统卡 264 页）。**本窗口无新模型/系统卡**（Newsroom 今日复核，页面日期 December 13, 2026；窗口条目：Dec 10 *Updating the alignment and AI R&D risk assessments…*、Dec 5 后量子密码联合声明、Dec 4 Scaling laws 研究文，均非模型报告）。既有 Haiku 5.5（2026-10-07）、Opus 5.5（2026-09-22）非本期新增。
- **核心参数**：参数量/架构/训练数据**未公开**；定价 $8/M in、$40/M out；长上下文数值系统卡未显式给出。
- **主要创新点**：Constitutional alignment；RSP + Frontier Compliance Framework；dual-use safeguards；distillation defenses（−90%+）；misalignment monitoring。
- **补注（Scaling Law，非模型报告）**：2026-12-04 研究文章 *Measuring model capabilities for pacing the frontier*（Jared Kaplan）公开 Anthropic pretraining loss curve。
- **链接**：[Announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2)；[System Card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)；[News](https://www.anthropic.com/news)。**非 arXiv。**

### 6. Mistral AI

- **中文/英文标题**：Introducing Mistral Large 4；Mistral Large 4 Technical Report；Mistral Crash Dynamics（Crashtral）；Clipstral；Voxtral Transcribe 3 技术深挖
- **发布机构**：Mistral AI
- **模型名称/系列**：Mistral Large 4（1T/52B）、Crashtral（物理仿真，29M/358M/1.5B）、Clipstral（多模态 embedder，1.2B）、Voxtral Transcribe 3（语音转写专项）
- **发布日期**：Large 4 preview **2026-10-06**，技术报告 alphaXiv **2026-11-03**；Crashtral **2026-12-02/03**（`2612.04257v1`）；Clipstral **2026-11-30**；Voxtral Transcribe 3 技术深挖 **2026-12-01**。**本窗口无新 LLM 报告**。**今日 `mistral.ai/news` 仍超时未现场复核**；Google News RSS `site:mistral.ai after:2026-12-11` 标题级仅文档页命中，无新模型标题（弱证据）；arXiv Fri 公告块无 Mistral 新报告。
- **核心参数**：Large 4 **1T total / 52B active**、1M ctx、natively multimodal、NVFP4；Crashtral 1.5B、40k FEA 仿真预训练；Clipstral 1.2B dual-encoder；Voxtral Transcribe 3 支持 50+ 语言转写与 diarization（参数量官方博客未给出）。
- **主要创新点**：DSA + YOCO + LeRoPE + SSMax；RL at scale；multiple-teacher distillation；Crashtral Armadillo multi-scale transformer + geodesic patches；Clipstral contrastive 多模态。
- **链接**：[Mistral Large 4](https://mistral.ai/news/mistral-large-4)；[alphaXiv `2611.mistral-large-4`](https://www.alphaxiv.org/abs/2611.mistral-large-4)；[Crashtral arXiv:2612.04257](https://arxiv.org/abs/2612.04257)；[Clipstral alphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)；[Voxtral Transcribe 3 deep dive](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/)；[Mistral Research](https://mistral.ai/news)。**Large 4/Clipstral 技术报告非 arXiv.org。**

### 7. Qwen (Alibaba)

- **中文/英文标题**：Qwen-Audio-3.1-Captioner 技术报告 / Qwen-Audio-3.1-Captioner Technical Report（基线）；Qwen-SVG：以纯代码表征统一视觉-语言-音频生成 / Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation（基线）；Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and Discovery（基线）
- **发布机构**：Alibaba / Alibaba Cloud（Qwen Team；Captioner 署名 Qwen-Audio Team / Alibaba Token Foundry，SVG 署名 Qwen-Image Team）
- **模型名称/系列**：Qwen-Audio-3.1-Captioner；Qwen-SVG；Qwen4-Max（Qwen4 架构旗舰）
- **发布日期**：Captioner **2026-12-09**（`2612.14740v1`）；Qwen-SVG **2026-12-09**（`2612.15631v1`）；Qwen4-Max **2026-11-16**。**本窗口无新报告**（Fri 公告块无新增 Qwen 目标报告；qwen.ai/research JS 壳未复核，沿用基线）。
- **核心参数**：Captioner 参数量/训练数据**未公开**（BEST-RQ encoder + MoE decoder、60s 窗 interleaved、6.25 audio embeddings/s）；Qwen-SVG 参数量/训练数据**未公开**；Qwen4-Max **2.4T total / 71B active**、native vision、**1M context**、Gated DeltaNet + Qwen Sparse Attention + Gated Residual + N-gram embedding（训练数据未公开，沿用基线）。
- **主要创新点**：Captioner 五键 JSON 稠密 caption + 长音频 interleaved captioning + CPT→SFT→GRPO multi-head reward；Qwen-SVG 以可执行代码统一三模态生成、九任务；Qwen4-Max sparse MoE、1M、native vision、long-horizon agentic。
- **链接**：[Captioner arXiv:2612.14740](https://arxiv.org/abs/2612.14740)；[Qwen-SVG arXiv:2612.15631](https://arxiv.org/abs/2612.15631)；[Qwen-SVG GitHub](https://github.com/QwenLM/Qwen-SVG)；[Alibaba Cloud Qwen4-Max 博客](https://community.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)；[Qwen research](https://qwen.ai/research)。**Qwen4-Max 未发现独立 arXiv 技术报告，不臆造。**

### 8. Yi (01.AI)

- **中文/英文标题**：Yi: Open Foundation Models by 01.AI；Yi-Lightning Technical Report
- **发布机构**：01.AI（零一万物）
- **模型名称/系列**：Yi（6B/34B）+ Yi-Lightning（100B MoE）
- **发布日期**：Yi arXiv **2024-03-07**（`2403.04652v3`）；Yi-Lightning **2024-10-16**（`2412.01253v5`）。**本窗口无新报告**（沿用昨日官网复核结论：企业决策 AI 产品页为主；arXiv Fri 公告块无 Yi 新报告）。
- **核心参数**：Yi 6B/34B；3.1T pretraining tokens；200K 长上下文变体；Yi-Lightning 100B MoE。
- **主要创新点**：数据质量工程、长上下文、多模态扩展、MoE（Yi-Lightning）。
- **链接**：[Yi arXiv:2403.04652](https://arxiv.org/abs/2403.04652)；[Yi-Lightning arXiv:2412.01253](https://arxiv.org/abs/2412.01253)；[01.AI](https://www.01.ai)。

### 9. Baichuan（百川智能）

- **中文/英文标题**：Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making；Baichuan-M2: Beyond the Model: Scaling Medical Capability with a Large Verifier System
- **发布机构**：Baichuan Intelligent Technology
- **模型名称/系列**：Baichuan-M3-235B；Baichuan-M2-32B；Baichuan-Omni-1.5
- **发布日期**：M3 **2026-02-06**（`2602.06570v1`）；M2 **2025-09**（`2509.02208v1`）。**本窗口无新报告**；官网 JS 壳未复核，沿用基线；arXiv Fri 公告块无百川智能新报告。
- **核心参数**：M3 235B；M2 32B（Qwen2.5-32B 基座）；Apache 2.0；训练数据未公开。
- **主要创新点**：Fact-Aware RL、Large Verifier System、multi-stage RL、临床推理、adaptive hallucination suppression。
- **链接**：[Baichuan-M3 arXiv:2602.06570](https://arxiv.org/abs/2602.06570)；[M2 arXiv:2509.02208](https://arxiv.org/abs/2509.02208)；[GitHub baichuan-inc](https://github.com/baichuan-inc)。

### 10. Microsoft (Phi)

- **中文/英文标题**：Phi-4-Reasoning-Vision-15B；Phi-4-reasoning-vision-15B Technical Report；FrogNano-4B；Phi-4 Technical Report
- **发布机构**：Microsoft（Microsoft Research / Foundry）
- **模型名称/系列**：Phi-4-Reasoning-Vision-15B；FrogNano-4B-2609；Fara-7B；Phi-4
- **发布日期**：Phi-4-RV **2026-03-04**（TR `2603.03975v1`）；FrogNano **2026-09-22**（TR `aka.ms/frognano-tech-report`）；Phi-4 **2024-12-12**（`2412.08905v1`）；Fara-7B **2025-11-24**（`2511.19663v1`）。**本窗口无新报告**（Microsoft Phi 官方页未抓，沿用基线；arXiv Fri 公告块无 Microsoft Phi 新报告）。
- **核心参数**：Phi-4-RV **15B**；**16,384-token context**；Phi-4-Reasoning backbone + SigLIP-2 mid-fusion；FrogNano ~4B、~131K、hybrid Gated DeltaNet/gated-attention；训练数据未公开。
- **主要创新点**：multimodal reasoning（think/nothink）、GUI grounding/computer-use、FrogNano RL（TaskPilot + executable rewards）。
- **链接**：[Phi-4-RV arXiv:2603.03975](https://arxiv.org/abs/2603.03975)；[HF 卡](https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B)；[FrogNano TR](https://aka.ms/frognano-tech-report)；[Phi-4 arXiv:2412.08905](https://arxiv.org/abs/2412.08905)。**注：HF 卡仍标 “Paper 2511.19663”，但该 arXiv ID 实际是 Fara-7B，不是 Phi-4-reasoning-vision；官方 TR 为 `2603.03975`（沿用 wiki 纠正）。**

### 11. Apple

- **中文/英文标题**：如何训练前沿 LLM-based ASR 模型 / How to Train a Frontier LLM-based ASR Model（基线）；Apple Intelligence Foundation Language Models Tech Report 2025；Introducing Siri AI
- **发布机构**：Apple
- **模型名称/系列**：LLM-based ASR 系统（~1B 级）；AFM（~3B on-device + server PT-MoE）；AFM 3 / Siri AI（产品口径）
- **发布日期**：ASR 论文 **2026-12-10**（`2612.15931v1`，基线）；AFM Tech Report 2025 **July 2025**（`2507.13575v3`）。**本窗口无新 AFM 技术报告/系统卡**（ML Research Publications 页今日可达复核：无新 AFM 报告条目）。
- **核心参数**：ASR 系统 **~1B 参数级**、训练数据未公开（摘要级）；AFM on-device ~3B、server PT-MoE、KV-cache sharing + 2-bit QAT（训练数据未公开，沿用基线）。
- **主要创新点**：ASR 论文 CTC pretraining → SFT（adapter+LM decoder）→ GRPO RL 三阶段 + 逐阶段 ablation，自报 1B 级 English ASR SoTA；AFM PT-MoE、KV-cache sharing、2-bit QAT、Private Cloud Compute、SFT + async RL。
- **链接**：[ASR arXiv:2612.15931](https://arxiv.org/abs/2612.15931)；[AFM Tech Report 2025](https://machinelearning.apple.com/research/apple-foundation-models-tech-report-2025)；[arXiv:2507.13575](https://arxiv.org/abs/2507.13575)；[Apple ML Research](https://machinelearning.apple.com/research)。

### 12. NVIDIA

- **中文/英文标题**：Nemotron 3.5 Embed and Rerank：面向多模态与多语言检索的开放 SOTA 模型；What RL on Expert-Built Tasks Teaches Nemotron 3.5 Super；Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents（博客）
- **发布机构**：NVIDIA
- **模型名称/系列**：Nemotron 3.5 Embed / Rerank（8B、1B）；Nemotron 3.5 Super（120B/12B）；Nemotron 3.5 Super VL；Nemotron 3.5 Bolt；Nemotron-Labs-Sigma
- **发布日期**：**Nemotron 3.5 Embed and Rerank 2026-12-01**（`2612.02850v1`）；Nemotron 3.5 Super **2026-11-17**（`2611.22161v1`）；Super VL 后训练博客 **2026-11-30**。**本窗口无新模型技术报告**（Technical Blog 今日复核：最新仍 Dec 11，其后 Dec 10/09 均为非 Tech Report 条目）。
- **核心参数**：Embed/Rerank **8B 与 1B**、open-weight、multilingual text + visual document retrieval + reranking，上下文/训练数据未在摘要给出；Nemotron 3.5 Super **120B total / 12B active**、hybrid MoE+Mamba、1M ctx、NVFP4、纯 RL（CISPO）。
- **主要创新点**：**Embed/Rerank**：document-image 扩展且保留文本 embedding、retrieval-aware pruning + distillation、pointwise rerank；**Super**：hybrid MoE+Mamba、纯 RL 后训练（无 SFT）、RL scaling 单调提升。
- **链接**：[Nemotron 3.5 Embed and Rerank arXiv:2612.02850](https://arxiv.org/abs/2612.02850)；[Nemotron 3.5 Super arXiv:2611.22161](https://arxiv.org/abs/2611.22161)；[Super VL post-train blog](https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/)；[NVIDIA Technical Blog](https://developer.nvidia.com/blog)；[HF NVIDIA](https://huggingface.co/nvidia)。

### 13. xAI (Grok)

- **中文/英文标题**：Introducing Grok 4.7
- **发布机构**：xAI（SpaceX Super Intelligence LLC）
- **模型名称/系列**：Grok 4.7
- **发布日期**：**2026-09-21**。**本窗口无新报告**。**今日 `x.ai/news` 仍超时未现场复核**（与昨日一致）；Google News RSS `site:x.ai after:2026-12-11` 仅训练内容公开摘要命中，无新模型标题（弱证据）。
- **核心参数**：参数量**未公开**；2× faster at half price（$2/M in、$6/M out）；CursorBench 4.0 46.3%；DeepSWE v1.1 71.0%；训练数据未公开。
- **主要创新点**：更长 RL、multi-hour terminal tasks、长上下文管理、self-verification。
- **链接**：[x.ai/news](https://x.ai/news)；[Grok 4.7](https://x.ai/news/grok-4-7)。**非 arXiv。**

### 14. Amazon (Amazon Nova)【含 Ergo 基线补录】

- **中文/英文标题**：Amazon Nova 2；Nova Act；Nova Forge；Amazon Ergo：快速低成本前沿开放权重模型 / Amazon Ergo: Fast, Cost-Effective Frontier Open Weight Model（基线补录，12-12 期）
- **发布机构**：Amazon Web Services (AWS)
- **模型名称/系列**：Nova 2 Lite / Nova 2 Sonic / Nova 2.5 Sonic；Nova Act；Nova Forge；Amazon Ergo（独立开放权重线）
- **发布日期**：Nova 2 **2025-12-02**（AWS 博客口径）；Ergo **2026-12-02 前后（re:Invent 2026）**。**本窗口无新模型**（Nova 页今日可达：页面更新时间 2026-12-08，无 Dec 12–13 新条目）。
- **核心参数**：Nova 参数量**未披露**；Nova 2 Lite 1M ctx + extended thinking；Nova 2 Sonic speech-to-speech；多模态 text+image+video+speech。Ergo：**1.1T total / 55B active MoE transformer、1M ctx、128K max output**，定价 $1/$0.03 cached/$3 每百万 tokens，训练数据未公开。
- **主要创新点**：Nova 线 speech-to-speech、1M、extended thinking、computer-use agents（Nova Act）、build-your-own frontier（Nova Forge）；Ergo 线 MoE + 1M + 开放权重（HF 权重、Bedrock/SageMaker 托管、Open Weight License，定位 coding agents）。
- **链接**：[Amazon Nova](https://aws.amazon.com/nova/)；[Nova Models](https://aws.amazon.com/nova/models/)；[Amazon Ergo](https://aws.amazon.com/products/ergo/)。**均非 arXiv；无独立 Tech Report，细节见官方 Service Card。**

### 15. Zhipu AI (GLM / ChatGLM)

- **中文/英文标题**：GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜；GLM-5.4: Toward Generalized Coding with Our First Loop Transformer
- **发布机构**：Zhipu AI（Z.AI / 智谱）
- **模型名称/系列**：GLM-5.4（Loop Transformer，~750B 基座）；GLM-5.3；GLM-5
- **发布日期**：**GLM-5.4 2026-11-22**。**本窗口无新报告**（今日 `www.zhipuai.cn/zh/research/164` 复核可达，仍 GLM-5.4 主体、日期标记 2026/11/22，无 GLM-5.5 条目；`z.ai/blog` 404 沿用）。
- **核心参数**：~750B 基座；loop 28 层×2；1M ctx + 128K output；continued training（非 from-scratch）；整体训练计算量 +~10%。
- **主要创新点**：Loop Transformer、gated progressive updates、KV 全局共享 + 滑窗、稀疏索引复用、Scaling Correctness。
- **链接**：[GLM-5.4 官方](https://www.zhipuai.cn/zh/research/164)；[Mistral Cloud 上线文](https://mistral.ai/news/glm-5-4/)；[GLM-5 arXiv:2602.15763](https://arxiv.org/abs/2602.15763)。**GLM-5.4 非 arXiv。**

### 16. InternLM (Shanghai AI Lab)

- **中文/英文标题**：Sage S2.1 Flash Technical Report；InternLumina-U2：多码本 Diffusion 大语言模型 / Intern Lumina U2: A Multi-Codebook Diffusion Large Language Model for Omni-Visual Understanding and Image Generation and Editing（2026-10 既有，今日仅仓库活动复核，非新增）
- **发布机构**：Shanghai AI Laboratory（书生 / InternLM）
- **模型名称/系列**：InternLM Sage（Sage S2.1 Flash，320B MoE；Sage SciPerception）；InternLumina-U2（16.9B MoE）
- **发布日期**：Sage **2026-11-16**（`2611.21072v2`）；InternLumina-U2 **2026-08/10**（仓库 created 2026-09-01、权重发布 2026-10，TR `2610.20818`）。**本窗口无新模型报告**（GitHub org API 今日复核：Dec 12 更新的 `InternLumina-U2`/`OVO-S-Bench`/`Intern-Decision`/`SpatialASM`/`lmdeploy` 均为既有模型实现/基准/工具链仓库活动，无新 Tech Report）。
- **核心参数**：Sage 320B MoE、MIT 开放权重、训练数据未公开；InternLumina-U2 **16.9B MoE / ~1.4B active**、8-codebook fully-discrete visual representation（AToken）、训练数据未公开（README/摘要级，本期未逐项复核参数表）。
- **主要创新点**：Sage verifiable-environment post-training、agentic 后训练、SciPerception（>10 类科学输入）；U2 单模型统一语言/图像/视频/3D 理解与生成编辑、输入侧 8-codebook embedding 拼接投影、输出侧 spatial-parallel + codebook-depth autoregressive。
- **链接**：[Sage arXiv:2611.21072](https://arxiv.org/abs/2611.21072)；[InternLumina-U2 arXiv:2610.20818](https://arxiv.org/abs/2610.20818)；[InternLumina-U2 GitHub](https://github.com/InternLM/InternLumina-U2)；[GitHub InternLM](https://github.com/InternLM)；[HF internlm](https://huggingface.co/internlm)。

### 17. Moonshot AI (Kimi)

- **中文/英文标题**：Kimi K3.1 Pro；Kimi K3 技术报告
- **发布机构**：Moonshot AI
- **模型名称/系列**：Kimi K3.1 Pro / K3.1 Pro Highspeed；Kimi K3
- **发布日期**：K3.1 Pro **2026-10-24**；K3 **2026-07-16**。**本窗口无新报告**（Kimi 官方博客今日可达复核：仍 K3.1 Pro 页，无新模型条目）。
- **核心参数**：K3.1 Pro ~3T-class（post-trained version of K3，substantially larger post-training compute）；native vision；**1M ctx**；训练数据未公开。
- **主要创新点**：KDA + MLA + DSA（K3 基座）、Stable LatentMoE 16/896、joint RL across hundreds of domains、long-horizon agentic；K3.1 Pro 针对 factual accuracy（Hallu Bench claim-level 23.4%→8.3%，自报）与 cyber 数据移除（自报）。
- **链接**：[Kimi K3.1 Pro](https://www.kimi.com/blog/kimi-k3-1-pro)；[Kimi K3](https://www.kimi.com/blog/kimi-k3)；[GitHub MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3)。

### 18. StepFun（阶跃星辰）

- **中文/英文标题**：Step 5 Preview；Inside Step 5 Preview
- **发布机构**：StepFun
- **模型名称/系列**：Step 5（600B/27B）；StepAudio 3 家族
- **发布日期**：Step 5 Preview（官方页/repo；GitHub updated 2026-11-09）。**本窗口无新报告**（平台博客今日可达，仍既有 Inside Step 5 Preview 条目，无新文）。
- **核心参数**：600B total / 27B active sparse MoE；92 层 narrow-deep；1M ctx in+out；Sparse GQA（B=8、k=4096）；Gated Sliding Window + sparse full attention（3:1）；MTP；训练数据未公开。
- **主要创新点**：agent-native data synthesis、RL for long rollouts、Sparse GQA（降 indexer 成本 8×）、1M、MTP、FP32 hidden state / FP32 RMSNorm scale / fine-grained gradient clamp 的训练稳定性方案、bitwise train–inference alignment。
- **链接**：[Step 5 Preview](https://www.stepfun.com/step-5-preview)；[Inside Step 5 Preview](https://platform.stepfun.ai/blog/inside-step-5-preview)；[GitHub stepfun-ai/Step-5-Preview](https://github.com/stepfun-ai/Step-5-Preview)。**非 arXiv。**

### 19. ByteDance（豆包 / Doubao）

- **中文/英文标题**：Seed2.0 Model Card: Towards Intelligence Frontier for Real-World Complexity；EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments；Introducing Seed Audio 1.5
- **发布机构**：ByteDance Seed（豆包 / Doubao）
- **模型名称/系列**：Seed2.0 / Seed2.1；SeedRealtime；Seedream 5.5；Seedance 2.5；Seed Audio 1.0 / 1.5；Seed3D
- **发布日期**：Seed2.0 **2026-06-30**（`2607.00248v1`）；EdgeBench **2026-07-07**（`2607.05155v1`）；Seedream 5.5 **2026-11-09**；**Seed Audio 1.5 2026-11-30**（博客）。**本窗口无新 LLM 技术报告**（Seed 研究页今日复核：标题样本仍 Seed Audio 1.5 / Seedream 5.5 / SeedRealtime / Seedance 2.5 / Seed2.0 / Seed3D 2.0，无 Dec 12–13 新条目）。
- **核心参数**：Seed2.0 参数量**未公开**；Seed Audio 1.5：最长 6 分钟音频生成、多轨分离；训练数据未公开。
- **主要创新点**：real-world environment learning（EdgeBench log-sigmoid scaling law，R²=0.998）、多模态生成（Seedream/Seedance/Seed Audio）、SeedRealtime 全双工。
- **链接**：[Seed2.0 arXiv:2607.00248](https://arxiv.org/abs/2607.00248)；[EdgeBench arXiv:2607.05155](https://arxiv.org/abs/2607.05155)；[ByteDance Seed](https://seed.bytedance.com/en/research)。**Seed Audio 1.5 为官方博客，非技术报告。**

---

## 标记说明（限制与口径）

- **参数/训练数据缺失**：OpenAI GPT-6.3 Astra（参数量/架构/训练数据/上下文均未公开）、Anthropic Fable/Mythos 5.2、Gemini 4、Apple AFM、Qwen4-Max（训练数据）、Kimi K3.1、Mistral Large 4（训练数据总量）、Amazon Nova 2 / Ergo（训练数据量未公开）、xAI Grok 4.7、Meta Muse/LLaMA 4、StepFun Step 5（训练数据）、ByteDance Seed2.0、InternLM Sage（训练数据）、InternLumina-U2（参数表本期摘要级）、NVIDIA Nemotron 3.5 Embed/Rerank（训练数据与上下文）、Qwen-Audio-3.1-Captioner 与 Qwen-SVG（参数量/训练数据量/上下文长度均未公开）、Apple ASR（训练数据量未在摘要给出）等**参数量/训练数据量多为厂商自报或未公开**。**指标均为厂商/作者自报；未独立复现；部分口径不可横比。**
- **本窗口结论（目标 19 家）**：**新一手报告 0 篇**（2026-12-12 → 13，周日窗口）。依据：arXiv `/list/new` 三类仍为 Fri Dec 11 公告块（cs.AI 403 / cs.CL 155 / cs.LG 363 entries，Dec 11 提交午夜后未公告，与今日 sibling 三报告互证，Mon Dec 14 公告预期）；Export API 今日 429 不作无投稿断言；OpenAI/Anthropic/NVIDIA/InternLM GitHub API/智谱中文页/Seed/Kimi/DeepSeek/Apple/Nova/StepFun 官网今日现场复核无新模型条目，Mistral/xAI/Meta 超时仅 RSS 弱补查。**GPT-6.3 Astra（昨日首发）仍为最新一手系统卡基线。**
- **无 arXiv technical report 的机构/模型**：OpenAI（系统卡 PDF）、Anthropic（系统卡 PDF）、Google Gemini 4（Model Card + Safety Report）、Apple AFM（Tech Report 2025 有 arXiv，ASR 为研究论文）、Qwen4-Max（社区博客；Captioner/SVG 为 arXiv）、Meta Muse（eval report/model card）、xAI Grok 4.7（官方页）、Amazon Nova 2 / Ergo（AWS 博客/产品页）、Zhipu GLM-5.4（官方 blog）、Kimi K3.1（博客 + GitHub PDF）、StepFun Step 5（官方 blog + GitHub）、ByteDance Seed 生成模型（官方 blog）、DeepSeek V4.1-Flash（官方 PDF）、Mistral Large 4/Clipstral（alphaXiv）。
- **有 arXiv 一手技术报告（基线沿用）**：DeepSeek-V4 `2606.19348v1`；NVIDIA Nemotron Super `2611.22161v1` + Embed/Rerank `2612.02850v1`；InternLM Sage `2611.21072v2` + InternLumina-U2 `2610.20818`；Yi `2403.04652v3` + Yi-Lightning `2412.01253v5`；Baichuan-M3 `2602.06570v1` + M2 `2509.02208v1`；Microsoft Phi-4 `2412.08905v1` + Phi-4-reasoning-vision `2603.03975v1` + Fara-7B `2511.19663v1`；Apple AFM `2507.13575v3` + ASR `2612.15931v1`；GLM-5 `2602.15763v2`；ByteDance Seed2.0 `2607.00248v1` + EdgeBench `2607.05155v1`；Mistral Crashtral `2612.04257v1`；Qwen-Audio-3.1-Captioner `2612.14740v1` + Qwen-SVG `2612.15631v1`。
- **重点关注六维**已逐家覆盖：**新架构（MoE / Mamba / Hybrid / Sparse / Loop）**、**训练方法（pre-training / post-training / alignment / RL）**、**Scaling Law / 缩放分析**、**多模态**、**长上下文**、**推理模型 / reasoning**。**不构成投资建议。**
