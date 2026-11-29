# Research Library

> **Page ID:** `LIBRARY` · **Type:** Working page · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | AI — AI Engineer & Research Lead |
| Contributors | BE, SEC, FE, UX |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

## Active research

**Required work:** Link investigation notes, identify one research lead, contributors and independent reviewer; do not require a note for every small question.

**Expected output / writing format:** Research ID / question / origin / role / status / note.

**Working content:** _To be developed by the owner and contributors._

## Completed findings

**Required work:** Link concluded and inconclusive investigations and state the design impact briefly.

**Expected output / writing format:** Research ID / finding / limitation / affected design.

**Working content:** _To be developed by the owner and contributors._

## Source quality

**Required work:** Require primary sources where possible, dates, applicability and experimental evidence; distinguish observation from interpretation.

**Expected output / writing format:** Source / supported claim / limitations.

**Working content:** _To be developed by the owner and contributors._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[Research & Decisions](Home#03--research--decisions) · [Shift Core — Home](Home)

## Starter investigation (example, not assigned)

[Example Research Note — Agent vs Runtime](LIBRARY#rq-exec-001) — shows how to connect an open question to a research note.

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

## RQ-EXEC-001

**Illustrative research note; not assigned or completed.**

### Question
What responsibilities belong to an AI agent, agent runtime and orchestration/control platform?

**Origin:** [Execution Model & Boundaries](EXEC-MODEL) · **Affected design:** [Task Execution](EXEC) and [Task Preparation](PREP).

### Why it matters
The boundary influences adapters, task control, permission enforcement, outputs and independent verification. Assess whether the question blocks any particular element.

### What we know
The supplied discussion raises this distinction; no definitive terminology or architecture choice has been established by this note.

### Investigation plan
Compare definitions and responsibilities in primary technical documentation; include at least two distinct system approaches. Record differences in control, execution environment, tool authority, state and evidence. Invite a frontend contributor to understand user-visible consequences.

| Source / candidate | Agent responsibility | Runtime responsibility | Platform responsibility | Limitations |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

### Findings
Not researched yet. Add source links and actual observations; do not infer capabilities from product names.

### Recommendation & impact
Pending. Draw the responsibility map, identify alternatives, and update the originating page if agreed.

### Decision link
[Example Decision Record — Execution Boundary](DECISIONS#dec-example) — illustrative open record.
