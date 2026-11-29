---
title: "投资热点日报 — 美股 / 港股 / A 股 / 中概股 / AI（2026-11-29）"
type: synthesis
created: 2026-11-29
updated: 2026-11-29
sources: []
tags: [investment-daily, us-stocks, hk-stocks, a-shares, adr, china-concept, ev, new-energy, ai, semiconductor, nvidia, tencent, alibaba, byd, cambricon, hygon, innolight, eoptolink, naura, daily-digest]
---

# 投资热点日报 — 美股 / 港股 / A 股 / 中概股 / AI（2026-11-29）

> ## ⚠️ 数据基准与诚实性说明（撰写时点 2026-11-29）
>
> - **今天是周日，三大市场均休市。** 最近一个完整交易日为 **周五 2026-11-27**；美股周四 2026-11-26 为感恩节（Thanksgiving）休市；港股/A 股周末休市。以下"今日涨跌"均为**最近一次已收盘交易日（Nov 27 收盘）相对其前一交易日**的变动，**不是** 2026-11-29 的盘中数据。
> - **数据源**：本环境 `websearch` 返回 cancelled/不可用，改用直连抓取：Yahoo Finance chart API `https://query1.finance.yahoo.com/v8/finance/chart/{sym}?interval=1d&range=5d`（日线 OHLCV + meta，5 日窗口）、`https://finance.yahoo.com/quote/{sym}`、`https://finance.yahoo.com/quote/{sym}/news/`，以及新浪财经 `finance.sina.com.cn`（页面为 GBK 编码，本环境未正确转码，仅取结构/数字，不作逐字引用）。**无盘口、无分钟级数据、无独立交叉核验。**
> - **口径提示**：Yahoo meta 中 `regularMarketChangePercent`、按相邻日线收盘自算的涨跌、`fulldayChangePercent`、`chartPreviousClose` 在本环境**相互不一致**；本文"涨跌幅"以 `regularMarketChangePercent` 为主，并在个别条目标注自算值/矛盾。**美股盘后（after-hours）单列**。港股为延迟报价。
> - **未获取/未核实**：已标"未获取"或"未核实"。C3.ai（C3AI/CXO）抓取 404；极氪 NASDAQ `ZK` 返回空数据；`2498.HK` 实为**速腾聚创 Robosense** 而非极氪；比亚迪美国 OTC `BYDDF` 流动性极薄、报价陈旧；CN 指数 `^SSEC` 404，改用 `000001.SS`。**不构成投资建议。**
> - **事件来源**：美股事件来自抓取的 Yahoo 新闻标题；A 股/港股个股公司层面事件来源受限（中文源编码问题），以**价量事实**为主，投资逻辑多为**基于价量的推断**（已标注），不杜撰公告。本 wiki 既有条目（如 [[synthesis/2026-11-25/tech-report-digest]]、[[synthesis/2026-11-18/investment-daily]]）作为"已记录背景"引用，并非本日重新核实。

---

## 0. 一页速览：核心主线

| # | 主线 | 核心股票（代码） | 今日（Nov 27 收盘）反应 |
|---|------|------------------|--------------------------|
| ① | **美股全面反弹，AI 链随指数修复**（非 AI 特有，VIX 大跌） | ^GSPC / ^IXIC / ^DJI | S&P +1.60%、Nasdaq +2.31%、Dow +1.18%、Russell 2000 +1.71%、VIX −11.16% |
| ② | **NVIDIA：黄仁勋回归 CEO + AI 融资叙事 + 股息** | NVIDIA（NVDA） | +0.80% 收盘（150.49），**盘后 −0.46%（149.80）**；$500B AI 融资"尚未动用一分钱"；发放现金股息 $0.25、除息 Dec 2；YTD 快照 −19.12% |
| ③ | **AI 算力租赁（GPU Cloud）叙事** | CoreWeave（CRWV）、Nebius（NBIS） | CRWV +3.71%、NBIS +5.26%；"Jensen Huang 回归后 CRWV 涨 20%" 为文章标题口径 |
| ④ | **美股 AI 半导体/光模块链 + 两家超大盘权重股领涨** | AMD、PLTR、AVGO、TSM、Meta、Amazon | AMD +4.56%、PLTR +5.24%、AVGO +3.82%、TSM +3.21%、META +3.13%、AMZN +3.96%；Salesforce 仅 +0.51%、Oracle +3.13%、Snowflake +3.20%；C3.ai 未获取 |
| ⑤ | **港股大涨，恒生科技链条普涨，中芯国际放量爆发** | 恒生指数、腾讯、阿里、美团、中芯、优必选 | HSI +2.11%；0981.HK 中芯 **+16.39%（成交 249.6M 股）**；9880.HK 优必选 **+10.73%**；0020.HK 商汤 +9.05%；0992.HK 联想 +8.99% |
| ⑥ | **A 股 AI/国产算力/光模块/半导体设备集体"涨停"爆发** | 寒武纪、海光、中科曙光、中际旭创、新易盛、北方华创、中微 | 688256 **+18.68%**、688041 **+18.05%**、603019 **+9.99%**、300308 **+19.99%**、300502 **+20.00%**、002371 **+10.00%**、688012 **+20.00%**；上证 +3.73%；科大讯飞 +6.17%、三六零 +5.73% |
| ⑦ | **中概股 ADR 普涨，阿里双重上市分化** | BABA、9988.HK、PDD、JD、BILI、TME… | BABA +3.97%、PDD +1.15%、JD +3.68%、BILI +6.74%、TME +5.87%、BZ +6.28%；**百度 BIDU ~0.00%（ADR）vs 9888.HK +4.77%（H）**；BABA ADR +3.97% vs 9988.HK +7.03%；携程 TCOM 仅 −0.47%；极氪 ZK 未获取 |
| ⑧ | **中概/ A 股新能源与电动车回暖** | 比亚迪、宁德时代、阳光电源、理想、蔚来、小鹏、小米 | BYD A +3.41%、1211.HK +3.69%、CATL +5.71%、阳光电源 +9.28%、LI +4.55%、NIO +5.95%、XPEV +3.23%、Xiaomi 1810.HK +4.51%；BYDDF（OTC）+0.13%（极薄） |
| ⑨ | **机器人 / 自动驾驶** | 优必选、速腾聚创、文远知行、Tesla | 9880.HK +10.73%、2498.HK(Robosense) +5.61%、WRD +7.30%、TSLA +5.22% |

