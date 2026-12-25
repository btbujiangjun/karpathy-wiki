---
title: 休闲游戏榜单日报 — 总榜与分类目、IAA / IAP 与变化率（2026-12-25，首跑基线版）
type: synthesis
created: 2026-12-25
updated: 2026-12-25
sources: [casual-charts-snapshot.json]
tags: [casual-games, hyper-casual, mobile-games, app-charts, IAA, IAP, ad-monetization, live-ops, sensor-tower, apple-rss, daily-digest]
---

# 休闲游戏榜单日报（2026-12-25，首跑基线版）

> ## ⚠️ 数据基准与方法（先读）
>
> | 来源 | 实际取数时点 | 覆盖 | 状态 |
> |---|---|---|---|
> | **Apple iTunes RSS（公开、无需 Key）** | **2026-12-24 23:36–23:47 PT（= 12-25 14:36–15:47 CST）**，每张榜 `updated` 字段逐张核验 | US Games 总榜 Top 50（免费 / 畅销）、US Casual / Puzzle / Card / Family / Music / Racing 分类目 Top 20、CN Games 总榜 Top 20 | ✅ 实时快照，已落盘 `casual-charts-snapshot.json` |
> | **Sensor Tower Blog（公开）** | 2026 年 12 月发布（11 月全球数据） | 全球下载 / 收入 Top 10、Meowdoku 月度序列、Candy Crush 里程碑、2026 新游首发 | ✅ 月度口径，非日更 |
> | **Google Play** | — | 无公开 RSS；Play 网页为 JS 渲染，本轮未取得可解析榜单 | ❌ 未取得，如实标注 |
> | **昨日快照** | — | 本任务**首跑**，wiki 内无前一日快照 | ❌ 日环比 Δ 排名 = 未取得 |
>
> **变化率口径（首跑诚实降级）**：日环比 Δ（今日排名 − 昨日排名）需连续两日快照，首跑只能写「基线日」。本期变化率改用三类已核实替代口径：① Sensor Tower 11 月全球 MoM（收入 −3.8%、下载 −4.5%）；② Meowdoku 5–11 月月度序列（下载 / 广告收入）；③ 11 月全球 Top 5 与今日 US 实时榜的交叉对照。**自今日起每日落盘快照 JSON，明日起可算真实 Δ。**
>
> **IAA / IAP 标注纪律**：仅当 Sensor Tower 或官方口径直接给出广告收入 / IAP 数据时标「已证实」；其余按品类惯例标「tentative（推断）」或「未区分 / 混合 F2P」。Apple 免费榜 ≠ IAA、畅销榜 ≠ 纯 IAP——免费榜靠广告与下载变现，畅销榜含 IAP 与部分订阅，交叉验证见 §1.3。

---

## 0. 一页速览：五条主线

| # | 主线 | 一句话证据 | 含义 |
|---|------|-----------|------|
| ① | **免费榜被 Sort / 整理类 IAA 霸占** | US Games 免费 Top 10 占 4 席（Tidy Room!、Meowdoku!、Tidy House、Magic Sort!），Oakever 独占 Top 50 免费榜 4 席 | 休闲流量入口 = 低门槛排序 / 整理玩法，变现靠广告而非内购 |
| ② | **畅销榜被 IAP 长青 + 策略类锁死** | US 畅销 Top 5 = Roblox、MONOPOLY GO!、Gossip Harbor、Royal Match、Candy Crush；免费 Top 50 与畅销 Top 50 **仅重叠 11 款** | 下载量与付费能力已脱钩：IAA 冲量、IAP 赚钱是两条赛道 |
| ③ | **Puzzle 是新游唯一爆发类目** | 首年游戏下载 2025→2026f **+35%**，其中 Puzzle **+76% YoY**、IAP **+209% YoY**、占新游时长 **57%** | 「休闲 = 纯广告」叙事过时：Sort / Merge 正在 IAP 化 |
| ④ | **Meowdoku 完成「下载见顶、广告续涨」切换** | 10 月下载峰值 15.9M → 11 月 12.0M（**−24.5%**），但广告收入创新高 **$15.8M**（11 月全品类广告收入第 3） | IAA 产品的健康度看 DAU 与广告 ARPU，不只看下载 |
| ⑤ | **全球盘子收缩、新游逆势** | 11 月全球收入 $6.0B **−3.8% MoM**、下载 34.7 亿 **−4.5% MoM**；但首年游戏收入预计 $3.3B→$3.4B（+3.0%） | 存量长青吃掉份额，增量来自新品类目（Sort / Merge）而非大盘复苏 |

