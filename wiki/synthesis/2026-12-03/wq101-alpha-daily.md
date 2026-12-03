---
title: WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-12-03
type: synthesis
created: 2026-12-03
updated: 2026-12-03
sources: [yahoo-finance-chart-api, nasdaq-screener, yahoo-finance-quoteSummary, yahoo-rss]
tags: [wq101-alpha-daily, worldquant, alphas, factor-investing, momentum, reversal, volatility, volume-price, mean-reversion, trend, us-equities, large-cap, daily-digest]
---

# WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-12-03

> 数据基准：截至 **2026-12-02 美股收盘**（本报告于 2026-12-03 盘前生成；美股当日尚未开盘）。
> 数据来源：Yahoo Finance `v8/finance/chart`（interval=1d, range=1y 日线 OHLCV）+ NASDAQ screener（市值/板块/行业筛选）+ Yahoo Finance `quoteSummary`（基本面）+ Yahoo Finance RSS（近期事件/新闻）+ SPDR 行业 ETF（板块轮动）。`websearch` 在本环境不可用，改用等价 HTTPS 抓取。
> **因子为横截面代理计算，非原始 WorldQuant 公式回测**；用户给定的简化公式与原文献《101 Formulaic Alphas》存在差异处已标注。**不构成投资建议。**

---

## 1. 市场概览（美股快照，2026-12-02 收盘 / 2026-12-03 盘前）

| 指数 | 收盘 | 1日 | 5日 | 1月 | 3月 |
|------|------|-----|-----|-----|-----|
| S&P 500 (^GSPC) | 7,401.26 | −0.04% | +2.78% | −1.86% | −3.46% |
| Nasdaq 综合 (^IXIC) | 24,689.01 | −0.45% | +4.03% | −1.89% | −5.83% |
| Dow Jones (^DJI) | 51,257.32 | +0.63% | +2.48% | −1.40% | −3.40% |
| Russell 2000 (^RUT) | 2,781.24 | +0.55% | +3.59% | −0.88% | −5.82% |
| VIX | 18.38 | −4.57% | −35.03% | −11.76% | +26.50% |
| 10年期美债 (^TNX) | 5.08% | +0.44% | +3.51% | +3.72% | +5.84% |

**今日美股热点（2026-12-02 收盘 + 2026-12-03 盘前，Yahoo Finance RSS + 行情）：**

- **S&P 500 连续第三个月下跌，11 月为 2008 年以来最差 November**；大型科技领跌。12-02 收盘：道指 7 连涨、医疗护盘，纳指/科技再遭抛售。12-03 盘前：Dow/S&P 期货小跌、Nasdaq 期货微涨。
- **价值回归 / 轮动离开 AI**："old-school win"，价值股涨、成长股跌；"Wall Street rotating away from AI"。医疗保健、必需消费、公用事业、工业相对抗跌；大型科技/半导体承压。
- **NVIDIA 监管风暴（12-03 周四）**：CEO 黄仁勋赴国会作证；传闻承认部分芯片被转运至中国；就非法芯片出口遭调查；"Nvidia faces more scrutiny"。
- **Fed 12 月议息 + 利率担忧**：10Y 升至 ~5.08%，"rate hike jitters"；美债收益率上行压制长久期成长股。
- **财报催化**：Salesforce（CRM）12-02 领涨财报效应股；Snowflake（SNOW）、MongoDB（MDB）、BlackBerry 受关注；UiPath 财报前走弱；Opendoor 受抵押贷款利率/房贷预期拖累。
- **VIX 回落但仍偏高**：单日 −4.57%，1月 −11.76%，但 3月 +26.50%；风险偏好未完全修复。

## 2. 板块轮动（SPDR 行业 ETF，2026-12-02）

| 板块 | ETF | 1日 | 5日 | 1月 | 3月 |
|------|-----|-----|-----|-----|-----|
| 通信服务 | XLC | -0.29% | +5.86% | +10.28% | -1.65% |
| 可选消费 | XLY | -0.04% | +3.09% | +2.71% | +5.66% |
| 公用事业 | XLU | +1.39% | +2.53% | +1.90% | +4.29% |
| 必需消费 | XLP | +1.27% | -0.23% | +0.92% | +7.18% |
| 工业 | XLI | +0.51% | +5.74% | +0.69% | -1.10% |
| 金融 | XLF | +0.65% | +1.96% | -0.61% | -0.78% |
| 医疗保健 | XLV | +1.69% | -0.48% | -0.41% | +6.30% |
| 房地产 | XLRE | +0.53% | +0.76% | +0.34% | +0.14% |
| 能源 | XLE | +0.87% | +5.28% | -5.37% | -2.24% |
| 原材料 | XLB | -0.27% | +2.77% | -3.93% | -2.63% |
| 信息技术 | XLK | -0.89% | +4.44% | -5.83% | -10.64% |

**轮动判断**：1月领涨=通信服务、可选消费、公用事业、必需消费、工业；3月领涨=必需消费、医疗保健、可选消费、公用事业；**信息技术 1月/3月双弱**。防御 + 价值占优。

## 3. 因子与打分方法（WorldQuant 101 实现）

基于用户给定的 6 个维度、7 个核心因子，对 **美股市值 > $10B 全市场股票池（889 只，NASDAQ screener 过滤，排除 ETF/基金/权证/优先股/打新单位等，剔除历史 < 30 个交易日者）** 做公式级计算：

- **Alpha#1 动量自相关** — `rank(correlation(delay(close,1), close, 10))`；动量 / Momentum。价格序列正自相关=趋势延续，分位越高越强
- **Alpha#6 开盘-成交量相关** — `correlation(open, volume, 10)`；动量 / Momentum。open 与 volume 正相关，分位越高越强（注：原文献 Alpha#6 含 -1×）
- **Alpha#12 量价背离** — `sign(delta(volume,1)) * (-1 * delta(close,1))`；量价背离 / Volume-Price。正值=量增价跌或量减价涨，WQ 看反转偏多
- **Alpha#19 均值回复** — `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion。分位越高=越超卖/回复压力越强
- **Alpha#30 波动率结构** — `(-1 * rank(2*scale(rank(W)) - scale(rank(delta(close,3))))) * sum(volume,5), W=((close-low)-(high-close))/(high-low)*volume`；波动率 / Volatility。分位越高=波动结构信号越强（原始值按成交量缩放，看分位）
- **Alpha#41 趋势强度** — `sqrt(high*low) - vwap`；趋势强度 / Trend。sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
- **Alpha#53 反转** — `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal。正值=9 日内收盘位置净转弱后反转偏多，分位越高越强

