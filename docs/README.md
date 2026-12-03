# OctoAcme Project Management Docs

A guide to OctoAcme's project management approach and the process documents that support it.

## Process overview

OctoAcme manages projects through a consistent lifecycle: initiation, planning, execution, release, and retrospective. Initiation establishes the business need, success metrics, stakeholders, timeline, and initial risks in a Project One-pager. Approved work then moves into planning, where teams create a prioritized backlog, define acceptance criteria and the Definition of Done, estimate capacity, identify dependencies, and produce a release and milestone plan.

Delivery is coordinated through a GitHub Projects-style board with Backlog, Ready, In Progress, In Review, QA, and Done states. Teams operate with daily standups, regular delivery syncs, sprint or milestone demos, and weekly PM–Product Manager alignment. The Project Manager owns schedules, risks, dependencies, and stakeholder communication; the Product Manager defines outcomes and priorities; Developers implement and review work; QA validates quality; and stakeholders provide input and approvals. Clear ownership, transparent project artifacts, and documented escalation paths help surface blockers at the team, leadership, or sponsor level.

Communication emphasizes concise, regular, and centralized updates. Weekly status reports cover progress, upcoming work, risks and blockers, and decisions needed, while a shared project README or release document serves as the source of truth. Risks are maintained with an owner, impact, likelihood, mitigation, and status, and are reviewed continuously rather than only during planning. Retrospectives after sprints, releases, milestones, or incidents convert lessons into tracked action items with owners, due dates, and success criteria.

Quality assurance begins in planning and continues throughout delivery. Backlog items require acceptance criteria, and work is developed through small pull requests that include issue links and criteria, pass automated tests and linting, receive the required approval, and follow documented branch conventions. Unit, integration, end-to-end smoke, security, and manual acceptance testing are applied according to risk and need. Release processes add CI and security checks, release notes, rollback plans, staging smoke tests, production verification, and stakeholder announcements, while ongoing retrospectives promote iterative improvements.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md) — principles, roles, key artifacts, lifecycle, and communication cadence.
- [Project Initiation Guide](octoacme-project-initiation.md) — validate and authorize work, align stakeholders, and establish initial deliverables and decision gates.
- [Project Planning](octoacme-project-planning.md) — turn approved initiatives into an actionable backlog, estimates, milestones, and delivery plan.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — team rhythm, project-board and PR workflows, quality practices, reporting, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — maintain the risk register, communicate status, and follow escalation paths.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — release requirements, deployment checks, rollback and incident response, and release notes.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — run retrospectives and track measurable improvement actions.
- [Roles and Personas](octoacme-roles-and-personas.md) — responsibilities, goals, and communication patterns for core project roles.

Keep this index current when documents are added, removed, or renamed.
