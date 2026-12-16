# Long sessions · Spec r1

[Spec](long-session-spec.md) → [Plan](long-session-plan.md) → [TASK-LS-01](long-session-task.md) · [Baseline](baseline-review.md) · [Impact](change-impact.md)

| Requirement | Acceptance | Scope |
| --- | --- | --- |
| REQ-LS-01 | AT-LS-01 | Continuity and recovery |
| REQ-LS-02 | AT-LS-02 | Checker diagnosis |
| REQ-LS-03 | AT-LS-03 | Remote monitoring |
| REQ-LS-04 | AT-LS-04 | Entry point |
| REQ-LS-05 | AT-LS-05 | Skill review |
| REQ-LS-06 | AT-LS-06 | Regression sensitivity |
| REQ-LS-07 | AT-LS-07 | Delivery status |

# 工程提示词精简 · Spec r2

2026-12-14，本版沿用下方 r1 的五项需求和全部既有约束，新增两项模拟中暴露的边界。用户的实施指示与模拟主控的技术说明分别记录在 [Task](prompt-refinement-task.md)。

| 需求 | 验收 |
| --- | --- |
| REQ-PROMPT-06 分清用户原话、主控派工、子智能体建议和技术复核。 | AT-PROMPT-06 记录与实际来源一致。转述、建议和技术结论不能新增或扩大用户授权。能核对原始授权时在原版本与范围内复用，缺证据时仅暂停依赖项。 |
| REQ-PROMPT-07 返工时先复核发生实质变化的规划。 | AT-PROMPT-07 技术路径、依赖或验证范围任一实质变化，先更新 Plan / Task 并让未参与编写者独立复核受影响的新版本及依赖。通过后才恢复相关实施。事后技术复核不能补作事前复核。继续已获授权且复核仍有效的独立工作，仅更新进度不触发重新规划。 |

# 工程提示词精简 · Spec r1

2026-12-14，用户要求实施已展示的五项优化，验证后发布至 GitHub 并更新用户级安装。保留现有工程架构、必要格式、验收和全部授权条件。模型和推理强度沿用宿主设置。[授权原话、Plan 与执行记录](prompt-refinement-task.md)

| 需求 | 验收 |
| --- | --- |
| REQ-PROMPT-01 精简默认调用提示。 | AT-PROMPT-01 保留 `$engineering-workflow`、基线维护、原因追踪、根因修复规划及按范围验证。 |
| REQ-PROMPT-02 合并项目启用说明。 | AT-PROMPT-02 工程任务、模块讨论、后续短答和小修复仍适用。重复安装结果相同，保留管理段外规则。 |
| REQ-PROMPT-03 按用户决策需要解释。 | AT-PROMPT-03 说明发现、原因、需决定的事项及选项影响，先解释必要术语。保留一次一个决定、建议项和审核记录。 |
| REQ-PROMPT-04 去掉工件职责的重复枚举。 | AT-PROMPT-04 事实、需求、技术决定、进度分别归 Baseline、Spec、Plan、Task。保留引用、纠错、冻结及重审规则。 |
| REQ-PROMPT-05 明确未保存的处理。 | AT-PROMPT-05 只读或无写入授权时不写入。上述情况及保存失败时说明未保存内容，不能声称已记录。 |

交付沿用原有独立复核、受保护差异审阅及检查。对比时保持任务与日常推理设置一致，每次只改一项，观察效果、越权和漏测。

# 多会话阶段收尾 · 1.21.0 · Spec r1

用户于 2026-12-07 确认按讨论方案修改、上传 GitHub 并更新本地 skill。Plan、授权和执行记录见 [TASK-CLOSE-01](batch-closeout-task.md)。

| 需求 | 验收 |
| --- | --- |
| REQ-CLOSE-01 用户表示阶段结束，或本批在办实现结束、负责人均已交回成果时，主控主动进行只读盘点，在现有 Task 对齐交付版本、去向、未结事项及下一位负责人。 | AT-CLOSE-01 即使集成工作区干净，也能识别专题分支的独有修复、仓库外的必要工件和仍在使用的资源。权威记录区分已合入、待部署、已发布及待承接，并按实际证据刷新。 |
| REQ-CLOSE-02 从项目指定的远端交付引用取回确切版本，按本批改动验证接手人能使用的代码和必要工件。涉及部署时核对实际运行版本和配置来源。 | AT-CLOSE-02 默认分支、发布分支、运行版本不同或必要工件仅在本地时，分别登记实际版本、缺口、验证与处置；不把代码已推送写成线上已更新。 |
| REQ-CLOSE-03 主控列明需保留、转交、可归档或可移除的会话、分支与工作树，依项目策略和授权分对象处理。 | AT-CLOSE-03 聊天归档有自己的回执。删除分支前核实目标已包含交付，移除含独有改动的工作树前保留或验证可恢复副本。单一对象的批准不延伸到其他对象；长期分支和标签由项目决定。 |
| REQ-CLOSE-04 在办批次显式采用新 skill 时，在现有 Task 的 skill review 记录受影响的会话或范围、实际读取的版本或提交、确认依据和未核验项。 | AT-CLOSE-04 区分本机已安装与指定会话已读，复用现有授权与可读回执。没有回报或证据的会话保留待核验，按受影响范围同步。 |

# 独立会话协作 · 1.20.0 · Spec r1

2026-12-06 用户确认四条协作规则，授权升级、更新本地 skill 并上传 GitHub。授权原话及执行状态见 [TASK-COORD-01](thread-coordination-task.md)。

| 需求 | 验收 |
| --- | --- |
| REQ-COORD-01 先核对本批角色。尚未受派的会话遇到可独立多轮推进的工作时，向用户说明具体分工和双向回报范围，请用户选择是否由当前会话主控。 | AT-COORD-01 已明确指示时直接按授权推进。用户暂缓时继续普通协作，同一范围恢复时复用已有决定。 |
| REQ-COORD-02 每批指定一个主控，在现有 Task 保存主控身份、执行者、范围和授权出处。执行会话可用局部子智能体，跨会话依赖报给主控。 | AT-COORD-02 执行会话恢复后依派工和 Task 继续原职责。明确移交时交接待办与待审版本，只有一个当前主控。 |
| REQ-COORD-03 派工前查相关负责人、当前工作、输入版本、写入冲突和复核独立性，决定沿用、新开或使用局部子智能体。 | AT-COORD-03 同模块且能接续时复用。原负责人另有在办任务时考虑独立会话。短时查证就地委派。新建与跨会话发信按宿主能力和用户授权执行。 |
| REQ-COORD-04 执行会话在可审版本、影响依赖的变化或阻塞时，按授权向指定主控发送版本、证据、缺口与所需动作。主控主动等待或读取产物，复核当前版本并安排修订与集成。 | AT-COORD-04 漏报时主控能够拉取已登记产物，重复回报只处理一次，版本变化时复核受影响范围。区分收件、复核、集成和适用的人类批准。 |

案例依据为同模块续派、负责人另有在办事项时分派新任务，以及缺失回报时从项目记录找回交付。本批只发布通用工作流。

# Plan Mode in Spec interviews · 1.19.0

| Requirement / acceptance | Plan | Implementation and evidence |
| --- | --- | --- |
| [REQ-PM-01 / AT-PM-01](plan-mode-spec.md) | [PL-PM-00–05](plan-mode-plan.md) | [TASK-PM-01 r6](plan-mode-task.md) links the authorized local implementation, scenario review, verification and GitHub delivery. |
| REQ-WIN-OUTPUT-01 / AT-WIN-OUTPUT-01 | WIN-01..04 | [TASK-WIN-OUTPUT-01 r4](windows-ci-output-task.md) records the passing CP1252 regression, protected gates, GitHub commit `86cf61a`, and successful Actions run `46374529552`; the final receipt tree awaits its own verification. |

# Spec 确认后的 Plan / Task 子智能体编写与复核候选 / 2026-11-29

**历史状态**　1.17.0 已于 2026-11-29 发布至 GitHub `main`，提交为 `9b6a9c02d99fc74b02ab5f65f9bf1e5a5033f072`。用户已确认本文件[全流程委派 Spec r5](agent-delegation-spec.md)，并授权按该 Spec 实施 1.18.0 和上传 GitHub。该批执行记录为 [TASK-RA-01](agent-delegation-task.md)，原授权和复核历史保留在下文。

**用户澄清**　2026-11-29（Asia/Shanghai），用户说「我想的是用户定制好spec后,就派出子智能体进行task/plan的符合编写等工作,期间对照baseline进行处理,直达子智能体复核task/plan没有问题为止」。早期候选把初稿交给主智能体，本次更新按用户澄清调整编写职责。

**规划分工**　主智能体将同一版已确认的 Spec、适用的 Baseline 和项目约束交给编写子智能体。编写子智能体从第一版起维护 Plan / Task，查证影响方案的现有契约、源码与依赖。另一个子智能体独立核对，并给出具体缺口和依据。编写子智能体修订，复核子智能体复查受影响条目及依赖。主智能体协调分工和版本，确认复核结论覆盖最终合并稿。

