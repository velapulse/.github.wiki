# VelaPulse 组织治理

**v0 草案／待审 · 2026-12-05。** 已确定使用 GitHub 仓库 Wiki 维护治理。以下规则供维护者审核；发布草案不表示新增模板、门禁或 Bot 权限，也不覆盖各仓已生效的约定。

## 从哪里开始

| 我想做什么 | 阅读 |
| --- | --- |
| 报缺陷、提功能、提交或审查 PR | [贡献与协作](https://github.com/velapulse/.github/wiki/Contributing) |
| 决定设计、调整规则或申请例外 | [提案与决策](https://github.com/velapulse/.github/wiki/Proposals) |
| 加固 CI、验证门禁或批准发布 | [质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release) |
| 接入新仓、迁移旧仓、建立本仓 Wiki | [仓库维护](https://github.com/velapulse/.github/wiki/Repository-Maintenance) |
| 启用、验收或暂停审查与打标 | [自动初审与标签](https://github.com/velapulse/.github/wiki/Review-Bot) |

## 哪一份资料说了算

- **组织共用规则**在本 Wiki。组织主页、官网和仓库 README 可以给入口，不维护平行正文。
- **各仓的治理做法**在各仓自己的 Wiki：列出维护者、贡献入口、CI 检查、发布、Bot 和已批准的例外；共用规则链接回这里，不在每仓复制。
- **讨论、拍板与任务进度**留在 Issue；代码交付和证据留在 PR、检查及 Release。规则通过后更新对应 Wiki，并在 Issue 回填 Wiki 修订记录。
- **技术契约和实际行为**由对应仓的源码、配置、版本化技术文档以及 GitHub 生效设置决定。Wiki 不替代 CI、Ruleset、Issue／PR 模板、安全报告文件或 `AGENTS.md`。

## 怎么开始实施

先审阅组织规则；再按 [deep-code-review 首仓适配 #31](https://github.com/velapulse/deep-code-review/issues/31) 小批试行贡献入口、检查正反例与回退。试点结果单独记录后，才决定组织默认模板和其他仓的接入顺序。Pulse 的现有门禁保持不变；迁入需要另有迁移方案与验收。

维护者可以在 [组织治理仓的 Issues](https://github.com/velapulse/.github/issues) 讨论共用规则，具体仓的适配回各仓讨论。公开页面不放凭据、私人联系方式或未公开的安全报告。