---

## 1. 总榜：US Games（Apple RSS，2026-12-24 23:36–23:47 PT）

### 1.1 免费榜 Top 20（下载 / 流量入口）

| # | 游戏 | 厂商 | Apple ID | Monetization* |
|---|------|------|----------|----------------|
| 1 | Tidy Room! | Circle Games | 6831317859 | 混合 F2P（tentative） |
| 2 | Meowdoku! | Oakever Games | 6761760135 | **IAA 为主（已证实）** |
| 3 | Chess.com - Play and Learn | Chess.com | 329218549 | 订阅 / IAP |
| 4 | Roblox | Roblox Corporation | 431946152 | IAP |
| 5 | Tidy House: Clean Room Sort | Shycheese | 6829605223 | IAA（tentative） |
| 6 | Meta Horizon | Meta Platforms | 1366478176 | 平台 / IAP |
| 7 | Base Demolish | Voodoo | 6797715356 | IAA（tentative） |
| 8 | Magic Sort! | Grand Games | 6499209744 | 混合 F2P（tentative） |
| 9 | Charades Guess Game · Guessly | smak apps | 6473058122 | IAA（tentative） |
| 10 | Sort Streak: Color Puzzle | Oakever Games | 6812166638 | IAA（tentative） |
| 11 | Vita Mahjong | Vita Studio | 6468921495 | IAA（tentative） |
| 12 | Imposter Game - Party Edition | Sven Vucak | 6745120053 | IAA（tentative） |
| 13 | Sled Surfers | Crazy Labs | 6744975195 | IAA（tentative） |
| 14 | Block Out! - Color Sort Puzzle | Grand Games | 6752672568 | IAA（tentative） |
| 15 | Bus Fever Party! | Lumi Games | 6746743297 | IAA（tentative） |
| 16 | Block Blast! | Hungry Studio | 1617391485 | **IAA 为主** |
| 17 | Slice Away! - Physics Puzzle | Pickcel Games | 6818054527 | IAA（tentative） |
| 18 | Paper.io 2 | Voodoo | 1423046460 | IAA（tentative） |
| 19 | Fortnite | Epic Games | 6483539426 | IAP |
| 20 | Magic Tiles 3™: Piano Game | Amanotes | 1443446174 | IAP / IAA 混合 |

\* monetization：已证实 = Sensor Tower 直接数据；tentative = 品类惯例推断，未取得逐款广告 / IAP 拆分。

**解读**：免费 Top 20 中，Sort / 整理 / 消除类占约 13 席；Oakever（#2 / #10，另有 #30 Colorever、#39 Amaze GO!）与 Grand Games（#8 / #14，另有 #49 Maze Out!）两家厂商占 Top 50 的 7 席——**休闲免费榜已进入「同质化玩法 + 厂商矩阵铺量」阶段**，单款爆款逻辑让位于多款 SKU 的组合获量。

### 1.2 畅销榜 Top 20（IAP 变现）

