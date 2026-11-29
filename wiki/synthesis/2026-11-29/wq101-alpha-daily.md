---
title: WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-11-29
type: synthesis
created: 2026-11-29
updated: 2026-11-29
sources: []
tags: [wq101-alpha-daily, worldquant, wq101, alphas, factor-investing, quantitative-screening, momentum, reversal, volatility, volume-price, mean-reversion, trend, us-equities, large-cap, daily-digest]
---

# WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-11-29

> **Using preferences from `/Users/admin/Documents/work/opensource/karpathy-wiki/EXTEND.md`.**
>
> **数据基准 / As-of：** 美股最新已完成交易日 **2026-11-27**（Black Friday **半日交易**，13:00 ET 提前收盘）；报告日 **2026-11-29 为周日，美股休市**。因子使用 **regular-session 收盘**，**不使用盘前/盘后、不使用 2026-11-29 数据**；市场热点为 RSS/行情快照级信息，**未逐篇核验全文**。
>
> **性质：** 基于 WorldQuant 101 Alpha 因子逻辑的 **横截面量化筛选代理**，**非公式化回测、非实时报价、非投资建议**。分数只反映短窗口技术因子；基本面与事件仅作人工复核，**不计入数值评分**。

---

## 0. 执行摘要（TL;DR）

- **Top 1：AMP（Ameriprise Financial，美国 Ameriprise 财富管理）**，综合评分 **8.7**，核心因子 **Alpha#41 趋势强度 + Alpha#30 波动率**；市值约 **$43.84B**，regular close **$507.12**，2026-11-27 当日 **+0.42%**。
- **结构：** 本轮 Top 20 偏 **“趋势确认 + 9 日反转 + 量价共振 + 均值回复”**，**不是纯动量榜**。**Energy 与 Financials 合计 11 席**，Health Care 5 席，其余为 Information Technology / Industrials / Technology / Utilities。
- **因子频次（Top 20 双计匹配）：** Alpha#41 **10**；Alpha#53 **9**；Alpha#30 **7**；Alpha#1 **7**；Alpha#6 **4**；Alpha#19 **3**。**无股票以单一因子完全独占，多为 2–4 因子共振。**
- **市场背景：** 2026-11-27 三大指数共同反弹，S&P 500 **+1.60%**、Nasdaq **+2.31%**、Dow **+1.18%**，Russell 2000 **+1.71%**；VIX **−11.16% 至 23.81**；10Y **+1.82% 至 4.936**。板块 ETF 以 **XLK +2.80%**、XLY +2.11%、XLC +1.99% 领涨。
- **主要风险：** 短窗口因子对 **半日交易成交量、个股异常波动、公司事件** 敏感；**超跌≠反转**；**日线 VWAP 代理**；**用户改写公式与原版 WorldQuant 101 不完全一致**；能源受油价/地缘影响，医疗受监管/财报影响，金融受利率/信用影响。

---

## 1. 市场概览：今日热点 / 主要指数 / 板块轮动

### 1.1 主要指数（2026-11-27 regular close，Yahoo `v8/finance/chart`）

| 指标 | 数值 | 日变动 | 说明 |
|------|------|--------|------|
| S&P 500 (^GSPC) | 7,297.49 | **+1.60%** | 7,222.60 → 7,297.49；Nasdaq/Fed/假日后反弹 |
| Nasdaq Composite (^IXIC) | 24,129.50 | **+2.31%** | AI/科技与半导体反弹；NVDA/Jensen Huang 相关新闻 |
| Dow Jones (^DJI) | 50,774.94 | **+1.18%** | 价值/工业与高位现金流链条相对稳健 |
| Russell 2000 (^RUT) | 2,750.30 | **+1.71%** | 小盘风险偏好改善 |
| CBOE VIX (^VIX) | 23.81 | **−11.16%** | 恐慌缓解，但仍处较高位 |
| 10-Year Treasury (^TNX) | 4.936 | **+1.82%** | 收益率上行，对高估值/高负债资产形成压制 |

### 1.2 今日美股热点（Yahoo Finance 行情 + RSS 头条；**非全文核实**）

- **大反弹 / 周度修复：** Yahoo RSS 头条包括 “Huge Market Rebound Shows Why It Pays to Stay Invested”“S&P 500, Nasdaq End Best Week...” 等；但同源也有 “S&P 500 Recently Fell to Its Lowest Level Since the 2022 Bear Market” 与 “Worst November Since 2008” 等风险提示。**短窗口反弹不等于趋势反转。**
- **AI / 半导体：** Jensen Huang 返回 Capitol Hill；NVIDIA 治理反转后的 AI 交易回吐与修复；RSS 提及 NVIDIA/AMD/AVGO 等；**本报告只以日线因子检验，不因新闻热度直接加分。**
- **利率 / 美联储：** “The Federal Reserve sends a troubling signal” 与 10Y 上行；对金融、REIT、高估值成长形成逆风，也解释部分防御/价值标的的相对强势。
- **Black Friday / Thanksgiving：** 2026-11-26 休市，2026-11-27 Black Friday **半日交易**；Retail/Consumer 关注度上升，但 **半日成交量会扭曲 Alpha#6/#12/#30 等量能因子**。
- **能源：** RSS/板块数据显示 Energy 相对强势；油价、diesel、地缘风险、Goldman 对 Brent 的下调预期等消息需与商品价格一起看。
- **医疗保健：** Medicare Advantage / CMS Star Ratings、财报日、监管/诉讼新闻；技术因子反弹不代表基本面改善。

### 1.3 板块轮动

**板块 ETF（2026-11-27 日变动，Yahoo chart；State Street Select Sector SPDR）：**

| 排名 | 板块 | ETF | 日变动 |
|------|------|-----|--------|
| 1 | Information Technology | XLK | **+2.80%** |
| 2 | Consumer Discretionary | XLY | **+2.11%** |
| 3 | Communication Services | XLC | **+1.99%** |
| 4 | Materials | XLB | **+1.84%** |
| 5 | Industrials | XLI | **+1.60%** |
| 6 | Energy | XLE | **+1.26%** |
| 7 | Financials | XLF | **+1.15%** |
| 8 | Real Estate | XLRE | **+0.64%** |
| 9 | Consumer Staples | XLP | **+0.41%** |
| 10 | Health Care | XLV | **+0.28%** |
| 11 | Utilities | XLU | **+0.28%** |

**本报告因子口径（n=298 大中盘池）：** 本模型选出的 Top 20 明显偏向 **Energy / Financials / Health Care**；但当日价格口径 **XLK 领涨**。这说明：**因子排名 ≠ 当日价格排名**；Alpha#19/#30/#41/#53 等短窗口信号会偏向超跌修复、盘中结构和趋势确认。

**Top 20 板块汇总（来源板块口径，见 §5 的来源差异）：**

| 板块 | 数量 | 代表 |
|------|------|------|
| Financials | 4 | AMP, PNC, COF, BRK-B |
| Energy | 7 | PSX, DVN, OXY, CVX, COP, VLO, XOM |
| Health Care | 5 | ELV, IQV, INSM, HUM, CI |
| Utilities | 1 | EPD（Nasdaq 标 Utilities；业务实为 Energy/MLP，见 §5） |
| Information Technology | 1 | MSFT |
| Industrials | 1 | UBER |
| Technology | 1 | RBLX（Nasdaq 标 Technology；GICS 常归 Communication Services，见 §5） |

