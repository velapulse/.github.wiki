# 流程与状态

**`v0.2` 候审稿，未生效。** 本页是基础层：定义提案、Issue、PR 各有哪些状态，谁在什么条件下改状态，什么时候可以关闭，以及怎么用查询串把待办查出来。具体的检查名、命令、发布步骤不在本页。[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)

## 状态存在哪里

| 对象 | 状态载体 | 说明 |
| --- | --- | --- |
| Issue 进展 | Issue 的 **Status** 字段 | 组织已启用 Issue Fields；例如 `#1`、`#31` 当前显示 `status=Backlog`、`type=Task`。Issue 状态目前是 GitHub public preview，行为可能变化。各仓若未显示该字段，由该仓维护者确认是否启用；未启用前用正文首行「状态：…」代替。 |
| Issue 类型 | Issue 的 **Type** 字段 | 组织已启用 `Bug`／`Feature`／`Task`。没有 Type 时在正文首行写清性质，不妨碍提交。 |
| Issue 优先级 | Issue 的 **Priority** 字段 | 组织原生单选字段（`Urgent`／`High`／`Medium`／`Low`），已置顶。**不另设 `priority/*` 标签。** |
| 提案结论 | 批准人的结论评论与正文首行 | `proposal` 系列标签只作可选索引，尚未创建；**创建标签属于设置变更**，须先获准再由有权限的人执行。未创建前用正文首行「提案结论：待决／接受／拒绝／暂缓／撤回／被取代」。 |
| PR 进展 | PR 自身的 Draft／Ready／Merged／Closed | GitHub 原生状态，不另建标签。 |
| 排期 | Milestone | 记**交付目标**；优先级由 `Priority` 字段记，两者不能互相代替。 |

状态字段与标签只表达「现在在哪一步」，不代表决定结果，也不代替正文里的理由。**提案尤其要把两件事分开：Issue 的 Status 是「这件事走到哪一步」，提案结论是「批准人怎么判的」。**

