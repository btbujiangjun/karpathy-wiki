---
title: "投资热点日报 — 美股 / 港股 / A 股 / 中概股 / 中概新能源 / AI（2026-12-01）"
type: synthesis
created: 2026-12-01
updated: 2026-12-01
sources: []
tags: [investment-daily, us-stocks, hk-stocks, a-shares, adr, china-concept, ev, new-energy, ai, semiconductor, nvidia, tsmc, palantir, amd, broadcom, salesforce, oracle, snowflake, coreweave, nebius, marvell, tencent, alibaba, meituan, xiaomi, baidu, netease, kuaishou, smic, lenovo, sensetime, ubtech, cambricon, hygon, dawning, innolight, eoptolink, naura, amec, iflytek, 360, byd, catl, sungrow, longi, nio, xpeng, li-auto, zeekr, anthropic, spacex, robotics, daily-digest]
---

# 投资热点日报 — 美股 / 港股 / A 股 / 中概股 / 中概新能源 / AI（2026-12-01）

> ## ⚠️ 数据基准与诚实性说明（撰写时点 2026-12-01，本环境时钟 2026-12-01T03:09Z，约 Dec 1 03:09 UTC / Dec 1 11:09 CST·HKT / Nov 30 22:09 ET）
>
> - **今天是周二 2026-12-01（CST/HKT Dec 1 上午盘；本快照时点美东仍为 Nov 30 晚，美股 Dec 1 尚未开盘）。** 三大市场口径**不一致**，请分清：
>   - **美股**：所有美股个股/ADR 涨跌 = **2026-11-30（周一）收盘**相对前一交易日 **2026-11-27（周五）收盘**；**Nov 27→Nov 30 口径**。**美股 Dec 1 当日 bar / 盘前 / 盘后本环境未抓取**（快照时点美东仍为 Nov 30 晚，Dec 1 9:30 ET 尚未开盘）。**今日催化**（NVIDIA 黄仁勋 Congressional testimony = Dec 1 "Set To Testify Tuesday"；Marvell Q3 财报 = Dec 1 "Marvell's Report Day"；NIO Q3 = Dec 1；Salesforce = **Dec 2**；Broadcom Q4 = **Dec 9**；Nov 30 8:30 ET 已发布的美国非农就业报告 **本环境未抓取数字**）单列，非今日收盘数据。**具体发布时间/内容/数字未获取，不杜撰。**
>   - **港股**：**盘中快照**，非收盘。bar 日期 2026-12-01，约 HKT 11:05–11:10 上午盘交易中；涨跌 = 现价 vs **2026-11-30（周一）收盘**。上周五（Nov 27）收盘口径见 [[synthesis/2026-11-30/investment-daily]]。
>   - **A 股**：**盘中快照**，非收盘。bar 日期 2026-12-01，约 CST 11:05–11:10 上午盘交易中；涨跌 = 现价 vs **2026-11-30（周一）收盘**。停牌/无数据项已标注。
> - **数据源**：本环境 **`websearch` 工具本次返回 cancelled/不可用**；改用直连抓取：**Yahoo Finance chart API** `https://query1.finance.yahoo.com/v8/finance/chart/{sym}?interval=1d&range=15d`（日线 OHLCV + meta），涨跌以**相邻日线收盘自算 `changePctCalc`**为主；**事件来源 = Yahoo Finance RSS `https://feeds.finance.yahoo.com/rss/2.0/headline?s={sym}` 标题 + 描述原文引用**（逐字引用，未做二次核实、未读全文；RSS 与个别发布方口径可能不一致，冲突处已标注）；**无盘口、无分钟级、无独立交叉核验、无公告/财报全文核实**。**中文个股公告 / 中文新闻源本环境不可用**（websearch cancelled + 编码/可用性受限），**A 股/港股公司层面事件多为"价量事实 + 基于价量的推断" + Yahoo 英文标题**，已显式标注 **（推断）**，**不杜撰公告**。同一秒内多次抓取同一 symbol，Yahoo 实时价与日线收盘可差小幅，本文取日线 bar 收盘/现价。
> - **口径矛盾提示（继承 [[synthesis/2026-11-30/investment-daily]]）**：Yahoo meta 中 `regularMarketChangePercent`、`fulldayChangePercent`、`chartPreviousClose` 与日线收盘自算**相互不一致**；**盘中 bar 的 `close`=当前价，不是收盘价**；部分指数（创业板指/科创50/沪深300 本环境仅返回当日单根 bar）无法自算前收，**以 meta `regularMarketChangePercent` + `chartPreviousClose` 口径标注**；RSS 标题口径（如盘中涨跌）可能与最终收盘自算不一致，**以自算 + 明确标注为准**；`websearch` 不可用，**无独立交叉核验**。
> - **未获取/未核实（不杜撰）**：
>   - **美股 Dec 1 当日 bar / 盘前期货数值 / 盘后报价**；**今日非农就业数据数字 / NVIDIA 听证内容与时间细节 / Marvell Q3 财报数字 / NIO Q3 财报数字**（仅核实"今日财报/听证窗口"标题，未抓发布内容）；
>   - **C3.ai（C3AI）**：Yahoo **404，无数据**（C3.ai 仅作定性讨论，标"未获取"）；
>   - **极氪 Zeekr（NASDAQ `ZK`）**：返回空数据；**HKEX 极氪代码 404**；已核实 **`2498.HK` = 速腾聚创 Robosense**（不是极氪，继承既有澄清）；**极氪 HK 行情未获取**；
>   - **比亚迪美国 OTC `BYDDF` / `BYDDY`**：极薄、陈旧，仅作参考；比亚迪 **A `002594.SZ` + HK `1211.HK`** 为主口径；
>   - **SMIC 美股 ADR `SMIC`**：404；中芯国际以 **`0981.HK` + A 股 `688981.SS`** 为口径；
>   - **三六零 HK `01336.HK`**：404；三六零以 **A 股 `601360.SS`** 为口径；
>   - **3033.HK**（名称本环境截断，约 Hang Seng TECH/CSOP 恒生科技 ETF）**名称/口径未独立核实**；
>   - **理想 `2015.HK`、小鹏 `9868.HK`、蔚来 `9866.HK`、比亚迪 `1211.HK`** 本节 HK 口径已抓取 `1211`/`9868`/`9866`/`2015`；**Xiaomi XIACY** 极薄 OTC；**小米 SU7 归属 1810.HK，无独立 ticker**；
>   - **涨跌停家数、成交额、南向/北向资金、两融、ETF 流量、盘口**：本环境未抓取，**不杜撰**；**A 股 Dec 1 涨跌停家数未核实**；
>   - **Anthropic（ANT）**：RSS 标题/描述称其 IPO/股价事件，**本环境未抓取行情/上市场所**，仅作 AI 热点（非请求标的），**不杜撰数字**；
>   - **SpaceX-Tesla 合并**：WSJ/第三方标题口径，**细节/比例/时间未经公司公告核实**；SpaceX `SPCX` 行情未抓取；**Michael Burry 发言**仅标题级引用，**未核实持仓**。
> - **投资逻辑分析均为基于已抓取价量 + 已引用新闻标题/描述的归纳，标注（推断），非投资建议。** 本报告**不构成任何投资建议**。

---

## 0. 一页速览：今日核心主线（Dec 1 上午盘快照 + Nov 30 收盘）

