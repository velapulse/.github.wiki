# 流程与状态

**`v0.2` 候审稿，未生效。** 本页是基础层：定义提案、Issue、PR 各有哪些状态，谁在什么条件下改状态，什么时候可以关闭，以及怎么用查询串把待办查出来。具体的检查名、命令、发布步骤不在本页。[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)

## 状态存在哪里

| 对象 | 状态载体 | 说明 |
| --- | --- | --- |
| Issue 进展 | Issue 的 **Status** 字段 | 组织已启用 Issue Fields；例如 `#1`、`#31` 当前显示 `status=Backlog`、`type=Task`。Issue 状态目前是 GitHub public preview，行为可能变化。各仓若未显示该字段，由该仓维护者确认是否启用；未启用前用正文首行「状态：…」代替。 |
| Issue 类型 | Issue 的 **Type** 字段 | `Bug`／`Feature`／`Task`。没有 Type 时在正文首行写清性质，不妨碍提交。 |
| 提案结论 | `proposal` 系列标签 | 组织治理仓目前只有 GitHub 默认标签（`bug`、`documentation`、`duplicate`、`enhancement`、`good first issue`、`help wanted`、`invalid`、`question`、`wontfix`），`proposal` 系列尚未创建，`#1` 也没贴任何标签。**创建标签属于设置变更**，须先获准再由有权限的人执行；未创建前用正文首行「状态：草案／已接受／已拒绝／暂不排期」代替。 |
| PR 进展 | PR 自身的 Draft／Ready／Merged | GitHub 原生状态，不另建标签。 |
| 排期 | Milestone 与优先级标签 | Milestone 绑定版本；优先级用 `priority/*` 标签。 |

状态字段与标签只表达「现在在哪一步」，不代表决定结果，也不代替正文里的理由。

## 总览：从提案到上线

```mermaid
flowchart LR
    P["提案 Issue<br/>（按需）"] -->|"方案通过后排期"| I["实现 Issue<br/>In progress"]
    I --> D["Draft PR"]
    D -->|"自审 + 写验证结果"| R["Ready PR"]
    R -->|"CI 通过 + 评审通过"| M["Merged PR"]
    M --> Q{"需要发布或上线？"}
    Q -->|"否"| F["回填证据"]
    Q -->|"是"| S["发布单<br/>Issue 保持 In progress"]
    S -->|"上线并验证"| L["PR 加 released"]
    L --> F
    F --> C["关闭 Issue"]
```

关键约束有三条：**评审通过后才有排期**；**合并之后仍可能停在待发布**；**验证完成前不关闭 Issue**。

## 提案的状态

```mermaid
flowchart LR
    A["起草<br/>正文首行：状态 草案"] --> B["指定负责人<br/>@ 评审人并写清要确认什么"]
    B --> C{"评审意见"}
    C -->|"需要修改"| B
    C -->|"通过"| D["批准人记录结论：接受<br/>状态 已接受"]
    C -->|"不采纳"| E["状态 已拒绝<br/>记录理由"]
    C -->|"本期不做"| N["状态 暂不排期<br/>记录理由与复核条件"]
    C -->|"提案人撤回"| W["状态 已撤回<br/>记录理由"]
    D --> S["排期：Milestone + 优先级"]
    S --> I["进入实现"]
    E --> Z["归档，不删"]
    N --> Z
    W --> Z
```

被拒绝和暂不排期都是正常结果，不是失败。区别在于：拒绝表示方案不成立或不该做；暂不排期表示方案成立但当前不做，要写清什么条件变化后重新审议。撤回由提案人主动提出，同样要记录理由。

评审人评论 `Approved` 只是评审意见，不等于批准。状态变成「已接受」的条件是**批准人亲自留下结论**（接受／拒绝／暂缓），并留下可复核的记录。

## Issue 的状态

```mermaid
flowchart TD
    B["Backlog<br/>尚未安排（可选）"] -->|"已排期"| T["Todo<br/>已计划未开始"]
    T -->|"开始写方案、开发、排查或执行操作"| P["In progress"]
    P -->|"提交评审或提交审核"| R["In review"]
    R -->|"按意见修改，或开始实施"| P
    R -->|"只交付设计，评审通过"| D["Done"]
    P -->|"全部工作已验收"| D
```

| 状态 | 含义 | 进入条件 | 谁改 |
| --- | --- | --- | --- |
| `Backlog` | 记下了，还没排期 | 建单时的默认值；确认短期不做 | 负责人或维护者 |
| `Todo` | 已计划，还没开始 | 进了 Milestone 或明确了优先级 | 负责人或维护者 |
| `In progress` | 正在写方案、开发、排查或执行操作 | 实际动手那一刻 | 负责人 |
| `In review` | 等别人评审或审核 | 方案提审、修复方案提审、需要审核的操作准备好 | 负责人 |
| `Done` | 全部工作已验收 | 见下方「什么时候可以关闭」 | 负责人或维护者 |

两条容易搞错的规则：

- **`In review` 是等别人，不是自己在改。** 收到意见开始修改时回到 `In progress`，改完再提审。
- **只交付设计的提案，评审通过即可 `Done`。** 需要实现或上线的，评审通过后回到 `In progress` 继续做，不能停在 `In review`。

GitHub 另有两个状态由关闭原因自动决定，不需要手动维护：关闭为 completed 得到 `Done`，关闭为 not planned 得到 `Not planned`，关闭为 duplicate 得到 `Duplicate`。**关闭原因要选对**——把「暂不排期」的提案按 completed 关掉，它会显示成 `Done`，后来者会误以为已经交付。

## PR 的状态

