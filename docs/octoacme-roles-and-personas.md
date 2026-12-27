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

## Release Manager

### Role Summary
Release Managers own the release calendar and coordinate a safe, observable transition from approved work to production.

### Responsibilities
- Coordinate release readiness, schedules, and deployment windows
- Confirm release notes, rollback/mitigation plans, smoke tests, and support coverage
- Sequence cross-team dependencies and communicate release status
- Verify completion of required approvals, quality gates, and post-deployment checks

### Goals and Decision Scope
- Reduce deployment risk and shorten recovery time
- Decide the deployment sequence and release go/no-go only within the approved scope and risk policy

### Typical Communication
- Release planning and readiness reviews
- Deployment runbooks and release status updates
- Stakeholder, support, and incident communications

### Interactions with Existing Roles
- With Developers: confirms code and configuration readiness and coordinates issue resolution
- With Product Managers: validates feature readiness and customer impact
- With Project Managers: aligns the calendar, dependencies, risk treatment, and stakeholder communication
- With QA/Testing: coordinates final verification and release validation

Assign this role to a named person for complex or frequent releases. For smaller projects, the Project Manager or a designated delivery lead may share these responsibilities, provided ownership and go/no-go authority are explicit.

---

## QA / Testing Lead

### Role Summary
QA / Testing Leads define and coordinate the quality strategy used to verify that work meets acceptance criteria and is safe to release.

### Responsibilities
- Define test scope, methods, environments, and entry/exit criteria
- Coordinate acceptance testing, release validation, and defect triage
- Identify quality risks and report gaps against the Definition of Done
- Promote automation and appropriate exploratory and manual testing

### Goals and Decision Scope
- Provide timely, evidence-based confidence in quality
- Recommend release hold or additional validation when quality gates are unmet

### Typical Communication
- Test planning and refinement
- Quality risk reviews and defect triage
- Release readiness and post-release verification

### Interactions with Existing Roles
- With Developers: agrees on testability, resolves defects, and reviews coverage
- With Product Managers: clarifies acceptance criteria and validates expected customer behavior
- With Project Managers: reports schedule and quality risk and identifies gating work
- With Security and Technical Leads: coordinates specialist validation and technical test scenarios

Use a named QA lead when testing is complex or independent validation is required. Otherwise, the responsibility can be shared by developers and a designated delivery or product representative, with clear assignment and review points.

---

## Scrum Master / Delivery Facilitator

### Role Summary
Delivery Facilitators improve team flow by facilitating ceremonies, making impediments visible, and strengthening predictable delivery habits.

### Responsibilities
- Facilitate agreed ceremonies and keep meetings outcome-focused
- Remove or escalate team-level workflow blockers
- Coach teams on backlog readiness, iteration planning, and continuous improvement
- Track delivery patterns and help the team improve without overriding delivery ownership

### Goals and Decision Scope
- Improve predictability, collaboration, and team autonomy
- Facilitate decisions and remove process barriers; avoid taking ownership of product or technical decisions

### Typical Communication
- Daily team forums, planning, reviews, and retrospectives
- Impediment and dependency discussions
- Delivery flow and improvement reviews

### Interactions with Existing Roles
- With Developers: helps address workflow blockers and protects focus on achievable commitments
- With Product Managers: highlights backlog readiness and prioritization constraints
- With Project Managers: coordinates delivery risks, dependencies, and escalation needs

Name a facilitator for teams using Scrum or structured flow practices. In lightweight projects, the Project Manager or another neutral team member may facilitate, as long as the role is not confused with product prioritization or people management.

---

## Business Analyst

### Role Summary
Business Analysts clarify stakeholder needs and maintain traceability from business outcomes to requirements and delivered work.

### Responsibilities
- Gather, analyze, and document stakeholder needs and constraints
- Clarify requirements, process impacts, and acceptance scenarios
- Maintain mappings between outcomes, requirements, dependencies, and verification
- Identify gaps or conflicting needs for decision-makers

### Goals and Decision Scope
- Improve requirement clarity and traceability
- Recommend scope or requirement changes; final prioritization and approval remain with the accountable product and project leaders

### Typical Communication
- Discovery and requirements workshops
- Backlog refinement and acceptance reviews
- Stakeholder decision and change discussions

### Interactions with Existing Roles
- With Product Managers: turns customer and business needs into clear outcomes and decision-ready options
- With Developers: clarifies feasibility, implementation details, edge cases, and measurable requirements
- With Project Managers: identifies scope changes, dependencies, and stakeholder decisions that affect the plan

Assign a named Business Analyst when requirements or stakeholder analysis is substantial. On smaller projects, Product Managers or designated delivery team members may share the work, recording the shared owner and decision inputs.

---

## Technical Lead / Architect

### Role Summary
Technical Leads and Architects set practical technical direction and help teams manage integration, maintainability, and delivery risk.