| # | 主线 | 核心股票（代码） | 今日反应 |
|---|------|------------------|----------|
| ① | **美股 Nov 30 收官 + 今日 Dec 1 催化：NVIDIA 黄仁勋国会证词 + Marvell 财报 + NIO Q3 + 今日非农** | NVDA、MRVL、NIO、^IXIC、^GSPC | 美股 Nov30：纳指 +1.449% / 标普 +0.647% / 道指 +0.096% / RUT +0.035%；VIX −7.77%；**"Nasdaq on pace for its worst November since 2008"** 背景；今日 Dec1 **黄仁勋 "Set To Testify Tuesday" + Marvell "Report Day" + NIO Q3** + 今日非农（数字未抓取）；今日 Dec1 美股开盘后数据未获取 |
| ② | **AI 板块"profitability 关"仍在 + Capex/信用辩论加剧；但 AI 链反弹** | NVDA、GOOGL、SNOW、CRWV、NBIS、ORCL、SOXX | Nov30：**GOOGL +7.347%**（"Alphabet surges"）、**SNOW +5.4%**、**CRWV +8.63%**、**NBIS +6.562%**、MRVL +3.124%、ORCL +3.09%、AVGO +3.829%、TSM +3.405%、SMCI +0.084%；仍存 **"profitability following eye-watering AI Capex"**、**ORCL/CRWV 债务/违约保险**、**Fed Goolsbee "opaque AI financing"**、**NVIDIA gaming GPU 供应削减 + Michael Burry "40% drop in AI chip rental prices"** |
| ③ | **NVIDIA 边际变化：黄仁勋 Capitol Hill + 国会/出口管制 + "Broadcom replaces Nvidia as top AI chip pick" + AMD 第二梯队** | NVDA +1.369%、AMD +0.763%、AVGO +3.829%、TSM、SMIC | **NVDA Nov30 +1.369%**；今日 **Congressional testimony**；**U.S. Commerce Nov16 规则：对 Singapore/Malaysia/Thailand/Indonesia/Brazil 先进 AI 芯片出口要求许可 + 境外数据中心远程访问服务中国实体纳入 + 90 天过渡**（标题级）；**Morgan Stanley "Broadcom Replaces Nvidia as Top AI Chip Pick" $505 PT**；**"AMD, Nvidia Reportedly Cut Gaming GPU Supply as Memory Costs Rise"**；**Greg Brockman: OpenAI 模型给 AMD 5 个月带来"一年"芯片设计增益**；**Google picks Intel EMIB-T for 9th-gen TPU**；AMD Hunterbrook 中国问题；**CRWV/NBIS Nasdaq-100 淘汰风险（NBIS 入选）** |
| ④ | **软件/AI 应用：Snowflake 财报+上调指引 / Salesforce Dec 2 财报 + Agentforce / Oracle AI backlog + 信用 / Palantir** | SNOW +5.4%、CRM −2.346%、ORCL +3.09%、PLTR −2.196% | SNOW（"Raises Full-Year Outlook Following Third Consecutive Quarter of Growth Acceleration" 前序记录 + 今日 +5.4%）；CRM 今日 **Dec 2 财报** + "Agentforce-driven AI strategy" + **AI 驱动零售流量 +123%** + **$11B buying spree +$1.1B ARR** + **7 big funds sold 23-94%** + IV ~58%，**今日 -2.346%**；ORCL **$664B AI backlog** + **fiscal Q2 closed Nov30** + 信用担忧（"Oracle stock is crumbling..." vs "Climb 3.61%" 冲突）+3.09%；PLTR 今日 −2.196%（"2 More Bullish Calls" 标题）；**Palantir 前日波兰防务协议**继承 |
| ⑤ | **算力租赁 / 数据中心 / 信用** | CRWV +8.63%、NBIS +6.562% | **CoreWeave $4.3B six-year TLB leveraged loan**（tied to Meta；**Morgan Stanley-led**；**S+325, 0% floor + OID**；**commitments due Dec 3 5pm ET**；**GPU-backed；investment-grade despite junk rating**；"sends a warning to AI stock investors"）；**Nebius Nasdaq-100 in, CoreWeave may exit**；**Nebius revenue +571% yoy + $13B 2027 proj**；**Nvidia 要求 neoclouds 披露客户需求再分配 GPU**；**ORCL $664B backlog vs CRWV/ORCL 债务风险**；**Nvidia 1-GW AI DC ~$50B revenue/yr vs CRWV ~$11-12B/yr**；**Fed Goolsbee "opaque AI financing... bad news... Oracle/CoreWeave pay more"** |
| ⑥ | **港股 Dec 1 上午：恒生微跌 + 科技普跌 + 商汤/百度/中微相对**（注：商汤/百度为港股；中微为 A 股） | ^HSI −0.878%、0020 −4.505%、9888 +0.157%、1810 −3.443%、9988 −2.303%、0700 −2.84%、1024 −2.581%、9880 −2.939%、9618 −3.582%、9626 −2.757%、2498 −2.624% | HK Dec1 上午；**SenseTime −4.505%**；**Baidu 9888 +0.157%**（芯片出口管制语境 vs 无已核实公司事件）；腾讯/阿里/美团/小米/快手/优必选/JD/BILI/Robosense 回吐；**网易 −0.782% / 中芯 −1.167% / 联想 −1.733% / BYD −1.426% / NIO +0.627%**；**腾讯 Hy3D 3.6（3D 资产生成，Nov30）** 未扶涨今日；**Kuaishou Kling 8K image model（Nov28 标题）** 未扶涨今日 |
| ⑦ | **A 股 Dec 1 上午：普跌 + 创业板/科创50 回吐 + 国产算力链（寒武纪/光模块）分化 + 三六零** | 创业板 −1.4866%、科创50 −2.0765%、寒武纪 −5.418%、中际旭创 −5.103%、新易盛 −5.819%、北方华创 −1.97%、中微 −2.43%、**三六零 +3.608%**、海光 −0.901%、中芯A −3.331% | 上证 −0.403% / 深成 −0.63% / 沪深300 −0.6174%；**昨日 Nov30 国产算力/光模块涨后今日回吐分化**；**三六零 8.04 +3.608%**；海光/中科曙光相对抗跌；**涨跌停家数未核实**；**A 股公司公告源受限，多为价量+推断** |
| ⑧ | **中概股 ADR（Nov 30）+ 港股双重上市分化 + XPENG Nov 交付纪录 + NIO Q3 今日** | BIDU +1.654%、TCOM +1.352%、TME +1.584%、NIO +1.404%、BABA −1.84%、BILI −5.0%、XPEV −4.203%、BZ −7.579%、JD −2.742%、XIACY −5.938%；**XPENG 60,041 +63% yoy +20% mom** | **XPENG Nov 交付 60,041，月度纪录，连续第二月纪录，+63% yoy/+20% mom**（GLOBE NEWSWIRE，RSS 截断，细节未抓）；**NIO Q3 今日 Dec1，数字未抓取**；**Li Auto Q3 +7.2% + losses 收窄**（前序记录）；**Xiaomi profit −68% yoy / domestic EV sales −20%**（标题级，"China's EV Market Is Finally Out of Juice"）；**SpaceX-Tesla 合并**传闻；**ADR vs H/A 双重上市分化**；**BILI ADR −5.0% vs 9626 −2.757%** 等 |
| ⑨ | **机器人 / 自动驾驶 / Physical AI + 国产大模型 + 新模型** | 优必选 9880 −2.939%、Robosense 2498 −2.624%、9868、NIO、SenseTime 0020、**寒武纪/中微/北方华创**；**Anthropic ANT** | **UBTECH 今日 −2.939%**（前日 +7.08%）；**Robosense LiDAR**；**XPENG 2027 Robotaxi + IRON + Physical AI**（+今日 Nov 交付）；**Tesla Optimus / SpaceX-Tesla**；**NIO Q3 今日**；**SenseTime 大模型**；**Tencent Hy3D 3.6**；**Kuaishou Kling 8K**；**Meta Muse agent**；**Anthropic ANT IPO/股价**；**新模型发布另见姐妹 digest** [[synthesis/2026-12-01/tech-report-digest]] |

---

## 1. 市场概览（指数）

> **口径**：美股=Nov 30 收盘 vs Nov 27；港股/A 股=Dec 1 上午盘快照 vs Nov 30 收盘。涨跌=自算 `changePctCalc`；**创业板指/科创50/沪深300 本环境仅返回当日单根 bar，以 meta `regularMarketChangePercent` + `chartPreviousClose` 口径标注**。**盘中非终值。美股 Dec 1 未开盘。**

| 指数 / 数据 | 最新 | 涨跌幅 | 备注 |
|---|---|---|---|
| **S&P 500（^GSPC）** | 7,344.73（Nov 30 收） | **+0.647%** | vs Nov 27 7,297.49；**"S&P 500 climbing 5.6% for the holiday-shortened week, biggest weekly gain since Apr 2025"**（RSS 标题口径）；**"Nasdaq on pace for its worst November since 2008"** 背景（见 §1 注）；美股 Dec1 未开盘 |
| **NASDAQ Composite（^IXIC）** | 24,479.21（Nov 30 收） | **+1.449%** | vs Nov 27 24,129.50；科技领涨；今日 **NVIDIA 听证 + Marvell 财报 + NIO Q3 + 非农** 为看点；**"Most Asian stocks rise as traders build on tech rebound"** |
| **Dow Jones（^DJI）** | 50,823.73（Nov 30 收） | **+0.096%** | vs Nov 27 50,774.94；**"Dow Gains As Alphabet Surges"**；**"Dow Jones Futures: Anthropic, Elon Musk-Led SpaceX, Tesla Rally; Nvidia's Jensen Huang Set To Testify"** |
| **Russell 2000（^RUT）** | 2,751.26（Nov 30 收） | **+0.035%** | vs Nov 27 2,750.30；小盘温和 |
| **VIX** | 21.96（Nov 30 收） | **−7.77%** | vs Nov 27 23.81；波动率回落；今日事件可能再扰动（未核实） |
| **恒生指数（^HSI）** | 22,701.44（Dec 1 上午） | **−0.878%** vs Nov 30 22,902.43 | **盘中**；**"Most Asian stocks rise..."** vs 个股回吐分化；**"Asian stocks caught between U.S. export controls and China localisation"** |
| **上证综指（000001.SS）** | 3,659.68（Dec 1 上午） | **−0.403%** vs Nov 30 3,674.49 | **盘中**；`^SSEC` 不可用，用 `000001.SS` |
| **深证成指（399001.SZ）** | 11,083.50（Dec 1 上午） | **−0.630%** vs Nov 30 11,153.74 | **盘中** |
| **创业板指（399006.SZ）** | 2,504.39（Dec 1 上午） | **−1.4866%**（meta `regularMarketChangePercent`；本环境仅单根 bar）vs prev 2,542.18 | **盘中**；今日回吐 |
| **科创50（000688.SS）** | 1,392.47（Dec 1 上午） | **−2.0765%**（meta；单根 bar）vs prev 1,422.00 | **盘中**；半导体/国产算力回吐 |
| **沪深300（000300.SS）** | 4,088.91（Dec 1 上午） | **−0.6174%**（meta；单根 bar）vs prev 4,114.32 | **盘中** |
| **恒生科技 ETF（3033.HK，名称未独立核实）** | 3.516（Dec 1 上午） | **−1.347%** vs Nov 30 3.564 | **盘中**；名称/口径未核实 |

> **今日头条催化（已引用来源，逐字标题；未二次核实）**：
> - **NVIDIA 黄仁勋 Congressional testimony（Dec 1）**："Nvidia's Jensen Huang Set To Testify Tuesday"（"Dow Jones Futures"，12-01 00:48Z）；"Jensen Huang heads to Capitol Hill... this week"；"Jensen Huang's week in Washington a clearing event?"（"6-12 month overhang on Nvidia opens the door for AMD, Amazon's chips, and Huawei"）；**"Robert Reich... Trump’s Nvidia Intervention... rotten... too big to fail"**；**细节未获取**。**Nov 30 +1.369%；今日开盘后数据未获取。**
> - **Michael Burry（Dec 1/Nov 30）**："**Michael Burry Flags Nvidia Stock Risk After Report Of 40% Drop In AI Chip Rental Prices**"（12-01 02:41Z）；"Burry is almost all long... AI debt warning"；"**no part of Tesla-SpaceX merger**"；前日（Nov 28/29 记录）"loads up on JD, Tencent, BYD" + "closes Nasdaq-100 short"（**未核实持仓**，继承 [[synthesis/2026-11-30/investment-daily]]）。**推断**：AI chip rental 降价 + 债务担忧为当前风险口径。
> - **AI chip export controls（US Commerce）**："**Tighter U.S. controls... On Nov 16, 2026, Commerce issued a rule requiring licences for advanced AI chip shipments to Singapore, Malaysia, Thailand, Indonesia and Brazil. It also covers remote access through overseas data centres serving China-headquartered firms. Existing operators have 90 days after the rule takes effect to get authorisation.**"（Investing.com 标题+描述，经 Yahoo RSS；**未读全文**；**不杜撰对华额度**）；"Asian stocks caught between U.S. export controls and China localisation"；**AMD Hunterbrook 中国问题**；**Huawei** 在"overhang"讨论中被点名。**口径注**：本环境**未抓取** NVIDIA freezing chip orders 等更细条款；既有记录见 [[synthesis/2026-11-30/investment-daily]]（**继承，今日未重核**）。
> - **Marvell（MRVL）今日 Dec 1 财报**："Marvell's Report Day"；"Marvell Stock Heads Into Tuesday's Earnings"；**今日数字未抓取**；Nov30 +3.124%（"Chip Index Jumps 4.7%... busy stretch of earnings"，**PHLX Semiconductor +4.69% on Nov27** 继承）。
> - **Salesforce（CRM）Dec 2 财报**："Mark Your Calendars for December 2"；"**Salesforce stock faces a pivotal Dec. 2 earnings report... Agentforce-driven AI strategy**... 9.1% move in either direction. Implied volatility 58.27%, IV Percentile 96%"（标题级）；**今日财报数字=Dec 2，非今日**。
> - **NIO Q3 今日 Dec 1**："NIO Q3..." 窗口；**本环境未抓取发布内容**；Nov28 记录 "NIO Soars 16% in a Week... rally from market... Dec [earnings]" + Nov30 +1.404%；**未杜撰**。
> - **Broadcom（AVGO）Dec 9 Q4 财报**："Broadcom Stocks Climb 4.40%... Before December 9 Results"；**Morgan Stanley "Broadcom Replaces Nvidia as Top AI Chip Pick" $505 PT**；Nov30 +3.829%。
> - **美国非农就业报告（NFP）Nov 30 8:30 ET**：RSS "a flood of data will lead up to the release of the all-important U.S. jobs report" + "last trading day of a brutal November"；**数字本环境未抓取**；**美股 Nov30 +0.647% 收盘**。
> - **CoreWeave $4.3B loan（Dec 1 标题 + Nov30 披露）**：见 8.4；**commitments due Dec 3 5pm ET**。
> - **SpaceX-Tesla 合并（Nov30/今日标题）**："**Tesla Upgraded For 'Speeding Toward A Merger' With SpaceX**"；WSJ 周末报道 **all-stock merger，could come before year-end or soon after**；**CLSA 4 SpaceX shares per Tesla share, +35% premium**；**Ives 积极 vs Gerber "wash"**；**"Musk said in October 'far from certain' (Reuters)"**；**~$3.5T combined**；**"Burry no part"**；**SpaceX rose/fell... SpaceX `SPCX` 行情未抓取；细节未核实**。
> - **Anthropic（ANT，非请求标的，AI 热点）**："**Jim Cramer Says Anthropic, Not Nvidia, Is 'the Key to this Market': ANT Stock Jumps Nearly 16% After Rocky IPO Start**"；"Anthropic Stock (ANT) Is Back Above Its IPO Price"；"Anthropic (ANT) Is Making a Triumphant Return to the $100 Level"；"OpenAI and Anthropic hit the brakes: Is AI moving too fast?"；**行情/上市场所未抓取**。
> - **其它 AI 事件**：**Apple + CNN/BBC/AP "Upgrade Siri AI"**；**Tencent Hy3D 3.6（3D 资产生成）**；**Kuaishou Kling 8K image model**；**Meta Muse agent + commerce（Shopify/PayPal/Walmart/Instacart；Amazon/Walmart shopping；EU DSA binding）**；**Amazon AI chips "fourth pillar" + Trainium $225B commitments**；**"Amazon's new AI chip plan won't derail Nvidia stock anytime soon"**；**Microsoft-Backed OpenAI Challenges India's AI Copyright Ruling**；**NICE expands Microsoft AI tie-up**；**Google picks Intel EMIB-T packaging for 9th-gen TPU**；**Bloom Energy "huge SpaceX AI data center order"**；**XPENG Nov 交付 60,041 +63%/+20%**。**推断标注。**

