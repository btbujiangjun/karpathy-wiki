---
title: 投资热点日报 — 2026-12-02（美股/港股/A 股/中概股/中概新能源/AI）
type: synthesis
created: 2026-12-02
updated: 2026-12-02
sources: [yahoo-finance-chart, yahoo-finance-rss, eastmoney-push2, eastmoney-news, sina-finance, 每日经济新闻]
tags: [investment-daily, us-stocks, hk-stocks, a-shares, adr, china-concept, ev, new-energy, ai, semiconductor, nvidia, tencent, alibaba, byd, cambricon, hygon, innolight, eoptolink, naura, amec, smic, coreweave, deepseek, ascend, robotics, autonomous-driving, daily-digest]
---

# 投资热点日报 — 2026-12-02（美股 / 港股 / A 股 / 中概股 / 中概新能源 / AI）

> **数据口径与诚实声明（重要）**
>
> - **本环境 `websearch` 不可用**（返回 `Web search cancelled`）。本报告改用 `webfetch` 直连行情接口与新闻流：**Yahoo Finance v8 chart API**、**Yahoo Finance RSS**、**东方财富 push2 批量行情**、**东方财富中文快讯**、新浪直连（`hq.sinajs.cn`，需 Referer）交叉核对。**不杜撰任何价格、涨跌幅或事件**；未获取到的条目明确标注「数据未取得」。
> - **三个市场时点不一致**（本报告生成于 **2026-12-02 UTC 03:04**，即美东 2026-12-01 22:04、北京/香港 2026-12-02 11:04）：
>   - **美股**：本次快照 = **2026-12-01 收盘**（`regularMarketTime` 21:00 UTC Dec 1，NYSE/Nasdaq），**非 2026-12-02 收盘**；另含 2026-12-02 隔夜**期货**快照（NQ=F −0.745% / ES=F −0.263% / YM=F +0.078%，~03:07 UTC）与 2026-12-01 12:00Z → 2026-12-02 02:50Z 的**新闻流**（标题级，部分未读全文）。2026-12-01 当日盘中数据未纳入。
>   - **港股**：**2026-12-02 上午盘中**快照（东财 ~11:04 香港时间），**非收盘**。
>   - **A 股**：**2026-12-02 上午盘中**快照（东财 ~11:04 北京时间），**非收盘**。
> - 涨跌幅以**上一交易日收盘**为基准（美股为 2026-11-30 收盘；港股/A 股为 2026-11-30 收盘 vs 今日盘中）。盘中数字随时间变动，**未做收盘复核**。
> - **代码说明**：C3.ai 在本数据源中代码为 **AI**（非 C3AI）；**极氪（ZK / 2498.HK）数据未取得**——本数据集 `2498.HK` 实际返回 *Robosense Technology*（速腾聚创），**非极氪**；比亚迪美股 OTC `BYDDF/BYDDY` 流动性极薄（成交量个位数~数十万），仅作参考；中芯国际港股 `0981.HK` 盘中波动（一源 53.15 −0.28%，另一源 ~11:07 53.6 +0.563%），**非收盘**。
> - 事件多来自新闻标题与快讯摘要，**部分仅为标题级**，关键事实以原始披露为准；**不构成投资建议**。

---

## 0. 大盘与板块概览

### 美股（2026-12-01 收盘 + 2026-12-02 隔夜期货 + 新闻）

| 指数 | 代码 | 收盘(Dec 1) | 涨跌 | 说明 |
|------|------|------------|------|------|
| 标普 500 | ^GSPC | 7,404.20 | **+0.81%** | 纳指/道指同涨，科技领涨；"strong start to December" |
| 纳斯达克综合 | ^IXIC | 24,800.05 | **+1.31%** | AI 半导体 + 存储 + 光通信领涨；费城半导体指数 +4%+ |
| 道琼斯工业 | ^DJI | 50,935.33 | +0.22% | 道指日线六连涨（中文源） |
| CBOE VIX | ^VIX | 19.26 | **−12.29%** | 恐慌指数大幅回落（前值 21.96） |

- **隔夜期货（2026-12-02 ~03:07 UTC，非收盘）**：纳指期货 **NQ=F 27,358.0 −0.745%**、标普期货 **ES=F 7,395.75 −0.263%**、道指期货 **YM=F 51,020.0 +0.078%**。新闻标题口径：*"Dow Jones Futures: Techs Fall As Lawmakers Rip Nvidia CEO Jensen Huang"* —— **Dec 1 大涨后 Dec 2 隔夜科技小幅承压**。
- **主线**：**AI 半导体 + 存储 + 光通信复苏**——AMD +8.40%、SMCI +7.76%、PLTR +7.22%、MRVL +6.03%、MU +5.96%、AVGO +5.42%、ARM +4.76%、TSM +3.54%、NVDA +2.70%；**Snowflake 当日财报**、**Salesforce 当日财报**；**微软/苹果相对抗跌**；**中概股分化**（阿里/拼多多/贝壳/BILI 强，JD/NIO/LI 弱）。
- **非科技大新闻**：*Warren Buffett died at 96*（伯克希尔 / BRK 相关报道，多源），对整体市场情绪有影响，但非本报告科技聚焦范围。
- **关键催化（见下文 AI 主题）**：NVIDIA 黄仁勋 **国会证词** + 国会追问；**英伟达高端芯片租赁价暴跌 40%**；**DeepSeek 开源昇腾生产级推理代码**；**AI 资本开支/OpenAI 现金消耗**；**SNOW / CRM 财报**。

### 港股（2026-12-02 上午盘中）

| 指数/标的 | 代码 | 现价(HK$) | 涨跌 | 备注 |
|------|------|----------|------|------|
| 恒生指数 | HSI | 22,495.85 | **−1.34%** | 港股科技普跌、情绪偏弱 |
| （美股昨夜对照）纳指 | ^IXIC | — | +1.31% | 港股今日未同步外盘走强 |

### A 股（2026-12-02 上午盘中）

| 指数 | 代码 | 点位 | 涨跌 | 备注 |
|------|------|------|------|------|
| 上证指数 | 000001.SS | 3,653.47 | +0.01% | 大盘基本平盘 |
| 深证成指 | 399001.SZ | 10,992.40 | −0.08% | — |
| 创业板指 | 399006.SZ | 2,463.66 | −0.22% | 科技成长略弱 |
| 科创50 | 000688.SS | 1,373.69 | +0.15% | 半导体/硬科技略强 |
| 沪深300 | 000300.SS | 4,060.84 | −0.52% | — |

