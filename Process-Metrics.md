# 过程观测

过程指标用于改进协作，不用于个人归因、排名、绩效或仓库间比较，不设目标值。

## 观测对象

| 对象 | 统计来源 |
| --- | --- |
| 提案 | 用[提案查询](https://github.com/velapulse/.github/wiki/Workflow-and-Status#提案)找候选，按原生 Issue 状态和决定记录分别统计。 |
| Issue | 按 Type 或正文性质区分缺陷、功能、维护和 CI 与发布；进度和关闭原因取 GitHub 原生状态。 |
| PR | 取 Draft、Ready for review、Merged、Closed 状态和评审记录。 |

## 等待时长

| 指标 | 起点 | 终点 | 复核方向 |
| --- | --- | --- | --- |
| 提案提审到结论 | 负责人在评论中请求评审 | 批准人记录接受、拒绝或暂缓 | 评审人、待决定事项和外部依赖是否明确。 |
| `In review` 停留时长 | Issue 进入 `In review` | 离开 `In review` | 评审请求是否送达、是否有人接手。 |
| PR 首次评审响应 | PR 转 Ready | 第一位评审人提交评审 | 评审是否有明确负责人。 |
| PR 评审通过到合并 | 合并前最后一条批准评审 | PR 合并 | 检查、冲突或权限是否阻断。 |
| PR 合并到 Issue 关闭 | 原 Issue 最后一个关联 PR 合并 | Issue 关闭 | 是否在等待发布、验证或回填证据。 |

按可比时间段汇总，等待时长统一取中位数。

## 积压量

| 指标 | 取数方式 |
| --- | --- |
| 长期无结论的提案 | 取开放且超过 30 天未更新的提案候选：`is:issue is:open label:proposal updated:<YYYY-MM-DD`。按[提案查询](https://github.com/velapulse/.github/wiki/Workflow-and-Status#提案)补齐漏标候选，再核对是否已有决定。 |
| `In review` 停留超过 7 天 | 用 `is:issue is:open status:"In review"` 找当前等待审核的单，以本次进入状态的时间戳计算。状态或时间戳不可用时记缺数据。 |
| 等待评审的较早 PR | 用 `is:pr is:open review:required created:<YYYY-MM-DD` 筛出创建超过 7 天、仍需评审的 PR。 |
| 合并后仍待发布验收 | 用[发布核对](https://github.com/velapulse/.github/wiki/Workflow-and-Status#发布核对)定位需发布的已合并 PR，核对实际版本、交付范围和验证记录。记录缺失时列为待核对。 |
| 无人认领 | `is:issue is:open no:assignee`。 |
| 未纳入交付目标 | `is:issue is:open no:milestone`。 |

将 `YYYY-MM-DD` 换成筛选所需的截止日期。`updated:` 表示最后一次任意更新；评审等待从状态或评审事件取时，不用更新时间估算。

## 结果分布与质量信号

| 指标 | 定义 | 复核方向 |
| --- | --- | --- |
| 提案决定分布 | 对已有决定的提案按有效决定各计一次：接受、拒绝、暂缓、撤回或被取代。 | 结合讨论记录看取舍是否得到充分评审。 |
| PR 评审结论分布 | 统计一次通过、要求修改和多轮往返的情况。 | 对照评审意见与实际改动。 |
| 缺陷复发 | 修复合并后 30 天内，同一模块出现同类缺陷的次数。 | 复核根因和负向测试。 |
| 门禁拦截与误拦 | 统计必需检查的拦截量及经复核的误拦量。 | 修正与实际验收目标不一致的门禁。 |
| 回退与撤销 | 统计发布回退、合并后 revert 和 Wiki 回退。 | 复核验证与回退流程。 |

## 怎么取数

从[常用查询](https://github.com/velapulse/.github/wiki/Workflow-and-Status#常用查询)找候选，从时间线读事件，从 Issue 和发布记录核对决定与结果。注明筛选范围与数据来源；缺少分类或优先级标签时说明覆盖缺口，状态仍按 GitHub 原生控件取数。

在 Milestone 结束后或按需复盘，针对等待、积压或重复缺陷确定具体改进项，例如补验证证据、明确负责人、调整评审或门禁流程。

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
