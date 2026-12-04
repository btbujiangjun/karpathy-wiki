---
title: WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-12-04
type: synthesis
created: 2026-12-04
updated: 2026-12-04
sources: [yahoo-finance-chart-api, nasdaq-screener, yahoo-finance-quoteSummary, yahoo-rss, worldquant-101-alphas]
tags: [wq101-alpha-daily, worldquant, alphas, factor-investing, momentum, reversal, volatility, volume-price, mean-reversion, trend, us-equities, large-cap, daily-digest]
---

# WorldQuant 101 Alpha 美股 Top 20 精选 — 2026-12-04

> **数据时间基准（重要）**：因子计算基于 **2026-12-03 美股收盘**复权日线 OHLCV（`yfinance` / Yahoo Finance `v8/finance/chart`，`auto_adjust=True`，3 个月窗口 ≈ 63 交易日）。本报告于 **2026-12-04 美东盘前/盘中前**生成：**Dec-4 美股（ET）尚未产生收盘数据，Dec-4 盘前新闻与期货仅进入"市场概览/热点"，不进入因子数值**。市值、基本面、分析师评级取自 Yahoo Finance `quoteSummary` + NASDAQ screener（**各源口径略有差异**，见 §3.6）。**因子为短期技术面横截面排序，非公式回测；不构成投资建议**（详见 §7）。
> 
> 本页为 karpathy-wiki 定时任务 `wq101-alpha-daily` 产出；与前次 [[synthesis/2026-12-03/wq101-alpha-daily]] 独立重算。`websearch` 在本环境不可用，市场/个股事件改用 **Yahoo RSS + Yahoo Finance 页面 + NASDAQ screener** 抓取（与 2026-12-03/11-25 各日报一致口径）。

---

## 1. 市场概览（美股快照，as-of 2026-12-03 收盘）

**三大指数 + 小盘 + 波动率 + 利率**（涨跌幅：1 日 / 近 5 交易日；Yahoo Finance，2026-12-03 收盘；1 月列略，窗口不足）：

| 指数 | 最新 | 1 日 | 近 5 日 | 备注 |
|------|------|------|---------|------|
| S&P 500 `^GSPC` | 7,405.98 | +0.06% | +3.11% | 连涨；本月回落、价值回归离开 AI（头条） |
| Nasdaq Composite `^IXIC` | 24,773.02 | +0.34% | +5.03% | 科技领涨 Dec-3 |
| Dow Jones `^DJI` | 51,156.87 | −0.20% | +1.94% | 混合收盘 |
| Russell 2000 `^RUT` | 2,778.70 | −0.09% | +2.76% | 小盘偏弱但周线为正 |
| CBOE VIX `^VIX` | 18.46 | +0.44% | **−31.12%** | 波动率自高位快速回落 |
| 10Y Treasury `^TNX` | 5.076% | ~0 | +4.7%（周） | 高利率环境；12 月或有降息讨论 |

**Dec-4 盘前（Yahoo Finance 期货快照，约 Dec-4 ET 盘前；非 Dec-4 收盘）**：S&P Futures **7,345.75 −0.94%**；Dow Futures **51,020 −0.43%**；Nasdaq Futures **27,163.25 −1.78%**；Russell 2000 Futures 2,771 −0.42%；VIX 18.46；10Y 5.08；Gold −1.37%；Bitcoin −11.89%；Oil −0.75%。→ **Dec-4 盘前科技期货偏弱**，呼应当日 NVDA 国会质询冲击与"利率上升风险"担忧。

**当日阶段判断**：Dec-3 收盘温和上行、VIX 回落、利率仍高；Dec-4 开盘前转为防御性偏谨慎（科技期货走弱 + **当日 Fed 非农就业数据** + **NVDA 国会听证**）。属"趋势向上但当日事件扰动"，**不是单边崩跌**，与"半导体板块内部分化"一致。

---

## 2. 今日热点 & 板块轮动

### 2.1 今日热点（Dec-4；Yahoo RSS + Yahoo Finance；`websearch` 不可用）

- **NVIDIA 黄仁勋参议院银行委员会公开听证（Dec-4）**：首次公开作证，被质询 **涉嫌中国间谍 Alice Huang + 芯片转运中国 + 出口管制**；Sen. Warren 称其"说谎"并指控潜在犯罪、呼吁追责；Sen. Kennedy "说法对不上"；Sen. Hagerty 指 **"key person risk"**；有呼声 **传唤（subpoena）董事会**；黄仁勋称曾收到 **Trump 两通 + VP JD Vance 一通**关于其复职的电话；**NVDA −0.76%（Dec-3 收盘 150.57）→ 盘后/隔夜再跌，盘前转弱**。→ **NVDA 为当日最大单股事件，但 NVDA 本身不在本因子 Top 20**。详见头条《Jensen Huang faces bruising questions in chip smuggling testimony》。
- **Cybersecurity stocks soar（Dec-4）**："U.S. Equity Indexes Close Mixed After Nvidia CEO's Senate Hearing; Bitcoin Plunges Amid Cryptography Warning" + "Cybersecurity Stocks Soar as Nvidia Faces Congress"；NSA 加密告警触发 crypto 抛售、防御/安全板块受益。**注**：本因子 Top 20 无纯网络安全股，但 **VRSN（VeriSign，PKI/DNS/SSL 基础设施）** 落入 #18，与该主线同向。
- **利率/就业**："U.S. stock futures flat amid cybersecurity, rate hike risks; payrolls awaited"；**Dec-4 周五公布非农（Friday's jobs report）**，慢增长预期；**10Y ~5.08%**；市场讨论 **Fed 12 月**政策；Bank of America 预警"3 次加息"（见 EPD 个股事件）。
- **大盘结构**："**The Average S&P 500 Stock Is Up 6% This Quarter. The Index Is Down.**" → 本季平均个股 +6% 而指数下跌，**龙头集中度 vs 广度背离**；板块轮动离开 AI/高估值向价值/防御。→ 我的因子筛选**天然偏向短期技术面个股**，与"离开 AI、转向价值/防御"环境同向。
- **Tesla vs SpaceX 合并传闻**；**Anthropic 拟入 Nasdaq 100**；**Salesforce Q3 软 Q4（CRM −）**；**Stellantis 被 UBS 下调 Sell** 等个股新闻。**加密（Bitcoin −~12%）**与美股联动但本报告不涉及。

### 2.2 板块轮动（SPDR 行业 ETF；as-of 2026-12-03；1 日/近5日/近1月/YTD，%）

| ETF | 板块 | 1 日 | 近5日 | 近1月 | YTD |
|-----|------|------|-------|-------|-----|
| XLK | Technology | +1.84 | +7.25 | −4.09 | −13.3 |
| XLI | Industrials | +0.83 | +5.74 | +1.53 | −1.69 |
| XLE | Energy | −1.27 | +3.17 | −6.57 | +8.36 |
| XLC | Communication Services | −1.75 | +3.08 | +8.35 | −3.39 |
| XLY | Consumer Cyclical | −0.49 | +2.79 | +2.21 | +3.43 |
| XLU | Utilities | +0.34 | +2.38 | +2.24 | +3.02 |
| XLB | Basic Materials | +1.24 | +1.93 | −2.74 | +1.97 |
| XLF | Financial Services | −1.07 | +0.16 | −1.67 | +9.21 |
| XLRE | Real Estate | +0.23 | +0.07 | +0.57 | +0.56 |
| XLV | Healthcare | −0.72 | −0.63 | −1.13 | **+21.01** |
| XLP | Consumer Defensive | +0.03 | −0.65 | +0.96 | +13.29 |

→ **Dec-3 周线领跑**：Technology(XLK +7.25) → Industrials +5.74 → Energy +3.17 → Comm +3.08；**YTD 领跑** Healthcare +21.01、XLP +13.29、XLF +9.21、Energy +8.36；**YTD 承压** XLK −13.3。→ "**YTD 强 vs 周线强 vs 1月弱**"三层背离；**当日（Dec-4 盘前）科技期货转弱**。我的 Top 20 与"离开 AI、偏价值/能源/防御 + 个股短期技术面"环境大体同向，但也含 **KEYS/VRSN/TEAM?（本次 KEYS+VRSN）** 等科技与 **NTRA/PRAX** 等高波动生物科技，**非纯防御**。

> **板块口径差异**：SPDR ETF 用 **GICS 11**；我的个股板块取 **Yahoo `sector`（GICS 风格）**；NASDAQ screener 另有一套口径（如把 **OKE/EPD/TRGP/VG** 归 "Utilities"、把 **KEYS/RS** 归 "Industrials/Technology" 不一、**VG** Nasdaq=Utilities 但 Yahoo=Energy）。**以下个股板块用 Yahoo GICS 风格；板块汇总另给 Nasdaq 口径对照**（§6）。**板块 ≠ 同质**（如 Energy 内 OVV/VG/OKE/EPD/TRGP 多为 midstream/E&P）。

---

## 3. 方法与因子定义

### 3.1 WorldQuant 101 Alpha 来源

"WorldQuant 101 Formulaic Alphas"（Kakushadze, 2016, *arXiv:1601.00991*）。用户指定 7 个核心因子、6 个维度；本报告**逐字按用户给出的公式重构**计算，并**标注与官方 101 定义的差异**（见 §3.4）。

