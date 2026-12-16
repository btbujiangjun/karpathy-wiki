---
title: LLM 技术报告速览 — 2026-12-16
type: synthesis
created: 2026-12-16
updated: 2026-12-16
sources: [export.arxiv.org/api/query, blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2, blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4, deepmind.google/blog/rss.xml, developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents, huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16, huggingface.co/internlm/Sage-Decision-1.5-27B, huggingface.co/internlm/Sage-Med-Preview, arxiv.org/abs/2611.34575, seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control, huggingface.co/microsoft/Aion-1.0-Instruct-2.3B, huggingface.co/apple/FLiTo, openai.com/news, www.anthropic.com/news, www.deepseek.com, api-docs.deepseek.com/zh-cn/updates, ai.meta.com/blog, mistral.ai/news, x.ai/news, aws.amazon.com/nova, www.zhipuai.cn/zh/research/164, www.kimi.com/blog/kimi-k3-1-pro, platform.stepfun.ai/blog/inside-step-5-preview, machinelearning.apple.com/research, huggingface.co/api/models, news.google.com/rss/search]
tags: [tech-report, LLM, technical-report, system-card, model-card, ArXiv, decision-model, gemini-decision-2, lyria-4, nemotron-3.5-decision, sage-decision, sage-med, seed3d-3, aion, moe, mamba, hybrid-architecture, bidirectional-attention, gated-deltanet, sparse-attention, loop-transformer, reasoning, long-context, multimodal, scaling-law, alignment, rl, open-weights, daily-digest]
---

# LLM 技术报告速览 — 2026-12-16

> 各公司最新一手 **Tech Report / Technical Report / System Card / Model Card / 官方技术博客** 索引。
> **核验时间：2026-12-16（周三，10:45 CST 左右）**。覆盖目标机构（按给定顺序，共 **19 家**）：DeepSeek、OpenAI、Meta AI (LLaMA)、Google DeepMind (Gemini)、Anthropic (Claude)、Mistral AI、Qwen (Alibaba)、Yi (01.AI)、Baichuan、Microsoft (Phi)、Apple、NVIDIA、xAI (Grok)、Amazon (Amazon Nova)、Zhipu AI (GLM/ChatGLM)、InternLM (Shanghai AI Lab)、Moonshot AI (Kimi)、StepFun (阶跃星辰)、ByteDance (豆包/Doubao)。
> 上一期基线见 `[[synthesis/2026-12-15/tech-report-digest]]`（12-14 新增 DeepSeek-V4.1-Flash-1214）；今日 sibling 报告见 `[[synthesis/2026-12-16/arxiv-paper-check]]`、`[[synthesis/2026-12-16/arxiv-daily]]`、`[[synthesis/2026-12-16/arxiv-ai-search]]`。

## 方法与口径（honesty）

- **本环境 `websearch` 仍不可用**，改用等价 HTTPS 抓取（`urllib`）各公司官网 Newsroom/Research/Blog、官方 RSS、Hugging Face 组织 API / 模型卡、arXiv Export API 与 Google News RSS（仅作标题级弱补查）核验。
- **arXiv 核验（今日实测 2026-12-16）**：`submittedDate:[202612150000 TO 202612162359]` 下 `technical report OR system card OR model card` = **0**；`all:"system card"` = **0**；扩展到 `submittedDate:[202612140000 TO 202612162359]` + `all:"technical report"` = **13 篇**，逐条筛查均非 19 家目标机构的旗舰基础模型技术报告（Fish Audio Realtime1-Mini / Turn Detection、MANTA 医学、AutoMorph-Wide 视网膜、LinkAgent 机器人、AutoHuman、人形机器人数据等垂直/应用类）；`all:"system card" OR all:"model card"` Dec 14→16 = **0**。arXiv 机构词/标题词专项查询：`Seed3D` 最新仍 2.0（`2605.13862`），`Sage-Decision` = 0，`Nemotron 3.5 Decision` = 0，`Gemini Decision` 最新 12-07 第三方论文而非一手报告。与今日 sibling `[[synthesis/2026-12-16/arxiv-paper-check]]` 互证（其严格 24h 窗口 cs.AI 15 / cs.LG 14 / cs.IR 1，共 26 篇可见，均非目标机构旗舰模型技术报告；Dec 15 其余批次仍受公告 visibility lag 影响）。
- **本窗口（2026-12-15 → 2026-12-16）结论**：目标 19 家中 **11 家** 有新一手模型/模型卡/技术博客动态，**无新 arXiv Technical Report / System Card（0 篇）**；新增一手发布/更新 **6 项（4 家机构）**：
  1. **Google DeepMind — Gemini Decision 2**（2026-12-15，官方博客，非 arXiv）：决策模型（Decisions API），256K context，AA Decision Index 79，原生 text/image/audio/video/PDF；
  2. **Google DeepMind — Lyria 4**（2026-12-15，官方博客，非 arXiv）：音乐生成模型，48kHz / 最长 5 分钟，结构化 song plan、音频参考、分段/stem 编辑、SynthID；
  3. **NVIDIA — Nemotron 3.5 Decision 8B**（官方技术博客 2026-12-15；HF 模型卡 created 2026-11-06 / modified 2026-12-15，非 arXiv）：8.49B 决策模型，Ministral 3 dense Transformer + bidirectional attention，128K，BF16/NVFP4，OpenMDW 1.1；
  4. **InternLM（上海 AI Lab）— Sage-Decision-1.5 家族**（HF 创建 2026-12-15，非 arXiv）：0.8B/2B/4B/9B/27B，基于 Qwen3.5 / Qwen3.8，多模态原生 structured decision，27B 为 16 层 bidirectional full attention + 48 层 causal Gated DeltaNet，32K，Apache 2.0；
  5. **ByteDance Seed — Seed3D 3.0**（官方博客 2026-12-14，非 arXiv）：3D 生成基础模型，最高 4K geometry / 8K PBR textures，1–6 参考视图，5 档 geometry thinking effort，part-level refinement；
  6. **Microsoft — Aion-1.0-Instruct-2.3B**（HF 模型卡 created 2026-11-18 / modified 2026-12-14，补录；非 Phi 线、非 arXiv）：Windows 端侧 2.29B SLM，32K，hybrid 21 SWA + 7 full attention，MIT。
  另 **补录 1 篇基线**：**InternLM / 上海 AI Lab — Sage-Med-Preview**（arXiv `2611.34575`，v1 2026-11-25 / v2 2026-12-09；HF 模型卡 created 2026-11-27 / modified 2026-12-15）：35B total / 3B active 医学多模态 MoE，322.7M 候选记录，medical multimodal scaling laws 与 progressive curriculum。**Apple FLiTo**（HF 2026-12-14）为 image-to-3D 研究模型，**非 AFM 技术报告**，仅在边角记录。
- **核心主题：Decision Models（决策模型）集中发布**。本窗口 Gemini Decision 2、Nemotron 3.5 Decision、Sage-Decision-1.5 三连发，共同路线是**不做自回归文本生成，而是在一次 forward pass 内对候选选项输出校准概率/分数**（yes/no、choice、rubric score），用于 agent 路由、安全/策略检查、rerank、分类与 triage。模型卡 benchmark 表同时出现 Microsoft Decision 1.1、Jev 1.14、GPT-6 Luna (Decisions) 等，说明该品类已形成独立评测生态（Public Decision Index 0.3 / Vision Decision Index 0.3 / Artificial Analysis Decision Index v2.1）。
- **今日现场复核成功**：Google DeepMind Blog RSS（Dec 15：Gemini Decision 2、Lyria 4、Gemini 4 science case；最新旗舰仍 Gemini 4 Neon，2026-11-18）、NVIDIA Technical Blog WP-JSON（Dec 15：Nemotron 3.5 Decision；Dec 14 为 cuOpt / TensorRT-LLM infra 文）、HF 组织 API（nvidia / internlm / microsoft / apple / deepseek-ai / Qwen / mistralai / moonshotai / stepfun-ai / zai-org / baichuan-inc / 01-ai 等）、OpenAI News（Dec 15 三条 product/research/company 文，最新模型仍 Dec 11 GPT-6.3 Astra）、Anthropic News（Dec 15/16 安全、政策、经济指数、alignment blog 文，非模型）、ByteDance Seed 研究页与 Seed3D 3.0 博客、DeepSeek API 更新日志（最新仍 2026-12-14 1214）、Mistral News、Meta AI Blog、Kimi K3.1 Pro 页、智谱中文研究页、Apple ML Research、AWS Nova、StepFun 平台博客。
- **抓取失败/未复核（如实标注）**：`x.ai/news` 今日 HTTP 403；Google News RSS `site:x.ai after:2026-12-14` 无命中，第三方提到的 “Grok 1.6T EU filing（Dec 11）” 与 “Musk 1.8T looped Grok” 属媒体/传闻，**非 xAI 官方，未计入**。`qwen.ai` / `Baichuan` 官网为 JS 壳未复核正文，以 HF 组织 API 与 Google News RSS 补查；`z.ai/blog` 沿用 404，以中文研究页复核。`is` 之外的第三方媒体报道（如 Doubao Work 上线 Seed 2.2 Preview、GLM-5.5 延期、Kimi K4 延期）均为**未获官方一手确认的标题级弱证据**，仅在正文标注、不计入正式新增。
- **区分报告类型**：本页混收 **Technical Report（arXiv/PDF）** 与 **System Card / Model Card / 官方技术博客 / 官方更新日志**，逐条标注；“非 arXiv” 明确说明，不臆造 arXiv ID。
- **参数/训练数据缺失**：厂商未公开者标注“未公开”；指标均为厂商/作者自报；未做独立复现；部分口径不可横比。
- **语言/口径**：正文中文，专有名词/技术术语保留英文（Decision Model / MoE / Mamba / Hybrid / Gated DeltaNet / Bidirectional Attention / KV Cache / Scaling Law / RL / GRPO / SFT / Loop Transformer / native multimodal / SynthID 等）。每篇结构：**中文标题 + 英文标题 / 发布机构 / 模型名称/系列 / 发布日期 / 核心参数 / 主要创新点 / arXiv-论文链接**。
- **重点关注六维**：① 新架构（MoE / Mamba / Hybrid / Sparse / Loop / Decision 架构）；② 训练方法（pre-training / post-training / alignment / RL）；③ Scaling Law / 缩放分析；④ 多模态；⑤ 长上下文；⑥ 推理模型 / reasoning model。**本任务不触发 BM25。不构成投资建议。**

