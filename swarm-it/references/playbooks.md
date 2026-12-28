# Playbooks

Select the relevant playbook; these are adaptable examples, not mandatory agent roles or fixed counts.

## Implementation

**Trigger:** a feature or fix spans independently editable areas.

- Inspect project conventions and identify an interface that can be shared. Partition implementations by owned files or components; reserve shared wiring to one owner.
- Run focused discovery in parallel with independent implementation when the interface is already known. If it is not, resolve the interface first and then dispatch the dependent work.
- Have each implementer verify its change and report concrete evidence. Integrate the work, exercise real interactions, and assess regressions relevant to the request.

Example: one worker owns backend endpoints, another owns frontend components, coordinator owns the request/response contract and final wiring. This split only works once both sides have a stable contract.

## Research

**Trigger:** an answer needs several independent questions or source sets.

- Split by question or source domain, not arbitrary word count. Ask for primary-source links, publication or event dates where relevant, direct observations, and explicit uncertainties.
- Compare independent reports, follow underlying sources for consequential claims, and reconcile disagreements. Cite what supports each claim. A repeated claim across derivative sources is not independent confirmation.
- Deliver a synthesis that answers the user's question and identifies missing evidence. Never fabricate citations, findings, or completed searches.

## Review and diagnosis

**Trigger:** a code change, incident, or system has multiple separable risks or hypotheses.

- Reviewers inspect distinct risk areas or subsystems; request reproduction and evidence rather than a generic verdict. For diagnosis, allocate competing hypotheses only when they can be tested independently.
- Validate each reported finding against current behavior and scope. Rank by demonstrated impact. An agent's confident assertion is not a confirmed bug.
- If asked to fix, assign nonoverlapping fixes and verify both each fix and relevant interactions. If asked only for review, report findings without changing the project.

## Hybrid execution

For mixed tasks, start discovery and other work with known inputs together. Do not have an implementer guess at a contract still being decided. Once the necessary decision lands, pass the actual decision and evidence forward, then launch dependent tasks.
