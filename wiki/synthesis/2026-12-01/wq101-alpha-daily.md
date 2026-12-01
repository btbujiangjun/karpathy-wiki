---
title: WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-12-01
type: synthesis
created: 2026-12-01
updated: 2026-12-01
sources: [yahoo-finance-chart-api, nasdaq-screener, yahoo-finance-quote, yahoo-finance-rss, worldquant-101-alphas]
tags: [wq101-alpha-daily, worldquant, alphas, factor-investing, momentum, reversal, volatility, volume-price, mean-reversion, trend, us-equities, large-cap, daily-digest]
---

# WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-12-01

> **不构成投资建议。** 本报告是基于公开行情 + 用户给定 WorldQuant 101 Alpha 公式的量化筛查研究，不是完整 WorldQuant 101 官方复现，不是全市场穷尽扫描，也不是对未来收益的承诺。所有因子值均为**真实日线数据上的数值计算 + 横截面百分位排序代理**；未做全市场正式回测、walk-forward、样本外、交易成本、slippage、流动性约束、风险预算或仓位优化。基本面/事件仅作 sanity check，**未读原始财报/10-K/10-Q/8-K/earnings call/SEC filing/公告全文，未独立核验新闻事实**。

## 1. 数据时间与可验证性

- **报告日**: 2026-12-01（环境 `Today`）。**最新完整美股交易日**: **2026-11-30**（周一收盘；抓取时无 `2026-12-01` US bar，不混入盘中/隔夜/期货）。候选池中 684/685 只 last_date=`2026-11-30`，1 只回退 `2026-11-27`。
- **`websearch` 状态**: 本环境 `websearch` 返回 `Web search cancelled`（**不可用**）；**未能独立核验新闻全文、公告原文、研报、财报原文**。「今日热点」仅用可复现**价量/板块** + Yahoo Finance RSS 头条（**未独立核验**，不作事实断言，**不计入打分**）。财报日/除息日来自 Yahoo `.calendar`（**预估、未独立核验**）。
- **行情来源**: Yahoo Finance `query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=1d&range=3mo` 日线 OHLCV，`auto_adjust=True`（split/dividend 调整 O/H/L/C；volume 不调整）；复现脚本于临时目录运行。**指数/板块**: `^GSPC`,`^IXIC`,`^DJI`,`^VIX`, `XLK/XLF/XLE/XLV/XLY/XLP/XLI/XLC/XLRE/XLB/XLU/SPY`（`range=1mo`，最近可用 session 快照，**非 2026-12-01 收盘**）。
- **候选池**: Nasdaq screener (`api.nasdaq.com/api/screener/stocks`, 7372 行) → **美国 `country=United States` + `marketCap>$10B` + 普通股**（剔除 ETF/Fund/Trust/ETN/preferred/warrant/unit；`BRK/A`→`BRK-A` 等规范化）→ **686** 只；Yahoo 可解析 **685** 只用于打分（被剔除 **`ANT` Anthropic, PBC**：近期上市、仅 7 根 `2026-11-25→2026-11-30` 日线 <12，不足以算 7 因子窗口；市值 `~$1.42T`/Technology 但历史不足；**不伪造因子**）。**不是全市场、不是完整 S&P 500/NYSE+Nasdaq+OTC、不是全量 Nasdaq screener；不能证明 Top 20 是全市场绝对最优。** 板块取 Yahoo `.info.sector`（Nasdaq sector 仅作 fallback；空 sector 不假设）。
- **市值口径**: `market cap > $10B` 依赖 Nasdaq screener + Yahoo intraday 快照；**非收盘后最终市值**；未做 shares outstanding 交叉验证；未做 ADR/ETF 同口径（已剔除 ETF；ADR 是否纳入取决于 screener，本池以 US 普通股为主，个别 ADR 可能混入）。**中文名为译名，非官方中文名。**
- **语言**: 正文中文；技术名词/ticker/因子名/表头/frontmatter key 保留英文；公司名中英文并列。

## 2. 市场概览（今日热点 / 主要指数 / 板块轮动）

> 口径：最新可用 session（**2026-11-30 收盘**，非 2026-12-01）；`websearch` 不可用，**热点不作已核实事实**。

### 主要指数

| Index | Level | Change | Last Date |
|---|---:|---:|---|
| S&P 500 `^GSPC` | 7344.73 | +0.65% | 2026-11-30 |
| Nasdaq Composite `^IXIC` | 24479.21 | +1.45% | 2026-11-30 |
| Dow Jones `^DJI` | 50823.73 | +0.10% | 2026-11-30 |
| CBOE VIX `^VIX` | 21.96 | -7.77% | 2026-11-30 |
| S&P 500 ETF `SPY` | 732.92 | +0.63% | 2026-11-30 |

### 板块轮动（sector ETF vs previous close）

| Sector ETF | Sector | Change |
|---|---|---:|
| XLK | Information Technology | +1.06% |
| XLC | Communication Services | +1.66% |
| XLI | Industrials | +0.84% |
| XLY | Consumer Discretionary | +0.27% |
| XLE | Energy | +0.89% |
| XLF | Financials | -0.51% |
| XLRE | Real Estate | -1.02% |
| XLB | Materials | -0.59% |
| XLV | Health Care | -0.49% |
| XLP | Consumer Staples | -1.59% |
| XLU | Utilities | -0.39% |
| SPY | S&P 500 ETF | +0.63% |

### 今日热点（两层口径）

**(a) 可复现价量观察（基于 2026-11-30 session + 3mo 因子，非新闻）:**

1. **大盘风险偏好改善**: S&P 500 +0.65%、Nasdaq +1.45%、Dow +0.10%，VIX -7.77%（21.96）；上一交易日 2026-11-27 为 Black Friday 半日、2026-11-26 感恩节休市，**半日成交量可能扭曲量能因子**（`A6/A12/A30`）。
2. **板块轮动**: 领先 XLK +1.06%、XLC +1.66%、XLI +0.84%、XLE +0.89%；XLF -0.51%；落后 XLP -1.59%、XLRE -1.02%。
3. **本 Top 20 因子结构**: 见下方板块汇总；当前组合**板块集中**（Financial Services 居多），**不代表全市场唯一方向**，需做 sector cap/相关性/beta/risk budget。
4. **个股当日**: Top 20 多数**单日下跌但因子反转/均值回复占优**（见 Day Chg + `A12/A19/A53`），不可误读为「今日已上涨」。

**(b) Yahoo Finance RSS 头条（未独立核验，不计入打分；`websearch` 不可用）:**

- [TheStreet] Long-term bonds: A safer bet than the S&P 500 if inflation eases?（2026-12-01）
- [Motley Fool] The Market Just Gave Up All of Its Gains From This Year. Is a Market Crash Around the Corner?（2026-11-30）
- [ETF.com] ETFs Pull In $24.8B as Investors Buy the Dip（2026-11-30）
- [Yahoo] Wall Street's Black Friday rally was its third best since 1950（2026-11-30）
- [Yahoo] Dow Jones Futures: Anthropic, Elon Musk-Led SpaceX, Tesla Rally; Nvidia's Jensen Huang Set To Testify（2026-12-01）
- [Yahoo] US stocks climb as tech firms extend recovery（2026-11-30）
> 与价量口径可能张力（如「correction territory」vs 11-30 上涨）；**均不作事实断言**，需用户自行核验原文。

