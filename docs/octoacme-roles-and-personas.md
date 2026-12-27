# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A persona describes work and accountability, not necessarily a separate job title; one person may cover multiple personas when appropriate.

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

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts clarify stakeholder needs and turn them into validated, traceable requirements and backlog items.

### Responsibilities
- Elicit and document functional and non-functional requirements
- Validate assumptions, constraints, and business rules with stakeholders
- Maintain traceability from needs through acceptance criteria and delivery
- Identify requirement gaps, ambiguity, and dependencies

### Goals
- Give the team a shared, testable understanding of the problem
- Reduce rework caused by unclear or changing requirements

### Typical Communication
- Discovery and requirements workshops
- User stories, acceptance criteria, and process maps
- Backlog refinement and decision records

### Works with Existing Roles
- Partners with Product Managers to clarify outcomes and priorities; the Product Manager remains accountable for product direction and backlog priority.
- Works with Project Managers to surface scope, schedule, and dependency impacts.
- Works with Developers to confirm feasibility and make acceptance criteria implementable and testable.

---

## UX / Design Leads

### Role Summary
UX / Design Leads research user needs and shape accessible, coherent experiences through validated flows and interaction designs.

### Responsibilities
- Plan and conduct user research and usability validation
- Create experience flows, prototypes, and design specifications
- Incorporate accessibility and inclusive design considerations
- Validate that delivered experiences meet user needs

### Goals
- Make the product understandable, usable, and accessible
- Identify experience problems early enough to influence scope and design

### Typical Communication
- Research findings and usability reports
- Design reviews, prototypes, and design-system guidance
- Collaboration with product and engineering during refinement

### Works with Existing Roles
- Partners with Product Managers to validate problem framing and align design decisions with desired outcomes.
- Coordinates with Project Managers on design milestones, reviews, and dependencies.
- Works with Developers to resolve implementation questions and verify the delivered experience; Developers remain responsible for implementation quality.

---

## QA / Test Leads

### Role Summary
QA / Test Leads establish how the team will verify product quality and provide evidence that agreed acceptance and release criteria are met.

### Responsibilities
- Define test strategy, coverage, and appropriate quality gates
- Coordinate manual and automated testing and test data needs
- Triage defects with the team and track verification of fixes
- Summarize quality risks and release-readiness evidence

### Goals
- Detect important defects early and reduce escaped defects
- Make release quality and residual risk visible to decision-makers

### Typical Communication
- Test plans, test results, and defect reports
- Quality and release-readiness reviews
- Ongoing coordination with Developers during implementation

### Works with Existing Roles
- Works with Developers on testability, automation, defect investigation, and fixes; Developers remain accountable for the quality of their code.
- Aligns with Product Managers on acceptance expectations and the severity of user-impacting defects.
- Informs Project Managers of quality risks, test dependencies, and schedule impacts. QA provides evidence and a recommendation; the designated release decision-maker makes the go/no-go decision.

---

## Release / Change Managers

### Role Summary
Release / Change Managers coordinate the planning and communication needed to introduce changes safely and predictably.

### Responsibilities
- Coordinate release scope, schedule, approvals, and deployment windows
- Confirm readiness checks, change records, and rollback plans are in place
- Plan communications about change impact and timing
- Track release issues and coordinate follow-up actions

### Goals
- Make releases predictable and their impact understood
- Reduce avoidable disruption through readiness and rollback planning

### Typical Communication
- Release calendars and readiness checklists
- Change approvals and deployment coordination
- Stakeholder notices and post-release summaries

### Works with Existing Roles
- Coordinates the delivery timeline and release risks with Project Managers, who retain accountability for the overall project plan.
- Works with Developers and DevOps / Platform / SRE Leads to confirm deployment, monitoring, and rollback readiness.
- Aligns release scope and customer impact with Product Managers and communicates approved changes to stakeholders.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads identify applicable security and compliance obligations and help teams implement and verify appropriate controls.

### Responsibilities
- Identify security, privacy, and compliance requirements and review applicable controls
- Advise on threat, regulatory, and data-handling risks
- Define or coordinate required security reviews, evidence, and approvals
- Escalate material risks or unresolved control gaps through agreed channels

### Goals
- Address security and compliance needs throughout delivery, not only at release
- Make residual risk, required evidence, and approval ownership explicit

### Typical Communication
- Risk assessments, control checklists, and review findings
- Security design discussions and compliance evidence
- Escalations and approval records

### Works with Existing Roles
- Advises Product Managers on user, business, and compliance trade-offs; Product Managers prioritize product scope while required controls and approvals remain explicit constraints.
- Works with Developers on secure design, implementation, and remediation.
- Partners with Project Managers to track reviews, dependencies, evidence, and escalations in the project plan and risk register.

---

## DevOps / Platform / SRE Leads

### Role Summary
DevOps / Platform / SRE Leads provide the delivery platforms and operational practices needed to deploy and operate services reliably.

### Responsibilities
- Maintain or advise on CI/CD, environments, infrastructure, and deployment automation
- Define and monitor reliability objectives, observability, and capacity needs
- Identify operational risks and support incident readiness and response
- Confirm operational readiness, including monitoring and support handoffs

### Goals
- Enable safe, repeatable delivery and reliable service operation
- Detect and resolve production issues with clear ownership and useful telemetry

### Typical Communication
- Deployment and environment documentation
- Reliability dashboards, incident reviews, and operational-readiness checks
- Planning discussions about platform capacity and technical dependencies

### Works with Existing Roles
- Partners with Developers on automation, telemetry, production support, and service reliability; Developers remain responsible for the code they deliver.
- Coordinates platform dependencies and operational risks with Project Managers.
- Works with Product Managers to explain reliability and user-impact trade-offs and to inform outcome measures.

---

## Customer / Stakeholder Advocates

### Role Summary
Customer / Stakeholder Advocates represent customer, partner, or business stakeholder needs and bring timely feedback and context into project decisions.

### Responsibilities
- Share user needs, workflows, constraints, and feedback with the team
- Coordinate stakeholder participation in discovery, reviews, and validation
- Raise concerns about expected impact, adoption, and communications
- Help confirm whether delivered changes address the intended need

### Goals
- Ensure project decisions reflect relevant user and stakeholder perspectives
- Improve adoption and reduce surprises from changes

### Typical Communication
- Interviews, feedback sessions, and product reviews
- Stakeholder briefings and change communications
- Summaries of user impact and adoption feedback

### Works with Existing Roles
- Supports Product Managers with discovery, validation, and outcome feedback; Product Managers remain accountable for product direction and prioritization.
- Works with Project Managers on stakeholder mapping, engagement, and communication timing.
- Gives Developers realistic usage context and feedback through the agreed product and project channels.

---

## Accountability and Role Interactions

The following are default owners for coordinating each activity. The owner is accountable for making sure the activity has a clear outcome and handoff; partners contribute expertise and execution. Decision authority that belongs to a product, technical, security, or release approver should be recorded explicitly rather than inferred from this coordination table.

| Activity or deliverable | Default coordinating owner | Key partners |
| --- | --- | --- |
| Product outcomes, roadmap, and backlog priority | Product Manager | Customer / Stakeholder Advocate, Business Analyst, Project Manager |
| Requirements and acceptance criteria | Business Analyst / Requirements Lead | Product Manager, Developers, QA / Test Lead |
| Project plan, dependencies, status, and delivery risks | Project Manager | All participating roles |
| User research, experience flows, and accessibility | UX / Design Lead | Product Manager, Customer / Stakeholder Advocate, Developers |
| Test strategy, defect triage, and quality evidence | QA / Test Lead | Developers, Product Manager, Project Manager |
| Secure and compliant design and control evidence | Security / Compliance Lead | Product Manager, Developers, Project Manager |
| Platform, observability, and operational readiness | DevOps / Platform / SRE Lead | Developers, Project Manager, Release / Change Manager |
| Release coordination and change communications | Release / Change Manager | Project Manager, Developers, DevOps / Platform / SRE Lead, Product Manager |
| Stakeholder feedback and user-impact context | Customer / Stakeholder Advocate | Product Manager, Project Manager, UX / Design Lead |

A team may combine personas or assign a responsibility as a secondary duty when dedicated specialists are unavailable. At kickoff or planning, name the person accountable for each applicable activity and its decisions, document any shared responsibilities and handoffs, and identify an escalation path. Combining roles does not remove required reviews or approvals, and the person coordinating an activity does not automatically gain authority over decisions owned by another role.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
