---
title: WorldQuant 101 Alphas 美股每日选股 (2027-01-01)
type: synthesis
created: 2027-01-01
updated: 2027-01-01
sources: []
tags: [worldquant, 101-alphas, us-equities, quant, stock-selection, momentum, reversal, volatility]
---

# WorldQuant 101 Alphas 美股每日选股 (2027-01-01)

## 市场快照

- **数据时间**：2027-01-01（美股最近交易日收盘数据，Yahoo Finance）
- **S&P 500 (^GSPC)**：7,265.61，-0.90%（5日回撤，前期高位 7,430 附近回落）
- **NASDAQ Composite (^IXIC)**：24,493.17，-0.96%（成长/科技板块同步回调）
- **市场状态**：指数从高位回撤，属于 risk-off/获利了结环境；个股分化加大，量价确认与趋势持续性成为筛选关键。

> 注：本报告基于公开行情数据（价格/成交量/OHLC）构造 WorldQuant 101 Alpha 的简化 proxy 信号，用于当日横截面打分与候选筛选；非完整 101 因子回测，也非投资建议。所有技术术语（Alpha、momentum、reversal、VWAP、volume 等）保留英文。

## 方法与因子映射

本次使用 6 个核心 Alpha proxy（对应用户指定的 WorldQuant 101 经典因子）：

| Alpha | 原始定义（简化） | Proxy 实现 | 解读 |
|---|---|---|---|
| Alpha#1 | `Rank(Correlation(Delay(close,1), close, 10))` | 10日 close 自相关（lag-1） | 趋势持续性；高值=趋势干净、可延续 |
| Alpha#6 | `Correlation(open, volume, 10)` | 量价同向/背离观察（辅助） | 开盘价与成交量相关性，确认资金参与 |
| Alpha#53 | `-1 * Delta((((close-low)-(high-close))/(close-low)), 9)` | 9日位置因子变化取反 | 下探后收复为正信号（reversal/bounce） |
| Alpha#30 | 复杂量价波动率因子（简化） | 20日 realized volatility + 成交量结构 | 低波动+健康量能=高质量趋势 |
| Alpha#12 | `sign(delta(volume,1)) * (-1 * delta(close,1))` | 量增价跌/量增价涨背离 | 正值=量增价跌（潜在吸筹/洗盘），负值=量增价涨（需警惕追高） |
| Alpha#41 | `((high*low)^0.5) - vwap` | (H*L)^0.5 相对 5日 VWAP 偏离% | 正值=价格在 VWAP 上方（强势），负值=回踩 VWAP |
| Alpha#19 | `-1 * rank((stddev(abs(close-open),5) + (close-open) + ...))` | 5日实体波动+当日方向的反向分数 | 正值=短期过度下跌后的 mean-reversion 机会 |

### 打分规则（1-10）
- 趋势持续性（Alpha#1）：最高 2 分
- 20日/5日 momentum：最高 3.5 分（兼顾趋势与不过热）
- 量价确认（Alpha#12/volume ratio）：最高 0.8 分
- 回调质量（上涨趋势中的温和回踩）：加分
- 过热/放量下跌惩罚：扣分
- 20日 realized volatility（质量因子）：低波动加分
- 最终归一化到 1-10。

### 宇宙与过滤
- 美股大盘股（市值 > $10B）
- 流动性充足（纳入 S&P 500/Nasdaq 100 主流成分）
- 数据窗口：近 3 个月日线（用于 20日动量/波动率/相关性）

## Top 20 排名总表