---

## 1. 市场概览（指数）

| 指数 / 数据 | 今日数值 | 涨跌幅 | 备注 |
|---|---|---|---|
| **S&P 500（^GSPC）** | 7,297.49 | **+1.60%**（meta）/ +1.34%（vs Nov 25 收盘） | Nov 26 休市；YTD 快照 +6.60%（S&P）；本环境 `chartPreviousClose`/`fulldayChange` 与日线收盘不一致，已标注 |
| **NASDAQ Composite（^IXIC）** | 24,129.50 | **+2.31%** | 同上口径矛盾；Nasdaq +543.70 点 |
| **Dow Jones（^DJI）** | 50,774.94 | **+1.18%** | 来自 Yahoo 页面（未单独走 chart API） |
| **Russell 2000（^RUT）** | 2,750.30 | **+1.71%** | 来自 Yahoo 页面 |
| **VIX** | 23.81 | **−11.16%** | 波动率显著回落 |
| **恒生指数（^HSI）** | 22,694.77 | **+2.105%** | 港股反弹 |
| **上证综指（000001.SS / SSE Composite）** | 3,606.49 | **+3.7276%** | `^SSEC` 404；A 股放量（量 3.33 万亿级字段，口径未核实） |
| **10-Yr Bond（^TNX）** | 4.9360 | +1.82% | 来自 Yahoo 页面 |
| **Gold（GC=F）** | 3,668.50 | +2.91% | 来自 Yahoo 页面 |
| **Crude Oil（CL=F）** | 83.08 | −0.72% | 来自 Yahoo 页面 |

> **今日头条事件（已核实来源）**：美股反弹主题文章 "Huge Market Rebound Shows Why It Pays to Stay Invested"（Motley Fool）；**NVIDIA** "Jensen Huang Is Back as Nvidia CEO. His $500 Billion AI Financing Plan Still Hasn't Deployed a Single Dollar…"（Barchart）/"Jensen Huang's Return as CEO Doesn't Fix All of Nvidia's Problems…"（Motley Fool）/"Nvidia Is Headed for Its Worst Month Since April 2022…"（Motley Fool）/"Nvidia faces a troubling new threat in four countries"（TheStreet）；**CoreWeave** "CoreWeave Stock Soared Over 20% When Jensen Huang Returned to Nvidia…"（Barchart）；**NVIDIA 股息** $0.25 除息 Dec 2, 2026；**Anthropic** "IPO Watch: Anthropic"（Yahoo 导航主题）；**Micron** "Micron's Dec. 17 Report Matters Less Than Its Forecast for the Next Quarter"；**WeRide** "WeRide Stock Revenue Jumps While Losses Continue"。

---

## 2. 美股 — Mag 7（七巨头）

> 数据：Nov 27 收盘；美股 Nov 26 休市。涨跌 = `regularMarketChangePercent`。After-hours 单列。

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（USD） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Apple 苹果** | AAPL | 消费电子 / AI / NASDAQ | 358.54 | **+0.83%** | 本日无公司层面新事件核实；随美股反弹；52 周高 360.83 | 成长股中相对防御；AI 变现/设备换机为长期逻辑（**推断**） |
| **Microsoft 微软** | MSFT | 云 / AI / NASDAQ | 492.85 | **+0.60%** | 本日无公司层面新事件核实；随美股反弹 | Azure + AI Copex 主线；本日涨幅温和（**推断**） |
| **NVIDIA 英伟达** | NVDA | AI 芯片 / 加速计算 / NASDAQ | 150.49（收）；**盘后 149.80** | **+0.80%**（收）/ **−0.46%**（盘后） | **黄仁勋回归 CEO**；$500B AI 融资计划"尚未动用一分钱"；**现金股息 $0.25、除息 Dec 2**；"最差月份"警示 vs 大盘反弹；"四国新威胁"；YTD 快照 −19.12% | AI 算力核心受益者；治理明朗 vs 估值/竞争担忧；股息为额外收益；Capex 主线仍强但短期波动大（**推断**） |
| **Alphabet 谷歌** | GOOGL | 搜索 / 云 / AI / NASDAQ | 274.96 | **+0.68%** | 本日无公司层面新事件核实 | 云 + Gemini 4 系列（本 wiki 记录 Gemini 4 Neon 11-18）；AI 搜索（**推断**） |
| **Amazon 亚马逊** | AMZN | 电商 / 云（AWS）/ AI / NASDAQ | 254.12 | **+3.96%** | 本日无公司层面新事件核实；领涨 Mag 7 | AWS + AI + 消费双轮；本日强于大盘（**推断**） |
| **Meta Platforms Meta** | META | 社交 / 广告 / AI / NASDAQ | 628.96 | **+3.13%** | 本日无公司层面新事件核实；领涨 Mag 7 | 广告 + AI 变现 + 开源模型；本日强于大盘（**推断**） |
| **Tesla 特斯拉** | TSLA | EV / AI / 机器人 / NASDAQ | 400.00 | **+5.22%** | 本日未抓取到新 Robotaxi 事件；本 wiki 记录 Robotaxi/SpaceX-Tesla 合并讨论（11-25，未本日重核） | EV + FSD/Robotaxi + 机器人（Optimus）+ AI 选项空间（**推断**）；波动大 |

> **口径矛盾提示**：NVDA 周内走势本环境为 Nov 23 165.05 → Nov 24 155.38 → Nov 25 149.30 → Nov 27 150.49，与本 wiki 既有条目（如 11-24 记 NVDA 151.21 / 11-25 记 151.21）**不一致**，已按本次抓取如实记录并标注。

---

## 3. 美股 — AI / 半导体 / 算力链

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（USD） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **NVIDIA 英伟达** | NVDA | AI 芯片 / NASDAQ | 150.49 / 盘后 149.80 | +0.80% / −0.46% | 见 §2 | AI 算力核心 |
| **Advanced Micro Devices AMD** | AMD | GPU / AI 芯片 / NASDAQ | 424.54 | **+4.56%** | 本日无公司层面新事件核实；周内大幅震荡（Nov 23 453.46→Nov 25 406.03→424.54）；跟随 NVDA 叙事 | NVIDIA 之外 AI GPU 第二梯队；估值敏感；本日反弹（**推断**） |
| **Broadcom 博通** | AVGO | 网络 / 定制芯片 / AI / NASDAQ | 312.34 | **+3.82%** | 本日无公司层面新事件核实 | AI 网络 + ASIC + VMware；本日强于大盘（**推断**） |
| **TSMC 台积电** | TSM | 晶圆代工 / NYSE | 353.34 | **+3.21%** | 本日无公司层面新事件核实；A 股/港股中芯同步大涨（半导体共振） | 先进制程唯一全球龙头；AI 芯片产能瓶颈（**推断**）；TSMC-NVDA 合作背景（本 wiki 记录） |
| **Palantir 派恩奈尔特** | PLTR | AI 软件 / 数据分析 / NASDAQ | 172.17 | **+5.24%** | 本日无公司层面新事件核实；跟随 NVDA/黄仁勋叙事链 | AI 应用/政府与企业数据平台；本日强于大盘（**推断**） |
| **Salesforce 赛富时** | CRM | CRM / AI / NYSE | 198.21 | **+0.51%** | 本日无公司层面新事件核实 | AI CRM/Agentforce；本日温和（**推断**） |
| **Oracle 甲骨文** | ORCL | 云 / 数据库 / AI / NYSE | 107.13 | **+3.13%** | 本日无公司层面新事件核实；52 周高 250.25 后处低位 | Oracle Cloud + AI 算力合约背景（本 wiki 记录大额 AI 合约）；本日反弹（**推断**） |
| **Snowflake 雪花** | SNOW | 云数据仓库 / AI / NYSE | 276.29 | **+3.20%** | 本日无公司层面新事件核实 | 数据 + AI；本日反弹（**推断**） |
| **C3.ai** | C3AI（C3.ai；代码未获取） | AI 软件 / NASDAQ | 未获取 | 未获取 | 抓取 404（`C3AI`/`CXO` 均失败）；本 wiki 既有条目曾用 CXO 占位且标未获取 | **无法核实，不臆造** |
| **CoreWeave 科瑞威** | CRWV | **算力租赁 / GPU Cloud** / NASDAQ | 44.15 | **+3.71%** | **"CoreWeave Stock Soared Over 20% When Jensen Huang Returned to Nvidia…"**（Barchart，文章标题口径；本日实际 +3.71%）；52 周高 138.25→低 37.40；成交 41.7M | NVIDIA 背书 + GPU 算力租赁纯暴露；波动极大（**推断**） |
| **Nebius Group Nebius** | NBIS | **算力租赁 / AI Cloud** / NASDAQ | 89.46 | **+5.26%** | 本日无公司层面新事件核实；52 周低 73.52→高 299.86 | AI 基础设施/算力租赁；本日反弹（**推断**） |

---

## 4. 港股 — 科技 / AI

> 数据：Nov 27 收盘（HKD；延迟报价）。涨跌 = `regularMarketChangePercent`。

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（HKD） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Tencent Holdings 腾讯控股** | 0700.HK | 互联网平台 / AI / 港交所 | 352.00 | **+3.226%** | 本日无新公司事件核实；本 wiki 记录腾讯 AI + 连接支付发布（11-25，未本日重核）；52 周 333–639 | AI 平台变现 + 广告 + 游戏 + 微信生态；港股权重；本日普涨（**推断**） |
| **Alibaba Group 阿里巴巴（H 股）** | 9988.HK | 电商 / 云 / AI / 港交所 | 88.30 | **+7.03%**（H） | 与 ADR BABA +3.97% **双重上市分化**；本日无公司层面新事件核实 | 云 + AI + 电商；H 股弹性；与 BABA 对比（**推断**） |
| **Meituan 美团** | 3690.HK | 本地生活 / AI / 港交所 | 67.85 | **+8.214%** | 本日无公司层面新事件核实 | 本地生活 + AI 分发；本日领涨港股科技（**推断**） |
| **Xiaomi Corporation 小米集团** | 1810.HK | 手机 / EV（SU7）/ AI / 港交所 | 27.80 | **+4.511%** | **小米SU7 车型纳入本报告新能源/EV 视角**；本日无公司层面新事件核实 | EV + AI + IoT + 手机；"人车家"生态（**推断**） |
| **Baidu 百度（H 股）** | 9888.HK | 搜索 / AI / 大模型 / 港交所 | 62.65 | **+4.766%**（H） | 与 ADR BIDU ~0.00% **分化**；本日无公司层面新事件核实 | AI 搜索 + 文心大模型；双重上市分化（**推断**） |
| **NetEase 网易（H 股）** | 9999.HK | 游戏 / 互联网 / 港交所 | 167.60 | **+3.841%**（H） | 与 ADR NTES +2.48% 同向；本日无公司层面新事件核实 | 游戏现金流 + 内容；本日反弹（**推断**） |
| **Kuaishou 快手** | 1024.HK | 短视频 / 直播 / AI / 港交所 | 20.96 | **+6.83%** | 本日无公司层面新事件核实 | AI 内容/商业化；本日强于大盘（**推断**） |
| **SMIC 中芯国际** | 0981.HK | 半导体代工 / 港交所 | 53.40 | **+16.391%** | **放量爆发：成交 249.6M 股**；本日无公司层面新公告核实；与 A 股国产半导体共振 | 国产晶圆代工龙头；政策 + AI 芯片需求；但 YTD 快照 −25.16%、估值高波动（**推断**） |
| **Lenovo Group 联想集团** | 0992.HK | AI PC / 服务器 / 港交所 | 18.30 | **+8.993%** | 本日无公司层面新事件核实 | AI PC + AI 服务器 + IDC；本日领涨（**推断**） |
| **SenseTime Group 商汤科技** | 0020.HK | 人工智能 / 视觉 / 港交所 | 1.085 | **+9.045%** | 本日无公司层面新事件核实；巨量成交 881.8M 股 | 国产 AI 大模型 + 应用；低价高波动；估值修复（**推断**） |
| **BYD Company 比亚迪（H 股）** | 1211.HK | EV / 新能源 / 港交所 | 59.00 | **+3.691%**（H） | 与 A 股 +3.41% 同向；本日无公司层面新事件核实 | 新能源车 + 电池 + 出海；见 §8 |

---

## 5. A 股 — AI 概念 / 算力 / 芯片 / 光模块 / 大模型 / 半导体设备

