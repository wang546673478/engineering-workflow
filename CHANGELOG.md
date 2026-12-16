# 1.22.0 / Unreleased

- Reuse valid task context and skill reviews during continuous work. Keep recovery checks and revisit new evidence even on an unchanged revision.
- Start checker diagnosis from the original report. Coordinate remote monitoring and verify the latest target before each merge, push and release.
- Shorten the skill and project entry points. Check whether high-risk regressions detect the intended failure and report partial deliveries by feature.
- Existing projects keep their current entry points until refreshed. Checker behavior, required commands and approval rules are unchanged.

# 1.21.1 / Unreleased

- Shorten the default prompt, project introduction and decision guidance. Keep the artifact ownership rules in one place in the skill.
- Explain what remains unsaved during read-only work, when writing is unauthorized or when saving fails. Existing approval and verification requirements still apply.
- Attribute relayed instructions to their source and reuse only verifiable user authorization within its scope. Review materially revised plans and their affected dependencies before resuming implementation.

# 1.21.0 / Unreleased

- Add a closeout procedure for coordinated work. The coordinator reconciles deliveries and outstanding owners, retrieves the intended remote revision and required artifacts, and verifies the handoff before proposing cleanup.
- Track chat archival, branch retention and worktree recovery by object and authorization. Record which active chats have actually adopted an updated skill.

# 1.20.0 / 2026-12-07

- Add opt-in coordination for independent project chats. The current chat proposes a concrete split, checks existing owners before opening new work, and restores each participant’s role from the batch Task.
- Document authorized worker reports and coordinator recovery of missing or stale reports. Review and integration outcomes refer to the actual delivered revision.

# 1.19.0 / Unreleased

- Use Plan Mode for Spec discussions when the host has already enabled it for the current session. Other sessions follow the existing requirements interview.
- Record discussion outcomes in the Baseline, Spec, Plan and Task. When a host restricts writes, identify unsaved decisions and transfer them when writing resumes. User review and implementation authorization follow the project's existing process.

# 1.18.0 / Unreleased

- Require actual subagent delegation for separable work throughout applicable engineering stages, including small fixes, while keeping user decisions and project approvals with their authorized human owners.
- Add risk- and dependency-based delegation, isolated write ownership, independent review of the final integrated changes, and capacity-aware dispatch and recovery.
- Preserve project approval pathways, required checks, commands, timeouts, coverage, checker behavior, and external-project boundaries.

# 1.17.0 / Unreleased

- Allow implementation from an explicitly authorized Spec with a valid Baseline when project rules and checks support it. Have one subagent write the Plan and Task and another review the final revisions before implementation. Pause dependent work for unresolved product decisions and continue independently authorized and reviewed work.
- Document how compatible legacy manifests reference the user's authorization through their existing task approval and how agents record the independent technical review. Projects that use the current staged or strict gates continue using their applicable approval evidence.

# 1.16.0 / Unreleased

- Default defect plans to the smallest complete correction that removes a confirmed cause; classify symptom containment as mitigation with its deferral reason, residual/masking risk, revisit condition and validation.
- Select required checks for each Task's actual impact while preserving project-wide mandatory checks, failed-gate integrity and exact-tree commit/committed evidence for tracked receipts.
- Preserve workflow stages, approvals, existing required-check definitions, commands, timeouts, coverage, checker/CI policy and external-project boundaries.

# 1.15.0 / Unreleased

- Add structured question state for recovery so recorded answers, deferred items and resume conditions are reused without repeating questions.
- Define generic environment contracts, existing-tool-first discovery and project-specific adapter fallback without fixing a language, tool, path or business domain.
- Clarify precise full-source analysis as final evidence, incremental results as development previews, explicit `unknown/unsupported` relations, deterministic analysis evidence, and exact-tree validation binding.
- Preserve workflow stages, approvals, required checks, command timeouts, coverage, control-plane policy and credential constraints.

# 1.14.0 / Unreleased

