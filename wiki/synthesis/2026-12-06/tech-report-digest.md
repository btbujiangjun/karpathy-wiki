---
title: LLM 技术报告速览 — 2026-12-06
type: synthesis
created: 2026-12-06
updated: 2026-12-06
sources: [arxiv.org/abs/2612.02850, export.arxiv.org/api/query, openai.com/news, www.anthropic.com/news, www.deepseek.com, www.kimi.ai/blog, deepmind.google/models/gemini, machinelearning.apple.com/research, aws.amazon.com/nova, stepfun.ai, github.com/InternLM, seed.bytedance.com/en/research, developer.nvidia.com/blog, huggingface.co/microsoft/Phi-4-reasoning-vision-15B, www.01.ai]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, moe, mamba, hybrid-architecture, sparse-attention, loop-transformer, reasoning, long-context, multimodal, scaling-law, alignment, rl, open-weights, daily-digest]
---

# LLM 技术报告速览 — 2026-12-06

> 各公司最新一手 **Tech Report / Technical Report / System Card / Model Card** 索引。
> **核验时间：2026-12-06**。覆盖目标机构（按给定顺序，共 **19 家**）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun (阶跃星辰)、ByteDance (豆包/Doubao)。
> 前一日基线见 `[[synthesis/2026-12-05/tech-report-digest]]`（覆盖 2026-12-04 → 2026-12-05，补录 NVIDIA Nemotron 3.5 Embed and Rerank）；更早基线 `[[synthesis/2026-11-30/tech-report-digest]]`。与今日同产出的 sibling 扫描见 `[[synthesis/2026-12-06/arxiv-paper-check]]`。

## 方法与口径（honesty）

- **本环境 `websearch` 不可用**（返回 “Web search cancelled”），改用**等价 HTTPS 抓取**（`webfetch` + `curl`）各公司官网、官方 Newsroom/Research/Blog 页、模型卡/技术报告页、GitHub 官方组织仓库与 **arXiv**（`export.arxiv.org/api/query` Atom API + `id_list` 批量复核）核验。
- **本窗口扫描（2026-12-06 实际执行）**：arXiv API `submittedDate:[202612040000 TO 202612062359]` + `all:"technical report" OR all:"system card" OR all:"model card"` → **totalResults = 0/0**；`submittedDate:[202612050000 TO 202612062359]` + `cat:cs.AI` → **0/0**；sanity `cat:cs.AI` on 2026-12-03 → **225**（过滤有效；全站最新提交仍为 2026-12-03，与 sibling `[[synthesis/2026-12-06/arxiv-paper-check]]` 一致：严格 24h 窗口 0 篇新 AI/CTR 论文，2026-12-04→06 扩展检查亦为 0）。
- **回溯补漏检查**：`submittedDate:[202612010000 TO 202612032359]` + 技术报告关键词 → **29 条**逐条筛查；机构名 sweep（`submittedDate:[202612010000 TO 202612062359]` AND DeepSeek / OpenAI / Anthropic / Mistral / Qwen / NVIDIA Nemotron / Moonshot Kimi / ByteDance Seed / Zhipu GLM / InternLM / Microsoft Phi）→ 命中均为第三方论文引用其模型，**无目标机构新一手技术报告**（NVIDIA Nemotron / ByteDance Seed / Zhipu GLM / InternLM / Microsoft Phi 五项窗口内 **0**）。29 条中与目标机构相关且尚未基线化者仅 **Nemotron 3.5 Embed and Rerank（`2612.02850`，2026-12-01）** 与 **Mistral Crashtral（`2612.04257`，2026-12-02）**，均已收录于 2026-12-05 基线本页沿用；其余为第三方/非目标机构论文（如 ABot-World-0.5、BLIP-3D、KnowinBrain-1.5），不臆收为目标机构报告。
- **本窗口（2026-12-05 → 2026-12-06）未发现任一目标机构新增的一手 Technical Report / System Card / Model Card；亦无 12-01→03 窗口的漏录补录。** 今日（周日）arXiv 静默与昨日一致。
- **`id_list` 复核 19 个既有报告 ID（今日重跑）**：`2606.19348v1`、`2611.22161v1`、`2603.03975v1`、`2612.02850v1`、`2611.21072v2`、`2403.04652v3`、`2412.01253v5`、`2602.06570v1`、`2509.02208v1`、`2501.15368v1`、`2412.08905v1`、`2511.19663v1`、`2610.02665v2`、`2611.31358v1`、`2612.04257v1`、`2507.13575v3`、`2602.15763v2`、`2607.00248v1`、`2607.05155v1`，标题/版本与基线一致，**无版本变化**。
- **本日现场复核成功（2026-12-06）**：**OpenAI News**（最新模型仍 GPT-6.2；窗口内新增仅 **Dec 5 与 Anthropic 的密码学联合声明** + Dec 2–3 alignment/research/company 条目）、**Anthropic Newsroom**（页面 “December 6, 2026”；最新模型仍 Fable/Mythos 5.2，2026-11-09；窗口内仅 Dec 5 同一密码学联合声明）、**DeepSeek 官网**（最新仍 V4.1-Flash-1017 + API 网页搜索/抓取）、**Google DeepMind Gemini 页**（Gemini 4 家族，最新公告仍 Gemini 4 Neon，November 2026）、**Apple ML Research**（近刊为常规研究论文，无新 AFM 技术报告）、**Amazon Nova 页**（Nova 2 / Nova Act / Nova Forge，无新模型）、**Kimi**（最新仍 K3.1 Pro）、**ByteDance Seed 研究页**（最新博客 Seed Audio 1.5，Nov 30；公开论文最新 Recycler，Oct 25）、**NVIDIA Technical Blog**（Dec 4 为 NIM 调优/TFU 技术博客、Dec 2–3 为应用博客，无新模型卡）、**InternLM GitHub**（`xtuner` 更新至 Dec 5、`lmdeploy` Dec 4，无新模型报告）、**01.AI**（企业产品页；公司时间线最近模型条目仍为 2024.10 Yi-Lightning）、**StepFun 平台博客**（“Inside Step 5 Preview” 复核成功，文章日期 Oct 15, 2026，无新报告）。
- **抓取失败/未能现场复核（如实标注，不臆造；沿用 2026-12-05 基线 + 官方链接）**：`research.meta.ai` / `ai.meta.com` / `mistral.ai` / `x.ai`（curl 超时 exit 28）、`z.ai` / `qwen.ai` / `www.baichuan-ai.com`（webfetch 空响应；curl 返回 HTTP 200 的 JS 壳，无可读新闻内容）、NVIDIA newsroom（不可达）。
- **区分报告类型**：本页混收 **Technical Report（arXiv/PDF）** 与 **System Card / Model Card / 官方技术博客**，逐条标注；“非 arXiv” 明确说明，不臆造 arXiv ID。
- **参数/训练数据缺失**：厂商未公开者标注“未公开”；指标均为厂商自报；未做独立复现/未读全文逐数核验；部分口径不可横比。
- **语言/口径**：正文中文，专有名词/技术术语保留英文（MoE / Mamba / Hybrid / Sparse Attention / KV Cache / Scaling Law / RL / RLVR / LoRA / Loop Transformer / KDA / NVFP4 等）。每篇结构：**中文标题 + 英文标题 / 发布机构 / 模型名称/系列 / 发布日期 / 核心参数 / 主要创新点 / arXiv-论文链接**。
- **重点关注六维**：① 新架构（MoE / Mamba / Hybrid / Sparse / Loop）；② 训练方法（pre-training / post-training / alignment / RL）；③ Scaling Law / 缩放分析；④ 多模态；⑤ 长上下文；⑥ 推理模型 / reasoning model。**偏好文件 `EXTEND.md`；本任务不触发 BM25。不构成投资建议。**

