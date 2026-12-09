# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Smaller teams may combine roles, but the responsibilities and decision points should remain explicit.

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

## Release Manager / Release Lead

### Role Summary
The Release Manager or Release Lead owns release readiness, coordinates deployment activities, and ensures that rollback and communication plans are complete.

### Responsibilities
- Plan release timing and deployment sequencing
- Confirm that acceptance criteria, tests, security scans, and approvals are complete
- Coordinate staging and production deployments
- Maintain rollback and mitigation plans
- Communicate release status to stakeholders and support teams

### Goals
- Deliver predictable releases with minimal operational risk
- Ensure rollback and incident procedures are ready before deployment
- Maintain clear release ownership and stakeholder visibility

### Typical Communication
- Align with Project Managers on schedules, risks, and stakeholder updates
- Coordinate with Developers on readiness and fixes
- Work with QA Leads on test completion and with Security Leads on release gates
- Provide release notices and post-deployment verification results

---

## QA Lead / Test Manager

### Role Summary
The QA Lead or Test Manager defines the test strategy and quality gates, coordinates validation activities, and communicates quality risks.

### Responsibilities
- Define unit, integration, end-to-end, and manual QA coverage
- Coordinate acceptance testing and defect triage
- Define quality gates and track unresolved quality risks
- Support testability and automation decisions
- Report quality status and trends

### Goals
- Ensure features meet agreed acceptance criteria
- Prevent defects from reaching production
- Improve test coverage and feedback speed

### Typical Communication
- Partner with Product Managers to clarify acceptance criteria
- Collaborate with Developers on testability, automation, and defect resolution
- Coordinate with Release Leads on release readiness and with SRE/Reliability Leads on resilience testing
- Escalate significant quality risks to Project Managers

---

## Security Lead

### Role Summary
The Security Lead provides security guidance, reviews security risks, and confirms that required security controls and incident readiness are in place.

### Responsibilities
- Define applicable security requirements and threat considerations
- Review vulnerabilities and security scan findings
- Establish security sign-off expectations and escalation paths
- Support incident response and security remediation planning
- Promote secure design and implementation practices

### Goals
- Reduce security risk across the project lifecycle
- Ensure security findings have accountable owners and timelines
- Maintain readiness for security incidents

### Typical Communication
- Collaborate with Developers on secure implementation and vulnerability fixes
- Coordinate with Project Managers on risk tracking and escalation
- Work with Release Leads on security release gates
- Escalate critical findings through the documented security incident process

---

## Site Reliability Engineer / Reliability Lead

### Role Summary
The Site Reliability Engineer or Reliability Lead owns operational readiness and the operational health of services before and after release.

### Responsibilities
- Define monitoring, alerting, logging, and service-level expectations
- Review capacity, performance, backup, and recovery needs
- Maintain runbooks and incident procedures
- Participate in resilience testing and post-release verification
- Lead reliability improvements and post-incident follow-up

### Goals
- Improve availability, observability, and recovery time
- Prevent operational issues through readiness reviews
- Turn incidents and operational findings into repeatable improvements

### Typical Communication
- Coordinate with Developers on instrumentation, design, capacity, and runbooks
- Partner with QA Leads on resilience and smoke testing
- Align with Project Managers on operational risks and release dependencies
- Coordinate with Release Leads on deployment verification and rollback conditions

---

## Technical Writer / Documentation Lead

### Role Summary
The Technical Writer or Documentation Lead ensures that product, release, migration, and operational documentation is accurate, complete, and usable.

### Responsibilities
- Plan and maintain user-facing and operational documentation
- Draft release notes and migration guidance
- Keep documentation aligned with product behavior and system changes
- Review documentation completeness and usability
- Coordinate documentation updates with delivery activities

### Goals
- Help users and support teams understand and adopt changes
- Reduce ambiguity and support burden
- Ensure documentation is delivered with each relevant release

### Typical Communication
- Coordinate with Product Managers on product intent, terminology, and audience needs
- Work with Developers on implementation details and examples
- Collaborate with QA Leads to validate documentation accuracy
- Support Release Leads and Project Managers with release communications and migration plans

---

## Stakeholder / Customer Representative

### Role Summary
The Stakeholder or Customer Representative provides domain, customer, or business context and helps validate that proposed outcomes address real needs.

### Responsibilities
- Represent customer, business, or operational needs
- Provide domain context and validate requirements
- Review priorities, trade-offs, and proposed outcomes
- Participate in demos and acceptance decisions where assigned
- Communicate feedback and decisions to the wider stakeholder group

### Goals
- Ensure delivered work reflects user and business needs
- Improve decision quality through timely feedback
- Strengthen alignment between delivery teams and stakeholders

### Typical Communication
- Partner with Product Managers on discovery, prioritization, and outcome validation
- Align with Project Managers on decisions, dependencies, and communications
- Provide feedback to Developers and QA Leads on scenarios and acceptance
- Participate in reviews, demos, and milestone communications

---

## How these personas are used
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Role names may be combined when one person covers multiple responsibilities; ownership and escalation paths should still be documented clearly.