- Separate current baseline views from their non-authoritative history files while preserving existing paths, workflow stages, approvals, checks, commands, timeouts, coverage, checker/CI policy and delivery gates.
- Add one-time agent-guided upgrade guidance for existing projects, empty history-file initialization guidance for new projects, and explicit evidence/inventory and target-design boundaries.
- Keep `adopt_project.py` focused on manifest/AGENTS/bootstrap responsibilities; it does not inspect or migrate baseline prose and no recurring history-layout gate is added.

# 1.13.0 / Unreleased

- Close the final verification loop: freeze the candidate tree after known tracked changes, bind results to its exact commit/tree, and avoid receipt-only commits when project policy permits external verification evidence. If tracked receipts are required, verify the resulting tree under the unchanged project gates.

# 1.12.0 / Unreleased

- Add a bounded implementation feedback cadence: run relevant focused checks during development and retain the full existing required-check set for delivery.
- Clarify when independent checks may run concurrently, how individual failures remain visible, and how unchanged baseline evidence may be reused before final affected-view convergence.
- Add acceptance-based implementation/verification/delivery progress reporting and measured-evidence ETA guidance; unmatched efficiency samples remain unverified.
- Preserve all approval meanings, required commands, timeouts, coverage, checker/CI policy and delivery gates. No new tool or mandatory report is added.

# 1.11.0 / Unreleased

- Rework engineering guidance around a dynamic, queryable Baseline and in-work correction: reuse fresh context, correct affected facts before dependent edits, and keep Baseline/Spec/Plan/Task as distinct single-authority views.
- Add read-only workflow_state.py query by stable ID for declared checkpointed SQLite schema, manifest module summaries, and optional bounded JS/TS/Rust source references with fingerprints and explicit support limits.
- Add actionable checker findings, a reachable manual-inventory pass path with scope limitations, task-scale applicability, nonblocking after, scoped artifact dependencies, read-only-task authorization handling, and narrow temporary-file reporting. Preserve legacy manifest behavior and required command definitions.
- Constrain change-set document writes to the selected Task and matching authority link while preserving archive CAS/hash validation and approval immutability.

# 1.10.0 / Unreleased

- Add an optional manifest-backed workflow state CLI that preserves completed, superseded/obsolete, deferred and unverified records in a rebuildable index; reads exact document snapshots with source hashes; and supports dry-run plus idempotent hash/archive-head guarded batch updates with conflict detection and recovery through the existing local archive.
- Preserve the existing 1.8 workflow stages, approval meanings, required checks, command timeouts and migration boundaries. The new CLI adds no required gate, automatic migration or host API integration; host cwd launch failures remain unsupported.
- Set the existing required TEST timeout to the user-approved 240 seconds to accommodate the full suite's measured near-boundary runtime; keep the same unittest command and all 260 pre-existing test cases/assertions, COMPILE/GUIDANCE-COMPILE 30-second timeouts and workflow/approval stages unchanged.
- Fix Windows checker root containment for 8.3 short-path aliases without weakening symlink/root checks; register the two Windows-specific regression tests only on Windows so POSIX TEST is not marked partial by skipped platform-specific cases.

# 1.9.0 / Unreleased

- Add an optional local task archive command for manifest-declared engineering records: immutable SQLite revisions outside the project root, drift detection, expected-head checkpoints, history, and restore-as-new-revision.
- Preserve the 1.8.0 workflow stages, approval meanings, diagnostic/strict defaults, required checks, command timeouts, and migration boundaries. Host-level blocking of arbitrary shell/editor writes remains explicitly unsupported when the host exposes unrestricted file access.

# 1.8.0 / Unreleased

- Reuse the already validated historical manifest within a single submission check and avoid repeated interpreter startup for static contract scenarios; retain all behavior assertions, independent commit/committed coverage and original time limits.

- Add an opt-in structured approval evidence contract that binds declared approvals to their original statement, timestamps, evidence record, reviewed Spec/Plan section hashes, and selected task batch/requirements. The checker reports legacy approvals as non-blocking `partial`; strict enforcement is explicit and protected against silent policy removal or weakening.
- Initialize new manifests and explicit legacy migrations in diagnostic mode by default. Add preview-before-apply migration, JSON evidence support, bounded approval reuse, optional same-timeline sequence diagnostics, and honest delivery-status guidance.
- Preserve the existing workflow stages, valid prior approvals, small-fix/greenfield paths, required TEST/COMPILE/GUIDANCE-COMPILE commands and timeouts, Git tree verification, and documentation-impact/synchronization rules. No external project is migrated automatically.

