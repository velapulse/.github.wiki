# 自动初审与标签

**v0 草案／待审。** `velapulse-review-bot` 提供审查意见和分类建议，不替代维护者。返回 [Wiki 首页](https://github.com/velapulse/.github/wiki/Home)，参阅 [质量与发布](https://github.com/velapulse/.github/wiki/Quality-and-Release)。

## 启用范围与边界

- App 的安装范围不等于业务启用。由各仓确认准入范围；试点仅处理公开的 `velapulse/deep-code-review`。未准入、已转私有或可见性无法确认的仓，不向模型发送内容，也不写入。外部 fork 不扩大准入范围。
- 审查只将符合准入条件、通过校验的公开 PR 差异发送给选定的外部模型服务。发布产物应关联审查的提交。PR 内容不作为服务指令；没有实际运行测试或读取其他文件，就不宣称已做。Bot 不自动批准、不合并，也不作为合并门禁。
- Issue 和 PR 打标与审查独立。只在新建时按明确的标题标记追加仓库已有的分类标签；不把 Issue 内容送给模型，不覆盖人工标签，不代设优先级，重投也不恢复人工移除的标签。没有明确信号就不贴。

## 本轮验收证据

| 场景 | 结论 |
| --- | --- |
| [Issue #29：标题不含明确类型](https://github.com/velapulse/deep-code-review/issues/29) | 已核实真实重投按 `no_explicit_type` 跳过，未写标签；再次重投去重。 |
| [Issue #30：明确文档类型](https://github.com/velapulse/deep-code-review/issues/30) | 已核实 GitHub 时间线记录由 Bot 追加 `documentation`。 |
| 真实 PR 首评、推送重审、外部 fork | 待验。需要可见的审查及对应提交，比较首次和更新后的结果；Issue 分类通过不能证明 PR 审查有效。 |

Webhook 接收成功不等于业务完成。人要能区分按策略跳过、未完成、执行失败和实际写入；写入结果不明确时，先核对 GitHub 时间线或提交对应的审查，再决定是否重投。快速连续推送可能跳过已经过时的提交，不承诺逐提交审查。

## 暂停与扩仓

当前仅试点仓上线。维护者可以暂停审查但保留打标，或暂停两项；恢复后按真实产物复核。扩仓前，验收各仓能独立停用、暂停后无新写入及标签不覆盖人工决定，并记录试点的误报、漏报、覆盖和耗时；不因组织已安装 App 而批量开启。
