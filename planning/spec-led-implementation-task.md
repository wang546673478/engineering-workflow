# TASK-SI-01 r3 按 Spec 直接进入实施与发布

当前阶段为本地实施与验证已完成。1.17.0 Unreleased，GitHub 发布已获用户授权，等待本轮受保护差异审阅和 exact-tree 门禁。需求依据为 [Spec r1](spec-led-implementation-spec.md)，技术方案为 [Plan r3](spec-led-implementation-plan.md)，事实依据为 [Global Baseline](baseline-review.md) 及 HEAD 1ba2acdf1cdafa19ad4e6b42165cd8d30e3ccf8f 的批准检查调用链。当前 manifest 选择 TASK-SI-01。历史 TASK-DEFECT-GATE-GUIDANCE-01 保留原授权范围。

## 当前证据与下一步

独立初审指出现有检查器兼容、本仓及模板的规则同步、中途续跑范围三处需要细化。编写子智能体已按此修订 Plan 与 Task。复核者复查受影响部分及最终版本。独立复查通过，本地工作流指导已实施。本轮需求记录见 [traceability](traceability.md)。

## 工作与验收

| 步骤 | 依赖 | 关联 | 执行与完成证据 |
| --- | --- | --- | --- |
| SI-01 确认规划版本与复核 | 当前 Spec、Baseline 可用 | PL-SI-01，AT-SI-01/02 | 记录用户确认的实施版 Spec 及来源、适用基线切片、Plan/Task 设计段版本和摘要。记录独立复核者对各验收项的判断和依据。用有实质遗漏的规划先检出缺口，再按实际结果修订复核。保存初审、修订和最终版本通过的证据。 |
| SI-02 落地流程入口与受影响任务恢复 | SI-01 及实际实施授权 | PL-SI-01/04，AT-SI-01/02/04 | 更新流程入口、参考文档、本仓 AGENTS.md 的维护段和资产源模板。用包含一个缺失产品决定和一个已在授权与复核范围内的独立工作项的案例，验证只继续已覆盖的独立工作。受影响项在收到用户决定或取得新事实后再更正并复核。验证技术细节在适用范围内自主处理。 |
| SI-03 注册本轮任务与授权证据 | SI-01 及实际实施授权 | PL-SI-02/03，AT-SI-03 | 在本仓 legacy 清单为 TASK-SI-01 保留 task.approval，根据真实用户授权保存 Spec 版本与覆盖范围，并在 Task 记独立子智能体复核所覆盖的 Plan 和 Task 版本。检查 Spec 授权、规划版本与复核含义由智能体负责。启用 stage 或 strict 的项目按原路径校验，支持新授权的改造留待相应项目范围明确。 |
| SI-04 核对接入与交付记录 | SI-02/03 | PL-SI-05，AT-SI-01/03/04 | 说明采用条件与实际 checker 能力。更新用户说明、Spec/Plan/Task 链接、影响分析、基线事实、追踪和用户授权来源，核对版本和未发布条目。需要提交受保护文件时，呈现实际差异与审批条件。 |
| SI-05 执行验证 | SI-04 | AT-SI-01/02/03/04 | 以 python scripts/check_project.py --root . --manifest engineering-manifest.json --mode change --base HEAD --task TASK-SI-01 验证本仓正式入口，运行清单的 TEST、COMPILE 与 GUIDANCE-COMPILE 原命令和原超时。以既有测试验证 legacy 与 stage/strict 原批准路径。运行 skill 验证器、文档链接检查及 git diff --check。记录工作树、工具版本、各场景结果、退出状态及待验证项。涉及提交时按实际授权和受保护文件确切差异的人工审阅要求运行原 commit/committed 检查。 |

## Skill review 与限制

检查来源为本轮宿主 Skills 清单与仓库规则，日期为 2026-11-29（Asia/Shanghai）。采用仓库 SKILL.md 的 engineering-workflow 1.16.0 及相关基线、实施、批准检查和接入引用。采用宿主系统 Skills 目录的 skill-creator 维护与验证指导，版本未声明。本次交付为本地 1.17.0 Unreleased，阶段或严格审批的工具支持见 Plan r2 的适用范围。发布范围复核后沿用仓库既有受保护 Git / GitHub 审阅流程，无需更改 checker 或 CI 定义。

