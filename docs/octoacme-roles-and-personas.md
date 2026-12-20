# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## Release/Deployment Managers

### Role Summary
Release/Deployment Managers own release readiness and coordinate the safe delivery of approved changes to production.

### Responsibilities
- Define and maintain deployment and rollback procedures
- Coordinate deployment windows, releases, and environment readiness
- Confirm that acceptance criteria, CI, security checks, and smoke tests are complete
- Track release status and communicate issues during deployment
- Partner with on-call and support teams on operational readiness

### Goals
- Deliver releases with minimal risk and disruption
- Maintain clear rollback and mitigation plans
- Improve release predictability and observability

### Typical Communication
- Pre-release readiness reviews with Project Managers, Developers, QA, and Security
- Deployment coordination with Operations/Support and affected stakeholders
- Release summaries and post-deployment verification reports

### Key Interactions
- Developers provide deployable builds and remediation support.
- QA confirms test completion and product acceptance.
- Project Managers track readiness, scheduling, and stakeholder communication.
- Security reviews mitigations and release controls.
- Operations/Support prepare for support and incident handling.

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate predictable team delivery, remove impediments, and help the team improve its ways of working.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Remove or escalate delivery blockers and team dependencies
- Promote adherence to the backlog and Definition of Done
- Coach teams on sustainable delivery practices
- Surface capacity, throughput, and impediment trends

### Goals
- Improve team focus and flow
- Reduce avoidable delays and recurring blockers
- Create a psychologically safe environment for feedback and improvement

### Typical Communication
- Regular delivery ceremonies with Developers and QA
- Capacity and impediment discussions with Project Managers
- Retrospective action tracking with Product Managers and team leads

### Key Interactions
- Developers and QA identify blockers and delivery constraints.
- Project Managers coordinate cross-team risks, dependencies, and escalations.
- Product Managers clarify priorities and protect the agreed backlog.
- The team owns improvement actions and reports progress in delivery reviews.

---

## QA Leads

### Role Summary
QA Leads define and coordinate the quality strategy used to verify that solutions meet functional and non-functional expectations.

### Responsibilities
- Define test scope, coverage, quality gates, and acceptance validation
- Coordinate unit, integration, end-to-end, accessibility, and manual test activities
- Assess test evidence and communicate product readiness
- Help teams build testability and defect-prevention practices into delivery
- Track defects and participate in release readiness decisions

### Goals
- Prevent defects from reaching production
- Increase confidence in releases and acceptance decisions
- Improve test coverage and feedback speed

### Typical Communication
- Test planning with Product Managers and Developers
- Daily defect and readiness updates
- Release quality reports for Project Managers and Release/Deployment Managers

### Key Interactions
- Developers implement testable features and automated tests.
- Product Managers clarify acceptance criteria and customer priorities.
- Project Managers track quality risks and release dependencies.
- UX/Design Leads provide accessibility and usability expectations.
- Security Leads provide security test requirements and findings.

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent customer and usability needs throughout discovery, delivery, and validation.

### Responsibilities
- Lead user research, experience mapping, interaction design, and accessibility review
- Define and maintain design expectations and reusable patterns
- Translate customer needs into testable design requirements
- Validate implementations and improve usability based on evidence
- Coordinate design decisions and trade-offs with delivery stakeholders

### Goals
- Improve usability, accessibility, and customer satisfaction
- Create consistent experiences across product capabilities
- Reduce rework caused by late discovery of experience requirements

### Typical Communication
- Discovery sessions and design reviews with Product Managers
- Implementation collaboration and critique with Developers
- Usability and acceptance reviews with QA and stakeholders

### Key Interactions
- Product Managers align experience outcomes with product goals and priorities.
- Developers implement designs and raise feasibility constraints.
- QA Leads validate usability and accessibility acceptance criteria.
- Data/Analytics Leads measure experience outcomes and inform iteration.
- Project Managers include design dependencies and reviews in the delivery plan.

---

## Security Leads

### Role Summary
Security Leads provide security expertise and ensure risks are identified, prioritized, and addressed throughout the project lifecycle.

### Responsibilities
- Define security requirements and review threats for designs and integrations
- Coordinate security testing, remediation, and exception handling
- Guide secure implementation and operational security practices
- Advise on security incidents and release controls
- Escalate unresolved critical risks to appropriate leaders

### Goals
- Reduce the likelihood and impact of security vulnerabilities
- Embed security decisions early in planning and design
- Maintain auditable remediation and release practices

### Typical Communication
- Threat modeling and design reviews
- Security findings and remediation tracking
- Release readiness coordination with Project Managers and Release/Deployment Managers

### Key Interactions
- Developers implement mitigations and provide technical evidence.
- QA Leads incorporate security test expectations into quality gates.
- Project Managers track security risks, decisions, and dependencies.
- Release/Deployment Managers enforce required security checks before deployment.
- Operations/Support Leads coordinate response for security incidents and operational risks.

---

## Operations/Support Leads

### Role Summary
Operations/Support Leads ensure new capabilities are supportable, observable, and prepared for production use.

### Responsibilities
- Define operational readiness, monitoring, support, and escalation requirements
- Prepare runbooks, support processes, training, and known-issue guidance
- Coordinate support readiness and incident response across releases
- Provide production feedback and recurring issue themes to delivery teams
- Track operational risks and supportability gaps

### Goals
- Improve service reliability and support response
- Reduce unplanned work and time to restore service
- Make product teams aware of operational and customer-impact trends

### Typical Communication
- Operational readiness reviews before release
- Incident and escalation coordination
- Post-release feedback and support trend reviews

### Key Interactions
- Project Managers incorporate operational milestones and dependencies.
- Release/Deployment Managers coordinate deployment, rollback, and verification.
- Developers add observability, diagnostics, and remediation support.
- Product Managers and Data/Analytics Leads prioritize recurring customer-impact issues.
- Security Leads support incident response and risk escalation.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads ensure teams define measurable outcomes, collect trustworthy evidence, and use it to improve decisions.

### Responsibilities
- Define success metrics and instrumentation requirements
- Design and validate measurement approaches and dashboards
- Analyze customer and delivery outcomes
- Communicate findings, limitations, and data quality concerns
- Help teams prioritize experiments and iterations from evidence

### Goals
- Improve outcome measurement and decision quality
- Identify adoption, usability, reliability, and customer-impact trends
- Reduce assumption-driven prioritization

### Typical Communication
- Metrics and instrumentation planning with Product Managers
- Analytics reviews with Project Managers and delivery teams
- Outcome readouts for stakeholders and retrospectives

### Key Interactions
- Product Managers translate findings into roadmap and backlog decisions.
- Developers implement and validate instrumentation.
- UX/Design Leads use evidence to refine customer experiences.
- Project Managers track measurement dependencies and milestone verification.
- QA Leads validate that analytics and reporting meet agreed quality requirements.

---

## Using specialist personas

Roles may be assigned to one person, shared across team members, or fulfilled by specialists depending on project size and organizational structure. The same person may hold multiple role responsibilities. When responsibilities are shared or combined, the team should make clear who owns each deliverable, decision, and escalation.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

