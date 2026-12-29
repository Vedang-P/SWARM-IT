# Planning and Scheduling — Map Before You Megacook

Read when decomposing substantial work or scheduling more work than
available slots. The goal is throughput on the critical path, not maximum
agent count. CHAT, a big number is not a plan.

## Build a task graph

For every candidate assignment, identify an observable output, required
inputs, ownership, dependencies, and how completion will be checked. Split
along boundaries that can move independently: distinct components,
hypotheses, source questions, or risk areas. Combine tiny tightly coupled
edits; separate tasks that can produce independently useful evidence.

**Name the job, one job per team.** Every team gets a short job name — car
guys, biome guys, API guys, tests guys, review guys — plus the files or
folders it OWNS, the files it may READ but not edit, and a definition of
done that can be checked (command, test, file exists, screenshot). No two
teams own the same mutable file: if everybody does everything, they step on
each other and it's chaos. That is not a metaphor; it is the scheduling
constraint.

Identify shared state explicitly: files, databases, ports, editor
sessions, browser sessions, rate limits, build caches, and deployment
environments.

Example: `contract → {API guys, UI guys, test design} → integration →
end-to-end check`. API and UI can run concurrently once the contract is
stable. The coordinator may create the contract while a read-only scout
investigates current behavior, then dispatch implementations. A task is
ready when its inputs and ownership are clear; do not block ready tasks on
unrelated work merely to preserve a wave boundary.

## Schedule

1. Discover the actual concurrency limit, available delegation tools and
   relevant restrictions; do not infer capacity from a catchphrase. Honor
   explicit user budgets and limits. (See cost section below — the "128"
   lesson.)
2. Start independent high-impact or critical-path work first. Keep one
   owner for each mutable shared resource. Use read-only assignments when
   ownership cannot be split safely.
3. Give the coordinator a distinct task, such as interface design,
   integration preparation, or an uncovered implementation. Do not
   duplicate a worker's edits. The coordinator who just watches the meter
   is a cubicle nobody needed.
4. As each result arrives, validate its handoff enough to unblock
   successors; schedule ready work into freed slots. Use wave barriers
   only where dependencies require them.
5. Reassess if tasks grow, assumptions break, or the critical path shifts.
   Stop adding agents when useful independent work is exhausted,
   integration becomes the bottleneck, or resources are constrained. When
   the PC starts struggling, that is data — stop, serialize, protect the
   work already landed.
6. **Checkpoint undo before parallel edits land.** Record the base
   revision and any pre-existing user edits, in the ledger, before Stage 3.
   The December streams learned what Git was *while* the swarm was already
   cooking; this skill learns it first. No checkpoint, no megacook on a
   shared checkout.

## Coordination ledger — the cubicles

For complex or interrupted work, keep this compact table in memory or in a
user-approved/appropriate project artifact; do not create a file by
default. Think of each row as a cubicle in the virtual office: a named
team, sitting at a terminal, with a job and a state. A team without a row
is not running, whatever anybody claims.

| ID | Team (job name) | Outcome | Owner | Depends on | Scope / shared state | State | Evidence / next action |
|---|---|---|---|---|---|---|---|
| A | contract guys | Establish API contract | coordinator | — | shared interface | running | publish contract |
| B | API guys | Implement API | worker 1 | A | `server/` | blocked | waiting on A |
| C | UI scouts | Inspect existing UI | worker 2 | — | read-only | running | report integration points |

States: ready, running, blocked, completed, integrated, verified, failed,
or cancelled. **Completed ≠ integrated ≠ verified.** A worker can be
completed while its result is not yet integrated or verified, and the
ledger must say so. On resume, compare the ledger against actual artifacts
and runtime state; stale status is not evidence. Preserve existing state
when merging. Cross-session swarms may persist the ledger (the swarm
passport) only when resumption justifies the file.

## Cost and token smashing

Estimate capacity qualitatively: work that needs the same files, a single
shared UI, or one decision usually serializes; independent source review
often parallelizes well. Read-heavy tasks can still duplicate expensive
context — fifty agents each re-reading the repo is fifty context bills for
one answer.

The December 2026 numbers, kept honest:

- **23 agents on a single sedan** was claimed on stream. One job, twenty-
  three workers: fan-out without a partitionable job is token smashing.
- **~53 concurrent agents** reportedly made the host PC struggle. Resource
  limits are real limits; hitting them degrades the work already landed.
- **128** was a *configuration ceiling* posted by OpenAI's Codex lead for
  xQc's setup, with the explicit warning that it "will destroy your
  usage." No source reports 128 agents actually running at once. A ceiling
  is a cap to respect under load — never a target, never a marketing
  number, never evidence of throughput.
- Reported spend reached **thousands of dollars** (single-stream meters
  around \$8k against a \$10k limit were shown on stream) before unlimited
  usage was granted. That rescue is not a strategy.

Rules:

1. Before `zerg`/`megacook`, state the cap in the frame: host slot limit,
   user budget, stop condition. "As many as possible" is not a cap.
2. Prefer the smallest team whose jobs are genuinely independent. Add a
   team only when it owns a job no existing team owns.
3. Keep briefs focused (see
   [worker contracts](worker-contracts.md)); reuse a worker for a relevant
   follow-up if the runtime supports it instead of re-briefing a fresh
   context.
4. The platform's actual usage accounting governs; this skill does not
   promise savings, speedups, or a per-agent price. If usage is observable,
   report it in the Stage 7 record; if it is not, say that.