```mermaid
flowchart LR
    A["Draft PR<br/>用 ref 引用 Issue"] -->|"自审最终差异<br/>正文写验证结果"| B["Ready for review<br/>请求评审人"]
    B --> C{"评审与 CI"}
    C -->|"有意见"| A
    C -->|"通过且 CI 绿"| D["Merged PR"]
    D --> E{"需要发布或上线？"}
    E -->|"否"| F["回填证据"]
    E -->|"是"| G["进入发布单<br/>关联 Issue 保持 In progress"]
    G -->|"上线并验证"| H["加 released"]
    H --> F
```

| 状态 | 进入前必须成立 | 备注 |
| --- | --- | --- |
| Draft | 改动范围清楚，关联 Issue 已写全名或 `ref #编号` | 开发中默认用 Draft；范围或证据不齐时不要转 Ready |
| Ready for review | 作者已自审最终差异，正文写明实际跑过的命令、环境、结果和未验证的边界 | 跨仓引用写全名，如 `velapulse/deep-code-review#31` |
| Merged | 当前 head 的检查与评审都通过 | 合并不等于发布，也不等于生效 |

评审请求的三条操作约定：

- **一次请多人**：在一条 PR 评论里 `@` 多位同事，并写清各自要看什么，例如「@A 看接口行为，@B 看测试覆盖」。受邀同事在 PR 上提交评审。
- **修改后重新请求**：按意见修改并推送后，在 PR 右侧 Reviewers 找到已提交评审的人，点该行右侧的圆形箭头 Re-request review。范围变化较大时在评论里说明改了什么。
- **改范围要重请**：改动超出原评审范围时，先说明再重新请求，不要默认原批准仍然有效。

## 什么时候可以关闭

关闭 Issue 意味着「这件事的承诺已经兑现」，不是「代码写完了」。

| 情况 | 能不能关 | 依据 |
| --- | --- | --- |
| 只需合入、不需要发布或上线 | 能 | PR 已合并，证据已回填 |
| 需要发布或上线 | **验证完成前不能关** | 底线 5；发布或上线后按原验收条件验证并回填结果 |
| 只交付设计或提案 | 能 | 批准人已留下结论；后续实现另开 Issue 并互相链接 |
| 缺陷 | 能 | 修复已上线或已操作完成，按原复现条件验证确认问题消失 |
| 提案被拒绝或暂不排期 | 能 | 记录理由与复核条件后归档，不删除 |
| 仍有未完成的子项 | 不能 | 拆成子 Issue 或新 Issue 并互相链接，原 Issue 保持开着 |

PR 与 Issue 的引用写法：中间步骤用 `Refs #编号`；只有合入即满足结项条件时才用 `Closes #编号`；还要发布验证的一律用 `Refs`。

## 常用查询

把「谁欠谁一个动作」变成一条可以直接粘贴的查询，不用靠记忆、通知或翻列表。在仓库的 Issues／Pull requests 页面把整条粘进搜索框即可；`<日期>` 换成 ISO 格式，例如 `2026-11-01`。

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
| `is:pr is:open review:required created:<日期>` | 超过某天还没人审——催人清单 |
| `is:pr is:open draft:true` | 还挂着没转 Ready 的 Draft |
| `is:pr is:open review:approved` | 已批准但还没合——可合并队列 |

### 提案

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open label:proposal` | 全部在审提案 |
| `is:issue is:open label:proposal -label:proposal/accepted -label:proposal/rejected -label:proposal/not-plan` | 还没出结论的提案 |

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
| `is:issue is:open -status:Backlog` | 已经离开积压的 Issue |

三条限制：**只匹配 Issue，不匹配 PR**；状态名含空格要加引号（`status:"In review"`）；**写了不存在的状态名会直接报错**（例如 `status:InProgress`），不是返回空结果。另外 `status:` 用在 `is:pr` 上是按提交检查状态过滤（`status:success` 等），和 Issue 状态无关。

### 僵尸清单

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:issue is:open updated:<日期>` | 长期没有动静的 Issue |
| `is:pr is:open updated:<日期>` | 长期没有动静的 PR |

### 发布核对

| 查询串 | 回答什么问题 |
| --- | --- |
| `is:pr is:merged label:<需要发布的标签> -label:released` | 合并了、标记为需要发布、但还没上线——防「以为上线了其实没上」 |

标签 `proposal`、`proposal/accepted`、`proposal/rejected`、`proposal/not-plan`、`priority/*`、`released` 目前尚未创建，创建前相关查询返回空。

**`label:` 不支持通配符**（实测 `label:P*` 返回 0，而 `label:P1` 有结果）。所以前缀式标签族——比如参考材料里用的 `svr/*`——不能用一条查询覆盖：要么逐个列出（`label:svr/api,svr/web`，逗号表示「或」），要么改用一个单一标签。**发布核对用哪种标签方案尚未决定**；创建标签前，这条查询先填实际标签名，不要直接照抄 `label:svr/*`。

## 常见误用

| 现象 | 问题 | 正确做法 |
| --- | --- | --- |
| 提案还在讨论，Issue 已是 `Done` | 把「有结论」当成「已交付」 | 只交付设计时，批准通过后才可以 `Done`，并写清后续实现另开 |
| PR 合并后直接关 Issue | 跳过了发布与生效验证 | 需要发布或上线的保持开着，在发布单里跟踪 |
| 长期停在 `In review` | 没人知道在等谁 | 提审时 `@` 具体的人并写清要确认什么；等久了在评论里追问或换人 |
| 用标签当结论 | 标签只表示状态，不记录理由 | 结论、理由、批准人写在 Issue 评论与正文里 |
| 一个 Issue 挂十几个 PR、跨越多个目标 | 范围不可追踪 | 需要单独跟踪范围、依赖、排期或联调进度时拆子 Issue |

[返回组织 Wiki](https://github.com/velapulse/.github/wiki/Home)
