# 权限与门禁执行

组织 Owner 负责组织权限、App 安装和恢复；仓库维护者负责本仓实施、验收与记录。

## 批准与执行分开

变更 Issue 分别记录批准人和实际执行账号。按[提案与决策](https://github.com/velapulse/.github/wiki/Proposals#审议与裁决)确定批准层级。评审意见 `Approved` 不构成操作授权；需要审批的操作，由指定批准人在 Issue 明确授权给谁、影响哪些对象、可执行哪些步骤。

## 权限矩阵

执行前核对目标仓和分支上适用的组织、仓库规则及账号权限。

| 设置 | 执行权限 | 核对入口 |
| --- | --- | --- |
| 仓库 Ruleset 或经典分支保护 | 仓库 `Admin` 或具备 `edit repository rules` 的自定义角色；内置 `Maintain` 不具备此权限。 | 仓库 Settings → Rules；见 [Ruleset](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)与[分支保护](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)文档。 |
| 组织级 Ruleset | 先确认套餐支持。组织 Owner 执行；管理已有规则也可由具备 `Manage organization ref update rules and rulesets` 权限的账号执行。 | 组织 Settings；见[创建](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization)和[管理](https://docs.github.com/en/organizations/managing-organization-settings/managing-rulesets-for-repositories-in-your-organization)文档。 |
| 标签、Issue／PR 模板、Milestone | 具备该仓相应写权限的角色。 | 仓库实际权限；不确定时由仓库 `Admin` 核对。 |
| 组织成员、团队权限、App 安装范围 | 组织 Owner。 | 组织 Settings → People／Applications。 |
| 公开仓 Wiki 写权限 | 仅限协作者。 | 仓库 Settings → Features → Wikis。 |
| 线上服务配置与部署 | 具备对应环境权限的账号。 | 对应服务的部署和权限系统。 |

## 变更记录要写什么

每次设置变更在 Issue 记录：

1. 批准人账号、批准日期、批准结论和授权评论链接。
2. 实际执行账号和执行日期。
3. 变更前后对比、规则名、目标仓或分支和影响范围。
4. [正反验证证据](https://github.com/velapulse/.github/wiki/Home#六条底线)。
5. 未验证项及回退方式。

已经启用但未完成正反验证的门禁记为「已启用、待验收」，不结项。

## 不可逆或对外可见操作的事前审批

以下操作须先取得执行授权：

- 发布或上线：tag、Release、部署、官网更新。
- 删除不可重建的数据、已推送的历史、被依赖的分支或产物。清理自己的功能分支和可重建的过期构建产物属于日常维护。
- 变更组织或仓库设置：Ruleset、分支保护、标签、模板、可见性、成员权限。
- 调整 App 安装范围、Bot 准入仓或线上服务配置。

1. **准备方案。** 建立或关联 Issue，写清原因、影响范围、操作步骤、验证方式和回退方式。
2. **提交审核。** 转为 `In review`，由指定批准人本人在 Issue 点名给出执行授权。
3. **按范围执行。** 范围或步骤变更时先更新正文、重新取得授权；跨批准层级的变更另开组织议题。
4. **回填验收。** 核对实际影响并补齐变更记录；截图、差异和日志先脱敏再公开。

## 例外与回退

记录原因、适用仓与阶段、负责人、补偿措施、复查时点或退出条件、决定 Issue 链接。到期仍需要时重新审议。计划内或长期例外涉及上述操作时，按事前审批执行。

Wiki 回退保留可追溯修订；运行配置由具备对应权限的人另行恢复。

## 紧急恢复

线上或 CI 已阻断正常交付，且等待审批会造成持续损失时，可按事前记录的应急预授权先恢复。预授权须明确：

| 内容 | 要求 |
| --- | --- |
| 执行人 | 按动作类型授权。GitHub 操作由具备目标仓对应权限的人执行；生产操作核对实际环境权限。 |
| 临时动作 | 限于必要且可撤销的措施：回退到可用版本或配置、临时放宽门禁、暂停 Bot 写入、暂时关闭对外入口。删除数据、改写已推送历史、扩大 App 范围等仍走事前审批。 |
| 恢复条件与责任人 | 指明何时解除，以及由谁恢复原配置。达到期限后仍需保留的，按例外重新审议。 |

恢复后在 Issue 补齐批准人、实际操作及执行账号、验证方式和解除记录。

## 权限不够怎么办

单次操作由已有权限的人执行，在 Issue 记录实际账号。需要长期权限时走组织提案，明确范围、期限和回收条件。

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
