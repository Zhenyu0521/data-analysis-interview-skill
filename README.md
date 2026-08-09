# Data Analysis Interview Skill

一个用于数据分析面试与业务分析答题的 Codex Skill。

这个 skill 会先判断用户问题属于哪一类数据分析问题，再给出分析思路，最后落到具体执行步骤。它适合用于准备 DA/BA/Product Analyst 面试，也可以作为业务分析问题的初步拆解框架。

## 能力范围

当前覆盖 4 类高频数据分析问题，并额外内置一份经典面试题案例库。

1. **指标体系搭建**
   - 如何设计核心指标体系
   - 如何搭建业务看板
   - 如何衡量一个产品、业务模块或功能是否健康

2. **异动排查**
   - DAU、GMV、CTR、转化率等指标下降如何定位原因
   - 如何做分子分母拆解、漏斗拆解、贡献度分析和维度下钻

3. **业务优化**
   - 如何提升评论率、投稿率、活跃度、留存率、GMV 等指标
   - 如何从用户行为路径、业务逻辑、用户分层等角度提出优化策略

4. **AB 实验**
   - 如何设计实验验证策略是否有效
   - 如何解释 p-value、MDE、样本量、实验周期、多重检验等问题

5. **经典面试题案例库**
   - 小红书评论功能如何评估
   - 抖音电商指标体系如何搭建
   - 小红书半年投稿天花板如何测算
   - 抖音国内电商 GMV 下降如何归因
   - AB 实验结果不显著怎么办
   - 如何让腰尾作者成长为中部甚至中高部作者

此外，skill 现在会识别 **费米估算 / 规模测算** 类问题，例如投稿天花板、内容供给规模、市场规模等，并优先使用经典案例库中的拆解方式。

## 路由逻辑

这个 skill 会先判断问题类型，再决定读取哪份 reference：

| 问题类型 | 典型问题 | 参考文件 |
|---|---|---|
| 指标体系搭建 | 怎么搭指标体系、核心指标有哪些、看板怎么设计 | `references/indicator-system-interview.md` |
| 异动排查 | 指标下降、GMV 下滑、CTR 波动、怎么定位原因 | `references/anomaly-diagnosis-interview.md` |
| 业务优化 | 怎么提升、怎么优化、怎么增长、活跃度不好怎么办 | `references/business-optimization-interview.md` |
| AB 实验 | 怎么验证策略有效、实验怎么设计、p-value、显著性 | `references/ab-testing-interview.md` |
| 经典题案例 | 小红书评论功能、抖音电商、投稿天花板、腰尾作者成长 | `references/classic-interview-cases.md` |

如果问题命中经典题，会优先读取 `classic-interview-cases.md`，再视情况联动对应的通用方法论 reference。

## 回答结构

默认回答会遵循三段式：

```markdown
问题分类
这是哪一类问题，以及为什么。

分析思路
用什么框架拆解这个问题。

具体执行
具体看哪些指标、做哪些拆解、按哪些维度下钻、如何验证。
```

对于面试场景，还会补充一段可直接复述的「面试表达」。

## 目录结构

```text
data-analysis-interview/
├── SKILL.md
└── references/
    ├── indicator-system-interview.md
    ├── anomaly-diagnosis-interview.md
    ├── business-optimization-interview.md
    ├── ab-testing-interview.md
    └── classic-interview-cases.md
```

## 安装方式

### 方式一：使用 git clone

在终端运行：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/Zhenyu0521/data-analysis-interview-skill.git ~/.codex/skills/data-analysis-interview
```

然后重启 Codex，或新开一个 Codex thread。

### 方式二：手动下载

1. 打开仓库页面：
   <https://github.com/Zhenyu0521/data-analysis-interview-skill>

2. 点击 `Code` -> `Download ZIP`

3. 解压后，将文件夹放到：

```text
~/.codex/skills/data-analysis-interview
```

最终目录中应包含：

```text
~/.codex/skills/data-analysis-interview/SKILL.md
~/.codex/skills/data-analysis-interview/references/
```

4. 重启 Codex，或新开一个 Codex thread。

## 使用示例

安装后，可以直接问：

```text
如果我想给美团外卖建设一套指标体系，该怎么办？
```

```text
假如用户的下单转化率持续两周下降，你会怎么分析原因？
```

```text
如何提升小红书评论率？
```

```text
如果一个新策略实验一周后已经显著，是否可以提前停止？
```

```text
如何评估小红书评论功能的好坏？
```

```text
抖音国内电商 GMV 下降，该怎么分析？
```

```text
如何测算小红书半年内的投稿天花板？
```

```text
AB 实验结果不显著怎么办？
```

```text
如何让腰尾作者成长为中部甚至中高部作者？
```

## 更新方式

如果已经安装过旧版本，可以在本地 skill 目录中拉取更新：

```bash
cd ~/.codex/skills/data-analysis-interview
git pull
```

然后重启 Codex，或新开一个 Codex thread。

## 说明

这个 skill 目前更偏数据分析面试与分析框架训练。它已经能处理部分真实业务分析的初步拆解，但如果要直接用于业务交付，例如设计 BI 看板、定义字段口径、产出数据源需求和监控规则，建议在现有基础上继续扩展「业务交付模式」。
