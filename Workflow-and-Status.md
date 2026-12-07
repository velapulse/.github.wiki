# 流程与状态

本页定义 Issue（包括提案）和 PR 如何流转、何时可以关闭，以及怎么查询待办。具体检查命令和发布步骤不在本页。[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)

## 状态存在哪里

**Issue 和 PR 的状态只用 GitHub 原生控件管理。** 提案沿用普通 Issue 的状态，不另设一套。Label 只作分类、分流或优先级索引，不记录进度、关闭结果、提案裁决或发布进展；正文也不维护另一份状态。[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)规定的批准评论、理由和固定修订是决定记录，不是另一个要更新的状态。

| 对象 | 原生状态 | 说明 |
| --- | --- | --- |
| Issue（含提案） | 开放时用 **Status**；关闭时选 **Close issue as** | 组织已启用 Issue Fields，当前为 GitHub public preview。未显示 Status 时由维护者确认是否启用；在此之前只看 GitHub 原生的开放、关闭及关闭原因，不用标签或正文代填进度。 |
| PR | **Draft**／**Ready for review**／**Merged**／**Closed** | 以 PR 页面为准。评审是否通过看 GitHub 的评审记录；合并不表示发布，发布另查真实记录。 |

Issue Type、分类与优先级怎么选，见[贡献与交付的开单速查](https://github.com/velapulse/.github/wiki/Contributing#开单速查-type-与-label-怎么选)。Milestone 记交付目标，不是状态，见[质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release#milestone-与版本)。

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

提案接受后，尚未开工的交付进入 `Todo`，不必等到有 Milestone。**合并不等于发布；本单没有验收完，不关闭为 `Done`。**

合并之后 Issue 要不要继续开着，只看交付类型：

- **合入即满足结项条件**（不需要发版本或上线）：合并后回填证据即可关闭。
- **需要发版本或上线**：原 Issue 保持开着，按[质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release#发布验收)的验收要求验证后再关。
- **需要跟踪部署过程**：另建发布单 Issue 跟踪部署与验证；原需求或缺陷 Issue 同样保持开着，各自按验收条件关闭。

每条路要留哪些证据、验收什么，统一见《质量与发布》。分批上线、验证失败和已回退的部分，以实际版本与验证记录为准，在发布单或原 Issue 里继续跟踪。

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

**提案使用同一套 Issue 状态。** 上图的接受、暂缓等是推进或关单的原因，不是额外状态。实际开工后按交付进度走；暂缓则保持开放、回到 `Backlog`，补齐条件后重新提审。关闭条件见[什么时候可以关闭](https://github.com/velapulse/.github/wiki/Workflow-and-Status#什么时候可以关闭)。

怎样指定负责人、提审和记录决定，见[提案与决策](https://github.com/velapulse/.github/wiki/Proposals)。评审人的 `Approved` 不是批准，接受也不构成[操作授权](https://github.com/velapulse/.github/wiki/Permissions-and-Gates#不可逆或对外可见操作的事前审批)。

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

| 开放时的 Status | 含义 | 进入条件 | 谁改 |
| --- | --- | --- | --- |
| `Backlog` | 已记录，暂不推进 | 建单时的默认值，或决定暂缓。**重开 Issue 默认回到 `Backlog`**，由有权限的人按实际阶段回填并记录重开原因 | 负责人或维护者 |
| `Todo` | 已决定推进，尚未开工 | 普通 Issue 已明确要做，或提案的固定修订被接受、仍有待开始的交付。无需先确定具体版本或日期；即使 GitHub 因指派人员自动推进，也不代表承诺了交付目标 | 负责人或维护者 |
| `In progress` | 正在写方案、开发、排查或执行操作 | 实际动手那一刻。**获准但未开工不进 `In progress`** | 负责人 |
| `In review` | 等别人评审或审核 | 方案提审、修复方案提审、需要审核的操作准备好 | 负责人 |

- **`In review` 是等别人，不是自己在改。** 收到意见开始修改时回到 `In progress`，改完再提审。
- **关联 PR 可能自动推进状态。** 链接 Draft PR 会把 Issue 推到 `In progress`，链接 Ready PR 或 Draft 转 Ready 会推到 `In review`。由 PR 触发的自动回退只在**最后一个已链接的 Ready PR** 转回 Draft、关闭未合并或解除链接时发生，Issue 从 `In review` 退回 `In progress`；只要还挂着别的 Ready PR，就不会退。**只用 `Refs` 时不能指望自动推进**，要手动改。

`Done`、`Not planned`、`Duplicate` 是 GitHub 的关闭选项，不是开放期间的进度。进入条件统一在下文定义。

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

| 状态 | 进入前必须成立 | 备注 |
| --- | --- | --- |
| Draft | 改动范围清楚，关联 Issue 已写全名或 `Refs #编号` | 开发中默认用 Draft。**有小意见不必一律退回 Draft**；范围或证据不再齐备时才退 |
| Ready for review | 作者已自审最终差异，正文写明实际跑过的命令、环境、结果和未验证的边界 | 跨仓引用写全名，如 `velapulse/deep-code-review#31` |
| Merged | 当前 head 的检查与评审都通过 | 合并不等于发布，也不等于生效 |
| Closed 未合并 | 范围取消或改走别的 PR | **关闭未合并不算交付**；在 Issue 里说明去向，并按实际情况改 Issue 状态 |

请求评审怎么操作（`Reviewers`、一次请多人、Re-request review、没有写权限的外部作者怎么走）只在[贡献与交付](https://github.com/velapulse/.github/wiki/Contributing#请求评审)定义，本页不重复。**已批准不等于可合并**：还要当前 head 的检查通过、没有未解决的评审意见、没有冲突。

## 什么时候可以关闭

在 GitHub 的 **Close issue as** 里选关闭原因：**`Done`**（completed）表示本单承诺的交付已验收，**`Not planned`**（not planned）表示这张单不再交付，**`Duplicate`**（duplicate）表示已由另一张单跟踪。选任何一项都会关闭 Issue，不能拿它当开放状态，也不另贴标签表示关闭原因。

| 情况 | 怎么处理 | 依据 |
| --- | --- | --- |
| 只需合入、不需要发布或上线 | 关闭为 `Done` | PR 已合并，证据已回填 |
| 需要发布或上线 | 验证完成前保持开放 | 底线 5；发布或上线后按原验收条件验证并回填结果，再关闭为 `Done` |
| 只交付设计或提案 | 验收后关闭为 `Done` | **指定批准人已接受固定修订，且本单承诺的交付已验收**；后续实现另开 Issue 并互相链接 |
| 缺陷 | 验收后关闭为 `Done` | 修复已上线或已操作完成，按原复现条件验证确认问题消失 |
| 提案已接受但仍有交付 | 保持开放 | 未开工用 `Todo`；已开工按实际进度更新。接受不是验收 |
| 提案暂缓 | 保持开放，回到 `Backlog` | 补证后重新提审；只有明确不推进才关单 |
| 仍有未完成的子项 | 保持开放 | 拆成子 Issue 或新 Issue 并互相链接；**分拆子项不算验收** |
| 提案被拒绝、撤回或被取代 | 关闭为 `Not planned` | 记录理由后归档，不删除；被取代要链接新提案 |
| 范围取消或本单决定不再交付 | 关闭为 `Not planned` | 记录去向；只是更换交付 PR、原承诺仍有效的，保持开放 |
| 确认重复 | 关闭为 `Duplicate` | 指向继续跟踪问题的原单 |

PR 与 Issue 的引用写法：

- **中间步骤用 `Refs #编号`。** 它只是交叉引用，不构成 Development 链接，既不会自动推进状态，也不会在合并时自动关单。
- **只有「本次合并就能结项」时才用 `Closes #编号`。**
- **凡是本次合并不能结项的一律用 `Refs`，并且不要在 Development 侧栏建立会在合并时自动关单的链接**——不只是「还要发布或上线」，也包括还要补证据、还有未完成子项、合并后要等验收回填、范围在评审中被砍等情况。合并已链接的 PR 到默认分支会自动关闭对应 Issue（closing keyword 与手动 Development 链接都会）；closing keyword 只在 PR 目标是默认分支时生效，目标不是默认分支时关键字被忽略、不建链接。

## 常用查询

把「谁欠谁一个动作」变成一条可以直接粘贴的查询，不用靠记忆、通知或翻列表。在仓库的 Issues／Pull requests 页面把整条粘进搜索框即可。日期写 ISO 格式，可以直接复制，例如 `updated:<2026-12-05` 表示 12 月 5 日之前更新过。

**`updated:` 统计任意更新**（评论、改标签、改状态都算），**不等于进入评审的时间**；要判断「有没有实质讨论」得人工看。

**网页筛选框与 REST 搜索 API 不是同一套实现。** 本页的查询串以仓库 Issues／Pull requests 页面的搜索框为准；交给 REST 搜索 API（`GET /search/issues`、`gh api search/issues`）时个别语法结果不同——`type:` 的 `OR` 组合网页可用、REST 返回 0（见「按 Issue Type」），`field.` 自定义字段网页登录视图按值生效、REST 结果不可信（见「按优先级」）。**写脚本取数时按 REST 的实际结果为准并注明是在哪一侧取的数，`field.` 这类自定义字段查询不要用 REST。**

### 我自己的待办

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:pr is:open user-review-requested:@me` | 轮到我审的 PR |
| `is:issue is:open assignee:@me` | 我负责的 Issue |
| `is:pr is:open author:@me review:changes_requested` | 我的 PR 被要求修改 |

### 评审积压

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:pr is:open review:required` | 哪些 PR 卡在没人审 |
| `is:pr is:open review:required created:<2026-12-05` | 超过某天还没人审——催人清单 |
| `is:pr is:open draft:true` | 还挂着没转 Ready 的 Draft |
| `is:pr is:open review:approved` | 已批准但还没合——**已批准不等于可合并**，还要当前 head 检查通过、无未解决意见、无冲突 |

### 提案

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue label:proposal` | 已标记为提案的 Issue，含开放和已关闭的单。没贴标签的提案不会命中。 |
| `is:issue is:open label:proposal` | 已标记且仍开放的提案，包括 `Todo`、暂缓等，不等于都在等待评审。`.github` 的 `#1` 已贴此分类标签。 |
| `is:issue is:open label:proposal status:"In review"` | 已标记、正在等待评审或审核的提案；进度由原生 Status 筛选。 |
| `is:issue type:Task` | 标签缺失时的候选清单；人工看 `Proposal:` 标题或正文。未设置 Type 的提案也搜不到，须再按标题或正文核对。 |

是否已有批准或拒绝，以 Issue 里的实际决定记录为准；不靠标签或关闭原因反推裁决。

### 按 Issue Type

`type:` 可以筛 Issue Type，**官方筛选文档已列出这条用法**（`is:open type:"Bug"`）。实测：`type:Task` 命中 `#1`、`#31`，`type:task` 同样命中（大小写不敏感），`type:Bug` 在没有 Bug 单的仓返回 0，未知值返回 0 而不报错。

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open type:Bug` | 还没关的缺陷 |
| `is:issue is:open type:Feature` | 还没关的功能单 |
| `is:issue is:open type:Task` | 还没关的任务单（含提案、维护、CI 与发布） |

四个坑：

- **`type:issue`／`type:pr` 是老语义**，表示「这是 Issue 还是 PR」，和 `is:` 混用会互相覆盖（实测 `is:issue type:pr` 返回全部 Issue，不是 0）。**Issue／PR 用 `is:` 表达，Issue Type 用 `type:` 表达，不要同时写。**
- **没启用 Issue Type 的旧单搜不到。** 实测 `deep-code-review` 的 23 个 Issue 里只有 1 个有 Type，`type:Task` 只返回 1 条。
- **`has:issueType`／`no:issueType` 实测不可用**（同一仓两者都返回 23），不要写进查询。
- **多值 `OR` 只在网页筛选框可用**：官方文档给了 `(type:"Bug" AND assignee:octocat) OR (type:"Feature" AND assignee:hubot)` 这类写法；实测 `is:issue (type:Bug OR type:Task)` 在仓库 Issues 页面搜索框返回 3 条（`velapulse/.github` 的 `#1`、`#2`、`#3`），**同样的串交给 REST 搜索 API 返回 0**，不带括号的 `OR` 直接报 422。写脚本取数时分别查 `type:Bug` 和 `type:Task` 再合并，不要用 `OR`。

### 无人认领与未排期

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open no:assignee` | 没有负责人的 Issue——球没人接 |
| `is:issue is:open no:milestone` | 未关联交付目标的 Issue，包括已决定推进的 `Todo`；不是状态筛选 |

### 按 Issue 状态

Issue 状态可以用 `status:`、`category:`、`has:status`、`no:status` 搜索（已实测可用；目前是 public preview）。

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open status:Todo` | 已决定推进、尚未开工的 Issue |
| `is:issue is:open status:"In review"` | 正在等别人评审或审核的 Issue |
| `is:issue is:open category:started` | 进行中的 Issue（`In progress` 与 `In review`） |
| `is:issue is:open no:status` | 还没设状态的旧 Issue——补状态，或确认该仓是否启用了状态 |
| `is:issue is:open -status:Backlog` | 不是 `Backlog` 的 Issue。**注意它会把没有 Status 的旧 Issue 一起捞进来**——官方文档写明包含没有状态的 Issue。实测 `deep-code-review`（共 23 个 Issue，其中 `status:Backlog`=4、`no:status`=1）：**带上 `is:open` 返回 1**；去掉 `is:open` 才返回 19——那个数字把已关闭的单也算进来了，别拿它当在办清单 |
| `is:issue is:open -status:Backlog -no:status` | 已经离开积压、且确实有状态的 Issue。实测**带上 `is:open` 返回 0**，去掉 `is:open` 返回 18 |

四条限制：**只匹配 Issue，不匹配 PR**；状态名含空格要加引号（`status:"In review"`）；**写了不存在的状态名会直接报错**（例如 `status:InProgress`），不是返回空结果；`status:` 用在 `is:pr` 上是按提交检查状态过滤（`status:success` 等），和 Issue 状态无关。

### 僵尸清单

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open updated:<2026-12-05` | 长期没有动静的 Issue（把日期换成 30 天前） |
| `is:pr is:open updated:<2026-12-05` | 长期没有动静的 PR |

### 发布核对

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:pr is:merged` | 已合并的 PR。先从 PR 及关联 Issue 确认哪些需要发布，再核对实际发布与验证记录。 |
| `is:issue is:open type:Task` | 开放的任务候选；人工找独立发布单。没有独立发布单时，到原 Issue 核对。 |

PR 的 `Merged` 只证明已合入。发布是否完成，以原 Issue 或发布单中的实际版本、覆盖范围和验证结果为准，不用标签表达发布状态；验收口径见[质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release#发布验收)。

### 按优先级

**优先级用 `urgent`／`high`／`medium`／`low` 四个标签记录**（已在 `.github` 创建；其他仓接入时按需创建，创建标签属于设置变更，须先获准再由有权限的人执行）。这四个标签**只表示优先级**，不表示进度、结论或工作量——组织另有 `Effort` 字段（High／Medium／Low）记工作量，别混用。

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open label:high` | 优先级为 high 的在办单 |
| `is:issue is:open label:high,urgent` | 优先级为 high 或 urgent 的在办单（逗号表示「或」） |

日常筛选直接在 Issues 页面左侧的 Labels 里点选，不用记查询串。**`label:` 不支持通配符**，所以多值要逐个列出并用逗号连接；这四个标签是裸名、不带前缀。

**为什么不用原生 `Priority` 字段**（2026-12-07 实测）：

- 字段可见性是 `ORG_ONLY`：匿名公开视图下 Issue 页面与列表都不显示该字段，搜索返回 0 条。
- **Issues 页面没有优先级筛选入口**：左侧筛选只有 Author／Labels／Projects／Milestones／Assignees／Types，排序菜单只有 Created on／Last updated／Total comments／Best match／Reactions。要筛只能手打 `field.priority:<值>`。
- 组织成员登录视图下手打查询是准确的（`field.priority:High` 只返回 `Priority`=High 的单），但每次都要打字，可用性明显低于标签。
- **REST 搜索 API（`GET /search/issues`）对 `field.` 的结果不可信**：同一条 `field.priority:high` 两次实测结果不同（先 4 条，后全部 5 条），`high,medium` 甚至返回没有该字段值的单。脚本取数不要用它。

其他仓已有的优先级标签（例如 `P1`／`P2`／`P3`）由该仓自己决定是映射到组织四档还是记为例外；组织规则不替它决定，映射或例外都记在该仓 Wiki 与议题里。

## 常见误用

| 现象 | 问题 | 正确做法 |
| --- | --- | --- |
| 提案还在讨论，Issue 已是 `Done` | 把「有结论」当成「已交付」，而且选 `Done` 已经把单关了 | 指定批准人接受固定修订、且本单承诺的交付已验收后才可以关 |
| PR 合并后直接关 Issue | 跳过了发布与生效验证 | 需要发布或上线的保持开着，用 `Refs` 且不建自动关单链接，在原 Issue 或发布单里跟踪 |
| 长期停在 `In review` | 没人知道在等谁 | 提审时 `@` 具体的人并写清要确认什么；等久了在评论里追问或换人 |
| 用标签同步 Issue 或 PR 的进度、关闭结果、发布进展 | 维护了第二份状态，两个地方可能不一致 | 只改原生状态；提案决定和发布验收留在各自的证据记录里 |
| 贴优先级标签就把单移到 `Todo` | 优先级只是先后取舍，不代表已决定推进 | 确认要做且尚未开工时才设 `Todo` |
| 把 `-status:Backlog` 当成「已排期清单」 | 既会捞到无 Status 的单，也不代表关联了交付目标 | 查开放且非积压的单加 `-no:status`；要看交付目标则看 Milestone |
| 一个 Issue 挂十几个 PR、跨越多个目标 | 范围不可追踪 | 需要单独跟踪范围、依赖、排期或联调进度时拆子 Issue |

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
