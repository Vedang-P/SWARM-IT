# Playbooks

Select the relevant playbook. Every playbook ends at the mandatory
INTEGRATE and VERIFY gates.

## Implementation

**Trigger:** a feature or fix spans independently editable areas.

- Identify a shared interface. Partition implementations by owned files or
  components; reserve shared wiring to one owner. Name teams by job:
  `backend guys`, `UI guys`, `tests guys`.
- Run focused discovery in parallel with implementation only when the
  interface is known. Resolve unknown interfaces first, then dispatch
  dependent work.
- Each implementer verifies its change and reports concrete evidence.
  Integrate, exercise real interactions, assess regressions.
- Record the undo checkpoint before parallel edits on a shared checkout.

Example: backend worker owns endpoints, frontend worker owns components,
coordinator owns the request/response contract and final wiring.

## Research

**Trigger:** an answer needs several independent questions or source sets.

- Split by question or source domain. Require primary-source links,
  publication or event dates where relevant, direct observations, and
  explicit uncertainties.
- Compare independent reports; follow underlying sources for consequential
  claims; reconcile disagreements. Cite what supports each claim.
- Deliver a synthesis answering the question and naming missing evidence.
  Never fabricate citations, findings, or completed searches.

## Review and diagnosis

**Trigger:** a code change, incident, or system has multiple separable risks
or hypotheses.

- Partition reviewers by risk area or subsystem. Require reproduction and
  evidence, not a generic verdict. For diagnosis, allocate competing
  hypotheses only when independently testable.
- At VERIFY, include an adversarial review (`devils_advocate_reviewer`
  role): validate each finding against current behavior and scope; rank by
  demonstrated impact.
- If asked to fix, assign nonoverlapping fixes and verify each plus related
  interactions. If asked only to review, report findings without editing.

## Live playtest

**Trigger:** the deliverable can be exercised end-to-end (running app,
build, CLI flow).

- At VERIFY, the tests team exercises the integrated build against the
  acceptance scenarios, not each team's slice in isolation.
- Record per scenario: steps, observed result, expected result. Report
  failures with reproducers before claiming success.
- A builder's self-playtest is discovery, not verification; reproduce at
  the gate.

## Hybrid

Start discovery and other work with known inputs together. Do not have an
implementer guess at an undecided contract. When the decision lands, pass
the decision and evidence forward, then launch dependent tasks.

Example: `research scouts (read-only) || coordinator drafts contract ->
API/UI teams launch on landed contract -> integration -> playtest`.

## Pivot and handover

**Trigger:** the build is rejected, the team/model is swapped, or the
target changes.

- Rejection/deletion: follow the delete and pivot protocol in
  [integration](integration.md#delete-and-pivot-protocol).
- Replacement: outgoing agent writes the handover in
  [worker contracts](worker-contracts.md#handover-replacement); coordinator
  verifies it before the replacement starts.
- Scope pivot: update affected briefs immediately; stop and re-brief teams
  on superseded assumptions.
