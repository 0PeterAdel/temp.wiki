# Completion Gate

**Component owner:** Sasa · **Reviewer:** Tawfik

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Define how an authoritative completion outcome follows from agreed criteria and trustworthy verification.

**Boundary (proposed):** Decide task completion; do not equate an execution claim with acceptance or invent evidence.

**Example:** A candidate has passing visible checks but missing evidence for a mandatory requirement.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Completion Criteria](GATE#gate-criteria) | Peter | Criterion / source / mandatory flag / proof / failure behavior |
| [Decision Authority](GATE#gate-authority) | Abu El Ola | Authority / allowed decision / inputs / constraints |
| [Completion Outcomes](GATE#gate-outcomes) | Abu El Ola | Outcome / precondition / next state / user explanation |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## GATE-CRITERIA

**Completion Criteria**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Define the necessary criteria for task acceptance.

**Do this:**
1. Link completion to approved requirements and verification
2. Explore mandatory versus optional checks
3. Describe missing-evidence conditions

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Criterion | source | mandatory flag | proof | failure behavior |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A mandatory outcome lacks evidence.

**Question (GATE-CRITERIA-Q01):** Can a task be accepted with an inconclusive optional check?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## GATE-AUTHORITY

**Decision Authority**

**Owner:** Abu El Ola · **Reviewer:** Sasa

**Goal:** Define who or what can issue a completion decision.

**Do this:**
1. Compare deterministic rules and human exceptions
2. Define authority boundaries
3. Explore conflict and stale candidate checks

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Authority | allowed decision | inputs | constraints |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** An executor requests completion before verification finishes.

**Question (GATE-AUTHORITY-Q01):** What decisions can be automated and what requires explicit authorization?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## GATE-OUTCOMES

**Completion Outcomes**

**Owner:** Abu El Ola · **Reviewer:** Peter

**Goal:** Describe terminal and nonterminal outcomes and user-visible consequences.

**Do this:**
1. Differentiate accepted, rejected, inconclusive and aborted concepts
2. Map outcomes to recovery or escalation
3. Preserve decision evidence

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Outcome | precondition | next state | user explanation |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A task runs successfully but verification is incomplete.

**Question (GATE-OUTCOMES-Q01):** What state should represent insufficient evidence?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