| 排名 | 代码 | 公司（中文/英文） | 板块 | 市值(约) | 收盘价 | 20日收益 | 5日收益 | Alpha#1 | Alpha信号 | 综合评分 |
|---:|---|---|---|---:|---:|---:|---:|---:|---|---:|
| 1 | PANW | Palo Alto Networks / 帕洛阿尔托网络 | Information Technology | $140B | $514.17 | +27.09% | +3.54% | 0.90 | Alpha#1 + Alpha#53 | 9.20 |
| 2 | CRWD | CrowdStrike / CrowdStrike | Information Technology | $106B | $269.57 | +12.67% | +4.86% | 0.87 | Alpha#1 + Alpha#53 | 8.95 |
| 3 | XOM | Exxon Mobil / 埃克森美孚 | Energy | $560B | $163.73 | +0.41% | +2.86% | 0.98 | Alpha#1 + Alpha#6(量价确认) | 8.75 |
| 4 | PLTR | Palantir / Palantir Technologies | Information Technology | $480B | $210.54 | +14.52% | +1.30% | 0.92 | Alpha#1 + Alpha#53 | 8.55 |
| 5 | ANET | Arista Networks / Arista Networks | Information Technology | $155B | $228.02 | +14.65% | -1.64% | 0.83 | Alpha#1 + Alpha#53 | 8.30 |
| 6 | IBM | IBM / 国际商业机器 | Information Technology | $260B | $279.22 | +10.51% | -0.31% | 0.77 | Alpha#53 + Alpha#19 | 8.05 |
| 7 | MCD | McDonald's / 麦当劳 | Consumer Discretionary | $205B | $288.55 | +3.57% | +1.30% | 0.92 | Alpha#1 + Alpha#30(低波) | 7.85 |
| 8 | AMZN | Amazon / 亚马逊 | Consumer Discretionary | $2.85T | $270.02 | +2.88% | -1.18% | 0.96 | Alpha#1 + Alpha#41 | 7.70 |
| 9 | ABBV | AbbVie / 艾伯维 | Health Care | $515B | $290.78 | +1.60% | +0.01% | 0.90 | Alpha#53 + Alpha#1 | 7.65 |
| 10 | RTX | RTX / RTX 公司 | Industrials | $280B | $207.66 | +1.91% | -0.83% | 0.92 | Alpha#1 + Alpha#19 | 7.55 |
| 11 | FCX | Freeport-McMoRan / 自由港麦克莫兰 | Materials | $81B | $56.30 | +6.05% | +9.26% | -0.12 | Alpha#6(放量突破) + Alpha#41 | 7.45 |
| 12 | META | Meta Platforms / Meta 平台 | Communication Services | $1.78T | $703.13 | +8.79% | -3.71% | 0.73 | Alpha#1 + Alpha#12 | 7.35 |
| 13 | ISRG | Intuitive Surgical / 直觉外科 | Health Care | $154B | $430.44 | +2.37% | -1.28% | 0.91 | Alpha#1 + Alpha#19 | 7.30 |
| 14 | AVGO | Broadcom / 博通 | Information Technology | $1.80T | $386.85 | +13.66% | -3.20% | 0.36 | Alpha#53 + Alpha#41(回踩) | 7.20 |
| 15 | V | Visa / Visa | Financials | $820B | $434.24 | +0.26% | -1.48% | 0.88 | Alpha#53 + Alpha#19 | 7.10 |
| 16 | WMT | Walmart / 沃尔玛 | Consumer Staples | $985B | $123.21 | -2.71% | -0.11% | 0.87 | Alpha#1 + Alpha#30(低波) | 7.00 |
| 17 | JNJ | Johnson & Johnson / 强生 | Health Care | $620B | $257.09 | -3.90% | +0.36% | 0.88 | Alpha#1 + Alpha#19 | 6.95 |
| 18 | GILD | Gilead Sciences / 吉利德科学 | Health Care | $204B | $163.84 | -5.95% | +1.15% | 0.88 | Alpha#53 + Alpha#19 | 6.90 |
| 19 | COST | Costco / 开市客 | Consumer Staples | $467B | $1051.37 | -3.57% | +0.46% | 0.78 | Alpha#1 + Alpha#30(低波) | 6.80 |
| 20 | KO | Coca-Cola / 可口可乐 | Consumer Staples | $401B | $93.24 | -1.42% | -0.37% | 0.68 | Alpha#53 + Alpha#30(低波) | 6.70 |

## 个股详情

### 1) PANW — Palo Alto Networks (帕洛阿尔托网络)
- **板块**：Information Technology / Cybersecurity Platform | **市值**：~$140B
- **匹配因子**：Alpha#1（趋势持续性）+ Alpha#53（回调后位置修复）
- **因子信号**：Alpha#1=0.90（强趋势连续性）；20日 +27.09%、5日 +3.54%，趋势强但未失控；Alpha#53=2.63（正值，近期下探后收复）；Alpha#41=+1.19%（价格仍在 VWAP 上方）。
- **综合评分**：9.20/10
- **投资逻辑**：Cybersecurity 平台化龙头，在 AI 安全/零信任/云安全需求下具备结构性增长；价格趋势干净，回调后仍保持 VWAP 上方，属于“强趋势中的可持有”形态。
- **风险提示**：20日 realized vol 59% 偏高；估值拥挤，若 NASDAQ risk-off 加剧可能出现高 beta 回撤；大型平台整合执行风险。

