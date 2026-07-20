# GitHub 过程管理规范

本规范定义如何用 GitHub 原生能力管理整个开发过程。不额外引入工具：以 Milestone、Issue、PR、Release 加标签，即可支撑起完整的软件工程过程。

本规范是《软件工程规范》「用 GitHub 承载过程」的落地细则，与《产品设计规范》《架构设计规范》平级、互相引用。

## 一、Milestone

每个 MS 在仓库建一个 Milestone：

- 写清本轮目标。
- 挂上本轮所有 Issue，完成度一眼可见。
- 结束时把已完成的 Issue 整理进 Milestone 说明，形成本轮功能清单。

不同阶段挂载的内容不同：MS1 主要挂战略决策、产品 Proposal、Live Demo 与用户验证记录；MS2 起再挂系统架构与产品 MVP 相关 Issue，并配置 CI。不要为了让 MS1 看起来像开发阶段而提前创建大量实现任务。

> 参考 xgo 的 milestone「XGo v1.7」：<https://github.com/goplus/xgo/milestone/7> —— 目标、挂载 issue、完成度都在一处。

## 二、Issue

Issue 是过程的基本单元，承载三类东西：产品 / 架构的工程文档草稿、任务拆解、设计澄清。要求：

- 背景清楚、目标明确、验收标准清晰。
- 对应一个或少量 PR，范围可控。
- 禁止空泛标题（「优化一下 XX」不算合格 Issue）。

Issue description 自带编辑历史，可承担工程文档的版本管理，无需另起 Wiki。工程文档定稿即只读的规则见《软件工程规范》。

## 三、PR

每个 PR 关联对应的 Issue / 功能，改动可追溯到需求。

### PR 合并标准

一个 PR 达到以下标准才可合并：

- 关联对应 Issue，改动范围与 Issue 一致，不夹带无关改动。
- 通过必要的测试或验证；AI 生成代码尤其要有测试兜底，确保功能可用。
- 作者能讲清这次 PR 的主要改动是什么、为什么这么改。
- 经过 AI 代码质量检查与人工 Review，无方向性问题与明显隐患。
- 不长期堆积：PR 应小而频繁，及时合并，避免累积成几千行无人能 Review 的大改。

> 建议各组结合项目情况开启仓库分支保护规则，并用 PR 校验 action 做合并门禁。细则可在实践中沉淀复用。

### Review 由谁做

PR 的 Review 由助教和导师共同把关，也鼓励学员之间互相 Review。助教负责日常 PR 的方向与改动可理解性把关（是否走了 Issue、改动能否讲清），导师在关键 PR 或关键技术风险上给反馈。

### 设计草案的 Review

产品设计文档、原型（含 Live Demo，即可交互的产品演示）等设计产出，其逐行评审可借助 PR 进行：将设计内容提交为 PR，利用行内评论逐条讨论。该 PR 只用于 Review、**不合并**；讨论定稿后把内容落回对应 Issue，并在 Issue 中附上该 PR 链接，此后 Issue 作为开发的起点与后续跟踪。MS1 Live Demo 的代码同样默认不合入正式工程。

这类草案 PR 与 MS2 起的正式架构、MVP 或功能 PR 不同——后者达到合并标准后会进入主干（见《架构设计规范》）。

## 四、Release

MS1 结束时在 Milestone 说明中汇总战略决策、产品 Proposal、Live Demo 与验证结论，不要求为一次性 Demo 发正式 Release 或 Tag。从 MS2 开始，每个 Milestone 结束发一个 Release，对应可打 Tag 的工程版本；Release 描述列清本轮真实交付的功能与主要工程变化。

> 参考 xgo 的规律发布节奏：v1.7.0 → v1.7.3（<https://github.com/goplus/xgo/releases>），每个版本描述都列清变更。

## 五、标签体系

标签是过程管理的主线——产品设计的决策结果、规格粒度、文档状态，都用标签标记，让整个项目一眼可追溯。以下沿用 xgo 已在用的标签（<https://github.com/goplus/xgo/labels>）：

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

当一个 Proposal 的文字特别长时，可把与某个具体实现相关的部分拆成子任务（xgo 用 `sub-task` 标签），只把相关部分交给 AI 开发，避免上下文过长影响效果。大部分功能说明不长，不必强制拆分。

## 七、看板（可选）

看板（Projects）不作强制。一个 Milestone 的功能通常不多，Milestone 下的 Issue 列表本身就是看板。各组按习惯自选，不作额外要求。