---

## 1. 美股 Mag 7 + AI（NASDAQ / NYSE；数据 = 2026-12-01 收盘 vs 2026-11-30，非 Dec 2 收盘）

### Mag 7

#### Apple 苹果 — `AAPL` — NASDAQ — Consumer Electronics / 科技
- **热点事件**：无公司特定重大 AI 新闻进入今日头条；前 CEO/董事长 Tim Cook 向 *Warren Buffett* 致悼；新闻讨论 AI"Root Around the App Store"风险、Siri AI 等既有线索；部分观点称"Is Apple the Safe Haven in this AI Sell-Off"。
- **市场反应**：**$351.19，−0.79%**（前收 $354.00，成交 ~38.4M）。
- **投资逻辑**：Mag 7 中唯一盘中下跌者之一；**安全资产属性 vs AI 落后争议**并存。苹果 AI（Siri AI / Apple Intelligence）整合仍是长期看点，但短期 AI 溢价让位于基本面；无当日催化下相对抗跌。

#### Microsoft 微软 — `MSFT` — NASDAQ — 软件 / 云 / AI
- **热点事件**：Satya Nadella 向 Warren Buffett 致悼；报道称 **向 60,000 名员工提供 Buyout**；"Microsoft Stock Is Now Down for 2026"；新闻穿插 **NVIDIA 与华盛顿缓和、NVIDIA 监管风险**讨论（"Nvidia is playing nice with Washington: Microsoft shows the risk"）。**无当日 AI 产品重大发布**。
- **市场反应**：**$475.46，−2.41%**（前收 $487.20，成交 ~34.3M）。**Mag 7 当日跌幅最大**。
- **投资逻辑**：AI 资本开支（Capex）压力 + 无新催化 + 2026 年至今走弱；**Azure + Copilot + OpenAI 投资**长期逻辑未破，但短期估值承压；**NVIDIA 监管风险外溢**至"自建+采购算力"的微软。

#### NVIDIA 英伟达 — `NVDA` — NASDAQ — 半导体 / AI 算力（NasdaqGS）
- **热点事件（多条，重点）**：
  - **黄仁勋国会证词（2026-12-01）**：NVIDIA 高管赴华盛顿，CEO Jensen Huang **向国会作证**并"两个目标"——缓和**间谍丑闻**（"Capitol Hill spying scandal"）、宣传公司**经济价值**；同日**众议院闭门质询**黄仁勋；多篇标题质疑 *"Is Jensen Huang Nvidia's biggest risk?"*、*"Lawmakers Rip Nvidia CEO"*。**国会监管风险**今日最突出。
  - **Dan Ives 仍看多**：*"Ives Backs Nvidia AI Trade Even If 20% of Data Centers Never Get Built"*。
  - **$500B AI 芯片反弹 + Micron**："Nvidia, Broadcom lead $500B rally as chips get their best start to December in nearly 30 years"；**NVIDIA 称 Micron 将在美国内存制造投资 >$250B**（与 NVIDIA 自身回购形成竞争叙事）。
  - **与 Cerebras 多年合作**：与 **Cerebras** 达成多年合作，整合 **Wafer-Scale + NVIDIA GPU** 支持 **AI agentic inference**（CBRS +17.3%）。
  - **英伟达高端芯片租赁价暴跌 40%**（东财快讯，标题级；"大空头"警告下跌或才刚开始）——**算力租赁定价承压**信号。
- **市场反应**：**$156.67，+2.70%**（前收 $152.55，成交 ~232M；中文源口径 +2.78%）。**Dec 1 大涨 vs Dec 2 隔夜科技回落**（NQ=F −0.745%）。
- **投资逻辑**：**AI 算力龙头 + 数据中心需求**核心逻辑完好（产能售罄、客户 Capex 上行、与上下游加深绑定 Micron/Cerebras），但**估值 + 监管（国会/出口管制）+ 算力租赁价格下行 + 高额 Capex 可持续性**是三重风险；当日先涨后隔夜回落，符合"大涨后利好出尽/监管追问"。

#### Alphabet（Google）谷歌 — `GOOGL` — NASDAQ — 互联网 / 云 / AI
- **热点事件**：**Warren Buffett 逝世**报道（非 AI）；JPMorgan *AI Playbook for 2027* 提及；既有 Gemini 4 / AI 资本开支线索（详见姐妹 [[synthesis/2026-12-02/tech-report-digest|LLM 技术报告速览 2026-12-02]]）。**当日无公司重大 AI 新闻**。
- **市场反应**：**$299.98，+1.63%**（前收 $295.16，成交 ~41.7M）。
- **投资逻辑**：**Google Cloud + Gemini + 自研 TPU/算力 + 搜索 AI 变现**；温和上涨、无当日催化；AI Capex 下的利润率仍是疑问。

#### Amazon 亚马逊 — `AMZN` — NASDAQ — 电商 / 云 / AI（NasdaqGS）
- **热点事件**：**re:Invent**——AWS CEO "We can't keep them on the shelf"；**AWS 推出 `Trainium3SR` 芯片包**；**发布 `Ergo` open-weight 模型**；**Blackstone $720M CMBS 为 Amazon-leased 数据中心融资**；报道 **NVIDIA + Megaspeed 与 Alibaba 子公司达成 >$13B 交易**。
- **市场反应**：**$262.48，+1.45%**（前收 $258.74，成交 ~56.6M）。
- **投资逻辑**：**AWS 增长 + 自研芯片（Trainium）+ open-weight 模型 + AI 数据中心融资（REIT/CMBS 渠道）**；Amazon 在 AI 基础设施资本开支下仍相对稳健；Capex 规模与回报节奏是风险。

