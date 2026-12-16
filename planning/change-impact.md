# Long sessions · 2026-12-16

[Spec r1](long-session-spec.md) affects the workflow entry point, project template and managed block, project clauses, implementation and checker references, README, guidance tests, version metadata and task mappings. Existing projects can refresh the managed block through the existing installer. No automatic updates or additional project checks. The checker, installer code, control paths, timeouts, CI, API, data flows and schema are unchanged. [Plan](long-session-plan.md) · [Task](long-session-task.md)

# Current Impact Analysis Entry

## Prompt refinement follow-up · 2026-12-14

[Spec r2](traceability.md) extends the same patch to clarify who authorized an action and when to repeat affected planning review. The skill, its implementation and planning references, and the adoption template carry these instructions. The installer updates the managed block only. The checker, schema, required commands, approval mechanism, interfaces, data stores and release scope are unchanged. Existing projects can adopt the updated template through their normal process. [Rework and verification](prompt-refinement-task.md)

## Prompt refinement · 2026-12-14

The [five requirements](traceability.md) touch the default prompt, project adoption text, communication and record handling. The template supplies the managed block. Existing projects retain their own files until an authorized refresh. No installer logic, dependencies, module edges, service interfaces, data flows, schema, test policy, reviewer roles or permissions change. Inspected the installer, guidance tests, manifest and workflow references. [Plan, checks and release](prompt-refinement-task.md)

## Coordinated batch closeout · 2026-12-07

The worker and coordinator entry points, adoption template, installer coverage and release metadata gain the closeout route. The project keeps all three required checks. The previous coordination Task now reflects the verified 1.20.0 publication. Project-defined refs, deployment artifacts and user permissions supply the inputs for the new guidance. [Spec](traceability.md) · [Current Plan and Task](batch-closeout-task.md)

## Independent chat coordination · 2026-12-06

The skill entry, implementation reference and adoption guidance define batch roles, reuse decisions, reporting and recovery. The managed AGENTS template carries the entry to adopting projects. The existing installer refreshes this repository’s managed block. Release metadata and the public README expose the new minor version. The project manifest links the authorized scope to the guidance tests, current baseline, Spec and execution record. Host tools and human authorization govern messaging. [Spec r1](traceability.md) · [Plan and Task](thread-coordination-task.md)

## Windows Actions checker console encoding defect / 2026-11-30

Task: [TASK-WIN-OUTPUT-01](windows-ci-output-task.md). Affected checker: `scripts/check_project.py`; CLI contract: `docs/contracts.md`. Uploaded Windows report: `work/hosted-46345494863-15343882728.json`; runner log: `work/hosted-job-141606751594.log`.

- Finding: all required checks passed and the UTF-8 report was written. Final CLI printing failed because the Windows Actions `cp1252` stdout could not encode the Chinese approval-evidence path. The diagnostic assertion then failed its precondition that TEST alone failed, so unittest did not start in that hosted run.
- Correction: use ASCII-escaped JSON only for the console summary. Leave the UTF-8 report writer unchanged. Add a public-CLI regression using a strict CP1252 stdout environment and a Unicode task identifier.
- Scope: checker output, checker test, checker CLI contract, and linked Baseline/Task/traceability/impact/manifest records. No workflow YAML, CI job, required command, timeout, coverage, application code, API/database, or external project changes.
- Delivery: the user approved the exact protected diff. Commit/committed gates passed, commit `86cf61a0365bb710eec138d8ac1c469f587401b8` was pushed to GitHub `main`, and Actions run `46374529552` passed on Ubuntu and Windows. A final tracked receipt update is being checked on its own tree.
- Local validation: focused CP1252 regression, TEST (292 / 179.79s), COMPILE and GUIDANCE-COMPILE pass. Manifest, task-gate, change-scope and independent semantic review pass.

## Plan Mode in Spec interviews · 1.19.0

The implementation follows the confirmed [Spec r1](plan-mode-spec.md) and independently reviewed [Plan r2](plan-mode-plan.md). The project and its installer template use the same guidance. The authoritative interview reference covers both host-mode paths, saving outcomes, recovery and the existing approval boundaries.