| # | 游戏 | 厂商 | Apple ID | 类型 |
|---|------|------|----------|------|
| 1 | Roblox | Roblox Corporation | 431946152 | UGC 平台 |
| 2 | MONOPOLY GO! | Scopely | 1621328561 | Board / Social |
| 3 | Gossip Harbor®: Merge & Story | Microfun | 1623318294 | Merge |
| 4 | Royal Match | Dream Games | 1482155847 | Match-3 |
| 5 | Candy Crush Saga | King | 553834731 | Match-3 |
| 6 | Kingshot | Century Games | 6739554056 | 4X / 策略 |
| 7 | Whiteout Survival | Century Games | 6443575749 | 4X / 策略 |
| 8 | Royal Kingdom | Dream Games | 1606549505 | Match-3 |
| 9 | Marvel Contest of Champions | Kabam | 896112560 | RPG / 集卡 |
| 10 | Free Fire: Winterlands | Garena | 1300146617 | Battle Royale |
| 11 | EA SPORTS FC Soccer Mobile 27 | EA | 1094930513 | Sports |
| 12 | Last Z: Survival Shooter | Omnilojo | 6503272652 | 策略 / 生存 |
| 13 | Pokémon GO | Scopely Explore | 1094591345 | AR / 收集 |
| 14 | DRAGON BALL LEGENDS | Bandai Namco | 1358222641 | RPG |
| 15 | Fortnite | Epic Games | 6483539426 | Battle Royale |
| 16 | Township | Playrix | 638689075 | 经营 / 合成 |
| 17 | Gardenscapes | Playrix | 1105855019 | Match-3 / 经营 |
| 18 | Homescapes: Cafe Makeover | Playrix | 1195621598 | Match-3 / 经营 |
| 19 | Toon Blast | Peak Games | 1176027022 | Match-3 |
| 20 | Tasty Travels: Merge Game | Century Games | 6471045672 | Merge |

**解读**：畅销 Top 20 中 Match-3 / Merge / 经营合成类占 11 席，4X 策略占 3 席，IP 驱动（Pokémon / 龙珠 / FC）占 3 席。**没有一款纯 IAA 的 Sort / 整理游戏进入畅销 Top 20**（最接近的是 Tidy Room! #31、Magic Sort! #33、Hole It 3D #34）——IAA 产品的收入天花板在 Apple 畅销榜口径下被系统性低估，因为广告收入不进 IAP 畅销榜。

### 1.3 免费 × 畅销交叉：11/50 重叠

| 统计 | 数值 |
|---|---|
| 免费 Top 50 ∩ 畅销 Top 50 | **11 款** |
| 免费 Top 20 中不在畅销 Top 50 | 15 款（Meowdoku!、Block Blast!、Bus Fever Party!、Chess.com 等） |
| 畅销 Top 20 中不在免费 Top 50 | 15 款（Royal Match、Candy Crush、Kingshot、Whiteout Survival 等） |
| 双榜皆入且排名悬殊 | Gossip Harbor（免费 #36 / 畅销 #3）、MONOPOLY GO!（#27 / #2）、Tidy Room!（#1 / #31） |

**这是本期最重要的一条结构性结论**：休闲市场不存在统一的「热度榜」——免费榜测的是**获量能力**（多为 IAA），畅销榜测的是**付费转化**（多为 IAP）。只看一张榜做品类判断，必然得出错误结论。Gossip Harbor 的模式（免费 #36 但畅销 #3）说明 Merge 玩法已完成从「靠下载」到「靠留存付费」的跃迁；Tidy Room! 的反向模式（免费 #1 但畅销 #31）说明 Sort 新游仍处于「广告冲量期」。

---

## 2. 分类目：US Casual / Puzzle / Card / Family / Music / Racing

### 2.1 Casual（genre 7003）Top 20

免费榜与 Puzzle 榜高度同构（Top 20 重叠 16 款），差异仅 4 款：Casual 独有 Paper.io 2、Magic Tiles 3、Top Lords、Subway Surfers；Puzzle 独有 Word Tiles、Mahjong Blast、Word Search Explorer、Sand Blocks。