**算子约定**：`rank`=横截面百分位（0–1，池内 889 只）；`scale`=横截面 z 分（(x−mean)/std）；`delay/dts` 时序回溯；`delta(x,n)=x−x_{t−n}`；`stddev`/`sum` 为 n 日时序窗口；`sign`→{−1,0,1}；`vwap` 以**日典型价 (H+L+C)/3 近似**（日线无真实成交量加权均价）；**复权**：Yahoo `close` 已按拆股复权、未按分红复权；WQ101 因子用原始 OHLCV（与原文献一致），背景收益（1日/5日/1月/3月、RV20）用原始 close，`adjclose` 未用于因子；`correlation`=Pearson。

**综合评分（1–10）**：每因子取横截面百分位 pct，加权合成 composite：A1 0.20 + A6 0.10 + A12 0.15 + A19 0.15 + A30 0.15 + A41 0.15 + A53 0.10（合=1.0）；**score = 1 + 9 × composite_pct**，保留 1 位小数。缺失因子按 0.5（中性）填充。排名即 composite 降序。

**因子信号解读**：方向=当前因子原始值符号；强度=横截面分位（≥80% 强 / 50–80% 中 / <50% 弱）；每只股票列出 **1–2 个核心命中因子**（composite 贡献最高者）。

**中文名说明**：中文名为通用译名/意译（多数美股无官方中文名），英文全称以公司/SEC 登记为准。

**与原文献差异（诚实标注）**：用户给定公式为简化版。原《101 Formulaic Alphas》(Kakushadze 2016) 中 Alpha#1 为 `rank(Ts_ArgMax(SignedPower(...),5))−0.5`、Alpha#6 为 `−1*correlation(open,volume,10)`（本报告按用户给定**无 −1**）、Alpha#19 原为 `−1*sign(...)*(1+rank(1+sum(returns,250)))`、Alpha#30 原为 `(1−rank(...))*sum(volume,5)/sum(volume,20)`（用户版**无 /sum(volume,20)** → 原始值按成交量放大，本报告仅取其横截面分位）、Alpha#53/#41 与原文献一致。

---

## 4. Top 20 精选（逐股详解）

### 1. WSM — 威廉·索诺玛（Williams-Sonoma）

- **代码**：WSM　**公司（中/英）**：威廉·索诺玛（Williams-Sonoma）　**英文全称**：Williams-Sonoma Inc
- **板块**：可选消费（Consumer Discretionary）　**行业**：Home Furnishings
- **市值**：$22.5B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$192.01
- **涨跌**：1日 -3.86% / 5日 -10.22% / 1月 -25.99% / 3月 -13.40%　**量比(5/20日)**：1.10　**20日年化波动**：68%
- **基本面**：PE 19.5 / fwdPE 18.4 / 净利率 15.0% / 营收增速 5.8% / ROE 57.2% / 股息率 1.52% / beta 1.49
- **综合评分**：**8.9/10**（composite 分位 88.0%，Top-20 第 #1）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 132.903，**横截面分位 99.7%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.018，**横截面分位 98.3%（强）**；分位越高=越超卖/回复压力越强
- **投资逻辑**：综合 WQ101 因子分位 88.0%，命中 Alpha#53 反转、Alpha#19 均值回复；近1日 -3.86%、近21日 -25.99%、近63日 -13.40%；基本面：PE 19.5、净利率 15.0%、营收增速 5.8%、ROE 57.2%。
- **近期事件（Yahoo RSS）**：[Tue, 01 Dec] Williams-Sonoma reports port congestion in the US, higher transport costs；[Tue, 01 Dec] POTTERY BARN AND SONY PICTURES CELEBRATE THE 20TH ANNIVERSARY OF THE HOLIDAY WITH IN-STORE SCREENINGS；[Fri, 27 Nov] LOVE or WSM: Which Is the Better Value Stock Right Now?
- **风险提示**：20日年化波动率高达 68%；近月回撤 -26%，警惕 falling-knife / 反转失败；均值回复信号强但短线仍跌，需确认企稳。

### 2. AZO — 奥托佐恩（AutoZone）

- **代码**：AZO　**公司（中/英）**：奥托佐恩（AutoZone）　**英文全称**：AutoZone Inc
- **板块**：可选消费（Consumer Discretionary）　**行业**：Auto & Home Supply Stores
- **市值**：$51.1B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$3,175.13
- **涨跌**：1日 -1.42% / 5日 -5.38% / 1月 -2.39% / 3月 +8.20%　**量比(5/20日)**：1.09　**20日年化波动**：26%
- **基本面**：PE 20.8 / fwdPE 16.6 / 净利率 12.7% / 营收增速 5.6% / ROE —% / 股息率 0.00% / beta 0.37　（部分项缺失=未公开/不适用）
- **综合评分**：**8.8/10**（composite 分位 86.9%，Top-20 第 #2）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 8.559，**横截面分位 100.0%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
  - **Alpha#12 量价背离** `sign(delta(volume,1)) * (-1 * delta(close,1))`；量价背离 / Volume-Price；当前方向 **+**，原始值 45.860，**横截面分位 99.9%（强）**；正值=量增价跌或量减价涨，WQ 看反转偏多
- **投资逻辑**：综合 WQ101 因子分位 86.9%，命中 Alpha#41 趋势强度、Alpha#12 量价背离；近1日 -1.42%、近21日 -2.39%、近63日 +8.20%；基本面：PE 20.8、净利率 12.7%、营收增速 5.6%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] AutoZone (AZO) Stock May Be Fairly Priced On Cash Flow；[Tue, 01 Dec] Dear AutoZone Stock Fans, Mark Your Calendars for December 8；[Tue, 01 Dec] AutoZone earnings outlook improves as UBS sees sales momentum building
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 3. GKOS — 格劳科斯（Glaukos）

- **代码**：GKOS　**公司（中/英）**：格劳科斯（Glaukos）　**英文全称**：Glaukos Corporation
- **板块**：医疗保健（Health Care）　**行业**：Medical/Dental Instruments
- **市值**：$15.7B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$265.41
- **涨跌**：1日 +0.02% / 5日 +3.28% / 1月 +11.23% / 3月 +47.84%　**量比(5/20日)**：0.81　**20日年化波动**：59%
- **基本面**：PE — / fwdPE 188.7 / 净利率 -24.6% / 营收增速 58.0% / ROE -22.8% / 股息率 0.00% / beta 0.68　（部分项缺失=未公开/不适用）
- **综合评分**：**8.5/10**（composite 分位 83.3%，Top-20 第 #3）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 57.781，**横截面分位 98.5%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 1.738，**横截面分位 98.1%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 83.3%，命中 Alpha#53 反转、Alpha#41 趋势强度；近1日 +0.02%、近21日 +11.23%、近63日 +47.84%；基本面：净利率 -24.6%、营收增速 58.0%、ROE -22.8%。
- **近期事件（Yahoo RSS）**：[Sat, 28 Nov] Glaukos (GKOS) Stock Gets Fair Value Bump After Q3 Driven Analyst Target Increases；[Fri, 27 Nov] Why Is Glaukos (GKOS) Up 7.2% Since Last Earnings Report?；[Fri, 27 Nov] Glaukos Stock Is Up 45% This Fall. Too Far?
- **风险提示**：20日年化波动率高达 59%；净利润为负；ROE 为负。

