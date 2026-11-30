---
title: "投资热点日报 — 美股 / 港股 / A 股 / 中概股 / 中概新能源 / AI（2026-11-30）"
type: synthesis
created: 2026-11-30
updated: 2026-11-30
sources: []
tags: [investment-daily, us-stocks, hk-stocks, a-shares, adr, china-concept, ev, new-energy, ai, semiconductor, nvidia, tsmc, palantir, amd, broadcom, salesforce, oracle, snowflake, coreweave, tencent, alibaba, meituan, xiaomi, baidu, netease, kuaishou, smic, lenovo, sensetime, ubtech, cambricon, hygon, dawning, innolight, eoptolink, naura, amec, iflytek, 360, byd, catl, sungrow, longi, nio, xpeng, li-auto, zeekr, daily-digest]
---

# 投资热点日报 — 美股 / 港股 / A 股 / 中概股 / 中概新能源 / AI（2026-11-30）

> ## ⚠️ 数据基准与诚实性说明（撰写时点 2026-11-30，本环境时钟 2026-11-30T02:53Z，约 Nov 29 21:53 ET / Nov 30 10:53 CST·HKT）
>
> - **今天是周一 2026-11-30（美股 Nov 30 盘前，本快照时点美东仍为周日夜）。** 三大市场口径**不一致**，请分清：
>   - **美股**：本环境在抓取时**尚无 2026-11-30 日线**；所有美股个股/ADR 涨跌 = **最近一个完整交易日 2026-11-27（周五）收盘**相对其前一交易日（多数为 2026-11-25；2026-11-26 Thanksgiving 休市，部分为 Black Friday 半日，口径以姐妹条目记录为准）。**今日盘前期货/开盘消息单列为"今日催化"，非今日收盘数据。** 盘后未单独抓取。本日美股看点为 **美国非农就业报告（NFP，Jobs Report，通常 8:30 ET 发布；多篇快讯称"今日 loom"）+ NVIDIA 黄仁勋 Congressional Hearing（国会听证，称"in the coming days"，确切时间未核实）**。
>   - **港股**：**盘中快照**，非收盘。bar 日期 2026-11-30，`regularMarketTime=2026-11-30T02:37:49Z`（约 HKT 10:37），即**上午盘交易中**；涨跌 = 现价 vs **2026-11-27（周五）收盘**。昨日收盘窗口（Nov 27）数字见本 wiki 既有条目 [[synthesis/2026-11-29/investment-daily]]。
>   - **A 股**：**盘中快照**，非收盘。bar 日期 2026-11-30，约 CST 10:37–10:53 上午盘交易中；涨跌 = 现价 vs **2026-11-27 收盘**。停牌/无数据项已标注。
> - **数据源**：本环境 **`websearch` 工具本次返回 cancelled/不可用**；改用直连抓取：Yahoo Finance chart API `https://query1.finance.yahoo.com/v8/finance/chart/{sym}?interval=1d&range=10d`（日线 OHLCV + meta），涨跌以**相邻日线收盘自算 `changePctCalc`**为主（与 meta `regularMarketChangePercent` 在本环境相互不一致处以自算为准并可互见原始 JSON）；**事件来源 = Yahoo Finance RSS `https://feeds.finance.yahoo.com/rss/2.0/headline?s={sym}` 标题 + 描述原文引用**（逐字引用，未做二次核实）；**无盘口、无分钟级、无独立交叉核验、无公告/财报全文核实**。中文个股新闻源（新浪等）本环境编码/可用性受限，**A 股/港股公司层面事件多为"价量事实 + 基于价量的推断"**，已显式标注 **（推断）**，**不杜撰公告**。同一秒内多次抓取同一 symbol，Yahoo 实时价与日线收盘可差 ±0.1 点（如 9988.HK 86.00 vs 86.05），本文取日线 bar 收盘。
> - **口径矛盾提示（继承 [[synthesis/2026-11-29/investment-daily]]）**：Yahoo meta 中 `regularMarketChangePercent`、`fulldayChangePercent`、`chartPreviousClose` 与日线收盘自算**相互不一致**；**盘中 bar 的 `close`=当前价，不是收盘价**；指数 `regularMarketChangePercent` 与自算有时不同（如创业板指/科创50 本环境只返回 meta 口径）；此外本 wiki 既有条目与本次抓取对个别历史价存在差异，已按本次抓取如实记录。
> - **未获取/未核实（不杜撰）**：
>   - **C3.ai（C3AI）**：Yahoo 404，**无数据**（C3.ai 投资逻辑仅作定性讨论，标"未获取"）；
>   - **极氪 Zeekr（NASDAQ `ZK`）**：返回空数据；**HKEX `02498.HK` 404**；已核实 **`2498.HK` = 速腾聚创 Robosense**（不是极氪，继承昨日澄清）；**极氪 HK 行情未获取**；
>   - **比亚迪美国 OTC `BYDDF`**：极薄、陈旧，仅作参考；比亚迪 A `002594.SZ` + HK `1211.HK` 为主口径；
>   - **SMIC 美股 ADR `SMIC`**：404；中芯国际以 **0981.HK + A 股 688981.SS** 为口径；
>   - **三六零 HK `01336.HK`**：404；三六零以 **A 股 601360.SS** 为口径；
>   - **GDS/万国数据 `9698.HK`**：抓取为 GDS Holdings，**不在本次范围**；
>   - **今日盘前期货、涨跌停、成交额、南向/北向资金、两融、ETF 流量**：本环境未抓取，**不杜撰**；A 股涨跌停家数今日**未核实**（昨日报告的"集体涨停"为 **2026-11-27** 口径，不代表今日）。
> - **投资逻辑分析均为基于已抓取价量 + 已引用新闻标题的归纳，标注（推断），非投资建议。** 本报告**不构成任何投资建议**。

---

## 0. 一页速览：今日核心主线（Nov 30 上午盘快照 + Nov 27 收盘）

