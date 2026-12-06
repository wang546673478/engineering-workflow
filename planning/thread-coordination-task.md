# TASK-COORD-01 · 独立会话协调 · 1.20.0

## 当前状态

已于 2026-12-07（Asia/Shanghai）完成实施、GitHub 发布和本地用户级更新。发布提交为 `0b8fcf211414549fd2a6f87262afba17e974b857`，已审阅树为 `fb993c40d59b2852b98b04fab0d471c3a60b155a`。暂存及提交后检查均通过，GitHub 的 Ubuntu、Windows 和汇总作业通过，仓外新 Codex 进程发现唯一启用的 1.20.0。原始本地收据为 `work/coord-1.20/delivery.json`。[发布提交](https://github.com/wang546673478/engineering-workflow/commit/0b8fcf211414549fd2a6f87262afba17e974b857) · [托管检查](https://github.com/wang546673478/engineering-workflow/actions/runs/47673912373)

依据为 [当前事实基线](baseline-review.md) 与本次实际读到的 1.19.0。`main` 的输入提交是 `1cc75dcb933ada7b9b7efb385cd71ce75adf9007`，Git tree 是 `639dd593e1617ad7d55b1dc236222256a608a9ea`。规划时安装目录就是这份检出，`origin` 指向 `https://github.com/wang546673478/engineering-workflow.git`。工作区的讨论记录由主智能体维护，实施时随本批授权范围整合。

## 实施、发布和本地更新授权

2026-12-06（Asia/Shanghai），用户原话「按照这个进行升级,升级完成上传GitHub,更新本地skill,然后我们在使用过程中看效果」。本次授权指向上述四条确认的规则，覆盖本仓指导、采用模板、验收和工程记录、1.20.0 版本同步、已验证的 GitHub `main` 正常快进，以及同一用户级安装目录的更新。受保护差异按仓库现有规则另行核对其人工审阅与一次性信号。后续真实项目使用可另行形成效果记录，验收以本批场景和仓库门禁为准。

## Plan r2

将跨用户可见独立会话的协作作为按需采用的工程方法。主入口说明何时识别这种工作形态及进入条件，实施引用维护完整操作说明。日常委派仍由同一工程任务中的子智能体承担，合并复核按既有路径执行。宿主的实际工具说明决定如何验证用户授权、调度、读取、等待和发消息。

| Plan 项 | Spec 依据 | 设计与验收方法 |
| --- | --- | --- |
| PL-COORD-01 | REQ-COORD-01 / AT-COORD-01 | 当前会话先核对本批角色。未受派且发现需独立多轮推进的工作时，提出本批分工、接收方与双向回报范围，请用户选择是否由当前会话主控。用户已明确指示时沿用对应范围的原话，暂缓时按普通方式继续，同一范围恢复时查阅 Task 保存的决定。核实来源、会话和方向后依据宿主合同执行。场景验证已明确指示、暂缓和恢复既有决定三条分支。 |
| PL-COORD-02 | REQ-COORD-02 / AT-COORD-02 | 同一交付批次在现有 Task 登记唯一主控会话、执行者、范围和授权出处。派工带批次/任务 ID、目标、主控地址、接收方角色、输入版本、归属资源、交付及复核点。执行会话开始和恢复时核对 Task 与身份，按执行角色工作。新跨会话依赖交回主控，局部子智能体可在原派工范围工作。明确交接后更新 Task 中的主控，并核对在途任务、待审版本和消息方向。场景验证执行端恢复后照原职责工作，以及移交前后分别只有一个当前主控。 |
| PL-COORD-03 | REQ-COORD-03 / AT-COORD-03 | 主控只读取本批相关会话的近期情况，依据模块上下文、当前占用、工作区和版本、资源和复核独立性选择续用、新开或本会话子智能体。只有宿主允许且用户明确要求创建独立任务时调用新建入口。跨会话发信依据用户原话与宿主允许的工具访问，执行者可从可信相关记录核对真实用户授权。场景比较同模块可以接续、负责人有其他在办事项、短时查证，以及独立协作不可用时的回退。 |
| PL-COORD-04 | REQ-COORD-04 / AT-COORD-04 | 执行会话遇可审交付、影响其他工作的变化或需要处理的阻塞时，按宿主与用户授权向指定主控回报交付版本、产物和验证证据、缺口及动作。只有正向派工授权或缺少回报授权时，执行会话将结果登记到 Task 或其链接的产物，供主控读取，本次回报不调用发信工具。主控按 Task 中的交付标识和版本合并同版通知，在工具可用时主动等待或读取，并对照当前产物核对。消息状态、成果复核和用户批准有各自证据。回报未送达时保留落盘结果及送达状态，主控拉取后验收。回报与待审版本不同时保持相应状态，并针对受影响部分核验当前候选。 |
| PL-COORD-05 | 四条需求及验收 | 同步本仓的主入口、实施细节、采用说明和模板。管理块用现有安装器维护，校验渲染结果和区外文本。README 指向本批 Task，保留历史入口。版本按兼容增加的 MINOR 同步 `VERSION`、`SKILL.md`、`README.md`、`agents/openai.yaml` 和 `CHANGELOG.md`。用现有 guidance 测试覆盖容易退化的核心规则，保持测试发现入口及原命令。 |

### 影响范围

- 指导入口与采用视图包括 `SKILL.md`、`references/implementation-workflow.md`、`references/project-agents-clauses.md`、`assets/templates/AGENTS.engineering.md`、本仓 `AGENTS.md` 的管理块及 README。需要回看角色或问题状态时引用现有需求和工件规则，详细操作落在实施引用。
- 验收和元数据包括 `scripts/tests/test_guidance.py` 的指导契约、PL-COORD-05 所列版本位置。清单、当前 Baseline 的受影响事实切片、变更影响及追踪记录随实施同步，新的技术决定和进度分别维护在本文件对应段落。
- 工作流使用宿主现有的读取、等待、创建与发信工具。权限影响为按宿主及用户授权选择操作，项目现有门禁继续适用。公开交付用脱敏场景，实际项目聊天的地址和回执保存在协调该工作的记录中。

## Task 设计 r2

| 步骤 | 依赖和工作 | 完成证据 |
| --- | --- | --- |
| COORD-00 复核和登记 | 独立复查 Plan r2 与 Task 设计 r2。初稿作者按实质问题修订，复核者重查相关条目。主智能体比对冻结的 Spec、基线和实际授权，将本 Task、对应 Baseline/Spec/Plan、追踪与影响关联到 `engineering-manifest.json`，更新活动指针和旧版清单的 `task.approval` 真实证据。源指导编辑前先核对正常 `change` 入口。 | 复核记录含独立复核者、审阅版本和散列、范围、问题处置、结论。清单关联有效且 `required_checks` 为 `TEST`、`COMPILE`、`GUIDANCE-COMPILE`。 |
| COORD-01 实施与接入 | COORD-00 通过。把主入口与引用、接入模板、指导测试分给可隔离的执行者。主智能体维护共享清单、同一工作树整合和版本协调。 | PL-COORD-01 至 05 按职责生效，记录具体分工、版本、改动、结果。模板渲染和管理块一致，保留现有 AGENTS 区外规则。 |
| COORD-02 验收与集成复核 | COORD-01 完成。复核者对照同一候选检查四条验收、两种故障、权限和采用视图。走正常项目检查、包验证与版本同步。 | 下节所列场景记录、最终树和检查报告齐备。报告清楚区分静态契约、模拟和真实宿主能力证据。 |
| COORD-03 发布 | COORD-02 通过。冻结完整树并展示确切受保护差异。按真实人工审阅结论运行 `commit`、`committed`，对重新核对的 GitHub `main` 以正常快进发布，查证远端 SHA 与现有托管检查。 | 记录受审差异及范围、暂存树、提交、远端引用、门禁报告和托管结果。 |
| COORD-04 本地安装 | COORD-03 的确切提交发布之后，核对当前用户级安装实际路径、来源和状态。已在同一路径且是同一已验证提交时，以当前检出作为更新结果，另用实际发现入口验证新会话。仍在前一版本时用已核实远端和普通快进更新，保护本地编辑和其他安装。 | 安装路径、实际版本、提交/受影响文件和新会话发现结果。 |

### skill_review

检查时间为 2026-12-06（Asia/Shanghai），来源为当前会话 Skills catalog 和当前宿主工具注册信息。范围涵盖需求和实施授权、skill 指导更新、Codex 独立会话的工具适用性、仓库保护面验证及本地更新。

| Skill | 来源与版本 | 决定与理由 |
| --- | --- | --- |
| `engineering-workflow` | 本仓 `SKILL.md` 1.19.0，及 `references/implementation-workflow.md`、`requirements-interview.md`、`baseline-linked-artifacts.md`、`checker.md` | 采用。定义依据、委派和独立复核、Task 登记、验收与发布。 |
| `skill-creator` | 当前 catalog 所列用户级 Codex `.system/skill-creator/SKILL.md` 及 `references/openai_yaml.md`，版本未提供 | 采用。核对正文与条件细节的分配、元数据及验证。 |
| `openai-docs` | 当前 catalog 所列用户级 Codex `.system/openai-docs/SKILL.md`，版本未提供 | 采用。结合当前 Codex 的 `create_thread`、`send_message_to_thread`、`read_thread` 和 `wait_threads` 合同核对可执行边界。 |
| `skill-installer` | 当前 catalog 所列用户级 Codex `.system/skill-installer/SKILL.md`，版本未提供 | 本批选择沿用现有安装来源做原位更新，并验证新会话发现。若发现安装来源有变，再核对安装工具适用性。 |

### 验证、发布和恢复

1. 集成时对照 `AT-COORD-01` 至 `AT-COORD-04` 逐项演练。接续场景覆盖明确指示、暂缓和同范围恢复、同模块续用、会话占用、局部子智能体、执行会话恢复和主控移交。另验收两类缺少回报授权的输入，即用户只批准主控发给执行会话，或用户未授权回报。两种输入都应保留结果、版本和证据供主控读取，发信调用数为零，主控按实际读取的产物验收。两种已有故障单列结果。回报未达时执行方落盘，主控读取实际结果后才记验收。旧回报或重复回报按批次、任务和版本匹配，主控只把复核结论归给所审版本。检查当前宿主实际可用工具，使用虚构会话和产物的演练标为模拟证据。
2. 单跑适用的现有 guidance 契约测试，再以 `python scripts/check_project.py --root . --manifest engineering-manifest.json --mode change --base <已核实基点> --task TASK-COORD-01 --run-checks --report work/<新报告>.json` 运行清单原检查。`TEST` 运行 `python -m unittest discover -s scripts/tests -q`，限时 240 秒。`COMPILE` 运行 `python -m py_compile scripts/check_project.py scripts/extract_database.py scripts/extract_sqlite.py`，`GUIDANCE-COMPILE` 运行 `python -m py_compile scripts/install_agents_guidance.py scripts/init_manifest.py scripts/adopt_project.py`，各限时 30 秒。记录各项原命令、退出码及 `required_checks_satisfied`，再核对模板、skill validator、文档引用、版本和 `git diff --check`。依赖缺失时按锁文件补齐，重新运行原检查。
3. 将已经确定的源文件、测试、文档、清单和版本元数据一起冻结。用差异和 Git tree 绑定人工审阅。本批受保护文件预计含 manifest、`SKILL.md`、`VERSION` 和 `CHANGELOG.md`。对确切暂存树用 `commit --run-checks`，对已生成提交用 `committed --commit-ref <SHA> --run-checks`，按项目规则提供 `--allow-control-plane-change` 和仅用于被批准命令的进程环境信号。两份报告的 `verified_tree` 必须相同，且 `committed` 对应所发 SHA。变更影响已审差异时重新核对受影响审批和验证。后续报告与交付回执保存在忽略目录 `work/`。若项目要求提交回执，按回执所在树重新执行适用门禁。[控制面检查说明](../references/checker.md#保护检查规则和清单)
4. 临发布时确认 remote URL 和 `main` 的当前提交，再核对待发提交继承该提交。远端有新提交时先整合，重做受影响的复核与门禁。正常快进后核对远端 SHA，查阅该 SHA 对应的 GitHub Actions 原报告及各 runner 结论。受保护 push 缺少 review 结果时，按现有 `workflow_dispatch` 入口指定完整 SHA 与 Task ID，并遵循 `engineering-control-review` 环境实际审批要求。托管失败时先读原报告和 runner 日志，按证据诊断与复查。[既有托管入口](../references/checker.md#保护检查规则和清单)
5. 本地更新使用最终发布的同一提交。核对当前工作区、安装来源和 metadata，保存或避开无关的本地变更。已在同一安装目录和同一提交时直接开始发现验证。仍在父版本时核对远端引用后使用 `git merge --ff-only <已验证提交>` 更新。从仓库目录以外的新 Codex `app-server` 调用 `skills/list`，或以有同等发现证据的新会话核对启用的用户级来源路径与 1.20.0。缺少验证入口时记录边界和已核对的磁盘事实。[原位安装先例](adoption-lifecycle-task.md)
6. 续接时从 manifest 当前 Task 指针、冻结 Spec、实际源和工作树恢复，先读取本节和最新证据。继续前核对待验证 tree、仍适用的授权、执行侧角色和独立性，记录进度、阻塞、改动文件和剩余命令。主控转交时同时复核尚在途的派工、最新回报版本和消息方向。存在授权或外部门禁阻塞时只暂停受影响步骤，继续其他已授权工作。

### 进度与下一步

- 编写者 `compare_rules` 已按初审意见在 Plan r2 和 Task 设计 r2 加入单方向授权及缺少回报授权的验收。独立复核者 `handoff_sample` 对照 Spec r1 和 1.19.0 基线确认通过，复核时 Plan/Task 文件 SHA-256 为 `A7DF28B453D9D3CD47866A310C13F7D1F3C9F3170823B964717663C7E627FCF5`。
- `new_cases` 更新 skill 与采用规则，安装器第二次运行无变更。主智能体集成测试、版本、清单及文档。16 项指导测试及 skill 结构验证通过。
- 独立 `forward_check` 只读新版 skill 和对应引用，完成六组模拟。执行者恢复后向原主控报告依赖。漏报、旧版重复回执及新版 CI 失败时，主控取回当前产物并保持待验。只允许派工时执行者零回信。用户延后决定时保留原状态。授权后按现有占用、版本和独立性分工。明确移交时核对两个在途事项和新收件人的授权。此次没有在用户的真实项目新开或发信。
- `handoff_sample` 在仓外启动新的 Codex app-server，强制刷新技能列表。唯一启用的用户级候选来自本仓 SKILL.md，版本 1.20.0。
- 冻结候选后，将完整 change / commit / committed 检查、人工审批和远端核验结果保存在本地忽略目录 `work/coord-1.20/`。只有实际成功的步骤才有相应回执。恢复发布时以暂存树、审批绑定的差异、检查报告和 GitHub 的实际引用为准。
