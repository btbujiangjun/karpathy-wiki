---
title: LLM 技术报告速览 — 2026-12-29
type: synthesis
created: 2026-12-29
updated: 2026-12-29
sources: [anthropic.com/news, anthropic.com/claude-opus-5-6-and-sonnet-5-6, anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card, anthropic.com/research/aligning-claude, openai.com/news, openai.com/index/introducing-gpt-6-2-cyber, deploymentsafety.openai.com/gpt-6-2-cyber, deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium, mistral.ai/news/mistral-5, huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview, huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview, kimi.com/blog/kimi-k3-2-flash, research.nvidia.com/labs/nemotron/nemotron-cascade-3, research.nvidia.com/labs/nemotron/dory2.0, huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B, huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16, zhipuai.cn/zh/research/164, huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct, arxiv.org/abs/2609.10715, arxiv.org/abs/2610.12582, arxiv.org/abs/2606.19348, platform.stepfun.ai/blog/inside-step-5-preview, api-docs.deepseek.com/zh-cn/updates, qwenlm.github.io, seed.bytedance.com/en/research, export.arxiv.org/api/query]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, moe, mamba, hybrid-architecture, sparse-attention, loop-transformer, reasoning, long-context, multimodal, scaling-law, alignment, rl, cybersecurity, open-weights, daily-digest]
---

# LLM 技术报告速览 — 2026-12-29

> 覆盖目标机构（19 家）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun（阶跃星辰）、ByteDance（豆包/Doubao）。
> **核验时间：2026-12-29（周二）**。本期为**增量复核**（基线：`[[synthesis/2026-12-28/tech-report-digest]]`）。
> 重点关注：①新架构（MoE/Mamba/Hybrid/Sparse/Loop）②训练方法（pre-training/post-training/alignment/RL）③Scaling Law/缩放分析 ④多模态 ⑤长上下文 ⑥推理/reasoning model。

## 方法与局限（honesty）

- 本环境 `websearch` 不可用（多次 cancelled）；改用 `webfetch/curl` 直接核验官方新闻/博客/API 更新页/HF 模型卡，以及 arXiv Export API。
- arXiv API 对 `submittedDate:[202612260000 TO 202612292359]` + `all:"technical report"` / `all:"system card"` 的查询在本次返回空结果（可能受索引滞后/查询窗口影响）；另查近期 `cs.CL technical report` 列表最新可见仍为 2026-12-24 附近（如 `FactorLLM1.0` 2612.41077），**未见 19 家目标机构在 2026-12-26→29 窗口新增一手 flagship Technical Report / System Card 首发**（不排除索引延迟）。
- 部分官网本次超时/不可达：Mistral news 页面、x.ai/news、ai.meta.com/blog、platform.stepfun.ai/blog（首次超时后重试成功）、ByteDance Seed 页面可达但无新 LLM tech report。对这些机构以“最新可验证公开材料”标注。
- 参数/训练数据/上下文若官方未公开，明确标注“未公开/未披露”；指标均为厂商/作者自报，未独立复现。

## 本窗口增量结论（2026-12-28→2026-12-29）

- **未确认新增一手旗舰 Tech Report / System Card / Model Card 首发**（19 家目标机构）。
- 可确认的近期最新一手材料仍主要集中在 2026-12-16→12-22 窗口（见上期 digest）；本日复核到的状态变化：NVIDIA Dory2.0 系列 HF 页面仍在 2026-12-28 更新（模型文件/元数据刷新，非新报告）；Anthropic/OpenAI/DeepMind/DeepSeek/Kimi 官方页无 12-28/29 新模型报告条目。
- 因此本期给出“最新可验证报告/卡片”分机构索引，供日常跟踪。

## 重点条目（最新可验证，按相关性）

