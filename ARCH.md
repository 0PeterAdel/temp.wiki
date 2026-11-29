# System Architecture

> **Page ID:** `ARCH` · **Type:** Working page · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | TL — Technical Lead / Software Architect |
| Contributors | AI, DO, SEC |
| Reviewer | BE — Backend Engineer (Data & Persistence Owner) |
| Actual assignment / review | TBD in Jira; confirm different people |

## How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

## System context

**Responsible role:** TL · **Reviewer:** BE. Confirm actual assignment in Jira.

**Required work:** Draw users, Shift Core and external systems; identify trust and responsibility boundaries.

**Expected output / writing format:** Context diagram + actor/responsibility table.

**Working content:** _To be developed by the owner and contributors._

## Component map

**Responsible role:** AI · **Reviewer:** BE. Confirm actual assignment in Jira.

**Required work:** Describe runtime layers, shared services and cross-system concerns; show stable IDs and current order without claiming approval.

**Expected output / writing format:** Component ID / name / role / inputs / outputs / status.

**Working content:** _To be developed by the owner and contributors._

## Interactions

**Responsible role:** DO · **Reviewer:** BE. Confirm actual assignment in Jira.

**Required work:** Draw control and information flows including non-linear callbacks; explain shared services do not automatically become stages.

**Expected output / writing format:** Diagram + interaction / trigger / exchanged information.

**Working content:** _To be developed by the owner and contributors._

## Design principles

**Responsible role:** SEC · **Reviewer:** BE. Confirm actual assignment in Jira.

**Required work:** Identify separation of concerns, authority, evidence and experience principles; mark open or agreed.

**Expected output / writing format:** Principle / rationale / source decision.

**Working content:** _To be developed by the owner and contributors._

## Change impact

**Responsible role:** SEC · **Reviewer:** BE. Confirm actual assignment in Jira.

**Required work:** For each proposed split, merge or move, record affected components and links.

**Expected output / writing format:** Change / dependencies / questions / reviewer.

**Working content:** _To be developed by the owner and contributors._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[System Design](Home#02--system-design) · [Shift Core — Home](Home)

## Candidate lifecycle map (editable, not approved)

```mermaid
flowchart LR
    TASK[Task Creation] --> ANALYSIS[Task Analysis] --> PLAN[Task Planning] --> PREP[Task Preparation] --> EXEC[Task Execution] --> VERIFY[Verification & Evaluation] --> GATE[Completion Gate] --> EXP[Experience Management]
    VERIFY -->|repair needed| RECOVERY[Repair & Recovery]
    RECOVERY -->|candidate rework| EXEC
    ASK[Ask & Decide] -. shared .-> ANALYSIS
    ASK -. shared .-> PLAN
    PKM[Policy, Knowledge & Memory] -. shared .-> PLAN
    PKM -. shared .-> EXEC
    EXP -. experience .-> PKM
```

The diagram is a starting illustration based on the supplied nine-component list; transitions and authority require review. Recovery is conditional, not an inevitable step. Update this map when components move, merge or split.

[Runtime Layers](Home#runtime-layers) · [Shared Components](Home#shared-components) · [Cross-System Design](Home#cross-system-design)

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

## Required final output

**Accountable:** TL · **Contributors:** AI, DO, SEC · **Review:** BE.

System context and component diagrams, responsibility map, candidate handoffs and authority.

Acceptance: evidence-backed claims, clear unresolved items, consistency with affected pages, and independent review record.
