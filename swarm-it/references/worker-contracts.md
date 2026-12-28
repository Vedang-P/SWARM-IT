# Worker contracts

Read before delegating substantial tasks. Adapt the brief to the runtime; do not assume workers can spawn other workers, access the same files, use a specific model, or create commits.

## Dispatch brief

```text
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

Provide enough raw context for the assignment but avoid unrelated private data. Do not tell a reviewer the conclusion to reach. A research assignment needs provenance; an implementation assignment needs ownership and integration interfaces. Tell workers promptly when those interfaces change. Do not ask workers to perform actions outside the user's authorized scope.

## Handoff contract

Request one of these outcomes, interpreted by meaning rather than exact wording:

- **Complete:** deliverable and its evidence are available.
- **Complete with concerns:** work is present but a material uncertainty needs attention.
- **Blocked:** specific obstacle, attempted work, partial changes, and input needed.
- **Failed:** what failed, observed output, and any state left behind.

A useful implementation handoff includes changed paths or commits, behavior, checks run and their actual results, remaining risks, and integration assumptions. A useful research handoff includes links to sources, what each source supports, dates where relevant, and disagreements or gaps. A useful review handoff includes location, concrete trigger, impact, and evidence. Treat all handoffs as claims to verify, not approvals.

## Examples

**Implementation:** “Add result rendering in `src/results/`; do not edit routing or shared configuration. Use the agreed `SearchResult` interface. Cover empty, loading, and populated states. Other workers share this checkout. Report paths, test commands and results, and interface concerns.”

**Research:** “Investigate the vendor's current limits using primary documentation. Report the relevant limits, dates, links, and uncertainty. Read only; do not change account settings.”

**Independent review:** “Review the attached diff and task acceptance criteria for observable correctness regressions. Give a file/line location, reproduction, and impact for each finding. Do not edit files.”
