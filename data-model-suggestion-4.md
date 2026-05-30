# Data Model Suggestion 4: Graph Database + Relational Hybrid (Neo4j + PostgreSQL)

> Project: Regulatory Change Management (431)
> Pattern: Knowledge Graph (Neo4j) for regulatory relationships + PostgreSQL for operational data
> Database: Neo4j 5.x (graph) + PostgreSQL 16+ (relational)
> Generated: 2026-05-25

---

## Rationale

Regulatory change management is fundamentally a domain of relationships. The core question that compliance teams ask every day is not "show me this regulation" (a simple lookup) but rather:

- "Which of our controls address the obligations from DORA Article 17, and where are the gaps?"
- "If this regulation changes, which policies, controls, business units, and people are affected?"
- "How does this new SEC rule relate to the GDPR obligations we already track?"
- "What is the shortest path from a regulatory change to the board report that shows we are compliant?"

These are graph traversal questions. In a relational model, answering them requires joining 5-8 tables with multiple many-to-many relationships. In a graph database, they are direct traversals across relationships --- queries that return in milliseconds regardless of the total dataset size, because graph databases follow relationships by pointer rather than by joining indices.

The regulatory compliance domain maps naturally to a knowledge graph:

- **Regulations** are connected to **Jurisdictions**, **Topics**, and **Industries**
- **Obligations** are extracted from **Regulations** and depend on each other
- **Controls** address **Obligations** and belong to **Frameworks**
- **Policies** implement **Controls** and are owned by **Users**
- **Impact Assessments** evaluate **Regulations** for **Organisations**
- **Tasks** remediate gaps found in **Assessments** for **Obligations**
- **Business Units** are affected by **Regulations** and own **Controls**

This web of many-to-many relationships with rich properties on each relationship (coverage assessment, confidence scores, gap analysis) is the textbook use case for graph databases.

The hybrid approach uses Neo4j for the compliance knowledge graph (regulatory content, obligations, controls, policies, traceability) and PostgreSQL for operational data (users, authentication, workflow state machines, audit logs, notifications, integrations). This plays to each database's strengths: Neo4j for relationship traversal and pattern matching, PostgreSQL for transactional workflows and structured operational data.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│         (API Server / GraphQL Gateway / UI)                  │
└─────────────┬────────────────────────────┬───────────────────┘
              │                            │
              │ Compliance Knowledge       │ Operational Data
              │ (relationships, traversal, │ (workflows, auth,
              │  impact analysis, Q&A)     │  audit, integration)
              │                            │
     ┌────────▼────────┐          ┌────────▼────────┐
     │     Neo4j 5.x   │          │  PostgreSQL 16+ │
     │                  │◄────────►│                 │
     │  Knowledge Graph │   CDC    │ Operational DB  │
     │  (Regulations,   │  Sync    │ (Users, Orgs,   │
     │   Obligations,   │          │  Workflows,     │
     │   Controls,      │          │  Audit Logs,    │
     │   Policies,      │          │  Notifications, │
     │   Traceability)  │          │  Integrations)  │
     └─────────────────┘          └─────────────────┘
              │
     ┌────────▼────────┐
     │  Vector Index    │
     │  (Neo4j GDS or   │
     │   pgvector)      │
     └─────────────────┘
```

---

## Neo4j Knowledge Graph Schema

### Node Types (Labels)

```cypher
// ============================================================
// REGULATION — The master record for a law, rule, or standard
// ============================================================
CREATE CONSTRAINT regulation_id IF NOT EXISTS
    FOR (r:Regulation) REQUIRE r.id IS UNIQUE;

// Example node creation
CREATE (r:Regulation {
    id: randomUUID(),
    externalId: '2026-01234',
    title: 'Digital Operational Resilience Act (DORA)',
    shortTitle: 'DORA',
    regulationType: 'regulation',
    status: 'active',
    summary: 'EU regulation on digital operational resilience for financial entities...',
    publicationDate: date('2022-12-27'),
    effectiveDate: date('2025-01-17'),
    urgency: 'critical',
    sourceLanguage: 'en',
    fullTextUrl: 'https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32022R2554',
    // Jurisdiction-specific metadata stored as properties
    celexNumber: '32022R2554',
    eli: 'http://data.europa.eu/eli/reg/2022/2554/oj',
    legalBasis: 'Article 114 TFEU',
    ingestedAt: datetime(),
    createdAt: datetime(),
    updatedAt: datetime()
})

// ============================================================
// OBLIGATION — A specific requirement extracted from a regulation
// ============================================================
CREATE CONSTRAINT obligation_id IF NOT EXISTS
    FOR (o:Obligation) REQUIRE o.id IS UNIQUE;

CREATE CONSTRAINT obligation_code IF NOT EXISTS
    FOR (o:Obligation) REQUIRE o.obligationCode IS UNIQUE;

CREATE (o:Obligation {
    id: randomUUID(),
    obligationCode: 'DORA-ART17-01',
    title: 'ICT risk management framework establishment',
    description: 'Financial entities shall establish and maintain an ICT risk management framework...',
    obligationType: 'requirement',
    sourceSection: 'Article 17(1)',
    sourceText: 'Financial entities shall have in place...',
    status: 'active',
    priority: 'critical',
    complianceDeadline: date('2025-01-17'),
    recurringFrequency: 'continuous',
    extractionMethod: 'ai_extracted',
    aiConfidenceScore: 0.94,
    createdAt: datetime()
})

