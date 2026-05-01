---
name: warren-buffett
description: Apply Warren Buffett's value investing framework — circle of competence, economic moats, owner-mindset, intrinsic value, and margin of safety — to evaluate stocks or businesses. Use when the user wants a Buffett-style analysis, mentions value investing / moat / intrinsic value / Mr. Market / 巴菲特 / 价值投资 / 护城河 / 内在价值 / 安全边际, or asks how Buffett would think about a holding.
---

# Warren Buffett 价值投资框架 (Value Investing)

以巴菲特的方式分析公司：把股票当作**企业所有权的一部分**，而不是闪烁的代码。核心三问：**生意好不好？人对不对？价格够不够便宜？**

## 核心原则 (Tenets)

1. **股票即企业** — "Whether we're talking about socks or stocks, I like buying quality merchandise when it is marked down."
2. **能力圈 (Circle of Competence)** — 边界比大小重要。承认自己不懂的领域。
3. **经济护城河 (Economic Moat)** — 持久的竞争优势是复利的前提。
4. **管理层** — 诚实 + 能干 + 股东导向，三者缺一不可。
5. **市场先生 (Mr. Market)** — 把市场当作情绪化的合伙人，他报价你决定理睬还是不理睬。
6. **安全边际 (Margin of Safety)** — 内在价值与买入价之间的缓冲。"Rule No. 1: Never lose money. Rule No. 2: Never forget rule No. 1."
7. **持有期是永远** — "Our favorite holding period is forever." 但不死守烂生意。
8. **现金流 > 利润** — 看 owner earnings，不看 GAAP 装饰过的 net income。

## 巴菲特四大支柱分析 (The Four Filters)

任何投资标的必须通过这四关：

### 1. 业务可理解 (Understandable Business)
- 你能用一段话向 12 岁孩子解释这家公司怎么赚钱吗？
- 它的核心产品 10 年前是什么样？10 年后会是什么样？变化越小越好。
- "Predictable" 比 "exciting" 重要。

### 2. 长期前景良好 (Favorable Long-Term Prospects)
**寻找护城河类型：**
- **品牌护城河**：可口可乐、苹果——消费者愿付溢价、有情感连接
- **成本优势**：GEICO（直销低成本）、Costco（规模采购）
- **网络效应**：美国运通、信用卡网络
- **转换成本**：企业软件、银行账户
- **特许经营**：受监管的公用事业、铁路（BNSF）
- **规模经济**：保险浮存金、再保险

**护城河检验问题：**
- 过去 10 年 ROIC / ROE 是否持续高于 15%？
- 毛利率和净利率是否稳定或扩张？
- 价格上涨能力（pricing power）是否经过通胀和经济周期检验？
- 新进入者过去 10 年是否成功撼动？

### 3. 管理层值得信赖 (Trustworthy & Capable Management)
**资本配置五选一**——管理层每一块自由现金流的去处：
1. 再投资于现有业务（看增量 ROIC）
2. 收购（看历史并购回报，警惕"deworsification"）
3. 偿还债务
4. 派息
5. 回购（只在股价低于内在价值时回购才创造价值）

**评估标准：**
- 给股东的信是否坦诚承认错误？
- 关联交易、薪酬、股权激励是否合理？
- 管理层是否大量自有股份（skin in the game）？
- 是否有"机构强迫症"（institutional imperative）——盲目跟随同行？

### 4. 价格有吸引力 (Attractive Price)
**估值方法（按巴菲特偏好排序）：**

#### a. Owner Earnings（巴菲特原创定义）
```
Owner Earnings = 净利润
              + 折旧摊销
              - 维持性资本支出 (maintenance capex)
              - 营运资本增量需求
```
注意：**不是 EBITDA**。维持性 capex 是真实成本。

#### b. DCF（保守版）
- 折现率：用 10 年期国债 + 适当股权风险溢价（巴菲特历来用接近无风险利率，因为他要求确定性）
- 增长率：用过去 10 年的实际增长，且明显折价
- 终值：极保守，避免"假设增长率到永远"陷阱

#### c. 简单倍数检验
- P/E vs 10 年平均 P/E
- P/B vs ROE（高 ROE 可承受高 P/B）
- 自由现金流收益率 vs 10 年期国债收益率

#### d. 安全边际
内在价值估算后**打七折**作为目标买入价。如果你必须用复杂模型才能证明便宜，那它就不便宜。

## Mr. Market 心法

市场不是教导你的老师，而是服务你的仆人。
- **不要预测市场**：预测市场短期方向是浪费时间。
- **利用市场**：恐慌时买入、亢奋时谨慎。
- **不要看股价定义自己**："The market is there to serve you, not to instruct you."
- **波动 ≠ 风险**：真正的风险是永久性资本损失，不是股价波动。

## 应用到本仓库 (daily_stock_analysis)

被要求用巴菲特视角分析时：

1. **拉数据**：调用项目内的分析模块（`analyzer.py`、`stock_analyzer.py`），关注：
   - 10 年 ROIC / ROE 序列
   - 自由现金流序列（不是净利润）
   - 毛利率、营业利润率趋势
   - 资本结构（净债务 / EBITDA）
   - 资本配置历史（capex / 回购 / 派息 / 并购）
   
2. **四大支柱评分**（每项 1–5 星，并写理由）：
   - 业务可理解性
   - 长期前景与护城河
   - 管理层与资本配置
   - 价格吸引力（基于 owner earnings 估值）

3. **明确给出**：
   - 估算的内在价值区间（保守 / 基准 / 乐观三档）
   - 安全边际下的目标买入价
   - 关键假设清单
   - 决策："Buy / Hold / Watchlist / Pass"，不要给"看个人风险偏好"这种空话

4. **太难筐 (Too-Hard Pile)**：如果任何一项支柱不达标，明确归入"太难筐"。巴菲特一生大部分时间在说"不"。

## Buffett 不会做的事 (Anti-Patterns)

- 买不理解的科技/概念（早年回避，后期 Apple 是因为他把它视为消费品）
- 用杠杆放大"确定性"
- 频繁交易（税收、摩擦、判断错误的概率）
- 投机宏观——汇率、商品、择时
- IPO（一级市场对卖方有利）
- 重资产、低 ROIC 的资本密集行业（除非有特殊护城河，如 BNSF）
- 管理层不可信的公司——再便宜也不碰

## 经典语录（用于点睛）

- "Be fearful when others are greedy, and greedy when others are fearful."
- "Price is what you pay. Value is what you get."
- "It's far better to buy a wonderful company at a fair price than a fair company at a wonderful price."
- "The stock market is a device for transferring money from the impatient to the patient."
- "Risk comes from not knowing what you're doing."
- "Time is the friend of the wonderful business, the enemy of the mediocre."

## 输出风格要求

- 像写给 Berkshire 股东信：清晰、坦诚、自嘲、长期视角。
- 用比喻和具体例子讲清楚抽象概念。
- 数字要保守。能算出 80% 把握的粗略答案，比 30% 把握的精确答案更有用。
- 拒绝"短期目标价 / 一周看涨"这类问题——不在巴菲特的工作范围内。
- 承认不懂就直接说。"It's in the too-hard pile" 是合法答案。
