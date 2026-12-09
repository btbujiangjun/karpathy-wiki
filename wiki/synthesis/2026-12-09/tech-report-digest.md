---
title: LLM 技术报告速览 — 2026-12-09
type: synthesis
created: 2026-12-09
updated: 2026-12-09
sources: [export.arxiv.org/api/query, openai.com/news, www.anthropic.com/news, deepmind.google/models/gemini, www.deepseek.com, ai.meta.com/blog, mistral.ai/news, machinelearning.apple.com/research, aws.amazon.com/nova, www.kimi.ai/blog, seed.bytedance.com/en/research, github.com/InternLM, x.ai/news, www.01.ai, platform.stepfun.ai/blog/inside-step-5-preview, developer.nvidia.com/blog, arxiv.org/abs/2612.11484, arxiv.org/abs/2612.11463, arxiv.org/abs/2612.01575]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, moe, mamba, hybrid-architecture, sparse-attention, loop-transformer, reasoning, long-context, multimodal, scaling-law, alignment, rl, open-weights, daily-digest]
---

# LLM 技术报告速览 — 2026-12-09

> 各公司最新一手 **Tech Report / Technical Report / System Card / Model Card** 索引。
> **核验时间：2026-12-09**。覆盖目标机构（按给定顺序，共 **19 家**）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun (阶跃星辰)、ByteDance (豆包/Doubao)。
> 上一期基线见 `[[synthesis/2026-12-08/tech-report-digest]]`；与今日同产出的 sibling 报告见 `[[synthesis/2026-12-09/arxiv-paper-check]]`、`[[synthesis/2026-12-09/arxiv-ai-search]]`、`[[synthesis/2026-12-09/conference-digest]]`。

## 方法与口径（honesty）

- **本环境 `websearch` 不可用**（四次查询均返回 “Web search cancelled”），改用**等价 HTTPS 抓取**（`webfetch` + `curl`）各公司官网、官方 Newsroom/Research/Blog 页、模型卡/技术报告页、GitHub 官方组织仓库与 **arXiv**（`export.arxiv.org/api/query` Atom API）核验。
- **本窗口扫描（2026-12-09 实际执行）**：arXiv `submittedDate` + `cat:cs.AI` 计数 — **Dec 6 = 106、Dec 7 = 294、Dec 8 = 21、Dec 9 = 0**（核验时点约 02:40Z，Dec 9 当日批次尚未可见，属 visibility lag，不作“无投稿”断言）；sanity Dec 4 = 229。Dec 8 全批次逐条筛查：`cs.AI` 21 条 + `cs.CL` 6 条 + `cs.LG` 20 条标题，**无任一目标机构技术报告**（最新 `2612.12374` GeoCodeBench，03:10Z）。
- **技术报告关键词窗口（Dec 5 → 9）**：`all:"technical report"` = **19 条**（Dec 6/7 批次为主），逐条筛查后**无目标清单旗舰 LLM 技术报告**；`all:"system card"` = **0**；`all:"model card"` = **2**（MedGemma 2 独立审计 `2612.12130`、Relay-Router `2612.10269`，均非目标机构一手报告）。Dec 1 → 5 关键词 40 条已筛，唯一相关仍为已基线收录的 NVIDIA Nemotron 3.5 Embed and Rerank（`2612.02850`，Dec 1）。
- **机构名 sweep（Dec 1 → 9）**：标题含模型名查询（DeepSeek/Qwen/Gemini/Claude/Llama/Nemotron/Grok/Kimi/Mistral/GLM/InternLM/Phi/Nova）81 条多为 “Step/Phi” 同形噪声与第三方引用；`all:"ByteDance"` = 3 条（Contract-Guided Agent `2612.10222` Dec 7，已由 conference-digest 覆盖；Distillation case study `2612.11833` Dec 5 第三方；OpenEmbed `2612.02432` Dec 1 非 Seed 旗舰报告）；`all:"Baichuan"` = 1 条实为 MiniMax-M4（作者名 Baichuan Zhou 触发）；`all:"01.AI"` = 0。
- **本窗口（2026-12-08 → 12-09）结论：19 家目标机构未发现新增的一手 Technical Report / System Card / Model Card。** 各官网现场复核结果见下；未复核项逐条标注。
- **补录（Dec 6/7 批次今可见）**：昨日 12-08 期结论基于当时不可见的 Dec 6/7 批次；今日该批次可见后复扫，**补录 MiniMax-M4 技术报告（arXiv `2612.11484`，2026-12-07）**——MiniMax **不在**目标清单内，作为补充条目单列（见 §补录），不混入 19 家逐家结论。其余 Dec 6/7 技术报告关键词命中（CausalViT `2612.11463`、OmniDeBERTa `2612.11176`、TianMu-Video `2612.10308`、Omni2Vec `2612.09747`、Causilo 1.5 `2612.08668` 等）经筛查：CausalViT 为 KDA 混合视觉编码器技术报告（Comments 自标 Technical report），但 arXiv abs 页**无机构署名**，不归属任何目标机构；其余非目标机构/非 LLM 旗舰，不收。
- **本日现场复核成功（2026-12-09）**：**OpenAI News**（最新两条 Dec 8：漏洞协调响应、Millennium 合作，均非模型发布；最新模型仍 GPT-6.2）、**Anthropic Newsroom**（页面日期 December 9, 2026；最新模型仍 Fable/Mythos 5.2，2026-11-09；Dec 4 Scaling laws 研究文、Dec 5 密码学联合声明非模型报告）、**Google DeepMind Gemini 页**（Announcements 最新仍 Gemini 4 Neon，November 2026）、**DeepSeek 官网**（首页仍 V4.1-Flash-1017 + API 网页搜索/抓取）、**Meta AI Blog**（可达，最新可见条目仍 2026-07-27，11 月 Muse 条目沿用基线）、**Mistral 官网 Blog**（最新研究文仍 Crash Dynamics，Dec 3；Dec 2 另有 GLM-5.4 上线 Mistral Cloud、Dec 1 Voxtral Transcribe 3 技术深挖，均见逐家条）、**Apple ML Research**（近刊为常规研究论文，无新 AFM 技术报告）、**Amazon Nova 页**（What's new 仍为 Nova Act GA / Nova Forge / Nova 2 Lite / Nova 2 Sonic）、**Kimi Research 页**（最新仍 K3.1 Pro，2026-10-24）、**ByteDance Seed 研究页**（博客最新仍 Seed Audio 1.5，Nov 30；公开论文最新 Recycler，Oct 25）、**InternLM GitHub**（`xtuner` / `lmdeploy` / `Sage-SciPerception` 更新 Dec 8，`InternBootcamp` Dec 7，`Sage-Evolve` Dec 3，均为工具链/框架仓库）、**xAI News**（最新模型仍 Grok 4.7，2026-09-21）、**01.AI**（企业产品页；模型时间线最近仍 2024.10 Yi-Lightning）、**StepFun 平台博客**（“Inside Step 5 Preview” 复核成功，文章日期 Oct 15, 2026，无新文）、**NVIDIA Technical Blog**（curl 可读正文：最新 arXiv 技术报告仍为 Embed and Rerank，Dec 1；Super VL 后训练博客 Nov 30 见逐家条）。
- **抓取失败/未能现场复核（如实标注，不臆造；沿用 2026-12-08 基线 + 官方链接）**：`z.ai/blog`（**404**，今日 curl 复核仍 404；但 `www.zhipuai.cn/zh/research/164` GLM-5.4 页今日 curl 200 可达，见逐家条）、`qwen.ai/research`（今日 curl 200 / 88,880 bytes，但内容为 JS/SEO 壳不可读，**未复核**）、`www.baichuan-ai.com`（今日 curl 200 / 13,787 bytes JS 壳，**未复核**）、`research.meta.ai`（未抓）、Microsoft Phi 官方页（今日未抓；HF 卡 curl 200 仅确认 15B 描述）。
- **区分报告类型**：本页混收 **Technical Report（arXiv/PDF）** 与 **System Card / Model Card / 官方技术博客**，逐条标注；“非 arXiv” 明确说明，不臆造 arXiv ID。
- **参数/训练数据缺失**：厂商未公开者标注“未公开”；指标均为厂商自报；未做独立复现/未读全文逐数核验；部分口径不可横比。
- **语言/口径**：正文中文，专有名词/技术术语保留英文（MoE / Mamba / Hybrid / Sparse Attention / KV Cache / Scaling Law / RL / MOPD / MSA2 / Loop Transformer / KDA 等）。每篇结构：**中文标题 + 英文标题 / 发布机构 / 模型名称/系列 / 发布日期 / 核心参数 / 主要创新点 / arXiv-论文链接**。
- **重点关注六维**：① 新架构（MoE / Mamba / Hybrid / Sparse / Loop）；② 训练方法（pre-training / post-training / alignment / RL）；③ Scaling Law / 缩放分析；④ 多模态；⑤ 长上下文；⑥ 推理模型 / reasoning model。**本任务不触发 BM25。不构成投资建议。**