The change touches workflow instructions, their adoption template, a guidance contract test, version metadata and governance records. The test uses the existing TEST command. The checker, check definitions, control-plane protection, API, database and CI have no changes in this batch. The user authorized implementation and upload of the result. [Task and publication status](plan-mode-task.md)

## Proposed baseline layout impact / 2026-10-30

Task: [TASK-BASELINE-LAYOUT-01](baseline-layout-task.md); Assessment/Spec/Plan: [Assessment](baseline-layout-assessment.md) / [Spec r1](baseline-layout-spec.md) / [Plan r1](baseline-layout-plan.md).

- Finding: the generic skill defines one Global Baseline with five default factual views but no physical current/history layout; existing projects can therefore mix current facts, historical corrections, target design, and evidence.
- Proposed change: add explicit current/history role guidance, templates, and a one-time agent-guided upgrade procedure. Preserve existing paths as current where possible; leave `adopt_project.py`, checker behavior, and recurring diagnostics unchanged.
- Guardrails: no workflow stage, approval meaning, required check, command, timeout, coverage, checker/CI policy, delivery gate, product code, or external project migration changes. The prior verification-closure task remains preserved as historical work; the manifest-selected baseline-layout task is current for this change.
- Status: Guidance/template implementation and the unchanged required checks are complete under the approved Task. The local pinned TypeScript runtime was prepared; full TEST, COMPILE and GUIDANCE-COMPILE pass. The user has authorized publishing this repository batch to `origin/main` after the protected commit/committed gates; no external project migration is included.

## Current verification-closure guidance impact

Task: [TASK-VERIFICATION-CLOSURE-01](verification-closure-task.md); input revision `72c75f9b37b7669619d7dceca821de5ba90c3024`; Spec/Plan: `SPEC-VERIFICATION-CLOSURE-01 r1` / `PLAN-VERIFICATION-CLOSURE-01 r1`.

- Evidence: the 1.12.0 task records three successful full required-check gates across distinct content and publication-receipt trees, plus incomplete/failed attempts. This supports a narrow missing-guidance finding; it does not show that all reruns or all elapsed time were avoidable.
- Impact: instructions (`SKILL.md`, `references/implementation-workflow.md`, README) and governance (manifest, Baseline, impact, skill review, traceability, this Task chain, release metadata).
- Change: freeze the candidate tree after all known tracked edits; bind reports to exact commit/tree; use project-approved ignored/CI/final-response evidence for post-gate values where permitted; rerun existing checks for any later tracked tree.
- Guardrails: no checker/CI changes, new command, reduced timeout/coverage, approval change, Liantong project edit, merge, or GitHub Release. Version 1.12.0 → 1.13.0 / Unreleased.
- Status: implementation and required verification are tracked in the linked Task; the exact pushed SHA is reported in the delivery response rather than a receipt-only tracked commit.

## Current workflow efficiency implementation impact

Task: [TASK-WORKFLOW-EFFICIENCY-01](workflow-efficiency-task.md); input source revision `4b2a5065037acb9c92e17d72f44a226663b3d145`; approved `SPEC-WORKFLOW-EFFICIENCY-01 r1` and `PLAN-WORKFLOW-EFFICIENCY-01 r1`.

- Evidence: read-only review of Liantong `ORG-BALANCE-01` current state and `planning/org-balance-validation-20261028.json`; 39 checks (31 pass, 7 fail, 1 partial), 699.49 seconds recorded command time. This report is a snapshot and does not prove the workflow alone caused the duration or establish a comparable savings percentage.
- Implemented modules and paths: instructions (`SKILL.md`, implementation-workflow and baseline-linked-artifacts references, README) and governance (manifest, baseline, traceability, change impact, version/changelog, linked task). The existing optional `workflow_state.py` and pilot are reused; no new state store or helper was added.
- Implemented behavior: rapid relevant checks during implementation, complete existing required checks before delivery, bounded resource-safe parallelism, reuse of unchanged evidence, immediate correction of confirmed factual errors, final affected-view convergence after implementation stabilizes, and approximate progress/ETA reporting grounded in acceptance criteria and measured comparable history.
- Guardrails and exclusions: all current approval/review meanings, required commands, timeouts, coverage, protected-path checks, and delivery gates remain. No checker/CI changes, product API/database changes or Liantong project edits. The user later authorized commit and push to a dedicated branch; merge and GitHub Release remain outside scope.
- Status: guidance implementation, affected-view reconciliation, required verification, and branch publication are complete for this batch. Commit `6a0c4d56b89c17dbe94395b446df5ce81406c04e` is on `origin/codex/workflow-efficiency-1.12.0`. Version is 1.12.0 / Unreleased. Efficiency percentage remains unverified pending a comparable pilot.