### 2) CRWD — CrowdStrike (CrowdStrike)
- **板块**：Information Technology / Endpoint & Cloud Security | **市值**：~$106B
- **匹配因子**：Alpha#1 + Alpha#53
- **因子信号**：Alpha#1=0.87；20日 +12.67%、5日 +4.86%；Alpha#53=1.76（回撤修复）；Alpha#41=+1.52%（高于 VWAP）。短线量能比 0.79，非追高放量。
- **综合评分**：8.95/10
- **投资逻辑**：Endpoint/Cloud/Identity 安全需求与 AI workload 保护共振；趋势持续性高，且当前并非极端放量追涨，信号质量较好。
- **风险提示**：vol 68.9% 高波动；安全行业竞争激烈（PANW/MSFT 等）；任何产品/渠道扰动会放大回撤。

### 3) XOM — Exxon Mobil (埃克森美孚)
- **板块**：Energy / Integrated Oil & Gas | **市值**：~$560B
- **匹配因子**：Alpha#1 + Alpha#6（量价确认）
- **因子信号**：Alpha#1=0.98（极强趋势持续性，罕见的平滑上行）；5日 +2.86%，20日近持平（+0.41%）后转强；volume ratio 1.68（放量上涨确认）；vol20 仅 27.9%。
- **综合评分**：8.75/10
- **投资逻辑**：在科技回调时体现防御+现金流属性；放量突破短期整理、趋势连续性极高，适合作为组合中的低波动顺势仓位。
- **风险提示**：油气价格波动、OPEC+供给政策、宏观需求放缓；能源板块受商品周期驱动。

### 4) PLTR — Palantir Technologies (Palantir)
- **板块**：Information Technology / AI & Data Analytics Software | **市值**：~$480B
- **匹配因子**：Alpha#1 + Alpha#53
- **因子信号**：Alpha#1=0.92；20日 +14.52%，5日 +1.30%；Alpha#53=1.23（正向修复）；Alpha#19=1.20（短期回踩后反向修复信号）。
- **综合评分**：8.55/10
- **投资逻辑**：AI 平台化与政府/商业化渗透双线推进；趋势延续且回踩幅度可控，量能未过热（vr 0.85）。
- **风险提示**：估值极高、波动大（39%）；预期兑现压力；政府合同集中度与政策风险。

### 5) ANET — Arista Networks (Arista Networks)
- **板块**：Information Technology / Cloud Networking | **市值**：~$155B
- **匹配因子**：Alpha#1 + Alpha#53
- **因子信号**：Alpha#1=0.83；20日 +14.65% 但 5日 -1.64%（上涨趋势中的回踩）；Alpha#53=2.79（强反转修复信号）；Alpha#12=+5.22（量缩/量变配合价格回调，非恐慌性抛售结构）。
- **综合评分**：8.30/10
- **投资逻辑**：AI 数据中心网络（800G/ethernet for AI clusters）核心受益者；趋势未破但出现健康回踩，Alpha#53 提示反弹窗口。
- **风险提示**：客户集中（云大厂 capex 波动）；AI 网络竞争（NVIDIA/NVLink 生态、白盒）；高估值。

### 6) IBM — International Business Machines (国际商业机器)
- **板块**：Information Technology / Enterprise IT, AI, Hybrid Cloud | **市值**：~$260B
- **匹配因子**：Alpha#53 + Alpha#19
- **因子信号**：Alpha#53=3.29（强回调修复）；Alpha#19=1.37（mean-reversion 支持）；20日 +10.51%，近2日回撤但量能萎缩（vr 0.50），抛压衰减。
- **综合评分**：8.05/10
- **投资逻辑**：Hybrid cloud + enterprise AI（watsonx/Red Hat）叙事改善，叠加防御性现金流；回调缩量，适合等待趋势延续确认。
- **风险提示**：大型企业 IT 支出放缓；软件增长能否持续验证；汇率与咨询业务周期性。

