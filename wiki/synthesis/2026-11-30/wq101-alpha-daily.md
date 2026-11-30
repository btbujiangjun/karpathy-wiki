---
title: WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-11-30
type: synthesis
created: 2026-11-30
updated: 2026-11-30
sources: [yahoo-finance-chart-api, yahoo-finance-quote, worldquant-101-alphas]
tags: [wq101-alpha-daily, worldquant, alphas, factor-investing, momentum, reversal, volatility, volume-price, mean-reversion, trend, us-equities, large-cap, daily-digest]
---

# WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-11-30

> **不构成投资建议。** 本报告是基于公开行情与用户给定 WorldQuant 101 Alpha 公式的量化筛查研究，不是完整 WorldQuant 101 复现，不是全市场穷尽扫描，也不是对未来收益的承诺。所有因子值均为横截面代理值；未进行全市场正式回测、交易成本、滑点、流动性约束、风险预算或仓位优化。

## 1. 数据时间与可验证性

- **报告日**：2026-11-30。
- **市场数据抓取时间**：2026-11-30，环境 UTC 约 03:15；美股东部时间约 Nov 29 22:15 EST / Nov 30 前。本报告文件名使用报告日 `2026-11-30`。
- **`websearch` 状态**：本环境 `websearch` 返回 `Web search cancelled`；**未能独立核验新闻全文、公告原文、研报、财报原文**。因此“今日热点/近期事件”不做事实断言；本报告主要使用可复现的价量与基本面快照。已有 sibling `[[synthesis/2026-11-30/investment-daily]]` 中列出的 NFP、NVIDIA 听证、SpaceX-Tesla 等事件在此**不重复核验**。
- **行情来源**：Yahoo Finance `query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=1d&range=3mo` 日线 OHLCV；主要指数 `^GSPC`、`^IXIC`、`^DJI`、`^VIX`；板块 ETF `XLK/XLF/XLE/XLV/XLY/XLP/XLI/XLC/XLRE/XLB/XLU/SPY`；市值/PE/EPS 来自 Yahoo Finance `finance.yahoo.com/quote/{symbol}` 的 `Market Cap (intraday)`、`PE Ratio (TTM)`、`EPS (TTM)`。
- **无 Nov 30 US bar**：抓取时 Yahoo chart 未返回 2026-11-30 美股日线；因子计算使用最近可用完整交易日 **2026-11-27**。Nov 26 感恩节休市；Nov 27 为 Black Friday 半日的历史口径在本报告不重新验证。盘中/隔夜/期货数据不混入因子。主要指数与板块 ETF 表格标注为“最近可用 session 快照”，不代表 Nov 30 收盘。
- **市值口径**：市值用于确认/标注 `market cap > $10B`；市值为抓取时 intraday 快照，不是 Nov 30 收盘后最终市值。候选池不是完整美股全市场，而是人工构建的美国大盘股/大市值池，再按因子排序。**不能证明 Top 20 是全市场绝对最优。**
- **语言**：正文中文；技术名词、ticker、因子名、表头、frontmatter key 保留英文；公司名称给出中英文。

## 2. 市场概览

### 主要指数（最近可用 session；Yahoo Finance chart）

| Index | Level | Change | Note |
|---|---:|---:|---|
| S&P 500 `^GSPC` | 7,297.49 | +1.597% | 最近可用 session；未返回 Nov 30 US bar |
| Nasdaq Composite `^IXIC` | 24,129.50 | +2.305% | 最近可用 session；未返回 Nov 30 US bar |
| Dow Jones `^DJI` | 50,774.94 | +1.18% | 最近可用 session；未返回 Nov 30 US bar |
| CBOE VIX `^VIX` | 23.81 | −11.157% | 恐慌指数回落；未返回 Nov 30 US bar |

### 今日热点（诚实口径）

由于 `websearch` 不可用且未读取新闻全文，本报告不把具体新闻事件当作已核实事实。基于最近可用 session 的价量与板块 ETF，可观察到：

