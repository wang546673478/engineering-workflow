# TASK-PM-01 · Plan Mode 辅助 Spec 讨论与实施 · Task r6

## 当前状态与范围

2026-11-30（Asia/Shanghai），用户说「那行按照这个方式我们来定制spec吧」，随后审核并确认「我已经审核通过了」。2026-11-30，用户又明确说「按 Spec r1 实施,然后上传GitHub」。Spec r1 已冻结，Plan r2 和 Task 设计 r4 已通过独立复核；该新指令授权在其范围内实施并发布。

本任务覆盖 REQ-PM-01 / AT-PM-01、已确认的 [Spec r1](plan-mode-spec.md) 和独立复核通过的 [Plan r2](plan-mode-plan.md)，包含本仓指导、采用方和测试更新、版本 1.19.0 记录及用户要求的 GitHub 发布。保持既有授权流程和必需检查，不修改 checker、CI/保护策略、宿主模式接口或外部项目；不创建 tag/Release、不部署。

当前会话状态为 Default。会话提供的工具中没有可供 skill 调用的模式切换接口。Spec r1 只要求在宿主已将会话置于 Plan Mode 时使用它，模式不可用或未启用时沿用既有访谈。

## 实施与发布授权

- 实施授权：2026-11-30（Asia/Shanghai），用户原话「按 Spec r1 实施,然后上传GitHub」。授权范围为按 Spec r1 的 REQ-PM-01 / AT-PM-01 及独立复核通过的 Plan r2 修改本仓工程指导、同步采用条款与生成模板、扩展现有 guidance contract 测试，并同步版本和变更记录。
- 发布授权：同一用户指令授权上传该实现至配置的 GitHub `origin/main`。本地 remote URL 已读取为 `https://github.com/wang546673478/engineering-workflow.git`。发布前仍须展示确切受保护文件差异、完成项目的 `commit` / `committed` 门禁，并只对经核实的 GitHub URL 和 `main` 做正常 fast-forward。无强推、tag、Release、部署或外部项目修改。
- 实现版本：基点为 GitHub main 的 1.18.0 提交 `cd6c37c31dcef3a6aa447e69b15094990dac24be`。本批增加兼容的访谈指导，版本更新为 1.19.0 / Unreleased。
- 本地实施已完成。待提交版本、人工审阅与远端核验的进度见下文。

## 权威工件

- Baseline：[当前事实基线](baseline-review.md)，输入代码为本地 `main` HEAD `cd6c37c31dcef3a6aa447e69b15094990dac24be`。
- Spec：[Plan Mode 辅助 Spec 讨论 r1，用户已确认](plan-mode-spec.md)。
- Plan：[Plan Mode 辅助 Spec 讨论 Plan r2](plan-mode-plan.md)，独立复核通过。
- Task：本文件。
- Traceability：[追踪索引](traceability.md)。

## 已确认需求与问题状态

| ID | 状态 | 内容 / 影响 |
| --- | --- | --- |
| REQ-PM-01 | confirmed | 宿主提供且当前会话已处于 Plan Mode 时，将其用于需求澄清、方案比较与未决问题整理；否则沿用既有访谈。 |
| AT-PM-01 | confirmed | 讨论状态及时进入对应权威工件。Plan Mode 不构成记录、审核、授权或独立复核证据，不增加流程审核轮次和必需检查。 |

| question_id | status | asked_at | answer_ref | scope | resume_condition |
| --- | --- | --- | --- | --- | --- |
| Q-PM-SCOPE | answered | 2026-11-30 (Asia/Shanghai) | 用户说「那行按照这个方式我们来定制spec吧」 | 为 Spec 讨论纳入宿主管理的 Plan Mode 辅助方式 | 若用户要求改变适用条件或流程边界，再讨论受影响内容 |
| Q-PM-REVIEW | answered | 2026-11-30 (Asia/Shanghai) | 用户说「我已经审核通过了」 | Spec r1 的 REQ-PM-01 与 AT-PM-01 | 已关闭；后续若用户改变范围，再重审受影响条目 |

## Skill review

Checked 2026-11-30（Asia/Shanghai），并在用户授权扩大到实施与 GitHub 发布时重新核对。范围为宿主 Plan Mode 能力、skill 指导及引用、采用条款/模板、文档 contract 测试、版本发布记录和本仓受保护发布门禁。

