# Contributing to Migration-to-GitHub

Thanks for your interest in improving this repository. The goal of this project is to provide clear, reusable assets (questionnaires, checklists, templates, and optional automation) that accelerate assessments and migrations from other DevOps platforms to GitHub.

---
## Ways to Contribute
- **Improve the assessment questionnaire**: Add/adjust tabs, fields, data validation, or formulas.
- **Add migration templates**: Sample GitHub Actions workflows, CODEOWNERS examples, governance policy templates.
- **Provide scripts/automation**: PowerShell / Python utilities for repo inventory, permission mapping, or bulk migration tasks.
- **Enhance documentation**: Clarify steps, add diagrams, decision matrices, or FAQs.
- **Report issues**: Gaps, ambiguity, inaccuracies, or suggestions for new sections.

---
## Before You Start
1. Review the existing `README.md` (especially the "High-Level Migration Assessment Steps" section) to avoid duplicating content.
2. Search open issues to see if your idea already exists.
3. For larger changes (new tab, automation framework, major restructuring), open a **GitHub Issue** first to discuss scope.

---
## Repo Structure Guidelines
| Asset Type | Location | Notes |
|------------|----------|-------|
| Assessment questionnaire templates | Root (`Assessment_Questionnaire_*.xlsx`) | Follow naming/versioning rules below |
| Documentation (overview/how-to) | `README.md` | High-level narrative only |
| Contributor guidance | `CONTRIBUTING.md` | This file |
| Future scripts / tooling | `scripts/` (create if needed) | Keep idempotent; include usage header |
| Workflow templates | `workflows-templates/` | Provide README per template |

---
## Questionnaire Versioning & Naming
Use this convention for customized copies:
```
Assessment_Questionnaire_<CustomerName>_ver<MAJOR>.<MINOR>_<YYYYMMDD>.xlsx
```
Examples:
```
Assessment_Questionnaire_Contoso_ver1.0_20250922.xlsx
Assessment_Questionnaire_Fabrikam_ver1.1_20251003.xlsx
```
Rules:
- Increment **minor** for additive, backward-compatible fields.
- Increment **major** when removing/renaming columns, tabs, or semantics.
- Date reflects the file creation (or revision) date in UTC (YYYYMMDD).
- Avoid spaces in filenames.

---
## Excel Template Change Guidelines
When modifying `Assessment_Questionnaire_Contoso_Sample.xlsx`:
1. Do NOT remove existing columns without justification.
2. Add new columns to the right side of logical groups; avoid reordering existing columns to prevent breaking comparisons.
3. If adding formulas, document their intent in a cell comment.
4. Use data validation (lists) where possible for consistency.
5. Update the "Change Log" tab (create one if missing) with: Date, Author, Version, Summary.

If a structural change is breaking (e.g., renamed mandatory column), bump the major version and update examples in `README.md` if referenced.

---
## Documentation Style
- Keep headings concise; use sentence case (e.g., `## High-Level Migration Assessment Steps`).
- Use ordered lists for sequential processes; unordered lists for options.
- Prefer active voice and imperative mood ("Define objectives", not "Objectives should be defined").
- Wrap filenames and paths in backticks.
- Keep line length reasonably short (~120 chars) for diff readability.

---
## Commit Message Convention
Use a simple, conventional prefix so history is skimmable:
```
<type>: <short summary>
```
Types:
- `docs` (README, CONTRIBUTING, commentary)
- `questionnaire` (Excel template or related assets)
- `scripts` (new or updated automation)
- `templates` (workflow or policy templates)
- `chore` (non-functional, housekeeping)
- `ci` (automation/config for repository maintenance)

Examples:
```
docs: add governance section to high-level steps
templates: add reusable actions workflow for code scanning
questionnaire: add infrastructure inventory tab (minor)
```

Include additional context in the body when necessary (what & why, not how). Reference issue IDs if applicable (e.g., `Relates to #12`).

---
## Branching & Pull Requests
- Fork or create a feature branch from `main` (e.g., `feature/add-risk-tab`).
- Keep PRs focused and reasonably small (< ~400 lines diff where possible).
- Ensure README references remain accurate if you move or rename assets.
- Link related issues in the PR description.

### PR Checklist
Before marking ready for review:
- [ ] Updated or added documentation where needed
- [ ] Version bumped (if questionnaire breaking change)
- [ ] Filenames follow naming convention
- [ ] No trailing spaces or obvious formatting inconsistencies
- [ ] Excel changes tested to open cleanly (no broken formulas / refs)

---
## Issue Reporting
When opening an issue, include (where applicable):
- Context / scenario
- Expected vs actual behavior
- Impact (e.g., confusion, migration blocker)
- Suggested resolution (if known)
- Version of any related questionnaire file

---
## Security & Sensitive Data
Do not include proprietary customer data in PRs or issues. If you discover a security-related concern (e.g., recommending an insecure practice), open an issue labeled `security` with minimal detail and request maintainer review.

(No private vulnerability disclosure workflow is defined yet; if one becomes necessary we will add `SECURITY.md`.)

---
## Adding Automation Scripts
If you add a script (e.g., PowerShell inventory exporter), include a header comment with:
```
# Script: <name>
# Purpose: <short description>
# Usage: <example invocation>
# Requirements: <dependencies>
# Notes: <assumptions / limitations>
```
Ensure scripts:
- Fail fast on errors (set strict modes where applicable)
- Produce machine-consumable output (JSON/CSV) where relevant
- Avoid hard-coded credentials or tenant-specific values

---
## Workflow / Policy Templates
When adding GitHub Actions or policy artifacts:
- Provide a short accompanying README explaining triggers, secrets, and customization knobs.
- Keep reusable values parameterized via `inputs` or env variables.
- Use least privilege for tokens.

---
## License
By contributing, you agree that your contributions will be licensed under the terms of the repository's `LICENSE` file.

---
## Questions
Open an issue with the `question` label if anything is unclear or you want feedback before investing significant effort.

Thanks again for helping improve migration readiness for everyone!