> **口径提示（"worst November since 2008"）**：Yahoo RSS 多篇引用 "last trading day of a brutal November" / "Nasdaq on pace for its worst November since 2008"（**标题级**）；**但我们自算 Nov30 收盘为 +0.096%~+1.449%，Nov 全月涨跌幅本环境未独立计算，不与标题混淆**。**冲突标注。**

---

## 2. 美股 — Mag 7（七巨头）

> 数据：**Nov 30 收盘 vs Nov 27 收盘**；**Dec 1 美股未开盘**；涨跌=自算。**今日催化**=RSS 标题/描述原文。投资逻辑为推断。美元计价。

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov 30 收 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Apple 苹果** | AAPL | 消费电子 / AI / NASDAQ | 354.00 | **−1.266%**（vs Nov27 358.54） | **"Apple Partners With CNN, BBC and AP to Upgrade Siri AI"**（Nov30）；"Ranking the Best 'Magnificent Seven' Stocks to Buy for 2027... No. 5"；"Apple, Amgen Lead 5 Dow Jones Stocks Holding In Or Near Buy Zones"；**Michael Burry short PANW/CRWD...**（非 AAPL，行业语境） | 成长中相对防御；**Siri AI 内容合作伙伴**升级 AI 叙事；Nov30 回吐（**推断**） |
| **Microsoft 微软** | MSFT | 云 / AI / NASDAQ | 487.20 | **−1.146%**（vs 492.85） | **"Microsoft-Backed OpenAI Challenges India's AI Copyright Ruling"**；"NICE (TASE:NICE) Expands Microsoft AI Tie Up"；"Micron & 2 Profitable AI Stocks With Huge Upside Potential"；"Tech Outages Are Disrupting Shoppers..." | Azure + Copilot；**OpenAI 法律 + AI tie-up**；Nov30 温和回吐；**云+AI Capex 主线**（**推断**） |
| **NVIDIA 英伟达** | NVDA | AI 芯片 / 加速计算 / NASDAQ | 152.55 | **+1.369%**（vs 150.49） | **今日 Dec1 Congressional testimony "Set To Testify Tuesday"**；"Nasdaq... last trading day of a brutal November"；**Michael Burry "40% drop in AI chip rental prices" risk**；**"Broadcom replaces Nvidia as top AI chip pick"**；**"AMD, Nvidia Reportedly Cut Gaming GPU Supply as Memory Costs Rise"**；**U.S. Commerce Nov16 AI chip license rule**；**6-12 month overhang→AMD/Amazon chips/Huawei**；**"too big to fail"**；**NVDA Dec1 开盘后未获取** | **AI 算力核心；催化密集（听证）+ 估值/盈利担忧 + 出口管制 + 竞争/信用辩论 + gaming GPU 供应**；**今日结果未获取**（**推断**）；**1-GW AI DC ~$50B revenue/yr**（NVDA 口径，标题级） |
| **Alphabet 谷歌** | GOOGL | 搜索 / 云 / AI / NASDAQ | 295.16 | **+7.347%**（vs 274.96） | **"Dow Gains As Alphabet Surges"**；"Anthropic and Alphabet surge"；**"Google-Tied Prepaid Energy Deal Cut by $1 Billion After Delay"**（负面）；**"Google Reportedly Picks Intel's EMIB-T Packaging for Its 9th-Gen TPU"**；**"OpenAI and Anthropic hit the brakes"**；**"Google TPU... performance per dollar"**（继承） | 云 + Gemini + **TPU + Intel EMIB-T**；**+7.35% 无单一已核实催化，具体原因未获取**（**推断**）；**新模型见姐妹 digest** [[synthesis/2026-12-01/tech-report-digest]] |
| **Amazon 亚马逊** | AMZN | 电商 / 云（AWS）/ AI / NASDAQ | 258.74 | **+1.818%**（vs 254.12） | **"Jeff Bezos Reportedly Sees Amazon's AI Chips Becoming Its Fourth Pillar. Andy Jassy Says It Has Over $225 Billion In Trainium Commitments"**；**"Amazon's new AI chip plan won't derail Nvidia stock anytime soon"**；"AWS... $220B capex plan"（标题级）；**"Amazon Is in Talks to Let Meta's AI Shop Its Site, and Walmart Already Said Yes"**；**Cyber Monday + theft**；"AMAZON TEAMSTERS TAKE ACTION ON CYBER MONDAY" | AWS + **自研 AI chip/Trainium** + 消费；**"not derail Nvidia"**；**Meta Muse 购物 + AWS $220B Capex**；Nov30 强于大盘（**推断**）；**Cloud spending 2026 Fortune/Global 500** |
| **Meta Platforms Meta** | META | 社交 / 广告 / AI / NASDAQ | 633.47 | **+0.717%**（vs 628.96） | **Meta Muse agent**："Muse hit 11 dead ends during a $200 holiday shopping test — and Amazon blocked it entirely"；**"Muse User Growth And Commerce Deals Keep Building"**（**Shopify/PayPal/Walmart/Instacart**；"Amazon in talks... Walmart already said yes"）；**EU accepts Meta DSA commitments; 4 months to comply**；**"Shareholders Sue Over Zuckerberg's Plan to Protect His Control. Meta's Muse Faces a Privacy Scare"**；**Canada data center boom + rules** | 广告 + AI 变现 + **Muse commerce + 开源模型**；**Muse 测试坎坷 + 隐私/监管诉讼 + EU DSA**；Nov30 小涨（**推断**） |
| **Tesla 特斯拉** | TSLA | EV / AI / 机器人 / NASDAQ | 413.73 | **+3.433%**（vs 400.00） | **SpaceX-Tesla 合并**："**Tesla Upgraded For 'Speeding Toward A Merger' With SpaceX**"；WSJ **all-stock, before year-end or soon after**；**CLSA 4:1 +35% premium**；**~$3.5T combined**；**Ives 积极 vs Gerber wash**；**Burry "no part"**；**SpaceX rose/fell...**；"Tesla makes surprising move beyond electric cars"；**Tesla Optimus**（继承）；**Robotaxi/FSD**（继承）；**"Tesla's Bitcoin holding loses 98% of last quarter's gain"**；**"Michael Burry Wants 'No Part' Of A Tesla-SpaceX Merger — Kimbal Musk Says Deal Could Create An AI Winner"** | EV + FSD/Robotaxi + 机器人 + **SpaceX-Tesla 合并**；波动大；**合并细节未经公司公告核实；SPCX 行情未抓取**（**推断**） |

---

## 3. 美股 — AI / 半导体 / 算力链

