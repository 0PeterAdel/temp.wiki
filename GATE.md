# Completion Gate

> **Page ID:** `GATE` · **Type:** Component design workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | BL — Backend Lead |
| Contributors | AI, BE |
| Reviewer | SEC — Cybersecurity & Backend Engineer (Security Owner) |
| Actual assignment / review | TBD in Jira; confirm different people |

## Overview & current understanding

**Candidate vision:** Define how an authoritative completion outcome follows from agreed criteria and trustworthy verification.

**Candidate boundary:** Decide task completion; do not equate an execution claim with acceptance or invent evidence.

**Design work:** Explain why this component exists, what goes wrong without it, and the authority it should or should not possess. Verify these candidate statements; do not treat them as approved contracts.

## Workflow & conceptual interfaces

Describe the normal input → behavior → output flow; include ambiguous, denied, failed or incomplete paths when relevant.

| Input / trigger | Source | Conceptual behavior | Output / next component | Unknowns |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

**Scenario to develop:** A candidate has passing visible checks but missing evidence for a mandatory requirement.

## Elements & ownership

The component owner integrates the design. Eight substantial elements retain independent pages; all other elements are canonical sections. Confirm actual assignees in Jira, and never let a co-author independently approve the same work.

| Element | Owner | Contributors | Reviewer | Expected output fields |
|---|---|---|---|---|
| [Completion Criteria](GATE#gate-criteria) | AI | BE | TL | Criterion / source / mandatory flag / proof / failure behavior |
| [Decision Authority](GATE#gate-authority) | BE | AI, SEC | TL | Authority / allowed decision / inputs / constraints |
| [Completion Outcomes](GATE#gate-outcomes) | BE | UX, FE | AI | Outcome / precondition / next state / user explanation |

## Expected component outputs

- Coherent purpose, responsibilities and exclusions.
- Reviewed conceptual workflow and input/output model with normal and failure examples.
- Element deliverables integrated into a consistent model; unresolved cross-element conflicts visible.
- Material questions and their impact, linked research and decisions; no silent assumptions.

## Open questions & decision blocks

The following are starter prompts, not confirmed blockers. The owner must classify them after discussion. Detailed question records live in the element pages.

| Question | Impact / affected element | Classification | Source |
|---|---|---|---|
| Can a task be accepted with an inconclusive optional check? | Completion Criteria | To triage | [Question & work](GATE#gate-criteria) |
| What decisions can be automated and what requires explicit authorization? | Decision Authority | To triage | [Question & work](GATE#gate-authority) |
| What state should represent insufficient evidence? | Completion Outcomes | To triage | [Question & work](GATE#gate-outcomes) |

## Dependencies & shared responsibilities

[Verification & Evaluation](VERIFY) · [Repair & Recovery](RECOVERY) · [Ask & Decide](ASK) · [Experience Management](EXP)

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

### GATE-CRITERIA

**Completion Criteria** · **Owner:** AI · **Contributors:** BE · **Reviewer:** TL · **Status:** Not Started

#### Objective

Define the necessary criteria for task acceptance.

#### Required work & writing guidance

##### 1. Link completion to approved requirements and verification

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Explore mandatory versus optional checks

**Responsible role:** BE · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Describe missing-evidence conditions

**Responsible role:** BE · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A mandatory outcome lacks evidence.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Criterion | source | mandatory flag | proof | failure behavior |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `GATE-CRITERIA-Q01` | Can a task be accepted with an inconclusive optional check? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### GATE-AUTHORITY

**Decision Authority** · **Owner:** BE · **Contributors:** AI, SEC · **Reviewer:** TL · **Status:** Not Started

#### Objective

Define who or what can issue a completion decision.

#### Required work & writing guidance

##### 1. Compare deterministic rules and human exceptions

**Responsible role:** BE · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Define authority boundaries

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Explore conflict and stale candidate checks

**Responsible role:** SEC · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** An executor requests completion before verification finishes.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Authority | allowed decision | inputs | constraints |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `GATE-AUTHORITY-Q01` | What decisions can be automated and what requires explicit authorization? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### GATE-OUTCOMES

**Completion Outcomes** · **Owner:** BE · **Contributors:** UX, FE · **Reviewer:** AI · **Status:** Not Started

#### Objective

Describe terminal and nonterminal outcomes and user-visible consequences.

#### Required work & writing guidance

##### 1. Differentiate accepted, rejected, inconclusive and aborted concepts

**Responsible role:** BE · **Reviewer:** AI

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Map outcomes to recovery or escalation

**Responsible role:** UX · **Reviewer:** AI

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Preserve decision evidence

**Responsible role:** FE · **Reviewer:** AI

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A task runs successfully but verification is incomplete.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Outcome | precondition | next state | user explanation |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `GATE-OUTCOMES-Q01` | What state should represent insufficient evidence? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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
