# VelaPulse 组织治理规范

> **本页回答六件事**：现在处于什么阶段；目录怎么分层、谁被谁引用；我要做的事该读哪一页；同一件事有多份资料时哪一份说了算；跨页共用的底线；获准之后从哪里开始实施。
> 跨页共用的底线只在本页写一次，各页引用、不重复定义。各仓自己的做法留在各仓 Wiki，不写进组织页。

## 当前状态（会变，不是规则）

这一栏记录「现在处于什么阶段」，随审议推进而改。规则本身在下面各页。

| 项目 | 当前记录 |
| --- | --- |
| 版本 | `v0.2`。提交审议的固定修订见下方议题记录。 |
| 生效状态 | 尚未完成绑定固定修订的批准与生效记录；现行协作仍按各仓已有约定、门禁与权限执行。 |
| 审议入口 | [组织治理提案 #1](https://github.com/velapulse/.github/issues/1)。`v0.1`（Wiki 修订 `f83e1ba`）的审议范围不变；`v0.2` 的审议从该议题的评论起算，结论同样要绑定固定修订。**`v0.2` 每一版的固定修订与固定差异都记在该议题的版本评论里，最新一条即当前候审稿。** |
| 怎么进正式审议 | **日常导航看最新版；正式审议从议题里的固定页面清单或固定差异进入。** 固定修订页（`…/wiki/<页>/<SHA>`）里的导航链接会跳回最新页面，读条文时以固定修订页的正文为准。固定差异的写法是 `https://github.com/velapulse/.github/wiki/_compare/f83e1bab6e4b017024e30821d8e5b8854ada56d4...<被审议的固定修订>`，把后者换成议题版本评论里记的 SHA（该形式已实测可访问）。 |
| 本轮批准人 | 组织 Owner [@Luo-root](https://github.com/Luo-root)，须由其本人在议题中留下明确结论。建单、发布候审稿、他人赞同或关闭议题都不代替批准。 |
| 适用边界 | 拟作为 `velapulse` 各仓的共用协作规范。本次只发布文本供审议：不迁仓、不下发模板、不创建标签、不改任何 Ruleset、CI 或 Bot 配置。 |

## 目录分三层

页面按「被谁依赖」分层。**同一条规则只在它的归属页定义一次**，别的页链接过去、不复制正文；导航与入口可以互链，跨层引用也允许。判断标准是「这条规则该由谁维护」，不是「链接指向哪一层」。

归属这样分：状态与转移条件写在[流程与状态](https://github.com/velapulse/.github/wiki/Workflow-and-Status)，批准与执行授权写在[权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates)，提案格式与裁决写在[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)，送审操作与 Type／标签选法写在[贡献与交付](https://github.com/velapulse/.github/wiki/Contributing)，验收证据写在[质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release)。**不再单开标签规范页**——标签规则就在《贡献与交付》的开单入口。

| 层 | 页 | 这一层负责 |
| --- | --- | --- |
| 基础层 | Home（本页）、[流程与状态](https://github.com/velapulse/.github/wiki/Workflow-and-Status)、[权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates) | 定义所有页共用的东西：原则、状态、权限与例外。被其他页引用。 |
| 规则层 | [提案与决策](https://github.com/velapulse/.github/wiki/Proposals)、[贡献与交付](https://github.com/velapulse/.github/wiki/Contributing)、[质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release)、[审查与打标](https://github.com/velapulse/.github/wiki/Review-Bot) | 每一类工作怎么做的具体规则。引用基础层，同层之间可以互链。 |
| 场景层 | [仓库接入与各仓 Wiki](https://github.com/velapulse/.github/wiki/Repository-Maintenance)、[过程观测](https://github.com/velapulse/.github/wiki/Process-Metrics) | 特定场景怎么套用上面的规则。引用规则层与基础层。 |

## 从哪里开始

| 我要做的事 | 读这一页 | 这一页不回答 |
| --- | --- | --- |
| 搞清一个 Issue／PR／提案现在该是什么状态、什么时候能关、怎么查出待办 | [流程与状态](https://github.com/velapulse/.github/wiki/Workflow-and-Status) | 某个仓具体的检查名和命令 |
| 查谁批准、谁执行、权限不够怎么办、例外怎么记 | [权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates) | 某个仓当前实际生效了哪些规则 |
| 决定设计、调整规则 | [提案与决策](https://github.com/velapulse/.github/wiki/Proposals) | 提案通过后怎么排期、怎么实现 |
| 报缺陷、提功能、提交或审查 PR | [贡献与交付](https://github.com/velapulse/.github/wiki/Contributing) | 什么算验证过、什么时候能发布 |
| 加固 CI、验证门禁、批准发布、规划 Milestone | [质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release) | 谁有权限去改这些设置 |
| 启用、验收或暂停审查与打标 | [审查与打标](https://github.com/velapulse/.github/wiki/Review-Bot) | Bot 的部署、密钥与运维细节 |
| 接入新仓、迁移旧仓、写各仓自己的 Wiki | [仓库接入与各仓 Wiki](https://github.com/velapulse/.github/wiki/Repository-Maintenance) | 组织共用规则本身 |
| 看流程哪里卡住、哪里积压 | [过程观测](https://github.com/velapulse/.github/wiki/Process-Metrics) | 某个人或某个仓的绩效 |

## 哪一份资料说了算

| 资料类型 | 权威位置 | 谁能改 | 改完怎么留痕 |
| --- | --- | --- | --- |
| 组织共用规则 | 本 Wiki | 有 Wiki 写权限的维护者，须先按[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)获准 | 议题记录结论、批准人、日期与固定 Wiki 修订 |
| 各仓做法与已批准的例外 | 各仓自己的 Wiki | 该仓维护者 | 该仓议题记录；例外链接回决定议题 |
| 讨论、批准与任务进度 | Issue | 参与者按议题权限 | 批准人亲自评论结论；正文回填结论与原评论链接 |
| 代码交付与证据 | PR、检查、Release | 提交者与评审人 | PR 正文与检查记录；不用评论数量代替验收 |
| 技术契约与实际行为 | 对应仓的源码、配置、版本化技术文档、GitHub 生效设置 | 该仓维护者与有权限的执行人 | 按[权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates)记录执行账号 |
| 公开入口（组织主页、官网、README） | 各自仓库 | 各自维护者 | 只给入口，不维护平行正文 |

**Wiki 不替代设置。** 本 Wiki 写「应该怎样」，不构成任何设置已生效的证据。CI、Ruleset、Issue／PR 模板、`SECURITY.md`、`AGENTS.md` 仍放在平台或工具能识别的主仓位置；是否真的拦截、是否真的必需，以 GitHub 生效设置和真实 PR 的正反验证为准。

## 六条底线

这六条在多页被引用，只在这里定义一次。

1. **批准与执行分开。** 治理批准由议题中点名的批准人给出；实际设置由具备对应 GitHub 权限的账号执行。两者可以是同一个人，但记录必须分开写。
2. **决定绑定版本。** 批准指向一个固定的候审修订，不是「当前首页」。实质条文改动要重新审议，不得用新的 Wiki HEAD 代替被批准的版本。
3. **沉默不等于批准。** 投票、点赞、关闭议题、他人代为表态都不构成批准；批准人须亲自留下可复核的结论。
4. **证据先于结论。** 「应该被拦截」要用真实 PR 的正反样本验证；「已发布」要指向实际 tag、Release 或线上产物。写「必需」不等于已阻断。
   证据一律写成三段：**要守住的行为 → 命令、平台和结果 → 未验证项**。缺一段不算验证过；不把未运行的检查写成通过；不用评论数量、覆盖率数字或模型分数代替验收。
5. **合并不等于发布，发布不等于生效。** 合并只证明变更进入主线；需要发布或上线的事项，在验证完成前不关闭 Issue。
6. **公开页面不放敏感信息。** 凭据、私人联系方式、未公开的安全报告，以及含用户或客户数据的截图、日志、diff，都不进公开页面；引用证据前先脱敏。

## 怎么开始实施

先在 [组织治理提案 #1](https://github.com/velapulse/.github/issues/1) 审议固定修订；获准后本轮只在 `velapulse/.github` 做治理试点，按批准范围分步验证贡献入口和拟调整的设置；设置变更另需执行授权。[deep-code-review #31](https://github.com/velapulse/deep-code-review/issues/31) 单独跟踪该仓的适配和验收，不属于本轮，也不代替组织规则批准。试点结果单独记录后，再审议组织默认模板及其他仓的接入顺序。Pulse 的现有门禁保持不变；迁入另拟方案、另行验收。

维护者可以在 [组织治理仓的 Issues](https://github.com/velapulse/.github/issues) 讨论共用规则，具体仓的适配回各仓讨论。
