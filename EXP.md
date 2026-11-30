# Experience Management

**Component owner:** Peter · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Explore how validated lessons can be captured, qualified and reused in later tasks.

**Boundary (proposed):** Own experience promotion and lifecycle; coordinate retrieval with shared memory rather than duplicating its authority.

**Example:** A prior repair lesson is retrieved for a similar task but may be obsolete after a version change.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Experience Model](EXP#exp-model) | Peter | Lesson / context / evidence / applicability / version |
| [Experience Promotion](EXP#exp-promotion) | Peter | Candidate / qualifying evidence / decision / expiry |
| [Retrieval & Reuse](EXP#exp-reuse) | Peter | Query / candidate / applicability / decision / provenance |
| [Experience Trust](EXP-TRUST) | Tawfik | Trust signal / evidence / scope / invalidation |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## EXP-MODEL

**Experience Model**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Define a reusable experience and distinguish it from raw logs or memory.

**Do this:**
1. Identify lesson, context, evidence and applicability
2. Compare representation alternatives
3. Describe success and failure lessons

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Lesson | context | evidence | applicability | version |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A repair succeeds only in a specific software version.

**Question (EXP-MODEL-Q01):** What makes an execution history a reusable experience?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## EXP-PROMOTION

**Experience Promotion**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Explore when a candidate lesson becomes eligible for reuse.

**Do this:**
1. Define promotion criteria and authority
2. Describe rejection and review
3. Preserve relation to task outcome

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Candidate | qualifying evidence | decision | expiry |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A failed task reveals a reliable environmental constraint.

**Question (EXP-PROMOTION-Q01):** Can failure lessons be promoted without successful completion?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## EXP-REUSE

**Retrieval & Reuse**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Explore retrieval and safe application of validated experience.

**Do this:**
1. Compare relevance and applicability criteria
2. Define freshness and conflicting-lesson behavior
3. Coordinate shared memory retrieval

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Query | candidate | applicability | decision | provenance |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A similar task has changed dependency versions.

**Question (EXP-REUSE-Q01):** How do we avoid reusing obsolete advice?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