## 3. WorldQuant 101 因子框架（用户给定公式 + 重构口径）

本报告按**用户给定公式**实现。**部分与公开 WorldQuant 101 原始定义不一致；以用户当前公式为准，并标注近似。** 用户给定 `Alpha#19` / `Alpha#30` 文本括号可能不平衡，本报告采用下述可复现重构。

| Factor | 维度 | 用户给定/采用公式 | 当前解读 |
|---|---|---|---|
| `A1` | 动量/自相关 | `Rank(Correlation(Delay(close,1), close, 10))` | 最近 11 收盘构造 10 对 `(close_{t-1},close_t)`，Pearson，再横截面 rank→score。**注：公开 WQ101 Alpha#1 原始定义并非此式。** |
| `A6` | 量价 | `Correlation(open, volume, 10)` | 最近 10 日 `open` 与 `volume` Pearson。**注：公开 WQ101 Alpha#6 通常为 `-1 * correlation(open,volume,10)`；本报告按用户公式不加 `-1`。** |
| `A12` | 量价背离 | `sign(delta(volume,1)) * (-1 * delta(close,1))` | 日线 volume 变化符号 × `-1*(close_t-close_{t-1})`；成交量↑+价格↓ 或 量↓价↑ 得高分。**非分钟级量价背离。** |
| `A19` | 均值回复 | `-1 * rank(stddev(abs(close-open),5) + (close-open) + rank(correlation(close,open,10)))` | `stddev(abs(close-open),5)`(population) + `(close-open)` + `rank(correlation(close,open,10))` 内层横截面 rank，外层 `-1*rank`。raw∈(-1,0]，越接近 0 越强。**注：公开 WQ101 Alpha#19 原始定义不同。** |
| `A30` | 波动率/量能 | `-1 * rank(2*scale(rank(X)) - scale(rank(delta(close,3)))) * sum(volume,5); X=((close-low)-(high-close))/(high-low)*volume` | `X=((close-low)-(high-close))/(high-low)*volume`；`rank(X)`,`scale(z)=z/sum(abs(z))`,`rank(delta(close,3))` 内层横截面；`-1*rank(2*scale(rank(X))-scale(rank(delta)))*sum(volume,5)`。**raw 受 `sum(volume,5)` 放大，仅用于横截面 rank；用户括号不平衡/`*sum(volume,5)`位置与原版WQ101#30差异标注；high==low 记 X=0；公开 WQ101 原始定义不同。** |
| `A41` | 趋势强度 | `((high*low)^0.5) - vwap; vwap~(H+L+C)/3` | `sqrt(high*low)-vwap`。**VWAP 近似 `(H+L+C)/3`**；日线无 intraday tick；**公开 WQ101 Alpha#41 与此一致但 VWAP 口径需注意。** |
| `A53` | 反转 | `-1 * Delta(((close-low)-(high-close))/(close-low), 9); close==low->pressure=0` | `pressure=((close-low)-(high-close))/(close-low)`; `close==low`→0; `-1*(pressure_t - pressure_{t-9})`。**注：公开 WQ101 Alpha#53 与此一致。** |

### 评分方法

- **候选池**: Nasdaq screener US 普通股 `marketCap>$10B`，n=685；未覆盖全市场；未纳入 ETF/preferred。
- **raw→score**: 每因子 raw 横截面 **average-tie percentile rank** `r∈[0,1]`（`(rank-1)/(n-1)`，ties average；n=685），`factor_score=1+9*r∈[1,10]`。
- **NaN/数据不足**: `r=0.5`（中性）；缺失不伪造；`high==low`/`close==low`/`close-low==0` 分母按上述规则处理；窗口不足（<12 bar）剔除。
- **综合评分**: `composite=mean(score_A1,score_A6,score_A12,score_A19,score_A30,score_A41,score_A53)`，1–10；`Score=clip(round(composite),1,10)`。表保留 `composite` 一位小数。**等权仅本报告透明打分，非 WorldQuant 官方权重。**
- **匹配因子**: 每股取 `factor_score` 最高 1–2 个 `Alpha`；**强度=score/10**；**方向**用 raw 符号/排序含义。**不同因子 raw scale 不同，不可跨因子比较绝对值；以 score 为准。**
- **未计入**: 基本面/新闻/event score、sector cap、liquidity filter、beta、volatility cap、trading cost、tax、position sizing。基本面仅 sanity。**Score 不是收益预测。**

## 4. Top 20 精选 + 逐股因子解读

按 `composite` 降序。`Last Close`=因子计算用最近完整交易日收盘；`Day Chg`=相对前一交易日；`Market Cap`=Yahoo intraday + Nasdaq。PE/EPS/财报日为 sanity，**不计入 composite**。中文名为译名。

### 1. MRSH 墨菲·麦克伦南 / Marsh & McLennan Companies, Inc.

- **板块**: Financial Services / Insurance Brokers
- **市值**: $102.117B（Yahoo intraday 快照；Nasdaq screener `$103,838,063,587`）
- **Last Close**: $214.75（2026-11-30）  **Day Chg**: -1.51%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A6`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.8181` score=**9.06/10** (强) → 正自相关(+0.82)
  - `A6` 量价 raw=`0.5210` score=**9.70/10** (强) → 量价正相关(+0.52)
  - `A12` 量价背离 raw=`3.2900` score=**9.00/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1401` score=**8.75/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-932879.5620` score=**9.03/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.7055` score=**9.20/10** (强) → 价格站上均价/趋势强(+0.71)
  - `A53` 反转 raw=`77.3585` score=**9.76/10** (强) → 买压改善/反转(+77.36)
- **综合评分 Score**: **9/10**（composite **9.214**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A53` 买压改善/反转(+77.36)（score 9.8） + `A6`（9.7）；PE_TTM 25.54 / FwdPE 18.72 / EPS_TTM 8.41 / FwdEPS 11.47；利润率 0.142 ROE 0.272；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；保险经纪周期、承保亏损、客户流失。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 25.54, FwdPE 18.72, EPS_TTM 8.41, FwdEPS 11.47, 股息率 1.82%, beta 0.52, 利润率 0.142, ROE 0.272, P/B 6.96, 52wk [156.60,219.10]; 财报日(Yahoo预估,**未独立核验**) 2027-01-28; 除息日 2026-10-01.

### 2. BRK-A 伯克希尔·哈撒韦 / Berkshire Hathaway Inc.