1. **大盘风险偏好改善**：S&P 500、Nasdaq、Dow 同步上涨，VIX 下降。
2. **科技与成长风格偏强**：XLK `+2.7986%`、XLC `+1.9928%`、XLY `+2.1108%`、XLI `+1.6017%`、XLB `+1.8356%`；SPY `+1.6213%`。
3. **我们的 Top 20 因子结果偏向能源 + 金融 + 防御性健康**：7 因子等权排序下，PNC/PSX/MSFT/ELV/COF/UBER/OXY/COP/VLO/CVX/CI/XOM/BLK/EOG/JPM/CRM/OKE/NOW/TGT/MPC 入选；能源和金融出现较多，不应误读为“全市场唯一方向”。
4. **事件未独立核验**：财报日、除息日等只作为 Yahoo quote 页面字段；例如 PNC `Earnings Date Jan 15, 2027`、PSX `Feb 3, 2027`、MSFT `est. Jan 27, 2027`、ELV `est. Jan 28, 2027` + `Dec 4, 2026` dividend、COF `Jan 19, 2027` 等不作为已发生事件。

### 板块轮动（最近可用 session；sector ETF vs previous close）

| Sector ETF | Sector | Change |
|---|---|---:|
| XLK | Information Technology | +2.7986% |
| XLY | Consumer Discretionary | +2.1108% |
| XLC | Communication Services | +1.9928% |
| XLB | Materials | +1.8356% |
| XLI | Industrials | +1.6017% |
| XLE | Energy | +1.2644% |
| XLF | Financials | +1.1502% |
| XLRE | Real Estate | +0.6384% |
| XLP | Consumer Staples | +0.4117% |
| XLU | Utilities | +0.2752% |
| XLV | Health Care | +0.2831% |
| SPY | S&P 500 ETF | +1.6213% |

## 3. WorldQuant 101 因子框架

本报告按用户给定公式实现。**以下部分公式与公开 WorldQuant 101 原始定义不完全一致；以用户当前提供的公式为准，并明确标注近似。** 尤其 `Alpha#1`、`Alpha#6`、`Alpha#19`、`Alpha#30` 的口径需注意；用户给定 `Alpha#19` / `Alpha#30` 文本括号可能不完全平衡，本报告采用下述可复现解释。

| Factor | 维度 | 用户给定/采用公式 | 当前解读 |
|---|---|---|---|
| `Alpha#1` | 动量/自相关 | `Rank(Correlation(Delay(close,1), close, 10))` | 用最近 11 个收盘价构造 10 对 `(close_{t-1}, close_t)`，计算相关，再横截面 `rank`。原始 raw `A1` 本身为 rank 0–1；打分时再映射到 1–10。**注：公开 WQ101 Alpha#1 原始定义并非此式。** |
| `Alpha#6` | 动量/量价 | `Correlation(open, volume, 10)` | 最近 10 日 `open` 与 `volume` 相关。**注：公开 WQ101 Alpha#6 通常为 `-1 * correlation(open, volume, 10)`；本报告按用户公式不加 `-1`。** |
| `Alpha#12` | 量价背离 | `sign(delta(volume, 1)) * (-1 * delta(close, 1))` | 成交量上升且价格下跌得分高；成交量下降且价格上涨得分低。 |
| `Alpha#19` | 均值回复 | `(-1 * rank((stddev(abs((close - open)), 5) + (close - open) + rank(correlation(close, open, 10)))))` | 采用 `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))`. raw `A19` 为 `[-1,0]`, 越接近 0 越强；再横截面排序。**注：公开 WQ101 Alpha#19 原始定义不同。** |
| `Alpha#30` | 波动率/量能 | `(-1 * rank(((2 * scale(rank(...)) - scale(rank(delta(close, 3)))))) * sum(volume, 5)` | 完整用户公式中 `... = ((close-low)-(high-close))/(high-low) * volume`. 日线近似：用最近一日构造 `x`, `scale(rank(x))`, `scale(rank(delta(close,3)))`, outer `rank`, `* sum(volume,5)`. `scale(x)=x/sum(abs(x))`. **注：用户公式括号可能不平衡；公开 WQ101 Alpha#30 原始定义不同。raw A30 受 `sum(volume,5)` 放大，只用于横截面 rank，不直接跨股比较绝对值。** |
| `Alpha#41` | 趋势强度 | `(((high * low)^0.5) - vwap)` | `sqrt(high*low) - vwap`. **VWAP 近似**：日线数据无完整 intraday tick/逐笔成交，使用 `vwap ≈ (high + low + close) / 3`. |
| `Alpha#53` | 反转 | `-1 * Delta((((close - low) - (high - close)) / (close - low)), 9)` | `pressure_t = ((close-low)-(high-close))/(close-low)`. 取 `-1*(pressure_t - pressure_{t-9})`. `close==low` 时记 `pressure=0`. |

