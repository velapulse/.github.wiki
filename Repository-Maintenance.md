# 仓库接入与各仓 Wiki

本页只回答：各仓自己的 Wiki 要写什么、新仓和迁入仓按什么顺序接入。组织共用规则在[组织 Wiki](https://github.com/velapulse/.github/wiki/Home)；谁批准、谁执行设置，见[权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates)。本页不统一源码目录或技术栈。[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)

## 各仓 Wiki 的最小内容

| 内容 | 写到什么程度 |
| --- | --- |
| 仓库边界和负责人 | 项目服务谁、不负责什么；至少一个可联系的维护角色或入口。公开页面只留可公开联系信息。 |
| 贡献与目录地图 | 从哪报缺陷、提功能或出提案；生产代码、测试、评测和产物分布；链接贡献指南与模板。 |
| CI 与发布 | 主要检查名、触发条件、测试命令的版本化位置、失败处理和实际生效的规则；指向发布和回退证据。 |
| 本仓约定与例外 | 本仓独有的流程（例如提交前由独立子 Agent 复核）、已批准的例外；例外说明适用范围、负责人、理由与复核条件，链接决定 Issue。 |

起步用 `Home` 一页即可，入口多了再按任务拆页。

**共用规则只链接组织 Wiki，不在每仓复制。** 各仓保留与版本一同演进的 API、设计、测试与使用文档。模板、CI 配置、`SECURITY.md`、`AGENTS.md` 等仍放在平台或工具能识别的主仓位置。Wiki 写怎么用、是什么状态，不替代文件或设置。

## 各仓 Wiki 怎么改

公开仓的 Wiki 默认仅协作者可编辑，应保持此限制。

- **更正字词、失效链接**：可直接更新并留一句说明。
- **改变协作义务、权限或发布条件**：先走[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)。
- **发布获准的差异**：由有 Wiki 写权限的维护者核对后发布，发布后回填固定修订。
- **发现问题**：从 Wiki 历史回退并通知受影响仓。

Wiki 有独立修订历史，**不能依赖主仓的 PR 保护**——改 Wiki 不会触发任何检查，所以更要靠「获准后才改」这条纪律。

私有仓先核对 [GitHub 套餐的 Wiki 可用性](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)。不为启用 Wiki 而把私有仓改公开，也不把本仓受限信息写到组织公开 Wiki；如受套餐限制，先记录例外、权限要求和恢复到仓库 Wiki 的条件。

## 新仓与迁入仓的顺序

1. **盘点。** 记录现有用户入口、维护权限、对外依赖、默认分支、检查、发布、文档、旧地址和 App 安装。迁移已有仓前，确定各项验收人及回退方式。
2. **建立本仓入口。** 先写 Wiki 首页及本仓独有做法，再从 README 或贡献入口链接。验证参与者能找到模板、检查命令和现行发布规则；确认至少一条确实有人接收的私下安全报告渠道，再予以公布。
3. **验证再调整规则。** 用本仓样本验收同仓／fork 检查和失败反例，再决定新增哪些门禁。先试本地模板；只有核实适用范围、仓库覆盖和标签后，才单独评审组织默认模板。**公开 `.github` 的 Wiki 页面不会自动下发模板、标签、CI 或 Ruleset。** 但其主仓中的标准 `SECURITY.md` 属于 [GitHub 默认社区文件](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)，没有自有安全策略的仓会继承。仅在 `.github` 做试点时，不创建该默认文件，也不用空文件占位；本仓可在 README 链接已验证的私下报告入口。
4. **按项目验证兼容。** 迁入不等于改 API、改导入路径或发版。比如 Pulse 要独立核对旧 Go 模块地址的冷缓存消费、下游兼容、既有必需检查和站点链接。成功与否各按实测记账，不拿另一个仓的绿灯代替。
5. **逐仓复盘。** 更新各仓 Wiki 的生效状态，列出延期项。Bot 另走[逐仓准入与验收](https://github.com/velapulse/.github/wiki/Review-Bot)，不能因仓已迁入或 App 已安装就宣告上线。

## 接入时最容易搞错的三件事

| 误判 | 实际 |
| --- | --- |
| 「组织 Wiki 写了，所以这个仓已经这样了」 | 组织页只写应该怎样；各仓是否生效要看该仓设置与实测 |
| 「仓已经迁进来了，Bot 也装了，所以上线了」 | 安装范围不等于业务启用；Bot 另走逐仓准入与验收 |
| 「另一个仓的检查绿了，这个仓应该也没问题」 | 各仓按自己的样本验收，不互相代替 |

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