> 数据：Nov 27 收盘（CNY；上交所 SH / 深交所 SZ；科创板 STAR；创业板 ChiNext）。**多只触及涨停**（主板 +10%，创业板/科创板 +20%）。

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（CNY） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Cambricon Technologies 寒武纪** | 688256.SS（科创板） | 国产 AI 芯片 / STAR | 1,118.99 | **+18.682%**（涨停 20cm） | **AI 芯片集体爆发**；本日公司层面新闻来源受限（新浪页可达但编码不可读）；本 wiki 记录寒武纪已入 CSI300/科创50/MSCI 等指数（结构性背景，未本日重核） | 国产 AI 训练/推理芯片纯暴露；估值极高、波动极大（**推断**）；成交 17.9M 股 |
| **Hygon Information Technology 海光信息** | 688041.SS（科创板） | 国产 GPU / CPU / STAR | 186.37 | **+18.045%**（涨停） | **国产 GPU 链爆发**；本日无公司层面新事件核实；52 周 153.33–395.17 | 国产 DCU/CPU + 信创；与 NVIDIA 出口管制背景（本 wiki 记录）；本日 +18%（**推断**）；成交 43.1M 股 |
| **Dawning Information Industry 中科曙光** | 603019.SS（沪） | AI 服务器 / 算力 / SH | 76.05 | **+9.994%**（涨停） | **算力链共振**；本日无公司层面新事件核实 | AI 服务器 + 存储 + 国产算力；本日涨停（**推断**）；成交 41M 股 |
| **iFLYTEK CO., LTD. 科大讯飞** | 002230.SZ（深） | 大模型 / AI 应用 / SZ | 35.95 | **+6.172%** | **大模型/语音 AI 链**；本日无公司层面新事件核实；52 周 33.76–67.50 | 国产大模型 + 教育/办公/车载 AI 应用（**推断**）；成交 33.9M 股 |
| **360 Security Technology 三六零** | 601360.SS（沪） | AI 安全 / 大模型 / SH | 7.56 | **+5.734%** | **AI 应用/安全链**；本日无公司层面新事件核实 | 360 大模型 + 安全 + 搜索；本日反弹（**推断**）；巨量成交 108.8M 股 |
| **Zhongji Innolight 中际旭创** | 300308.SZ（创业板） | **光模块 / 光通信** / ChiNext | 516.15 | **+19.985%**（涨停 20cm） | **光模块双雄之一涨停**；**AI 数据中心 / 算力链**；本日无公司层面新事件核实 | 全球光模块龙头；AI 算力互联刚需；估值高波动（**推断**）；成交 70.8M 股；52 周 377.96–1,416.88 |
| **Eoptolink Technology 新易盛** | 300502.SZ（创业板） | **光模块 / 光通信** / ChiNext | 226.84 | **+20.002%**（涨停 20cm） | **光模块双雄之一涨停**；**AI 数据中心**；本日无公司层面新事件核实 | 光模块龙头；AI 算力链（**推断**）；**巨量成交 130.4M 股**；52 周 152–618.87 |
| **NAURA Technology 北方华创** | 002371.SZ（深） | **半导体设备** / SZ | 527.38 | **+9.999%**（涨停） | **国产半导体设备链**；本日无公司层面新事件核实；"争做中国 ASML"背景（本 wiki 记录） | 刻蚀/沉积/清洗等国产替代；本日涨停（**推断**）；成交 11.9M 股 |
| **Advanced Micro-Fabrication Equipment (AMEC) 中微公司** | 688012.SS（科创板） | **半导体设备** / STAR | 269.10 | **+20.000%**（涨停 20cm） | **半导体设备暴发**；本日无公司层面新事件核实 | 刻蚀设备国产龙头；本日 +20%（**推断**）；成交 35.4M 股；52 周 171.95–500 |

---

## 6. 中概股（China ADR / 中国概念股）

> 数据：美股 Nov 27 收盘（USD）。注意与对应 H 股/A 股**价差与涨跌分化**。本日个股公司层面事件来源受限，**价量事实为主**。

### 6.1 电商 / 互联网平台

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（USD） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Alibaba Group 阿里巴巴（ADR）** | BABA | 电商 / 云 / AI / NYSE | 89.68 | **+3.965%** | 与 9988.HK +7.03% **分化**；本日无公司层面新事件核实；52 周 80.96–181.10 | 云 + AI + 电商 + 国际；本日双重上市分化（**推断**） |
| **PDD Holdings 拼多多** | PDD | 电商 / 社区团购 / NASDAQ | 88.43 | **+1.155%** | 本日无公司层面新事件核实 | 低价 + Temu 出海；本日温和（**推断**） |
| **JD.com 京东** | JD | 电商 / 物流 / AI / NASDAQ | 27.35 | **+3.677%** | 本日无公司层面新事件核实；本 wiki 记录 JD AI 选股关注（未本日重核） | 自营物流 + AI；本日强于大盘（**推断**） |
| **Baidu 百度（ADR）** | BIDU | 搜索 / AI / 大模型 / NASDAQ | 63.49 | **~0.00%** | 与 9888.HK +4.77% **分化**；本日无公司层面新事件核实 | AI 搜索 + 文心；ADR 当日持平（**推断**） |
| **NetEase 网易（ADR）** | NTES | 游戏 / 互联网 / NASDAQ | 106.85 | **+2.484%** | 与 9999.HK +3.84% 同向；本日无公司层面新事件核实 | 游戏 + 内容；本日反弹（**推断**） |
| **KE Holdings 贝壳** | BEKE | 居住服务 / 新房 / NYSE | 18.56 | **+1.754%** | 本日无公司层面新事件核实 | 房地产交易平台；非科技/AI 主线但中概；本日反弹（**推断**） |
| **Trip.com Group 携程** | TCOM | 在线旅游 / AI / NASDAQ | 40.69 | **−0.465%** | 本日无公司层面新事件核实 | 出行平台 + AI；本日唯一小跌（**推断**） |
| **Full Truck Alliance 满帮** | YMM | 货运撮合 / NYSE | 9.12 | **+2.357%** | 本日无公司层面新事件核实 | 物流平台；本日反弹（**推断**） |
| **Vipshop Holdings 唯品会** | VIPS | 折扣电商 / NYSE | 13.18 | **+1.307%** | 本日无公司层面新事件核实 | 折扣零售；本日小涨（**推断**） |