- **板块**: Financial Services / Insurance - Diversified
- **市值**: $1.219T（Yahoo intraday 快照；Nasdaq screener `$1,284,031,140,926`）
- **Last Close**: $860800.00（2026-11-30）  **Day Chg**: -1.37%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A41`、`A19`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7896` score=**8.66/10** (强) → 正自相关(+0.79)
  - `A6` 量价 raw=`0.6681` score=**9.92/10** (强) → 量价正相关(+0.67)
  - `A12` 量价背离 raw=`11990.0000` score=**10.00/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0015` score=**10.00/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-699.5620` score=**9.99/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`2117.2140` score=**10.00/10** (强) → 价格站上均价/趋势强(+2117.21)
  - `A53` 反转 raw=`-0.5982` score=**5.58/10** (中性) → 买压恶化(-0.60)
- **综合评分 Score**: **9/10**（composite **9.163**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A41` 价格站上均价/趋势强(+2117.21)（score 10.0） + `A19`（10.0）；PE_TTM 16.23 / FwdPE 25.97 / EPS_TTM 53023.56 / FwdEPS 33147.59；利润率 0.195 ROE 0.106；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；超大流通盘、不可分割性、控股公司折价、资本配置不确定。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 16.23, FwdPE 25.97, EPS_TTM 53023.56, FwdEPS 33147.59, 股息率 0.00%, beta 0.57, 利润率 0.195, ROE 0.106, P/B 1.60, 52wk [698000.00,894950.00]; 财报日(Yahoo预估,**未独立核验**) 2027-03-02; 除息日 n/a.

### 3. PHM 普尔特集团 / PulteGroup, Inc.

- **板块**: Consumer Cyclical / Residential Construction
- **市值**: $23.998B（Yahoo intraday 快照；Nasdaq screener `$24,763,350,148`）
- **Last Close**: $130.36（2026-11-30）  **Day Chg**: -3.07%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A19`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7781` score=**8.47/10** (中) → 正自相关(+0.78)
  - `A6` 量价 raw=`0.3295` score=**9.04/10** (强) → 量价正相关(+0.33)
  - `A12` 量价背离 raw=`4.1300` score=**9.22/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0774` score=**9.32/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-2322125.5474` score=**7.45/10** (中) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.7005` score=**9.18/10** (强) → 价格站上均价/趋势强(+0.70)
  - `A53` 反转 raw=`212.6077` score=**9.96/10** (强) → 买压改善/反转(+212.61)
- **综合评分 Score**: **9/10**（composite **8.949**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Consumer Cyclical；核心 `A53` 买压改善/反转(+212.61)（score 10.0） + `A19`（9.3）；PE_TTM 13.96 / FwdPE 13.85 / EPS_TTM 9.34 / FwdEPS 9.41；利润率 0.112 ROE 0.139；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 消费周期、库存、毛利、营销支出、财报不及预期；地产周期、利率敏感、土地成本、库存去化。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 13.96, FwdPE 13.85, EPS_TTM 9.34, FwdEPS 9.41, 股息率 0.80%, beta 1.18, 利润率 0.112, ROE 0.139, P/B 1.84, 52wk [107.16,144.50]; 财报日(Yahoo预估,**未独立核验**) 2027-01-28; 除息日 2026-12-15.

### 4. PNC PNC金融服务集团 / The PNC Financial Services Group, Inc.

- **板块**: Financial Services / Banks - Regional
- **市值**: $87.303B（Yahoo intraday 快照；Nasdaq screener `$88,402,140,405`）
- **Last Close**: $220.03（2026-11-30）  **Day Chg**: -1.20%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A1`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.8244` score=**9.16/10** (强) → 正自相关(+0.82)
  - `A6` 量价 raw=`0.2198` score=**8.37/10** (中) → 量价正相关(+0.22)
  - `A12` 量价背离 raw=`2.6700` score=**8.70/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1051` score=**9.07/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-1474370.8029` score=**8.34/10** (中) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.6425` score=**9.08/10** (强) → 价格站上均价/趋势强(+0.64)
  - `A53` 反转 raw=`63.8999` score=**9.72/10** (强) → 买压改善/反转(+63.90)
- **综合评分 Score**: **9/10**（composite **8.919**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A53` 买压改善/反转(+63.90)（score 9.7） + `A1`（9.2）；PE_TTM 11.59 / FwdPE 10.31 / EPS_TTM 18.98 / FwdEPS 21.34；利润率 0.317 ROE 0.131；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；区域银行信用风险、商业地产敞口、净息差收窄。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 11.59, FwdPE 10.31, EPS_TTM 18.98, FwdEPS 21.34, 股息率 3.59%, beta 0.91, 利润率 0.317, ROE 0.131, P/B 1.55, 52wk [190.01,258.96]; 财报日(Yahoo预估,**未独立核验**) 2027-01-15; 除息日 2026-10-14.

### 5. VMC 火神材料 / Vulcan Materials Company

- **板块**: Basic Materials / Building Materials
- **市值**: $37.338B（Yahoo intraday 快照；Nasdaq screener `$37,894,974,040`）
- **Last Close**: $290.92（2026-11-30）  **Day Chg**: -1.40%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A12`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7696` score=**8.31/10** (中) → 正自相关(+0.77)
  - `A6` 量价 raw=`0.1991` score=**8.16/10** (中) → 量价正相关(+0.20)
  - `A12` 量价背离 raw=`4.1300` score=**9.21/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1066` score=**9.05/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-869786.2774` score=**9.12/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.6488` score=**9.09/10** (强) → 价格站上均价/趋势强(+0.65)
  - `A53` 反转 raw=`20.7609` score=**9.21/10** (强) → 买压改善/反转(+20.76)
- **综合评分 Score**: **9/10**（composite **8.879**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Basic Materials；核心 `A53` 买压改善/反转(+20.76)（score 9.2） + `A12`（9.2）；PE_TTM 33.95 / FwdPE 28.84 / EPS_TTM 8.57 / FwdEPS 10.09；利润率 0.138 ROE 0.129；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 大宗商品价格、需求周期、成本、环保与贸易政策；聚合物/砂石成本、住房需求、建筑周期。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 33.95, FwdPE 28.84, EPS_TTM 8.57, FwdEPS 10.09, 股息率 0.71%, beta 0.99, 利润率 0.138, ROE 0.129, P/B 4.44, 52wk [237.03,331.09]; 财报日(Yahoo预估,**未独立核验**) 2027-02-16; 除息日 2026-11-09.

### 6. HCA HCA医疗 / HCA Healthcare, Inc.

- **板块**: Healthcare / Medical Care Facilities
- **市值**: $102.495B（Yahoo intraday 快照；Nasdaq screener `$104,761,677,675`）
- **Last Close**: $490.66（2026-11-30）  **Day Chg**: -2.06%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A30`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.6053` score=**4.95/10** (中性) → 正自相关(+0.61)
  - `A6` 量价 raw=`0.1636` score=**7.87/10** (中) → 量价正相关(+0.16)
  - `A12` 量价背离 raw=`10.3100` score=**9.84/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0263` score=**9.78/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-253336.6423` score=**9.87/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`2.2369` score=**9.86/10** (强) → 价格站上均价/趋势强(+2.24)
  - `A53` 反转 raw=`27.2360` score=**9.38/10** (强) → 买压改善/反转(+27.24)
- **综合评分 Score**: **9/10**（composite **8.792**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Healthcare；核心 `A30` 波动结构+量能信号（score 9.9） + `A41`（9.9）；PE_TTM 16.28 / FwdPE 15.70 / EPS_TTM 30.13 / FwdEPS 31.24；利润率 0.086 ROE n/a；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 政策监管、赔付/续保、医药成本、财报；医疗监管、Medicaid/支付费率、人力成本、医院入住率。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 16.28, FwdPE 15.70, EPS_TTM 30.13, FwdEPS 31.24, 股息率 0.62%, beta 1.10, 利润率 0.086, ROE n/a, P/B -12.81, 52wk [353.99,556.52]; 财报日(Yahoo预估,**未独立核验**) 2027-01-26; 除息日 2026-12-15.

### 7. MKL 马克尔集团 / Markel Group Inc.

- **板块**: Financial Services / Insurance - Property & Casualty
- **市值**: $23.897B（Yahoo intraday 快照；Nasdaq screener `$24,284,644,989`）
- **Last Close**: $1954.10（2026-11-30）  **Day Chg**: -1.63%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A41`、`A19`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.4586` score=**3.31/10** (弱) → 正自相关(+0.46)
  - `A6` 量价 raw=`0.2259` score=**8.43/10** (中) → 量价正相关(+0.23)
  - `A12` 量价背离 raw=`32.4301` score=**9.95/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0073` score=**9.95/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-325348.2482` score=**9.80/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`5.7369` score=**9.95/10** (强) → 价格站上均价/趋势强(+5.74)
  - `A53` 反转 raw=`125.1652` score=**9.88/10** (强) → 买压改善/反转(+125.17)
- **综合评分 Score**: **9/10**（composite **8.752**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A41` 价格站上均价/趋势强(+5.74)（score 9.9） + `A19`（9.9）；PE_TTM 14.09 / FwdPE 16.19 / EPS_TTM 138.72 / FwdEPS 120.71；利润率 0.111 ROE 0.098；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；保险承保波动、资本配置、市场风险敞口。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 14.09, FwdPE 16.19, EPS_TTM 138.72, FwdEPS 120.71, 股息率 0.00%, beta 0.58, 利润率 0.111, ROE 0.098, P/B 1.29, 52wk [1704.17,2207.59]; 财报日(Yahoo预估,**未独立核验**) 2027-02-04; 除息日 n/a.

