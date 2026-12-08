# VelaPulse 组织治理规范

本 Wiki 定义 VelaPulse 各仓共用的协作规则，涵盖提案、贡献、评审、发布和仓库维护。各仓在自己的 Wiki 记录项目约定和获批例外。每条共用规则在归属页定义，其他页面链接引用。

## 从哪里开始

| 层级 | 页面 | 适用场景 |
| --- | --- | --- |
| 基础 | [流程与状态](https://github.com/velapulse/.github/wiki/Workflow-and-Status) | 推进提案、Issue 和 PR，选择关闭原因，查询待办。 |
| 基础 | [权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates) | 确定批准人和执行人，变更设置、处理例外与恢复。 |
| 规则 | [提案与决策](https://github.com/velapulse/.github/wiki/Proposals) | 提出设计或规则变更，组织评审并记录决定。 |
| 规则 | [贡献与交付](https://github.com/velapulse/.github/wiki/Contributing) | 报告缺陷、提出功能、准备 PR 或请求评审。 |
| 规则 | [质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release) | 验证 CI 门禁、规划 Milestone、验收发布。 |
| 规则 | [审查与打标](https://github.com/velapulse/.github/wiki/Review-Bot) | 按仓启用、验收或暂停自动审查与分类。 |
| 场景 | [仓库接入与各仓 Wiki](https://github.com/velapulse/.github/wiki/Repository-Maintenance) | 接入或迁移仓库、组织本仓 Wiki 与贡献入口。 |
| 场景 | [过程观测](https://github.com/velapulse/.github/wiki/Process-Metrics) | 查看等待时长、积压和质量信号。 |

## 规则与记录

| 内容 | 查阅位置 |
| --- | --- |
| 组织共用规则 | 本 Wiki；实质变更按[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)审议，由有 Wiki 写权限的维护者发布。 |
| 单仓约定与获批例外 | 本仓 Wiki；例外链接到批准记录。 |
| 讨论、决定和任务进度 | Issue；批准、生效日期和固定修订随决定记录归档。 |
| 交付与发布证据 | PR、检查记录、Release 和部署验收记录。 |
| 技术契约与生效设置 | 对应仓的源码、版本化文档、配置和 GitHub 设置。 |
| 公开入口 | 组织主页、官网和仓库 README 各自维护入口，链接到规则或技术文档。 |

项目工程事项在责任仓跟踪，跨仓协作关联各仓 Issue。需要组织裁决的事项按[审议与裁决](https://github.com/velapulse/.github/wiki/Proposals#审议与裁决)提交至[组织治理仓的 Issues](https://github.com/velapulse/.github/issues)。

## 六条底线

1. **批准与执行分开。** 指定批准人作出治理决定；具备相应权限的账号按授权执行。两项职责可由同一人承担，分别留痕。
2. **决定绑定版本。** 批准指向审议的固定修订或固定差异。实质条文变更重新审议。
3. **批准由本人明确记录。** 以指定批准人在 Issue 留下的结论为准；评审意见、投票、点赞、他人转述或关闭议题不代替批准。
4. **以实测作为验收依据。** 门禁用真实 PR 的通过和拦截样本验证，发布对应实际 tag、Release 或线上产物。证据按三段记录：**要验证的行为 → 命令、平台和结果 → 未验证项**。未运行的检查写明「未验证」；评论数量、覆盖率和模型分数不替代验收。
5. **合并、发布和生效分别确认。** 合并表示进入主线。需要发布或上线的工作，验证完成后再关闭 Issue。
6. **公开材料先脱敏。** 凭据、私人联系方式、未公开的安全报告，以及包含用户或客户数据的截图、日志和差异，不进入公开页面。
