# System Architecture


**Owner:** Sasa · **Reviewer:** Abu El Ola

## System context

**Responsible role:** TL · **Reviewer:** BE. Confirm actual assignment in Jira.

**Do this:** Draw users, Shift Core and external systems; identify trust and responsibility boundaries.

**Submit:** Context diagram + actor/responsibility table.

**Result:** _Not submitted yet._

## Component map

**Responsible role:** AI · **Reviewer:** BE. Confirm actual assignment in Jira.

**Do this:** Describe runtime layers, shared services and cross-system concerns; show stable IDs and current order without claiming approval.

**Submit:** Component ID / name / role / inputs / outputs / status.

**Result:** _Not submitted yet._

## Interactions

**Responsible role:** DO · **Reviewer:** BE. Confirm actual assignment in Jira.

**Do this:** Draw control and information flows including non-linear callbacks; explain shared services do not automatically become stages.

**Submit:** Diagram + interaction / trigger / exchanged information.

**Result:** _Not submitted yet._

## Design principles

**Responsible role:** SEC · **Reviewer:** BE. Confirm actual assignment in Jira.

**Do this:** Identify separation of concerns, authority, evidence and experience principles; mark open or agreed.

**Submit:** Principle / rationale / source decision.

**Result:** _Not submitted yet._

## Change impact

**Responsible role:** SEC · **Reviewer:** BE. Confirm actual assignment in Jira.

**Do this:** For each proposed split, merge or move, record affected components and links.

**Submit:** Change / dependencies / questions / reviewer.

**Result:** _Not submitted yet._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[System Design](Home) · [Shift Core — Home](Home)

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

[Runtime Layers](Home) · [Shared Components](Home) · [Cross-System Design](Home)

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

## Required final output

**Accountable:** TL · **Contributors:** AI, DO, SEC · **Review:** BE.

System context and component diagrams, responsibility map, candidate handoffs and authority.

Acceptance: evidence-backed claims, clear unresolved items, consistency with affected pages, and independent review record.