### 4. JBHT — J.B.亨特运输（J.B. Hunt Transport Services）

- **代码**：JBHT　**公司（中/英）**：J.B.亨特运输（J.B. Hunt Transport Services）　**英文全称**：J.B. Hunt Transport Services Inc
- **板块**：工业（Industrials）　**行业**：Trucking Freight/Courier Services
- **市值**：$22.1B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$237.50
- **涨跌**：1日 -1.03% / 5日 +6.28% / 1月 +6.12% / 3月 -8.73%　**量比(5/20日)**：0.97　**20日年化波动**：31%
- **基本面**：PE 32.4 / fwdPE 24.1 / 净利率 5.1% / 营收增速 20.4% / ROE 18.8% / 股息率 0.75% / beta 1.26
- **综合评分**：**8.4/10**（composite 分位 82.5%，Top-20 第 #4）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 0.663，**横截面分位 93.9%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
  - **Alpha#30 波动率结构** `(-1 * rank(2*scale(rank(W)) - scale(rank(delta(close,3))))) * sum(volume,5), W=((close-low)-(high-close))/(high-low)*volume`；波动率 / Volatility；当前方向 **−**，原始值 ≈-593091（按成交量缩放，仅看方向/分位），**横截面分位 93.7%（强）**；分位越高=波动结构信号越强（原始值按成交量缩放，看分位）
- **投资逻辑**：综合 WQ101 因子分位 82.5%，命中 Alpha#41 趋势强度、Alpha#30 波动率结构；近1日 -1.03%、近21日 +6.12%、近63日 -8.73%；基本面：PE 32.4、净利率 5.1%、营收增速 20.4%、ROE 18.8%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] JB Hunt fine-tunes freight billing with AI tool；[Wed, 25 Nov] ARCB or JBHT: Which Is the Better Value Stock Right Now?；[Wed, 25 Nov] J.B. Hunt Transport Stock: Is Wall Street Bullish or Bearish?
- **风险提示**：信号为统计代理，需结合基本面与事件确认。

### 5. FICO — 费埃哲（Fair Isaac Corporation，FICO）

- **代码**：FICO　**公司（中/英）**：费埃哲（Fair Isaac Corporation，FICO）　**英文全称**：Fair Isaac Corporation
- **板块**：信息技术（Technology）　**行业**：Business Services
- **市值**：$14.6B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$684.55
- **涨跌**：1日 -1.55% / 5日 -2.67% / 1月 -5.47% / 3月 -37.74%　**量比(5/20日)**：0.73　**20日年化波动**：34%
- **基本面**：PE 19.2 / fwdPE 13.4 / 净利率 32.9% / 营收增速 27.4% / ROE —% / 股息率 0.00% / beta 1.34　（部分项缺失=未公开/不适用）
- **综合评分**：**8.4/10**（composite 分位 81.8%，Top-20 第 #5）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.007，**横截面分位 99.4%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 2.565，**横截面分位 98.8%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 81.8%，命中 Alpha#19 均值回复、Alpha#41 趋势强度；近1日 -1.55%、近21日 -5.47%、近63日 -37.74%；基本面：PE 19.2、净利率 32.9%、营收增速 27.4%。
- **近期事件（Yahoo RSS）**：[Tue, 01 Dec] SoFi Bank, National Association Joins Growing Roster of FICO® Preferred Program Lenders；[Tue, 01 Dec] FICO Redefines Enterprise Fraud Defense With Real-Time Customer Context；[Tue, 01 Dec] Your Credit Score Runs Through One Company—Now It Trades at 18x P/E
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 6. WST — 西部制药服务（West Pharmaceutical Services）

- **代码**：WST　**公司（中/英）**：西部制药服务（West Pharmaceutical Services）　**英文全称**：West Pharmaceutical Services Inc
- **板块**：医疗保健（Health Care）　**行业**：Medical/Dental Instruments
- **市值**：$25.4B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$364.53
- **涨跌**：1日 -1.40% / 5日 -6.23% / 1月 -10.63% / 3月 +6.39%　**量比(5/20日)**：1.51　**20日年化波动**：31%
- **基本面**：PE 41.7 / fwdPE 35.1 / 净利率 18.8% / 营收增速 8.7% / ROE 21.2% / 股息率 0.28% / beta 1.14
- **综合评分**：**8.3/10**（composite 分位 81.5%，Top-20 第 #6）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 2.073，**横截面分位 98.3%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
  - **Alpha#1 动量自相关** `rank(correlation(delay(close,1), close, 10))`；动量 / Momentum；当前方向 **+**，原始值 0.896，**横截面分位 97.6%（强）**；价格序列正自相关=趋势延续，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 81.5%，命中 Alpha#41 趋势强度、Alpha#1 动量自相关；近1日 -1.40%、近21日 -10.63%、近63日 +6.39%；基本面：PE 41.7、净利率 18.8%、营收增速 8.7%、ROE 21.2%。
- **近期事件（Yahoo RSS）**：[Thu, 26 Nov] West Pharmaceutical Services (WST) Posted Strong Results, Is The Stock Still Expensive?；[Thu, 26 Nov] West Pharmaceutical Services Stock Outlook: Is Wall Street Bullish or Bearish?；[Tue, 24 Nov] West Pharmaceutical: 3 Key Takeaways for Long-Term Investors
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 7. AIZ — 阿斯瑞恩（Assurant）

