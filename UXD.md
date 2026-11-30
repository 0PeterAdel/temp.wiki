# User Experience

**Component owner:** Salsabil · **Reviewer:** Peter

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Describe how users create, understand, monitor and interact with tasks, uncertainty and outcomes.

**Boundary (proposed):** Own interaction and usability concepts; do not define backend authority or imply capabilities not agreed.

**Example:** A user sees a clarification request, execution progress and a rejected completion result.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [User Journeys & Information Architecture](UXD#uxd-journeys) | Salsabil | Journey / goal / screen or state / action / feedback |
| [Interaction & State Design](UXD#uxd-interactions) | Augesta | UI state / trigger / content / action / accessibility |
| [Frontend Concept & Integration](UXD#uxd-frontend) | Augesta | Screen / data need / interaction / service dependency |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## UXD-JOURNEYS

**User Journeys & Information Architecture**

**Owner:** Salsabil · **Reviewer:** Augesta

**Goal:** Design how users navigate the task lifecycle.

**Do this:**
1. Map primary journeys and roles
2. Identify information needs per stage
3. Sketch normal and blocked experiences

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Journey | goal | screen or state | action | feedback |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A user needs to understand why a task was not accepted.

**Question (UXD-JOURNEYS-Q01):** What details should be visible by default?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## UXD-INTERACTIONS

**Interaction & State Design**

**Owner:** Augesta · **Reviewer:** Salsabil · Collaborator: Abu El Ola (API/data integration)

**Goal:** Design task interaction, status and decision states.

**Do this:**
1. Sketch creation, clarification, monitoring and error states
2. Define empty/loading/stale states
3. Identify accessible interaction behavior

**Submit:** complete this model with a concrete example; add a diagram when useful.

| UI state | trigger | content | action | accessibility |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** An executor reports success while verification is pending.

**Question (UXD-INTERACTIONS-Q01):** How do we distinguish execution success from task completion in the UI?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## UXD-FRONTEND

**Frontend Concept & Integration**

**Owner:** Augesta · **Reviewer:** Sasa · Collaborator: Abu El Ola (API/data integration)

**Goal:** Explore frontend responsibilities and conceptual data needs.

**Do this:**
1. Map screens to data projections
2. Identify frontend versus backend authority
3. Describe integration and responsive behavior

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Screen | data need | interaction | service dependency |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A status update arrives while a user is viewing an older result.

**Question (UXD-FRONTEND-Q01):** What state should be server-authoritative?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