# 1.7.2 / Unreleased

- Clarify defect evidence in existing tasks: original reproduction, confirmed cause versus hypotheses, preserved behavior, before/after results and proportionate regression checks.
- Make the existing delivery convergence concrete with missing/partial/conflicting behavior, changes without an established basis, stale evidence and their authoritative destinations.
- Add optional EARS examples in Chinese and Given–When–Then acceptance guidance, linked from existing templates. Existing records and formats remain valid.
- Preserve workflow stages, approval meanings, small-fix/greenfield/recovery paths and all required commands, timeouts and control-plane protections. No new CLI, schema, dependencies, mandatory reports or automatic project migration.

# 1.7.1 / Unreleased

- Normalize the initializer library's project root before validating source scopes, matching the CLI and supporting Windows short-name/lexical aliases without weakening project-boundary checks.
- Add a root-alias regression; preserve the original workflow and every prior check. This corrects the Windows hosted failure found while validating 1.7.0.

# 1.7.0 / 2026-10-19

- Added complete project adoption: real manifest plus managed guidance, existing document mapping, actual skill/checker provenance, and read-only bootstrap diagnostics that keep unfinished work visible.
- Added optional declaration checks for the original stages and approval meanings, including evidenced empty-project/small-fix exceptions, prior-review reuse and shared explicit authorization; complete/approved delivery remains. Blocked commit checks do not execute project commands.
- Guidance installation rejects Markdown-as-JSON and target collisions while retaining guidance-first setup with an explicit incomplete receipt. Explicit legacy upgrades preserve existing policy/history and use atomic manifest replacement; old manifests retain compatibility until migrated.
- Updated skill guidance, templates and linked engineering views. No external project migration or automatic approval is performed. Local installation is updated separately under user authorization.

# 1.6.4 / 2026-10-19

- Bind commit/committed verification to HEAD and the index tree before reading inputs, reject post-check index/worktree/HEAD drift, and expose successful verified_tree/verification_head evidence.
- Report deep JSON, integer parser limits and non-object manifests as structured configuration failures; damaged historical manifests fail closed instead of becoming missing policy.
- Clean owned process families and output readers on normal completion, timeout and interruption. Windows commands start suspended, join a kill-on-close Job Object and then resume; POSIX retains process-group cleanup. CLI SIGINT/SIGTERM cancellation is non-success and restores handlers.
- Preserve required checks, limits, approval policy and original workflow stages. Boundary checks are not a hostile-code sandbox; POSIX SIGKILL and the Windows pre-assignment startup window still require external lifecycle controls for absolute guarantees.

# 1.6.3 / 2026-10-19

- Generate an explicit recursive node_modules exclusion in both initializer profiles, keeping existing manifests and checker policy unchanged.
- Surface optional Rust/Node/TypeScript parser failures and installation guidance in relation status, CLI output and summaries; retain valid partial results and distinguish analyzer execution failures.
- Fail parser regression setup with actionable guidance instead of cascading empty-graph assertions; document both pinned test runtimes without skipping required coverage.

# 1.6.2 / 2026-10-18

- Keep the original required checker outcome authoritative in reviewed and manually reviewed CI jobs, even when a diagnostic test rerun passes.
- Add a shared finalizer and regression coverage for both successful and failed checker outcomes; retain the diagnostic rerun for failure investigation.
- Keep required commands, test coverage, 120-second timeout, protected environment and approval duties unchanged.

# 1.6.1 / 2026-10-18

- Fix source collection on Windows Python3.11 by recognizing directory reparse points before traversal, including source/output ancestors.
- Canonicalize the read-failure test target so Windows short-path aliases still trigger the intended PermissionError; keep unreadable-source exclusion assertions.
- Isolate checker/initializer fixture environments from the enclosing CI task and approval variables, while preserving explicit environment-priority tests.
- Add older-Python reparse/root behavior regressions. Existing workflow, checker, CI, required tests and timeouts remain unchanged.