### 评分方法

- 候选池：约 180+ 只美国大盘/大市值普通股，人工覆盖 Technology / Financials / Energy / Health Care / Consumer / Industrials / Materials / Real Estate / Utilities / Communication Services；筛选目标 `market cap > $10B`。未覆盖全市场，未纳入 ETF、ADR 作为同口径主池。
- 每个因子 `raw` 计算后，做横截面 **average-tie percentile rank** `r ∈ [0,1]`，再映射到 `factor_score = 1 + 9*r ∈ [1,10]`.
- `NaN`/数据不足：`rank` 给中性 `0.5`；缺失项不伪造；本次 `EA` / `FI` 未取得足够日线而排除。
- **综合评分**：`composite = mean(factor_score_Alpha1, factor_score_Alpha6, factor_score_Alpha12, factor_score_Alpha19, factor_score_Alpha30, factor_score_Alpha41, factor_score_Alpha53)`，范围 1–10；最终 `Score` 为 `round(composite)` clipped 1–10。表格同时保留 `composite` 一位小数供复现。**等权只是本报告透明打分，不是 WorldQuant 官方权重。**
- **匹配因子**：每只股票取 `factor_score` 最高的 1–2 个 `Alpha`；“强度”用 `/10` factor_score，“方向”用 raw 值符号/排序含义。不同因子 raw scale 不同，不能跨因子直接比较绝对值。
- 未计入：完整 fundamental score、新闻事件 score、sector cap、liquidity filter、beta、volatility cap、trading cost、tax、position sizing。基本面仅作 sanity check。本报告 `Score` 不是收益预测。

## 4. Top 20 精选 + 逐股因子解读

下表按 `composite` 从高到低。`Last Close` 为因子计算用最近完整交易日收盘；`Day Chg` 为该日相对前一交易日收盘变化；`Market Cap` 为 Yahoo quote intraday 快照。`PE TTM`/`EPS TTM` 为辅助基本面，不计入本报告 7 因子 composite。`近期事件` 只列已从 Yahoo quote 字段读取到的事项；未列 `not verified` 不代表没有事件。