**WorldQuant 约定**：`rank(x)` = **横截面**百分位排序；`delay(x,d)`=d 日前；`delta(x,d)=x−delay(x,d)`；`correlation(x,y,d)`=过去 d 日**时间序列**相关；`stddev(x,d)`=d 日滚动标准差；`sum(x,d)`=d 日滚动和；`scale(x,a=1)=x/Σ|x|`（横截面）；`sign`；`vwap`=成交量加权均价。**alpha 输出越大越看多（long）**。本报告对每个 alpha 输出再做一次**横截面 `rank`（pct, ties-average）** 得到百分位 `p∈(0,1]` 用于复合评分。

### 3.2 7 个因子：用户公式 + 本报告重构解读 + 当前信号

| # | 维度 | 用户给定公式（原文） | 本报告重构（可计算解读） | 方向含义 |
|---|------|----------------------|--------------------------|----------|
| **A1** | 动量 | `Rank(Correlation(Delay(close,1), close, 10))` | `rank( corr(close.shift(1), close, window=10) )`；10 日收盘**自相关**后横截面 rank | 用户称"动量"，但**机制=正自相关/趋势顺滑**；**高 p = corr 值高（顺滑，涨/跌皆可）**，**方向涨跌不由此判定**；非官方 #1（见 §3.4） |
| **A6** | 动量 | `Correlation(open, volume, 10)` | `corr(open, volume, window=10)` | 用户称"动量"但**机制=corr(open,volume)**；**+ = 开盘价与成交量正相关**；高 p = open & volume 同向（**非简单放量上涨**）；**未加 −1**（官方有 −1，见 §3.4） |
| **A12** | 量价背离 | `sign(delta(volume,1)) * (-1 * delta(close,1))` | `sign(vol_t − vol_{t-1}) · (−(close_t − close_{t-1}))` | **+ = (放量下跌：Δvol↑&Δclose↓) 或 (缩量上涨：Δvol↓&Δclose↑)**；**− = (放量上涨) 或 (缩量下跌)**；短反转压力，**看符号+Δvol+Δclose 三者** |
| **A19** | 均值回复 | `-1 * rank((stddev(abs((close - open)), 5) + (close - open) + rank(correlation(close, open, 10))))` | `−1 · rank( stddev(|close−open|,5) + (close−open) + rank(corr(close,open,10)) )`（见 §3.3 括号说明） | **用户称"均值回复"**；输出 ∈[−1,0)；**高 p = inner 最低** = **当日 close<open（今日跌）+ 5日低波(stddev(|c−o|,5)小)+ corr(c,o)低**；**注：5日项是 |c−o| 幅度而非方向；非"5日超跌"**；非官方 #19（见 §3.4） |
| **A30** | 波动率 | `((-1 * rank(((2 * scale(rank(((((close - low) - (high - close)) / (high - low)) * volume))) - scale(rank(delta(close, 3)))))) * sum(volume, 5))` | `(−1 · rank( 2·scale(rank(X)) − scale(rank(Y)) )) · sum(volume,5)`；**X=((close−low)−(high−close))/(high−low) · volume = (2c−h−l)/(h−l)·v**；**Y=delta(close,3)**（见 §3.3） | **用户称"波动率"**；输出=(−1·rank(...))·sum(vol,5)；**高 p=横截面相对强**；**结构性解读复杂（rank/scale 嵌套 + sumvol 放大），不下单一方向断言**；非官方 #30（见 §3.4） |
| **A41** | 趋势强度 | `(((high * low)^0.5) - vwap)` | `sqrt(high·low) − vwap`；**vwap ≈ (high+low+close)/3**（见 §3.5） | **用户称"趋势强度"**；机制=**几何均价 sqrt(H·L) 高于 vwap/典型价**；**高 p=横截面相对强（非绝对趋势）**；**vwap 近似**（见 §3.5）；非真 VWAP |
| **A53** | 反转 | `-1 * Delta((((close - low) - (high - close)) / (close - low)), 9)` | `−1 · delta( pressure, 9 )`；**pressure=((close−low)−(high−close))/(close−low)=(2c−h−l)/(c−l)** | **用户称"反转"**；机制=**−1·Δ(pressure,9)**；**+ ⇔ pressure_t < pressure_{t−9}**；**高 p=横截面相对强；"反转向上"为 WorldQuant 高=多解读，非此处回测证实**；`close==low`→NaN |

> **"匹配因子"读法**：每只股票报 **匹配的 WorldQuant Alpha 因子（1–2 个核心因子）** = 当前百分位最高的 1–2 个因子；**方向**=alpha 符号/百分位方向；**强度**=横截面百分位 `p`（强 ≥0.85 / 中强 0.70–0.85 / 中 0.50–0.70 / 弱 <0.50）。**注意**：**A1=rank(...) 输出；A19=−1·rank(...) 输出；A30=(−1·rank(...))·sum(volume,5)（含 rank 但被 sumvol 缩放，非纯 rank 输出）**；复合时**统一再做一次 `rank(输出)`**（对 A1/A19 单调保序，ties 略变；对 A30 非单调保序）。

### 3.3 公式括号说明（诚实标注）

用户 **Alpha#19 / Alpha#30** 原文**括号未完全闭合**（与 2026-12-03 日报同样观察）。本报告按与官方 101 一致的**自然最小闭合**解读：
- **A19**：`(-1 * rank( A + B + C ))`，其中 A=`stddev(abs(close-open),5)`、B=`(close-open)`、C=`rank(correlation(close,open,10))`。
- **A30**：`((-1 * rank( 2·scale(rank(X)) − scale(rank(Y)) )) * sum(volume,5))`，X、Y 见上表。
若用户另有内部解读，**结果可能不同**；这里给出可复现的明确解读。

### 3.4 与官方 WorldQuant 101 的差异（非 bug，是"用户简化/变体"）

| 因子 | 本报告（用户公式） | 官方 WorldQuant 101 |
|------|---------------------|---------------------|
| **A1** | `rank(corr(delay(close,1),close,10))` | `rank(ts_argmax(signedpower((returns<0 ? stddev(returns,20):close),2.),5)) − 0.5` |
| **A6** | `corr(open,volume,10)`（**无 −1**） | `−1 · corr(open,volume,10)` |
| **A19** | `−1·rank(stddev(abs(close-open),5)+(close-open)+rank(corr(close,open,10)))` | `−1·sign((close−delay(close,7))+delta(close,7)) · (1+rank(1+sum(returns,250)))` |
| **A30** | `(−1·rank(2·scale(rank(X))−scale(rank(Y))))·sum(volume,5)` | `(1−rank(sign(c−delay1)+sign(delay1−delay2)+sign(delay2−delay3)))·sum(volume,5)/sum(volume,20)` |
| **A12** | 同官方 | `(sign(delta(volume,1)) · (−1·delta(close,1)))` ✓ |
| **A41** | 同官方但 **vwap 近似** | `sqrt(high·low) − vwap`（真 VWAP） |
| **A53** | 同官方 | `−1·delta(((c−l)−(h−c))/(c−l),9)` ✓ |

### 3.5 数据与工程口径

- **OHLCV**：`yfinance` `yf.download(period="3mo", interval="1d", auto_adjust=True)`，**复权**（拆股/分红）日线；官方 101 不规定复权，复权可减少拆股噪声，但**与官方原始价口径不同**；**窗口 3 月（≈63 交易日）**，要求 ≥25 bar、≥4/7 因子非 NaN。
- **VWAP**：日线数据**无 intraday VWAP**，**A41 的 vwap 近似 `(high+low+close)/3`（typical price）**，**非真实 VWAP**；官方用真 VWAP，故 A41 数值与官方有系统性差异。
- **相关/标准差**：`pandas rolling`，**stddev `ddof=1`（样本）**；`corr` Pearson；官方对 `ddof` 未严格统一。
- **`scale`**：横截面 `x/Σ|x|`；**`rank`**：`pandas.rank(pct=True, method='average')`，**NaN 保留并在横截面比较时剔除**。
- **除零/NaN**：A53 `close==low`、A30 `high==low` 等分母 → NaN 剔除；`±inf`→NaN；**不填 0**。`pressure` 边界票可能少于 7 因子但保留 ≥4。
- **时间戳**：as-of **2026-12-03 收盘**；Dec-4 盘前不进因子；**市值/基本面/事件时点 ≠ 因子时点**。

### 3.6 股票池（Universe）

- **来源**：NASDAQ screener `api.nasdaq.com/api/screener/stocks`（全市场，含 NYSE/NASDAQ；**含 ADR**，如 SNY）。
- **过滤**：**市值 ≥ $10B**（用户要求 >$10B；screener `marketCap`；**Yahoo `marketCap` 略不同**，见表）；**普通股**；**剔除** warrant/unit/rights/preferred/ETF/fund/closed-end/notes/debenture；**剔除** `.U/.WS/.W/.R/.PR/.P` 后缀；share class 转 Yahoo `-`（BRK/B→BRK-B、BF/B→BF-B 等）；按 symbol 去重取最大市值。
- **规模**：screener 过滤后 **universe=849**；取 OHLCV 成功 **panels=848**；**要求 ≥25 bar + ≥4/7 因子非 NaN → 打分 N=848，有效排名 N=847**；参考日 2026-12-03。**板块**用 Yahoo GICS 风格 + NASDAQ 口径双给。
- **前日报对照**：2026-12-03 日报 N=889（过滤口径略不同）；**本报告独立重算、不沿用其 Top20 或评分**。

### 3.7 复合评分公式（本报告明确，用户未指定权重）