Type、标签与优先级具体怎么选，见[贡献与交付的开单速查](https://github.com/velapulse/.github/wiki/Contributing#开单速查-type-与-label-怎么选)。

## 总览：从提案到上线

```mermaid
flowchart LR
    P["提案 Issue<br/>（按需）"] -->|"批准人接受指定修订后排期"| I["实现 Issue<br/>In progress"]
    I --> D["Draft PR"]
    D -->|"自审 + 写验证结果"| R["Ready PR"]
    R -->|"CI 通过 + 评审通过"| M["Merged PR"]
    M --> Q{"需要发布或上线？"}
    Q -->|"否：合并即验收"| F["回填证据"]
    Q -->|"是：等 tag／Release 验证"| V["原 Issue 留开"]
    Q -->|"是：要跟踪部署"| S["发布单 Issue"]
    S -->|"上线并验证"| V
    V -->|"按验收条件验证"| F
    F --> C["关闭 Issue"]
```

关键约束有三条：**批准人接受指定修订后才有排期**；**合并之后仍可能停在待发布**；**验证完成前不关闭 Issue**。

发布或上线有三条路，按交付类型选一条，不要都塞进发布单：

| 路 | 适用 | 怎么收口 |
| --- | --- | --- |
| 合并即验收 | 合入即满足结项条件，不需要发版本或上线（仓内文档、CI 配置、纯内部重构） | 合并后回填证据即可关闭 |
| 原 Issue 留开，等 tag／Release 验证 | 需要发版本、不需要跟踪部署过程（Go 库、技能） | 原 Issue 保持开着；tag 或 Release 发出并按验收条件验证后回填，再关闭 |
| 用发布单跟踪部署 | 要上线的交付（官网／文档、Bot／服务） | 建发布单 Issue 跟踪部署与验证；原需求或缺陷 Issue 保持开着，各自按验收条件关闭 |

`released` 标签尚未配置，只作**可选索引**，不作为开单或结项前提。分批上线、验证失败和已回退的部分，以**实际版本与验证记录**为准，在发布单或原 Issue 里继续跟踪。

## 提案的状态

```mermaid
flowchart LR
    A["起草<br/>提案结论：待决"] --> B["指定负责人<br/>@ 评审人并写清要确认什么"]
    B --> C{"评审意见"}
    C -->|"需要修改"| B
    C -->|"通过"| D["批准人记录结论：接受<br/>指明被接受的固定修订"]
    C -->|"不采纳"| E["提案结论：拒绝<br/>记录理由"]
    C -->|"补证后再议"| N["提案结论：暂缓<br/>Issue 保持开放"]
    C -->|"提案人撤回"| W["提案结论：撤回<br/>记录理由"]
    D --> S["排期：Milestone + Priority"]
    D --> H["接受但未排期<br/>保持开放"]
    S --> I["进入实现"]
    N --> B
    E --> Z["归档，不删"]
    W --> Z
```

**提案有两层状态，不要用一个字段覆盖两件事。** Issue 的 **Status** 只表示进度：起草时 `Backlog`，提审后可以是 `In review`，实施中 `In progress`。**提案结论**是批准人怎么判的，记在结论评论与正文首行；标签只作可选索引。提审后 Issue 进度到了 `In review`，提案结论仍然是待决。

| 提案结论 | 谁写 | 含义与后续 |
| --- | --- | --- |
| 待决 | 提案人 | 还没出结论。提审后 Issue 进度可为 `In review`，结论仍是待决 |
| 接受 | 批准人 | 批准人接受了**指定修订**，要写清被接受的固定修订或固定差异。**接受但未排期是合法状态**，不必改写成「暂不排期」，也不必立刻转入实施 |
| 拒绝 | 批准人 | 方案不成立或不该做。记理由后归档，不删除 |
| 暂缓 | 批准人 | 方案成立但当前不做，要写清什么条件变化后重新审议。**Issue 保持开放**，补证后重新提审；只有明确不做才归档 |
| 撤回 | 提案人 | 提案人主动撤回，记理由后归档，不删除 |
| 被取代 | 批准人 | 链接新提案；原提案的决定与理由保留，不删除 |

被拒绝和暂缓都是正常结果，不是失败。区别在于：拒绝表示方案不成立或不该做；暂缓表示方案成立但当前不做。撤回由提案人主动提出，同样要记录理由。

评审人评论 `Approved` 只是评审意见，**既不等于批准，也不等于执行授权**。提案结论变成「接受」的条件是**批准人亲自留下结论**并指明被接受的固定修订；执行前还要按[权限与门禁执行](https://github.com/velapulse/.github/wiki/Permissions-and-Gates#不可逆或对外可见操作的事前审批)取得对具体范围的授权。

## Issue 的状态

```mermaid
flowchart TD
    B["Backlog<br/>尚未安排（可选）"] -->|"已排期"| T["Todo<br/>已计划未开始"]
    T -->|"实际动手"| P["In progress"]
    P -->|"提交评审或提交审核"| R["In review"]
    R -->|"按意见修改，或开始实施"| P
    R -->|"本单承诺的交付已验收"| D["Done<br/>（会关闭 Issue）"]
    P -->|"全部工作已验收"| D
```

| 状态 | 含义 | 进入条件 | 谁改 |
| --- | --- | --- | --- |
| `Backlog` | 记下了，还没排期 | 建单时的默认值；确认短期不做。**重开 Issue 默认回到 `Backlog`**，由有权限的人按实际阶段回填并记录重开原因 | 负责人或维护者 |
| `Todo` | 已计划，还没开始 | 进了 Milestone 或明确了 `Priority`。**指派人员会自动进入 `Todo`，这不等于承诺版本**——`Milestone` 记交付目标，`Priority` 记优先级，两者不能互相代替 | 负责人或维护者 |
| `In progress` | 正在写方案、开发、排查或执行操作 | 实际动手那一刻。**获准但未开工不进 `In progress`** | 负责人 |
| `In review` | 等别人评审或审核 | 方案提审、修复方案提审、需要审核的操作准备好 | 负责人 |
| `Done` | 本单承诺的交付已验收 | **选 `Done` 会直接关闭 Issue**，不是一个普通进度标记。进入条件见下方「什么时候可以关闭」 | 负责人或维护者 |

三条容易搞错的规则：

- **`In review` 是等别人，不是自己在改。** 收到意见开始修改时回到 `In progress`，改完再提审。
- **只交付设计的提案不能只凭「评审通过」就 `Done`。** 条件是指定批准人接受固定修订，且本单承诺的交付（设计文本本身）已验收；后续实现另开 Issue 并互相链接。
- **关联 PR 可能自动推进状态。** 链接 Draft PR 会把 Issue 推到 `In progress`，链接 Ready PR 或 Draft 转 Ready 会推到 `In review`；状态只向前推进，唯一例外是 Ready PR 转回 Draft、关闭未合并或取消链接时从 `In review` 退回 `In progress`。**只用 `Refs` 时不能指望自动推进**，要手动改。

GitHub 另有两个状态由关闭原因自动决定，不需要手动维护：关闭为 completed 得到 `Done`，关闭为 not planned 得到 `Not planned`，关闭为 duplicate 得到 `Duplicate`。**关闭原因要选对**——把「暂不排期」的提案按 completed 关掉，它会显示成 `Done`，后来者会误以为已经交付；`Duplicate` 要指向原单。**不要把「分拆出子项」当成验收**：还有未完成子项时原 Issue 保持开着。

## PR 的状态

```mermaid
flowchart LR
    A["Draft PR<br/>用 Refs 引用 Issue"] -->|"自审最终差异<br/>正文写验证结果"| B["Ready for review<br/>在 Reviewers 请求评审"]
    B --> C{"评审与 CI"}
    C -->|"有意见"| A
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

评审请求的操作约定：

- **正式请求在 Reviewers。** 转 Ready 后在 PR 右侧 Reviewers 里添加评审人；评论里 `@` 只用来补充「各自要看什么」，不代替正式请求。
- **一次请多人**：在一条 PR 评论里 `@` 多位同事，并写清各自要看什么，例如「@A 看接口行为，@B 看测试覆盖」。受邀同事在 PR 上提交评审。
- **修改后重新请求**：按意见修改并推送后，在 PR 右侧 Reviewers 找到已提交评审的人，点该行右侧的圆形箭头 Re-request review。范围变化较大时在评论里说明改了什么。
- **改范围要重请**：改动超出原评审范围时，先说明再重新请求，不要默认原批准仍然有效。
- **已批准不等于可合并**：还要当前 head 的检查通过、没有未解决的评审意见、没有冲突。

## 什么时候可以关闭

关闭 Issue 意味着「这件事的承诺已经兑现」，不是「代码写完了」。**选 `Done` 就是在关闭 Issue**，所以它不能当普通进度标记用。

| 情况 | 能不能关 | 依据 |
| --- | --- | --- |
| 只需合入、不需要发布或上线 | 能 | PR 已合并，证据已回填 |
| 需要发布或上线 | **验证完成前不能关** | 底线 5；发布或上线后按原验收条件验证并回填结果 |
| 只交付设计或提案 | 能 | **指定批准人已接受固定修订，且本单承诺的交付已验收**；后续实现另开 Issue 并互相链接 |
| 缺陷 | 能 | 修复已上线或已操作完成，按原复现条件验证确认问题消失 |
| 提案被拒绝、撤回或被取代 | 能 | 记录理由后归档，不删除；被取代要链接新提案 |
| 提案暂缓 | 不能 | 补证后重新提审；只有明确不做才归档 |
| 仍有未完成的子项 | 不能 | 拆成子 Issue 或新 Issue 并互相链接，原 Issue 保持开着；**不要把分拆子项当成验收** |

PR 与 Issue 的引用写法：

- **中间步骤用 `Refs #编号`。** 它只是交叉引用，不构成 Development 链接，既不会自动推进状态，也不会在合并时自动关单。
- **只有合入即满足结项条件时才用 `Closes #编号`。**
- **还要发布或上线的一律用 `Refs`，并且不要在 Development 侧栏建立会在合并时自动关单的链接。** 合并已链接的 PR 到默认分支会自动关闭对应 Issue（closing keyword 与手动 Development 链接都会）；closing keyword 只在 PR 目标是默认分支时生效，目标不是默认分支时关键字被忽略、不建链接。

## 常用查询

把「谁欠谁一个动作」变成一条可以直接粘贴的查询，不用靠记忆、通知或翻列表。在仓库的 Issues／Pull requests 页面把整条粘进搜索框即可。日期写 ISO 格式，可以直接复制，例如 `updated:<2026-12-05` 表示 12 月 5 日之前更新过。

**`updated:` 统计任意更新**（评论、改标签、改状态都算），**不等于进入评审的时间**；要判断「有没有实质讨论」得人工看。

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
| `is:issue is:open label:proposal` | 全部在审提案。**标签未创建或没贴标签时查不到**——实测 `#1` 没有标签，`label:proposal` 返回 0 |
| `is:issue is:open type:Task` | 标签建好前的兜底：组织治理仓的提案目前都是 `Task` 且无标签，再人工看正文首行的「提案结论」 |
| `is:issue is:open label:proposal -label:proposal/accepted -label:proposal/rejected -label:proposal/not-plan` | 还没出结论的提案（标签创建后才有意义） |

### 按 Issue Type

`type:` 可以筛 Issue Type，**实测可用，但官方搜索文档没有列出这条用法**：`type:Task` 命中 `#1`、`#31`，`type:task` 同样命中（大小写不敏感），`type:Bug` 在没有 Bug 单的仓返回 0，未知值返回 0 而不报错。

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open type:Bug` | 还没关的缺陷 |
| `is:issue is:open type:Feature` | 还没关的功能单 |
| `is:issue is:open type:Task` | 还没关的任务单（含提案、维护、CI 与发布） |

四个坑：

- **`type:issue`／`type:pr` 是老语义**，表示「这是 Issue 还是 PR」，和 `is:` 混用会互相覆盖（实测 `is:issue type:pr` 返回全部 Issue，不是 0）。**Issue／PR 用 `is:` 表达，Issue Type 用 `type:` 表达，不要同时写。**
- **没启用 Issue Type 的旧单搜不到。** 实测 `deep-code-review` 的 23 个 Issue 里只有 1 个有 Type，`type:Task` 只返回 1 条。
- **`has:issueType`／`no:issueType` 实测不可用**（同一仓两者都返回 23），不要写进查询。
- **多值用 `OR` 对 `type:` 不生效**：`(type:Task OR type:Bug)` 实测返回 0，而 `type:Task` 单独用返回 1。

### 无人认领与未排期

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open no:assignee` | 没有负责人的 Issue——球没人接 |
| `is:issue is:open no:milestone` | 没有排期的 Issue |

### 按 Issue 状态

Issue 状态可以用 `status:`、`category:`、`has:status`、`no:status` 搜索（已实测可用；目前是 public preview）。

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open status:"In review"` | 正在等别人评审或审核的 Issue |
| `is:issue is:open category:started` | 进行中的 Issue（`In progress` 与 `In review`） |
| `is:issue is:open no:status` | 还没设状态的旧 Issue——补状态，或确认该仓是否启用了状态 |
| `is:issue is:open -status:Backlog` | 不是 `Backlog` 的 Issue。**注意它会把没有 Status 的旧 Issue 一起捞进来**——官方文档写明包含没有状态的 Issue；实测 `deep-code-review` 23 个 Issue 中 `status:Backlog`=4、`no:status`=1、`-status:Backlog`=19 |
| `is:issue is:open -status:Backlog -no:status` | 已经离开积压、且确实有状态的 Issue（实测 18） |

四条限制：**只匹配 Issue，不匹配 PR**；状态名含空格要加引号（`status:"In review"`）；**写了不存在的状态名会直接报错**（例如 `status:InProgress`），不是返回空结果；`status:` 用在 `is:pr` 上是按提交检查状态过滤（`status:success` 等），和 Issue 状态无关。

### 僵尸清单

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open updated:<2026-12-05` | 长期没有动静的 Issue（把日期换成 30 天前） |
| `is:pr is:open updated:<2026-12-05` | 长期没有动静的 PR |

### 发布核对

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:pr is:merged -label:released` | 全部已合并的 PR——`released` 尚未创建时取反等于「全部」（实测 8=8），要靠人工或 Milestone 核对哪些还没上线 |
| `is:pr is:merged label:<需要发布的标签> -label:released` | 标签方案定下来之后的精确版本 |

`released` 与拟议的 `needs-release` **都不作为开单或结项前提**；`priority/*` 不再计划创建，优先级用原生 `Priority` 字段。**`label:` 不支持通配符**（实测 `label:P*` 返回 0，而 `label:P1` 有结果），所以前缀式标签族——比如参考材料里用的 `svr/*`——不能用一条查询覆盖：要么逐个列出（`label:svr/api,svr/web`，逗号表示「或」），要么改用一个单一标签。**发布核对用哪种标签方案尚未决定**；创建标签前，先用上面第一条加人工核对，不要直接照抄 `label:svr/*`。

按优先级看单目前没有可靠的查询串写法：官方搜索文档没有自定义字段的限定符，实测 `field:Priority` 被忽略（返回全部 Issue）、`priority:High` 返回 0——但本组织还没有任何 Issue 设过 `Priority`，所以这只能说明「现在查不到」，不能证明「不可搜索」。需要按优先级排时用 Issue 列表的字段视图。

## 常见误用

| 现象 | 问题 | 正确做法 |
| --- | --- | --- |
| 提案还在讨论，Issue 已是 `Done` | 把「有结论」当成「已交付」，而且选 `Done` 已经把单关了 | 指定批准人接受固定修订、且本单承诺的交付已验收后才可以关 |
| PR 合并后直接关 Issue | 跳过了发布与生效验证 | 需要发布或上线的保持开着，用 `Refs` 且不建自动关单链接，在原 Issue 或发布单里跟踪 |
| 长期停在 `In review` | 没人知道在等谁 | 提审时 `@` 具体的人并写清要确认什么；等久了在评论里追问或换人 |
| 用标签当结论 | 标签只表示状态，不记录理由 | 结论、理由、批准人写在 Issue 评论与正文里 |
| 把 `-status:Backlog` 当成「已排期清单」 | 它把没有 Status 的旧 Issue 也算进来 | 加 `-no:status`，或先用 `no:status` 把旧单补齐状态 |
| 一个 Issue 挂十几个 PR、跨越多个目标 | 范围不可追踪 | 需要单独跟踪范围、依赖、排期或联调进度时拆子 Issue |

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