## Current Issue #24 approved implementation impact

Task: [TASK-ISSUE24-EFFICIENCY-01](issue-24-efficiency-task.md); input `BASELINE-ISSUE23-02`; approved `SPEC-ISSUE24-EFFICIENCY-01 r1` / `PLAN-ISSUE24-EFFICIENCY-01 r1`.

- Modules: instructions, new opt-in `workflow-state` CLI, task archive as existing recovery owner, tests and governance. The CLI depends on the existing safe-path/JSON helpers; tests exercise its public command and archive boundary. It is not added to checker modes or required checks.
- Connectivity/contracts: new routes are standalone `index`, `snapshot`, and `apply-batch`; no product API/routes/schema. It reads manifest/Task links and writes only explicitly selected manifest lifecycle metadata or exact Markdown sections after expected hashes/head and a complete diff. 1.8 stages, approval meanings/reuse, strict/diagnostic defaults, required checks and TEST command/coverage remain unchanged. Per user approval, this repository's TEST timeout changes from 120s to 240s; COMPILE and GUIDANCE-COMPILE remain 30s.
- State/recovery: no new database. Apply reuses the external SQLite archive immutable revision and CAS; ordinary replacement errors roll back files/archive transaction. Forced interruption between multiple replaces can leave a partial view, detected/recovered through existing archive check/restore --project-head.
- Baseline/traceability: update module map, contracts, flow and current factual baseline plus Task/Spec/Plan/manifest/traceability links. No application DB dictionary migration.
- Host boundary: command cwd failure before process creation cannot be fixed here; no stable host file API is available/verified. Mark unsupported. No OS ACL, external project migration, remote sync, or GitHub Release changes.
- Release: 1.9.0 → 1.10.0 MINOR / Unreleased for a backward-compatible optional CLI; synchronize VERSION, SKILL metadata, README, agents/openai.yaml and CHANGELOG after validation review.

Approved gate-scope correction (2026-10-22): user explicitly changed the manifest TEST timeout from 120s to 240s after repeated boundary timeouts. COMPILE and GUIDANCE-COMPILE remain 30s. Command argv, coverage/assertions, required status, workflow stages, approval meanings and strict/diagnostic defaults do not change. This is the sole checker policy value changed in this batch; validate the full report against the updated manifest.

## Issue #24 Windows reviewed path-alias defect correction

- Evidence: Actions run `39787233509`, commit `d225cb49d25cec51abfcbaca11470ca8b71ff7af`. Ubuntu reviewed passed in 35s. Windows reviewed's original checker TEST failed in 70.563s (not timeout); diagnostic TEST recorded 1 failure/9 errors in 59.142s.
- Root cause: Win32 temporary paths used inconsistent long and 8.3 alias spellings; `check_project.safe_path` performed lexical root containment and rejected safe paths in the same directory. This affects checker path validation and its workflow-state/archive callers.
- Change: when a Windows path contains an 8.3 `~N` component, expand existing aliases component-by-component via Win32 GetLongPathNameW for containment comparisons while retaining the original candidate/component link checks and the final resolved-root check; paths with no short-name component use the original fast comparison. Do not use Path.resolve as a substitute for link checks. Non-Windows behavior remains unchanged. Add Windows regression coverage at the safe-path boundary and through a real workflow-state archive/batch operation, including rejection of an outside alias.
- Impact: checker, workflow-state, task archive consumer paths and platform-specific test collection; update `scripts/check_project.py`, tests, module map, contracts, baseline, Task, manifest, traceability and this impact record. No API/database/approval-stage change. Retain original TEST command and all 260 existing test cases/assertions; the two new Windows-only cases are collected on Windows and not marked skipped on POSIX. Keep 240s TEST, 30s compile gates, required status, Ubuntu/Windows matrix and original 1.8 workflow.
- Validation: focused Windows alias tests pass; checker suite 119 pass; Windows full direct TEST is 262 pass / 122.091s. POSIX formal baseline discovers 260 applicable tests, reports no skip marker, and passes TEST in 121.078s plus both compile gates. Commit/committed gates and push pending.

## Current adoption lifecycle impact

Task: [TASK-ADOPTION-LIFECYCLE-01](adoption-lifecycle-task.md); input `BASELINE-SAFE-19-21-01` / source `3c1cb36`; target `SPEC-ADOPTION-LIFECYCLE-01` and `PLAN-ADOPTION-LIFECYCLE-01`.

- Scope: `scripts/adopt_project.py`, `scripts/init_manifest.py`, `scripts/install_agents_guidance.py`, `scripts/check_project.py`, their tests, workflow guidance/templates and linked governance documents.
- Control flow: complete adoption creates a planned manifest and records exact skill provenance; lifecycle checker gates implementation paths until baseline/proposal/implementation approvals are independently recorded.
- Compatibility: old manifests without `workflow.stage` remain on the existing declaration path; new manifests receive lifecycle fields and must be completed through evidence.
- Database/API: no impact. This repository has no business database or product API; metadata adapters remain unchanged.
- Release: 1.6.4 → 1.7.0 MINOR; Unreleased until publication. No external project migration is included.

## Historical records

Current task: selected by workflow.active_task in [the manifest](../engineering-manifest.json). Current source-context scope, user authorization, decisions and validation are in [TASK-CONTEXT-RELEASE-01](source-context-task.md). This entry preserves the original 2026-10-14 record below; its approval and skill decisions are historical and do not apply to subsequent revisions.

## Current 1.6.2 impact

- Modules: governance and tests; the existing source-context Windows fixture correction is retained in the same delivery batch.
- Control flow: reviewed and manual-reviewed finalization now requires the original checker to pass. Diagnostic retries remain diagnostic and cannot make a failed required check successful.
- Contracts and evidence: update the protected CI contract, governance module map/flow, current Baseline/Plan/Spec/Task/traceability, and machine validation evidence.
- Database and product API: no impact. Checker declarations, test command, timeout, approval environment and workflow stage order remain unchanged.
- Validation: shared finalizer regressions pass 3/3. Source commit `82b3c8531a9a9867dd77756444a2bcbc922aa2c8` and receipt commits passed local commit and exact-commit checks: 163 TESTs, COMPILE and GUIDANCE-COMPILE. Uploaded SHA `3fab75ba5d8e2663af811d2b7daee53c90fe6818` was approved on exact SHA; run `39115700117` passed reviewed Ubuntu/Windows jobs and aggregate quality, with both checker artifacts uploaded.

## Historical 2026-10-14 record

# Self-Maintenance Change Impact

Change: Protect self-maintenance rules and explain user decisions plainly
Requirements/acceptance: `REQ-SELF-01`–`REQ-SELF-05`, `AT-SELF-01`–`AT-SELF-05`
Status: `approved for publication`

## Skill review

The active task records `skill-creator`, `tdd`, and `setup-pre-commit` decisions in `engineering-manifest.json`. The user completed final review and authorized publication; the approval evidence is in `planning/baseline-review.md`.

## Impact map

- Modules: instructions, checker, tests and governance.
- Contracts: protected-file check and explicit external acknowledgement for commit/committed modes.
- Database: no application database; user accepted an empty inventory. Adapter code and snapshot formats are unchanged.
- Tests: existing checker/adapter tests plus rule-removal, approval-variable substitution and protected-file review regression tests.
- Documentation: module map, contract, business flow, database boundary, baseline, and skill review.

## Gate decisions

- Module/call-chain connectivity: required.
- Contract: required.
- Database boundary: required for adapter changes.
- Business flow: required.
- Control-plane manifest: required and must be reviewed with the documentation set.

## Risks and review points

- The checker is declaration-based and cannot prove all dynamic dependencies.
- The manifest and gate rules are control-plane inputs and require human review.
- Remote adapters are not live database truth and must remain explicit and metadata-only.
- Local/CI approval signals must not be hardcoded into repository-controlled files. The agent will not set the live repository's approval variable to make this change pass before the user reviews it.
- This repository chooses GitHub Actions; other projects may use local checks or another CI. Hosted approval and branch settings are not changed as part of this local edit.