### 8. SPG 西蒙地产集团 / Simon Property Group, Inc.

- **板块**: Real Estate / REIT - Retail
- **市值**: $88.289B（Yahoo intraday 快照；Nasdaq screener `$75,922,386,478`）
- **Last Close**: $233.24（2026-11-30）  **Day Chg**: -0.86%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A30`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.6628` score=**6.06/10** (中性) → 正自相关(+0.66)
  - `A6` 量价 raw=`0.4570` score=**9.51/10** (强) → 量价正相关(+0.46)
  - `A12` 量价背离 raw=`2.0300` score=**8.35/10** (中) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1241` score=**8.89/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-518175.1825` score=**9.57/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.5180` score=**8.87/10** (强) → 价格站上均价/趋势强(+0.52)
  - `A53` 反转 raw=`313.6969` score=**9.99/10** (强) → 买压改善/反转(+313.70)
- **综合评分 Score**: **9/10**（composite **8.748**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Real Estate；核心 `A53` 买压改善/反转(+313.70)（score 10.0） + `A30`（9.6）；PE_TTM 16.74 / FwdPE 34.40 / EPS_TTM 13.93 / FwdEPS 6.78；利润率 0.631 ROE 1.252；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 利率、资本化率、occupancy、租金、物业类型集中；利率、资本化率、租户集中、零售 occupancy。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 16.74, FwdPE 34.40, EPS_TTM 13.93, FwdEPS 6.78, 股息率 3.91%, beta 1.31, 利润率 0.631, ROE 1.252, P/B 18.59, 52wk [177.88,238.50]; 财报日(Yahoo预估,**未独立核验**) 2027-02-02; 除息日 2026-12-10.

### 9. AIZ 阿索伦特 / Assurant, Inc.

- **板块**: Financial Services / Insurance - Property & Casualty
- **市值**: $15.899B（Yahoo intraday 快照；Nasdaq screener `$16,102,268,493`）
- **Last Close**: $324.03（2026-11-30）  **Day Chg**: -1.26%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A19`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7266` score=**7.44/10** (中) → 正自相关(+0.73)
  - `A6` 量价 raw=`0.1025` score=**7.26/10** (中) → 量价正相关(+0.10)
  - `A12` 量价背离 raw=`4.1500` score=**9.24/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0540` score=**9.53/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-856824.5255` score=**9.13/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.9111` score=**9.42/10** (强) → 价格站上均价/趋势强(+0.91)
  - `A53` 反转 raw=`12.6733` score=**8.99/10** (强) → 买压改善/反转(+12.67)