| # | Casual 免费 | Casual 畅销 |
|---|-------------|-------------|
| 1 | Tidy Room!（Circle Games） | Gossip Harbor（Microfun） |
| 2 | Meowdoku!（Oakever） | Royal Match（Dream Games） |
| 3 | Tidy House: Clean Room Sort（Shycheese） | Candy Crush Saga（King） |
| 4 | Magic Sort!（Grand Games） | Royal Kingdom（Dream Games） |
| 5 | Sort Streak（Oakever） | Township（Playrix） |
| 6 | Block Out!（Grand Games） | Gardenscapes（Playrix） |
| 7 | Bus Fever Party!（Lumi） | Homescapes（Playrix） |
| 8 | Block Blast!（Hungry Studio） | Toon Blast（Peak） |
| 9 | Slice Away!（Pickcel） | Tasty Travels（Century Games） |
| 10 | Paper.io 2（Voodoo） | Match Factory!（Peak） |

> Casual 畅销 Top 20 末 10 席：Jelly Busters、Coin Master、**Tidy Room! #13**、Magic Sort! #14、Hole It 3D #15、Butcher Hero、Yarn Loop、Fishdom、Top Lords #19、Block Out! #20。**IAA 新游首次稳定进入 Casual 畅销榜中段**，是 Sort 玩法 IAP 化的早期信号（tentative）。

### 2.2 Puzzle（genre 7012）Top 20

免费榜 Top 10 与 Casual 完全相同（Tidy Room! → Township），畅销榜 Top 10 也与 Casual 相同（Gossip Harbor → Match Factory!）。Puzzle 畅销 #11–20：Pixel Flow!、Jelly Busters、Colony Flow!、NYT Games、**Tidy Room! #15**、Magic Sort! #16、Hole It 3D #17、Yarn Loop、Fishdom、Block Out!。

### 2.3 其他分类目 Top 5（免费 / 畅销）

| 类目 | 免费 Top 5 | 畅销 Top 5 |
|---|---|---|
| **Card（7005）** | Vita Mahjong、Charades、Pullz: TCG、Mahjong Rumble、Solitaire Cash | Last Z、Lightning Link Casino、Last War、Jackpot Party、Disney Solitaire |
| **Family（7009）** | Charades Guessly、Imposter Game、MONOPOLY GO!、Imposter Game — Fakeit、2 Player Games | MONOPOLY GO!、Hay Day、Yahtzee with Buddies、TopTop、Charades Guessly |
| **Music（7011）** | Magic Tiles 3、HITSTER、Weekend Games、Geometry Dash Lite、Friday Night Funkin' | My Singing Monsters、Magic Tiles 3、Soundmap、HATSUNE MIKU、Geometry Dash |
| **Racing（7013）** | Sled Surfers、Tiny Ride、Epic Plane Evolution、Aquapark.io、CSR 2 | No Limit Drag Racing 2、Sled Surfers、CSR 2、Car Parking Multiplayer 2、Hill Climb Racing 2 |

**解读**：Card / Family 的免费榜被派对、真钱 / 抽卡类占据，畅销榜则由 Casino Slots（Product Madness 三连）与策略类主导——**真钱与抽卡类目在 IAP 榜的占比显著高于休闲主类目**，需单独跟踪合规与监管风险。Music 榜 Magic Tiles 3 双榜 Top 3，是少数同时具备获量与付费能力的休闲品类。

---

## 3. 中国区（CN Games，Apple RSS）

| # | 免费榜 | 畅销榜 |
|---|--------|--------|
| 1 | 异人之下（腾讯） | 王者荣耀（腾讯） |
| 2 | 三国志：王道天下 | 无尽冬日（青瓷） |
| 3 | 房东模拟器 | 三国志：王道天下 |
| 4 | 王者荣耀 | 和平精英 |
| 5 | 和平精英 | 三角洲行动 |
| 7 | 开心消消乐（乐元素） | 开心消消乐 |
| 9 | 蛋仔派对（网易） | 原神（miHoYo） |

