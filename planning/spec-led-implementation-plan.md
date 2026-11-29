# PLAN-SI-01 r2 按 Spec 直接进入实施

状态为按独立复核意见修订，待复查。技术规划依据 [Spec r1](spec-led-implementation-spec.md) 与 [Global Baseline](baseline-review.md)，现状按 HEAD 1ba2acdf1cdafa19ad4e6b42165cd8d30e3ccf8f 及工作区的讨论与规划文档核对。Spec r1 文件 SHA-256 为 402d38eea61009d13a132f85dc33d297fa25aeec6dacbbb2333008dbec0524cd。

## 现状与影响

当前仓库清单沿用 delta-v1，含 Baseline 指针与 Task 批准，未声明阶段或结构化批准策略。SKILL.md、AGENTS.md 及接入模板约束工作流。阶段项目在 `workflow_lifecycle_gaps` 要求批准 Plan，`implementation_gate` 校验实施范围与授权，`task-gate` 另受 `approval_required` 约束。Strict 还启用 `approval_contract_check` 和可独立设为 strict 的 `approval_sequence_check`。[批准证据合同](../references/checker.md#结构化批准证据合同) · [项目清单](../engineering-manifest.json)

本批实现面为工作流指导、项目规则、接入模板和任务证据。以现有检查器和项目验证命令验证本仓第一轮。采用既有阶段检查或 strict 的项目须先具备相应的项目规则和 checker 支持，才能采用 Spec 授权路径。此工具支持留待相应项目范围明确后处理。

## 实施方案

| 方案 | 对应需求 | 范围与可验证技术路径 |
| --- | --- | --- |
| PL-SI-01 | REQ-SI-01/02 | 在 SKILL.md 介绍适用条件，并在 baseline-linked-artifacts.md 和 implementation-workflow.md 说明规划复核及继续实施的细节。同步本仓 AGENTS.md 的安装器维护段与资产源模板 assets/templates/AGENTS.engineering.md，使两处均按项目已启用的授权路径执行。核对 requirements-interview.md 与 project-agents-clauses.md 的对应条款。复核者独立对照已确认的 Spec、适用 Baseline、工作范围和正式规划内容，核对需求覆盖、事实、任务依赖与正反验证。记录每条实质问题的依据、修订和结论。变更后复查受影响部分，最终结论绑定本批 Plan 与稳定 Task 设计段。 |
| PL-SI-02 | REQ-SI-03 | 本批适用于已有可用 Baseline 且项目规则与实际检查入口接受 Spec 授权的项目。本仓复用现有 task.approval 字段，关联真实用户授权、Spec 版本与覆盖范围的证据。在 Task 另记独立子智能体所复核的 Spec、Baseline、Plan 和稳定 Task 设计段的版本、范围及结论。Task 进度和回执写入设计段之外。开始实施前由智能体核对两份实际证据及适用范围。 |
| PL-SI-03 | REQ-SI-03 | 注册 TASK-SI-01 后按本仓正式入口执行 python scripts/check_project.py --root . --manifest engineering-manifest.json --mode change --base HEAD --task TASK-SI-01，并保留结果及原测试。Legacy 检查器核对声明的 task.approval 状态和证据文件，智能体另行核对 Spec 授权、规划版本和复核语义。使用既有 stage 或 strict 且要求审阅具体 Plan 的项目，按各自审批路径实施，直到项目规则与实际检查入口支持 Spec 授权。 |
| PL-SI-04 | REQ-SI-04 | 把需用户确定的行为、权限、范围或验收写入现有 Task 与决定记录，标明依赖任务和可独立执行的任务。只推进已由实际 Spec 授权和独立复核覆盖的独立工作。受影响步骤等待产品答复或新事实查明，普通技术选择、可查事实和授权范围内的修订由智能体处理。用户决定更新后同步受影响 Spec 和授权，再复核依赖的规划。 |
| PL-SI-05 | REQ-SI-01/02/03/04 | 在 checker.md 和 adoption-lifecycle.md 说明采用条件、现有验证能力和既有审批路径。整理本批任务的影响、迁移与验收记录。兼容能力候选升 MINOR 至 1.17.0，交付时核对 VERSION、SKILL.md、README.md、agents/openai.yaml 与 CHANGELOG.md 的当前版字段。原测试命令用于交付验证。 |

## 启用与恢复

按项目明示授权和实际运行能力采用。本仓第一轮以现有 `task.approval` 记录真实授权，独立复核证据另记。复核者负责规划的版本和语义核对，现有检查器按项目声明运行。已开始的任务如转换路径，从当前受影响工作点满足适用批准条件。历史项目和任务按其实际证据及原入口核验。

本仓的现行控制面规则适用于受保护文件的提交。形成实际差异后，向用户说明直接实施条件与受影响文件。人工审阅确切差异后，才可在适用的提交检查中使用当前一次性批准机制。本地 change 检查验证本轮变更，提交和发布按各自实际授权处理。

执行顺序及验收证据见 [Task r3](spec-led-implementation-task.md)。

## GitHub publication extension / PLAN-SI-01 r3

On 2026-11-29 the user requested publication of the completed 1.17.0 candidate. Target `origin/main`, whose observed tracking SHA is the current base `1ba2acdf1cdafa19ad4e6b42165cd8d30e3ccf8f`. Use normal fast-forward only, after the current staged protected-file diff is reviewed and existing exact-tree gates pass. Do not force-push, create a tag or Release, deploy, or modify another project.

The candidate changes protected workflow instructions, the manifest, version metadata, and release notes. Inspect the exact candidate before supplying the one-run local control-plane approval. Run the unchanged `commit` gate against the staged index and `committed` gate against the resulting commit, including TEST, COMPILE, and GUIDANCE-COMPILE. Verify the remote SHA and report hosted quality or reviewer-environment status separately. The prior 1.16.0 publication request applies only to that historical batch.