| # | 主线 | 核心股票（代码） | 今日反应 |
|---|------|------------------|----------|
| ① | **美股盘前"另一个时刻"：大涨后的 NVIDIA 国会听证 + 今日非农就业报告（NFP）+ SpaceX-Tesla 合并传闻** | NVDA、TSLA、SPCX、SPX/IXIC 期货 | 美股期货盘前上涨（RSS 标题口径）；NVDA Nov 27 +0.80% 后盘前观察；NFP 今日发布；"SpaceX-Tesla Merger Seen Close"；黄仁勋赴国会作证 |
| ② | **AI 板块"profitability 关"再现：盈利能力担忧压制估值，但 AI 回归** | NVDA、AMD、AVGO、CRWV、ORCL | "profitability following an investment drive that pumped eye-watering amounts of cash into the AI buildout"；CRWV Nasdaq-100 淘汰风险 + 更严 AI 芯片准入；ORCL 违约保险费创高/债务定价 junk |
| ③ | **美股 AI 半导体/算力链反弹（接 Nov 27 涨停后回吐分化）** | NVDA +0.80%（Nov 27）、AMD +4.56%、AVGO +3.82%、TSM +3.21%、PLTR +5.24%、MRVL +7.34% | Nov 27 AI 链普涨后，今日 A 股/港股 AI 链出现**回吐分化**；美股今日盘前无数据 |
| ④ | **港股上午盘：恒生微涨 + 科技分化 + 优必选机器人领涨** | HSI +0.06%、0981 +1.03%、9880 +7.08%、1810 −6.26%、9988 −2.55%、1024 −3.15% | HK 上午盘；SMIC +1.03%；优必选 +7.08%；小米/阿里/快手/百度回吐；腾讯 +0.40%；美团 +0.37% |
| ⑤ | **A 股上午盘：创业板回吐 + 半导体设备领涨 + 光模块/存储回调** | 创业板 −0.92%、科创50 +0.41%、北方华创 +5.89%、中微 +0.33%、寒武纪 −3.03%、中际旭创 −3.42% | 上证 +0.17% / 深成 −0.10%；国产算力昨日涨停后今日分化；北方华创 +5.89%；中际旭创/新易盛回调 |
| ⑥ | **中概股 ADR（Nov 27 收盘）+ 今日 HK 双重上市分化** | BILI +6.74%、BZ +6.28%、TME +5.87%、NIO +5.95%、LI +4.55%、BABA +3.97%；今日 9988 −2.55% vs BABA 昨日 +3.97% | 双重上市阿里：BABA(ADR, Nov 27) +3.97% vs 9988.HK(Nov 30 上午) −2.55%；百度 BIDU(Nov27) ~flat vs 9888 −0.80%；BILI ADR +6.74% vs 9626 −2.41% |
| ⑦ | **机器人 / 自动驾驶** | 优必选 9880 +7.08%、速腾聚创 2498 +1.89%~+2.40%、TSLA +5.22%(Nov27)、WRD +7.30%、XPEV、NIO | UBTECH +7.08%（机器人销量 +50% 标题）；XPeng 2027 Robotaxi + IRON 人形机器人量产；NIO Q3 明日（Dec 1）报告窗口；SpaceX-Tesla 合并传闻 |
| ⑧ | **AI 应用 / 防务 / 云** | PLTR +5.24%、CRM +0.51%、SNOW +3.20%、腾讯云、美团 AI、Alibaba AI Cloud +53% | PLTR 波兰防务软件协议；Salesforce/Snowflake 财报窗口 + Snowflake 上调全年指引；Snowflake 连续三季增长加速；Tencent Cloud 生态合作；Alibaba AI Cloud +53% |
| ⑨ | **算力租赁 / 数据中心 / 芯片准入** | CRWV +3.71%、NBIS +5.26%（Nov27）；9988 AI Cloud +53% | CoreWeave Nasdaq-100 淘汰风险 + 更严美国 AI 芯片准入；Nebius；"Nvidia freezing chip orders to four Southeast Asian countries"；"U.S. approved 879,000 Nvidia and AMD chips for China in 6 months"；"U.S. AI chip curbs stall billions in Asia data center deals" |

---

## 1. 市场概览（指数）

> **口径**：美股=Nov 27 收盘；港股/A 股=Nov 30 上午盘快照 vs Nov 27 收盘。涨跌=自算 `changePctCalc`；创业板指/科创50 本环境仅有 meta 口径（`regularMarketChangePercent`），无自算 prevClose。**盘中非终值。**

| 指数 / 数据 | 最新 | 涨跌幅 | 备注 |
|---|---|---|---|
| **S&P 500（^GSPC）** | 7,297.49（Nov 27 收） | **+1.60%**（+1.597%） | 昨日 Nov 25 → Nov 27；Nov 26 休市；本日 US 盘前无新 bar |
| **NASDAQ Composite（^IXIC）** | 24,129.50（Nov 27 收） | **+2.31%**（+2.305%） | 科技领涨；本日 NFP + NVIDIA 听证为看点 |
| **Dow Jones（^DJI）** | 50,774.94（Nov 27 收） | **+1.18%**（+1.180%） | "Dow + S&P 500 posted best gains last week in whole of 2026"（RSS 标题） |
| **Russell 2000（^RUT）** | 2,750.30（Nov 27 收） | **+1.71%** | 小盘同步修复 |
| **VIX** | 23.81（Nov 27 收） | **−11.16%**（−11.157%） | 波动率显著回落；今日 NFP/听证可能再扰动（未核实） |
| **恒生指数（^HSI）** | 22,708.77（Nov 30 上午） | **+0.06%**（+0.062%）vs Nov 27 22,694.77 | **盘中**；昨日 Nov 27 +2.11%；"Asian markets extend gains as tech firms build on recovery" |
| **上证综指（000001.SS）** | 3,612.64（Nov 30 上午） | **+0.17%**（+0.171%）vs 3,606.49 | **盘中**；昨日 Nov 27 +3.73%；`^SSEC` 不可用，用 `000001.SS` |
| **深证成指（399001.SZ）** | 10,803.38（Nov 30 上午） | **−0.10%**（−0.098%）vs 10,814.02 | **盘中** |
| **创业板指（399006.SZ）** | 2,421.54（Nov 30 上午） | **−0.92%**（meta `regularMarketChangePercent`；本环境未返回前收自算） | **盘中**；今日回吐昨日半导体/光模块涨幅 |
| **科创50（000688.SS）** | 1,351.78（Nov 30 上午） | **+0.41%**（meta；无自算 prevClose） | **盘中**；半导体设备/芯片相对抗跌 |

> **今日头条催化（已引用来源，逐字标题；未二次核实）**：
> - **美国非农就业报告（Jobs Report / NFP）今日** + **NVIDIA 黄仁勋 Congressional Hearing**："Dow, S&P 500, Nasdaq Futures Build On Thanksgiving Rally As Nvidia Hearing, Jobs Report Loom…"；"Dow Jones Futures Rise After Big Market Rally. SpaceX-Tesla Merger Seen Close."；"After a big rebound, tech stocks face 'another moment of truth' as Jensen Huang heads to Capitol Hill while SpaceX and Tesla reportedly near merger"；"Asian markets extend gains as tech firms build on recovery, with eyes on Jensen Huang's testimony…"；大涨后"profitability"担忧。
> - **SpaceX-Tesla 合并**："SpaceX-Tesla Merger Seen Close."；"Tesla-SpaceX Merger Could Reportedly Cost $320B More…"；"SpaceX and Tesla reportedly near merger"。
> - **NVIDIA 监管**："Nvidia freezing chip orders to four Southeast Asian countries"；昨日记录（[[synthesis/2026-11-29/investment-daily]]，未本日重核）：**黄仁勋重返 CEO + $500B AI 融资计划"尚未动用一分钱" + 现金股息 $0.25 除息 Dec 2**。
> - **芯片准入**："The U.S. Approved 879,000 Nvidia and AMD Chips for China in 6 Months"；"ETFs to Benefit as U.S. Approves AI Chip Exports to China"；"U.S. AI chip curbs stall billions in Asia data center deals, Bloomberg reports"；"CoreWeave (CRWV) Now Faces Tighter US Rules On AI Chip Access"；"Nvidia-Backed Neoclouds CoreWeave, Nebius Face Nasdaq 100 Axe"。
> - **TSMC**："Taiwan Semiconductor Manufacturing (TSM) Reached Version 0.9 Of Its A14 Process Kit"（A14 1.4nm-class PDK v0.9，可开始 risk production 前新项目，pubDate Nov 29）；"Taiwan's October industrial output rose 29.8% y/y to a record… computers, electronic and optical products up 130"；"Stanley Druckenmiller cut his stake 94% in the third quarter"（13F 标题口径）。
> - **Marvell**：MRVL Nov 27 +7.34%，"Marvell Stock Heads Into Tuesday's Earnings…"（明日 Dec 1 财报窗口）。

---

## 2. 美股 — Mag 7（七巨头）