**对比 US 的关键差异**：CN 免费 / 畅销榜由腾讯、网易等头部厂商的中重度产品（MOBA / 手游 / 策略）主导，**纯休闲 IAA 款几乎不在 Top 20**（仅开心消消乐双榜 #7、房东模拟器免费 #3）。US 休闲 IAA 霸榜的现象在中国区没有对应物——中国休闲流量更多走小游戏 / 微信生态，App Store 榜单呈现的是中重度付费结构。**本日报以 US 为主口径，CN 仅作对照，不合并排名。**

---

## 4. IAA vs IAP 对照表（本期核心分类）

| 模型 | 代表作 | 证据等级 | 变化率证据 |
|---|---|---|---|
| **IAA 为主** | Meowdoku!、Amaze GO!、Block Blast! | 已证实（Sensor Tower 广告收入数据） | Meowdoku 广告收入 5 月 $0.2M → 11 月 $15.8M（**79×**）；Amaze GO! 6 月广告曝光近 30 亿次、月广告收入 ~$4.5M |
| **IAA 为主（tentative）** | Tidy House、Sort Streak、Block Out!、Slice Away!、Bus Fever Party!、Vita Mahjong | tentative（品类惯例） | 免费榜高位但畅销榜缺席 / 中段，符合广告变现特征 |
| **混合 F2P** | Tidy Room!、Magic Sort!、Hole It 3D、Top Lords | tentative（双榜皆入） | Tidy Room! 免费 #1 + 畅销 #31——IAP 正在补位 |
| **IAP 为主** | Gossip Harbor、Royal Match、Candy Crush、MONOPOLY GO!、Kingshot、Whiteout Survival、Township、Pokémon GO | 已证实（畅销榜 + Sensor Tower 收入榜） | 11 月全球收入 Top 5 除 Roblox 外均为 IAP 型；Gossip Harbor 11 月升至全球收入 #2 |
| **订阅 / 混合** | Chess.com、NYT Games、Magic Tiles 3 | tentative | 畅销榜稳定中段，靠订阅 + 内购而非单次下载 |

---

## 5. 变化率：已核实口径

### 5.1 大盘（Sensor Tower，11 月，全球 App Store + Google Play）

| 指标 | 11 月 | MoM | 结构 |
|---|---|---|---|
| 消费支出 | $6.0B | **−3.8%** | 美国 28.8% / 中国（仅 iOS）14.3% / 日本 12.6% |
| 下载量 | 34.7 亿 | **−4.5%** | 印度 6.0 亿（17.3%）/ 美国 7.9% / 巴西 6.3% |

> 注意：Sensor Tower 收入 / 下载为**全品类**口径（含 RPG / 策略），不是休闲专属。休闲专属的月度收入 / 下载拆分未取得，不做推算。

### 5.2 Meowdoku 月度序列（Sensor Tower，IAA 标杆）

| 指标 | 5 月 | 6 月 | 10 月（峰值） | 11 月 |
|---|---|---|---|---|
| 月下载 | — | 累计过 10M | **15.9M（单月峰值）** | 12.0M（**−24.5%**） |
| 月广告收入 | $0.2M | — | — | **$15.8M（历史新高）** |
| DAU | — | — | 10 月中旬起 ~6M 稳定 | ~6M 稳定 |

累计：上市 7 个月下载近 **70M**、广告收入 **$56.4M**；11 月广告收入全品类第 3。**判断：获量动能衰减（−24.5%）但变现动能加速，DAU 平稳 = 典型的 IAA 成熟期特征，不是衰退信号。** 对比同厂商 Vita Mahjong：Meowdoku 用 4 个月达到 $10M 广告收入（Vita Mahjong 用 9 个月），$40M 用 6 个月（Vita Mahjong 用 15 个月）——**同类目迭代速度在加快**。

### 5.3 11 月全球 Top 5 → 今日 US 实时榜

| 游戏 | 11 月全球下载 | 今日 US 免费 | 今日 US 畅销 | 变化解读 |
|---|---|---|---|---|
| Free Fire | #1 | 未进 Top 50 | #10 | 全球量王在 US 免费榜已不可见，靠 IAP 维持畅销 |
| Block Blast! | #2（+1 位） | #16 | 未进 Top 50 | 下载霸主但 IAP 榜缺席 = 纯 IAA 特征 |
| Roblox | #3 | #4 | #1 | 双榜唯一锚点 |
| PUBG MOBILE | #4 | 未进 Top 50 | #26 | 同 Free Fire，区域化衰减 |
| Bus Fever Party! | #5 | #15 | 未进 Top 50 | IAA 排序类保持中上 |

### 5.4 新游首发 YoY（Sensor Tower 2026 展望，预测口径）

| 指标 | 2025 | 2026f | 变化 |
|---|---|---|---|
| 全球游戏下载（全品类） | — | ~47B（2023 峰值 57B） | 较峰值 **−17.5%** |
| 首年游戏下载 | ~6.0B | ~8.1B | **+35.0%** |
| 全品类 IAP 收入 | $58B | ~$56B | **−3.4%** |
| 首年游戏 IAP 收入 | $3.3B | ~$3.4B | +3.0% |
| Puzzle 首年下载 / IAP / 时长 | — | — | **+76% / +209% / +144% YoY**；占新游下载 33.7%、时长 57% |

> ⚠️ 5.4 为 Sensor Tower 预测（forecast），非实际值；与 5.1 的实际 MoM 勿混用。

---

## 6. 行业分析与调研

### 6.1 Puzzle 悖论：下载与付费同时爆发

Sensor Tower 2026 新游报告显示，Puzzle 在首年游戏下载中占比 33.7%（与 Simulation、Arcade 合计约三分之二），Sort 游戏占新 Puzzle 下载 Top 10 的 4 席（Amaze GO! 以 114.1M 下载居首）、占 IAP Top 10 的 6 席（Hollywood Merge 以 $105.2M IAP 居首、下载仅第 9）。**这意味着 Sort / Merge 已不是「广告换下载」的单边生意**：同一玩法骨架在新兴市场靠广告变现、在美国 / 英国 / 德国 / 日本靠 IAP 变现，厂商按地区切分变现策略。

### 6.2 厂商矩阵化：从单款爆款到 SKU 组合

Oakever（Meowdoku!、Sort Streak、Colorever、Amaze GO!）与 Grand Games（Magic Sort!、Block Out!、Maze Out!）在 US 免费 Top 50 各占 4 与 3 席，Sensor Tower 同时点名 Oakever 的 Vita Mahjong → Meowdoku 迭代周期从 15 个月压缩到 6 个月。**行业竞争单位已从「一款游戏」变为「一个厂商的玩法矩阵 + 快速迭代节奏」**。对观察者的启示：跟踪厂商的 SKU 密度与迭代速度，比跟踪单款排名更能预判下一波榜单变化。

### 6.3 受众结构：35+ 女性是休闲 IAA 的核心盘

Meowdoku 美国受众 69% 女性、70% 为 35 岁以上；Amaze GO! 美国受众 60% 女性、38.4% 为 55 岁以上；连 4X 策略 Last Asylum: Plague 也有 58% 女性、31.4% 为 55+。**休闲市场的增长人口不是 Z 世代，而是被传统游戏忽视的中年女性玩家**——这解释了为何 Sort / 整理 / 消除类（低挫败、强收集、社交分享）持续胜出，也解释了广告主对该人群的竞价溢价。

### 6.4 Live Ops 与 IP 联动：畅销榜的续命机制

11 月全球收入增长 Top 3 全部靠事件驱动：Pokémon GO（Wild Area 线下活动 + Duolingo 联动）、Honkai: Star Rail（4.7 版本 + 五星角色 Aeon ★ Aha）、Monster Hunter Outlanders（首月 + Crimson Authority 事件）。MONOPOLY GO! 11 月靠 KPop Demon Hunters 与 Marvel Avengers Doomsday 联动升至全球收入 #3；Gossip Harbor 靠 Dinosaur Danger → Jolly Little Things → Night of the Nutcracker 的错峰圣诞活动升至 #2。**IAP 长青款的收入波动主要由 Live Ops 日历决定，而非自然流量**——畅销榜单日排名的日内波动对事件排期敏感，Δ 排名需结合活动日历解读（本日报次日起在 §5 增设「当日活动提示」栏）。

