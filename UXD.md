# User Experience

> **Page ID:** `UXD` · **Type:** Component design workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | UX — UI/UX Designer & Mobile (Design Owner) |
| Contributors | FE, BE |
| Reviewer | PO — Product Owner |
| Actual assignment / review | TBD in Jira; confirm different people |

## Overview & current understanding

**Candidate vision:** Describe how users create, understand, monitor and interact with tasks, uncertainty and outcomes.

**Candidate boundary:** Own interaction and usability concepts; do not define backend authority or imply capabilities not agreed.

**Design work:** Explain why this component exists, what goes wrong without it, and the authority it should or should not possess. Verify these candidate statements; do not treat them as approved contracts.

## Workflow & conceptual interfaces

Describe the normal input → behavior → output flow; include ambiguous, denied, failed or incomplete paths when relevant.

| Input / trigger | Source | Conceptual behavior | Output / next component | Unknowns |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

**Scenario to develop:** A user sees a clarification request, execution progress and a rejected completion result.

## Elements & ownership

The component owner integrates the design. Eight substantial elements retain independent pages; all other elements are canonical sections. Confirm actual assignees in Jira, and never let a co-author independently approve the same work.

| Element | Owner | Contributors | Reviewer | Expected output fields |
|---|---|---|---|---|
| [User Journeys & Information Architecture](UXD#uxd-journeys) | UX | AI, BE | FE | Journey / goal / screen or state / action / feedback |
| [Interaction & State Design](UXD#uxd-interactions) | FE | AI, BE | UX | UI state / trigger / content / action / accessibility |
| [Frontend Concept & Integration](UXD#uxd-frontend) | FE | UX | TL | Screen / data need / interaction / service dependency |

## Expected component outputs

- Coherent purpose, responsibilities and exclusions.
- Reviewed conceptual workflow and input/output model with normal and failure examples.
- Element deliverables integrated into a consistent model; unresolved cross-element conflicts visible.
- Material questions and their impact, linked research and decisions; no silent assumptions.

## Open questions & decision blocks

The following are starter prompts, not confirmed blockers. The owner must classify them after discussion. Detailed question records live in the element pages.

| Question | Impact / affected element | Classification | Source |
|---|---|---|---|
| What details should be visible by default? | User Journeys & Information Architecture | To triage | [Question & work](UXD#uxd-journeys) |
| How do we distinguish execution success from task completion in the UI? | Interaction & State Design | To triage | [Question & work](UXD#uxd-interactions) |
| What state should be server-authoritative? | Frontend Concept & Integration | To triage | [Question & work](UXD#uxd-frontend) |

## Dependencies & shared responsibilities

[Task Creation](TASK) · [Ask & Decide](ASK) · [Task Execution](EXEC) · [Completion Gate](GATE)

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

### UXD-JOURNEYS

**User Journeys & Information Architecture** · **Owner:** UX · **Contributors:** AI, BE · **Reviewer:** FE · **Status:** Not Started

#### Objective

Design how users navigate the task lifecycle.

#### Required work & writing guidance

##### 1. Map primary journeys and roles

**Responsible role:** UX · **Reviewer:** FE

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Identify information needs per stage

**Responsible role:** AI · **Reviewer:** FE

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Sketch normal and blocked experiences

**Responsible role:** BE · **Reviewer:** FE

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A user needs to understand why a task was not accepted.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Journey | goal | screen or state | action | feedback |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `UXD-JOURNEYS-Q01` | What details should be visible by default? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### UXD-INTERACTIONS

**Interaction & State Design** · **Owner:** FE · **Contributors:** AI, BE · **Reviewer:** UX · **Status:** Not Started

#### Objective

Design task interaction, status and decision states.

#### Required work & writing guidance

##### 1. Sketch creation, clarification, monitoring and error states

**Responsible role:** FE · **Reviewer:** UX

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Define empty/loading/stale states

**Responsible role:** AI · **Reviewer:** UX

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Identify accessible interaction behavior

**Responsible role:** BE · **Reviewer:** UX

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** An executor reports success while verification is pending.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| UI state | trigger | content | action | accessibility |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `UXD-INTERACTIONS-Q01` | How do we distinguish execution success from task completion in the UI? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### UXD-FRONTEND

**Frontend Concept & Integration** · **Owner:** FE · **Contributors:** UX · **Reviewer:** TL · **Status:** Not Started

#### Objective

Explore frontend responsibilities and conceptual data needs.

#### Required work & writing guidance

##### 1. Map screens to data projections

**Responsible role:** FE · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Identify frontend versus backend authority

**Responsible role:** UX · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Describe integration and responsive behavior

**Responsible role:** UX · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A status update arrives while a user is viewing an older result.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Screen | data need | interaction | service dependency |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `UXD-FRONTEND-Q01` | What state should be server-authoritative? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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
