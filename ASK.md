# Ask & Decide

**Component owner:** Salsabil · **Reviewer:** Sasa

[Home](Home) · [Jira tasks](https://shiftcore-cai.atlassian.net/jira/software/c/projects/CAIR/boards/2/backlog)

## What we are designing

Explore a shared capability for clarification, approval and decision context when uncertainty or authority requires it.

**Boundary (proposed):** Callable across components; not a mandatory lifecycle stage or a replacement for technical decision authority.

**Example:** A material ambiguity blocks planning, while a harmless default can proceed with an explicit assumption.

## What to deliver

| Work | Owner | Output |
|---|---|---|
| [Clarification](ASK#ask-clarify) | Salsabil | Uncertainty / question / response / resulting context |
| [Approval & Authorization](ASK#ask-approval) | Tawfik | Request / authority / scope / decision / validity |
| [Decision Context](ASK#ask-decision) | Peter | Decision request / options / evidence / outcome / affected component |

**Component output:** one coherent input → action → output flow, with a normal and a failure case. Owner joins outputs; reviewer checks consistency. Record only important unresolved questions in [QUESTIONS](QUESTIONS) and actual decisions in [DECISIONS](DECISIONS).

**Design summary:** _Not submitted yet._

## ASK-CLARIFY

**Clarification**

**Owner:** Salsabil · **Reviewer:** Peter

**Goal:** Design clarification that resolves material uncertainty without needless interruption.

**Do this:**
1. Identify question triggers
2. Compare default assumption and explicit clarification
3. Sketch response and no-response flows

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Uncertainty | question | response | resulting context |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

**Example:** A minor naming preference is missing but a safety constraint is ambiguous.

**Question (ASK-CLARIFY-Q01):** When is a question worth interrupting the user?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## ASK-APPROVAL

**Approval & Authorization**

**Owner:** Tawfik · **Reviewer:** Sasa

**Goal:** Distinguish product clarification from permission-bearing approval.

**Do this:**
1. Identify approval authority and scope
2. Describe denial, expiry and revocation
3. Explore recorded consent and policy conflicts

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Request | authority | scope | decision | validity |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A tool action requires additional permission.

**Question (ASK-APPROVAL-Q01):** Can user approval override system policy?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._

## ASK-DECISION

**Decision Context**

**Owner:** Peter · **Reviewer:** Sasa

**Goal:** Define decision context and routing across components.

**Do this:**
1. Identify alternatives and relevant evidence
2. Describe response propagation
3. Prevent untracked or conflicting decisions

**Submit:** complete this model with a concrete example; add a diagram when useful.

| Decision request | options | evidence | outcome | affected component |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

**Example:** A revised user response changes an earlier plan assumption.

**Question (ASK-DECISION-Q01):** How do we preserve which decision a downstream action relied on?

**Design / evidence:** _Not submitted yet. Replace with actual findings and the completed table._

**Review:** _Pending; record independent reviewer and result._
