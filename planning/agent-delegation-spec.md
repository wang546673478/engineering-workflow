# Whole-workflow Subagent Delegation

Revision r5 · Confirmed 2026-11-29 (Asia/Shanghai)

## Requirements and acceptance

| Requirement | Acceptance |
| --- | --- |
| **REQ-RA-01** 按 Spec 授权时，Plan 和 Task 至少由一位未参与编写的子智能体独立复核。范围集中可由一人覆盖，多领域按风险分派具体问题。主智能体依据 Spec、Baseline 与证据解决分歧，整合终稿。 | **AT-RA-01** 集中任务经一人覆盖需求、可行性、依赖及验证即可推进。跨权限和迁移任务可分人复核。冲突意见经查证，修订后受影响的内容和跨领域依赖经独立复查，各项结论共同覆盖同版 Plan 和 Task。 |
| **REQ-RA-02** 在工程流程的每个适用阶段，只要有可交给子智能体的工作就实际委派，小修同样适用。人数和职责取决于实际问题、依赖与可用能力。主智能体负责综合并对外沟通，用户决定目标、业务、权限、范围、验收和需要其批准的事项。 | **AT-RA-02** 检查阶段入口与真实分工证据。覆盖接入与 skill 筛选，基线和缺陷调查，需求、选项及决定记录，规划复核，授权内的实施与文档同步，测试与审查，恢复和交付、发布准备。小修可由子智能体查因或验证，无需重开访谈。子智能体可整理证据和问题，主智能体协调向用户提问。 |
| **REQ-RA-03** 将可分工的实现、验证和文档工作交给子智能体，明确责任范围、来源版本、预期结果与写入资源。主智能体集成各部分，安排未参与相应实现的子智能体独立核验合并结果，按项目要求验证完整版本。 | **AT-RA-03** 可隔离的修改并行，共用文件、索引、数据库、端口、生成物等先隔离或安排单写者、串行执行。至少检查一例分项均成功但合并产生矛盾的情形。针对最终树核对跨模块契约、测试及文档，处理缺口，必要修订后重新验证受影响结果。 |
| **REQ-RA-04** 分派遵守用户权限、项目适用批准、宿主能力和检查要求。记录真实的委派与返回、独立性和可恢复进度。需要独立复核且尚无合适的复核者时，主智能体在宿主支持且有空余并发名额的情况下直接新建子智能体并分派复核，交付适用的 Spec、Baseline、受审版本和检查范围。并发已满时，复用未参与相关编写的空闲子智能体或等名额释放后自动派发。宿主缺少委派能力时，按项目已有的适用审批路径处理，保留待复核项，继续其他已授权工作。 | **AT-RA-04** 覆盖宿主支持且有空余名额的情形，核对真实创建、分派、独立性和返回的复核证据。另用并发暂满和宿主不支持两个场景验证复用、恢复和真实记录。对中断或交接，核对同一输入、结果和版本再恢复。外部发布或生产动作依已有明确授权。若进入本批实施，在另一独立基树快照实际重放增量，核对结果与候选树一致，写入限定在隔离目录。 |

## Confirmation

On 2026-11-29 (Asia/Shanghai), the user confirmed: “我已经看了spec了,spec我认同了”. This confirmation covers REQ-RA-01 through REQ-RA-04 and AT-RA-01 through AT-RA-04, including all three host scheduling cases. Implementation and external publication have separate authorization records in the linked Task.

## Source

Discussion and decision history: [review-allocation.md](review-allocation.md).