## 本窗口新增（2026-12-15 → 2026-12-16）逐篇详情

### A. 中文标题 / English Title
**Gemini Decision 2：前沿决策模型** / **Gemini Decision 2: A frontier decision model**

- **发布机构**：Google DeepMind / Google（作者 Felix Yu, Principal Scientist, Google DeepMind；Sarah McCarthy, Product Manager, Google DeepMind）
- **模型名称/系列**：Gemini Decision 2（`gemini-decision-2`，Gemini Decisions API 第二代；Gemini Decision 1 为 2026-11 首发）
- **发布日期**：**2026-12-15**（官方博客；Google AI Studio 可用，Gemini for business public preview）
- **核心参数**：模型参数量/架构/训练数据量**未公开**；**上下文 256K tokens**；原生支持 text / image / audio / video / PDF；定价 **$0.10 / 1M input tokens，$0 output tokens**（同一共享输入只计费一次，与问题数无关）；端到端延迟 **120–170 ms**；Artificial Analysis Decision Index **79**（与榜首并列；较 Decision 1 **+13 分**）；自 11 月上线 Decisions API 以来累计评分 **300 亿+ 次决策**（厂商口径）。
- **主要创新点**：
  - **一步式概率打分**：输入共享上下文 + 固定问题（yes/no 即 `noul`、`choice`、`score` rubric），直接返回每个选项的概率分数，不生成文本、无 output token 费用；可对同一输入并行问数百个问题；
  - **长上下文与多模态判断**：256K 长文档/转录评估（合同、PDF、多轮 agent 历史批量合规/rubric 检查）；图像/视频 grounding（agent 点击前验证屏幕状态、直接评分视频帧）；
  - **Agent 路由与工具选择**：选择模型/工具、是否升级深层 reasoning；可用于 search/RAG 单请求 rerank；
  - **生产落地**：YouTube 用 Decisions API 做推荐内容质量信号；Google Shopping 检索用其筛选可靠/价格合理的 offer；Early Access 团队用于长混合文档 triage、音频通话合规检查、视觉缺陷分级。
- **链接**：[Google 博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)；[DeepMind Blog](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)；[Decisions API 文档](https://aistudio.google.com/docs/decisions-api)；[Cloud 文档](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions)。**非 arXiv；未发现独立 Model Card / Technical Report，不臆造。**

### B. 中文标题 / English Title
**Lyria 4：把音乐生成演进为共同制作** / **Lyria 4: Evolving music generation into co-production**

- **发布机构**：Google DeepMind（Lyria Team）/ Google Labs
- **模型名称/系列**：Lyria 4（Lyria 系列最新；官方博客未给前代版本号与发布日期，不臆造）
- **发布日期**：**2026-12-15**（Google Flow Music、Gemini API、Google AI Studio、Gemini app 上线；Gemini for business API private preview）
- **核心参数**：参数量/训练数据量/上下文长度**未公开**；输出 **48kHz** 音频；曲目长度 **45 秒至 5 分钟**；先规划带时间戳的 song plan（结构、BPM、乐器、过渡、风格、歌词）；非 LLM 文本模型，属多模态音频生成模型。
- **主要创新点**：
  - **先规划再生成**：分析音频切分为带时间戳段落并识别乐器/过渡/速度/风格/歌词，生成结构化 song outline 后再合成音频；
  - **音频参考与多轮编辑**：支持上传 stem（鼓点/吉他/人声/哼唱旋律 5–20 秒）作为锚点；**section in-painting** 局部改歌词/编曲而不重生成全曲；**stem editing** 提取/替换/重配器；genre swap；跨语言歌词翻译（EN/ES/FR/IT/PT/JA）并保持人声音色、旋律与节奏；
  - **Responsibility**：全部生成/编辑曲目嵌入不可感知 **SynthID** audio watermark；按 YouTube/Google 有权使用的内容训练。
- **链接**：[DeepMind 博客](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)；[Google Flow Music 博客](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/)。**非 arXiv；无独立技术报告。**

### C. 中文标题 / English Title
**NVIDIA Nemotron 3.5 Decision：为 AI Agent 带来快速、准确的决策** / **NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents**

- **发布机构**：NVIDIA（作者 Udi Karpas、Mehran Maghoumi、Maryam Motamedi）
- **模型名称/系列**：NVIDIA Nemotron 3.5 Decision 8B（BF16 与 NVFP4；NVIDIA 首个 decision model）
- **发布日期**：官方技术博客 **2026-12-15**；HF 模型卡 repo created **2026-11-06**、lastModified **2026-12-15**（BF16 与 NVFP4 同步更新）
- **核心参数**：
  - **8.49B（8.49×10⁹）参数**；架构 **Ministral 3 dense Transformer with bidirectional attention**；base checkpoint `nvidia/Nemotron-Labs-Diffusion-8B`；BF16 / NVFP4；**最大输入 131,072 tokens（128K）**（每个 model read 含 state、instructions、候选选项与模板 tokens）；
  - 输入 text/JSON → 输出 JSON decisions / probabilities / scores；单次 forward pass 读取，默认每个问题独立读一次；BF16 权重约 **17 GB**，Ampere 及以上 GPU；
  - 训练数据：**>19M decision-training rows**（NVIDIA 数据 + 公开数据集/参考语料 + 合成数据；自动/人工/合成混合标注，多语言）；decision post-training token 规模桶为 **1B–10T tokens**（不含 base 预训练，精确总量未报告）；
  - License **OpenMDW 1.1**；
  - 性能（厂商/榜单口径）：Decision Index 上单张 RTX PRO 6000 **median latency ~18 ms/decision**（5B–10B 参数最快）；AA Decision Index v2.1 = **66**（NVFP4、throughput mode、DeepInfra endpoint）；Hugging Face Decision Index 0.4.1 full score **56.53**（NVFP4、throughput mode、1×RTX PRO 6000；public scale 70.61，private same-skills 62.44、new-domains 36.85 经重标定）。
- **主要创新点**：
  - **Decision model 范式**：接收 state（证据）+ question + options，直接对每个选项输出概率，不生成文本；支持 list choice、yes/no、ordered rubric score；
  - **双模式 attention layout**：**accurate mode**（默认 `state_sees_own_question`，state 与每个问题共同读，长输入更准）与 **throughput mode**（`state_sees_no_questions`，state 只编码一次，多问题共享，更快但可能降精度）；
  - **可后训练定制**：开放 BF16 权重与 NeMo AutoModel Decision fine-tuning recipe；早期伙伴 Docusign（LoRA 文档分类 F1 ~66→82%；法律基准一致率 ~93→94%）、Plurai（37.6→52.3%）、WRITER（lead scoring +17 pt）、SAP（发票流程 4,062 held-out 决策 98.7% 正确）、Thoughtworks（银行助手 59/66 hidden prompt injection、72/72 敏感数据，0.48s vs Nemotron 3.5 Lightning 14.2s）；
  - 与 NeMo Switchyard、OpenRouter、vLLM/SGLang/llama.cpp 等集成；应用场景为安全 gate、模型/工具路由、文档 triage、rerank、升级到更大模型/人工。
- **链接**：[NVIDIA 技术博客](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)；[HF BF16 模型卡](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)；[HF NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)；[API Catalog](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b)。**非 arXiv；官方博客 + HF 模型卡。**

### D. 中文标题 / English Title
**Sage-Decision-1.5：多模态原生结构化决策模型家族** / **Sage-Decision-1.5: A Multimodal Native Structured Decision Model Family**

- **发布机构**：Shanghai AI Laboratory / InternLM（书生）
- **模型名称/系列**：Sage-Decision-1.5（**0.8B / 2B / 4B / 9B / 27B** 五档；基于 `Qwen/Qwen3.5-0.8B/2B/4B/9B` 与 `Qwen/Qwen3.8-27B` fine-tune）
- **发布日期**：**2026-12-15**（HF 组织 `internlm` 五个 repo 创建；非 arXiv）
- **核心参数**：
  - 0.8B/2B/4B/9B/27B 五档；**Apache 2.0**；base 分别为 Qwen3.5 系列与 Qwen3.8-27B；
  - 27B 配置：**16 层 bidirectional full-attention + 48 层 causal Gated DeltaNet**（非因果全注意力 + 因果线性注意力混合）；`max_length` 默认 **32,768 tokens**（超限直接拒绝不截断）；每问题最多 **1,203 个候选选项**；输入 `state` + 命名 `questions` schema + 可选 `images`；
  - 训练数据量**未公开**；模型卡只说明经 decision tuning 修改权重并新增结构化 inference wrapper 与概率校准；
  - 性能（模型卡自报，Public Decision Index 0.3 / Public Vision Decision Index 0.3，37+11 benchmarks，110,087+12,210 requests）：
    - 27B **73.76** / **79.35**（Knowledge 62.99、Language 76.03、Retrieval 76.14、Tools 89.01、Arts 63.11）；9B 70.60/76.24；4B 68.63/75.61；2B 59.18/68.62；0.8B 50.82/58.71；
    - 同卡对比：GPT-6 Luna (Decisions) 47.34/59.89、Microsoft Decision 1.1 60.78/68.71、Gemini Decision 1 60.82/73.34、Jev 1.14 60.70/74.08（均为模型卡引用竞品口径）；
    - 27B held-out accuracy **83.67%**；温度校准后 ECE **1.22% → 0.94%**，NLL 0.4728 → 0.4691；ToolRet/BRIGHT Top-10 检索排序 **100% 保留**。
- **主要创新点**：
  - **Native structured decision**：一次 forward pass 对每个字段的候选符号 logits 做 softmax 并校准，返回 `choice` / `score`（期望值）/ `noul`（yes 概率） typed JSON 答案，**不调用 generate()、不采样自由文本**；
  - **混合 attention 架构**：全注意力层改为 bidirectional 以让 evidence 与问题/选项充分交互，Gated DeltaNet 层保持 causal（模型卡明确警告 causal-only wrapper 会显著降低精度）；
  - **Candidate probability calibration**：按 checkpoint 拟合全局温度 T（27B `T=1.13472393`）只校准候选概率与 confidence，不改变 argmax；
  - **多模态**：接受 images 列表做视觉决策（Vision Decision Index）。
- **链接**：[HF 模型卡 27B](https://huggingface.co/internlm/Sage-Decision-1.5-27B)；[9B](https://huggingface.co/internlm/Sage-Decision-1.5-9B)；[4B](https://huggingface.co/internlm/Sage-Decision-1.5-4B)；[2B](https://huggingface.co/internlm/Sage-Decision-1.5-2B)；[0.8B](https://huggingface.co/internlm/Sage-Decision-1.5-0.8B)。**非 arXiv；未发现独立论文或官方 Technical Report。**

### E. 中文标题 / English Title（基线补录 / 模型卡更新）
**Sage-Med：扩展医学多模态智能** / **Sage-Med: Scaling Medical Multimodal Intelligence**

- **发布机构**：Sage-Med Team · Shanghai Artificial Intelligence Laboratory（InternLM）
- **模型名称/系列**：Sage-Med-Preview（基于 `internlm/Intern-S2-Preview` 的 35B total / 3B active MoE 医学多模态模型）
- **发布日期**：arXiv **2026-11-25**（`2611.34575v1`），**v2 2026-12-09**；HF 模型卡 created **2026-11-27**、lastModified **2026-12-15**（本窗口更新，基线补录）
- **核心参数**：
  - **35B total / 3B active parameters** 医学多模态 MoE；vLLM 推荐配置 **32,768-token context**（单卡 H200 BF16），权重约 131 GiB；
  - 数据：论文称从 **322.7M candidate records** 做 stage-specific curation；模型卡称 curated pools 总量约 **164M records / 226B tokens**（口径差异照录）；
  - 训练课程：**continual medical pretraining → task-oriented mid-training → 三阶段 SFT → difficulty-adaptive RL**（任务特定 reward + reference replay）；
  - 性能（论文/模型卡自报）：**31 个公开医学多模态 benchmark 平均 58.26**（超过 Hulu-Med-235B-A22B 50.99、Intern-S2-Preview 52.24、GPT-5.4 52.78、Claude-Opus-4.6 49.18）；238 clinical tasks / 74 benchmarks / 40+ modalities / 77 comparison models（含 14 家医院私有基准）；综合理解 80.05 vs GPT-6.2-Sol 76.81；MIMIC-CXR report ROUGE-L 33.37 vs 30.31；MedFrameQA 65.52 vs 62.78；9 项 held-out 私有理解任务平均 57.72 排名第一（次席 GPT-6.2-Sol 51.24）。
- **主要创新点**：
  - **医学 multimodal scaling law 实证**：系统评估发现现有医学 MLLM 普遍弱于通用 frontier MLLM；**扩大模型规模主要提升文本能力而非多模态感知**，开启 reasoning mode 也不能弥合视觉差距；progressive supervised refinement + adaptive RL 在课程各阶段带来一致增益；
  - 阶段化数据 curation（322.7M 候选记录）+ 递进训练课程 + difficulty-adaptive RL；单模型统一医学知识、图像理解、报告生成与 visual grounding。
- **链接**：[arXiv:2611.34575](https://arxiv.org/abs/2611.34575)；[HF 模型卡](https://huggingface.co/internlm/Sage-Med-Preview)；[GitHub](https://github.com/Sage-Med/Sage-Med-Preview)；[项目页](https://sage-med-preview.github.io/)。**有 arXiv 一手技术报告（窗口前首发，v2 12-09）。**

### F. 中文标题 / English Title
**Seed3D 3.0：更精细的细节，更自由的控制** / **Introducing Seed3D 3.0: Finer Detail, More Control**

- **发布机构**：ByteDance Seed（字节跳动 Seed / 豆包）
- **模型名称/系列**：Seed3D 3.0（Seed3D 2.0 迭代；系列前作 Seed3D 1.0 / 2.0 有 arXiv）
- **发布日期**：**2026-12-14**（Seed 官方研究页与官方博客；API 计划上线 BytePlus）
- **核心参数**：模型参数量/训练数据量/context **未公开**（3D 生成基础模型，非文本 LLM）；几何分辨率最高 **4K**，PBR 纹理最高 **8K**（可选 4K/8K）；输入 **1–6 张参考视图**；**5 档 geometry thinking effort**（Low / Medium / High / XHigh / Ultra，生成耗时约十秒至数分钟）；支持 4K/8K PBR 材质（base color 无烘焙光照 + metallic/roughness maps）；**非开源权重说明**（官方博客未给权重/论文链接）。
- **主要创新点**：
  - **Finer geometry**：Ultra 档支持 4K 几何精度，改善文字/浮雕/薄壁/锐边与迷你场景重建；多视图参考补全侧面/背面结构；
  - **更清晰的纹理与材质**：多视图 4K/8K PBR 选项，跨视图保持颜色/图案/文字一致，去除烘焙光照；
  - **部件级分解与 refinement**：语义部件规划（component integrity），遮挡区域补全为封闭无洞组件，选定部件可独立 refinement；组件保留 ID 与相对坐标，支持物理仿真铰接（如可开门微波炉、可旋开瓶盖）与 3D 打印分件；
  - 内部评测：120 名有 3D 建模经验的专业评审 pairwise 对比 5 个领先模型，Seed3D 3.0 在几何与纹理偏好率均更高（厂商自报，未给逐项数字）。
- **链接**：[Seed3D 3.0 官方博客](https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control)；[Seed 研究页](https://seed.bytedance.com/en/research)。**非 arXiv；未检索到 Seed3D 3.0 论文（Seed3D 2.0 为 arXiv:2605.13862，Seed3D 1.0 为 2510.19944）。**
- **同窗口未证实媒体口径**：Pandaily / remio 等报道 Dec 14–15 “Doubao Work 上线 Seed 2.2 Preview（含 audio 输入）”，但 Seed 官方研究页未见 Seed 2.2 条目，**未获一手确认，不列为正式新增**。

### G. 中文标题 / English Title（基线补录 / 模型卡）
**Aion 1.0 Instruct：Windows 端侧小语言模型** / **Aion 1.0 Instruct — Microsoft Windows Applied Sciences Group**

- **发布机构**：Microsoft（Applied Sciences Group @ Microsoft Windows & Devices）
- **模型名称/系列**：Aion-1.0-Instruct-2.3B（Phi Silica 之后的 Windows 生态 SLM；**非 Phi 系列**）；另有 ONNX-WebGPU 导出
- **发布日期**：HF repo created **2026-11-18**、lastModified **2026-12-14**（补录；官方模型卡，非 Technical Report）
- **核心参数**：
  - **~2.29B 参数**（tied input/output embeddings），28 层，hidden size 2048，MLP intermediate 8192 SiLU；
  - Attention：GQA（24 query heads / 8 KV heads，head dim 128）；**Hybrid：21 层 sliding-window（window 2048）+ 7 层 full attention**；RoPE θ=32000，full-attention 层用 **YaRN scaling（factor 16）**；
  - **上下文 32,768 tokens**；vocabulary 200,029；bfloat16；knowledge cutoff 2025-12；**MIT License**；支持 en/de/es/pt/it/fr/zh/ja 8 种语言；
  - 训练数据：延续 Phi Silica 数据并扩展（公开文档质量过滤 + 新合成 math/coding/common-sense/general knowledge 数据；多语言约 6%）；
  - 自报基准（lm-eval-harness / 官方实现，GPT-4o 判分）：MMLU **55.15**、MMLU-Pro 33.35、MMMLU 45.51、GPQA 28.18、GSM8K 74.91、GSMPlus 49.56、MATH-500 48.00、IFEval 83.90、IFBench 32.00、Multi-IF 64.70、chrF++ 43.18。
- **主要创新点**：面向 on-device AI 的 Windows OS SLM（文档理解、摘要、改写、chat、tool calling），hybrid 滑窗/全注意力 + YaRN 扩展到 32K；官方称进一步优化版将与内容审核模型一起在 **2027-01 底**成为 Windows OS SLM，此次 HF 发布用于透明度与反馈，先发 unquantized 权重，后续再发量化版本。
- **链接**：[HF 模型卡](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B)；[GitHub 示例](https://github.com/microsoft/Aion-Instruct-Preview-Sample/)。**非 arXiv；无独立技术报告/系统卡。**

### H. 窗口内其他边缘动态（明确非本系列目标模型报告）
- **Apple — FLiTo（Fast High-Fidelity 3D Generation via Image Supervision）**：HF `apple/FLiTo` created 2026-12-14，1-step image-to-3D 模型（生成 LiTo tokenizer 的 latent tokens，再解码为 3D Gaussians 与 mesh）；0.2s on B200 / 3.2s on MacBook M5 Max；权重 4.1GB；apple-amlr license。属 Apple ML research 3D 生成研究模型，**非 AFM 技术报告/系统卡**。
- **Google 产品更新（2026-12-14）**：*Meet the new Gemini agent, built to stay steps ahead*、*The biggest upgrade to Gemini Live yet*——Gemini app / Gemini Live 产品能力更新，非新模型系统卡；旗舰基线仍 Gemini 4 Neon。
- **OpenAI（2026-12-15）**：*Dynamic Weird Machine Programming*（Research，用 GPT-6 Cyber + dynamic weird machine programming 评估 NGINX HTTP/2 漏洞的安全研究）、*AI use is accelerating. So is the gap between companies.*（Company）、*The judgement bubble*（Intelligence Age）——均非模型系统卡；最新模型条仍 2026-12-11 GPT-6.3 Astra。
- **Anthropic（2026-12-15/16）**：*Evidence from scaling agents at Anthropic*（agent scaling 研究博文）、*Anthropic Economic Index report: Undercurrents* + *Economic Index data release: December 2026*、*Policy principles for embedding independent evaluators in frontier AI companies*、*Disrupting the use of Claude in a deceptive recruitment operation for Russia's war in Ukraine*（Security）、Alignment Science Blog *Active concealment of information*（Dec 16）；另有 Claude Enterprise **Auto router**（Haiku/Sonnet/Opus 按对话自动选模，产品功能）——均非新模型系统卡；基线仍 Fable/Mythos 5.2。
- **NVIDIA（2026-12-14）**：*Discover Reusable MIP Algorithms with Coding Agents and NVIDIA cuOpt*、*NVIDIA TensorRT LLM Delivers Fastest MLPerf v6.1 RL Training on NVIDIA Vera Rubin*——infra/系统博客，非模型技术报告（已于 12-15 期排除）。

## 重点关注方向速览（2026-12-16 核验口径）

| 方向 | 代表进展（本窗口新增 + 基线沿用） |
|---|---|
| **新架构（MoE / Mamba / Hybrid / Decision / Sparse / Loop）** | **窗口新增（Decision 架构）**：Nemotron 3.5 Decision 8B（Ministral 3 dense Transformer + bidirectional attention，8.49B，128K）；Sage-Decision-1.5-27B（16 层 bidirectional full attention + 48 层 causal Gated DeltaNet 混合，基于 Qwen3.8-27B）；Gemini Decision 2（模型结构未公开，单步多模态决策）。基线：DeepSeek-V4.1-Flash-1214（沿用 V4.1 系列 CED 非对称 MoE + CSA2 + FP4 KV）；DeepSeek-V4（hybrid CSA+HCA + mHC + Muon）；Qwen4-Max（Gated DeltaNet + Qwen Sparse Attention）；Zhipu GLM-5.4（Loop Transformer 28 层×2）；Mistral Large 4（1T/52B MoE + DSA + YOCO）；Kimi K3（KDA + MLA + DSA）；NVIDIA Nemotron 3.5 Super（hybrid MoE+Mamba）；StepFun Step 5（92 层 narrow-deep + Sparse GQA + Gated SWA）；Amazon Ergo（1.1T/55B MoE）；InternLumina-U2（16.9B MoE/~1.4B active 8-codebook diffusion）；Sage-Med-Preview（35B total / 3B active MoE，补录）。 |
| **训练方法（Pre/Post/Alignment/RL）** | **窗口新增**：Nemotron 3.5 Decision 决策后训练 **>19M decision rows**（自动/人工/合成混合、多语言，开放 NeMo AutoModel recipe）；Sage-Decision-1.5 基于 Qwen3.5/3.8 的 decision tuning + 候选概率温度校准（NLL 最小化，20% source-group split）；Sage-Med-Preview 医学 pretraining → mid-training → 三阶段 SFT → difficulty-adaptive RL（补录）。基线：GPT-6.3 Astra RL reasoning；DeepSeek-V4.1-Flash-1214 英伟达 GPU + 昇腾 950DT 联合训练；Qwen-Audio-3.1-Captioner CPT→SFT→GRPO；Apple ASR CTC pretrain→SFT→GRPO；Nemotron 3.5 Super 纯 RL（CISPO）；Zhipu GLM-5.4 continued training；Kimi K3.1 joint RL；Mistral Large 4 RL at scale；Anthropic Fable/Mythos 5.2 Constitutional alignment + RSP；StepFun Step 5 agent-native data synthesis + long-rollout RL。 |
| **Scaling Law / 缩放分析** | **窗口新增（补录）**：Sage-Med 医学 multimodal scaling 实证——模型规模主要提升文本能力而非多模态感知，reasoning mode 不能弥合视觉差距；322.7M 候选记录 curation + progressive curriculum 带来一致阶段增益；35B/3B active 达到 31 public benchmarks 平均 58.26（论文自报）。基线：ByteDance EdgeBench log-sigmoid、Zhipu GLM-5.4 Loop scaling（1B→750B）、Mistral Crashtral crash-sim scaling laws、GLM-5 744B/40B + 28.5T、Kimi K3 sparsity 16/896、MiniMax-M4 算力约束 scaling、Anthropic Dec-4 pretraining loss curve 研究文（非模型报告）。 |
| **多模态模型** | **窗口新增**：Gemini Decision 2 原生 text/image/audio/video/PDF 决策打分；Sage-Decision-1.5（多模态 images 输入结构化决策）；Lyria 4（48kHz 最高 5 分钟音乐生成 + audio reference + stem editing）；Seed3D 3.0（4K geometry / 8K PBR 3D 生成）；Sage-Med-Preview 医学多模态（补录）；Apple FLiTo image-to-3D（边角研究）。基线：GPT-6.3 Astra 原生音频 tokens + 视频运动感知/联合帧编码；Gemini 4（natively multimodal，1M）；Mistral Large 4 + Clipstral + Voxtral Transcribe 3；Qwen4-Max（native vision）；Kimi K3.1（native vision）；Meta Muse Image/Video；Zhipu GLM-5.4；StepFun Step 5；Phi-4-reasoning-vision-15B；Amazon Nova 2 / Ergo；ByteDance Seed 系列；NVIDIA Nemotron 3.5 Embed visual document retrieval；InternLumina-U2。 |
| **长上下文模型** | **窗口新增**：Gemini Decision 2 **256K** 单请求；Nemotron 3.5 Decision **128K**（每 model read）；Sage-Decision-1.5 默认 **32,768**。基线 1M 常态：Gemini 4 / Mistral Large 4 / Qwen4-Max / Kimi K3 / DeepSeek-V4.1 / GLM-5.4 / Step 5 / Nemotron 3.5 Super / Nova 2 Lite / Muse Ember / Amazon Ergo 1M+128K output；效率：DeepSeek CSA2 + FP4 KV、GLM-5.4 KV 共享 + 索引复用、Mistral DSA + YOCO、GPT-6.3 Astra 视频联合帧编码压缩。例外：Phi-4-reasoning-vision 16K；FrogNano ~131K。 |
| **推理模型 / Reasoning** | **窗口新增**：Decision model 路线（不生成 CoT，单步输出概率分数；用于 agent 快速决策/路由/安全 gate），与 generative reasoning 互补；无新 frontier reasoning 旗舰报告。基线：GPT-6.3 Astra（RL reasoning + Persistent mode 数小时至逾一日，内部数学 67.3%→78.5%、KernelGen 60.8%→76.5%）；Anthropic Fable/Mythos 5.2；DeepSeek-V4.1-Flash-1214（并行工具调用 + CUA，Terminal-Bench 4.1 61.1 等）；NVIDIA Nemotron 3.5 Super（纯 RL）；Kimi K3.1 Pro；Mistral Large 4（3 模式）；Zhipu GLM-5.4（Loop thinking）；Gemini 4（4 thinking levels）；Phi-4-reasoning-vision；StepFun Step 5；xAI Grok 4.7；Grok 4.7 非窗口新增。 |

## 逐家详情（按给定机构顺序；基线沿用 2026-12-15 期，今日复核）

### 1. DeepSeek

- **中文/英文标题**：DeepSeek-V4.1-Flash-1214 更新：Agent 能力全面提升，强化长程复杂任务执行能力 / DeepSeek-V4.1-Flash-1214 is an upgraded release building on DeepSeek-V4.1-Flash-1017；DeepSeek-V4.1-Flash：突破 KV Cache 压缩极限 / DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression；DeepSeek-V4：大规模 hybrid MoE + Muon / DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence
- **发布机构**：DeepSeek（杭州深度求索）
- **模型名称/系列**：DeepSeek-V4.1-Flash-1214；DeepSeek-V4.1-Flash（`DeepSeek-V4.1-Flash-1017`）；DeepSeek-V4（V4-Pro 1.6T/49B、V4-Flash 284B/13B）
- **发布日期**：**1214 更新日志 2026-12-14**（HF created 2026-12-12）；V4.1 Flash 2026-09-10；DeepSeek-V4 arXiv 2026-04-26。**本窗口无新报告**（API 更新日志今日复核顶部仍 2026-12-14 V4.1-Flash-1214，HF `deepseek-ai` 最近仍同仓库，无 12-15/16 新条目）。
- **核心参数**：1214：1M `context_window`、`max_tokens ≥256K`（推荐采样），MIT；参数量/训练数据量未在 1214 README 给出。系列基线（1017）：552B backbone；multimodal MoE；1M context；384K max output；CED 非对称 MoE（8B prefill / 16B decode）；45T multimodal tokens；CSA2 + FP4 KV → 890 B/token。
- **主要创新点**：1214：英伟达 GPU + 昇腾 950DT 联合训练、并行工具调用、CUA、性能–耗时 Pareto 改进（Terminal-Bench 4.1 61.1 vs 1017 39.2，OSWorld V2.1 83.3* 等厂商自报）。系列基线：CED 非对称 MoE、CSA2 + FP4 KV、SWA Bounded Replay、mHC、Muon、native multimodal、SFT + RL + OPD。
- **链接**：[更新日志](https://api-docs.deepseek.com/zh-cn/updates/)；[1214 HF 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)；[V4.1 官方 PDF（非 arXiv）](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)；[DeepSeek-V4 arXiv:2606.19348](https://arxiv.org/abs/2606.19348)；[官网](https://www.deepseek.com/)。

### 2. OpenAI

- **中文/英文标题**：发布 GPT-6.3 Astra / Introducing GPT-6.3 Astra；GPT-6.3 Astra 系统卡 / GPT-6.3 Astra System Card；GPT-6.2 in ChatGPT 系统卡（基线）；窗口非报告文：Dynamic Weird Machine Programming（2026-12-15，Research）
- **发布机构**：OpenAI
- **模型名称/系列**：GPT-6.3 Astra（`gpt-6.3-astra`）；GPT-6.2（Astra / Sol / in ChatGPT）（基线）
- **发布日期**：**GPT-6.3 Astra 2026-12-11**（发布页 + 系统卡）；GPT-6.2 in ChatGPT 2026-11-23、Astra & Sol 2026-11-17（基线）。**本窗口无新模型报告**（News 页今日复核：Dec 15 三条为 Research/Company/Intelligence Age 文，最新模型条仍 Dec 11 GPT-6.3 Astra；arXiv `GPT-6.4` 查询 = 0）。
- **核心参数**：参数量/架构/训练数据**未公开**（reasoning models 经 RL 训练长 internal chain-of-thought）；定价 $8/$0.40 cached/$40 每百万 tokens；ChatGPT Plus/Pro/Business 用量 3× 于 6.2 Astra；API standard/fast 速度各 +25%（厂商口径）；上下文长度未在系统卡显式给出。
- **主要创新点**：原生音视频感知（声音直接 tokens；视频运动感知 + 联合帧编码压缩）；Persistent mode（数小时至逾一日，内部自报困难数学 67.3%→78.5%、KernelGen 60.8%→76.5%）；RL reasoning；Preparedness（Critical cyber、High bio/chem、High AI self-improvement）；多轮 jailbreak 抗性 88.4% vs 80.9%，但 prompt-injection 模型生成环境抗性回退 82.41% vs 84.67%（官方归因新配方减少该类训练数据）；抗蒸馏私有推理提取率 1.25%。
- **链接**：[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)；[GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)；[Dynamic Weird Machine Programming（研究，非报告）](https://openai.com/index/dynamic-weird-machine-programming/)；[OpenAI News](https://openai.com/news/)。**非 arXiv。**

### 3. Meta AI (LLaMA)

- **中文/英文标题**：Introducing Muse Ember / Muse Wonder / Muse Spark Open；Introducing Muse Spark 1.1；Introducing Muse Image and Muse Video；Llama 4
- **发布机构**：Meta AI（Meta Superintelligence Labs）
- **模型名称/系列**：Muse 家族（Muse Ember 2026-11-09、Muse Wonder 2026-10-12、Muse Spark Open 2026-10-15，816B/42B；Muse Spark 1.1 2026-07-09；Muse Image / Muse Video 2026-07-07）；Llama 4（Scout ~109B/17B、Maverick ~400B/17B，natively multimodal）
- **发布日期**：见上；Llama 4 2025-04。**本窗口无新报告**（`ai.meta.com/blog` 今日可达，Featured 仍为 Jul 2026 条目，无 Dec 新模型条；Google News RSS `Meta Llama Muse after:2026-12-14` 无命中）。
- **核心参数**：Muse Ember 1M ctx + 512K output；Muse Spark Open 816B/42B；Llama 4 MoE；训练数据/参数细节未公开；Muse Image/Video 参数量未公开。
- **主要创新点**：scaling ladder、test-time compute、Active Memory/Focus、Meta Superintelligence Scaling Framework；Llama 4 MoE + natively multimodal；Muse Image agentic 图像生成 + 与 Muse Spark 集成、Muse Video 原生音频。
- **链接**：[Meta AI Blog](https://ai.meta.com/blog/)；[Muse Spark 1.1](https://ai.meta.com/blog/introducing-muse-spark-meta-model-api/)；[Muse Image and Muse Video](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)；[LLaMA](https://ai.meta.com/llama/)；[HF meta-llama](https://huggingface.co/meta-llama)。**非 arXiv。**

### 4. Google DeepMind (Gemini)【窗口新增 Gemini Decision 2 + Lyria 4】

- **中文/英文标题**：Gemini Decision 2：前沿决策模型 / Gemini Decision 2: A frontier decision model；Lyria 4：把音乐生成演进为共同制作 / Lyria 4: Evolving music generation into co-production；基线：Introducing Gemini 4 Neon；Gemini 4 Neon Model Card
- **发布机构**：Google DeepMind / Google
- **模型名称/系列**：Gemini Decision 2（Decisions API 最新）；Lyria 4（音乐生成）；Gemini 4（Argon → Carbon → Hydrogen → Neon，旗舰最新为 Neon）
- **发布日期**：**Gemini Decision 2 2026-12-15**；**Lyria 4 2026-12-15**；Gemini 4 Neon 2026-11-18（基线）。**本窗口有 2 项新模型发布**（DeepMind Blog RSS 复核：Dec 15 另有 *How Gemini 4 is helping scientists accelerate their research* 应用案例文，非新模型；Dec 14 *new Gemini agent* / *Gemini Live* 为产品更新；旗舰仍 Neon）。
- **核心参数**：Gemini Decision 2：参数量/架构/训练数据**未公开**；**256K context**；原生 text/image/audio/video/PDF；延迟 120–170 ms；AA Decision Index 79；$0.10/1M input、$0 output。Lyria 4：参数量/训练数据**未公开**；48kHz、最长 5 分钟，结构化 song plan。Gemini 4 Neon 基线：参数量未公开；large-scale sparse MoE；natively multimodal；1M unified context；output 64K sync / 1M background；$3/$15 per M in/out。
- **主要创新点**：Gemini Decision 2：单步概率打分（yes/no、choice、rubric score）不生成文本；256K 长上下文；多模态/视频判断；agent 路由与 rerank；已在 YouTube 推荐质量与 Google Shopping offer 选择使用。Lyria 4：先规划 song plan 再生成；音频参考/哼唱转乐器；section inpainting、stem swap、genre swap、歌词跨语言翻译；SynthID 水印。Gemini 4 Neon 基线：sparse MoE、1M、RL 多步推理、Frontier Safety Framework。
- **链接**：[Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)；[Lyria 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)；[Introducing Lyria 4 in Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/)；[Gemini 4 Neon Model Card PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf)；[Gemini 模型页](https://deepmind.google/models/gemini/)。**新增两项均非 arXiv、未发现独立 Technical Report。**

### 5. Anthropic (Claude)

- **中文/英文标题**：Introducing Claude Fable 5.2 and Claude Mythos 5.2；System Card: Claude Fable 5.2 & Claude Mythos 5.2
- **发布机构**：Anthropic, PBC
- **模型名称/系列**：Claude Fable 5.2 / Claude Mythos 5.2
- **发布日期**：**2026-11-09**（系统卡 264 页）。**本窗口无新模型/系统卡**（Newsroom 今日复核：Dec 15 *Evidence from scaling agents at Anthropic*、*Economic Index report: Undercurrents* + data release、*Policy principles for embedding independent evaluators…*、*Disrupting deceptive recruitment operation*（Security，指向 Claude 被滥用）；Dec 16 Alignment Science Blog *Active concealment of information*；Claude Enterprise *Auto router* 为产品路由功能；均非模型发布）。基线 Fable/Mythos 5.2；既有 Haiku 5.5（2026-10-07）、Opus 5.5（2026-09-22）。
- **核心参数**：参数量/架构/训练数据**未公开**；定价 $8/M in、$40/M out；长上下文数值系统卡未显式给出。
- **主要创新点**：Constitutional alignment；RSP + Frontier Compliance Framework；dual-use safeguards；distillation defenses（−90%+）；misalignment monitoring。
- **补注（Scaling Law，非模型报告）**：2026-12-04 研究文章 *Measuring model capabilities for pacing the frontier*（Jared Kaplan）公开 Anthropic pretraining loss curve。
- **链接**：[Announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2)；[System Card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)；[News](https://www.anthropic.com/news)；[Evidence from scaling agents](https://www.anthropic.com/news/evidence-from-scaling-agents)。**非 arXiv。**

### 6. Mistral AI

- **中文/英文标题**：Introducing Mistral Large 4；Mistral Large 4 Technical Report；Mistral Crash Dynamics（Crashtral）；Clipstral；Voxtral Transcribe 3 技术深挖
- **发布机构**：Mistral AI
- **模型名称/系列**：Mistral Large 4（1T/52B）、Crashtral（物理仿真，29M/358M/1.5B）、Clipstral（多模态 embedder，1.2B）、Voxtral Transcribe 3（语音转写专项）
- **发布日期**：Large 4 preview 2026-10-06，技术报告 alphaXiv 2026-11-03；Crashtral 2026-12-02/03（`2612.04257v1`）；Clipstral 2026-11-30；Voxtral Transcribe 3 深挖 2026-12-01。**本窗口无新 LLM 报告**（mistral.ai/news 今日可达，最新仍 Dec-03 Crash Dynamics；Dec 15 媒体 “Mistral unveils AI crash model for vehicle simulation” 为既有 Crashtral 报道，非新报告；HF `mistralai` 最新仍 2026-12-01 修改）。
- **核心参数**：Large 4 **1T total / 52B active**、1M ctx、natively multimodal、NVFP4；Crashtral 1.5B、40k FEA 仿真预训练；Clipstral 1.2B dual-encoder；Voxtral Transcribe 3 支持 50+ 语言转写与 diarization（参数量博客未给出）。
- **主要创新点**：DSA + YOCO + LeRoPE + SSMax；RL at scale；multiple-teacher distillation；Crashtral Armadillo multi-scale transformer + geodesic patches；Clipstral contrastive 多模态。
- **链接**：[Mistral Large 4](https://mistral.ai/news/mistral-large-4)；[alphaXiv `2611.mistral-large-4`](https://www.alphaxiv.org/abs/2611.mistral-large-4)；[Crashtral arXiv:2612.04257](https://arxiv.org/abs/2612.04257)；[Clipstral alphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)；[Voxtral Transcribe 3 deep dive](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/)；[Mistral News](https://mistral.ai/news)。**Large 4/Clipstral 技术报告非 arXiv.org。**

### 7. Qwen (Alibaba)

- **中文/英文标题**：Qwen-Audio-3.1-Captioner 技术报告 / Qwen-Audio-3.1-Captioner Technical Report（基线）；Qwen-SVG：以纯代码表征统一视觉-语言-音频生成 / Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation（基线）；Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and Discovery（基线）
- **发布机构**：Alibaba / Alibaba Cloud（Qwen Team；Captioner 署名 Qwen-Audio Team / Alibaba Token Foundry，SVG 署名 Qwen-Image Team）
- **模型名称/系列**：Qwen-Audio-3.1-Captioner；Qwen-SVG；Qwen4-Max（Qwen4 架构旗舰）；近期开源权重 Qwen4-35B-A3B（2026-12-03 创建 / 12-08 更新，窗口前）
- **发布日期**：Captioner **2026-12-09**（`2612.14740v1`）；Qwen-SVG **2026-12-09**（`2612.15631v1`）；Qwen4-Max **2026-11-16**；Qwen4-35B-A3B **2026-12-03/08**。**本窗口无新报告**（qwen.ai 仍 JS 壳未复核正文；HF `Qwen` 组织最近仍 2026-12-08 的 Qwen4-35B-A3B / FP8；Google News Dec 15–16 多为 Apple Intelligence 中国上线由 Qwen 提供支持的媒体报道，属产品部署，非技术报告）。
- **核心参数**：Captioner 参数量/训练数据**未公开**（BEST-RQ encoder + MoE decoder、60s 窗 interleaved、6.25 audio embeddings/s）；Qwen-SVG 参数量/训练数据**未公开**；Qwen4-Max **2.4T total / 71B active**、native vision、**1M context**、Gated DeltaNet + Qwen Sparse Attention + Gated Residual + N-gram embedding（训练数据未公开）。
- **主要创新点**：Captioner 五键 JSON 稠密 caption + 长音频 interleaved captioning + CPT→SFT→GRPO multi-head reward；Qwen-SVG 以可执行代码统一三模态生成、九任务；Qwen4-Max sparse MoE、1M、native vision、long-horizon agentic。
- **链接**：[Captioner arXiv:2612.14740](https://arxiv.org/abs/2612.14740)；[Qwen-SVG arXiv:2612.15631](https://arxiv.org/abs/2612.15631)；[Qwen-SVG GitHub](https://github.com/QwenLM/Qwen-SVG)；[Alibaba Cloud Qwen4-Max 博客](https://community.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)；[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)；[Qwen research](https://qwen.ai/research)。**Qwen4-Max 未发现独立 arXiv 技术报告，不臆造。**

### 8. Yi (01.AI)

- **中文/英文标题**：Yi: Open Foundation Models by 01.AI；Yi-Lightning Technical Report
- **发布机构**：01.AI（零一万物）
- **模型名称/系列**：Yi（6B/34B）+ Yi-Lightning（100B MoE）
- **发布日期**：Yi arXiv **2024-03-07**（`2403.04652v3`）；Yi-Lightning **2024-10-16**（`2412.01253v5`）。**本窗口无新报告**（HF `01-ai` 最近修改仍 2024-11；Google News 无 12-15/16 新模型条）。
- **核心参数**：Yi 6B/34B；3.1T pretraining tokens；200K 长上下文变体；Yi-Lightning 100B MoE。
- **主要创新点**：数据质量工程、长上下文、多模态扩展、MoE（Yi-Lightning）。
- **链接**：[Yi arXiv:2403.04652](https://arxiv.org/abs/2403.04652)；[Yi-Lightning arXiv:2412.01253](https://arxiv.org/abs/2412.01253)；[01.AI](https://www.01.ai)。

### 9. Baichuan（百川智能）

- **中文/英文标题**：Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making；Baichuan-M2: Beyond the Model: Scaling Medical Capability with a Large Verifier System
- **发布机构**：Baichuan Intelligent Technology
- **模型名称/系列**：Baichuan-M3-235B；Baichuan-M2-32B；Baichuan-Omni-1.5
- **发布日期**：M3 **2026-02-06**（`2602.06570v1`）；M2 **2025-09**（`2509.02208v1`）。**本窗口无新报告**（官网仍 JS 壳未复核正文；HF `baichuan-inc` 最近修改 2026-02；Google News 无新模型条）。
- **核心参数**：M3 235B；M2 32B（Qwen2.5-32B 基座）；Apache 2.0；训练数据未公开。
- **主要创新点**：Fact-Aware RL、Large Verifier System、multi-stage RL、临床推理、adaptive hallucination suppression。
- **链接**：[Baichuan-M3 arXiv:2602.06570](https://arxiv.org/abs/2602.06570)；[M2 arXiv:2509.02208](https://arxiv.org/abs/2509.02208)；[GitHub baichuan-inc](https://github.com/baichuan-inc)。

### 10. Microsoft (Phi)【窗口补录 Aion-1.0（非 Phi 线）】

- **中文/英文标题**：Aion 1.0 Instruct：Windows 端侧小语言模型 / Aion 1.0 Instruct — Microsoft Windows Applied Sciences Group（补录，非 Phi）；Phi-4-Reasoning-Vision-15B；FrogNano-4B；Phi-4 Technical Report
- **发布机构**：Microsoft（Windows Applied Sciences Group；Phi 线为 Microsoft Research / Foundry）
- **模型名称/系列**：Aion-1.0-Instruct-2.3B（Windows 生态 SLM；非 Phi 系列）；Phi-4-Reasoning-Vision-15B；FrogNano-4B-2609；Fara-7B；Phi-4
- **发布日期**：Aion HF repo created **2026-11-18**、lastModified **2026-12-14**（本窗口补录）；Phi-4-RV **2026-03-04**（TR `2603.03975v1`）；FrogNano **2026-09-22**（TR `aka.ms/frognano-tech-report`）；Phi-4 **2024-12-12**（`2412.08905v1`）；Fara-7B **2025-11-24**（`2511.19663v1`）。**本窗口无新 Phi 报告**（HF `microsoft` 的 Phi 查询最近仍 `Phi-4-reasoning-vision-15B` 2026-01/08 状态，无窗口新权重；arXiv `Phi` 查询无新报告）。
- **核心参数**：Aion **~2.29B**、28 层、hidden 2048、GQA 24Q/8KV、hybrid 21 SWA(window 2048)+7 full attention、RoPE/YaRN、**32,768 context**、vocab 200,029、bf16、MIT；训练数据扩大自 Phi Silica + 合成数据，多语言 ~6%。Phi-4-RV **15B**、**16,384-token context**、Phi-4-Reasoning backbone + SigLIP-2 mid-fusion；FrogNano ~4B、~131K、hybrid Gated DeltaNet/gated-attention。
- **主要创新点**：Aion 面向 Windows on-device 文档理解/摘要/改写/chat/tool calling，Windows OS SLM 目标 2027-01 底 GA（搭配内容审核模型）；Phi-4-RV multimodal reasoning（think/nothink）+ GUI grounding/computer-use；FrogNano RL（TaskPilot + executable rewards）。
- **链接**：[Aion HF 模型卡](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B)；[Aion GitHub](https://github.com/microsoft/Aion-Instruct-Preview-Sample/)；[Phi-4-RV arXiv:2603.03975](https://arxiv.org/abs/2603.03975)；[HF 卡](https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B)；[FrogNano TR](https://aka.ms/frognano-tech-report)；[Phi-4 arXiv:2412.08905](https://arxiv.org/abs/2412.08905)。**Aion 非 arXiv、无技术报告；注：HF Phi 卡仍标 “Paper 2511.19663”，但该 ID 实际为 Fara-7B，官方 TR 为 `2603.03975`。**

### 11. Apple【窗口边角：FLiTo（非 AFM）】

- **中文/英文标题**：FLiTo：通过图像监督快速高保真 3D 生成 / FLiTo: Fast High-Fidelity 3D Generation via Image Supervision（窗口 HF 发布，非 LLM/AFM）；如何训练前沿 LLM-based ASR 模型 / How to Train a Frontier LLM-based ASR Model（基线）；Apple Intelligence Foundation Language Models Tech Report 2025
- **发布机构**：Apple
- **模型名称/系列**：FLiTo（image-to-3D 研究模型）；LLM-based ASR 系统（~1B 级）；AFM（~3B on-device + server PT-MoE）
- **发布日期**：**FLiTo HF created 2026-12-14**（本窗口边角，非 AFM 技术报告）；ASR 论文 **2026-12-10**（`2612.15931v1`，基线）；AFM Tech Report 2025 **July 2025**（`2507.13575v3`）。**本窗口无新 AFM 技术报告/系统卡**（ML Research Publications 页今日可达复核，无新 AFM 条目）。
- **核心参数**：FLiTo：1-step image-to-3D，生成 LiTo tokenizer 的 latent tokens 解码为 3D Gaussians 与 mesh；0.2s on B200 / 3.2s MacBook M5 Max；ckpt 4.1GB；apple-amlr license。ASR 系统 ~1B 参数级；AFM on-device ~3B、server PT-MoE、KV-cache sharing + 2-bit QAT（训练数据未公开）。
- **主要创新点**：FLiTo 提出新蒸馏损失，在蒸馏中保留 LiTo（ICLR 2026）质量（非 LLM）；ASR 论文 CTC pretraining → SFT（adapter+LM decoder）→ GRPO RL 三阶段 + 逐阶段 ablation，自报 1B 级 English ASR SoTA；AFM PT-MoE、KV-cache sharing、2-bit QAT、Private Cloud Compute、SFT + async RL。
- **链接**：[FLiTo HF](https://huggingface.co/apple/FLiTo)；[ASR arXiv:2612.15931](https://arxiv.org/abs/2612.15931)；[AFM Tech Report 2025](https://machinelearning.apple.com/research/apple-foundation-models-tech-report-2025)；[arXiv:2507.13575](https://arxiv.org/abs/2507.13575)；[Apple ML Research](https://machinelearning.apple.com/research)。

### 12. NVIDIA【窗口新增 Nemotron 3.5 Decision 8B】

- **中文/英文标题**：NVIDIA Nemotron 3.5 Decision：为 AI Agent 带来快速、准确的决策 / NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents；基线：Nemotron 3.5 Embed and Rerank：面向多模态与多语言检索的开放 SOTA 模型 / …；What RL on Expert-Built Tasks Teaches Nemotron 3.5 Super
- **发布机构**：NVIDIA
- **模型名称/系列**：NVIDIA Nemotron 3.5 Decision 8B（BF16 / NVFP4）；Nemotron 3.5 Embed / Rerank（8B、1B）；Nemotron 3.5 Super（120B/12B）；Nemotron 3.5 Super VL；Nemotron 3.5 Bolt；Nemotron-Labs-Sigma
- **发布日期**：**Nemotron 3.5 Decision 官方博客 2026-12-15**（HF created 2026-11-06 / modified 2026-12-15）；Nemotron 3.5 Embed and Rerank 2026-12-01（`2612.02850v1`）；Nemotron 3.5 Super 2026-11-17（`2611.22161v1`）；Super VL 后训练博客 2026-11-30。**本窗口 1 项新决策模型发布**（NVIDIA Technical Blog WP-JSON 复核：Dec 15 首页为 Decision；Dec 14 为 cuOpt/TensorRT-LLM infra 文）。
- **核心参数**：Decision 8B **8.49B**、Ministral 3 dense Transformer + bidirectional attention、base `Nemotron-Labs-Diffusion-8B`、**128K max input**、BF16/NVFP4、OpenMDW 1.1、>19M decision-training rows（1B–10T token 桶不含预训练，精确总量未报告）、18 ms median/decision（RTX PRO 6000）、AA Decision Index v2.1 66、Decision Index 0.4.1 full 56.53。Embed/Rerank 8B 与 1B、open-weight；Super 120B/12B、hybrid MoE+Mamba、1M ctx、NVFP4、纯 RL（CISPO）。
- **主要创新点**：Decision 8B 单 forward pass 输出选项概率不生成文本；accuracy/throughput 两种 attention layout；开放决策后训练 recipe；Embed/Rerank 的 document-image 扩展 + retrieval-aware pruning + distillation；Super 的 hybrid MoE+Mamba + 纯 RL 后训练（无 SFT）、RL scaling 单调提升。
- **链接**：[Nemotron 3.5 Decision 博客](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)；[HF BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)；[HF NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)；[Nemotron 3.5 Embed and Rerank arXiv:2612.02850](https://arxiv.org/abs/2612.02850)；[Nemotron 3.5 Super arXiv:2611.22161](https://arxiv.org/abs/2611.22161)；[NVIDIA Technical Blog](https://developer.nvidia.com/blog)。**Decision 8B 非 arXiv（博客 + HF 模型卡）。**

### 13. xAI (Grok)

- **中文/英文标题**：Introducing Grok 4.7
- **发布机构**：xAI（SpaceX Super Intelligence LLC）
- **模型名称/系列**：Grok 4.7
- **发布日期**：**2026-09-21**。**本窗口无新报告**。**今日 `x.ai/news` HTTP 403 未现场复核**；Google News RSS `site:x.ai after:2026-12-14` 无命中。第三方媒体提及 “EU filing shows SpaceX put Grok 1.6T on market Dec 11”（FourWeekMBA）与 “Musk teases 1.8T-parameter looped Grok”（Wccftec/NextBigFuture）——**非官方一手来源、参数/架构细节未证实，不计入正式条目**。
- **核心参数**：参数量**未公开**；2× faster at half price（$2/M in、$6/M out）；CursorBench 4.0 46.3%；DeepSWE v1.1 71.0%；训练数据未公开。
- **主要创新点**：更长 RL、multi-hour terminal tasks、长上下文管理、self-verification。
- **链接**：[x.ai/news](https://x.ai/news)；[Grok 4.7](https://x.ai/news/grok-4-7)。**非 arXiv。**

### 14. Amazon (Amazon Nova)

- **中文/英文标题**：Amazon Nova 2；Nova Act；Nova Forge；Amazon Ergo：快速低成本前沿开放权重模型 / Amazon Ergo: Fast, Cost-Effective Frontier Open Weight Model（基线补录）
- **发布机构**：Amazon Web Services (AWS)
- **模型名称/系列**：Nova 2 Lite / Nova 2 Sonic / Nova 2.5 Sonic；Nova Act；Nova Forge；Amazon Ergo（独立开放权重线）
- **发布日期**：Nova 2 2025-12-02（AWS 博客口径）；Ergo 2026-12-02 前后（re:Invent 2026）。**本窗口无新模型**（Nova 页今日可达复核，无 Dec 15–16 新模型条；仅 Dec 15 “Best of AWS re:Invent” 网络研讨会注册推广）。
- **核心参数**：Nova 参数量**未披露**；Nova 2 Lite 1M ctx + extended thinking；Nova 2 Sonic speech-to-speech；多模态 text+image+video+speech。Ergo：**1.1T total / 55B active MoE transformer、1M ctx、128K max output**，定价 $1/$0.03 cached/$3 每百万 tokens，训练数据未公开。
- **主要创新点**：Nova 线 speech-to-speech、1M、extended thinking、computer-use agents（Nova Act）、build-your-own frontier（Nova Forge）；Ergo 线 MoE + 1M + 开放权重（HF 权重、Bedrock/SageMaker 托管、Open Weight License，定位 coding agents）。
- **链接**：[Amazon Nova](https://aws.amazon.com/nova/)；[Nova Models](https://aws.amazon.com/nova/models/)；[Amazon Ergo](https://aws.amazon.com/products/ergo/)。**均非 arXiv；无独立 Tech Report，细节见官方 Service Card。**

### 15. Zhipu AI (GLM / ChatGLM)

- **中文/英文标题**：GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜 / GLM-5.4: Toward Generalized Coding with Our First Loop Transformer
- **发布机构**：Zhipu AI（Z.AI / 智谱）
- **模型名称/系列**：GLM-5.4（Loop Transformer，~750B 基座）；GLM-5.3；GLM-5
- **发布日期**：**GLM-5.4 2026-11-22**。**本窗口无新报告**（`www.zhipuai.cn/zh/research/164` 今日复核可达，仍 GLM-5.4 主体、2026/11/22，无 GLM-5.5 条目；`z.ai/blog` 404 沿用；HF `zai-org` 最近仍 2026-10-15 GLM-5.3）。媒体 Digg Dec 15 称 “GLM-5.5 reportedly runs late as US chip curbs reach rental counter”——**未获智谱官方确认，不计入**。
- **核心参数**：~750B 基座；loop 28 层×2；1M ctx + 128K output；continued training（非 from-scratch）；整体训练计算量 +~10%（30B 同参数对比口径）。
- **主要创新点**：Loop Transformer、gated progressive updates、KV 全局共享 + 滑窗、稀疏索引复用、Scaling Correctness（1B/4B/30B→750B 逐级验证）。
- **链接**：[GLM-5.4 官方](https://www.zhipuai.cn/zh/research/164)；[Mistral Cloud 上线文](https://mistral.ai/news/glm-5-4/)；[GLM-5 arXiv:2602.15763](https://arxiv.org/abs/2602.15763)。**GLM-5.4 非 arXiv。**

### 16. InternLM (Shanghai AI Lab)【窗口新增 Sage-Decision-1.5 + 补录 Sage-Med-Preview】

- **中文/英文标题**：Sage-Decision-1.5：多模态原生结构化决策模型家族 / Sage-Decision-1.5: A Multimodal Native Structured Decision Model Family；Sage-Med：扩展医学多模态智能 / Sage-Med: Scaling Medical Multimodal Intelligence（补录）；基线：Sage S2.1 Flash Technical Report；InternLumina-U2：多码本 Diffusion 大语言模型
- **发布机构**：Shanghai AI Laboratory（书生 / InternLM）
- **模型名称/系列**：Sage-Decision-1.5（0.8B/2B/4B/9B/27B）；Sage-Med-Preview（35B/3B active）；InternLM Sage（Sage S2.1 Flash 320B MoE；Sage SciPerception；Sage-Evolve-35B 基线）；InternLumina-U2（16.9B MoE）
- **发布日期**：**Sage-Decision-1.5 HF 创建 2026-12-15**；**Sage-Med-Preview arXiv 2026-11-25（v2 2026-12-09）/ HF updated 2026-12-15**（补录）；Sage S2.1 Flash 2026-11-16（`2611.21072v2`）；InternLumina-U2 TR `2610.20818`。**本窗口有 1 项新模型家族 + 1 项补录**（HF `internlm` 组织 Dec 15 同时新增 5 个 Sage-Decision repo 并更新 Sage-Med-Preview）。
- **核心参数**：Sage-Decision-1.5 0.8B–27B，基于 Qwen3.5-0.8B/2B/4B/9B 与 Qwen3.8-27B，Apache 2.0，max_length 32,768，27B 为 16 层 bidirectional full-attention + 48 层 causal Gated DeltaNet，最多 1,203 选项；决策/视觉 Decision Index 27B 73.76/79.35、9B 70.60/76.24、4B 68.63/75.61、2B 59.18/68.62、0.8B 50.82/58.71；训练数据未公开。Sage-Med-Preview **35B total / 3B active MoE**（基座 Intern-S2-Preview）、322.7M 候选记录（card 口径 ~164M records / 226B tokens）、32K 推理 context、31 public medical multimodal benchmarks avg 58.26。Sage S2.1 Flash 320B MoE、MIT；InternLumina-U2 16.9B MoE / ~1.4B active、8-codebook fully-discrete visual representation（AToken）。
- **主要创新点**：Sage-Decision-1.5 原生结构化决策（一次 forward pass 输出 choice/score/noul 校准概率，不生成自由文本）、bidirectional full attention + causal Gated DeltaNet 混合、候选概率温度校准（27B ECE 1.22→0.94）；Sage-Med-Preview 医学 multimodal scaling 实证（模型规模主要提升文本而非视觉感知）+ 阶段化数据 curation + progressive curriculum（pretraining→mid-training→3-stage SFT→difficulty-adaptive RL）；Sage S2.1 Flash verifiable-environment post-training；InternLumina-U2 单模型统一语言/图像/视频/3D 理解与生成编辑。
- **链接**：[Sage-Decision-1.5-27B](https://huggingface.co/internlm/Sage-Decision-1.5-27B)（[9B](https://huggingface.co/internlm/Sage-Decision-1.5-9B)/[4B](https://huggingface.co/internlm/Sage-Decision-1.5-4B)/[2B](https://huggingface.co/internlm/Sage-Decision-1.5-2B)/[0.8B](https://huggingface.co/internlm/Sage-Decision-1.5-0.8B)）；[Sage-Med arXiv:2611.34575](https://arxiv.org/abs/2611.34575)；[Sage-Med HF](https://huggingface.co/internlm/Sage-Med-Preview)；[Sage arXiv:2611.21072](https://arxiv.org/abs/2611.21072)；[InternLumina-U2 arXiv:2610.20818](https://arxiv.org/abs/2610.20818)；[GitHub InternLM](https://github.com/InternLM)。**Sage-Decision-1.5 非 arXiv（仅模型卡）；Sage-Med 有 arXiv。**

### 17. Moonshot AI (Kimi)

- **中文/英文标题**：Kimi K3.1 Pro；Kimi K3 技术报告
- **发布机构**：Moonshot AI
- **模型名称/系列**：Kimi K3.1 Pro / K3.1 Pro Highspeed；Kimi K3
- **发布日期**：K3.1 Pro 2026-10-24；K3 2026-07-16。**本窗口无新报告**（Kimi 官方博客今日复核仍 K3.1 Pro；HF `moonshotai` 最近仍 `Kimi-K3` 2026-12-01 修改；Google News Dec 15 仅 “Kimi K3.1 Pro now available in GitHub Copilot”（产品集成）与 “Kimi K4 release date delayed”（第三方媒体报道，非官方公告））。
- **核心参数**：K3.1 Pro ~3T-class（post-trained version of K3，substantially larger post-training compute）；native vision；**1M ctx**；训练数据未公开。
- **主要创新点**：KDA + MLA + DSA（K3 基座）、Stable LatentMoE 16/896、joint RL across hundreds of domains、long-horizon agentic；K3.1 Pro 针对 factual accuracy（Hallu Bench claim-level 23.4%→8.3%，自报）与 cyber 数据移除（自报）。
- **链接**：[Kimi K3.1 Pro](https://www.kimi.com/blog/kimi-k3-1-pro)；[Kimi K3](https://www.kimi.com/blog/kimi-k3)；[GitHub MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3)。**非 arXiv。**

### 18. StepFun（阶跃星辰）

- **中文/英文标题**：Step 5 Preview；Inside Step 5 Preview: Architecture and Training for Agentic Work
- **发布机构**：StepFun
- **模型名称/系列**：Step 5（600B/27B）；StepAudio 3 家族
- **发布日期**：Step 5 Preview（官方页/repo；GitHub updated 2026-11-09）。**本窗口无新报告**（平台博客今日可达，仍既有 *Inside Step 5 Preview*；HF `stepfun-ai` 最近 2026-10-15）；媒体 Digg Dec 15 称 “StepFun teases Step 5, bringing HungerG out of the shadows” 为既有 HungerG/Step 5 Beta 话题的二次报道，未见新一手 Technical Report。
- **核心参数**：600B total / 27B active sparse MoE；92 层 narrow-deep；1M ctx in+out；Sparse GQA（B=8、k=4096）；Gated Sliding Window + sparse full-attention（3:1）；MTP；训练数据未公开。
- **主要创新点**：agent-native data synthesis、RL for long rollouts、Sparse GQA（降 indexer 成本 8×）、1M、MTP、FP32 hidden state / FP32 RMSNorm scale / fine-grained gradient clamp 的训练稳定性方案、bitwise train–inference alignment。
- **链接**：[Step 5 Preview](https://www.stepfun.com/step-5-preview)；[Inside Step 5 Preview](https://platform.stepfun.ai/blog/inside-step-5-preview)；[GitHub stepfun-ai/Step-5-Preview](https://github.com/stepfun-ai/Step-5-Preview)。**非 arXiv。**

### 19. ByteDance（豆包 / Doubao）【窗口新增 Seed3D 3.0】

- **中文/英文标题**：Seed3D 3.0：更精细的细节，更自由的控制 / Introducing Seed3D 3.0: Finer Detail, More Control；基线：Seed2.0 Model Card: Towards Intelligence Frontier for Real-World Complexity；EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments；Introducing Seed Audio 1.5
- **发布机构**：ByteDance Seed（豆包 / Doubao）
- **模型名称/系列**：Seed3D 3.0（3D 生成基础模型）；Seed2.0 / Seed2.1；SeedRealtime；Seedream 5.5；Seedance 2.5；Seed Audio 1.0 / 1.5；Seed3D 1.0/2.0
- **发布日期**：**Seed3D 3.0 2026-12-14**（官方博客）；Seed2.0 2026-06-30（`2607.00248v1`）；EdgeBench 2026-07-07（`2607.05155v1`）；Seedream 5.5 2026-11-09；Seed Audio 1.5 2026-11-30（博客）。**本窗口有 1 项新模型发布**（Seed 研究页今日复核顶部为 Seed3D 3.0 Dec 14，其下 Seed Audio 1.5；Seed 2.2 Preview 仅第三方媒体报道，官方页无条目）。
- **核心参数**：Seed3D 3.0 参数量/训练数据量**未公开**（3D 生成基础模型）；最高 4K geometry resolution、4K/8K PBR textures、1–6 参考视图、5 档 geometry thinking effort（Low/Medium/High/XHigh/Ultra，约 10 秒到数分钟）。Seed2.0 参数未公开；Seed Audio 1.5 最长 6 分钟音频生成、多轨分离；训练数据未公开。
- **主要创新点**：Seed3D 3.0 更细几何/纹理材质、多视图参考、5 档 effort 权衡速度/细节、语义部件分解 + 遮挡补全 + 部件级 refinement + 保留空间关系（物理仿真/3D 打印）；内部 120 名专业 3D 评审 pairwise 偏好优于 5 个领先模型（厂商自报）；Seed2.0/EdgeBench log-sigmoid scaling law R²=0.998、多模态生成、全双工 SeedRealtime。
- **链接**：[Seed3D 3.0 官方博客](https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control)；[Seed 研究页](https://seed.bytedance.com/en/research)；[Seed2.0 arXiv:2607.00248](https://arxiv.org/abs/2607.00248)；[EdgeBench arXiv:2607.05155](https://arxiv.org/abs/2607.05155)。**Seed3D 3.0 为官方博客，非 arXiv；Seed Audio 1.5 为官方博客，非技术报告。**

---

## 标记说明（限制与口径）

- **参数/训练数据缺失**：Gemini Decision 2、Lyria 4、Seed3D 3.0（参数量/训练数据/结构均未公开）；Nemotron 3.5 Decision（仅公开 8.49B 参数与 >19M decision rows，未报告精确 token 总量，预训练数据细节未公开）；Sage-Decision-1.5（训练数据/校准 split 之外细节未公开）；Sage-Med-Preview（参数结构公开，训练记录口径论文 322.7M 候选 vs 模型卡 164M/226B）；Aion 1.0（训练 token 总量未公开）；OpenAI GPT-6.3 Astra（参数量/架构/训练数据/上下文均未公开）、Anthropic Fable/Mythos 5.2、Gemini 4、Apple AFM、Qwen4-Max（训练数据）、Kimi K3.1、Mistral Large 4（训练数据总量）、Amazon Nova 2 / Ergo（训练数据量未公开）、xAI Grok 4.7、Meta Muse/LLaMA 4、StepFun Step 5（训练数据）、ByteDance Seed2.0 / Seed3D 3.0、InternLM Sage、InternLumina-U2（参数表摘要级）、NVIDIA Nemotron 3.5 Embed/Rerank（训练数据与上下文）、Qwen-Audio-3.1-Captioner 与 Qwen-SVG（参数量/训练数据量/上下文长度均未公开）、DeepSeek-V4.1-Flash-1214（参数量/训练数据量模型卡未给出，config 直连 401）等**多为厂商自报或未公开**。**指标均为厂商/作者自报；未独立复现；部分口径不可横比。**
- **Decision model 口径特别标注**：Gemini Decision 2 的 AA Decision Index 79 为 Artificial Analysis 榜单口径；Nemotron 3.5 Decision 同时给出 AA Decision Index v2.1 66 与 Hugging Face Decision Index 0.4.1 full 56.53（榜单主办方曾剔除一项疑训练数据重叠的私测后折算）；Sage-Decision-1.5 的数字为 Public Decision Index 0.3 / Vision Decision Index 0.3 口径，表中竞品分数（GPT-6 Luna Decisions、Microsoft Decision 1.1、Gemini Decision 1、Jev 1.14）均为模型卡引用，不可与 AA/其他榜单直接横比。三者均属“概率决策模型”而非生成式 LLM，不应与 GPT-6.3 Astra / Gemini 4 Neon 等旗舰直接比较感知/推理能力。
- **本窗口结论（目标 19 家）**：**新 arXiv Technical Report / System Card（arXiv/PDF）= 0 篇**；**新一手模型/模型卡/官方技术博客 = 6 项（Google DeepMind Gemini Decision 2、Lyria 4；NVIDIA Nemotron 3.5 Decision 8B；InternLM Sage-Decision-1.5 家族；ByteDance Seed3D 3.0；Microsoft Aion-1.0-Instruct-2.3B 补录）**；**补录 arXiv 技术报告 1 篇（InternLM Sage-Med-Preview `2611.34575` v2 Dec 9）**。依据：arXiv Export API Dec 15→16 关键词 0、Dec 14→16 “technical report” 13 篇均非目标旗舰；官方 RSS/News/WP-JSON/HF API 现场复核；xAI 403、Qwen/Baichuan 壳页、z.ai 404 如实标注并以 HF/RSS 补查。
- **无 arXiv technical report 的机构/模型**：OpenAI（系统卡 PDF）、Anthropic（系统卡 PDF）、Google Gemini 4 / Gemini Decision 2 / Lyria 4（Model Card / 官方博客）、Apple AFM（Tech Report 2025 有 arXiv，ASR 为研究论文，FLiTo 为研究模型）、Qwen4-Max（社区博客；Captioner/SVG 为 arXiv）、Meta Muse（eval report/model card）、xAI Grok 4.7（官方页）、Amazon Nova 2 / Ergo（AWS 博客/产品页）、Zhipu GLM-5.4（官方 blog）、Kimi K3.1（博客 + GitHub PDF）、StepFun Step 5（官方 blog + GitHub）、ByteDance Seed 生成模型（Seed3D 3.0 / Seed Audio 1.5 等官方 blog）、DeepSeek V4.1-Flash-1214 与 V4.1-Flash（官方更新日志/模型卡/PDF）、Mistral Large 4/Clipstral（alphaXiv）、NVIDIA Nemotron 3.5 Decision（官方博客 + HF 模型卡）、InternLM Sage-Decision-1.5（HF 模型卡）、Microsoft Aion 1.0（HF 模型卡）。
- **有 arXiv 一手技术报告（基线沿用）**：DeepSeek-V4 `2606.19348v1`；NVIDIA Nemotron Super `2611.22161v1` + Embed/Rerank `2612.02850v1`；InternLM Sage `2611.21072v2` + InternLumina-U2 `2610.20818` + **Sage-Med-Preview `2611.34575v2`（补录）**；Yi `2403.04652v3` + Yi-Lightning `2412.01253v5`；Baichuan-M3 `2602.06570v1` + M2 `2509.02208v1`；Microsoft Phi-4 `2412.08905v1` + Phi-4-reasoning-vision `2603.03975v1` + Fara-7B `2511.19663v1`；Apple AFM `2507.13575v3` + ASR `2612.15931v1`；GLM-5 `2602.15763v2`；ByteDance Seed2.0 `2607.00248v1` + EdgeBench `2607.05155v1`（Seed3D 2.0 `2605.13862` / 1.0 `2510.19944` 系列前作）；Mistral Crashtral `2612.04257v1`；Qwen-Audio-3.1-Captioner `2612.14740v1` + Qwen-SVG `2612.15631v1`。
- **重点关注六维**已逐家覆盖：**新架构（MoE / Mamba / Hybrid / Sparse / Loop / Decision 架构）**、**训练方法（pre-training / post-training / alignment / RL / decision tuning）**、**Scaling Law / 缩放分析**、**多模态**、**长上下文**、**推理模型 / reasoning**。**不构成投资建议。**