#### Tesla 特斯拉 — `TSLA` — NASDAQ — 电动车 / 自动驾驶 / 机器人
- **热点事件**：**收于 5 个月高点**，催化 **SpaceX 合并传闻**；**Musk 称 FSD V15 是 "25 Times"**；**Robotaxi 进展 + 机器人**相关新闻；关于"自动驾驶成为商品"与 Tesla 194x P/E 的争议。**SpaceX-Tesla 合并未证实**。
- **市场反应**：**$424.46，+2.59%**（前收 $413.73，成交 ~34.99M）。
- **投资逻辑**：**自动驾驶（FSD/Robotaxi）+ 人形机器人 Optimus + 能源**；**SpaceX 合并传闻**带来事件性波动；EV 竞争激烈、利润率承压、估值高；事件驱动属性强。

### AI 相关（NASDAQ / NYSE；数据 = 2026-12-01 收盘）

#### Palantir Technologies — `PLTR` — NASDAQ — AI 软件 / 数据 / 政府与企业
- **热点事件**：**5 星分析师给出 Street-high 目标价**；**Palantir + 5-year AI deal with Italian drugmaker**；**Bernstein & Stifel 'Buy'**；"Stocks Climb Buoyed By AI Trade"。（背景：此前 Palantir-NVIDIA 合作、政府/国防 AI。）
- **市场反应**：**$180.55，+7.22%**（前收 $168.39，成交 ~27.2M）。
- **投资逻辑**：**AIP + 政府/国防 + 企业 AI 落地**、商业化拐点；近期获分析师上调与大单催化；但估值高、波动大。

#### AMD 超威半导体 — `AMD` — NASDAQ — 半导体 / AI 算力
- **热点事件**：**数据中心收入近翻倍**；**Helios 需规模化**；"AMD's AI Growth Could Outrun Wall Street's Forecasts"；背景 **AMD 对华出口许可**（美方批准 879k NVDA/AMD 对华，RSS 标题级）。
- **市场反应**：**$463.70，+8.40%**（前收 $427.78，成交 ~29.7M；中文源 +8%+）。**当日涨幅最大 AI 标的之一**。
- **投资逻辑**：**MI 系列 AI GPU + 数据中心翻倍 + Helios 平台 + CPU/服务器**；相对 NVIDIA 的**性价比第二梯队**；估值偏高、需 Helios 放量兑现。

#### Broadcom 博通 — `AVGO` — NASDAQ — 半导体 / 网络 / 存储 + VMware
- **热点事件**：**季度 AI 芯片收入 $21.7B**；Morgan Stanley Mike Wilson *"Next Leg of Bull Market... Broadcom, Not Nvidia, Leads It"*；Bernstein names top chip stocks；"$500B rally"成分。（公司财报时间以原始披露为准。）
- **市场反应**：**$341.86，+5.42%**（前收 $324.30，成交 ~26.4M）。
- **投资逻辑**：**自研 AI ASIC（XPU）+ 网络 + 存储 + VMware**；AI 收入爆发 + 多元化；**利润率/财报口径**是关注点。

#### TSMC 台积电 — `TSM` — NYSE — 半导体代工 / 先进制程
- **热点事件**：**TSMC vs ASML 估值讨论**；**新关税"放过台湾芯片"**；背景 **TSMC + Anthropic/OpenAI 资本合作**、**A14 PDK v0.9**、**美国亚利桑那产能**、**TSMC vs 国产算力**（**既往口径，本窗口未复核**）；**SemiAnalysis 警告 US 规则后对华设计者订单取消**（RSS 标题级）。 
- **市场反应**：**$378.32，+3.54%**（前收 $365.37，成交 ~13.7M）。
- **投资逻辑**：**全球先进制程瓶颈 + AI 需求**；**地缘政治 + 出口管制 + 估值**风险；受益 AI capex 的**卖水人**。

#### Salesforce 赛富时 — `CRM` — NYSE — 企业软件 / AI（Agentforce）
- **热点事件**：**当日（Dec 2）财报**——*"Salesforce Agentforce Faces December 2 Earnings Test"*、"Strong software earnings could lift sector sentiment, Salesforce as bellwether"。**财报后数字未在本快照核验**。
- **市场反应（财报前快照，Dec 1 收盘）**：**$194.49，+0.48%**（前收 $193.56，成交 ~6.5M）。
- **投资逻辑**：**Agentforce（AI Agent）+ 数据云**；"cheap Salesforce"叙事；**当日财报是关键变量**，本报告不臆测结果。

#### Oracle 甲骨文 — `ORCL` — NYSE — 云 / 数据库 / AI 算力
- **热点事件**：**Fiscal Q2 后、Earnings 前**；*"Oracle Looks Cheap Ahead of Earnings"*、*"CEO says growth strong"*；背景 **Oracle $3000 亿 OpenAI 算力合约**、**$664B backlog**、**债务/违约保险/信用风险**讨论（**既往报告口径，本窗口未复核**）。 
- **市场反应**：**$109.23，−1.10%**（前收 $110.44，成交 ~26.7M）。**当日唯一 Mag 7 之外 AI 大票下跌**。
- **投资逻辑**：**OCI 云 + AI 算力大单 + 数据库**；但**巨额债务融资算力 + 现金流 + 估值**是核心争议；财报窗口。

#### Snowflake 雪花 — `SNOW` — NYSE — 数据云 / AI
- **热点事件**：**当日（Dec 2）财报**——*"Snowflake Trades on Sales... Its December 2 Report Must Show Cash Flow"*、"What to Watch When Snowflake Reports Earnings on December 2"、"9 Big Funds Sold Snowflake... Before Earnings"。**财报后数字未在本快照核验**。
- **市场反应（财报前快照，Dec 1 收盘）**：**$299.72，+2.92%**（前收 $291.21，成交 ~9.6M）。
- **投资逻辑**：**AI 数据平台 + consumption**；财报**现金流**是关键；历史大基金减持后的风险。

#### C3.ai — `AI`（NYSE；非 C3AI）— AI 软件
- **热点事件**：无当日公司特定新闻进入头条；（用户点名）AI 应用。 
- **市场反应**：**$10.79，+3.155%**（前收 $10.46；NYSE；本数据源代码 `AI`，`C3AI/C3.C3AI` 查询 404）。
- **投资逻辑**：**企业 AI 应用 + C3 Generative AI**；但**无盈利 + 估值 + 竞争**，相对 Mag 7/AI 硬件弱势历史；当日小涨。

#### 其他 AI 相关（2026-12-01 收盘）