### Responsibilities
- Establish and communicate architecture and implementation guardrails
- Identify technical dependencies, integration risks, and major design trade-offs
- Facilitate technical design and code-review practices
- Promote maintainable, observable, secure, and supportable solutions

### Goals and Decision Scope
- Preserve technical coherence and delivery viability
- Make architecture and implementation recommendations, escalating decisions that materially affect scope, cost, or risk

### Typical Communication
- Technical design reviews and architecture forums
- Dependency and risk reviews
- Developer coaching and code-review discussions

### Interactions with Existing Roles
- With Developers: guides design, reviews implementation approaches, and resolves technical blockers
- With Product Managers: explains feasibility and trade-offs and evaluates options against outcomes
- With Project Managers: identifies critical technical dependencies, schedule impacts, and escalation points
- With QA/Testing and Security: agrees on test and control approaches for critical technical paths

Use a named Technical Lead or Architect for material architectural or integration scope. For smaller projects, a senior developer or team-appointed representative may hold the responsibilities, with broad changes reviewed with the delivery team.

---

## Security Lead / Security Representative

### Role Summary
Security Leads coordinate security requirements and make threat, control, and incident readiness visible throughout the project.

### Responsibilities
- Clarify applicable security requirements and threat assumptions
- Coordinate threat reviews, security testing, risk treatment, and incident readiness
- Track security findings, exceptions, and required approvals
- Help teams embed secure implementation and operational practices

### Goals and Decision Scope
- Reduce unacceptable security risk while preserving delivery value
- Recommend controls and risk acceptance or escalation; formal risk acceptance follows organizational policy

### Typical Communication
- Security and threat-review sessions
- Vulnerability triage and risk-treatment updates
- Incident-readiness reviews and on-call coordination

### Interactions with Existing Roles
- With Developers and Technical Leads: reviews design and implementation and advises on remediation
- With QA/Testing: agrees on security validation and regression coverage
- With Project Managers: identifies security gates, delays, dependencies, and required escalation
- With Stakeholders: presents residual risk and documents decisions or approvals

Name a Security Representative when security obligations or risk are significant. Otherwise, the Project Manager or Technical Lead should coordinate the same responsibilities with the organization's Security team and ensure there is no unassigned security risk.

---

## Customer / Support Representative

### Role Summary
Customer / Support Representatives bring customer and operational perspectives into planning, validation, and rollout.

### Responsibilities
- Summarize common customer needs, feedback, and support constraints
- Validate usability, support readiness, and operational scenarios
- Coordinate known issues, migration guidance, and help content
- Represent likely customer impact during prioritization and release decisions

### Goals and Decision Scope
- Improve customer outcomes and operational readiness
- Recommend priorities and rollout mitigations; final product and release decisions remain with the accountable owners

### Typical Communication
- Product discovery and acceptance reviews
- Rollout readiness, support briefings, and feedback forums
- Issue triage and post-release customer reviews

### Interactions with Existing Roles
- With Product Managers: provides customer evidence and identifies unmet needs
- With QA/Testing: contributes acceptance scenarios and validates operational expectations
- With Project Managers: supports rollout planning, communication, and risk tracking
- With Developers: supplies reproducible reports and helps triage and prioritize customer issues

Assign a named representative for customer-facing or operationally significant releases. For smaller initiatives, a Product Manager or designated support lead can represent the perspective, with evidence and unresolved customer concerns recorded.

---

## Stakeholder Liaison / Executive Sponsor

### Role Summary
Stakeholder Liaisons or Executive Sponsors provide decision authority, align strategic priorities, and resolve high-impact conflicts.

### Responsibilities
- Approve major scope, funding, policy, or strategic-direction changes within their authority
- Resolve escalated conflicts and cross-organizational dependencies
- Champion the initiative and communicate decisions to affected stakeholders
- Validate that outcomes remain aligned with organizational objectives

### Goals and Decision Scope
- Enable timely decisions that align cost, value, risk, and strategy
- Exercise sponsor or approval authority; delegate delivery decisions unless explicitly retained

### Typical Communication
- Milestone and executive reviews
- Escalation and decision forums
- Strategic stakeholder briefings

### Interactions with Existing Roles
- With Project Managers: receives escalations and status; provides decisions and removes organizational barriers
- With Product Managers: resolves value, scope, and trade-off decisions
- With Delivery Teams: communicates constraints and strategic direction and removes cross-team barriers

Name a sponsor for initiatives needing authority beyond the delivery team. For smaller projects, the responsible executive or established stakeholder group can serve as liaison, while the Project Manager maintains a clear decision and escalation log.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Adopt roles based on project needs rather than assigning every role to every project. At initiation or planning, name a person or record shared responsibilities and the decision authority for each adopted concern.

