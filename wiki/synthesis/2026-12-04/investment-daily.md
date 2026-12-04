---
title: 投资热点日报 — 美股/港股/A 股/中概股/中概新能源/AI（2026-12-04）
type: synthesis
created: 2026-12-04
updated: 2026-12-04
sources:
  - Yahoo Finance Chart API (query1.finance.yahoo.com/v8/finance/chart)
  - Yahoo Finance RSS (feeds.finance.yahoo.com/rss/2.0/headline)
  - Sina Finance roll API (feed.mix.sina.com.cn/api/roll/get)
  - Reuters / Investing.com / TheStreet / Motley Fool via Yahoo Finance RSS
tags: [investment-daily, us-stocks, hk-stocks, a-shares, adr, china-concept, ev, new-energy, ai, semiconductor, nvidia, tencent, alibaba, byd, cambricon, hygon, innolight, eoptolink, naura, amec, smic, robotics, autonomous-driving, daily-digest]
---

# 投资热点日报 — 美股 / 港股 / A 股 / 中概股 / 中概新能源 / AI（2026-12-04）

> **不构成投资建议。** 本报告基于公开网页快照与新闻标题，未做全文审计、未独立复现业绩、未取得机构授权数据。数据截止时间以各源页面为准。

## 数据基准与口径

