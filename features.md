# Regulatory Change Management — Feature & Functionality Survey

> Candidate #431 · Researched: 2026-05-02

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| NAVEX (NAVEX One RCM) | SaaS | Commercial (enterprise) | https://www.navex.com |
| MetricStream | SaaS | Commercial (enterprise) | https://www.metricstream.com |
| SAI360 | SaaS | Commercial | https://www.sai360.com |
| Diligent | SaaS | Commercial (enterprise) | https://www.diligent.com |
| AuditBoard | SaaS | Commercial | https://www.auditboard.com |

## Feature Analysis by Solution

### NAVEX (NAVEX One RCM)

**Core features**
- Automated regulatory content ingestion from more than 8,000 regulators across 197 countries, with tagging by jurisdiction, topic, and effective date
- GenAI-assisted impact assessment: AI-generated risk maps linking incoming regulations to affected business units, policies, and controls
- Obligation mapping: traceable register connecting regulatory requirements to internal controls, policies, and accountable owners
- Task assignment and tracking: automated routing of remediation actions to responsible stakeholders with deadlines and escalation rules
- Horizon scanning: forward-looking alerts for proposed rules, consultations, and draft legislation

**Differentiating features**
- Broadest jurisdictional coverage in the market (197 countries); essential for multinational compliance teams
- AI-generated obligation extraction: LLM-powered parsing of regulatory text to extract discrete obligations automatically
- Integration with NAVEX's broader ethics and compliance suite (hotline, policy management, training) for end-to-end compliance management

**UX patterns**
- Regulatory change feed with filtered views by jurisdiction, topic, and urgency
- Impact assessment wizard guiding users through structured evaluation of each change
- Obligation register with owner assignment and due-date tracking dashboard

**Integration points**
- NAVEX One platform integration (policy management, incident management, training)
- ServiceNow GRC and other GRC platforms via REST API
- Microsoft Teams and email for task notifications

**Known gaps**
- Premium enterprise pricing; cost-prohibitive for smaller or single-jurisdiction organisations
- Implementation and configuration can take several months for large deployments
- Content quality for niche or non-English jurisdictions is variable

**Licence / IP notes**
- Proprietary SaaS. Regulatory content database is the core proprietary asset.

---

### MetricStream

**Core features**
- Regulatory change management module within the broader MetricStream GRC platform
- Regulatory content library ingested from public sources and licensed third-party providers
- Impact assessment workflow: structured questionnaire routing changes to relevant business units for evaluation
- Policy linkage: bi-directional traceability from regulatory change through to updated policy documents and tested controls
- Audit trail: comprehensive logs of reviewer decisions and obligation completion status for regulatory examination

**Differentiating features**
- Deep GRC platform integration: regulatory changes automatically cascade to linked controls, policies, and risks, triggering re-evaluation workflows
- Risk scoring: regulatory changes assigned severity and probability scores based on business context
- Configurable workflow engine supporting complex multi-stage approval and review processes

**UX patterns**
- Unified GRC dashboard with regulatory change volume trends and pending assessment counts
- Process map view linking regulatory requirements to business processes and control frameworks
- Regulatory examination readiness report exportable for auditor review

**Integration points**
- SAP, Oracle, and Salesforce GRC connectors
- REST API for integration with document management and policy platforms
- LDAP/SSO for enterprise identity management

**Known gaps**
- Complexity of the full MetricStream platform can be excessive for teams needing only RCM capability
- UI modernisation has lagged behind newer cloud-native competitors
- Content sources are partially dependent on third-party licensed feeds requiring separate commercial agreements

**Licence / IP notes**
- Proprietary SaaS. No open-source components. Workflow engine and risk scoring algorithms are proprietary.

---

### AuditBoard

**Core features**
- Risk and compliance platform with regulatory change management capabilities embedded alongside audit management
- Regulatory universe management: a register of all regulations applicable to the organisation with owner assignment
- Change monitoring: alerts on regulatory updates from subscribed sources with guided assessment workflow
- Cross-functional workspaces: regulatory change assessments distributed to business unit owners directly in AuditBoard
- Evidence management: structured collection and storage of compliance evidence linked to each regulatory obligation

**Differentiating features**
- Cross-functional engagement: designed to involve non-compliance teams (legal, operations, finance) in the regulatory assessment process through an intuitive interface
- Reporting suite: automated compliance status reporting for board and audit committee presentations
- Risk register integration: regulatory findings automatically elevate risk scores in the connected risk module