- **综合评分 Score**: **9/10**（composite **8.715**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A19` 低波动+非追涨+量价配合(均值回复)（score 9.5） + `A41`（9.4）；PE_TTM 15.36 / FwdPE 13.24 / EPS_TTM 21.09 / FwdEPS 24.47；利润率 0.078 ROE 0.183；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；承保亏损、赔付率、客户续保。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 15.36, FwdPE 13.24, EPS_TTM 21.09, FwdEPS 24.47, 股息率 1.17%, beta 0.51, 利润率 0.078, ROE 0.183, P/B 2.66, 52wk [209.86,330.00]; 财报日(Yahoo预估,**未独立核验**) 2027-02-10; 除息日 2026-12-07.

### 10. WSM 威廉姆斯-索诺玛 / Williams-Sonoma, Inc.

- **板块**: Consumer Cyclical / Specialty Retail
- **市值**: $24.197B（Yahoo intraday 快照；Nasdaq screener `$24,921,851,936`）
- **Last Close**: $206.69（2026-11-30）  **Day Chg**: -2.90%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A19`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7964` score=**8.72/10** (强) → 正自相关(+0.80)
  - `A6` 量价 raw=`0.2134` score=**8.27/10** (中) → 量价正相关(+0.21)
  - `A12` 量价背离 raw=`6.1700` score=**9.61/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0336` score=**9.71/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-3785687.5912` score=**6.07/10** (中性) → 波动结构偏弱
  - `A41` 趋势强度 raw=`1.1422` score=**9.62/10** (强) → 价格站上均价/趋势强(+1.14)
  - `A53` 反转 raw=`10.5040` score=**8.89/10** (强) → 买压改善/反转(+10.50)
- **综合评分 Score**: **9/10**（composite **8.699**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Consumer Cyclical；核心 `A19` 低波动+非追涨+量价配合(均值回复)（score 9.7） + `A41`（9.6）；PE_TTM 20.88 / FwdPE 19.83 / EPS_TTM 9.90 / FwdEPS 10.42；利润率 0.150 ROE 0.572；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 消费周期、库存、毛利、营销支出、财报不及预期；高端消费、利率(财务)、库存、门店同店。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 20.88, FwdPE 19.83, EPS_TTM 9.90, FwdEPS 10.42, 股息率 1.43%, beta 1.49, 利润率 0.150, ROE 0.572, P/B 10.99, 52wk [165.51,274.45]; 财报日(Yahoo预估,**未独立核验**) 2027-03-17; 除息日 2026-10-16.

### 11. JLL 仲量联行 / Jones Lang LaSalle Incorporated

- **板块**: Real Estate / Real Estate Services
- **市值**: $16.820B（Yahoo intraday 快照；Nasdaq screener `$17,160,807,689`）
- **Last Close**: $368.21（2026-11-30）  **Day Chg**: -2.13%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A12`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.6644` score=**6.09/10** (中性) → 正自相关(+0.66)
  - `A6` 量价 raw=`0.1985` score=**8.14/10** (中) → 量价正相关(+0.20)
  - `A12` 量价背离 raw=`8.0200` score=**9.75/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1095` score=**9.03/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-495205.8394` score=**9.64/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`1.2002` score=**9.67/10** (强) → 价格站上均价/趋势强(+1.20)
  - `A53` 反转 raw=`5.8264` score=**8.54/10** (强) → 买压改善/反转(+5.83)
- **综合评分 Score**: **9/10**（composite **8.694**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Real Estate；核心 `A12` 成交量↑+价格↓/量↓价↑(反转)（score 9.8） + `A41`（9.7）；PE_TTM 16.14 / FwdPE 12.69 / EPS_TTM 22.81 / FwdEPS 29.01；利润率 0.039 ROE 0.145；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 利率、资本化率、occupancy、租金、物业类型集中；商业地产周期、租金、资产管理费、办公 vacancy。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 16.14, FwdPE 12.69, EPS_TTM 22.81, FwdEPS 29.01, 股息率 0.00%, beta 1.28, 利润率 0.039, ROE 0.145, P/B 2.19, 52wk [259.83,395.79]; 财报日(Yahoo预估,**未独立核验**) 2027-02-17; 除息日 2019-11-14.

### 12. SWKS 斯卡伊沃克斯 / Skyworks Solutions, Inc.

- **板块**: Technology / Semiconductors
- **市值**: $19.991B（Yahoo intraday 快照；Nasdaq screener `$20,352,501,369`）
- **Last Close**: $85.12（2026-11-30）  **Day Chg**: -1.78%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A30`、`A53`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7265` score=**7.43/10** (中) → 正自相关(+0.73)
  - `A6` 量价 raw=`0.2256` score=**8.42/10** (中) → 量价正相关(+0.23)
  - `A12` 量价背离 raw=`1.5400` score=**7.88/10** (中) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1445` score=**8.71/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-399754.1606` score=**9.72/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.5616` score=**8.99/10** (强) → 价格站上均价/趋势强(+0.56)
  - `A53` 反转 raw=`57.2147` score=**9.66/10** (强) → 买压改善/反转(+57.21)
- **综合评分 Score**: **9/10**（composite **8.686**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Technology；核心 `A30` 波动结构+量能信号（score 9.7） + `A53`（9.7）；PE_TTM 70.93 / FwdPE 11.33 / EPS_TTM 1.20 / FwdEPS 7.51；利润率 0.043 ROE 0.030；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 估值、竞争、研发节奏、周期性、监管；半导体周期、手机需求、客户集中、估值(高PE/前瞻)。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 70.93, FwdPE 11.33, EPS_TTM 1.20, FwdEPS 7.51, 股息率 0.00%, beta 1.49, 利润率 0.043, ROE 0.030, P/B 2.22, 52wk [51.93,93.24]; 财报日(Yahoo预估,**未独立核验**) 2027-02-03; 除息日 2026-05-26.

### 13. AZO 奥托佐恩 / AutoZone, Inc.

- **板块**: Consumer Cyclical / Auto Parts
- **市值**: $52.568B（Yahoo intraday 快照；Nasdaq screener `$54,734,278,646`）
- **Last Close**: $3266.23（2026-11-30）  **Day Chg**: -3.91%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A19`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.4991` score=**3.61/10** (弱) → 正自相关(+0.50)
  - `A6` 量价 raw=`0.2655` score=**8.63/10** (强) → 量价正相关(+0.27)
  - `A12` 量价背离 raw=`132.9800` score=**9.97/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0029` score=**9.99/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-647653.7226` score=**9.38/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`20.4088` score=**9.97/10** (强) → 价格站上均价/趋势强(+20.41)
  - `A53` 反转 raw=`11.4585` score=**8.96/10** (强) → 买压改善/反转(+11.46)
- **综合评分 Score**: **9/10**（composite **8.645**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Consumer Cyclical；核心 `A19` 低波动+非追涨+量价配合(均值回复)（score 10.0） + `A41`（10.0）；PE_TTM 21.44 / FwdPE 17.03 / EPS_TTM 152.32 / FwdEPS 191.80；利润率 0.127 ROE n/a；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 消费周期、库存、毛利、营销支出、财报不及预期；汽车耐用品周期、DIY/专业渠道、同店、库存。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 21.44, FwdPE 17.03, EPS_TTM 152.32, FwdEPS 191.80, 股息率 0.00%, beta 0.37, 利润率 0.127, ROE n/a, P/B -21.11, 52wk [2730.65,3996.25]; 财报日(Yahoo预估,**未独立核验**) 2026-12-08; 除息日 n/a.

### 14. HONA 霍尼韦尔航空航天 / Honeywell Aerospace Inc.

- **板块**: Industrials / Aerospace & Defense
- **市值**: $52.228B（Yahoo intraday 快照；Nasdaq screener `$53,134,535,714`）
- **Last Close**: $164.74（2026-11-30）  **Day Chg**: -1.71%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A30`、`A6`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.6447` score=**5.57/10** (中性) → 正自相关(+0.64)
  - `A6` 量价 raw=`0.4876` score=**9.60/10** (强) → 量价正相关(+0.49)
  - `A12` 量价背离 raw=`2.8600` score=**8.80/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.2380` score=**7.87/10** (中) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-264110.6569` score=**9.86/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.8116` score=**9.37/10** (强) → 价格站上均价/趋势强(+0.81)
  - `A53` 反转 raw=`5.8625` score=**8.55/10** (强) → 买压改善/反转(+5.86)
- **综合评分 Score**: **9/10**（composite **8.518**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Industrials；核心 `A30` 波动结构+量能信号（score 9.9） + `A6`（9.6）；PE_TTM 44.77 / FwdPE 18.85 / EPS_TTM 3.68 / FwdEPS 8.74；利润率 0.113 ROE n/a；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 订单周期、原材料、供应链、资本开支；航空航天周期、国防预算、原材料、供应链。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 44.77, FwdPE 18.85, EPS_TTM 3.68, FwdEPS 8.74, 股息率 0.95%, beta n/a, 利润率 0.113, ROE n/a, P/B -20.31, 52wk [147.40,297.50]; 财报日(Yahoo预估,**未独立核验**) 2027-02-25; 除息日 2026-11-13.

### 15. AON 怡安集团 / Aon plc

- **板块**: Financial Services / Insurance Brokers
- **市值**: $72.634B（Yahoo intraday 快照；Nasdaq screener `$73,943,140,551`）
- **Last Close**: $342.36（2026-11-30）  **Day Chg**: -1.74%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A6`、`A19`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.6506` score=**5.70/10** (中性) → 正自相关(+0.65)
  - `A6` 量价 raw=`0.5561` score=**9.78/10** (强) → 量价正相关(+0.56)
  - `A12` 量价背离 raw=`6.0700` score=**9.59/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0423` score=**9.63/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-3054531.9708` score=**6.79/10** (中) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.9539` score=**9.47/10** (强) → 价格站上均价/趋势强(+0.95)
  - `A53` 反转 raw=`6.2348` score=**8.61/10** (强) → 买压改善/反转(+6.23)