| 公司 | 代码 | 交易所 | 价格 | 涨跌 | 热点/逻辑要点 |
|------|------|--------|------|------|--------------|
| Super Micro Computer 超微电脑 | SMCI | NASDAQ | $25.62 | **+7.76%** | AI 服务器；**前期低谷后反弹** |
| Micron 美光 | MU | NASDAQ | $731.58 | **+5.96%** | **NVIDIA 宣布 Micron >$250B 美国内存投资**；**HBM 2027 供应锁定**；Korean chip exports record；SK Hynix +5% |
| Marvell 迈威尔 | MRVL | NASDAQ | $153.67 | **+6.03%** | 定制硅/网络/光子；AI 数据中心互联 |
| ARM | ARM | NASDAQ | $179.48 | +4.76% | CPU IP；AI/边缘 |
| Cerebras Systems | CBRS | NASDAQ | （本源未取得） | （+17.3% 中文源称） | **多年 NVIDIA 合作**；wafer-scale + GPU agentic inference |
| Anthropic（私营） | （ANTHROPIC；本源未取得公开价） | — | — | （中文源称 +4%+ 连涨四天创收盘新高，疑似非公开代码/不同口径） | **IPO 准备**（S-1 口径见既往报告）；**英伟达听证影响 backer**；非本快照可验证 |

> C3.ai 代码 `AI`；**Cerebras `CBRS` 价格本源未取得**（限流），涨幅来自中文标题级报道；**Anthropic 非公开上市**（ANTHROPIC/ANT 口径与本数据源不一致，**不杜撰价格**）。

---

## 2. 港股科技 / AI（HKSE；2026-12-02 上午盘中；恒生 HSI −1.34%）

> 港股今日科技普跌、情绪偏弱；昨夜美股科技大涨未同步。以下为盘中快照。

#### Tencent Holdings 腾讯控股 — `0700.HK` — HKSE — 互联网 / 游戏 / 云 / AI
- **热点事件**：**Tencent Hy3D 3.6** 3D 资产生成发布（2026-11-30）；**Tencent Cloud + Maxim's / Tec-Do** AI 合作；**OceanBase A1 轮**参与；背景 **游戏 + 微信 + 云 + AI**。**无今日盘中重大新闻**。
- **市场反应**：**HK$341.80，−2.34%**（盘中高 351.40 / 低 341.20 / 开 347.20）。 
- **投资逻辑**：**中国最大 AI 应用入口 + 云 + 广告 + 游戏**；**Hy3D/混元 + AI 资本开支**；今日港股弱势下承压。

#### Alibaba 阿里巴巴 — `09988.HK` — HKSE — 电商 / 云 / AI（BABA 美股见中概）
- **热点事件**：新闻提 **NVIDIA + Megaspeed 与 Alibaba 子公司 >$13B 交易**；**国家市场支持**；**NVIDIA China chip halt / US export controls**主题；**Qwen4-Max 等大模型**背景。 
- **市场反应**：**HK$86.15，−1.37%**（盘中高 87.90 / 低 86.05）。 
- **投资逻辑**：**阿里云 AI + Qwen + 电商 + 国产算力**；**出口管制 + 国产替代**双刃；**NVIDIA 大单 + 国家支持**支撑。

#### Meituan 美团 — `03690.HK` — HKSE — 本地生活 / 即时零售 / AI
- **热点事件**：无今日盘中重大新闻；背景 **Q3 2026 扭亏、营收 +21%、交付价格战降温**、**AI 转型**（"Strategic AI Pivot"）。 
- **市场反应**：**HK$64.85，−1.97%**。 
- **投资逻辑**：**即时零售护城河 + AI 赋能 + 盈利修复**；但本地生活竞争 + 今日港股弱势。

#### Xiaomi 小米集团 — `01810.HK` — HKSE — 智能手机 / IoT / 汽车 / AI（小米SU7）
- **热点事件**：**小米汽车 11 月交付连续两个月 >50,000 辆**；**EV + AI + IoT**；背景 **小米SU7**；（旧报道称 profit −68%/EV −20% **标题级、本窗口未复核**，不采信）。 
- **市场反应**：**HK$24.90，−2.96%**。 
- **投资逻辑**：**手机+IoT 基本盘 + 汽车放量 + 自研 AI**；**汽车烧钱 + 存储/芯片成本 + 出口管制**风险；今日走弱。

#### Baidu 百度 — `09888.HK` — HKSE — AI / 搜索 / 自动驾驶（BIDU 美股见中概）
- **热点事件**：**Alibaba vs Baidu AI 对比**；**NVIDIA/AMD 对华芯片放行**；**文心大模型**背景；**双重上市（HK + US）分化**。 
- **市场反应**：**HK$63.80，−0.31%**（相对抗跌）。 
- **投资逻辑**：**文心 + Apollo 自动驾驶 + AI 云 + AI 搜索**；**对华芯片放行**利好；**商业化 + 份额**压力。

#### NetEase 网易 — `09999.HK` — HKSE — 游戏 / 互联网（NTES 美股见中概）
- **热点事件**：**NetEase Cloud Music**相关；背景 **Q3 2026 游戏收入**、**分红提升**；无今日科技重大新闻。 
- **市场反应**：**HK$161.70，−1.87%**。 
- **投资逻辑**：**游戏现金流 + 分红 + IP**；非 AI 核心；今日跟随港股走弱。

#### Kuaishou 快手 — `01024.HK` — HKSE — 短视频 / 直播 / AI 视频
- **热点事件**：**Kling（可灵）8K image model** 发布（2026-11-28）；**Kling AI 视频/图像生成**；背景 **Q3 2026**。 
- **市场反应**：**HK$20.28，−1.27%**。 
- **投资逻辑**：**Kling AI 视频模型商业化 + 广告 + 电商**；今日走弱。

#### SMIC 中芯国际 — `0981.HK` — HKSE — 半导体代工（纯景）
- **热点事件**：**DeepSeek 开源昇腾推理**对**国产算力链催化**；**US 对华芯片管制 + 国产替代**；背景 **Q3 2026 业绩超预期**、**SMIC 对华核准**。 
- **市场反应**：**HK$53.15，−0.28%**（盘中另一快照 ~11:07 **53.6 +0.563%**；**非收盘，波动**；A 股中芯 `688981.SS` −0.37%）。 
- **投资逻辑**：**中国大陆最大晶圆代工 + 国产替代核心**；**出口管制 vs 国产需求**；**先进制程落后 + 地缘**风险；**DeepSeek+昇腾**放大国产算力需求。