- **代码**：AIZ　**公司（中/英）**：阿斯瑞恩（Assurant）　**英文全称**：Assurant Inc
- **板块**：金融（Financials）　**行业**：Property-Casualty Insurers
- **市值**：$15.5B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$315.77
- **涨跌**：1日 -1.15% / 5日 -2.13% / 1月 +6.24% / 3月 +11.16%　**量比(5/20日)**：0.99　**20日年化波动**：23%
- **基本面**：PE 15.1 / fwdPE 12.9 / 净利率 7.8% / 营收增速 9.2% / ROE 18.3% / 股息率 1.20% / beta 0.51
- **综合评分**：**8.3/10**（composite 分位 80.9%，Top-20 第 #7）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.021，**横截面分位 98.0%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 0.575，**横截面分位 92.8%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 80.9%，命中 Alpha#19 均值回复、Alpha#41 趋势强度；近1日 -1.15%、近21日 +6.24%、近63日 +11.16%；基本面：PE 15.1、净利率 7.8%、营收增速 9.2%、ROE 18.3%。
- **近期事件（Yahoo RSS）**：[Fri, 27 Nov] Assurant Stock: Analyst Estimates & Ratings；[Tue, 24 Nov] Smartphones Are Worth More at Trade-In Than a Year Ago, Assurant Report Finds；[Tue, 24 Nov] Assurant: 3 Key Takeaways for Long-Term Investors
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 8. SPG — 西蒙地产（Simon Property Group）

- **代码**：SPG　**公司（中/英）**：西蒙地产（Simon Property Group）　**英文全称**：Simon Property Group Inc
- **板块**：房地产（Real Estate）　**行业**：Real Estate Investment Trusts
- **市值**：$87.3B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$230.68
- **涨跌**：1日 -0.76% / 5日 +0.37% / 1月 +4.04% / 3月 +9.74%　**量比(5/20日)**：1.06　**20日年化波动**：20%
- **基本面**：PE 16.7 / fwdPE 34.0 / 净利率 63.1% / 营收增速 13.3% / ROE 125.2% / 股息率 3.96% / beta 1.31
- **综合评分**：**8.2/10**（composite 分位 79.7%，Top-20 第 #8）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.034，**横截面分位 96.7%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#6 开盘-成交量相关** `correlation(open, volume, 10)`；动量 / Momentum；当前方向 **+**，原始值 0.409，**横截面分位 93.2%（强）**；open 与 volume 正相关，分位越高越强（注：原文献 Alpha#6 含 -1×）
- **投资逻辑**：综合 WQ101 因子分位 79.7%，命中 Alpha#19 均值回复、Alpha#6 开盘-成交量相关；近1日 -0.76%、近21日 +4.04%、近63日 +9.74%；基本面：PE 16.7、净利率 63.1%、营收增速 13.3%、ROE 125.2%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] Simon Announces Plans to Expand Desert Hills Premium Outlets；[Tue, 01 Dec] Simon® Announces Expansion of Desert Hills Premium Outlets®, Unifying California's Iconic Collection of Luxury Outlet Stores；[Fri, 27 Nov] Simon Pursues Zaytinya Eviction Over $2M in Unpaid Rent
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 9. FANG — 钻石能源（Diamondback Energy）

- **代码**：FANG　**公司（中/英）**：钻石能源（Diamondback Energy）　**英文全称**：Diamondback Energy Inc
- **板块**：能源（Energy）　**行业**：Oil & Gas Production
- **市值**：$52.4B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$187.77
- **涨跌**：1日 +0.54% / 5日 +6.63% / 1月 -5.99% / 3月 -7.69%　**量比(5/20日)**：0.74　**20日年化波动**：30%
- **基本面**：PE 25.3 / fwdPE 8.8 / 净利率 11.6% / 营收增速 32.0% / ROE 4.9% / 股息率 2.53% / beta 0.47
- **综合评分**：**8.2/10**（composite 分位 79.6%，Top-20 第 #9）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#1 动量自相关** `rank(correlation(delay(close,1), close, 10))`；动量 / Momentum；当前方向 **+**，原始值 0.878，**横截面分位 95.2%（强）**；价格序列正自相关=趋势延续，分位越高越强
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 0.680，**横截面分位 94.0%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 79.6%，命中 Alpha#1 动量自相关、Alpha#41 趋势强度；近1日 +0.54%、近21日 -5.99%、近63日 -7.69%；基本面：PE 25.3、净利率 11.6%、营收增速 32.0%、ROE 4.9%。
- **近期事件（Yahoo RSS）**：[Thu, 03 Dec] Diamondback Energy (FANG) Stock Looks Overvalued After A 105% Five Year Run；[Thu, 03 Dec] What Could Diamondback Energy (FANG) Gain From Its Midland Basin Deal?；[Wed, 02 Dec] Vistra and Diamondback partner with KKR unit on $2.3 billion Texas data center
- **风险提示**：信号为统计代理，需结合基本面与事件确认。

### 10. EMR — 爱默生电气（Emerson Electric）

- **代码**：EMR　**公司（中/英）**：爱默生电气（Emerson Electric）　**英文全称**：Emerson Electric Company
- **板块**：工业（Industrials）　**行业**：Consumer Electronics/Appliances
- **市值**：$92.1B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$167.80
- **涨跌**：1日 -1.41% / 5日 +6.89% / 1月 +1.11% / 3月 +12.63%　**量比(5/20日)**：0.95　**20日年化波动**：43%
- **基本面**：PE 33.5 / fwdPE 20.8 / 净利率 14.2% / 营收增速 7.1% / ROE 13.1% / 股息率 1.40% / beta 1.21
- **综合评分**：**8.1/10**（composite 分位 78.6%，Top-20 第 #10）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 27.747，**横截面分位 96.1%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
  - **Alpha#30 波动率结构** `(-1 * rank(2*scale(rank(W)) - scale(rank(delta(close,3))))) * sum(volume,5), W=((close-low)-(high-close))/(high-low)*volume`；波动率 / Volatility；当前方向 **−**，原始值 ≈-433959（按成交量缩放，仅看方向/分位），**横截面分位 95.7%（强）**；分位越高=波动结构信号越强（原始值按成交量缩放，看分位）
- **投资逻辑**：综合 WQ101 因子分位 78.6%，命中 Alpha#53 反转、Alpha#30 波动率结构；近1日 -1.41%、近21日 +1.11%、近63日 +12.63%；基本面：PE 33.5、净利率 14.2%、营收增速 7.1%、ROE 13.1%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] Is Emerson Electric (EMR) A Bargain On Its AI And Databricks Push?；[Wed, 02 Dec] Does New AI Tools Change The Bull Case For Emerson (EMR)?；[Wed, 02 Dec] Pipe and Tubing Tools - Global Strategic Business Report 2026: Capitalize on the US$3.9 Billion Market by 2032 as Emerson Electric, Parker Hannifin, ESCO Tool and DWT GmbH Accelerate Automation
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 11. TIGO — 米利科姆（Millicom International Cellular，Tigo）