## 本窗口新增（2026-12-06）：无一手模型技术报告；仅非模型首方发布（逐条标注）

- **OpenAI × Anthropic “Joint statement from OpenAI and Anthropic on recent advances in cryptography”**（双方官网 Newsroom，**Dec 5, 2026**）——安全声明：提及研究人员在测试未发布模型时 separately 发现的弱点，并支持美国政府加快后量子密码标准；**非新模型/非系统卡/非技术报告**（OpenAI 页归类 Security；Anthropic 页同日同条）。
- **NVIDIA Technical Blog Dec 4 两篇**：“How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models”、“Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization”——推理调优/训练效率测量博客，**非新模型技术报告**；Dec 2 “Post-Training NVIDIA Nemotron to Increase Accuracy in Your Scientific Domain” 为既有 Nemotron 后训练应用博客，非新报告。
- **InternLM GitHub 仓库更新**：`xtuner`（Dec 5）、`lmdeploy`（Dec 4）、`Sage-Evolve`/`Sage-SciPerception`/`EMemBench`（Dec 3）——工具链/框架仓库更新，**非新模型技术报告**。
- 其余复核机构（DeepSeek/Gemini/Apple/Amazon Nova/Kimi/ByteDance Seed/01.AI）窗口内无新增首方模型发布，详见逐家条目。

## 重点关注方向速览（2026-12-06 核验口径）

