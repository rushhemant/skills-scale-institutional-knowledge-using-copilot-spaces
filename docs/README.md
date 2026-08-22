# OctoAcme Project Management Processes

## Overview
OctoAcme runs projects through a lightweight, staged lifecycle that moves work from initiation through planning, execution, release, and retrospective. Projects begin with a Project One-pager to capture the problem, goal, success metrics, stakeholders, and a high-level timeline; a clear decision gate ensures work only moves into planning when success criteria and stakeholder alignment are confirmed. Planning converts approved initiatives into a prioritized, estimated backlog with acceptance criteria and a Definition of Done.

## Key Workflows & Quality Assurance
Day-to-day delivery uses a project board (Backlog → Ready → In Progress → In Review → QA → Done) and a pull request workflow that favors small, focused changes (aiming for ≤400 lines), linked issues, and CI checks (tests and linting) before review. PRs should include acceptance criteria and require at least one approval. QA practices include unit and integration tests, smoke tests for critical flows, CI security scans, and manual QA when acceptance criteria require it. Release checklists cover staging verification, rollback/mitigation plans, release notes, and post-deploy verifications.

## Roles & Communication
Roles are explicit: Product Managers (define outcomes, prioritize the backlog), Project Managers (coordinate delivery, schedule, risks, and communications), Developers (implement and test features), QA/Testing (validate acceptance criteria), and Stakeholders (provide inputs and approvals). Communication cadence includes daily standups for progress and blockers, weekly PM+PdM syncs, regular delivery demos or weekly delivery syncs, and monthly stakeholder updates. Risks are tracked in a Risk Register and escalated along a clear path from team-level triage up to sponsor-level when needed.

## Documentation Hub
This folder contains the detailed process documents for each phase and topic:

- Project Management Overview: docs/octoacme-project-management-overview.md
- Project Initiation Guide: docs/octoacme-project-initiation.md
- Project Planning: docs/octoacme-project-planning.md
- Execution & Tracking: docs/octoacme-execution-and-tracking.md
- Release & Deployment: docs/octoacme-release-and-deployment.md
- Risk Management & Communication: docs/octoacme-risks-and-communication.md
- Retrospective & Continuous Improvement: docs/octoacme-retrospective-and-continuous-improvement.md
- Roles & Personas: docs/octoacme-roles-and-personas.md

## Quick Start
Start with the Project Management Overview, then follow phase-specific docs for initiation, planning, execution, release, and retrospectives. To propose updates to these process docs, use the issue template at .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml.