| Skill | Source / version | Decision | Reason |
| --- | --- | --- | --- |
| engineering-workflow | 本仓 `SKILL.md` 1.18.0；`references/requirements-interview.md`、`references/baseline-linked-artifacts.md`、`references/implementation-workflow.md`、`references/project-agents-clauses.md` | adopted | 本任务的需求、实施、Task 授权和验证/版本边界。 |
| openai-docs | `Codex skills/.system/openai-docs/SKILL.md`；版本未提供 | adopted | 用于核对 Codex/Agent 宿主行为。当前会话模式由宿主上下文提供，工具清单没有模式切换接口。 |
| skill-creator | `Codex skills/.system/skill-creator/SKILL.md`；版本未提供 | adopted | 聚焦更新现有 skill 指令、引用、元数据和结构验证，保留自动发现策略。 |
| tdd | `Shared skills/tdd/SKILL.md`；版本未提供 | not-adopted | 用户未要求 TDD；候选只计划扩展现有 guidance contract 断言，不改可执行行为。 |

## Spec 阶段审核与验证历史

- 独立 reviewer `plan_mode_spec_critic` 对照本轮用户目标复核了 Spec r1、Task 和 manifest 映射。未发现阻塞项；确认适用条件要求当前会话已处于 Plan Mode，文案没有暗示 workflow 可切换模式，没有把草案当作批准或实施授权，且 r5 保持原样。
- 首次直接运行 TEST 时，进程继承了不完整的 `GIT_CONFIG_*` 环境变量，292 项中 137 项因 Git 配置解析失败而报错。随后仅在验证进程中移除这些继承变量，使用 manifest 中相同命令通过 `change` 检查重跑。
- 完整 `change` 检查通过：TEST exit code 0，用时 200.914 秒；COMPILE exit code 0，用时 0.319 秒；GUIDANCE-COMPILE exit code 0，用时 0.311 秒。Manifest、Task gate 和文档范围检查均通过。
- 上述检查结果属于 Spec 阶段记录，绑定当时的验证树，不覆盖本次新增的 Plan r2 与 Task r5。当前 Plan/Task 编写回合没有运行测试、skill validator 或版本同步；后续实施任务需按其最终授权范围运行原有必需检查。

## Plan/Task 规划复核

- 输入：Spec r1、Baseline 1.18.0 at `cd6c37c31dcef3a6aa447e69b15094990dac24be`、当前 SKILL/访谈规则、项目可移植条款、模板、受管理 AGENTS 区、guidance 测试和版本政策。
- 独立 reviewer 对 Plan r1 提出一项非阻塞遗漏：README 当前实现/验证状态链接仍指向 1.18.0 的 `TASK-RA-01`，新批次交付后会陈旧；若复用 `TASK-PM-01` 实施，Plan 也需明确先将 manifest/Task 中的 `approval_required`、授权来源和实施状态同步后再编辑。
- Plan r2 增加实施授权登记步骤，明确 README 当前状态链接切换到新批次有效实施 Task，同时保留 `TASK-RA-01` 为历史记录。除这两项外，Spec r1、实施边界和既有检查政策未改变。
- reviewer `plan_mode_review` 已独立复核 Plan r2 与 Task 设计 r4，结论通过。README 当前状态链接迁移和实施前同步真实授权状态两项发现均已关闭；Plan/Task revision 对应关系一致。
- Task r5 记录了上述独立复核结论，本批规划已完成。没有修改实施文件、manifest、README、测试或版本元数据，也没有运行测试或 skill validator。

## 实施、验证与发布

- PL-PM-01 至 03。分工 `plan_mode_spec_critic` 更新主入口、访谈引用、接入条款和模板。主智能体使用现有安装器刷新本仓 AGENTS 管理区。README 指向本任务，并保留上一批历史链接。
- PL-PM-04 至 05。分工 `plan_mode_review` 扩展既有指导测试并同步版本资料，主智能体同步 SKILL 版本。15 项指导测试通过，复核者单独运行了扩展断言，主智能体在调整 Markdown 标题层级后再运行该测试及 skill validator，均通过。
- `pm_final_review` 以报表导出为例进行文本演练。在只读 Plan Mode 下，记录尚待保存的 CSV 范围及 XLSX 延后条件，恢复写入后按职责同步。在 Default 或宿主不支持时走原有访谈，恢复时复用已保存答复。两个分支均按预期处理。本次真实会话为 Default。
- 影响范围涵盖 skill 指导、采用方、指导契约测试、元数据和治理记录。授权登记检查发现测试模块归属及事实基线遗漏，现已同步。复核清单声明的检查、超时与控制文件路径沿用父版本。
- 最终工作区 change 报告路径为 `work/pm-1.19-change.json`。提交与推送前分别核对人工审阅的暂存差异、原有 commit / committed 门禁和远端 main 的快进关系。各步骤的实际结果保存在报告和交付回执中。