```
p_f        = pctrank( alpha_f )                      # 横截面百分位 ∈ (0,1], ties-average
composite  = (p_A1 + p_A6 + p_A12 + p_A19 + p_A30 + p_A41 + p_A53) / 7   # 等权
score10    = round(1 + 9 · composite, 1)             # 1..10
```

- **等权 1/7**（用户未给权重；与 2026-12-03 日报的加权口径不同，本报告独立）；**仅横截面相对排序**；**score10 单调于 composite**。
- **非** WorldQuant 官方组合；**非**样本外回测；**非**风险调整（不含市值/流动性/行业中性、不含交易成本/滑点/换手）。

---

## 4. Top 20 详解

> 格式：**排名 · 股票代码 + 公司名称（中英文）· 所属板块 · 市值**；现价/涨跌（2026-12-03 收盘，复权；1 日/近5日/近1月）；成交量比（Vol vs 20 日均量）；**匹配 WorldQuant Alpha 因子（1–2 个核心）+ 当前方向 + 强度**；**综合评分 1–10**；**投资逻辑**；**近期事件**；**风险提示**。**中文名为译名**（多数美股无官方中文名，**英文官方名为准**）。基本面为 Yahoo `quoteSummary`（PE/前瞻PE/profitMargin/营收增速/beta/分析师评级/目标价）。**不构成投资建议。**

---

### #1 · ULTA · 超塔美容 (Ulta Beauty Inc.) · Consumer Cyclical（美妆零售） · 市值 ~$27.2B
- **现价** $636.45（2026-12-03 收盘）；**1 日 −1.96%**；近5日 −0.96%；近1月 +0.25%；**Vol 2.27×**（放量）；52W [443.60, 714.97]；52W chg +21.6%。
- **基本面**：PE 23.2 / fPE 19.8；profitMargin 9.3%；营收增速 +8.9%；beta 0.84；rec=**buy**；目标价 $663.8；ROE 46.1%；无分红。**估值合理 + 盈利高 + 低波防御 + ROE高**；**但 D/E ~95 较高**。
- **匹配 Alpha**：**A41 趋势强度（p≈0.99，sqrt(H·L)−vwap>0 强趋势）** + **A19 均值回复（p≈0.99）** + **A12 量价背离（p≈0.98，量升价跌→短反转压力）** + **A53 反转（p≈0.96）** + **A6（p≈0.95）**；A1 中（p≈0.29）。→ **多因子共振最强之一**。
- **综合评分：8.6 / 10**（composite 0.847）。
- **投资逻辑**：**Q3 2026 财报超预期 + 上调指引 + 流量回升 + 新 NFL 官方美妆零售合作**；基本面与短期技术面共振；消费防御属性 + 不分红 + 高 ROE；**当日量升价跌回调（−1.96%，当日量较昨 +77%、量比20日 2.27×）反而强化 A12/A19/A53**。
- **近期事件**：《Q3 2026 Earnings Call Highlights: Double-Digit Profit Growth》《Surpasses Q3 Expectations, Unveils NFL Partnership》《Raises Outlook as Traffic Climbs, Stock Flat》《Named First Official Beauty Retail Partner of the NFL》（Dec-3/4 RSS）。
- **风险**：消费可选支出敏感（经济放缓）；PE 不算低；52W 高点回撤（较 714.97 −11%）；零售竞争（Amazon/Target/Sephora）；**D/E ~95 杠杆**；放量下跌是否转为趋势反转需观察；**纯因子排序≠基本面安全**。

### #2 · AFG · 美国金融集团 (American Financial Group Inc.) · Financial Services（P&C 保险） · 市值 ~$12.7B
- **现价** $153.97；**1 日 −2.38%**；近5日 −4.22%；近1月 +2.87%；Vol 0.95×；52W [123.09, 163.29]；52W chg +18.3%。
- **基本面**：PE 12.9 / fPE 12.7；profitMargin 12.3%；营收增速 +10.9%；beta 0.53；rec=**buy**；目标价 $159.5；ROE 21.6%；**股息 2.46%**；D/E 43。
- **匹配 Alpha**：**A6 开盘-量（p≈0.98）** + **A19 均值回复（p≈0.97）** + **A53 反转（p≈0.95）** + **A41 趋势强度（p≈0.92）** + **A30（p≈0.77）** + **A12（p≈0.88）**；A1 中（p≈0.43）。→ 稳健多因子。
- **综合评分：8.6 / 10**（composite 0.843）。
- **投资逻辑**：低估值（PE~13）+ 高盈利 + 正增长 + **分红** + 低波（beta 0.53）；P&C 保险承保纪律；技术面短回调提供均值回复；低利率敏感度。**价值 + 质量 + 技术面**。
- **近期事件**：《Why Is American Financial (AFG) Up 1.9% Since Last Earnings Report?》；P&C 承保率/灾害损失需跟踪。
- **风险**：**巨灾风险**（自然灾害 → 巨额赔付）；承保率/投资收益波动；金融板块对利率/经济敏感；近期小跌；估值不极低。**beta 低≠无风险**。

### #3 · NTRA · 内特拉 (Natera Inc.) · Healthcare（诊断与研究 / 精准医疗） · 市值 ~$44.2B
- **现价** $304.78；**1 日 −6.07%**；近5日 +1.14%；**近1月 −21.58%**；Vol 0.85×；52W [181.00, 437.41]；52W chg +34.0%。
- **基本面**：**亏损**（PE N/A；fPE −641；profitMargin −5.7%；ROE −10.6%）；**营收增速 +34.1%**；beta 1.51；rec=**strong_buy**；目标价 $408.7；D/E 12.8。**高增长 + 未盈利**。
- **匹配 Alpha**：**A41 趋势强度（p≈1.00）** + **A19 均值回复（p≈1.00）** + **A53 反转（p≈0.93）** + **A12 量价背离（p≈0.99，量升价跌→短反转压力）** + **A6（p≈0.77）** + **A1 动量（p≈0.62）**；A30 中。→ **技术面极强**。
- **综合评分：8.5 / 10**（composite 0.835）。**注：纯因子排序非基本面**。
- **投资逻辑**：**Signatera 游离肿瘤 DNA（ctDNA） MRD/复发监测 + 全基因组筛查 + 肿瘤检测**高速增长（+34%）；精准医疗结构性趋势；**近1月 −21.6% 回调 + 高 p 均值回复/反转**；分析师 strong_buy + 目标价上方 ~34%。**技术面极强，但基本面未盈利**。
- **近期事件**：《17 Abstracts at 2026 San Antonio Breast Cancer Symposium》《Cancer Testing Surge》《Cancer Trial Partnership》《Targets $6B Revenue by 2029 (Signatera)》《Cathie Wood sold $12M》；Dec-3 −6.07%。
- **风险**：**亏损 + 高估值 + 高 beta(1.51) + 近1月大跌**；**falling knife 风险**；**医保报销/拒赔 + CMS 监管 + 医疗检测竞争（LabCorp/Exact/Guardant）**；Cathie Wood 减持信号；增速可持续性；**技术面≠盈利拐点**。**Natera 已商业化（非 clinical-stage），但未盈利**。

### #4 · PRAX · 普拉克西斯精准医药 (Praxis Precision Medicines Inc.) · Healthcare（生物科技） · 市值 ~$10.8B
- **现价** $387.12；**1 日 −3.63%**；近5日 +11.53%；近1月 +38.01%；Vol 1.15×；52W [180.93, 408.74]；**52W chg +111.5%**。
- **基本面**：**亏损**（fPE −36.3；profitMargin ~0；ROE −44.8%）；营收增速 n/a；**beta 2.84（极高波）**；rec=**strong_buy**；目标价 $681.9；D/E 0.06。**亏损 + 极高波 + 高增长**。
- **匹配 Alpha**：**A41（p≈1.00）** + **A19（p≈1.00）** + **A30（p≈0.98）** + **A53 反转（p≈0.97）** + **A1 动量（p≈0.98）** + **A6（p≈0.88）**；A12 弱。→ **动量+趋势+反转+量结构四共振，A1 p≈0.98 最高之一**。
- **综合评分：8.5 / 10**（composite 0.834）。**注：高波、亏损、纯因子**。
- **投资逻辑**：**clinical-stage 罕见神经/癫痫精准医疗管线（聚焦离子通道/癫痫，具体候选未逐一核实）**；**近1月 +38% 强动量**；**诱导授予（inducement grants）**信号团队激励；分析师 strong_buy + 目标价 +76%。**动量极强**。**注：Praxis 尚无已批准产品、无营收**。
- **近期事件**：《Announces Inducement Grants Under Nasdaq Stockholder Approval Rules》（Dec-4）+ 近1月动量。
- **风险**：**亏损、beta 2.84、52W +111% 高位、无营收数据、clinical-stage 二元事件（临床试验失败/监管/融资）**；**最易"回撤放大"**；**强烈不构成建议**。

