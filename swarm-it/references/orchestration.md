# Orchestration patterns

Use these patterns as choices, not mandatory stages. The platform's actual delegation tools and higher-priority instructions govern execution.

## Partition by outcome

- **Investigation:** Assign distinct questions or sources; require evidence and uncertainty. The coordinator compares findings and resolves contradictions.
- **Implementation:** Agree on interfaces first; assign independently owned components and a separate integration owner. Shared configuration, migrations, and generated files need explicit ownership. Integrate incrementally and test the assembled behavior.
- **Review:** Divide by meaningful risk areas or ask an independent reviewer to examine a completed change. Provide the task and relevant artifacts, not a suggested conclusion. Verify reported findings before acting.
- **Mixed work:** Parallelize a bounded investigation with a distinct implementation or verification task only if neither depends on an unresolved decision from the other.

## Example delegation brief

> Goal: Add the search results component described in the project requirements. You own `src/SearchResults.tsx` and its focused tests; do not edit shared routing or configuration. Follow existing component conventions. Verify the component's loading, empty, and result states. Report changed files, commands and outcomes, and any interface decisions or blockers. Other workers share the workspace; preserve their changes.

Adapt paths, authority, and validation to the actual task. A research brief should request source links and distinguish observed facts from inference instead of assigning code ownership.

## Dependency and failure handling

Write down the dependency only when it aids coordination: e.g. interface agreement → parallel components → integration → end-to-end check. Start tasks whose inputs are ready; unblock downstream work as soon as reliable results arrive. Give an agent a follow-up if its output lacks essential evidence. If a shared interface changes, notify affected workers promptly and recheck their work. If a task is blocked, identify the specific missing input, switch to independent work, and do not pretend it succeeded.

Stop scaling when additional agents would compete over the same state, duplicate work without a clear purpose, exceed available slots or budget, or leave integration as the bottleneck. User-specified limits and the runtime's policies always apply. Persistent instructions or agent configuration changes require the relevant authorization; the skill never changes global settings on its own.