- **综合评分 Score**: **9/10**（composite **8.510**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A6` 量价正相关(+0.56)（score 9.8） + `A19`（9.6）；PE_TTM 18.69 / FwdPE 16.93 / EPS_TTM 18.32 / FwdEPS 20.22；利润率 0.222 ROE 0.434；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；经纪与咨询周期、客户集中、监管。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 18.69, FwdPE 16.93, EPS_TTM 18.32, FwdEPS 20.22, 股息率 0.94%, beta 0.61, 利润率 0.222, ROE 0.434, P/B 7.19, 52wk [266.33,382.34]; 财报日(Yahoo预估,**未独立核验**) 2027-01-29; 除息日 2026-11-02.

### 16. SHW 舍文-威廉姆斯 / The Sherwin-Williams Company

- **板块**: Basic Materials / Specialty Chemicals
- **市值**: $86.865B（Yahoo intraday 快照；Nasdaq screener `$87,839,007,098`）
- **Last Close**: $359.56（2026-11-30）  **Day Chg**: -1.01%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A30`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7709` score=**8.34/10** (中) → 正自相关(+0.77)
  - `A6` 量价 raw=`0.0117` score=**6.43/10** (中性) → 量价正相关(+0.01)
  - `A12` 量价背离 raw=`3.6800` score=**9.11/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.2204` score=**8.03/10** (中) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-350805.4015` score=**9.78/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.6986` score=**9.17/10** (强) → 价格站上均价/趋势强(+0.70)
  - `A53` 反转 raw=`6.9111` score=**8.70/10** (强) → 买压改善/反转(+6.91)
- **综合评分 Score**: **9/10**（composite **8.506**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Basic Materials；核心 `A30` 波动结构+量能信号（score 9.8） + `A41`（9.2）；PE_TTM 32.87 / FwdPE 27.30 / EPS_TTM 10.94 / FwdEPS 13.17；利润率 0.107 ROE 0.637；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 大宗商品价格、需求周期、成本、环保与贸易政策；利率(财务)、住房周期、原材料、经销库存。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 32.87, FwdPE 27.30, EPS_TTM 10.94, FwdEPS 13.17, 股息率 0.88%, beta 1.05, 利润率 0.107, ROE 0.637, P/B 21.72, 52wk [289.86,377.77]; 财报日(Yahoo预估,**未独立核验**) 2027-01-26; 除息日 2026-11-13.

### 17. HD 家得宝 / The Home Depot, Inc.

- **板块**: Consumer Cyclical / Home Improvement Retail
- **市值**: $354.527B（Yahoo intraday 快照；Nasdaq screener `$361,621,654,313`）
- **Last Close**: $355.29（2026-11-30）  **Day Chg**: -1.89%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A19`、`A41`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.8261` score=**9.18/10** (强) → 正自相关(+0.83)
  - `A6` 量价 raw=`0.0306` score=**6.65/10** (中) → 量价正相关(+0.03)
  - `A12` 量价背离 raw=`6.8600` score=**9.66/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0292` score=**9.75/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-1096843.2117` score=**8.82/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`1.2546` score=**9.70/10** (强) → 价格站上均价/趋势强(+1.25)
  - `A53` 反转 raw=`-0.6087` score=**5.54/10** (中性) → 买压恶化(-0.61)
- **综合评分 Score**: **8/10**（composite **8.471**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Consumer Cyclical；核心 `A19` 低波动+非追涨+量价配合(均值回复)（score 9.8） + `A41`（9.7）；PE_TTM 24.60 / FwdPE 22.66 / EPS_TTM 14.44 / FwdEPS 15.68；利润率 0.084 ROE 0.948；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 消费周期、库存、毛利、营销支出、财报不及预期；住房周期、利率、同店、Pro 需求。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 24.60, FwdPE 22.66, EPS_TTM 14.44, FwdEPS 15.68, 股息率 2.57%, beta 0.95, 利润率 0.084, ROE 0.948, P/B 19.55, 52wk [277.15,397.63]; 财报日(Yahoo预估,**未独立核验**) 2027-02-23; 除息日 2026-12-03.

### 18. DD 杜邦 / DuPont de Nemours, Inc.