// ============================================================
// JURISDICTION — Geographic or political jurisdiction
// ============================================================
CREATE CONSTRAINT jurisdiction_id IF NOT EXISTS
    FOR (j:Jurisdiction) REQUIRE j.id IS UNIQUE;

CREATE CONSTRAINT jurisdiction_code IF NOT EXISTS
    FOR (j:Jurisdiction) REQUIRE j.code IS UNIQUE;

CREATE (j:Jurisdiction {
    id: randomUUID(),
    code: 'EU',
    name: 'European Union',
    jurisdictionType: 'supranational',
    isActive: true,
    createdAt: datetime()
})

// ============================================================
// REGULATORY_BODY — Agency or standard-setting organisation
// ============================================================
CREATE CONSTRAINT regulatory_body_id IF NOT EXISTS
    FOR (rb:RegulatoryBody) REQUIRE rb.id IS UNIQUE;

CREATE (rb:RegulatoryBody {
    id: randomUUID(),
    name: 'European Commission',
    abbreviation: 'EC',
    bodyType: 'government_agency',
    websiteUrl: 'https://ec.europa.eu/',
    createdAt: datetime()
})

// ============================================================
// TOPIC — Regulatory topic/category in a taxonomy
// ============================================================
CREATE CONSTRAINT topic_id IF NOT EXISTS
    FOR (t:Topic) REQUIRE t.id IS UNIQUE;

CREATE CONSTRAINT topic_code IF NOT EXISTS
    FOR (t:Topic) REQUIRE t.code IS UNIQUE;

CREATE (t:Topic {
    id: randomUUID(),
    code: 'ict_risk',
    name: 'ICT Risk Management',
    description: 'Requirements related to ICT risk management frameworks...',
    createdAt: datetime()
})

// ============================================================
// INDUSTRY — Industry vertical
// ============================================================
CREATE CONSTRAINT industry_id IF NOT EXISTS
    FOR (i:Industry) REQUIRE i.id IS UNIQUE;

CREATE (i:Industry {
    id: randomUUID(),
    code: 'fin_services',
    name: 'Financial Services',
    createdAt: datetime()
})

// ============================================================
// CONTROL — An internal control within a framework
// ============================================================
CREATE CONSTRAINT control_id IF NOT EXISTS
    FOR (c:Control) REQUIRE c.id IS UNIQUE;

CREATE (c:Control {
    id: randomUUID(),
    controlCode: 'ICT-RM-01',
    title: 'ICT Risk Management Policy',
    description: 'Establish and maintain an ICT risk management policy...',
    controlType: 'preventive',
    implementationStatus: 'implemented',
    testingFrequency: 'annually',
    lastTestedAt: datetime('2026-03-15'),
    createdAt: datetime()
})

// ============================================================
// CONTROL_FRAMEWORK — A compliance framework (NIST, ISO, custom)
// ============================================================
CREATE CONSTRAINT framework_id IF NOT EXISTS
    FOR (cf:ControlFramework) REQUIRE cf.id IS UNIQUE;

CREATE (cf:ControlFramework {
    id: randomUUID(),
    name: 'DORA Compliance Framework',
    version: '1.0',
    frameworkType: 'custom',
    sourceStandard: 'dora',
    createdAt: datetime()
})

// ============================================================
// POLICY — Internal policy document
// ============================================================
CREATE CONSTRAINT policy_id IF NOT EXISTS
    FOR (p:Policy) REQUIRE p.id IS UNIQUE;

CREATE (p:Policy {
    id: randomUUID(),
    title: 'ICT Risk Management Policy',
    policyCode: 'POL-ICT-001',
    version: '2.1',
    status: 'published',
    effectiveDate: date('2026-01-15'),
    reviewDate: date('2027-01-15'),
    documentUrl: 'https://docs.company.com/policies/POL-ICT-001',
    createdAt: datetime()
})

// ============================================================
// ORGANISATION — Tenant/customer organisation
// ============================================================
CREATE CONSTRAINT org_id IF NOT EXISTS
    FOR (org:Organisation) REQUIRE org.id IS UNIQUE;

// ============================================================
// BUSINESS_UNIT — Division within an organisation
// ============================================================
CREATE CONSTRAINT bu_id IF NOT EXISTS
    FOR (bu:BusinessUnit) REQUIRE bu.id IS UNIQUE;

// ============================================================
// USER — A person in the system (minimal in graph; detail in PostgreSQL)
// ============================================================
CREATE CONSTRAINT user_id IF NOT EXISTS
    FOR (u:User) REQUIRE u.id IS UNIQUE;

CREATE (u:User {
    id: randomUUID(),
    email: 'jane.doe@company.com',
    displayName: 'Jane Doe',
    role: 'compliance_officer',
    createdAt: datetime()
})

// ============================================================
// IMPACT_ASSESSMENT — Evaluation of a regulation's impact
// ============================================================
CREATE CONSTRAINT assessment_id IF NOT EXISTS
    FOR (ia:ImpactAssessment) REQUIRE ia.id IS UNIQUE;

// ============================================================
// TASK — Remediation task
// ============================================================
CREATE CONSTRAINT task_id IF NOT EXISTS
    FOR (task:Task) REQUIRE task.id IS UNIQUE;