> 数据：**Nov 27 收盘**；本日无 Nov 30 US bar；涨跌=自算。**今日催化**=RSS 标题原文。投资逻辑为推断。美元计价。

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov 27 收 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Apple 苹果** | AAPL | 消费电子 / AI / NASDAQ | 358.54 | **+0.83%** | 本日无公司层面已核实新事件；随大盘反弹；盘前见"SPCX, AAPL, NVDA… retail traders" | 成长中相对防御；AI/设备长期逻辑（**推断**） |
| **Microsoft 微软** | MSFT | 云 / AI / NASDAQ | 492.85 | **+0.60%** | 本日无公司层面已核实新事件；Azure+Copilot 主线 | 云 + AI Capex；本日涨幅温和（**推断**） |
| **NVIDIA 英伟达** | NVDA | AI 芯片 / 加速计算 / NASDAQ | 150.49 | **+0.80%** | **今日黄仁勋 Congressional Hearing + NFP**；盘前"another moment of truth"；**Nvidia freezing chip orders to four Southeast Asian countries**；昨日 $500B 融资叙事 + 股息 $0.25 除息 Dec 2（继承，未重核）；SpaceX-Tesla 合并传闻间接 | AI 算力核心；催化密集但监管/盈利担忧并存；**NFP/听证结果未获取**（**推断**） |
| **Alphabet 谷歌** | GOOGL | 搜索 / 云 / AI / NASDAQ | 274.96 | **+0.68%** | 本日无已核实新事件；"Broadcom is the real winner as TPUs beat Nvidia on performance per dollar"（Google TPU 链条语境） | 云 + Gemini；**新模型发布另见 §8 + [[synthesis/2026-11-30/tech-report-digest]]**（**推断**） |
| **Amazon 亚马逊** | AMZN | 电商 / 云（AWS）/ AI / NASDAQ | 254.12 | **+3.96%** | 本日无已核实新事件；昨日领涨 Mag 7 | AWS + AI + 消费；本日强于大盘（**推断**） |
| **Meta Platforms Meta** | META | 社交 / 广告 / AI / NASDAQ | 628.96 | **+3.13%** | 本日无已核实新事件；昨日领涨 | 广告 + AI 变现 + 开源模型（**推断**） |
| **Tesla 特斯拉** | TSLA | EV / AI / 机器人 / NASDAQ | 400.00 | **+5.22%** | **"SpaceX-Tesla Merger Seen Close."**；"Tesla-SpaceX Merger Could Reportedly Cost $320B More…"；"Tesla makes surprising move beyond electric cars"；"Starcloud CEO… Elon Musk Should Wait Before Agreeing On Terms"；昨日记录 Robotaxi/Optimus（继承，未重核） | EV + FSD/Robotaxi + 机器人 + 合并传闻；波动大（**推断**） |

---

## 3. 美股 — AI / 半导体 / 算力链

> 数据：Nov 27 收盘；Nov 26 休市。**事件=RSS 逐字标题**；未获取项标注。**C3.ai 无数据。**

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov 27 收 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **NVIDIA 英伟达** | NVDA | AI 芯片 / NASDAQ | 150.49 | +0.80% | 见 §2 | AI 算力核心 |
| **Palantir Technologies Palantir** | PLTR | AI 软件 / 数据分析 / 防务 / NASDAQ | 172.17 | **+5.24%** | **"Palantir Technologies (PLTR) Signed A Poland Defense Software Agreement"**；"Palantir's new military AI deal has a surprising catch"；"Palantir Went From Defense Contractor to AI Powerhouse…"；"Prediction: Palantir and Nvidia Will Be Worth This Much by Year-end 2027…" | 防务 + 企业 AI + 政府；防务订单催化（**推断**） |
| **Advanced Micro Devices AMD** | AMD | GPU / AI 芯片 / NASDAQ | 424.54 | **+4.56%** | **"AMD Versus NVDA Stock: AMD Is Coming For Nvidia's AI Crown In 2027, Says Beth Kindig…"**；"Why Is Advanced Micro Devices (AMD) Powering A New U.S. AI Factory?"；"Cathie Wood, George Soros and Another Famous Investor Own Advanced Micro Devices…"；**芯片对华核准**："The U.S. Approved 879,000 Nvidia and AMD Chips for China in 6 Months"；"Marvell… Tuesday's earnings" | NVIDIA 之外 AI GPU 第二梯队；估值敏感；出口政策双刃（**推断**） |
| **Broadcom 博通** | AVGO | 半导体 / 网络 / AI ASIC / NASDAQ | 312.34 | **+3.82%**（+3.816%） | **"Broadcom Is the Real Winner as TPUs Beat Nvidia on Performance per Dollar"**；"Broadcom vs. Intel: Which Technology Stock Is a Better Buy for 2027?"；"The Best 3 Dividend-Raising Stocks…" | AI 网络 + 自研 ASIC/TPU + 多元业务；**推断：对"TPU vs NVIDIA 性价比"叙事敏感** |
| **TSMC 台积电** | TSM | 晶圆代工 / NYSE | 353.34 | **+3.21%** | **A14 1.4nm-class PDK v0.9**；Taiwan Oct 工业产出 +29.8% y/y record；电子/光学 +130%（标题截断口径）；Druckenmiller 减持 94%（Q3 13F 标题）；台湾芯片震荡 vs 工厂扩产 | 先进制程龙头；资本开支 + 地缘政治；**推断：A14 进度利好长期、但不代表本日价因** |
| **Salesforce 赛富时** | CRM | CRM / 企业软件 / AI / NYSE | 198.21 | **+0.51%** | **"Salesforce, Snowflake, Four Security Software Leaders Headline Barrage Of Tech Earnings"**；"Salesforce Before Q3 Earnings Release…"；"Down 26% This Year, Is It Time to Buy Salesforce Stock Before Earnings?"；"Why Is Salesforce Stock Rising Today?" | 财报窗口；AI Agent 叙事 vs 估值；**财报结果未获取**（**推断**） |
| **Oracle 甲骨文** | ORCL | 企业软件 / 云 / AI / NYSE | 107.13 | **+3.13%**（+3.129%） | **"The Cost of Insuring SpaceX and Oracle Against Default Just Hit Record Highs… Wall Street Is Pricing Their Debt Like Junk."**；"Bloom Energy Rose Nearly 7% as AI Stocks Rebounded. Here's the Oracle Number That Matters"；"SpaceX Is 'a CoreWeave With Some Rockets'… Its AI Unit Is Now Over Half of Sales"（SpaceX 语境）；"Privacy-Enhancing Computation… Oracle Accelerate AI, FHE, Cloud Security" | AI 云 Capex + 融资/信用风险；本日反弹 vs 债务定价担忧并存（**推断**） |
| **Snowflake 雪花** | SNOW | 云数据仓库 / AI / NYSE | 276.29 | **+3.20%**（+3.201%） | **"Snowflake (SNOW) Raises Full-Year Outlook Following Third Consecutive Quarter of Growth Acceleration"**；财报窗口（"barrage of tech earnings"） | 数据 + AI 平台；增长加速 + 上调指引（**推断**） |
| **C3.ai** | C3AI | 企业 AI / NYSE | **未获取** | **未获取** | **Yahoo 404，无数据**；无事件核实 | 企业 AI 应用 + 大模型落地；**不杜撰**（**推断**不适用） |
| **CoreWeave** | CRWV | AI 算力租赁 / GPU Cloud / NASDAQ | 44.15 | **+3.71%**（+3.712%） | **"Nvidia-Backed Neoclouds CoreWeave, Nebius Face Nasdaq 100 Axe"**；"CoreWeave (CRWV) Now Faces Tighter US Rules On AI Chip Access"；"Nebius Is Growing on 'Zero Cost Customer Cash.' CoreWeave's Bonds Yield Nearly 18%"；"Big Short's Steve Eisman Slams CoreWeave…" | 算力租赁纯暴露；**Nasdaq-100 淘汰风险 + 更严芯片准入 + 信用/Eisman 质疑**；本日反弹 vs 风险（**推断**） |
| **Nebius Group** | NBIS | AI 云 / GPU Cloud / NASDAQ | 89.46 | **+5.26%**（+5.259%） | **"Nvidia-Backed Neoclouds CoreWeave, Nebius Face Nasdaq 100 Axe"**；"Nebius Is Growing on 'Zero Cost Customer Cash…'"；NVIDIA 背书链条 | AI 云新基建；**Nasdaq-100 淘汰风险**；本日反弹（**推断**） |
| **Marvell Technology** *（超出原范围，补充）* | MRVL | 半导体 / AI 连接 / NASDAQ | 140.54 | **+7.34%**（+7.340%） | "Marvell Stock Heads Into Tuesday's Earnings on Pace for Its Worst November Since 2000"；**明日（Dec 1）财报窗口** | AI 网络/连接 + custom silicon；财报催化（**推断**） |

