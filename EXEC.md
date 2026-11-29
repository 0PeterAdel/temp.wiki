# Task Execution

> **Page ID:** `EXEC` · **Type:** Component design workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | AI — AI Engineer & Research Lead |
| Contributors | BE, SEC, DO, FE |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## Overview & current understanding

**Candidate vision:** Coordinate controlled execution of approved task plans while preserving traceability, policy boundaries and reliable observations.

**Candidate boundary:** Explore the agent/runtime boundary; execution reports are not independent verification or final completion.

**Design work:** Explain why this component exists, what goes wrong without it, and the authority it should or should not possess. Verify these candidate statements; do not treat them as approved contracts.

## Workflow & conceptual interfaces

Describe the normal input → behavior → output flow; include ambiguous, denied, failed or incomplete paths when relevant.

| Input / trigger | Source | Conceptual behavior | Output / next component | Unknowns |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

**Scenario to develop:** An agent runs a task, reports success and emits candidate artifacts; verification may still reject them.

## Elements & ownership

The component owner integrates the design. Eight substantial elements retain independent pages; all other elements are canonical sections. Confirm actual assignees in Jira, and never let a co-author independently approve the same work.

| Element | Owner | Contributors | Reviewer | Expected output fields |
|---|---|---|---|---|
| [Execution Model & Boundaries](EXEC-MODEL) | AI | FE, SEC | TL | Actor / responsibility / authority / interaction / excluded responsibility |
| [Agents & Runtime Adapters](EXEC-ADAPTERS) | BL | DO, SEC | AI | Provider / capability / interface concept / failure / limitation |
| [Tools & Permissions](EXEC#exec-tools) | SEC | AI, DO | TL | Tool action / permission / enforcement / audit evidence |
| [Execution Environment](EXEC-ENV) | DO | BL, AI | SEC | Environment option / isolation / limits / lifecycle / trade-off |
| [Execution State & Control](EXEC-STATE) | BE | AI, DO | TL | State / trigger / next state / observable evidence |
| [Outputs & Evidence](EXEC#exec-output) | BE | AI, BL | SEC | Output / source / attempt reference / trust / verification handoff |
| [Execution Monitoring & User Interaction](EXEC#exec-monitor) | FE | BE, AI | UX | User-visible state / source / action / authorization / feedback |

## Expected component outputs

- Coherent purpose, responsibilities and exclusions.
- Reviewed conceptual workflow and input/output model with normal and failure examples.
- Element deliverables integrated into a consistent model; unresolved cross-element conflicts visible.
- Material questions and their impact, linked research and decisions; no silent assumptions.

## Open questions & decision blocks

The following are starter prompts, not confirmed blockers. The owner must classify them after discussion. Detailed question records live in the element pages.

| Question | Impact / affected element | Classification | Source |
|---|---|---|---|
| What belongs to an AI agent versus an agent runtime versus Shift Core? | Execution Model & Boundaries | To triage | [Question & work](EXEC-MODEL) |
| Can one adapter abstraction preserve provider-specific capabilities? | Agents & Runtime Adapters | To triage | [Question & work](EXEC-ADAPTERS) |
| Where must permissions be enforced during agent execution? | Tools & Permissions | To triage | [Question & work](EXEC#exec-tools) |
| What isolation is sufficient for untrusted operations in the initial scope? | Execution Environment | To triage | [Question & work](EXEC-ENV) |
| How should a lost or ambiguous execution be represented? | Execution State & Control | To triage | [Question & work](EXEC-STATE) |
| Which executor outputs are claims rather than independently verified evidence? | Outputs & Evidence | To triage | [Question & work](EXEC#exec-output) |
| How should the interface distinguish a requested stop from a confirmed stop? | Execution Monitoring & User Interaction | To triage | [Question & work](EXEC#exec-monitor) |

## Dependencies & shared responsibilities

[Task Preparation](PREP) · [Verification & Evaluation](VERIFY) · [Repair & Recovery](RECOVERY) · [Security & Trust](TRUST) · [Infrastructure & Deployment](INFRA)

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

- [Execution Model & Boundaries](EXEC-MODEL) — independent workspace.

- [Agents & Runtime Adapters](EXEC-ADAPTERS) — independent workspace.

### EXEC-TOOLS

**Tools & Permissions** · **Owner:** SEC · **Contributors:** AI, DO · **Reviewer:** TL · **Status:** Not Started

#### Objective

Define execution-time tool mediation and permission boundaries.

#### Required work & writing guidance

##### 1. Map allowed actions and authorization checks

**Responsible role:** SEC · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Explore trust of tool results

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Describe denial, revocation and side-effect risks

**Responsible role:** DO · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** An agent attempts a tool call not present in the approved plan.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Tool action | permission | enforcement | audit evidence |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `EXEC-TOOLS-Q01` | Where must permissions be enforced during agent execution? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

- [Execution Environment](EXEC-ENV) — independent workspace.

- [Execution State & Control](EXEC-STATE) — independent workspace.

### EXEC-OUTPUT

**Outputs & Evidence** · **Owner:** BE · **Contributors:** AI, BL · **Reviewer:** SEC · **Status:** Not Started

#### Objective

Define what execution produces and how observations are handed to verification.

#### Required work & writing guidance

##### 1. Distinguish candidate artifacts, execution claims and observations

**Responsible role:** BE · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Explore provenance and version association

**Responsible role:** AI · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Describe partial output and missing evidence

**Responsible role:** BL · **Reviewer:** SEC

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** An agent reports success and provides a test log.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Output | source | attempt reference | trust | verification handoff |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `EXEC-OUTPUT-Q01` | Which executor outputs are claims rather than independently verified evidence? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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

### EXEC-MONITOR

**Execution Monitoring & User Interaction** · **Owner:** FE · **Contributors:** BE, AI · **Reviewer:** UX · **Status:** Not Started

#### Objective

Define user-visible execution observations and controls without transferring runtime authority to the client.

#### Required work & writing guidance

##### 1. Identify observations users need during an attempt

**Responsible role:** FE · **Reviewer:** UX

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 2. Sketch running, disconnected and stopped states

**Responsible role:** BE · **Reviewer:** UX

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

##### 3. Clarify control permissions with execution state and security owners

**Responsible role:** AI · **Reviewer:** UX

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

#### Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

#### Example scenario

**Starter case:** A user requests cancellation while an external runtime is disconnected.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

#### Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| User-visible state | source | action | authorization | feedback |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

#### Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `EXEC-MONITOR-Q01` | How should the interface distinguish a requested stop from a confirmed stop? | Assess during exploration | To triage | Create only if deeper investigation is needed |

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
