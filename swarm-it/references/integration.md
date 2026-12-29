# Integration and Recovery — Where Swarms Live or Die

Read for parallel edits, failed workers, shared state, pivots, or
long-running handoffs. Ninety percent of swarm chaos is integration
finding out what dispatch assumed. This file is how the coordinator gets
there first, on purpose, at Stage 5 — the mandatory INTEGRATE gate.

## Workspace semantics

Determine whether workers use a shared checkout or isolated
branches/worktrees; never assume. In a shared checkout, edits appear
immediately, so assign nonoverlapping paths and designate the coordinator
or one worker as owner for shared files. If overlap is unavoidable,
serialize those edits or split into read-only analysis and one
implementation owner. Coordinate builds, ports, browser sessions, and
databases as shared resources too — two teams, one dev server port, zero
winners.

In isolated workspaces, record the base revision and how changes will
return; inspect each diff and apply or merge using the host's supported
workflow. Handle conflicts explicitly. Preserve pre-existing user changes
and don't reset or overwrite another worker's changes. Do not have workers
commit to a shared checkout unless that fits the repository's established
workflow and task authority.

**Undo checkpoint (mandatory before shared-checkout megacook):** record
the base revision / stash / diff snapshot and the pre-existing dirty state
in the ledger at FRAME/MAP time. A swarm without undo is how a bad pivot
turns into lost work and a very loud stream. The checkpoint is also what
makes the delete/pivot protocol below safe to execute at all.

## Integrate by contract (Stage 5 gate)

1. Compare each deliverable to the assignment and acceptance criteria;
   inspect artifacts and check results, not just summaries. A handoff
   saying "complete" is an input to this gate, never its output.
2. Reconcile interfaces, duplicate changes, and conflicts. If one result
   changes an assumption, notify affected owners or update their work
   yourself — before they build further on the old assumption.
3. Run focused checks for changed components, then checks that exercise
   their interaction. Two slices that each pass alone and fail together
   are an integration finding, not a surprise for the user.
4. Fix defects, repeat affected checks, and confirm no required work is
   left blocked, running, or missing before Stage 6.
5. Record the gate verdict per team in the ledger: integrated or not.
   "Completed" teams whose work has not passed this gate are reported as
   completed-but-not-integrated at delivery. No silent promotions.

## The delete and pivot protocol

Live builds get rejected. That happened on stream on Dec 13, 2026: a
prototype was playtested, judged not fun, and ordered deleted mid-broadcast.
The instinct is human; the value destruction is optional. When the user (or
the VERIFY gate) kills work:

1. **Gate verdict first.** State, in one line, which check or acceptance
   criterion failed — or that the user rejected it on judgment. "It feels
   off" is a valid user verdict; it still gets recorded as the reason, so
   the next attempt does not re-litigate it.
2. **Inventory before deletion.** List what will be discarded: paths,
   diffs, branches, assets, running processes. Confirm the list against
   the ledger; teams still marked running get stopped or handed over
   (see [worker contracts](worker-contracts.md#handover--fire-yourself))
   *before* their files move.
3. **Preserve undo.** Stash, branch, tag, or snapshot per the FRAME-time
   checkpoint — unless the user explicitly orders unrecoverable deletion
   and that order is within their authority over the target. A shouted
   "delete everything" in streaming rage is still an instruction to weigh
   against irreversibility: when in doubt, checkpoint first, delete
   second, and report both.
4. **Close the cubicles.** Mark discarded teams cancelled in the ledger
   with the verdict attached. Cancel/close workers if the runtime
   supports it. A cancelled team nobody closed keeps cooking — and
   spending — on a dead job.
5. **Re-frame explicitly.** A pivot restarts at Stage 1 with the verdict
   as input. Do not let survivors of the killed build drift into the new
   brief carrying the old assumptions.

## Failure handling

- **Partial or timed-out work:** Inspect files, diffs, process state, and
  any result before restarting. Assign a new owner only after stopping or
  coordinating with the old one where possible.
- **Overlapping edits:** Pause conflicting writers, identify the intended
  behavior and ownership, reconcile the actual changes, then verify. Do
  not discard work to make the conflict disappear.
- **Worker claim conflicts with evidence:** Prefer reproducible
  observations, investigate the discrepancy, and ask for clarification or
  reproduce locally. The artifact wins arguments.
- **Resource meltdown** (host struggling, queues backing up, usage
  spiking): stop dispatching, let running teams land or hand over, and
  serialize the remainder. The ~53-agents lesson: adding agents to a
  melting host makes integration slower, not faster.
- **Unavailable dependency or tool:** Continue independent work; use a
  permitted fallback if it genuinely meets the goal. Report concrete
  remaining gaps.
- **Repeated failures:** Stop repeating an unchanged operation. Diagnose,
  change the approach, or surface the blocker. Never treat timeout,
  silence, or a spawned task as successful completion.

For external effects, the coordinator retains responsibility for the
user's authorization and any required confirmation; delegation cannot
bypass it.
