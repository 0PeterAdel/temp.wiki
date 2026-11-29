# Repository & Engineering Guide

> **Page ID:** `REPO` · **Type:** Working page · **Status:** Not Started / proposed scaffold · **Design version:** v0.1

| Responsibility | Role |
|---|---|
| Owner | BL — Backend Lead |
| Contributors | DO, FE, SEC |
| Reviewer | AI — AI Engineer & Research Lead |
| Actual assignment / review | TBD in Jira; confirm different people |

## How to complete this page

Write in English. Replace prompts with actual findings; keep unresolved questions visible. Use short paragraphs, tables and diagrams only when they improve understanding. Label evidence, assumptions and proposals separately.

## Repository layout

**Responsible role:** BL · **Reviewer:** AI. Confirm actual assignment in Jira.

**Required work:** Describe apps, services, shared contracts, domain packs, database, infrastructure, tests, docs and academic artifacts as a proposed layout until approved.

**Expected output / writing format:** Path / purpose / ownership / source.

**Working content:** _To be developed by the owner and contributors._

## Git & quality workflow

**Responsible role:** DO · **Reviewer:** AI. Confirm actual assignment in Jira.

**Required work:** Specify main-based short-lived branches, review and CI as the earlier proposed direction; confirm before adopting.

**Expected output / writing format:** Rule / rationale / enforcement / exceptions.

**Working content:** _To be developed by the owner and contributors._

## Documentation boundary

**Responsible role:** FE · **Reviewer:** AI. Confirm actual assignment in Jira.

**Required work:** Map canonical engineering specifications, ADRs, experiments and academic source files to their real repository locations.

**Expected output / writing format:** Artifact / canonical source / Wiki link policy.

**Working content:** _To be developed by the owner and contributors._

## Local development

**Responsible role:** SEC · **Reviewer:** AI. Confirm actual assignment in Jira.

**Required work:** Link actual setup commands only when verified.

**Expected output / writing format:** Prerequisite / command / expected result / reference.

**Working content:** _To be developed by the owner and contributors._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[Development](Home#04--development) · [Architecture Overview](ARCH) · [Open Questions](QUESTIONS) · [Decision Log](DECISIONS)

## Review record

| Version | Actual reviewer | Outcome | Changes / evidence |
|---|---|---|---|
| v0.1 | TBD | Not reviewed | TBD |

## Required final output

**Accountable:** BL · **Contributors:** DO, FE, SEC · **Review:** AI.

Engineering handbook, real monorepo layout, Git/PR/CI and documentation rules.

Acceptance: evidence-backed claims, clear unresolved items, consistency with affected pages, and independent review record.

## Planned real product repository (separate)

```text
cognitive-ai-runtime/
  apps/web/
  apps/api/
  services/runtime/
  packages/contracts/
  packages/shared/
  domain-packs/
  database/
  infra/
  tests/
  docs/{architecture,adr,api,research,diagrams}/
  academic/{proposal,thesis,reports,presentations,submissions}/
  scripts/
  .github/workflows/
  .github/CODEOWNERS
  .github/PULL_REQUEST_TEMPLATE.md
  README.md, CONTRIBUTING.md, SECURITY.md, GOVERNANCE.md
  .gitignore, .gitattributes, .editorconfig, .env.example
```

Candidate monorepo; create only needed directories. Main is permanent, short feature branches, reviewed PRs, CI and squash merges.