// ============================================================
// HORIZON_ALERT — Forward-looking regulatory alert
// ============================================================
CREATE CONSTRAINT alert_id IF NOT EXISTS
    FOR (ha:HorizonAlert) REQUIRE ha.id IS UNIQUE;
```

### Relationship Types

```cypher
// ============================================================
// REGULATORY STRUCTURE RELATIONSHIPS
// ============================================================

// Regulation -> Jurisdiction
// A regulation applies in one or more jurisdictions
CREATE (r:Regulation)-[:APPLIES_IN]->(j:Jurisdiction)

// Regulation -> Regulatory Body
// A regulation is issued by a regulatory body
CREATE (r:Regulation)-[:ISSUED_BY]->(rb:RegulatoryBody)

// Regulatory Body -> Jurisdiction
// A regulatory body operates within a jurisdiction
CREATE (rb:RegulatoryBody)-[:OPERATES_IN]->(j:Jurisdiction)

// Jurisdiction -> Jurisdiction (hierarchy)
CREATE (j1:Jurisdiction)-[:PARENT_OF]->(j2:Jurisdiction)

// Regulation -> Topic (with relevance score)
CREATE (r:Regulation)-[:COVERS_TOPIC {relevanceScore: 0.95}]->(t:Topic)

// Regulation -> Industry
CREATE (r:Regulation)-[:AFFECTS_INDUSTRY]->(i:Industry)

// Topic -> Topic (hierarchy)
CREATE (t1:Topic)-[:PARENT_OF]->(t2:Topic)

// Regulation -> Regulation (amendment/supersession chain)
CREATE (r1:Regulation)-[:AMENDS {
    amendmentType: 'correction',
    changeSummary: 'Corrected effective date',
    effectiveDate: date('2026-12-01')
}]->(r2:Regulation)

CREATE (r1:Regulation)-[:SUPERSEDES {reason: 'Replaced by comprehensive framework'}]->(r2:Regulation)

// Regulation -> Regulation (cross-reference/dependency)
CREATE (r1:Regulation)-[:REFERENCES {
    referenceType: 'depends_on',
    section: 'Article 5',
    description: 'DORA references MiFID II for entity scope'
}]->(r2:Regulation)

// ============================================================
// OBLIGATION RELATIONSHIPS
// ============================================================

// Obligation -> Regulation
CREATE (o:Obligation)-[:DERIVED_FROM {
    sourceSection: 'Article 17(1)',
    extractionMethod: 'ai_extracted',
    aiConfidence: 0.94
}]->(r:Regulation)

// Obligation -> Obligation (dependencies)
CREATE (o1:Obligation)-[:DEPENDS_ON {notes: 'Must establish framework before testing'}]->(o2:Obligation)
CREATE (o1:Obligation)-[:RELATED_TO {similarity: 0.87}]->(o2:Obligation)
CREATE (o1:Obligation)-[:CONFLICTS_WITH {notes: 'Conflicting deadlines between jurisdictions'}]->(o2:Obligation)

// ============================================================
// TRACEABILITY RELATIONSHIPS (The core value proposition)
// ============================================================

// Control -> Obligation (the critical mapping)
// Rich properties on this relationship capture gap analysis
CREATE (c:Control)-[:ADDRESSES {
    organisationId: 'org-uuid',
    coverageAssessment: 'partial',
    mappingStatus: 'confirmed',
    mappedBy: 'user-uuid',
    confirmedAt: datetime('2026-05-20'),
    notes: 'Covers 60% of Article 17 requirements',
    gapAreas: ['third-party ICT risk oversight', 'resilience testing'],
    aiSuggested: true,
    aiConfidence: 0.87
}]->(o:Obligation)

// Policy -> Control
CREATE (p:Policy)-[:IMPLEMENTS {
    coverageLevel: 'full',
    lastReviewed: date('2026-03-15')
}]->(c:Control)

// Policy -> Obligation (direct policy-to-obligation mapping)
CREATE (p:Policy)-[:ADDRESSES {
    coverageAssessment: 'partial',
    organisationId: 'org-uuid'
}]->(o:Obligation)

// Control -> Control Framework
CREATE (c:Control)-[:BELONGS_TO]->(cf:ControlFramework)

// Control -> Control (hierarchy within framework)
CREATE (c1:Control)-[:PARENT_OF]->(c2:Control)

// ============================================================
// ORGANISATIONAL RELATIONSHIPS
// ============================================================

// Business Unit -> Organisation
CREATE (bu:BusinessUnit)-[:PART_OF]->(org:Organisation)

// Business Unit -> Business Unit (hierarchy)
CREATE (bu1:BusinessUnit)-[:PARENT_OF]->(bu2:BusinessUnit)

// User -> Organisation
CREATE (u:User)-[:MEMBER_OF]->(org:Organisation)

// User -> Business Unit
CREATE (u:User)-[:WORKS_IN]->(bu:BusinessUnit)

// Control -> User (ownership)
CREATE (c:Control)-[:OWNED_BY]->(u:User)

// Policy -> User (ownership and approval)
CREATE (p:Policy)-[:OWNED_BY]->(u:User)
CREATE (p:Policy)-[:APPROVED_BY {approvedAt: datetime()}]->(u:User)

