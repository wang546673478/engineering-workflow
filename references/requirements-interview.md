# Requirements Interview

## Before asking

Apply the takeover stages in [SKILL.md](../SKILL.md) before starting the detailed interview. On first takeover of existing code without a complete, valid baseline, establish the global baseline and obtain the user's review confirmation first. Before that, ask only basic goal questions necessary to orient discovery; after the answer, resume discovery rather than continuing into feature lists, release scope, or detailed design. A local page scan is not a global baseline. Record the current stage and transition evidence in the authoritative Task. Reuse a verified current baseline and applicable prior confirmation; small fixes retain their minimal workflow, and a project with no existing code records the baseline as not applicable.

For a no-implementation project, record the empty starting state and constraints before interviewing; no review of a nonexistent system is required. Follow [the greenfield lifecycle](baseline-linked-artifacts.md#新项目从零建立基线). Baseline not-applicable is temporary: target architecture belongs in Plan, implementation produces partial factual views, and delivery requires a complete factual baseline. Existing code lacking documents still requires discovery.

Search the repository and read project instructions, existing requirements, issue context, UI/API contracts, schemas, and tests. Ask only about product intent, policy, or tradeoffs that the repository cannot answer. Never ask the user to identify a file or symbol that can be discovered by inspection.

Delegate separable repository discovery, contract/test searches, baseline evidence gathering, and draft summaries when the host supports subagents. Give each task the relevant scope and sources. The primary agent checks returned evidence against the authoritative files and resolves conflicting facts; the user should not be asked to research information available in the repository.

## Plan Mode as a discussion aid

Use Plan Mode to assist functional Spec discussion only when the host provides it and the current session is already in that mode. In Default mode, or when Plan Mode is unsupported or inactive, continue this requirements interview normally; this workflow cannot enable or switch the host mode. Plan Mode may help clarify goals, compare options and identify tradeoffs or open questions, but its session content is not the authoritative record and does not count as user review, Spec confirmation, implementation authorization or independent review. Save discussion outcomes as they arise in the existing authority: current-system facts in Baseline, requirements and acceptance in Spec, technical decisions in Plan, and question state, progress and next steps in Task. Distinguish facts, candidates, confirmed decisions and deferred items using the existing conventions. If the current mode or host prevents a result from being saved, identify it as unsaved, do not treat it as a confirmed record, and synchronize it to the appropriate artifact when writing is available. On recovery, handoff or context compression, resume from the saved artifacts and their recorded question state. This does not add an approval round, change who confirms requirements or authorizes implementation, or add a required check.

## Continuous discussion records

In an enabled project, follow-up answers and short confirmations continue the active task without another explicit skill invocation. Any discussion of adding, changing or removing a functional module, or changing its behavior, permissions, billing or data relationships, belongs in the requirements record before implementation starts. Update the existing authoritative requirements/decision record and current task state as new information arrives, before the next question or ending the turn; do not wait until the module review. These may share one file. Reuse the same entries and links for repeated information. A factual answer with no new change information does not need a duplicate requirement or artificial document edit.

Distinguish repository facts (with source evidence), candidates (not yet agreed), confirmed decisions (with the user's statement, date and scope), and deferred discussion. Recording a candidate does not confirm it. For a deferred item, retain its module, conclusions already reached, remaining questions, effects/dependencies and the condition for resuming discussion; do not invent a date or treat deferral as cancellation. Revisit it before dependent design or implementation. A deferred high-impact dependency remains unresolved for the affected work.

When requirements can be separated by module or evidence source, assign subagents to draft traceable entries, acceptance candidates, impact links or option summaries. Keep each draft tied to sources and label candidates and unresolved decisions accurately. The primary agent integrates overlapping entries and checks that they agree with existing confirmed requirements before asking the user.

## Question state for recovery

For each question that may be revisited, keep one structured entry in the existing Task or requirements record:

| Field | Meaning |
| --- | --- |
| `question_id` | Stable identifier reused when the same question is resumed |
| `status` | Project vocabulary for `asked`, `answered`, `deferred`, `blocked`, `closed` or equivalent |
| `asked_at` | First or latest asking time, according to the project's record convention |
| `answer_ref` | Link to the confirmed answer, decision, evidence or an explicit unanswered marker |
| `scope` | Module, requirement, acceptance or task scope affected by the question |
| `resume_condition` | Evidence or decision needed before asking again |

On recovery or handoff, read these entries before composing a question. Reuse an `answered` entry and its answer reference; retain `deferred` or `blocked` entries until their resume condition is met; only ask an entry whose current status and condition allow a follow-up. A missing answer is not permission to repeat an already recorded question. This state prevents interaction loss and does not add an approval round or a required check.

Track requirement state separately from implementation state using the project's vocabulary. A confirmed requirement may still be unimplemented; requirement confirmation or a module review does not itself authorize implementation. Keep the current summary, open items and next action up to date when decisions change, and mark superseded statements as history instead of leaving conflicting current instructions. If saving fails, report the failure and what remains unsaved; do not claim the record was updated.

## Explain plainly

在请用户做决定前，先用通俗语言说清楚：已经查到什么、为什么这个决定重要、需要用户选择什么，以及每个选项会带来什么结果。不要只贴技术名词、路径、日志或检查器输出；技术细节只能作为补充。每次只问一个影响最大的决定，并给出简短、互斥的选项和推荐项。用户说看不懂时，用更简单的例子或生活化说法重新解释，再继续提问。

## One-question loop

When a material product decision or unavailable access input is actually missing, ask at most one question at a time. Investigation that can proceed independently needs no question. Offer concrete, mutually exclusive choices when possible and identify the recommended default. After each answer:

1. Save new information and decisions to the existing records above, with sources/dates and affected requirement IDs as applicable.
2. Re-evaluate the remaining unknowns and remove questions answered by the new decision.
3. Ask the next highest-impact question, or stop when the confidence threshold is met.

For new projects and major changes, cover: goal and users, in/out of scope, workflows, permissions, data ownership, integrations, failure/retry behavior, compatibility, rollout, and acceptance evidence. For small changes, ask only missing information that could alter the fix.

## 95% readiness

The proposal is ready when goal, audience, scope, constraints, authoritative owners, cross-layer data flow, edge behavior, and acceptance tests are explicit. Do not continue questioning for cosmetic preferences. Preserve unresolved low-impact choices as documented engineering defaults.

Readiness review: for each dimension write confirmed, repository fact, explicit default, not applicable (with reason), or unresolved. A high-impact unresolved item keeps the interview open; a default must not masquerade as a user decision. Keep the next question tied to the last answer and the highest-impact remaining choice. Use [the decision-log template](../assets/templates/decision-log.md) if no project log exists.

## Module review

If a new choice conflicts with an earlier user principle or approved requirement, preserve both sources and explain which behavior changes, which remains, and whether an exception is intended. Ask only about an unresolved material boundary; an explicit instruction replacing the old rule can be recorded directly. Do not rewrite the old statement merely to make the documents appear consistent. Apply factual corrections to Baseline autonomously, keeping goal changes in a new Spec revision.

A user's goal or answer to a requirement question confirms only its actual scope. For the complete proposal path, show the converged module scope and proposal together when appropriate. One explicit reply covering both may serve both records. For projects that support implementation authorization through the Spec, record the user's explicit authorization for the identified Spec revision and scope. Record the independent Plan and Task review in the Task with its own evidence. Reuse valid earlier approvals within their scope. Record new work outside that scope as pending while independent authorized work continues.

For this review, a module is the cohesive functional topic being discussed with the user; source-directory boundaries do not define a separate review unit. When that discussion concludes, combine the completeness check with the user's module review. Compare the discussion with the current requirements, changes, open/deferred items and related effects, then present that one reviewable summary in plain language. Let the user check understanding, scope and omissions; record their statement, date, reviewed scope and document version. If changes are needed, update that module and its affected links. Do not add a separate concentrated check or approval after every answer; continuous saving during discussion still applies.

Before presenting the module summary, actually assign separable checks of requirement coverage, conflicting prior decisions, linked modules or acceptance observability to independent subagents. The primary agent consolidates their findings and presents the decision to the user. Subagents may prepare a question or explain its technical context, but only the primary agent coordinates and records the user's decision; the user's authority and required human approvals are not delegated.

Keep the whole-system baseline review where required and follow the project's applicable implementation approval path. Under the Spec authorization path, ask the user about a material missing decision when evidence cannot resolve it and the answer changes behavior, permissions, scope, or acceptance. Pause dependent work. Continue independent work covered by the existing authorization and review. Update the affected Spec and authorization after the answer, then independently review the affected planning before resuming. See [SKILL.md](../SKILL.md).

Baseline review accepts the source/worktree version, scope, main findings and stated limits. The agent owns technical and semantic investigation; do not ask the user to guarantee field-level facts or production correctness. The baseline stays current after acceptance: evidence-based factual corrections proceed autonomously, while invalidated product decisions or implementation premises reopen only the affected review under [project-documentation.md](project-documentation.md#continuous-correction).

## Optional requirement and acceptance examples

EARS can help make a requirement's conditions and observable response explicit. Use it when it improves an entry, or keep the project's existing prose, Chinese, tables and other formats. Historical requirements need no conversion, and English keywords such as SHALL are not required. These synthetic examples explain notation only; their product rules are candidates until actually confirmed for the project:

| EARS type | Chinese equivalent and example |
| --- | --- |
| Ubiquitous / 始终型 | 系统应当……；例如：系统应以 UTF-8 编码保存文本记录。 |
| Event-driven / 事件型 | 当……发生时，系统应当……；例如：当用户提交空输入时，系统应显示校验提示。 |
| State-driven / 状态型 | 在……状态期间，系统应当……；例如：在只读状态期间，系统应禁用保存操作。 |
| Unwanted behavior / 异常型 | 如果……异常发生，那么系统应当……；例如：如果保存时网络中断，那么系统应保留当前输入并提示重试。 |
| Optional feature / 可选型 | 在启用……能力的情况下，系统应当……；例如：在启用导出能力的情况下，系统应提供导出入口。 |
| Combined / 组合型 | 明确组合的条件与响应；例如：在启用批量导入能力且处于编辑状态期间，当用户提交空文件时，系统应显示校验提示。 |

The ubiquitous form legitimately has no separate trigger. A well-formed sentence does not prove that a rule is complete, correct or approved. Retain the entry's source, candidate/confirmed/deferred state and the existing review/implementation distinction.

Given–When–Then can describe acceptance as a precondition, action and observable result. For a project-confirmed empty-input rule, an illustrative entry using that project's own requirement/acceptance IDs could read:

> Given / 已知：当前输入为空，且尚未保存记录。
>
> When / 当：用户提交输入。
>
> Then / 那么：显示校验提示，不新增无效记录。

Link the acceptance entry to its existing requirement ID; keep the original IDs, status and traceability. The example's “do not save” rule must also have a confirmed basis before adoption. This notation is readable acceptance, not an installed runner, executable test or passing result. It introduces no parser, lint gate, testing framework or mandatory record structure.

## Record

Keep the current requirements and interview log in the project's existing planning artifacts, linking one authoritative location for each fact or decision. Do not put credentials, secrets, or private user data in them. When an answer changes scope, carry it into the affected Spec, Plan and Tasks before dependent implementation; keep target requirements separate from the current-system baseline.