### #5 · AEM · 阿吉诺鹰矿业 (Agnico Eagle Mines Limited) · Basic Materials（黄金） · 市值 ~$90.4B
- **现价** $178.79；**1 日 +2.52%**；近5日 +11.21%；近1月 +7.16%；Vol 0.95×；52W [134.38, 255.24]；52W chg +1.7%。
- **基本面**：PE 14.6 / fPE 15.5；**profitMargin 41.0%**；营收增速 +17.1%；beta 0.67；rec=**buy**；目标价 $207.9；ROE 23.2%；**股息 1.03%**；D/E 1.1。**低估值 + 超高利润率 + 低波**。
- **匹配 Alpha**：**A53 反转（p≈0.99）** + **A19（p≈0.96）** + **A41 趋势强度（p≈0.95）** + **A30（p≈0.95）** + **A12 量价背离（p≈0.90）** + **A1 动量（p≈0.71）**。→ 多因子。
  > **复核**：AEM 当日 **+2.52%** 但**当日量较昨 −9.7%（缩量）、量比20日 0.95×**；A12=`sign(Δvol)·(−Δclose)` → **(−1)·(−Δclose<0)=+正**；**A12 +方向=缩量上涨（非放量）**；A12 **p=0.90 横截面高位**。**A12 p 高 ≠ 一定放量下跌**。核心匹配看 **A53+A19+A41+A30**。
- **综合评分：8.3 / 10**（composite 0.815）。
- **投资逻辑**：**黄金结构性**（央行购金、避险、实际利率回落）；**高利润率（41%）+ 低估值 + 低波 + 分红 + 营收增长**；矿业成本控制；近5日 +11% 动量。**质量 + 商品顺风**。
- **近期事件**：《Trending Stock》《3 Key Takeaways》《Did Agnico Eagle Jump On Its Own?》《Strong Free Cash Flow》《Why Down 8.4% Since Last Earnings?》；黄金价格相关（Gold −1.37% 当日，但个股上涨）。
- **风险**：**金价回落风险**；矿业成本/资本开支；地缘政治；**与 10Y 利率/美元反向**；52W 距高点回撤；D/E ~1.1。

### #6 · DGX · 昆泰诊断 (Quest Diagnostics Incorporated) · Healthcare（诊断与研究） · 市值 ~$29.1B
- **现价** $264.55；**1 日 −1.81%**；近5日 −0.41%；近1月 +7.08%；**Vol 1.51×**；52W [171.18, 271.19]；**52W chg +46.3%**。
- **基本面**：PE 26.6 / fPE 22.1；profitMargin 9.5%；营收增速 +10.0%；beta 0.55；rec=**buy**；目标价 $257.5（**略低于现价**）；ROE 15.3%；**股息 1.28%**；D/E 79.7。**盈利 + 低波 + 增长，但 PE 不低、目标价偏低**。
- **匹配 Alpha**：**A19 均值回复（p≈0.98）** + **A41 趋势强度（p≈0.95）** + **A30（p≈0.86）** + **A53 反转（p≈0.94）** + **A12（p≈0.91，量升价跌→短反转压力）** + **A6（p≈0.59）**；A1 中（p≈0.34）。→ 均值回复+趋势+放量反转。
- **综合评分：8.2 / 10**（composite 0.797）。
- **投资逻辑**：**医疗检测垄断（与 LabCorp 双寡头）+ 老龄化 + 家庭检测 + 低波防御医疗**；**National IsoPSA 推出（前列腺癌筛查）**；放量回调+强 52W 趋势；分红。**防御医疗 + 技术面反转**。
- **近期事件**：《Does National IsoPSA Rollout Change The Bull Case?》；放量 +1.51×。
- **风险**：PE ~26 不低；目标价略低于现价；**医保报销率下调 + 实验室运营成本**；CMS/监管；52W 高点回撤；beta 低但估值不便宜。**估值 vs 技术面背离**。

### #7 · SNY · 赛诺菲 (Sanofi) · Healthcare（药企） · 市值 ~$132.0B（ADR，巴黎上市）
- **现价** $54.12（ADS）；**1 日 −0.97%**；近5日 −0.50%；近1月 +19.39%；Vol 0.73×；52W [39.07, 55.19]；52W chg +11.8%。
- **基本面**：PE 26.9 / **fPE 5.43**；profitMargin 8.2%；营收增速 +15.7%；**beta 0.26（极低波）**；rec=**buy**；目标价 $62.0；ROE 5.7%；**股息 4.43%（高股息）**；D/E 27。**高分红 + 极低波 + 未来盈利跳升预期**。
- **匹配 Alpha**：**A53 反转（p≈0.97）** + **A1 动量（p≈0.93）** + **A19（p≈0.90）** + **A41 趋势强度（p≈0.86）** + **A6（p≈0.64）** + **A30（p≈0.64）**；A12 中。→ 动量+反转+趋势。
- **综合评分：8.2 / 10**（composite 0.797）。
- **投资逻辑**：**全球大药企；疫苗+创新药；高分红 + 极低波 + 大盘**；**fPE 5.4 vs 前 PE 26.9 → 市场预期盈利大增**（Vaccine/创新管线兑现）；近1月 +19% 动量 + 反转；**防御+股息+低波**。**ADR 双市场**。
- **近期事件**：《Sanofi Still Looks Below Fair Value On Its 49% Run》；近1月 +19.4%。
- **风险**：**ADR 汇率 + 巴黎/纽约双重上市流动性**；药品专利悬崖 + 专利诉讼；监管；**高 fPE vs 前 PE 落差=预期风险**；疫苗季节性。**beta 极低≠收益保证**。

### #8 · OVV · 欧文蒂夫 (Ovintiv Inc.) · Energy（油气 E&P） · 市值 ~$16.8B
- **现价** $62.34；**1 日 −2.44%**；近5日 +2.16%；近1月 −6.16%；Vol 0.91×；52W [36.81, 73.62]；**52W chg +51.1%**。
- **基本面**：PE 12.4 / **fPE 7.20**；profitMargin 13.1%；营收增速 +26.6%；beta 0.56；rec=**buy**；目标价 $82.0；ROE 12.1%；**股息 1.88%**。**低估值 + 盈利 + 增长 + 分红，fPE 显著低**。
- **匹配 Alpha**：**A53 反转（p≈0.98）** + **A41 趋势强度（p≈0.87）** + **A19（p≈0.82）** + **A12（p≈0.77）** + **A30（p≈0.65）** + **A1 动量（p≈0.73）** + **A6（p≈0.73）**。→ 多因子（**A53 p≈0.98 最高**）。
- **综合评分：8.1 / 10**（composite 0.792）。
- **投资逻辑**：**纯 E&P；页岩油气；自由现金流 + 分红**；**D/E ~44 不算低**；**OPEC+/油价 + 库存**；前 PE 12.4/fPE 7.2 + 营收增长 +26.6% + 52W +51% 但当日回调 + 反转 p≈0.98。**能源顺风 + 价值 + 技术反转**。
- **近期事件**：《OVV Stock Soars 88.4% YTD: Buy or Move On?》；Oil −0.75% 当日。
- **风险**：**油价大幅回落**（Brent/WTI 与地缘，见 EPD 加息事件）；E&P 资本开支；储量；**OPEC+ 政策**；52W 高点回撤。**商品贝塔**。

### #9 · VG · 文图尔全球 (Venture Global Inc.) · Energy（LNG 中游/出口，Nasdaq 口径 Utilities） · 市值 ~$31.7B
- **现价** $12.61；**1 日 −3.30%**；近5日 +7.41%；近1月 −3.00%；Vol 0.94×；52W [5.72, 17.62]；**52W chg +85.8%**。
- **基本面**：**PE 6.3 / fPE 7.45**；**profitMargin 31.6%**；**营收增速 +42.9%**；**分红 1.23%**；rec=**buy**；目标价 $17.5；ROE 46.3%；**D/E 316.7（极高杠杆！）**。**超低估值 + 超高利润率 + 增长 + 分红，但极高债务**。
- **匹配 Alpha**：**A53 反转（p≈0.98）** + **A6（p≈0.94）** + **A1 动量（p≈0.79）** + **A19（p≈0.80）** + **A41 趋势强度（p≈0.81）** + **A12（p≈0.61）** + **A30（p≈0.56）**。→ **A53 p≈0.98**。
- **综合评分：8.1 / 10**（composite 0.784）。**注：杠杆风险未被纯因子捕捉**。
- **投资逻辑**：**美国 LNG 出口；自建产能；长约（take-or-pay）锁定收入；美国能源安全/出口受益**；**低估值+高利润+增长+分红**；52W +85.8% 强趋势 + 当日回调反转。**结构性能源 + 质量**。
- **近期事件**：《Does Venture Global Have Potential to Rally 33.59%?》；能源/加息事件。
- **风险**：**D/E ~317 极高杠杆 + 利息支出；再融资风险；10Y 利率上升压力**；**FCF −$8.1B（profitMargin31.6% 但 capex 巨大扩产，融资依赖！）**；**LNG 价格/长约**；**IPO 后历史短**；52W +85.8% 高位回撤。**Nasdaq=Utilities vs Yahoo=Energy 口径差异**。**最高杠杆之一 + 负FCF，谨慎**。

### #10 · OKE · 欧尼奥克 (ONEOK Inc.) · Energy（油气中游） · 市值 ~$57.1B
- **现价** $90.63；**1 日 −0.79%**；近5日 +4.84%；近1月 −1.42%；Vol 0.79×；52W [70.41, 99.85]；52W chg +19.9%。
- **基本面**：PE 14.1 / fPE 14.8；profitMargin 9.4%；**营收增速 +44.3%**；beta 0.74；rec=none；目标价 $102.4；ROE 15.0%；**股息 4.69%（高股息）**；D/E 87.7。**低估值 + 增长 + 高股息 + 低波**。
- **匹配 Alpha**：**A53 反转（p≈0.93）** + **A1 动量（p≈0.90）** + **A30（p≈0.85）** + **A41 趋势强度（p≈0.84）** + **A12（p≈0.66）** + **A6（p≈0.61）** + **A19（p≈0.69）**。→ 多因子。
- **综合评分：8.1 / 10**（composite 0.784）。
- **投资逻辑**：**能源基础设施/中游；自然气液/原油/NGL 运输储罐**；**长约 + 低估值 + 高分红 + 低波 + 营收增长**；A1+A53。**防御性能源 + 股息**。
- **近期事件**：《A 72-Year-Old With $1M in ONEOK...》；能源板块事件。
- **风险**：**D/E ~88；中游长约但能源价格影响结算量**；油气价；利率敏感；分红可持续性。**与 VG/EPD/TRGP 同板块但回报路径不同**。