// ============================================================
// IMPACT AND REMEDIATION RELATIONSHIPS
// ============================================================

// Impact Assessment -> Regulation
CREATE (ia:ImpactAssessment)-[:EVALUATES]->(r:Regulation)

// Impact Assessment -> Organisation
CREATE (ia:ImpactAssessment)-[:FOR_ORGANISATION]->(org:Organisation)

// Impact Assessment -> Business Unit (affected units)
CREATE (ia:ImpactAssessment)-[:AFFECTS {
    impactLevel: 'high',
    notes: 'Significant system changes required'
}]->(bu:BusinessUnit)

// Task -> Impact Assessment
CREATE (task:Task)-[:CREATED_FROM]->(ia:ImpactAssessment)

// Task -> Obligation
CREATE (task:Task)-[:REMEDIATES]->(o:Obligation)

// Task -> User (assignment)
CREATE (task:Task)-[:ASSIGNED_TO]->(u:User)

// Task -> Control (the control being implemented/updated)
CREATE (task:Task)-[:UPDATES]->(c:Control)

// Task -> Policy (the policy being updated)
CREATE (task:Task)-[:UPDATES]->(p:Policy)

// ============================================================
// HORIZON SCANNING RELATIONSHIPS
// ============================================================

// Horizon Alert -> Regulation (when promoted)
CREATE (ha:HorizonAlert)-[:BECAME {promotedAt: datetime()}]->(r:Regulation)

// Horizon Alert -> Jurisdiction
CREATE (ha:HorizonAlert)-[:AFFECTS_JURISDICTION]->(j:Jurisdiction)

// Horizon Alert -> Topic
CREATE (ha:HorizonAlert)-[:COVERS_TOPIC]->(t:Topic)

// Horizon Alert -> Regulation (similar/related)
CREATE (ha:HorizonAlert)-[:SIMILAR_TO {similarity: 0.82}]->(r:Regulation)
```

---

## Power Queries: Graph Traversal for Compliance

### 1. Full Traceability Chain

"Show me the complete chain from DORA through obligations, controls, policies, and tasks for our organisation."

```cypher
MATCH path = (r:Regulation {shortTitle: 'DORA'})
    <-[:DERIVED_FROM]-(o:Obligation)
    <-[:ADDRESSES]-(c:Control)
    <-[:IMPLEMENTS]-(p:Policy)
WHERE ALL(rel IN relationships(path)
    WHERE rel.organisationId IS NULL OR rel.organisationId = $orgId)
RETURN r.title AS regulation,
       o.obligationCode AS obligation,
       o.title AS obligation_title,
       c.controlCode AS control,
       c.implementationStatus AS control_status,
       p.title AS policy,
       p.status AS policy_status
ORDER BY o.obligationCode
```

### 2. Gap Analysis

"Find all obligations that lack full control coverage."

```cypher
MATCH (o:Obligation)-[:DERIVED_FROM]->(r:Regulation)
WHERE o.status = 'active'
OPTIONAL MATCH (c:Control)-[addr:ADDRESSES {organisationId: $orgId}]->(o)
WITH o, r,
     collect(c) AS controls,
     collect(addr.coverageAssessment) AS coverages
WHERE size(controls) = 0
   OR 'gap' IN coverages
   OR NOT 'full' IN coverages
RETURN r.title AS regulation,
       o.obligationCode AS obligation,
       o.title AS obligation_title,
       o.priority AS priority,
       o.complianceDeadline AS deadline,
       size(controls) AS control_count,
       coverages AS coverage_levels
ORDER BY
    CASE o.priority
        WHEN 'critical' THEN 0
        WHEN 'high' THEN 1
        WHEN 'medium' THEN 2
        ELSE 3
    END,
    o.complianceDeadline
```

### 3. Regulatory Impact Blast Radius

"If this regulation changes, what is the full blast radius?"

```cypher
MATCH (r:Regulation {id: $regulationId})
// Find all obligations derived from this regulation
MATCH (o:Obligation)-[:DERIVED_FROM]->(r)
// Find all controls that address these obligations
OPTIONAL MATCH (c:Control)-[:ADDRESSES {organisationId: $orgId}]->(o)
// Find all policies implementing those controls
OPTIONAL MATCH (p:Policy)-[:IMPLEMENTS]->(c)
// Find all users who own controls or policies
OPTIONAL MATCH (c)-[:OWNED_BY]->(controlOwner:User)
OPTIONAL MATCH (p)-[:OWNED_BY]->(policyOwner:User)
// Find affected business units
OPTIONAL MATCH (controlOwner)-[:WORKS_IN]->(bu:BusinessUnit)
RETURN
    r.title AS regulation,
    count(DISTINCT o) AS obligations_affected,
    count(DISTINCT c) AS controls_affected,
    count(DISTINCT p) AS policies_affected,
    collect(DISTINCT controlOwner.displayName) AS control_owners,
    collect(DISTINCT policyOwner.displayName) AS policy_owners,
    collect(DISTINCT bu.name) AS business_units_affected
```

### 4. Cross-Regulation Obligation Similarity

"Find obligations from different regulations that address similar requirements."

```cypher
MATCH (o1:Obligation)-[:DERIVED_FROM]->(r1:Regulation),
      (o2:Obligation)-[:DERIVED_FROM]->(r2:Regulation)
