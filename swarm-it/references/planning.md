# Planning and Scheduling

Read when decomposing substantial work or when ready work exceeds
available slots. Optimize throughput on the critical path, not agent count.

## Task graph

For each candidate assignment define: observable output, required inputs,
ownership, dependencies, and completion check. Split along boundaries that
move independently: components, hypotheses, source questions, risk areas.
Combine tiny tightly coupled edits.

Identify shared state: files, databases, ports, editor and browser
sessions, build caches, rate limits, deployment environments.

Example: `contract -> {API, UI, test design} -> integration -> end-to-end
check`. API and UI run concurrently once the contract is stable. The
coordinator can establish the contract while a read-only scout inspects
current behavior. A task is ready when inputs and ownership are clear.

## Schedule

1. Determine actual concurrency limit, delegation tools, and restrictions.
   Honor user budgets and limits.
2. Start highest-impact and critical-path work first. One owner per
   mutable shared resource. Use read-only assignments when ownership
   cannot be split.
3. Give the coordinator a distinct task: interface design, integration
   preparation, or an uncovered implementation.
4. As results arrive, validate each handoff enough to unblock successors;
   dispatch into freed slots. Use wave barriers only where dependencies
   require them.
5. Reassess when tasks grow or the critical path shifts. Stop adding
   agents when independent work is exhausted, integration is the
   bottleneck, or resources are constrained.
6. Record the base revision and pre-existing changes before parallel edits
   on a shared checkout.

## Coordination ledger

For complex or interrupted work, keep this table in memory or a
user-approved project artifact; do not create a file by default.

| ID | Team / job | Outcome | Owner | Depends on | Scope / shared state | State | Evidence / next action |
|---|---|---|---|---|---|---|---|
| A | contract | Establish API contract | coordinator | — | shared interface | running | publish contract |
| B | API | Implement API | worker 1 | A | `server/` | blocked | wait on A |
| C | UI scout | Inspect UI | worker 2 | — | read-only | running | report points |

States: ready, running, blocked, completed, integrated, verified, failed,
cancelled. Completed does not imply integrated or verified. On resume,
compare the ledger with actual artifacts; stale status is not evidence.

## Cost

- State caps before fan-out: host slot limit, user budget, stop condition.
- Prefer the smallest team whose jobs are genuinely independent.
- Keep briefs focused; avoid duplicating expensive context across workers.
- Reuse a worker for a relevant follow-up where supported.
- Report usage when the host exposes it; do not promise savings, speedups,
  or per-agent cost.
