# Policy, Knowledge & Memory

**Component owner:** Peter · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Explore how policies, trusted knowledge and memory are supplied to authorized components with clear provenance.

**Boundary (proposed):** Shared capability, not a mandatory stage; distinguish memory access from experience promotion and policy enforcement.

**Example:** Retrieve a versioned policy and relevant lesson; detect conflicting or stale context before use.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Policies & Constraints](PKM#pkm-policy) | Tawfik | Policy / owner / scope / precedence / enforcement |
| [Knowledge Sources](PKM#pkm-knowledge) | Peter | Source / scope / trust / freshness / citation |
| [Memory Model](PKM#pkm-memory) | Abu El Ola | Memory type / scope / lifetime / provenance / access |
| [Retrieval & Context Assembly](PKM-RETRIEVAL) | Peter | Query / filter / result / trust / downstream use |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## PKM-POLICY

**Policies & Constraints**

**Owner:** Tawfik · **Reviewer:** Sasa

**Goal:** Define policy sources, scope and conflict behavior.

**Do this:**
1. Identify policy categories and authority
2. Compare precedence and versioning
3. Describe policy changes and denied actions

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Policy | owner | scope | precedence | enforcement |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A user instruction conflicts with a workspace restriction.

**Question (PKM-POLICY-Q01):** How should conflicting policies be resolved?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## PKM-KNOWLEDGE

**Knowledge Sources**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Explore how trusted knowledge is identified and supplied.

**Do this:**
1. Classify sources and provenance
2. Define freshness and access
3. Compare conflicting source handling

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Source | scope | trust | freshness | citation |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** Two sources disagree about a provider capability.

**Question (PKM-KNOWLEDGE-Q01):** How should retrieved external knowledge be distinguished from facts supplied by the user?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## PKM-MEMORY

**Memory Model**

**Owner:** Abu El Ola · **Reviewer:** Peter

**Goal:** Define the conceptual memory model and access boundaries.

**Do this:**
1. Distinguish task context, durable memory and promoted experience
2. Explore retention and tenant separation
3. Identify update authority

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Memory type | scope | lifetime | provenance | access |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A user requests deletion of outdated workspace context.

**Question (PKM-MEMORY-Q01):** What should persist after a task ends?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
