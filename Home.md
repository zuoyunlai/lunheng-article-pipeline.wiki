Welcome to the lunheng-article-pipeline wiki!
> ⚠️ **本 wiki 是导读（派生视图），不是真源。** 判据、清单、项数/类数/档位一律以仓库内对应「真源」文件为准；本 wiki 只给结论 + 指针，**不复述易漂移的数字**。发现 wiki 与仓库不一致时，**以仓库为准**。
>
> 对应版本：**v2.14.3**（2026-09-27）。此后版本以 [`CHANGELOG.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/CHANGELOG.md) 首节为准。

# 论衡 · 中文学术 / 深度长文多 Agent 流水线

**一句话**：把一篇长文的生产拆成「派发—取证—立论—成稿—反方攻击—独立审计—人工验收」的流水线，产出带证据底座与人工放行痕迹的交付物。

定位是学术论文 / 商业评论 / 行业分析 / 公众号深度长稿通用；中文特化是设计定位，不是语种限制（产出语言由任务简报显式选择）。

| 我想…… | 去这页 |
|---|---|
| 先确认这东西适不适合我的题 | [定位与适用边界](定位与适用边界) |
| 五分钟后就想跑起来 | [快速开始](快速开始) |
| 看懂角色分工与阶段顺序 | [九角色与阶段](九角色与阶段) |
| 搞明白质量是怎么被兜住的 | [三层防御与门](三层防御与门) |
| 知道哪些节点要我做决定、同意什么外发 | [人在环与外发同意](人在环与外发同意) |
| 摸清它不能做什么、边界在哪 | [权限与零-exec 边界](权限与零-exec-边界) |
| 出问题了 / 常见疑问 | [排查与 FAQ](排查与-FAQ) |

---

## 它长什么样

```
主控（Coordinator）—— 定题 / 拆解 / 派发 / 终检亲完成 / 状态机
  │
  ├─ T1 文献检索 ── 文献卡 [Lxx] ┐
  ├─ T2 数据检索 ── 数据卡 [Dxx] │ 三方真并行、互不干涉
  ├─ T3 案例检索 ── 案例卡 [Cxx] ┘
  │
  ├─ T4 分析员 ── 论证主线 + 反方论证 + 建议图表
  ├─ T5 写手 ──── 初稿（AI 去味）
  ├─ T6 批判伙伴 ── 从反方独立攻击（含主人洞察的版本）
  ├─ T7 审计员 ── 独立审计报告（只审不改）
  └─ T9 同行评审 ── 预演期刊意见（按模式启用）
              ↓
         T8 终检 = 独立角色卡，由主控亲完成、不 spawn
```

三路检索（文献 / 数据 / 案例）是**三角验证**的证据底座：每个论点都要能回答「有没有人研究过 / 量级多大 / 具体怎么发生的」。角色卡全文与阶段顺序 → [九角色与阶段](九角色与阶段)。

---

## 五分钟上手（三件事）

1. **装**：`openclaw skills install @zuoyunlai/lunheng-article-pipeline@2.14.3`（建议 pin 版本），在任意具备子代理派发与检索能力的 agent 里显式触发。skill 本体零 exec，这条命令由主人自己执行。
2. **写任务简报**（100–200 字）：研究问题 / 类型与篇幅 / 需要什么数据文献案例 / 你的深度洞察 / 想防的失败模式。
3. **过两道关**：Phase 0 的「定题确认」与「外部服务同意」各是一个 4 选 1，未同意不会进检索。

之后主控自动派发，你只在四个节点做决策。完整步骤与模板 → [快速开始](快速开始)。

---

## 你要做的决策只有这些

- **两个强同意关卡（fail-closed）**：定题确认 4 选 1、外部服务同意 4 选 1。
- **四个介入节点**：Phase 0 定题 / Phase 2.5 大纲 / Phase 3.5 洞察补充 / Phase 5 终稿验收；每个节点都必须呈现材料并记录明确决策，可选「无补充」，但**不可静默跳过**。

细节与决策词表 → [人在环与外发同意](人在环与外发同意)。

---

## 质量是怎么被兜住的

- **三不原则**：不编造（引用带 URL/DOI、数据带来源年份）、不堆砌（每条材料要答「它支撑哪个论点」）、不重复（先行者检索 + 差异点声明）。
- **三层防御**：M 门（形式合规的自评门）/ F 模式（失败模式叙事）/ G 清单（审计员的质量清单）。
- **独立审计 + 定点修订**：审计员只审不改；修订有轮次上限，耗尽仍有 P0/结构性 P1 就转 **Acknowledged Limitations**（未关闭项搬入 `final/局限性.md`，论文照常交付，不假装完美）。

机制与判据 → [三层防御与门](三层防御与门)。

---

## 边界（先看，避免误期待）

1. **纯 skill、零 exec**：主控不执行 shell；仓库文档里的 `sha256sum` / `grep` 一类命令**仅供人类手动验证**。
2. **完整性验证是人在环**：sha256 与精确字节数属主人侧量值，agent 不算、不模拟；未回填时一律记 `pending_owner_verification`，**禁止判通过**。
3. **权限声明是调用边界，不是平台强制**：工具面清单由宿主平台实际决定，声明外调用即阻断；平台下发面更宽属已知情况，处置 = 记录 + 披露 + 主人裁决。
4. **默认会外发**：检索关键词 / 目标 URL 会送到外部服务，类别与同意记录的真源在仓库；Phase 0 不同意就不进线。
5. **不适用**：理工科推导类、文学创作、新闻快讯、营销软文、需要你未提供的一手数据 —— 以及短文与即时问答（直接找主控写作更划算）。

展开 → [权限与零-exec 边界](权限与零-exec-边界) · [定位与适用边界](定位与适用边界)。

---

## 仓库真源地图（找东西从这张表开始）

> 路径均为仓库相对路径，链接指向 `master` 分支。**下表只指认，不复制内容。**

| 我想知道 | 真源文件 |
|---|---|
| 流程顺序 / 阻断关系（唯一真源） | [`references/_shared/真源/phase-order/`](https://github.com/zuoyunlai/lunheng-article-pipeline/tree/master/references/_shared/%E7%9C%9F%E6%BA%90/phase-order)（`index.yaml`）；装配视图 `phase-order.yaml` 禁手改 |
| 全景节点表的唯一派生视图 | [`pipeline-overview.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/pipeline-overview.md) |
| 核心概念 / 适用边界 / 语言边界 | [`glossary-full.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/glossary-full.md)（子代理精简版 `glossary-core.md`） |
| 权限 / 工具面 / opt-in / 路径边界 | [`permissions.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/permissions.md) |
| 资产路由总表（角色卡 / 模板 / 项目目录 / 核心文档加载时机） | [`asset-index.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/asset-index.md) |
| 外发类别（唯一真源，类别数只在这里声明） | [`external-services.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/external-services.md) |
| 字数分层（T7/T8 共用单一真源） | [`字数判定表.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/%E5%AD%97%E6%95%B0%E5%88%A4%E5%AE%9A%E8%A1%A8.md) |
| 同意关卡 / 人在环决策词表 | [`关键协议.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/%E5%85%B3%E9%94%AE%E5%8D%8F%E8%AE%AE.md) |
| M 门算法 | [`M-Gate-核心.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/M-Gate-%E6%A0%B8%E5%BF%83.md) + 附录 `M-Gate-Algorithm-appendix.md` |
| G 审计清单 / 方法论审计 | [`audit-checklist-quickref.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/audit-checklist-quickref.md) + `方法论-审计清单.md` |
| F 失败模式详解 | [`failure-modes.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/failure-modes.md) |
| 可发表性判据（终检） | [`可发表性判定表.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/%E5%8F%AF%E5%8F%91%E8%A1%A8%E6%80%A7%E5%88%A4%E5%AE%9A%E8%A1%A8.md) |
| 错误友好化 | [`references/errors.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/errors.md) |
| 运行手册 / 派发话术 | [`references/pipeline-readme.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/pipeline-readme.md) + `references/dispatch/` |
| 性能基准（四维实测登记） | [`performance-benchmarks.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/_shared/%E7%9C%9F%E6%BA%90/performance-benchmarks.md) |
| 实战案例库 | [`references/case-studies.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/case-studies.md) |
| 设计与哲学 | [`设计文档.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3.md) · [`设计文档-哲学.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3-%E5%93%B2%E5%AD%A6.md) · [`设计文档-架构.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/references/%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3-%E6%9E%B6%E6%9E%84.md) |
| 版本与变更 | [`CHANGELOG.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/CHANGELOG.md) + [`CHANGELOG-archive.md`](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/CHANGELOG-archive.md) + GitHub Releases |

**核心命题**：*独立角色 + 结构化自评门 > 自我复核*。主控自审是 LLM 的舒适区陷阱，所以把角色拆开、把自评变成结构化核验。

---

## 许可

[MIT](https://github.com/zuoyunlai/lunheng-article-pipeline/blob/master/LICENSE) — Copyright (c) 2026 左运来 (zuoyunlai)。允许商业使用、修改、再分发，需保留版权声明。
