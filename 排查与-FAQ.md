> **真源**：错误友好化清单 = 仓库 [`references/errors.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/errors.md)（逐类错误给友好提示与处置）；运行手册 = [`references/pipeline-readme.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/pipeline-readme.md)。本页只做入口与常见问答。

# 排查与 FAQ

## 一、先看这里

| 症状 | 去哪 |
|---|---|
| 报错 / 异常中断 | `references/errors.md`（按错误类别给友好化说明与处置） |
| 流程卡住、不知道下一步 | `references/pipeline-readme.md`（运行手册）+ 项目内 `status.md` |
| 稿件质量问题 | `references/_shared/真源/failure-modes.md`（F 模式防御） |
| 审计/判据口径争议 | `references/_shared/真源/audit-checklist-quickref.md`、`pipeline-overview.md` |
| 权限/工具面疑问 | [权限与零-exec 边界](权限与零-exec-边界) + `references/permissions.md` |
| 版本与变更内容 | `CHANGELOG.md` / `CHANGELOG-archive.md` / GitHub Releases |

## 二、常见问答

**Q：论衡能执行 shell 命令吗？**
不能。它是 LLM 推理 + 文件读写 + Web 检索的纯推理流水线。算法文档里的命令是给人类手动验证的。

**Q：错误提示为什么写得那么具体？**
`references/errors.md` 要求每条错误信息按三段式给：**发生了什么 / 为什么 / 怎么解决**，并按 ❌致命 / ⚠️严重 / 💡建议 分级；「执行失败」「请检查」这类没有行动指向的表述属**禁用清单**。类目与分级档位以该文件为准。

**Q：能给我精确字数或哈希值吗？**
不能。精确字数与 sha256 都属**主人本机量值**（论衡零 exec）：主控只给估算并标注误差，需要精确值时由你在本机统计后回填。字数口径与分级 → `references/_shared/真源/字数判定表.md`。

**Q：数据可以用二手转引吗？**
可以，但严格限制：二手转引属最低信任档，必须回溯一次文献并在卡片顶部标注。信任级别用文字取值，颜色标记只用于时效评级——两轴别混。

**Q：稿件会被平台安全扫描拒绝吗？**
可能。论衡的对策是把面向用户的警告放在文件顶部，并以 Phase 0 同意关卡为金标准。若被扫描拦截，先看 `references/errors.md` 对应条目。

**Q：子代理（worker）起不来 / 中途失败怎么办？**
按**单节点故障**处理：主控接管该节点的产出，并在 `status.md` 与交付说明里披露独立性影响（自审残留风险）。不整轮降级、不跳质量门。

**Q：为什么写出来的文件跑到 skill 目录去了？**
`cwd` 传了相对路径。派发时必须传项目绝对路径 `<workspace>/run/<项目名>/`。

**Q：拿不到 token 统计怎么办？**
token 走精确路径（子代理完成事件的 `Stats:` 行 + `session_status`）。拿不到精确值就是平台异常，**不估算、不折中**——估算出来的数字会污染成本口径。

**Q：修订轮次用完了但还有问题？**
转 Acknowledged Limitations：未关闭项搬进 `final/局限性.md`，稿件照常交付并由主人拍板。详见 [三层防御与门](三层防御与门)。

**Q：sha256 为什么一直是 `pending_owner_verification`？**
因为 agent 不算哈希。需要真实值时由主人在 host shell 手动计算后回填；未回填一律记为无法判定，**不判通过**。

**Q：怎么确认自己的副本没被改坏？**
仓库自带校验脚本（`scripts/`，含版本一致性与自审门）。自审门在 commit 态应全 PASS；有 FAIL 先看脚本输出指向的具体条目，别先怀疑环境。开发环境的正式支持面是 **Linux / WSL**。

## 三、求助顺序

1. **概念不懂** → `references/_shared/真源/glossary-full.md`（单一真源；子代理用精简版 `glossary-core.md`）
2. **流程不懂** → `references/pipeline-readme.md`
3. **想找产出长什么样** → `references/case-studies.md`（实战案例库）
4. **质量问题** → `references/_shared/真源/failure-modes.md`
5. **权限与边界** → `references/permissions.md` + [权限与零-exec 边界](权限与零-exec-边界)
6. **还是不行** → 把报错原文、`status.md`、对应的卡片/报告一并发出来，按 `references/errors.md` 的条目对齐原因

> 提醒：本 wiki 是导读。**遇到 wiki 与仓库不一致，以仓库为准**，并把不一致告诉维护者。