- **代码**：TIGO　**公司（中/英）**：米利科姆（Millicom International Cellular，Tigo）　**英文全称**：Millicom International Cellular
- **板块**：通信服务（Communication Services）　**行业**：Telecommunications Equipment
- **市值**：$14.0B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$83.50
- **涨跌**：1日 -1.95% / 5日 +5.54% / 1月 +7.91% / 3月 -12.34%　**量比(5/20日)**：1.93　**20日年化波动**：55%
- **基本面**：PE 23.6 / fwdPE 10.4 / 净利率 7.0% / 营收增速 60.8% / ROE 19.5% / 股息率 3.52% / beta 0.95
- **综合评分**：**8.0/10**（composite 分位 77.5%，Top-20 第 #11）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 52.265，**横截面分位 98.2%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
  - **Alpha#30 波动率结构** `(-1 * rank(2*scale(rank(W)) - scale(rank(delta(close,3))))) * sum(volume,5), W=((close-low)-(high-close))/(high-low)*volume`；波动率 / Volatility；当前方向 **−**，原始值 ≈-743029（按成交量缩放，仅看方向/分位），**横截面分位 91.2%（强）**；分位越高=波动结构信号越强（原始值按成交量缩放，看分位）
- **投资逻辑**：综合 WQ101 因子分位 77.5%，命中 Alpha#53 反转、Alpha#30 波动率结构；近1日 -1.95%、近21日 +7.91%、近63日 -12.34%；基本面：PE 23.6、净利率 7.0%、营收增速 60.8%、ROE 19.5%。
- **近期事件（Yahoo RSS）**：[Tue, 01 Dec] Millicom (Tigo) completes acquisition of Entel Peru, strengthening its regional footprint across 13 markets；[Tue, 01 Dec] Zacks Industry Outlook Highlights KDDI and Millicom International Cellular (Revised)；[Thu, 26 Nov] Best Momentum Stocks to Buy for November 26th
- **风险提示**：20日年化波动率高达 55%。

### 12. AON — 怡安（Aon）

- **代码**：AON　**公司（中/英）**：怡安（Aon）　**英文全称**：Aon plc
- **板块**：金融（Financials）　**行业**：Specialty Insurers
- **市值**：$72.1B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$340.03
- **涨跌**：1日 +0.06% / 5日 -0.83% / 1月 +1.99% / 3月 +2.77%　**量比(5/20日)**：1.11　**20日年化波动**：26%
- **基本面**：PE 18.8 / fwdPE 16.8 / 净利率 22.2% / 营收增速 2.6% / ROE 43.4% / 股息率 0.97% / beta 0.61
- **综合评分**：**7.9/10**（composite 分位 76.8%，Top-20 第 #12）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#6 开盘-成交量相关** `correlation(open, volume, 10)`；动量 / Momentum；当前方向 **+**，原始值 0.473，**横截面分位 96.1%（强）**；open 与 volume 正相关，分位越高越强（注：原文献 Alpha#6 含 -1×）
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.083，**横截面分位 91.8%（强）**；分位越高=越超卖/回复压力越强
- **投资逻辑**：综合 WQ101 因子分位 76.8%，命中 Alpha#6 开盘-成交量相关、Alpha#19 均值回复；近1日 +0.06%、近21日 +1.99%、近63日 +2.77%；基本面：PE 18.8、净利率 22.2%、营收增速 2.6%、ROE 43.4%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] Medical Cost Growth in Canada Expected to Slow in 2027, Remains More Than Three Times Inflation, Aon Reports；[Fri, 27 Nov] Here's Why Investors Should Stay Neutral on AON Stock for Now；[Fri, 27 Nov] Why Is Aon (AON) Up 8% Since Last Earnings Report?
- **风险提示**：信号为统计代理，需结合基本面与事件确认。

### 13. LPLA — LPL财务控股（LPL Financial Holdings）

- **代码**：LPLA　**公司（中/英）**：LPL财务控股（LPL Financial Holdings）　**英文全称**：LPL Financial Holdings Inc
- **板块**：金融（Financials）　**行业**：Investment Bankers/Brokers/Service
- **市值**：$21.5B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$276.26
- **涨跌**：1日 -1.95% / 5日 +1.47% / 1月 -7.49% / 3月 -22.20%　**量比(5/20日)**：0.73　**20日年化波动**：37%
- **基本面**：PE 15.9 / fwdPE 9.4 / 净利率 7.0% / 营收增速 17.8% / ROE 25.7% / 股息率 0.43% / beta 0.54
- **综合评分**：**7.9/10**（composite 分位 76.7%，Top-20 第 #13）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.010，**横截面分位 99.1%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 1.738，**横截面分位 98.0%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 76.7%，命中 Alpha#19 均值回复、Alpha#41 趋势强度；近1日 -1.95%、近21日 -7.49%、近63日 -22.20%；基本面：PE 15.9、净利率 7.0%、营收增速 17.8%、ROE 25.7%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] LPL Financial to Present at the Goldman Sachs Financial Services Conference；[Wed, 02 Dec] LPL Financial Welcomes Nolan Wealth Management；[Tue, 01 Dec] IFG Brings on $220 Million in Client Assets with Firms from LPL and Cambridge
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 14. LHX — L3哈里斯科技（L3Harris Technologies）

- **代码**：LHX　**公司（中/英）**：L3哈里斯科技（L3Harris Technologies）　**英文全称**：L3Harris Technologies Inc
- **板块**：工业（Industrials）　**行业**：Industrial Machinery/Components
- **市值**：$49.6B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$266.46
- **涨跌**：1日 -0.54% / 5日 +3.25% / 1月 -4.48% / 3月 +1.97%　**量比(5/20日)**：0.69　**20日年化波动**：36%
- **基本面**：PE 24.8 / fwdPE 19.5 / 净利率 8.8% / 营收增速 7.1% / ROE 10.0% / 股息率 1.87% / beta 0.46
- **综合评分**：**7.9/10**（composite 分位 76.4%，Top-20 第 #14）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.052，**横截面分位 94.9%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#1 动量自相关** `rank(correlation(delay(close,1), close, 10))`；动量 / Momentum；当前方向 **+**，原始值 0.806，**横截面分位 86.6%（强）**；价格序列正自相关=趋势延续，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 76.4%，命中 Alpha#19 均值回复、Alpha#1 动量自相关；近1日 -0.54%、近21日 -4.48%、近63日 +1.97%；基本面：PE 24.8、净利率 8.8%、营收增速 7.1%、ROE 10.0%。
- **近期事件（Yahoo RSS）**：[Thu, 03 Dec] Update: Market Chatter: L3Harris Technologies Needs Tougher FAA Oversight, Duffy Says；[Wed, 02 Dec] L3Harris says router incompatibility issue caused FAA shutdown；[Wed, 02 Dec] Can LHX's $462M Netherlands Order Boost Its European Defense Business?
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 15. TEAM — 阿特拉斯森（Atlassian）