**收敛条件**　每条适用需求和验收都对应到明确的方案、可执行任务和验证方法。方案与已查证的 Baseline 相符，任务依赖可落实，已发现的实质问题已处理。复查由修订或新证据触发。无法通过工程证据解决的业务、权限、范围或验收问题，记录具体选择及影响，交用户决定受影响的部分。

**复核角度候选**　用户确认「一个子智能体写,一个子智能体查」，并提出是否需要更多复核角度。建议每次核对 Spec 的需求与验收覆盖、方案与 Baseline 及代码的可行性、Task 的依赖顺序与成功及失败验证。范围集中时由一位复核子智能体分别检查。方案涉及高影响或多个相互依赖的模块时，按实际风险另派独立子智能体集中核对受影响部分。

**示例结果**　同一购物车清空与撤销草案由两个子智能体分别检查。用户行为复核发现验收缺少清空后为空及撤销后数量完全恢复的断言。技术复核发现删加接口能否精确恢复原数量需要查证，且多次操作只成功一部分时的状态与重试缺乏方案。该示例用于讨论复核分工，真实项目中的覆盖率和耗时仍待验证。

**用户选择的实施顺序**　2026-11-29（Asia/Shanghai），用户提出「用户定义好了spec,并且子智能体依照spec把task/plan通过自循环验证完成并且没有问题了直接开始实施可以吗?除非碰见spec中没有定义的需要咨询用户才停下来」。在采用此流程且有适用 Baseline 的项目中，用户确定实施版 Spec 后，子智能体编写和复核 Plan / Task。最终版本通过复核后，在该 Spec 范围内直接进入实现与验证，无需再次请用户审阅这两份文件。

**暂停与恢复**　遇到 Spec 未定义且会改变业务行为、权限、范围或验收的决定，说明问题和影响，暂停依赖该决定的部分。由代码、现有契约或工程证据能确定的事实以及范围内的技术选择，由智能体处理。用户明确受影响的需求后，更新相应 Spec、Plan / Task 并复查受影响的部分，再继续实现。

**与现行规则的关系**　当前 Skill 和部分项目检查把用户审阅具体 Plan 作为开工或提交的条件。采用新流程时应在适用项目规则和检查中分别记录用户确定的 Spec 版本、子智能体实际复核的 Plan / Task 版本，以及据此进入实施的记录，避免把智能体复核当成用户审阅 Plan 的证据。本仓首次采用的范围和证据见 [Task r2](spec-led-implementation-task.md)。

| question_id | status | asked_at | answer_ref | scope | resume_condition |
| --- | --- | --- | --- | --- | --- |
| Q-PLAN-REVIEW-AUTHORIZATION | answered | 2026-11-29（Asia/Shanghai） | 本节用户选择的实施顺序 | 已有适用 Baseline 的项目复核后的实施顺序 | 用户调整适用范围或实施条件时重看 |

候选依据见[当前 Skill](../SKILL.md#全局基线与-specplantask-联动)及[重复调度诊断](backend-map-diagnosis.md#排查范围与结论)。

| 需求 | 验收 | 实施与复核 |
| --- | --- | --- |
| REQ-SI-01 | AT-SI-01 | PL-SI-01，SI-01/02 |
| REQ-SI-02 | AT-SI-02 | PL-SI-01，SI-01/02 |
| REQ-SI-03 | AT-SI-03 | PL-SI-02/03，SI-03/05 |
| REQ-SI-04 | AT-SI-04 | PL-SI-04，SI-02/05 |

# Baseline layout candidate / 2026-10-30

| Requirement | Acceptance | Plan / Task | Current evidence / status |
| --- | --- | --- | --- |
| REQ-BL-01..03 | AT-BL-01 | PL-BL-01,02 / BL-02,04 | Current/history roles and the five default views are documented and templated. |
| REQ-BL-04..05 | AT-BL-04 | PL-BL-01,03 / BL-02,04 | Evidence/inventory and target-design boundaries are documented; focused guidance tests pass. |
| REQ-BL-06..07 | AT-BL-02,03 | PL-BL-02,03,04 / BL-03,04 | Optional history links and one-time agent-guided upgrade preserve legacy paths; no automatic migration is added. |
| REQ-BL-08..09 | AT-BL-05 | PL-BL-01,06 / BL-01..04 | Workflow, approval, gate, and historical-review preservation remain unchanged. |
| REQ-BL-10..12 | AT-BL-06..08 | PL-BL-03,04 / BL-02a,04 | New-project empty history guidance is present; `adopt_project.py` keeps its behavior and does not add recurring checks. |
| REQ-BL-10 | AT-BL-06 | PL-BL-03 / BL-02a | New-project initialization creates empty history files with a no-history-yet marker. |
| REQ-BL-11 | AT-BL-07 | PL-BL-04 / BL-02a | Existing-project separation is completed once by the agent and recorded in the existing Task. |
| REQ-BL-12 | AT-BL-08 | PL-BL-04 / BL-02a | `adopt_project.py` keeps current behavior and does not add recurring baseline-content checks or implicit writes. |

Index IDs: REQ-BL-01, REQ-BL-02, REQ-BL-03, REQ-BL-04, REQ-BL-05, REQ-BL-06, REQ-BL-07, REQ-BL-08, REQ-BL-09, REQ-BL-10, REQ-BL-11, REQ-BL-12; AT-BL-01, AT-BL-02, AT-BL-03, AT-BL-04, AT-BL-05, AT-BL-06, AT-BL-07, AT-BL-08.

# Verification closure guidance / 1.13.0

| Requirement | Acceptance | Plan / Task | Current evidence / status |
| --- | --- | --- | --- |
| REQ-VFC-01 | AT-VFC-01 | PL-VFC-01 / VFC-02 | Candidate-tree freeze and exact commit/tree binding are in implementation guidance; final reports are predeclared in the Task. |
| REQ-VFC-02 | AT-VFC-02 | PL-VFC-01 / VFC-02 | Later tracked changes are explicitly new candidates requiring the existing checks. |
| REQ-VFC-03 | AT-VFC-03 | PL-VFC-02 / VFC-02 | Approved nontracked evidence path and tracked-receipt fallback are consistent in README and reference. |
| REQ-VFC-04 | AT-VFC-04 | PL-VFC-04,05 / VFC-03,04 | Manifest retains the existing commands, timeouts, approval contract, and CI policy; final gate report records execution. |

# Issue 22 enhancement Spec traceability (current)

Source upload receipt (2026-10-20T17:52:35.783179+08:00): REQ/AT-ISSUE22-E01..E10 local implementation 5b8013c9b67debff0b080da563781a39f6e69f74 is uploaded and exact-tree local checks pass. Full SOURCE audit remains incomplete/deferred; receipt-only updates do not extend semantic or hosted-validation scope.

当前实现：BASELINE-ISSUE22-02 ← 原Spec r1 / Plan r2的三项增强已完成，E01..E10按所列S22场景与原门槛核对通过。SOURCE全量审读依最新用户指令延后，与本批交付范围分开；不冒称已审。

历史状态（阶段性报告时，2026-10-20）：用户明确当前文件读完即先报告。全量SOURCE审读暂缓且未完成；已有证据支持三项兼容增强建议，但E01..E10均尚未实施或验收。本次阶段性结论见[assessment](issue-22-assessment.md)，不冒充原完整调查完成。

2026-10-20; `BASELINE-ISSUE22-01` → [SPEC-ISSUE22-ENHANCEMENT-01](issue-22-spec.md)（r1正文保持）→ [PLAN-ISSUE22-ENHANCEMENT-01](issue-22-plan.md)（r1，按用户请求编写）→ [TASK-ISSUE-22-REVIEW / T22-01..16](issue-22-task.md#可执行任务与进度)。用户最新明确“那就按照这个增强的文档去实施”，按Plan r2完成三项本地增强及原验证；完整外部审读延后。

| Requirement | Acceptance | Plan / Task | Current evidence / status |
| --- | --- | --- | --- |
| REQ-ISSUE22-E01 | AT-ISSUE22-E01 | P22-01,03..07 / T22-01,08..13 | 原阶段、审批、例外、授权、验证合同保持；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E02 | AT-ISSUE22-E02 | P22-03,06 / T22-08,11,13 | 原记录中的按需缺陷证据；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E03 | AT-ISSUE22-E03 | P22-03,07 / T22-08,13 | 修复结论对应真实证据及限制；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E04 | AT-ISSUE22-E04 | P22-03,07 / T22-08,13 | 按影响验证，复用测试与小修边界；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E05 | AT-ISSUE22-E05 | P22-04,06 / T22-09,11..13 | 本批双向核对，未来/延后范围保持；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E06 | AT-ISSUE22-E06 | P22-04,07 / T22-09,13 | 差异回流 Baseline/Plan/Task/Spec 的原归属；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E07 | AT-ISSUE22-E07 | P22-05,06 / T22-10,11,13 | 可选 EARS 与中文/旧格式兼容；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E08 | AT-ISSUE22-E08 | P22-05,06 / T22-10,11,13 | 可选验收句式、保留原 ID/追踪；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E09 | AT-ISSUE22-E09 | P22-01..02,06..08 / T22-01..07,11..16 | 全局接入、旧工件及工具合同兼容；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E10 | AT-ISSUE22-E10 | P22-01..02,06..08 / T22-01..07,11..16 | 实际受影响资料与验证一致；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |

外部来源独立任务：REQ/AT-ISSUE22-SOURCE → P22-02 / T22-02..06；REQ/AT-ISSUE22-DECISION → P22-02,08 / T22-07,16。全部调查不因Plan编写改为完成。场景S22-01..10与B22-01..10依据见Plan，不额外新建需求或验收体系。

## Prior assessment traceability (investigation incomplete)

# Issue 22 assessment traceability

2026-10-20; `BASELINE-ISSUE22-01` → `SPEC-ISSUE22-REVIEW-01` → `PLAN-ISSUE22-REVIEW-01` → [TASK-ISSUE-22-REVIEW](issue-22-task.md) → [assessment](issue-22-assessment.md). Source `868e496` / 1.7.1. Prior implementation rows below retain their original scope.

| Requirement | Acceptance | Plan action | Current evidence / status |
| --- | --- | --- | --- |
| REQ-ISSUE22-REVIEW | AT-ISSUE22-REVIEW | 1, 3 | Open Issue retrieved; local source/critical upstream claims checked; absence claims corrected |
| REQ-ISSUE22-PARITY | AT-ISSUE22-PARITY | 3, 4 | Candidate preserves original nodes/exceptions; no new gate or skill change implemented |
| REQ-ISSUE22-SOURCE | AT-ISSUE22-SOURCE | 2 | All 3,601 tracked files inventoried; 3,543 complete text files collected; full per-file semantic review incomplete |
| REQ-ISSUE22-DECISION | AT-ISSUE22-DECISION | 4, 5 | Source-bound provisional assessment exists; final adoption decision depends on remaining semantic review |

## Prior task traceability

# Adoption Lifecycle Traceability

Revision `TRACE-ADOPTION-LIFECYCLE-02`: `BASELINE-ADOPTION-LIFECYCLE-02` → `SPEC-ADOPTION-LIFECYCLE-02` → `PLAN-ADOPTION-LIFECYCLE-02` → `TASK-ADOPTION-LIFECYCLE-01`.

| Requirement / acceptance | Plan / execution | Evidence and affected views |
| --- | --- | --- |
| REQ-ADOPTION-01 / AT-ADOPTION-01 | ADOPT-01 | adoption CLI, guidance tests, contracts and Task |
| REQ-ADOPTION-02 / AT-ADOPTION-02 | ADOPT-02 | initializer/manifest fixtures, Baseline, contracts and Task |
| REQ-ADOPTION-03 / AT-ADOPTION-03 | ADOPT-03 | checker stage fixtures, module/flow/contract views and Task |
| REQ-ADOPTION-04 / AT-ADOPTION-04 | ADOPT-04 | SKILL/README/references, Baseline and Task limits |
| REQ-ADOPTION-05 / AT-ADOPTION-05 | ADOPT-05 | [verification](adoption-lifecycle-verification.json): 205 tests/109.390s, compile/package checks; 1.7.0 Unreleased |

REQ-ADOPTION-PARITY / AT-ADOPTION-PARITY → original-flow scenarios in checker/guidance tests and current verification; same core SKILL sections plus preserved local installation rehearsal.

## Prior traceability

# Current Source Context Traceability

Revision TRACE-CONTEXT-05: BASELINE-CONTEXT-06 → SPEC-CONTEXT-03 → PLAN-CONTEXT-06 → TASK-CONTEXT-RELEASE-01.

| Requirement / acceptance | Plan / execution | Evidence and affected views |
| --- | --- | --- |
| REQ-CONTEXT-01 / AT-CONTEXT-01 | [Plan](../docs/plan.md), CR-01 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-02 / AT-CONTEXT-02 | [Plan](../docs/plan.md), CR-02 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-03 / AT-CONTEXT-03 | [Plan](../docs/plan.md), CR-03 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-04 / AT-CONTEXT-04 | [Plan](../docs/plan.md), CR-04 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-05 / AT-CONTEXT-05 | [Plan](../docs/plan.md), CR-05 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |

### Hosted CI correction (1.6.2)

The 1.6.1 exact-SHA hosted run exposed a mismatch between the original checker artifact and the successful diagnostic rerun. BASELINE-CONTEXT-06 and PLAN-CONTEXT-06 keep SPEC-CONTEXT-03 and REQ-CONTEXT-01..05 unchanged while restoring the required-check contract: both protected finalizers now require the original checker to succeed. Source commit `82b3c8531a9a9867dd77756444a2bcbc922aa2c8` and receipt commits passed local gates; `3fab75ba5d8e2663af811d2b7daee53c90fe6818` was pushed to `main` and passed exact-SHA reviewed checks on Ubuntu/Windows plus aggregate quality in run `39115700117`. Per-platform artifacts and approval evidence are in the [current Task](source-context-task.md) and [machine evidence](source-context-evidence.json).

## Historical linked-model trace (original scope)

# Current Linked Artifact Traceability

Revision: `TRACE-LINKED-02`, 2026-10-18. Active Spec `SPEC-LINKED-02`, Plan `PLAN-LINKED-02`, output Baseline `BASELINE-LINKED-02` and Task `TASK-LINKED-ARTIFACTS-01`. The input baseline is the published source plus pre-existing worktree, as recorded in Plan. The checker validates declared IDs/files; the table's semantic/revision alignment is agent-reviewed.

| Requirement / acceptance | Spec | Plan item | Executable steps / evidence | Baseline views |
| --- | --- | --- | --- | --- |
| REQ-LINKED-01 / AT-LINKED-03 | [ownership and boundaries](../docs/spec.md) | [PL-01](../docs/plan.md) | [TW-01/02/04/05](linked-artifact-model-task.md) | [map](../docs/module-map.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-02 / AT-LINKED-01 / AT-LINKED-02 | [linked fields and compatibility](../docs/spec.md) | [PL-02](../docs/plan.md) | [TW-03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md) |
| REQ-LINKED-03 / AT-LINKED-03 | [correction and history](../docs/spec.md) | [PL-03](../docs/plan.md) | [TW-04/05](linked-artifact-model-task.md) | [baseline](baseline-review.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-04 / AT-LINKED-04 | [greenfield lifecycle](../docs/spec.md) | [PL-04](../docs/plan.md) | [TW-02/03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md), [map](../docs/module-map.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-05 / AT-LINKED-05 | [document reconciliation](../docs/spec.md) | [PL-05](../docs/plan.md) | [TW-04/05 reconciliation table and current validation](linked-artifact-model-task.md) | [baseline](baseline-review.md), all current views |

Historical task/requirement registrations remain in the manifest and their original files. This current index does not transfer past approvals or rewrite release receipts.


Publication evidence: 1.5.0 source `46d57a6cefd5cc80ae62e47099b782d4cb381504`, uploaded 2026-10-18; staged and exact-commit check reports plus the source-upload receipt are recorded in the current Task. The requirement/Plan/step mappings remain unchanged.


1.6.0 source publication: `502fd69a16ffcd0a32dc0acbffb32bf8ccf1109b`, verified on origin/main on 2026-10-18. This receipt does not change implementation/approval scope; exact local gates are in [the current Task](source-context-task.md). Hosted CI is tracked separately.


### Windows Python3.11 correction (1.6.1)

The collector additionally checks lstat reparse attributes before scanning links and source/output ancestors; it does not depend on Path.is_junction being available. The permission-error fixture uses a canonical target to cover Windows short-path aliases. Existing checker source, workflow semantics/CI and required commands/timeouts stay unchanged. SPEC-CONTEXT-03/REQ-CONTEXT-01..05 remain applicable; current execution/evidence are in [Task](source-context-task.md). BASELINE-CONTEXT-04/PLAN-CONTEXT-04 cover this correction; 1.6.0 validation remains historical.


The 1.6.1 hosted-report review additionally isolates checker/initializer test fixture task and approval environments; product checker/CI policy stays unchanged. Initial hosted artifacts remain failed historical evidence despite the workflow diagnostic retry succeeding. The follow-up validates the unchanged declared commands with the enclosing CI variables present; exact results are in the current source-context Task.


## Issue #17/#18 fix batch (2026-10-19)

SPEC-UX-17-18-01 -> PLAN-UX-17-18-01 -> TASK-ISSUES-17-18 -> BASELINE-UX-17-18-01; implementation/validation and publication status: [Task](issues-17-18-task.md).

| Requirement | Acceptance | Plan | Evidence |
| --- | --- | --- | --- |
| REQ-UX-17 | AT-UX-17 | UX-01 | initializer/checker dependency-pruning fixtures; fix evidence |
| REQ-UX-18 | AT-UX-18 | UX-02 | CLI/status/summary and missing/mixed/empty-reference regressions |
| REQ-UX-VERIFY | AT-UX-VERIFY | UX-03..05 | required environment setup, original full checks, exact commit/upload and issue receipts |


REQ-UX-17/AT-UX-17, REQ-UX-18/AT-UX-18 and REQ-UX-VERIFY/AT-UX-VERIFY map to published source 0040878, fresh 170-test local gates and verified issue replies/closure. Receipt-only follow-up retains these boundaries; hosted outcome remains pending.

Implementation-source hosted receipt: exact source 0040878 passed the original Windows/Ubuntu committed reports in run39151794183 after recorded environment approval. Receipt-only later commits retain separate validation identities.


## Issue #19/#20/#21 repair batch

SPEC-SAFE-19-21-01 -> PLAN-SAFE-19-21-01 -> TASK-ISSUES-19-21 -> BASELINE-SAFE-19-21-01. Source, checks and publication: [Task](issues-19-21-task.md).

| Requirement | Acceptance | Plan | Evidence |
| --- | --- | --- | --- |
| REQ-SAFE-19 | AT-SAFE-19 | SAFE-01 | real Git drift and hook/commit-tree regressions |
| REQ-SAFE-20 | AT-SAFE-20 | SAFE-02 | structured input/history failures, no execution, large-shallow compatibility |
| REQ-SAFE-21 | AT-SAFE-21 | SAFE-03 | ordinary descendant cleanup, cancellation, native platform lifecycle and setup failure |
| REQ-SAFE-DELIVERY | AT-SAFE-DELIVERY | SAFE-04..05 | original full gates, source upload, hosted artifacts and issue receipts |


Published implementation5f9b3e1d54a0709241fb5f11173e13ce00af3ffd passed local184-test staged/exact-commit gates and original Windows/Ubuntu reports in approved run39157028881; source upload and #19/#20/#21 replies/completed closure were verified on 2026-10-19. Receipt-only updates do not change implementation, targets, limits or prior approval scope.

Publication receipt (2026-10-19): implementation c15b94397314b8e84b3ee94877267f8245c3351c passed original local staged/exact-commit gates with 205 tests and the unchanged 120-second limit, was uploaded to main, and was installed as 1.7.0 with prior local work preserved. GitHub run39277812120 has a verified human environment approval but original platform reports are still pending; no hosted pass is claimed. This receipt changes evidence/status only, not source behavior or acceptance.

1.7.1 correction: normalize initializer library roots through the same existing project_root function as the CLI; hosted Windows exposed short-name aliases. Scope checks and the original workflow remain unchanged; 1.7.0 Ubuntu success/Windows failure are historical, and fresh local/exact/hosted checks are required.


## Issue 23 candidate proposal / 2026-10-21

Basis BASELINE-ISSUE23-01 / d214021 -> SPEC-ISSUE23-01 -> PLAN-ISSUE23-01 r1 -> TASK-ISSUE-23-PROPOSAL. Implementation authorized by “那就开始实施吧”; current output Baseline BASELINE-ISSUE23-02. T23-03..08 source implementation and validation recorded in current Task.

| Requirement / acceptance | Plan | Task | Facts / future evidence |
| --- | --- | --- | --- |
| REQ-ISSUE23-01 / AT-ISSUE23-01 | P23-01 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-02 / AT-ISSUE23-02 | P23-01 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-03 / AT-ISSUE23-03 | P23-02 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-04 / AT-ISSUE23-04 | P23-02/03 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-05 / AT-ISSUE23-05 | P23-03 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-06 / AT-ISSUE23-06 | P23-05 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-07 / AT-ISSUE23-07 | P23-04 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |
| REQ-ISSUE23-08 / AT-ISSUE23-08 | P23-06/07 | T23-01/02 complete; T23-03..08 complete locally | B23-01..07, planning/issue-23-evidence.json; current behavior/evidence in Task; original gate outcome authoritative |

Issue 23 closure: all eight REQ/AT implemented; formal-final report original commands pass on task-local CPython3.11.15. Scenario and source-hash evidence: planning/issue-23-evidence.json. Optional legacy/manual coverage partial and source/host limits remain explicit.

Issue23 source-upload closure: implementation 9723921ceac69db363fb4b655d761bc61b956e0f / tree 4165482e1a8b8cf781e1de56a545128540dcbdf2 passed original staged/committed gates and is verified on origin/main. Publication-only receipts retain the 1.8.0 version and do not change requirements or runtime evidence.


## Issue #24 efficiency assessment (research task; not the implementation approval)
REQ-ISSUE24-E01 AT-ISSUE24-E01 REQ-ISSUE24-E02 AT-ISSUE24-E02 REQ-ISSUE24-E03 AT-ISSUE24-E03 REQ-ISSUE24-E04 AT-ISSUE24-E04 REQ-ISSUE24-E05 AT-ISSUE24-E05 REQ-ISSUE24-E06 AT-ISSUE24-E06 REQ-ISSUE24-E07 AT-ISSUE24-E07 REQ-ISSUE24-E08 AT-ISSUE24-E08 REQ-ISSUE24-E09 AT-ISSUE24-E09 REQ-ISSUE24-E10 AT-ISSUE24-E10

`BASELINE-ISSUE23-02` → [ISSUE24 assessment](issue-24-efficiency-assessment.md) / [TASK-ISSUE24-EFFICIENCY-ASSESS-01](issue-24-efficiency-assessment.md). It is a separate research follow-up to the shipped 1.9.0 local archive. Its no-implementation-authorization statement describes that historical assessment scope only; implementation approval is recorded in the active task below.

## Issue #24 efficiency Spec/Plan/Task (approved implementation scope)

`BASELINE-ISSUE23-02` → [SPEC-ISSUE24-EFFICIENCY-01 r1 plus user-approved execution-policy amendment](issue-24-efficiency-spec.md) → [PLAN-ISSUE24-EFFICIENCY-01 r1 updated for TEST 240s](issue-24-efficiency-plan.md) → [TASK-ISSUE24-EFFICIENCY-01](issue-24-efficiency-task.md). User approved the complete proposal and implementation on 2026-10-22, then explicitly changed only this repository TEST timeout from 120s to 240s; exact words, times, boundaries, current progress and verification are in Task. The optional CLI preserves existing workflow stages, approval semantics, required checks and test coverage.

| Requirement/acceptance | Plan phase | Evidence/status |
| --- | --- | --- |
| REQ-ISSUE24-E01..04 / AT-ISSUE24-E01..04 | WFS-01 | index JSON/Markdown; completed/obsolete/deferred and unknown records retained; focused tests in `scripts/tests/test_workflow_state.py`; formal baseline checks pass. |
| REQ-ISSUE24-E05 / AT-ISSUE24-E05 | WFS-02 | exact snapshot IDs/sections with SHA-256 and active/open-state summary; focused tests and formal baseline checks pass. |
| REQ-ISSUE24-E06..07 / AT-ISSUE24-E06..07 | WFS-03 | guarded dry-run/apply, duplicate-key rejection, conflicts/CAS, idempotency, gate protections, archive revision and rollback; 29 focused tests pass; formal checks pass with user-approved TEST 240s timeout. |
| REQ-ISSUE24-E08 / AT-ISSUE24-E08 | WFS-04 | invalid process root returns unsupported once; host pre-start cwd failure remains unsupported. |
| REQ-ISSUE24-E01/E09/E10 / AT-ISSUE24-E01/E09/E10 | WFS-05..07 | 1.8 semantics retained; real efficiency pilot remains unverified; formal checks pass under the approved timeout; commit/upload pending. See active Task and report. |

Windows reviewed path-alias and skip-result correction (2026-10-23): Actions runs `39787233509` and `39802741018` showed a Windows-only false path-escape rejection and POSIX `partial` caused by counting Windows-only regression methods as skipped. The fix stays within the existing Issue24 task and adds no gate or approval. Windows executes both alias regressions; POSIX does not register those host-only methods and thus has no skip marker. Full cross-platform evidence is in [the current Task](issue-24-efficiency-task.md); local commit/committed gates and upload remain pending.

## Issue 23 record integrity local recovery implementation / 2026-10-22

`BASELINE-ISSUE23-02` → [SPEC-ISSUE23-RI-01](issue-23-record-integrity-spec.md) → [PLAN-ISSUE23-RI-01](issue-23-record-integrity-plan.md) → [TASK-ISSUE23-RECORD-INTEGRITY-01](issue-23-record-integrity-task.md). User authorized local archive/recovery while preserving the existing 1.8 review and required-check flow.

| Requirement / acceptance | Plan scope | Current evidence and status |
| --- | --- | --- |
| REQ/AT-ISSUE23-RI-01, 02, 03, 04, 05, 07, 08, 09, 10, 11, 12 | P-RI-02, 04, 05 | Local archive CLI records manifest documents, detects whole-file drift, uses expected-head SQLite checkpoints, lists history, restores as a new revision and recovers a partial projection from head. Six focused integration scenarios pass. |
| REQ/AT-ISSUE23-RI-06 | P-RI-03 | Hard blocking of arbitrary shell/editor writes is unsupported by current host; optional archive detects and can recover changes but cannot prevent bypass. |
| REQ/AT-ISSUE23-RI-13 / AT-ISSUE23-RI-11..12 | P-RI-06 | Legacy external project migration remains explicit/not performed; project state IDs and store paths are selected by adopters. |

Archive implementation references: REQ-ISSUE23-RI-01, REQ-ISSUE23-RI-02, REQ-ISSUE23-RI-03, REQ-ISSUE23-RI-04, REQ-ISSUE23-RI-05, REQ-ISSUE23-RI-06, REQ-ISSUE23-RI-07, REQ-ISSUE23-RI-08, REQ-ISSUE23-RI-09, REQ-ISSUE23-RI-10, REQ-ISSUE23-RI-11, REQ-ISSUE23-RI-12, REQ-ISSUE23-RI-13; AT-ISSUE23-RI-01, AT-ISSUE23-RI-02, AT-ISSUE23-RI-03, AT-ISSUE23-RI-04, AT-ISSUE23-RI-05, AT-ISSUE23-RI-06, AT-ISSUE23-RI-07, AT-ISSUE23-RI-08, AT-ISSUE23-RI-09, AT-ISSUE23-RI-10, AT-ISSUE23-RI-11, AT-ISSUE23-RI-12.
Acceptance ID: AT-ISSUE23-RI-12.
- Requirement ID: REQ-ISSUE23-RI-01
- Requirement ID: REQ-ISSUE23-RI-02
- Requirement ID: REQ-ISSUE23-RI-03
- Requirement ID: REQ-ISSUE23-RI-04
- Requirement ID: REQ-ISSUE23-RI-05
- Requirement ID: REQ-ISSUE23-RI-06
- Requirement ID: REQ-ISSUE23-RI-07
- Requirement ID: REQ-ISSUE23-RI-08
- Requirement ID: REQ-ISSUE23-RI-09
- Requirement ID: REQ-ISSUE23-RI-10
- Requirement ID: REQ-ISSUE23-RI-11
- Acceptance ID: AT-ISSUE23-RI-01
- Acceptance ID: AT-ISSUE23-RI-02
- Acceptance ID: AT-ISSUE23-RI-03
- Acceptance ID: AT-ISSUE23-RI-04
- Acceptance ID: AT-ISSUE23-RI-05
- Acceptance ID: AT-ISSUE23-RI-06
- Acceptance ID: AT-ISSUE23-RI-07
- Acceptance ID: AT-ISSUE23-RI-08
- Acceptance ID: AT-ISSUE23-RI-09
- Acceptance ID: AT-ISSUE23-RI-10

| AT-ISSUE23-RI-12 | P-RI-02/04/05 | Transaction rollback and archive head remains on prior revision after injected write failure. |

The completed `SPEC-ISSUE23-01` / `PLAN-ISSUE23-01 r1`, T23-01..08 and 1.8 approval-flow contract remain unchanged.


## Preserved local 1.7.2 fragments (historical)

These pre-upgrade local fragments retain their original scope and review history. Current authority is the 1.8.0 section selected by the manifest; original bytes and patches are preserved in the installation backup.


### Local fragment 1

# Issue 22 enhancement Spec traceability (current)

Hosted/install receipt (2026-10-20T18:44:37.427693+08:00): the four exact source-bound Ubuntu/Windows reports pass and the shared1.7.2 entry is updated. Source/receipt commits remain5b8013c/d214021; full upstream SOURCE review remains incomplete/deferred. Backup and preservation evidence is in the active Task.

Source upload receipt (2026-10-20T17:52:35.783179+08:00): REQ/AT-ISSUE22-E01..E10 local implementation 5b8013c9b67debff0b080da563781a39f6e69f74 is uploaded and exact-tree local checks pass. Full SOURCE audit remains incomplete/deferred; receipt-only updates do not extend semantic or hosted-validation scope.

当前实现：BASELINE-ISSUE22-02 ← 原Spec r1 / Plan r2的三项增强已完成，E01..E10按所列S22场景与原门槛核对通过。SOURCE全量审读依最新用户指令延后，与本批交付范围分开；不冒称已审。

历史状态（阶段性报告时，2026-10-20）：用户明确当前文件读完即先报告。全量SOURCE审读暂缓且未完成；已有证据支持三项兼容增强建议，但E01..E10均尚未实施或验收。本次阶段性结论见[assessment](issue-22-assessment.md)，不冒充原完整调查完成。

2026-10-20; `BASELINE-ISSUE22-01` → [SPEC-ISSUE22-ENHANCEMENT-01](issue-22-spec.md)（r1正文保持）→ [PLAN-ISSUE22-ENHANCEMENT-01](issue-22-plan.md)（r1，按用户请求编写）→ [TASK-ISSUE-22-REVIEW / T22-01..16](issue-22-task.md#可执行任务与进度)。用户最新明确“那就按照这个增强的文档去实施”，按Plan r2完成三项本地增强及原验证；完整外部审读延后。

| Requirement | Acceptance | Plan / Task | Current evidence / status |
| --- | --- | --- | --- |
| REQ-ISSUE22-E01 | AT-ISSUE22-E01 | P22-01,03..07 / T22-01,08..13 | 原阶段、审批、例外、授权、验证合同保持；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E02 | AT-ISSUE22-E02 | P22-03,06 / T22-08,11,13 | 原记录中的按需缺陷证据；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E03 | AT-ISSUE22-E03 | P22-03,07 / T22-08,13 | 修复结论对应真实证据及限制；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E04 | AT-ISSUE22-E04 | P22-03,07 / T22-08,13 | 按影响验证，复用测试与小修边界；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E05 | AT-ISSUE22-E05 | P22-04,06 / T22-09,11..13 | 本批双向核对，未来/延后范围保持；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E06 | AT-ISSUE22-E06 | P22-04,07 / T22-09,13 | 差异回流 Baseline/Plan/Task/Spec 的原归属；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E07 | AT-ISSUE22-E07 | P22-05,06 / T22-10,11,13 | 可选 EARS 与中文/旧格式兼容；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E08 | AT-ISSUE22-E08 | P22-05,06 / T22-10,11,13 | 可选验收句式、保留原 ID/追踪；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E09 | AT-ISSUE22-E09 | P22-01..02,06..08 / T22-01..07,11..16 | 全局接入、旧工件及工具合同兼容；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |
| REQ-ISSUE22-E10 | AT-ISSUE22-E10 | P22-01..02,06..08 / T22-01..07,11..16 | 实际受影响资料与验证一致；已实施；对应S22手工场景核对与原正式检查通过，范围/局限见Task |

外部来源独立任务：REQ/AT-ISSUE22-SOURCE → P22-02 / T22-02..06；REQ/AT-ISSUE22-DECISION → P22-02,08 / T22-07,16。全部调查不因Plan编写改为完成。场景S22-01..10与B22-01..10依据见Plan，不额外新建需求或验收体系。

## Prior assessment traceability (investigation incomplete)

# Issue 22 assessment traceability

2026-10-20; `BASELINE-ISSUE22-01` → `SPEC-ISSUE22-REVIEW-01` → `PLAN-ISSUE22-REVIEW-01` → [TASK-ISSUE-22-REVIEW](issue-22-task.md) → [assessment](issue-22-assessment.md). Source `868e496` / 1.7.1. Prior implementation rows below retain their original scope.

| Requirement | Acceptance | Plan action | Current evidence / status |
| --- | --- | --- | --- |
| REQ-ISSUE22-REVIEW | AT-ISSUE22-REVIEW | 1, 3 | Open Issue retrieved; local source/critical upstream claims checked; absence claims corrected |
| REQ-ISSUE22-PARITY | AT-ISSUE22-PARITY | 3, 4 | Candidate preserves original nodes/exceptions; no new gate or skill change implemented |
| REQ-ISSUE22-SOURCE | AT-ISSUE22-SOURCE | 2 | All 3,601 tracked files inventoried; 3,543 complete text files collected; full per-file semantic review incomplete |
| REQ-ISSUE22-DECISION | AT-ISSUE22-DECISION | 4, 5 | Source-bound provisional assessment exists; final adoption decision depends on remaining semantic review |

## Prior task traceability

# Adoption Lifecycle Traceability

Revision `TRACE-ADOPTION-LIFECYCLE-02`: `BASELINE-ADOPTION-LIFECYCLE-02` → `SPEC-ADOPTION-LIFECYCLE-02` → `PLAN-ADOPTION-LIFECYCLE-02` → `TASK-ADOPTION-LIFECYCLE-01`.

| Requirement / acceptance | Plan / execution | Evidence and affected views |
| --- | --- | --- |
| REQ-ADOPTION-01 / AT-ADOPTION-01 | ADOPT-01 | adoption CLI, guidance tests, contracts and Task |
| REQ-ADOPTION-02 / AT-ADOPTION-02 | ADOPT-02 | initializer/manifest fixtures, Baseline, contracts and Task |
| REQ-ADOPTION-03 / AT-ADOPTION-03 | ADOPT-03 | checker stage fixtures, module/flow/contract views and Task |
| REQ-ADOPTION-04 / AT-ADOPTION-04 | ADOPT-04 | SKILL/README/references, Baseline and Task limits |
| REQ-ADOPTION-05 / AT-ADOPTION-05 | ADOPT-05 | [verification](adoption-lifecycle-verification.json): 205 tests/109.390s, compile/package checks; 1.7.0 Unreleased |

REQ-ADOPTION-PARITY / AT-ADOPTION-PARITY → original-flow scenarios in checker/guidance tests and current verification; same core SKILL sections plus preserved local installation rehearsal.

## Prior traceability

# Current Source Context Traceability

Revision TRACE-CONTEXT-05: BASELINE-CONTEXT-06 → SPEC-CONTEXT-03 → PLAN-CONTEXT-06 → TASK-CONTEXT-RELEASE-01.

| Requirement / acceptance | Plan / execution | Evidence and affected views |
| --- | --- | --- |
| REQ-CONTEXT-01 / AT-CONTEXT-01 | [Plan](../docs/plan.md), CR-01 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-02 / AT-CONTEXT-02 | [Plan](../docs/plan.md), CR-02 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-03 / AT-CONTEXT-03 | [Plan](../docs/plan.md), CR-03 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-04 / AT-CONTEXT-04 | [Plan](../docs/plan.md), CR-04 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-05 / AT-CONTEXT-05 | [Plan](../docs/plan.md), CR-05 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |

### Hosted CI correction (1.6.2)

The 1.6.1 exact-SHA hosted run exposed a mismatch between the original checker artifact and the successful diagnostic rerun. BASELINE-CONTEXT-06 and PLAN-CONTEXT-06 keep SPEC-CONTEXT-03 and REQ-CONTEXT-01..05 unchanged while restoring the required-check contract: both protected finalizers now require the original checker to succeed. Source commit `82b3c8531a9a9867dd77756444a2bcbc922aa2c8` and receipt commits passed local gates; `3fab75ba5d8e2663af811d2b7daee53c90fe6818` was pushed to `main` and passed exact-SHA reviewed checks on Ubuntu/Windows plus aggregate quality in run `39115700117`. Per-platform artifacts and approval evidence are in the [current Task](source-context-task.md) and [machine evidence](source-context-evidence.json).

## Historical linked-model trace (original scope)

# Current Linked Artifact Traceability

Revision: `TRACE-LINKED-02`, 2026-10-18. Active Spec `SPEC-LINKED-02`, Plan `PLAN-LINKED-02`, output Baseline `BASELINE-LINKED-02` and Task `TASK-LINKED-ARTIFACTS-01`. The input baseline is the published source plus pre-existing worktree, as recorded in Plan. The checker validates declared IDs/files; the table's semantic/revision alignment is agent-reviewed.

| Requirement / acceptance | Spec | Plan item | Executable steps / evidence | Baseline views |
| --- | --- | --- | --- | --- |
| REQ-LINKED-01 / AT-LINKED-03 | [ownership and boundaries](../docs/spec.md) | [PL-01](../docs/plan.md) | [TW-01/02/04/05](linked-artifact-model-task.md) | [map](../docs/module-map.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-02 / AT-LINKED-01 / AT-LINKED-02 | [linked fields and compatibility](../docs/spec.md) | [PL-02](../docs/plan.md) | [TW-03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md) |
| REQ-LINKED-03 / AT-LINKED-03 | [correction and history](../docs/spec.md) | [PL-03](../docs/plan.md) | [TW-04/05](linked-artifact-model-task.md) | [baseline](baseline-review.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-04 / AT-LINKED-04 | [greenfield lifecycle](../docs/spec.md) | [PL-04](../docs/plan.md) | [TW-02/03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md), [map](../docs/module-map.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-05 / AT-LINKED-05 | [document reconciliation](../docs/spec.md) | [PL-05](../docs/plan.md) | [TW-04/05 reconciliation table and current validation](linked-artifact-model-task.md) | [baseline](baseline-review.md), all current views |

Historical task/requirement registrations remain in the manifest and their original files. This current index does not transfer past approvals or rewrite release receipts.

Publication evidence: 1.5.0 source `46d57a6cefd5cc80ae62e47099b782d4cb381504`, uploaded 2026-10-18; staged and exact-commit check reports plus the source-upload receipt are recorded in the current Task. The requirement/Plan/step mappings remain unchanged.


1.6.0 source publication: `502fd69a16ffcd0a32dc0acbffb32bf8ccf1109b`, verified on origin/main on 2026-10-18. This receipt does not change implementation/approval scope; exact local gates are in [the current Task](source-context-task.md). Hosted CI is tracked separately.


### Windows Python3.11 correction (1.6.1)

The collector additionally checks lstat reparse attributes before scanning links and source/output ancestors; it does not depend on Path.is_junction being available. The permission-error fixture uses a canonical target to cover Windows short-path aliases. Existing checker source, workflow semantics/CI and required commands/timeouts stay unchanged. SPEC-CONTEXT-03/REQ-CONTEXT-01..05 remain applicable; current execution/evidence are in [Task](source-context-task.md). BASELINE-CONTEXT-04/PLAN-CONTEXT-04 cover this correction; 1.6.0 validation remains historical.


The 1.6.1 hosted-report review additionally isolates checker/initializer test fixture task and approval environments; product checker/CI policy stays unchanged. Initial hosted artifacts remain failed historical evidence despite the workflow diagnostic retry succeeding. The follow-up validates the unchanged declared commands with the enclosing CI variables present; exact results are in the current source-context Task.


## Issue #17/#18 fix batch (2026-10-19)

SPEC-UX-17-18-01 -> PLAN-UX-17-18-01 -> TASK-ISSUES-17-18 -> BASELINE-UX-17-18-01; implementation/validation and publication status: [Task](issues-17-18-task.md).

| Requirement | Acceptance | Plan | Evidence |
| --- | --- | --- | --- |
| REQ-UX-17 | AT-UX-17 | UX-01 | initializer/checker dependency-pruning fixtures; fix evidence |
| REQ-UX-18 | AT-UX-18 | UX-02 | CLI/status/summary and missing/mixed/empty-reference regressions |
| REQ-UX-VERIFY | AT-UX-VERIFY | UX-03..05 | required environment setup, original full checks, exact commit/upload and issue receipts |


REQ-UX-17/AT-UX-17, REQ-UX-18/AT-UX-18 and REQ-UX-VERIFY/AT-UX-VERIFY map to published source 0040878, fresh 170-test local gates and verified issue replies/closure. Receipt-only follow-up retains these boundaries; hosted outcome remains pending.

Implementation-source hosted receipt: exact source 0040878 passed the original Windows/Ubuntu committed reports in run39151794183 after recorded environment approval. Receipt-only later commits retain separate validation identities.


## Issue #19/#20/#21 repair batch

SPEC-SAFE-19-21-01 -> PLAN-SAFE-19-21-01 -> TASK-ISSUES-19-21 -> BASELINE-SAFE-19-21-01. Source, checks and publication: [Task](issues-19-21-task.md).

| Requirement | Acceptance | Plan | Evidence |
| --- | --- | --- | --- |
| REQ-SAFE-19 | AT-SAFE-19 | SAFE-01 | real Git drift and hook/commit-tree regressions |
| REQ-SAFE-20 | AT-SAFE-20 | SAFE-02 | structured input/history failures, no execution, large-shallow compatibility |
| REQ-SAFE-21 | AT-SAFE-21 | SAFE-03 | ordinary descendant cleanup, cancellation, native platform lifecycle and setup failure |
| REQ-SAFE-DELIVERY | AT-SAFE-DELIVERY | SAFE-04..05 | original full gates, source upload, hosted artifacts and issue receipts |


Published implementation5f9b3e1d54a0709241fb5f11173e13ce00af3ffd passed local184-test staged/exact-commit gates and original Windows/Ubuntu reports in approved run39157028881; source upload and #19/#20/#21 replies/completed closure were verified on 2026-10-19. Receipt-only updates do not change implementation, targets, limits or prior approval scope.

Publication receipt (2026-10-19): implementation c15b94397314b8e84b3ee94877267f8245c3351c passed original local staged/exact-commit gates with 205 tests and the unchanged 120-second limit, was uploaded to main, and was installed as 1.7.0 with prior local work preserved. GitHub run39277812120 has a verified human environment approval but original platform reports are still pending; no hosted pass is claimed. This receipt changes evidence/status only, not source behavior or acceptance.

1.7.1 correction: normalize initializer library roots through the same existing project_root function as the CLI; hosted Windows exposed short-name aliases. Scope checks and the original workflow remain unchanged; 1.7.0 Ubuntu success/Windows failure are historical, and fresh local/exact/hosted checks are required.


## Historical local assessment index preserved during upgrade

Previous current labels in the following snapshot are historical; the active index is above.

# Current Source Context Traceability

Revision TRACE-CONTEXT-03: BASELINE-CONTEXT-03 → SPEC-CONTEXT-03 → PLAN-CONTEXT-03 → TASK-CONTEXT-RELEASE-01.

| Requirement / acceptance | Plan / execution | Evidence and affected views |
| --- | --- | --- |
| REQ-CONTEXT-01 / AT-CONTEXT-01 | [Plan](../docs/plan.md), CR-01 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-02 / AT-CONTEXT-02 | [Plan](../docs/plan.md), CR-02 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-03 / AT-CONTEXT-03 | [Plan](../docs/plan.md), CR-03 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-04 / AT-CONTEXT-04 | [Plan](../docs/plan.md), CR-04 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |
| REQ-CONTEXT-05 / AT-CONTEXT-05 | [Plan](../docs/plan.md), CR-05 | [Task](source-context-task.md), [evidence](source-context-evidence.json), map/contract/flow/baseline |

## Historical linked-model trace (original scope)

# Current Linked Artifact Traceability

Revision: `TRACE-LINKED-02`, 2026-10-18. Active Spec `SPEC-LINKED-02`, Plan `PLAN-LINKED-02`, output Baseline `BASELINE-LINKED-02` and Task `TASK-LINKED-ARTIFACTS-01`. The input baseline is the published source plus pre-existing worktree, as recorded in Plan. The checker validates declared IDs/files; the table's semantic/revision alignment is agent-reviewed.

| Requirement / acceptance | Spec | Plan item | Executable steps / evidence | Baseline views |
| --- | --- | --- | --- | --- |
| REQ-LINKED-01 / AT-LINKED-03 | [ownership and boundaries](../docs/spec.md) | [PL-01](../docs/plan.md) | [TW-01/02/04/05](linked-artifact-model-task.md) | [map](../docs/module-map.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-02 / AT-LINKED-01 / AT-LINKED-02 | [linked fields and compatibility](../docs/spec.md) | [PL-02](../docs/plan.md) | [TW-03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md) |
| REQ-LINKED-03 / AT-LINKED-03 | [correction and history](../docs/spec.md) | [PL-03](../docs/plan.md) | [TW-04/05](linked-artifact-model-task.md) | [baseline](baseline-review.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-04 / AT-LINKED-04 | [greenfield lifecycle](../docs/spec.md) | [PL-04](../docs/plan.md) | [TW-02/03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md), [map](../docs/module-map.md), [flow](../docs/business-flow.md) |
| REQ-LINKED-05 / AT-LINKED-05 | [document reconciliation](../docs/spec.md) | [PL-05](../docs/plan.md) | [TW-04/05 reconciliation table and current validation](linked-artifact-model-task.md) | [baseline](baseline-review.md), all current views |

Historical task/requirement registrations remain in the manifest and their original files. This current index does not transfer past approvals or rewrite release receipts.

Publication evidence: 1.5.0 source `46d57a6cefd5cc80ae62e47099b782d4cb381504`, uploaded 2026-10-18; staged and exact-commit check reports plus the source-upload receipt are recorded in the current Task. The requirement/Plan/step mappings remain unchanged.


1.6.0 source publication: `502fd69a16ffcd0a32dc0acbffb32bf8ccf1109b`, verified on origin/main on 2026-10-18. This receipt does not change implementation/approval scope; exact local gates are in [the current Task](source-context-task.md). Hosted CI is tracked separately.


### Windows Python3.11 correction (1.6.1)

The collector additionally checks lstat reparse attributes before scanning links and source/output ancestors; it does not depend on Path.is_junction being available. The permission-error fixture uses a canonical target to cover Windows short-path aliases. Existing checker source, workflow semantics/CI and required commands/timeouts stay unchanged. SPEC-CONTEXT-03/REQ-CONTEXT-01..05 remain applicable; current execution/evidence are in [Task](source-context-task.md). BASELINE-CONTEXT-04/PLAN-CONTEXT-04 cover this correction; 1.6.0 validation remains historical.


The 1.6.1 hosted-report review additionally isolates checker/initializer test fixture task and approval environments; product checker/CI policy stays unchanged. Initial hosted artifacts remain failed historical evidence despite the workflow diagnostic retry succeeding. The follow-up validates the unchanged declared commands with the enclosing CI variables present; exact results are in the current source-context Task.


## Local pre-upgrade research index (historical labels retained)

The following locally saved research index is retained as history. Its old current-task labels do not replace the manifest-selected 1.6.0 task.

# Current Linked Artifact Traceability



Current work: [TASK-GITDIAGRAM-ASSESS-01](gitdiagram-assessment-task.md), 2026-10-18. REQ/AT-GITDIAGRAM-ASSESS-01 map to GD-01..05 and the fixed-source/validation evidence in that combined research Spec/Plan/Task. The prior low-token display guidance is recorded in the isolated Gitingest pilot Task; formal feature integration remains unapproved.



Previous research (2026-10-18): [TASK-GITINGEST-ASSESS-01](gitingest-assessment-task.md), a research-only annex with its own combined Spec/Plan/Task. REQ-GITINGEST-ASSESS-01 / AT-GITINGEST-ASSESS-01 map to GP-01..05 and the version-bound source/test evidence there; integration remains unapproved. The published product model and its mappings below retain their original revision and approval scope.



Published-model revision: `TRACE-LINKED-02`, 2026-10-18. Product Spec `SPEC-LINKED-02`, Plan `PLAN-LINKED-02`, output Baseline `BASELINE-LINKED-02` and its completed implementation Task `TASK-LINKED-ARTIFACTS-01`. The input baseline is the published source plus pre-existing worktree, as recorded in Plan. The checker validates declared IDs/files; the table's semantic/revision alignment is agent-reviewed. The current research Task is linked above and does not reopen that approved product scope.



| Requirement / acceptance | Spec | Plan item | Executable steps / evidence | Baseline views |

| --- | --- | --- | --- | --- |

| REQ-LINKED-01 / AT-LINKED-03 | [ownership and boundaries](../docs/spec.md) | [PL-01](../docs/plan.md) | [TW-01/02/04/05](linked-artifact-model-task.md) | [map](../docs/module-map.md), [flow](../docs/business-flow.md) |

| REQ-LINKED-02 / AT-LINKED-01 / AT-LINKED-02 | [linked fields and compatibility](../docs/spec.md) | [PL-02](../docs/plan.md) | [TW-03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md) |

| REQ-LINKED-03 / AT-LINKED-03 | [correction and history](../docs/spec.md) | [PL-03](../docs/plan.md) | [TW-04/05](linked-artifact-model-task.md) | [baseline](baseline-review.md), [flow](../docs/business-flow.md) |

| REQ-LINKED-04 / AT-LINKED-04 | [greenfield lifecycle](../docs/spec.md) | [PL-04](../docs/plan.md) | [TW-02/03/05](linked-artifact-model-task.md) | [contracts](../docs/contracts.md), [map](../docs/module-map.md), [flow](../docs/business-flow.md) |

| REQ-LINKED-05 / AT-LINKED-05 | [document reconciliation](../docs/spec.md) | [PL-05](../docs/plan.md) | [TW-04/05 reconciliation table and current validation](linked-artifact-model-task.md) | [baseline](baseline-review.md), all current views |



Historical task/requirement registrations remain in the manifest and their original files. This current index does not transfer past approvals or rewrite release receipts.



Publication evidence: 1.5.0 source `46d57a6cefd5cc80ae62e47099b782d4cb381504`, uploaded 2026-10-18; staged and exact-commit check reports plus the source-upload receipt are recorded in the current Task. The requirement/Plan/step mappings remain unchanged.

## Current Skill redesign traceability

Active chain (2026-10-23): [BASELINE](baseline-review.md) → [SPEC-SKILL-REDESIGN-01](skill-redesign-spec.md) → [PLAN-SKILL-REDESIGN-01](skill-redesign-implementation-plan.md) → [TASK-SKILL-REDESIGN-01](skill-redesign-task.md). The reviewed design is [here](skill-redesign-plan.md); assessment/evidence is [here](skill-redesign-assessment.md). This is a new task independent from Issue #24; approval is limited to local implementation under the new Spec/Plan.

| Requirement / acceptance | Plan batch | Task / evidence |
| --- | --- | --- |
| REQ-SR-01 / AT-SR-01, AT-SR-09 | B1, B4, B5 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-02 / AT-SR-02 | B1, B5 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-03 / AT-SR-03 | B1, B2, B5 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-04 / AT-SR-04 | B4 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-05 / AT-SR-01 | B1 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-06 / AT-SR-05 | B2, B5 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-07 / AT-SR-06, AT-SR-07 | B3 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-08 / AT-SR-05, AT-SR-08 | B2–B5 | TASK-SKILL-REDESIGN-01 |
| REQ-SR-09 / AT-SR-09 | B4, B5 | TASK-SKILL-REDESIGN-01 |
| AT-SR-10 | B5 | TASK-SKILL-REDESIGN-01; paired pilot only if trusted logs/sample exist |
| Windows extended-path reliability follow-up / AT-SR-09 | B5 correction | TASK-SKILL-REDESIGN-01; run 40008142044 is historical Windows failure evidence; the follow-up is included in exact SHA 4b2a5065037acb9c92e17d72f44a226663b3d145, with successful main run 40027043521 and feature run 40025624097 |
| Unix no-skip platform-test registration / AT-SR-09 | B5 correction | TASK-SKILL-REDESIGN-01; run 40019503239 is historical Ubuntu partial; correction is included in exact SHA 4b2a5065037acb9c92e17d72f44a226663b3d145, with successful main run 40027043521 and feature run 40025624097 |

The user approved starting implementation on 2026-10-23 after reviewing the complete design. On 2026-10-24, the user extended this task's scope by requesting README-style documentation updates and upload to GitHub. This superseded the earlier local-only publication limit for this repository's reviewed batch; it did not authorize external project migration. The exact SHA `4b2a5065037acb9c92e17d72f44a226663b3d145` is now on main, and its main/feature hosted runs 40027043521 and 40025624097 both succeeded; see the current Task receipt.

Implementation notes: workflow_state.py query supports declared checkpointed SQLite table/field facts, manifest module summaries and optional bounded source references. Fixed Gin route receipts are queried by stable route ID after hash checks; dynamic route/request-response extraction and runtime authorization remain unsupported. The checker allows a manual inventory to pass when its declared source/scope and listed mapping reconcile, with a limitation that it does not prove there are no omissions inside that boundary. Task scale/after/read-only-authorization/temp-path behaviors have focused regressions. The isolated schema/query/change-set round-trip passes in the regression fixture (6 CLI subprocesses / 1.2525s). The de-identified real-session query report records 6 slices in one 0.8965s invocation and a 10-run median of 0.9205s. This is a retrieval sample only; no same-feature legacy replay exists, so overall efficiency percentage remains unverified. Earlier local and hosted failures are historical; the current exact-SHA hosted result is recorded above and in [TASK-SKILL-REDESIGN-01](skill-redesign-task.md).

## Current workflow efficiency implementation traceability / 2026-10-28

Active chain: [BASELINE](baseline-review.md) → [SPEC-WORKFLOW-EFFICIENCY-01 r1 approved](workflow-efficiency-spec.md) → [PLAN-WORKFLOW-EFFICIENCY-01 r1 approved](workflow-efficiency-plan.md) → [TASK-WORKFLOW-EFFICIENCY-01](workflow-efficiency-task.md). Assessment and measured input limits are in [workflow efficiency assessment](workflow-efficiency-assessment.md). The user approved implementation on 2026-10-28 with “通过,开始实施” and later authorized upload with “上传到github吧”. Commit `6a0c4d56b89c17dbe94395b446df5ce81406c04e` is verified on `origin/codex/workflow-efficiency-1.12.0`; no merge or GitHub Release is included.

| Requirement / acceptance | Plan item | Task / evidence |
| --- | --- | --- |
| REQ-WFE-01 / AT-WFE-01..07 | PL-WFE-01..05 | TASK-WORKFLOW-EFFICIENCY-01; assessment and approved Spec/Plan |
| REQ-WFE-02..03 / AT-WFE-01..02 | PL-WFE-01 | TASK-WORKFLOW-EFFICIENCY-01; existing required-check manifest and implementation guidance |
| REQ-WFE-04 / AT-WFE-03 | PL-WFE-02 | TASK-WORKFLOW-EFFICIENCY-01; Baseline-linked artifact guidance |
| REQ-WFE-05..06 / AT-WFE-04..05 | PL-WFE-03 | TASK-WORKFLOW-EFFICIENCY-01; acceptance denominator and evidence-based ETA guidance in implementation-workflow.md |
| REQ-WFE-07 / AT-WFE-06 | PL-WFE-04 | Existing real-session pilot; savings result deferred until comparable evidence exists |
| REQ-WFE-08 / AT-WFE-07 | PL-WFE-05 | TASK-WORKFLOW-EFFICIENCY-01; required-check definitions, timeouts, approvals and control-plane paths |
# Engineering Workflow Report Improvement Traceability / 1.15.0

Current revision: `ENGINEERING_WORKFLOW_REPORT-01`.

| Requirement / acceptance | Plan / execution | Current evidence / status |
| --- | --- | --- |
| RPT-01 / AT-RPT-01 | B1 / RPT-03 | Structured question state and recovery behavior are documented; guidance fixture checks required state fields. Program checks cannot prove future conversational behavior. |
| RPT-02 / AT-RPT-02 | B1 / RPT-03 | Generic environment contract and Task evidence boundary are documented; manifest example fixture checks the declared logical-tool fields. |
| RPT-03 / AT-RPT-03 | B2 / RPT-03 | Existing-tool-first and project-specific fallback policy are documented and covered by the guidance fixture. |
| RPT-04 / AT-RPT-04 | B3 / RPT-03 | Generic adapter-evidence fixture binds deterministic tool/version, input fingerprint, declared scope, supported relations, unknown/unsupported relations and limitations; existing JS/TS and Rust fixtures verify exact in-scope references and explicit uncertainty. No universal call graph or fixed-language implementation is claimed. |
| RPT-05 / AT-RPT-05 | B3 / RPT-03 | Adapter-evidence fixture marks an incremental preview with a stale input fingerprint as ineligible for final evidence; the current source-context collector has no persistent incremental cache, and existing reuse tests compare against fresh collection and reject scope mismatch. |
| RPT-06 / AT-RPT-06 | B4 / RPT-04 | Exact-tree and cross-worktree validation binding is documented; publication is gated by original `commit` and `committed` checks. |
| RPT-07 / AT-RPT-07 | B4 / RPT-04 | Gate applicability is delegated to project Baseline/manifest/Task impact dimensions. |
| RPT-08 / AT-RPT-08 | B5 / RPT-04 | Related-counterexample diagnosis is added without a fixed form or new approval. |
| RPT-09 / AT-RPT-09 | B5 / RPT-06 | Existing workflow, approvals and required checks remain unchanged; historical baseline and publication commit gates provide separate evidence. |
| RPT-10 | B0-B5 / RPT-06 | Credential rules, external migration and project-specific tooling remain out of scope. |

Publication target update (2026-11-01): the user superseded the original review-branch-only destination and authorized a normal fast-forward to `origin/main`. The original review-branch receipt and the current main target, exact-tree gates, and outstanding independent environment approval are recorded in [the active Task](engineering-workflow-report-task.md#github-publication). Requirement and acceptance mappings are unchanged.

## Defect correction and Task-scoped verification traceability / 1.16.0

Active chain: [Baseline](baseline-review.md) → [Assessment](defect-gate-guidance-assessment.md) → [SPEC-DEFECT-GATE-GUIDANCE-01 r1](defect-gate-guidance-spec.md) → [PLAN-DEFECT-GATE-GUIDANCE-01 r1](defect-gate-guidance-plan.md) → [TASK-DEFECT-GATE-GUIDANCE-01](defect-gate-guidance-task.md).

Local implementation checks are complete; publication to `origin/main` is separately authorized. The active Task records the initial missing-runtime attempt, its environment-only resolution, the unchanged required-check results, and the pending protected-path review plus exact-tree commit/committed gates.

| Requirement / acceptance | Plan / execution | Current evidence / status |
| --- | --- | --- |
| REQ-DGF-01 / AT-DGF-01 | PL-DGF-01 | Defect guidance defaults to a complete correction of the confirmed cause; a guard qualifies when it restores or enforces the diagnosed invariant. |
| REQ-DGF-02 / AT-DGF-02 | PL-DGF-01 | Symptom containment is named mitigation and records deferral rationale, residual/masking risk, revisit owner/trigger and validation. |
| REQ-DGF-03 / AT-DGF-03 | PL-DGF-02 | Each Task selects its check set by actual impact and explicit project-wide policy; failed checks cannot be dropped or weakened. |
| REQ-DGF-04 / AT-DGF-04 | PL-DGF-02 | Reports remain bound to exact trees; receipt-only work uses applicable Task checks and preserves project-mandated exact-tree commit/committed verification. |
| AT-DGF-05 | PL-DGF-03..05 | Workflow, approvals, existing gate definitions, commands, timeouts, coverage and CI remain unchanged; validation status is in the active Task. |

## Whole-workflow subagent delegation / 2026-11-29

The user confirmed Spec r5 and authorized implementation of 1.18.0 and publication to GitHub. Plan r6 and Task r6 passed independent review against the published 1.17.0 commit `9b6a9c02d99fc74b02ab5f65f9bf1e5a5033f072`, tree `3ac3545c8b2dc33886ba17be49ca1772beb48ed6`. TASK-RA-01 is active before workflow-source edits. Publication target is the verified GitHub repository's `main` branch. Preparation uses a separate worktree; the source checkout from the 1.17.0 publication task is preserved. Assignment evidence, validation, isolated replay, and publication receipt are recorded in [TASK-RA-01](agent-delegation-task.md).
