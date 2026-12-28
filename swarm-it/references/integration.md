# Integration and recovery

Read for parallel edits, failed workers, shared state, or long-running handoffs.

## Workspace semantics

Determine whether workers use a shared checkout or isolated branches/worktrees; never assume. In a shared checkout, edits appear immediately, so assign nonoverlapping paths and designate the coordinator or one worker as owner for shared files. If overlap is unavoidable, serialize those edits or split into read-only analysis and one implementation owner. Coordinate builds, ports, browser sessions, and databases as shared resources too.

In isolated workspaces, record the base revision and how changes will return; inspect each diff and apply or merge using the host's supported workflow. Handle conflicts explicitly. Preserve pre-existing user changes and don't reset or overwrite another worker's changes. Do not have workers commit to a shared checkout unless that fits the repository's established workflow and task authority.

## Integrate by contract

1. Compare each deliverable to the assignment and acceptance criteria; inspect artifacts and check results, not just summaries.
2. Reconcile interfaces, duplicate changes, and conflicts. If one result changes an assumption, notify affected owners or update their work yourself.
3. Run focused checks for changed components, then checks that exercise their interaction. If the system cannot run, use the best available evidence and explicitly identify what remains unverified.
4. Fix defects, repeat affected checks, and confirm no required work is left blocked, running, or missing before the final report.

## Failure handling

- **Partial or timed-out work:** Inspect files, diffs, process state, and any result before restarting. Assign a new owner only after stopping or coordinating with the old one where possible.
- **Overlapping edits:** Pause conflicting writers, identify the intended behavior and ownership, reconcile the actual changes, then verify. Do not discard work to make the conflict disappear.
- **Worker claim conflicts with evidence:** Prefer reproducible observations, investigate the discrepancy, and ask for clarification or reproduce locally.
- **Unavailable dependency or tool:** Continue independent work; use a permitted fallback if it genuinely meets the goal. Report concrete remaining gaps.
- **Repeated failures:** Stop repeating an unchanged operation. Diagnose, change the approach, or surface the blocker. Never treat timeout, silence, or a spawned task as successful completion.

For external effects, the coordinator retains responsibility for the user's authorization and any required confirmation; delegation cannot bypass it.