### #11 · KEYS · 是德科技 (Keysight Technologies Inc.) · Technology（电子测试/测量仪器） · 市值 ~$51.6B
- **现价** $303.03；**1 日 +1.39%**；近5日 +13.20%；近1月 −0.68%；Vol 0.68×；52W [196.39, 389.93]；52W chg +43.0%。
- **基本面**：PE 34.6 / **fPE 17.5**；profitMargin 21.1%；**营收增速 +40.5%**；beta 1.21；rec=**strong_buy**；目标价 $391.1；ROE 23.6%；D/E 39.3；无分红。**高增长 + 盈利 + fPE 大幅下降**。
- **匹配 Alpha**：**A41 趋势强度（p≈0.98）** + **A53 反转（p≈0.98）** + **A30（p≈0.95）** + **A19（p≈0.86）** + **A12 量价背离（p≈0.89）** + **A6（p≈0.60）**；**A1 弱（p≈0.21）**。→ 趋势+反转+量结构。
- **综合评分：8.0 / 10**（composite 0.782）。
- **投资逻辑**：**电子测量/测试/电信基础设施 + 半导体/5G/AI 单体（device）测试需求 + 软件/服务**；**营收 +40.5% + 盈利 + fPE 17.5 + strong_buy + 目标价 +29%**；近5日 +13.2% 动量。**高增长科技 + 技术面**。
- **近期事件**：《Wall Street Believes Keysight Could Rally 30.69%》；Dec-3 +1.39%。
- **风险**：**PE ~34 不低（fPE 17.5）+ beta 1.21 高波 + 52W +43% 高位**；半导体/电子周期；**A1 弱=动量自相关不强**；估值。**科技板块当日承压（XLK 期货）**。

### #12 · RBC · 加拿大皇家银行轴承 (RBC Bearings Incorporated) · Industrials（精密轴承） · 市值 ~$16.6B
- **现价** $522.85；**1 日 +0.79%**；近5日 +9.58%；近1月 +5.40%；Vol 0.63×；52W [425.91, 667.69]；52W chg +17.0%。
- **基本面**：PE 46.8 / fPE 30.4；profitMargin 17.5%；营收增速 +15.2%；beta 1.37；rec=**buy**；目标价 $608.1；ROE 10.5%；D/E 22；无分红。**盈利 + 增长，但 PE 高 + beta 高**。
- **匹配 Alpha**：**A30 波动率/量结构（p≈0.98）** + **A1 动量（p≈0.92）** + **A41 趋势强度（p≈0.90）** + **A12 量价背离（p≈0.89）** + **A53 反转（p≈0.89）** + **A6（p≈0.69）** + **A19 弱（p≈0.16）**。→ **A30+A1+A41 动量/结构共振；A19 弱**。
- **综合评分：8.0 / 10**（composite 0.777）。
- **投资逻辑**：**精密轴承/组件；航空（商用+国防）+ 工业应用 + 半导体设备**；**航空复苏 + 工业资本开支 + 增长**；近5日 +9.6% + 趋势 + A30。**工业 + 航空顺风**。
- **近期事件**：《Accelerating Aerospace Demand and Sole-Source Dominance》；Dec-3 +0.79%。
- **风险**：**PE ~47 + beta 1.37 高波 + 52W 距高点回撤（较 667.69 −21.6%）**；航空周期/机队订单；**A19 弱=短期均值回复弱**。**与当日 XLI 领涨同向，但个股估值不低**。

### #13 · CCK · 克朗控股 (Crown Holdings Inc.) · Consumer Cyclical（包装容器） · 市值 ~$13.3B
- **现价** $123.17；**1 日 −0.17%**；近5日 −1.08%；近1月 +2.31%；**Vol 1.51×**；52W [91.31, 126.36]；52W chg +25.3%。
- **基本面**：PE 17.2 / fPE 13.6；profitMargin 5.8%；营收增速 +15.9%；beta 0.54；rec=**buy**；目标价 $136.2；ROE 27.1%；**股息 1.13%**；D/E 175。**盈利 + 增长 + 低波 + 分红，ROE 高，D/E 高**。
- **匹配 Alpha**：**A53 反转（p≈0.94）** + **A6 开盘-量（p≈0.92）** + **A41 趋势强度（p≈0.82）** + **A1 动量（p≈0.73）** + **A30（p≈0.77）** + **A19（p≈0.70）** + **A12（p≈0.55）**。→ 多因子 + **放量**。
- **综合评分：8.0 / 10**（composite 0.776）。
- **投资逻辑**：**易拉罐/金属包装；全球啤酒/软饮 + 食品/化妆品包装； pricing power + 轻量化 + 环保包装**；**低估值 + 高 ROE + 低波 + 分红 + 增长**；放量 + 反转。**消费稳健 + 包装龙头**。
- **近期事件**：《CROWN ACHIEVES FIRST DOUBLE-A SCORE, EARNS CDP CLIMATE A LIST》；放量。
- **风险**：**铝/原材料成本 + 关税**；消费需求；**D/E ~175 高**；竞争；52W 距高点回撤。**放量原因需核实**。

### #14 · WCN · 废物连接 (Waste Connections Inc.) · Industrials（废物管理，Nasdaq 口径 Utilities） · 并购 · 市值 ~$44.5B
- **现价** $178.03；**1 日 −2.13%**；近5日 −4.93%；近1月 −4.43%；Vol 1.02×；52W [146.89, 197.35]；52W chg +5.0%。
- **基本面**：PE 39.9 / fPE 28.9；profitMargin 11.4%；营收增速 +7.3%；beta 0.42；rec=**strong_buy**；目标价 $206.6；ROE 14.2%；**股息 0.85%**；D/E 124。**盈利 + 增长，PE 高，极低波，D/E 高**。
- **匹配 Alpha**：**A19 均值回复（p≈0.97）** + **A53 反转（p≈0.94）** + **A41 趋势强度（p≈0.89）** + **A12 量价背离（p≈0.88，量升价跌→短反转压力）** + **A30（p≈0.57）** + **A6（p≈0.65）** + **A1 中（p≈0.48）**。→ 均值回复+反转+放量下跌。
- **综合评分：7.9 / 10**（composite 0.769）。
- **投资逻辑**：**垃圾收集/处理/回收 + 环保；通胀传导 + 长约 + 老龄化 + 垃圾量稳定 + 低相关**；**极低波(beta0.42) + strong_buy + 目标价 +16%**；当日回调+反转 p≈0.94/0.97。**防御 + 并购整合**。
- **近期事件**：《Waste Connections acquires South Dakota MRF operator》；当日 −2.13% 回调 + 反转。
- **风险**：**PE ~40 + D/E ~124 高；并购整合 + 融资成本**；垃圾费率监管；油价→收集成本；**当日放量下跌是否持续**。**Nasdaq=Utilities vs Yahoo=Industrials 口径**。

### #15 · CLH · 克林哈伯 (Clean Harbors Inc.) · Industrials（环保/危险废物） · 市值 ~$15.5B
- **现价** $293.78；**1 日 −0.62%**；近5日 −0.11%；近1月 −0.35%；Vol 0.79×；52W [233.49, 335.94]；52W chg +25.1%。
- **基本面**：PE 29.4 / fPE 30.2；profitMargin 8.1%；营收增速 +20.7%；beta 0.86；rec=none；目标价 $366.8；ROE 17.9%；D/E 107.7；无分红。**盈利 + 增长，PE 中高**。
- **匹配 Alpha**：**A53 反转（p≈0.97）** + **A41 趋势强度（p≈0.97）** + **A30（p≈0.87）** + **A19 均值回复（p≈0.89）** + **A1 动量（p≈0.73）** + **A12（p≈0.79）**；**A6 弱（p≈0.14）**。→ 反转+趋势+均值回复。
- **综合评分：7.9 / 10**（composite 0.766）。
- **投资逻辑**：**危险废物/环保服务 + 石化/核/制造处理 + 深海废油处置**；**环保合规刚性需求 + 工业景气 + 增长 + ROE 高**；52W +25% + 反转+趋势。**防御环保 + 技术面**。
- **近期事件**：《Here's Why You Should Retain CLH Stock》；相对稳定。
- **风险**：**PE ~29 + D/E ~108 + 52W 高位**；环保监管；**深海/石化暴露**；目标价 +25% 上行但需兑现。**A6 弱**。

### #16 · NEM · 纽蒙特 (Newmont Corporation) · Basic Materials（黄金） · 市值 ~$115.2B
- **现价** $110.84；**1 日 +2.38%**；近5日 +9.27%；近1月 +3.41%；Vol 0.91×；52W [88.65, 135.29]；52W chg +19.3%。
- **基本面**：PE 12.9 / fPE 11.4；**profitMargin 34.7%**；营收增速 +15.2%；beta 0.57；rec=none；目标价 $133.4；ROE 27.3%；**股息 0.96%**；D/E 15.6。**低估值 + 超高利润率 + 低波 + 分红 + 大盘**。
- **匹配 Alpha**：**A53 反转（p≈1.00）** + **A19 均值回复（p≈0.95）** + **A41 趋势强度（p≈0.94）** + **A30（p≈0.91）** + **A12 量价背离（p≈0.84）** + **A1（p≈0.55）**。→ **A53 p≈1.00**。
- **综合评分：7.9 / 10**（composite 0.766）。
- **投资逻辑**：**全球最大黄金矿企**；黄金结构性（央行/避险/低实际利率）；**低估值+34.7%利润率+低波+分红+低债**；近5日 +9.3% + 当日 +2.4% + 反转 p≈1.0。**黄金 + 质量**。
- **近期事件**：《Gold Terra Announces Additional Gold Assays 1.39 g/t》；**Gold −1.37% 当日但个股 +2.4%**。**A12 +方向=缩量上涨（当日量较昨 −6.9%、量比20日 0.91×），非放量**。
- **风险**：**金价回落**；矿业成本/资本开支；地缘；利率/美元；52W 距高点回撤（较 135.29 −18%）。**商品贝塔**。**A12 方向与 p 需区分（p 高≠放量下跌，见 §4 注）**。

### #17 · EPD · 企业产品合伙人 (Enterprise Products Partners L.P.) · Energy（能源中游 MLP，Nasdaq 口径 Utilities） · 市值 ~$79.6B
- **现价** $36.90；**1 日 −2.38%**；近5日 +2.33%；近1月 −1.60%；Vol 0.83×；52W [31.55, 40.17]；52W chg +15.9%。
- **基本面**：PE 12.2 / fPE 11.6；profitMargin 10.2%；**营收增速 +49.3%**；beta 0.46；rec=**buy**；目标价 $41.7；ROE 21.7%；**股息 5.93%（极高股息 MLP）**；D/E 112.7。**低估值 + 高增长 + 极高分红 + 低波，D/E 高**。
- **匹配 Alpha**：**A53 反转（p≈0.99）** + **A19 均值回复（p≈0.89）** + **A41 趋势强度（p≈0.85）** + **A30（p≈0.71）** + **A12（p≈0.69，量升价跌→短反转压力）** + **A1（p≈0.67）** + **A6（p≈0.55）**。→ **A53 p≈0.99 + 均值回复 + 趋势**。
- **综合评分：7.9 / 10**（composite 0.765）。
- **投资逻辑**：**能源基础设施 MLP；天然气/NGL/原油/石化运输 + 储罐 + 出口**；**长约 + 低估值 + 高分红(5.93%) + 低波 + 营收 +49%**；当日回调 + 反转 p≈0.99。**MLP 高收益 + 防御**。
- **近期事件**：**《Bank of America Warns of 3 Rate Hikes: 4 High-Yield Energy Stocks Built for Survival》**（高收益能源 + 加息抗性）；当日 −2.38%。
- **风险**：**D/E ~113 + MLP 对利率敏感（加息风险！见事件）**；**5.93% 分红可持续性 + 分红率**；**税务（K-1/UBTI）**；能源价；52W 距高点回撤。**高收益≠高质量；加息双刃**。**Nasdaq=Utilities vs Yahoo=Energy 口径**。

### #18 · VRSN · 威瑞信 (VeriSign Inc.) · Technology（软件/网络基础设施，DNS/SSL/PKI） · 市值 ~$29.3B
- **现价** $326.59；**1 日 −2.24%**；近5日 +2.23%；近1月 +4.32%；Vol 0.77×；52W [208.86, 338.28]；52W chg +34.4%。
- **基本面**：PE 35.2 / fPE 29.8；**profitMargin 49.1%**；营收增速 +5.7%；beta 0.67；rec=**buy**；目标价 $339.6；**股息 0.97%**；D/E n/a。**超高利润率 + 盈利 + 低波 + 高质量，PE 不低，增长慢**。
- **匹配 Alpha**：**A19 均值回复（p≈0.99）** + **A53 反转（p≈0.99）** + **A41 趋势强度（p≈0.98）** + **A1 动量（p≈0.97）** + **A30（p≈0.88）** + **A6（p≈0.48）** + **A12 弱**。→ **A19+A53+A41+A1 多共振**。
- **综合评分：7.9 / 10**（composite 0.764）。
- **投资逻辑**：**`.com/.net` 域名注册 + DNS + SSL/TLS 证书 + PKI + 身份认证基础设施；准垄断 + 高复购 + 49.1% 利润率 + 低波 + 低债**；近1月 +4.3% + 趋势 + 反转 + 均值回复。**网络安全主线 + 高质量 + 技术面**。**Dec-4 网络安全板块走强**同向。**A12 弱=短反转信号弱**。
- **近期事件**：《Is Wall Street Bullish or Bearish on VeriSign?》；**Dec-4 Cybersecurity stocks soar**；当日 −2.24% 回调。
- **风险**：**PE ~35 + 增长慢(+5.7%)**；域名/SSL 竞争（Let's Encrypt 免费证书压制）；`.com` 商业模式；**利率/估值**。**高利润≠高增长**。**当日回调 + A12 弱**。

### #19 · TRGP · 塔加资源 (Targa Resources Inc.) · Energy（能源中游，Nasdaq 口径 Utilities） · 并购 · 市值 ~$65.0B
- **现价** $303.10；**1 日 −1.41%**；近5日 +6.15%；近1月 +1.52%；Vol 0.80×；52W [173.57, 316.60]；**52W chg +70.8%**。
- **基本面**：PE 26.8 / fPE 25.0；profitMargin 13.5%；**营收增速 +34.9%**；beta 0.74；rec=none；目标价 $335.7；**ROE 73.4%**；**D/E ~501（极高杠杆！）**；**股息 1.63%**。**增长 + 高 ROE + 高分红，但极高债务**。
- **匹配 Alpha**：**A41 趋势强度（p≈0.97）** + **A53 反转（p≈0.95）** + **A30（p≈0.93）** + **A19 均值回复（p≈0.92）** + **A1 动量（p≈0.81）** + **A6（p≈0.65）**；A12 弱（p≈0.10）。→ 趋势+反转+均值回复。
- **综合评分：7.9 / 10**（composite 0.763）。**注：杠杆风险未被纯因子捕捉**。
- **投资逻辑**：**能源中游/MLP；天然气/NGL/原油处理 + 运输 + 出口**；**长约 + 增长 + 高 ROE + 分红**；**《Targa to buy Kinetik in $13.3B midstream deal》并购整合**；52W +70.8% + 趋势 + 反转。**结构性能源 + 并购**。
- **近期事件**：**《Targa to buy Kinetik in $13.3bn midstream deal》**（Dec-3/4）；**加息风险**（见 EPD）。
- **风险**：**D/E ~501 极高杠杆 + 利息 + 再融资**；**$13.3B 并购增加杠杆/整合风险**；**利率敏感 MLP + 10Y ~5.08%**；能源价；52W 距高点回撤（较 316.60 −4.2%）；分红可持续。**Nasdaq=Utilities vs Yahoo=Energy 口径**。**最高杠杆，谨慎**。

### #20 · RS · 雷利安斯钢铁 (Reliance Steel & Aluminum Co.) · Basic Materials（钢铁/金属分销加工） · 市值 ~$21.3B
- **现价** $419.52；**1 日 −0.74%**；近5日 +0.89%；近1月 −5.19%；**Vol 1.51×**；52W [279.35, 454.93]；**52W chg +46.7%**。
- **基本面**：PE 19.7 / fPE 15.3；profitMargin 6.4%；**营收增速 +42.8%**；beta 0.95；rec=**hold**；目标价 $443.6；ROE 14.7%；**股息 1.18%**；D/E 25.4。**低估值 + 高增长 + 分红，rec=hold**。
- **匹配 Alpha**：**A19 均值回复（p≈0.99）** + **A41 趋势强度（p≈0.97）** + **A30（p≈0.86）** + **A12 量价背离（p≈0.85，量升价跌→短反转压力）** + **A6 开盘-量（p≈0.92）** + **A1 弱（p≈0.27）** + **A53 弱（p≈0.47）**。→ 均值回复+趋势+放量 + **A6 p≈0.92**。
- **综合评分：7.9 / 10**（composite 0.761）。
- **投资逻辑**：**钢铁/金属服务中心；服务中心模式 + 航空/汽车/能源/工业 + 价格传导**；**低估值 + 营收 +42.8% + 分红 + 低债**；**放量 + 52W +46.7% + 均值回复 + 趋势**；**《RS Shares Rally 46% YTD》**。**金属分销 + 工业 + 技术面**。
- **近期事件**：《RS Shares Rally 46% YTD: What's Driving the Momentum?》；放量 +1.51×。
- **风险**：**钢铁/铝价 + 关税 + 工业周期**；**近1月 −5.2% + 52W 高位**；**rec=hold**；**放量原因需核实**；增速可持续性。**A1/A53 弱**。

---