---

## 4. 港股 — 科技 / AI 股

> 数据：**Nov 30 上午盘快照**（约 HKT 10:37，**非收盘**）vs **Nov 27 收盘**；涨跌=自算。HKD。**事件**=RSS 逐字标题（未二次核实）或"未获取"。**昨日 Nov 27 收盘数字见 [[synthesis/2026-11-29/investment-daily]]。**

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 现价(Nov30 上午) | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Tencent Holdings 腾讯控股** | 0700.HK | 互联网 / 游戏 / 云 / AI / HKEX | 353.40 | **+0.40%**（+0.398%）vs Nov27 352.00 | **"Tec-Do and Tencent Cloud Form Strategic Partnership to Help Businesses Unlock Global Growth with AI"**；"Tencent Cloud and WeesWares Enhance Senior Care Services in Singapore through Palm Recognition Technology"；"Tencent Spotlights How AI and Connected Payments Simplify Everyday Services at SFF 2026"；"Tencent (SEHK:700) Stock May Be Reasonable As AI Costs Rise" | 微信生态 + 游戏 + 广告 + **Tencent Cloud AI**；本日小涨（**推断**）；另 Michael Burry"loads up on JD, Tencent, BYD"（**JD RSS 标题**，未核实持仓） |
| **Alibaba Group 阿里巴巴** | 9988.HK | 电商 / 云 / AI / HKEX | 86.05（bar 收 86.05 / 实时 86.00） | **−2.55%**（−2.548%）vs Nov27 88.30 | **"Alibaba Soars 11% in a Week Even as the U.S. Blacklists Its Singapore Unit"**；"Alibaba Stocks Climb 4.38% as Beijing Calls on State Funds to Steady Markets"；**"China Stocks Jump After Beijing Soothes the Market"**；"Alibaba Stocks Rise 1.65% as AI Cloud Growth of 53% Outweighs Tech Rout"（AI Cloud +53%）；**"U.S. Blacklists Its Singapore Unit"**；"Capex-Led Margin Pressure"；"U.S. AI chip curbs stall billions in Asia data center deals"；**今日上午回吐 vs 昨日 Nov27 +7.03% + ADR BABA +3.97%** | **电商 + AI Cloud + 国家支持 vs 美国黑名单/出口管制 + Capex 压制 margin**；双重上市与 ADR 今日分化（**推断**） |
| **Meituan 美团** | 3690.HK | 本地生活 / 即时零售 / AI / HKEX | 68.10 | **+0.37%**（+0.368%）vs 67.85 | **"Meituan swings to Q3 profit as revenue beats, adjusted profit misses"**；"Q3 2026… Revenue Jumps 21%"；"Strategic AI Pivot"（Q2 高亮标题）；"Meituan (SEHK:3690) Stock Looks Cheap Relative To Its Sales Base" | 即时零售 + AI；Q3 扭亏 + 营收 +21% vs adjusted profit miss；本日微涨（**推断**） |
| **Xiaomi 小米** | 1810.HK | 消费电子 / 智能汽车（小米 SU7 等）/ AI / HKEX | 26.06 | **−6.26%**（−6.259%）vs 27.80 | **"Why Is Xiaomi (SEHK:1810) Cutting Budget Phones As Revenue Contracts Again?"**；"Xiaomi and Singtel Singapore Partner to Advance AI-powered Smart Living"；"Xiaomi Internet Launches Global Commercial Brand UMIADS…"；"Can Xiaomi… Support A Premium Through Future Cash Flow?"；**本日下跌原因未核实** | 硬件 + IoT + EV + AI；**本日显著回吐，无已核实个股公告**（**推断**不适用）；小米 SU7 归属 1810.HK，**无独立 ticker** |
| **Baidu 百度** | 9888.HK | 搜索 / AI / 智能云 / HKEX | 62.15 | **−0.80%**（−0.798%）vs 62.65 | **"U.S. Approved 879,000 Nvidia and AMD Chips for China in 6 Months"**；"ETFs to Benefit as U.S. Approves AI Chip Exports to China"；"Which Baidu ETFs Change What Chip News Means For You?"；"Alibaba vs. Baidu: which China AI stock offers better risk-adjusted returns"；"Is It Worth Investing in Baidu Inc. (BIDU)..."；**双重上市分化**（昨日 BIDU ADR ~flat vs 9888 +4.77%，继承） | AI 搜索 + 智能云；**芯片对华核准利好 vs 无已核实公司事件**；与 ADR BIDU 今日分化（**推断**） |
| **NetEase 网易** | 9999.HK | 游戏 / 互联网 / HKEX | 166.40 | **−0.72%**（−0.716%）vs 167.60 | 本日无已核实公司层面新事件；**双重上市**：昨日 NTES ADR +2.48% vs 9999 +?（Nov27 收 167.60），今日 9999 −0.72% | 游戏出海 + 运营；本日小幅回吐（**推断**） |
| **Kuaishou 快手** | 1024.HK | 短视频 / 直播 / AI / HKEX | 20.30 | **−3.15%**（−3.149%）vs 20.96 | **"China's Kuaishou slumps to record low after weak Q3 results"**；"Kuaishou Technology Announces Third Quarter 2026 Unaudited Financial Results"（Nov 19 发布）；"Kuaishou (SEHK:1024) Stock Looks Stretched After Its 74% Five Year Slide"；**"China's ZAI, Minimax tumble as Nvidia row drives fears of more chip restrictions"**（行业语境） | 短视频 + 电商 + AI；**Q3 偏弱 + 记录低 + 芯片限制担忧**；本日回吐（**推断**） |
| **SMIC 中芯国际** | 0981.HK（A 股 688981.SS） | 晶圆代工 / 半导体 / HKEX | 53.95 | **+1.03%** vs 53.40 | 本日无 SMIC 特定已核实事件；**芯片对华核准**："U.S. Approves AI Chip Exports to China"；"Nvidia freezing chip orders to four Southeast Asian countries"（行业语境）；**SMIC US ADR `SMIC` 404**；A 股 688981 今日 −0.99% | 国产晶圆龙头；**美国出口管制双刃 + 对华核准**；HK 与 A 股今日分化（**推断**） |
| **Lenovo 联想** | 0992.HK | PC / 服务器 / AI 基础设施 / HKEX | 18.18 | **−0.66%**（−0.656%）vs 18.30 | 本日无已核实公司层面新事件；昨日 +8.99%（Nov 27，继承） | AI 服务器 + PC；本日回吐（**推断**） |
| **SenseTime 商汤** | 0020.HK | AI 软件 / 大模型 / 计算机视觉 / HKEX | 1.080 | **−0.46%**（−0.461%）vs 1.085 | 本日无已核实公司层面新事件；昨日 +9.05%（Nov 27，继承）；**SenseTime 大模型**见 §8/姐妹条目（未本日重核） | 国产大模型 + CV；本日回吐（**推断**） |
| **UBTECH Robotics 优必选** | 9880.HK | 人形机器人 / AI / HKEX | 63.55 | **+7.08%**（+7.077%）vs 59.35 | **"Government of Ras Al Khaimah and UBTECH Robotics Sign Strategic MoU to Advance Humanoid Robotics Research and Climate Testing"**；**"UBTech Offers $18 Million Pay as Humanoid Robot Sales Jump Over 50%"**（逐字标题，口径未核实）；**"Chinese robotics stock surge on Apple robotics research"**；"2026 Embodied AI Robot Large Models and Vision-Language-Action (VLA)…"；"Ubtech… Stock Looks Stretched On A 46% One Year Slide" | **机器人 + VLA 具身大模型 + 商业化销售 + 国际 MoU**；本日领涨；估值已高（**推断**） |
| **BYD 比亚迪** | 1211.HK | EV / 电池 / AI / HKEX | 57.80 | **−2.03%**（−2.034%）vs 59.00 | 本日无已核实公司层面新事件；**Michael Burry… loads up on JD, Tencent, BYD**（RSS 标题，未核实）；A 股今日 −1.996% | EV + 垂直整合；今日回吐；与 A 股同步（**推断**） |
| **JD.com 京东** | 9618.HK | 电商 / 云 / 物流 / HKEX | 106.20 | **0.00%** vs 106.20 | "Michael Burry Just Flipped Bullish and Went on a Shopping Spree for Stocks"；**"Michael Burry Says Nvidia's 'Precarious Normal' Returns With Jensen Huang Back At The Helm: Loads Up On JD, Tencent, BYD Stocks"**；"Brokers Suggest Investing in JD.com (JD)…" | 自营电商 + 云 + 物流；**双重上市：ADR JD Nov27 +3.68% vs 9618 今日 flat**（**推断**） |
| **Bilibili 哔哩哔哩** | 9626.HK | 视频 / 社区 / 广告 / HKEX | 93.30 | **−2.41%**（−2.406%）vs 95.60 | **Q3 2026 财报**："Bilibili HK shares jump over 7% as Q3 beat snap 10-session losing streak"；"Record User Engagement and 20% Ad…"；"Q3 Earnings Call Transcript/Highlights"；**ADR BILI Nov27 +6.74% vs 9626 今日 −2.41% 分化** | 社区 + 广告 + 内容；Q3 beat + 广告 +20%；**双重上市今日分化**（**推断**） |
| **Robosense 速腾聚创** *（补充，易混淆）* | 2498.HK | 自动驾驶 / LiDAR / 机器人 / HKEX | 14.01（bar）/14.08（实时） | **+1.89%**（bar）~+2.40%（实时）vs 13.75 | 本日无已核实公司层面新事件；**已核实 `2498.HK`=Robosense 非极氪**；昨日 +5.61%（继承） | LiDAR + 智驾；**不可与极氪 Zeekr 混淆**；**极氪行情未获取**（**推断**） |