- **报告日期**：2026-12-04（环境日期 Fri Dec 04 2026；新浪快讯时间戳 `Fri Dec 04 10:53:38 +0800 2026`）。
- **websearch 状态**：本环境 `websearch` 返回 `Web search cancelled`；改用 `webfetch` / HTTPS + **Yahoo Finance Chart API** `https://query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=1d&range=5d` + **Yahoo Finance RSS** + **新浪财经 roll API** `https://feed.mix.sina.com.cn/api/roll/get?pageid=153&lid=2516...`。本报告不谎称 websearch 可用。
- **美股**：Yahoo 页面显示 **U.S. markets closed**，`At close: December 3 at 4:00:00 PM EST`；因此美股个股涨跌幅以 **2026-12-03 收盘**为基准，Dec4 隔夜/期货仅在来源明确时单列，**非 Dec4 收盘**。指数：S&P 500 7,405.98 (+0.06%)；NASDAQ Composite 24,773.02 (+0.34%)。Dec4 隔夜期货快照（Yahoo NVDA 页面）：S&P Futures 7,362.75 (−0.71%)；Dow Futures 51,091.00 (−0.29%)；Nasdaq Futures 27,279.25 (−1.36%)；Russell 2000 Futures 2,775.90 (−0.24%)；VIX 18.46 (+0.44%)。Jobs data due / Fed rate-hike risk 被多家源标注，但本报告不独立核实宏观数据。
- **港股**：Yahoo Chart API 快照，**非收盘保证**；恒生指数 22,475.83 (−0.27%)；恒生中国企业指数 7,506.53 (−0.34%)。
- **A 股**：Yahoo Chart API 快照，**非收盘保证**；上证综指 3,648.11 (−0.43%)；深证成指 10,987.66 (−0.43%)；创业板指 2,453.27 (−0.46%)；科创50 1,382.42 (−0.06%)。A 股代码用 `.SH/.SZ`，数据接口用 Yahoo `.SS/.SZ`。
- **中概股**：美团 ADR 与港股双重代码分开列示；**BYD 不用 NYSE `BYD`**（`BYD` 为 Boyd Gaming）；比亚迪只列 `002594.SZ / 1211.HK / BYDDF / BYDDY`；**`BYDDF` / `BYDDY` 为极薄 OTC，不可等同主上市口径**。
- **极氪**：用户写 `ZK`；Yahoo `ZK` **未取得有效行情**。**2498.HK 为 Robosense Technology（Robosense），不是极氪**。极氪自身代码/今日反应 **未取得，标记待核实**，不臆造。
- **C3.ai**：NYSE `AI`；不是通用 AI 标签。
- **小米 SU7**：小米汽车不是独立证券；今日反应用小米 `1810.HK` 表示，SU7 交付口径若未取得则标注未取得。
- **来源**：行情来自 [Yahoo Finance Chart API](https://query1.finance.yahoo.com/)；事件来自 [Yahoo Finance RSS](https://feeds.finance.yahoo.com/rss/2.0/headline) + [新浪财经](https://finance.sina.com.cn/)；转载包括 Reuters / Investing.com / TheStreet / Motley Fool 等，**不代表原始文件已逐条核验**。新闻标题级信息 ≠ 官方公告。`websearch` cancelled 已标注。姐妹 digest：[[synthesis/2026-12-04/arxiv-daily]]、[[synthesis/2026-12-04/arxiv-ai-search]]、[[synthesis/2026-12-04/arxiv-paper-check]]。

## 今日主线总览

1. **美股 AI 半导体“硬件强、软件弱”分化**：Dec3 收盘，Mag 7 中 NVDA + GOOGL + TSLA 小幅上涨，AAPL/MSFT/AMZN/META 下跌；AI 芯片 AMD +7.14%、MU +5.78%、MRVL +4.89%、ARM +3.34%、CBRS +4.69%、TSM +1.47%、AVGO +1.09%，但 SMCI 仅 +1.37%；SaaS/AI 软件 CRM −4.93%、SNOW −5.07%、C3.ai `AI` −34.46%。参见 [Yahoo chart](https://query1.finance.yahoo.com/v8/finance/chart/AMD?interval=1d&range=5d)。
2. **NVIDIA 监管/国家安全风险未伤基本盘但压制估值**：Jensen Huang 参议院 Banking Committee 公开听证；被两党质询；讨论 AI 加密安全、涉嫌芯片转运中国、出口管制、国会是否撤换 CEO；Trump 表示可改变对黄仁勋看法；公司回应/调查；国会安全担忧外溢到 cybersecurity/PQC；NVDA Dec3 −0.76%，Dec4 隔夜/期货偏弱。来源：[Yahoo NVDA RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=NVDA&region=US&lang=en-US)。
3. **AI capex 与财报两面性**：Amazon $220B capex；NVIDIA huge Q3 beat/raised outlook + $150B buyback；Broadcom Dec9 Q4/FY2026 earnings + custom AI chips；Anthropic IPO/valuation/cloud-commitment chatter + Anthropic tracking to become Broadcom largest custom-chip customer；但 Salesforce Q3 beat + soft Q4、Snowflake Q3 AI demand + losses、C3.ai withdraw FY27 guidance + consumption pricing、Microsoft AI trade cooling、Oracle Burry `WorldCom` warning、Baidu CEO AI bubble warning 等风险并存。
4. **数据中心 / 算力租赁 / 国产算力替代**：NVIDIA + Cisco USFP、NVIDIA + MediaTek next-gen AI、NVIDIA + ChipAgents Build-A-Chip-Bench、Cerebras + NVIDIA agentic inference、Cerebras own high-speed inference、Snowflake + Nebius、Amazon AWS on-prem/AI、data-center power；中国侧 **Tencent/Alibaba/ByteDance shift Nvidia budgets to Chinese chips**、**Alibaba T-Head**、**Chinese cloud giants steer AI budgets toward domestic chips**、US rules limit Chinese designers' access to TSMC / advanced AI chip licensing；国产算力/设备/光模块分化。本报告未取得今日可核验“算力租赁”新报价，**不重复未复核的 Dec2 高端芯片租赁降价 40%**。
5. **自动驾驶 / 机器人**：Tesla FSD `Superintelligence` v15、1.7M paid FSD customers、fall-asleep driving claim、Optimus ready ~1 year/mass production Q4 2027 + Terafab；Tesla/SpaceX merger talks **not agreed**；Uber + Motional driverless Las Vegas；AMD + Waymo multiyear x86 embedded deal；Arm AGI CPU + Nuvacore；RoboSense Physical AI + LiDAR；XPeng humanoid robotics；NIO battery-swapping robots；Chinese EV margin/price-competition pressure。
6. **港股科技/AI 偏分化、平台股承压但中国自研芯片叙事增强**：Tencent shifting half Nvidia budget home；Alibaba shifting Nvidia budget to T-Head；Chinese cloud domestic chips；Kuaishou Kling 8K；Xiaomi price hikes due to AI-driven memory shortage；Baidu AI bubble warning；Meituan profit recovery context；Robosense Q3；Lenovo sustainability/server tailwinds context。
7. **A 股科技/AI 偏小幅回调、国产替代线索增强**：大盘小跌；寒武纪/光模块小涨、半导体设备 北方华创/中微公司走强、中芯国际小跌；外部催化为 US export curbs + Chinese cloud domestic chips + AI memory supercycle + NVIDIA Senate；**未取得当日 A 股公司公告，不臆造**。
8. **中概股与中概新能源分化**：ADR 中 BZ +0.99%、NIO/LI 微跌、BYD 小跌；BYDDF/BYDDY 极薄 OTC 小幅分化；RoboSense +0.46%/+0.54%；Zeekr `ZK` 未取得；Chinese EV strong sales ≠ stock reaction；Baidu AI bubble warning；Alibaba AI business growing but valuation pressure；PDD Q3/ownership context；Li Auto Nov deliveries +36%；XPeng Nov record +63%；NIO Q4 disappointing guidance context。

## 美股（NASDAQ / S&P 500 科技与 AI）

### Mag 7

| 公司名称（中/英） | 代码 / 板块 / 交易所 | 热点事件 | 市场反应 | 投资逻辑分析 |
|---|---|---|---|---|
| 苹果 / Apple | `AAPL` / Technology / NasdaqGS | Meta considers smartphone + “constellation” of AI devices；AI shopping context；post-quantum cryptography support statement context | 346.85，**−1.17%**（Dec3） | 大盘科技分化；AI device 叙事未转为当日股价确认；PQC/AI encryption scare 与 NVDA Senate 外溢可能扰动科技风险偏好；[RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=AAPL&region=US&lang=en-US) |
| 微软 / Microsoft | `MSFT` / Technology / NasdaqGS | Microsoft AI trade came apart；seat-based software worry；Salesforce/ServiceNow comparison；Burry tops cloud picks ahead AMZN/META/GOOG；PQC support statement | 467.11，**−1.98%** | 云/AI capex 长期仍在，但短期 **AI 回报验证 + SaaS 座席定价 + 估值压缩**；不宜只看 AI capex，需看 cloud growth/margin；[RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=MSFT&region=US&lang=en-US) |
| 英伟达 / NVIDIA | `NVDA` / Semiconductors / NasdaqGS | **Senate Banking hearing**；chip smuggling to China；export-control/national-security risk；Trump/Capitol Hill；Cisco USFP；MediaTek next-gen AI；ChipAgents Build-A-Chip-Bench；NVDA + Cerebras agentic inference；fast-vesting RSUs；dividend ex-date Dec2 | 150.57，**−0.76%**；prev close 151.72；overnight snapshot 146.96 (−2.40%) + Dec4 futures weak | AI infra leader 但 **监管/出口管制/治理风险折价**；不适合只看 AI 需求；仍需 watch CEO governance、China curbs、custom silicon、capex ROI；[NVDA](https://finance.yahoo.com/quote/NVDA) |
| 谷歌 / Alphabet | `GOOGL` / Communication Services / NasdaqGS | PQC support statement；Gemini/custom AI chips context；Amazon/Broadcom custom chip competition；AI search/cloud context | 291.71，**+0.03%** | 广告+云+AI 变现；**AI capex 不等于利润**；PQC/cyber risk 外溢；与 AMZN/MSFT 相比小幅逆势但非强确认；[GOOGL](https://finance.yahoo.com/quote/GOOGL) |
| 亚马逊 / Amazon | `AMZN` / Consumer Cyclical / NasdaqGS | **$220B capex plan**；AWS generative AI；Amazon Ergo free American open-weights model；ClaimsCone 360 on AWS；commit Nvidia-budget shift context | 258.78，**−1.41%** | 最大 cloud + AI capex；**长期 AI infra vs 短期 margin/ROI**；Ergo/open-weights + agentic apps 可能扩展生态；[AMZN RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=AMZN&region=US&lang=en-US) |
| Meta / Meta Platforms | `META` / Communication Services / NasdaqGS | Meta considers smartphone + AI “constellation”; full-year loss context; AI capex/margin pressure; NVDA Senate spillover | 627.51，**−2.91%** | AI investment ROI 是核心；广告业务仍强，但 **capex + possible loss** 压估值；device 叙事尚未验证；[META RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=META&region=US&lang=en-US) |
| 特斯拉 / Tesla | `TSLA` / Consumer Cyclical / NasdaqGS | **FSD Superintelligence v15**, 1.7M paid FSD; fall-asleep claim; **Optimus ~1yr + Q4 2027 mass production + Terafab**; **SpaceX-Tesla merger not agreed**; China EV pressure | 424.76，**+0.04%** | Robotaxi/FSD/Optimus 是长期选项；但 **margin/price war/China competition + merger not agreed + memory-cost pressure**；与 SpaceX 合并未证实；[TSLA RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=TSLA&region=US&lang=en-US) |

### AI 相关美股（Palantir / AMD / Broadcom / TSMC / Salesforce / Oracle / Snowflake / C3.ai 等）

| 公司名称（中/英） | 代码 / 板块 / 交易所 | 热点事件 | 市场反应 | 投资逻辑分析 |
|---|---|---|---|---|
| 帕兰提尔 / Palantir Technologies | `PLTR` / Software / NasdaqGS | Palantir monitors buy points；Ondas Palantir-backed AI battle planning；defense/commercial AI demand context | 181.77，**−1.13%** | AI application/government defense 叙事；估值强但 **软件 margin + 客户集中 + crowded**；不把候选 buy point 当事实；[PLTR RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=PLTR&region=US&lang=en-US) |
| AMD / Advanced Micro Devices | `AMD` / Semiconductors / NasdaqGS | NVDA Senate spillover；chip-trader winners/losers；**Waymo multiyear x86 embedded deal**；embedded +29% Q3；data-center sales context | 490.43，**+7.14%** | AI GPU/CPU/data-center + embedded robotaxi 二阶受益；NVDA 监管风险或 **rotation 到 AMD**；但估值已强、需看 share gain；[AMD RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=AMD&region=US&lang=en-US) |
| 博通 / Broadcom | `AVGO` / Semiconductors / NasdaqGS | **Q4/FY2026 earnings Dec9**；custom AI chips demand Google/Meta/OpenAI；**Anthropic on track largest custom-chip customer**；Want Nvidia without drama context | 344.08，**+1.09%** | NVIDIA 替代/补充 + custom ASIC + networking；财报前 **AI underpriced vs risk**；关注 customer concentration；[AVGO RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=AVGO&region=US&lang=en-US) |
| 台积电 / TSMC | `TSM` / Semiconductors / NYSE ADR | TSMC + NVIDIA context；**new US rules limit Chinese designers' access to TSMC**；Chinese cloud steering toward domestic chips；China tensions/rate-hike risk | 376.05，**+1.47%** | 所有 AI chip 的代工瓶颈；**地缘政治 + China curbs**；但 demand strong；不把目标价当事实；[TSM RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=TSM&region=US&lang=en-US) |
| 赛富莱斯 / Salesforce | `CRM` / Software / NYSE | **Q3 FY27 earnings**；revenue +13%; soft Q4 outlook；AI bookings/cRPO context；**not simple AI beneficiary** | 182.88，**−4.93%** | AI bookings 与 Agentforce 长期有用，但 **seat-based SaaS + FCF + Q4 outlook**；与 SNOW/C3.ai 同软件杀估值；[CRM RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=CRM&region=US&lang=en-US) |
| 甲骨文 / Oracle | `ORCL` / Technology / NYSE | Oracle AI/data-center commitments；**Burry can't find price meeting 15% hurdle; potential `WorldCom`**；MSFT tops cloud picks | 107.69，**+0.47%** | AI infra/cloud + database；**debt + data-center commitments + AI spending + cash-flow proof**；小涨不否定风险；[ORCL RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=ORCL&region=US&lang=en-US) |
| 雪花计算 / Snowflake | `SNOW` / Software / NYSE | **Q3 FY27**; revenue ~$1.7B; surging data/AI demand; **continued losses + margin strain**; **Nebius expansion**; `Nebius +35%` context | 283.61，**−5.07%** | AI data cloud demand 真实，但 **profitability + margin + competition**；Nebius 扩张利好算力合作；[SNOW RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=SNOW&region=US&lang=en-US) |
| C3.ai / C3.ai, Inc. | `AI` / Software / NYSE | **pulls full-year revenue guidance**; shift to **single consumption-priced product**; transition to new business model; reduced near-term revenue visibility | 7.19，**−34.46%** | **AI 应用 ≠ AI infra**；consumption pricing may shorten sales cycles but **guidance withdrawal kills visibility**；不把 Dan Ives 目标价当事实；[C3.ai RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=AI&region=US&lang=en-US) |
| 超微电脑 / Super Micro Computer | `SMCI` / Technology / NasdaqGS | Scott records-preservation demand to NVIDIA; NVDA partner communications scrutiny; AI server context | 25.93，**+1.37%** | AI server elasticity，但 **governance + NVIDIA supply-chain scrutiny + drawdown**；[SMCI RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=SMCI&region=US&lang=en-US) |
| 美光 / Micron Technology | `MU` / Semiconductors / NasdaqGS | **AI memory supercycle**; BofA no slowdown; $290B combined NVDA/MU buybacks context; Tesla chip cut signal | 761.10，**+5.78%** | HBM/DRAM/NAND demand + memory pricing；**cycle + Tesla signal + valuation**；[MU RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=MU&region=US&lang=en-US) |
| 迈威科技 / Marvell Technology | `MRVL` / Semiconductors / NasdaqGS | Q3 context；MRVL makes buy case; **STMicro photonics PICadvanced deal**; AI optics; premarket sensitivity | 161.45，**+4.89%** | data-center connectivity/custom silicon + photonics；**doubt Lumentum math**；not a guaranteed +8% repeat; [MRVL RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=MRVL&region=US&lang=en-US) |
| 安谋 / Arm Holdings | `ARM` / Semiconductors / NasdaqGS | **AGI CPU roadmap**; **Nuvacore stake/partnership**; NVIDIA rival-turned-partner; Qualcomm trial risk | 179.63，**+3.34%** | AI CPU + server share + physical AI；**premium valuation + trial + NVIDIA partnership**；[ARM RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=ARM&region=US&lang=en-US) |
| 马瑞利 / Cerebras Systems | `CBRS` / Semiconductors / NasdaqGS | **NVIDIA turns rival into AI partner**; agentic inference collaboration; **own high-speed inference**; not break-even proven | 128.03，**+4.69%** | inference speed alternative to NVIDIA；**unclear financial impact + small revenue + competition**；[CBRS RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=CBRS&region=US&lang=en-US) |

### AI 热点主题详表（美股视角）

| 主题 | 代表公司 / 事件 | 市场反应 | 投资逻辑 |
|---|---|---|---|
| 新模型发布 | Meta smartphone + AI “constellation”; Amazon Ergo open-weights; NVIDIA + Cisco/MediaTek/ChipAgents; Kuaishou Kling 8K; Tesla FSD Superintelligence v15; Arm AGI CPU; Cerebras + NVIDIA agentic inference | 个股分化；硬件/半导体强于 SaaS | 新模型/新设备不等于利润；需看 **收入、margin、分发、算力成本** |
| AI 资本开支 / 财报 | Amazon $220B; NVIDIA Q3 + buyback; Broadcom Dec9; Salesforce Q3; Snowflake Q3; C3.ai no guidance; Microsoft AI cooling; Burry Oracle; Baidu bubble warning | CRM/SNOW/C3.ai 等跌；AMD/MU/AVGO/TSM 部分强 | **AI capex + revenue + FCF + ROI** 四维同看 |
| 数据中心 | NVIDIA data center; Cerebras; AWS; Nebius; CoreWeave-like infra; power; Cisco USFP; MediaTek; ChipAgents | 半导体/服务器/光模块/网络相对强 | 电力/互连/网络/代工是瓶颈；国产替代线索 |
| 算力租赁 | Cerebras own inference; NVIDIA + Cerebras; Snowflake + Nebius; data-center leasing context; **no new verified price today** | 未取得今日可核验新报价 | 租赁价下降可能利好应用，但也压 GPU 厂商售价；需看 utilization；**不重复 Dec2 降价 40%** |
| 自动驾驶 | Tesla FSD v15; Optimus; Uber+Motional Las Vegas; AMD+Waymo; RoboSense LiDAR; XPeng robotics | TSLA 小涨；AMD 强；Robosense 小涨；Zeekr 未取得 | 从 nice-to-have 到 **unit economics + regulation + supply chain** |
| 机器人 | Tesla Optimus; XPeng humanoid; RoboSense Physical AI; NIO battery swapping; Nuvacore CPU | 相关个股分化 | 具身智能/物理 AI 是长期；短期看量产/成本 |
| AI 应用 | Salesforce Agentforce; Amazon ClaimsCone; Snowflake AI data; C3.ai consumption model; AI shopping; AI climate (Tencent CarbonX 3.0) | SaaS 分化；C3.ai 重挫 | **usage → revenue → margin** 才是关键 |
| AI 密码学 / 安全 | NVDA Senate AI encryption scare; cybersecurity stocks; PQC joint statement by Amazon/Anthropic/Apple/Cloudflare/Google/Microsoft/OpenAI/Oracle; NSA dire warning | cybersecurity/PQC 外溢；NVDA 承压 | AI + quantum + crypto risk 是跨板块安全主题；不把“scare”当已证实攻击 |

## 港股科技 / AI

| 公司名称（中/英） | 代码 / 板块 / 交易所 | 热点事件 | 市场反应 | 投资逻辑分析 |
|---|---|---|---|---|
| 腾讯 / Tencent Holdings | `0700.HK` / 互联网 / HKEX | **moving half Nvidia budget home**; at least ¥30B Nvidia planned → reduce US curbs exposure; **Chinese cloud domestic chips**; Tencent CarbonX 3.0 AI climate; PQC context | HK$340.20，**−0.47%**；HSI −0.27% | 平台+游戏+广告+云；**AI capex domesticization**；股价短期承压但国产替代长期；[0700 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=0700.HK&region=US&lang=en-US) |
| 阿里巴巴 / Alibaba Group | `9988.HK` / 互联网 / HKEX；ADR `BABA` NYSE | **shift part of 2027 Nvidia spending to T-Head chips**; AI business growing but valuation pressure; Chinese cloud domestic chips; Ergo context | HK$85.00，**−1.39%**；BABA $87.26 **−1.11%** | AI 变现长期，但 **T-Head + China curbs + valuation + competition**；HK/ADR 分开看；[9988 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=9988.HK&region=US&lang=en-US) |
| 美团 / Meituan | `3690.HK` / 本地生活 / HKEX | Q3 revenue +21.6% RMB115.6B; profit return; delivery price war cools; disciplined overseas; AI/battery-swapping context | HK$64.05，**−1.39%** | profit recovery + competition; **not AI-chip pure play**; stock reaction ≠ fundamentals; [3690 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=3690.HK&region=US&lang=en-US) |
| 小米 / Xiaomi | `1810.HK` / 消费电子/EV / HKEX | **smartphone/tablet price hikes due to rising memory/component costs + AI-driven shortage**; SU7 context; not independent security | HK$24.20，**−0.98%** | 硬件 margin pressure + AI memory shortage + EV price war；**SU7 交付今日未取得**；[1810 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=1810.HK&region=US&lang=en-US) |
| 百度 / Baidu | `9888.HK` / AI/互联网 / HKEX；ADR `BIDU` Nasdaq | **Robin Li: AI spending hasn't delivered profit gains; could be bubble**; need AI apps to prove returns; Uber/Motional context | HK$63.65，**−0.93%**；BIDU $65.54 **−0.79%** | AI search/cloud + autonomous driving；**capex vs profit + bubble risk**；not blindly “AI beneficiary”；[9888 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=9888.HK&region=US&lang=en-US) |
| 网易 / NetEase | `9999.HK` / 游戏 / HKEX；ADR `NTES` Nasdaq | context; not strongest fresh AI today; not overstating | HK$163.70，**+0.24%**；NTES $103.65 **−0.76%** | HK/ADR divergence; not AI-chip pure; cash generation + games; [9999](https://finance.yahoo.com/quote/9999.HK) |
| 快手 / Kuaishou Technology | `1024.HK` / 视频/AI / HKEX | **Kling launches 8K image model**; AI video competition; revenue-quiet context | HK$21.22，**+1.34%** | Kling AI + ads + e-commerce；**unit economics unclear**；[1024 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=1024.HK&region=US&lang=en-US) |
| 中芯国际 / SMIC | `0981.HK` / 半导体制造 / HKEX；A `688981.SH` not retrieved | US rules limit Chinese designers' access to TSMC; Chinese cloud domestic chips; Tencent/Alibaba/ByteDance shift Nvidia budgets; China curbs context | HK$52.45，**−1.50%** | 国产替代/半导体景气；但 **US export controls + equipment + margin + utilization**；A/HK separate; [0981](https://finance.yahoo.com/quote/0981.HK) |
| 联想 / Lenovo Group | `0992.HK` / PC/Server/AI infra / HKEX | **AAA sustainability / Hang Seng inclusion context**; AI infra/server tailwinds; not direct AI-chip | HK$19.48，**+2.37%** | PC + server + AI infra；**not pure AI**；[0992 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=0992.HK&region=US&lang=en-US) |
| 商汤 / SenseTime Group | `0020.HK` / AI software / HKEX | not strongest fresh event today; AI software/bubble context | HK$1.02，**−0.97%** | AI 模型/应用；**profitability + valuation + competition + HK small cap**；event not overstated; [0020](https://finance.yahoo.com/quote/0020.HK) |
| 极氪 / Zeekr | `ZK` / EV / **not retrieved** | 用户列 `ZK`; **Yahoo `ZK` no valid quote**; **2498.HK = Robosense not Zeekr** | **未取得** | **do not invent**; check official Zeekr listing/ticker + fresh quote; see Robosense separately |
| Robosense / Robosense Technology | `2498.HK` / Robotics/LiDAR / HKEX | **not Zeekr**; Q3 2026 results; robotics LiDAR sales volume No.1 globally; Physical AI; battery-swapping robots context | HK$13.00，**+0.46%**；RSS +0.54% variant | Physical AI + LiDAR + robotics; **small cap + profitability + competition**; not a Zeekr substitute; [2498 RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=2498.HK&region=US&lang=en-US) |

## A 股（AI 概念 / 算力 / 芯片 / 大模型 / 光模块 / 半导体设备）

> 注：未取得当日 A 股公司公告；热点事件以板块/资金面 + 外部可核验催化为准，**不臆造公司公告**。代码 `.SH/.SZ`，Yahoo 接口 `.SS/.SZ`。

| 公司名称（中/英） | 代码 / 板块 / 交易所 | 热点事件 | 市场反应 | 投资逻辑分析 |
|---|---|---|---|---|
| 寒武纪 / Cambricon Technologies | `688256.SH` / AI chip / SSE STAR | AI infra after Anthropic IPO context; domestic AI chip; **Chinese cloud shifts Nvidia budgets to Chinese chips**; US curbs; no fresh company announcement retrieved | ¥1,037.02，**+0.11%** | 国产 AI 芯片稀缺 + replacement；**no profit proof + valuation + Cambricon trading risk**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/688256.SS?interval=1d&range=5d) |
| 海光信息 / Hygon Information Technology | `688041.SH` / CPU/GPU / SSE STAR | **Nvidia China chip halt puts AI infra stocks in focus**; domestic x86/DCU; US curbs; no fresh company announcement retrieved | ¥200.56，**−1.34%** | 国产算力 + A-share leader；**prior strength/valuation + US curbs + execution**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/688041.SS?interval=1d&range=5d) |
| 中科曙光 / Dawning Information Industry (Sugon) | `603019.SH` / AI infra / SSE | Sugon AI infrastructure context; domestic compute; not fresh today | ¥81.65，**−0.67%** | 服务器/算力集群/信创；**orders/margin + domestic substitution**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/603019.SS?interval=1d&range=5d) |
| 科大讯飞 / iFLYTEK | `002230.SZ` / 大模型/AI apps / SZSE | AI application + enterprise + speech; no fresh today; machine translation context | ¥36.80，**0.00%** | 国内 AI 应用/政企；**revenue conversion + competition + profitability**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/002230.SZ?interval=1d&range=5d) |
| 三六零 / 360 Security Technology | `601360.SH` / 安全/大模型 / SSE | AI security + 360 model; cyber/PQC scare context; no fresh today | ¥8.57，**−0.35%** | 信创/安全/大模型；**not AI infra; profitability + sales conversion**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/601360.SS?interval=1d&range=5d) |
| 中际旭创 / Zhongji Innolight | `300308.SZ` / 光模块 / SZSE ChiNext | **AI data-center capex**; NVIDIA Q3 context; NVIDIA spending pushes data-center infra stocks; no fresh today | ¥487.70，**+0.74%** | 全球 AI 光模块龙头；**customer concentration + order durability + competition**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/300308.SZ?interval=1d&range=5d) |
| 新易盛 / Eoptolink Technology | `300502.SZ` / 光模块 / SZSE ChiNext | **AI data-center infra**; US lawmakers curbs on Chinese telecom equipment context; no fresh today | ¥214.98，**+0.39%** | 高速光模块 + AI capex；**US curbs + competition + order visibility**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/300502.SZ?interval=1d&range=5d) |
| 北方华创 / NAURA Technology Group | `002371.SZ` / 半导体设备 / SZSE | **Bernstein names top China semiconductor equipment stocks**; US export controls + China localization; domestic equipment; no fresh today | ¥561.89，**+2.35%** | 国产半导体设备 + cycle + subsidy; **order conversion + US curbs + valuation**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/002371.SZ?interval=1d&range=5d) |
| 中微公司 / Advanced Micro-Fabrication Equipment (AMEC) | `688012.SH` / 半导体设备 / SSE STAR | **Bernstein names top China semiconductor equipment stocks**; US export controls + China localization; no fresh today | ¥280.88，**+1.76%** | 刻蚀/薄膜设备 + domestic replacement; **customer verification + US curbs + valuation**；[chart](https://query1.finance.yahoo.com/v8/finance/chart/688012.SS?interval=1d&range=5d) |

## 中概股（China Concept Stocks / ADR / HK dual listings）

> ADR 与港股分开；`BYD` 不用于比亚迪；`ZK` 未取得；`2498.HK` 为 Robosense。今日中概新闻多为标题级，不当官方公告。

| 公司名称（中/英） | 代码 / 板块 / 交易所 | 热点事件 | 市场反应 | 投资逻辑分析 |
|---|---|---|---|---|
| 阿里巴巴 / Alibaba Group | `BABA` NYSE；`9988.HK` HKEX | **shift Nvidia budget to T-Head**; AI business growing; domestic chips; valuation pressure | BABA $87.26 **−1.11%**；9988.HK HK$85.00 **−1.39%** | AI + cloud + e-commerce；**profit + valuation + China risk + T-Head execution**；dual listing |
| 拼多多 / PDD Holdings | `PDD` / Consumer / NasdaqGS | Q3 sales broadly unchanged; operating profit/cash focus; **HHLR stake increase** context | $85.33，**−1.78%** | consumer + cash + valuation; **not AI-chip**; no overclaim |
| 京东 / JD.com | `JD` / Consumer / NasdaqGS | **Beijing/EU subsidy/Decree 835 context**; **Burry buying more JD + Chinese names**; not bet on China but cheap | $25.30，**−1.06%** | e-commerce + logistics; **China policy + valuation**; Burry ≠ guarantee |
| 百度 / Baidu | `BIDU` Nasdaq；`9888.HK` HKEX | **AI spending bubble warning**; AI not yet profit; Uber/Motional context | BIDU $65.54 **−0.79%**；9888.HK HK$63.65 **−0.93%** | AI + cloud + autonomous; **capex vs profit**; dual listing |
| 网易 / NetEase | `NTES` Nasdaq；`9999.HK` HKEX | HK +0.24% vs ADR down context; not overclaim | NTES $103.65 **−0.76%**；9999.HK HK$163.70 **+0.24%** | games + cash; not AI-chip; HK/ADR divergence |
| 贝壳 / KE Holdings | `BEKE` / Real estate / NYSE | 20-day moving average context; precision marketing; not strongest today | $18.46，**−1.91%** | housing + transaction; **China real estate risk + profit**; not AI |
| 携程 / Trip.com Group | `TCOM` / Travel / NasdaqGS | **Q3 revenue +5%; international travel; AI bookings; domestic hotel/transport caution; regulatory penalty** | $39.74，**−4.49%** | travel + AI booking; **macro + regulation + China**; not AI-chip |
| 满帮 / Full Truck Alliance | `YMM` / Logistics / NYSE | value vs SYM context; no fresh today | $9.25，**−3.14%** | freight matching; **China logistics + profit + valuation**; not AI-chip |
| 唯品会 / Vipshop Holdings | `VIPS` / Consumer / NYSE | **Q3; Q4 revenue forecast down up to 10%; loyal members; cautious consumer; apparel/weather** | $12.40，**−2.21%** | consumer discount; **margin + inventory + China demand**; not AI |
| BOSS直聘 / Kanzhun Limited | `BZ` / HR / NasdaqGS | **soft outlook + $500M buyback; $900M initiative context**; not strongest today | $14.24，**+0.99%** | recruiting + AI matching; **China job market + profit + valuation**; not AI-chip |
| 雾芯科技 / RLX Technology | `RLX` / Consumer electronics/RELX / NYSE | **delivers 10 guide dogs**; mixed Q3; no AI-chip event | $1.55，**−4.32%** | not AI-chip; **profit + competition + China**; don't infer |
| 腾讯音乐 / Tencent Music Entertainment | `TME` / Music / NYSE | **Q3 revenue CNY8.941B; net income CNY2.154B; JOOX Uni Chart; Chinese music overseas**; not strongest today | $9.79，**−5.41%** | music + Tencent ecosystem; **profit + competition + China**; not AI-chip |
| 哔哩哔哩 / Bilibili | `BILI` / Video / NasdaqGS | **10 ETFs added BILI**; no strongest today; not overclaim | $11.86，**−1.82%** | video + community; **profit + ads + China + competition**; not AI-chip |
| 理想汽车 / Li Auto | `LI` / EV / NasdaqGS；`2015.HK` not retrieved | **Nov deliveries 45,250 +36%; cumulative >1.9M**; new models; international expansion; not strongest today | LI $11.73 **−0.34%** | EV + margin; **price war + profit + China**; HK separate not retrieved |
| 小鹏汽车 / XPeng | `XPEV` / EV / NYSE；`9868.HK` not retrieved | **Nov deliveries >60,000 record**; +63% context; 2027 5 models + international; **humanoid robotics**; **Citi target cuts context** | $8.24，**−1.08%** | EV + robotics; **margin + price war + profit + China**; HK separate not retrieved |
| 蔚来 / NIO | `NIO` / EV / NYSE；`9866.HK` not retrieved | **Q3 revenue/earnings beat but Q4 disappointing; margin + costs incl AI-related; lower delivery guidance**; **battery swapping robots** | $2.50，**−0.79%** | turnaround weakening; **margin + price war + profit + China**; HK separate not retrieved |
| 极氪 / Zeekr | `ZK` **not retrieved** / EV | user lists `ZK`; **Yahoo no valid quote**; **2498.HK = Robosense not Zeekr** | **未取得** | do not invent; check official listing + fresh source |

## 中概新能源 / 电动汽车

| 公司名称（中/英） | 代码 / 板块 / 交易所 | 热点事件 | 市场反应 | 投资逻辑分析 |
|---|---|---|---|---|
| 特斯拉 / Tesla | `TSLA` / EV/Robotics / NasdaqGS | FSD v15 Superintelligence; 1.7M paid FSD; Optimus; **SpaceX-Tesla merger not agreed**; China EV pressure | $424.76，**+0.04%** | Robotaxi/robotics vs margin/China/memory risk；merger unproven |
| 比亚迪 / BYD Company | `002594.SZ` SZSE；`1211.HK` HKEX；`BYDDF`/`BYDDY` OTC **not** NYSE `BYD` | **analyst target cuts; HK$88 target context; Saudi showrooms/local EV manufacturing**; strong sales ≠ stock reaction; China EV pressure | 002594 ¥73.25 **−0.43%**；1211.HK HK$55.50 **−0.54%**；BYDDF $7.08 **0/−0.42%**；BYDDY $7.05 **−0.14%** | scale + exports + battery + price war; **margin + China + OTC thinness**; don't use `BYD`=BYD |
| 理想汽车 / Li Auto | `LI` NasdaqGS；`2015.HK` not retrieved | Nov +36%; >1.9M cumulative; EV margin; China pressure | $11.73，**−0.34%** | EV + smart; **profit + price war + China** |
| 小鹏汽车 / XPeng | `XPEV` NYSE；`9868.HK` not retrieved | record Nov >60k; robotics; 2027; Citi context | $8.24，**−1.08%** | EV + physical AI; **margin + profit + China** |
| 蔚来 / NIO | `NIO` NYSE；`9866.HK` not retrieved | Q3 beat + Q4 weak; margin/cost; battery swapping | $2.50，**−0.79%** | turnaround; **margin + profit + China** |
| 极氪 / Zeekr | `ZK` **not retrieved** | listed by user; no verified quote | **未取得** | don't invent; **2498.HK ≠ Zeekr** |
| 小米 / Xiaomi + SU7 | `1810.HK` HKEX；SU7 not separate | **smartphone/tablet price hikes due to memory/component costs + AI-driven shortage**; SU7 not separate | HK$24.20，**−0.98%** | hardware + EV; **memory cost + margin + price war + SU7 data not retrieved** |
| 宁德时代 / Contemporary Amperex Technology (CATL) | `300750.SZ` SZSE | no fresh today; EV/new-energy + battery swapping context | ¥209.10，**−1.21%** | battery leader; **EV demand + price + global competition + China** |
| 阳光电源 / Sungrow Power Supply | `300274.SZ` SZSE | no fresh today; new-energy + storage context | ¥73.00，**−0.53%** | inverter + storage; **EV/energy demand + margin + China** |
| 隆基绿能 / LONGi Green Energy Technology | `601012.SH` SSE | no fresh today; solar context | ¥10.82，**−0.83%** | solar; **commodity price + inventory + China + competition** |

## 未取得 / 不可核实项

- **极氪 `ZK`**：Yahoo `ZK` 无有效行情；**2498.HK = Robosense Technology，不是极氪**。极氪自身代码/今日涨跌未取得，不臆造。
- **A 股公司公告**：未取得当日可核验公告；今日 A 股热点以板块/资金面 + 外部催化（US curbs、Chinese cloud domestic chips、AI memory、NVDA Senate）为准。
- **SMCI A 股 / 中芯国际 A 股 `688981.SH`**：未取得；SMCI 仅列美股；中芯国际仅列 `0981.HK`。
- **算力租赁新报价**：未取得今日可核验报价；**不重复未复核的 Dec2 “英伟达高端芯片租赁价暴跌 40%”**。
- **中概港股代码**：理想 `2015.HK`、小鹏 `9868.HK`、蔚来 `9866.HK` 本次未取得行情，标注未取得；不把 `2498=Robosense` 当极氪。
- **SU7 交付**：小米汽车非独立证券；今日 SU7 交付未取得，用 `1810.HK` 小米整体反应。
- **BYD US `BYD`**：NYSE `BYD` 是 Boyd Gaming，**不是比亚迪**；比亚迪用 `002594.SZ/1211.HK/BYDDF/BYDDY`。
- **websearch**：`Web search cancelled`；不谎称 websearch 可用；信息为公开网页快照 + 标题级新闻，未全文审计。

## 来源

- [Yahoo Finance Chart API](https://query1.finance.yahoo.com/) — `/v8/finance/chart/{symbol}?interval=1d&range=5d`
- [Yahoo Finance RSS](https://feeds.finance.yahoo.com/rss/2.0/headline) — `?s={symbol}&region=US&lang=en-US`
- [Yahoo Finance NVDA page](https://finance.yahoo.com/quote/NVDA)
- [新浪财经 roll API](https://feed.mix.sina.com.cn/api/roll/get?pageid=153&lid=2516&k=&num=10&page=1)
- 转载：Reuters / Investing.com / TheStreet / Motley Fool / TIKR / Barchart / MarketBeat via Yahoo Finance RSS（标题级，未逐条原始核验）
- 姐妹 digest：[[synthesis/2026-12-04/arxiv-daily]]、[[synthesis/2026-12-04/arxiv-ai-search]]、[[synthesis/2026-12-04/arxiv-paper-check]]

> **不构成投资建议。**
