# Repository & Engineering Guide


**Owner:** Sasa · **Reviewer:** Peter

## Repository layout

**Responsible role:** BL · **Reviewer:** AI. Confirm actual assignment in Jira.

**Do this:** Describe apps, services, shared contracts, domain packs, database, infrastructure, tests, docs and academic artifacts as a proposed layout until approved.

**Submit:** Path / purpose / ownership / source.

**Result:** _Not submitted yet._

## Git & quality workflow

**Responsible role:** DO · **Reviewer:** AI. Confirm actual assignment in Jira.

**Do this:** Specify main-based short-lived branches, review and CI as the earlier proposed direction; confirm before adopting.

**Submit:** Rule / rationale / enforcement / exceptions.

**Result:** _Not submitted yet._

## Documentation boundary

**Responsible role:** FE · **Reviewer:** AI. Confirm actual assignment in Jira.

**Do this:** Map canonical engineering specifications, ADRs, experiments and academic source files to their real repository locations.

**Submit:** Artifact / canonical source / Wiki link policy.

**Result:** _Not submitted yet._

## Local development

**Responsible role:** SEC · **Reviewer:** AI. Confirm actual assignment in Jira.

**Do this:** Link actual setup commands only when verified.

**Submit:** Prerequisite / command / expected result / reference.

**Result:** _Not submitted yet._

## Review checklist

- [ ] All required outputs above are present or explicitly marked not applicable with a reason.
- [ ] Claims are supported; proposed material and unknowns are marked.
- [ ] A different person reviews the page, including relevant domain specialists if needed.
- [ ] Links to impacted design, research and decisions are current.

## Related pages

[Development](Home) · [Architecture Overview](ARCH) · [Open Questions](QUESTIONS) · [Decision Log](DECISIONS)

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