- **代码**：TEAM　**公司（中/英）**：阿特拉斯森（Atlassian）　**英文全称**：Atlassian Corporation
- **板块**：信息技术（Technology）　**行业**：Computer Software: Prepackaged Software
- **市值**：$36.5B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$144.77
- **涨跌**：1日 -0.93% / 5日 +2.81% / 1月 -22.62% / 3月 -22.35%　**量比(5/20日)**：0.67　**20日年化波动**：66%
- **基本面**：PE 438.7 / fwdPE 21.6 / 净利率 1.3% / 营收增速 23.7% / ROE 7.8% / 股息率 0.00% / beta 1.14
- **综合评分**：**7.9/10**（composite 分位 76.3%，Top-20 第 #15）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 0.967，**横截面分位 96.3%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.050，**横截面分位 95.2%（强）**；分位越高=越超卖/回复压力越强
- **投资逻辑**：综合 WQ101 因子分位 76.3%，命中 Alpha#41 趋势强度、Alpha#19 均值回复；近1日 -0.93%、近21日 -22.62%、近63日 -22.35%；基本面：PE 438.7、净利率 1.3%、营收增速 23.7%、ROE 7.8%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] Atlassian, Skydance, and Coinbase Each Fell About 20% In November. Only 1 Is a Stock I'd Buy For 2027.；[Tue, 01 Dec] Will Atlassian Stock Ever Get Back To Its Old High?；[Tue, 01 Dec] Prediction: This Glorious Growth Stock Will Double in 2027
- **风险提示**：20日年化波动率高达 66%；近月回撤 -23%，警惕 falling-knife / 反转失败；估值偏高（PE 439）；均值回复信号强但短线仍跌，需确认企稳。

### 16. ITW — 伊利诺伊工具厂（Illinois Tool Works）

- **代码**：ITW　**公司（中/英）**：伊利诺伊工具厂（Illinois Tool Works）　**英文全称**：Illinois Tool Works Inc
- **板块**：工业（Industrials）　**行业**：Industrial Machinery/Components
- **市值**：$80.9B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$284.52
- **涨跌**：1日 -0.42% / 5日 +0.27% / 1月 -1.91% / 3月 +5.73%　**量比(5/20日)**：1.05　**20日年化波动**：22%
- **基本面**：PE 25.3 / fwdPE 23.0 / 净利率 19.4% / 营收增速 4.4% / ROE 101.7% / 股息率 2.41% / beta 0.94
- **综合评分**：**7.8/10**（composite 分位 75.5%，Top-20 第 #16）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#41 趋势强度** `sqrt(high*low) - vwap`；趋势强度 / Trend；当前方向 **+**，原始值 0.437，**横截面分位 89.0%（强）**；sqrt(高×低) 高于 vwap=盘中相对强势，分位越高越强
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 4.555，**横截面分位 86.4%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 75.5%，命中 Alpha#41 趋势强度、Alpha#53 反转；近1日 -0.42%、近21日 -1.91%、近63日 +5.73%；基本面：PE 25.3、净利率 19.4%、营收增速 4.4%、ROE 101.7%。
- **近期事件（Yahoo RSS）**：[Tue, 24 Nov] Illinois Tool Works Stock: Is Wall Street Bullish or Bearish?；[Sat, 21 Nov] RTX, 3M and Illinois Tool Works Just Fell. Their Dividend Stories Are Still Growing；[Fri, 20 Nov] Better Dividend Stock: UPS vs. Illinois Tool Works
- **风险提示**：信号为统计代理，需结合基本面与事件确认。

### 17. PKG — 美国包装（Packaging Corporation of America）

- **代码**：PKG　**公司（中/英）**：美国包装（Packaging Corporation of America）　**英文全称**：Packaging Corporation of America
- **板块**：可选消费（Consumer Discretionary）　**行业**：Containers/Packaging
- **市值**：$21.7B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$243.09
- **涨跌**：1日 -1.76% / 5日 +0.87% / 1月 -6.01% / 3月 +4.09%　**量比(5/20日)**：1.10　**20日年化波动**：27%
- **基本面**：PE 30.5 / fwdPE 16.9 / 净利率 7.4% / 营收增速 12.5% / ROE 15.2% / 股息率 2.42% / beta 0.77
- **综合评分**：**7.7/10**（composite 分位 74.2%，Top-20 第 #17）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.024，**横截面分位 97.8%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 41.033，**横截面分位 97.5%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 74.2%，命中 Alpha#19 均值回复、Alpha#53 反转；近1日 -1.76%、近21日 -6.01%、近63日 +4.09%；基本面：PE 30.5、净利率 7.4%、营收增速 12.5%、ROE 15.2%。
- **近期事件（Yahoo RSS）**：[Thu, 26 Nov] Are Wall Street Analysts Bullish on Packaging Corporation of America Stock?；[Fri, 20 Nov] Why Is Packaging Corp. (PKG) Down 4.8% Since Last Earnings Report?；[Fri, 20 Nov] What Packaging Corp Doubters Got Wrong
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 18. VMC — 火神材料（Vulcan Materials）

- **代码**：VMC　**公司（中/英）**：火神材料（Vulcan Materials）　**英文全称**：Vulcan Materials Company
- **板块**：原材料（Materials）　**行业**：Mining & Quarrying of Nonmetallic Minerals (No Fuels)
- **市值**：$36.8B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$286.55
- **涨跌**：1日 -0.27% / 5日 +0.68% / 1月 -0.90% / 3月 +8.57%　**量比(5/20日)**：1.03　**20日年化波动**：33%
- **基本面**：PE 33.4 / fwdPE 28.4 / 净利率 13.8% / 营收增速 -4.7% / ROE 12.9% / 股息率 0.72% / beta 0.99
- **综合评分**：**7.7/10**（composite 分位 74.2%，Top-20 第 #18）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#19 均值回复** `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`；均值回复 / Mean-Reversion；当前方向 **−**，原始值 -0.153，**横截面分位 84.8%（强）**；分位越高=越超卖/回复压力越强
  - **Alpha#1 动量自相关** `rank(correlation(delay(close,1), close, 10))`；动量 / Momentum；当前方向 **+**，原始值 0.762，**横截面分位 79.5%（中）**；价格序列正自相关=趋势延续，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 74.2%，命中 Alpha#19 均值回复、Alpha#1 动量自相关；近1日 -0.27%、近21日 -0.90%、近63日 +8.57%；基本面：PE 33.4、净利率 13.8%、营收增速 -4.7%、ROE 12.9%。