## Confirmed decisions

The user stated on 2026-10-14: “是需要用户看一遍的，并且和用户沟通需要通俗易懂的告诉用户”; accepted an empty inventory when there is no business database; allowed Actions for this repository but noted not all projects use GitHub; requested “现在就加强保护”; and authorized installing PyYAML and running the check. The final response “符合我的意思,是不是都已经改好了,改好了就上传github吧” approves this completed scope and uploading it to the existing repository.

## Local verification

- Full unittest suite: 56 tests passed, exit 0. Coverage includes rule removal, renamed approval variables, true shallow clones, missing parent objects, unstaged manifest changes and prevention of command side effects after failed checks.
- Python compilation: passed. Self-manifest structure: passed; the existing optional manual inventories remain partial.
- Independent skill-creator quick validation: passed with locally installed PyYAML 6.0.3 and UTF-8 enabled. Workflow YAML parsed successfully.
- Before human approval, the live submission gate correctly blocked the rule change and skipped declared commands. Following approval, a short-lived external signal may be supplied to verify this reviewed change only.
- Hosted Actions, environment reviewers and branch protections have not been configured or executed during this local task. Their activation is a separate publication step.

## Publication follow-up

The approved change was published as `147531c`. The protected review environment was configured with the repository owner as reviewer and admin bypass disabled. The exact-SHA reviewed run passed on Ubuntu; Windows passed all rule and scope checks but its test command exited 1. Add visible fixture-test diagnostics only after all required prechecks have passed, so the platform-specific failure can be corrected without weakening the rule gate. This is a routine validation follow-up within the user's request to publish the completed working change.

The diagnostic run identified one fixture using an unnormalized temporary root (`RUNNER~1`) while the resolved path used `runneradmin`. The CLI already normalizes roots through `safe_root`. The remote-inventory fixture now uses that same public root preparation, retaining all assertions and path containment checks. This fixes Windows test setup only; production checker, adapters and approval policy are unchanged.

## Current Skill redesign impact

Task: [TASK-SKILL-REDESIGN-01](skill-redesign-task.md); input `6de2cbbc90b53a23a401a395780e9e676d51012d` plus pre-existing Issue #24 worktree; active Spec/Plan are SKILL_REDESIGN_SPEC and SKILL_REDESIGN_PLAN. The original 2026-10-23 approval authorized local implementation only. On 2026-10-24 the user extended scope: “更新readme这样的文档,然后上传github”, authorizing this repository's linked documentation update and GitHub upload after required checks and existing control-plane review pass. No external project migration is included.

- Modules: instructions, workflow_state, checker, adapters/source-context, tests and governance.
- Query: stable-ID read-only schema/module slices; optional source-context references with explicit partial/unsupported coverage. Fixed Gin routes are queryable from hash-verified source receipts, including recorded permission notes; dynamic routes and runtime authorization remain unsupported. No business data rows are read.
- Checker: manual inventory can pass only for locatable declared source/scope and reconciled listed mapping, with the limitation that it proves no completeness beyond the declaration. Adds delta-v1 scale/applies_to, nonblocking after, artifact path dependency, read-only task authorization and temporary scope handling. Existing approvals, required commands, timeout and coverage are unchanged.
- Write boundary: apply-batch section updates require active Task and authority label; targets must be its impact or linked docs. Existing strict hash, archive head, dry-run diff and recovery behavior stays. No automatic approval.
- Current local validation: full TEST 285, COMPILE, GUIDANCE-COMPILE and workflow_state focused tests 42 pass. The original hosted run for commit 7612033 failed in the Windows reviewed job; public annotations show only a generic exit code, and its report artifact was inaccessible. A Windows extended-path follow-up was reproduced via the path-normalization code path and now has a Windows-only regression fixture. This new fixture has not run on Windows in this environment. The attempted follow-up commit check is blocked by feature-level documentation_impact, as expected; no task-scale or documentation gate was relaxed. The commit remains on the feature branch, separate from main.
- 2026-10-24 hosted follow-up: run 40019503239 Windows passed; Ubuntu TEST was partial because Windows-only regression methods used `skipUnless`, creating a skip summary and causing the diagnostic precondition to fail. The methods are now conditionally registered only on Windows. Local TEST 286 and fresh baseline pass with no Unix skip summary. Follow-up remains at feature scale and preserves the full impact map.

