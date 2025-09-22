# Migration-to-Github
All documents and data required to migrate from a 3rd‑party DevOps tool to GitHub.

## High-Level Migration Assessment Steps
Use the sample assessment questionnaire (`Assessment_Questionnaire_Contoso_Sample.xlsx`) to capture the detailed data points that underpin each phase below. These steps provide a structured flow from discovery through pilot execution.

1. Scope & Objectives Alignment
	- Define business drivers (cost, consolidation, innovation, security, compliance).
	- Identify sponsoring stakeholders and required timeline.
	- Establish success criteria & KPIs (e.g., % repos migrated, pipeline parity, lead time improvements).
2. Current State Inventory
	- Enumerate source code repositories, projects/collections, branches, sizes, activity level, and archival candidates.
	- Catalog build/release pipelines, task/job templates, deployment targets, environments.
	- Inventory package feeds, artifacts, container registries, dependency caches.
	- List work item types/boards, workflows, custom fields, queries, reports.
3. Compliance, Security & Governance Review
	- Assess current security controls: branch policies, secrets handling, code scanning, dependency management.
	- Identify regulatory requirements (SOX, HIPAA, PCI, FedRAMP, GDPR, etc.).
	- Map required governance policies (repository naming, default branch strategy, required reviews, CODEOWNERS, protected branches).
4. Organizational & Identity Mapping
	- Collect user/group lists, access levels, service accounts.
	- Plan identity provider integration (e.g., Entra ID/SSO) and team/org structure in GitHub (Enterprise > Organizations > Teams).
	- Define role mapping & least-privilege model.
5. Tooling & Integration Analysis
	- Document extensions, web hooks, service connections, marketplace add-ons, and custom scripts.
	- Determine replacement or migration paths (e.g., GitHub Apps, Actions, internal developer platform components).
6. Pipeline & Automation Translation
	- Classify pipelines (build, test, package, deploy, infra, compliance) and prioritize by complexity & criticality.
	- Identify reusable workflows & create GitHub Actions starter templates.
	- Capture required secrets, environment protections, deployment strategies (blue/green, canary, feature flags).
7. Data & Artifact Migration Strategy
	- Define approach for repo migration (incremental vs. big-bang; history depth; large binaries handling via Git LFS or artifact repos).
	- Plan migration of boards/work items (mapping types/states/fields, preserving links, attachments, discussions where feasible).
	- Determine artifact/package migration (npm, NuGet, Maven, Containers) and retention policies.
8. Quality, Testing & Observability Alignment
	- Map existing test suites, coverage tooling, quality gates.
	- Plan integration of code scanning (CodeQL), secret scanning, Dependabot alerts & updates.
	- Define logging/metrics/tracing adaptations if pipelines or runtime platforms shift.
9. Risk Assessment & Mitigations
	- Identify technical, scheduling, compliance, and adoption risks.
	- Propose mitigations (sandbox trials, training, phased cutovers, rollback strategy, comms plan).
10. Effort Estimation & Wave Planning
	 - Size migration tasks (T-shirt sizes or story points) per repo/pipeline/work item domain.
	 - Group into logical migration waves (pilot, core services, long tail, decommissioning).
11. Pilot Execution Plan
	 - Select representative pilot set (1–3 repos + at least one pipeline + a slice of work items).
	 - Define success exit criteria (functional parity, performance, developer satisfaction, security posture).
12. Adoption, Enablement & Change Management
	 - Create training path (foundations, secure development, Actions authoring, governance).
	 - Define communication cadence & feedback loops.
	 - Plan documentation & internal templates (repo template, workflow templates, CODEOWNERS, SECURITY.md, contributing guidelines).
13. Decommissioning & Post-Migration Validation
	 - Verify migrated assets, disable writes on legacy system, archive or export residual data.
	 - Monitor KPIs; tune governance policies and automation.
	 - Formalize hand-off & runbook updates.

### How to Use the Questionnaire
Open the sample file: [Sample Assessment Questionnaire](./Assessment_Questionnaire_Contoso_Sample.xlsx)

Recommended usage:
1. Create a copy per customer/organization (`Assessment_Questionnaire_Customer(X)_verX.Y_YYYYMMDD.xlsx`).
2. Complete discovery interviews using the tabs/sections aligned to the steps above.
3. Derive a migration roadmap & wave plan from the populated data.
4. Feed outputs into GitHub Enterprise setup tasks, repo preparation scripts, and workflow template creation.

### Customization Notes
- Tailor compliance section depth based on regulated industry profile.
- If using monorepos, expand repo strategy to include subtree split or partial clone approaches.
- Large binary or build artifact concerns may warrant evaluating GitHub Packages, Actions cache sizing, or external artifact repositories.

---
Feel free to propose improvements via Pull Request (additions to questionnaire tabs, automation scripts, or workflow templates).
