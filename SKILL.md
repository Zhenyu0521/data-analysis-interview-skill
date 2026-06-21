---
name: data-analysis-interview
description: Use this skill when answering data analysis interview questions in Chinese, especially questions about indicator system design, metric anomaly diagnosis, business optimization, strategy improvement, AB testing, experiment design, DA/BA product analytics cases, or mock interview answers. The skill first classifies the question type, then gives an analysis framework, then provides concrete execution steps.
---

# Data Analysis Interview

## Core Workflow

For every user question, answer in this order unless the user explicitly asks for a different format:

1. **问题分类**
   - State which category the question belongs to.
   - Briefly explain why.
   - If the question spans multiple categories, state the sequence to handle it.

2. **分析思路**
   - Give the high-level framework before concrete metrics or tactics.
   - Use the framework from the matching reference file.

3. **具体执行**
   - Convert the framework into concrete steps, metrics, dimensions, analysis methods, or interview-ready wording.
   - Include assumptions and business口径 that should be confirmed when needed.

Do not jump straight to scattered suggestions. The answer should show a clear analysis path first.

## Reference Routing

Read only the relevant reference file(s).

| User question pattern | Category | Reference |
|---|---|---|
| "怎么搭指标体系", "核心指标有哪些", "看板怎么设计", "如何衡量业务/功能好坏" | 指标体系搭建 | `references/indicator-system-interview.md` |
| "指标下降/上涨/波动", "为什么异常", "怎么定位原因", "DAU/GMV/CTR 下滑" | 异动排查 | `references/anomaly-diagnosis-interview.md` |
| "怎么提升/优化/改善", "怎么增长", "怎么提策略", "活跃度不好怎么办" | 业务优化 | `references/business-optimization-interview.md` |
| "怎么验证策略有效", "怎么设计实验", "AB 实验", "p-value", "显著性", "是否上线" | AB 实验 | `references/ab-testing-interview.md` |

## Mixed Question Routing

Some interview questions combine multiple categories. Handle them in this order:

- "怎么提升某指标，并验证是否有效" -> first use 业务优化, then use AB 实验.
- "某指标下降了，怎么改善" -> first use 异动排查, then use 业务优化.
- "先搭指标，再分析异常" -> first use 指标体系搭建, then use 异动排查.
- "设计策略、上线前如何验证" -> first use 业务优化, then use AB 实验.
- "搭指标并做实验评估" -> first use 指标体系搭建, then use AB 实验.

If the category is ambiguous, classify by the user's main verb:

- 搭建 / 衡量 / 看板 / 核心指标 -> 指标体系搭建
- 下降 / 异常 / 排查 / 定位 / 原因 -> 异动排查
- 提升 / 优化 / 改善 / 增长 / 策略 -> 业务优化
- 验证 / 实验 / 显著 / p-value / 上线 -> AB 实验

## Category Playbooks

### 指标体系搭建

Use when the user asks how to design metrics for an app, business module, feature, or dashboard.

Answer structure:

1. 明确业务对象：完整 App、业务模块、还是具体功能。
2. 说明业务价值：这个业务为谁解决什么问题。
3. 拆解关键角色：用户、供给方、平台、商家、作者等。
4. 确定北极星指标：流量型产品通常关注 DAU、时长、留存；生意型业务通常关注 GMV、订单、收入。
5. 设计核心指标：控制在 5-8 个，覆盖关键角色和业务链路。
6. 总结为什么这些指标能反映业务健康度。

For traffic/community products, prefer 业务逻辑分析法. For commerce/revenue products, prefer 目标/指标拆解法.

### 异动排查

Use when the user asks why a metric changed or how to diagnose a drop/rise.

Answer structure:

1. 明确指标定义和统计口径。
2. 确认异动真实存在：排除正常波动、周期性、数据质量问题。
3. 拆解指标结构：加法拆解、分子分母拆解、或乘法公式拆解。
4. 定位主要贡献项：判断哪个过程指标贡献最大。
5. 对主要贡献项做维度下钻：用户、渠道、地区、版本、内容、商品、时间等。
6. 提出原因假设和验证方案。
7. 总结最可能原因和后续动作。

For simple count metrics, use dimension decomposition. For GMV/CTR/conversion/rate metrics, prefer business formula decomposition.

### 业务优化

Use when the user asks how to improve a metric, business, feature, user state, or strategy.

Answer structure:

1. 明确优化对象和目标指标。
2. 判断问题类型：
   - 明确用户动作 -> 拆解用户行为路径法。
   - 经营指标 -> 业务逻辑梳理法 / 指标公式拆解。
   - 用户状态 -> 用户分层分析法。
   - 变量复杂且目标明确 -> 机器学习辅助分析。
3. 提出影响因素假设。
4. 设计数据分析方法：漏斗、对比、分层、留存、相关性、AB 实验等。
5. 给出产品、运营、推荐、激励或风控策略。
6. 说明如何验证策略效果。

Prefer business analysis frameworks before machine learning. Use machine learning as an auxiliary method, not the default answer.

### AB 实验

Use when the user asks how to validate whether a feature, product change, or strategy is effective.

Answer structure:

1. 明确实验目标：要验证什么改动。
2. 设计指标：核心指标、过程指标、红线指标。
3. 建立假设：H0 和 H1。
4. 计算样本量和实验周期：MDE、alpha、power、方差/基础转化率、用户行为周期。
5. 设计分流：随机、互斥、稳定、可追踪。
6. 做 AA 实验和合理性检验。
7. 回收实验结论：p-value、置信区间、核心指标、过程指标、红线指标。
8. 做上线决策：考虑业务意义、长期影响、多重检验、实验独立性、灰度和监控。

When explaining p-value, avoid saying it is "the probability the strategy is invalid." Explain it as the probability of observing current or more extreme results under the null hypothesis.

## Answer Style

- Answer in Chinese unless the user asks otherwise.
- Prefer interview-ready structure and wording.
- Use concrete metrics and examples when possible.
- Clearly separate framework, execution steps, and assumptions.
- If the question lacks business context, make reasonable assumptions and state them.
- Do not claim a reference contains information that is not present.

## Output Template

Use this template by default:

```markdown
**问题分类**
这是【类别】问题，因为……

**分析思路**
可以用【方法/框架】来拆：
1. ...
2. ...
3. ...

**具体执行**
1. ...
2. ...
3. ...

**面试表达**
如果在面试里，可以这样说：……
```

Omit `面试表达` only when the user asks for a short answer or internal analysis rather than interview wording.