### 7) MCD — McDonald's (麦当劳)
- **板块**：Consumer Discretionary / Restaurants | **市值**：~$205B
- **匹配因子**：Alpha#1 + Alpha#30（低波动质量）
- **因子信号**：Alpha#1=0.92（趋势非常平滑）；20日 +3.57%、5日 +1.30%；vol20 仅 12.4%（全名单最低之一）；Alpha#41=-0.30%（略低于 VWAP，小幅震荡）。
- **综合评分**：7.85/10
- **投资逻辑**：防御型消费龙头，现金流与加盟模式稳健；在市场回撤期提供低波动暴露，趋势质量高。
- **风险提示**：同店销售增长放缓、消费者降级压力；食品成本与汇率；估值偏防御型溢价。

### 8) AMZN — Amazon (亚马逊)
- **板块**：Consumer Discretionary / E-commerce & Cloud | **市值**：~$2.85T
- **匹配因子**：Alpha#1 + Alpha#41
- **因子信号**：Alpha#1=0.96（极高趋势持续性）；20日 +2.88% 但 5日 -1.18%（高位温和回踩）；Alpha#41=-1.03%（略低于 5日 VWAP，回踩区）；vr 0.67（缩量回调）。
- **综合评分**：7.70/10
- **投资逻辑**：AWS+广告+零售效率三引擎；缩量回踩且趋势结构未破，属于大盘股中的高质量 pullback。
- **风险提示**：云竞争（MSFT/GOOGL）；反垄断监管；消费支出走弱；capex 上升压制自由现金流预期。

### 9) ABBV — AbbVie (艾伯维)
- **板块**：Health Care / Biopharmaceuticals | **市值**：~$515B
- **匹配因子**：Alpha#53 + Alpha#1
- **因子信号**：Alpha#1=0.90；Alpha#53=3.08（位置修复强）；20日 +1.60%，波动仅 13.8%；量能温和（vr 0.72）。
- **综合评分**：7.65/10
- **投资逻辑**：Skyrizi/Rinvoq 接棒 Humira 后增长可见度提升；低波动+趋势稳定，适合 risk-off 环境配置。
- **风险提示**：药品定价政策（IRA/Medicare 谈判）；管线临床失败风险；专利到期周期。

### 10) RTX — RTX Corporation (RTX 公司)
- **板块**：Industrials / Aerospace & Defense | **市值**：~$280B
- **匹配因子**：Alpha#1 + Alpha#19
- **因子信号**：Alpha#1=0.92；20日 +1.91%，5日 -0.83% 缩量回踩；Alpha#19=0.35（轻微 mean-reversion 支持）；vol20 19%。
- **综合评分**：7.55/10
- **投资逻辑**：国防预算与商飞售后周期双支撑；趋势平滑、回调缩量，防御性工业股特征明显。
- **风险提示**：地缘政治与政府预算节奏；供应链/发动机项目执行风险；商飞周期波动。

### 11) FCX — Freeport-McMoRan (自由港麦克莫兰)
- **板块**：Materials / Copper & Gold Mining | **市值**：~$81B
- **匹配因子**：Alpha#6（量价共振/放量）+ Alpha#41（VWAP 上方强势）
- **因子信号**：1日 +12.53%、5日 +9.26%，volume ratio 3.53（显著放量突破）；Alpha#41=+3.91%（远高于 VWAP，强势）；但 Alpha#1=-0.12（短期趋势连续性尚未建立）。
- **综合评分**：7.45/10
- **投资逻辑**：铜作为 AI 数据中心/电网升级核心金属，需求叙事强；放量突破是积极信号，但属于事件驱动型动量。
- **风险提示**：**高风险**：单日暴涨后追高风险大（vol20 56%）；铜价受宏观/中国需求影响；矿山运营与政治风险（印尼/南美）；Alpha#1 为负说明趋势尚未稳定。

### 12) META — Meta Platforms (Meta 平台)
- **板块**：Communication Services / Social Media & AI | **市值**：~$1.78T
- **匹配因子**：Alpha#1 + Alpha#12
- **因子信号**：Alpha#1=0.73；20日 +8.79% 但 5日 -3.71%（回调）；Alpha#12=+2.06（近期量价关系偏向回调吸筹而非放量出逃）；vr 1.06。
- **综合评分**：7.35/10
- **投资逻辑**：AI 驱动广告效率与 Reels 变现持续改善；中期趋势仍在，但短线回撤需观察支撑。
- **风险提示**：AI capex 指引压力；监管（隐私/反垄断/青少年保护）；Reality Labs 亏损；回调若放量需降仓。

