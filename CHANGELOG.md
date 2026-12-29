# Changelog

Most recent release first, in the style of the academic skill pipelines
this repository follows. Versions are skill revisions, not host releases.
Behavioral results for every version live in [EVALUATION.md](EVALUATION.md);
a version with no harness run says so.

## v0.2.0 (2026-12-28)

**Full restyle: academic-pipeline structure, xQc operating doctrine.**

- `swarm-it/SKILL.md`: versioned metadata frontmatter; routing core with
  `[direct-mode]` escape hatch, explicit-intent fast lane, and
  anti-patterns; trigger/non-trigger tables; pipeline stage table with
  mandatory INTEGRATE and VERIFY gates and a state machine; agent team
  table; mode-selection guide with spectrum; Stage 7 process-record
  deliverable; "What SWARM IT cannot tell you" limits.
- Agent role files added under `swarm-it/agents/`: coordinator, job-team
  worker, Devil's Advocate reviewer, integration verifier.
- xQc vocabulary operationalized (swarm it / zerg it / megacook / lock in
  / let it cook / mass distribute / fire yourself / job-named teams) and
  December 2026 saga lessons encoded as rules: budget caps before zerg
  (128 was a ceiling, not a run), undo checkpoint before parallel edits,
  delete/pivot protocol, fire-yourself handover, live-playtest gate
  evidence.
- References rewritten in the same voice: planning (cubicles ledger,
  token smashing), worker contracts (prompt-translator coordinator,
  handover), integration (delete/pivot, resource meltdown), playbooks
  (implementation, research, review, live playtest, hybrid, pivot).
- EVALUATION: added X1–X5 saga failure-mode scenarios (token ceiling,
  resource meltdown, handover, live-test rejection, escape hatch/fast
  lane). All scenarios for this revision: **NOT_RUN**.
- README: install-by-host table, saga timeline with sources, modes table,
  cost section, limits section.

## v0.1.0 (2026-12-28)

Initial release: frame → map → launch → steer → integrate → verify loop,
worker contracts, planning/integration/playbook references, P1–P11
evaluation designs (NOT_RUN). See git history
(`0efb3fe`, `e24b3a3`, `e66b84e`).