#### Lenovo 联想集团 — `00992.HK` — HKSE — PC / 服务器 / AI 基础设施
- **热点事件**：**ISG 双料 Leader**（数字可持续）；**Record AI revenue**背景；**AI 服务器**。 
- **市场反应**：**HK$18.44，−1.34%**。 
- **投资逻辑**：**PC 复苏 + AI 服务器 + ISG**；**存储/芯片成本 + PC 周期**风险。

#### SenseTime 商汤科技 — `0020.HK` — HKSE — AI 软件 / 计算机视觉 / 大模型
- **热点事件**：无今日盘中重大新闻；背景 **日日新大模型 + AI 应用**；（出口管制主题）。 
- **市场反应**：**HK$1.01，−3.79%**。 
- **投资逻辑**：**国产大模型 + 政企 + 智慧城市**；**盈利 + 芯片管制 + 估值**高风险；今日走弱。

#### Zeekr 极氪 — `ZK`（NYSE 美股 ADR）/ `2498.HK` — 新能源车
- **市场反应**：**数据未取得**。`ZK` 在本数据源返回空；**`2498.HK` 在本数据集返回 *Robosense Technology*（速腾聚创），非极氪**，**不采信**为极氪价格。 
- **热点事件**：**极氪 11 月交付 32,879 辆（+14.0%）**（中文快讯）；**极氪机器人/智能化**背景。 
- **投资逻辑**：见中概新能源节；**价格数据缺失，不下结论**。

---

## 3. A 股 AI 概念 / 算力 / 芯片 / 大模型 / 光模块 / 半导体设备（2026-12-02 上午盘中；非收盘）

> 大盘平盘；**国产算力主线分化**：海光/中科曙光/三六零/工业富联/讯飞偏强，**寒武纪回吐**、光模块与设备小幅回调、新能源承压。**关键催化：DeepSeek 开源生产级昇腾推理代码** + 英伟达高端芯片租赁价暴跌 40%（利好国产替代叙事 vs 算力租赁降价压力，方向待辨）。

### 算力 / 芯片 / AI 概念

| 公司（中/英） | 代码 | 交易所/板块 | 价格(¥) | 涨跌 | 热点与投资逻辑要点 |
|------|------|------------|--------|------|------|
| 寒武纪 Cambricon | 688256 | 科创板 STAR | 1,033.50 | **−3.16%** | 国产 GPU 龙头；**前日大涨后今日回吐**；AI 芯片国产化 + 算力租赁价格下行 + 估值高；**数据中心国产替代**核心 |
| 海光信息 Hygon Information Technology | 688041 | 科创板 STAR | 199.81 | **+2.47%** | x86 兼容 + DCU；**国产 CPU/DCU**；**对华芯片放行**；**DeepSeek+昇腾**国产算力催化 |
| 中科曙光 Sugon | 603019 | 上交所主板 | 80.61 | **+2.22%** | 算力整机/超算/存储；**国产算力**；**新 AI 基础设施**背景 |
| 科大讯飞 iFLYTEK | 002230 | 深交所主板 | 36.32 | +1.09% | **大模型 + AI 应用 + 教育/政企**；**AI 语音**；**Spark**大模型 |
| 三六零 360 | 601360 | 上交所主板 | 8.18 | **+4.34%** | **AI 大模型 + 安全 + 搜索**；**当日相对强**；估值低 |
| 中芯国际 SMIC | 688981 | 科创板 STAR | 130.52 | −0.37% | 晶圆代工；**国产替代 + DeepSeek+昇腾催化**；**出口管制**风险；港股 0981.HK 盘中分化 |
| 工业富联 Foxconn Industrial Internet | 601138 | 上交所主板 | 44.31 | +0.98% | **AI 服务器/数据中心制造**；全球 AI capex 受益；**客户集中 + 利润率** |
| 摩尔线程-U Moore Threads | 688795 | 科创板 STAR | 300.11 | −0.55% | **国产 GPU**；新股/高弹性；估值高 |
| 景嘉微 Jingjia Micro | 300474 | 深交所创业板 ChiNext | 47.50 | +1.06% | 国产 GPU/图形处理；军工+AI；小盘 |
| 中航光电 AVIC Jonhon | 002179 | 深交所主板 | 36.21 | +1.86% | 连接器；**AI 服务器/数据中心互联**；军工+民用 |

### 光模块 / 光通信

| 公司（中/英） | 代码 | 交易所/板块 | 价格(¥) | 涨跌 | 热点与投资逻辑要点 |
|------|------|------------|--------|------|------|
| 中际旭创 Zhongji Innolight | 300308 | 深交所创业板 | 494.77 | **−0.01%** | **全球光模块龙头**；**AI 数据中心互联 + 1.6T/3.2T**；前日大涨今日持平；估值高；**出口管制风险** |
| 新易盛 Eoptolink | 300502 | 深交所创业板 | 222.14 | +0.55% | **800G/1.6T 光模块**；AI capex 受益；**海外大客户** |

### 半导体设备

| 公司（中/英） | 代码 | 交易所/板块 | 价格(¥) | 涨跌 | 热点与投资逻辑要点 |
|------|------|------------|--------|------|------|
| 北方华创 NAURA | 002371 | 深交所主板 | 556.04 | −1.43% | **国产半导体设备龙头**；刻蚀/沉积/清洗；**国产替代**；**Bernstein 入选**；出口管制风险 |
| 中微公司 AMEC | 688012 | 科创板 STAR | 274.68 | −0.45% | **刻蚀设备**；**国产替代**；高端制程；**Bernstein 入选** |

---

## 4. 中概股 / China ADR（美国上市；数据 = 2026-12-01 收盘 vs 2026-11-30；非 Dec 2）

> **整体**：中概 ADR 分化；**BABA/PDD/BEKE/BILI 强**，**JD/NIO/LI 弱**；**DeepSeek+昇腾 + NVIDIA 对华芯片放行 + 国家市场支持**背景；**Nasdaq 中国金龙指数 −0.03%（中文源口径）**。港股双重上市标的与港股联动（见第 2 节）。

