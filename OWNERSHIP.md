# Roles & Ownership

> **Page ID:** `OWNERSHIP` · **Type:** Working page · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | SM — Scrum Master |
| Contributors | TL, BE, FE, UX |
| Reviewer | PO — Product Owner |
| Actual assignment / review | TBD in Jira; confirm different people |

## Team structure

### How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

### Team model

**Required work:** Distinguish Scrum accountabilities from engineering disciplines and page roles.

**Expected output / writing format:** One team diagram / seven seat model.

**Working content:** _To be developed by the owner and contributors._

### Role overlays

**Required work:** Record proposed PO, SM and TL responsibilities without assuming appointments.

**Expected output / writing format:** Seat / engineering role / optional accountability / confirmation.

**Working content:** _To be developed by the owner and contributors._

### Collaboration

**Required work:** Define shared research and peer review across disciplines.

**Expected output / writing format:** Collaboration rule / example / escalation path.

**Working content:** _To be developed by the owner and contributors._

### Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

### Related pages

[Team & Ownership](OWNERSHIP) · [Shift Core — Home](Home)

## Roles and responsibilities

### How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

### Product & process

**Required work:** Define PO priorities and SM facilitation, without task assignment hierarchy.

**Expected output / writing format:** Role / accountability / decisions / limits.

**Working content:** _To be developed by the owner and contributors._

### Technical leadership

**Required work:** Define TL, AI & Research Lead, Backend Lead and specialist ownership.

**Expected output / writing format:** Role / responsibilities / consultation / boundaries.

**Working content:** _To be developed by the owner and contributors._

### Page ownership

**Required work:** Define Owner, Contributor, Reviewer and Research Lead as per-page duties; no additional jobs.

**Expected output / writing format:** Responsibility / expected action / completion criterion.

**Working content:** _To be developed by the owner and contributors._

### Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

### Related pages

[Team & Ownership](OWNERSHIP) · [Shift Core — Home](Home)

### Role charter — proposed baseline

| Role | Accountability | Boundaries |
|---|---|---|
| Product Owner | Product goal, value, scope, priority and stakeholder communication | Does not unilaterally choose technical implementation |
| Scrum Master | Team effectiveness, facilitation, impediments and process improvement | Not a line manager or task dispatcher |
| Technical Lead / Software Architect | Coordinate architecture consistency, integration and technical review | Consult affected disciplines; no self-approval |
| AI Engineer & Research Lead | Cognitive runtime, agents, planning, memory, research methodology | Research participation is open to all roles |
| Backend Lead | Backend boundaries, APIs, lifecycle and contracts | Coordinate with architecture, security and data owners |
| Backend Engineer (Data & Persistence Owner) | Data, state, consistency and integration | Consult specialists on trust and AI semantics |
| Cybersecurity & Backend Engineer (Security Owner) | Threats, permissions, identity, trust and isolation | Work with DevOps and engineering owners |
| DevOps Engineer (Infrastructure Owner) | Environments, CI/CD, observability and deployment | SM only if separately agreed |
| Frontend Engineer (Frontend Owner) | Client architecture, integration and UI behavior | User experience co-designed with UX |
| UI/UX Designer & Mobile (Design Owner) | User research, journeys, design and prototypes | Coordinate with product and frontend |

### Decision authority

Product scope and priorities: PO. Process: SM facilitates team agreement. Cross-component architecture: TL coordinates review with affected owners; product impact requires PO review. Specialist decisions: relevant owner plus qualified peer review. Technical implementation: developers collaborate. Critical security decisions require Security Owner involvement; do not let a single person approve their own design. Testing is shared; Backend Engineer coordinates product testing strategy, AI & Research Lead coordinates research evaluation, and independent reviewers verify critical evidence. These are proposed responsibility rules, not appointments.

## Team members

### How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

### Seven seats

**Required work:** Record seven engineering roles with proposed PO/TL overlays and conditional SM candidate.

**Expected output / writing format:** Seat ID / role / additional accountability / assignment status.

**Working content:** _To be developed by the owner and contributors._

### Capacity

**Required work:** Record available capacity or constraints only after agreement.

**Expected output / writing format:** Seat / availability / capacity note.

**Working content:** _To be developed by the owner and contributors._

### Review separation

**Required work:** Check that owner and reviewer are different people even if they wear different role hats.

**Expected output / writing format:** Page / owner seat / reviewer seat / conflict resolution.

**Working content:** _To be developed by the owner and contributors._

### Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

### Related pages

[Team & Ownership](OWNERSHIP) · [Shift Core — Home](Home)

### Proposed seven-seat model (no personal names)