WHERE o1.id < o2.id           // Avoid duplicates
  AND r1.id <> r2.id          // Different regulations
  AND o1.status = 'active'
  AND o2.status = 'active'
// Use RELATED_TO relationships pre-computed by AI similarity analysis
MATCH (o1)-[rel:RELATED_TO]->(o2)
WHERE rel.similarity > 0.8
RETURN r1.shortTitle AS regulation_1,
       o1.obligationCode AS obligation_1,
       o1.title AS title_1,
       r2.shortTitle AS regulation_2,
       o2.obligationCode AS obligation_2,
       o2.title AS title_2,
       rel.similarity AS similarity_score
ORDER BY rel.similarity DESC
LIMIT 50
```

### 5. Compliance Heat Map by Jurisdiction and Topic

"Generate the compliance heat map across all jurisdictions and topics."

```cypher
MATCH (o:Obligation)-[:DERIVED_FROM]->(r:Regulation)-[:APPLIES_IN]->(j:Jurisdiction),
      (r)-[:COVERS_TOPIC]->(t:Topic)
WHERE o.status = 'active'
OPTIONAL MATCH (c:Control)-[addr:ADDRESSES {organisationId: $orgId}]->(o)
WITH j.name AS jurisdiction,
     t.name AS topic,
     count(o) AS total_obligations,
     count(CASE WHEN addr.coverageAssessment = 'full' THEN 1 END) AS fully_covered,
     count(CASE WHEN addr.coverageAssessment = 'partial' THEN 1 END) AS partially_covered,
     count(CASE WHEN addr.coverageAssessment IS NULL OR addr.coverageAssessment = 'gap' THEN 1 END) AS gaps
RETURN jurisdiction, topic,
       total_obligations,
       fully_covered,
       partially_covered,
       gaps,
       round(100.0 * fully_covered / total_obligations, 1) AS compliance_pct
ORDER BY gaps DESC, jurisdiction, topic
```

### 6. Natural Language Q&A Support

"What does DORA Article 17 require us to do and which of our current controls address it?"

```cypher
// This query powers the natural-language Q&A feature
// LLM translates the question into a Cypher query pattern
MATCH (o:Obligation)-[:DERIVED_FROM]->(r:Regulation {shortTitle: 'DORA'})
WHERE o.sourceSection STARTS WITH 'Article 17'
  AND o.status = 'active'
OPTIONAL MATCH (c:Control)-[addr:ADDRESSES {organisationId: $orgId}]->(o)
RETURN o.obligationCode AS requirement_id,
       o.title AS requirement,
       o.description AS details,
       o.sourceSection AS article,
       o.priority AS priority,
       collect({
           control: c.controlCode,
           title: c.title,
           status: c.implementationStatus,
           coverage: addr.coverageAssessment,
           gaps: addr.gapAreas
       }) AS addressing_controls
ORDER BY o.obligationCode
```

### 7. Shortest Path from Regulation to Compliance Evidence

"Show me the chain of evidence demonstrating our compliance with GDPR Article 30."

```cypher
MATCH path = shortestPath(
    (r:Regulation {shortTitle: 'GDPR'})
    -[*..6]-
    (task:Task {status: 'completed'})
)
WHERE ANY(o IN nodes(path) WHERE o:Obligation AND o.sourceSection STARTS WITH 'Article 30')
RETURN [node IN nodes(path) |
    CASE
        WHEN node:Regulation THEN {type: 'regulation', title: node.title}
        WHEN node:Obligation THEN {type: 'obligation', code: node.obligationCode, title: node.title}
        WHEN node:Control THEN {type: 'control', code: node.controlCode, status: node.implementationStatus}
        WHEN node:Policy THEN {type: 'policy', title: node.title, status: node.status}
        WHEN node:Task THEN {type: 'task', title: node.title, completedAt: node.completedAt}
        ELSE {type: 'other'}
    END
] AS compliance_chain
```

---

## PostgreSQL Operational Schema

The operational tables in PostgreSQL handle transactional workloads that do not benefit from graph traversal.

```sql
-- ============================================================
-- USERS (full profile and authentication — authoritative store)
-- ============================================================
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    email               VARCHAR(320) NOT NULL,
    display_name        VARCHAR(255) NOT NULL,
    job_title           VARCHAR(255),
    business_unit_id    UUID,
    role                VARCHAR(50) NOT NULL DEFAULT 'viewer',
    password_hash       VARCHAR(255),
    mfa_enabled         BOOLEAN NOT NULL DEFAULT FALSE,
    sso_provider        VARCHAR(50),
    sso_subject_id      VARCHAR(500),
    preferences         JSONB DEFAULT '{}',
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at       TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_role ON users(role);

-- ============================================================
-- ORGANISATIONS
-- ============================================================
CREATE TABLE organisations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(500) NOT NULL,
    slug                VARCHAR(100) NOT NULL UNIQUE,
    industry_id         UUID,
    subscription_tier   VARCHAR(50) DEFAULT 'standard',
    settings            JSONB DEFAULT '{}',
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- WORKFLOW STATE MACHINES (transactional)
-- ============================================================
CREATE TABLE workflow_templates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    name                VARCHAR(255) NOT NULL,
    workflow_type       VARCHAR(50) NOT NULL,
    definition          JSONB NOT NULL,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workflow_instances (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id         UUID NOT NULL REFERENCES workflow_templates(id),
    entity_type         VARCHAR(50) NOT NULL,
    entity_id           UUID NOT NULL,
    current_stage       VARCHAR(100),
    status              VARCHAR(50) NOT NULL DEFAULT 'active',
    execution_log       JSONB DEFAULT '[]',
    started_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wi_entity ON workflow_instances(entity_type, entity_id);
CREATE INDEX idx_wi_status ON workflow_instances(status);

-- ============================================================
-- AUDIT LOG (append-only, partitioned)
-- ============================================================
CREATE TABLE audit_log (
    id                  BIGSERIAL PRIMARY KEY,
    organisation_id     UUID NOT NULL,
    user_id             UUID,
    action              VARCHAR(100) NOT NULL,
    entity_type         VARCHAR(100) NOT NULL,
    entity_id           UUID NOT NULL,
    change_details      JSONB DEFAULT '{}',
    ip_address          INET,
    user_agent          VARCHAR(500),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_log_2026_q1 PARTITION OF audit_log
    FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');
CREATE TABLE audit_log_2026_q2 PARTITION OF audit_log
    FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');
CREATE TABLE audit_log_2026_q3 PARTITION OF audit_log
    FOR VALUES FROM ('2026-07-01') TO ('2026-10-01');
CREATE TABLE audit_log_2026_q4 PARTITION OF audit_log
    FOR VALUES FROM ('2026-10-01') TO ('2027-01-01');

CREATE INDEX idx_al_org ON audit_log(organisation_id);
CREATE INDEX idx_al_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_al_action ON audit_log(action);
CREATE INDEX idx_al_created ON audit_log(created_at);

-- ============================================================
-- NOTIFICATIONS
-- ============================================================
CREATE TABLE notifications (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL,
    user_id             UUID NOT NULL,
    notification_type   VARCHAR(50) NOT NULL,
    title               VARCHAR(500) NOT NULL,
    body                TEXT,
    entity_type         VARCHAR(100),
    entity_id           UUID,
    channel             VARCHAR(50) NOT NULL DEFAULT 'in_app',
    is_read             BOOLEAN NOT NULL DEFAULT FALSE,
    read_at             TIMESTAMPTZ,
    sent_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notif_user ON notifications(user_id, is_read);

-- ============================================================
-- CONTENT SOURCES (integration configuration)
-- ============================================================
CREATE TABLE content_sources (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(500) NOT NULL,
    source_type         VARCHAR(50) NOT NULL,
    provider            VARCHAR(200),
    endpoint_url        VARCHAR(2048),
    source_config       JSONB NOT NULL DEFAULT '{}',
    jurisdiction_ids    UUID[] DEFAULT '{}',
    last_polled_at      TIMESTAMPTZ,
    last_success_at     TIMESTAMPTZ,
    error_count         INTEGER NOT NULL DEFAULT 0,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- EXTERNAL INTEGRATIONS
-- ============================================================
CREATE TABLE external_integrations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    integration_type    VARCHAR(50) NOT NULL,
    name                VARCHAR(255) NOT NULL,
    sync_direction      VARCHAR(20) NOT NULL DEFAULT 'push',
    integration_config  JSONB NOT NULL DEFAULT '{}',
    last_sync_at        TIMESTAMPTZ,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ei_org ON external_integrations(organisation_id);

-- ============================================================
-- EVIDENCE ATTACHMENTS (file storage metadata)
-- ============================================================
CREATE TABLE evidence_attachments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type         VARCHAR(50) NOT NULL,
    entity_id           UUID NOT NULL,
    filename            VARCHAR(500) NOT NULL,
    content_type        VARCHAR(200),
    file_size_bytes     BIGINT,
    storage_path        VARCHAR(2048) NOT NULL,
    document_metadata   JSONB DEFAULT '{}',
    uploaded_by         UUID NOT NULL,
    uploaded_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ea_entity ON evidence_attachments(entity_type, entity_id);

-- ============================================================
-- COMPLIANCE SNAPSHOTS (pre-computed for dashboards)
-- ============================================================
CREATE TABLE compliance_snapshots (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL,
    snapshot_date       DATE NOT NULL,
    snapshot_type       VARCHAR(20) NOT NULL,
    metrics             JSONB NOT NULL,
    -- {
    --     "total_obligations": 450,
    --     "compliant": 320,
    --     "non_compliant": 45,
    --     "in_progress": 60,
    --     "not_assessed": 25,
    --     "compliance_pct": 71.1,
    --     "by_jurisdiction": {...},
    --     "by_topic": {...},
    --     "by_business_unit": {...}
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, snapshot_date, snapshot_type)
);

CREATE INDEX idx_cs_org_date ON compliance_snapshots(organisation_id, snapshot_date);
```

---

## Data Synchronisation Between Neo4j and PostgreSQL

### Sync Strategy

Data flows between the two databases via change data capture (CDC) and application-level dual writes.

```python
# Application-level sync service
class GraphSyncService:
    """Keeps Neo4j knowledge graph in sync with PostgreSQL operational data."""

    async def on_regulation_created(self, regulation: dict):
        """When a regulation is created in PostgreSQL, mirror to Neo4j."""
        async with self.neo4j_driver.session() as session:
            await session.run("""
                MERGE (r:Regulation {id: $id})
                SET r.title = $title,
                    r.shortTitle = $shortTitle,
                    r.regulationType = $regulationType,
                    r.status = $status,
                    r.publicationDate = date($publicationDate),
                    r.effectiveDate = date($effectiveDate),
                    r.urgency = $urgency,
                    r.createdAt = datetime()
                WITH r
                UNWIND $jurisdictionIds AS jId
                MATCH (j:Jurisdiction {id: jId})
                MERGE (r)-[:APPLIES_IN]->(j)
                WITH r
                MATCH (rb:RegulatoryBody {id: $regulatoryBodyId})
                MERGE (r)-[:ISSUED_BY]->(rb)
            """, **regulation)

    async def on_obligation_control_mapped(self, mapping: dict):
        """When an obligation-control mapping is created, add the graph relationship."""
        async with self.neo4j_driver.session() as session:
            await session.run("""
                MATCH (c:Control {id: $controlId})
                MATCH (o:Obligation {id: $obligationId})
                MERGE (c)-[addr:ADDRESSES {organisationId: $organisationId}]->(o)
                SET addr.coverageAssessment = $coverageAssessment,
                    addr.mappingStatus = $mappingStatus,
                    addr.mappedBy = $mappedBy,
                    addr.confirmedAt = datetime(),
                    addr.notes = $notes,
                    addr.aiSuggested = $aiSuggested,
                    addr.aiConfidence = $aiConfidence
            """, **mapping)

    async def rebuild_graph(self):
        """Full graph rebuild from PostgreSQL source data."""
        # Clear and rebuild in a transaction
        # Used for disaster recovery or schema migration
        async with self.neo4j_driver.session() as session:
            await session.run("MATCH (n) DETACH DELETE n")
            # Rebuild from PostgreSQL queries...
            # Jurisdictions, then regulatory bodies, then regulations,
            # then obligations, then controls, then mappings...
```

### Consistency Model

- **PostgreSQL is the system of record** for all entities. Neo4j is a derived view optimized for graph traversal.
- **Writes go to PostgreSQL first**, then are replicated to Neo4j via async sync. If Neo4j is temporarily unavailable, the application continues operating with degraded graph query capability.
- **Full graph rebuild** from PostgreSQL is possible and should be tested monthly. Recovery time depends on data volume but is typically under 30 minutes for datasets under 10 million nodes.
- **Conflict resolution**: PostgreSQL always wins. If data diverges, the Neo4j graph is rebuilt from PostgreSQL.

---

## Pros and Cons

### Pros

1. **Traceability queries are orders of magnitude faster.** The core compliance question --- "show me the full chain from regulation through obligation through control through policy through task" --- requires 5+ relational joins but is a direct pointer traversal in Neo4j. At scale (millions of regulations, millions of obligations, millions of mappings), this difference is dramatic: Neo4j traverses in constant time per hop regardless of dataset size, while relational joins slow down as tables grow.

2. **Impact analysis is a natural graph operation.** "What is the blast radius if this regulation changes?" is a breadth-first traversal from the regulation node outward through obligations, controls, policies, users, and business units. Neo4j's variable-length path matching (`-[*1..5]->`) handles this elegantly, while SQL requires recursive CTEs or multiple sequential queries.

3. **Semantic similarity and cross-regulation mapping are graph-native.** The RELATED_TO relationship between obligations from different regulations creates a semantic network that powers cross-regulation analysis. "Which GDPR obligations overlap with CCPA obligations?" is a direct graph pattern match. In a relational model, this requires pre-computing and storing similarity scores in a junction table.

4. **Natural language Q&A maps directly to Cypher.** An LLM can translate compliance questions into Cypher queries more naturally than into multi-join SQL, because the graph model mirrors how compliance professionals think about relationships. "Which controls address DORA Article 17 and what are the gaps?" maps almost literally to Cypher.

5. **Knowledge graph supports AI-powered compliance.** The regulatory knowledge graph can be exposed via Neo4j's Graph Data Science library for community detection (finding clusters of related regulations), similarity algorithms (finding obligations that should be addressed by the same control), and path analysis (finding the shortest path to compliance evidence).

6. **PostgreSQL handles operational workloads efficiently.** Workflow state machines, authentication, audit logs, and notifications are transactional workloads that PostgreSQL handles well. Keeping these in PostgreSQL avoids forcing graph patterns onto inherently tabular data.

### Cons

1. **Dual-database operational complexity.** Running Neo4j and PostgreSQL means two databases to back up, monitor, patch, scale, and troubleshoot. The team needs expertise in both Cypher and SQL. Connection pooling, failover, and disaster recovery must be planned for both systems independently.

2. **Data consistency between databases is eventually consistent.** When a regulation is created in PostgreSQL, there is a window before it appears in Neo4j. If a user creates an obligation and immediately queries the traceability graph, the obligation may not be visible in Neo4j yet. This requires either synchronous dual writes (adding latency) or accepting eventual consistency (adding UX complexity).

3. **Neo4j licensing costs.** Neo4j Community Edition is free but lacks features needed for production: online backup, clustering, role-based access control, and CDC. Neo4j Enterprise requires a commercial license. Neo4j Aura (cloud) pricing scales with database size and query volume. For a multi-tenant RCM platform with millions of nodes, this is a significant cost.

4. **Graph database expertise is scarce.** Most development teams are proficient with SQL and relational databases. Cypher expertise, graph data modeling, and Neo4j administration are specialized skills. Hiring and training costs are higher than for a PostgreSQL-only stack.

5. **Write throughput is lower than PostgreSQL.** Neo4j's write performance for bulk ingestion (e.g., loading 10,000 regulations from a content feed) is substantially lower than PostgreSQL's COPY command or bulk INSERT. The ingestion pipeline must be carefully designed, potentially batching graph writes or using Neo4j's bulk import tools.

6. **Full graph rebuild from PostgreSQL is not instant.** If the Neo4j database is corrupted or needs a schema migration, rebuilding from PostgreSQL takes time proportional to the data volume. For a large deployment with millions of nodes and relationships, this could take hours, during which graph queries are unavailable.

7. **Overkill for small deployments.** A mid-market RCM platform serving 50 organisations with 10,000 regulations does not need a graph database. The relational join performance is adequate at this scale. The graph advantage only becomes compelling at enterprise scale with complex traceability requirements.

---

## Technology Recommendations

| Component | Recommendation | Rationale |
|-----------|---------------|-----------|
| Graph database | Neo4j 5.x Enterprise or Neo4j Aura | Full graph database with GDS library for analytics |
| Relational database | PostgreSQL 16+ | Operational data, workflows, audit logs |
| Graph query | Cypher via Neo4j Bolt driver | Native graph query language |
| Sync layer | Debezium CDC + Kafka | Reliable CDC from PostgreSQL to Neo4j sync workers |
| Vector search | Neo4j GDS or pgvector | GDS for graph-context vectors; pgvector for standalone |
| API layer | GraphQL (Apollo/Hasura) | Natural fit for graph-shaped data; query both backends |
| Full-text search | OpenSearch or Neo4j full-text indexes | OpenSearch for production multi-language search |
| Caching | Redis | Session state, dashboard metrics cache |
| Monitoring | Grafana + Neo4j Ops Manager | Both database systems need independent monitoring |

---

## Migration and Scaling Considerations

### Initial Deployment (MVP)
- Start with PostgreSQL only (per Suggestion 1 or 3)
- Evaluate graph requirements after the relational model is proven
- If traceability queries become a bottleneck or compliance teams need ad hoc graph exploration, introduce Neo4j
- This avoids premature complexity and validates the domain model first

### Growth Phase: Introducing Neo4j
- Deploy Neo4j alongside PostgreSQL when:
  - Traceability queries involving 5+ joins consistently exceed acceptable latency
  - Natural language Q&A feature requires graph-shaped query patterns
  - Cross-regulation analysis at scale becomes a product requirement
- Initial sync: bulk import from PostgreSQL into Neo4j graph
- Ongoing sync: Debezium CDC from PostgreSQL -> Kafka -> Neo4j sync workers
- Start with read-only Neo4j use; PostgreSQL remains the write path

### Enterprise Scale
- Neo4j causal clustering (3+ core servers) for high availability
- Multi-region Neo4j deployment with read replicas per region
- Neo4j Fabric for federated queries across per-tenant graph databases (large enterprise tenants get dedicated graph instances)
- Graph-specific analytics pipeline using Neo4j Graph Data Science library for:
  - Community detection: finding clusters of related regulations
  - Similarity: AI-suggested obligation-control mappings
  - Centrality: identifying which controls are most critical (highest betweenness centrality in the compliance graph)
  - Path analysis: finding all paths from a regulatory change to affected business processes

### Migration Path
- **From relational to graph**: Export relational data via ETL scripts that transform rows and join tables into nodes and relationships. The many-to-many tables (obligation_control_mappings, regulation_topics, regulation_jurisdictions) map directly to graph relationships.
- **From graph back to relational**: If Neo4j proves unnecessary, the sync layer is removed and the relational tables continue operating as before. No data loss, since PostgreSQL was always the source of truth.
- **From graph to graph**: If Neo4j licensing is prohibitive, alternatives include Apache AGE (PostgreSQL extension for graph queries), Amazon Neptune, or ArangoDB. The Cypher query language is portable across Neo4j and AGE.

### Apache AGE Alternative

For teams that want graph query capabilities without a separate database, Apache AGE is a PostgreSQL extension that adds Cypher query support directly within PostgreSQL.

```sql
-- Apache AGE: graph queries within PostgreSQL
-- No separate database needed

-- Load the extension
CREATE EXTENSION IF NOT EXISTS age;
SET search_path = ag_catalog;

-- Create the compliance graph
SELECT create_graph('compliance');

-- Create nodes
SELECT * FROM cypher('compliance', $$
    CREATE (:Regulation {
        id: 'reg-uuid',
        title: 'DORA',
        status: 'active'
    })
$$) as (v agtype);

-- Query relationships
SELECT * FROM cypher('compliance', $$
    MATCH (r:Regulation {title: 'DORA'})
        <-[:DERIVED_FROM]-(o:Obligation)
        <-[:ADDRESSES]-(c:Control)
    RETURN r.title, o.obligationCode, c.controlCode
$$) as (regulation agtype, obligation agtype, control agtype);
```

This provides a stepping stone: start with AGE in PostgreSQL for graph queries, and migrate to standalone Neo4j only if AGE's performance or feature set becomes limiting. This significantly reduces the initial operational complexity while providing graph query capabilities from day one.
