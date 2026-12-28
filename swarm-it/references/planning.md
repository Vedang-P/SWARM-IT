# Planning and scheduling

Read when decomposing substantial work or scheduling more work than available slots. The goal is throughput on the critical path, not maximum agent count.

## Build a task graph

For every candidate assignment, identify an observable output, required inputs, ownership, dependencies, and how completion will be checked. Split along boundaries that can move independently: distinct components, hypotheses, source questions, or risk areas. Combine tiny tightly coupled edits; separate tasks that can produce independently useful evidence. Identify shared state: files, databases, ports, editor sessions, rate limits, and deployment environments.

Example: `contract → {API, UI, test design} → integration → end-to-end check`. API and UI can run concurrently once the contract is stable. The coordinator may create the contract while a read-only worker investigates current behavior, then dispatch implementations. A task is ready when its inputs and ownership are clear; do not block ready tasks on unrelated work merely to preserve a wave boundary.

## Schedule

1. Discover the actual concurrency limit, available delegation tools and relevant restrictions; do not infer capacity from a catchphrase. Honor explicit user budgets and limits.
2. Start independent high-impact or critical-path work first. Keep one owner for each mutable shared resource. Use read-only assignments when ownership cannot be split safely.
3. Give the coordinator a distinct task, such as interface design, integration preparation, or an uncovered implementation. Do not duplicate a worker's edits.
4. As each result arrives, validate its handoff enough to unblock successors; schedule ready work into freed slots. Use wave barriers only where dependencies require them.
5. Reassess if tasks grow, assumptions break, or the critical path shifts. Stop adding agents when useful independent work is exhausted, integration becomes the bottleneck, or resources are constrained.

## Coordination ledger

For complex or interrupted work, keep this compact table in memory or in a user-approved/appropriate project artifact; do not create a file by default.

| ID | Outcome | Owner | Depends on | Scope / shared state | State | Evidence / next action |
|---|---|---|---|---|---|---|
| A | Establish API contract | coordinator | — | shared interface | running | publish contract |
| B | Implement API | worker 1 | A | `server/` | blocked | waiting on A |
| C | Inspect existing UI | worker 2 | — | read-only | running | report integration points |

States: ready, running, blocked, completed, integrated, verified, failed, or cancelled. A worker can be completed while its result is not yet integrated or verified. On resume, compare the ledger against actual artifacts and runtime state; stale status is not evidence. Preserve existing state when merging.

## Cost and complexity

Estimate capacity qualitatively: work that needs the same files, a single shared UI, or one decision usually serializes; independent source review often parallelizes well. Read-heavy tasks can still duplicate expensive context. Keep briefs focused and reuse a worker for a relevant follow-up if the runtime supports it. The platform's actual usage accounting governs; do not promise savings or speedups.
