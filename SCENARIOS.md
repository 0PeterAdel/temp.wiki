# End-to-End Scenarios

> **Page ID:** `SCENARIOS` · **Type:** System design workspace · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | AI — AI Engineer & Research Lead |
| Contributors | BE, FE, UX |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## Objective
Walk realistic tasks through the whole system to expose incompatible handoffs, assumptions and responsibilities before implementation.

| Required work | Responsible | Reviewer | Expected output |
|---|---|---|---|
| Select representative task types and requirements | AI, UX | TL | Scenario catalog |
| Model input, actor, state, action, output and next component | BE | TL | Sequence diagram and handoff table |
| Model success, failed verification, ambiguity, denied permission and uncertain stop | AI, FE | TL | Alternative flows and user-visible states |
| Reconcile authority, evidence, recovery limits and interfaces | AI, BE | TL | Conflict and blocker register |

## Candidate walkthrough (illustrative, not implemented)
User: Fix login failure without breaking existing authentication. Creation preserves the request; Analysis extracts requirements and uncertainty; Planning proposes steps; Preparation binds permissions and workspace; Execution produces artifacts and observations; Verification checks regression independently. If verification fails, Recovery diagnoses and may return to Planning, Preparation or Execution. Reverify before Completion Gate; Experience Management considers evidence-bound lessons. Ask & Decide and PKM may be invoked independently when needed.

| Step | Actor/component | Input | Action | Output / next | Failure or uncertainty | Requirement / decision |
|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD |

## Review criteria
- [ ] Handoffs match components and authority.
- [ ] Success, failure, ambiguity, denial and stop paths are explicit.
- [ ] Requirements, evidence and unresolved decisions are traceable.

[System Workflow](WORKFLOW) · [Architecture](ARCH) · [Design Blockers](QUESTIONS)

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |
