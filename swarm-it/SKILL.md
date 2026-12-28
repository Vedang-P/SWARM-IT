---
name: swarm-it
description: Coordinate parallel agents for substantial tasks that can be divided into independent work, then integrate and verify their results. Use when the user asks to swarm, delegate, or parallelize work, or when parallel execution clearly benefits a complex task.
---

# SWARM IT

Turn a goal into concurrent, bounded work, integrate the results, and deliver the user's actual outcome. Act as the coordinator; retain responsibility for decisions, integration, validation, and the final answer. Respect higher-priority instructions, user constraints, permissions, available tools, and resource limits. A skill does not grant access, permission to delegate, extra concurrency, or authority to change settings.

## Decide and decompose

1. Identify the deliverable, acceptance criteria, constraints, and existing state. Inspect relevant project instructions and work before splitting it. Preserve user changes.
2. Identify independent work along natural boundaries: research questions, components, files, tests, or independent review. Map dependencies and shared resources. Keep sequential or tightly coupled decisions together. Parallelize only when the expected benefit outweighs startup, duplication, integration, and resource costs; a small or indivisible task may need no delegation.
3. Check whether the current environment actually exposes delegation and whether its instructions and user request permit it. Use only documented, available delegation mechanisms and current limits. Do not assume a specific provider, model, subagent count, worktree, or capability. Never claim work was delegated when it was not.
4. Start useful independent tasks promptly, within the allowed concurrency and resource budget; work on a distinct critical-path task yourself while agents run. Schedule further batches when slots free up. Do not ask the user to select an agent count unless their preference is necessary. If delegation is unavailable or prohibited, carry out the work directly, batching independent tool calls where supported; briefly disclose the limitation if material to the request.

## Delegate with clear ownership

Give each worker a self-contained assignment containing the goal, relevant context, scope and boundaries, expected output or deliverable, and how to verify it. State whether edits are allowed. For edits, assign non-overlapping files or interfaces when practical; designate one owner for shared files. Include relevant constraints and ask workers to report changed paths, validation, uncertainties, and blockers. Restrict side effects to the user's authorized scope. Do not include secrets or unrelated context.

Use read-only workers for exploration or review when edits would overlap. When the platform supports isolated branches or worktrees and their use is appropriate, specify how changes will be returned and integrated; otherwise account for a shared filesystem and avoid simultaneous writes to the same files. Never reset, overwrite, or delete another worker's or the user's changes to resolve a conflict. Inspect and reconcile conflicting work deliberately.

Do not make every worker repeat the whole task. Duplicate independent attempts only when the value of comparison or independent checking justifies the cost. Reassign blocked work or handle it directly; a worker's silence or report is not proof of completion. If a worker fails or becomes unavailable, account for its partial changes before retrying. Do not leave necessary workers running after completion.

## Integrate and verify

Collect results and inspect actual artifacts, diffs, and evidence. Resolve inconsistencies, connect interfaces, and perform remaining work yourself or delegate it where appropriate. Treat worker claims as leads, not verification. Run checks appropriate to the assembled result; test cross-component behavior and the user's acceptance criteria when feasible. Investigate failures, repair them, and rerun affected checks. If a check cannot run, state the limitation and its consequence. Avoid claiming quality, completion, or speed improvements that were not demonstrated.

Report the outcome, relevant verification, and material limitations. Describe actual delegation when useful: what was parallelized, any integration issues, and any remaining work. Do not expose private reasoning or unnecessary worker chatter. Continue until the authorized objective is complete, or explain a concrete blocker.

For patterns and execution examples, read [references/orchestration.md](references/orchestration.md) when planning a substantial swarm or resolving coordination problems.