- **板块**: Basic Materials / Specialty Chemicals
- **市值**: $20.487B（Yahoo intraday 快照；Nasdaq screener `$20,839,384,827`）
- **Last Close**: $154.58（2026-11-30）  **Day Chg**: -1.34%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A30`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.5014` score=**3.62/10** (弱) → 正自相关(+0.50)
  - `A6` 量价 raw=`0.5103` score=**9.64/10** (强) → 量价正相关(+0.51)
  - `A12` 量价背离 raw=`2.1000` score=**8.42/10** (中) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1416` score=**8.74/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-400369.0511` score=**9.71/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.5910` score=**9.04/10** (强) → 价格站上均价/趋势强(+0.59)
  - `A53` 反转 raw=`173.5347` score=**9.92/10** (强) → 买压改善/反转(+173.53)
- **综合评分 Score**: **8/10**（composite **8.442**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Basic Materials；核心 `A53` 买压改善/反转(+173.53)（score 9.9） + `A30`（9.7）；PE_TTM 52.58 / FwdPE 18.91 / EPS_TTM 2.94 / FwdEPS 8.17；利润率 0.043 ROE 0.022；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 大宗商品价格、需求周期、成本、环保与贸易政策；大宗化工周期、电子特化学品竞争、原材料、估值。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 52.58, FwdPE 18.91, EPS_TTM 2.94, FwdEPS 8.17, 股息率 1.53%, beta 1.09, 利润率 0.043, ROE 0.022, P/B 1.51, 52wk [116.79,159.48]; 财报日(Yahoo预估,**未独立核验**) 2027-02-09; 除息日 2026-11-30.

### 19. JKHY 杰克·亨利 / Jack Henry & Associates, Inc.

- **板块**: Technology / Information Technology Services
- **市值**: $12.380B（Yahoo intraday 快照；Nasdaq screener `$12,673,042,421`）
- **Last Close**: $177.83（2026-11-30）  **Day Chg**: -2.31%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A53`、`A12`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.6745` score=**6.28/10** (中性) → 正自相关(+0.67)
  - `A6` 量价 raw=`0.1633` score=**7.84/10** (中) → 量价正相关(+0.16)
  - `A12` 量价背离 raw=`4.2100` score=**9.26/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.1489` score=**8.67/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-1518597.3723` score=**8.28/10** (中) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`0.7320` score=**9.25/10** (强) → 价格站上均价/趋势强(+0.73)
  - `A53` 反转 raw=`24.5253` score=**9.34/10** (强) → 买压改善/反转(+24.53)
- **综合评分 Score**: **8/10**（composite **8.418**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Technology；核心 `A53` 买压改善/反转(+24.53)（score 9.3） + `A12`（9.3）；PE_TTM 24.43 / FwdPE 22.23 / EPS_TTM 7.28 / FwdEPS 8.00；利润率 0.200 ROE 0.243；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 估值、竞争、研发节奏、周期性、监管；金融科技竞争、银行IT支出、续约、估值。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 24.43, FwdPE 22.23, EPS_TTM 7.28, FwdEPS 8.00, 股息率 1.34%, beta 0.54, 利润率 0.200, ROE 0.243, P/B 5.90, 52wk [121.04,193.39]; 财报日(Yahoo预估,**未独立核验**) 2027-02-03; 除息日 2026-12-09.

### 20. BLK 贝莱德 / BlackRock, Inc.

- **板块**: Financial Services / Asset Management
- **市值**: $179.718B（Yahoo intraday 快照；Nasdaq screener `$180,487,005,996`）
- **Last Close**: $1163.80（2026-11-30）  **Day Chg**: -0.27%  **n_bars**: 63
- **匹配 WorldQuant Alpha**: `A41`、`A19`（`factor_score` 最高 1–2 个）
- **因子信号解读（raw + 方向 + 强度）**:
  - `A1` 动量/自相关 raw=`0.7031` score=**6.89/10** (中) → 正自相关(+0.70)
  - `A6` 量价 raw=`-0.0695` score=**5.34/10** (中性) → 量价负相关(-0.07)
  - `A12` 量价背离 raw=`3.1599` score=**8.95/10** (强) → 成交量↑+价格↓/量↓价↑(反转)
  - `A19` 均值回复 raw=`-0.0190` score=**9.84/10** (强) → 低波动+非追涨+量价配合(均值回复)
  - `A30` 波动率/量能 raw=`-622363.7956` score=**9.42/10** (强) → 波动结构+量能信号
  - `A41` 趋势强度 raw=`2.3852` score=**9.87/10** (强) → 价格站上均价/趋势强(+2.39)
  - `A53` 反转 raw=`5.5861` score=**8.51/10** (强) → 买压改善/反转(+5.59)
- **综合评分 Score**: **8/10**（composite **8.403**；7 因子 `factor_score` 等权均值；round→clip 1–10）
- **投资逻辑简述**: Financial Services；核心 `A41` 价格站上均价/趋势强(+2.39)（score 9.9） + `A19`（9.8）；PE_TTM 26.00 / FwdPE 17.92 / EPS_TTM 44.76 / FwdEPS 64.95；利润率 0.242 ROE 0.116；仅因子+sanity，**不构成投资建议**。
- **风险提示**: 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动；资管费对市场波动敏感、成本、监管、利率。另：短期反转信号不代表长期持有；因子拥挤；无全市场回测。
- **基本面 sanity（不计入 7 因子 composite；Yahoo；未读原始财报）**: PE_TTM 26.00, FwdPE 17.92, EPS_TTM 44.76, FwdEPS 64.95, 股息率 1.96%, beta 1.38, 利润率 0.242, ROE 0.116, P/B 3.10, 52wk [917.39,1242.12]; 财报日(Yahoo预估,**未独立核验**) 2027-01-14; 除息日 2026-12-08.

## 5. Top 20 排名表（精简版）

| Rank | Ticker | 公司名称 (中英文) | Sector | Market Cap | Score | Composite | Core Alpha | Day Chg | PE TTM |
|---:|---|---|---|---:|---:|---:|---|---:|---:|
| 1 | MRSH | 墨菲·麦克伦南 / Marsh & McLennan Companies, Inc. | Financial Services | $102.117B | 9 | 9.214 | `A53/A6` | -1.51% | 25.5 |
| 2 | BRK-A | 伯克希尔·哈撒韦 / Berkshire Hathaway Inc. | Financial Services | $1.219T | 9 | 9.163 | `A41/A19` | -1.37% | 16.2 |
| 3 | PHM | 普尔特集团 / PulteGroup, Inc. | Consumer Cyclical | $23.998B | 9 | 8.949 | `A53/A19` | -3.07% | 14.0 |
| 4 | PNC | PNC金融服务集团 / The PNC Financial Services Group, Inc. | Financial Services | $87.303B | 9 | 8.919 | `A53/A1` | -1.20% | 11.6 |
| 5 | VMC | 火神材料 / Vulcan Materials Company | Basic Materials | $37.338B | 9 | 8.879 | `A53/A12` | -1.40% | 33.9 |
| 6 | HCA | HCA医疗 / HCA Healthcare, Inc. | Healthcare | $102.495B | 9 | 8.792 | `A30/A41` | -2.06% | 16.3 |
| 7 | MKL | 马克尔集团 / Markel Group Inc. | Financial Services | $23.897B | 9 | 8.752 | `A41/A19` | -1.63% | 14.1 |
| 8 | SPG | 西蒙地产集团 / Simon Property Group, Inc. | Real Estate | $88.289B | 9 | 8.748 | `A53/A30` | -0.86% | 16.7 |
| 9 | AIZ | 阿索伦特 / Assurant, Inc. | Financial Services | $15.899B | 9 | 8.715 | `A19/A41` | -1.26% | 15.4 |
| 10 | WSM | 威廉姆斯-索诺玛 / Williams-Sonoma, Inc. | Consumer Cyclical | $24.197B | 9 | 8.699 | `A19/A41` | -2.90% | 20.9 |
| 11 | JLL | 仲量联行 / Jones Lang LaSalle Incorporated | Real Estate | $16.820B | 9 | 8.694 | `A12/A41` | -2.13% | 16.1 |
| 12 | SWKS | 斯卡伊沃克斯 / Skyworks Solutions, Inc. | Technology | $19.991B | 9 | 8.686 | `A30/A53` | -1.78% | 70.9 |
| 13 | AZO | 奥托佐恩 / AutoZone, Inc. | Consumer Cyclical | $52.568B | 9 | 8.645 | `A19/A41` | -3.91% | 21.4 |
| 14 | HONA | 霍尼韦尔航空航天 / Honeywell Aerospace Inc. | Industrials | $52.228B | 9 | 8.518 | `A30/A6` | -1.71% | 44.8 |
| 15 | AON | 怡安集团 / Aon plc | Financial Services | $72.634B | 9 | 8.510 | `A6/A19` | -1.74% | 18.7 |
| 16 | SHW | 舍文-威廉姆斯 / The Sherwin-Williams Company | Basic Materials | $86.865B | 9 | 8.506 | `A30/A41` | -1.01% | 32.9 |
| 17 | HD | 家得宝 / The Home Depot, Inc. | Consumer Cyclical | $354.527B | 8 | 8.471 | `A19/A41` | -1.89% | 24.6 |
| 18 | DD | 杜邦 / DuPont de Nemours, Inc. | Basic Materials | $20.487B | 8 | 8.442 | `A53/A30` | -1.34% | 52.6 |
| 19 | JKHY | 杰克·亨利 / Jack Henry & Associates, Inc. | Technology | $12.380B | 8 | 8.418 | `A53/A12` | -2.31% | 24.4 |
| 20 | BLK | 贝莱德 / BlackRock, Inc. | Financial Services | $179.718B | 8 | 8.403 | `A41/A19` | -0.27% | 26.0 |

## 6. 按板块分类汇总

| Sector | Count | Tickers | 板块风险 |
|---|---:|---|---|
| Financial Services | 7 | MRSH, BRK-A, PNC, MKL, AIZ, AON, BLK | 信用周期、利率路径、资产质量、监管资本、交易/承保收入波动 |
| Consumer Cyclical | 4 | PHM, WSM, AZO, HD | 消费周期、库存、毛利、营销支出、财报不及预期 |
| Basic Materials | 3 | VMC, SHW, DD | 大宗商品价格、需求周期、成本、环保与贸易政策 |
| Real Estate | 2 | SPG, JLL | 利率、资本化率、occupancy、租金、物业类型集中 |
| Technology | 2 | SWKS, JKHY | 估值、竞争、研发节奏、周期性、监管 |
| Healthcare | 1 | HCA | 政策监管、赔付/续保、医药成本、财报 |
| Industrials | 1 | HONA | 订单周期、原材料、供应链、资本开支 |

**合计**: 20。

## 7. 为什么不是全市场最优？风险与局限

1. **非全市场**: 候选池 Nasdaq screener US 普通股 `cap>$10B` n=685，非 Nasdaq 全量/非完整 S&P 500/非 NYSE+Nasdaq+OTC；既有 sibling `[[synthesis/2026-11-30/wq101-alpha-daily]]` 等不可直接比较。
2. **非公式回测**: 仅 ~3mo 日线；未做 walk-forward、样本外、稳定性、turnover、容量、交易成本、slippage、tax、risk parity、因子暴露中性化。WQ101 常需更长历史（如 250d）。
3. **公式口径**: 按用户公式实现；`Alpha#1/#6/#19/#30` 与公开 WQ101 原始定义可能不同；`Alpha#19/#30` 括号可能不平衡；`Alpha#30` raw 受成交量放大；`A53` raw outlier 可能来自 `close-low` 很小；内层 rank/scale 与打分 rank 双重排序需注意。
4. **VWAP 近似**: `Alpha#41` 用 `(H+L+C)/3` 近似 daily VWAP；未获取 intraday tick；`Alpha#12` 用日线 volume 变化。
5. **价格复权**: `auto_adjust=True`（调整 O/H/L/C；volume 不调整）；WQ101 原始有时用未复权；差异影响 `A6/A12/A30`。
6. **市值口径**: `cap>$10B` 依赖 Nasdaq + Yahoo intraday 快照；非收盘后最终；未做 shares 交叉验证；ADR/ETF/preferred 口径需注意。
7. **基本面/事件**: PE/EPS/earnings/dividend 仅 sanity；未读原始财报/公告；**websearch 不可用**；财报日/除息日为 Yahoo 预估**未独立核验**；「今日热点」RSS 头条**未独立核验**。
8. **数据质量**: Yahoo 可能延迟/修订/缺失；`regularMarket*` 与 chart bar 可能不一致；最新 session=2026-11-30，无 2026-12-01 bar；上一交易日 2026-11-27 为 Black Friday 半日、2026-11-26 休市，**半日成交量扭曲量能因子**；1 只 last_date 回退 2026-11-27。
9. **因子拥挤**: WQ101 经典因子可能已被套利；momentum/reversal/volume 在高波动 regime 下失效；**短期反转信号不代表长期持有收益**。
10. **板块集中**: Top 20 有 Financial Services 集中（7）；不适合直接等权买入；需 sector cap、相关性、beta、liquidity、risk budget。
11. **不构成投资建议**: 不提供买卖、目标价、仓位、风险承受匹配；用户应自行核验并咨询持牌专业人士。