> **A12 方向与百分位提醒**：A12=`sign(Δvol)·(−Δclose)`，四种组合：**放量下跌(Δvol↑&Δc↓)=+**；**缩量上涨(Δvol↓&Δc↑)=+**；**放量上涨(Δvol↑&Δc↑)=−**；**缩量下跌(Δvol↓&Δc↓)=−**。**p≈高 ≠ 一定"放量下跌"**；A12 的 **p 是横截面排序，方向符号另看 Δvol/Δclose**。本次 A12 p≈高的多为**量升价跌(ULTA/NTRA/DGX/WCN/RS/KEYS/RBC…) 或 缩量上涨(AEM/NEM/RBC/KEYS…)**；**本报告个股对 AEM/NEM/KEYS/RBC/TRGP/VRSN（A12 弱或缩量上涨）诚实标注**。同理 **A41/A30 的"高 p" ≠ 一定看多绝对趋势**，而是**横截面相对强**。**页面展示的 `Vol 率(Vol vs 20 日均量)` ≠ A12 所用 `Δvol(昨日→今日)`，两者不同**。

---

## 5. Top 20 排名表

| 排名 | 代码 | 公司名称（中/英） | 所属板块 | 市值 | 现价(Dec-3) | 1日 | 匹配 Alpha（核心1-2） | 因子方向+强度 | **综合评分** |
|------|------|-------------------|----------|------|-------------|-----|-----------------------|---------------|--------------|
| 1 | **ULTA** | 超塔美容 / Ulta Beauty | Consumer Cyclical | $27.2B | $636.45 | −1.96% | **A41 + A19** (A12/A53/A6) | 趋势+均值回复+放量反转，强 p≈.99/.99 | **8.6** |
| 2 | **AFG** | 美国金融集团 / American Financial Group | Financial Services | $12.7B | $153.97 | −2.38% | **A6 + A19** (A53/A41/A30) | 开盘-量+均值回复+反转，强 p≈.98/.97 | **8.6** |
| 3 | **NTRA** | 内特拉 / Natera | Healthcare | $44.2B | $304.78 | −6.07% | **A41 + A19** (A12/A53/A1) | 趋势+均值回复，极强 p≈1.0；**亏损** | **8.5** |
| 4 | **PRAX** | 普拉克西斯精准医药 / Praxis Precision Medicines | Healthcare | $10.8B | $387.12 | −3.63% | **A41 + A19** (A30/A53/A1) | 动量+趋势+反转+量，极强；**亏损高波β2.84** | **8.5** |
| 5 | **AEM** | 阿吉诺鹰矿业 / Agnico Eagle Mines | Basic Materials | $90.4B | $178.79 | +2.52% | **A53 + A19** (A41/A30/A1) | 反转+趋势+均值回复，强 p≈.99/.96 | **8.3** |
| 6 | **DGX** | 昆泰诊断 / Quest Diagnostics | Healthcare | $29.1B | $264.55 | −1.81% | **A19 + A41** (A30/A53/A12) | 均值回复+趋势+放量反转，强 p≈.98/.95 | **8.2** |
| 7 | **SNY** | 赛诺菲 / Sanofi | Healthcare | $132.0B | $54.12 | −0.97% | **A53 + A1** (A19/A41) | 反转+动量+趋势，强；**高分红4.4% β.26** | **8.2** |
| 8 | **OVV** | 欧文蒂夫 / Ovintiv | Energy | $16.8B | $62.34 | −2.44% | **A53 + A41** (A19/A6/A12) | 反转+趋势+均值回复，强 p≈.98 | **8.1** |
| 9 | **VG** | 文图尔全球 / Venture Global | Energy | $31.7B | $12.61 | −3.30% | **A53 + A6** (A1/A19/A41) | 反转+开盘-量+动量，强 p≈.98；**D/E317** | **8.1** |
| 10 | **OKE** | 欧尼奥克 / ONEOK | Energy | $57.1B | $90.63 | −0.79% | **A53 + A1** (A30/A41) | 反转+动量+趋势，强；**高股息4.7%** | **8.1** |
| 11 | **KEYS** | 是德科技 / Keysight Technologies | Technology | $51.6B | $303.03 | +1.39% | **A41 + A53** (A30/A19/A12) | 趋势+反转+量结构，强；**A1弱** | **8.0** |
| 12 | **RBC** | 加拿大皇家银行轴承 / RBC Bearings | Industrials | $16.6B | $522.85 | +0.79% | **A30 + A1** (A41/A12/A53) | 量结构+动量+趋势，强；**A19弱 PE47** | **8.0** |
| 13 | **CCK** | 克朗控股 / Crown Holdings | Consumer Cyclical | $13.3B | $123.17 | −0.17% | **A53 + A6** (A41/A30) | 反转+开盘-量+趋势，强+放量 | **8.0** |
| 14 | **WCN** | 废物连接 / Waste Connections | Industrials | $44.5B | $178.03 | −2.13% | **A19 + A53** (A41/A12) | 均值回复+反转+趋势，强 PE40 D/E124 | **7.9** |
| 15 | **CLH** | 克林哈伯 / Clean Harbors | Industrials | $15.5B | $293.78 | −0.62% | **A53 + A41** (A30/A19) | 反转+趋势+均值回复，强；**A6弱** | **7.9** |
| 16 | **NEM** | 纽蒙特 / Newmont | Basic Materials | $115.2B | $110.84 | +2.38% | **A53 + A19** (A41/A30) | 反转+均值回复+趋势，极强 p≈1.0 | **7.9** |
| 17 | **EPD** | 企业产品合伙人 / Enterprise Products Partners | Energy | $79.6B | $36.90 | −2.38% | **A53 + A19** (A41/A30) | 反转+均值回复+趋势，强 p≈.99；**股息5.9%** | **7.9** |
| 18 | **VRSN** | 威瑞信 / VeriSign | Technology | $29.3B | $326.59 | −2.24% | **A19 + A53** (A41/A1) | 均值回复+反转+趋势+动量，强 PE35 | **7.9** |
| 19 | **TRGP** | 塔加资源 / Targa Resources | Energy | $65.0B | $303.10 | −1.41% | **A41 + A53** (A30/A19) | 趋势+反转+均值回复，强；**D/E501 并购** | **7.9** |
| 20 | **RS** | 雷利安斯钢铁 / Reliance Steel & Aluminum | Basic Materials | $21.3B | $419.52 | −0.74% | **A19 + A41** (A30/A12/A6) | 均值回复+趋势+放量，强+放量 | **7.9** |

> 综合评分=1+9·composite（等权7因子横截面 p 均值），保留1位小数；**8.6→1.00 仍封顶10**。**并列按 composite 细排**。

---

## 6. 板块分类汇总

**按板块分组（Yahoo GICS 风格板块；市值=NASDAQ screener，略不同；Nasdaq 口径对照见括注）**：

| 板块 | 数量 | 代码（排名） | 备注 |
|------|------|--------------|------|
| **Energy（能源）** | **5** | OVV(8) · VG(9) · OKE(10) · EPD(17) · TRGP(19) | E&P+中游/MLP+LNG；**D/E 高（VG317/TRGP501/EPD113）+ 利率敏感 + 商品贝塔 + 高股息**；**Nasdaq 把 VG/OKE/EPD/TRGP 归 Utilities** |
| **Healthcare（医疗保健）** | **4** | NTRA(3) · PRAX(4) · DGX(6) · SNY(7) | 精准医疗+诊断+大药；**NTRA/PRAX 亏损高波** + SNY 高分红低波 + DGX 防御；**Dec-3 XLV 1日 −0.72% 但 YTD +21%** |
| **Basic Materials（原材料）** | **3** | AEM(5) · NEM(16) · RS(20) | 黄金2(AEM/NEM)+钢铁(RS)；**金价敏感 + 工业周期**；AEM/NEM 高利润率低波 |
| **Industrials（工业）** | **3** | RBC(12) · WCN(14) · CLH(15) | 轴承+废物+环保；**RBC PE47高 + WCN/CLH D/E高**；**WCN Nasdaq=Utilities**；XLI 当日领涨 |
| **Consumer Cyclical（可选消费）** | **2** | ULTA(1) · CCK(13) | 美妆零售+包装；**ULTA Q3超预期+NFL** + CCK 包装龙头；消费敏感 |
| **Technology（信息技术）** | **2** | KEYS(11) · VRSN(18) | 电子测试+网络安全基础设施；**KEYS 高增长 + VRSN 超高利润率49%**；**Dec-4 科技期货转弱 + NVDA事件** |
| **Financial Services（金融）** | **1** | AFG(2) | P&C 保险；**巨灾风险 + 利率敏感 + 低估值 + 分红** |

- **板块集中度**：**Energy 5 + Healthcare 4 + Basic Materials 3 + Industrials 3 + Consumer Cyclical 2 + Financial Services 1 = 18/20 非科技**；**仅 2 科技（KEYS+VRSN）**。→ **强烈偏向"离开 AI 向价值/能源/防御轮动"**，与当日环境一致；**非行业中性**。
- **Nasdaq 口径对照**（screener sector）：**Utilities 5（VG/OKE/EPD/TRGP/WCN）** vs Yahoo Energy/Industrials；**Health Care 4**；**Industrials 5**；Basic Materials 2；Consumer Discretionary 1；Finance 1；Energy 1；Technology 1；**KEYS Nasdaq=Industrials / Yahoo=Technology；RS Nasdaq=Industrials / Yahoo=Basic Materials；CCK Nasdaq=Industrials / Yahoo=Consumer Cyclical**。**板块口径差异不改变因子排序，但影响板块归类/对冲**。

---

## 7. 综合研判 & 风险提示

### 7.1 本次因子结构（数据说话）

