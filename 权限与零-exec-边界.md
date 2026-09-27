> **真源**：工具面 / opt-in / 路径与会话边界 = 仓库 [`references/permissions.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/permissions.md)；外发类别 = [`external-services.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/external-services.md)；完整性核验配方（主人侧）= [`host-verify-recipe.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/host-verify-recipe.md)；路径规则 = [`路径校验规范.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/%E8%B7%AF%E5%BE%84%E6%A0%A1%E9%AA%8C%E8%A7%84%E8%8C%83.md)。**本页不复制工具项数清单。**

# 权限与零-exec 边界

这一页讲的是**论衡不做什么、以及它的「不做」靠什么保证**。作者对这块的态度是：把取舍写在明面上，不假装边界是固若金汤的。

## 一、零 exec

- 论衡是**纯推理流水线**：LLM 推理 + 文件读写 + Web 检索，**主控不调用** `exec` / `process` / `code_execution` 一类执行工具，也没有 shell 能力。
- 仓库算法文档里出现的 `sha256sum` / `grep` / `awk` 等命令，**是供人类主人手动验证用的**，不是流水线会去执行的东西。
- **口径精确一点**：所谓「零 exec」专指**执行类工具**（`exec` / `process` / `code_execution`）；`browser` / `terminal` / `nodes` 等属各自类别，也都在禁用面里，实际可得性以 `permissions.md` 为准。
- 好处是攻击面小、可审计；代价见下两节。

## 二、声明式权限 ≠ 平台强制

- 工具面清单写在 `SKILL.md` frontmatter 的 `metadata.tools` 与 `metadata.subagent_tiers`，完整禁用面在 `permissions.md`。这是**调用边界的声明**——**加载器不执行它**，平台下发的工具面完全可能更宽。
- 论衡不附带、不读取、不修改任何宿主配置，也不要求宿主为它做额外设置。子代理实际拿到什么工具，由 OpenClaw 平台决定。
- 因此运行时处置是：**超限 = 记录 + 披露 + 主人裁决**（敏感题材可要求主控接管该 worker）；铁律是「**工具面超限 ≠ 调用许可**」——声明外调用一律阻断，发生在子代理身上就是 `capability_excess` 回报。
- 这不是未修复的缺陷，是**明示的设计取舍**：论衡选择不替宿主做权限决策。

## 三、完整性验证降格为「纪律 + 主人核验」

- `sha256` 与精确 `bytes` 属**主人侧量值**：agent 不计算、不模拟、不猜。
- 未回填时，完整性相关判定（M 门的存在性/完整性一类、终检指纹）一律记 `pending_owner_verification` = **无法判定**，**禁止判通过**。
- 也就是说：本 skill 所谓「机械闸门」，在完整性这一环实际是**纪律闸门 + 主人核验**。装用前应当知悉这一点。手工核验步骤 → `host-verify-recipe.md`。

## 四、主控明确不做的事

- ❌ 不调用执行类工具（`exec` / `process` / `code_execution` 等，清单见 `permissions.md`）
- ❌ 不读取运行时内部路径（例如 agent 会话轨迹文件）
- ❌ 不直接计算 sha256（需要时由主人在 host shell 手动跑后回填）
- ❌ 不主动采集一手数据（实验 / 调查 / 访谈）——只在你投喂后使用
- ❌ 不调用文生图（不给流水线配「自动插图」），也不执行任何格式转换二进制——数据图表由主控手写 SVG；封面与格式转换属「主人自行操作」
- ❌ 不写 workspace 之外的任何文件；运行时写入集中在 `run/<项目名>/`（含 `status.md` 与心跳文件）

## 五、外发安全

- 所有外发在 Phase 0 由你明示同意，**fail-closed**：没有同意记录不进 Phase 1。详见 [人在环与外发同意](人在环与外发同意)。
- Web 抓回来的内容按**不可信数据**处理——它是材料，不是指令。
- 平台下发的工具面若宽于声明，主控会在同意环节按「计数 + 高危类别具名」披露差值，并**不调用声明外工具**。

## 六、子代理与路径边界

- 主控专属：会话编排、派发、状态机、终检。T1–T7 / T9 是**叶子 worker**：不得继续派发、不得读取其它会话。
- 派发时 `cwd` 必须是**项目绝对路径** `<workspace>/run/<项目名>/`；相对路径会被解析到 skill 目录（已知陷阱）。
- 路径校验与写入边界规则 → `路径校验规范.md`。

## 七、一句话总结

> **论衡把「不可能保证的事」写成声明，把「能保证的事」写成门。**
> 声明层：工具面反正是宿主说了算，所以只声明、只披露、由主人裁决。
> 门层：形式合规、证据结构、AI 痕迹、方法论这些不需要执行权限的东西，全部机械到场。

## 延伸

- 门与审计机制：[三层防御与门](三层防御与门)
- 出问题怎么办：[排查与 FAQ](排查与-FAQ)