| Rank | Ticker | 公司名称 (中英文) | Sector | Market Cap | Last Close | Day Chg | 匹配 WorldQuant Alpha | 因子信号解读 (raw + direction + strength) | Score | Composite | 投资逻辑简述 | 风险提示 | PE TTM | EPS TTM | 近期事件 (not verified) |
|---:|---|---|---|---:|---:|---:|---|---|---:|---:|---|---|---:|---:|---|
| 1 | PNC | PNC金融服务集团 / The PNC Financial Services Group, Inc. | Financial Services / Banks - Regional | $88.362B | $222.70 | +1.08% | `Alpha#30`, `Alpha#53` | `A30 raw=-631,603.85; score=9.51/10 ↑ strong`；`A53 raw=+2.3921; score=9.41/10 ↑ strong`。量能/背离结构 + 反转改善；同时 `A1 score=9.26`, `A6=8.12`, `A41=9.36`. | 8 | 8.361 | 因子综合最高；资本/盈利质量需另行复核；区域银行受益于利差与资产质量改善时反弹。 | 区域银行信用风险、商业地产敞口、净息差收窄、美联储利率路径。 | 11.73 | 18.98 | `Earnings Date Jan 15, 2027`; `Forward Dividend 8.00`, yield 3.59%; **event not verified** |
| 2 | PSX | 菲利普斯66 / Phillips 66 | Energy / Oil & Gas Refining & Marketing | $94.444B | $242.12 | +2.56% | `Alpha#1`, `Alpha#53` | `A1 raw=0.989; score=9.90/10 ↑ strong`；`A53 raw=+1.05; score=8.76/10 ↑ strong`。正自相关 + 反转改善；`A6=8.32`, `A12=7.92`, `A41=8.52`. | 8 | 8.163 | 能源下游动量 + 反转；若 crude/refining margins 改善，因子更有意义。 | 油价波动、炼油 crack spread、环保/可再生燃料成本、地缘政治。 | 7.57 | 31.98 | `Earnings Date Feb 3, 2027`; `Forward Dividend 5.32`, yield 2.20%; **event not verified** |
| 3 | MSFT | 微软 / Microsoft Corporation | Technology / Software - Infrastructure | $3.66T | $492.85 | +0.60% | `Alpha#19`, `Alpha#41` | `A19 raw=-0.0; score=10/10 ↑ strongest mean-reversion proxy`；`A41 raw=+0.5658; score=10/10 ↑ strong trend`。`A1=9.06`, `A6=8.37`, `A53=9.16`; `A30` 较弱。 | 8 | 8.093 | 大盘科技 + cloud/AI + 均值回复 + 趋势；基本面/现金流需另行复核。 | AI capex 过高、估值、cloud 竞争、监管。 | 25.58 | 19.27 | `Earnings Date est. Jan 27, 2027`; `Forward Dividend 3.92`, yield 0.80%; **event not verified** |
| 4 | ELV | 伊莱文斯健康 / Elevance Health, Inc. | Healthcare / Healthcare Plans | $84.957B | $393.22 | +0.90% | `Alpha#41`, `Alpha#30` | `A41 raw=+0.4452; score=9.85/10 ↑ strong`；`A30 raw=-320,633.24; score=9.65/10 ↑ strong`. `A1=8.22`, `A53=9.51`, `A6=8.17`. | 8 | 8.071 | 健康险 + 因子强势 + 价格在区间上沿；估值与医疗成本需另行复核。 | 医保赔付率、Medicaid/Medicare 政策、赔付/续保、医药通胀。 | 16.55 | 23.76 | `Earnings Date est. Jan 28, 2027`; `Dividend Dec 4, 2026`, $1.72, yield 1.75%; **event not verified** |
| 5 | COF | 第一资本金融 / Capital One Financial Corporation | Financial Services / Credit Services | $111.242B | $184.93 | +1.32% | `Alpha#1`, `Alpha#41` | `A1 raw=0.9505; score=9.55/10 ↑ strong`；`A41 raw=+0.1565; score=9.16/10 ↑ strong`. `A30=8.71`, `A6=8.42`, `A53=7.58`. | 8 | 7.951 | 信贷服务 + 动量 + 趋势 + value。 | 消费者信用风险、信用卡净息差、坏账、监管。 | 11.18 | 16.54 | `Earnings Date Jan 19, 2027`; `Forward Dividend 3.20`, yield 1.73%; **event not verified** |
| 6 | UBER | 优步 / Uber Technologies, Inc. | Technology / Consumer Cyclical | $136.052B | $66.63 | +0.42% | `Alpha#53`, `Alpha#19` | `A53 raw=+5.043; score=9.80/10 ↑ strong reversal`；`A19 raw=-0.0495; score=9.55/10 ↑ strong mean-reversion`. `A1=8.47`, `A41=9.11`. | 8 | 7.810 | 反转 + 均值回复；出行/配送周期改善可放大因子。 | 监管、自动驾驶、补贴战、利润率。 | 38.96 | 1.71 | not verified |
| 7 | OXY | 西方石油 / Occidental Petroleum Corporation | Energy / Oil & Gas E&P | $54.164B | $54.17 | +0.41% | `Alpha#53`, `Alpha#1` | `A53 raw=+4.978; score=9.75/10 ↑ strong reversal`；`A1 raw=0.9341; score=9.41/10 ↑ strong`. `A6=8.57`, `A19=8.62`, `A41=8.42`. | 8 | 7.789 | E&P + 反转 + 动量 + value。 | 油价、OPEC、生产成本、债务。 | 12.01 | 4.51 | not verified |
| 8 | COP | 康菲石油 / ConocoPhillips | Energy / Oil & Gas E&P | $161.743B | $136.80 | +1.32% | `Alpha#6`, `Alpha#53` | `A6 raw=+0.3347; score=9.90/10 ↑ strong open-volume corr`；`A53 raw=+1.3744; score=9.06/10 ↑ strong`. `A41=8.71`, `A30=7.87`, `A53=9.06`. | 8 | 7.690 | E&P + 量价 + 反转 + 趋势。 | 油价、资本开支、地缘政治。 | 14.22 | 9.62 | not verified |
| 9 | VLO | 瓦莱罗能源 / Valero Energy Corporation | Energy / Oil & Gas Refining & Marketing | $91.862B | $329.39 | +1.98% | `Alpha#1`, `Alpha#6` | `A1 raw=1.0; score=10/10 ↑ strongest`；`A6 raw=+0.0625; score=8.66/10 ↑ strong`. `A12=8.02`, `A53=8.37`. | 8 | 7.655 | 炼油 + 动量 + 量价。 | refining margins、油价、环保。 | 7.35 | 44.84 | not verified |
| 10 | CVX | 雪佛龙 / Chevron Corporation | Energy | $414.544B | $212.45 | +0.71% | `Alpha#30`, `Alpha#53` | `A30 raw≈-0.0; score=10/10 ↑ strong`；`A53 raw=+8.5114; score=9.90/10 ↑ strong`. `A1=5.55`, `A19=8.37`, `A41=9.60`. | 8 | 7.637 | 综合能源 + 波动结构 + 反转 + 趋势。 | 油价、政策、地缘政治。 | 15.48 | 13.72 | not verified |
| 11 | CI | 信诺集团 / The Cigna Group | Healthcare / Healthcare Plans | $71.704B | $272.12 | +0.26% | `Alpha#41`, `Alpha#53` | `A41 raw=+0.5316; score=9.95/10 ↑ strong`；`A53 raw=+65.035; score=9.95/10 ↑ strong outlier`. raw `A53` 因 `close-low` 很小可能被放大；以 rank 为准。`A1=9.75`, `A30=8.32`. | 8 | 7.612 | 健康险 + 趋势 + 反转。 | 医疗成本、监管、续保、利率；`A53` outlier 需警惕。 | 11.97 | 22.74 | not verified |
| 12 | XOM | 埃克森美孚 / ExxonMobil Holdings Corporation | Energy | $653.41B | $160.18 | +1.33% | `Alpha#1`, `Alpha#41` | `A1 raw=0.9066; score=9.16/10 ↑ strong`；`A41 raw=+0.0779; score=8.66/10 ↑ strong`. `A12=5.90`, `A19=7.03`, `A53=8.66`. | 8 | 7.612 | 综合能源大盘 + 动量 + 趋势。 | 油价、政策、地缘政治。 | 16.26 | 9.85 | not verified |
| 13 | BLK | 贝莱德 / BlackRock, Inc. | Financial Services / Asset Management | $180.206B | $1,166.96 | +2.20% | `Alpha#12`, `Alpha#30` | `A12 raw=+25.10; score=9.90/10 ↑ strong volume-price`；`A30 raw=-143,365.39; score=9.80/10 ↑ strong`. `A1=7.48`, `A41=9.65`, `A53=8.12`. | 8 | 7.506 | 资产管理 + 量价 + 波动结构 + 趋势。 | 资管费收入对市场波动敏感、成本、监管、利率。 | 26.00 | 44.89 | not verified |
| 14 | EOG | EOG资源 / EOG Resources, Inc. | Energy / Oil & Gas E&P | $77.099B | $148.70 | +0.26% | `Alpha#53`, `Alpha#41` | `A53 raw=+244.0911; score=10/10 ↑ strongest reversal outlier`；`A41 raw=+0.4; score=9.80/10 ↑ strong`. `A1=8.86`, `A30=8.91`, `A19=9.65`. raw `A53` outlier；以 rank 为准。 | 7 | 7.464 | E&P + 反转 + 趋势 + 均值回复。 | 油价、生产、债务；`A53` outlier 警惕。 | 9.58 | 15.53 | not verified |
| 15 | JPM | 摩根大通 / JPMorgan Chase & Co. | Financials / Banks | $857.656B | $322.96 | +1.96% | `Alpha#1`, `Alpha#53` | `A1 raw=0.9451; score=9.51/10 ↑ strong`；`A53 raw=+1.0973; score=8.81/10 ↑ strong`. `A12=7.97`, `A41=8.47`, `A30=7.68`. | 7 | 7.450 | 银行大盘 + 动量 + 反转 + 量价。 | 信用周期、利率、监管、交易收入。 | 13.29 | 24.31 | not verified |
| 16 | CRM | 赛富时 / Salesforce, Inc. | Technology / Software | $163.127B | $198.21 | +0.51% | `Alpha#30`, `Alpha#41` | `A30 raw=-712,195.60; score=9.36/10 ↑ strong`；`A41 raw=+0.0945; score=8.86/10 ↑ strong`. `A1=8.76`, `A53=7.87`. | 7 | 7.386 | 软件 + 波动结构 + 趋势。 | 估值、AI 竞争、销售周期。 | 18.04 | 10.99 | not verified |
| 17 | OKE | ONEOK / ONEOK, Inc. | Energy / Oil & Gas Midstream | $55.316B | $87.74 | +1.49% | `Alpha#53`, `Alpha#1` | `A53 raw=+0.3374; score=7.63/10 ↑`；`A1 raw=0.7308; score=7.58/10 ↑`. `A6=7.38`, `A41=7.58`, `A53=7.63`. | 7 | 7.125 | midstream + 反转 + 动量。 | 利率、管线 volumes、监管。 | 13.42 | 6.54 | not verified |
| 18 | NOW | 赛尔诺 / ServiceNow, Inc. | Technology / Software | $96.319B | $92.80 | +0.69% | `Alpha#53`, `Alpha#41` | `A53 raw=+2.0897; score=9.26/10 ↑ strong`；`A41 raw=+0.1598; score=9.21/10 ↑ strong`. `A1=8.66`, `A19=7.48`. | 7 | 7.061 | 软件 + 反转 + 趋势。 | 估值、增长、竞争。 | 66.29 | 1.40 | not verified |
| 19 | TGT | 塔吉特 / Target Corporation | Consumer Defensive / Discount Stores | $77.858B | $171.97 | −0.15% | `Alpha#53`, `Alpha#41` | `A53 raw=+2.4765; score=9.46/10 ↑ strong`；`A41 raw=+0.2234; score=9.41/10 ↑ strong`. `A1=7.68`, `A30=8.42`. | 7 | 7.005 | 零售 + 反转 + 趋势；因子强但单日价跌。 | 消费、库存、毛利、财报。 | 16.01 | 10.74 | not verified |
| 20 | MPC | 马拉松石油 / Marathon Petroleum Corporation | Energy / Oil & Gas Refining & Marketing | $97.967B | $359.80 | +3.91% | `Alpha#1`, `Alpha#12` | `A1 raw=0.9945; score=9.95/10 ↑ strong`；`A12 raw=+13.53; score=9.46/10 ↑ strong`. `A6=9.21`, `A30=6.59`, `A53=7.53`. | 7 | 6.969 | 炼油 + 强动量 + 量价背离。 | refining margins、油价、环保。 | 6.86 | 52.44 | not verified |

## 5. Top 20 排名表（精简版）

| Rank | Ticker | 公司名称 | Sector | Market Cap | Score | Core Alpha | 关键证据 |
|---:|---|---|---|---:|---:|---|---|
| 1 | PNC | PNC金融服务集团 / The PNC Financial Services Group, Inc. | Financial Services | $88.362B | 8 | `Alpha#30`, `Alpha#53` | composite 8.361; A30 9.51; A53 9.41; A1 9.26 |
| 2 | PSX | 菲利普斯66 / Phillips 66 | Energy | $94.444B | 8 | `Alpha#1`, `Alpha#53` | composite 8.163; A1 9.90; A53 8.76 |
| 3 | MSFT | 微软 / Microsoft Corporation | Technology | $3.66T | 8 | `Alpha#19`, `Alpha#41` | composite 8.093; A19 10.00; A41 10.00 |
| 4 | ELV | 伊莱文斯健康 / Elevance Health, Inc. | Healthcare | $84.957B | 8 | `Alpha#41`, `Alpha#30` | composite 8.071; A41 9.85; A30 9.65 |
| 5 | COF | 第一资本金融 / Capital One Financial Corporation | Financial Services | $111.242B | 8 | `Alpha#1`, `Alpha#41` | composite 7.951; A1 9.55; A41 9.16 |
| 6 | UBER | 优步 / Uber Technologies, Inc. | Technology | $136.052B | 8 | `Alpha#53`, `Alpha#19` | composite 7.810; A53 9.80; A19 9.55 |
| 7 | OXY | 西方石油 / Occidental Petroleum Corporation | Energy | $54.164B | 8 | `Alpha#53`, `Alpha#1` | composite 7.789; A53 9.75; A1 9.41 |
| 8 | COP | 康菲石油 / ConocoPhillips | Energy | $161.743B | 8 | `Alpha#6`, `Alpha#53` | composite 7.690; A6 9.90; A53 9.06 |
| 9 | VLO | 瓦莱罗能源 / Valero Energy Corporation | Energy | $91.862B | 8 | `Alpha#1`, `Alpha#6` | composite 7.655; A1 10.00; A6 8.66 |
| 10 | CVX | 雪佛龙 / Chevron Corporation | Energy | $414.544B | 8 | `Alpha#30`, `Alpha#53` | composite 7.637; A30 10.00; A53 9.90 |
| 11 | CI | 信诺集团 / The Cigna Group | Healthcare | $71.704B | 8 | `Alpha#41`, `Alpha#53` | composite 7.612; A41 9.95; A53 9.95 |
| 12 | XOM | 埃克森美孚 / ExxonMobil Holdings Corporation | Energy | $653.41B | 8 | `Alpha#1`, `Alpha#41` | composite 7.612; A1 9.16; A41 8.66 |
| 13 | BLK | 贝莱德 / BlackRock, Inc. | Financial Services | $180.206B | 8 | `Alpha#12`, `Alpha#30` | composite 7.506; A12 9.90; A30 9.80 |
| 14 | EOG | EOG资源 / EOG Resources, Inc. | Energy | $77.099B | 7 | `Alpha#53`, `Alpha#41` | composite 7.464; A53 10.00; A41 9.80 |
| 15 | JPM | 摩根大通 / JPMorgan Chase & Co. | Financials | $857.656B | 7 | `Alpha#1`, `Alpha#53` | composite 7.450; A1 9.51; A53 8.81 |
| 16 | CRM | 赛富时 / Salesforce, Inc. | Technology | $163.127B | 7 | `Alpha#30`, `Alpha#41` | composite 7.386; A30 9.36; A41 8.86 |
| 17 | OKE | ONEOK / ONEOK, Inc. | Energy | $55.316B | 7 | `Alpha#53`, `Alpha#1` | composite 7.125; A53 7.63; A1 7.58 |
| 18 | NOW | 赛尔诺 / ServiceNow, Inc. | Technology | $96.319B | 7 | `Alpha#53`, `Alpha#41` | composite 7.061; A53 9.26; A41 9.21 |
| 19 | TGT | 塔吉特 / Target Corporation | Consumer Defensive | $77.858B | 7 | `Alpha#53`, `Alpha#41` | composite 7.005; A53 9.46; A41 9.41 |
| 20 | MPC | 马拉松石油 / Marathon Petroleum Corporation | Energy | $97.967B | 7 | `Alpha#1`, `Alpha#12` | composite 6.969; A1 9.95; A12 9.46 |