### 6.2 教育 / 生活 / 内容 / 出行 / 其他

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（USD） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Kanzhun / BOSS直聘** | BZ | 招聘 / 人力资源 / NASDAQ | 15.24 | **+6.276%** | 本日无公司层面新事件核实；前一日亦大涨 | 招聘平台 + AI 简历/匹配；本日强于大盘（**推断**） |
| **RLX Technology 雾芯科技** | RLX | 智能硬件 / 电子烟 / NYSE | 1.62 | **+1.25%** | 本日无公司层面新事件核实 | 非核心科技/AI；智能硬件；低价（**推断**） |
| **Tencent Music 腾讯音乐** | TME | 音乐 / 内容 / NYSE | 10.10 | **+5.87%** | 本日无公司层面新事件核实；与腾讯 0700.HK 联动 | 音乐 + 直播 + AI 内容；本日强于大盘（**推断**） |
| **Bilibili 哔哩哔哩** | BILI | 视频社区 / 内容 / NASDAQ | 12.20 | **+6.737%** | 本日无公司层面新事件核实；52 周 10.00–36.40 | UGC + 广告 + AI 内容；本日强于大盘（**推断**） |

---

## 7. 中概新能源 / 电动汽车 + A 股新能源

### 7.1 电动车 / 新能源车链

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价 | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Tesla 特斯拉** | TSLA（NASDAQ） | EV / AI / Robotaxi / 机器人 | 400.00 USD | **+5.22%** | 见 §2；Robotaxi/FSD + SpaceX-Tesla 合并讨论为本 wiki 既有背景（未本日重核） | EV + AI + 机器人 + 自动驾驶（**推断**） |
| **BYD Company 比亚迪** | 002594.SZ（A）/ 1211.HK（H）/ BYDDF（OTC ADR） | EV / 电池 / 出海 | A 76.13 CNY / H 59.00 HKD / ADR 7.59 USD | A **+3.409%** / H **+3.691%** / ADR **+0.13%（极薄）** | 本日无公司层面新事件核实；三地联动上涨；BYDDF OTC 流动性极薄 | 全球新能源车龙头 + 垂直整合电池；三地联动（**推断**） |
| **Li Auto 理想汽车** | LI（NASDAQ） | EV / 智能驾驶 | 12.42 USD | **+4.545%** | 本日无公司层面新事件核实；本 wiki 记录 Robotaxi/自动驾驶讨论（未本日重核） | 增程/纯电 + 智能座舱；本日反弹（**推断**） |
| **XPeng 小鹏汽车** | XPEV（NYSE） | EV / 智能驾驶 / 机器人 | 9.28 USD | **+3.226%** | 本日无公司层面新事件核实；本 wiki 记录小鹏机器人/自动驾驶（未本日重核） | 智能驾驶 + XNGP + 机器人子公司（**推断**） |
| **NIO 蔚来** | NIO（NYSE） | EV / 自动驾驶 | 2.85 USD | **+5.948%** | 本日无公司层面新事件核实；本 wiki 记录自动驾驶交付/财报节点（未本日重核） | 换电 + 自动驾驶；本日强反弹（**推断**）；低价高波动 |
| **ZEEKR 极氪** | ZK（NASDAQ）/ 2498.HK | EV / 智能驾驶 | 未获取 | 未获取 | **NASDAQ `ZK` 返回空数据；`2498.HK` 实为速腾聚创 Robosense 而非极氪**（数据源命名不一致） | **无法核实，不臆造** |
| **Xiaomi 小米集团（含小米SU7）** | 1810.HK | 手机 / EV / AI / 港交所 | 27.80 HKD | **+4.511%** | **小米SU7** 纳入视角；本日无公司层面新事件核实 | "人车家" + EV + AI（**推断**） |

### 7.2 A 股新能源（电池 / 光伏）

| 公司（中英文） | 股票代码 | 板块 / 交易所 | 今日价（CNY） | 涨跌幅 | 热点事件 | 投资逻辑 |
|---|---|---|---|---|---|---|
| **Contemporary Amperex Technology (CATL) 宁德时代** | 300750.SZ（创业板） | 动力电池 / ChiNext | 215.89 | **+5.714%** | 本日无公司层面新事件核实；新能源链回暖 | 全球动力电池龙头；储能延伸（**推断**）；巨量成交 72.5M 股 |
| **Sungrow Power Supply 阳光电源** | 300274.SZ（创业板） | 逆变器 / 储能 / ChiNext | 77.26 | **+9.279%** | 本日无公司层面新事件核实；储能/逆变器强势 | 光伏逆变器 + 储能 + 欧美出海（**推断**）；巨量成交 73.3M 股 |
| **LONGi Green Energy 隆基绿能** | 601012.SS（沪） | 光伏 / SH | 10.97 | **+2.619%** | 本日无公司层面新事件核实 | 光伏硅片龙头；周期敏感（**推断**）；巨量成交 97.3M 股 |
| **BYD Company 比亚迪** | 002594.SZ | EV / 电池 | 76.13 | +3.409% | 见 §7.1 | — |