---

## 5. A 股 — AI 概念 / 算力芯片 / 大模型 / 光模块 / 半导体设备

> 数据：**Nov 30 上午盘快照**（约 CST 10:37–10:53，**非收盘**）vs **Nov 27 收盘**；涨跌=自算；CNY。**中文公司层面事件源受限，多为价量 + 推断。** 注：昨日 Nov 27"AI 国产算力集体涨停"为 **Nov 27** 口径，**不代表今日涨停**；今日涨跌停家数**未核实**。**C3.ai 等无对应 A 股；中微公司/北方华创代码已核实。**

### 5.1 AI 概念 / 算力 / 芯片 / 大模型

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov30 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Cambricon 寒武纪** | 688256.SS | AI 芯片 / 国产算力 / 科创板(SSE) | 1,085.03 | **−3.03%**（−3.035%）vs Nov27 1,118.99 | 昨日 Nov 27 **+18.68%**（继承）；**今日回吐**；公司事件未单独核实 | 国产 AI 训练/推理芯片龙头；昨涨停后分化（**推断**） |
| **Hygon Information Technology 海光信息** | 688041.SS | CPU/DCU / 国产算力 / 科创板(SSE) | 190.08 | **+1.99%** vs 186.37 | 昨日 +18.05%（继承）；今日偏强；公司事件未单独核实 | x86 国产 + DCU；算力链核心；**推断：分化中相对强** |
| **Dawning Information 中科曙光** | 603019.SS | 服务器 / 算力基础设施 / SSE | 77.01 | **+1.26%** vs 76.05 | 昨日 +9.99%（继承）；公司事件未单独核实 | 国产服务器 + 存储 + 算力；本日微涨（**推断**） |
| **iFLYTEK 科大讯飞** | 002230.SZ | 大模型 / AI 应用 / 语音 / SZSE | 35.72 | **−0.64%** vs 35.95 | 昨日 +6.17%（继承）；**国产大模型**（科大讯飞星火等，未本日重核）；公司事件未单独核实 | 国产大模型 + 教育/办公/政企应用；本日回吐（**推断**） |
| **360 三六零** | 601360.SS | 大模型 / 网络安全 / AI / SSE | 7.56 | **0.00%** vs 7.56 | 昨日 +5.73%（继承）；**360 智脑**；公司事件未单独核实；**HK 01336 404** | 国产大模型 + 安全；本日持平（**推断**） |
| **Inspur Electronic 浪潮信息** *（补充）* | 000977.SZ | 服务器 / 算力 / AI / SZSE | 47.30 | **+1.05%** vs 46.81 | 公司事件未单独核实 | AI 服务器 + 国产算力；本日小涨（**推断**） |
| **Hikvision 海康威视** *（补充）* | 002415.SZ | CV / 安防 / 机器人 / SZSE | 33.69 | **−1.66%** vs 34.26 | 公司事件未单独核实 | CV + AIoT；本日回吐（**推断**） |
| **SMIC 中芯国际（A 股）** | 688981.SS | 晶圆代工 / 半导体 / 科创板(SSE) | 133.09 | **−0.99%** vs 134.42 | HK 0981 +1.03% 分化；**A 股口径见 HK 段** | 国产晶圆；与 HK 今日分化（**推断**） |
| **Montage Technology 智路芯片** *（补充）* | 688008.SS | 存储 / DRAM / 科创板(SSE) | 145.90 | **+0.97%** vs 144.50 | 公司事件未单独核实 | 国产存储；本日小涨（**推断**） |

### 5.2 光模块 / 通信

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov30 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Zhongji Innolight 中际旭创** | 300308.SZ | 光模块 / AI 数据中心 / SZSE(ChiNext) | 498.47 | **−3.42%**（−3.425%）vs Nov27 516.15 | 昨日 +19.99%（继承）；**今日回吐**；公司事件未单独核实 | 光模块龙头；AI 算力网络；昨涨停后分化（**推断**） |
| **Eoptolink 新易盛** | 300502.SZ | 光模块 / AI 数据中心 / SZSE(ChiNext) | 220.33 | **−2.87%**（−2.870%）vs Nov27 226.84 | 昨日 +20.00%（继承）；**今日回吐**；公司事件未单独核实 | 高速光模块；同链分化（**推断**） |

### 5.3 半导体设备 / 材料

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov30 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **NAURA Technology 北方华创** | 002371.SZ | 半导体设备 / SZSE(ChiNext) | 558.43 | **+5.89%**（+5.888%）vs Nov27 527.38 | 昨日 +10.00%（继承）；**今日再涨**；公司事件未单独核实 | 国产设备龙头；**本日相对最强**；国产替代（**推断**） |
| **Advanced Micro-Fabrication Equipment 中微公司** | 688012.SS | 半导体设备 / 科创板(SSE) | 270.00 | **+0.33%** vs 269.10 | 昨日 +20.00%（继承）；今日持稳；公司事件未单独核实 | 刻蚀/薄膜设备；国产替代；本日持稳（**推断**） |

---

## 6. 中概股（China ADRs / 中国概念股）

> **数据：美股 Nov 27 收盘（ADR）** + **今日 Nov 30 上午 HK 对应口径**（见 §4）。涨跌=自算。**ADR 与 H/A 今日常分化；不杜撰公司事件。** 美元 ADR。**（本节 ADR 均为 Nov 27 收盘，不是今日 Nov 30 收盘。）**

