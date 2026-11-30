# Verification & Evaluation

**Component owner:** Tawfik · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Assess task outputs against agreed criteria using evidence with meaningful independence.

**Boundary (proposed):** Evaluate the candidate and evidence; do not silently redefine the criteria or own the final completion decision.

**Example:** An executor reports success, but an independent check discovers an unmet requirement.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Evidence Model & Provenance](VERIFY#verify-evidence) | Abu El Ola | Evidence type / source / binding / trust / validation |
| [Evaluation Criteria](VERIFY#verify-criteria) | Peter | Requirement / criterion / evidence / method / ambiguity |
| [Verification Results](VERIFY#verify-results) | Peter | Criterion / result / evidence / confidence limitation / next action |
| [Independent Checks](VERIFY-CHECKS) | Tawfik | Check / author / runner / isolation / independence claim |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## VERIFY-EVIDENCE

**Evidence Model & Provenance**

**Owner:** Abu El Ola · **Reviewer:** Tawfik

**Goal:** Define what counts as usable evidence for checking task requirements.

**Do this:**
1. Classify evidence sources and trust levels
2. Explore candidate/version binding
3. Identify tampering, missing and stale evidence

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Evidence type | source | binding | trust | validation |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A test log refers to an older candidate version.

**Question (VERIFY-EVIDENCE-Q01):** What evidence is sufficient for each kind of claim?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## VERIFY-CRITERIA

**Evaluation Criteria**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Define how requirements map to checkable criteria before judging outcomes.

**Do this:**
1. Distinguish objective and subjective checks
2. Explore frozen versus revisable criteria
3. Describe coverage and unclear requirements

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Requirement | criterion | evidence | method | ambiguity |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A requirement has no exact automated test.

**Question (VERIFY-CRITERIA-Q01):** How can criteria be defined before seeing candidate outputs?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## VERIFY-RESULTS

**Verification Results**

**Owner:** Peter · **Reviewer:** Tawfik

**Goal:** Define result semantics and handoff to recovery or completion.

**Do this:**
1. Distinguish pass, fail and inconclusive
2. Specify missing-evidence handling
3. Explore conflicting observations and result provenance

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Criterion | result | evidence | confidence limitation | next action |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** One independent check passes and another cannot run.

**Question (VERIFY-RESULTS-Q01):** How should conflicting check results be handled?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