- **近期事件（Yahoo RSS）**：[Tue, 01 Dec] Why Does CRH Stock Get Half Vulcan's Multiple?；[Wed, 25 Nov] Vulcan Materials Company Stock: Is Wall Street Bullish or Bearish?；[Mon, 23 Nov] A $16 Billion Hedge Fund Dumps These 3 Stocks
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 19. AMRZ — Amrize（建筑材料）

- **代码**：AMRZ　**公司（中/英）**：Amrize（建筑材料）　**英文全称**：Amrize
- **板块**：原材料（Materials）　**行业**：Building Materials
- **市值**：$22.7B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$42.59
- **涨跌**：1日 -1.64% / 5日 +3.37% / 1月 -1.66% / 3月 -0.88%　**量比(5/20日)**：1.03　**20日年化波动**：39%
- **基本面**：PE 19.4 / fwdPE 16.7 / 净利率 10.2% / 营收增速 2.2% / ROE 9.7% / 股息率 1.02% / beta —
- **综合评分**：**7.7/10**（composite 分位 73.9%，Top-20 第 #19）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#1 动量自相关** `rank(correlation(delay(close,1), close, 10))`；动量 / Momentum；当前方向 **+**，原始值 0.845，**横截面分位 91.4%（强）**；价格序列正自相关=趋势延续，分位越高越强
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 6.093，**横截面分位 89.2%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
- **投资逻辑**：综合 WQ101 因子分位 73.9%，命中 Alpha#1 动量自相关、Alpha#53 反转；近1日 -1.64%、近21日 -1.66%、近63日 -0.88%；基本面：PE 19.4、净利率 10.2%、营收增速 2.2%、ROE 9.7%。
- **近期事件（Yahoo RSS）**：[Tue, 24 Nov] New Strong Sell Stocks for November 24th；[Thu, 19 Nov] What Does Jefferies See Ahead for Amrize (AMRZ) in 2027?；[Mon, 09 Nov] Berenberg cuts Amrize as roofing weakness threatens margins and earnings
- **风险提示**：均值回复信号强但短线仍跌，需确认企稳。

### 20. VSAT — 维亚卫星（ViaSat）

- **代码**：VSAT　**公司（中/英）**：维亚卫星（ViaSat）　**英文全称**：ViaSat Inc
- **板块**：信息技术（Technology）　**行业**：Telecommunications Equipment
- **市值**：$10.2B（Yahoo，2026-12-02；NASDAQ screener 筛选亦 >$10B）　**现价**：$73.13
- **涨跌**：1日 -4.62% / 5日 +20.96% / 1月 -1.32% / 3月 +4.59%　**量比(5/20日)**：0.76　**20日年化波动**：119%
- **基本面**：PE — / fwdPE -609.4 / 净利率 -2.1% / 营收增速 3.4% / ROE -1.3% / 股息率 0.00% / beta 1.73　（部分项缺失=未公开/不适用）
- **综合评分**：**7.6/10**（composite 分位 73.6%，Top-20 第 #20）
- **匹配 WorldQuant Alpha 因子（1–2 核心）**：
  - **Alpha#53 反转** `-1 * delta(((close-low)-(high-close))/(close-low), 9)`；反转 / Reversal；当前方向 **+**，原始值 26.746，**横截面分位 95.8%（强）**；正值=9 日内收盘位置净转弱后反转偏多，分位越高越强
  - **Alpha#30 波动率结构** `(-1 * rank(2*scale(rank(W)) - scale(rank(delta(close,3))))) * sum(volume,5), W=((close-low)-(high-close))/(high-low)*volume`；波动率 / Volatility；当前方向 **−**，原始值 ≈-576831（按成交量缩放，仅看方向/分位），**横截面分位 93.9%（强）**；分位越高=波动结构信号越强（原始值按成交量缩放，看分位）
- **投资逻辑**：综合 WQ101 因子分位 73.6%，命中 Alpha#53 反转、Alpha#30 波动率结构；近1日 -4.62%、近21日 -1.32%、近63日 +4.59%；基本面：净利率 -2.1%、营收增速 3.4%、ROE -1.3%。
- **近期事件（Yahoo RSS）**：[Wed, 02 Dec] Viasat (VSAT) Stock Sees Modest Fair Value Lift As Analysts Reassess Spectrum And Defense；[Mon, 30 Nov] Barclays upgrades ViaSat, AST SpaceMobile as spectrum drives sector value；[Thu, 26 Nov] UAV Satellite Communications - Global Strategic Business Report 2026: A $9.9 Billion Opportunity by 2032 as Airbus, Anduril, Viasat, Iridium, and L3Harris Vie for Share
- **风险提示**：20日年化波动率高达 119%；净利润为负；ROE 为负；均值回复信号强但短线仍跌，需确认企稳。

---

## 5. Top 20 排名表

