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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments have a clear plan, decision process, and rollback path. They help turn approved work into a controlled, observable production change.

### Responsibilities
- Plan deployment windows and coordinate release schedules
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Facilitate go/no-go decisions with Product and Delivery stakeholders
- Document rollback and mitigation steps
- Coordinate release announcements and post-release verification

### Goals
- Deliver releases predictably and with minimal customer disruption
- Make release readiness and rollback expectations explicit
- Improve visibility of deployment status and outcomes

### Typical Communication
- Release planning and readiness reviews
- Go/no-go discussions and deployment coordination
- Release notes, status updates, and rollback communication

### Interactions with Existing Roles
- With Developers: confirm merged changes, deployment dependencies, and technical readiness
- With Project Managers: align release timing with milestones, risks, and stakeholder communication
- With Product Managers: confirm release scope, customer impact, and messaging
- With QA/Testing and Operations: coordinate smoke tests, monitoring, and post-deployment verification
- With Customer Support/Success: provide release details and known issues for customer-facing readiness

---

## Security Leads / Security Representatives

### Role Summary
Security Leads or representatives advise delivery teams on security requirements, risk, and incident escalation. They ensure security considerations are incorporated throughout planning and delivery rather than deferred until release.

### Responsibilities
- Define relevant security requirements and controls
- Review security-sensitive designs and changes
- Monitor security findings and coordinate remediation
- Advise on incident triage and escalation
- Support security-related release and operational decisions

### Goals
- Reduce security risk in delivered features
- Improve timely identification and treatment of vulnerabilities
- Maintain clear security escalation paths

### Typical Communication
- Security reviews and threat-model discussions
- Risk and remediation updates
- Incident triage and post-incident follow-up

### Interactions with Existing Roles
- With Developers: provide secure implementation guidance and review remediation plans
- With Product Managers: clarify security constraints that affect scope or prioritization
- With Project Managers: add security risks, dependencies, and decisions to plans and status reports
- With QA/Testing: define security validation and vulnerability-testing expectations
- With Operations and Stakeholders: coordinate incident response and timely communications

---

## Business Analysts / Requirements Analysts

### Role Summary
Business Analysts translate stakeholder needs into clear, testable requirements and help keep product decisions aligned with the intended business outcome.

### Responsibilities
- Gather and refine stakeholder needs
- Document requirements, assumptions, and open questions
- Identify gaps or conflicts across process and stakeholder needs
- Help write and validate acceptance criteria
- Support solution validation and traceability

### Goals
- Improve requirement clarity and shared understanding
- Reduce rework caused by ambiguity or missed dependencies
- Connect delivered work to the intended business outcome

### Typical Communication
- Stakeholder and requirements workshops
- Backlog refinement and acceptance-criteria reviews
- Traceability checks, demos, and solution validation

### Interactions with Existing Roles
- With Product Managers: help refine problem statements, success measures, and prioritized requirements
- With Project Managers: surface dependencies, decisions, and unresolved questions
- With Developers: clarify feasibility constraints and requirement details
- With QA/Testing: ensure acceptance criteria are complete and testable
- With Stakeholders: validate interpretations and confirm that outcomes meet needs

---

## Operations / On-call Owners

### Role Summary
Operations or on-call Owners maintain operational readiness and own the response to production conditions within their coverage area. They connect delivery work to monitoring, reliability, and incident follow-through.

### Responsibilities
- Maintain monitoring, runbooks, and operational readiness
- Participate in release readiness and post-deployment verification
- Triage production incidents and coordinate technical response
- Track operational risks and recurring failure patterns
- Ensure incident actions and retrospectives lead to improvements

### Goals
- Maintain reliable and observable production services
- Reduce time to detect, triage, and recover from incidents
- Ensure operational lessons feed back into planning and delivery

### Typical Communication
- Operational readiness reviews
- On-call handoffs and incident updates
- Post-incident reviews and improvement tracking

### Interactions with Existing Roles
- With Developers: troubleshoot issues and identify reliability or observability improvements
- With Release Managers: verify deployment readiness, smoke-test coverage, and rollback procedures
- With Project Managers: report operational risks, dependencies, and incident impacts
- With QA/Testing: align smoke tests and failure scenarios with operational expectations
- With Customer Support/Success: provide accurate status and communicate customer impact

---

## Customer Support / Success Representatives

### Role Summary
Customer Support or Success Representatives bring customer experience, adoption, and support readiness into project decisions. They help ensure that released capabilities are understandable and usable by customers.

### Responsibilities
- Represent customer feedback and common support needs
- Identify potential customer impact and documentation requirements
- Prepare support content and escalation guidance
- Share known issues and release information with stakeholders
- Provide customer outcomes and observed impacts to product teams

### Goals
- Improve customer readiness and adoption
- Reduce avoidable support volume and confusion
- Keep feedback from customers connected to prioritization and delivery

### Typical Communication
- Release-readiness and stakeholder updates
- Customer feedback and support-impact reviews
- Incident communication and known-issue updates

### Interactions with Existing Roles
- With Product Managers: provide customer evidence and feedback for prioritization
- With Project Managers: communicate stakeholder needs and customer-impact risks
- With Release Managers: prepare for announcements, migrations, and known issues
- With Developers and QA/Testing: clarify reported scenarios and validation needs
- With Operations: coordinate incident customer impact and recovery messaging

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

