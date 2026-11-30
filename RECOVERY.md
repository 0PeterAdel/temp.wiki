# Repair & Recovery

**Component owner:** Abu El Ola · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Explore bounded diagnosis and correction after execution or verification failure.

**Boundary (proposed):** Recommend or coordinate repair within policy; do not retry indefinitely or erase prior attempts.

**Example:** A failed verification check triggers a targeted repair instead of rerunning every step.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Failure Diagnosis](RECOVERY#recovery-diagnosis) | Peter | Failure / evidence / suspected cause / confidence / next action |
| [Repair Strategies](RECOVERY#recovery-strategy) | Sasa | Failure class / repair option / impact / recheck |
| [Recovery Limits](RECOVERY#recovery-limits) | Tawfik | Limit / trigger / stop behavior / authority |
| [Escalation & Human Decisions](RECOVERY#recovery-escalation) | Salsabil | Trigger / recipient / evidence / options / resulting state |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## RECOVERY-DIAGNOSIS

**Failure Diagnosis**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Explore how failures can be classified without inventing root causes.

**Do this:**
1. Distinguish evidence, hypotheses and confirmed causes
2. Identify execution versus verification failure
3. Map uncertainty to next investigation

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Failure | evidence | suspected cause | confidence | next action |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A check fails because its test environment is unavailable.

**Question (RECOVERY-DIAGNOSIS-Q01):** How do we distinguish a faulty result from a faulty verifier?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## RECOVERY-STRATEGY

**Repair Strategies**

**Owner:** Sasa · **Reviewer:** Peter

**Goal:** Compare targeted repair, retry and replanning.

**Do this:**
1. Define repair scope and affected requirements
2. Compare local versus full retry
3. Preserve candidate and attempt history

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Failure class | repair option | impact | recheck |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A dependency change invalidates a downstream result.

**Question (RECOVERY-STRATEGY-Q01):** When is replanning necessary instead of repairing a step?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## RECOVERY-LIMITS

**Recovery Limits**

**Owner:** Tawfik · **Reviewer:** Sasa

**Goal:** Explore bounded recovery budgets and stopping conditions.

**Do this:**
1. Define limits on attempts, time, resources and side effects
2. Identify loop detection
3. Describe exhausted and unsafe conditions

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Limit | trigger | stop behavior | authority |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** Repeated retries may duplicate an external side effect.

**Question (RECOVERY-LIMITS-Q01):** Which events require immediate stop rather than retry?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## RECOVERY-ESCALATION

**Escalation & Human Decisions**

**Owner:** Salsabil · **Reviewer:** Sasa

**Goal:** Design escalation when automated repair is insufficient.

**Do this:**
1. Define triggers and information shown to humans
2. Connect Ask & Decide
3. Describe rejected and absent responses

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Trigger | recipient | evidence | options | resulting state |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** Repair requires permission outside the original plan.

**Question (RECOVERY-ESCALATION-Q01):** When must a human authorize a new recovery scope?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
