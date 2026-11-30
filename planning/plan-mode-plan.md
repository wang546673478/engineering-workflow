# Plan Mode 辅助 Spec 讨论 Plan r2

用户已确认 [Spec r1](plan-mode-spec.md)。Plan r2 与 Task 的技术规划已通过独立复核。实施与发布的最新授权见 [Task r6](plan-mode-task.md)。

## 依据

- Baseline：[当前事实基线](baseline-review.md)，本次规划输入为 `main` HEAD `cd6c37c31dcef3a6aa447e69b15094990dac24be`，技能版本为 1.18.0。
- Spec：[Plan Mode 辅助 Spec 讨论 r1](plan-mode-spec.md)，2026-11-30 已确认，范围为 REQ-PM-01 / AT-PM-01。
- Task：[TASK-PM-01](plan-mode-task.md)。当前会话是 Default，工具上下文没有可由 skill 调用的模式切换接口。

## 推荐方案

仅修改工程指导、其采用方同步内容、一个既有 guidance contract 测试及版本/变更记录。保留 Plan Mode 的宿主管理边界；宿主未启用该模式时沿用现有需求访谈。讨论结论按 Baseline、Spec、Plan、Task 的现有权威职责保存。会话草案不替代项目记录、用户审核、Spec 确认、实施授权或独立复核。

## 实施步骤

| Plan 项 | Requirements / Acceptance | 拟议变更 | 验收与核对 |
| --- | --- | --- | --- |
| PL-PM-00 | REQ-PM-01 / AT-PM-01 | 首次实施编辑前，依据用户对 Spec r1 的明确实施授权核对范围，引用已通过独立复核的 Plan/Task。若复用 `TASK-PM-01`，先将 Plan 注册到 manifest 并同步 `workflow.active_plan`、Task `artifact_links.plan` / `artifact_revisions.plan`；随后更新 Task 和 manifest 的 `approval_required`、项目适用的授权证据来源/原话/日期/范围及 implementation status。若新建实施 Task，先注册等价信息、计划链接和授权，并将工作流指针切至该 Task。保留原必需检查。 | 用户明确授权实施 Spec r1 后，按授权范围进行指导文件、测试及版本编辑。授权、Plan 链接和 Task/manifest 状态一致后，才使用项目原有 `change` 入口。 |
| PL-PM-01 | REQ-PM-01 / AT-PM-01 | 在 `SKILL.md` 的规划阶段入口说明：仅当宿主提供且当前会话已处于 Plan Mode 时，将其用于需求澄清、方案比较和未决项整理；宿主或 skill 不得被描述为能由工作流强制切换模式；不可用或未启用时继续原访谈流程。 | 逐句对照 Spec，确认条件、回退路径和模式控制者明确，并保留既有需求访谈及审批路径。 |
| PL-PM-02 | REQ-PM-01 / AT-PM-01 | 在 `references/requirements-interview.md` 增加一段聚焦说明，明确 Plan Mode 是讨论辅助；事实、需求、技术决定、问题状态/进度分别进入 Baseline、Spec、Plan、Task。会话计划本身不构成持久记录。恢复或上下文压缩时按已保存工件继续。若宿主限制在该模式中写文件，标明尚未保存的结论，并在可写时及时同步，不能以未落盘会话内容继续声称记录完成。 | 审阅该段与现有 continuous discussion records、one-question loop、module review、延后项恢复和确认/授权规则一致；不新增提问或审核节点。 |
| PL-PM-03 | REQ-PM-01 / AT-PM-01 | 同步可移植条款 `references/project-agents-clauses.md`、模板 `assets/templates/AGENTS.engineering.md` 与本仓 `AGENTS.md` 的受管理区。先检查生成器实际来源和写入范围，再以现有安装器更新受管理区，保留区外项目规则。实施任务获明确授权并登记为当前任务时，将 README 当前实现/验证状态链接切换到该批实施 Task；后续交付仍指向同一有效 Task。若复用 `TASK-PM-01` 则指向该 Task，若另立实施 Task 则指向新 Task。保留 1.18.0 的 `TASK-RA-01` 及其证据为历史状态，不再将其显示为新批次的当前状态。README 的版本信息在 PL-PM-05 更新。 | 用安装器渲染结果核对模板和受管理区一致，确认只存在一个受管理块且区外文本保留。检查采用条款与主技能、访谈引用没有规则冲突；README 当前状态链接与 manifest 当前任务及本批完成状态一致，1.18.0 历史任务仍可追溯。 |
| PL-PM-04 | REQ-PM-01 / AT-PM-01 | 在现有 `scripts/tests/test_guidance.py::test_generic_workflow_contracts_are_documented` 中增加有限的文档契约断言，守住“当前会话已在模式中才使用”“不可用时回退”“权威记录/批准边界不变”三项规则。保持测试发现命令、断言覆盖和 required-check 清单不变。 | 静态断言只证明文档包含必要约束；由人工/独立 review 检查语义完整性，不能将字符串匹配描述为 Plan Mode 的真实宿主执行验证。 |
| PL-PM-05 | REQ-PM-01 / AT-PM-01 | 更新本批的 `VERSION`、`SKILL.md` frontmatter、`README.md`、`agents/openai.yaml` 及 `CHANGELOG.md`。按现行版本政策，新增兼容能力候选分类为 MINOR。当前基点是 1.18.0，且 CHANGELOG 标示 1.18.0 / Unreleased；实施前重新确认该批发布状态。若本项作为独立交付批次，候选目标为 1.19.0 / Unreleased。 | 五个版本呈现位置和 CHANGELOG 目标一致；条目说明新增能力及回退/兼容边界。没有真实发布前不填发布日期，不提交、推送或发布。 |