---

## 8. AI 热点主题

> 标注 **[已核实]** = 本次抓取到可查来源；**[wiki 背景]** = 本 wiki 既有条目记录、本日未重核；**[推断]** = 基于价量的分析。

| 主题 | 核心标的（代码） | 市场反应 | 投资逻辑 / 事件 |
|---|---|---|---|
| **新模型发布（New model releases）** | NVDA / 云厂商 / 中国大模型 | 本日无"新模型发布"硬事件在本次抓取源中核实；NVDA 治理事件主导 NVDA 价格 | **[已核实]** 今日无新鲜模型发布；**[wiki 背景]** 最近已记录：OpenAI GPT-6.2 系统卡（11-23）、Google Gemini 4 Neon（11-18）、Anthropic Fable 5.2/Mythos 5.2、Alibaba Qwen4-Max、Moonshot Kimi K3.1 Pro、NVIDIA Nemotron 3.5 Super（见 [[synthesis/2026-11-25/tech-report-digest]]）；今日 arXiv 子报告见 [[synthesis/2026-11-29/arxiv-ai-search]]。**模型发布→应用/算力需求**逻辑 **[推断]** |
| **AI 资本开支 / Capex & 财报（AI capex / earnings）** | NVDA / MSFT / AMZN / GOOGL / META / ORCL / 腾讯 / 阿里 | NVDA +0.80%（盘后 −0.46%）；MSFT +0.60%、AMZN +3.96%、META +3.13%、ORCL +3.13%；港股平台股普涨 | **[已核实]** NVDA 股息 + 治理 + $500B 融资叙事；**[wiki 背景]** NVIDIA Q3 FY27（11-18）营收 $115.8B +103%、数据中心 $107.6B +110%、Q4 指引 $130B±3%、Vera Rubin 出货（见 [[synthesis/2026-11-18/investment-daily]]，本日未重核）；**AI Capex→算力链**传导 **[推断]** |
| **Anthropic IPO** | ANT/Anthropic（私有） | 本日未核实状态 | **[已核实]** Yahoo "IPO Watch: Anthropic" 主题；**[wiki 背景]** 本 wiki 记录 Anthropic IPO 讨论（未本日重核）；"Anthropic falls below IPO price…" 为本 wiki 既有标题记录 |
| **数据中心（Data centers）** | NVDA / AMD / AVGO / TSM / 中际旭创 / 新易盛 / 中芯 / 寒武纪 / 海光 / 北方华创 / 联想 | AI 算力链 + 光模块 + 设备 + 服务器全面走强；SMIC +16.4% | **[已核实]** NVDA 数据中心叙事文章；**[推断]** AI 算力扩张→光模块/芯片/设备/服务器/地产电力链条受益 |
| **算力租赁（GPU Cloud / Compute rental）** | CoreWeave（CRWV）、Nebius（NBIS）、Oracle（ORCL） | CRWV +3.71%、NBIS +5.26%；"CRWV +20%" 为文章标题口径 | **[已核实]** CRWV 文章 + 价量；**[推断]** NVIDIA 背书 + 算力租赁纯暴露 + 高波动；ORCL 算力合约 **[wiki 背景]** |
| **自动驾驶（Autonomous driving / Robotaxi / FSD）** | TSLA / NIO / XPEV / LI / WRD（文远知行）/ 小鹏 | TSLA +5.22%、NIO +5.95%、XPEV +3.23%、LI +4.55%、WRD +7.30% | **[已核实]** WRD 文章 "WeRide Stock Revenue Jumps While Losses Continue" + 价量；**[wiki 背景]** Robotaxi/FSD 讨论；**[推断]** 商业化落地 vs 亏损博弈 |
| **机器人（Robotics）** | 优必选 9880.HK、速腾聚创 2498.HK、Tesla Optimus、小鹏 | 9880.HK +10.73%、2498.HK(Robosense) +5.61%；TSLA +5.22% | **[已核实]** 价量；**[推断]** 具身智能 + 传感器（LiDAR）+ 人形机器人；**注意 2498.HK=速腾聚创，非极氪** |
| **AI 应用（AI applications）** | PLTR / CRM / SNOW / 科大讯飞 / 三六零 / 腾讯 / 阿里 / 百度 / BILI / TME | PLTR +5.24%、CRM +0.51%、SNOW +3.20%、科大讯飞 +6.17%、三六零 +5.73%、BILI +6.74%、TME +5.87% | **[已核实]** 价量；**[wiki 背景]** 腾讯 AI + 连接支付发布等；**[推断]** AI 变现落地逻辑 |

---

## 9. 跨市场投资逻辑