### Skill redesign delivery receipt correction / 2026-10-28

The 2026-10-24 hosted-follow-up status above is historical. The conditional test-registration correction is included in SHA `4b2a5065037acb9c92e17d72f44a226663b3d145`; GitHub Actions runs 40027043521 on main and 40025624097 on the feature branch both succeeded for that exact SHA. Current delivery state is complete and recorded in [TASK-SKILL-REDESIGN-01](skill-redesign-task.md). This receipt does not expand the original implementation/publication scope.

## Real-session efficiency pilot documentation and publication scope (2026-10-24)

- README adds a concise explanation of the supported finding: one stable-ID query returned six supported baseline slices from the user-named project in 0.8965s; repeated query median was 0.9205s. The full [pilot report](real-session-efficiency-pilot.md) explains old-session log counts, overlap and limits. No full-session time/call savings percentage is claimed because there was no matched old/new replay.
- Evidence: de-identified query and timing results in [the pilot report](real-session-efficiency-pilot.md); private raw session logs remain outside the tracked documentation. This repository is the only modified code/documentation target.
- Validation: latest required staged commit report passes commit-scope, TEST 283, COMPILE and GUIDANCE-COMPILE with verified tree `0ee94e8ac1166309f9b2b88d632524e957e54414`. The earlier same-day 4-test failure remains historical evidence. Exact-commit gate and protected control-plane review remain required before push.
# Current Engineering Workflow Report Improvement Impact / 1.15.0

Task: [TASK-ENGINEERING-WORKFLOW-REPORT-01](engineering-workflow-report-task.md); Spec/Plan: [Spec](engineering-workflow-report-spec.md) / [Plan](engineering-workflow-report-plan.md).

- Modules: instructions, source-context guidance, tests and governance records. No product API, application database or external project is changed.
- Guidance contracts: structured question state, logical environment declaration, existing-tool-first discovery, project-specific adapter boundary, precise full analysis, incremental preview, unknown/unsupported states and exact-tree evidence binding.
- Preserved behavior: Baseline/Spec/Plan/Task stages, user approvals, required commands, timeouts, coverage, checker/CI policy, control-plane protection and existing credential constraints.
- Non-goals: fixed language/tool/path/business definitions, concrete project-tool implementation, credential-policy redesign, automatic code replacement and required-gate reduction.
- Verification: focused guidance/manifest and adapter-evidence fixtures plus the unchanged TEST, COMPILE and GUIDANCE-COMPILE checks. Historical baseline report `work/TASK-ENGINEERING-WORKFLOW-REPORT-01-final6.json` records the required checks passing but does not bind a staged/committed tree; publication uses the original exact-tree `commit` and `committed` gates.
- Publication target update (2026-11-01 17:05:53 Asia/Shanghai): the user superseded the earlier review-branch-only authorization and requested a normal fast-forward push to `origin/main`. At scope review, `origin/main` was `f67c563d2ac49932be0532ce2b8c95ee117fc180`, the direct parent of the approved source commit `17abcfa162f0d36a3893b19085f5bf5398c459a5`; no merge commit or force push is needed. No tag, Release, deployment or external project migration is included.
- Protected-path impact: a push to `main` still enters the existing `engineering-control-review` environment. Current GitHub UI settings show `wang546673478` as the only required reviewer, self-review prevention off and admin bypass off; main has no branch protection or ruleset. The Actions dialog disables approval until the environment checkbox is selected, after which the button is enabled. The agent did not submit an approval or change settings. Anonymous API calls were rate-limited, but the signed-in UI provided current read-only evidence. No gate or approval rule is being bypassed.
- Exact-tree verification: publication-target record changes invalidate prior commit/committed reports; rerun the unchanged required gates on the updated candidate and committed tree before pushing.

## Current defect-correction and Task-gate guidance impact / 1.16.0

Task: [TASK-DEFECT-GATE-GUIDANCE-01](defect-gate-guidance-task.md); Assessment/Spec/Plan: [Assessment](defect-gate-guidance-assessment.md), [Spec](defect-gate-guidance-spec.md), [Plan](defect-gate-guidance-plan.md).

- Modules: instructions, guidance tests and governance records. No application API/database, checker implementation/schema, CI or external project changes.
- Guidance changes: default confirmed-cause fixes to the smallest complete correction at the responsible layer; classify symptom containment as mitigation with rationale, residual/masking risk, revisit owner/trigger and validation. Select required checks per Task impact while retaining explicit project-wide checks and failed-check integrity.
- Receipt handling: keep reports bound to the exact tree. A separate receipt/documentation Task uses its own applicable checks; do not rerun unaffected product suites unless project policy or changed inputs require them. Tracked receipts still receive applicable exact-tree commit/committed verification.
- Preserved behavior: workflow stages, approval meanings, repository check definitions, commands, timeouts, test coverage and control-plane protections.
- Release: 1.15.0 to 1.16.0 / Unreleased. The user separately authorized a normal fast-forward publication to `origin/main`; no force-push, deployment, tag, Release or external-project action is authorized.
- Verification: focused guidance tests (33), unchanged TEST (292 tests), COMPILE, GUIDANCE-COMPILE and official skill quick validation passed before the publication-record update. Before local TypeScript runtime preparation, the first TEST attempt could not initialize the JS/TS relation suite and two dependent path-relation assertions had no evidence; the same required command passed after the lockfile-pinned runtime was installed in the ignored project directory. Existing staged and committed exact-tree checks remain pending the required human review of protected paths; no check definition changed.

## 按 Spec 直接实施的本地试行 / 1.17.0

本批对应 [Spec](spec-led-implementation-spec.md)、[Plan r2](spec-led-implementation-plan.md) 和 [Task r2](spec-led-implementation-task.md)，影响工作流说明、项目和接入模板规则、版本元数据及可追踪的实施证据。本仓沿用 task.approval 的文件与状态核对。智能体另行核对用户实际确认的 Spec、独立复核通过的 Plan / Task 和各自范围。适用项目可在独立复核通过后直接开工。本仓和已接入项目各自已有的提交控制规则仍适用，启用阶段或严格 Plan 审批的项目按其当前审批入口执行。此批无应用接口或数据迁移，核验范围为指导约定、模板同步和现有检查入口。

## 1.17.0 publication extension / 2026-11-29

The user authorized publishing this candidate to `origin/main` by normal fast-forward. The exact current diff includes protected workflow guidance, manifest, VERSION, and CHANGELOG changes. No force push, tag, Release, deployment, or external-project update is included. A human must review the exact staged protected diff before the one-run local approval signal, then the unchanged commit/committed exact-tree gates run. Hosted quality review remains subject to its own current environment rules.

## Current whole-workflow delegation impact / 1.18.0

Task: [TASK-RA-01](agent-delegation-task.md); confirmed Spec: [r5](agent-delegation-spec.md); Plan: [r6](agent-delegation-plan.md); discussion history: [traceability](review-allocation.md).

- Modules: workflow guidance, project entry/template, version metadata and governance records. No executable application code, API/database contract, checker behavior, CI configuration, or external project changes are in scope.
- Guidance changes: delegate separable work at every applicable engineering stage, including small fixes. Keep user decisions, approval responsibilities and final integration with the lead agent. Use independent reviewers for the final planning and integrated implementation versions.
- Coordination: give each assignment its source version, scope, expected result and writable resources. Isolate or serialize shared files and mutable environments. Verify cross-module behavior, tests and documentation against the final integrated tree.
- Preserved behavior: existing approval pathways, check definitions, commands, timeouts, test coverage, repository control-plane protections and external-project boundaries.
- Release: 1.17.0 to 1.18.0 / Unreleased. The user authorized implementation of the confirmed Spec r5 and GitHub publication. Publication remains subject to the project's exact protected-diff review and commit/committed gates; use the verified GitHub URL and `main` branch. No tag, Release, deployment or external-project action is included.
- Verification: TEST, COMPILE, GUIDANCE-COMPILE, skill validation, reference and metadata checks, independent final-tree review and isolated patch replay are required. Results are recorded in the active Task.