| 排名 | 代码 | 公司(中/英) | 板块 | 市值($B) | 现价 | 1日 | 1月 | 命中因子(1-2) | 因子分位 | 综合评分 |
|-----|------|------------|------|---------|------|-----|-----|--------------|---------|---------|
| 1 | WSM | 威廉·索诺玛（Williams-Sonoma） | 可选消费 | 22.5 | $192.01 | -3.86% | -25.99% | #53 反转 + #19 均值回复 | 100/98 | **8.9** |
| 2 | AZO | 奥托佐恩（AutoZone） | 可选消费 | 51.1 | $3,175.13 | -1.42% | -2.39% | #41 趋势强度 + #12 量价背离 | 100/100 | **8.8** |
| 3 | GKOS | 格劳科斯（Glaukos） | 医疗保健 | 15.7 | $265.41 | +0.02% | +11.23% | #53 反转 + #41 趋势强度 | 98/98 | **8.5** |
| 4 | JBHT | J.B.亨特运输（J.B. Hunt Transport Services） | 工业 | 22.1 | $237.50 | -1.03% | +6.12% | #41 趋势强度 + #30 波动率结构 | 94/94 | **8.4** |
| 5 | FICO | 费埃哲（Fair Isaac Corporation，FICO） | 信息技术 | 14.6 | $684.55 | -1.55% | -5.47% | #19 均值回复 + #41 趋势强度 | 99/99 | **8.4** |
| 6 | WST | 西部制药服务（West Pharmaceutical Services） | 医疗保健 | 25.4 | $364.53 | -1.40% | -10.63% | #41 趋势强度 + #1 动量自相关 | 98/98 | **8.3** |
| 7 | AIZ | 阿斯瑞恩（Assurant） | 金融 | 15.5 | $315.77 | -1.15% | +6.24% | #19 均值回复 + #41 趋势强度 | 98/93 | **8.3** |
| 8 | SPG | 西蒙地产（Simon Property Group） | 房地产 | 87.3 | $230.68 | -0.76% | +4.04% | #19 均值回复 + #6 开盘-成交量相关 | 97/93 | **8.2** |
| 9 | FANG | 钻石能源（Diamondback Energy） | 能源 | 52.4 | $187.77 | +0.54% | -5.99% | #1 动量自相关 + #41 趋势强度 | 95/94 | **8.2** |
| 10 | EMR | 爱默生电气（Emerson Electric） | 工业 | 92.1 | $167.80 | -1.41% | +1.11% | #53 反转 + #30 波动率结构 | 96/96 | **8.1** |
| 11 | TIGO | 米利科姆（Millicom International Cellular，Tigo） | 通信服务 | 14.0 | $83.50 | -1.95% | +7.91% | #53 反转 + #30 波动率结构 | 98/91 | **8.0** |
| 12 | AON | 怡安（Aon） | 金融 | 72.1 | $340.03 | +0.06% | +1.99% | #6 开盘-成交量相关 + #19 均值回复 | 96/92 | **7.9** |
| 13 | LPLA | LPL财务控股（LPL Financial Holdings） | 金融 | 21.5 | $276.26 | -1.95% | -7.49% | #19 均值回复 + #41 趋势强度 | 99/98 | **7.9** |
| 14 | LHX | L3哈里斯科技（L3Harris Technologies） | 工业 | 49.6 | $266.46 | -0.54% | -4.48% | #19 均值回复 + #1 动量自相关 | 95/87 | **7.9** |
| 15 | TEAM | 阿特拉斯森（Atlassian） | 信息技术 | 36.5 | $144.77 | -0.93% | -22.62% | #41 趋势强度 + #19 均值回复 | 96/95 | **7.9** |
| 16 | ITW | 伊利诺伊工具厂（Illinois Tool Works） | 工业 | 80.9 | $284.52 | -0.42% | -1.91% | #41 趋势强度 + #53 反转 | 89/86 | **7.8** |
| 17 | PKG | 美国包装（Packaging Corporation of America） | 可选消费 | 21.7 | $243.09 | -1.76% | -6.01% | #19 均值回复 + #53 反转 | 98/97 | **7.7** |
| 18 | VMC | 火神材料（Vulcan Materials） | 原材料 | 36.8 | $286.55 | -0.27% | -0.90% | #19 均值回复 + #1 动量自相关 | 85/80 | **7.7** |
| 19 | AMRZ | Amrize（建筑材料） | 原材料 | 22.7 | $42.59 | -1.64% | -1.66% | #1 动量自相关 + #53 反转 | 91/89 | **7.7** |
| 20 | VSAT | 维亚卫星（ViaSat） | 信息技术 | 10.2 | $73.13 | -4.62% | -1.32% | #53 反转 + #30 波动率结构 | 96/94 | **7.6** |

## 6. 板块分类汇总

| 板块 | 入选数 | 代码(综合评分) |
|------|--------|---------------|
| 工业 | 4 | JBHT(8.4), EMR(8.1), LHX(7.9), ITW(7.8) |
| 可选消费 | 3 | WSM(8.9), AZO(8.8), PKG(7.7) |
| 信息技术 | 3 | FICO(8.4), TEAM(7.9), VSAT(7.6) |
| 金融 | 3 | AIZ(8.3), AON(7.9), LPLA(7.9) |
| 医疗保健 | 2 | GKOS(8.5), WST(8.3) |
| 原材料 | 2 | VMC(7.7), AMRZ(7.7) |
| 房地产 | 1 | SPG(8.2) |
| 能源 | 1 | FANG(8.2) |
| 通信服务 | 1 | TIGO(8.0) |

**板块分布**：共 20 只；工业 4；可选消费 3；信息技术 3；金融 3；医疗保健 2；原材料 2；房地产 1；能源 1；通信服务 1。

## 7. 综合研判

- **因子结构**：本期 Top 20 中，**Alpha#19 均值回复、Alpha#41 趋势强度、Alpha#53 反转、Alpha#30 波动率结构** 命中最密集；纯动量（Alpha#1/#6）相对靠后——与"S&P 连续三个月下跌、11 月最差、价值回归、离开 AI"的市场背景一致：**在下行市中，超卖+企稳+波动结构类因子占优，纯动量被削弱**。
- **板块**：无巨型科技股入选；集中在**可选消费、医疗保健、工业、金融、房地产/REIT、能源、通信**，与板块轮动（防御+价值占优、科技双弱）契合。
- **质量**：多数入选股盈利、低杠杆、分红或增长；但个别（GKOS、VSAT、TEAM）基本面偏弱，**纯因子分高≠基本面安全**，风险提示已逐股标注。
- **因子≠未来收益**：WorldQuant 101 因子是基于历史价量的统计信号；本报告为**横截面代理 + 当日快照**，**未做样本外回测、未计交易成本/滑点/市场冲击、未做行业/风格中性化**。

## 8. 风险提示与数据局限（必读）

1. **不构成投资建议**；历史因子不保证未来收益。
2. **数据局限**：Yahoo/NASDAQ 公开数据，可能有延迟/缺口/除权处理差异；`websearch` 不可用，新闻/事件来自 Yahoo RSS（单源，未交叉核验）；基本面部分项缺失=未公开。
3. **VWAP 近似**：用 (H+L+C)/3 代替真实 VWAP（日线无成交量加权均价）；影响 Alpha#41。
4. **Alpha#6 / #1 / #19 / #30 公式口径**：用户简化版 vs 原文献差异已标注；用户版 Alpha#6 无 −1、Alpha#30 无 /sum(volume,20)。
5. **Falling-knife 风险**：多数入选股近期下跌、超卖触发反转/均值回复因子；若基本面恶化/板块持续走弱，反转可能失败。
6. **市场环境**：S&P 连续三个月下跌、11 月最差、NVIDIA 监管/黄仁勋国会、Fed 12 月议息、10Y ~5.08%、rate-hike jitters、AI 板块轮动；当日（12-03）盘前变化未纳入。
7. **市值**：>$10B 过滤用 NASDAQ screener；展示市值用 Yahoo；两源偶有差异（如 SPG）。
8. **池内偏差**：universe=美股市值>$10B 普通股（含外国发行人 ADR，889 只）；排除 ETF/基金/权证/优先股/打新单位；结果对股票池敏感。

---
*生成方式：Yahoo Finance chart/quoteSummary + NASDAQ screener + Yahoo RSS；Python/pandas 公式级计算 WQ101 因子；本报告由 AI 自动生成，数据截至 2026-12-02 美股收盘。*