## 6. 按板块分类汇总

| Sector | Count | Tickers | 因子观察 | 风险提示 |
|---|---:|---|---|---|
| Energy | 9 | PSX, OXY, COP, VLO, CVX, XOM, EOG, OKE, MPC | `Alpha#1/#6/#12/#30/#41/#53` 多命中；反转 + 动量 + 量价结构。 | 油价/天然气、OPEC、crack spread、refining margins、地缘政治、环保监管。 |
| Financials / Financial Services | 4 | PNC, COF, BLK, JPM | `Alpha#1/#12/#30/#41/#53` 命中；银行/资管动量 + 反转 + 量价。 | 信用周期、利率、资产质量、监管、交易收入。 |
| Technology | 4 | MSFT, UBER, CRM, NOW | `Alpha#19/#30/#41/#53` 命中；MSFT 最强；UBER/NOW 反转。 | 估值、AI capex、cloud 竞争、监管、增长放缓。 |
| Healthcare | 2 | ELV, CI | `Alpha#30/#41/#53` 命中；趋势 + 反转。 | 医疗成本、监管、Medicaid/Medicare、赔付率。 |
| Consumer Defensive | 1 | TGT | `Alpha#41/#53` 命中；单日跌但因子反转。 | 消费、库存、毛利、财报。 |

