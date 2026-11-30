# Architecture Decision Log


**Owner:** Sasa · **Reviewer:** Tawfik

## Decision register

**Do this:** Record open, proposed, agreed, rejected or superseded decisions; one row per material decision.

**Submit:** ID / question / status / authority / affected components / canonical decision.

**Result:** _Not submitted yet._

## Decision detail

**Do this:** Use a decision note for significant trade-offs; link evidence, alternatives, scoped approval and revisit triggers.

**Submit:** Decision / alternatives / rationale / consequences / approval / review.

**Result:** _Not submitted yet._

## Propagation

**Do this:** Update affected design pages and link any approved ADR in the real repository.

**Submit:** Decision / affected IDs / update required / ADR link.

**Result:** _Not submitted yet._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[Research & Decisions](Home) · [Shift Core — Home](Home)

## Starter decision (example, OPEN)

[Example Decision Record — Execution Boundary](DECISIONS#dec-example) — no approval recorded.

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

## DEC-EXAMPLE

**Illustrative decision; not accepted.**

### Context
The execution responsibility boundary is a candidate question raised in the source discussion.

### Decision question
Which responsibilities should Shift Core own versus delegate to external agents or runtimes?

### Alternatives to evaluate
| Candidate | What to compare | Evidence |
|---|---|---|
| Agent-led | Scope of platform control, permissions and reporting | TBD |
| Runtime-led | Control interface, isolation, state and integration cost | TBD |
| Hybrid orchestration | Delegation boundaries, evidence and failure behavior | TBD |

### Decision
Pending investigation and review. No option is selected.

### Consequences
Potential effects on [Task Execution](EXEC) · [Task Preparation](PREP) · [Security & Trust](TRUST) · [Verification & Evaluation](VERIFY).

### References
[Example Research Note — Agent vs Runtime](LIBRARY#rq-exec-001) · [Execution Model & Boundaries](EXEC-MODEL).