> 数据：**Nov 30 收盘 vs Nov 27**；**Dec 1 美股未开盘**；**事件=RSS 逐字标题/描述**；未获取项标注。**C3.ai 无数据。**

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Nov 30 收 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **NVIDIA 英伟达** | NVDA | AI 芯片 / NASDAQ | 152.55 | +1.369% | 见 §2；**今日听证 + Burry 40% AI chip rental + Broadcom top pick + gaming GPU 供应 + export rule** | AI 算力核心 |
| **Palantir Technologies Palantir** | PLTR | AI 软件 / 数据分析 / 防务 / NASDAQ | 168.39 | **−2.196%**（vs 172.17） | 今日 "**Why Palantir Stock Just Caught 2 More Bullish Calls**"；"Palantir Stock Has 40% Upside Potential, According to Wall Street"；**"Palantir Stock Has Become Expensive for a Reason"**；**"Palantir just posted a record quarter, then watched its shares slide nearly 19% in a month. With dilution rising and bookings slowing..."**（文章级，非公司公告）；**前日（Nov27）波兰防务软件协议**继承；**"surprising catch"** | 防务 + 企业 AI + 政府；**Nov30 回吐 vs "2 More Bullish Calls" 冲突标注**；**前日防务催化 vs 今日估值担忧**（**推断**） |
| **Advanced Micro Devices AMD** | AMD | GPU / AI 芯片 / NASDAQ | 427.78 | **+0.763%**（vs 424.54） | **"Greg Brockman Says OpenAI's Model Gave AMD 'a Year's Worth' of Gains in Five Months"**；**"AMD Stock Faces New China Questions From Hunterbrook"**；**"AMD, Nvidia Reportedly Cut Gaming GPU Supply as Memory Costs Rise"**；"Broadcom, AMD and Micron Offer Nvidia's AI Exposure Without All the Drama"；**"AMD Stock Is Positioned for a Major Rally in 2027"**；**"AMD vs NVDA... better buy for 2027"**；**chip rebound... 6-12mo overhang→AMD**；**AMDL 2X**；**出口管制** | NVIDIA 之外 AI GPU 第二梯队；**AI 芯片设计被 OpenAI 加速 + "Nvidia lead could shrink faster"**；**估值敏感 + 中国问题 + 出口政策双刃 + gaming 供应**（**推断**） |
| **Broadcom 博通** | AVGO | 半导体 / 网络 / AI ASIC / NASDAQ | 324.30 | **+3.829%**（vs 312.34） | **Morgan Stanley "Broadcom Replaces Nvidia as Top AI Chip Pick" $505 PT**；**"Broadcom Stocks Climb 4.40%... Before December 9 Results"**；"Why Broadcom Stock Popped Today"；"two analysts like it... even more than Nvidia"；**"Google picks Intel's EMIB-T for 9th-gen TPU"**（Intel，链语境）；"AI Chip Rebound Builds"；**Dec 9 Q4 财报**；**"Wall Street goes Cyber Monday shopping for chip stocks — just not Nvidia"** | AI 网络 + 自研 ASIC/TPU + 多元业务；**Nov30 +3.83% + top-pick 升级 + Dec 9 财报**；**今日具体催化部分为标题推断**（**推断**） |
| **TSMC 台积电** | TSM | 晶圆代工 / NYSE | 365.37 | **+3.405%**（vs 353.34） | **"Google Reportedly Picks Intel's EMIB-T Packaging for Its 9th-Gen TPU. Good News for Intel's Foundry"**（对 TSMC 为**链语境/可能负面**，标题级，未核实 TSMC 价因）；**"Nvidia vs. Taiwan Semiconductor: which is the better buy for 2027?"**；**A14** 等既有记录（继承，**今日未重核**）；**"AI chip curbs... Asia data center deals"**（继承） | 先进制程龙头；**Capex + 地缘政治 + 客户 TPU 决策 + 出口管制**；Nov30 +3.41%（**推断**）；**无独立 TSMC 公司事件核实** |
| **Salesforce 赛富时** | CRM | CRM / 企业软件 / AI / NYSE | 193.56 | **−2.346%**（vs 198.21） | **今日 Dec 2 财报**："Mark Your Calendars for December 2" + "pivotal Dec. 2... **Agentforce-driven AI strategy**... 9.1% move... IV 58.27%, IVP 96%"；**Nov30 "Salesforce Rose as It Turns AI Momentum into New Bookings"** vs **"Oracle stock is crumbling..."** 语境 + **今日收盘 -2.346% 冲突标注**；**AI 驱动零售流量 +123%, shoppers +20%**；**$11B buying spree +$1.1B ARR**；**7 big funds sold 23-94%**；**down 14% since then**；**CRM "Iron Condor"**；**财报数字 Dec 2 未获取** | 财报窗口（Dec 2）；**AI Agent(Agentforce) 叙事 + AI 商业化 + Capex/M&A vs 估值/13F 减持 + IV**；**今日 -2.346% vs 盘中"rose"标题冲突**（**推断**）；**财报结果未获取** |
| **Oracle 甲骨文** | ORCL | 企业软件 / 云 / AI / NYSE | 110.44 | **+3.090%**（vs 107.13） | **fiscal Q2 closed Nov30; December results set to test AI backlog conversion and funding**；**"Oracle's $664 Billion AI Backlog Is Now Double Its Market Cap—Why I'm Buying the 57% Crash at $107"**；**"Oracle stock is crumbling as investors rush to insure against potential debt disaster"** vs **"Oracle Stocks Climb 3.61%... Fiscal Quarter's Final Day"** 冲突；**CDS/违约保险**（继承）；**Michael Burry AI debt warning**；**Fed Goolsbee "opaque AI financing... Oracle and CoreWeave pay more"**；**Oracle Cloud Marketplace** | AI 云 Capex + **$664B backlog** + 融资/信用风险；**今日 +3.09% vs 盘中"crumbling"标题冲突**；**December results 未获取**（**推断**）；**CPI FIM 等非 ORCL 噪音已过滤** |
| **Snowflake 雪花** | SNOW | 云数据仓库 / AI / NYSE | 291.21 | **+5.400%**（vs 276.29） | **"Snowflake (SNOW) Raises Full-Year Outlook Following Third Consecutive Quarter of Growth Acceleration"**（前序 [[synthesis/2026-11-30/investment-daily]] 记录 + 今日 +5.4%；**本次 RSS 未重抓**）；"barrage of tech earnings"；**今日 no new Dec1 title**；**Soros/Wood 减持**（标题级，未核实） | 数据 + AI 平台；**增长加速 + 上调指引**（前序 + 推断）；**+5.4% 具体价因本次未独立核实**（**推断**） |
| **C3.ai** | C3AI | 企业 AI / NYSE | **未获取** | **未获取** | **Yahoo 404，无数据**；无事件核实 | 企业 AI 应用 + 大模型落地；**不杜撰**（**推断**不适用） |
| **CoreWeave** | CRWV | AI 算力租赁 / GPU Cloud / NASDAQ | 47.96 | **+8.630%**（vs 44.15） | **CoreWeave $4.3B six-year TLB leveraged loan**："CoreWeave Kicks Off Sale of $4.3 Billion Loan Tied to Meta" + "CoreWeave launches $4.3B leveraged loan to finance GPUs" + "**CoreWeave's $4.3 billion loan sends a warning to AI stock investors**"；**Morgan Stanley–led**；**S+325, 0% floor + OID**；**commitments due Dec 3 5pm ET**；**backed by GPUs under Meta contract; investment-grade despite junk rating**；**CDS ~18% bond yield**；**Eisman**；**Nasdaq-100 淘汰风险**；**Nvidia-neocloud disclose customer demand**；**CoreWeave Magnifies Nvidia's Losses** | 算力租赁纯暴露；**Nov30 +8.63%（"Jump 8.36%... rebound"）+ $4.3B loan 进行中 + NBIS in/CRWV out 风险 + 债务/信用**；**细节标题级，未读全文**（**推断**） |
| **Nebius Group** | NBIS | AI 云 / GPU Cloud / NASDAQ | 95.33 | **+6.562%**（vs 89.46） | **"Nvidia-Backed CoreWeave May Exit Nasdaq 100; Nebius Makes The Cut"**；"Nebius, CoreWeave Risk Nasdaq-100 Removal"；**"Nebius Group Stocks Jump 7.47%... revenue grew 571% yoy last quarter"**；**"Nebius Projects $13B in 2027 Revenue at a $26B Market Cap"**；**swung to positive net income on $529.8M 2025 revenue**；**Nvidia asks neoclouds disclose customer demand**；**"Nebius and CoreWeave Soared After Jensen Huang Was Reinstated as Nvidia CEO... need an advocate"**；**Nvidia investor conference participation** | AI 云新基建；**Nov30 +6.56% + Nasdaq-100 入选 + revenue +571% + 盈利转正 + $13B 2027**；**风险仍在**（**推断**）；**数字标题级未独立核实** |
| **Marvell Technology** | MRVL | 半导体 / AI 连接 / NASDAQ | 144.93 | **+3.124%**（vs 140.54） | **今日 Dec 1 Q3 财报**："Marvell's Report Day"；**今日数字未抓取**；"Chip Index Jumps 4.7%... busy stretch of earnings"；"6 Big Funds Sold Marvell"；**"What Marvell Technology Bulls Got Right"**；**"Nvidia... next trillion-dollar company"**（继承标题）；**+57.5% since start of year incl dividends**（标题级）；**"Applied Materials Is Up 32%... AMAT"**（链语境） | AI 网络/连接 + custom silicon；**今日财报催化 + Nov30 +3.124%**；**结果未获取**（**推断**） |
| **Super Micro Computer** *（超出原范围，补充）* | SMCI | 服务器 / AI 基础设施 / NASDAQ | 23.78 | **+0.084%**（vs 23.76） | 今日无已核实公司事件；**"What Would Make Super Micro Stock A Buy Now?"**；**Nvidia shipment pause reports... Dell... SMCI**继承；**"Super Micro Fell While Profit Rose"** | AI 服务器；**Nvidia shipment 传闻 + profit**；今日温和（**推断**）；**超出原范围补充** |
| **SOXX 半导体 ETF** *（补充）* | SOXX | 半导体 ETF / NYSE Arca | 137.91 | **+2.864%**（vs 134.07） | "Chip Index Jumps 4.7%... PHLX Semiconductor +4.69% on Nov27"；AI 链反弹；**busy earnings stretch** | 半导体板块整体；**推断**；**超出原范围补充** |

---

## 4. 港股 — 科技 / AI 股

> 数据：**Dec 1 上午盘快照**（约 HKT 11:05–11:10，**非收盘**）vs **Nov 30（周一）收盘**；涨跌=自算。HKD。**事件**=RSS 逐字标题（未二次核实）或"未获取"。**Nov 30 收盘数字见 §1 + [[synthesis/2026-11-30/investment-daily]]。** 注：**Nov30 港股收盘 vs 今日 Dec1 上午**。

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 现价(Dec1 上午) | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Tencent Holdings 腾讯控股** | 0700.HK | 互联网 / 游戏 / 云 / AI / HKEX | 349.00 | **−2.840%**（vs Nov30 359.20） | **"Tencent Launches Hy3D 3.6 to Advance Professional 3D Asset Generation"**（**Hy3D 3.6，high-poly + PBR textures**，Nov30）；**"Tencent (SEHK:700) Stock May Be Reasonable As AI Costs Rise"**；"Tencent Cloud..."（前序继承）；**"Asian stocks caught between U.S. export controls and China localisation"**；**Nov30 close 359.20 → 今日回吐** | 微信生态 + 游戏 + 广告 + **Tencent Cloud AI + Hy3D 3D 模型**；**今日回吐 vs Nov30 Hy3D 发布**（**推断**）；**前序 Tencent Cloud 合作继承**；**Michael Burry "loads up on JD, Tencent, BYD"**（继承未核实） |
| **Alibaba Group 阿里巴巴** | 9988.HK | 电商 / 云 / AI / HKEX | 86.95 | **−2.303%**（vs Nov30 89.00） | **"Beijing moves to support China's stock market... state-owned funds buy domestic shares"**（政策支持，标题级）；**"Why Is Alibaba... in Focus After Beijing's Market Support?"**；**export controls**；**AI Cloud +53%**（前序继承）；**Capex-led margin pressure**（前序）；**"U.S. Blacklists Its Singapore Unit"**（前序继承）；**ADR BABA Nov30 −1.84% vs 9988 Dec1 −2.303% 分化**；**Nov30 close 89.00 → 今日回吐** | 电商 + AI Cloud + 国家支持 vs 出口管制 + Capex 压制；**双重上市分化**（**推断**）；**AI Cloud 增速为前序记录，今日未重核** |
| **Meituan 美团** | 3690.HK | 本地生活 / 即时零售 / AI / HKEX | 66.30 | **−3.983%**（vs Nov30 69.05） | 今日无已核实公司层面新事件；**"Strategic AI Pivot"**（前序）；**Q3 扭亏 + 营收 +21% vs adjusted profit miss**（前序）；**Cyber Monday/groceries**（链语境）；**Nov30 close 69.05 → 今日回吐** | 即时零售 + AI；**本地生活竞争 + 利润率**；今日回吐（**推断**）；**Q3 为前序记录，今日未重核** |
| **Xiaomi 小米** | 1810.HK | 消费电子 / 智能汽车（小米 SU7 等）/ AI / HKEX | 25.80 | **−3.443%**（vs Nov30 26.72） | **"China's EV Market Is Finally Out of Juice"**：**Xiaomi profit −68% yoy, driven largely by domestic EV sales −20%**（标题+描述级，**未独立核实**；**"Xiaomi last week reported..."**）；**"Xiaomi... UMIADS..."**（前序）；**Xiaomi + Singtel smart living**（前序）；**无已核实个股公告**；**小米 SU7 无独立 ticker**；**ADR XIACY Nov30 −5.938% 分化** | 硬件 + IoT + EV + AI；**EV profit/销量压力**；**今日显著回吐 + ADR/HK 分化**（**推断**不适用于未核实事件）；**小米 SU7 归属 1810.HK** |
| **Baidu 百度** | 9888.HK | 搜索 / AI / 智能云 / HKEX | 63.85 | **+0.157%**（vs Nov30 63.75） | **US Commerce Nov16 AI chip license rule**（**Singapore/Malaysia/Thailand/Indonesia/Brazil + remote access serving China-headquartered firms + 90 days**）；**"Asian stocks caught between U.S. export controls and China localisation"**；**"Which Baidu ETFs Change What Chip News Means For You?"**；**AI Search/Cloud**；**ADR BIDU Nov30 +1.654% vs 9888 +0.157% 分化** | AI 搜索 + 智能云；**出口管制双刃 + 国内 AI 本地化**；**无已核实公司事件**（**推断**）；**双重上市分化** |
| **NetEase 网易** | 9999.HK | 游戏 / 互联网 / HKEX | 165.00 | **−0.782%**（vs Nov30 166.30） | 今日无已核实公司层面新事件；**双重上市**：**ADR NTES Nov30 −1.161% vs 9999 −0.782% 分化**；**游戏出海** | 游戏出海 + 运营；小幅回吐（**推断**）；**双重上市** |
| **Kuaishou 快手** | 1024.HK | 短视频 / 直播 / AI / HKEX | 20.38 | **−2.581%**（vs Nov30 20.92） | **"Kuaishou's Kling launches 8K image model as revenue goes quiet"**（Nov28 标题）；**Kuaishou Q3 weak + record low**（前序继承）；**ZAI/Minimax chip restrictions**（前序继承）；**export controls**；**今日未已核实公司事件** | 短视频 + 电商 + **AI 视频 Kling 8K**；**Q3 偏弱 + 记录低 + 芯片限制担忧**；今日回吐（**推断**）；**8K 标题未扶涨今日** |
| **SMIC 中芯国际** | 0981.HK（A 股 688981.SS） | 晶圆代工 / 半导体 / HKEX | 55.05 | **−1.167%**（vs Nov30 55.70） | **US Commerce Nov16 AI chip license rule** + **China localisation**；**A 股 688981 今日 −3.331% 分化**；**SMIC US ADR `SMIC` 404**；**"Google picks Intel's EMIB-T..."**（非 SMIC，链语境）；**无 SMIC 特定已核实事件** | 国产晶圆龙头；**美国出口管制双刃 + 对华核准（前序）+ 国产替代**；**HK 与 A 股今日分化**（**推断**） |
| **Lenovo 联想** | 0992.HK | PC / 服务器 / AI 基础设施 / HKEX | 18.71 | **−1.733%**（vs Nov30 19.04） | 今日无已核实公司层面新事件；**AI 服务器 + PC**；**Jensen 听证语境** | AI 服务器 + PC；本日回吐（**推断**）；**无已核实事件** |
| **SenseTime 商汤** | 0020.HK | AI 软件 / 大模型 / 计算机视觉 / HKEX | 1.060 | **−4.505%**（vs Nov30 1.110） | 今日无已核实公司层面新事件；**SenseTime 大模型**；**01336/HK 三六零 404；三六零 A 股 +3.608% 分化**（非商汤）；**export controls** | 国产大模型 + CV；**今日显著回吐**；**国产 AI 大模型 + 芯片限制**（**推断**）；**无已核实公司事件** |
| **UBTECH Robotics 优必选** | 9880.HK | 人形机器人 / AI / HKEX | 64.40 | **−2.939%**（vs Nov30 66.35） | 今日无已核实公司层面新事件；**前日 Nov30 +7.08%**（[[synthesis/2026-11-30/investment-daily]]）；**VLA 具身大模型**（继承）；**Ras Al Khaimah MoU**（继承）；**Humanoid Robot Sales +50% / $18M pay**（前序标题级）；**Apple robotics research**（前序标题级） | 机器人 + VLA + 商业化 + 国际 MoU；**前日领涨后今日回吐**（**推断**）；**估值已高**；**未重核** |
| **BYD 比亚迪** | 1211.HK | EV / 电池 / AI / HKEX | 58.75 | **−1.426%**（vs Nov30 59.60） | 今日无已核实公司层面新事件；**A 股 002594 −0.184% / 今日分化**；**Michael Burry... loads up on... BYD**（继承未核实）；**OTC BYDDF/BYDDY 极薄** | EV + 垂直整合；今日回吐；**A/H/ADR 口径差异**（**推断**）；**H/A 同步偏弱** |
| **JD.com 京东** | 9618.HK | 电商 / 云 / 物流 / HKEX | 102.30 | **−3.582%**（vs Nov30 106.10） | **"Michael Burry... Loads Up On JD, Tencent, BYD Stocks"**（继承标题）；**"Burry closes Nasdaq-100 short, portfolio almost entirely long"**（继承标题）；**ADR JD Nov30 −2.742% vs 9618 Dec1 −3.582% 分化** | 自营电商 + 云 + 物流；**双重上市分化**；今日回吐（**推断**）；**Burry 未核实持仓** |
| **Bilibili 哔哩哔哩** | 9626.HK | 视频 / 社区 / 广告 / HKEX | 91.70 | **−2.757%**（vs Nov30 94.30） | **Q3 beat snapped losing streak + record engagement + ad +20%**（前序继承）；**ADR BILI Nov30 −5.0% vs 9626 Dec1 −2.757% 分化**；"Asian equities... ADR rise"继承 | 社区 + 广告 + 内容；**前序 Q3 催化 vs 今日回吐**；**双重上市分化**（**推断**） |
| **Li Auto 理想汽车** *（超出原范围港股口径，补充）* | 2015.HK | EV / EREV / 智能驾驶 / HKEX | 47.00 | **−4.121%**（vs Nov30 49.02） | **Q3 交付 +7.2% + losses 收窄 + weak outlook 被消化**（前序继承）；**ADR LI Nov30 −0.081% vs 2015 Dec1 −4.121% 分化** | 增程 + 纯电；**HK 回吐 vs ADR 持稳分化**（**推断**）；**双重上市** |
| **XPeng 小鹏汽车** *（超出原范围港股口径，补充）* | 9868.HK | EV / 智能驾驶 / 机器人 / HKEX | 34.52 | **−1.708%**（vs Nov30 35.12） | **"XPENG Announces Vehicle Delivery Results for November 2026": Nov deliveries 60,041, +63% yoy, +20% mom, new monthly record, second consecutive month record...**（GLOBE NEWSWIRE，RSS 截断，**细节未抓**）；**2027 Robotaxi + IRON + Physical AI**（继承）；**ADR XPEV Nov30 −4.203% vs 9868 Dec1 −1.708% 分化** | EV + 智驾 + **Physical AI/Robotaxi + 人形机器人**；**Nov 交付纪录 vs 今日价格回吐**（**推断**）；**双重上市** |
| **NIO 蔚来** *（超出原范围港股口径，补充）* | 9866.HK | EV / 智能驾驶 / HKEX | 22.46 | **+0.627%**（vs Nov30 22.32） | **今日 Dec 1 Q3 财报窗口；本环境未抓取发布内容**；**Nov28 "NIO Soars 16%..."**继承；**ADR NIO Nov30 +1.404% vs 9866 +0.627%** | EV；**今日财报为近期催化；数字未获取**（**推断**）；**双重上市** |
| **Robosense 速腾聚创** *（补充，易混淆）* | 2498.HK | 自动驾驶 / LiDAR / 机器人 / HKEX | 13.73 | **−2.624%**（vs Nov30 14.10） | 今日无已核实公司层面新事件；**已核实 `2498.HK`=Robosense 非极氪**；**极氪 HK 未获取**；**LiDAR + 智驾 + 机器人** | LiDAR + 智驾；**不可与极氪 Zeekr 混淆**；**极氪行情未获取**（**推断**） |
| **Zeekr 极氪** *（超出原范围，补充）* | **ZK（NASDAQ，空）** / HK 极氪**未获取** | EV / 智能驾驶 / NASDAQ·HKEX | **未获取** | **未获取** | **ZK 空数据；HK 极氪 404；2498.HK=Robosense 非极氪**（不杜撰） | EV + 智驾；**行情未获取** |

> **港股代码核实（诚实）**：理想 **2015.HK**、小鹏 **9868.HK**、蔚来 **9866.HK**、比亚迪 **1211.HK**、优必选 **9880.HK**、Robosense **2498.HK**；**阿里 9988↔BABA；百度 9888↔BIDU；网易 9999↔NTES；京东 9618↔JD；BILI 9626↔BILI；比亚迪 ADR **BYDDF(OTC 极薄)**↔1211↔002594.SZ↔**BYDDY**；**极氪无可用行情**；**三六零 HK 01336 404**；**SMIC US ADR 404**；**小米 XIACY OTC 极薄**；**小米 SU7 无独立 ticker**。

---

## 5. A 股 — AI 概念 / 算力芯片 / 大模型 / 光模块 / 半导体设备

> 数据：**Dec 1 上午盘快照**（约 CST 11:05–11:10，**非收盘**）vs **Nov 30（周一）收盘**；涨跌=自算；CNY。**中文公司层面公告/中文新闻源受限（websearch cancelled），多为价量 + 推断 + Yahoo 英文标题。** **涨跌停家数/成交额/北向南向未抓取；不杜撰。** **C3.ai 等无对应 A 股；代码已核实。**

