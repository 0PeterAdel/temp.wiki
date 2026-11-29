# Independent Checks

> **Page ID:** `VERIFY-CHECKS` · **Type:** Element workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | SEC — Cybersecurity & Backend Engineer (Security Owner) |
| Contributors | AI, BE |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## Objective

Explore meaningful independence between execution and evaluation.

## Required work & writing guidance

### 1. Compare executor checks, independent reruns and hidden checks

**Responsible role:** SEC · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

### 2. Identify shared failure modes

**Responsible role:** AI · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

### 3. Define independence and access constraints

**Responsible role:** BE · **Reviewer:** TL

Explain the current understanding, provide a concrete example or diagram if useful, distinguish evidence from assumptions, and identify what remains unresolved.

_Working content: TBD._

## Current understanding & proposed design

Write a concise conceptual model in your own words. Include purpose, inputs, outputs, responsibilities, boundaries and what happens when the expected input is missing or invalid. Compare alternatives when the choice matters.

## Example scenario

**Starter case:** An agent writes tests that omit a requirement.

Describe input, expected behavior, result and what happens in a failure or ambiguous variant. This is a design exercise, not an implemented test result.

## Expected deliverables — output format

Complete the following tailored table as part of this page. Add a diagram or short scenario when it makes the explanation clearer.

| Check | author | runner | isolation | independence claim |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

- A clear answer to the objective and a coherent proposed model.
- The completed table with at least one meaningful scenario; no invented implementation details.
- An explicit list of assumptions, uncertainties and material decisions.

## Open questions

| ID | Question | Impact / what it blocks | Classification | Research |
|---|---|---|---|---|
| `VERIFY-CHECKS-Q01` | Is independently rerunning executor-authored tests sufficient? | Assess during exploration | To triage | Create only if deeper investigation is needed |

## Research & decisions

Link evidence, alternatives and rationale; indicate whether a recommendation is proposed or agreed. See [Research Library](LIBRARY) and [Decision Log](DECISIONS).

## Review criteria

- [ ] Each required-work section has a clear answer or an explicit unresolved question.
- [ ] The output table addresses all named fields and the example is understandable.
- [ ] Boundaries match the parent component, and affected specialists are consulted.
- [ ] Claims are evidence-backed; unknowns and design choices are marked.
- [ ] The reviewer is a different person from the owner, and review scope is recorded.

## Jira work & implementation handoff

Track scoped design/research work now in Jira; implementation requires an agreed design slice. Use [Work Package & Jira Template](WAYS#t-jira). No Jira tickets created.

## Design changes

Record meaningful revisions here with date, reason and affected decisions; preserve superseded rationale.

## Decision block

If the originating question blocks a deliverable, record its ID, affected scope, owner, research/evidence link, Jira dependency, decision and unblock criteria in [Open Questions & Design Blockers](QUESTIONS). Do not mark starter questions as confirmed blockers without triage.

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |
