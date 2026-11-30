# Data & Storage

**Component owner:** Abu El Ola · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Define the conceptual data model, ownership and retention needed across the task lifecycle.

**Boundary (proposed):** Own persistence semantics and information lifecycle; leave concrete schema and storage selection to technical design.

**Example:** Trace a task through plan versions, attempts, evidence and decisions without mixing tenants.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Conceptual Data Model](DATA#data-model) | Abu El Ola | Entity / identity / relationship / owner / lifecycle |
| [Data Lifecycle & Retention](DATA#data-lifecycle) | Abu El Ola | Data class / scope / retention / deletion / audit |
| [Consistency & Storage Boundaries](DATA#data-consistency) | Sasa | Operation / invariant / consistency need / failure behavior |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## DATA-MODEL

**Conceptual Data Model**

**Owner:** Abu El Ola · **Reviewer:** Sasa · Collaborator: Augesta (ERD and data needs)

**Goal:** Identify entities and relationships before selecting storage technology.

**Do this:**
1. Map task, plan, attempt, evidence, decision and experience concepts
2. Define identity and cardinality
3. Draw a conceptual ER model

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Entity | identity | relationship | owner | lifecycle |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A new plan version refers to an existing task.

**Question (DATA-MODEL-Q01):** Which information must be immutable versus mutable?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## DATA-LIFECYCLE

**Data Lifecycle & Retention**

**Owner:** Abu El Ola · **Reviewer:** Tawfik

**Goal:** Define retention, deletion and provenance needs.

**Do this:**
1. Classify data sensitivity
2. Explore retention and deletion requirements
3. Describe audit and history needs

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Data class | scope | retention | deletion | audit |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** An artifact contains sensitive user information.

**Question (DATA-LIFECYCLE-Q01):** How can deletion coexist with traceability requirements?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## DATA-CONSISTENCY

**Consistency & Storage Boundaries**

**Owner:** Sasa · **Reviewer:** Tawfik

**Goal:** Explore consistency requirements across component records.

**Do this:**
1. Identify atomic changes and concurrency risks
2. Compare persistence boundaries
3. Describe failure and recovery semantics

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Operation | invariant | consistency need | failure behavior |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** Two workers attempt to update one task state.

**Question (DATA-CONSISTENCY-Q01):** Which updates must succeed or fail together?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
