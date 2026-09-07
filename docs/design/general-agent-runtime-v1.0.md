# IE Copilot — General Agent Runtime Design v1.0

## 1. Product intent

IE Copilot is a **general-purpose agent runtime**, not a coding-only agent and not a debate-only system.

The runtime accepts an arbitrary goal, decides how much planning/coordination/tool use is needed, executes work through capabilities, gathers evidence, verifies outcomes, and terminates with an auditable result.

Coding, research, operations analysis, report generation, knowledge work and other domains are vertical profiles built on top of the same runtime.

## 2. Architectural correction

Planning, execution and coordination are orthogonal concerns and must not be represented as one flat enum.

```text
Planning strategy
  none | local | explicit_plan | hierarchical

Execution policy
  direct | react | workflow | tool_loop

Coordination topology
  single | multi_agent | supervisor_worker | deliberation
```

Examples:

- a single agent can use an explicit plan + ReAct execution;
- a multi-agent task can first create one global plan, then fan out workers;
- deliberation can be inserted only for controversial/high-risk decisions;
- a deterministic workflow can still delegate selected nodes to agents.

## 3. Core runtime model

```text
User Goal
   ↓
Task Intake / Normalization
   ↓
TaskProfile
   ↓
Execution Router
   ├─ direct
   ├─ plan-execute
   ├─ react/tool-loop
   ├─ deterministic workflow
   └─ multi-agent coordination
           └─ optional deliberation
   ↓
Capability / Tool Layer
   ↓
Evidence + Artifacts + State
   ↓
Verifier
   ├─ pass → FinalResult
   ├─ recoverable → replan / retry / gather more evidence
   └─ terminal/budget → best-effort FinalResult
```

The router selects **how to solve**, while tools/skills define **what the runtime can do**.

## 4. First-class domain objects

### TaskRequest

```text
id
goal
inputs
constraints
expected_outputs
risk_level
budget
metadata
```

### TaskProfile

Normalized interpretation of the task:

```text
task_type
complexity
requires_tools
requires_external_evidence
requires_planning
requires_verification
parallelizable
coordination_need
human_approval_points
```

### ExecutionPlan

```text
plan_id
steps[]
dependencies
success_criteria
revision
```

A plan is optional. Simple tasks should not be forced through planning.

### Action

```text
action_id
step_id
actor_id
capability
tool_name
input
status
```

### Observation / Evidence

Tool results, retrieved documents, execution output and external facts are observations/evidence. Model-generated prose is never silently upgraded to external evidence.

### Artifact

A durable task output, for example:

- document
- code patch
- report
- table
- query result
- configuration
- structured JSON

### VerificationResult

```text
criterion
status
observed
expected
evidence_refs
retryable
```

### FinalResult

```text
answer
artifacts
verification
unresolved_items
termination_reason
execution_summary
```

## 5. Runtime abstractions

### AgentRuntime

Owns lifecycle and state transitions. It must not contain domain-specific coding assumptions.

### Planner

Optional strategy interface. Implementations may include:

- NoPlanner
- LightweightPlanner
- ExplicitPlanner
- HierarchicalPlanner

### Executor

Runs plan steps/actions. Execution policy may be direct, ReAct-like, deterministic workflow or tool-loop.

### CapabilityRegistry

The stable boundary for tools, APIs and skills.

```text
Capability
  name
  description
  input_schema
  output_schema
  side_effect_level
  permissions
  timeout
  idempotency
```

Capability types may include search, retrieval, databases, Python, shell, HTTP APIs, files, enterprise MCP/services, coding tools and domain algorithms.

### Verifier

Checks whether the requested outcome actually satisfies success criteria. Verification may be deterministic, tool-backed, rule-based or model-assisted.

### ContextManager

Builds the working context for each action/agent from task state, artifacts, relevant history and retrieved evidence. Context compression is a separate policy concern from execution.

### CheckpointStore

Persists recoverable runtime state for resume/replay.

### CoordinationStrategy

Controls actor topology. Implementations:

- SingleAgentStrategy
- SupervisorWorkerStrategy
- ParallelSpecialistStrategy
- DeliberationStrategy