# 1.6.0 / 2026-10-18

- Added optional local source inventory/tree/statistics, complete compact reading packs and explicit read budgets/omissions.
- Added source-evidenced JS/TS and Rust module references with strict evidence checks and selectable summary/table/diagram outputs.
- Added scenario-specific invocation and scope/view rules; same-run discovery reuse avoids repeated scans without a persistent cache.
- Added exact optional-parser dependency locks and CI preparation for their behavior tests. Existing workflow stages, approval duties, checker code, required commands and protection scopes remain unchanged.
- Excluded product token estimation, Notebook conversion, incremental cache and additional model/cloud generation chains. Third-party MIT notices retained.

# Changelog

## 1.5.0 - 2026-10-18

- Make Global Baseline, Spec, Technical Plan and Task a versioned, traceable chain for new and existing projects.
- Add active Baseline/Spec/Plan/Task pointers, task artifact links and Baseline document references to new manifest skeletons.
- Validate declared linked-artifact references while preserving compatibility with existing manifests that omit the optional fields.
- Document evidence-driven Baseline correction, frozen approved Spec revisions, Plan/Task reconciliation and delivery-time convergence.
- Add an explicit greenfield bootstrap and evidenced not_applicable → partial → complete baseline lifecycle. Provisional states permit ongoing work but fail completion/handoff; existing-project gates remain intact.
- Require linked views consistently in full/lite skeletons, replace invalid root/unowned documentation triggers with reviewable source scopes, and check active optional document targets for existence.
- Reconcile this repository's current baseline, Spec, Plan, Tasks and traceability while preserving historical release/review evidence; align the skill frontmatter with the 1.5.0 candidate.

## 1.4.4 - 2026-10-17

- Continue authorized baseline investigation after saved batches and progress updates; prepare necessary local isolated runtimes, databases and caches and record actual validation and cleanup.
- Assign source and semantic investigation to the agent; bind user baseline review to the evidenced revision, scope, findings and limits without claiming production certification.
- Correct baseline errors discovered during testing or investigation even without code changes, synchronize affected views and preserve evidence/history; reopen only invalidated decisions and dependent implementation.
- Check inventory capabilities before adoption and align the manifest example with the existing full initializer's optional source inventories. Existing required gates, manual/partial results, checker behavior and project tests remain unchanged.

## 1.4.3 - 2026-10-16

- Apply the workflow to discussions of any feature/module change and continue active requirements without another explicit skill mention.
- Keep requirement decisions and deferred topics in authoritative documents throughout discussion; refresh current state and record dependencies and conditions for revisiting postponed work.
- Combine completeness checks and user review when each functional module's discussion finishes, while preserving continuous recording and existing baseline/proposal approval gates.
- Track requirement status separately from implementation status; synchronize persistent guidance, references and templates without changing checker or manifest APIs.

## 1.4.2 - 2026-10-15

- Clarify version-bump timing and PATCH/MINOR/MAJOR defaults for each substantive delivery batch, including skill instruction changes.
- Require version/changelog impact, synchronization paths and actual publication status in task records; preserve project-specific, generated and multi-package versioning.
- Keep unreleased notes distinct from published history and avoid repeated bumps for progress, verification or publication receipts that do not change delivered content.

## 1.4.1 - 2026-10-15

- Require global discovery and user baseline review before detailed feature interviews on first takeover of existing code without a valid baseline.
- Preserve basic goal clarification, reusable baseline evidence, small-fix workflows and new-project exceptions; add stage and transition evidence to the task template.
- Resolve the repository's active task through the manifest and correct stale task/document status.
- Include checker fixes since 1.4.0 for version reporting, cross-platform paths, exclusion globs, command validation/output limits and release-metadata protection.

## 1.4.0 - 2026-10-14

- Added persistent `AGENTS.md` adoption guidance and cross-agent thin-entry support.
- Added first-adoption control-plane diagnostics and verification-policy limitations.
- Added manifest/checker improvements tracked by GitHub issues #2-#8 and a manifest bootstrap helper.
- Added package version metadata and repository license.
