# Verification & Evaluation

> **Page ID:** `VERIFY` · **Type:** Component design workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | SEC — Cybersecurity & Backend Engineer (Security Owner) |
| Contributors | AI, BE |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## Overview & current understanding

**Candidate vision:** Assess task outputs against agreed criteria using evidence with meaningful independence.

**Candidate boundary:** Evaluate the candidate and evidence; do not silently redefine the criteria or own the final completion decision.

**Design work:** Explain why this component exists, what goes wrong without it, and the authority it should or should not possess. Verify these candidate statements; do not treat them as approved contracts.

## Workflow & conceptual interfaces

Describe the normal input → behavior → output flow; include ambiguous, denied, failed or incomplete paths when relevant.

| Input / trigger | Source | Conceptual behavior | Output / next component | Unknowns |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

**Scenario to develop:** An executor reports success, but an independent check discovers an unmet requirement.

## Elements & ownership

The component owner integrates the design. Eight substantial elements retain independent pages; all other elements are canonical sections. Confirm actual assignees in Jira, and never let a co-author independently approve the same work.

| Element | Owner | Contributors | Reviewer | Expected output fields |
|---|---|---|---|---|
| [Evidence Model & Provenance](VERIFY#verify-evidence) | BE | AI | SEC | Evidence type / source / binding / trust / validation |
| [Independent Checks](VERIFY-CHECKS) | SEC | AI, BE | TL | Check / author / runner / isolation / independence claim |
| [Evaluation Criteria](VERIFY#verify-criteria) | AI |  | TL | Requirement / criterion / evidence / method / ambiguity |
| [Verification Results](VERIFY#verify-results) | AI | BE | SEC | Criterion / result / evidence / confidence limitation / next action |

## Expected component outputs

- Coherent purpose, responsibilities and exclusions.
- Reviewed conceptual workflow and input/output model with normal and failure examples.
- Element deliverables integrated into a consistent model; unresolved cross-element conflicts visible.
- Material questions and their impact, linked research and decisions; no silent assumptions.

## Open questions & decision blocks

The following are starter prompts, not confirmed blockers. The owner must classify them after discussion. Detailed question records live in the element pages.

| Question | Impact / affected element | Classification | Source |
|---|---|---|---|
| What evidence is sufficient for each kind of claim? | Evidence Model & Provenance | To triage | [Question & work](VERIFY#verify-evidence) |
| Is independently rerunning executor-authored tests sufficient? | Independent Checks | To triage | [Question & work](VERIFY-CHECKS) |
| How can criteria be defined before seeing candidate outputs? | Evaluation Criteria | To triage | [Question & work](VERIFY#verify-criteria) |
| How should conflicting check results be handled? | Verification Results | To triage | [Question & work](VERIFY#verify-results) |

## Dependencies & shared responsibilities

[Task Planning](PLAN) · [Task Execution](EXEC) · [Completion Gate](GATE) · [Repair & Recovery](RECOVERY) · [Security & Trust](TRUST)

For each material dependency, record exchanged information, authority, failure behavior and any unresolved assumptions.

## Research & decisions

Link investigation notes and material decisions; write their effect on this component here. No decisions have been marked Agreed by this scaffold.

[Open Questions](QUESTIONS) · [Research Library](LIBRARY) · [Decision Log](DECISIONS)

## Jira work & implementation handoff

Track design and research now; implementation requires an agreed design slice. Use the [Work Package & Jira Template](WAYS#t-jira); Jira owns delivery status.

| Work package | Design reference | Expected outcome | Dependencies | Jira link |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | Not created |

## Review criteria

- [ ] Element outputs reconcile with one another and the conceptual architecture.
- [ ] Authority and boundaries are clear; scenarios include failures and uncertainty.
- [ ] Blocking questions affecting the proposed agreed scope are resolved or scope is narrowed.
- [ ] A distinct reviewer checks technical consistency; affected roles are consulted.

## Design changes

| Date / version | Change | Reason / decision link | Impact |
|---|---|---|---|
| Initial scaffold | Candidate elements and questions | Source discussion; not approved design | Review with team |

## Responsibilities, boundaries & handoff review

Record allowed authority, excluded responsibilities, input and output schemas at a conceptual level, source and destination, invalid/missing inputs, failure paths, and affected requirements. Draw a normal and alternative workflow; reconcile with [System Workflow](WORKFLOW) and [End-to-End Scenarios](SCENARIOS).

## Element workspaces

### VERIFY-EVIDENCE

**Evidence Model & Provenance** · **Owner:** BE · **Contributors:** AI · **Reviewer:** SEC · **Status:** Not Started

#### Objective

Define what counts as usable evidence for checking task requirements.

#### Required work & writing guidance

##### 1. Classify evidence sources and trust levels

**Responsible role:** BE · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Explore candidate/version binding

**Responsible role:** AI · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Identify tampering, missing and stale evidence

**Responsible role:** AI · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A test log refers to an older candidate version.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Evidence type | source | binding | trust | validation |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `VERIFY-EVIDENCE-Q01` | What evidence is sufficient for each kind of claim? | Assess during exploration | To triage | Create only if deeper investigation is needed |

#### Research & decisions

Link evidence, alternatives and rationale; indicate whether a recommendation is proposed or agreed. See [Research Library](LIBRARY) and [Decision Log](DECISIONS).

#### Review criteria

- [ ] Each required-work section has a clear answer or an explicit unresolved question.
- [ ] The output table addresses all named fields and the example is understandable.
- [ ] Boundaries match the parent component, and affected specialists are consulted.
- [ ] Claims are evidence-backed; unknowns and design choices are marked.
- [ ] The reviewer is a different person from the owner, and review scope is recorded.

#### Jira work & implementation handoff

Track scoped design/research work now in Jira; implementation requires an agreed design slice. Use [Work Package & Jira Template](WAYS#t-jira). No Jira tickets created.

#### Design changes

Record meaningful revisions here with date, reason and affected decisions; preserve superseded rationale.

#### Decision block

If the originating question blocks a deliverable, record its ID, affected scope, owner, research/evidence link, Jira dependency, decision and unblock criteria in [Open Questions & Design Blockers](QUESTIONS). Do not mark starter questions as confirmed blockers without triage.

#### Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

- [Independent Checks](VERIFY-CHECKS) — independent workspace.

### VERIFY-CRITERIA

**Evaluation Criteria** · **Owner:** AI · **Contributors:**  · **Reviewer:** TL · **Status:** Not Started

#### Objective

Define how requirements map to checkable criteria before judging outcomes.

#### Required work & writing guidance

##### 1. Distinguish objective and subjective checks

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Explore frozen versus revisable criteria

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Describe coverage and unclear requirements

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A requirement has no exact automated test.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Requirement | criterion | evidence | method | ambiguity |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `VERIFY-CRITERIA-Q01` | How can criteria be defined before seeing candidate outputs? | Assess during exploration | To triage | Create only if deeper investigation is needed |

#### Research & decisions

Link evidence, alternatives and rationale; indicate whether a recommendation is proposed or agreed. See [Research Library](LIBRARY) and [Decision Log](DECISIONS).

#### Review criteria

- [ ] Each required-work section has a clear answer or an explicit unresolved question.
- [ ] The output table addresses all named fields and the example is understandable.
- [ ] Boundaries match the parent component, and affected specialists are consulted.
- [ ] Claims are evidence-backed; unknowns and design choices are marked.
- [ ] The reviewer is a different person from the owner, and review scope is recorded.

#### Jira work & implementation handoff

Track scoped design/research work now in Jira; implementation requires an agreed design slice. Use [Work Package & Jira Template](WAYS#t-jira). No Jira tickets created.

#### Design changes

Record meaningful revisions here with date, reason and affected decisions; preserve superseded rationale.

#### Decision block

If the originating question blocks a deliverable, record its ID, affected scope, owner, research/evidence link, Jira dependency, decision and unblock criteria in [Open Questions & Design Blockers](QUESTIONS). Do not mark starter questions as confirmed blockers without triage.

#### Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

### VERIFY-RESULTS

**Verification Results** · **Owner:** AI · **Contributors:** BE · **Reviewer:** SEC · **Status:** Not Started

#### Objective

Define result semantics and handoff to recovery or completion.

#### Required work & writing guidance

##### 1. Distinguish pass, fail and inconclusive

**Responsible role:** AI · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Specify missing-evidence handling

**Responsible role:** BE · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Explore conflicting observations and result provenance

**Responsible role:** BE · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** One independent check passes and another cannot run.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Criterion | result | evidence | confidence limitation | next action |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `VERIFY-RESULTS-Q01` | How should conflicting check results be handled? | Assess during exploration | To triage | Create only if deeper investigation is needed |

#### Research & decisions

Link evidence, alternatives and rationale; indicate whether a recommendation is proposed or agreed. See [Research Library](LIBRARY) and [Decision Log](DECISIONS).

#### Review criteria

- [ ] Each required-work section has a clear answer or an explicit unresolved question.
- [ ] The output table addresses all named fields and the example is understandable.
- [ ] Boundaries match the parent component, and affected specialists are consulted.
- [ ] Claims are evidence-backed; unknowns and design choices are marked.
- [ ] The reviewer is a different person from the owner, and review scope is recorded.

#### Jira work & implementation handoff

Track scoped design/research work now in Jira; implementation requires an agreed design slice. Use [Work Package & Jira Template](WAYS#t-jira). No Jira tickets created.

#### Design changes

Record meaningful revisions here with date, reason and affected decisions; preserve superseded rationale.

#### Decision block

If the originating question blocks a deliverable, record its ID, affected scope, owner, research/evidence link, Jira dependency, decision and unblock criteria in [Open Questions & Design Blockers](QUESTIONS). Do not mark starter questions as confirmed blockers without triage.

#### Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |
