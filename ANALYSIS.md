# Task Analysis

**Component owner:** Peter · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Develop a shared understanding of intent, requirements, constraints, and uncertainty before planning.

**Boundary (proposed):** Describe and clarify the problem; do not choose an execution plan or treat assumptions as facts.

**Example:** A request to fix login is ambiguous about the affected environment and expected behavior.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Intent Understanding](ANALYSIS#analysis-intent) | Peter | Raw request / interpretation / evidence / uncertainty |
| [Requirements & Constraints](ANALYSIS#analysis-requirements) | Peter | Requirement / source / constraint / proposed success measure |
| [Context Discovery](ANALYSIS#analysis-context) | Abu El Ola | Context / source / freshness / authorization / relevance |
| [Uncertainty & Clarification](ANALYSIS#analysis-uncertainty) | Salsabil | Question / impact / default / confirmation requirement |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## ANALYSIS-INTENT

**Intent Understanding**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Explore how free-form requests become a defensible task understanding.

**Do this:**
1. Compare interpretation approaches
2. Separate evidence from inferred intent
3. Describe ambiguity and multi-intent cases

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Raw request | interpretation | evidence | uncertainty |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A user asks to improve performance without a metric.

**Question (ANALYSIS-INTENT-Q01):** How should intent be inferred without silently changing the request?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## ANALYSIS-REQUIREMENTS

**Requirements & Constraints**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Define how requirements, outcomes and constraints are identified.

**Do this:**
1. Distinguish explicit and inferred requirements
2. Describe requirement identifiers and acceptance linkage
3. Check conflicts and omissions

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Requirement | source | constraint | proposed success measure |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A user requests a feature but supplies conflicting constraints.

**Question (ANALYSIS-REQUIREMENTS-Q01):** Who confirms inferred success criteria?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## ANALYSIS-CONTEXT

**Context Discovery**

**Owner:** Abu El Ola · **Reviewer:** Peter

**Goal:** Explore context sources and missing-information handling.

**Do this:**
1. Identify user, workspace and external sources
2. Define trust and freshness checks
3. Map retrieval responsibility to PKM

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Context | source | freshness | authorization | relevance |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A task needs repository context not supplied in the request.

**Question (ANALYSIS-CONTEXT-Q01):** Which sources may be read before clarification?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## ANALYSIS-UNCERTAINTY

**Uncertainty & Clarification**

**Owner:** Salsabil · **Reviewer:** Sasa

**Goal:** Determine when analysis needs clarification or may proceed with assumptions.

**Do this:**
1. Classify material and harmless uncertainty
2. Design Ask & Decide invocation
3. Specify confirmation and escalation examples

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Question | impact | default | confirmation requirement |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** Two plausible interpretations would lead to different outputs.

**Question (ANALYSIS-UNCERTAINTY-Q01):** What uncertainty blocks a safe plan?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