| 公司（中/英） | 代码 | 交易所/板块 | 价格 | 涨跌 | 热点事件 + 投资逻辑要点 |
|------|------|------------|------|------|------|
| Alibaba 阿里巴巴 | BABA | NYSE | $88.55 | **+0.59%** | 阿里云 AI + Qwen + 国家支持 + NVIDIA $13B 交易；港股 09988.HK 今日盘中 −1.37%（分化） |
| PDD Holdings 拼多多 | PDD | NASDAQ | $88.69 | **+0.61%** | **Bernstein 'vote for defensive growth'**；**PDD +12% in a month despite flat sales**；低价电商 + Temu |
| JD.com 京东 | JD | NASDAQ | $26.07 | −2.01% | **Michael Burry buying more JD + Chinese names**（'not a bet on China, a bet on cheap'）；但今日走弱 |
| Baidu 百度 | BIDU | NASDAQ | $65.47 | +1.44% | 文心 + Apollo + AI 云；**对华芯片放行**；港股 09888.HK 今日 −0.31%（分化）；双重上市 |
| NetEase 网易 | NTES | NASDAQ | $105.37 | −0.23% | 游戏现金流 + 分红；港股 09999.HK 今日 −1.87%；双重上市分化 |
| KE Holdings 贝壳 | BEKE | NYSE | $18.65 | **+2.47%** | 房产交易 + 新房 + AI；中概强 |
| Trip.com 携程 | TCOM | NASDAQ | $41.31 | +0.17% | 旅游 + 住宿；**美股/港股双重上市**；平盘 |
| Full Truck Alliance 满帮 | YMM | NYSE | $9.24 | +0.54% | 货运平台；中概反弹 |
| Vipshop 唯品会 | VIPS | NYSE | $12.71 | +0.40% | 特卖电商；中概反弹 |
| BOSS Zhipin BOSS直聘 | BZ | NASDAQ | $14.09 | +0.04% | **BZ +6.28%（Dec1 既往口径）/ 今日平**；招聘 + AI 匹配；今日平盘 |
| 雾芯科技 Relx | RLX | NYSE | $1.63 | +1.88% | （雾芯科技 / 电子雾化相关；用户点名；非科技 AI 核心） |
| Tencent Music 腾讯音乐 | TME | NYSE | $10.27 | +0.10% | 音乐 + 直播；腾讯生态；**TME +5.87% Dec1 既往口径 / 今日平** |
| Bilibili 哔哩哔哩 | BILI | NASDAQ | $11.74 | +1.34% | **中概当日较强**；视频 + 社区 + 直播；**AI 内容**背景 |
| Li Auto 理想汽车 | LI | NASDAQ | $12.12 | −2.34% | **November deliveries 45,250 (+36% YoY; cumulative >1.9M)**；EV + 增程 + 自动驾驶；今日走弱；港股 02015.HK −2.29% |
| XPeng 小鹏汽车 | XPEV | NYSE | $8.81 | −0.90% | **November deliveries record 60,041 (+63% YoY; +20% MoM)**；**Turing AI + IRON 机器人 + 2027 Robotaxi**；今日走弱；港股 09868.HK −5.69% |
| NIO 蔚来 | NIO | NYSE | $2.68 | **−7.27%** | **Q3 2026 财报（Dec 1）→ sinks on weaker FY revenue outlook + lingering losses**；**EV 价格战 + 损失**；港股 09866.HK **−9.57%**；**最弱之一** |
| Zeekr 极氪 | ZK | NYSE | **数据未取得** | — | 极氪 11 月交付 32,879 (+14%)；**ZK 本源无数据** |

> **雾芯科技**：用户代码 `RLX`；本数据源 `RLX` = 雾芯科技 Relx（$1.63 +1.88%）。

---

## 5. 中概新能源 / 电动汽车 / 新能源（2026-12-01 收盘 + 2026-12-02 港股/A 股盘中；双重上市）

### 特斯拉 + 比亚迪 + 理想 + 小鹏 + 蔚来 + 极氪 + 小米SU7

| 公司（中/英） | 代码 | 交易所/板块 | 价格 | 涨跌 | 热点事件 + 投资逻辑要点 |
|------|------|------------|------|------|------|
| Tesla 特斯拉 | TSLA | NASDAQ | $424.46 | **+2.59%** | **SpaceX 合并传闻 + 5-month high + FSD V15 + Robotaxi + Optimus**；估值高 + 竞争；事件驱动 |
| BYD 比亚迪 | 002594.SZ | 深交所 | ¥73.83 | −3.89% | **EV 销量里程碑**、**"sends blunt warning to Tesla"**、**strong sales but price competition brutal**；今日 A 股走弱；美股 OTC **BYDDF $7.60 +0.66%** / **BYDDY $7.59 +1.47%**（**极薄流动性，不可信口径**） |
| BYD 比亚迪 | BYDDF / BYDDY | OTC | 见左 | 见左 | 美股 OTC ADR，**流动性极薄**，不作为主信号 |
| Li Auto 理想汽车 | LI / 02015.HK | NASDAQ / HKSE | $12.12 / HK$46.10 | −2.34% / −2.29% | **Nov deliveries 45,250 (+36%)**；增程+纯电；双重上市分化/同步走弱 |
| XPeng 小鹏 | XPEV / 09868.HK | NYSE / HKSE | $8.81 / HK$32.48 | −0.90% / −5.69% | **Nov deliveries record 60,041 (+63%)**；**IRON 机器人 + 2027 Robotaxi**；双重上市分化 |
| NIO 蔚来 | NIO / 09866.HK | NYSE / HKSE | $2.68 / HK$20.22 | **−7.27% / −9.57%** | **Q3 财报 → 亏损 + FY revenue outlook 弱**；价格战；**最弱** |
| Zeekr 极氪 | ZK / 2498.HK | NYSE / HKSE | **数据未取得** | — | **11 月交付 32,879 (+14%)**；ZK 无数据；**2498.HK 本数据集=Robosense 非极氪** |
| Xiaomi SU7 小米SU7 / 小米集团 | 01810.HK | HKSE | HK$24.90 | −2.96% | **小米汽车 11 月连续两个月交付 >50k**；手机+IoT+汽车+AI；烧钱+成本 |