| 方向 | 代表进展（本日核验口径） |
|---|---|
| **新架构（MoE / Mamba / Hybrid / Sparse / Loop）** | 本窗口无新 LLM 架构报告。基线：DeepSeek-V4.1-Flash（CED 非对称 MoE + CSA2 + FP4 KV）；DeepSeek-V4（hybrid CSA+HCA + mHC + Muon）；Qwen4-Max（Gated DeltaNet + Qwen Sparse Attention）；Zhipu GLM-5.4（Loop Transformer 28 层×2）；Mistral Large 4（1T/52B MoE + DSA + YOCO）；Kimi K3（KDA + MLA + DSA）；NVIDIA Nemotron 3.5 Super（hybrid MoE+Mamba）；StepFun Step 5（sparse MoE + Sparse GQA）；NVIDIA Nemotron 3.5 Embed/Rerank（8B/1B embedding + reranking，retrieval-aware pruning + distillation，2026-12-01 补录口径沿用）。 |
| **训练方法（Pre/Post/Alignment/RL）** | 本窗口无新 LLM 训练报告。基线：Nemotron 3.5 Super 纯 RL（CISPO）；Zhipu GLM-5.4 continued training；Kimi K3.1 joint RL（hundreds of domains）；Mistral Large 4 RL at scale；OpenAI GPT-6.2 RL reasoning；Anthropic Fable/Mythos 5.2 Constitutional alignment + RSP；DeepSeek-V4.1 SFT+RL+OPD；StepFun Step 5 agent-native data synthesis + long-rollout RL。 |
| **Scaling Law / 缩放分析** | 本窗口无新 Scaling Law 报告（ByteDance EdgeBench log-sigmoid、R²=0.998 仍为基线代表作）。基线：Zhipu GLM-5.4 Loop scaling；Mistral Crashtral crash-sim scaling laws；GLM-5 744B/40B + 28.5T；Kimi K3 sparsity 16/896；Qwen4-Max 25% fewer activated；Baichuan verifier scaling。 |
| **多模态模型** | 本窗口无新多模态 LLM 报告。基线：Gemini 4（natively multimodal，1M）；Mistral Large 4 + Clipstral；Qwen4-Max（native vision）；Kimi K3.1（native vision）；DeepSeek-V4.1-Flash（native multimodal）；Meta Muse；Zhipu GLM-5.4；StepFun Step 5；Phi-4-reasoning-vision-15B；Amazon Nova 2；ByteDance Seed 系列；NVIDIA Nemotron 3.5 Embed 的 visual document retrieval。 |
| **长上下文模型** | 本窗口无新增长上下文报告。基线：1M 常态（Gemini 4 / Mistral Large 4 / Qwen4-Max / Kimi K3 / DeepSeek-V4.1 / GLM-5.4 / Step 5 / Nemotron 3.5 Super / Nova 2 Lite / Muse Ember）；效率：DeepSeek CSA2 + FP4 KV（890 B/token）、GLM-5.4 KV 共享 + 索引复用、Mistral DSA + YOCO。例外：Phi-4-reasoning-vision 16K；FrogNano ~131K。Nemotron 3.5 Embed 上下文未公开，不臆造。 |
| **推理模型 / Reasoning** | 本窗口无新推理模型报告。基线：OpenAI GPT-6.2（RL reasoning，长 CoT，Preparedness Critical cyber + High bio）；Anthropic Fable/Mythos 5.2；NVIDIA Nemotron 3.5 Super（纯 RL，SWE-bench Pro V2 86.9→92.1%）；Kimi K3.1 Pro；Mistral Large 4（3 模式）；Zhipu GLM-5.4（Loop thinking）；Gemini 4（4 thinking levels）；Phi-4-reasoning-vision；StepFun Step 5；xAI Grok 4.7；DeepSeek-V4.1（thinking/non-thinking）。Nemotron 3.5 Embed/Rerank 非生成式，不涉及 reasoning。 |

## 逐家详情（按给定机构顺序）

### 1. DeepSeek

