# 流程与状态

## 状态存在哪里

提案与其他 Issue 共用 GitHub 原生状态，PR 使用自身状态。正文不重复维护状态，标签只用于分类、分流和优先级。提案的裁决与理由留在 [Issue 的决定记录](https://github.com/velapulse/.github/wiki/Proposals#决定与-wiki-修订)。

| 对象 | 原生状态 | 管理方式 |
| --- | --- | --- |
| Issue（含提案） | 开放时用 **Status**；关闭时选 **Close issue as**。 | 未显示 Status 时，由维护者确认是否启用；启用前以开放、关闭及关闭原因为准。 |
| PR | **Draft**／**Ready for review**／**Merged**／**Closed** | 以 PR 页面及评审记录为准。 |

Issue Type 和标签见[开单速查](https://github.com/velapulse/.github/wiki/Contributing#开单速查-type-与-label-怎么选)；Milestone 管理[交付目标](https://github.com/velapulse/.github/wiki/Quality-and-Release#milestone-与版本)，不管理状态。

## 总览：从提案到上线

```mermaid
flowchart LR
    P["提案 Issue<br/>（按需）"] -->|"批准人接受指定修订"| T["Todo<br/>交付尚未开工"]
    T -->|"实际开工"| I["实现 Issue<br/>In progress"]
    I --> D["Draft PR"]
    D -->|"自审 + 写验证结果"| R["Ready PR"]
    R -->|"CI 通过 + 评审通过"| M["Merged PR"]
    M --> Q{"需要发布或上线？"}
    Q -->|"否：合并即验收"| F["回填证据"]
    Q -->|"是：等 tag／Release 验证"| V["原 Issue 留开"]
    Q -->|"是：要跟踪部署"| S["发布单 Issue"]
    S -->|"上线并验证"| V
    V -->|"按验收条件验证"| F
    F --> C["关闭为 Done"]
```

按交付类型选择[发布验收](https://github.com/velapulse/.github/wiki/Quality-and-Release#发布验收)路径，并在原 Issue 或发布单回填结果。

## 提案的状态

```mermaid
flowchart LR
    B["Backlog"] -->|"开始起草或补证"| P["In progress"]
    P -->|"提交评审"| R["In review"]
    R -->|"还要修改"| P
    R -->|"暂缓，保持开放"| B
    R -->|"接受固定修订，交付尚未开工"| T["Todo"]
    T -->|"开始交付"| P
    R -->|"仅交付方案，固定修订已接受且验收"| D["关闭为 Done"]
    R -->|"拒绝、撤回或被取代"| N["关闭为 Not planned"]
```

提案决定由[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)记录；接受后待开工用 `Todo`，暂缓保持开放并回到 `Backlog`，关单按交付情况选择原因。

## Issue 的状态

```mermaid
flowchart TD
    B["Backlog<br/>尚未决定推进"] -->|"已决定推进"| T["Todo<br/>已决定推进，尚未开工"]
    B -->|"开始起草或排查"| P["In progress"]
    T -->|"实际动手"| P
    P -->|"提交评审或提交审核"| R["In review"]
    R -->|"按意见修改，或开始实施"| P
    R -->|"暂缓，保持开放"| B
    R -->|"本单承诺的交付已验收"| D["关闭为 Done"]
    P -->|"全部工作已验收"| D
```

| 开放时的 Status | 进入条件 | 谁更新 |
| --- | --- | --- |
| `Backlog` | 已记录，尚未决定推进或已暂缓。重开时默认回到 `Backlog`，由有权限的人记录原因并按实际阶段更新。 | 负责人或维护者 |
| `Todo` | 已决定推进或已接受提案，交付尚未开工；无需先指定 Milestone、版本或日期。GitHub 因指派人员自动推进时，不视为承诺交付目标。 | 负责人或维护者 |
| `In progress` | 已开始起草、开发、排查或执行；收到意见后实际修改时也回到此状态。 | 负责人 |
| `In review` | 已提交方案、修复或操作供他人评审或审核。 | 负责人 |

关联 Draft PR 会推进到 `In progress`；关联 Ready PR 或 Draft 转 Ready 会推进到 `In review`。最后一个已链接的 Ready PR 转回 Draft、关闭未合并或解除链接时，Issue 才会由 `In review` 自动退回 `In progress`。只用 `Refs` 引用时手动管理状态。

## PR 的状态

```mermaid
flowchart LR
    A["Draft PR<br/>用 Refs 引用 Issue"] -->|"自审最终差异<br/>正文写验证结果"| B["Ready for review<br/>请求评审的操作见贡献与交付"]
    B --> C{"评审与 CI"}
    C -->|"小意见：留在 Ready<br/>按意见修改并重新请求"| B
    C -->|"范围或证据不再齐备"| A
    C -->|"通过且 CI 绿"| D["Merged PR"]
    D --> E{"需要发布或上线？"}
    E -->|"否：合并即验收"| F["回填证据"]
    E -->|"是"| G["原 Issue 留开<br/>等 tag／Release 验证<br/>或进发布单"]
    G -->|"按实际版本验证"| F
```

| 状态 | 进入条件 |
| --- | --- |
| Draft | 开发中默认使用。写明改动范围和关联 Issue；送审后仅在范围或证据不再齐备时退回。 |
| Ready for review | 作者完成最终差异自审，在正文记录命令、环境、实际结果和未验证范围，按[请求评审](https://github.com/velapulse/.github/wiki/Contributing#请求评审)送审。 |
| Merged | 当前 head 的检查和评审均通过，无未解决意见或冲突，由维护者合并。 |
| Closed 未合并 | 范围取消或改由其他 PR 交付；在原 Issue 说明去向，按实际进度更新，不计为交付。 |

## 什么时候可以关闭

从 **Close issue as** 选择 `Done`（completed）、`Not planned`（not planned）或 `Duplicate`（duplicate）。三者都是关闭选项。

| 情况 | 处理方式 |
| --- | --- |
| 仅需合入 | 合并并回填证据后关闭为 `Done`。 |
| 需要发版或上线 | 保持开放；发布后按原验收条件验证、回填证据，再关闭为 `Done`。 |
| 仅交付方案 | 指定批准人接受固定修订、方案验收后关闭为 `Done`；后续实现另开 Issue 并互相链接。 |
| 修复缺陷 | 上线或操作完成后，用原复现条件验证修复，再关闭为 `Done`。 |
| 提案已接受、仍有交付，或仍有未完成子项 | 保持开放，按实际进度更新；分拆不代表验收。 |
| 决定暂缓 | 回到 `Backlog` 并保持开放，补证后提审。 |
| 提案被拒绝、撤回、被取代，或本单不再交付 | 记录理由，关闭为 `Not planned`；被取代时链接新提案。仅更换交付 PR 而原承诺有效时继续留开。 |
| 确认重复 | 关闭为 `Duplicate`，链接继续跟踪的原单。 |

合并到默认分支时，`Closes #编号` 或已建立的 Development 链接会自动关闭 Issue，因此只用于合并即可结项的变更。其他情况用 `Refs #编号`，不建立自动关单链接。`Refs` 只是引用，不推进状态、不自动关单；目标不是默认分支时，关闭关键字不生效。

## 常用查询

查询串用于仓库 Issues／Pull requests 搜索框；将 `YYYY-MM-DD` 换为截止日期。`updated:` 表示最后一次任意更新，评审等待时长以时间线事件为准。脚本使用 REST API 时核对实际返回范围，不用 `field.` 查询自定义字段。

### 我自己的待办

| 查询串 | 用途 |
| --- | --- |
| `is:pr is:open user-review-requested:@me` | 等待我评审的 PR。 |
| `is:issue is:open assignee:@me` | 我负责的开放 Issue。 |
| `is:pr is:open author:@me review:changes_requested` | 我的 PR 被要求修改。 |

### 评审积压

| 查询串 | 用途 |
| --- | --- |
| `is:pr is:open review:required` | 仍需评审的开放 PR。 |
| `is:pr is:open review:required created:<YYYY-MM-DD` | 早于截止日创建、仍需评审的 PR。 |
| `is:pr is:open draft:true` | 仍处于 Draft 的 PR。 |
| `is:pr is:open review:approved` | 已有批准评审的开放 PR。 |

### 提案

| 查询串 | 用途 |
| --- | --- |
| `is:issue label:proposal` | 已标记为提案的 Issue。 |
| `is:issue is:open label:proposal` | 已标记且仍开放的提案。 |
| `is:issue is:open label:proposal status:"In review"` | 已标记且等候评审的提案。 |
| `is:issue type:Task` | 补查未打标的提案；结合 `Proposal:` 标题或正文人工筛选。没有 Type 的再按标题或正文核对。 |

### 按 Issue Type

| 查询串 | 用途 |
| --- | --- |
| `is:issue is:open type:Bug` | 开放的缺陷。 |
| `is:issue is:open type:Feature` | 开放的功能需求。 |
| `is:issue is:open type:Task` | 开放的任务，如提案、维护、CI 与发布。 |

用 `is:issue`／`is:pr` 区分对象，`type:` 只筛 Issue Type；未设 Type 的记录需另查，不以 `has:issueType` 或 `no:issueType` 判断。网页可用 `OR` 组合 Type；脚本用 REST API 时分开查询再合并。

### 无人认领与未排期

| 查询串 | 用途 |
| --- | --- |
| `is:issue is:open no:assignee` | 未分配负责人的开放 Issue。 |
| `is:issue is:open no:milestone` | 未关联交付目标的开放 Issue，可包含 `Todo`。 |

### 按 Issue 状态

| 查询串 | 用途 |
| --- | --- |
| `is:issue is:open status:Todo` | 已决定推进、尚未开工。 |
| `is:issue is:open status:"In review"` | 等待评审或审核。 |
| `is:issue is:open category:started` | 进行中，包括 `In progress` 与 `In review`。 |
| `is:issue is:open no:status` | 未设置状态的开放 Issue。 |
| `is:issue is:open -status:Backlog` | 除 `Backlog` 外的开放 Issue，含未设置状态的记录。 |
| `is:issue is:open -status:Backlog -no:status` | 已设置状态且非 `Backlog` 的开放 Issue。 |

状态名用 GitHub 提供的值，含空格时加引号。`has:status` 用于筛选已设置状态的 Issue；PR 的 `status:` 筛选提交检查结果。

### 长期未更新

| 查询串 | 用途 |
| --- | --- |
| `is:issue is:open updated:<YYYY-MM-DD` | 最后一次更新早于截止日的开放 Issue。 |
| `is:pr is:open updated:<YYYY-MM-DD` | 最后一次更新早于截止日的开放 PR。 |

### 发布核对

| 查询串 | 用途 |
| --- | --- |
| `is:pr is:merged` | 找已合并的 PR，再从关联 Issue 核对适用的发布与验收记录。 |
| `is:issue is:open type:Task` | 找开放的独立发布单候选；没有独立发布单时查看原 Issue。 |

从原 Issue 或发布单核对实际版本、覆盖范围和验证结果，见[发布验收](https://github.com/velapulse/.github/wiki/Quality-and-Release#发布验收)。

### 按优先级

在 Issues 页的 Labels 中选择 `urgent`、`high`、`medium` 或 `low`。查询支持明确列出多个标签，逗号表示「或」，不用通配符。

| 查询串 | 用途 |
| --- | --- |
| `is:issue is:open label:high` | 高优先级的开放 Issue。 |
| `is:issue is:open label:high,urgent` | 高优先级或紧急的开放 Issue。 |

已有其他优先级标签的仓自行决定映射到组织四档，或保留为本仓例外；两种做法都在本仓 Wiki 和 Issue 留痕。

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
