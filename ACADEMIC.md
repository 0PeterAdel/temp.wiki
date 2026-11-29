# Graduation Project Book

> **Page ID:** `ACADEMIC` · **Type:** Official academic outline · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | PO — Product Owner |
| Contributors | UX, SM, BE |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## Purpose and writing rules

Maintain the academic requirements and a chapter-by-chapter writing plan. The supplied institute document **Graduation project CSI (2).pdf**, pp. 1–4, is the source for the required outline and submission conditions. This page is a working index, not the graduation book itself. The original source and thesis drafts belong in approved academic storage or `academic/thesis/` of the real product repository. Do not publish student IDs, signatures, or confidential evidence in this public Wiki.

Write the book in English except for the required Arabic summary. Use clear academic paragraphs, numbered headings, referenced figures/tables and evidence-backed claims. Each chapter owner coordinates contributors and a different-person reviewer; the proposed role allocation is not a personal appointment. Record missing information as TBD, not as invented results. Use actual page numbers generated from the finished manuscript, not the example pagination in the PDF.

## Official requirements

| Requirement | Source / detail |
|---|---|
| Cover | Institute template, p. 1: institute logos/header, project title, submitted-by ID/name table, degree statement, supervisor, assistant/TA, project number and academic year. Confirm current academic year; sample shows 2025/2026. |
| Acknowledgement | Thank the institute, supervisors and assistants (p. 4). |
| Introduction | Define the project, its importance and comparable applications in the same field (p. 4). |
| References | Include the references used at the end of the book (p. 4). |
| Format | Times New Roman, body 14 pt regular, main headings 18 pt bold, subheadings 16 pt bold, line spacing 1.5 (p. 4). |
| Printed version | A4, black binding and required badge (p. 4); maximum 80 sheets as stated in Arabic. Confirm whether the limit counts front matter and whether duplex printing is allowed. |
| Arabic summary | First page from the right, as specified on p. 4; listed in back matter in the sample TOC. Confirm binding order with supervisor. |
| Submission | Three printed copies (including two for the library) and upload a project copy to GitHub; supervisor approval required; institute copies due one week before defense (p. 4). Confirm exact date and permitted repository visibility. |

**Source discrepancies to confirm:** The PDF lists ERD subsections as 4.1.1/4.1.2 under 4.4, and use-case subsections as 4.3.1/4.3.2 under 4.6. The outline below proposes consistent numbering 4.4.1/4.4.2 and 4.6.1/4.6.2; titles and order are unchanged. Sample pagination reaches 93 while the instructions limit the book to 80 sheets. Do not treat sample page numbers as requirements; confirm the limit and numbering with the supervisor. The supplied template is not evidence of the current year's final approval.

## Graduation Book — required table of contents and writing plan

### Front matter

| Section (source order) | Required content / output | Proposed owner | Reviewer |
|---|---|---|---|
| Cover | Fill the supplied layout; verify all official details privately | Product Owner | Academic Supervisor |
| Acknowledgement | Concise acknowledgement of institute, supervisors, assistants | Product Owner | Scrum Master |
| Abstract | Problem, approach, principal measured results, conclusion; finalize after evaluation | AI Engineer & Research Lead | Technical Lead |
| List of figures | Generate from numbered captions | UI/UX Designer & Mobile | Backend Engineer |
| List of tables | Generate from numbered captions | Backend Engineer | Scrum Master |
| List of abbreviations and acronyms | Define actual acronyms used | AI Engineer & Research Lead | Backend Lead |
| Table of contents | Auto-generate from approved heading levels | Scrum Master | Product Owner |

### Chapter 1: Introduction

**Chapter owner:** Product Owner · **Reviewer:** Technical Lead / Software Architect · **Contributors:** AI & Research Lead, UI/UX Designer, all relevant roles.  
**Sources:** [Project](Home#01--project), [Overview](OVERVIEW), [Problem & Vision](VISION), [Scope](SCOPE), [Use Cases](USECASES).

| Section | What to write / expected output | Proposed section owner | Wiki source | Reviewer |
|---|---|---|---|---|
| 1.1 Overview | Define Shift Core, its importance and related applications; one clear project overview | Product Owner | [Project Overview](OVERVIEW) | TL |
| 1.2 Motivation | Evidence-backed problem and reasons for pursuing the project | AI Engineer & Research Lead | [Problem & Vision](VISION) | BL |
| 1.3 Objective | Concrete project objectives, linked to requirements/evaluation | Product Owner | [Requirements & Scope](SCOPE) | TL |
| 1.4 Aim | Broad overall aim, distinct from specific objectives | Product Owner | [Project Overview](OVERVIEW) | TL |
| 1.5 Scope | In-scope and out-of-scope functions, users and limitations | Product Owner | [Requirements & Scope](SCOPE) | SEC |
| 1.6 General constraints | Time, resources, institutional and operational constraints; confirmed only | Scrum Master | [Roadmap & Jira](ROADMAP) | PO |
| 1.7 Organization of the project | Short guide to the remaining chapters | Product Owner | [Graduation Project Book](ACADEMIC) | TL |

### Chapter 2: Background and Previous Work

**Chapter owner:** AI Engineer & Research Lead · **Reviewer:** Technical Lead / Software Architect · **Contributors:** any team member, including Backend, Frontend and Security.  
**Sources:** [Research Library](LIBRARY), [Research & Decisions](Home#03--research--decisions), [Architecture](ARCH).

| Section | What to write / expected output | Proposed section owner | Wiki source | Reviewer |
|---|---|---|---|---|
| 2.1 Background | Define relevant concepts (e.g. agent, runtime, orchestration, evidence, memory); explain with citations and diagrams where helpful | AI Engineer & Research Lead | [Research Library](LIBRARY) | TL |
| 2.2 Previous work | Compare relevant systems/research on consistent dimensions; establish gaps without unsupported superiority claims | AI Engineer & Research Lead | [Research Library](LIBRARY) | BL |

### Chapter 3: Planning and Analysis

**Chapter owner:** Product Owner · **Reviewer:** Technical Lead / Software Architect · **Contributors:** Scrum Master, Backend Lead, AI & Research Lead, UI/UX, DevOps, Security.  
**Sources:** [Scope](SCOPE), [Use Cases](USECASES), [Roadmap](ROADMAP), [Jira](ROADMAP#jira-work-items), [Research Library](LIBRARY).

| Section | What to write / expected output | Proposed section owner | Wiki source | Reviewer |
|---|---|---|---|---|
| 3.1 Planning | Milestones, sequencing, dependencies and work plan | Scrum Master | [Roadmap & Jira](ROADMAP) | PO |
| 3.1.1 Feasibility study and estimated cost | Technical, operational, schedule and economic feasibility; cost assumptions and estimates | DevOps Engineer | [Technology Stack](STACK) | TL |
| 3.1.2 Gantt chart | Dated milestones, dependencies and planned/actual distinction; source from agreed plan | Scrum Master | [Roadmap & Jira](ROADMAP) | PO |
| 3.2 Analysis and limitations of existing system | Evidence-based current-system analysis and limitations | AI Engineer & Research Lead | [Research Library](LIBRARY) | BL |
| 3.3 Need for new system | Connect identified gaps to justified need | Product Owner | [Problem & Vision](VISION) | TL |
| 3.4 Analysis of new system | Overview of requirement categories and traceability | Backend Lead | [Requirements & Scope](SCOPE) | AI |
| 3.4.1 User Requirements | User needs and scenarios; user-facing acceptance outcomes | UI/UX Designer & Mobile | [Requirements & Scope](SCOPE) | PO |
| 3.4.2 System Requirements | System-level capabilities and interfaces | Backend Lead | [Requirements & Scope](SCOPE) | SEC |
| 3.4.3 Domain Requirements | Domain rules and constraints for selected use cases; mark domain still undecided if applicable | AI Engineer & Research Lead | [Requirements & Scope](SCOPE) | TL |
| 3.4.4 Functional Requirements | Numbered behaviors, actor, trigger, expected result | Backend Lead | [Requirements & Scope](SCOPE) | AI |
| 3.4.5 Non-Functional Requirements | Measurable security, performance, reliability and usability targets | Cybersecurity Engineer | [Requirements & Scope](SCOPE) | TL |
| 3.5 Advantages of new system | Expected or measured advantages, clearly distinguish the two | Product Owner | [Problem & Vision](VISION) | TL |
| 3.6 User characteristics | Intended users, skills, accessibility and relevant characteristics | UI/UX Designer & Mobile | [Use Cases & Scenarios](USECASES) | FE |

### Chapter 4: Design

**Chapter owner:** Technical Lead / Software Architect · **Reviewer:** independent Backend Engineer plus Security/AI specialists for relevant sections · **Contributors:** all engineering and design roles.  
**Sources:** [System Design](Home#02--system-design), [Architecture](ARCH), [Workflow](WORKFLOW), [Data & Storage](DATA), [Security & Trust](TRUST), [User Experience](UXD), [Decisions](DECISIONS).

| Section | What to write / expected output | Proposed section owner | Wiki source | Reviewer |
|---|---|---|---|---|
| 4.1 Design and Implementation Constraints | Agreed design constraints, rationale and implications | Technical Lead / Software Architect | [Technical Architecture](TECHARCH) | SEC |
| 4.2 Assumptions and dependencies | Assumptions with validation status and dependencies | Backend Lead | [System Architecture](ARCH) | BE |
| 4.3 Risks and risk management | Risk register: likelihood, impact, mitigation, residual risk | Cybersecurity Engineer | [Security & Trust](TRUST) | TL |
| 4.4 Design of database ERD | Explain the agreed data model and persistence boundaries | Backend Engineer (Data & Persistence Owner) | [Data & Storage](DATA) | TL |
| 4.4.1 Entity Relationship Diagram | ERD with entities, keys, cardinalities and relationships | Backend Engineer (Data & Persistence Owner) | [Conceptual Data Model](DATA#data-model) | TL |
| 4.4.2 Mapping of Entity Relationship Diagram | Map entities to tables/relations, constraints and keys | Backend Engineer (Data & Persistence Owner) | [Conceptual Data Model](DATA#data-model) | TL |
| 4.5 Class diagram | Classes or conceptual types, relationships and responsibilities; explain mapping to implementation | Backend Lead | [Technical Architecture](TECHARCH) | SEC |
| 4.6 Use case diagram | Actors, system boundary and use cases | UI/UX Designer & Mobile | [Use Cases & Scenarios](USECASES) | PO |
| 4.6.1 Primary Use-case Diagram | Primary use cases with actor relationships | UI/UX Designer & Mobile | [Use Cases & Scenarios](USECASES) | PO |
| 4.6.2 Use-case Scenarios | Preconditions, normal flow, alternatives, failures and postconditions | UI/UX Designer & Mobile | [Use Cases & Scenarios](USECASES) | FE |
| 4.7 Activity diagram | Main flows and branching/recovery behavior | AI Engineer & Research Lead | [System Workflow](WORKFLOW) | TL |
| 4.8 Sequence diagram | Representative interactions, messages and component responsibilities | Backend Lead | [End-to-End Scenarios](SCENARIOS) | AI |
| 4.9 State diagram | State transitions, guards, terminal outcomes and failure paths | Backend Engineer (Data & Persistence Owner) | [Execution State & Control](EXEC-STATE) | BL |

### Chapter 5: Implementation

**Chapter owner:** Backend Lead · **Reviewer:** AI & Research Lead plus independent Frontend/DevOps/Security reviewers for their areas · **Contributors:** all implementation roles.  
**Sources:** [Technical Architecture](TECHARCH), [Technology Stack](STACK), [Repository Guide](REPO), [Results](RESULTS), approved real-repository code and release evidence.

| Section | What to write / expected output | Proposed section owner | Wiki source | Reviewer |
|---|---|---|---|---|
| 5.1 Software Architecture | As-built architecture, services, contracts, stack and implementation boundaries; versioned references | Backend Lead | [Technical Architecture](TECHARCH) | SEC |
| 5.2 User Interface | Actual screenshots, annotated user journeys and implemented behaviors | Frontend Engineer | [User Experience](UXD) | UX |
| 5.3 Results and Discussion | Measured results, interpretation, failures and limitations; no fabricated outcomes | AI Engineer & Research Lead | [Results & Evidence](RESULTS) | TL |

### Chapter 6: Testing

**Chapter owner:** Backend Engineer (Data & Persistence Owner) · **Reviewer:** Cybersecurity Engineer and AI & Research Lead for relevant tests · **Contributors:** all test authors and DevOps.  
**Sources:** [Testing Strategy](TESTSTRAT), [Research Evaluation](RESEVAL), [Results & Evidence](RESULTS), actual test reports.

| Section | What to write / expected output | Proposed section owner | Wiki source | Reviewer |
|---|---|---|---|---|
| 6.1 Unit Testing | Test objective, input, expected/actual result, status, evidence; selected representative unit tests | Backend Engineer | [Testing Strategy](TESTSTRAT) | SEC |
| 6.2 Integration Testing | Component interactions, end-to-end scenarios where relevant, failure handling and actual results | DevOps Engineer | [Results & Evidence](RESULTS) | TL |

### Back matter

| Section (source order) | Required content / output | Proposed owner | Reviewer |
|---|---|---|---|
| Conclusion | Summarize achieved objectives and limitations from actual evidence | Product Owner | Technical Lead |
| Future work | Unresolved questions and justified extensions, not claimed features | AI Engineer & Research Lead | Backend Lead |
| References | Complete, consistent bibliography of cited sources; check citation style with supervisor | AI Engineer & Research Lead | Scrum Master |
| Appendices | Supporting material as needed within confirmed submission constraints | Backend Engineer | Technical Lead |
| ملخص المشروع بالعربى | Arabic project summary with problem, approach, outcomes and conclusion; place as required from the right | Product Owner | Academic Supervisor |

## Wiki-to-book handoff

Use the tables above to collect agreed design, research and evidence from their canonical pages. Chapter owners write a coherent academic narrative rather than copy raw Wiki discussion. Keep source references and scope/decision IDs. Write Chapters 1–3 progressively; Chapter 4 follows reviewed design slices; Chapters 5–6 use actual implementation and test evidence. The abstract, conclusion and final pagination are finalized after results are available. The Wiki may remain exploratory while a chapter contains only reviewed claims.

## Deliverable index

| Document | Owner role | Version / status | Link |
|---|---|---|---|
| Institute requirements / cover template | Product Owner | Supplied PDF; applicability to current year to confirm | Approved academic storage (TBD) |
| Proposal | Product Owner | TBD | TBD |
| Graduation book source | Product Owner | Not started / confirm | `academic/thesis/` (planned) |
| Chapter sources, figures and references | Chapter owners | TBD | `academic/thesis/` (planned) |
| Reports and slides | Scrum Master | TBD | `academic/reports/`, `academic/presentations/` (planned) |
| Submission snapshot | Product Owner | Pending supervisor approval | `academic/submissions/` (planned) |

## Review & defense

Link research evidence, diagrams, known limitations and claims used in the presentation. Format: claim / evidence / reviewer / limitation. No claims of implemented functionality or research success without evidence.

## Submission checklist

- [ ] Confirm academic year, project number, supervisor/assistant details, cover layout and current template applicability.
- [ ] Confirm corrected subsection numbering, page/sheet limit, Arabic summary placement and deadline with supervisor.
- [ ] Confirm chapter owners and independent reviewers; use a different person even when roles overlap.
- [ ] Include all required headings, front matter and back matter; regenerate figures/tables/TOC page numbers.
- [ ] Validate all citations, diagrams, results and academic claims against evidence.
- [ ] Apply A4, font, heading, spacing, binding and badge requirements.
- [ ] Obtain supervisor approval; prepare three printed copies and approved GitHub submission without disclosing private data.
- [ ] Deliver institute copies at least one week before the confirmed defense date.

## Related pages

[Team & Project Records](Home#06--team--governance) · [Supervisor Feedback](SUPERVISOR) · [Ownership Matrix](OWNERSHIP) · [Shift Core — Home](Home)


**Month-one scope:** complete the outline, responsibilities, source mapping and institutional requirements only; writing the full book is outside this Wiki deadline.

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |
