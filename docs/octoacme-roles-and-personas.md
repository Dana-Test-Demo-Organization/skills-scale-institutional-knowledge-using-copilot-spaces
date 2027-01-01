# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

These personas describe accountabilities, not staffing requirements. One person may cover multiple roles, but each accountability must have an explicit owner. Project Managers (PM) coordinate delivery, Product Managers (PdM) prioritize the product, and Developers own implementation and testing. Stakeholders must agree on and document who has release-approval and risk-acceptance authority for each project; these personas do not grant that authority implicitly.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Technical Lead / Architect

### Role Summary
The Technical Lead / Architect guides technical design and architecture and makes technical decisions with the delivery team.

### Responsibilities
- Document architecture decisions, technical dependencies, and risks
- Review designs and implementation approaches with Developers
- Provide feasibility and trade-off information to the PdM and share dependencies and risks with the PM

### Goals
- Support a maintainable design that meets project needs
- Surface technical constraints early

### Typical Communication
- Design reviews and architecture decision records
- Technical risk and dependency updates in delivery syncs

---

## QA / Test Lead

### Role Summary
The QA / Test Lead coordinates the test strategy and communicates quality status while Developers remain responsible for implementation and testing.

### Responsibilities
- Define the test approach, including regression and release smoke tests
- Work with the PdM to clarify acceptance criteria and verify them through testing
- Triage defects with Developers and report test progress and quality risks to the PM

### Goals
- Make quality and release readiness visible
- Detect defects and regressions early

### Typical Communication
- Test plans and defect reports
- Quality updates in delivery syncs and release preparation

---

## UX / UI Designer

### Role Summary
The UX / UI Designer researches user needs and designs usable, accessible experiences.

### Responsibilities
- Validate user needs and design decisions with the PdM
- Provide designs and usability and accessibility guidance to Developers, and review implementation feasibility with them
- Coordinate design milestones and handoffs with the PM

### Goals
- Make workflows usable and accessible
- Reduce uncertainty before implementation

### Typical Communication
- Research findings, design reviews, and prototypes
- Design handoffs and milestone updates

---

## DevOps / Release Lead

### Role Summary
The DevOps / Release Lead coordinates technical release readiness, deployment, monitoring, and rollback preparation.

### Responsibilities
- Maintain deployment pipelines and monitoring and prepare rollback or mitigation plans
- Work with Developers on deployment readiness, smoke tests, and post-deploy verification
- Coordinate deployment windows and announcements with the PM and share user impacts and known issues with the PdM

### Goals
- Make releases repeatable and observable
- Reduce deployment risk and restore service when needed

### Typical Communication
- Release checklists, deployment plans, and monitoring updates
- Incident and rollback updates to on-call and stakeholders

---

## Security / Compliance Lead

### Role Summary
The Security / Compliance Lead identifies security and compliance requirements and tracks related risks and remediation.

### Responsibilities
- Assess security and compliance risks and track findings and mitigations
- Work with Developers on remediation and security scanning
- Provide risk and remediation input to the PdM for prioritization and report risks and escalation needs to the PM
- Follow the security incident runbook and notify Security on-call for security incidents

### Goals
- Surface security and compliance concerns early
- Ensure findings and mitigations have clear owners

### Typical Communication
- Security findings and risk register updates
- Remediation reviews and security incident communications

---

## Project Sponsor / Business Owner

### Role Summary
The Project Sponsor / Business Owner supports the project with business direction, resources, and decisions on escalated business issues.

### Responsibilities
- Help secure resources and resolve business-impacting escalations raised by the PM
- Align business goals and trade-offs with the PdM, who prioritizes the product backlog
- Consider constraints and options presented by Developers when making business decisions

### Goals
- Keep the project aligned with business outcomes
- Resolve escalations and resource constraints promptly

### Typical Communication
- Stakeholder briefings and decision reviews
- Escalation and resource discussions with the PM and PdM

---

## Customer Support / Success Representative

### Role Summary
The Customer Support / Success Representative prepares support for releases and brings customer feedback and adoption insights to the team.

### Responsibilities
- Prepare support guidance and communicate known issues to support teams
- Share customer feedback and adoption trends with the PdM for product prioritization
- Work with Developers to investigate customer issues and coordinate release communications with the PM

### Goals
- Prepare support teams for customer impacts
- Bring customer experience into product decisions

### Typical Communication
- Support handoffs, release notes, and known-issue updates
- Customer feedback summaries and issue triage

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

