# Task Creation

> **Page ID:** `TASK` · **Type:** Component design workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | BL — Backend Lead |
| Contributors | BE, UX, FE |
| Reviewer | SEC — Cybersecurity & Backend Engineer (Security Owner) |
| Actual assignment / review | TBD in Jira; confirm different people |

## Overview & current understanding

**Candidate vision:** Capture a task and its original request with sufficient identity and context to begin analysis.

**Candidate boundary:** Capture and acknowledge; do not infer requirements, approve a plan, or execute work.

**Design work:** Explain why this component exists, what goes wrong without it, and the authority it should or should not possess. Verify these candidate statements; do not treat them as approved contracts.

## Workflow & conceptual interfaces

Describe the normal input → behavior → output flow; include ambiguous, denied, failed or incomplete paths when relevant.

| Input / trigger | Source | Conceptual behavior | Output / next component | Unknowns |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

**Scenario to develop:** A user submits a bug report with a repository reference and an attachment.

## Elements & ownership

The component owner integrates the design. Eight substantial elements retain independent pages; all other elements are canonical sections. Confirm actual assignees in Jira, and never let a co-author independently approve the same work.

| Element | Owner | Contributors | Reviewer | Expected output fields |
|---|---|---|---|---|
| [Task Input](TASK#task-input) | UX | FE, BE | BL | Input type / source / validation / rejection reason |
| [Task Identity](TASK#task-identity) | BE | BL | SEC | Identity concept / uniqueness scope / duplicate behavior |
| [Initial Context](TASK#task-context) | BE | AI, SEC | BL | Context type / origin / trust / missing behavior |
| [User Interaction](TASK#task-interaction) | FE | UX | BE | State / user action / feedback / next state |

## Expected component outputs

- Coherent purpose, responsibilities and exclusions.
- Reviewed conceptual workflow and input/output model with normal and failure examples.
- Element deliverables integrated into a consistent model; unresolved cross-element conflicts visible.
- Material questions and their impact, linked research and decisions; no silent assumptions.

## Open questions & decision blocks

The following are starter prompts, not confirmed blockers. The owner must classify them after discussion. Detailed question records live in the element pages.

| Question | Impact / affected element | Classification | Source |
|---|---|---|---|
| Which input forms belong in the initial scope? | Task Input | To triage | [Question & work](TASK#task-input) |
| What counts as the same submission? | Task Identity | To triage | [Question & work](TASK#task-identity) |
| When should context be captured versus retrieved later? | Initial Context | To triage | [Question & work](TASK#task-context) |
| What does the user need to know before submission? | User Interaction | To triage | [Question & work](TASK#task-interaction) |

## Dependencies & shared responsibilities

[Task Analysis](ANALYSIS) · [Ask & Decide](ASK) · [Data & Storage](DATA) · [User Experience](UXD)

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

### TASK-INPUT

**Task Input** · **Owner:** UX · **Contributors:** FE, BE · **Reviewer:** BL · **Status:** Not Started

#### Objective

Describe what a user can submit and how the original request is preserved.

#### Required work & writing guidance

##### 1. Identify input types and limits

**Responsible role:** UX · **Reviewer:** BL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Distinguish raw input from normalized fields

**Responsible role:** FE · **Reviewer:** BL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Describe missing or malformed input behavior

**Responsible role:** BE · **Reviewer:** BL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A natural-language request includes an unavailable attachment.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Input type | source | validation | rejection reason |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `TASK-INPUT-Q01` | Which input forms belong in the initial scope? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### TASK-IDENTITY

**Task Identity** · **Owner:** BE · **Contributors:** BL · **Reviewer:** SEC · **Status:** Not Started

#### Objective

Define conceptual identity and duplicate-submission behavior.

#### Required work & writing guidance

##### 1. Explain task and request identity

**Responsible role:** BE · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Compare duplicate detection and idempotency

**Responsible role:** BL · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Define tenant/workspace association assumptions

**Responsible role:** BL · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A client retries after a timeout.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Identity concept | uniqueness scope | duplicate behavior |
| --- | --- | --- |
| TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `TASK-IDENTITY-Q01` | What counts as the same submission? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### TASK-CONTEXT

**Initial Context** · **Owner:** BE · **Contributors:** AI, SEC · **Reviewer:** BL · **Status:** Not Started

#### Objective

Define what initial references may accompany a task.

#### Required work & writing guidance

##### 1. Separate user-supplied context from retrieved context

**Responsible role:** BE · **Reviewer:** BL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Describe provenance and access

**Responsible role:** AI · **Reviewer:** BL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Identify absent or stale references

**Responsible role:** SEC · **Reviewer:** BL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A referenced repository is not accessible.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Context type | origin | trust | missing behavior |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `TASK-CONTEXT-Q01` | When should context be captured versus retrieved later? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### TASK-INTERACTION

**User Interaction** · **Owner:** FE · **Contributors:** UX · **Reviewer:** BE · **Status:** Not Started

#### Objective

Map the submission interaction and acknowledgement.

#### Required work & writing guidance

##### 1. Sketch normal and error states

**Responsible role:** FE · **Reviewer:** BE

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Define what feedback is immediate

**Responsible role:** UX · **Reviewer:** BE

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Separate submission from later clarification

**Responsible role:** UX · **Reviewer:** BE

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A user submits incomplete but syntactically valid input.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| State | user action | feedback | next state |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `TASK-INTERACTION-Q01` | What does the user need to know before submission? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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