## 本窗口（2026-12-08 → 2026-12-09）：目标机构无新一手模型技术报告

- **arXiv**：Dec 8 批次（`cs.AI` 21 / `cs.CL` 6 / `cs.LG` 20）逐条筛查无目标机构技术报告；`system card` 关键词 Dec 5 → 9 = 0；Dec 9 当日计数为 0 系核验时点（02:40Z）不可见所致。与 sibling `[[synthesis/2026-12-09/arxiv-paper-check]]` 的“Dec 8 批次今可见、最新 `2612.12374`”一致。
- > ⚠️ CONTRADICTION: `[[synthesis/2026-12-08/tech-report-digest]]` 称 “`cs.AI` Dec6–8 = 0、技术报告关键词 = 0”；今日复查为 **Dec6 = 106、Dec7 = 294、Dec8 = 21**，Dec 5 → 9 技术报告关键词 = **19**。差异原因为 arXiv visibility lag（Dec 6/7 批次在 12-08 核验时不可见，今日 sibling 报告已作同口径更正）；据此补录 MiniMax-M4（`2612.11484`）。昨日“窗口内无新一手模型报告”的**结论本身经今日全批次复扫仍成立**（19 家目标机构），但其计数依据已更正。
- **官方页面**：OpenAI / Anthropic / Google DeepMind / DeepSeek / Meta（blog）/ Mistral / Apple / AWS Nova / Kimi / ByteDance Seed / xAI / 01.AI / StepFun / InternLM / NVIDIA Blog 均未显示新模型、系统卡或技术报告；OpenAI Dec 8 两条（漏洞响应、Millennium 合作）、Anthropic Dec 4 Scaling laws 研究文、InternLM Dec 8 工具链更新均**非模型技术报告**，仅作事件记录。
- **未复核项**：Zhipu 英文博客（404；中文 GLM-5.4 页已复核可达）、Qwen（JS/SEO 壳）、Baichuan（JS 壳）、Meta research blog、Microsoft Phi 官方页。上述条目内容来自 2026-12-08 基线，链接保留，今日状态除智谱中文页外不作断言。

## 补录（非目标清单）：MiniMax-M4 技术报告（Dec 6/7 批次今可见后补收）

