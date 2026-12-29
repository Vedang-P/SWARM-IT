# Integration and Recovery

Read for parallel edits, failed workers, shared state, or handoffs.

## Workspace semantics

Determine whether workers use a shared checkout or isolated
branches/worktrees; never assume.

**Shared checkout:** edits appear immediately. Assign nonoverlapping paths;
designate one owner for shared files. If overlap is unavoidable, serialize
those edits or use read-only analysis plus one implementation owner.
Coordinate builds, ports, browser sessions, and databases as shared
resources.

**Isolated workspaces:** record the base revision and how changes return;
inspect each diff and apply or merge through the host's workflow. Handle
conflicts explicitly. Preserve pre-existing user changes; never reset or
overwrite another worker's changes. Do not have workers commit to a shared
checkout unless the repository's workflow and task authority allow it.

**Undo checkpoint:** before parallel edits on a shared checkout, record the
base revision, existing diffs, and dirty state in the ledger.

## Integrate by contract (Stage 5 gate)

1. Compare each deliverable to its assignment and acceptance criteria.
   Inspect artifacts and check results; summaries are claims.
2. Reconcile interfaces, duplicate changes, and conflicts. If a result
   changes an assumption, notify affected owners or update their work.
3. Run focused checks per changed component, then checks that exercise
   their interaction.
4. Fix defects, rerun affected checks, and confirm no required work is
   blocked, running, or missing.
5. Record per team: integrated or not. No silent promotions.

## Delete and pivot protocol

When the user or the VERIFY gate rejects work:

1. Record the verdict: which check or criterion failed, or that the user
   rejected it on judgment.
2. Inventory what will be discarded: paths, diffs, branches, assets,
   processes. Confirm against the ledger.
3. Stop or hand over running teams before files move.
4. Preserve undo (stash, branch, tag, snapshot) unless the user explicitly
   orders unrecoverable deletion within their authority. If irreversible
   and ambiguous, checkpoint first and report.
5. Mark discarded teams cancelled in the ledger; cancel/close workers where
   supported.
6. Re-frame at Stage 1 with the verdict as input. Do not let old
   assumptions drift into the new brief.

## Failure handling

- **Partial or timed-out work:** inspect files, diffs, process state, and
  results before restarting. Assign a new owner only after stopping or
  coordinating with the old one where possible.
- **Overlapping edits:** pause conflicting writers, identify intended
  behavior and ownership, reconcile actual changes, verify. Do not discard
  work to make the conflict disappear.
- **Claim/evidence conflict:** prefer reproducible observations; reproduce
  locally and investigate the discrepancy.
- **Resource contention:** stop dispatching, let running teams finish or
  hand over, serialize the remainder.
- **Unavailable dependency or tool:** continue independent work; use a
  permitted fallback if it meets the goal; report remaining gaps.
- **Repeated failures:** stop repeating an unchanged operation; diagnose,
  change approach, or surface the blocker. Never treat timeout, silence,
  or a spawned task as completion.

For external effects, the coordinator retains responsibility for user
authorization and required confirmation; delegation cannot bypass it.