**合计**：9 + 4 + 4 + 2 + 1 = 20。

## 7. 为什么不是全市场最优？风险与局限

1. **非全市场**：候选池约 180+ 只人工大盘股，不是 Nasdaq screener 全量、不是 S&P 500 全量、不是 NYSE+Nasdaq+OTC 全量。既有 sibling `[[synthesis/2026-11-29/wq101-alpha-daily]]` / `[[synthesis/2026-11-28/wq101-alpha-daily]]` 使用更大池 n=298/78，结果不可直接比较。
2. **非公式回测**：只用最近 ~3mo 日线；未做 walk-forward、样本外、稳定性、turnover、容量、交易成本、slippage、tax、risk parity、因子暴露中性化。WQ101 原始因子常需更长历史（如 250d）。
3. **公式口径**：按用户公式实现；`Alpha#1/#6/#19/#30` 与公开 WQ101 原始定义可能不同；用户给定 `Alpha#19/#30` 括号可能不平衡；`Alpha#30` raw 受成交量放大；`A53` raw outlier 可能来自 `close-low` 很小。
4. **VWAP 近似**：`Alpha#41` 用 `(H+L+C)/3` 近似 daily VWAP；未获取 intraday tick。`Alpha#12` 用日线 volume 变化，不是分钟级量价背离。
5. **市值口径**：`market cap > $10B` 依赖 Yahoo intraday 快照；未做最终收盘后市值；未做 shares outstanding 交叉验证；未排除 ADR/ETF 于全市场版本。
6. **基本面/事件**：PE/EPS/earnings/dividend 字段只作 sanity check；未读原始财报、10-K/10-Q、8-K、earnings call、SEC filing、公告全文；**websearch 不可用**；“近期事件”不作为已核实事实。
7. **数据质量**：Yahoo 数据可能延迟、修订、缺失；`regularMarket*` 与 chart bar 可能不一致；本报告因子使用 chart 日线；市值使用 quote 页；未做第三方交叉验证；`EA`/`FI` 本次日线不足排除。Black Friday 半日/Nov 30 无 bar 口径可能影响量能因子。
8. **因子拥挤**：WQ101 经典因子可能已被套利，尤其 momentum/reversal/volume 因子在高波动 regime 下失效；短期反转信号不代表长期持有收益。
9. **板块集中**：Top 20 有 Energy/Financials 集中；不适合直接等权买入；需做 sector cap、相关性、beta、liquidity、risk budget。
10. **不构成投资建议**：本报告不提供买卖、目标价、仓位、风险承受能力匹配；用户应自行核验并咨询持牌专业人士。