### 5.1 AI 概念 / 算力 / 芯片 / 大模型

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Dec1 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Cambricon 寒武纪** | 688256.SS | AI 芯片 / 国产算力 / 科创板(SSE) | 1,082.96 | **−5.418%**（vs Nov30 1,144.99） | **"U.S. Export Controls Create a $70 Billion Opening for Nvidia's Chinese Competitors"**（Nov30 标题）；**US Commerce rule + China localisation**；**今日回吐**（vs Nov30 收 1,144.99，今日 −5.4%）；**公司事件未单独核实**；**国产算力** | 国产 AI 训练/推理芯片龙头；**出口管制双刃 + 国产替代**；**Nov30 收高→今日回吐**（**推断**） |
| **Hygon Information Technology 海光信息** | 688041.SS | CPU/DCU / 国产算力 / 科创板(SSE) | 197.90 | **−0.901%**（vs Nov30 199.70） | 今日无已核实公司层面新事件；**国产算力**；**相对抗跌** | x86 国产 + DCU；算力链核心；**分化中相对强**（**推断**） |
| **Dawning Information 中科曙光** | 603019.SS | 服务器 / 算力基础设施 / SSE | 78.88 | **−1.066%**（vs Nov30 79.73） | 今日无已核实公司层面新事件；**国产服务器 + 存储 + 算力** | 国产服务器 + 存储 + 算力；小幅回吐（**推断**） |
| **iFLYTEK 科大讯飞** | 002230.SZ | 大模型 / AI 应用 / 语音 / SZSE | 36.39 | **−0.736%**（vs Nov30 36.66） | **国产大模型（科大讯飞星火等，未重核）**；**今日 no new title**；**AI 教育/办公/政企** | 国产大模型 + 应用；本日小幅回吐（**推断**） |
| **360 三六零** | 601360.SS | 大模型 / 网络安全 / AI / SSE | 8.04 | **+3.608%**（vs Nov30 7.76） | **360 智脑**；**HK 01336 404**；**三六零 A 股 vs 港股/商汤分化**；**今日 no new title**；**网络安全 + AI** | 国产大模型 + 安全；**今日偏强 +3.61%**（**推断**）；**HK 口径未获取** |
| **SMIC 中芯国际（A 股）** | 688981.SS | 晶圆代工 / 半导体 / 科创板(SSE) | 131.16 | **−3.331%**（vs Nov30 135.68） | **HK 0981 −1.167% 分化**；**US Commerce rule + China localisation**；**国产晶圆**；**SMIC US ADR 404** | 国产晶圆；**与 HK 今日分化 + 出口管制双刃 + 国产替代**（**推断**） |
| **Inspur Electronic 浪潮信息** *（补充）* | 000977.SZ | 服务器 / 算力 / AI / SZSE | 49.35 | **−0.824%**（vs Nov30 49.76） | 今日无已核实公司层面新事件；**AI 服务器 + 国产算力** | AI 服务器 + 国产算力；小幅回吐（**推断**）；**超出原范围补充** |
| **Hikvision 海康威视** *（补充）* | 002415.SZ | CV / 安防 / 机器人 / SZSE | 34.19 | **−0.175%**（vs Nov30 34.25） | 今日无已核实公司层面新事件；**CV + AIoT + 机器人** | CV + AIoT；温和回吐（**推断**）；**超出原范围补充** |
| **Montage Technology 智路芯片** *（补充）* | 688008.SS | 存储 / DRAM / 科创板(SSE) | 153.88 | **−0.104%**（vs Nov30 154.04） | 今日无已核实公司层面新事件；**国产存储** | 国产存储；温和（**推断**）；**超出原范围补充** |

### 5.2 光模块 / 通信

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Dec1 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Zhongji Innolight 中际旭创** | 300308.SZ | 光模块 / AI 数据中心 / SZSE(ChiNext) | 505.03 | **−5.103%**（vs Nov30 532.19） | **今日回吐**（vs Nov30 收 532.19，今日 −5.1%）；**光模块龙头**；**"Alphabet...2 AI infrastructure picks after Amazon's $220B cloud spending plan"**链语境；**公司事件未单独核实**；**AI 算力网络** | 光模块龙头；AI 算力网络；**Nov30 收高→今日回吐 + 订单未披露**（**推断**） |
| **Eoptolink 新易盛** | 300502.SZ | 光模块 / AI 数据中心 / SZSE(ChiNext) | 226.41 | **−5.819%**（vs Nov30 240.40） | **今日回吐**；**高速光模块**；**同链分化**；**公司事件未单独核实** | 高速光模块；**同链回吐**（**推断**） |

### 5.3 半导体设备 / 材料

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Dec1 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **NAURA Technology 北方华创** | 002371.SZ | 半导体设备 / SZSE(ChiNext) | 568.69 | **−1.970%**（vs Nov30 580.12） | 今日无已核实公司层面新事件；**国产设备龙头**；**Nov30 强 → 今日回吐**；**国产替代** | 国产设备龙头；今日回吐但相对光模块**相对强**（**推断**）；**公司事件未单独核实** |
| **Advanced Micro-Fabrication Equipment 中微公司** | 688012.SS | 半导体设备 / 科创板(SSE) | 279.07 | **−2.430%**（vs Nov30 286.02） | 今日无已核实公司层面新事件；**刻蚀/薄膜设备**；**国产替代** | 刻蚀/薄膜设备；国产替代；本日回吐（**推断**） |

---

## 6. 中概股（China ADRs / 中国概念股）

> **数据：美股 Nov 30 收盘（ADR，vs Nov 27）** + **今日 Dec 1 上午 HK 对应口径**（见 §4，**vs Nov 30**）。涨跌=自算。**ADR 与 H/A 口径不同日，常分化；不杜撰公司事件。** 美元 ADR。**（本节 ADR 均为 Nov 30 收盘，不是今日 Dec 1 收盘；美股 Dec 1 未开盘。）**

| 公司（中英文） | ADR 代码 / HK-A 对照 | 板块 / 交易所 | Nov30 收 | 涨跌幅(Nov30) | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Alibaba Group 阿里巴巴** | BABA / 9988.HK | 电商 / 云 / AI / NYSE·HKEX | 88.03 | **−1.840%**（vs Nov27 89.68） | 见 §4：**Beijing market support**、**export controls**、**AI Cloud +53%**（前序）、**Capex 压制**、**Singapore 单位黑名单**（前序）；**ADR Nov30 −1.84% vs 9988 Dec1 −2.303%** | 双重上市；云 AI + 国家支持 vs 出口管制（**推断**）；**AI Cloud 为前序记录** |
| **PDD Holdings 拼多多** | PDD | 电商 / Temu / NASDAQ | 88.16 | **−0.305%**（vs 88.43） | **"Bernstein... 'vote for defensive growth'"**（前序）；**Operating Profit +25% on Flat Revenue**（前序标题）；**Cyber Monday/Temu**；今日 no new title | 低成本运营 + Temu；防御增长（**推断**）；**前序催化今日未重核** |
| **JD.com 京东** | JD / 9618.HK | 电商 / 云 / 物流 / NASDAQ·HKEX | 26.60 | **−2.742%**（vs 27.35） | **Michael Burry "loads up on JD..."**（标题）；**Burry... closes Nasdaq-100 short, almost entirely long**（标题）；**今日 9618 −3.582% 分化**；**Cyber Monday + teamsters** | 自营 + 云 + 物流；**双重上市分化**（**推断**）；**Burry 未核实** |
| **Baidu 百度** | BIDU / 9888.HK | 搜索 / AI / 智能云 / NASDAQ·HKEX | 64.54 | **+1.654%**（vs 63.49） | **US Commerce rule + China localisation**（见 §4）；**AI Search/Cloud**；**ADR Nov30 +1.654% vs 9888 Dec1 +0.157%** | AI + 云；**出口管制 + 本地化**（**推断**）；**双重上市分化** |
| **NetEase 网易** | NTES / 9999.HK | 游戏 / 互联网 / NASDAQ·HKEX | 105.61 | **−1.161%**（vs 106.85） | **今日 9999 −0.782% 分化**；公司层面未核实；**游戏出海** | 游戏出海；**双重上市**（**推断**） |
| **KE Holdings 贝壳** | BEKE | 居住服务 / 房产交易 / NYSE | 18.20 | **−1.940%**（vs 18.56） | 今日无已核实公司层面新事件；**房产 + 家装 + AI** | 房产 + 家装 + AI；今日回吐（**推断**） |
| **Trip.com 携程** | TCOM | 旅游 / 在线预订 / NASDAQ | 41.24 | **+1.352%**（vs 40.69） | 今日无已核实公司层面新事件；**旅游龙头** | 旅游龙头；今日小涨（**推断**） |
| **Full Truck Alliance 满帮** | YMM | 货运撮合 / NYSE | 9.19 | **+0.768%**（vs 9.12） | 今日无已核实公司层面新事件；**货运平台** | 货运平台；今日微涨（**推断**） |
| **Vipshop 唯品会** | VIPS | 折扣电商 / NYSE | 12.66 | **−3.945%**（vs 13.18） | 今日无已核实公司层面新事件；**Cyber Monday 折扣电商语境** | 折扣电商；今日回吐（**推断**） |
| **Kanzhun BOSS直聘** | BZ | 招聘 / HR / NASDAQ | 14.085 | **−7.579%**（vs 15.24） | 今日无已核实公司层面新事件；**在线招聘**；**AI 招聘工具（推断）**；**今日显著回吐** | 在线招聘；**AI 招聘**（**推断**）；**今日显著回吐** |
| **RLX Technology 雾芯科技** | RLX | 智能硬件 / 电子烟·AI 穿戴 / NASDAQ | 1.60 | **−1.235%**（vs 1.62） | 今日无已核实公司层面新事件；**"RLX Technology (RLX) Could Be 37% Undervalued..."**（前序标题）；**智能硬件** | 智能硬件；小幅回吐（**推断**） |
| **Tencent Music 腾讯音乐** | TME | 音乐 / 音频 / NASDAQ | 10.26 | **+1.584%**（vs 10.10） | 今日无已核实公司层面新事件；**Q3 财报窗口口径未核实**；**音乐 + 社交音频** | 音乐 + 社交音频；今日小涨（**推断**）；**财报未获取** |
| **Bilibili 哔哩哔哩** | BILI / 9626.HK | 视频 / 社区 / 广告 / NASDAQ·HKEX | 11.59 | **−5.000%**（vs 12.20） | **前序 Q3 beat + ad +20%**继承；**今日 9626 −2.757% 分化**；**ADR 双重上市今日分化** | 社区 + 广告；**双重上市分化**（**推断**）；**前序 Q3 今日未重核** |
| **Li Auto 理想汽车** | LI / 2015.HK | EV / EREV / 智能驾驶 / NASDAQ·HKEX | 12.41 | **−0.081%**（vs 12.42） | **Q3 交付 +7.2% + losses 收窄 + weak outlook**（前序）；**今日 2015 −4.121% 分化** | 增程 + 纯电；**ADR 持稳 vs HK 回吐分化**（**推断**）；**Q3 为前序记录** |
| **XPeng 小鹏汽车** | XPEV / 9868.HK | EV / 智能驾驶 / 机器人 / NASDAQ·HKEX | 8.89 | **−4.203%**（vs 9.28） | **Nov 交付 60,041 +63%/+20% 纪录**（GLOBE NEWSWIRE，RSS 截断）；**2027 Robotaxi + IRON + Physical AI**（继承）；**今日 9868 −1.708% 分化** | EV + 智驾 + **Physical AI/Robotaxi + 人形机器人**；**交付利好 vs 价格回吐 + 分化**（**推断**） |
| **NIO 蔚来** | NIO / 9866.HK | EV / 智能驾驶 / NASDAQ·HKEX | 2.89 | **+1.404%**（vs 2.85） | **今日 Dec 1 Q3 财报窗口；本环境未抓取发布内容**；**Nov28 "NIO Soars 16%..."**继承；**今日 9866 +0.627%** | EV；**今日财报为近期催化；数字未获取**（**推断**）；**双重上市** |
| **Zeekr 极氪** | **ZK（NASDAQ，空）** / HK 极氪**未获取** | EV / 智能驾驶 / NASDAQ·HKEX | **未获取** | **未获取** | **ZK 空数据；HK 极氪 404；2498.HK=Robosense 非极氪**（不杜撰） | EV + 智驾；**行情未获取** |
| **Tesla 特斯拉** *（见 §2/§7，列此便于对照）* | TSLA（NASDAQ；小米 1810 不同） | EV / AI / 机器人 / NASDAQ | 413.73 | **+3.433%** | **SpaceX-Tesla 合并**（见 §2）；**Robotaxi/Optimus**（继承） | EV + AI + 机器人 + 合并；波动大（**推断**） |