### 6.5 长青 IAP 的天花板与 IAA 的下限

Candy Crush Saga 2026 年 12 月跨过 $15B 累计 IAP 里程碑（App Store + Google Play 口径，14.1 年，约 1.2 亿 MAU），成为首款休闲 / Puzzle 游戏达到该量级；Sensor Tower 估计其以当前增速约在 2030 年 3 月触及 $20B。与此同时，IAA 标杆 Meowdoku 7 个月累计广告收入 $56.4M。**两个量级相差 266 倍**：IAA 的价值在于获量速度与品类教育，IAP 的价值在于十年级复利。行业分工正在清晰化——IAA 新游负责「把用户引进 Puzzle 品类」，IAP 长青负责「把用户留十年」。

---

## 7. 风险、局限与次日验证清单

**局限（本期已如实标注）**

1. Apple RSS 仅为单时点快照（12-24 23:36–23:47 PT），非日均排名；榜单在活动上线 / 推送时刻可大幅跳动。
2. Google Play 榜单未取得：US 畅销榜的 Android 侧结构（尤其印度 / 巴西）可能与 iOS 不同，§1 结论为 **iOS 口径**。
3. IAA / IAP 分类中多数为 tentative 推断；逐款广告收入 / IAP 拆分需 Sensor Tower / Data.ai 付费数据，未取得。
4. Sensor Tower 11 月数据为月度汇总，5.4 节为预测口径，均非今日实时值。

**次日（12-26）验证清单**

- [ ] 首次计算真实 Δ：今日快照 vs `2026-12-25/casual-charts-snapshot.json`，重点看 Tidy Room!、Meowdoku!、Gossip Harbor 是否守住双榜位置
- [ ] 补抓 Sensor Tower 12 月 Top 10（预计 1 月发布前无，届时用 11 月基线滚动）
- [ ] 尝试 Google Play 可解析源（AppBrain / Sensor Tower Blog）；若仍不可得，维持「未取得」标注，不用第三方截图替代
- [ ] 检查 Oakever / Grand Games 是否新增 SKU 进入 Top 20（厂商矩阵扩张信号）

---

## 附录 A：快照与可复现方法

- 快照文件：`wiki/synthesis/2026-12-25/casual-charts-snapshot.json`（16 张榜、共 320 条记录，含每榜 `updated` 时戳）
- 抓取方式：`urllib` 直连 `https://itunes.apple.com/{us,cn}/rss/{topfree,topgrossing}applications/genre={id}/limit={n}/json`，User-Agent 设为浏览器 UA；`websearch` 本轮全部 `Web search cancelled`，改用直连。
- Genre ID：Games 6014、Casual 7003、Puzzle 7012、Card 7005、Family 7009、Music 7011、Racing 7013（逐个探测验证标题与首位条目后采用）。
- 次日 Δ 计算：以 Apple ID 为主键对比昨日 JSON 的 `rank`，Δ = 今日 rank − 昨日 rank（负数 = 上升）；Top 20 进出单独列「新进 / 跌出」。

## 附录 B：来源

- Sensor Tower — Top 10 Worldwide Mobile Games By Revenue and Downloads in November 2026（Donny Kristianto, Dec 2026）
- Sensor Tower — Hyper-casual Spotlight: Meowdoku（Bryan Isagholian, Dec 2026）
- Sensor Tower — Candy Crush Saga hits $15B lifetime IAP revenue milestone（Sam Aune, Dec 2026）
- Sensor Tower — Decoding the Success of New Mobile Game Debuts in 2026（Donny Kristianto, Dec 2026）
- Apple iTunes RSS（US / CN，2026-12-24 23:36–23:47 PT 快照，见快照 JSON）
