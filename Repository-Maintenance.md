# 仓库维护与接入

**`v0.1` 候审稿，未生效。** 本页定义各仓如何接入组织治理和维护自己的 Wiki，不统一源码目录或技术栈。[返回组织 Wiki](https://github.com/velapulse/.github/wiki)

## 各仓 Wiki 的最小内容

| 内容 | 写到什么程度 |
| --- | --- |
| 仓库边界和负责人 | 项目服务谁、不负责什么；至少一个可联系的维护角色或入口。公开页面只留可公开联系信息。 |
| 贡献与目录地图 | 从哪报缺陷、提功能或出提案；生产代码、测试、评测和产物分布；链接贡献指南与模板。 |
| CI 和发布 | 主要检查名、触发条件、测试命令的版本化位置、失败处理和实际生效的规则；指向发布和回退证据。 |
| Bot 和例外 | 是否启用审查或打标、覆盖范围和人工责任；例外说明适用范围、负责人、理由与复核条件，链接决定 Issue。 |

起步用 `Home` 一页即可，入口多了再按任务拆页。**共用规则只链接组织 Wiki**；各仓保留与版本一同演进的 API、设计、测试与使用文档。模板、CI 配置、`SECURITY.md`、`AGENTS.md` 等仍放在平台或工具能识别的主仓位置。Wiki 写怎么用、是什么状态，不替代文件或设置。

公开仓的 Wiki 默认仅协作者可编辑，应保持此限制。更正字词、失效链接可直接更新并留说明；改变协作义务、权限或发布条件，先走[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)。Wiki 有独立修订历史，不能依赖主仓 PR 保护。由有 Wiki 写权限的维护者核对获准差异，发布后回填固定修订；发现问题从 Wiki 历史回退并通知受影响仓。

私有仓先核对 [GitHub 套餐的 Wiki 可用性](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)。不为启用 Wiki 而把私有仓改公开，也不把本仓受限信息写到组织公开 Wiki；如受套餐限制，先记录例外、权限要求和恢复到仓库 Wiki 的条件。

## 新仓与迁入仓的顺序

1. **盘点。** 记录现有用户入口、维护权限、对外依赖、默认分支、检查、发布、文档、旧地址和 App 安装。迁移已有仓前，确定各项验收人及回退方式。
2. **建立本仓入口。** 先写 Wiki 首页及本仓独有做法，再从 README 或贡献入口链接。验证参与者能找到模板、检查命令和现行发布规则；确认至少一条确实有人接收的私下安全报告渠道，再予以公布。
3. **验证再调整规则。** 用本仓样本验收同仓／fork 检查和失败反例，再决定新增哪些门禁。先试本地模板；只有核实适用范围、仓库覆盖和标签后，才单独评审组织默认模板。公开 `.github` 的 Wiki 页面不会自动下发模板、标签、CI 或 Ruleset。
4. **按项目验证兼容。** 迁入不等于改 API、改导入路径或发版。比如 Pulse 要独立核对旧 Go 模块地址的冷缓存消费、下游兼容、既有必需检查和站点链接。成功与否各按实测记账，不拿另一个仓的绿灯代替。
5. **逐仓复盘。** 更新各仓 Wiki 的生效状态，列出延期项。Bot 另走[逐仓准入与验收](https://github.com/velapulse/.github/wiki/Review-Bot)，不能因仓已迁入或 App 已安装就宣告上线。

## 批准与门禁执行

组织 Owner 负责组织权限、安装和恢复；本仓维护者负责组织本仓实施、准备证据和记录生效状态。**维护职责不等于 GitHub 设置权限；有设置权限也不等于已获治理批准。** 变更议题记录批准人和实际执行账号，两者可由同一人承担，但记录应分开。

| 设置 | 谁来执行 |
| --- | --- |
| 仓库 Ruleset 或经典分支保护 | 仓库 `Admin`，或具备 `edit repository rules` 权限的自定义角色持有人。仅有内置 `Maintain` 不够；由维护者找具备权限的人执行，不为一次操作扩大权限。见 [Ruleset 权限](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)和[经典分支保护权限](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)。 |
| 组织级 Ruleset | 先确认 GitHub 套餐支持。组织 Owner 执行；管理已有规则也可由持有 `Manage organization ref update rules and rulesets` 的授权账号执行。仓库 `Admin` 不自动拥有此权限。见[创建](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization)和[管理](https://docs.github.com/en/organizations/managing-organization-settings/managing-rulesets-for-repositories-in-your-organization)。 |

执行前先核对目标仓／分支上已经生效的组织和仓库规则，再按批准范围修改。配置启用后就可能拦截合并；尚无正反验证结果时，记为「已启用、待验收」，不结项。执行结果按[质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release)验收。跨仓排期确有需要时再启用 GitHub Project，避免同时维护两套任务状态。
