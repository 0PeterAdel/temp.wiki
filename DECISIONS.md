# Architecture Decision Log

> **Page ID:** `DECISIONS` · **Type:** Working page · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | TL — Technical Lead / Software Architect |
| Contributors | AI, BE, DO |
| Reviewer | SEC — Cybersecurity & Backend Engineer (Security Owner) |
| Actual assignment / review | TBD in Jira; confirm different people |

## How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

## Decision register

**Required work:** Record open, proposed, agreed, rejected or superseded decisions; one row per material decision.

**Expected output / writing format:** ID / question / status / authority / affected components / canonical decision.

**Working content:** _To be developed by the owner and contributors._

## Decision detail

**Required work:** Use a decision note for significant trade-offs; link evidence, alternatives, scoped approval and revisit triggers.

**Expected output / writing format:** Decision / alternatives / rationale / consequences / approval / review.

**Working content:** _To be developed by the owner and contributors._

## Propagation

**Required work:** Update affected design pages and link any approved ADR in the real repository.

**Expected output / writing format:** Decision / affected IDs / update required / ADR link.

**Working content:** _To be developed by the owner and contributors._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[Research & Decisions](Home#03--research--decisions) · [Shift Core — Home](Home)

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
