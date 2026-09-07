# IE Copilot — Live Task Board

**Purpose:** single operational source of truth for task execution state.  
**Workflow:** Superpowers. See `AGENTS.md`.  
**Last updated:** 2026-09-07 09:52 +08:00

## Status legend

| Status | Meaning |
|---|---|
| `TODO` | Accepted, not started |
| `IN_PROGRESS` | Actively being executed |
| `BLOCKED` | Cannot proceed; blocker/root-cause/next step recorded |
| `DONE` | Acceptance criteria and verification completed |
| `CANCELLED` | Removed from scope with reason |

## Current focus

**Product direction:** General-purpose Agent Runtime  
**Active phase:** Phase G0 — 通用运行时契约  
**Active task:** `G0-01` — TaskRequest / TaskProfile contract  
**Important correction:** Vibe Coding is a completed coding vertical slice/profile, not the core product boundary. Existing deliberation is a coordination strategy, not the whole runtime architecture.

## Completed foundations

### Phase 0 — 架构基线与 MVP 骨架

| ID | Task | Status | Evidence / Notes |
|---|---|---|---|
| P0-01 | 仓库 / feature branch 初始化 | DONE | `kuntali/ie-copilot`, `feat/multi-agent-deliberation-mvp`, PR #1 |
| P0-02 | LangGraph 多 Agent 审议 MVP | DONE | solve → assess → debate/evidence/revise → finalize |
| P0-03 | Claim / Challenge / Evidence / Revision / Consensus 模型 | DONE | Pydantic structured domain model |
| P0-04 | 复合 Consensus Policy | DONE | agreement + evidence + critical objections + budget |
| P0-05 | EvidenceProvider 抽象 | DONE | protocol + Null/Callable adapters |
| P0-06 | OpenAI-compatible Agent 骨架 | DONE | structured-output `ChatOpenAI` adapter |
| P0-07 | Phoenix / OpenTelemetry / OpenInference 骨架 | DONE | runtime instrumentation + observability docs |
| P0-08 | 设计基线 / Superpowers / Task Board | DONE | docs + `AGENTS.md` |

### Phase 1 — 可信工程基线

| ID | Task | Status | Evidence / Notes |
|---|---|---|---|
| P1-01..03 | CI / uv.lock / frozen install | DONE | repeatable dependency path |
| P1-04 | Ruff | DONE | Python 3.10/3.13 CI |
| P1-05 | deterministic unit tests | DONE | no external API required |
| P1-06 | round/tool-call budgets | DONE | boundary coverage |
| P1-07 | Agent failure / timeout degradation | DONE | structured `AgentFailure` |
| P1-08 | EvidenceProvider failure isolation | DONE | structured `EvidenceFailure` |
| P1-09 | structured-output failure classification | DONE | runtime/timeout/structured_output |
| P1-10 | empty/duplicate Claim validation | DONE | deterministic schema guards |
| P1-11 | concurrent identity isolation | DONE | spoofing rejected |
| P1-12 | unit/integration/e2e taxonomy | DONE | physical dirs + strict markers |
| P1-GATE | engineering baseline | DONE | CI #215 success on Python 3.10/3.13 |

### Phase 2 — 审议协议正确性

| ID | Task | Status | Evidence / Notes |
|---|---|---|---|
| P2-01 | Claim occurrence identity / normalization | DONE | deterministic occurrence IDs + `ClaimCluster` |
| P2-02 | Position clustering | DONE | `PositionCluster` |
| P2-03 | explicit debate queue | DONE | `DebateItem` |
| P2-04 | targeted challenge routing | DONE | conflict targets only |
| P2-05 | Evidence → Claim relation | DONE | supports/attacks/neutral |
| P2-06 | Revision provenance | DONE | before/after/triggers/evidence refs |
| P2-07 | MAINTAIN / WEAKEN / REVISE / ABANDON | DONE | `RevisionAction` |
| P2-08 | Consensus structured-state based | DONE | independent from final wording |
| P2-09 | Position snapshots | DONE | round snapshots |
| P2-10 | deterministic replay | DONE | stable replay signature |
| P2-GATE | protocol correctness | DONE | CI #239 success on Python 3.10/3.13 |

### Phase 3 — OpenAI-compatible model path

| ID | Task | Status | Evidence / Notes |
|---|---|---|---|
| P3-01 | RuntimeSettings / AgentFactory | DONE | central provider config |
| P3-02 | versioned prompts | DONE | prompt version metadata |
| P3-03 | structured outputs | DONE | proposal/challenge/revision schemas |
| P3-04 | bounded parser retry | DONE | parser/schema only |
| P3-05 | model/prompt metadata observability | DONE | structured span metadata |
| P3-06 | HTTP OpenAI-compatible contract integration | DONE | actual `ChatOpenAI` against local contract server |
| P3-GATE | model path verified | DONE | CI #287 openai-contract success |

### Coding vertical slice — retained as a Domain Profile candidate

| ID | Capability | Status | Evidence / Notes |
|---|---|---|---|
| VIBE-01..10 | coding CLI/workspace evidence/diff/safe apply/json trace | DONE | existing implementation retained |
| VIBE-GATE | coding vertical slice usable | DONE | README + `docs/VIBE_CODING.md`; safe explicit apply |

This work is **not being deleted**. It will later be wrapped behind `profiles/coding` and generic capabilities once the core contracts are ready.

---

# Phase G0 — General Agent Runtime Contracts

Design baseline: `docs/design/general-agent-runtime-v1.0.md`  
Roadmap: `docs/EXECUTION_PLAN.md`

| ID | Task | Status | Evidence / Notes |
|---|---|---|---|
| G0-01 | Define `TaskRequest` / `TaskProfile` contract | IN_PROGRESS | First generic abstraction; must contain no coding/debate-specific fields |
| G0-02 | Separate Planning / Execution / Coordination policy axes | TODO | no flat Plan/ReAct/Multi-Agent enum |
| G0-03 | Generic `AgentRuntimeState` contract | TODO | task/profile/plan/actions/observations/artifacts/verification/budget/status |
| G0-04 | Planner protocol + `NoPlanner` baseline | TODO | deterministic tests |
| G0-05 | Executor protocol + Action/Observation/StepResult | TODO | domain-neutral executor contract |
| G0-06 | Verifier protocol + verification outcomes | TODO | pass/retryable_fail/terminal_fail |
| G0-07 | CapabilityRegistry | TODO | tool/service/algorithm schema + side-effect/permission metadata |
| G0-08 | CoordinationStrategy abstraction | TODO | single/parallel/deliberation adapter |
| G0-09 | Deterministic Runtime Router | TODO | routes from TaskProfile, not task-name hardcoding |
| G0-10 | Generic runtime lifecycle graph | TODO | intake→profile→route→plan?→execute→verify→finish/retry/replan |
| G0-11 | Adapt existing deliberation behind generic coordination interface | TODO | no behavior regression |
| G0-12 | Adapt existing coding path behind profile/capabilities | TODO | preserve current coding tests |
| G0-GATE | Same core engine passes 4+ domains + verification repair scenario | TODO | direct, multi-step tool, coding, deliberation, repair/replan |

## Phase G1 — Capability / Tool / Skill System

| ID | Task | Status | Evidence / Notes |
|---|---|---|---|
| G1-01 | Capability schema / registry | TODO | entry after G0 gate |
| G1-02 | generic tool executor | TODO | timeout/retry/idempotency |
| G1-03 | side-effect + permission policy | TODO | read/write/destructive boundaries |
| G1-04 | Skill manifest and capability binding | TODO | reusable skill packs |
| G1-05 | MCP/internal service adapter | TODO | provider-neutral |
| G1-GATE | three heterogeneous capabilities through one executor | TODO | policy must block unauthorized writes |

## Later General-Agent Phases

| Phase | Status | Scope |
|---|---|---|
| G2 — Context / Memory / Artifact | TODO | context selection, compression, artifacts, checkpoint/resume |
| G3 — Durable Execution / HITL | TODO | approval, pause/resume, cancellation, wall-clock budgets |
| G4 — General Evidence / Verification | TODO | Search/RAG/DB/API/tool evidence + verifier registry |
| G5 — Observability / Evaluation | TODO | generic semantic spans + cross-strategy benchmarks |
| G6 — Domain Profiles | TODO | general/research/coding/operations/report/data-analysis |
| G7 — Enterprise Integration | TODO | Nacos/MCP/RAGFlow/Elasticsearch/DBAC/k3s/governance |

## Architectural invariants going forward

1. Core runtime must not branch on `if task == coding` or `if task == research`.
2. Planning strategy, execution policy and coordination topology are independent dimensions.
3. Deliberation is optional and selectively triggered, never mandatory for every task.
4. Tools/skills enter through `CapabilityRegistry`, not by importing domain tools into runtime nodes.
5. Model prose is not external evidence.
6. Verification is a first-class runtime stage, not an optional final prompt.
7. Domain profiles configure the generic runtime; they do not fork the runtime.
8. Existing tested functionality must migrate incrementally without behavior regression.

## Update protocol

Every coding session/turn that changes repository state must update this file as part of the same logical work:

1. mark selected work `IN_PROGRESS` before implementation;
2. record RED/GREEN or root-cause evidence;
3. mark `BLOCKED` immediately if verification cannot continue;
4. mark `DONE` only after planned verification passes;
5. never label a domain vertical slice as completion of the general runtime;
6. do not advance past a phase gate without explicit evidence.