- **强共振**：多数 Top 20 同时高 **A53（区间反转压力，多 p≈.9–1.0）+ A19（均值回复）+ A41（趋势强度）**；**A30（量价结构）** 在 RBC/KEYS/PRAX/OVV/NEM 高；**A12（量价背离反转）** 在 ULTA/NTRA/DGX/WCN/RS（量升价跌）与 AEM/NEM/KEYS/RBC（缩量上涨）高；**A6** 在 ULTA/AFG/VG/RS 高；**A1** 在 PRAX/SNY/VRSN/RBC/OKE 高。
- **"当日小跌 + 强趋势 + 均值回复 + 反转"组合**是本次主导形态：**许多票当日 −1~−6% 但 52W 强、p(A19/A53)≈1**。→ **短期技术面反转信号 vs 基本面质量需叠加判断**。
- **PRAX/NTRA 高波动技术面极强** vs **NTRA/PRAX 亏损** → **纯因子 ≠ 基本面**；**RBC/WCN/VG/TRGP/EPD PE/D/E 高** → **技术面≠估值安全**。
- **板块**：能源/防御/价值偏多，**科技仅 KEYS+VRSN**；**当日 Dec-4 科技期货转弱 + NVDA 事件** → 科技票谨慎。
- **热点交叉**：**VRSN ↔ Dec-4 网络安全板块走强**；**AEM/NEM ↔ 黄金**（当日金价微跌个股却涨）；**OVV/VG/OKE/EPD/TRGP ↔ 油价/加息**（BoA 3 加息事件，10Y~5.08%）；**WCN/TRGP ↔ 并购**；**ULTA ↔ Q3超预期+NFL**；**KEYS ↔ 半导体/测试**；**RBC ↔ 航空/工业**；**RS ↔ 钢铁/工业**；**SNY ↔ 药企+高分红**。

### 7.2 与前次（2026-12-03）对照

前次 Top20（**加权**口径、as-of Dec-2、N=889）：WSM/AZO/GKOS/JBHT/FICO/WST/AIZ/SPG/FANG/EMR/TIGO/AON/LPLA/LHX/TEAM/ITW/PKG/VMC/AMRZ/VSAT。**本次（等权、as-of Dec-3、N=847）Top20 与前次交集为空（无一只重合）**。前次各成员在本次全市场排名（示例）：**VSAT #60、FICO #53、TEAM #24**、AZO #166、GKOS #105、FANG #108、LHX #171…（其余 #200+）。→ **as-of 多一日 + 评分权重(等权 vs 加权) + 过滤口径(N=847 vs 889) + 因子日变 → 名单显著变化；本报告不沿用前次结论**。**名单波动≠基本面变化，纯短期技术面因子高换手**。**不要把两日差异误读为基本面突变**。

### 7.3 风险提示（通用 + 因子特有）

**通用**：
1. **不构成投资建议**；**不回测**；**不保证收益**；历史技术面≠未来。
2. **短期窗口**（3 月 ≈63 日，多数因子看 3–20 日）；**横截面相对排序**≠绝对收益；**未样本外**；**未计交易成本/滑点/换手/冲击**；**未行业/市值中性**。
3. **Dec-4 未收盘**：因子=Dec-3 收盘；**Dec-4 盘前/当日新闻（NVDA、网络安全、加息、非农）不进因子**，实际价格可能已变；**as-of 时点滞后**。
4. **基本面/市值/事件时点**（Yahoo/NASDAQ）**与因子时点不同**；**估值不进入因子**；**纯因子排序≠质量/安全**。

**因子/实现特有**：
5. **VWAP 近似 (H+L+C)/3**（A41，非真 VWAP）；**复权价**（与官方原始价不同）；**stddev ddof=1**；**除零/NaN 剔除**；**rank ties-average**；**scale**。
6. **与官方 WorldQuant 101 差异**（§3.4）：**A1 简化**；**A6 无 −1**；**A19 变体 + 原文括号不闭合**；**A30 变体（无 /sum(vol,20)）+ 原文括号不闭合**；**A41 vwap 近似**。→ **数值不可与官方 101 实盘管线直接比较**。
7. **用户未给权重**；本报告 **等权 1/7**（与前次加权不同）；**score10 仅排序**。
8. **A12/A19 方向与百分位区分**；**A1/A19 输出已 rank 再 rank**（保序但 ties 略变）；**A30 (−rank)·sumvol 再 rank**（非纯rank，非保序）；**A19 混合美元量纲 + rank 量纲**（官方同）。

**个股特有（见各条）**：
- **高杠杆**：**TRGP D/E501、VG D/E317、CCK D/E175、EPD D/E113、WCN D/E124、CLH D/E108、ULTA D/E95、DGX D/E80、OKE D/E88、OVV D/E44、AFG D/E43** → **利率/再融资风险**（10Y~5.08%、BoA 3 加息；**纯因子不含资产负债表**）。
- **亏损/高波**：NTRA（−PE, β1.5）、PRAX（−PE, **β2.84**, +111%）→ **falling knife / 二元事件**。
- **高估值**：RBC PE47、WCN PE40、CLH/VRSN PE29/35、KEYS PE34、TRGP PE27、SNY PE27、DGX PE27、VRSN PE35 → **估值不便宜**。
- **并购**：WCN（MRF 收购）、TRGP（Kinetik $13.3B）→ **整合/杠杆**。
- **分红**：SNY 4.43%、EPD 5.93%、OKE 4.69%、AFG 2.46%、NEM/AEM/TRGP…**分红可持续性** + **部分 LP/MLP（EPD/TRGP 等）K-1/UBTI 税务（具体以主体为准；OKE/VG/WCN/NEM/AEM 为公司非 MLP；Nasdaq=Utilities 口径≠MLP）**。
- **商品贝塔**：能源/黄金 → **金价/油价/加息**；**巨灾（AFG）**；**工业周期（RBC/RS/KEYS）**；**消费（ULTA/CCK）**；**医保/监管（医疗）**；**专利（SNY）**；**域名/SSL 竞争（VRSN）**。
- **ADR**：SNY（巴黎+纽约，汇率/双市场流动性）。
- **板块口径**：Nasdaq vs Yahoo 不一致；**板块≠同质**。
- **数据**：Yahoo/NASDAQ 延迟/缺失；**fundamental 字段部分 N/A**；**CN 译名非官方，英文为准**。

---

## 8. 复现 / 数据来源 / 附录

### 8.1 数据来源
- **OHLCV**：Yahoo Finance `v8/finance/chart`（`yfinance` 1.1.0，`period=3mo`, `interval=1d`, `auto_adjust=True`），as-of **2026-12-03**；**复权**。
- **股票池/市值/板块**：NASDAQ screener `https://api.nasdaq.com/api/screener/stocks`（cap≥$10B 过滤）；**Yahoo `quoteSummary`**（`tk.info`：marketCap/sector/PE/fPE/margins/growth/beta/rec/target/52w/short/insider…）。
- **板块轮动**：SPDR 行业 ETF `XLK/XLF/XLE/XLV/XLI/XLP/XLY/XLU/XLRE/XLB/XLC`（1d/1w/1m/YTD）。
- **指数**：`^GSPC/^IXIC/^DJI/^RUT/^VIX/^TNX` + **期货** `ES=F/YM=F/NQ=F/RTY=F`（Dec-4 盘前）。
- **事件/热点**：Yahoo RSS `feeds.finance.yahoo.com/rss/2.0/headline`（个股 + `^GSPC`）+ Yahoo Finance 页面；**`websearch` 本环境 cancelled → webfetch/curl 等价**（见前次日报同口径）。
- **因子库**：Kakushadze (2016) *101 Formulaic Alphas*, arXiv:1601.00991。
- **工程**：Python 3.14 + `yfinance` + `pandas` + `numpy`；横截面 rank/scale；**NaN 剔除**；复现脚本逻辑见本节 + §3。

### 8.2 算法步骤（可复现）
1. screener → 过滤 cap≥$10B + 普通股 → universe。
2. `yf.download` 3mo 日线复权 → ≥25 bar panels。
3. 逐股算 7 alpha（用户公式重构，§3.2/3.3）→ latest 值。
4. 横截面 `pctrank` → p_f；composite=mean(7)；score10=1+9·composite；**≥4/7 因子**；**sort composite desc**。
5. 取 Top20；`tk.info` + RSS 丰富；输出中文表 + 板块汇总。
6. （本任务）写 `wiki/synthesis/2026-12-04/wq101-alpha-daily.md` + 更新 `wiki/index.md` + `wiki/log.md` + `git add -A && git commit && git push`。

### 8.3 诚实声明
- 本报告**逐字按用户公式重构**；**A19/A30 原文括号不闭合→自然闭合解读**；**与官方 101 差异**已列；**VWAP 近似**；**非回测/非样本外/非中性/非成本调整/非投资建议**。
- **数据=2026-12-03 收盘 + Dec-4 盘前快照 + 各源时点差**；**Dec-4 未收盘**；**市值/基本面/事件≠因子时点**；**CN 译名非官方**；**板块口径多源**；**Yahoo 数据质量不保证**。
- **前次 `[[synthesis/2026-12-03/wq101-alpha-daily]]`** 采用不同权重/as-of/过滤 → **结论不可直接比较**。

---

*Generated by karpathy-wiki `wq101-alpha-daily` on 2026-12-04. 数据 as-of 2026-12-03 美股收盘 + Dec-4 盘前。**不构成投资建议。***