## 影响范围与保持项

预计修改：`SKILL.md`、`references/requirements-interview.md`、`references/project-agents-clauses.md`、`assets/templates/AGENTS.engineering.md`、`AGENTS.md` 受管理区、`scripts/tests/test_guidance.py`、`README.md`、`VERSION`、`agents/openai.yaml`、`CHANGELOG.md`。执行时还需依本 Task 同步 `engineering-manifest.json`、`planning/traceability.md`、`planning/change-impact.md`；若当前 Baseline 含有受本次指导变更影响的事实摘要，再更新 `planning/baseline-review.md` 中的相应事实。本轮 Plan/Task authoring 不修改这些文件。

不涉及宿主/API 模式切换接口、业务 API、数据库、迁移、检查器实现、required-check 定义/命令/超时、CI/保护策略、外部项目或发布动作。若实际证据显示 README、AGENTS 模板或 Baseline 没有相关重复陈述，可依据真实引用关系缩小修改面并记录理由，不复制整段规则。

## 验证方法

1. 独立 reviewer 对照冻结 Spec、输入 Baseline 和最终 Plan/Task 核验需求覆盖、可执行顺序、授权边界、版本假设和验证方法；发现缺口时修订并复查受影响项。
2. 实施后由主 agent 检查模式条件、回退、权威记录归属、未保存状态、恢复行为和既有审核/授权边界；采用方条款与模板/受管理 `AGENTS.md` 逐项比对。
3. 扩展既有 guidance contract 测试，再运行清单中原样声明的 `TEST`、`COMPILE`、`GUIDANCE-COMPILE`，保留命令、覆盖和超时。运行适用的 skill validator、文档链接/引用、版本一致性与 `git diff --check`。任何失败均保留并诊断，不删减门槛。
4. 用两个标明为模拟的场景核对规则：当前会话处于 Plan Mode 时辅助讨论并保存结论；会话处于 Default 或宿主不提供 Plan Mode 时继续原访谈。另核对中断恢复及未落盘处理。若后续自然获得真实 Plan Mode 会话，可补充真实使用证据；本次 Default 会话和文本演练不证明宿主模式中的实际行为。

本 Spec 不要求 Plan Mode 实际会话作为额外交付门槛，也不新增用户审核轮次或检查器门禁。人工审阅与静态 guidance 测试的证明范围分开陈述。

## 版本与交付边界

版本分类候选为 MINOR，因为这是兼容的新工作流能力。目标版本暂按独立批次 1.19.0 / Unreleased 规划；实施任务开始时须重查当前版本与未发布批次状态，再记录最终 from/to 和同步路径。版本升级不授权提交、推送、创建 Release、部署或修改外部项目。

Plan/Task 已由 agent 独立复核。如用户决定实施，只需明确授权实施 Spec r1 的范围。复用 `TASK-PM-01` 时先按 PL-PM-00 记录该授权。
