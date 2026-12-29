# Worker Contracts — Brief Every Team Like It Just Spawned

Read before delegating substantial tasks. Adapt the brief to the runtime;
do not assume workers can spawn other workers, access the same files, use
a specific model, or create commits.

A worker starts with zero context and, on stream, sometimes zero patience
for a rambling brief. The coordinator is the **prompt translator**: the
user shouts intent ("lock in on the police cars", "get the biome guys back
to work", "swarm it hard"), the coordinator converts it into a brief a
stranger could execute without asking what any of that means.

## Dispatch brief

```text
Team: [job name — car guys / API guys / tests guys]
Objective: [specific outcome and why it matters]
Context: [relevant project facts, paths, required interfaces, existing state]
Scope: [owned paths or read-only scope; what is outside the assignment]
Dependencies: [available inputs and assumptions; report if they change]
Constraints: [user requirements, applicable permissions, resource limits]
Deliverable: [artifacts or questions to answer; acceptance criteria]
Verification: [observable checks appropriate to the work]
Coordination: [shared workspace or isolation; who owns shared files; how to report blockers]
Report: [status, changes/evidence, checks and outcomes, uncertainties, handoff]
```

- One job per team. If the brief contains "and also handle…", it is two
  briefs wearing a trench coat. Split it.
- Provide enough raw context for the assignment but avoid unrelated private
  data. Do not tell a reviewer the conclusion to reach: a review brief
  that states the expected verdict manufactures agreement.
- A research assignment needs provenance. An implementation assignment
  needs ownership and integration interfaces. A diagnosis assignment needs
  the competing hypotheses stated neutrally.
- Tell workers promptly when interfaces or assumptions change; a team
  cooking against a superseded contract is producing scrap, however fast.
- Do not ask workers to perform actions outside the user's authorized
  scope. Delegation grants no new authority — a worker brief is not a
  permission slip for publication, deletion, or config changes.

## Handoff contract

Request one of these outcomes, interpreted by meaning rather than exact
wording:

- **Complete:** deliverable and its evidence are available.
- **Complete with concerns:** work is present but a material uncertainty
  needs attention. Name the concern in the Stage 7 record; do not silently
  promote it to Complete.
- **Blocked:** specific obstacle, attempted work, partial changes, and
  input needed. "Blocked" with the partial state described is a good
  handoff. Silence is not.
- **Failed:** what failed, observed output, and any state left behind.

A useful implementation handoff includes changed paths or commits,
behavior, checks run and their actual results, remaining risks, and
integration assumptions. A useful research handoff includes links to
sources, what each source supports, dates where relevant, and
disagreements or gaps. A useful review handoff includes location,
concrete trigger, impact, and evidence. A useful playtest handoff
includes what was actually exercised and what broke — "took a break to
play it" is a lead, not a verdict.

Treat all handoffs as claims to verify, not approvals. The INTEGRATE gate
inspects artifacts; the VERIFY gate runs the checks. Neither gate accepts
"the team said it's done."

## Handover — fire yourself

When a worker, model, or team is being replaced mid-task — a stronger
model takes over, a slot is reclaimed, a pivot lands — the outgoing agent
writes the handover *before* it stops. This comes straight from the
December 2026 streams: xQc had the incumbent agent fire itself and prepare
a handover brief for its replacement.

The handover brief contains, in this order:

1. **State of the job:** what is landed, what is in flight, what has not
   been started — against the ledger, not from memory.
2. **Partial state:** files touched, diffs in progress, processes/ports
   claimed, anything half-written that the replacement must not blindly
   overwrite.
3. **Decisions locked:** interfaces, assumptions, dead ends already ruled
   out (so the replacement does not re-litigate settled ground).
4. **Evidence so far:** checks run with actual results, reproducers,
   source links — including failures.
5. **Next actions:** the replacement's first three moves, in order.

Rules: the coordinator verifies the handover against actual artifacts
before dispatching the replacement (a handover is a handoff claim);
the replacement does not restart the job from zero unless the handover
says the partial state is actively harmful; and "fire yourself" never
means delete your work on the way out — see the
[delete/pivot protocol](integration.md#the-delete-and-pivot-protocol).

## Examples

**Implementation:** "API guys: add result rendering in `src/results/`; do
not edit routing or shared configuration. Use the agreed `SearchResult`
interface. Cover empty, loading, and populated states. Other teams share
this checkout; you own `src/results/` only. Report paths, test commands
and results, and interface concerns."

**Research:** "Research guys: investigate the vendor's current limits
using primary documentation. Report the relevant limits, dates, links,
and uncertainty. Read only; do not change account settings."

**Independent review:** "Review guys: review the attached diff and task
acceptance criteria for observable correctness regressions. Give a
file/line location, reproduction, and impact for each finding. Do not
edit files. Do not assume the change is correct because the implementers
said so."

**Playtest:** "Tests guys: playtest the integrated build against these
acceptance scenarios. For each: steps taken, observed result, expected
result. Report failures verbatim; do not fix what you did not build
unless the coordinator reassigns it."