> **港股代码核实（诚实）**：阿里 **9988↔BABA**；百度 **9888↔BIDU**；网易 **9999↔NTES**；京东 **9618↔JD**；BILI **9626↔BILI**；理想 **2015↔LI**；小鹏 **9868↔XPEV**；蔚来 **9866↔NIO**；比亚迪 **1211↔BYDDF/BYDDY↔002594.SZ**；**极氪无可用行情**；**三六零 HK 01336 404**；**小米 XIACY 极薄**。

---

## 7. 中概新能源 / 电动汽车 + 新能源

> **数据：美股 Nov 30（ADR vs Nov27）+ 港股/A 股 Dec1 上午 vs Nov30。** 涨跌=自算。**不杜撰公司事件；多为价量 + 推断 + 标题级。** 注意 **ADR（Nov30 vs Nov27）与 HK/A（Dec1 vs Nov30）口径不同。**

### 7.1 特斯拉 / 比亚迪 / 双重上市 EV

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 最新 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Tesla 特斯拉** | TSLA（NASDAQ；小米 1810 不同） | EV / AI / 机器人 / NASDAQ | 413.73（Nov30） | **+3.433%** | **SpaceX-Tesla 合并**（见 §2；all-stock; CLSA 4:1 +35%; ~$3.5T; before year-end/soon after; Ives/Gerber; Burry no part; Musk "far from certain"；**未经公司公告核实**）；**Tesla Optimus + Robotaxi/FSD**（继承）；**"Tesla makes surprising move beyond electric cars"**；**Bitcoin −98%** | EV + AI + 机器人 + 合并；波动大（**推断**）；**SPCX 未抓取** |
| **BYD 比亚迪** | 002594.SZ / 1211.HK / BYDDF(OTC)/BYDDY(OTC) | EV / 电池 / HKEX·SZSE·OTC | **A Dec1 75.84 / HK Dec1 58.75 / US OTC 7.55(Nov30，极薄)** | **A −0.184%(vs Nov30 75.98) / HK −1.426%(vs 59.60) / OTC −0.527%(Nov30 vs Nov27 7.59，极薄)** | 今日无已核实公司层面新事件；**Michael Burry... loads up on... BYD**（标题未核实）；**OTC BYDDF/BYDDY 极薄**；**四口径差异** | 垂直整合 + 全球化；**多口径差异 + OTC 极薄**（**推断**）；**无已核实事件** |
| **理想汽车 Li Auto** | LI / 2015.HK | EREV / EV / NASDAQ·HKEX | LI Nov30 12.41 / HK Dec1 47.00 | **LI −0.081% / HK −4.121%** | **Q3 交付 +7.2% + losses 收窄 + weak outlook**（前序）；**双重上市分化** | 增程 + 纯电；Q3 交付（**推断**）；**ADR vs HK 分化** |
| **XPeng 小鹏** | XPEV / 9868.HK | EV / 智驾 / 机器人 / NASDAQ·HKEX | XPEV Nov30 8.89 / HK Dec1 34.52 | **XPEV −4.203% / HK −1.708%** | **Nov 交付 60,041 +63%/+20% 纪录**；**2027 Robotaxi + IRON + Physical AI**；**双重上市分化** | EV + 智驾 + 机器人；**交付利好 vs 价格回吐**（**推断**）；**细节 RSS 截断未抓** |
| **NIO 蔚来** | NIO / 9866.HK | EV / NASDAQ·HKEX | NIO Nov30 2.89 / HK Dec1 22.46 | **NIO +1.404% / HK +0.627%** | **今日 Dec 1 Q3 财报；本环境未抓取发布内容**；**Nov28 "NIO Soars 16%..."**继承；**双重上市** | EV；**今日财报催化；数字未获取**（**推断**） |
| **极氪 Zeekr** | ZK / HK 未获取 | EV / 智驾 / NASDAQ·HKEX | **未获取** | **未获取** | **ZK 空；HK 404；2498=Robosense 非极氪** | EV + 智驾；**行情未获取** |
| **小米 SU7 / 小米** | 1810.HK（Xiaomi；无独立 SU7 ticker） | EV（小米 SU7）+ 消费电子 / AI / HKEX | 25.80（Dec1） | **−3.443%**（vs Nov30 26.72） | 见 §4：**Xiaomi profit −68% yoy / domestic EV sales −20%**（标题级未核实）；**无独立 SU7 ticker**；**ADR XIACY Nov30 −5.938% 分化** | 汽车 + 生态；**EV profit/销量压力**；**双重上市分化**（**推断**） |
| **Xiaomi ADR** | XIACY（OTC，薄） | EV + 消费电子 / OTC | 16.79（Nov30） | **−5.938%(Nov30 vs Nov27 17.85)** | **今日 1810 −3.443% 分化**；**OTC 极薄** | 双重上市；**分化 + OTC 薄**（**推断**） |

### 7.2 宁德时代 / 阳光电源 / 隆基绿能 / 新能源链

| 公司（中英文） | 股票代码 | 板块 / 交易所 | Dec1 上午 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Contemporary Amperex Technology 宁德时代** | 300750.SZ | 动力电池 / 储能 / SZSE(ChiNext) | 218.90 | **+0.046%**（vs Nov30 218.80） | 今日无已核实公司层面新事件；**全球电池龙头 + 储能**；**Nov30 → 今日持平** | 全球电池龙头；本日温和（**推断**） |
| **Sungrow Power Supply 阳光电源** | 300274.SZ | 逆变器 / 储能 / 新能源 / SZSE(ChiNext) | 76.76 | **−1.299%**（vs Nov30 77.77） | 今日无已核实公司层面新事件；**逆变器 + 储能**；**Nov30 → 今日回吐** | 逆变器 + 储能；本日回吐（**推断**） |
| **LONGi Green Energy 隆基绿能** | 601012.SS | 光伏 / SSE | 10.94 | **−0.455%**（vs Nov30 10.99） | 今日无已核实公司层面新事件；**光伏龙头** | 光伏龙头；小幅回吐（**推断**） |
| **BYD 比亚迪** *（见 7.1）* | 002594.SZ | EV / 电池 / SZSE | 75.84 | **−0.184%**（vs 75.98） | 见 7.1；**新能源 + EV** | EV + 垂直整合 + 电池；**新能源链**（**推断**） |

---

## 8. AI 热点主题（AI Hotspots）

> 以下主题均来自**已抓取事件（RSS 逐字标题/描述）+ 本 wiki 既有记录**；未核实项显式标注。**"今日"=Dec 1 上午；美股多为 Nov 30 收盘 + 今日催化。** 详见 §1 头条与 §3/§4/§5/§6/§7。**新模型/技术报告详见姐妹条目 [[synthesis/2026-12-01/tech-report-digest]] / [[synthesis/2026-12-01/arxiv-daily]] / [[synthesis/2026-12-01/arxiv-paper-check]] / [[synthesis/2026-12-01/arxiv-ai-search]] / [[synthesis/2026-12-01/conference-digest]]**（本环境已生成，**非本次重抓**，仅作背景引用）。

### 8.1 新模型发布（New model releases）
- **今日（Dec 1）本环境未核实到新的"大模型发布"价格级事件**；**模型/技术报告侧姐妹 digest** [[synthesis/2026-12-01/tech-report-digest]]（**今日已生成**，非本次重抓；**Mistral Multimodal Embed/Clipstral** 等前序记录见该条目）。
- **国产大模型**：**Tencent Hy3D 3.6**（**3D 资产生成，high-poly + PBR**，Nov30，今日新增已核实标题）；**Kuaishou Kling 8K image model**（Nov28 标题）；**SenseTime 大模型**（继承）；**iFLYTEK 星火** + **360 智脑** + **Baidu AI Search/Cloud**（今日未重核）；**"国产大模型"**芯片本地化语境。
- **Meta Muse agent**（AI shopping，见 §2）；**Amazon AI chips**；**Apple Siri AI + CNN/BBC/AP**；**Anthropic ANT IPO/股价**（新闻级，**非请求标的，行情未抓取**）。
- **CV/机器人大模型**：**VLA 具身大模型**；**XPENG Physical AI**；**UBTECH VLA**；**Robosense LiDAR**。

### 8.2 AI 资本开支 / 财报（AI capex & earnings）
- **大涨后"profitability"关**：RSS 描述原文 "concerns about profitability following an investment drive that pumped eye-watering amounts of cash into the AI buildout"（继承 [[synthesis/2026-11-30/investment-daily]]，**今日 RSS 仍见 "last day of a brutal November / worst November since 2008" 语境，但我们自算 Nov30 收盘为上涨，未混淆**）。
- **NVIDIA**：**今日 Congressional testimony**；**Burry "40% drop in AI chip rental prices"**；**Broadcom top-pick 升级**；**gaming GPU 供应削减**；**export rule**；**$500B 融资叙事**（前序继承，今日未重核）；**NVIDIA 1-GW DC ~$50B revenue/yr**。
- **MRVL**：**今日 Dec 1 Q3 财报；数字未抓取**；Nov30 +3.124%；**6 big funds sold**；**+57.5% ytd**（标题级）。
- **NIO**：**今日 Dec 1 Q3；数字未抓取**；**Nov28 16% rally**；**XPENG Nov 交付 +63% + Li Auto Q3 +7.2%**。
- **CRM**：**Dec 2 Q3 财报**；**Agentforce**；**AI 流量 +123% + shoppers +20%**；**$11B M&A +$1.1B ARR**；**7 big funds sold**；**IV 58.27%/IVP 96%**；**今日 -2.346%**；**财报数字 Dec2 未获取**。
- **SNOW**：**Q3 增长加速 + 上调全年指引**（前序 + 推断）+ 今日 +5.4%；**Nov30 本次 RSS 未重抓**。
- **AVGO**：**Dec 9 Q4 财报** + **Morgan Stanley top pick $505**；Nov30 +3.829%。
- **ORCL**：**fiscal Q2 closed Nov30; December results**；**$664B AI backlog**；**Capex + 信用**；+3.09%；**冲突标注**；**财报未获取**。
- **CRWV/NBIS**：见 8.4；**Nasdaq-100**；**CRWV +8.63% / NBIS +6.562%**。
- **SMIC / 国产算力 / 光模块 / 半导体设备**：今日回吐分化；**出口管制 + 国产替代**。
- **Palantir**：**前日波兰防务** + 今日 -2.196% + **"2 More Bullish Calls"**；**估值**。
- **Anthropic ANT**：**IPO/股价新闻**；**"OpenAI and Anthropic hit the brakes"**；**未抓取行情**。

### 8.3 数据中心（Data centers）
- **AI 数据中心 Capex 主线** + **大涨后盈利关**（见 8.2）。
- **CoreWeave $4.3B GPU loan**（见 8.4）；**NVIDIA 1-GW ~$50B revenue/yr**；**CRWV ~$11-12B/yr**；**ORCL $664B backlog**；**Amazon AWS $220B capex / Trainium $225B**；**Microsoft AI tie-up**；**Canada data center boom + rules**；**Bloom Energy "huge SpaceX AI data center order"**；**SpaceX AI unit... "CoreWeave with rockets"**（继承）。
- **电力/电网关联（行业语境）**："Bloom Energy Rose... Oracle number"（Bloom Energy + ORCL，标题级）；**AI DC 电力**。
- **出口管制**：**U.S. Commerce Nov16 rule**（Singapore/Malaysia/Thailand/Indonesia/Brazil + remote access serving China-headquartered firms + 90 days；标题级未读全文）；**China localisation**；**"U.S. Export Controls Create a $70 Billion Opening for Nvidia's Chinese Competitors"**；**Huawei**。
- **A 股国产算力/光模块/半导体设备**（寒武纪/海光/中科曙光/中际旭创/新易盛/北方华创/中微/中芯A；今日回吐分化；**区分美股算力租赁 vs A 股算力产业链**）；**港股 SMIC 中芯 0981**。