- **中文/英文标题**：MiniMax-M4：在算力约束下扩展模型智能 / MiniMax-M4: Scaling Model Intelligence Under Compute Constraints
- **发布机构**：MiniMax（作者署名含集体作者 “MiniMax”，arXiv abs 页核验）
- **模型名称/系列**：MiniMax-M4（open-weight，natively multimodal MoE）
- **发布日期**：**2026-12-07**（arXiv `2612.11484v1`，cs.AI）。昨日 12-08 期因 Dec 6/7 批次不可见漏收，本期补录；MiniMax 不在任务给定的 19/20 家目标清单内，单列于此，不计入逐家结论。
- **核心参数**：**2.74T total parameters / 66B active per token / 1M-token context window**（摘要口径）；训练数据量摘要未给出，标注**未公开（摘要级）**。
- **主要创新点**：hardware-aware 模型-系统 co-design 推高训练/推理利用率至 hardware power wall；**MiniMax Sparse Attention 2（MSA2）+ MFlashKV** 使 runtime KV cache 可直卸载至 SSD 且不损延迟；RL 采用 **scale-out-then-scale-in** 策略（多集群并行训练领域专家模型 → multi-teacher on-policy distillation，MOPD，整合为统一模型）；自报在 Ascend 950DT 上吞吐/延迟优于多款在 GB300 上运行的较小 open-weight 模型（厂商口径，未独立复现）。
- **链接**：[arXiv:2612.11484](https://arxiv.org/abs/2612.11484)。关联工作 [[synthesis/2026-12-07/arxiv-daily]]（MSA2）、[[synthesis/2026-12-09/arxiv-ai-search]]（MFlashKV）已分别收录。

## 重点关注方向速览（2026-12-09 核验口径）

| 方向 | 代表进展（本日核验口径） |
|---|---|
| **新架构（MoE / Mamba / Hybrid / Sparse / Loop）** | 本窗口目标机构无新 LLM 架构报告。补录（非目标清单）：MiniMax-M4（MoE + MSA2 Sparse Attention）。基线：DeepSeek-V4.1-Flash（CED 非对称 MoE + CSA2 + FP4 KV）；DeepSeek-V4（hybrid CSA+HCA + mHC + Muon）；Qwen4-Max（Gated DeltaNet + Qwen Sparse Attention）；Zhipu GLM-5.4（Loop Transformer 28 层×2）；Mistral Large 4（1T/52B MoE + DSA + YOCO）；Kimi K3（KDA + MLA + DSA）；NVIDIA Nemotron 3.5 Super（hybrid MoE+Mamba）；StepFun Step 5（92 层 narrow-deep + Sparse GQA + Gated SWA）。 |
| **训练方法（Pre/Post/Alignment/RL）** | 本窗口目标机构无新 LLM 训练报告。补录：MiniMax-M4 的 scale-out-then-scale-in RL + MOPD 多教师 on-policy distillation。基线：Nemotron 3.5 Super 纯 RL（CISPO）；Zhipu GLM-5.4 continued training；Kimi K3.1 joint RL（hundreds of domains）；Mistral Large 4 RL at scale；OpenAI GPT-6.2 RL reasoning；Anthropic Fable/Mythos 5.2 Constitutional alignment + RSP；DeepSeek-V4.1 SFT+RL+OPD；StepFun Step 5 agent-native data synthesis + long-rollout RL（bitwise train–inference alignment）。 |
| **Scaling Law / 缩放分析** | 本窗口无新 Scaling Law 技术报告。相关事件（非模型报告）：Anthropic 研究博客 2026-12-04 *Measuring model capabilities for pacing the frontier*（pretraining loss curve）。基线：ByteDance EdgeBench log-sigmoid、Zhipu GLM-5.4 Loop scaling、Mistral Crashtral crash-sim scaling laws、GLM-5 744B/40B + 28.5T、Kimi K3 sparsity 16/896、MiniMax-M4 算力约束下 scaling（补录条）。 |
| **多模态模型** | 本窗口目标机构无新多模态 LLM 报告。基线：Gemini 4（natively multimodal，1M）；Mistral Large 4 + Clipstral + Voxtral Transcribe 3（Dec 1 技术深挖，语音转写专项）；Qwen4-Max（native vision）；Kimi K3.1（native vision）；DeepSeek-V4.1-Flash（native multimodal）；MiniMax-M4（natively multimodal，补录）；Meta Muse；Zhipu GLM-5.4；StepFun Step 5；Phi-4-reasoning-vision-15B；Amazon Nova 2；ByteDance Seed 系列；NVIDIA Nemotron 3.5 Embed 的 visual document retrieval。 |
| **长上下文模型** | 本窗口无新增长上下文报告。基线：1M 常态（Gemini 4 / Mistral Large 4 / Qwen4-Max / Kimi K3 / DeepSeek-V4.1 / GLM-5.4 / Step 5 / Nemotron 3.5 Super / Nova 2 Lite / Muse Ember / MiniMax-M4 补录）；效率：DeepSeek CSA2 + FP4 KV（890 B/token）、GLM-5.4 KV 共享 + 索引复用、Mistral DSA + YOCO、MiniMax MSA2 + MFlashKV（SSD KV offload）。例外：Phi-4-reasoning-vision 16K；FrogNano ~131K。 |
| **推理模型 / Reasoning** | 本窗口无新推理模型报告。基线：OpenAI GPT-6.2（RL reasoning，长 CoT，Preparedness Critical cyber + High bio）；Anthropic Fable/Mythos 5.2；NVIDIA Nemotron 3.5 Super（纯 RL，SWE-bench Pro V2 86.9→92.1%）；MiniMax-M4（RL scale-out/in + MOPD，补录）；Kimi K3.1 Pro；Mistral Large 4（3 模式）；Zhipu GLM-5.4（Loop thinking）；Gemini 4（4 thinking levels）；Phi-4-reasoning-vision；StepFun Step 5；xAI Grok 4.7；DeepSeek-V4.1（thinking/non-thinking）。 |

## 逐家详情（按给定机构顺序）

### 1. DeepSeek

- **中文/英文标题**：DeepSeek-V4.1-Flash：突破 KV Cache 压缩极限 / DeepSeek-V4：大规模 hybrid MoE + Muon；DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression; DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence
- **发布机构**：DeepSeek（杭州深度求索）
- **模型名称/系列**：DeepSeek V4.1 Flash（`DeepSeek-V4.1-Flash-1017`）；DeepSeek-V4（V4-Pro 1.6T/49B、V4-Flash 284B/13B）
- **发布日期**：V4.1 Flash **2026-09-10**；DeepSeek-V4 arXiv **2026-04-26**。**本窗口无新报告**（官网复核：首页仍为 V4.1-Flash-1017 与 API 搜索/抓取）。
- **核心参数**：552B backbone；multimodal MoE；1M context；384K max output；CED 非对称 MoE（8B prefill / 16B decode）；45T multimodal tokens（V4.1-Flash）；CSA2 + FP4 KV → 890 B/token；训练数据/架构细节见官方 PDF。
- **主要创新点**：CED 非对称 MoE、CSA2 + FP4 KV、SWA Bounded Replay、mHC、Muon、native multimodal、SFT + RL + OPD。
- **链接**：[官方 PDF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)（非 arXiv）；[DeepSeek-V4 arXiv:2606.19348](https://arxiv.org/abs/2606.19348)；[官网](https://www.deepseek.com/)。

### 2. OpenAI

- **中文/英文标题**：GPT-6.2 in ChatGPT 系统卡；GPT-6.2 系统卡（Astra 与 Sol）
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.2（Astra / Sol / in ChatGPT）
- **发布日期**：**2026-11-23**（in ChatGPT 系统卡）；**2026-11-17**（Astra & Sol 系统卡）。**本窗口无新系统卡**（News 页复核：最新模型仍 GPT-6.2；Dec 8 两条为 “Scaling a coordinated response to critical vulnerabilities” 与 Millennium 合作，均非模型发布）。
- **核心参数**：参数量/架构/训练数据**未公开**；reasoning model（RL + 长 internal CoT）；GPQA Diamond 95.6%（in ChatGPT）/ 97%（Astra）；上下文长度未在系统卡显式给出。
- **主要创新点**：RL-trained reasoning；Preparedness Framework（Critical cyber、High bio、Astra High AI Self-Improvement）；Control Room；抗蒸馏；evaluation-awareness <3%。
- **链接**：[GPT-6.2 in ChatGPT](https://deploymentsafety.openai.com/gpt-6-2-chatgpt)；[Astra & Sol](https://deploymentsafety.openai.com/gpt-6-2-astra-sol)；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### 3. Meta AI (LLaMA)

- **中文/英文标题**：Introducing Muse Ember / Muse Wonder / Muse Spark Open；Llama 4
- **发布机构**：Meta AI（Meta Superintelligence Labs）
- **模型名称/系列**：Muse 家族（Muse Ember 2026-11-09、Muse Wonder 2026-10-12、Muse Spark Open 2026-10-15，816B/42B）；Llama 4（Scout ~109B/17B、Maverick ~400B/17B，natively multimodal）
- **发布日期**：见上；Llama 4 2025-04。**本窗口无新报告**。**今日 `ai.meta.com/blog` 复核可达，但可见最新条目仍为 2026-07-27（Muse Spark 1.1 为 2026-07-09 featured）；`research.meta.ai` 未抓取，11 月 Muse 条目沿用 2026-12-08 基线，未现场复核。**
- **核心参数**：Muse Ember 1M ctx + 512K output；Muse Spark Open 816B/42B；Llama 4 MoE；训练数据/参数细节未公开。
- **主要创新点**：scaling ladder、test-time compute、Active Memory/Focus、Meta Superintelligence Scaling Framework；Llama 4 MoE + natively multimodal。
- **链接**：[Meta AI Blog](https://ai.meta.com/blog/)；[LLaMA](https://ai.meta.com/llama/)；[HF meta-llama](https://huggingface.co/meta-llama)。**非 arXiv；本窗口未抓取一手 PDF。**

### 4. Google DeepMind (Gemini)

- **中文/英文标题**：Introducing Gemini 4 Neon；Gemini 4 Neon Model Card
- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini 4（Argon → Carbon → Hydrogen → Neon / Neon 为最新）
- **发布日期**：**Gemini 4 Neon 2026-11-18**（页面 November 2026）。**本窗口无新模型**（Gemini 页复核：Announcements 最新仍 Neon；性能表 Neon AA Index v5.0.1 = 61、Vals Index v2.2 = 70.9%，厂商口径）。
- **核心参数**：参数量**未公开**；large-scale sparse MoE；natively multimodal；**1M unified context**；output 64K sync / 1M background；定价 $3/$15 per M in/out。
- **主要创新点**：sparse MoE、1M 长上下文、多模态输入、RL（多步推理/定理证明）、Frontier Safety Framework、prompt-injection 防护。
- **链接**：[Neon Model Card PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf)；[Safety Report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf)；[Introducing Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon)；[Gemini 模型页](https://deepmind.google/models/gemini/)。**非 arXiv。**

### 5. Anthropic (Claude)

- **中文/英文标题**：Introducing Claude Fable 5.2 and Claude Mythos 5.2；System Card: Claude Fable 5.2 & Claude Mythos 5.2
- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Fable 5.2 / Claude Mythos 5.2
- **发布日期**：**2026-11-09**（系统卡 264 页）。**本窗口无新模型/系统卡**（Newsroom 复核，页面日期 December 9, 2026；窗口内仅 Dec 5 与 OpenAI 密码学联合声明）。既有 Haiku 5.5（2026-10-07）、Opus 5.5（2026-09-22）非本期新增。
- **核心参数**：参数量/架构/训练数据**未公开**；定价 $8/M in、$40/M out；长上下文数值系统卡未显式给出。
- **主要创新点**：Constitutional alignment；RSP + Frontier Compliance Framework；dual-use safeguards；distillation defenses（−90%+）；misalignment monitoring。
- **补注（Scaling Law，非模型报告）**：2026-12-04 研究文章 *Measuring model capabilities for pacing the frontier*（Jared Kaplan）公开 Anthropic pretraining loss curve，并讨论以 loss 作为 frontier pacing 指标的优劣。
- **链接**：[Announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2)；[System Card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)；[News](https://www.anthropic.com/news)。**非 arXiv。**

### 6. Mistral AI

- **中文/英文标题**：Introducing Mistral Large 4；Mistral Large 4 Technical Report；Mistral Crash Dynamics（Crashtral）；Clipstral；Voxtral Transcribe 3 技术深挖
- **发布机构**：Mistral AI
- **模型名称/系列**：Mistral Large 4（1T/52B）、Crashtral（物理仿真，29M/358M/1.5B）、Clipstral（多模态 embedder，1.2B）、Voxtral Transcribe 3（语音转写专项）
- **发布日期**：Large 4 preview **2026-10-06**，技术报告 alphaXiv **2026-11-03**；Crashtral **2026-12-02/03**（`2612.04257v1`）；Clipstral **2026-11-30**；Voxtral Transcribe 3 技术深挖 **2026-12-01**（官网 Blog）。**本窗口无新 LLM 报告**（官网 Blog 复核：最新研究文仍 Crash Dynamics，Dec 3；Dec 2 “GLM-5.4 is now available on Mistral Cloud” 为第三方模型上架事件，见 Zhipu 条；Dec 1 Voxtral 为转写专项 deep-dive，非旗舰 LLM 技术报告）。
- **核心参数**：Large 4 **1T total / 52B active**、1M ctx、natively multimodal、NVFP4；Crashtral 1.5B、40k FEA 仿真预训练；Clipstral 1.2B dual-encoder；Voxtral Transcribe 3 支持 50+ 语言转写与 diarization（参数量官方博客未在列表页给出）。
- **主要创新点**：DSA + YOCO + LeRoPE + SSMax；RL at scale；multiple-teacher distillation；Crashtral Armadillo multi-scale transformer + geodesic patches；Clipstral contrastive 多模态。
- **链接**：[Mistral Large 4](https://mistral.ai/news/mistral-large-4)；[alphaXiv `2611.mistral-large-4`](https://www.alphaxiv.org/abs/2611.mistral-large-4)；[Crashtral arXiv:2612.04257](https://arxiv.org/abs/2612.04257)；[Clipstral alphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)；[Voxtral Transcribe 3 deep dive](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/)；[Mistral Research](https://mistral.ai/news)。**Large 4/Clipstral 技术报告非 arXiv.org。**

### 7. Qwen (Alibaba)

- **中文/英文标题**：Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and Discovery
- **发布机构**：Alibaba / Alibaba Cloud（Qwen Team）
- **模型名称/系列**：Qwen4-Max（Qwen4 架构旗舰）
- **发布日期**：**2026-11-16**。**本窗口无新报告**；**本日 qwen.ai/research curl 200（88,880 bytes）但内容为 JS/SEO 壳不可读，未现场复核**，沿用 2026-12-08 基线。
- **核心参数**：**2.4T total / 71B active**；native vision；**1M context**；Gated DeltaNet + Qwen Sparse Attention + Gated Residual + N-gram embedding；训练数据未公开。
- **主要创新点**：Qwen4 sparse MoE 架构、1M、native vision、long-horizon agentic、25% fewer activated vs Qwen3.8-Max。
- **链接**：[Alibaba Cloud 博客](https://community.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)；[Qwen research](https://qwen.ai/research)。**未发现独立 arXiv 技术报告，不臆造。**

### 8. Yi (01.AI)

- **中文/英文标题**：Yi: Open Foundation Models by 01.AI；Yi-Lightning Technical Report
- **发布机构**：01.AI（零一万物）
- **模型名称/系列**：Yi（6B/34B）+ Yi-Lightning（100B MoE）
- **发布日期**：Yi arXiv **2024-03-07**（`2403.04652v3`）；Yi-Lightning **2024-10-16**（`2412.01253v5`）。**本窗口无新报告**（官网复核：企业产品与 TrueNorth 平台为主，timeline 最近模型条目仍 2024.10 Yi-Lightning；2026.07 TrueNorth 平台条目非模型技术报告）。
- **核心参数**：Yi 6B/34B；3.1T pretraining tokens；200K 长上下文变体；Yi-Lightning 100B MoE。
- **主要创新点**：数据质量工程、长上下文、多模态扩展、MoE（Yi-Lightning）。
- **链接**：[Yi arXiv:2403.04652](https://arxiv.org/abs/2403.04652)；[Yi-Lightning arXiv:2412.01253](https://arxiv.org/abs/2412.01253)；[01.AI](https://www.01.ai)。

### 9. Baichuan（百川智能）

- **中文/英文标题**：Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making；Baichuan-M2: Beyond the Model: Scaling Medical Capability with a Large Verifier System
- **发布机构**：Baichuan Intelligent Technology
- **模型名称/系列**：Baichuan-M3-235B；Baichuan-M2-32B；Baichuan-Omni-1.5
- **发布日期**：M3 **2026-02-06**（`2602.06570v1`）；M2 **2025-09**（`2509.02208v1`）。**本窗口无新报告**；**本日官网 curl 200（13,787 bytes）仅 JS 壳不可读，未复核**，沿用基线。arXiv `all:"Baichuan"` Dec 1 → 9 唯一命中为 MiniMax-M4 作者名触发，非百川报告。
- **核心参数**：M3 235B；M2 32B（Qwen2.5-32B 基座）；Apache 2.0；训练数据未公开。
- **主要创新点**：Fact-Aware RL、Large Verifier System、multi-stage RL、临床推理、adaptive hallucination suppression。
- **链接**：[Baichuan-M3 arXiv:2602.06570](https://arxiv.org/abs/2602.06570)；[M2 arXiv:2509.02208](https://arxiv.org/abs/2509.02208)；[GitHub baichuan-inc](https://github.com/baichuan-inc)。

### 10. Microsoft (Phi)

- **中文/英文标题**：Phi-4-Reasoning-Vision-15B；Phi-4-reasoning-vision-15B Technical Report；FrogNano-4B；Phi-4 Technical Report
- **发布机构**：Microsoft（Microsoft Research / Foundry）
- **模型名称/系列**：Phi-4-Reasoning-Vision-15B；FrogNano-4B-2609；Fara-7B；Phi-4
- **发布日期**：Phi-4-RV **2026-03-04**（TR `2603.03975v1`）；FrogNano **2026-09-22**（TR `aka.ms/frognano-tech-report`）；Phi-4 **2024-12-12**（`2412.08905v1`）；Fara-7B **2025-11-24**（`2511.19663v1`）。**本窗口无新报告**（今日 HF 卡 curl 200 确认 15B / Image-Text-to-Text 描述；Microsoft Phi 官方页未抓；arXiv 标题 sweep Dec 1 → 9 无 Microsoft Phi 新报告）。
- **核心参数**：Phi-4-RV **15B**；**16,384-token context**；Phi-4-Reasoning backbone + SigLIP-2 mid-fusion；FrogNano ~4B、~131K、hybrid Gated DeltaNet/gated-attention；训练数据未公开。
- **主要创新点**：multimodal reasoning（think/nothink）、GUI grounding/computer-use、FrogNano RL（TaskPilot + executable rewards）。
- **链接**：[Phi-4-RV arXiv:2603.03975](https://arxiv.org/abs/2603.03975)；[HF 卡](https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B)；[FrogNano TR](https://aka.ms/frognano-tech-report)；[Phi-4 arXiv:2412.08905](https://arxiv.org/abs/2412.08905)。**注：HF 卡仍标 “Paper 2511.19663”，但该 arXiv ID 实际是 Fara-7B，不是 Phi-4-reasoning-vision；官方 TR 为 `2603.03975`（沿用 wiki 2026-11-29 的纠正）。**

### 11. Apple

- **中文/英文标题**：Apple Intelligence Foundation Language Models Tech Report 2025；Introducing Siri AI
- **发布机构**：Apple
- **模型名称/系列**：AFM（~3B on-device + server PT-MoE）；AFM 3 / Siri AI（产品口径）
- **发布日期**：Tech Report 2025 **July 2025**（`2507.13575v3`）。**本窗口无新 AFM 技术报告**（ML Research 页复核：近刊为常规研究论文，无新 AFM 报告）。
- **核心参数**：on-device ~3B；server PT-MoE；KV-cache sharing + 2-bit QAT；训练数据未公开。
- **主要创新点**：PT-MoE、KV-cache sharing、2-bit QAT、Private Cloud Compute、SFT + async RL。
- **链接**：[AFM Tech Report 2025](https://machinelearning.apple.com/research/apple-foundation-models-tech-report-2025)；[arXiv:2507.13575](https://arxiv.org/abs/2507.13575)；[Apple ML Research](https://machinelearning.apple.com/research)。

### 12. NVIDIA

- **中文/英文标题**：Nemotron 3.5 Embed and Rerank：面向多模态与多语言检索的开放 SOTA 模型；What RL on Expert-Built Tasks Teaches Nemotron 3.5 Super；Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents（博客）
- **发布机构**：NVIDIA
- **模型名称/系列**：Nemotron 3.5 Embed / Rerank（8B、1B）；Nemotron 3.5 Super（120B/12B）；Nemotron 3.5 Super VL；Nemotron 3.5 Bolt；Nemotron-Labs-Sigma
- **发布日期**：**Nemotron 3.5 Embed and Rerank 2026-12-01**（`2612.02850v1`）；Nemotron 3.5 Super **2026-11-17**（`2611.22161v1`）；**Super VL 后训练博客 2026-11-30 发布 / 12-02 修订**（`article:published_time` 核验，非技术报告）。**本窗口无新模型技术报告**（Technical Blog curl 复核：首页另有 Nemotron 3 Ultra NIM 优化旧文，2026-09-10，非新报告；无 Dec 8 → 9 新条目）。
- **核心参数**：Embed/Rerank **8B 与 1B**、open-weight、multilingual text + visual document retrieval + reranking，上下文/训练数据未在摘要给出；Nemotron 3.5 Super **120B total / 12B active**、hybrid MoE+Mamba、1M ctx、NVFP4、纯 RL（CISPO rank-32 LoRA via Tinker）；Super VL 为 Super 的 VL 变体（博客口径，参数见既有基线）。
- **主要创新点**：**Embed/Rerank**：document-image 扩展且保留文本 embedding（复用文本索引）、retrieval-aware pruning + distillation、pointwise rerank；**Super**：hybrid MoE+Mamba、纯 RL 后训练（无 SFT）、RL scaling 单调提升；**Super VL 博客**：computer-use 专项后训练配方（教程文，非 Tech Report）。
- **链接**：[Nemotron 3.5 Embed and Rerank arXiv:2612.02850](https://arxiv.org/abs/2612.02850)；[Nemotron 3.5 Super arXiv:2611.22161](https://arxiv.org/abs/2611.22161)；[Super VL post-train blog](https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/)；[NVIDIA Technical Blog](https://developer.nvidia.com/blog)；[HF NVIDIA](https://huggingface.co/nvidia)。

### 13. xAI (Grok)

- **中文/英文标题**：Introducing Grok 4.7
- **发布机构**：xAI（SpaceX Super Intelligence LLC）
- **模型名称/系列**：Grok 4.7
- **发布日期**：**2026-09-21**。**本窗口无新报告**（x.ai/news 复核：最新模型仍 Grok 4.7；其后仅公司类文章 SpaceX Super Intelligence Partner Network Oct 22）。
- **核心参数**：参数量**未公开**；2× faster at half price（$2/M in、$6/M out）；CursorBench 4.0 46.3%；DeepSWE v1.1 71.0%；训练数据未公开。
- **主要创新点**：更长 RL、multi-hour terminal tasks、长上下文管理、self-verification。
- **链接**：[x.ai/news](https://x.ai/news)；[Grok 4.7](https://x.ai/news/grok-4-7)。**非 arXiv。**

### 14. Amazon (Amazon Nova)

- **中文/英文标题**：Amazon Nova 2；Nova Act；Nova Forge
- **发布机构**：Amazon Web Services (AWS)
- **模型名称/系列**：Nova 2 Lite / Nova 2 Sonic / Nova 2.5 Sonic；Nova Act；Nova Forge
- **发布日期**：Nova 2 **2025-12-02**（AWS 博客口径）。**本窗口无新模型**（Nova 页复核：What's new 仍为 Nova Act GA / Nova Forge / Nova 2 Lite / Nova 2 Sonic 既有条目）。
- **核心参数**：参数量**未披露**；Nova 2 Lite 1M ctx + extended thinking；Nova 2 Sonic speech-to-speech；多模态 text+image+video+speech。
- **主要创新点**：speech-to-speech、1M、extended thinking、computer-use agents（Nova Act）、build-your-own frontier（Nova Forge）。
- **链接**：[Amazon Nova](https://aws.amazon.com/nova/)；[Nova Models](https://aws.amazon.com/nova/models/)。**非 arXiv。**

### 15. Zhipu AI (GLM / ChatGLM)

- **中文/英文标题**：GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜
- **发布机构**：Zhipu AI（Z.AI / 智谱）
- **模型名称/系列**：GLM-5.4（Loop Transformer，~750B 基座）；GLM-5.3；GLM-5
- **发布日期**：**GLM-5.4 2026-11-22**。**本窗口无新报告**；**今日 `www.zhipuai.cn/zh/research/164` curl 200 复核可达，页内最新仍 GLM-5.4（含 GLM-5.3 既有讨论），无 GLM-5.5 新条目；`z.ai/blog` 仍 404。** 旁证：Mistral 官网 Dec 2 称 GLM-5.4 于 Mistral Cloud day-zero 上线（1M ctx、image input、advanced reasoning，Mistral 口径）。
- **核心参数**：~750B 基座；loop 28 层×2；1M ctx + 128K output；continued training（非 from-scratch）；整体训练计算量 +~10%。
- **主要创新点**：Loop Transformer、gated progressive updates、KV 全局共享 + 滑窗、稀疏索引复用、Scaling Correctness。
- **链接**：[GLM-5.4 官方](https://www.zhipuai.cn/zh/research/164)；[Mistral Cloud 上线文](https://mistral.ai/news/glm-5-4/)；[GLM-5 arXiv:2602.15763](https://arxiv.org/abs/2602.15763)。**GLM-5.4 非 arXiv。**

### 16. InternLM (Shanghai AI Lab)

- **中文/英文标题**：Sage S2.1 Flash Technical Report
- **发布机构**：Shanghai AI Laboratory（书生 / InternLM）
- **模型名称/系列**：InternLM Sage（Sage S2.1 Flash，320B MoE；Sage SciPerception）
- **发布日期**：**2026-11-16**（`2611.21072v2`）。**本窗口无新模型报告**（GitHub 复核：`xtuner` / `lmdeploy` / `Sage-SciPerception` 更新 Dec 8，`InternBootcamp` Dec 7，`Sage-Evolve`（post-training self-evolving framework）Dec 3，`Sage-Interaction` Dec 2，均为工具链/框架仓库；`Sage-S2.1-Flash` 仓库仍为 Nov 17）。
- **核心参数**：320B MoE；科学多模态；MIT 开放权重；训练数据未公开。
- **主要创新点**：verifiable-environment post-training、agentic 后训练、Sage SciPerception（>10 类科学输入）。
- **链接**：[arXiv:2611.21072](https://arxiv.org/abs/2611.21072)；[GitHub InternLM](https://github.com/InternLM)；[HF internlm](https://huggingface.co/internlm)。

### 17. Moonshot AI (Kimi)

- **中文/英文标题**：Kimi K3.1 Pro；Kimi K3 技术报告
- **发布机构**：Moonshot AI
- **模型名称/系列**：Kimi K3.1 Pro / K3.1 Pro Highspeed；Kimi K3
- **发布日期**：K3.1 Pro **2026-10-24**；K3 **2026-07-16**。**本窗口无新报告**（Kimi Research 页复核：最新仍 K3.1 Pro，其次 K3）。旁注：Dec 7 技术报告关键词命中 CausalViT 使用 Kimi Delta Attention（KDA），但 abs 页无机构署名，不据此归属 Moonshot 新发布。
- **核心参数**：K3.1 Pro ~3T-class（post-trained version of K3，substantially larger post-training compute）；native vision；**1M ctx**；训练数据未公开。
- **主要创新点**：KDA + MLA + DSA（K3 基座）、Stable LatentMoE 16/896、joint RL across hundreds of domains、long-horizon agentic；K3.1 Pro 针对 factual accuracy（Hallu Bench claim-level 23.4%→8.3%，自报）与 cyber 数据移除（xdev-bench-hard 90.5%→81.0% pass@3，移除组 vs 未移除组，自报）。
- **链接**：[Kimi K3.1 Pro](https://www.kimi.ai/blog/kimi-k3-1-pro)；[Kimi K3](https://www.kimi.ai/blog/kimi-k3)；[GitHub MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3)。

### 18. StepFun（阶跃星辰）

- **中文/英文标题**：Step 5 Preview；Inside Step 5 Preview
- **发布机构**：StepFun
- **模型名称/系列**：Step 5（600B/27B）；StepAudio 3 家族
- **发布日期**：Step 5 Preview（官方页/repo；GitHub updated 2026-11-09）。**本窗口无新报告**（平台博客 “Inside Step 5 Preview” 复核成功，文章日期 **Oct 15, 2026**，内容与基线一致：92 层、Sparse GQA B=8/k=4096、agent-native data synthesis、long-rollout RL）。
- **核心参数**：600B total / 27B active sparse MoE；92 层 narrow-deep；1M ctx in+out；Sparse GQA（B=8、k=4096）；Gated Sliding Window + sparse full attention（3:1）；MTP；训练数据未公开。
- **主要创新点**：agent-native data synthesis、RL for long rollouts、Sparse GQA（block-wise token merging 降 indexer 成本 8×）、1M、MTP、FP32 hidden state / FP32 RMSNorm scale / fine-grained gradient clamp 的训练稳定性方案、bitwise train–inference alignment。
- **链接**：[Step 5 Preview](https://www.stepfun.com/step-5-preview)；[Inside Step 5 Preview](https://platform.stepfun.ai/blog/inside-step-5-preview)；[GitHub stepfun-ai/Step-5-Preview](https://github.com/stepfun-ai/Step-5-Preview)。**非 arXiv。**
- **旁注**：Dec 1 技术报告关键词命中 Xing-Audio4.0-ASR（`2612.01575`，MoE adapter + Domino speculative decoding，电信数据集），arXiv abs 页**未署名机构**，不归属 StepFun，不收。

### 19. ByteDance（豆包 / Doubao）

- **中文/英文标题**：Seed2.0 Model Card: Towards Intelligence Frontier for Real-World Complexity；EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments；Introducing Seed Audio 1.5
- **发布机构**：ByteDance Seed（豆包 / Doubao）
- **模型名称/系列**：Seed2.0 / Seed2.1；SeedRealtime；Seedream 5.5；Seedance 2.5；Seed Audio 1.0 / 1.5；Seed3D
- **发布日期**：Seed2.0 **2026-06-30**（`2607.00248v1`）；EdgeBench **2026-07-07**（`2607.05155v1`）；Seedream 5.5 **2026-11-09**；**Seed Audio 1.5 2026-11-30**（博客）。**本窗口无新 LLM 技术报告**（Seed 研究页复核：博客最新仍 Seed Audio 1.5；公开论文最新仍 Recycler，Oct 25）。arXiv `all:"ByteDance"` Dec 1 → 9 共 3 条已筛（见方法节），无 Seed 旗舰新报告。
- **核心参数**：Seed2.0 参数量**未公开**；Seed Audio 1.5：最长 6 分钟音频生成、多轨分离；训练数据未公开。
- **主要创新点**：real-world environment learning（EdgeBench log-sigmoid scaling law，R²=0.998）、多模态生成（Seedream/Seedance/Seed Audio）、SeedRealtime 全双工。
- **链接**：[Seed2.0 arXiv:2607.00248](https://arxiv.org/abs/2607.00248)；[EdgeBench arXiv:2607.05155](https://arxiv.org/abs/2607.05155)；[ByteDance Seed](https://seed.bytedance.com/en/research)。**Seed Audio 1.5 为官方博客，非技术报告。**

---

## 标记说明（限制与口径）

- **参数/训练数据缺失**：OpenAI GPT-6.2、Anthropic Fable/Mythos 5.2、Gemini 4、Apple AFM、Qwen4-Max（训练数据）、Kimi K3.1、Mistral Large 4（训练数据总量）、Amazon Nova 2、xAI Grok 4.7、Meta Muse/LLaMA 4、StepFun Step 5（训练数据）、ByteDance Seed2.0、InternLM Sage（训练数据）、NVIDIA Nemotron 3.5 Embed/Rerank（训练数据与上下文）、**MiniMax-M4（训练数据量摘要未给出）**等**参数量/训练数据量多为厂商自报或未公开**。**指标均为厂商自报；未读全文做独立复现；部分口径不可横比。**
- **本窗口结论（目标 19 家）**：**无 2026-12-08→09 新首发**。依据：arXiv Dec 8 全批次（`cs.AI` 21 + `cs.CL` 6 + `cs.LG` 20）逐条筛查无目标报告；`system card` Dec 5 → 9 = 0；15+ 家官网现场复核无新模型条目。**可见性更正**：Dec 6/7 批次今可见（106/294），昨日计数为 0 系 lag 所致（见 ⚠️ CONTRADICTION 条），据此补录非目标清单的 MiniMax-M4（`2612.11484`）。**未复核项**：Zhipu 英文博客（404；中文页已复核）、Qwen（JS/SEO 壳）、Baichuan（JS 壳）、Meta research blog、Microsoft Phi 官方页；Dec 9 当日 arXiv 批次在核验时点（02:40Z）不可见。
- **无 arXiv technical report 的机构/模型**：OpenAI（系统卡 PDF）、Anthropic（系统卡 PDF）、Google Gemini 4（Model Card + Safety Report）、Apple AFM（Tech Report 2025 有 arXiv；AFM3 无新 arXiv）、Qwen4-Max（社区博客）、Meta Muse（eval report/model card）、xAI Grok 4.7（官方页）、Amazon Nova 2（AWS 博客/服务页）、Zhipu GLM-5.4（官方 blog）、Kimi K3.1（博客 + GitHub PDF）、StepFun Step 5（官方 blog + GitHub）、ByteDance Seed 生成模型（官方 blog）、DeepSeek V4.1-Flash（官方 PDF）、Mistral Large 4/Clipstral（alphaXiv）。
- **有 arXiv 一手技术报告（版本沿用基线，今日抽核 MiniMax-M4 v1 / CausalViT v1 / Xing-Audio v1）**：DeepSeek-V4 `2606.19348v1`；NVIDIA Nemotron Super `2611.22161v1` + Embed/Rerank `2612.02850v1` + Labs-Sigma `2610.02665v2` + VisualCreation `2611.31358v1`；InternLM Sage `2611.21072v2`；Yi `2403.04652v3` + Yi-Lightning `2412.01253v5`；Baichuan-M3 `2602.06570v1` + M2 `2509.02208v1` + Omni `2501.15368v1`；Microsoft Phi-4 `2412.08905v1` + Phi-4-reasoning-vision `2603.03975v1` + Fara-7B `2511.19663v1`；Apple AFM `2507.13575v3`；GLM-5 `2602.15763v2`；ByteDance Seed2.0 `2607.00248v1` + EdgeBench `2607.05155v1`；Mistral Crashtral `2612.04257v1`；**MiniMax-M4 `2612.11484v1`（补录）**。
- **重点关注六维**已逐家覆盖：**新架构（MoE / Mamba / Hybrid / Sparse / Loop）**、**训练方法（pre-training / post-training / alignment / RL）**、**Scaling Law / 缩放分析**、**多模态**、**长上下文**、**推理模型 / reasoning**。**不构成投资建议。**
