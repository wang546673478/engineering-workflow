# TASK-WIN-OUTPUT-01 · Windows checker console encoding · Task r4

## Current state

The user reported on 2026-11-30 that GitHub Actions was still failing after the 1.19.0 publication. Workflow run [46345494863](https://github.com/wang546673478/engineering-workflow/actions/runs/46345494863) failed only on `reviewed (windows-latest)`. Its checker wrote `work/ci-review.json`, computed all required checks as passing, then raised `UnicodeEncodeError` while printing its JSON summary through Windows `cp1252` stdout. The unmodified retry failed the same way.

The uploaded report is retained at `work/hosted-46345494863-15343882728.json`; the Windows runner log is at `work/hosted-job-141606751594.log`. Local decoding confirmed `control-plane`, `committed-scope`, TEST, COMPILE and GUIDANCE-COMPILE were pass. The diagnostic assertion then failed because its precondition requires TEST alone to fail, so its unittest command never ran.

## Requirement and acceptance

| ID | Requirement / acceptance |
| --- | --- |
| REQ-WIN-OUTPUT-01 | The checker CLI prints a valid JSON summary when the host stdout encoding cannot represent Unicode report values. The report file remains UTF-8 and preserves its Unicode text. |
| AT-WIN-OUTPUT-01 | A regression invokes the public CLI in a child process with strict CP1252 stdout and a report containing a Unicode approval-evidence path. The CLI returns its computed result, stdout parses as semantically identical JSON, and the UTF-8 report retains the original Unicode value. |

## Root cause and correction

The report writer explicitly uses UTF-8, but the final CLI output calls `print(json.dumps(report, ensure_ascii=False, indent=2))`. On the Windows Actions runner, stdout uses CP1252. Printing the Chinese approval-evidence path therefore raises `UnicodeEncodeError` after the report is written and the required results are computed. The regression fix should use ASCII-escaped JSON for the console summary only. The on-disk UTF-8 report remains unescaped and human-readable.

## Task steps

| Step | Work | Evidence |
| --- | --- | --- |
| WIN-01 Reproduce | Add the restricted-encoding test around the public CLI and confirm it fails on the current implementation. | Focused test fails due to a CP1252 encoding error. |
| WIN-02 Correct | Escape non-ASCII characters only for the final console JSON serialization. Preserve report-file serialization and all check logic. | Focused test passes, stdout JSON parses equivalently, and the UTF-8 report preserves the Unicode value. |
| WIN-03 Verify | Run focused test, TEST, COMPILE and GUIDANCE-COMPILE and the normal change entry. | Exact-tree reports show all required checks pass; no command, timeout or coverage changes. |
| WIN-04 Review and deliver | Obtain independent review. Present the exact protected diff, then use the existing commit/committed gates. Push by normal fast-forward only after approval of the exact correction and verify the remote SHA. | Review, tree, gate and publication receipts are recorded here. |

## Boundaries

- Source base: published 1.19.0 commit `c123fe32220e1b37f3e720286e1b55bfacd5597b`, also verified on `origin/main`.
- Fix only `scripts/check_project.py` console serialization and `scripts/tests/test_checker.py` regression coverage, plus the CLI contract in `docs/contracts.md` and linked Baseline, Task, traceability, impact and manifest state.
- Do not change application code, API/database behavior, workflow YAML, CI jobs, TEST command/timeout/coverage, check definitions, or external projects.
- Checker and manifest are protected. A local candidate can be prepared and verified. Commit/push requires human review of the exact protected diff and the existing commit/committed gates.

## Status

Root cause confirmed from the uploaded Windows artifact and runner log. The regression first failed with the reproduced CP1252 `UnicodeEncodeError`; after the console-only ASCII-escaping correction, it passed and confirmed UTF-8 report contents remain unchanged.

The full local change entry passed: TEST 292 / 179.79 seconds, COMPILE 0.34 seconds, GUIDANCE-COMPILE 0.32 seconds, manifest, task-gate and change-scope all pass. The independent review found no blockers. The exact protected diff was approved by the user; commit and committed gates and GitHub publication are now complete.

## Publication receipt

- Approved correction patch: `work/windows-output-protected.patch`, SHA-256 `E6CD54FC179C56B8A85F52D1915FCBE99AD152DDDA1A035529714598AB5E9A01`.
- Commit gate passed for tree `4f9ed8fcabcb47945772cb2b26cc7b5fe111b903`; TEST 208.18 seconds, COMPILE 0.42 seconds, GUIDANCE-COMPILE 0.59 seconds; control-plane passed.
- Commit `86cf61a0365bb710eec138d8ac1c469f587401b8`, tree `4f9ed8fcabcb47945772cb2b26cc7b5fe111b903`, parent `c123fe32220e1b37f3e720286e1b55bfacd5597b`.
- Committed gate passed on the same tree and commit; TEST 188.87 seconds, COMPILE 0.34 seconds, GUIDANCE-COMPILE 0.33 seconds; control-plane and committed-scope passed.
- The commit was pushed by normal fast-forward to the authorized GitHub `main`. Remote `main` resolved to `86cf61a0365bb710eec138d8ac1c469f587401b8`. Local branch is clean and tracks `origin/main`.
- GitHub Actions run `46374529552` for this commit completed successfully. Both `reviewed (ubuntu-latest)` and `reviewed (windows-latest)` passed, along with the aggregate `quality` job.
- Delivery receipt: `work/windows-output-delivery.json`.
- Final Task/manifest/Baseline receipt-only update follows the successful hosted run. This later tracked tree must pass its own applicable exact-tree gate; the code commit's passing report remains bound to commit `86cf61a0365bb710eec138d8ac1c469f587401b8`.