### 宁德时代 + 阳光电源 + 隆基绿能（+ 双重上市）

| 公司（中/英） | 代码 | 交易所/板块 | 价格 | 涨跌 | 热点事件 + 投资逻辑要点 |
|------|------|------------|------|------|------|
| CATL 宁德时代 | 300750.SZ | 深交所创业板 | ¥208.86 | **−5.06%** | **动力电池龙头**；**NING SERVICE / POSCO 锂合作 / Ford 用 CATL 技术在密歇根造电芯**；**电池成本 + 价格战 + 周期**；今日走弱；美股 **CATL（NasdaqGM）$9.81 +0.04%**（极薄）；宁德时代 **HK 3750/03750 口径本源未取得** |
| Sungrow 阳光电源 | 300274.SZ | 深交所创业板 | ¥74.08 | −1.24% | **储能 + 光伏逆变器龙头**；**380MW BESS Spain（Actuate）**（11-25 签 / 24 报）；**PowerKeeper + 新能源+AI**；今日小跌 |
| LONGi 隆基绿能 | 601012.SS | 上交所主板 | ¥10.93 | −0.46% | **光伏组件/硅片**；**Solar-Storage 转型**；**COP31**；**BNEF Tier1 10 连**；**组件价格 + 产能过剩**风险；今日小跌 |

> 宁德时代港股（`03750.HK`）本源未取得，**不杜撰**；CATL 美股 Nasdaq 流动性极薄。

---

## 6. AI 热点主题（Cross-Cutting；2026-12-02）

> 事件来源：Yahoo RSS + 东方财富快讯；**部分为标题级**，未读全文；**财报/数字以原始披露为准**。

### 新模型发布（本窗口增量；完整清单见姐妹 [[synthesis/2026-12-02/tech-report-digest|LLM 技术报告速览 2026-12-02]] + [[synthesis/2026-12-02/arxiv-daily|arXiv Daily 2026-12-02]]）
- **Meta Muse Charm**：$299 **Muse Charm AI gadget**，"beats OpenAI to market"。 
- **Amazon re:Invent**：**Trainium3SR 芯片包** + **Ergo open-weight 模型**。 
- **Tencent Hy3D 3.6**：专业 3D 资产生成。**Kuaishou Kling 8K image model**。**Kling**。 
- **DeepSeek V4.1 Flash** 既有口径 + 昇腾生产级推理。 
- **腾讯/阿里/百度/小米国产大模型**既有口径见姐妹 digest。

### DeepSeek + 昇腾（Ascend）国产算力（重点，2026-12-01 披露，今日催化）
- **DeepSeek 正式开源 `DeepInfer` 在华为昇腾（Ascend）平台上的生产级推理代码**；系统性优化核心算子、通信与内存、推理流程与任务调度；**昇腾上全球第一梯队低延迟 + 经济性**；**生产环境承接 `DeepSeek V4.1 Flash` 大规模用户流量**。 
- **指标（源自披露）**：平均 **98K Tokens 输入** 下，**P50 首字时延（TTFT）277ms**，**单流输出 138 Tokens/s**，折合**每卡每小时 ~118 元**（闲时价）。 
- **叙事**：*"DeepSeek+昇腾 大消息"* / *"DeepSeek验证昇腾推理能力 国产算力链再迎新催化"* → **加速国产算力软硬件生态协同**；**催化国产算力链**（半导体、昇腾生态、中芯/海光/寒武纪等）。**今日 A 股对应板块分化，未一边倒**。 
- （链接：每日经济新闻/东方财富 2026-12-02。）

### AI 资本开支 / 财报
- **OpenAI 现金消耗**：预计今年现金消耗飙升至 **$450 亿**（前年初预计 $250 亿；东财快讯标题级）。 
- **AI capex 可持续性 + 信用**：ORCL 巨额算力债务/信用、CRWV/NBIS 算力租赁、NVIDIA 高端芯片租赁价暴跌 40% 等**算力定价**信号。 
- **当日财报**：**SNOW**、**CRM**（Dec 2）；**ORCL** 临近；**AVGO** 等。**财报后数字本快照未核验**。 
- **JPMorgan AI Playbook 2027**：偏向**能从 AI 赚钱者**而非纯基础设施。 

### 数据中心
- **AI 数据中心建设 + 电力**：美国/中国数据中心扩张；**Amazon-leased DC 融资（Blackstone $720M CMBS）**；**NVIDIA 1-GW ~$50B 叙事**（既往报告）；**Bloom Energy-SpaceX 数据中心**（既往）；**Microsoft/OpenAI** 数据中心合作。 
- **虚拟电厂**（中国）：**国家发改委 + 国家能源局《虚拟电厂参与电力市场交易工作指引》**——**常态化规模化入市**，鼓励**日前/实时现货报量报价**；**利好新能源 + 储能 + 数字能源**（Dec 1 披露）。 
- **中国 AI 基础设施政策**：**人工智能核心产业规模超 ¥1.2 万亿，企业数量超 6,600 家**；**国家人工智能大基金**参与；**长鑫科技（CXMT，DRAM）科创板 IPO 纪录**；**工信部：1—10月互联网企业互联网业务收入 +8.8%**。

### 算力租赁
- **英伟达高端芯片租赁价暴跌 40%**（东财快讯标题级；"大空头"警告或仅开始）。**算力租赁定价下行** vs **国产算力替代**。**Cerebras + NVIDIA agentic inference**。**AWS "can't keep chips on shelf"**。**OpenAI 现金消耗上行** → **租赁/采购模式博弈**。**行云科技或与迈信林解除算力服务器销售协议**（标题级）。 

### 自动驾驶
- **Tesla FSD V15 "25 Times"** + **Robotaxi**；**FSD 成为商品化**争议；**XPeng Turing AI + 2027 Robotaxi**；**NIO Q3 承压**；**Li Auto 交付**；**极氪智能化**。**NIO 自动驾驶交付**既往口径。**AI 软件 + 传感器 + 数据**。 

### 机器人
- **XPeng IRON 人形机器人**；**Tesla Optimus**；**智元机器人（AgiBot）新一轮数十亿元融资、估值 >¥600 亿**，**国家人工智能大基金 + 国泰海通 + 黄浦江资本 + 天壹 + 比亚迪 + 腾讯 + 复星 + 弘信电子 + 正大集团等**（Dec 1）；**Robosense（速腾聚创）LiDAR 机器人段 +1458.8% YoY / 510.4%（既往）**；**具身智能**产业资本加码。**非上市公司不给价格**。

### AI 应用
- **Meta Muse Charm**、**Agentforce**、**Salesforce AI**、**Palantir AIP + 大单**、**C3.ai**、**AI 搜索**、**AI 营销**、**AI 客服**、**AI 编程**、**AI 视频（Kling/Muse）**、**3D 资产（Hy3D）**、**大模型应用**。**JPMorgan：favor companies making money from AI over pure infrastructure**。 

### 监管 / 出口管制（背景，非价格数据）
- **NVIDIA 黄仁勋国会证词 + 众议院闭门质询**；**NVIDIA 监管风险**。**US Commerce 对华 AI 芯片 license 规则**（口径见既往报告）；**NVIDIA 对华 879k 放行 / China chip halt**；**SemiAnalysis 警告 US 规则后对华设计者订单取消**；**US 商务部反对/中方反对**。**NVIDIA 与华盛顿缓和 vs Microsoft 风险**。**荷兰/ASML** 主题见既往。**不构成法律判断**。

---

## 7. 今日热点速览表（按市场）

| 市场 | 代表热点（今日） | 代表标的（代码） | 当日/盘中方向 |
|------|------|------|------|
| 美股 Dec1 close + Dec2 隔夜 | AI 半导体+存储+光通信复苏；**NVIDIA 国会听证 + 监管风险**；**DeepSeek+昇腾**（A股）；**SNOW/CRM 财报**；**NVIDIA 芯片租赁价 −40%**；**Micron >$250B 美国内存投资**；**Cerebras+NVIDIA**；**Buffett 96** | NVDA/AMD/AVGO/TSM/MU/MRVL/SMCI/PLTR/SNOW/CRM/MSFT/AAPL | 纳指 +1.31%（Dec1）→ 隔夜科技期货 −0.7%；分化 |
| 港股 Dec2 上午 | 港股科技普跌；**腾讯 Hy3D 3.6**；**阿里+NVIDIA $13B**；**小米汽车交付**；**Kling 8K**；**中芯国产替代**；**NIO 港股走弱** | 0700/9988/3690/1810/9888/9999/1024/0981/0992/0020 | HSI −1.34% |
| A 股 Dec2 上午 | 大盘平；**DeepSeek 开源昇腾推理**催化国产算力；**寒武纪回吐 vs 海光/中科曙光**；**光模块/设备小调**；**新能源承压**；**CXMT IPO**；**AI 产业 >¥1.2万亿**；**虚拟电厂** | 688256/688041/603019/002230/601360/300308/300502/002371/688012/688981/002594/300750 | 上证 +0.01% / 创业板 −0.22% / 科创50 +0.15% |
| 中概 ADR Dec1 | 分化；**PDD/BEKE/BILI/BABA** vs **NIO/LI/JD**；**Michael Burry +JD**；**PDD defensive growth**；**NIO Q3** | BABA/PDD/JD/BIDU/NTES/BEKE/TCOM/YMM/VIPS/BZ/RLX/TME/BILI/LI/XPEV/NIO | 金龙 −0.03%（源口径）；个股分化 |
| 中概新能源/EV | **Tesla SpaceX 传闻 +FSD**；**小鹏交付 record**；**理想交付 +36%**；**NIO 承压**；**极氪 +14%（数据未取得）**；**宁德/阳光/隆基**承压 | TSLA/BYD/LI/XPEV/NIO/ZK/01810/300750/300274/601012 | 多数走弱；TSLA +2.59% |

---

## 8. 数据缺失与不确定性（诚实清单）

- **C3.ai**：本数据源代码 **AI**（非 C3AI/C3.C3AI，404）。 
- **Cerebras CBRS**、**Anthropic**、**宁德时代 HK 03750**、**SMIC-US**、**极氪 ZK/2498.HK**：价格**未取得**或不可验证。**2498.HK=Robosense 非极氪**。 
- **OTC 极薄**：BYDDF/BYDDY、CATL(NASDAQ) 流动性极低，**不作为主信号**。 
- **美股 = Dec 1 收盘，非 Dec 2**；港股/A 股 = **上午盘中，非收盘**；期货/新闻 = 隔夜快照。 
- **财报事件（SNOW/CRM/ORCL 等）当日/临近，财报后数字本快照未核验**。 
- **事件部分为标题级**，未读全文；**未做官方披露逐条核验**；涨幅/事件交叉多源但**不保证完整**。 
- **HTTP 429 限流 + websearch 不可用**：已用多源 + 退避重试；**不臆造**。

---

## 9. 数据来源

- **Yahoo Finance v8 chart API**（`query1.finance.yahoo.com/v8/finance/chart`，interval=1d&range=10d/5d，含 `regularMarketPrice/ChangePercent/Volume/Time`，US/HK/OTC/Nasdaq/CATL 等）。 
- **Yahoo Finance RSS**（`feeds.finance.yahoo.com/rss/2.0/headline?s=...`，标题+摘要+时间，多 symbol）。 
- **东方财富 push2 批量行情**（`push2.eastmoney.com/api/qt/ulist.np/get`，f2/f3/f4/f12/f13/f14 + OHLC，A 股/港股/指数）。 
- **东方财富中文快讯**（`np-listapi.eastmoney.com/comm/web/getNewsByColumns`，column=350，标题+摘要+来源+时间；`req_trace`）。 
- **新浪直连**（`hq.sinajs.cn/list=...`，需 `Referer: https://finance.sina.com.cn`；GBK 中文；交叉核对）。 
- **Yahoo 期货**（NQ=F/ES=F/YM=F，隔夜）。 
- **原始披露**（DeepSeek 昇腾公告等，经东财/每经转载，标题级+部分全文）。 
- （`websearch` 不可用；**weather/其它无关**不引用；**不构成投资建议**。）

---

*本报告为科技/AI 主题投资热点研究，**不构成任何投资建议**。所有价格为快照，随市场变动；请以官方披露与实时行情为准。*
