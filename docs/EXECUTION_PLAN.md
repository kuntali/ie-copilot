# IE Copilot — 执行计划 v2.0

**项目：** `kuntali/ie-copilot`  
**开发基线：** `feat/multi-agent-deliberation-mvp`  
**实时状态：** `docs/TASKS.md`（唯一任务状态源）  
**架构基线：** `docs/design/general-agent-runtime-v1.0.md`

> **项目定位已纠偏：IE Copilot 是通用 Agent Runtime。多 Agent 审议是一种 Coordination Strategy；Vibe Coding 是一个 Domain Profile / Vertical Slice，不是核心产品边界。**

> 所有非平凡工作继续遵循 `AGENTS.md` 中固化的 Superpowers 流程：design/brainstorm → writing-plan → RED → GREEN → review → verification-before-completion。

---

## 1. 总目标

构建一个基于 LangGraph 的通用 Agent Runtime，使同一套核心运行时能够处理研究、知识任务、工具执行、运维分析、数据处理、报告生成、Coding 等不同领域任务。

Runtime 负责：

1. 接收并标准化任意目标；
2. 判断是否需要规划、工具、并行、多 Agent 或审议；
3. 执行动作并管理状态；
4. 将工具结果、检索结果和执行结果转化为可追踪 Evidence / Artifact；
5. 验证结果是否真正满足目标；
6. 在失败时 retry / repair / replan / gather-more-evidence；
7. 在完成、不可恢复或预算耗尽时明确终止；
8. 保持完整可观测、可回放、可评估。

---

## 2. 三个正交架构维度

禁止再用一个平铺枚举把 Plan / ReAct / Multi-Agent 当作互斥架构。

```text
Planning strategy
  none | local | explicit_plan | hierarchical

Execution policy
  direct | react | workflow | tool_loop

Coordination topology
  single | multi_agent | supervisor_worker | deliberation
```

Runtime Router 可以独立选择这三个维度。

---

## 3. 已有资产如何归位

### 已完成并保留

- LangGraph 多 Agent 审议状态机；
- Claim / Challenge / Evidence / Revision / Consensus；
- deterministic protocol / replay；
- OpenAI-compatible structured-output model path；
- failure / timeout / budget / schema guard；
- OpenTelemetry / Phoenix instrumentation substrate；
- Vibe Coding vertical slice；
- Workspace evidence + safe patch apply；
- Python 3.10 / 3.13 CI；
- OpenAI-compatible HTTP contract test。

### 新定位

```text
现有 Debate Graph
    → coordination/deliberation strategy

现有 LLMDebateAgent
    → model-backed actor implementation

现有 WorkspaceEvidenceProvider
    → coding profile capability/evidence adapter

现有 Vibe Coding
    → profiles/coding vertical slice

现有 observability
    → generic runtime tracing substrate
```

不做大爆炸式重构；先建立通用契约，再逐步迁移。

---

# 4. General Agent 路线

## Phase G0 — 通用运行时契约

**优先级：P0**

目标：让核心 Runtime 不包含 coding/debate 特定假设。

### G0-01 TaskRequest / TaskProfile

定义通用输入与规范化任务画像：

- goal / inputs / constraints / expected_outputs；
- complexity；
- requires_tools / planning / verification / evidence；
- parallelizable / coordination_need；
- risk / budget / approval points。

### G0-02 ExecutionPolicy

把 planning、execution、coordination 三个维度建成独立策略配置。

### G0-03 AgentRuntime state contract

建立通用状态：

```text
task
profile
plan
actions
observations
artifacts
verification
budget
status
termination_reason
```

### G0-04 Planner protocol

至少提供：

- NoPlanner；
- ExplicitPlanner protocol；
- deterministic fake planner tests。

### G0-05 Executor protocol

建立 Action / Observation / StepResult；核心 Executor 不理解 Coding / Search / DB 等领域。

### G0-06 Verifier protocol

建立 VerificationResult，并支持：pass / retryable_fail / terminal_fail。

### G0-07 CapabilityRegistry

统一 Tool / MCP / internal service / algorithm 的能力描述、schema、side effect、timeout、permission。

### G0-08 CoordinationStrategy

抽象：

- SingleAgentStrategy；
- ParallelSpecialistStrategy；
- DeliberationStrategy adapter（复用现有实现）。