## 本轮授权和独立复核记录

2026-11-29（Asia/Shanghai），用户选择「用户定义好了spec,并且子智能体依照spec把task/plan通过自循环验证完成并且没有问题了直接开始实施」，随后问「我们现在可不可以按照这个流程进行?」。本轮以此启动本仓的新流程本地实施，范围绑定 Spec r1 的 REQ-SI-01 至 REQ-SI-04 与 AT-SI-01 至 AT-SI-04。用户授权依据与技术复核记录分开保存。

独立初审（spec_plan_verifier）发现三项实质缺口。初稿将 checker 全面兼容列为首轮交付，遗漏本仓 AGENTS 和模板的适用条件，以及没有将自主续跑绑定到已获授权和复核的范围。编写子智能体（spec_plan_writer）逐项修订。独立复查接受 r2，规划阶段没有剩余阻塞。以下全文摘要对应追加本记录前的复核快照。

| 工件 | SHA-256 或源码 |
| --- | --- |
| Spec r1 | 402d38eea61009d13a132f85dc33d297fa25aeec6dacbbb2333008dbec0524cd |
| Plan r2 | f0182c1251993169d64f0236d3b392174507b16f08d938f5172c922634a4078c |
| Task r2 | 7c8b9010c70438e5db650322c649004d177b4fa69487d2aeb93b597de144d2f4 |
| Baseline 源码切片 | 1ba2acdf1cdafa19ad4e6b42165cd8d30e3ccf8f |

此记录标记本地实施与验证的开始。阶段和严格审批项目按其现有入口执行。本次本地工作树验证覆盖项目既有 change、TEST、COMPILE 和 GUIDANCE-COMPILE。受保护路径的提交与发布按其各自审批与验证规则执行。

## 本地验证结果

- 本仓正常 change 入口经过任务授权和改动范围检查。完整报告位于 work/spec-led-implementation-check-retry.json，SHA-256 为 0ccdba3748cc13417d3d66c4216e7959ee1e91eb2df357f95fd773eb7d891b9d。HEAD 为 1ba2acdf1cdafa19ad4e6b42165cd8d30e3ccf8f，work/spec-led-implementation-validation-inputs.json 保存记录更新前的 20 个改动文件摘要。该报告属于本地 change，不是暂存区或提交树报告。
- 原 TEST、COMPILE 和 GUIDANCE-COMPILE 均通过。首次 TEST 报 Git 测试夹具缺少 GIT_CONFIG_VALUE_0。使用同一项目命令在单个验证进程中去除宿主注入的 GIT_CONFIG_* 参数后，TEST 退出 0，耗时 165.659 秒，原命令与门槛一致。approval-evidence 为非必需 legacy_unverified；用户授权和独立技术复核分别记录于上节。
- Skill 验证器通过，当前版本 1.17.0 的五处元数据一致。AGENTS 管理段与生成模板一致，27 条改动中的 Markdown 文件链接均可解析。
- 独立场景验证使用隔离的合成仓库和模拟用户应答。仅确认需求的场景保留待授权状态，源码未动。在另一个场景，缺少由用户决定的导出权限规则时，只暂停导出，已授权并复核的排序工作继续，4 项测试通过。模拟回答后，更新受影响的 Spec、Plan 和 Task，经独立复核再恢复导出，7 项测试通过。

## Publication authorization and target

- User statement: “上传到github” on 2026-11-29 (Asia/Shanghai). This authorizes publishing the completed 1.17.0 candidate from this task.
- Target: `origin/main`, observed tracking SHA `1ba2acdf1cdafa19ad4e6b42165cd8d30e3ccf8f`. Publish by normal fast-forward only after exact protected-diff human review and the existing `commit`/`committed` gates. No force push, tag, Release, deployment, or external-project changes.
- Status: published to GitHub `main` by normal fast-forward as commit `9b6a9c02d99fc74b02ab5f65f9bf1e5a5033f072` on 2026-11-29. Its tree `3ac3545c8b2dc33886ba17be49ca1772beb48ed6` matches the reviewed staged candidate. The exact protected-file review and commit/committed gates belong to that publication task; no tag, Release, deployment or external-project change occurred.
- Scope and procedure: [Plan r3 GitHub publication extension](spec-led-implementation-plan.md#github-publication-extension--plan-si-01-r3).