**UX patterns**
- Task assignment dashboard with completion tracking and automatic escalation reminders
- Obligation heat map showing compliance status across the regulatory universe
- Integrated document management for evidence storage and version control

**Integration points**
- Jira and ServiceNow for remediation ticket creation
- Microsoft 365 and SharePoint for document storage
- Zapier and REST API for custom integrations

**Known gaps**
- Regulatory content feeds require configuration of third-party subscriptions; no proprietary content database at NAVEX scale
- Less mature NLP/AI capabilities for obligation extraction compared with NAVEX One
- Primarily audit-management-first; RCM is a secondary module

**Licence / IP notes**
- Proprietary SaaS. No open-source components.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Automated ingestion of regulatory updates from relevant jurisdictions with tagging and filtering
- Structured impact assessment workflow routing changes to relevant business unit owners
- Obligation register linking regulatory requirements to policies, controls, and accountable owners
- Task assignment and tracking with configurable deadlines and escalation rules
- Audit trail of all review decisions and obligation completion status

### Differentiating Features
- AI/LLM-powered obligation extraction from unstructured regulatory text reducing manual analysis time
- Horizon scanning for proposed rules and consultations before they become binding
- Deep GRC platform integration cascading regulatory changes to linked controls and risk assessments
- Breadth of jurisdictional coverage (8,000+ regulators across 197 countries for NAVEX)
- GenAI risk mapping linking regulations to affected business units and processes automatically

### Underserved Areas / Opportunities
- Mid-market RCM platform combining AI-assisted obligation extraction with accessible pricing — most mature platforms require enterprise contracts
- Real-time regulatory monitoring with API-first architecture for embedding alerts in existing GRC tools
- Industry-specific pre-configured regulation libraries (financial services, healthcare, energy) reducing time-to-value for sector-focused teams
- Regulatory intelligence benchmarking: how peers in the same industry are interpreting and responding to the same regulatory changes

### AI-Augmentation Candidates
- LLM-powered obligation extraction: parsing regulatory text to produce structured obligation records with owner, deadline, and control implications
- Semantic similarity search: identifying how a new regulation relates to obligations already tracked in the register
- Automated impact assessment: AI scoring the likely business impact of a regulatory change before human review
- Natural-language regulatory Q&A: "What does DORA Article 17 require us to do and which of our current controls address it?"

## Legal & IP Summary

Regulatory content databases (NAVEX's 8,000-regulator feed, MetricStream's content library) are proprietary assets built through years of data sourcing and curation; they cannot be freely reproduced. However, the underlying regulatory texts themselves are government-published and publicly available. A new entrant can build an RCM platform by sourcing regulatory content directly from government publication APIs and official registers, supplemented by licensed third-party feeds (such as Wolters Kluwer, Thomson Reuters, or Accuity). GRC workflow management, obligation mapping, and task tracking are standard software capabilities with no patent barriers. LLM APIs for obligation extraction are commercially available. The primary competitive moat in this space is the quality and breadth of the regulatory content feed and the accuracy of the AI obligation extraction model trained on that content.

## Recommended Feature Scope

**Must-have (MVP)**:
- Regulatory content ingestion from configurable sources for target jurisdictions (government feeds and licensed third-party APIs)
- Obligation register: structured records linking each regulatory requirement to a policy, control, and accountable owner
- Impact assessment workflow routing new regulatory changes to relevant business unit owners for evaluation
- Task assignment and tracking with deadline management and escalation reminders
- Audit trail of all review decisions and obligation completion status for regulatory examination

**Should-have (v1.1)**:
- AI-assisted obligation extraction from unstructured regulatory text reducing manual parsing effort
- Horizon scanning module alerting teams to proposed rules and consultations before binding effective dates
- GRC platform integration: ServiceNow, Jira, or REST API for connecting regulatory changes to existing risk and control frameworks
- Pre-built regulation libraries for major industry verticals (financial services, healthcare, energy)
- Compliance status dashboard with heat map across the regulatory universe by jurisdiction and topic

**Nice-to-have (backlog)**:
- Natural-language regulatory Q&A interface for compliance team members
- Peer benchmarking: anonymised data on how organisations in the same sector are responding to specific regulatory changes
- Automated regulatory impact scoring before human assessment commences
- Multi-language regulatory content processing for non-English jurisdictions
- Board-ready compliance reporting with automated narrative generation