| Seat | Engineering role | Overlay / scope |
|---|---|---|
| 1 | AI Engineer & Research Lead | Product Owner — proposed |
| 2 | Backend Lead | Technical Lead / Software Architect — proposed |
| 3 | Backend Engineer (Data & Persistence Owner) | Data & Persistence Owner |
| 4 | Cybersecurity & Backend Engineer (Security Owner) | Security Owner |
| 5 | DevOps Engineer (Infrastructure Owner) | Scrum Master candidate only; confirm capacity and fit |
| 6 | Frontend Engineer (Frontend Owner) | Frontend Owner |
| 7 | UI/UX Designer & Mobile (Design Owner) | Design Owner |

PO and AI are one proposed seat, TL and BL one proposed seat; SM may be reassigned. Reviewers must be different actual people. Do not treat a different role label as independent review.

## Review independence

Proposed seven seats: PO+AI, TL+BL, BE, SEC, DO+SM, FE, UX. Confirm actual people before assignment; no self-review or co-author approval. Role aliases sharing a seat are not separate people.

- **PO** — Product Owner
- **SM** — Scrum Master
- **TL** — Technical Lead / Software Architect
- **AI** — AI Engineer & Research Lead
- **BL** — Backend Lead
- **BE** — Backend Engineer (Data & Persistence Owner)
- **SEC** — Cybersecurity & Backend Engineer (Security Owner)
- **DO** — DevOps Engineer (Infrastructure Owner)
- **FE** — Frontend Engineer (Frontend Owner)
- **UX** — UI/UX Designer & Mobile (Design Owner)

## Ownership matrix

