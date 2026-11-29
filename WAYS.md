# Ways of Working & Templates

> **Page ID:** `WAYS` · **Type:** Working page · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | SM — Scrum Master |
| Contributors | PO, BE, UX |
| Reviewer | TL — Technical Lead / Software Architect |
| Actual assignment / review | TBD in Jira; confirm different people |

## How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

## Design rhythm

**Required work:** Start with purpose, examples and questions; limit active elements to realistic capacity.

**Expected output / writing format:** Weekly focus / active pages / review plan.

**Working content:** _To be developed by the owner and contributors._

## Research workflow

**Required work:** Discover question, assess impact, investigate with contributors, decide or keep open, update design.

**Expected output / writing format:** Origin / question / note / outcome / design update.

**Working content:** _To be developed by the owner and contributors._

## Review & decision

**Required work:** Review proportionally; record approval scope and evidence.

**Expected output / writing format:** Page / review criteria / reviewer / agreed scope.

**Working content:** _To be developed by the owner and contributors._

## Jira transition

**Required work:** Create or link Jira work only when scope and expected deliverable are clear, or when tracking an explicit research spike is useful.

**Expected output / writing format:** Work package / design link / acceptance criteria / Jira link.

**Working content:** _To be developed by the owner and contributors._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[Team & Ownership](OWNERSHIP) · [Shift Core — Home](Home)

## Page status and question impact

| Design status | Meaning |
|---|---|
| Not Started | Scaffold; no study yet |
| Exploring | Understanding and questions being developed |
| In Review | Proposed understanding ready for qualified review |
| Agreed | Reviewed design within recorded scope; not implemented |
| Needs Revision | New evidence or conflict warrants revision |

Questions: Blocking (only affected scope stops), Non-blocking (proceed with explicit assumption), Deferred (outside current scope). Record actual impact independently of design status. Research statuses and decision statuses belong in their respective records.

## Change rule

Stable IDs are independent of numbering. Rename a title without changing its ID; move a page by updating the parent links and architecture map; preserve a redirect or superseded note when merging or replacing. Run link validation after changes. Avoid manually duplicating index data; rebuild the ownership table from the page headers as needed.

## Review rule

Every material design slice needs a different-person reviewer. Consult affected component owners. Mark Agreed only when scope, expected output and open-blocker disposition are documented; revise later if evidence changes. No daily documentation ceremony is required.

## Templates

### T-COMP

**Component Page Template**

#### Metadata
Owner role / contributors / reviewer / status / reviewed scope / date.

#### Overview & vision
Why does it exist? What is the candidate model?

#### Responsibilities & boundaries
What is it responsible for, what is excluded, and who has authority?

#### Workflow
Input / behavior / output / next component; normal and failure example.

#### Elements
| Element / page | Owner | Contributors | Reviewer | Expected output |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

#### Expected outputs
Conceptual model, workflow, boundaries and element outputs.

#### Open questions
| Question ID | Impact | Classification | Research link |
|---|---|---|---|
| TBD | TBD | To triage | TBD |

#### Dependencies / research / decisions
Links and design impact.

#### Review criteria
Check coherent boundaries, examples, evidence, unresolved blockers and different-person review.

#### Jira design/research & implementation handoff
Link work package and design reference.

#### Design changes
Date / change / rationale / affected components.


### T-ELEM

**Element Page Template**

#### Metadata
Stable ID / parent component / owner role / contributors / reviewer / status.

#### Objective
What exactly should we understand or design?

#### Required work
1. Understand [specific concept].
2. Explore [specific problem or alternatives].
3. Define [behavior, boundaries and information].

#### Current understanding and example
Explain proposed model and normal/failure cases; distinguish assumptions.

#### Expected deliverables
Provide a tailored table or diagram, specify fields, and show a sample scenario.

#### Open questions
ID / question / affected scope / classification / research link.

#### Research & decisions
Links and effect on this element.

#### Review criteria
Objective addressed, outputs complete, boundaries coherent, evidence and uncertainty visible, different-person review.

#### Jira design/research & implementation handoff
Design link / work package / Jira link.

#### Design changes
Date / reason / affected pages.


### T-RQ

**Research Note Template**

#### Metadata
Research ID / originating question / research lead role / contributors / independent reviewer / status (Open, Researching, Concluded, Inconclusive).

#### Question & why it matters
One precise question, design decision affected, blocking scope if any.

#### What we know
Facts / assumptions / unknowns.

#### Investigation
| Alternative or source | Finding | Evidence link | Limitations |
|---|---|---|---|
| TBD | TBD | TBD | TBD |

Describe literature review or experiment method, protocol, controls and metrics as needed.

#### Findings
Separate observations, interpretation and limitations. Preserve negative findings.

#### Recommendation
Proposed direction or insufficient evidence; never mark an untested hypothesis proven.

#### Impact on design
Link originating element, affected decision and required design updates.

#### References & review
Source title, date, link, claim supported; reviewer and reviewed scope.


### T-DEC

**Decision Record Template**

#### Metadata
Decision ID / status (Open, Proposed, Agreed, Rejected, Superseded) / authority role / reviewers / date.

#### Context & decision question
What needs to be decided and why? Link originating question.

#### Options
| Option | Benefits | Risks / trade-offs | Evidence |
|---|---|---|---|
| TBD | TBD | TBD | TBD |

#### Decision & rationale
Record recommendation separately from approval; define scope, evidence and approval authority.

#### Consequences & revisit triggers
Affected component IDs / constraints / what would change the decision.

#### References
Research, design pages, approval record, and canonical engineering ADR (when applicable).


### T-MTG

**Meeting Note Template**

#### Meeting details
Date / purpose / participating roles / facilitator.

#### Insights
Concise notes, not transcript.

#### Open questions and decisions
Link canonical records; separate discussion from actual agreement.

#### Follow-up
| Action | Responsible role | Target date if agreed | Link |
|---|---|---|---|
| TBD | TBD | TBD | TBD |


### T-JIRA

**Work Package & Jira Template**

#### Work package
Stable ID / design page and agreed version / requirement IDs / owner role / expected deliverable / dependencies / exclusions.

#### Candidate Jira item
- **Type:** Epic / Story / Task / Subtask / Bug / Research spike (per configured project).
- **Summary:** action + outcome.
- **Description:** why, scope, links to design and decision.
- **Acceptance criteria:** observable behavior or research output, including negative case where relevant.
- **Dependencies:** linked work packages or issues.
- **Reviewer / test evidence:** different person, evidence expected.

#### Traceability
| Design / decision | Jira key | PR / code | Validation evidence |
|---|---|---|---|
| TBD | Not created | TBD | TBD |

Do not invent Jira keys or status. Jira remains canonical for assignee, priority, estimates, due date and delivery status.


### Design blocker template

ID / origin / question / blocked deliverable / impact / owner / contributors / reviewer / evidence required / research link / Jira dependency / decision / unblock criteria / resolution.

### Design review template

Version / actual independent reviewer / evidence / outcome (accept, changes required, deferred) / affected components / follow-up / date.

## Migration map

The previous Wiki baseline remains in Git history at commit `27dd45501c11529bff1d49d015809e73bef4ccfc`. Stable IDs are preserved as pages or sections.

| Original ID | Current destination |
|---|---|
| ACADEMIC | [ACADEMIC](ACADEMIC) |
| ANALYSIS | [ANALYSIS](ANALYSIS) |
| ANALYSIS-CONTEXT | [ANALYSIS#analysis-context](ANALYSIS#analysis-context) |
| ANALYSIS-INTENT | [ANALYSIS#analysis-intent](ANALYSIS#analysis-intent) |
| ANALYSIS-REQUIREMENTS | [ANALYSIS#analysis-requirements](ANALYSIS#analysis-requirements) |
| ANALYSIS-UNCERTAINTY | [ANALYSIS#analysis-uncertainty](ANALYSIS#analysis-uncertainty) |
| ARCH | [ARCH](ARCH) |
| ASK | [ASK](ASK) |
| ASK-APPROVAL | [ASK#ask-approval](ASK#ask-approval) |
| ASK-CLARIFY | [ASK#ask-clarify](ASK#ask-clarify) |
| ASK-DECISION | [ASK#ask-decision](ASK#ask-decision) |
| CROSS | [Home#cross-system-design](Home#cross-system-design) |
| DATA | [DATA](DATA) |
| DATA-CONSISTENCY | [DATA#data-consistency](DATA#data-consistency) |
| DATA-LIFECYCLE | [DATA#data-lifecycle](DATA#data-lifecycle) |
| DATA-MODEL | [DATA#data-model](DATA#data-model) |
| DEC-EXAMPLE | [DECISIONS#dec-example](DECISIONS#dec-example) |
| DECISIONS | [DECISIONS](DECISIONS) |
| DESIGN | [Home#02--system-design](Home#02--system-design) |
| DEVELOP | [Home#04--development](Home#04--development) |
| EXEC | [EXEC](EXEC) |
| EXEC-ADAPTERS | [EXEC-ADAPTERS](EXEC-ADAPTERS) |
| EXEC-ENV | [EXEC-ENV](EXEC-ENV) |
| EXEC-MODEL | [EXEC-MODEL](EXEC-MODEL) |
| EXEC-MONITOR | [EXEC#exec-monitor](EXEC#exec-monitor) |
| EXEC-OUTPUT | [EXEC#exec-output](EXEC#exec-output) |
| EXEC-STATE | [EXEC-STATE](EXEC-STATE) |
| EXEC-TOOLS | [EXEC#exec-tools](EXEC#exec-tools) |
| EXP | [EXP](EXP) |
| EXP-MODEL | [EXP#exp-model](EXP#exp-model) |
| EXP-PROMOTION | [EXP#exp-promotion](EXP#exp-promotion) |
| EXP-REUSE | [EXP#exp-reuse](EXP#exp-reuse) |
| EXP-TRUST | [EXP-TRUST](EXP-TRUST) |
| GATE | [GATE](GATE) |
| GATE-AUTHORITY | [GATE#gate-authority](GATE#gate-authority) |
| GATE-CRITERIA | [GATE#gate-criteria](GATE#gate-criteria) |
| GATE-OUTCOMES | [GATE#gate-outcomes](GATE#gate-outcomes) |
| Home | [Home](Home) |
| INFRA | [INFRA](INFRA) |
| INFRA-DELIVERY | [INFRA#infra-delivery](INFRA#infra-delivery) |
| INFRA-OPERATIONS | [INFRA#infra-operations](INFRA#infra-operations) |
| INFRA-TOPOLOGY | [INFRA#infra-topology](INFRA#infra-topology) |
| JIRA | [ROADMAP#jira-work-items](ROADMAP#jira-work-items) |
| LAYERS | [Home#runtime-layers](Home#runtime-layers) |
| LIBRARY | [LIBRARY](LIBRARY) |
| MEETINGS | [MEETINGS](MEETINGS) |
| MEMBERS | [OWNERSHIP#team-members](OWNERSHIP#team-members) |
| ORG | [OWNERSHIP](OWNERSHIP) |
| OVERVIEW | [OVERVIEW](OVERVIEW) |
| OWNERSHIP | [OWNERSHIP](OWNERSHIP) |
| PKM | [PKM](PKM) |
| PKM-KNOWLEDGE | [PKM#pkm-knowledge](PKM#pkm-knowledge) |
| PKM-MEMORY | [PKM#pkm-memory](PKM#pkm-memory) |
| PKM-POLICY | [PKM#pkm-policy](PKM#pkm-policy) |
| PKM-RETRIEVAL | [PKM-RETRIEVAL](PKM-RETRIEVAL) |
| PLAN | [PLAN](PLAN) |
| PLAN-DECOMPOSITION | [PLAN-DECOMPOSITION](PLAN-DECOMPOSITION) |
| PLAN-DEPENDENCIES | [PLAN#plan-dependencies](PLAN#plan-dependencies) |
| PLAN-RESOURCES | [PLAN#plan-resources](PLAN#plan-resources) |
| PLAN-VALIDATION | [PLAN#plan-validation](PLAN#plan-validation) |
| PREP | [PREP](PREP) |
| PREP-PERMISSIONS | [PREP#prep-permissions](PREP#prep-permissions) |
| PREP-PRECONDITIONS | [PREP#prep-preconditions](PREP#prep-preconditions) |
| PREP-READINESS | [PREP#prep-readiness](PREP#prep-readiness) |
| PREP-RESOURCES | [PREP#prep-resources](PREP#prep-resources) |
| PROJECT | [Home#01--project](Home#01--project) |
| QUESTIONS | [QUESTIONS](QUESTIONS) |
| RECOVERY | [RECOVERY](RECOVERY) |
| RECOVERY-DIAGNOSIS | [RECOVERY#recovery-diagnosis](RECOVERY#recovery-diagnosis) |
| RECOVERY-ESCALATION | [RECOVERY#recovery-escalation](RECOVERY#recovery-escalation) |
| RECOVERY-LIMITS | [RECOVERY#recovery-limits](RECOVERY#recovery-limits) |
| RECOVERY-STRATEGY | [RECOVERY#recovery-strategy](RECOVERY#recovery-strategy) |
| REPO | [REPO](REPO) |
| RESEARCH | [Home#03--research--decisions](Home#03--research--decisions) |
| RESEVAL | [RESEVAL](RESEVAL) |
| RESULTS | [RESULTS](RESULTS) |
| ROADMAP | [ROADMAP](ROADMAP) |
| ROLES | [OWNERSHIP#roles-and-responsibilities](OWNERSHIP#roles-and-responsibilities) |
| RQ-EXEC-001 | [LIBRARY#rq-exec-001](LIBRARY#rq-exec-001) |
| SCOPE | [SCOPE](SCOPE) |
| SHARED | [Home#shared-components](Home#shared-components) |
| STACK | [STACK](STACK) |
| SUPERVISOR | [SUPERVISOR](SUPERVISOR) |
| T-COMP | [WAYS#t-comp](WAYS#t-comp) |
| T-DEC | [WAYS#t-dec](WAYS#t-dec) |
| T-ELEM | [WAYS#t-elem](WAYS#t-elem) |
| T-JIRA | [WAYS#t-jira](WAYS#t-jira) |
| T-MTG | [WAYS#t-mtg](WAYS#t-mtg) |
| T-RQ | [WAYS#t-rq](WAYS#t-rq) |
| TASK | [TASK](TASK) |
| TASK-CONTEXT | [TASK#task-context](TASK#task-context) |
| TASK-IDENTITY | [TASK#task-identity](TASK#task-identity) |
| TASK-INPUT | [TASK#task-input](TASK#task-input) |
| TASK-INTERACTION | [TASK#task-interaction](TASK#task-interaction) |
| TEAM | [Home#06--team--governance](Home#06--team--governance) |
| TEAMSTRUCT | [OWNERSHIP#team-structure](OWNERSHIP#team-structure) |
| TECHARCH | [TECHARCH](TECHARCH) |
| TEMPLATES | [WAYS#templates](WAYS#templates) |
| TEST | [Home#05--testing--evaluation](Home#05--testing--evaluation) |
| TESTSTRAT | [TESTSTRAT](TESTSTRAT) |
| TRUST | [TRUST](TRUST) |
| TRUST-IDENTITY | [TRUST#trust-identity](TRUST#trust-identity) |
| TRUST-ISOLATION | [TRUST#trust-isolation](TRUST#trust-isolation) |
| TRUST-THREATS | [TRUST#trust-threats](TRUST#trust-threats) |
| USECASES | [USECASES](USECASES) |
| UXD | [UXD](UXD) |
| UXD-FRONTEND | [UXD#uxd-frontend](UXD#uxd-frontend) |
| UXD-INTERACTIONS | [UXD#uxd-interactions](UXD#uxd-interactions) |
| UXD-JOURNEYS | [UXD#uxd-journeys](UXD#uxd-journeys) |
| VERIFY | [VERIFY](VERIFY) |
| VERIFY-CHECKS | [VERIFY-CHECKS](VERIFY-CHECKS) |
| VERIFY-CRITERIA | [VERIFY#verify-criteria](VERIFY#verify-criteria) |
| VERIFY-EVIDENCE | [VERIFY#verify-evidence](VERIFY#verify-evidence) |
| VERIFY-RESULTS | [VERIFY#verify-results](VERIFY#verify-results) |
| VISION | [VISION](VISION) |
| WAYS | [WAYS](WAYS) |
| WORKFLOW | [WORKFLOW](WORKFLOW) |

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |
