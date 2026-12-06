# 权限与门禁执行

**`v0.2` 候审稿，未生效。** 本页是基础层：定义谁批准、谁执行、权限不够怎么办、不可逆操作怎么审批、例外怎么记。某个仓当前实际生效了哪些规则，要去 GitHub 设置里看，本页不替代它。[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)

## 批准与执行分开

组织 Owner 负责组织权限、安装和恢复；本仓维护者负责组织本仓实施、准备证据和记录生效状态。

**维护职责不等于 GitHub 设置权限；有设置权限也不等于已获治理批准。** 变更议题要分别记录批准人账号和实际执行账号，两者可以由同一个人承担，但记录必须分开写——这样事后能分清「谁决定这么做」和「谁动了设置」。

## 权限矩阵

执行前先核对目标仓／分支上已经生效的组织和仓库规则，再按批准范围修改。**不要凭角色名推断权限，下表最后一列给出了确认方式。**

| 要改的设置 | 谁来执行 | 怎么确认 |
| --- | --- | --- |
| 仓库 Ruleset 或经典分支保护 | 仓库 `Admin`，或具备 `edit repository rules` 权限的自定义角色持有人。**仅有内置 `Maintain` 不够**；由维护者找具备权限的人执行，不为一次操作扩大权限。 | 见 [Ruleset 权限](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)与[经典分支保护权限](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)；以该仓 Settings → Rules 实际显示为准。 |
| 组织级 Ruleset | 先确认 GitHub 套餐支持。组织 Owner 执行；管理已有规则也可由持有 `Manage organization ref update rules and rulesets` 的授权账号执行。**仓库 `Admin` 不自动拥有此权限。** | 见[创建](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization)与[管理](https://docs.github.com/en/organizations/managing-organization-settings/managing-rulesets-for-repositories-in-your-organization)。 |
| 仓库标签、Issue／PR 模板、Milestone | 具备该仓相应写权限的角色 | 以该仓实际成员权限为准；不确定时由仓库 `Admin` 核对。 |
| 组织成员、团队权限、App 安装范围 | 组织 Owner | 组织 Settings → People／Applications。 |
| 公开仓 Wiki 写权限 | 默认仅协作者可编辑，应保持此限制 | 仓库 Settings → Features → Wikis。 |
| 线上服务配置与部署 | 具备该环境权限的人 | 按该服务的部署方式确认；本 Wiki 不记录凭据。 |

## 变更记录要写什么

每一次设置变更，在议题里留下五项：

1. **批准人账号与批准日期**，链接到批准结论所在评论。
2. **实际执行账号与执行日期。**
3. **改了什么**：规则名、目标分支或目标仓、生效范围。
4. **验证证据**：按底线 4 做的正反验证链接。
5. **未验项与回退方式**：哪些还没验、怎么撤。

配置启用后就可能拦截合并；尚无正反验证结果时，记为「已启用、待验收」，不结项。

## 不可逆或对外可见操作的事前审批

有些操作一旦执行就很难收回，或者会立刻对外可见。这类操作**先审后做**，不能先做再补记录。

算作此类操作的：

- 发布或上线（tag、Release、部署、官网更新）。
- 删除不可重建的东西：已发布的数据、已推送的历史、他人依赖的分支或产物。清理自己的功能分支、过期构建产物这类可重建的日常清理不需要审批。
- 改 GitHub 组织或仓库设置：Ruleset、分支保护、标签、模板、可见性、成员权限。
- 扩大或缩小 App 安装范围、调整 Bot 准入仓。
- 改线上服务配置。

**把敏感信息带到公开页面不属于可审批的操作**，按底线 6 直接不做：先脱敏，没有「批准后可以贴」这一档。

流程：

1. **执行前建或关联 Issue**，正文写清：原因、影响范围、执行步骤、验证方式、回退方式。
2. **需要审核的转为 `In review`。**
3. **审核人须亲自在该 Issue 评论 `Approved`，执行人才能开始操作。** 口头同意、点赞、他人转述都不算。
4. **步骤或范围有变化时，更新正文并重新请审核人确认。** 不要按原批准执行已经变了的操作。
5. **执行后回填实际结果**：实际改了什么、影响多少、前后对比、生效证据。
6. **证据先脱敏**：截图、diff、查询结果、日志里含凭据、用户或客户数据的部分先处理掉再贴。

## 例外与回退

例外记录六项：**原因、适用仓与阶段、负责人、补偿措施、复查时点或退出条件、决定 Issue 链接**。

- 到期仍需要时重新审议，不默认续期。
- 紧急恢复后补齐批准、操作及解除记录；紧急恢复不能把临时绕过变成日常流程。
- Wiki 回退使用可追溯的修订；若运行配置已改，另由具备权限的执行人回退，不能只改文字。
- 涉及不可逆或对外可见操作的例外，仍走上面的事前审批。

## 紧急恢复

出问题时先恢复，再补记录。恢复后补齐四项：批准人、实际操作、验证方式、解除方式。

**紧急恢复不能把临时绕过变成日常流程。** 临时放宽的规则要有解除时点；到期仍在用，按例外重新审议。

## 权限不够怎么办

- **找具备权限的人执行**，在议题里记录执行账号。不要为了做一次操作给自己或他人扩大权限。
- **有权限也不跳过批准。** 能改设置不等于可以自行决定改。
- **确实需要长期权限时**，按组织提案流程申请，写清范围、期限和回收条件。

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