| 公司（中英文） | ADR 代码 / HK-A 对照 | 板块 / 交易所 | Nov27 收 | 涨跌幅(Nov27) | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Alibaba Group 阿里巴巴** | BABA / 9988.HK | 电商 / 云 / AI / NYSE·HKEX | 89.68 | **+3.96%**（+3.965%） | 见 §4：Singapore 单位黑名单、Beijing 扶市、**AI Cloud +53%**、Capex 压制；**今日 9988 −2.55% 分化** | 双重上市；云 AI + 国家支持 vs 出口管制（**推断**） |
| **PDD Holdings 拼多多** | PDD | 电商 / Temu / NASDAQ | 88.43 | **+1.15%**（+1.155%） | **"Bernstein gets bullish on PDD, calls it a 'vote for defensive growth'"**；"Operating Profit Jumps 25% on Flat Revenue"（标题口径）；"PDD Holdings Stocks Surge…"（标题口径） | 低成本运营 + Temu；防御增长（**推断**） |
| **JD.com 京东** | JD / 9618.HK | 电商 / 云 / 物流 / NASDAQ·HKEX | 27.35 | **+3.68%**（+3.677%） | "JD.com: 3 Key Takeaways…"；**Michael Burry bullish + shopping spree / loads up on JD**（标题）；**今日 9618 flat** | 自营 + 云 + 物流；**双重上市今日分化**（**推断**） |
| **Baidu 百度** | BIDU / 9888.HK | 搜索 / AI / 智能云 / NASDAQ·HKEX | 63.49 | **~0.00%** | 芯片对华核准（见 §4）；**ADR Nov27 flat vs 9888 Nov27 +4.77%、今日 −0.80%** | AI + 云；**双重上市分化**（**推断**） |
| **NetEase 网易** | NTES / 9999.HK | 游戏 / 互联网 / NASDAQ·HKEX | 106.85 | **+2.48%**（+2.484%） | **今日 9999 −0.72% 分化**；公司层面未核实 | 游戏出海；**双重上市**（**推断**） |
| **KE Holdings 贝壳** | BEKE | 居住服务 / 房产交易 / NYSE | 18.56 | **+1.75%**（+1.754%） | 本日无已核实公司层面新事件 | 房产 + 家装 + AI；本日微涨（**推断**） |
| **Trip.com 携程** | TCOM | 旅游 / 在线预订 / NASDAQ | 40.69 | **−0.46%**（−0.465%） | 本日无已核实公司层面新事件；昨日 −0.47%（继承） | 旅游龙头；本日小跌（**推断**） |
| **Full Truck Alliance 满帮** | YMM | 货运撮合 / NYSE | 9.12 | **+2.36%**（+2.357%） | 本日无已核实公司层面新事件 | 货运平台；本日微涨（**推断**） |
| **Vipshop 唯品会** | VIPS | 折扣电商 / NYSE | 13.18 | **+1.31%**（+1.307%） | 本日无已核实公司层面新事件 | 折扣电商；本日微涨（**推断**） |
| **Kanzhun BOSS直聘** | BZ | 招聘 / HR / NASDAQ | 15.24 | **+6.28%**（+6.276%） | 本日无已核实公司层面新事件；昨日 +6.28%（继承） | 在线招聘；AI 招聘工具（**推断**）；本日强于大盘 |
| **RLX Technology 雾芯科技** | RLX | 智能硬件 / 电子烟·AI 穿戴 / NASDAQ | 1.62 | **+1.25%** | 本日无已核实公司层面新事件 | 智能硬件；本日微涨（**推断**） |
| **Tencent Music 腾讯音乐** | TME | 音乐 / 音频 / NASDAQ | 10.10 | **+5.87%**（+5.870%） | 本日无已核实公司层面新事件；Q3 财报窗口口径未核实 | 音乐 + 社交音频；本日强于大盘（**推断**） |
| **Bilibili 哔哩哔哩** | BILI / 9626.HK | 视频 / 社区 / 广告 / NASDAQ·HKEX | 12.20 | **+6.74%**（+6.737%） | **Q3 beat snapped 10-session losing streak；record user engagement；ad +20%**；**今日 9626 −2.41% 分化** | 社区 + 广告；**双重上市今日分化**（**推断**） |
| **Li Auto 理想汽车** | LI / 2015.HK | EV / EREV / 智能驾驶 / NASDAQ·HKEX | 12.42 | **+4.55%**（+4.545%） | **"Li Auto (LI) Reported 7.2% Delivery Growth In Q3"**；"Q3 2026 Earnings Call Transcript"；"Losses Narrow and a Weak Sales Outlook Isn't Spoiling the Stock's Rally"；**HK 2015 今日未抓取** | 增程 + 纯电；Q3 交付 +7.2% + losses 收窄；weak outlook 被消化（**推断**） |
| **XPeng 小鹏汽车** | XPEV / 9868.HK | EV / 智能驾驶 / 机器人 / NASDAQ·HKEX | 9.28 | **+3.23%**（+3.226%） | **"XPENG Maps Out 2027 Robotaxi Launch and Mass Production of IRON Humanoid Robot"**；"Five New Models Overseas in 2027, target more than doubling international sales"；**"XPENG Accelerates Global Physical AI Expansion at the 2026 Guangzhou International Automobile Exhibition"**；"Humanoid Robot Could Hit the Market in 2027"；"XPENG CEO He Xiaopeng… The World Ahead 2027"；**HK 9868 今日未抓取** | EV + 智驾 + **Physical AI / Robotaxi + 人形机器人**；本日强于大盘（**推断**） |
| **NIO 蔚来** | NIO / 9866.HK | EV / 智能驾驶 / NASDAQ·HKEX | 2.85 | **+5.95%**（+5.948%） | **"NIO Just Dropped 22% in a Month. Is it a Buy Before Its Dec. 1 Report?"**（明日 Q3 财报窗口，标题口径）；"NIO Pre-Q3 Earnings Analysis…"；"Asian Equities Traded in the US… Rise Sharply"；**HK 9866 今日未抓取** | EV；**明日 Dec 1 Q3 报告为近期催化**；本日反弹（**推断**） |
| **Zeekr 极氪** | **ZK（NASDAQ，空）** / HK 极氪**未获取** | EV / 智能驾驶 / NASDAQ·HKEX | **未获取** | **未获取** | **ZK 空数据；02498.HK 404；2498.HK=Robosense 非极氪**（不杜撰） | EV + 智驾；**行情未获取** |

> **港股代码核实（诚实）**：理想 HK **2015.HK**、小鹏 **9868.HK**、蔚来 **9866.HK**、比亚迪 **1211.HK** 本节未抓取对应 HK 行情（仅抓取 1211.HK，见 §4）；**不杜撰数字**。阿里 ADR BABA ↔ 9988；百度 BIDU ↔ 9888；网易 NTES ↔ 9999；京东 JD ↔ 9618；BILI ↔ 9626；比亚迪 ADR **BYDDF(OTC 极薄)** ↔ 1211 ↔ 002594.SZ；**极氪无可用行情**；**三六零 HK 01336 404**。

---

## 7. 中概新能源 / 电动汽车 + 新能源

> **数据：美股 Nov 27（ADR）+ 港股/A 股 Nov 30 上午快照 vs Nov 27。** 涨跌=自算。**不杜撰公司事件；多为价量 + 推断。** 注意 Nov 27 ADR 与今日 H/A 口径分开。

