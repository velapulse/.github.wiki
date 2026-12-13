# 贡献与交付

从相应的 Issue 或 PR 入口发起协作，提交可复核、可验收的改动。

## 从哪开始

| 情况 | 入口 | 内容 |
| --- | --- | --- |
| 行为不符合已有约定 | 缺陷 Issue | 版本、环境、最小复现步骤、预期、实际结果和影响范围；按需附脱敏截图或日志。 |
| 缺少某项能力 | 功能 Issue | 用户与场景、期望行为、非目标和验收示例；如需独立决策，链接相应提案。 |
| 改变契约或选择方案 | [设计提案](https://github.com/velapulse/.github/wiki/Proposals) | 待决定的问题、影响范围、候选方案和验收。 |
| 明确的小修、文档或例行维护 | 小 PR 或维护 Issue | 目的、范围和验证。需要独立跟踪时再建 Issue。 |
| 漏洞、凭据或敏感数据 | 经确认的私下报告渠道 | 按该仓 `SECURITY.md` 或私下漏洞报告入口提交；没有入口时向维护者询问私下渠道。 |

### 开单速查 Type 与 Label 怎么选

先选 Issue Type，再按需添加分类或优先级标签。进度与关闭原因使用[GitHub 原生状态](https://github.com/velapulse/.github/wiki/Workflow-and-Status#状态存在哪里)。

| 情况 | Issue Type | 常用标签 |
| --- | --- | --- |
| 现有承诺被破坏 | `Bug` | `bug` |
| 新增能力 | `Feature` | `enhancement` |
| 独立提案、文档维护、CI 与发布、治理任务 | `Task` | 按性质选择；`proposal` 仅用于识别提案。 |

缺陷或功能随版本交付时仍按性质选 Type，独立发布单、部署单用 `Task`。提案领域和 PR 主要类型填正文。`documentation`、`accessibility`、`question`、`good first issue` 和 `help wanted` 用于分流；既有 `duplicate`、`invalid`、`wontfix` 标签不用于决定关闭结果。

优先级使用 `urgent`、`high`、`medium`、`low` 四档标签，不带前缀；`Effort` 记录工作量。新增标签按[设置变更流程](https://github.com/velapulse/.github/wiki/Permissions-and-Gates#不可逆或对外可见操作的事前审批)办理。没有相应权限或控件时，在正文开头按需注明性质和优先级，由维护者补字段或标签。

## Issue 怎么写

标题写清对象和预期变化，例如「审查超时后重试一次并记录原因」。一个 Issue 对应一个可独立验证的交付点；范围、依赖、排期或联调需要独立跟踪时再拆子项，多个开发阶段或分工可用多个 PR 承接。

缺陷先写复现现象。多轮排查在评论记录证据、排除项和下一步；确认根因后，将决定及修复办法回填正文。

## 开发分支与工作目录

新分支按工作内容命名。有关联 Issue 时用 `<type>/<Issue 号>-<简述>`，如 `refactor/593-root-facade`；无需单独建 Issue 的小改动用 `<type>/<简述>`，如 `docs/quickstart-typo`。类型选 `feat`、`fix`、`refactor`、`perf`、`docs`、`test`、`ci`、`chore` 或 `release`。不以工具名作前缀，默认不加日期。已有分支无需批量改名。

需要并行开发时，可用 Git worktree 为任务建立独立工作目录。建议从主仓根目录按 `../.worktrees/<仓库>/<分支标识>` 布置，例如 `../.worktrees/pulse/refactor-593-root-facade`。需要留档的基准原始数据等产物应另存到工作目录之外。

## 从推送到提交审查

1. **限定范围。** 常规改动走 PR，紧急恢复按[应急预授权](https://github.com/velapulse/.github/wiki/Permissions-and-Gates#紧急恢复)处理。能作为一个完整变化评审、验证和回退的工作放在同一个 PR，不按开发步骤拆分。需要独立评审、验收或回退的部分再拆分。推送时创建或更新 PR，核对目标仓、分支和 head SHA，范围或证据未齐用 Draft。
2. **填写 PR。** 写清关联与目的、主要类型、影响与兼容、验证证据和审查关注点。主要类型选缺陷、功能、设计、维护或 CI 与发布；跨仓引用写全名。按[关单条件](https://github.com/velapulse/.github/wiki/Workflow-and-Status#什么时候可以关闭)选择 `Closes #编号` 或 `Refs #编号`。
3. **送审。** 自审最终差异后转 Ready，说明实际运行的命令、环境、结果和未验证范围。用修复、反证或明确取舍处理意见；范围有实质变化时重新请求评审。
4. **合并。** 维护者核对当前 head 的检查、评审和冲突后决定合并。

### PR 类型的最低证据

按主要类型准备下表所列证据，再按[变更影响补充验证](https://github.com/velapulse/.github/wiki/Quality-and-Release#按变更影响补充验证)。

| PR 类型 | 证据 |
| --- | --- |
| 缺陷 | 原条件修前失败、修后通过，相邻合法情况仍通过；无法重跑旧版时说明原因和替代证据。 |
| 功能 | 正向与失败用例、默认行为、边界、兼容性和可复制的示例。 |
| 设计 | 候选与取舍、已决定的契约、验证方式和回退；标明尚未决定的部分。 |
| 维护 | 应保持的行为，以及验证它的既有检查。 |
| CI 与发布 | CI 说明触发、权限和正反结果；拟设必需时验证同仓与外部 fork PR、阻断和撤回。发布送审提供已跑的预检、计划和回退方式，上线后按[发布验收](https://github.com/velapulse/.github/wiki/Quality-and-Release#发布验收)回填实际证据。 |

### 自审怎么做

请求评审前独立检查最终差异，记录人工复核的范围、结论及未验证项。按本仓约定选工具，修完自审发现的问题再送审，响应评审而改动后先复审再推送。Issue、PR 描述和提案由作者核实；使用 AI 辅助时，作者仍对提交的判断负责。

### 请求评审

- **有目标仓写权限：** 转 Ready 后在 `Reviewers` 正式请求评审。需要多人时，可用一条评论 `@` 相关同事说明各自要看的内容。
- **无目标仓写权限：** 转 Ready 后评论 `@` 维护者，说明评审范围，由有写权限的维护者添加评审人。`review-requested:` 查询只收录正式请求。
- **重新请求：** 按意见修改推送后，对已提交评审的人执行 Re-request review；作者无写权限时由维护者执行。超出原评审范围时先说明变动。小改保留 Ready，范围或证据不齐、无人可审时保留 Draft 或缩小范围。

## 评审责任与例外

作者和维护者负责核对评审意见、明确处理结果。AI 审查提供线索，不批准、不决定优先级，也不对未审查的内容作结论。公开接口、跨仓权限和不可逆操作由维护者指定独立人工复核；暂缺合适评审人时保留 Draft 或缩小范围。

仓库按本仓约定补充自审，例如 Pulse 在创建 PR 前由独立子 Agent 用 `deep-code-review` 检查最终差异，因评审调整后先复审再提交。此类复核不替代独立人工复核。需要偏离共用流程时按[例外与回退](https://github.com/velapulse/.github/wiki/Permissions-and-Gates#例外与回退)记录。

## 合并后的清理

PR 合并后，分别核对本地和远端分支。**合并只覆盖当时提交的改动。** 对照 PR 合并时的源分支提交与待清理分支的当前提交，检查后续提交和未推送的工作。采用 squash 或 rebase 合并时，结合 PR 最终差异和目标分支内容核实，不能只看提交号或 `git branch --merged`。仍有任务依赖、改动去向不明或尚未确认已并入或被替代的分支，先保留。

1. **检查本地工作。** 确认没有待保留的已暂存、未暂存或未跟踪文件，并检查被 Git 忽略的基准数据等产物是否已归档。其他开发者或 Agent 仍在使用的目录和分支不得清理。
2. **区分工作目录。** 主工作目录保留，确认可安全切换后切回默认分支。仅移除本次任务专用、已停止使用的临时 worktree；确认没有工作目录仍检出该分支后，再删除本地任务分支。
3. **分别处理远端和结项。** 远端分支按[远端分支清理](https://github.com/velapulse/.github/wiki/Repository-Maintenance#远端分支清理)处理。清理分支不改变 Issue 状态；仍需发布或上线验证的 Issue 保持开放，按[关单条件](https://github.com/velapulse/.github/wiki/Workflow-and-Status#什么时候可以关闭)验收后再关闭。

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