The existing Evidence-Grounded Multi-Agent Deliberation protocol becomes one implementation here rather than the root application architecture.

## 6. Skills and domain profiles

A **Skill** packages reusable instructions + capability bindings + optional validators for a narrow activity.

A **DomainProfile** is a higher-level configuration bundle selecting skills, roles, tools and policies for a domain.

Examples:

```text
profiles/
  general
  research
  coding
  operations
  report_generation
  data_analysis
```

The existing Vibe Coding implementation becomes the first `coding` profile / vertical slice.

## 7. Routing policy

Routing should be policy-driven and observable, not hard-coded as task-name checks.

Initial deterministic policy can use task features:

```text
simple + no tool + low risk
    → direct single agent

multi-step but low uncertainty
    → explicit plan + executor

tool-dependent and open-ended
    → tool loop / ReAct-like executor

independent subtasks
    → parallel specialists

material disagreement / high uncertainty
    → deliberation strategy
```

Later, the router can be learned/evaluated, but deterministic rules must remain as a baseline.

## 8. Deliberation boundary

Deliberation is expensive and should be triggered selectively.

Use it when one or more hold:

- materially conflicting candidate solutions;
- high-impact decision with insufficient evidence;
- verifier rejects a result and multiple plausible repairs exist;
- explicit user request for adversarial review;
- policy marks the decision as requiring independent review.

Do not debate every tool call or every routine step.

## 9. Verification loop

The generic runtime loop is:

```text
ACT
 ↓
OBSERVE
 ↓
VERIFY
 ├─ PASS → continue/finalize
 ├─ RETRYABLE → gather evidence / repair / replan
 └─ TERMINAL → best-effort finalize
```

This loop is domain-neutral. Coding tests, database checks, API responses, retrieved citations and report validators are merely different verifier implementations.

## 10. Human-in-the-loop

Human intervention is a policy-controlled node, not a special-case chat behavior.

Typical triggers:

- ambiguous intent that changes execution materially;
- destructive or privileged action;
- unresolved high-risk disagreement;
- requested approval before external side effects;
- budget exhaustion with consequential uncertainty.

## 11. Observability

Every run should correlate:

```text
run_id
task_id
plan_id
step_id
action_id
agent_id
capability/tool_call_id
artifact_id
evidence_id
verification_id
```

Existing `debate.*` attributes remain for deliberation spans; generic spans use `agent.*`, `task.*`, `plan.*`, `action.*`, `tool.*`, `artifact.*`, `verification.*`.

Do not persist hidden chain-of-thought. Persist structured actions, evidence, summaries, decisions and provenance.

## 12. Repository target structure

```text
src/ie_copilot/
  runtime/
    engine.py
    state.py
    router.py
    planner.py
    executor.py
    verifier.py
    context.py
    checkpoint.py
  capabilities/
    registry.py
    base.py
    ...
  coordination/
    single.py
    parallel.py
    supervisor.py
    deliberation/
      graph.py
      models.py
      normalization.py
      replay.py
  skills/
    ...
  profiles/
    general.py
    coding.py
    research.py
  providers/
    models.py
    evidence.py
  observability/
  cli.py
```

Migration should be incremental; existing tested modules must not be mass-moved before generic contracts are established.

## 13. Compatibility strategy

Existing assets are retained:

- Evidence-Grounded Deliberation → coordination strategy;
- OpenAI-compatible agents → model-backed actor/provider;
- WorkspaceEvidenceProvider → coding/profile capability;
- Vibe CLI → coding profile entry point;
- Phoenix/OpenTelemetry → generic runtime observability substrate.

No working capability should be deleted merely because the core abstraction is widened.

## 14. Definition of a general-agent MVP

The runtime is considered genuinely general only when the **same core engine**, without domain-specific branches, can pass at least four deterministic scenarios:

1. knowledge/research task using retrieval;
2. multi-step tool task using plan/execution;
3. coding task using coding capabilities;
4. disagreement/high-uncertainty task invoking deliberation.

A fifth scenario should demonstrate deterministic verification failure → repair/replan → success.

The key acceptance criterion is architectural reuse, not the number of demos.