**业务修正口径下：** Energy 8、Financials 4、Health Care 5、Information Technology 1、Industrials 1、Communication Services 1 = 20；EPD 不再单列 Utilities。数值评分不因板块分类变化而改变。

---

## 2. 方法与评分公式（透明可复现）

### 2.1 数据来源

- **全市场候选池：** [Nasdaq screener](https://www.nasdaq.com/market-activity/stocks/screener) `api.nasdaq.com/api/screener/stocks?tableonly=true&limit=25&offset=0&download=true`；本次取回 **7,372** 行；`asOf` 字段为空，按抓取时间 **2026-11-29** 使用。**不是审计后的成分股名单。**
- **日线 OHLCV：** [Yahoo Finance chart](https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=1d&range=1y) `query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=1d&range=1y`；**近 1 年**；**原始价，非 adjclose**；**不使用 intraday/pre/post**；`volume=null → 0`；丢弃 O/H/L/C 缺失日。
- **基本面/事件：** [Yahoo Finance quote](https://finance.yahoo.com/quote/MSFT) 页面字段（Market Cap、PE(TTM)、EPS(TTM)、Earnings Date est.、Forward Dividend & Yield、1y Target Est、Beta）+ [Yahoo RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=MSFT&region=US&lang=en-US) 头条；**未读原始财报/8-K/电话会议全文，不构成事件验证。**
- **板块：** Nasdaq sector + S&P 500 GICS 映射尝试；**GICS 与 Nasdaq 不一致时单独标注**。中文译名为译，非公司官方。
- **websearch：** 本环境 `websearch` 返回 cancelled，改用 **Nasdaq + Yahoo chart + Yahoo quote + Yahoo RSS**；事实来源以上述可取回数据为准。

### 2.2 候选池与过滤

1. **市值 > $10B**：Nasdaq `marketCap ≥ $10,000,000,000`。
2. **美国上市普通股**：`country=United States` 或空值；排除明确境外注册；排除 ETF/ETN/基金/Warrant/Right/Unit/Preferred/Preference/Depositary/“when issued”/Acquisition Corp/SPAC/notes/bonds 等；排除 `$`、`-P`、`.X`、`.W`、`.R`、`.U` 等份额/衍生后缀；`/` 与 `.` 的 share class 映射到 Yahoo `-`（如 `BRK/B → BRK-B`）。
3. **Top 300**：按 Nasdaq `marketCap` 降序取前 300。
4. **数据完整性**：要求 **≥60 根日线**、最新 regular-session 日线 = **2026-11-27**、**7 个因子全部可计算**。
5. **实际参与排名 n = 298**；初始 300 中 **ANT**（仅 6 根日线）与 **VYLR**（仅 41 根日线）被剔除。**未剔除个股纯粹因为当日下跌。**
6. **2026-11-27 半日交易**：保留该日 regular session；**半日低成交会影响 volume 因子**，见风险。**盘后价格不纳入。**

### 2.3 WorldQuant 101 因子（用户指定 7 个；诚实重构说明）

记号：`close/open/high/low/volume`；`vwap`；`returns=close/prev_close−1`；`delta(x,d)=x−delay(x,d)`；`delay`；`correlation`=Pearson；`stddev`=总体标准差；`rank`；`scale`；`sign`。**所有最终排名使用 2026-11-27 横截面。**

| Alpha | 用户给定逻辑 | 本报告实际计算 | 高值含义 / 打分 |
|-------|--------------|----------------|------------------|
| **#1 动量** | `Rank(Correlation(Delay(close,1), close, 10))` | `pearson(close[t-10..t-1], close[t-9..t])` → cross-sectional `rank` | 价格自相关/持续性强 |
| **#6 开盘-量能** | `Correlation(open, volume, 10)` | `pearson(open[t-9..t], volume[t-9..t])`；**用户未写外层 rank，为打分做横截面 rank，raw 保留** | 开盘价与成交量同向 |
| **#12 量价背离** | `sign(delta(volume,1)) * (-1 * delta(close,1))` | `sign(V[t]-V[t-1]) * -(close[t]-close[t-1])`；`ΔV=0→0` → `rank` | 放量+跌价 / 缩量+涨价 |
| **#19 均值回复** | `(-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10))))`（**原文括号不配平**） | 重构：`-1 * rank( stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)) )`；**两步 rank** | 低波动 + close<open + 低开收相关 → 回复压力 |
| **#30 波动率** | `((-1 * rank(2*scale(rank(X)) - scale(rank(delta(close,3))))) * sum(volume,5))`，`X=((close-low)-(high-close))/(high-low)*volume`（**原文括号不配平**） | 重构并简化：`core=-1*rank(2*scale_l1(rank(X))-scale_l1(rank(delta(close,3))))`；`raw=core*sum(volume,5)`；`scale` 为当前横截面 **L1 归一化**；**打分按 raw 横截面 rank**；**非原版 WQ #30、非完整原版两步时序 scale** | 波动结构 + 高成交；**raw 大负看 pct** |
| **#41 趋势强度** | `((high*low)^0.5) - vwap` | `sqrt(high*low) - vwap_proxy`；`vwap_proxy=(high+low+close)/3`；**免费日线无真日内 VWAP** → `rank` | 典型中枢 > VWAP |
| **#53 反转** | `-1 * Delta((((close-low)-(high-close))/(close-low)),9)` | `r=(close-low-(high-close))/(close-low)`；`-(r[t]-r[t-9])`；`close-low==0→NA` → `rank` | 9 日盘中相对位置改善 |

### 2.4 与原版 WorldQuant 101 的差异（重要）

- 用户明确给出的 **#1/#6/#19/#30** 与 Kakushadze (2016) 原版 WorldQuant 101 **不完全一致**；**本报告一律以用户给定公式为准**，不声称与 WorldQuant 商业引擎输出一致。
- 原版 **#1** 不是用户版 `Rank(Correlation(Delay(close,1),close,10))`；原版 **#6** 带 `-1`，用户去掉；原版 **#19/#30** 与用户改写不同；**#12/#41/#53 与原版一致**。
- 用户 **#19/#30 原文括号不配平**，本报告采用自然配平读法并明确两步 `rank/scale`；若本意不同，需用 raw 复核。
- **#41 的 `vwap` 用 `(H+L+C)/3` 代理**；日线无真日内 VWAP，数值略偏。
- **#30 raw 为大负数**；只看 raw 符号会误判，应看横截面 pct。
- **不是原版 WQ101 全库回测**；只实现用户点名的 7 个因子。

### 2.5 综合评分

- 每个因子做 **横截面 average-tie rank**，输出 **0–1 percentile**；**n+1 归一化**；缺失因子剔除后等权平均；本 Top 20 均 **7/7**。
- **综合评分（1–10）= round(1 + 9 × mean(7 个 percentile), 1)**。
- **composite_pct = mean(7 个 percentile)**；按 `composite_pct` 降序取 Top 20。
- **匹配 Alpha = percentile 最高的 1–2 个**；用户要求输出 1–2 个核心因子，本报告取 **2 个**。
- **方向/强度标签：** pct ≥0.90 **极强**；0.75–0.90 **强**；0.50–0.75 **中**；<0.50 **弱**；并给 **raw 原始值符号**。**高 pct ≠ raw 必正**（尤其 #19/#30/#53）。
- **不加权、不做行业中性、不做风控、不做择时、不含基本面/估值/质量；不构成投资建议。**

### 2.6 选股流程对应

1. **今日热点/主要指数/板块轮动** → §1。
2. **个股技术信号（成交量/价格趋势/波动率）** → §2.3–2.5。
3. **中大盘（市值 > $10B）基本面与近期事件** → §3 + §5；**市值过滤见 §2.2；基本面不计入数值分；事件未逐篇核验。**
4. **WorldQuant 101 逻辑打分排序** → §2.4–2.5。
5. **输出 Top 20** → §3 + §4 + §5 + §6。

---

## 3. Top 20 排名表

| 排名 | 股票代码 | 公司名称（中英文） | 板块 | 市值 | 综合评分(1-10) | 匹配 Alpha 因子 |
|------|----------|-------------------|------|------|---------------|-----------------|
| 1 | **AMP** | Ameriprise Financial（美国 Ameriprise 财富管理 / 埃默普赖斯金融） | Financials | $43.84B | **8.7** | **#41 趋势强度、#30 波动率** |
| 2 | **PNC** | PNC Financial Services（美国 PNC 金融服务集团 / 宾夕法尼亚国民银行） | Financials | $87.43B | **8.2** | **#53 反转、#1 动量** |
| 3 | **PSX** | Phillips 66（菲利普斯 66） | Energy | $92.10B | **8.0** | **#1 动量、#53 反转** |
| 4 | **MSFT** | Microsoft（微软） | Information Technology | $3.638T | **8.0** | **#19 均值回复、#41 趋势强度** |
| 5 | **ELV** | Elevance Health（艾利万斯医疗） | Health Care | $84.16B | **7.9** | **#41 趋势强度、#30 波动率** |
| 6 | **IQV** | IQVIA（IQVIA / 爱华医疗信息技术） | Health Care | $41.40B | **7.9** | **#41 趋势强度、#19 均值回复** |
| 7 | **COF** | Capital One（第一资本金融） | Financials | $109.85B | **7.8** | **#1 动量、#41 趋势强度** |
| 8 | **INSM** | Insmed Incorporated（因斯姆德） | Health Care | $37.36B | **7.7** | **#30 波动率、#6 开盘-量能** |
| 9 | **HUM** | Humana（休门那） | Health Care | $48.80B | **7.7** | **#41 趋势强度、#30 波动率** |
| 10 | **DVN** | Devon Energy（德文能源） | Energy | $48.39B | **7.7** | **#53 反转、#1 动量** |
| 11 | **BRK-B** | Berkshire Hathaway（伯克希尔·哈撒韦 B 股） | Financials | $1.278T | **7.6** | **#30 波动率、#41 趋势强度** |
| 12 | **UBER** | Uber（优步） | Industrials | $135.48B | **7.6** | **#53 反转、#19 均值回复** |
| 13 | **OXY** | Occidental Petroleum（西方石油） | Energy | $53.95B | **7.6** | **#53 反转、#1 动量** |
| 14 | **CVX** | Chevron Corporation（雪佛龙） | Energy | $414.70B | **7.6** | **#30 波动率、#53 反转** |
| 15 | **COP** | ConocoPhillips（康菲石油） | Energy | $159.67B | **7.5** | **#6 开盘-量能、#53 反转** |
| 16 | **RBLX** | Roblox Corporation Class A（罗布乐思 A 股） | Technology* | $39.83B | **7.5** | **#30 波动率、#41 趋势强度** |
| 17 | **CI** | Cigna（信诺） | Health Care | $71.52B | **7.5** | **#53 反转、#41 趋势强度** |
| 18 | **VLO** | Valero Energy（瓦列罗能源） | Energy | $90.10B | **7.4** | **#1 动量、#6 开盘-量能** |
| 19 | **XOM** | ExxonMobil（埃克森美孚） | Energy | $645.21B | **7.4** | **#1 动量、#41 趋势强度** |
| 20 | **EPD** | Enterprise Products Partners L.P.（企业产品合伙人） | Utilities* / Energy** | $77.78B | **7.4** | **#6 开盘-量能、#53 反转** |

> 市值来源 **Nasdaq screener `marketCap`**；regular close 来源 **Yahoo chart 2026-11-27**；Yahoo quote 页面 market cap 略有差异。中文译名为译，非公司官方。**\*** **RBLX**：Nasdaq 标 Technology，GICS 常归 Communication Services，以来源标注。**\*\*** **EPD**：Nasdaq 标 Utilities，业务实为 Energy/MLP；**来源冲突已标注，不改变因子评分。**

---

## 4. 因子信号总览

- **最常出现匹配因子：** Alpha#41 趋势强度、Alpha#53 反转、Alpha#30 波动率、Alpha#1 动量、Alpha#6 开盘-量能、Alpha#19 均值回复。
- **系统性特征：** `pct(#41)/pct(#53)/pct(#30)` 高 → **趋势确认 + 9 日反转 + 波动结构** 主导；纯动量 #1 并非唯一驱动；`#19` 只有 3 席但 AMP/MSFT/IQV/UBER/CI 等多股辅助分高；`#6` 对 **Black Friday 半日成交** 敏感。
- **高 pct ≠ 一定上涨：** #19/#30 raw 常为负；#53 raw 可因 `close-low` 小而放大；#41 raw 可为负但 pct 仍在前列；**pct 是横截面相对排名，不是未来收益概率。**
- **无行业中性：** Energy/Financials/Health Care 聚集可能反映板块共振，也可能是同一板块短窗口风险暴露。

---

## 5. 逐股因子解读 + 基本面/事件 + 投资逻辑 + 风险（Top 20 详解）

> **因子口径：** `pct` = 2026-11-27 横截面 percentile（0–1，n=298）；`raw` = 原始值；`7/7` = 七因子全部可计算；**标签见 §2.5**。**当日涨跌为 regular session；不含盘后。** **基本面来自 Yahoo quote/RSS，未读原文，不计入评分。**

### 1) AMP — Ameriprise Financial（美国 Ameriprise 财富管理）｜Financials｜$43.84B｜评分 **8.7**
- **价格/流动性：** regular close **$507.12**；当日 **+0.42%**；3 日 **+2.65%**；10 日 **−1.24%**；3 月 **−9.33%**；量比 **0.49**；价 > 50SMA；7/7。
- **匹配因子：** **Alpha#41 趋势强度**（pct **0.99 极强**；raw **+0.759**）+ **Alpha#30 波动率**（pct **0.96 极强**；raw **−174,966**，看 pct）。
- **全部因子 pct：** #1 0.65 / #6 0.90 / #12 0.57 / #19 0.96 / #30 0.96 / #41 0.99 / #53 0.93。
- **基本面/事件：** PE(TTM) **11.37**；EPS(TTM) **44.59**；Forward Dividend & Yield **6.80 / 1.34%**；Earnings est. **Jan 28, 2027**；1y Target **545.18**；Beta **1.12**。**AM Best affirms ratings**；**LPL/Ameriprise settle advisor-recruiting dispute**（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/AMP) · [news](https://finance.yahoo.com/quote/AMP/news)
- **投资逻辑：** 财富管理龙头 + 利率回落后修复 + 盘中结构强 + 量价/均值回复辅助 + 低估值/分红；短窗口多因子共振。
- **风险提示：** 资管费率/资产收益敏感；市场波动率影响结算；法律和监管；**因子=短窗口代理，非基本面看多**。

### 2) PNC — PNC Financial Services（美国 PNC 金融服务集团）｜Financials｜$87.43B｜评分 **8.2**
- **价格/流动性：** close **$222.70**；当日 **+1.08%**；3 日 **+2.56%**；10 日 **−3.61%**；3 月 **−8.06%**；量比 **0.47**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#53 反转**（pct **0.92 强**；raw **+2.392**）+ **Alpha#1 动量**（pct **0.91 强**；raw **+0.859**）。
- **全部因子 pct：** #1 0.91 / #6 0.74 / #12 0.60 / #19 0.61 / #30 0.91 / #41 0.91 / #53 0.92。
- **基本面/事件：** PE(TTM) **11.73**；EPS(TTM) **18.98**；Forward Dividend & Yield **8.00 / 3.59%**；Earnings est. **Jan 15, 2027**；1y Target **263.57**；Beta **0.91**。**Goldman Sachs Financial Services Conference**；PNC names Brian LeBlanc Chief Economist；one-time equity award discussion（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/PNC) · [news](https://finance.yahoo.com/quote/PNC/news)
- **投资逻辑：** 区域银行/中型银行 + 9 日反转 + 价格自相关 + 低估值/高分红；价格虽 <50SMA，但短窗口结构修复。
- **风险提示：** 信用周期、商业地产、净息差、利率；低 50SMA 不等于趋势已反转；**分红不保证可持续**。

### 3) PSX — Phillips 66｜Energy｜$92.10B｜评分 **8.0**
- **价格/流动性：** close **$242.12**；当日 **+2.56%**；3 日 **+2.07%**；10 日 **−7.91%**；3 月 **−0.77%**；量比 **0.57**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#1 动量**（pct **0.98 极强**；raw **+0.917**）+ **Alpha#53 反转**（pct **0.84 强**；raw **+1.050**）。
- **全部因子 pct：** #1 0.98 / #6 0.77 / #12 0.78 / #19 0.54 / #30 0.72 / #41 0.83 / #53 0.84。
- **基本面/事件：** Yahoo quote 可取：PE(TTM) **7.57**；EPS(TTM) **31.98**；Forward Dividend & Yield **5.32 / 2.20%**；Earnings **Feb 3, 2027**；1y Target **287.11**；Beta **0.67**；**油价/炼油价差/燃料需求**；**Valero/Marathon refining-margin** 相关头条；**本条 PSX 专属原文事件未逐篇核验**。[Yahoo quote](https://finance.yahoo.com/quote/PSX) · [news](https://finance.yahoo.com/quote/PSX/news)
- **投资逻辑：** 综合能源/炼油龙头 + 价格自相关 + 9 日结构改善 + 低 PE/分红；与能源板块轮动共振。
- **风险提示：** 油价、diesel/gasoline 价差、库存、地缘、炼油利用率；**低 PE 不代表低波动**；能源顺周期。

### 4) MSFT — Microsoft（微软）｜Information Technology｜$3.638T｜评分 **8.0**
- **价格/流动性：** close **$492.85**（regular；Yahoo 盘后另有报价，**不纳入**）；当日 **+0.60%**；3 日 **+0.07%**；10 日 **−5.76%**；3 月 **−4.03%**；量比 **0.41**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#19 均值回复**（pct **0.99 极强**；raw **−0.0034**）+ **Alpha#41 趋势强度**（pct **0.98 极强**；raw **+0.566**）。
- **全部因子 pct：** #1 0.90 / #6 0.78 / #12 0.66 / #19 0.99 / #30 0.25 / #41 0.98 / #53 0.88。
- **基本面/事件：** PE(TTM) **25.58**；EPS(TTM) **19.27**；Forward Dividend & Yield **3.92 / 0.80%**；Earnings est. **Jan 27, 2027**；1y Target **637.36**；Beta **1.04**；**AI/半导体反弹**；**Jensen Huang Capitol Hill**；**未取得 MSFT 专属当日重大新闻，未读全文**。[Yahoo quote](https://finance.yahoo.com/quote/MSFT) · [news](https://finance.yahoo.com/quote/MSFT/news)
- **投资逻辑：** 软件基础设施 + AI 资本开支/云业务 + 均值回复 + 趋势中枢偏强；3 月回调后的短窗口修复。
- **风险提示：** 估值对利率敏感；AI capex 回报未验证；#30 pct 弱；**价<50SMA**；**Alpha#19 raw 接近 0 不代表强上涨**。

### 5) ELV — Elevance Health（艾利万斯医疗）｜Health Care｜$84.16B｜评分 **7.9**
- **价格/流动性：** close **$393.22**；当日 **+0.90%**；3 日 **+3.60%**；10 日 **−8.53%**；3 月 **−0.31%**；量比 **0.33**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#41 趋势强度**（pct **0.96 极强**；raw **+0.445**）+ **Alpha#30 波动率**（pct **0.95 极强**；raw **−234,988**，看 pct）。
- **全部因子 pct：** #1 0.80 / #6 0.75 / #12 0.70 / #19 0.31 / #30 0.95 / #41 0.96 / #53 0.92。
- **基本面/事件：** PE(TTM) **16.55**；EPS(TTM) **23.76**；Forward Dividend & Yield **6.88 / 1.75%**；Earnings est. **Jan 28, 2027**；1y Target **482.38**；Beta **0.63**。**CMS proposed Star Ratings changes**；**Medicare Advantage payment risk**；Elevance down 12.4% since last earnings report discussion（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/ELV) · [news](https://finance.yahoo.com/quote/ELV/news)
- **投资逻辑：** 受管医疗龙头 + 防御属性 + 盘中结构/趋势修复 + Medicare 政策风险已被价格消化部分。
- **风险提示：** Medicare Advantage/Star Ratings；监管与医疗成本；价<50SMA；**#19 弱**；**基本面风险未验证**。

### 6) IQV — IQVIA｜Health Care｜$41.40B｜评分 **7.9**
- **价格/流动性：** close **$249.39**；当日 **−0.69%**；3 日 **−1.00%**；10 日 **−8.01%**；3 月 **−4.72%**；量比 **0.66**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#41 趋势强度**（pct **0.99 极强**；raw **+0.707**）+ **Alpha#19 均值回复**（pct **0.99 极强**；raw **−0.0067**）。
- **全部因子 pct：** #1 0.91 / #6 0.91 / #12 0.04 / #19 0.99 / #30 0.73 / #41 0.99 / #53 0.79。
- **基本面/事件：** PE(TTM) **30.56**；EPS(TTM) **8.16**；no dividend；Earnings est. **Feb 11, 2027**；1y Target **312.00**；Beta **1.16**；**临床研究/数据分析/销售服务业务**；**具体近期事件未取得**。[Yahoo quote](https://finance.yahoo.com/quote/IQV) · [news](https://finance.yahoo.com/quote/IQV/news)
- **投资逻辑：** 医疗数据/临床外包 + 均值回复 + 趋势中枢偏强 + 当日小跌后结构仍强。
- **风险提示：** 高 PE；医药研发周期/客户预算；**#12 极弱**；价<50SMA；**缺乏近期事件验证**。

### 7) COF — Capital One｜Financials｜$109.85B｜评分 **7.8**
- **价格/流动性：** close **$184.93**；当日 **+1.32%**；3 日 **+2.73%**；10 日 **−4.48%**；3 月 **−14.25%**；量比 **0.31**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#1 动量**（pct **0.94 强**；raw **+0.886**）+ **Alpha#41 趋势强度**（pct **0.89 强**；raw **+0.156**）。
- **全部因子 pct：** #1 0.94 / #6 0.79 / #12 0.61 / #19 0.54 / #30 0.78 / #41 0.89 / #53 0.72。
- **基本面/事件：** PE(TTM) **11.33**；EPS(TTM) **16.32**；Forward Dividend & Yield **3.20 / 1.73%**；Earnings **Jan 19, 2027**；1y Target **252.61**；Beta **1.09**；**信用卡/消费金融/商业银行**；**具体近期事件未取得**。[Yahoo quote](https://finance.yahoo.com/quote/COF) · [news](https://finance.yahoo.com/quote/COF/news)
- **投资逻辑：** 低 PE 金融 + 价格自相关 + 盘中中枢 + 3 月回调后的修复；3 月弱但短窗口改善。
- **风险提示：** 信用卡违约/消费信贷周期；净息差；监管资本；价<50SMA；**3 月 −14.25%**。

### 8) INSM — Insmed Incorporated（因斯姆德）｜Health Care｜$37.36B｜评分 **7.7**
- **价格/流动性：** close **$170.44**；当日 **+0.08%**；3 日 **+14.32%**；10 日 **+44.36%**；3 月 **+43.78%**；量比 **0.64**；价 > 50SMA；7/7。
- **匹配因子：** **Alpha#30 波动率**（pct **0.99 极强**；raw **−0.0**，看 pct）+ **Alpha#6 开盘-量能**（pct **0.98 极强**；raw **+0.627**）。
- **全部因子 pct：** #1 0.95 / #6 0.98 / #12 0.20 / #19 0.45 / #30 0.99 / #41 0.78 / #53 0.89。
- **基本面/事件：** PE(TTM) 不适用；EPS(TTM) **−2.81**；no dividend；Earnings est. **Feb 18, 2027**；1y Target **178.11**；Beta **0.81**；**ARIKAYCE**；**brensocatib phase 3 bronchiectasis / phase 2 others**；**treprostinil phase 3/2**；**未读临床原文**。[Yahoo quote](https://finance.yahoo.com/quote/INSM) · [news](https://finance.yahoo.com/quote/INSM/news)
- **投资逻辑：** 罕见病/呼吸系统管线 + 强动量/开盘-量能/盘中结构 + 3 月强势；但基本面仍在亏损。
- **风险提示：** **二元临床/监管风险**；PE 不适用；EPS 负；**追高风险**；**3 月 +43.78% 已透支**；**因子反转信号不等于公司成功**。

### 9) HUM — Humana（休门那）｜Health Care｜$48.80B｜评分 **7.7**
- **价格/流动性：** close **$405.46**；当日 **−0.26%**；3 日 **+5.68%**；10 日 **−8.61%**；3 月 **+5.17%**；量比 **0.25**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#41 趋势强度**（pct **0.97 极强**；raw **+0.487**）+ **Alpha#30 波动率**（pct **0.94 强**；raw **−287,580**，看 pct）。
- **全部因子 pct：** #1 0.68 / #6 0.88 / #12 0.05 / #19 0.82 / #30 0.94 / #41 0.97 / #53 0.88。
- **基本面/事件：** PE(TTM) **39.67**；EPS(TTM) **10.22**；Forward Dividend & Yield **3.54 / 0.87%**；Earnings **Feb 10, 2027**；1y Target **510.40**；Beta **0.64**。**Medicare Advantage**；**TrumpCare/Medicare policy discussion**；**Humana cancer-care model**；**profit cushion/thin margin discussion**（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/HUM) · [news](https://finance.yahoo.com/quote/HUM/news)
- **投资逻辑：** 受管医疗 + Medicare policy + 盘中结构 + 均值回复；3 月强但价<50SMA。
- **风险提示：** Medicare/监管；医疗成本；**profit cushion 薄**；高 PE；**#12 极弱**；**因子不含 FFO/医疗质量**。

### 10) DVN — Devon Energy｜Energy｜$48.39B｜评分 **7.7**
- **价格/流动性：** close **$42.84**；当日 **+0.92%**；3 日 **+4.62%**；10 日 **−7.33%**；3 月 **−9.52%**；量比 **0.66**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#53 反转**（pct **0.98 极强**；raw **+13.195**）+ **Alpha#1 动量**（pct **0.92 强**；raw **+0.862**）。
- **全部因子 pct：** #1 0.92 / #6 0.73 / #12 0.29 / #19 0.78 / #30 0.63 / #41 0.85 / #53 0.98。
- **基本面/事件：** PE(TTM) **9.96**；EPS(TTM) **4.30**；Forward Dividend & Yield **1.28 / 2.99%**；Earnings **Feb 16, 2027**；1y Target **59.81**；Beta **0.48**。**DVN slips below 50-day & 200-day SMA** headline; oil exposure; dividend/high implied volatility discussion（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/DVN) · [news](https://finance.yahoo.com/quote/DVN/news)
- **投资逻辑：** E&P + 9 日盘中结构改善 + 价格自相关 + 低 PE/分红 + 能源板块轮动。
- **风险提示：** 油价波动；capex/储量；**below 50/200 SMA**；**#53 raw 大不等于 raw 价格上涨**；**低 beta 不等于低商品风险**。

### 11) BRK-B — Berkshire Hathaway（伯克希尔·哈撒韦 B 股）｜Financials｜$1.278T｜评分 **7.6**
- **价格/流动性：** close **$580.79**；当日 **+0.25%**；3 日 **+1.47%**；10 日 **−1.53%**；3 月 **+15.01%**；量比 **0.46**；价 > 50SMA；7/7。
- **匹配因子：** **Alpha#30 波动率**（pct **0.96 强**；raw **−224,964**，看 pct）+ **Alpha#41 趋势强度**（pct **0.93 强**；raw **+0.271**）。
- **全部因子 pct：** #1 0.86 / #6 0.55 / #12 0.48 / #19 0.51 / #30 0.96 / #41 0.93 / #53 0.87。
- **基本面/事件：** PE(TTM) **16.21**；EPS(TTM) **35.82**；no dividend；Earnings est. **Nov 9, 2026（已过，不视为未来事件）**；1y Target **564.67**；Beta **0.57**；**insurance/freight/utilities/diversified holdings**；**具体近期事件未取得**。[Yahoo quote](https://finance.yahoo.com/quote/BRK-B) · [news](https://finance.yahoo.com/quote/BRK-B/news)
- **投资逻辑：** 多元化金融/保险 + 稳健资本 + 盘中结构 + 趋势中枢 + 3 月强势；非纯增长。
- **风险提示：** 1y Target 低于现价；保险/投资组合波动；信用/利率；**BRK-A/BRK-B share class 差异需复核**；**不含现金流/保险储备分析**。

### 12) UBER — Uber（优步）｜Industrials｜$135.48B｜评分 **7.6**
- **价格/流动性：** close **$66.63**；当日 **+0.42%**；3 日 **+4.00%**；10 日 **−3.60%**；3 月 **−15.47%**；量比 **0.40**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#53 反转**（pct **0.96 极强**；raw **+5.043**）+ **Alpha#19 均值回复**（pct **0.93 强**；raw **−0.060**）。
- **全部因子 pct：** #1 0.84 / #6 0.69 / #12 0.26 / #19 0.93 / #30 0.59 / #41 0.89 / #53 0.96。
- **基本面/事件：** PE(TTM) **38.96**；EPS(TTM) **1.71**；no dividend; Earnings est. **Feb 3, 2027**; 1y Target **98.16**; Beta **1.31**。**Uber takes 87% stake / move closer to Delivery Hero acquisition**；**takeover clears shareholder hurdle**；**$14.8B massive takeover**（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/UBER) · [news](https://finance.yahoo.com/quote/UBER/news)
- **投资逻辑：** 出行/配送平台 + 短窗口反转/均值回复 + 盘中结构 + 并购可能；3 月回调后修复。
- **风险提示：** 高 PE/盈利薄；消费周期；自动驾驶；**并购融资/监管/整合**；价<50SMA；**GICS/Nasdaq 板块口径差异**。

### 13) OXY — Occidental Petroleum（西方石油）｜Energy｜$53.95B｜评分 **7.6**
- **价格/流动性：** close **$54.17**；当日 **+0.41%**；3 日 **+2.79%**；10 日 **−7.25%**；3 月 **−8.32%**；量比 **0.36**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#53 反转**（pct **0.96 极强**；raw **+4.978**）+ **Alpha#1 动量**（pct **0.93 强**；raw **+0.874**）。
- **全部因子 pct：** #1 0.93 / #6 0.81 / #12 0.23 / #19 0.85 / #30 0.54 / #41 0.82 / #53 0.96。
- **基本面/事件：** PE(TTM) **12.01**；EPS(TTM) **4.51**；Forward Dividend & Yield **1.12 / 2.07%**；Earnings est. **Feb 17, 2027**；1y Target **70.63**；Beta **0.15**。**Berkshire cut Chevron but kept Occidental**；oil prices; Energy lag discussion（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/OXY) · [news](https://finance.yahoo.com/quote/OXY/news)
- **投资逻辑：** E&P + 低 PE + 9 日反转 + 价格自相关 + 能源轮动；低 beta 但商品仍敏感。
- **风险提示：** 油价；capex/债务；地缘；**低 beta 不等于无风险**；价<50SMA。

### 14) CVX — Chevron Corporation（雪佛龙）｜Energy｜$414.70B｜评分 **7.6**
- **价格/流动性：** close **$212.45**；当日 **+0.71%**；3 日 **+3.05%**；10 日 **−1.80%**；3 月 **+5.25%**；量比 **0.53**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#30 波动率**（pct **0.98 极强**；raw **−133,754**，看 pct）+ **Alpha#53 反转**（pct **0.98 极强**；raw **+8.511**）。
- **全部因子 pct：** #1 0.54 / #6 0.37 / #12 0.49 / #19 0.81 / #30 0.98 / #41 0.94 / #53 0.98。
- **基本面/事件：** PE(TTM) **15.60**；EPS(TTM) **13.62**；Forward Dividend & Yield **7.12 / 3.35%**；Earnings est. **Jan 29, 2027**；1y Target **241.62**；Beta **0.45**。**oil price shock**；**Chevron leads oil-price shock theme**；**Goldman Brent falling roughly $10 next year on supply glut**；**Exxon/Chevron bad news for oil**（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/CVX) · [news](https://finance.yahoo.com/quote/CVX/news)
- **投资逻辑：** 综合石油 + 盘中结构/9 日反转 + 均值回复 + 低 PE/高分红 + 3 月强势。
- **风险提示：** 油价供给过剩/价格下跌；炼油价差；地缘；**分红受油价影响**；价<50SMA。

### 15) COP — ConocoPhillips（康菲石油）｜Energy｜$159.67B｜评分 **7.5**
- **价格/流动性：** close **$136.80**；当日 **+1.32%**；3 日 **+3.49%**；10 日 **−2.32%**；3 月 **+4.95%**；量比 **0.41**；价 < 50SMA（略破 50SMA）；7/7。
- **匹配因子：** **Alpha#6 开盘-量能**（pct **0.95 强**；raw **+0.335**）+ **Alpha#53 反转**（pct **0.86 强**；raw **+1.374**）。
- **全部因子 pct：** #1 0.52 / #6 0.95 / #12 0.53 / #19 0.65 / #30 0.71 / #41 0.85 / #53 0.86。
- **基本面/事件：** PE(TTM) **14.22**；EPS(TTM) **9.62**；Forward Dividend & Yield **3.72 / 2.72%**；Earnings **Feb 4, 2027**；1y Target **152.70**；Beta **0.16**。**COP or WHD value**; **ConocoPhillips could be bargain after 133% run**; **Var Energi equity raise to fund COP deal**（RSS，未读全文；非 COP 全文）。[Yahoo quote](https://finance.yahoo.com/quote/COP) · [news](https://finance.yahoo.com/quote/COP/news)
- **投资逻辑：** 纯 E&P + 开盘-量能 + 9 日反转 + 低 PE/分红 + 3 月强势。
- **风险提示：** 油价；资本开支/债务；地缘；价<50SMA；**1y Target 低于现价**；**事件只部分验证**。

### 16) RBLX — Roblox Corporation Class A（罗布乐思 A 股）｜Technology* / Communication Services†｜$39.83B｜评分 **7.5**
- **价格/流动性：** close **$57.38**；当日 **+3.15%**；3 日 **+11.09%**；10 日 **+11.59%**；3 月 **+48.92%**；量比 **0.68**；价 > 50SMA；7/7。
- **匹配因子：** **Alpha#30 波动率**（pct **0.93 强**；raw **−371,579**，看 pct）+ **Alpha#41 趋势强度**（pct **0.88 强**；raw **+0.153**）。
- **全部因子 pct：** #1 0.79 / #6 0.66 / #12 0.53 / #19 0.61 / #30 0.93 / #41 0.88 / #53 0.66。
- **基本面/事件：** PE 不适用；EPS(TTM) **−1.41**；no dividend; Earnings est. **Feb 4, 2027**; 1y Target **50.53**; Beta **1.53**。**GTA VI modest headwind vs engagement**; **Oppenheimer says GTA VI hasn't dented engagement, lifts target to $55**; **ValueAct sold out of Roblox**; **Cathie Wood/fund flows**（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/RBLX) · [news](https://finance.yahoo.com/quote/RBLX/news)
- **投资逻辑：** 平台型用户/参与度 + 动量 + 盘中结构 + 3 月强势；**纯因子入选，不等于已盈利。**
- **风险提示：** EPS 负；PE 不适用；高 beta；**GTA VI / 内容竞争**；**机构增减持**；**板块来源冲突**；**3 月 +48.92% 追高风险**。
- **\* 板块：** Nasdaq Technology；**† GICS 常归 Communication Services**；**不改变因子计算。**

### 17) CI — Cigna（信诺）｜Health Care｜$71.52B｜评分 **7.5**
- **价格/流动性：** close **$272.12**；当日 **+0.25%**；3 日 **+0.61%**；10 日 **−8.15%**；3 月 **−2.42%**；量比 **0.84**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#53 反转**（pct **0.99 极强**；raw **+65.035**）+ **Alpha#41 趋势强度**（pct **0.98 极强**；raw **+0.532**）。
- **全部因子 pct：** #1 0.97 / #6 0.33 / #12 0.36 / #19 0.62 / #30 0.81 / #41 0.98 / #53 0.99。
- **基本面/事件：** PE(TTM) **11.97**；EPS(TTM) **22.74**；Forward Dividend & Yield **6.24 / 2.29%**；Earnings **Feb 4, 2027**；1y Target **344.40**；Beta **0.25**。**Medicare/healthcare sector pressure**; **ETFs net sellers**; **UBS Healthcare Conference update**; **community-impact/complex-conditions strategy**（RSS，未读全文；部分新闻非 CI 专属）。[Yahoo quote](https://finance.yahoo.com/quote/CI) · [news](https://finance.yahoo.com/quote/CI/news)
- **投资逻辑：** 受管医疗 + 低 PE + 9 日反转 + 趋势中枢 + 分红；**#53 raw 大但仍需看趋势/监管。**
- **风险提示：** Medicare/Medicare for All/监管；医疗成本；诉讼/欺诈风险；**#6 弱**；价<50SMA；**分红可持续性未验证**。

### 18) VLO — Valero Energy（瓦列罗能源）｜Energy｜$90.10B｜评分 **7.4**
- **价格/流动性：** close **$329.39**；当日 **+1.98%**；3 日 **−0.00%**；10 日 **−12.15%**；3 月 **−6.52%**；量比 **0.30**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#1 动量**（pct **0.99 极强**；raw **+0.941**）+ **Alpha#6 开盘-量能**（pct **0.81 强**；raw **+0.062**）。
- **全部因子 pct：** #1 0.99 / #6 0.81 / #12 0.78 / #19 0.45 / #30 0.56 / #41 0.61 / #53 0.80。
- **基本面/事件：** PE(TTM) **7.35**；EPS(TTM) **44.84**；Forward Dividend & Yield **4.80 / 1.46%**；Earnings **Jan 28, 2027**；1y Target **413.47**；Beta **0.55**。**Crude sliding but diesel isn't**; **Phillips 66 vs Valero dividend**; **refining margins**（RSS，未读全文）。[Yahoo quote](https://finance.yahoo.com/quote/VLO) · [news](https://finance.yahoo.com/quote/VLO/news)
- **投资逻辑：** 炼油龙头 + 价格自相关 + 开盘-量能 + diesel/refining margin + 低 PE/分红。
- **风险提示：** 油价与成品油价差；库存；炼厂事故/维护；**10 日 −12.15%**；价<50SMA；**低 PE 不等于低风险**。

### 19) XOM — ExxonMobil（埃克森美孚）｜Energy｜$645.21B｜评分 **7.4**
- **价格/流动性：** close **$160.18**；当日 **+1.33%**；3 日 **+2.09%**；10 日 **−5.65%**；3 月 **+2.21%**；量比 **0.55**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#1 动量**（pct **0.90 强**；raw **+0.853**）+ **Alpha#41 趋势强度**（pct **0.84 强**；raw **+0.078**）。
- **全部因子 pct：** #1 0.90 / #6 0.58 / #12 0.56 / #19 0.64 / #30 0.65 / #41 0.84 / #53 0.83。
- **基本面/事件：** PE(TTM) **16.26**；EPS(TTM) **9.85**；Forward Dividend & Yield **4.28 / 2.67%**；Earnings est. **Jan 29, 2027**；1y Target **184.18**；Beta **0.14**。**XOM boosts Angola prospects with Kizomba redevelopment & new discovery**; oil performance; **Goldman supply-glut/Brent forecast**; **Exxon/Chevron bad news for oil**（RSS，未读全文；部分为板块级）。[Yahoo quote](https://finance.yahoo.com/quote/XOM) · [news](https://finance.yahoo.com/quote/XOM/news)
- **投资逻辑：** 综合石油巨头 + 价格自相关 + 趋势中枢 + 低 PE/分红 + 资源增加；能源防御/顺周期双属性。
- **风险提示：** 油价/供给过剩；地缘；债务；**价<50SMA**；**1y Target 高于现价但不保证**；**部分新闻为板块级**。

### 20) EPD — Enterprise Products Partners L.P.（企业产品合伙人）｜Utilities* / Energy**｜$77.78B｜评分 **7.4**
- **价格/流动性：** close **$36.28**；当日 **+0.61%**；3 日 **+1.77%**；10 日 **−2.95%**；3 月 **−7.02%**；量比 **0.35**；价 < 50SMA；7/7。
- **匹配因子：** **Alpha#6 开盘-量能**（pct **0.96 强**；raw **+0.400**）+ **Alpha#53 反转**（pct **0.85 强**；raw **+1.264**）。
- **全部因子 pct：** #1 0.83 / #6 0.96 / #12 0.23 / #19 0.83 / #30 0.57 / #41 0.73 / #53 0.85。
- **基本面/事件：** PE(TTM) **11.93**；EPS(TTM) **3.04**；Forward Dividend & Yield **2.24 / 6.17%**；Earnings est. **Feb 2, 2027**；1y Target **41.67**；Beta **0.46**。**MLP pipeline**; **distribution growth**; **high-yield pipeline stocks**; **high-dividend retirement**（RSS，未读全文；部分为板块级）。[Yahoo quote](https://finance.yahoo.com/quote/EPD) · [news](https://finance.yahoo.com/quote/EPD/news)
- **投资逻辑：** 能源基础设施/MLP + 开盘-量能 + 9 日反转 + 高分红 + 稳定现金流预期。
- **风险提示：** 油气/运费；利率/融资；监管；**K-1 税务结构**；**Nasdaq 标 Utilities vs 业务 Energy**；价<50SMA；**分红覆盖需看 DCF/AFFO，本因子不含**。
- **\* 板块：** Nasdaq Utilities；**\*\* 业务修正为 Energy/MLP**；**来源冲突已标注。**

---

## 6. 按板块分类汇总

### 6.1 Financials（4）
- **AMP, PNC, COF, BRK-B**。共同点：利率/信用敏感 + 短窗口反转/趋势；AMP/PNC/COF 低估值，BRK-B 多元化。**优势：** 分红与防御属性；**风险：** 信用周期、净息差、监管。

### 6.2 Energy（8，业务修正口径）
- **PSX, DVN, OXY, CVX, COP, VLO, XOM, EPD**。共同点：商品周期 + 能源板块轮动 + 量价/反转；EPD 是 MLP 基础设施。**优势：** 低 PE/分红与短窗口动量；**风险：** 油价、炼油价差、地缘、capex、税务（EPD K-1）。

### 6.3 Health Care（5）
- **ELV, IQV, INSM, HUM, CI**。共同点：监管与医疗成本 + 技术修复；INSM 是亏损 biotech，不应与其他医疗巨头同等看待。**优势：** 防御 + 部分低 PE/分红；**风险：** Medicare Advantage、Star Ratings、临床/诉讼、EPS 质量。

### 6.4 Information Technology（1）
- **MSFT**。**优势：** AI/云 + 软件现金流 + 均值回复/趋势；**风险：** 利率敏感、AI capex 回报、#30 弱、价<50SMA。

### 6.5 Industrials（1）
- **UBER**。**优势：** 出行/配送平台 + 反转/均值回复 + 并购；**风险：** 高 PE、消费周期、自动驾驶、并购监管/整合。

### 6.6 Technology / Communication Services（1）
- **RBLX**。**优势：** 用户平台 + 动量 + 盘中结构；**风险：** EPS 负、高 beta、GTA VI/内容竞争、机构增减持、板块来源冲突。

### 6.7 Utilities / Energy MLP source conflict（1）
- **EPD**。**优势：** 管道/MLP + 高分红 + 开盘-量能 + 反转；**风险：** 利率、监管、K-1、商品价格；**来源标 Utilities，业务修正 Energy。**

---

## 7. 投资者检查清单（不是买入指令）

1. **确认数据时点：** 因子 as-of **2026-11-27 regular close**；报告日 **2026-11-29 周日休市**；**不含盘后**；**Black Friday 半日成交**。
2. **确认公式口径：** 用户 #1/#6/#19/#30 与原版 WQ101 不同；#19/#30 原文括号不配平；#41 VWAP 代理；#30 raw 不直读。
3. **复核市值与板块：** Nasdaq vs Yahoo 差异；**RBLX/EPD 板块冲突**；share class `BRK-B`；**非审计成分股**。
4. **补充基本面：** 原始财报/8-K/10-Q、现金流、债务、ROIC、利润率、分红覆盖、FFO/AFFO（REIT/MLP）、临床/监管原文。
5. **补充风险：** 交易成本、滑点、流动性、仓位、止损、行业上限、相关性、财报/事件日历、宏观利率/油价/监管。
6. **等待确认：** 短窗口因子不是未来收益保证；**尤其 INSM/RBLX 高动量、EPD MLP 风格、CI #53 raw 大、#30 raw 大负**；需人工复核。
7. **不是投资建议：** 本报告为研究/因子筛选，**不保证收益、不构成买卖建议**；应在用户自身风险承受能力与合规要求下独立判断。

---

## 8. 风险与限制

- **短窗口：** 多数因子 5/9/10/20 日窗口；不能代表长期投资价值。
- **半日交易：** 2026-11-27 Black Friday 半日；volume 偏低，**Alpha#6/#12/#30** 可能失真；**未做 sensitivity 回测**。
- **日线 VWAP 代理：** Alpha#41 用 `(H+L+C)/3`，非真日内 VWAP。
- **公式诚实性：** #19/#30 原文括号不配平；#30 简化 `scale`；**#1/#6/#19/#30 用户改写 ≠ 原版 WQ101**。
- **原始价格：** 非 adjusted close；未调整分红/拆股对长期因子的影响；虽有 `events=div,split` 请求，**因子仍用原始价**。
- **数据质量：** Yahoo/Nasdaq 免费源；**screener vs chart 价格/市值轻微不同**；未用付费实时源；**未逐票人工核对公司公告**。
- **候选池偏差：** Nasdaq screener → cap 过滤 → top300；**并非全美股、并非 S&P500 成分**；**survivorship bias 未处理**；历史不足剔除。
- **板块偏差：** 无行业中性；Energy/Financials/Health Care 聚集；**RBLX/EPD 板块来源冲突**。
- **基本面未纳入数值评分：** PE/EPS/目标价/分红/事件仅作复核；**Yahoo 目标价/财报日 est. 不是保证**；**RSS 非全文**。
- **已知排除：** ANT 仅 6 日线；VYLR 仅 41 日线；早前 BRK share-class 映射已修正为 `BRK/A→BRK-A; BRK/B→BRK-B`；**不静默丢弃，未进入 n=298**。
- **不是回测/不可直接交易：** 无交易成本、税费、滑点、融资、仓位、止损、回撤约束；**不构成投资建议。**

---

## 9. 复现说明

1. 抓取 Nasdaq screener → 过滤 `marketCap≥$10B` / US / common stock → top300。
2. 对每个 symbol 抓取 Yahoo `v8/finance/chart` `interval=1d&range=1y`。
3. 丢弃 O/H/L/C 缺失；`volume null→0`；原始价；trim to **2026-11-27**；要求 `n≥60` + 7/7 finite。
4. 计算 §2.3 的 7 个因子；cross-sectional average-tie rank；n=298；`scale_l1`；**score=1+9*mean(pcts)**。
5. 取 `composite_pct` 前 20；匹配因子取 pct top2；补 Yahoo quote + RSS 基本面/事件；**不用基本面改变排名**。

---

## Sources

- [Nasdaq screener](https://www.nasdaq.com/market-activity/stocks/screener)
- [Yahoo Finance chart API example](https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=1d&range=1y)
- [Yahoo Finance S&P 500](https://finance.yahoo.com/quote/%5EGSPC)
- [Yahoo Finance Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC)
- [Yahoo Finance Dow Jones](https://finance.yahoo.com/quote/%5EDJI)
- [Yahoo Finance Russell 2000](https://finance.yahoo.com/quote/%5ERUT)
- [Yahoo Finance VIX](https://finance.yahoo.com/quote/%5EVIX)
- [Yahoo Finance 10-Year Treasury](https://finance.yahoo.com/quote/%5ETNX)
- [Yahoo Finance S&P 500 news RSS](https://feeds.finance.yahoo.com/rss/2.0/headline?s=%5EGSPC&region=US&lang=en-US)
- [S&P 500 constituents source attempted](https://raw.githubusercontent.com/datasets/s-and-p-500-companies/main/data/constituents.csv)
- Kakushadze (2016), *101 Formulaic Alphas*: 本报告仅比较用户改写与原版；**本环境未重新下载原文全文**。

**Not financial advice.**