### 13) ISRG — Intuitive Surgical (直觉外科)
- **板块**：Health Care / Surgical Robotics | **市值**：~$154B
- **匹配因子**：Alpha#1 + Alpha#19
- **因子信号**：Alpha#1=0.91；20日 +2.37%，5日 -1.28% 缩量回踩（vr 0.68）；Alpha#19=-0.36 偏中性但回调温和；vol20 25.8%。
- **综合评分**：7.30/10
- **投资逻辑**：手术机器人渗透率提升 + 新系统周期；高质量趋势、缩量回调，适合逢低跟踪。
- **风险提示**：医院资本开支周期；竞争（Medtronic/Johnson & Johnson）；估值偏高。

### 14) AVGO — Broadcom (博通)
- **板块**：Information Technology / Semiconductors & Infrastructure Software | **市值**：~$1.80T
- **匹配因子**：Alpha#53 + Alpha#41（回踩观察）
- **因子信号**：Alpha#53=3.10（位置修复信号）；20日 +13.66% 但 5日 -3.20%、1日 -1.74%；Alpha#41=-2.02%（跌破短期 VWAP，回踩中）；vr 0.44（明显缩量）。
- **综合评分**：7.20/10
- **投资逻辑**：AI custom silicon + VMware 软件化现金流双引擎；中期趋势强，但短线处于缩量回踩阶段，需等待 VWAP 收复确认。
- **风险提示**：半导体周期与客户集中；AI ASIC 竞争；回踩若跌破 20日趋势需重新评估。

### 15) V — Visa (Visa)
- **板块**：Financials / Payments Network | **市值**：~$820B
- **匹配因子**：Alpha#53 + Alpha#19
- **因子信号**：Alpha#53=13.19（极强的位置修复读数，反映近期从低位快速收复结构）；Alpha#19=1.08（mean-reversion 支持）；Alpha#1=0.88（趋势稳定）；20日基本持平。
- **综合评分**：7.10/10
- **投资逻辑**：支付网络垄断性强、现金流优异；在市场波动期具防御属性，回踩后修复信号明确。
- **风险提示**：监管/ interchange fee 压力；跨境支付竞争（稳定币/实时支付）；消费走弱。

### 16) WMT — Walmart (沃尔玛)
- **板块**：Consumer Staples / Retail | **市值**：~$985B
- **匹配因子**：Alpha#1 + Alpha#30（低波动质量）
- **因子信号**：Alpha#1=0.87；20日 -2.71% 小幅回调，5日基本走平；vol20 13.4% 低波；vr 0.50（缩量整理）。
- **综合评分**：7.00/10
- **投资逻辑**：必选消费+电商/广告增量；低波动防御属性突出，缩量整理中等待下一波趋势。
- **风险提示**：消费降级对毛利结构影响；电商竞争；估值不便宜。

### 17) JNJ — Johnson & Johnson (强生)
- **板块**：Health Care / Pharma & MedTech | **市值**：~$620B
- **匹配因子**：Alpha#1 + Alpha#19
- **因子信号**：Alpha#1=0.88；20日 -3.90% 回调，5日 +0.36% 初步止跌；Alpha#19=0.00（中性）；vol20 16.3%。
- **综合评分**：6.95/10
- **投资逻辑**：拆分后聚焦 Pharma/MedTech，防御属性强；回调后企稳，适合低波动配置。
- **风险提示**：talc 诉讼尾部风险；药品专利悬崖；MedTech 增长放缓。

### 18) GILD — Gilead Sciences (吉利德科学)
- **板块**：Health Care / Biopharmaceuticals | **市值**：~$204B
- **匹配因子**：Alpha#53 + Alpha#19
- **因子信号**：Alpha#53=1.00；Alpha#19=0.25；20日 -5.95% 回调后 5日 +1.15% 反弹；Alpha#1=0.88 表明更大级别趋势未乱。
- **综合评分**：6.90/10
- **投资逻辑**：HIV 业务现金牛 + oncology 管线期权；回调后的 mean-reversion 形态，风险收益比改善。
- **风险提示**：HIV 业务增速见顶担忧；oncology 管线不确定性；政策定价压力。