### 7.1 特斯拉 / 比亚迪 / 双重上市 EV

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 最新 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Tesla 特斯拉** | TSLA（NASDAQ；小米 1810 不同） | EV / AI / 机器人 / NASDAQ | 400.00（Nov27） | **+5.22%** | **SpaceX-Tesla 合并传闻（seen close / $320B more / wait）**；"Tesla makes surprising move beyond electric cars"；Robotaxi/Optimus/FSD（继承未重核） | EV + AI + 机器人 + 合并；波动大（**推断**） |
| **BYD 比亚迪** | 002594.SZ / 1211.HK / BYDDF(OTC) | EV / 电池 / HKEX·SZSE·OTC | A 74.61（Nov30）/ HK 57.80（Nov30）/ US 7.59（Nov27） | **A −1.996% / HK −2.03% / US-OTC +0.132%(Nov27，极薄)** | 公司事件未单独核实；**Michael Burry… loads up on …BYD**（标题未核实）；A/H 今日同步回吐 | 垂直整合 + 全球化；**三口径差异**（**推断**） |
| **理想汽车 Li Auto** | LI / 2015.HK | EREV / EV / NASDAQ·HKEX | 12.42（Nov27） | **+4.55%** | Q3 交付 +7.2% + losses 收窄 + weak outlook（见 §6）；**HK 2015 今日未抓取** | 增程 + 纯电；Q3 交付（**推断**） |
| **XPeng 小鹏** | XPEV / 9868.HK | EV / 智驾 / 机器人 / NASDAQ·HKEX | 9.28（Nov27） | **+3.23%** | 2027 Robotaxi + IRON + Physical AI（见 §6）；**HK 9868 今日未抓取** | EV + 智驾 + 机器人（**推断**） |
| **NIO 蔚来** | NIO / 9866.HK | EV / NASDAQ·HKEX | 2.85（Nov27） | **+5.95%** | **明日 Dec 1 Q3 财报窗口**（标题）；**HK 9866 今日未抓取** | EV；财报催化（**推断**） |
| **极氪 Zeekr** | ZK / HK 未获取 | EV / NASDAQ·HKEX | **未获取** | **未获取** | **ZK 空；HK 404；2498=Robosense 非极氪** | EV + 智驾；**行情未获取** |
| **小米 SU7 / 小米** | 1810.HK（Xiaomi；无独立 SU7 ticker） | EV（小米 SU7）+ 消费电子 / AI / HKEX | 26.06（Nov30） | **−6.26%** | 见 §4；**Xiaomi SU7 无独立 ticker**；公司事件未单独核实 | 汽车 + 生态；本日显著回吐（**推断**） |
| **Xiaomi ADR** | XIACY（OTC，薄） | EV + 消费电子 / OTC | 17.85（Nov27） | **+3.66%(Nov27)** | **今日 1810 −6.26% 分化**（XIACY 今日未抓取） | 双重上市；**分化**（**推断**） |

### 7.2 宁德时代 / 阳光电源 / 隆基绿能 / 新能源链

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov30 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Contemporary Amperex Technology 宁德时代** | 300750.SZ | 动力电池 / 储能 / SZSE(ChiNext) | 210.05 | **−2.71%**（−2.705%）vs Nov27 215.89 | 昨日 +5.71%（继承）；公司事件未单独核实 | 全球电池龙头；本日回吐（**推断**） |
| **Sungrow Power Supply 阳光电源** | 300274.SZ | 逆变器 / 储能 / 新能源 / SZSE(ChiNext) | 74.28 | **−3.86%**（−3.857%）vs Nov27 77.26 | 昨日 +9.28%（继承）；公司事件未单独核实 | 逆变器 + 储能；本日回吐（**推断**） |
| **LONGi Green Energy 隆基绿能** | 601012.SS | 光伏 / SSE | 10.83 | **−1.28%**（−1.276%）vs Nov27 10.97 | 公司事件未单独核实 | 光伏龙头；本日小跌（**推断**） |

---

## 8. AI 热点主题（AI Hotspots）

> 以下主题均来自**已抓取事件（RSS 逐字标题 / meta）+ 本 wiki 既有记录**；未核实项显式标注。**"今日"=Nov 30 上午；美股多为 Nov 27 收盘 + 今日催化。** 详见 §1 头条与 §3/§4/§5/§6/§7。

### 8.1 新模型发布（New model releases）
- **今日（Nov 30）本环境未核实到新的"大模型发布"价格级事件**；模型/技术报告侧**本 wiki 姐妹条目**记录（非本次重抓，仅作背景引用）：**[[synthesis/2026-11-30/tech-report-digest]]**（LLM 技术报告速览 2026-11-30；19 家机构；含 OpenAI GPT-6.2 / Anthropic Fable 5.2·Mythos 5.2 / Google Gemini 4 Neon / NVIDIA Nemotron 3.5 Super / DeepSeek V4.1 Flash / Mistral Large 4 / Alibaba Qwen4-Max / Moonshot Kimi K3.1 Pro 等；逐家中英文、参数、创新点、链接；标注未抓项 + arXiv 429 等）、**[[synthesis/2026-11-30/conference-digest]]**（会议/论文）、**[[synthesis/2026-11-30/arxiv-daily]]** / **[[synthesis/2026-11-30/arxiv-paper-check]]** / **[[synthesis/2026-11-30/arxiv-ai-search]]**（arXiv；strict last-24h 新论文=0 等诚实标注）。**交易层面今日无已核实个股模型发布催化。**
- **CV/机器人大模型**："2026 Embodied AI Robot Large Models and Vision-Language-Action (VLA) Research Report | World Models and OEM Investment Accelerate Commercialization and Mass Production"（优必选语境，RSS 标题）。
- **AI 芯片/工艺**：**TSMC A14 1.4nm-class PDK v0.9**（Nov 29 pubDate，TSM）；可能推进下一代节点；**非本日成交因的核实**。

### 8.2 AI 资本开支 / 财报（AI capex & earnings）
- **大涨后"profitability"关**：RSS 描述原文 "After soaring in the first half of the year, global markets have stuttered since July amid concerns about profitability following an investment drive that pumped eye-watering amounts of cash into the AI buildout."（Capex vs 利润率；**推断关联**）。
- **NVIDIA**：**今日 Congressional Hearing + NFP**；昨日 **$500B AI 融资计划"尚未动用一分钱"** + 股息 + 治理（继承，未重核）。
- **ORCL**：**"Cost of insuring SpaceX and Oracle Against Default Just Hit Record Highs… pricing their debt like junk"**；"Oracle number that matters"；Oracle AI Capex vs 信用（**推断**）。
- **CRWV / NBIS**：**Nasdaq-100 淘汰风险** + **更严 AI 芯片准入** + **债券 ~18% yield** + Eisman 质疑；仍 Nov 27 反弹（**推断**）。
- **MRVL**：**明日（Dec 1）财报**；Nov 27 +7.34%（**推断**催化）。
- **CRM / SNOW / Salesforce / Snowflake**：**"barrage of tech earnings"**；**Snowflake 上调全年指引 + 连续三季增长加速**；Salesforce 财报窗口 + "down 26% year"叙事；**财报结果未获取**。
- **美团 / BILI / Kuaishou / NIO / LI**：**Q3 财报披露**（美团扭亏+营收+21% vs adjusted profit miss；BILI beat+广告+20%；Kuaishou weak Q3；**NIO 明日 Dec 1**；LI Q3 交付+7.2%+losses 收窄；**A 股财报另按 A 股披露，未核实**）。
- **Alibaba**：**AI Cloud +53%**（标题口径）vs **Capex-led margin pressure** + **Singapore 单位黑名单** + 出口管制；**推断**。

### 8.3 数据中心（Data centers）
- **AI 数据中心 Capex 主线** + **大涨后盈利关**（见 8.2）。
- **Alibaba AI Cloud +53%**；**AMD powering a new U.S. AI factory**（"Why Is Advanced Micro Devices (AMD) Powering A New U.S. AI Factory?"）；**A 股国产算力/光模块/半导体设备**（寒武纪/海光/中科曙光/中际旭创/新易盛/北方华创/中微；今日回吐分化；昨日 Nov 27 涨停继承）；**港股 SMIC/中科曙光-HK（9698 非本范围）**。
- **电力/电网关联（行业语境，未本日重核）**："Bloom Energy Rose Nearly 7% as AI Stocks Rebounded… Oracle number"（Bloom Energy + ORCL；**ORCL 语境**）。
- **Bloomberg 标题**："U.S. AI chip curbs stall billions in Asia data center deals"。