- **休市日 + 周五收盘共振**：今天周日无交易；美股（Nov 26 假期后首个交易日）+ 港股 + A 股（周五）**同步大涨、VIX 大跌**，呈现"风险偏好修复"。S&P +1.60%、Nasdaq +2.31%、HSI +2.11%、SSEC +3.73%。
- **AI 算力链是主线**：美股 NVDA 生态（AMD/AVGO/TSM/PLTR/CRWV/NBIS）+ 港股中芯/联想/优必选/商汤 + A 股国产算力/光模块/设备**跨市场共振**。尤其 A 股 **光模块双雄 +20% 涨停、半导体设备 +10/+20% 涨停、国产 GPU +18% 涨停**。中芯国际放量 +16.4%。
- **国产替代与信创**：寒武纪/海光/中科曙光/北方华创/中微/中芯/商汤/科大讯飞/三六零 + 美对华出口管制背景（**部分为本 wiki 既有记录，未本日重核**）。
- **双重上市分化**：阿里 BABA +3.97% vs 9988.HK +7.03%；百度 BIDU ~0% vs 9888.HK +4.77%；比亚迪 A/H/ADR 三地联动但幅度不同；网易 NTES +2.48% vs 9999.HK +3.84%。
- **新能源回暖**：BYD/CATL/阳光电源/隆基 + LI/NIO/XPEV + 小米 + 特斯拉，新能源链普遍反弹；但 TCOM/BEKE 等非科技中概分化。
- **治理与资本结构**：NVDA 黄仁勋回归 + 股息 + 巨额 AI 融资叙事；Anthropic IPO Watch；与"最差月份/估值"警示并存。
- **口径与数据噪声**：本环境多处源口径不一致、`websearch` 不可用、中文源编码问题；所有数字以本次抓取为准并标注，**不构成投资建议**。

---

## 10. 风险提示与数据局限

1. **休市**：今日 2026-11-29 周日；三大市场休市；数据为 Nov 27 收盘 + 抓取时盘后/页面快照；美股 Nov 26 感恩节休市。
2. **来源受限**：`websearch` cancelled；无独立交叉核验；A 股/港股个股公司层面事件来源受限，多为**价量事实 + 推断**；中文源 GBK 编码未转码。
3. **口径矛盾**：Yahoo `regularMarketChangePercent` / 相邻收盘自算 / `fulldayChangePercent` / `chartPreviousClose` 不一致；指数 `^GSPC` prev-close 矛盾；NVDA 周内数值与本 wiki 既有条目不一致；已逐项标注。
4. **标的缺失**：C3.ai（C3AI/CXO 404）；极氪 `ZK` 空数据；`2498.HK` 实为 Robosense；BYDDF 极薄 OTC；`^SSEC` 404→`000001.SS`。
5. **涨停/高波动**：多只 A 股 +18~+20%（涨停），追高风险；估值高位（寒武纪/中际旭创/新易盛/中微/中芯等）；美股 AI 高波动（CRWV/NBIS 52 周区间大）。
6. **热点≠基本面**：单日价量 + 标题级新闻不等于公司基本面改善；部分"热点事件"为文章标题口径而非公告；**投资逻辑多为推断**。
7. **不构成投资建议**。

---

## 11. 来源

- Yahoo Finance chart API：`https://query1.finance.yahoo.com/v8/finance/chart/{sym}?interval=1d&range=5d`（sym 含 `NVDA`,`AAPL`,`MSFT`,`GOOGL`,`AMZN`,`META`,`TSLA`,`AMD`,`PLTR`,`AVGO`,`TSM`,`CRM`,`ORCL`,`SNOW`,`CRWV`,`NBIS`,`WRD`,`BABA`,`PDD`,`JD`,`BIDU`,`NTES`,`BEKE`,`TCOM`,`YMM`,`VIPS`,`BZ`,`RLX`,`TME`,`BILI`,`LI`,`XPEV`,`NIO`,`ZK`,`BYDDF`,`0700.HK`,`9988.HK`,`3690.HK`,`1810.HK`,`9888.HK`,`9999.HK`,`1024.HK`,`0981.HK`,`0992.HK`,`0020.HK`,`1211.HK`,`2498.HK`,`9880.HK`,`688256.SS`,`688041.SS`,`603019.SS`,`002230.SZ`,`601360.SS`,`300308.SZ`,`300502.SZ`,`002371.SZ`,`688012.SS`,`002594.SZ`,`300750.SZ`,`300274.SZ`,`601012.SS`,`^GSPC`,`^IXIC`,`^HSI`,`000001.SS`）
- Yahoo Finance 页面：`https://finance.yahoo.com/quote/{sym}`、`.../quote/{sym}/news/`、`.../quote/NVDA`（盘后/股息/YTD）、`.../topic/anthropic-ipo`（nav 主题）、市场横幅（Dow/Russell/VIX/10Y/Gold/BTC/Oil）
- 新浪财经：`https://finance.sina.com.cn/realstock/company/sh688256/nc.shtml`（GBK；仅结构/数字，不逐字引用）
- 本 wiki 既有（作"已记录背景"，非本日重核）：[[synthesis/2026-11-25/tech-report-digest]]、[[synthesis/2026-11-25/investment-daily]]、[[synthesis/2026-11-24/investment-daily]]、[[synthesis/2026-11-18/investment-daily]]、[[synthesis/2026-11-29/arxiv-ai-search]]、[[synthesis/2026-11-29/conference-digest]]

**不构成投资建议。**