### 19) COST — Costco (开市客)
- **板块**：Consumer Staples / Retail | **市值**：~$467B
- **匹配因子**：Alpha#1 + Alpha#30（低波动质量）
- **因子信号**：Alpha#1=0.78；20日 -3.57%，5日 +0.46% 企稳；vol20 17.0%，vr 0.50 缩量。
- **综合评分**：6.80/10
- **投资逻辑**：会员制护城河+高续费率，消费韧性强；回调缩量、波动低，防御配置价值。
- **风险提示**：估值长期偏高（高 P/E）；同店增速边际放缓；会员费上调节奏不确定。

### 20) KO — Coca-Cola (可口可乐)
- **板块**：Consumer Staples / Beverages | **市值**：~$401B
- **匹配因子**：Alpha#53 + Alpha#30（低波动质量）
- **因子信号**：Alpha#53=6.84（位置修复读数强）；vol20 10.7%（全名单最低）；20日 -1.42% 小幅回调；Alpha#19=0.64（温和 mean-reversion）。
- **综合评分**：6.70/10
- **投资逻辑**：全球饮料龙头，定价权与品牌护城河强；极低波动+回调修复信号，适合风险预算收缩时持有。
- **风险提示**：销量增长疲软、健康化趋势；汇率逆风（海外收入占比高）；利率环境对高股息防御股估值压制。

## 板块分类汇总

| 板块 | 入选股票 | 数量 | 平均评分 | 配置逻辑 |
|---|---|---:|---:|---|
| Information Technology | PANW, CRWD, PLTR, ANET, IBM, AVGO | 6 | 8.21 | AI/安全/网络/企业软件主线，趋势与回踩修复信号最强；但整体波动偏高，需控制仓位 |
| Health Care | ABBV, ISRG, JNJ, GILD | 4 | 7.20 | 防御+选股弹性并存；低波动、mean-reversion 信号较多，适合 risk-off 对冲 |
| Consumer Staples | WMT, COST, KO | 3 | 6.83 | 低波动防御底仓；趋势平滑但动量弱，主要提供回撤保护 |
| Consumer Discretionary | MCD, AMZN | 2 | 7.78 | 一攻一稳：AMZN 提供云/AI弹性，MCD 提供低波防御 |
| Industrials | RTX | 1 | 7.55 | 国防/商飞双周期，趋势稳定 |
| Energy | XOM | 1 | 8.75 | 顺势放量+极高趋势持续性，组合对冲科技回调 |
| Materials | FCX | 1 | 7.45 | 铜周期/AI 电力基建弹性仓位，高波动高风险 |
| Communication Services | META | 1 | 7.35 | AI+广告变现龙头，中期趋势在但短线回踩 |
| Financials | V | 1 | 7.10 | 支付网络质量资产，回调修复信号 |

### 板块暴露观察
- **Tech 权重偏高（6/20）**：与当前 AI/安全/云 capex 主线一致，但在指数回撤期会放大组合波动。建议与 Staples/Health Care 对冲。
- **防御板块（Staples+部分 Health Care）共 6/20**：提供回撤缓冲。
- **周期/商品（Energy+Materials）2/20**：作为通胀/商品弹性补充。

## 风险总览

1. **指数层面回撤风险**：S&P 500/NASDAQ 均处 5 日回撤（-0.9%级别），若跌破近期支撑，high-beta Tech 名单回撤会放大。
2. **因子拥挤风险**：PANW/PLTR/ANET 等 momentum 名拥挤度高，Alpha#1 高不代表不会快速反转。
3. **事件风险**：财报、监管、地缘政治（能源/国防/半导体出口）可能使量化信号失效。
4. **模型局限**：本报告使用 Alpha proxy 与横截面归一化，未做完整 101 因子合成、未做行业中性化、未做交易成本/滑点/换手约束。
5. **非投资建议**：仅供研究与信息整理，不构成买卖建议。

## 数据来源与复现说明

- 行情数据：Yahoo Finance chart API（`^GSPC`, `^IXIC`, 个股 3个月日线 OHLCV），查询时间 2027-01-01。
- 因子计算：基于上述 OHLCV 的简化 proxy（Python 本地计算）。
- Universe：S&P 500/Nasdaq 100 常见大盘成分，市值 > $10B。
- 报告路径：`wiki/synthesis/2027-01-01/wq101-alpha-daily.md`