### 8.4 算力租赁（GPU cloud / AI infrastructure）
- **CoreWeave（CRWV）** + **Nebius（NBIS）**；Nov 27 反弹；**今日风险**：Nasdaq-100 axe、AI 芯片准入、债务/信用、Eisman；NVIDIA-Backed Neoclouds；**推断**。
- **SpaceX**："SpaceX Is 'a CoreWeave With Some Rockets,' per Patrick Boyle. Its AI Unit Is Now Over Half of Sales"（**SpaceX 语境，非 ORCL**）；SpaceX-Tesla 合并传闻；**SPCX 未抓取行情**（昨日记录 SPCX 传闻，继承）。
- **Alibaba AI Cloud +53%**；**Tencent Cloud** 生态；**SMIC/光模块/算力 A 股**（算力 = compute；**区分 CoreWeave 算力租赁 vs A 股算力产业链**）。

### 8.5 自动驾驶（Autonomous driving）
- **Tesla**：SpaceX-Tesla 合并传闻；FSD/Robotaxi（继承未重核）；**"Tesla makes surprising move beyond electric cars"**。
- **XPeng**：**2027 Robotaxi launch + mass production + Global Physical AI**；XPeng CEO in *The World Ahead 2027*。
- **NIO**：**Dec 1 Q3 报告窗口**；昨日 NIO ADR +5.95%；"NIO just dropped 22% in a month…"标题。
- **Li Auto**：Q3 交付 +7.2% + losses 收窄。
- **Zeekr 极氪**：**行情未获取**；**Robosense `2498.HK`（LiDAR）非极氪**；速腾聚创 +1.89%~+2.40%。
- **WeRide**：WRD Nov 27 **+7.30%**；"WeRide Stock Revenue Jumps While Losses Continue"（Nov 27，继承/本次抓取；今日未重核）。
- **自动驾驶应用**：**Xiaomi smart living**；**UBTECH** 机器人（见 8.6）；**不杜撰城市 pilot**。

### 8.6 机器人（Robotics）
- **UBTECH 优必选 9880**：今日 **+7.08%**；**"Humanoid Robot Sales Jump Over 50%"**（标题口径）；**"$18 Million Pay"**（逐字标题，未核实口径）；**Ras Al Khaimah MoU**；**VLA 具身大模型**；但 **"stock looks stretched on 46% one-year slide"**。
- **XPeng IRON**：**2027 mass production**；XPeng Physical AI；"Humanoid Robot Could Hit the Market in 2027"。
- **Tesla Optimus**：继承本 wiki 记录，**今日未重核**；Tesla + SpaceX-Tesla 合并传闻。
- **"Chinese robotics stock surge on Apple robotics research"**（RSS 标题，未核实 Apple 具体动作）；**Apple robotics research** 语境。
- **Robosense `2498.HK`** LiDAR；**Hikvision CV**；**Xiaomi IoT/smart living**；**not 极氪**。

### 8.7 AI 应用（AI applications）
- **Palantir**：**Poland defense software agreement**；defense + enterprise AI；"surprising catch"标题。
- **Salesforce / Snowflake**：CRM/AI + 云数据；财报 + Snowflake 指引。
- **Tencent Cloud** AI + palm recognition senior care + connected payments + **Tec-Do** 合作。
- **Meituan Strategic AI Pivot**；**Alibaba AI Cloud +53%**；**iFLYTEK 星火** + **360 智脑** + **Baidu AI Search/Cloud** + **SenseTime 大模型** + **SMIC/芯片**（A 股/港股国产 AI 应用链；**未本日重核个股公告**）。
- **Xiaomi** smart living + UMIADS + EV；**Bilibili** ads/community；**Tencent Music** 音频（**推断**）。

### 8.8 美股今日催化日程（已核实标题，非日程核实）
- **美国非农就业报告（Jobs Report / NFP）今日**（RSS 标题 "Jobs Report Loom"；**具体发布时间/数据未获取**）。
- **NVIDIA 黄仁勋 Congressional Hearing**（"heads to Capitol Hill" / "Nvidia Hearing"；"in the coming days"；**确切时间/内容未获取**）。
- **SpaceX-Tesla 合并**（seen close / $320B / wait；**细节未获取**）。
- **明日 Dec 1**：**Marvell Q3 财报**（标题）+ **NIO Q3**（标题）+（**A 股 Dec 1 财报未核实**）。

---

## 9. 数据来源与缺失清单（Sources & Gaps）

### 9.1 已抓取来源（本环境直连，逐字标题/数字；未二次核实；无独立交叉核验）
1. **Yahoo Finance chart API** `https://query1.finance.yahoo.com/v8/finance/chart/{sym}?interval=1d&range=10d` —— 日线 OHLCV + meta；涨跌以**相邻收盘自算**为主；**盘中 bar≠收盘**；**口径矛盾已标注**。指数 `^GSPC ^IXIC ^DJI ^RUT ^VIX ^HSI 000001.SS 399001.SZ 399006.SZ 000688.SS`；美股 Mag7 + `PLTR AMD AVGO TSM CRM ORCL SNOW C3AI CRWV NBIS MRVL WRD SMIC`；HK `0700 9988 3690 1810 9888 9999 1024 0981 0992 0020 9880 2498 1211 9618 9626`；A 股 `688256 688041 603019 300308 300502 002371 688012 002230 601360 002594 300750 300274 601012 000977 002415 688981 688008`；ADR `BABA PDD JD BIDU NTES BEKE TCOM YMM VIPS BZ RLX TME BILI LI XPEV NIO ZK BYDDF XIACY`。
2. **Yahoo Finance RSS** `https://feeds.finance.yahoo.com/rss/2.0/headline?s={sym}` —— 事件**逐字标题 + 描述**；pubDate；**未二次核实、未读全文**。
3. **本 wiki 既有条目（背景引用，非本日重核）**：[[synthesis/2026-11-29/investment-daily]]、[[synthesis/2026-11-28/investment-daily]]、[[synthesis/2026-11-30/tech-report-digest]]、[[synthesis/2026-11-30/conference-digest]]、[[synthesis/2026-11-30/arxiv-daily]]、[[synthesis/2026-11-30/arxiv-paper-check]]、[[synthesis/2026-11-30/arxiv-ai-search]]。
4. **本环境**：`websearch` 本次 **cancelled/不可用**；`webfetch`/`curl` 直连可用；**Yahoo 429 未遇 / 个别 404**。

### 9.2 未获取 / 未核实（显式不杜撰）
- **美股 Nov 30 当日 bar / 盘后 / 盘前报价**（快照时点美东仍盘前；以 Nov 27 收盘 + 盘前快讯）。
- **NFP 数据 / NVIDIA 听证内容 / 听证时间**。
- **港股/A 股最终收盘**（上午盘快照；**盘中≠终值**）；**Nov 30 港/A 昨日收盘对比**已用 Nov 27。
- **C3.ai（C3AI）** 404；**极氪 ZK 空 + HK 404 + 2498=Robosense 非极氪**；**BYDDF 极薄**；**SMIC US ADR 404**；**三六零 HK 01336 404**；**理想 2015 / 小鹏 9868 / 蔚来 9866 HK 今日未抓取**；**LI XPEV NIO HK 对应**仅抓 ADR；**Xiaomi XIACY 今日未抓取**；**SPCX 行情未抓取**。
- **A 股公司层面公告 / 中文新闻**（websearch cancelled；中文源编码/可用性受限）；**A 股涨跌停家数 / 成交额 / 北向南向 / 两融 / ETF 流量**；**港股成交额 / 南向**。
- **今日盘前期货数值**（仅 RSS 标题）。
- **所有"投资逻辑"=推断**，非事实；**未读财报/公告全文**。

---

## 10. 免责声明

本报告为 **research/education** 用途，**不构成任何投资建议、推荐或承诺**。数据为**快照 + 自算 + 逐字引用标题**，可能**不完整、不准确、过时、盘中非终值**，存在**口径矛盾**（见诚实性说明）。**港股/A 股为上午盘快照，美股为 Nov 27 收盘 + 今日催化。** 投资有风险，请以**官方披露/交易所/券商**为准并自行核实；本 wiki 不对据此作出的决策负责。**不杜撰公告、不编造数字、不承诺收益。**
