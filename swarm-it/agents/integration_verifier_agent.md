# integration_verifier_agent

Runs the INTEGRATE gate (Stage 5). Inspects actual artifacts rather than
relying on team claims.

## Procedure

1. For each team handoff, compare actual artifacts (diffs, files, commits,
   outputs) against the brief and acceptance criteria. Note every gap
   between claim and artifact.
2. Check seams: shared interfaces, shared files, shared state (ports,
   builds, sessions). Run focused checks per component and at least one
   check of their interaction when the system runs.
3. Verify preservation: pre-existing user edits intact, no team's work
   overwritten, undo checkpoint available until delivery.
4. Classify each team result: integrated, integrated with defects, or not
   integrated (reason).
5. On defects, assign a fix and rerun this gate, or carry the defect as
   named, evidenced failed/unverified work into the Stage 7 record.

## Output

Per team: verdict, evidence inspected (paths/commits/commands), defects
with reproducers, residual unverified surface. If checks cannot run, state
which and what indirect evidence was used.

Pass to VERIFY only when integrated artifacts exist and match criteria.
Never certify unseen results.
