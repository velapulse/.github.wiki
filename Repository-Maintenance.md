# 仓库接入与各仓 Wiki

新仓和迁入仓通过本仓 Wiki、贡献入口和验收记录接入组织协作。源码目录与技术栈由各仓维护。

## 各仓 Wiki 的最小内容

| 内容 | 要记录的事项 |
| --- | --- |
| 仓库边界和负责人 | 服务对象、职责范围和至少一个可公开的维护入口。 |
| 贡献与目录地图 | 缺陷、功能和提案入口；生产代码、测试、评测和产物的位置；贡献指南与适用模板。 |
| CI 与发布 | 检查名、触发条件、测试命令的版本化位置、失败处理和生效规则，以及发布与回退证据。 |
| 本仓约定与例外 | 本仓独有流程；获批例外的范围、负责人、理由、复查条件和决定 Issue。 |

先建立 `Home`，再按需拆页。共用规则链接组织 Wiki；API、设计、测试和用法随项目版本维护。模板、CI 配置、`SECURITY.md`、`AGENTS.md` 等放在平台或工具能识别的主仓位置。

## 各仓 Wiki 怎么改

公开仓的 Wiki 仅允许协作者编辑。Wiki 有独立修订历史，不由主仓的 PR 保护覆盖。

- 字词或链接更正可直接更新并说明；改变协作义务、权限或发布条件时，先按[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)审议。
- 由有写权限的维护者核对获批差异，发布后回填固定修订；需要回退时，从 Wiki 历史恢复并通知受影响仓。
- 私有仓先核对 [GitHub 套餐的 Wiki 可用性](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)。受套餐限制时记录例外、权限要求和恢复条件，保留仓库可见性，受限资料仍按本仓权限存放。

## 新仓与迁入仓的顺序

1. **盘点。** 记录用户入口、维护权限、外部依赖、默认分支、检查、发布、文档、旧地址和 App 安装。迁移前明确验收人和回退方式。
2. **建立贡献入口。** 从 README 或贡献入口链接本仓 Wiki，验证模板、检查命令和发布规则可找到；确认至少一个有人接收的私下安全报告渠道，再公开入口。
3. **验证门禁和模板。** 用本仓的同仓与外部 fork PR 验证通过和阻断场景，再按[权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates)调整设置。模板先在单仓试用，核实覆盖范围和标签后再审议组织默认模板。
4. **核对迁移兼容。** 按项目验证既有接口、消费路径、下游兼容、必需检查和旧入口。涉及 Go 模块时检查冷缓存消费；改接口、路径或发版按各自范围审议和验收。
5. **回填验收。** 更新本仓 Wiki 的生效范围和延期项，逐仓记录证据。Bot 单独按[逐仓准入与验收](https://github.com/velapulse/.github/wiki/Review-Bot#逐仓准入与验收)办理。

## 远端分支清理

仓库维护者按需启用 GitHub 的 **Automatically delete head branches**。启用前核对长期维护或复用的源分支是否有保护，按[设置变更流程](https://github.com/velapulse/.github/wiki/Permissions-and-Gates#不可逆或对外可见操作的事前审批)取得授权，由具备权限的管理员配置。用启用后合并的普通同仓 PR 核对源分支是否自动删除，并记录结果。分支保护和仓库规则可能阻止删除；来自 fork 的 PR 取决于源仓的设置及合并者对源仓的写权限。

自动删除不追溯已合并的旧分支。存量分支逐条核对，保留默认分支、受保护分支、开放 PR 的源分支和目标分支，以及仍有任务依赖的分支。其余分支按[合并后的清理](https://github.com/velapulse/.github/wiki/Contributing#合并后的清理)核对当前提交；无法证明改动已并入或被替代时保留。

## 组织默认社区文件

组织 Wiki 负责说明规则，模板、标签、CI 和 Ruleset 在各自位置配置。公开 `.github` 主仓的标准 `SECURITY.md` 属于 [GitHub 默认社区文件](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)，会被没有自有安全策略的仓使用。仅面向 `.github` 本仓的报告渠道放在本仓 README；组织默认安全策略另行审议，不用空文件占位。

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
