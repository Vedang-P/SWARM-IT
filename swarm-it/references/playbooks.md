# Playbooks — Pick Your Mode, Lock In

Select the relevant playbook; these are adaptable examples, not mandatory
agent roles or fixed counts. Every playbook ends at the same two mandatory
gates: INTEGRATE, then VERIFY. Letting them cook is Stage 3–4. Delivery
without the gates is just vibes with a commit history.

## Implementation

**Trigger:** a feature or fix spans independently editable areas.

- Inspect project conventions and identify an interface that can be
  shared. Partition implementations by owned files or components; reserve
  shared wiring to one owner. Name the teams by job: backend guys, UI
  guys, tests guys — never "everybody, do the feature."
- Run focused discovery in parallel with independent implementation when
  the interface is already known. If it is not, resolve the interface
  first and then dispatch the dependent work. Teams cooking against an
  undecided contract produce scrap at scale.
- Have each implementer verify its own change and report concrete
  evidence. Integrate the work, exercise real interactions, and assess
  regressions relevant to the request.
- Checkpoint undo before parallel edits land on a shared checkout (see
  [integration](integration.md#workspace-semantics)).

Example: one worker owns backend endpoints, another owns frontend
components, coordinator owns the request/response contract and final
wiring. This split only works once both sides have a stable contract.

## Research

**Trigger:** an answer needs several independent questions or source sets.

- Split by question or source domain, not arbitrary word count. Ask for
  primary-source links, publication or event dates where relevant, direct
  observations, and explicit uncertainties.
- Compare independent reports, follow underlying sources for consequential
  claims, and reconcile disagreements. Cite what supports each claim. A
  repeated claim across derivative sources is not independent
  confirmation — chat repeating a clip is not two sources.
- Deliver a synthesis that answers the user's question and identifies
  missing evidence. Never fabricate citations, findings, or completed
  searches. If a research team could not access a source, the synthesis
  says so.

## Review and diagnosis

**Trigger:** a code change, incident, or system has multiple separable
risks or hypotheses.

- Reviewers inspect distinct risk areas or subsystems; request
  reproduction and evidence rather than a generic verdict. For diagnosis,
  allocate competing hypotheses only when they can be tested
  independently.
- The VERIFY gate always includes a Devil's Advocate pass
  (`devils_advocate_reviewer_agent`): validate each reported finding
  against current behavior and scope, rank by demonstrated impact. An
  agent's confident assertion is not a confirmed bug.
- If asked to fix, assign nonoverlapping fixes and verify both each fix
  and relevant interactions. If asked only for review, report findings
  without changing the project.

## Live playtest

**Trigger:** the deliverable can be exercised end-to-end — a running app,
a game build, a CLI flow. This is the stream-native mode: xQc's projects
lived or died in live playtests, chat watching, agents reportedly
"stealing a break" to play their own builds.

- At Stage 6, the tests team exercises the *integrated* build against the
  acceptance scenarios — not each team's slice in isolation.
- Record per scenario: steps taken, observed result, expected result.
  Failures are reported verbatim, with reproducers, before anyone says
  "works."
- A builder playtesting its own slice is discovery, not verification:
  reproduce its observations at the gate under the coordinator's brief.
- A failed playtest is a VERIFY verdict (fix-and-rerun, or report), and
  for user-judgment rejections it feeds the
  [delete/pivot protocol](integration.md#the-delete-and-pivot-protocol).

## Hybrid execution

For mixed tasks, start discovery and other work with known inputs
together. Do not have an implementer guess at a contract still being
decided. Once the necessary decision lands, pass the actual decision and
evidence forward, then launch dependent tasks.

Example: `research scouts (read-only) ∥ coordinator drafts contract →
API/UI teams launch on the landed contract → integration → playtest`.
The scouts never wait on the contract; the builders never start before
it. Both halves of that sentence matter.

## Pivot and handover

**Trigger:** the build is rejected, the model/team is swapped, or the
target changes mid-swarm — all of which happened within five days in
December 2026.

- Rejection/deletion: follow the
  [delete/pivot protocol](integration.md#the-delete-and-pivot-protocol)
  (verdict → inventory → preserve undo → close teams → re-frame).
- Replacement: the outgoing agent fires itself *in writing* — state,
  partial work, locked decisions, evidence, next moves — per
  [worker contracts](worker-contracts.md#handover--fire-yourself). The
  coordinator verifies the handover against artifacts before the
  replacement starts.
- Scope pivot without deletion: update every affected brief the same
  hour it lands; teams on superseded assumptions stop and re-brief
  rather than finishing scrap confidently.