### 8.4 算力租赁（GPU cloud / AI infrastructure）
- **CoreWeave（CRWV）**：**$4.3B six-year TLB leveraged loan tied to Meta**（**Morgan Stanley-led**；**S+325, 0% floor + OID**；**commitments due Dec 3 5pm ET**；**GPU-backed; investment-grade despite junk rating**；**"sends a warning to AI stock investors"**）；**CDS ~18% bond yield**；**Eisman**；**Nasdaq-100 淘汰风险**；**Fed Goolsbee "opaque AI financing"**；Nov30 +8.63%；**推断**；**细节标题级未读全文**。
- **Nebius（NBIS）**：**Nasdaq-100 入选（CoreWeave may exit）**；**revenue +571% yoy**；**swung to positive net income**；**$13B 2027 @ $26B**；**Nvidia-neocloud disclose customer demand**；Nov30 +6.562%；**数字标题级未独立核实**。
- **Nvidia-Backed Neoclouds**；**SpaceX "CoreWeave with rockets"**（继承）；**Alibaba AI Cloud +53%**（前序）；**Tencent Cloud**；**SMIC/光模块/算力 A 股**；**区分 GPU cloud vs 产业链**。
- **AI chip rental prices**：**Michael Burry "40% drop in AI chip rental prices"**（Dec1 标题级；**与算力租赁股 +Nov30 收益并存的风险口径**）；**AI chip rental... ORCL backlog conversion**。

### 8.5 自动驾驶（Autonomous driving）
- **Tesla**：**SpaceX-Tesla 合并**；FSD/Robotaxi；**Optimus**；**"surprising move beyond electric cars"**；**Burry no part**。
- **XPeng**：**Nov 交付 60,041 +63%/+20%**；**2027 Robotaxi launch + mass production + Global Physical AI + IRON**；**Physical AI company**。
- **NIO**：**今日 Dec 1 Q3；数字未抓取**；**Nov28 16% rally**；HK/ADR。
- **Li Auto**：Q3 交付 +7.2% + losses 收窄。
- **Zeekr 极氪**：**行情未获取**；**Robosense `2498.HK`（LiDAR）非极氪**；Robosense −2.624%。
- **Robosense**：LiDAR + 智驾 + 机器人；**Hikvision CV**；**not 极氪**。
- **"China's EV Market Is Finally Out of Juice"**（Xiaomi profit −68% / domestic EV −20%，标题级）。

### 8.6 机器人（Robotics）
- **UBTECH 优必选 9880**：今日 **−2.939%**（前日 Nov30 +7.08%）；**Humanoid Robot Sales +50% / $18M pay**（前序标题级）；**Ras Al Khaimah MoU**；**VLA 具身大模型**；**估值已高**；**今日未已核实事件**。
- **XPeng IRON**：**2027 mass production**；**Physical AI**；**Nov 交付纪录**。
- **Tesla Optimus**：继承；**SpaceX-Tesla**。
- **Apple robotics research**（前序标题级；**"Chinese robotics stock surge on Apple robotics research"**继承）；**not 已核实 Apple 具体动作**。
- **Meta Muse agent**；**Robosense `2498.HK`** LiDAR；**Hikvision CV**；**Xiaomi IoT/smart living**；**not 极氪**。
- **Anthropic**；**Bloom Energy**（数据中心能源，见 8.3）。

### 8.7 AI 应用（AI applications）
- **Palantir**：**前日 Poland defense software agreement** + 今日 -2.196% + **"2 More Bullish Calls"** + **估值/膨胀/簿涨放缓**（标题级）；defense + enterprise AI；government。
- **Salesforce / Snowflake**：CRM + **Agentforce** + 云数据；**Dec 2 / 今日+前序财报**；**Snowflake 指引**；**AI 流量 +123%**。
- **Tencent**：**Tencent Cloud** AI + **Hy3D 3.6** + palm recognition senior care + connected payments + Tec-Do（前序）。
- **Meituan Strategic AI Pivot**；**Alibaba AI Cloud +53%**（前序）；**Xiaomi smart living**；**Kuaishou Kling 8K**；**Meta Muse**；**Apple Siri AI**。
- **国产大模型**：**iFLYTEK 星火** + **360 智脑** + **Baidu AI Search/Cloud** + **SenseTime 大模型** + **SMIC/芯片**；**今日未重核个股公告**。
- **Oracle Cloud**；**Microsoft AI**；**Amazon AWS/Trainium + Meta Muse shopping**；**Anthropic ANT**。
- **Cyber Monday / Cybersecurity**（**Michael Burry short PANW/CRWD**；**"Tech Outages Are Disrupting Shoppers"**；**Cybersecurity**；**Sandisk**继承；**not 已核实**）。

### 8.8 今日催化日程（已核实标题，非日程核实）
- **NVIDIA 黄仁勋 Congressional testimony（Dec 1）**："Set To Testify Tuesday"；**具体时间/内容未获取**。
- **Marvell Q3 财报（Dec 1）**："Marvell's Report Day"；**数字未抓取**。
- **NIO Q3 财报（Dec 1）**：**数字未抓取**。
- **美国非农就业报告（Nov 30 8:30 ET）**：**数字本环境未抓取**；**美股 Nov30 收盘 +0.647%~+1.449%**。
- **Salesforce Q3 财报（Dec 2）**："Mark Your Calendars for December 2"；**数字未获取**。
- **Broadcom Q4 财报（Dec 9）**："December 9 Results"；**数字未获取**。
- **Oracle December results**：fiscal Q2 closed Nov30；**"December results set to test AI backlog conversion and funding"**；**日期/数字未获取**。
- **CoreWeave loan commitments due（Dec 3 5pm ET）**：**标题级**；**细节未读全文**。
- **XPENG Nov 交付（Nov30 发布）**：**60,041 +63%/+20%**（已核实标题+描述；**RSS 截断，细节未抓**）。
- **US Commerce Nov16 rule（AI chip exports）**：**标题级；未读全文**。
- **SpaceX-Tesla 合并**：**进行中传闻；细节未核实**。

---

## 9. 数据来源与缺失清单（Sources & Gaps）

### 9.1 已抓取来源（本环境直连，逐字标题/数字；未二次核实；无独立交叉核验）
1. **Yahoo Finance chart API** `https://query1.finance.yahoo.com/v8/finance/chart/{sym}?interval=1d&range=15d` —— 日线 OHLCV + meta；涨跌以**相邻收盘自算 `changePctCalc`**为主；**盘中 bar≠收盘**；**口径矛盾已标注**；**美股 Dec1 未开盘、港股/A 股 Dec1 盘中**；**部分指数仅单根 bar → meta 口径**；**港股/A 股快照约 Dec1 11:05–11:10 CST/HKT；美股=Nov30 收盘**。指数 `^GSPC ^IXIC ^DJI ^RUT ^VIX ^HSI 000001.SS 399001.SZ 399006.SZ 000688.SS 000300.SS 3033.HK`；美股 Mag7 + `PLTR AMD AVGO TSM CRM ORCL SNOW C3AI CRWV NBIS MRVL SMCI SOXX`；HK `0700 9988 3690 1810 9888 9999 1024 0981 0992 0020 9880 2498 1211 9618 9626 2015 9868 9866 01336`；A 股 `688256 688041 603019 300308 300502 002371 688012 002230 601360 002594 300750 300274 601012 688981 000977 002415 688008`；ADR `BABA PDD JD BIDU NTES BEKE TCOM YMM VIPS BZ RLX TME BILI LI XPEV NIO ZK BYDDF BYDDY XIACY TSLA`。
2. **Yahoo Finance RSS** `https://feeds.finance.yahoo.com/rss/2.0/headline?s={sym}` —— 事件**逐字标题 + 描述（部分截断）**；pubDate；**未二次核实、未读全文**；**RSS 与最终收盘口径可能不一致，冲突已标注**。
3. **本 wiki 既有条目（背景引用，非本日重核）**：[[synthesis/2026-11-30/investment-daily]]、[[synthesis/2026-12-01/tech-report-digest]]、[[synthesis/2026-12-01/arxiv-daily]]、[[synthesis/2026-12-01/arxiv-paper-check]]、[[synthesis/2026-12-01/arxiv-ai-search]]、[[synthesis/2026-12-01/conference-digest]]。
4. **本环境**：`websearch` 本次 **cancelled/不可用**；`webfetch`/`curl` 直连可用；**Yahoo 个别 404 / connection reset 重试**；**中文个股公告/中文新闻源不可用**。

### 9.2 未获取 / 未核实（显式不杜撰）
- **美股 Dec 1 当日 bar / 盘前期货数值 / 盘后**（快照时点美东 Nov30 晚；Dec1 9:30 ET 未开盘）；**今日非农数字**。
- **NVIDIA 听证内容/时间细节**；**Marvell Q3 财报数字**；**NIO Q3 财报数字**；**Salesforce Dec2 数字**；**Broadcom Dec9 数字**；**Oracle December results**；**CRM IV 等期权数据仅标题级**。
- **港股/A 股最终收盘**（Dec1 上午盘快照；**盘中≠终值**）；**涨跌停家数 / 成交额 / 北向南向 / 两融 / ETF 流量 / 盘口**；**中文公司公告 / 中文新闻**。
- **C3.ai（C3AI）** 404；**极氪 ZK 空 + HK 404 + 2498=Robosense 非极氪**；**BYDDF/BYDDY 极薄**；**SMIC US ADR 404**；**三六零 HK 01336 404**；**XIACY 极薄**；**SPCX 行情未抓取**；**3033.HK 名称未独立核实**。
- **Anthropic ANT 行情/上市场所**；**SpaceX-Tesla 合并细节**；**Michael Burry 持仓**；**US Commerce 规则全文**；**XPENG Nov 交付 RSS 截断后细节**；**Xiaomi profit/EV 数据标题级**；**各前序记录（如 AI Cloud +53%、TSMC A14、Kling 8K、Hy3D 等）今日未重核**。
- **投资逻辑分析均为基于已抓取价量 + 已引用标题/描述的归纳，标注（推断），非投资建议。本报告不构成任何投资建议。**

---

*数据快照：本环境时钟 2026-12-01T03:09Z（约 Dec 1 11:09 CST/HKT / Nov 30 22:09 ET）；美股=Nov 30 收盘；港股/A 股=Dec 1 上午盘快照（非收盘）。来源：Yahoo Finance chart API + Yahoo Finance RSS（直连，逐字引用，未二次核实）+ 本 wiki 既有条目。`websearch` 不可用。不构成投资建议。*
