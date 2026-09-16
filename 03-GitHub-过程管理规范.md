# GitHub 过程管理规范

本规范定义如何用 GitHub 原生能力管理整个开发过程。不额外引入工具：以 Milestone、Issue、PR、Release 及标签，即可支撑完整的软件工程过程。

本规范是《软件工程规范》「用 GitHub 承载过程」的落地细则，与《产品设计规范》《架构设计规范》平级、互相引用。

## 一、Milestone

每个 MS 在仓库建一个 Milestone：

- 写清本轮目标。
- 关联本轮所有 Issue，完成度直观可见。
- 结束时把已完成的 Issue 整理进 Milestone 说明，形成本轮功能清单。
- 结束时完成交接：关闭本 Milestone 下已完成的 Issue；未完成的逐条评估，迁移至下一 Milestone 或明确归档（不做的事标记 `Proposal-Denied` / `Proposal-NoPlan`）；同步创建下一 Milestone 并关联对应任务。

> 参考 xgo 的 milestone「XGo v1.7」：<https://github.com/goplus/xgo/milestone/7> —— 目标、关联 Issue、完成度均在一处。

## 二、Issue

Issue 是过程的基本单元，承载三类内容：产品 / 架构的工程文档草稿、任务拆解、设计澄清。要求：

- 背景清楚、目标明确、验收标准清晰。
- 对应一个或少量 PR，范围可控。
- 禁止空泛标题（「优化一下 XX」不构成合格 Issue）。

Issue description 自带编辑历史，可承担工程文档的版本管理，无需另建 Wiki。工程文档定稿即只读的规则见《软件工程规范》。

## 三、PR

每个 PR 关联对应的 Issue / 功能，改动可追溯到需求。

### PR 合并标准

一个 PR 达到以下标准才可合并：

- 关联对应 Issue，改动范围与 Issue 一致，不夹带无关改动。
- 通过必要的测试或验证；AI 生成代码尤其要有测试兜底，确保功能可用。
- 作者能讲清本次 PR 的主要改动是什么、为什么这样改。
- Commit Message 与 PR 描述清晰规范：写明改了什么、为什么，关联对应 Issue。
- 经过 AI 代码质量检查与人工 Review，无方向性问题与明显隐患。
- 不长期堆积：PR 应小而频繁，一个 PR 只解决一件事，及时合并，避免累积成几千行无人能 Review 的大改。

### CI 与分支保护

- **CI（GitHub Actions）**：MS2 起为必备。在 PR 中自动执行项目构建、单元测试与必要的集成测试；主分支及主要 PR 的 CI 状态应为通过，不得在 CI 失败的状态下进入验收。
- **分支保护**：MS1 结束后，由助教 / 导师对主分支启用——PR 合入门禁、至少 1 人 Review 通过、禁止强制推送，确保合入质量。

### Review 由谁做

PR 的 Review 由助教和导师共同把关；组内应形成互审机制，学员之间互相 Review。日常 Review 可借助 AI 工具（如 FennoAI）初筛，但须守住底线：AI Review 提出的意见须处理后再合并，不得置之不理直接合并；无论由谁 Review，作者都须能讲清改动内容（见《软件工程规范》AI 使用红线）。助教负责日常 PR 的方向与改动可理解性把关（是否走了 Issue、改动能否讲清），导师在关键 PR 或关键技术风险上给反馈。

### 设计草案的 Review

产品设计文档、原型（含 live demo，即可交互的原型演示）等设计产出，其逐行评审可借助 PR 进行：将设计内容提交为 PR，利用行内评论逐条讨论。该 PR 只用于 Review、**不合并**；讨论定稿后将内容回填至对应 Issue，并在 Issue 中附该 PR 链接，此后 Issue 作为开发的起点与后续跟踪。

这类草案 PR 与系统架构的空骨架 PR 不同——后者为合并入库的代码（见《架构设计规范》）。

## 四、Release

自 MS2 起，每个 Milestone 结束发一个 Release，对应当轮可打 tag 的版本（可打 tag 的真实版本自 MS2 成立，见《软件工程规范》；MS1 的产出为战略决策与 live demo，不作 Release 要求）。Release 描述应规范：列明本轮交付了哪些功能。

> 参考 xgo 的规律发布节奏：v1.7.0 → v1.7.3（<https://github.com/goplus/xgo/releases>），每个版本描述都列清变更。

## 五、标签体系

标签是过程管理的主线——产品设计的决策结果、规格粒度、文档状态，均以标签标记，使整个项目全程可追溯。以下沿用 xgo 现有的标签（<https://github.com/goplus/xgo/labels>）：

| 维度 | 标签 | 含义 |
| --- | --- | --- |
| 产品设计 | `proposal` | 该 Issue 是一个产品提案 |
| 决策结果 | `Proposal-Accepted` / `Proposal-Denied` / `Proposal-NoPlan` | 提案定稿 / 被拒 / 暂不排期 |
| 规格粒度 | `FullSpec` / `MiniSpec` | 影响面大的完整规格 / 小改动的精简规格 |
| 文档状态 | `Need-Document` / `Documented` | 功能已完成待补**用户文档** / **用户文档**已提供（此处特指用户视角文档，非产品 / 架构等工程文档） |

一个提案的典型生命周期：`proposal` → 讨论 → `Proposal-Accepted` + `FullSpec`（或 `MiniSpec`）→ 开发 → `Need-Document` → 补文档 → `Documented`。

真实样例：

- 被接受（FullSpec）：xgo #2802 Flat Mode <https://github.com/goplus/xgo/issues/2802>
- 被接受（MiniSpec）：xgo #2751 Simplified Enum Type <https://github.com/goplus/xgo/issues/2751>
- 被拒绝：xgo #2667 Command Syntax for defer <https://github.com/goplus/xgo/issues/2667>

被拒绝是正常结果，不是失败——它同样是一次有记录的决策。

## 六、子任务（sub-task）

当一个 Proposal 篇幅很长时，可将与某个具体实现相关的部分拆成子任务（xgo 用 `sub-task` 标签），仅将相关部分交给 AI 开发，避免上下文过长影响效果。大部分功能说明篇幅不长，不必强制拆分。

## 七、看板（可选）

看板（Projects）不作强制。一个 Milestone 的功能通常不多，Milestone 下的 Issue 列表本身就是看板。各组按习惯自选，不作额外要求。

## 八、过程审查

除日常 Review 外，以**抽样审查**方式对各组仓库做工程过程审查，关注四个维度：PR 与 Review、Milestone / Issue、CI 与测试、AI 使用。审查只评价工程过程本身，不评价产品价值、功能数量或技术难度。

- **节奏**：开发中期（如 MS3）进行一轮通报，对问题突出的仓库以评论形式反馈；MS4 收官阶段做正式审计，审计发现的整改项限期完成。
- **测试质量**：测试应覆盖核心逻辑与关键链路，能在代码出错时真正发现问题；不为追求覆盖率数字堆砌简单无效的测试。有前端 / 客户端的项目不应长期处于几乎无测试的状态；条件允许的，补充核心流程 E2E 测试。
- **仓库门面**：README 随项目推进更新，不停留在早期状态；附 CI 状态与测试覆盖率徽章，使质量状态直观可信。

审查中反复出现的高频问题，即《软件工程规范》列明的反例（跳过 Proposal、PR 过大或长期不清理、AI 内容未经理解直接提交、PR / Commit 信息缺失等），记入过程评分。
