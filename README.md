# IE Copilot — General Agent Runtime

IE Copilot is a LangGraph-based **general-purpose Agent Runtime** for evidence-grounded, tool-using, verifiable task execution.

It is **not** a coding-only agent and it is **not** a debate-only system.

The target architecture separates three independent concerns:

```text
Planning strategy
  none | local | explicit_plan | hierarchical

Execution policy
  direct | react | workflow | tool_loop

Coordination topology
  single | multi_agent | supervisor_worker | deliberation
```

This means a task may use an explicit plan with one agent, a ReAct-like tool loop with no multi-agent coordination, or parallel specialists with selective deliberation only when material disagreement appears.

## Current status

The repository already contains two important validated foundations:

1. **Evidence-Grounded Multi-Agent Deliberation** — a tested coordination strategy with structured Claim / Challenge / Evidence / Revision / Consensus semantics.
2. **Coding vertical slice** — a practical `vibe` workflow using workspace evidence and safe unified-diff application.

These are now being moved behind a generic runtime/profile architecture rather than defining the product boundary.

Current roadmap: [`docs/EXECUTION_PLAN.md`](docs/EXECUTION_PLAN.md)  
Live execution state: [`docs/TASKS.md`](docs/TASKS.md)  
General runtime design: [`docs/design/general-agent-runtime-v1.0.md`](docs/design/general-agent-runtime-v1.0.md)

## General runtime target

```text
User Goal
   ↓
Task Intake / Normalization
   ↓
TaskProfile
   ↓
Runtime Router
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
   ├─ retryable → repair / replan / gather evidence
   └─ terminal/budget → best-effort FinalResult
```

The core runtime must not contain domain checks such as `if coding` or `if research`. Domain behavior is configured through profiles, skills, capabilities and strategy selection.

## Existing deliberation capability

The current deliberation implementation deliberately avoids "agents free-chat until majority vote".

It already supports:

- deterministic Claim occurrence identity;
- Claim and Position clustering;
- explicit `debate_queue`;
- targeted Challenge routing;
- Evidence → Claim relations;
- Revision provenance;
- `MAINTAIN / WEAKEN / REVISE / ABANDON`;
- composite consensus policy;
- position snapshots and deterministic replay;
- Agent/Evidence failure isolation and budgets.

This implementation will become `CoordinationStrategy.Deliberation` in the general runtime.

## Existing OpenAI-compatible path

Model access uses OpenAI-compatible structured outputs and central runtime settings.

```bash
export OPENAI_API_KEY=...
export OPENAI_MODEL=your-model
export OPENAI_BASE_URL=https://your-endpoint/v1   # optional
```

CI includes a local HTTP OpenAI-compatible contract test that exercises actual `ChatOpenAI` requests through conflict → revision → consensus without requiring an external API key.

## Existing coding profile / vertical slice

The coding path remains available while the generic runtime is built.

```bash
uv sync --extra dev

uv run ie-copilot vibe \
  "Add bounded retry with exponential backoff and regression tests" \
  --file src \
  --file tests/unit
```

Save a patch without changing the worktree:

```bash
uv run ie-copilot vibe \
  "Fix the timeout bug" \
  --file src \
  --patch-out /tmp/ie-copilot.patch
```

Explicitly apply a validated patch:

```bash
uv run ie-copilot vibe \
  "Fix the timeout bug" \
  --file src \
  --apply
```

`--apply` rejects unsafe paths, runs `git apply --check`, and only then applies the patch. It never commits or pushes automatically.

Full coding-profile guide: [`docs/VIBE_CODING.md`](docs/VIBE_CODING.md).

## Existing general deliberation CLI

```bash
uv run ie-copilot ask "Which database should this workload use, and why?"
```

Legacy positional form remains:

```bash
uv run ie-copilot "Which database should this workload use, and why?"
```

These commands are transitional entry points. The next milestone is a generic `TaskRequest → TaskProfile → Runtime Router` lifecycle.

## Observability

The runtime uses OpenTelemetry/OpenInference conventions. Phoenix is optional.

Generic runtime semantic attributes will use:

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

Deliberation-specific spans continue to use `debate.*`.

Hidden chain-of-thought is not required or persisted; observability records structured state, actions, evidence, decisions and provenance.

See [`docs/observability.md`](docs/observability.md).

## Tests

```bash
uv run pytest
uv run ruff check .
```

Test taxonomy:

```text
tests/unit/         deterministic default suite
tests/integration/ explicit integration contracts
tests/e2e/         explicit live-system tests
```

CI currently verifies Python 3.10 and 3.13 plus the OpenAI-compatible HTTP contract path.

## Engineering docs

Read in this order before changing architecture:

1. [`AGENTS.md`](AGENTS.md) — mandatory Superpowers/TDD workflow.
2. [`docs/TASKS.md`](docs/TASKS.md) — live task state and current active task.
3. [`docs/EXECUTION_PLAN.md`](docs/EXECUTION_PLAN.md) — General Agent roadmap and gates.
4. [`docs/design/general-agent-runtime-v1.0.md`](docs/design/general-agent-runtime-v1.0.md) — generic runtime architecture.
5. [`docs/design/multi-agent-deliberation-system-design-v1.0.md`](docs/design/multi-agent-deliberation-system-design-v1.0.md) — deliberation strategy design.
6. [`docs/VIBE_CODING.md`](docs/VIBE_CODING.md) — existing coding vertical slice.

## Immediate next milestone

**Phase G0 — Generic runtime contracts.**

The first task is `G0-01`: define `TaskRequest` and `TaskProfile` without any coding/debate-specific fields. From there the runtime will add independent planning/execution/coordination policies, generic state, planner/executor/verifier protocols, a capability registry, and a deterministic router.

The General Agent MVP gate is passed only when the **same core engine** can execute multiple task classes through different profiles/capabilities without domain-specific runtime branches.