- **中文/英文标题**：DeepSeek-V4.1-Flash：突破 KV Cache 压缩极限 / DeepSeek-V4：大规模 hybrid MoE + Muon；DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression; DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence
- **发布机构**：DeepSeek（杭州深度求索）
- **模型名称/系列**：DeepSeek V4.1 Flash（`DeepSeek-V4.1-Flash-1017`）；DeepSeek-V4（V4-Pro 1.6T/49B、V4-Flash 284B/13B）
- **发布日期**：V4.1 Flash **2026-09-10**；DeepSeek-V4 arXiv **2026-04-26**。**本窗口无新报告**（官网复核）。
- **核心参数**：552B backbone；multimodal MoE；1M context；384K max output；CED 非对称 MoE（8B prefill / 16B decode）；45T multimodal tokens（V4.1-Flash）；CSA2 + FP4 KV → 890 B/token；训练数据/架构细节见官方 PDF。
- **主要创新点**：CED 非对称 MoE、CSA2 + FP4 KV、SWA Bounded Replay、mHC、Muon、native multimodal、SFT + RL + OPD。
- **链接**：[官方 PDF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)（非 arXiv）；[DeepSeek-V4 arXiv:2606.19348](https://arxiv.org/abs/2606.19348)；[官网](https://www.deepseek.com/)。

### 2. OpenAI

- **中文/英文标题**：GPT-6.2 in ChatGPT 系统卡；GPT-6.2 系统卡（Astra 与 Sol）
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.2（Astra / Sol / in ChatGPT）
- **发布日期**：**2026-11-23**（in ChatGPT 系统卡）；**2026-11-17**（Astra & Sol 系统卡）。**本窗口无新系统卡**（12-05 为与 Anthropic 的密码学联合声明，Security 类，非模型发布；官网 “Latest Advancements” 仍 GPT-6.2）。
- **核心参数**：参数量/架构/训练数据**未公开**；reasoning model（RL + 长 internal CoT）；GPQA Diamond 95.6%（in ChatGPT）/ 97%（Astra）；上下文长度未在系统卡显式给出。
- **主要创新点**：RL-trained reasoning；Preparedness Framework（Critical cyber、High bio、Astra High AI Self-Improvement）；Control Room；抗蒸馏；evaluation-awareness <3%。
- **链接**：[GPT-6.2 in ChatGPT](https://deploymentsafety.openai.com/gpt-6-2-chatgpt)；[Astra & Sol](https://deploymentsafety.openai.com/gpt-6-2-astra-sol)；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### 3. Meta AI (LLaMA)

- **中文/英文标题**：Introducing Muse Ember / Muse Wonder / Muse Spark Open；Llama 4
- **发布机构**：Meta AI
- **模型名称/系列**：Muse 家族（Muse Ember 2026-11-09、Muse Wonder 2026-10-12、Muse Spark Open 2026-10-15，816B/42B）；Llama 4（Scout ~109B/17B、Maverick ~400B/17B，natively multimodal）
- **发布日期**：见上；Llama 4 2025-04。**本窗口无新报告**；**本日站点未现场复核（`research.meta.ai`/`ai.meta.com` curl 超时 exit 28）**，沿用 12-05 基线。
- **核心参数**：Muse Ember 1M ctx + 512K output；Muse Spark Open 816B/42B；Llama 4 MoE；训练数据/参数细节未公开。
- **主要创新点**：scaling ladder、test-time compute、Active Memory/Focus、Meta Superintelligence Scaling Framework；Llama 4 MoE + natively multimodal。
- **链接**：[Meta research blog](https://research.meta.ai/blog)；[LLaMA](https://ai.meta.com/llama/)；[HF meta-llama](https://huggingface.co/meta-llama)。**非 arXiv；本窗口未抓取一手 PDF。**

### 4. Google DeepMind (Gemini)

- **中文/英文标题**：Introducing Gemini 4 Neon；Gemini 4 Neon Model Card
- **发布机构**：Google DeepMind
- **模型名称/系列**：Gemini 4（Argon → Carbon → Neon / Hydrogen；Neon 为最新）
- **发布日期**：**Gemini 4 Neon 2026-11-18**（页面 November 2026）。**本窗口无新模型**（Gemini 页复核：Announcements 最新仍 Neon；页面性能表 Neon AA Index v5.0.1 = 61、Vals Index v2.2 = 70.9%，厂商口径）。
- **核心参数**：参数量**未公开**；large-scale sparse MoE；natively multimodal；**1M unified context**；output 64K sync / 1M background；定价 $3/$15 per M in/out。
- **主要创新点**：sparse MoE、1M 长上下文、多模态输入、RL（多步推理/定理证明）、Frontier Safety Framework、prompt-injection 防护。
- **链接**：[Neon Model Card PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf)；[Safety Report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf)；[Introducing Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon)；[Gemini 模型页](https://deepmind.google/models/gemini/)。**非 arXiv。**

### 5. Anthropic (Claude)

- **中文/英文标题**：Introducing Claude Fable 5.2 and Claude Mythos 5.2；System Card: Claude Fable 5.2 & Claude Mythos 5.2
- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Fable 5.2 / Claude Mythos 5.2
- **发布日期**：**2026-11-09**（系统卡 264 页）。**本窗口无新模型/系统卡**（Newsroom 复核，页面日期 December 6, 2026；窗口内仅 Dec 5 与 OpenAI 密码学联合声明）。既有 Haiku 5.5（2026-10-07）、Opus 5.5（2026-09-22）非本期新增。
- **核心参数**：参数量/架构/训练数据**未公开**；定价 $8/M in、$40/M out；长上下文数值系统卡未显式给出。
- **主要创新点**：Constitutional alignment；RSP + Frontier Compliance Framework；dual-use safeguards；distillation defenses（−90%+）；misalignment monitoring。
- **链接**：[Announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2)；[System Card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)；[News](https://www.anthropic.com/news)。**非 arXiv。**

### 6. Mistral AI

- **中文/英文标题**：Introducing Mistral Large 4；Mistral Large 4 Technical Report；Crashtral；Clipstral
- **发布机构**：Mistral AI
- **模型名称/系列**：Mistral Large 4（1T/52B）、Crashtral（物理仿真，29M/358M/1.5B）、Clipstral（多模态 embedder，1.2B）
- **发布日期**：Large 4 preview **2026-10-06**，技术报告 alphaXiv **2026-11-03**；Crashtral **2026-12-02/03**（`2612.04257v1`，今日 id_list 复核无版本变化）；Clipstral **2026-11-30**。**本窗口无新报告**；**本日 mistral.ai 未现场复核**，沿用基线（arXiv 机构 sweep 窗口内 Mistral 命中仅 Crashtral 与第三方论文）。
- **核心参数**：Large 4 **1T total / 52B active**、1M ctx、natively multimodal、NVFP4；Crashtral 1.5B、40k FEA 仿真预训练；Clipstral 1.2B dual-encoder。
- **主要创新点**：DSA + YOCO + LeRoPE + SSMax；RL at scale；multiple-teacher distillation；Crashtral Armadillo multi-scale transformer + geodesic patches；Clipstral contrastive 多模态。
- **链接**：[Mistral Large 4](https://mistral.ai/news/mistral-large-4)；[alphaXiv `2611.mistral-large-4`](https://www.alphaxiv.org/abs/2611.mistral-large-4)；[Crashtral arXiv:2612.04257](https://arxiv.org/abs/2612.04257)；[Clipstral alphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)。**Large 4/Clipstral 技术报告非 arXiv.org。**

### 7. Qwen (Alibaba)

- **中文/英文标题**：Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and Discovery
- **发布机构**：Alibaba / Alibaba Cloud（Qwen Team）
- **模型名称/系列**：Qwen4-Max（Qwen4 架构旗舰）
- **发布日期**：**2026-11-16**。**本窗口无新报告**；**本日 qwen.ai 未现场复核（webfetch 空响应；curl 仅返回 JS 壳）**，沿用基线（arXiv Qwen sweep 窗口内命中均为第三方论文）。
- **核心参数**：**2.4T total / 71B active**；native vision；**1M context**；Gated DeltaNet + Qwen Sparse Attention + Gated Residual + N-gram embedding；训练数据未公开。
- **主要创新点**：Qwen4 sparse MoE 架构、1M、native vision、long-horizon agentic、25% fewer activated vs Qwen3.8-Max。
- **链接**：[Alibaba Cloud 博客](https://community.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)；[Qwen research](https://qwen.ai/research)。**未发现独立 arXiv 技术报告，不臆造。**

### 8. Yi (01.AI)

- **中文/英文标题**：Yi: Open Foundation Models by 01.AI；Yi-Lightning Technical Report
- **发布机构**：01.AI（零一万物）
- **模型名称/系列**：Yi（6B/34B）+ Yi-Lightning（100B MoE）
- **发布日期**：Yi arXiv **2024-03-07**（`2403.04652v3`）；Yi-Lightning **2024-10-16**（`2412.01253v5`）。**本窗口无新报告**（官网复核：企业产品页为主，公司时间线最近模型发布仍为 2024.10 Yi-Lightning）。
- **核心参数**：Yi 6B/34B；3.1T pretraining tokens；200K 长上下文变体；Yi-Lightning 100B MoE。
- **主要创新点**：数据质量工程、长上下文、多模态扩展、MoE（Yi-Lightning）。
- **链接**：[Yi arXiv:2403.04652](https://arxiv.org/abs/2403.04652)；[Yi-Lightning arXiv:2412.01253](https://arxiv.org/abs/2412.01253)；[01.AI](https://www.01.ai)。

### 9. Baichuan（百川智能）

- **中文/英文标题**：Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making；Baichuan-M2: Beyond the Model: Scaling Medical Capability with a Large Verifier System
- **发布机构**：Baichuan Intelligent Technology
- **模型名称/系列**：Baichuan-M3-235B；Baichuan-M2-32B；Baichuan-Omni-1.5
- **发布日期**：M3 **2026-02-06**（`2602.06570v1`）；M2 **2025-09**（`2509.02208v1`）。**本窗口无新报告**；**本日官网未现场复核（webfetch 空响应；curl 仅返回 JS 壳）**。
- **核心参数**：M3 235B；M2 32B（Qwen2.5-32B 基座）；Apache 2.0；训练数据未公开。
- **主要创新点**：Fact-Aware RL、Large Verifier System、multi-stage RL、临床推理、adaptive hallucination suppression。
- **链接**：[Baichuan-M3 arXiv:2602.06570](https://arxiv.org/abs/2602.06570)；[M2 arXiv:2509.02208](https://arxiv.org/abs/2509.02208)；[GitHub baichuan-inc](https://github.com/baichuan-inc)。

### 10. Microsoft (Phi)

- **中文/英文标题**：Phi-4-Reasoning-Vision-15B；Phi-4-reasoning-vision-15B Technical Report；FrogNano-4B；Phi-4 Technical Report
- **发布机构**：Microsoft（Microsoft Research / Foundry）
- **模型名称/系列**：Phi-4-Reasoning-Vision-15B；FrogNano-4B-2609；Fara-7B；Phi-4
- **发布日期**：Phi-4-RV **2026-03-04**（TR `2603.03975v1`）；FrogNano **2026-09-22**（TR `aka.ms/frognano-tech-report`）；Phi-4 **2024-12-12**（`2412.08905v1`）；Fara-7B **2025-11-24**（`2511.19663v1`）。**本窗口无新报告**（今日 `id_list` 复核四 ID 无版本变化；arXiv “Microsoft Phi” sweep 窗口内 0）。
- **核心参数**：Phi-4-RV **15B**；**16,384-token context**；Phi-4-Reasoning backbone + SigLIP-2 mid-fusion；FrogNano ~4B、~131K、hybrid Gated DeltaNet/gated-attention；训练数据未公开。
- **主要创新点**：multimodal reasoning（think/nothink）、GUI grounding/computer-use、FrogNano RL（TaskPilot + executable rewards）。
- **链接**：[Phi-4-RV arXiv:2603.03975](https://arxiv.org/abs/2603.03975)；[HF 卡](https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B)；[FrogNano TR](https://aka.ms/frognano-tech-report)；[Phi-4 arXiv:2412.08905](https://arxiv.org/abs/2412.08905)。**注：HF 卡仍标 “Paper 2511.19663”，但该 arXiv ID 实际是 Fara-7B，不是 Phi-4-reasoning-vision；官方 TR 为 `2603.03975`（沿用 wiki 2026-11-29 的纠正）。**

### 11. Apple

- **中文/英文标题**：Apple Intelligence Foundation Language Models Tech Report 2025；Introducing Siri AI
- **发布机构**：Apple
- **模型名称/系列**：AFM（~3B on-device + server PT-MoE）；AFM 3 / Siri AI（产品口径）
- **发布日期**：Tech Report 2025 **July 2025**（`2507.13575v3`）。**本窗口无新 AFM 技术报告**（ML Research 页复核：近刊为 NeurIPS 等常规研究论文，无新 AFM 报告；`id_list` 复核无版本变化）。
- **核心参数**：on-device ~3B；server PT-MoE；KV-cache sharing + 2-bit QAT；训练数据未公开。
- **主要创新点**：PT-MoE、KV-cache sharing、2-bit QAT、Private Cloud Compute、SFT + async RL。
- **链接**：[AFM Tech Report 2025](https://machinelearning.apple.com/research/apple-foundation-models-tech-report-2025)；[arXiv:2507.13575](https://arxiv.org/abs/2507.13575)；[Apple ML Research](https://machinelearning.apple.com/research)。

### 12. NVIDIA

- **中文/英文标题**：Nemotron 3.5 Embed and Rerank：面向多模态与多语言检索的开放 SOTA 模型；What RL on Expert-Built Tasks Teaches Nemotron 3.5 Super
- **发布机构**：NVIDIA
- **模型名称/系列**：Nemotron 3.5 Embed / Rerank（8B、1B）；Nemotron 3.5 Super（120B/12B）；Nemotron 3.5 Bolt；Nemotron-Labs-Sigma
- **发布日期**：**Nemotron 3.5 Embed and Rerank 2026-12-01**（`2612.02850v1`，今日 id_list 复核无版本变化）；Nemotron 3.5 Super **2026-11-17**（`2611.22161v1`）。**本窗口无新模型技术报告**（Technical Blog Dec 4 两篇为 NIM 调优与 Tensor Flop Utilization 博客、Dec 2 为 Nemotron 后训练应用博客，均非模型卡/技术报告）。
- **核心参数**：Embed/Rerank **8B 与 1B**、open-weight、multilingual text + visual document retrieval + reranking，上下文/训练数据未在摘要给出；Nemotron 3.5 Super **120B total / 12B active**、hybrid MoE+Mamba、1M ctx、NVFP4、纯 RL（CISPO rank-32 LoRA via Tinker）。
- **主要创新点**：**Embed/Rerank**：document-image 扩展且保留文本 embedding（复用文本索引）、retrieval-aware pruning + distillation、pointwise rerank；**Super**：hybrid MoE+Mamba、纯 RL 后训练（无 SFT）、RL scaling 单调提升。
- **链接**：[Nemotron 3.5 Embed and Rerank arXiv:2612.02850](https://arxiv.org/abs/2612.02850)；[Nemotron 3.5 Super arXiv:2611.22161](https://arxiv.org/abs/2611.22161)；[NVIDIA Technical Blog](https://developer.nvidia.com/blog)；[HF NVIDIA](https://huggingface.co/nvidia)。

### 13. xAI (Grok)

- **中文/英文标题**：Introducing Grok 4.7
- **发布机构**：xAI (SpaceX Super Intelligence LLC)
- **模型名称/系列**：Grok 4.7
- **发布日期**：**2026-09-21**。**本窗口无新报告**；**本日 x.ai 未现场复核**，沿用基线。
- **核心参数**：参数量**未公开**；2× faster at half price（$2/M in、$6/M out）；CursorBench 4.0 46.3%；DeepSWE v1.1 71.0%；训练数据未公开。
- **主要创新点**：更长 RL、multi-hour terminal tasks、长上下文管理、self-verification。
- **链接**：[x.ai/news](https://x.ai/news)；[Grok 4.7](https://x.ai/news/grok-4-7)。**非 arXiv。**

### 14. Amazon (Amazon Nova)

- **中文/英文标题**：Amazon Nova 2；Nova Act；Nova Forge
- **发布机构**：Amazon Web Services (AWS)
- **模型名称/系列**：Nova 2 Lite / Nova 2 Sonic / Nova 2.5 Sonic；Nova Act；Nova Forge
- **发布日期**：Nova 2 **2025-12-02**（AWS 博客口径）。**本窗口无新模型**（Nova 页复核：页面 “What's new” 仍为 Nova Act GA / Nova Forge / Nova 2 Lite / Nova 2 Sonic 既有条目）。
- **核心参数**：参数量**未披露**；Nova 2 Lite 1M ctx + extended thinking；Nova 2 Sonic speech-to-speech；多模态 text+image+video+speech。
- **主要创新点**：speech-to-speech、1M、extended thinking、computer-use agents（Nova Act）、build-your-own frontier（Nova Forge）。
- **链接**：[Amazon Nova](https://aws.amazon.com/nova/)；[Nova Models](https://aws.amazon.com/nova/models/)。**非 arXiv。**

### 15. Zhipu AI (GLM / ChatGLM)

- **中文/英文标题**：GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜
- **发布机构**：Zhipu AI（Z.AI / 智谱）
- **模型名称/系列**：GLM-5.4（Loop Transformer，~750B 基座）；GLM-5.3；GLM-5
- **发布日期**：**GLM-5.4 2026-11-22**。**本窗口无新报告**；**本日 z.ai 未现场复核（webfetch 空响应；curl 仅返回 JS 壳）**，沿用基线（arXiv “Zhipu GLM” sweep 窗口内 0；GLM-5 arXiv `2602.15763v2` 今日复核无版本变化）。
- **核心参数**：~750B 基座；loop 28 层×2；1M ctx + 128K output；continued training（非 from-scratch）；整体训练计算量 +~10%。
- **主要创新点**：Loop Transformer、gated progressive updates、KV 全局共享 + 滑窗、稀疏索引复用、Scaling Correctness。
- **链接**：[GLM-5.4 官方](https://www.zhipuai.cn/zh/research/164)；[GLM-5 arXiv:2602.15763](https://arxiv.org/abs/2602.15763)。**GLM-5.4 非 arXiv。**

### 16. InternLM (Shanghai AI Lab)

- **中文/英文标题**：Sage S2.1 Flash Technical Report
- **发布机构**：Shanghai AI Laboratory（书生 / InternLM）
- **模型名称/系列**：InternLM Sage（Sage S2.1 Flash，320B MoE；Sage SciPerception）
- **发布日期**：**2026-11-16**（`2611.21072v2`）。**本窗口无新模型报告**（GitHub 复核：`xtuner` 更新 Dec 5、`lmdeploy` Dec 4，均为工具链更新；arXiv “InternLM” sweep 窗口内 0）。
- **核心参数**：320B MoE；科学多模态；MIT 开放权重；训练数据未公开。
- **主要创新点**：verifiable-environment post-training、agentic 后训练、Sage SciPerception（>10 类科学输入）。
- **链接**：[arXiv:2611.21072](https://arxiv.org/abs/2611.21072)；[GitHub InternLM](https://github.com/InternLM)；[HF internlm](https://huggingface.co/internlm)。

### 17. Moonshot AI (Kimi)

- **中文/英文标题**：Kimi K3.1 Pro；Kimi K3 技术报告
- **发布机构**：Moonshot AI
- **模型名称/系列**：Kimi K3.1 Pro / K3.1 Pro Highspeed；Kimi K3
- **发布日期**：K3.1 Pro **2026-10-24**；K3 **2026-07-16**。**本窗口无新报告**（Kimi 官方博客页复核：仍为 K3.1 Pro 发布文，完整权重 “by Nov 4” 口径不变）。
- **核心参数**：K3.1 Pro ~3T-class（post-trained version of K3，substantially larger post-training compute）；native vision；**1M ctx**；训练数据未公开。
- **主要创新点**：KDA + MLA + DSA（K3 基座）、Stable LatentMoE 16/896、joint RL across hundreds of domains、long-horizon agentic；K3.1 Pro 针对 factual accuracy（Hallu Bench claim-level 23.4%→8.3%，自报）与 cyber 数据移除（xdev-bench-hard 90.5%→81.0% pass@3，移除组 vs 未移除组，自报）。
- **链接**：[Kimi K3.1 Pro](https://www.kimi.ai/blog/kimi-k3-1-pro)；[Kimi K3](https://www.kimi.ai/blog/kimi-k3)；[GitHub MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3)。

### 18. StepFun（阶跃星辰）

- **中文/英文标题**：Step 5 Preview；Inside Step 5 Preview
- **发布机构**：StepFun
- **模型名称/系列**：Step 5（600B/27B）；StepAudio 3 家族
- **发布日期**：Step 5 Preview（官方页/repo；GitHub updated 2026-11-09）。**本窗口无新报告**（平台博客 “Inside Step 5 Preview” 复核成功，文章日期 **Oct 15, 2026**，内容与基线一致）。
- **核心参数**：600B total / 27B active sparse MoE；1M ctx in+out；Sparse GQA；Gated Sliding Window + sparse full attention；MTP；训练数据未公开。
- **主要创新点**：agent-native data synthesis、RL for long rollouts、Sparse GQA、1M、MTP。
- **链接**：[Step 5 Preview](https://www.stepfun.com/step-5-preview)；[Inside Step 5 Preview](https://platform.stepfun.ai/blog/inside-step-5-preview)；[GitHub stepfun-ai/Step-5-Preview](https://github.com/stepfun-ai/Step-5-Preview)。**非 arXiv。**

### 19. ByteDance（豆包 / Doubao）

- **中文/英文标题**：Seed2.0 Model Card: Towards Intelligence Frontier for Real-World Complexity；EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments；Introducing Seed Audio 1.5
- **发布机构**：ByteDance Seed（豆包 / Doubao）
- **模型名称/系列**：Seed2.0 / Seed2.1；SeedRealtime；Seedream 5.5；Seedance 2.5；Seed Audio 1.0 / 1.5；Seed3D
- **发布日期**：Seed2.0 **2026-06-30**（`2607.00248v1`）；EdgeBench **2026-07-07**（`2607.05155v1`）；Seedream 5.5 **2026-11-09**；**Seed Audio 1.5 2026-11-30**（博客）。**本窗口无新 LLM 技术报告**（Seed 研究页复核：博客最新仍 Seed Audio 1.5；公开论文最新仍 Recycler，Oct 25；arXiv “ByteDance Seed” sweep 窗口内 0）。
- **核心参数**：Seed2.0 参数量**未公开**；Seed Audio 1.5：最长 6 分钟音频生成、多轨分离；训练数据未公开。
- **主要创新点**：real-world environment learning（EdgeBench log-sigmoid scaling law，R²=0.998）、多模态生成（Seedream/Seedance/Seed Audio）、SeedRealtime 全双工。
- **链接**：[Seed2.0 arXiv:2607.00248](https://arxiv.org/abs/2607.00248)；[EdgeBench arXiv:2607.05155](https://arxiv.org/abs/2607.05155)；[ByteDance Seed](https://seed.bytedance.com/en/research)。**Seed Audio 1.5 为官方博客，非技术报告。**

---

## 标记说明（限制与口径）

- **参数/训练数据缺失**：OpenAI GPT-6.2、Anthropic Fable/Mythos 5.2、Gemini 4、Apple AFM、Qwen4-Max（训练数据）、Kimi K3.1、Mistral Large 4（训练数据总量）、Amazon Nova 2、xAI Grok 4.7、Meta Muse/LLaMA 4、StepFun Step 5（训练数据）、ByteDance Seed2.0、InternLM Sage（训练数据）、NVIDIA Nemotron 3.5 Embed/Rerank（训练数据与上下文）等**参数量/训练数据量多为厂商自报或未公开**。**指标均为厂商自报；未读全文做独立复现；部分口径不可横比。**
- **本窗口结论**：**无 2026-12-05→06 新首发，无 12-01→03 漏录**（Dec 1–3 技术关键词 29 条 + 机构名 sweep 已筛查；Nemotron Embed 与 Crashtral 已于 12-05 基线收录）；`id_list` 复核 19 ID 无版本变化；Microsoft Phi HF 卡 “Paper 2511.19663” 仍与实际 arXiv 内容（Fara-7B）不符，官方 TR 为 `2603.03975`。
- **抓取失败/未能现场复核**：`research.meta.ai`/`ai.meta.com`/`mistral.ai`/`x.ai`（curl 超时 exit 28）、`z.ai`/`qwen.ai`/`www.baichuan-ai.com`（webfetch 空响应，curl 仅 JS 壳）、NVIDIA newsroom。StepFun 平台博客本日复核成功。**对应链接在可达时单独验证；无一手来源者如实说明，不臆造。**
- **无 arXiv technical report 的机构/模型**：OpenAI（系统卡 PDF）、Anthropic（系统卡 PDF）、Google Gemini 4（Model Card + Safety Report）、Apple AFM（Tech Report 2025 有 arXiv；AFM3 无新 arXiv）、Qwen4-Max（社区博客）、Meta Muse（eval report/model card）、xAI Grok 4.7（官方页）、Amazon Nova 2（AWS 博客/服务页）、Zhipu GLM-5.4（官方 blog）、Kimi K3.1（博客 + GitHub PDF）、StepFun Step 5（官方 blog + GitHub）、ByteDance Seed 生成模型（官方 blog）、DeepSeek V4.1-Flash（官方 PDF）、Mistral Large 4/Clipstral（alphaXiv）。
- **有 arXiv 一手技术报告（今日 `id_list` 复核，19 ID 无版本变化）**：DeepSeek-V4 `2606.19348v1`；NVIDIA Nemotron Super `2611.22161v1` + Embed/Rerank `2612.02850v1` + Labs-Sigma `2610.02665v2` + VisualCreation `2611.31358v1`；InternLM Sage `2611.21072v2`；Yi `2403.04652v3` + Yi-Lightning `2412.01253v5`；Baichuan-M3 `2602.06570v1` + M2 `2509.02208v1` + Omni `2501.15368v1`；Microsoft Phi-4 `2412.08905v1` + Phi-4-reasoning-vision `2603.03975v1` + Fara-7B `2511.19663v1`；Apple AFM `2507.13575v3`；GLM-5 `2602.15763v2`；ByteDance Seed2.0 `2607.00248v1` + EdgeBench `2607.05155v1`；Mistral Crashtral `2612.04257v1`。
- **重点关注六维**已逐家覆盖：**新架构（MoE / Mamba / Hybrid / Sparse / Loop）**、**训练方法（pre-training / post-training / alignment / RL）**、**Scaling Law / 缩放分析**、**多模态**、**长上下文**、**推理模型 / reasoning**。**不构成投资建议。**