## 8. 复现说明

- **Universe**: Nasdaq screener `https://api.nasdaq.com/api/screener/stocks?tableonly=true&limit=10000&offset=0&download=true` → filter US common cap>$10B → symbol 规范化（`/`→`-`,`.`→`-`）。
- **Prices**: `yf.download(tickers, period="3mo", interval="1d", auto_adjust=True, group_by="ticker", threads=True)`，分块 80，重试；`clean` 去重/排序/`dropna`/`Volume.fillna(0)`；需 `n_bars>=12`。
- **Fundamentals**: `yf.Ticker(sym).info` + `.calendar`（best-effort；缺失标 `n/a`，不伪造）；市值优先 Yahoo `marketCap`，fallback Nasdaq。
- **Factors**: 见 §3；`pearson` Pearson；`stddev` population(ddof=0)；`delta(x,k)=x_t-x_{t-k}`；`delay(x,k)=x_{t-k}`；`scale(z)=z/sum(abs(z))`；`rank` average-tie pct；`sum(volume,5)` 5d；daily VWAP `(H+L+C)/3`；`pressure_t` denom `close-low`，`close==low`→0；`X` denom `high-low`，`high==low`→X=0。
- **Scoring**: `pct_rank` `(rank-1)/(n-1)` clip[0,1]；`NaN→0.5`；`score=1+9r`；`composite=mean`；`Score=clip(round,1,10)`。
- **Indices/ETFs**: `range=1mo`；last vs previous close；最近可用 session；非 2026-12-01 收盘。
- **RSS hotspots**: `https://feeds.finance.yahoo.com/rss/2.0/headline?s={sym}&region=US&lang=en-US`；仅标题线索；**未独立核验**；不计入打分。
- **websearch**: 本环境返回 `Web search cancelled`；未做新闻/公告原文核验。
- 未修改 `raw/`；脚本/输出在临时目录，不进 git。

## Sources

- Yahoo Finance chart API `https://query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=1d&range=3mo`（+`range=1mo` 指数/ETF）。
- Nasdaq screener `https://api.nasdaq.com/api/screener/stocks?tableonly=true&limit=10000&offset=0&download=true`。
- Yahoo Finance `.info` / `.calendar` / `fast_info`（市值、PE、EPS、板块、财报日、除息日；best-effort）。
- Yahoo Finance RSS `https://feeds.finance.yahoo.com/rss/2.0/headline?s={sym}&region=US&lang=en-US`（热点线索，未核验）。
- WorldQuant 101 Alpha formulas **as provided in user request**；不声称精确官方 WorldQuant 复现。
- `websearch` attempted → `Web search cancelled`; no independent news/filing verification.
- Sibling: `[[synthesis/2026-11-30/wq101-alpha-daily]]`.