### 1) Claude Opus 5.6 / Sonnet 5.6 系统卡
- **中文标题 / English Title**：Claude Opus 5.6 与 Claude Sonnet 5.6 / Introducing Claude Opus 5.6 and Claude Sonnet 5.6（含 System Card）
- **发布机构**：Anthropic
- **模型名称/系列**：Claude Opus 5.6；Claude Sonnet 5.6
- **发布日期**：2026-12-21
- **核心参数**：参数量/架构/训练数据/上下文长度未在公告正文披露（未公开）；定价与 5.5 同档；Sonnet 5.6 为 claude.ai Free 默认模型。
- **主要创新点**：视觉/空间/3D 与交互 artifact 能力显著提升；更强的“尽责”行为（更多读源与自检）；产品侧引入 Claude Duet、Claude 3D Builds；高风险领域（bio/cyber/AI R&D/crypto）触发重定向护栏，Opus 5.6 通用发布因防护强化而推迟。属于 alignment/safety + multimodal/agentic 能力迭代（系统卡为一手安全材料）。
- **arXiv/论文链接**：[公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)；[System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)（非 arXiv）。

### 2) Anthropic 对齐方法双技术报告
- **中文标题 / English Title**：分享我们当前对 Claude 的对齐方法 / Sharing our current approach to aligning Claude
- **发布机构**：Anthropic Alignment Team
- **模型名称/系列**：Claude 系列（方法论报告，非单一模型发布）
- **发布日期**：2026-12-21
- **核心参数**：不适用（方法报告）；无模型参数/训练数据规模。
- **主要创新点**：pretraining/SFT/RL 三阶段对齐干预全覆盖；公开“方法会变”的证据（如 inoculation prompting 因收益下降被缩减）；评估侧覆盖说谎、作弊、鲁莽行动等，承认隐蔽失败与评估难度上升。对 alignment/RL/post-training 治理有直接参考价值。
- **arXiv/论文链接**：[总览](https://www.anthropic.com/research/aligning-claude)；[训练干预](https://alignment.anthropic.com/training/interventions/)；[评估](https://alignment.anthropic.com/training/evaluations/)（非 arXiv）。

### 3) GPT-6.2 Cyber 系统卡（网络安全 frontier）
- **中文标题 / English Title**：GPT-6.2 Cyber 与 Daybreak 中的网络安全关键模型 / Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.2 Cyber（另同批提及 GPT-6.3 Astra / GPT-6 Astra / GPT-6.1 Sol 分层访问）
- **发布日期**：2026-12-21
- **核心参数**：参数量/架构/训练数据/上下文未公开；面向 Daybreak Red 选定客户（含 Amazon Bedrock）受控访问。
- **主要创新点**：面向真实网络安全研究的 agentic 能力（漏洞利用到修复、编译后二进制/固件分析、补丁鲁棒性红测）；Daybreak Red/Blue 分层治理。厂商披露 ExploitBench Plus ACE 82.7%（对比 Gemini Titanium 63.5%、Mythos 5.2 36.5%，自报）。
- **arXiv/论文链接**：[公告](https://openai.com/index/introducing-gpt-6-2-cyber/)；[System Card](https://deploymentsafety.openai.com/gpt-6-2-cyber)（非 arXiv）。

### 4) Gemini Titanium（网络安全 frontier 模型 + 安全报告）
- **中文标题 / English Title**：推进前沿网络防御的 Gemini Titanium / Advancing frontier cyber defense with Gemini Titanium
- **发布机构**：Google DeepMind / Google
- **模型名称/系列**：Gemini Titanium（Fairwind Beacon 层级访问）
- **发布日期**：2026-12-16
- **核心参数**：参数量/训练数据/上下文/架构未公开；API 定价 $6/M input tokens、$30/M output tokens（官方页披露）。
- **主要创新点**：端到端网络防御/攻防评测能力（漏洞发现、利用验证、渗透测试、补丁、逆向、SecOps、AI red teaming）；SEC-bench Pro 92.2% pass@1、ExploitBench PLUS 63.5% ACE、SRE-Bench 99.2%、WebExploitBench v1.2 / 内部 pentest 提升等（均厂商自报）；安全侧强调 CBRN/anti-distillation 核心护栏与 prompt-injection 抵抗（报告/页面自报）。
- **arXiv/论文链接**：[博客](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)；[Safety & Security Report PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf)（非 arXiv）。

### 5) Mistral 5 Flash / Nano（NemoChonk，联合预训练）
- **中文标题 / English Title**：Mistral 5：Nano 与 Flash / Mistral 5. Nano and Flash
- **发布机构**：Mistral AI（与 NVIDIA / Nemotron Coalition 联合预训练）
- **模型名称/系列**：Mistral 5 Flash Preview（`mistralai/NemoChonk-Flash-422B-A24B-Preview`）；Mistral 5 Nano Preview（`mistralai/NemoChonk-Nano-95B-A7B-Preview`）
- **发布日期**：2026-12-17（官方博客）；HF 权重 2026-12-16 创建
- **核心参数**：Flash 422.1B total / 24.1B active MoE，1M context，text+image 输入；Nano 95.2B total / 6.7B active，1M context，MXFP4，单卡 H100/H200 可跑；训练数据量/完整架构细节未公开。
- **主要创新点**：跨公司联合预训练（Mistral+NVIDIA DSX）；效率 Pareto（小 active 对标大模型）；可调 reasoning effort（Low/High/Max）；安全拒答与 cyber 能力宣称（AA Cyber Index 65.0，厂商引用）。
- **arXiv/论文链接**：[博客](https://mistral.ai/news/mistral-5/)；[HF Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)；[HF Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)（Preview，未见独立 arXiv technical report）。

### 6) Kimi K3.2 Flash（成本效率/多模态/长上下文）
- **中文标题 / English Title**：Kimi K3.2 Flash 技术博客 / Kimi K3.2 Flash Tech Blog
- **发布机构**：Moonshot AI（月之暗面）
- **模型名称/系列**：Kimi K3.2 Flash（K3 家族 Flash）
- **发布日期**：2026-12-22
- **核心参数**：参数量未披露；1M context window；原生 image+video 输入；定价 $0.30/$1.20 per M input/output tokens（缓存输入 $0.006）；适配华为昇腾 950DT / T-Head 桎梏 M890。
- **主要创新点**：面向高频 agentic/文档/抽取/实时助手场景的速度成本优化；支持 K3.1 Pro 编排 + K3.2 Flash 并行子任务分工；官方自述局限含过度解释/Max effort 过度思考。
- **arXiv/论文链接**：[博客](https://www.kimi.com/en/blog/kimi-k3-2-flash)（非 arXiv；HF 暂无 K3.2 权重）。

### 7) NVIDIA Nemotron-Labs Cascade-3-30B-A3B（MoE+Mamba hybrid, agentic）
- **中文标题 / English Title**：Nemotron-Labs Cascade-3：面向 Agentic Coding 的开放 30B MoE / Nemotron-Labs Cascade-3
- **发布机构**：NVIDIA (Nemotron Labs)
- **模型名称/系列**：Nemotron-Labs-Cascade-3-30B-A3B（基座 Nemotron-3-Nano-30B-A3B-Base-BF16）
- **发布日期**：2026-12-18（博客/HF）
- **核心参数**：30B total / 3B active MoE；Nemotron-H hybrid（Mamba SSM + MoE）；`max_position_embeddings` 1,048,576（1M）；OpenMDW 1.1；训练数据总量未公开。
- **主要创新点**：近 100 万 SWE/终端/前端/网络安全/3D 创作环境与任务；Cascade RL + 多领域 on-policy distillation（MOPD）；模型卡自报 Terminal-Bench 2.1 85.3、SWE Verified 75.7、AIME26 93.8、BrowseComp 70.5、CyberGym 74.5。
- **arXiv/论文链接**：[博客](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)；[HF](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)；**完整技术报告官方称“soon”，截至本次核验未发布**（非 arXiv）。

### 8) NVIDIA Dory2.0 4B（Looped / recurrent-depth LM）
- **中文标题 / English Title**：Dory2.0 4B：自我教学的 Looped 语言模型 / Dory2.0 4B: A Looped Language Model That Teaches Itself（论文：One Model to Loop Them All）
- **发布机构**：NVIDIA (Nemotron Labs)
- **模型名称/系列**：NVIDIA-Nemotron-Labs-Dory2.0-4B（BF16/NVFP4/GGUF）
- **发布日期**：模型/博客 2026-12-22；论文 arXiv 2026-10-08
- **核心参数**：4B 参数；loopted hybrid Gated DeltaProduct (GDP) + attention；14 层输入 + 24 层共享循环块（k=1→4）+ 14 层输出；上下文最高 256K；仅英文；OpenMDW 1.1。
- **主要创新点**：Elastic Latent Recurrence（单 checkpoint 支持 k=1-4 变算力推理）；AIME25 从 74.8（k=1）到 94.6（k=4）自报；面向小模型通过 recurrent depth 提升 reasoning 的 scaling 路线。
- **arXiv/论文链接**：[博客](https://research.nvidia.com/labs/nemotron/dory2.0/)；[HF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)；[arXiv:2610.12582](https://arxiv.org/abs/2610.12582)。

### 9) Zhipu GLM-5.4（Loop Transformer，泛 Coding）
- **中文标题 / English Title**：GLM-5.4：瞄向泛 Coding，首个 Loop Transformer 带来的惊喜 / GLM-5.4
- **发布机构**：Zhipu AI（智谱）
- **模型名称/系列**：GLM-5.4（GLM 系列旗舰）
- **发布日期**：2026-11-22（研究页）
- **核心参数**：官方未公布完整参数表；页面称“750B 规模模型”做了循环改造实验并称智能水平达到 2-3T 级模型效果（厂商口径，非等同参数量）；上下文未单独给出统一数字；已接入 GLM Coding Plan/ZCode 等。
- **主要创新点**：Loop Transformer（共享层循环执行，提升有效深度/推理）；门控渐进更新、KV cache 全局共享+滑窗独立、复用稀疏注意力索引；“泛 Coding”向视频/3D/工程建模扩展；推理链越长收益越大、输出 token 可下降（30B 同参对比自报）。
- **arXiv/论文链接**：[研究页](https://www.zhipuai.cn/zh/research/164)（非 arXiv）。

### 10) InternLM Sage-NCP-Preview-9B（Next-Concept Prediction）
- **中文标题 / English Title**：Sage-NCP-Preview-9B：下一概念预测预览模型 / Sage-NCP-Preview-9B
- **发布机构**：InternLM（Shanghai AI Lab / 上海 AI Lab）
- **模型名称/系列**：Sage-NCP-Preview-9B-Base / Instruct（及预训练 checkpoints）
- **发布日期**：HF 2026-12-22→24 更新（模型卡）；论文 arXiv 2026-09-11
- **核心参数**：8.9B dense（HF tags）；20T tokens（模型卡口径，需以论文/卡片为准）；NCP（Next-Concept Prediction）四 token 概念预测；Gated DeltaNet + MLA 混合（上期 digest 记录）；长上下文（262K，前期资料口径）。
- **主要创新点**：从 next-token 向 next-concept prediction 推进；hybrid linear attention + MLA 兼顾效率与长上下文；面向推理/agentic 的预训练范式探索。
- **arXiv/论文链接**：[HF Instruct](https://huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct)；[arXiv:2609.10715](https://arxiv.org/abs/2609.10715)。

## 分机构最新可验证状态（19 家）

| 机构 | 最新可验证一手技术报告/系统卡/模型卡（截至 2026-12-29） | 发布日期 | 备注 |
|---|---|---|---|
| DeepSeek | DeepSeek-V4.1-Flash-1214（API/产品更新日志）；旗舰技术报告仍见 DeepSeek-V4 `arXiv:2606.19348` | 2026-12-14 / 2026-06 | 本窗口无新 tech report；更新日志非正式 technical report |
| OpenAI | GPT-6.2 Cyber System Card / 发布页 | 2026-12-21 | 本窗口无新增 |
| Meta AI (LLaMA) | 官方博客本次超时，未确认 12 月新增 Llama tech report | 未确认 | 需后续复核 ai.meta.com/blog |
| Google DeepMind (Gemini) | Gemini Titanium 博客 + Safety & Security Report | 2026-12-16 | 本窗口无新增 |
| Anthropic (Claude) | Claude Opus 5.6 / Sonnet 5.6 System Card + 对齐双技术报告 | 2026-12-21 | 本窗口无新增 |
| Mistral AI | Mistral 5 Nano/Flash（NemoChonk）博客+HF 模型卡 | 2026-12-17 | 新闻页本次超时，HF/上期材料可验证；无独立 arXiv report |
| Qwen (Alibaba) | Qwen3 技术博客历史页可达（qwenlm.github.io 跳转提示）；本次未确认 12 月新 tech report | 未确认新增 | qwen.ai/blog 需后续复核 |
| Yi (01.AI) | 官网新闻仍以 Yi-Lightning 为主（页面可见） | 2024 量级（页面未见新报告） | 未确认新 tech report |
| Baichuan | 官网本次未抓到可验证新报告页 | 未确认 | 需后续复核 |
| Microsoft (Phi) | 本次未确认 Phi 新 technical report / system card | 未确认新增 | Azure blog 非结构化模型卡来源 |
| Apple | 本次未确认 AFM/Apple Foundation Model 新 tech report | 未确认新增 | machinelearning.apple.com 需后续复核 |
| NVIDIA | Nemotron-Labs Cascade-3-30B-A3B（博客+HF，报告待发）；Dory2.0（博客+HF+arXiv） | 2026-12-18 / 2026-12-22 | Dory2.0 HF 12-28 有更新但非新报告 |
| xAI (Grok) | x.ai/news 本次超时，未确认新增 | 未确认 | 上期已知 Grok 4.7/后续材料需复核 |
| Amazon (Amazon Nova) | Nova 官方页可达，本次未见新模型 technical report 条目 | 未确认新增 | 页面为产品总览 |
| Zhipu AI (GLM/ChatGLM) | GLM-5.4 研究页（Loop Transformer） | 2026-11-22 | 本窗口无新增 |
| InternLM (Shanghai AI Lab) | Sage-NCP-Preview-9B HF + arXiv:2609.10715 | 2026-12-22~24 / 2026-09-11 | 模型发布在窗口内但论文早于窗口 |
| Moonshot AI (Kimi) | Kimi K3.2 Flash 技术博客 | 2026-12-22 | 本窗口无新增 |
| StepFun（阶跃星辰） | Step 5 Preview 技术博客（架构+训练） | 2026-10-15（页面日期） | 技术博客含大量训练/架构细节；非 arXiv；本次页面可达 |
| ByteDance（豆包/Doubao/Seed） | Seed 研究页最新可见 LLM 相关为 Seed2.0 Model Card（2026-06-30 页面条目）/近期多为 3D/音视频 | 2026-06-30（LLM card 条目） | 本次未确认新 LLM tech report |

## 结论

- 2026-12-29 增量窗口：**无确认的 19 家目标机构新增一手 LLM/多模态旗舰 technical report/system card**。
- 近期最值得跟踪的“报告型”一手材料：Anthropic 5.6 System Card + 对齐双报告、OpenAI GPT-6.2 Cyber System Card、DeepMind Gemini Titanium safety report、Mistral 5 模型卡、Kimi K3.2 Flash 博客、NVIDIA Cascade-3/Dory2.0（Dory2.0 有 arXiv）、GLM-5.4 研究页、Sage-NCP 论文/HF。
- 下次复核优先：OpenAI/Anthropic/DeepMind 官方 system card 页、arXiv（补索引滞后）、Meta/xAI/Qwen/ByteDance 官方博客。

*注：本页为公开信息索引与核验记录，不构成投资建议；所有 benchmark 为原发布方自报。*