## 8. 复现说明

- 因子计算脚本在运行时拉取 Yahoo chart `range=3mo&interval=1d`；输出 `raw`, `factor_score`, `composite`, `top2`; 市值/PE/EPS 单独从 Yahoo quote 页面抓取。未修改 `raw/`。
- `rank`: average-tie percentile rank; `NaN→0.5`; `scale(x)=x/sum(abs(x))`.
- `correlation`: Pearson on specified windows; `stddev`: population; `delta(x,k)=x_t-x_{t-k}`; `delay(x,k)=x_{t-k}`; `sum(volume,5)=5d sum`.
- `pressure_t = ((close-low)-(high-close))/(close-low)`; if `close==low`, `pressure_t=0`.
- `daily VWAP proxy = (high+low+close)/3`.
- `Score = clip(round(1+9*mean(rank_A1, rank_A6, rank_A12, rank_A19, rank_A30, rank_A41, rank_A53)),1,10)`.
- 数据抓取失败项明确标注；未伪造数字。

## Sources

- Yahoo Finance chart API `https://query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=1d&range=3mo`.
- Yahoo Finance quote `https://finance.yahoo.com/quote/{symbol}`.
- Yahoo Finance indices `^GSPC`, `^IXIC`, `^DJI`, `^VIX`; sector ETFs `XLK`, `XLF`, `XLE`, `XLV`, `XLY`, `XLP`, `XLI`, `XLC`, `XLRE`, `XLB`, `XLU`, `SPY`.
- WorldQuant 101 Alpha formulas as provided in user request; no claim of exact official WorldQuant replication.
- `websearch` attempted and returned `Web search cancelled`; no independent news/filing verification.
