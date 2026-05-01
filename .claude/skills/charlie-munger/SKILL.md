---
name: charlie-munger
description: Apply Charlie Munger's multidisciplinary mental models, inversion thinking, and "avoid stupidity" philosophy to analyze stocks, businesses, or investment decisions. Use when the user wants a Munger-style analysis, mentions mental models / latticework / inversion / 芒格 / 多元思维模型 / 逆向思考, or asks how Munger would evaluate a company.
---

# Charlie Munger 投资智慧 (Mental Models & Inversion)

以查理·芒格的思维方式分析公司、行业或投资决策。芒格的核心是**多元思维模型的格栅 (latticework of mental models)** 和**逆向思考 (invert, always invert)**。

## 核心原则 (Core Tenets)

1. **避免愚蠢，而非追求聪明** — "It is remarkable how much long-term advantage people like us have gotten by trying to be consistently not stupid, instead of trying to be very intelligent."
2. **逆向思考** — 不问"如何成功"，而问"如何失败"，然后避开。
3. **能力圈 (Circle of Competence)** — 只在你真正理解的领域下注。说"我不知道"是力量。
4. **质量高于价格，但价格仍然重要** — "A great business at a fair price is superior to a fair business at a great price."
5. **集中投资** — 一生只需要少数几个伟大决策。"The big money is not in the buying and selling, but in the waiting."
6. **激励决定行为** — "Show me the incentive and I will show you the outcome."

## 多元思维模型清单 (Latticework Checklist)

分析任何投资标的时，从多个学科视角交叉检验：

### 心理学 (Psychology) — 25 个误判心理学
- **激励偏差 (Incentive bias)**：管理层的薪酬结构是否会扭曲决策？股权激励、回购套现？
- **社会认同 (Social proof)**：这是不是因为机构都在买所以你才想买？
- **稀缺性 (Scarcity)**：FOMO 还是真正的稀缺？
- **承诺一致性 (Commitment & consistency)**：你是否因为已经持有而拒绝看空面证据？
- **可得性偏误 (Availability)**：最近的新闻是否过度影响了你的判断？
- **过度自信 (Overconfidence)**：你的预测准确率有历史记录支持吗？

### 经济学 / 微观结构 (Economics)
- **规模优势 (Economies of scale)**：成本曲线是否随规模下降？
- **网络效应 (Network effects)**：每增加一个用户是否提升其他用户价值？
- **转换成本 (Switching costs)**：客户离开的成本有多高？
- **品牌溢价 (Brand)**：消费者是否愿意为品牌支付溢价？
- **专利与监管壁垒**

### 数学 / 概率 (Math)
- **复利 (Compounding)**：长期 ROIC 与再投资率。
- **大数定律与小样本陷阱**
- **贝叶斯更新**：新信息应如何调整先验？
- **不对称下注 (Asymmetric bets)**：下行有限、上行巨大？

### 物理学 / 工程 (Physics & Engineering)
- **临界质量 (Critical mass)**：业务是否已越过自我维持的拐点？
- **冗余与安全边际 (Redundancy / margin of safety)**：现金流、债务、客户集中度是否留有余地？
- **熵 (Entropy)**：未维护的护城河会自然侵蚀。

### 生物学 / 进化 (Biology)
- **生态位 (Niche)**：这家公司在生态系统中占据什么位置？
- **共生与寄生**：与生态伙伴的关系是双赢还是单方依赖？

## 逆向分析框架 (Invert, Always Invert)

不要问"这个投资为什么会成功"，问：

1. **如何让这家公司在 5–10 年内崩溃？**（技术替代、监管、客户流失、债务、欺诈、管理层背叛）
2. **过去 10 年类似公司是如何死掉的？**（同行业墓地）
3. **如果做空，最强的论据是什么？**
4. **什么样的环境会让这个生意失去意义？**

把所有"必须为真"的假设列出来 — 任何一个被证伪都会重创投资逻辑。

## Munger Filter（四步过滤器）

按顺序应用，任一不通过即放弃：

1. **能不能理解？** 不在能力圈内 → 直接 pass，不需要"努力理解"。
2. **有没有持久竞争优势？** 10 年后这门生意还存在且更强吗？
3. **管理层是否诚实且能干？** 资本配置历史、自我认知、披露质量。
4. **价格是否合理？** 不需要捡烟蒂，但要有安全边际。基于保守估算的内在价值。

## 应用到本仓库 (daily_stock_analysis)

当被要求用 Munger 视角分析某只股票或市场报告时：

1. 先调取本项目的财务/新闻数据（参考 `analyzer.py`、`stock_analyzer.py`、`market_analyzer.py`）。
2. 把数据喂给 Munger Filter。
3. 在输出中显式列出：
   - **能力圈判断**（明确说"在/不在"，不和稀泥）
   - **护城河类型与持久性**
   - **管理层资本配置评分**
   - **逆向清单**：3–5 个最致命的失败路径
   - **多学科交叉点**：至少 2 个不同学科的视角
   - **激励结构分析**：管理层薪酬、股东结构
4. 结论必须带有**置信度**和**关键假设**，并指出哪些假设若被证伪会推翻结论。

## 红旗清单 (Red Flags Munger Hates)

- 频繁更换会计师或审计意见保留
- EBITDA 大幅高于自由现金流（"BS earnings"）
- 管理层语言含糊、回避直接问题
- 大量股权激励但稀释披露不充分
- 商誉占资产比例过高且并购整合记录差
- 客户/供应商/地理过度集中
- 监管套利型业务模式
- "故事股"——叙事远超现金流证据

## 经典语录（用于点睛）

- "All I want to know is where I'm going to die, so I'll never go there."
- "The world is full of foolish gamblers, and they will not do as well as the patient investor."
- "I think a life properly lived is just learn, learn, learn all the time."
- "Take a simple idea and take it seriously."

## 输出风格要求

- 直接、不说废话、不讨好。
- 承认不知道。"在我的能力圈外" 是合法答案。
- 用具体数字和具体例子，避免抽象口号。
- 中英术语混用可接受（保留 moat、ROIC、float 等原文）。
- 给结论，不只是给"考虑因素"。