| Workspace / element | Owner | Contributors | Reviewer |
|---|---|---|---|
| [Shift Core — Master Wiki v2.0](Home) | PO | SM, TL | FE |
| [Project Overview](OVERVIEW) | PO | UX | TL |
| [Problem & Vision](VISION) | AI | BE, FE | BL |
| [Requirements & Scope](SCOPE) | PO | BE, SEC, UX | BL |
| [Use Cases & Scenarios](USECASES) | UX | FE, BE | PO |
| [System Architecture](ARCH) | TL | AI, DO, SEC | BE |
| [System Workflow](WORKFLOW) | BL | AI, BE | FE |
| [End-to-End Scenarios](SCENARIOS) | AI | BE, FE, UX | TL |
| [System Models & Diagrams](MODELS) | TL | BE, SEC, DO, UX | AI |
| [Task Creation](TASK) | BL | BE, UX, FE | SEC |
| [Task Analysis](ANALYSIS) | AI | BE, UX | TL |
| [Task Planning](PLAN) | AI | BL, BE | SEC |
| [Task Preparation](PREP) | DO | BL, BE, SEC | AI |
| [Task Execution](EXEC) | AI | BE, SEC, DO, FE | TL |
| [Verification & Evaluation](VERIFY) | SEC | AI, BE | TL |
| [Repair & Recovery](RECOVERY) | BE | AI, SEC, UX | TL |
| [Completion Gate](GATE) | BL | AI, BE | SEC |
| [Experience Management](EXP) | AI | BE, SEC | TL |
| [Ask & Decide](ASK) | UX | AI, SEC, FE | TL |
| [Policy, Knowledge & Memory](PKM) | AI | SEC, BE | TL |
| [Data & Storage](DATA) | BE | AI, SEC | TL |
| [Security & Trust](TRUST) | SEC | DO, BE | TL |
| [User Experience](UXD) | UX | FE, BE | PO |
| [Infrastructure & Deployment](INFRA) | DO | SEC | TL |
| [Open Questions & Design Blockers](QUESTIONS) | SM | AI, BE, SEC, FE, UX | TL |
| [Research Library](LIBRARY) | AI | BE, SEC, FE, UX | TL |
| [Architecture Decision Log](DECISIONS) | TL | AI, BE, DO | SEC |
| [Technical Architecture](TECHARCH) | TL | AI, BE, DO | SEC |
| [Technology Stack](STACK) | TL | AI, BE, DO | SEC |
| [Repository & Engineering Guide](REPO) | BL | DO, FE, SEC | AI |
| [Roadmap & Jira](ROADMAP) | PO | SM | BL |
| [Testing Strategy](TESTSTRAT) | BL | BE, DO, FE, SEC | AI |
| [Research Evaluation](RESEVAL) | AI | BE, SEC, FE | TL |
| [Results & Evidence](RESULTS) | BE | AI, BL, DO | SEC |
| [Roles & Ownership](OWNERSHIP) | SM | TL, BE, FE, UX | PO |
| [Ways of Working & Templates](WAYS) | SM | PO, BE, UX | TL |
| [Meeting Notes](MEETINGS) | SM | BE, FE | PO |
| [Supervisor Feedback](SUPERVISOR) | PO | UX, SM | TL |
| [Graduation Project Book](ACADEMIC) | PO | UX, SM, BE | TL |
| [Task Input](TASK#task-input) | UX | FE, BE | BL |
| [Task Identity](TASK#task-identity) | BE | BL | SEC |
| [Initial Context](TASK#task-context) | BE | AI, SEC | BL |
| [User Interaction](TASK#task-interaction) | FE | UX | BE |
| [Intent Understanding](ANALYSIS#analysis-intent) | AI | UX, FE | TL |
| [Requirements & Constraints](ANALYSIS#analysis-requirements) | AI | BE, UX | BL |
| [Context Discovery](ANALYSIS#analysis-context) | BE | SEC | AI |
| [Uncertainty & Clarification](ANALYSIS#analysis-uncertainty) | UX | AI, FE | TL |
| [Dynamic Task Decomposition](PLAN-DECOMPOSITION) | AI | BE, FE | TL |
| [Dependencies & Ordering](PLAN#plan-dependencies) | BL | BE | AI |
| [Agent, Skill & Resource Selection](PLAN#plan-resources) | AI | SEC, DO | TL |
| [Plan Validation & Acceptance](PLAN#plan-validation) | BL | BE, SEC | AI |
| [Environment Readiness](PREP#prep-readiness) | DO | BE | SEC |
| [Resource Preparation](PREP#prep-resources) | BL | DO | AI |
| [Permissions & Isolation Preconditions](PREP#prep-permissions) | SEC | DO | TL |
| [Preconditions & Handoff](PREP#prep-preconditions) | BE | DO | TL |
| [Execution Model & Boundaries](EXEC-MODEL) | AI | FE, SEC | TL |
| [Agents & Runtime Adapters](EXEC-ADAPTERS) | BL | DO, SEC | AI |
| [Tools & Permissions](EXEC#exec-tools) | SEC | AI, DO | TL |
| [Execution Environment](EXEC-ENV) | DO | BL, AI | SEC |
| [Execution State & Control](EXEC-STATE) | BE | AI, DO | TL |
| [Outputs & Evidence](EXEC#exec-output) | BE | AI, BL | SEC |
| [Execution Monitoring & User Interaction](EXEC#exec-monitor) | FE | BE, AI | UX |
| [Evidence Model & Provenance](VERIFY#verify-evidence) | BE | AI | SEC |
| [Independent Checks](VERIFY-CHECKS) | SEC | AI, BE | TL |
| [Evaluation Criteria](VERIFY#verify-criteria) | AI |  | TL |
| [Verification Results](VERIFY#verify-results) | AI | BE | SEC |
| [Failure Diagnosis](RECOVERY#recovery-diagnosis) | AI | BE | TL |
| [Repair Strategies](RECOVERY#recovery-strategy) | BL | BE, SEC | AI |
| [Recovery Limits](RECOVERY#recovery-limits) | SEC | DO | TL |
| [Escalation & Human Decisions](RECOVERY#recovery-escalation) | UX | AI, FE | TL |
| [Completion Criteria](GATE#gate-criteria) | AI | BE | TL |
| [Decision Authority](GATE#gate-authority) | BE | AI, SEC | TL |
| [Completion Outcomes](GATE#gate-outcomes) | BE | UX, FE | AI |
| [Experience Model](EXP#exp-model) | AI | BE | TL |
| [Experience Trust](EXP-TRUST) | SEC | BE | AI |
| [Experience Promotion](EXP#exp-promotion) | AI | SEC, BE | TL |
| [Retrieval & Reuse](EXP#exp-reuse) | AI | BE, FE | TL |
| [Clarification](ASK#ask-clarify) | UX | FE | AI |
| [Approval & Authorization](ASK#ask-approval) | SEC | UX, BE | TL |
| [Decision Context](ASK#ask-decision) | AI | BE, UX | TL |
| [Policies & Constraints](PKM#pkm-policy) | SEC | AI, BE | TL |
| [Knowledge Sources](PKM#pkm-knowledge) | AI | SEC, BE | TL |
| [Memory Model](PKM#pkm-memory) | BE | SEC | AI |
| [Retrieval & Context Assembly](PKM-RETRIEVAL) | AI | BE, SEC | TL |
| [Conceptual Data Model](DATA#data-model) | BE | AI | TL |
| [Data Lifecycle & Retention](DATA#data-lifecycle) | BE | DO | SEC |
| [Consistency & Storage Boundaries](DATA#data-consistency) | BL | DO | BE |
| [Threat Model & Trust Boundaries](TRUST#trust-threats) | SEC | BE, DO | TL |
| [Identity & Authorization](TRUST#trust-identity) | SEC | BE | TL |
| [Isolation & Safety Controls](TRUST#trust-isolation) | SEC | BE, AI | DO |
| [User Journeys & Information Architecture](UXD#uxd-journeys) | UX | AI, BE | FE |
| [Interaction & State Design](UXD#uxd-interactions) | FE | AI, BE | UX |
| [Frontend Concept & Integration](UXD#uxd-frontend) | FE | UX | TL |
| [Environment & Deployment Topology](INFRA#infra-topology) | DO | SEC | TL |
| [Observability & Operations](INFRA#infra-operations) | DO | BE, FE | SEC |
| [Delivery & Environment Reproducibility](INFRA#infra-delivery) | DO |  | TL |

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |
