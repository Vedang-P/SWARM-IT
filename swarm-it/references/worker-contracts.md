# Worker Contracts

Read before delegating substantial tasks. Adapt briefs to the runtime; do
not assume workers can spawn workers, access the same files, use a specific
model, or create commits.

## Dispatch brief

```text
Team: [job name]
Objective: [specific outcome and why it matters]
Context: [project facts, paths, required interfaces, existing state]
Scope: [owned paths or read-only scope; what is outside the assignment]
Dependencies: [available inputs and assumptions; report if they change]
Constraints: [user requirements, permissions, resource limits]
Deliverable: [artifacts or questions; acceptance criteria]
Verification: [observable checks appropriate to the work]
Coordination: [shared workspace or isolation; shared-file owner; blocker channel]
Report: [status, changes/evidence, checks, uncertainties, handoff]
```

- One job per team. Split briefs that contain multiple unrelated jobs.
- Provide enough context without unrelated private data.
- Do not tell a reviewer the conclusion to reach.
- Notify workers promptly when interfaces or assumptions change.
- Do not ask workers to perform actions outside the user's authorized scope.

## Handoff contract

Request one outcome:

- **Complete:** deliverable and evidence are available.
- **Complete with concerns:** work is present; a material uncertainty is
  named.
- **Blocked:** obstacle, attempted work, partial changes, input needed.
- **Failed:** what failed, observed output, state left behind.

An implementation handoff includes changed paths or commits, behavior,
checks run with results, remaining risks, and integration assumptions. A
research handoff includes source links, what each source supports, dates
where relevant, and disagreements or gaps. A review handoff includes
location, concrete trigger, impact, and evidence. Treat handoffs as claims
to verify, not approvals.

## Handover (replacement)

When a worker, model, or team is replaced mid-task, the outgoing agent
writes a handover before stopping:

1. Job state against the ledger: landed, in flight, not started.
2. Partial state: files touched, diffs in progress, processes/ports
   claimed.
3. Decisions locked and dead ends ruled out.
4. Evidence so far, including failures.
5. Replacement's first three moves, in order.

The coordinator verifies the handover against artifacts before dispatching
the replacement. Do not delete work on the way out.

## Examples

**Implementation:** "API guys: add result rendering in `src/results/`; do
not edit routing or shared configuration. Use the agreed `SearchResult`
interface. Cover empty, loading, and populated states. Other teams share
this checkout; you own `src/results/` only. Report paths, test commands and
results, and interface concerns."

**Research:** "Research guys: investigate the vendor's current limits
using primary documentation. Report limits, dates, links, and uncertainty.
Read only; do not change account settings."

**Review:** "Review guys: review the attached diff and acceptance criteria
for observable correctness regressions. Give file/line location,
reproduction, and impact for each finding. Do not edit files."

**Playtest:** "Tests guys: exercise the integrated build against these
acceptance scenarios. For each: steps, observed result, expected result.
Report failures verbatim; do not fix out-of-scope code."