### G0-09 Runtime Router

第一版使用 deterministic routing policy，不用 LLM 猜架构。

### G0-10 Generic runtime loop

```text
intake
→ profile
→ route
→ optional plan
→ execute
→ observe
→ verify
→ finish / retry / replan / deliberate
```

### G0 Gate

同一 core engine 必须通过至少四类 deterministic scenario：

1. 直接回答任务；
2. plan + 多步工具任务；
3. coding profile；
4. 高不确定性任务进入 deliberation。

并验证 verification fail → repair/replan → success。

---

## Phase G1 — Capability / Tool / Skill 系统

**Entry:** `G0-GATE = DONE`

目标：通用 Agent 的能力来自注册表和 Skill，而不是 Runtime 中的 if/else。

任务：

- `Capability` schema；
- Tool executor；
- permission / side-effect level；
- timeout / retry / idempotency；
- Skill manifest；
- Skill → capabilities binding；
- MCP/internal service adapter；
- generic search/retrieval capability；
- shell/python/file/database 等能力按策略接入。

Gate：至少 3 个不同类型 capability 可由同一 Executor 调用，且 side-effect policy 可阻止未授权写操作。

---

## Phase G2 — Context / Memory / Artifact

**Entry:** `G1-GATE = DONE`

目标：解决长任务上下文与跨步骤信息管理。

任务：

- ContextManager；
- step-local context；
- relevant-state selection；
- compression/summarization policy；
- Artifact store；
- short-term task memory；
- checkpoint/resume；
- provenance links。

注意：压缩后的摘要属于 runtime context artifact，不应伪装成原始 user/tool 消息。

---

## Phase G3 — Durable execution / HITL

目标：任务可以暂停、审批、恢复，而不是一次 Chat 请求内死循环。

任务：

- checkpoint store；
- approval nodes；
- destructive action gate；
- retry/backoff；
- resume semantics；
- cancellation；
- timeout / wall-clock budget。

---

## Phase G4 — General Evidence / Verification

目标：把 Evidence-Grounded 原则推广到所有任务，而不只是 Debate。

任务：

- generic Evidence model；
- search/RAG/DB/API/tool execution evidence；
- source freshness/trust；
- evidence dedup；
- verifier registry；
- task-specific success criteria；
- evidence-backed repair/replan。

---

## Phase G5 — Observability / Evaluation

目标：既能 debug 单次 Agent，又能评估策略。

Generic semantic attributes：

```text
task.*
plan.*
action.*
agent.*
tool.*
evidence.*
artifact.*
verification.*
```

Deliberation 继续使用 `debate.*`。

Benchmark 至少覆盖：

- direct vs planned；
- single vs multi-agent；
- no evidence vs evidence；
- no verification vs verification；
- deliberation trigger precision；
- task success / cost / latency / tool calls / retries。

---

## Phase G6 — Domain Profiles

通用 Runtime 稳定后，再扩展 profile：

```text
profiles/general
profiles/research
profiles/coding
profiles/operations
profiles/report_generation
profiles/data_analysis
```

现有 Vibe Coding 作为 `profiles/coding` 的首个已验证 vertical slice 保留。

---

## Phase G7 — Enterprise integration

- Nacos / MCP / internal service registry；
- Elasticsearch / RAGFlow / knowledge graph；
- DBAC / permissions；
- k3s deployment；
- audit / redaction / SLO；
- provider/model routing；
- durable storage。

---

# 5. 当前下一步

当前不继续强化 Coding loop，也不先做复杂 RAG。

**下一任务：`G0-01` — TaskRequest / TaskProfile contract。**

完成它之后依次推进 Runtime State → Planner/Executor/Verifier → CapabilityRegistry → CoordinationStrategy adapter → Runtime Router。

只有 `G0-GATE` 通过后，才说明 IE Copilot 从“多 Agent 审议 + Coding vertical slice”真正升级成“通用 Agent Runtime”。

---

# 6. Definition of Done

“通用 Agent”不是“CLI 支持多个命令”。核心 DoD 是：

> 同一个 Runtime Engine，在不加入领域专用分支的情况下，能够通过不同 Profile/Capability/Strategy 组合完成不同类型任务，并以统一 Action / Evidence / Artifact / Verification / Termination 语义执行和审计。
