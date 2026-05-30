# Data Model Suggestion 1: Normalized Relational Database (PostgreSQL)

> Project: Regulatory Change Management (431)
> Pattern: Fully Normalized Relational (3NF+)
> Database: PostgreSQL 16+
> Generated: 2026-05-25

---

## Rationale

A normalized relational model is the natural starting point for a regulatory change management platform. The domain has well-defined entities with clear relationships: regulations belong to jurisdictions, obligations derive from regulations, obligations map to controls and policies, impact assessments follow structured workflows, and tasks track remediation activities. These relationships are stable, query-heavy, and require strict referential integrity --- exactly the workload relational databases are optimized for.

PostgreSQL is the recommended engine because it provides:
- ACID compliance essential for audit trails and regulatory evidence
- Row-level security for multi-tenant isolation and role-based access
- Full-text search with tsvector/tsquery for regulatory text search
- pg_trgm for fuzzy matching across regulation titles and obligation descriptions
- Mature partitioning for time-series audit data
- pgvector extension for semantic similarity search on obligation embeddings

---

## Complete Schema Definition

### 1. Core Reference Tables

```sql
-- ============================================================
-- JURISDICTIONS
-- Hierarchical jurisdiction tree (e.g., EU > Germany > Bavaria)
-- ============================================================
CREATE TABLE jurisdictions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id           UUID REFERENCES jurisdictions(id),
    code                VARCHAR(20) NOT NULL UNIQUE,       -- ISO 3166-1/2 or custom
    name                VARCHAR(255) NOT NULL,
    jurisdiction_type   VARCHAR(50) NOT NULL,               -- 'supranational','country','state','province','city','agency'
    iso_country_code    CHAR(2),                            -- ISO 3166-1 alpha-2
    iso_subdivision     VARCHAR(10),                        -- ISO 3166-2
    timezone            VARCHAR(50),
    language_codes      VARCHAR(10)[] DEFAULT '{}',         -- BCP 47 language tags
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdictions_parent ON jurisdictions(parent_id);
CREATE INDEX idx_jurisdictions_code ON jurisdictions(code);
CREATE INDEX idx_jurisdictions_type ON jurisdictions(jurisdiction_type);

-- ============================================================
-- REGULATORY BODIES
-- Agencies, commissions, and standard-setting organisations
-- ============================================================
CREATE TABLE regulatory_bodies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    name                VARCHAR(500) NOT NULL,
    abbreviation        VARCHAR(50),
    body_type           VARCHAR(50) NOT NULL,               -- 'government_agency','standard_body','self_regulatory'
    website_url         VARCHAR(2048),
    feed_url            VARCHAR(2048),                      -- RSS/Atom feed URL
    api_endpoint        VARCHAR(2048),                      -- API base URL
    content_license     VARCHAR(100),                       -- 'public_domain','cc_by','proprietary'
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_regulatory_bodies_jurisdiction ON regulatory_bodies(jurisdiction_id);
CREATE INDEX idx_regulatory_bodies_type ON regulatory_bodies(body_type);

-- ============================================================
-- INDUSTRY VERTICALS
-- Sectors that regulations may apply to
-- ============================================================
CREATE TABLE industry_verticals (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code                VARCHAR(20) NOT NULL UNIQUE,       -- 'fin_services','healthcare','energy'
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    naics_codes         VARCHAR(10)[] DEFAULT '{}',         -- NAICS industry codes
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- REGULATORY TOPICS / TAXONOMY
-- Hierarchical topic classification for regulations
-- ============================================================
CREATE TABLE regulatory_topics (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id           UUID REFERENCES regulatory_topics(id),
    code                VARCHAR(50) NOT NULL UNIQUE,
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_regulatory_topics_parent ON regulatory_topics(parent_id);
```

### 2. Regulatory Content Tables

```sql
-- ============================================================
-- REGULATIONS
-- The master record for each law, rule, standard, or guideline
-- ============================================================
CREATE TABLE regulations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulatory_body_id  UUID NOT NULL REFERENCES regulatory_bodies(id),
    external_id         VARCHAR(500),                       -- ID from source system (e.g., FR doc number)
    title               VARCHAR(2000) NOT NULL,
    short_title         VARCHAR(500),
    regulation_type     VARCHAR(50) NOT NULL,               -- 'law','regulation','rule','guidance','standard','directive'
    status              VARCHAR(50) NOT NULL DEFAULT 'active',  -- 'proposed','final','active','superseded','repealed'
    summary             TEXT,
    full_text           TEXT,                                -- Complete regulatory text
    full_text_url       VARCHAR(2048),                      -- Link to official text
    publication_date    DATE,
    effective_date      DATE,
    expiry_date         DATE,
    comment_period_end  DATE,                               -- For proposed rules
    source_feed         VARCHAR(100),                       -- 'federal_register','eur_lex','manual'
    source_language     VARCHAR(10),                        -- BCP 47 language tag
    urgency             VARCHAR(20) DEFAULT 'normal',       -- 'critical','high','normal','low','informational'
    supersedes_id       UUID REFERENCES regulations(id),    -- Points to the regulation this replaces
    parent_regulation_id UUID REFERENCES regulations(id),   -- For amendments referencing parent
    search_vector       TSVECTOR,                           -- Full-text search index
    embedding           VECTOR(1536),                       -- Semantic embedding (pgvector)
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    ingested_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    ingested_by         VARCHAR(100) DEFAULT 'system'       -- 'system','manual','api'
);

CREATE INDEX idx_regulations_body ON regulations(regulatory_body_id);
CREATE INDEX idx_regulations_status ON regulations(status);
CREATE INDEX idx_regulations_type ON regulations(regulation_type);
CREATE INDEX idx_regulations_effective_date ON regulations(effective_date);
CREATE INDEX idx_regulations_publication_date ON regulations(publication_date);
CREATE INDEX idx_regulations_external_id ON regulations(external_id);
CREATE INDEX idx_regulations_search ON regulations USING GIN(search_vector);
CREATE INDEX idx_regulations_embedding ON regulations USING ivfflat(embedding vector_cosine_ops);

-- Trigger to maintain search vector
CREATE OR REPLACE FUNCTION update_regulation_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector := 
        setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.short_title, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.summary, '')), 'B') ||
        setweight(to_tsvector('english', COALESCE(NEW.full_text, '')), 'C');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_regulation_search_vector
    BEFORE INSERT OR UPDATE OF title, short_title, summary, full_text
    ON regulations
    FOR EACH ROW EXECUTE FUNCTION update_regulation_search_vector();

-- ============================================================
-- REGULATION JURISDICTIONS (many-to-many)
-- A regulation can apply to multiple jurisdictions
-- ============================================================
CREATE TABLE regulation_jurisdictions (
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    PRIMARY KEY (regulation_id, jurisdiction_id)
);

-- ============================================================
-- REGULATION TOPICS (many-to-many)
-- ============================================================
CREATE TABLE regulation_topics (
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    topic_id            UUID NOT NULL REFERENCES regulatory_topics(id),
    relevance_score     NUMERIC(3,2),                      -- AI-assigned relevance 0.00-1.00
    PRIMARY KEY (regulation_id, topic_id)
);

-- ============================================================
-- REGULATION INDUSTRIES (many-to-many)
-- ============================================================
CREATE TABLE regulation_industries (
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    industry_id         UUID NOT NULL REFERENCES industry_verticals(id),
    PRIMARY KEY (regulation_id, industry_id)
);

-- ============================================================
-- REGULATION VERSIONS
-- Track amendments, corrections, and revisions
-- ============================================================
CREATE TABLE regulation_versions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    version_number      INTEGER NOT NULL,
    change_type         VARCHAR(50) NOT NULL,               -- 'original','amendment','correction','recodification'
    change_summary      TEXT,
    full_text_diff      TEXT,                               -- Diff from previous version
    effective_date      DATE,
    publication_date    DATE,
    source_url          VARCHAR(2048),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (regulation_id, version_number)
);

CREATE INDEX idx_regulation_versions_regulation ON regulation_versions(regulation_id);
```

### 3. Obligation Management Tables

```sql
-- ============================================================
-- OBLIGATIONS
-- Individual requirements extracted from regulations
-- ============================================================
CREATE TABLE obligations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID NOT NULL REFERENCES regulations(id),
    obligation_code     VARCHAR(100) NOT NULL,              -- Human-readable identifier
    title               VARCHAR(1000) NOT NULL,
    description         TEXT NOT NULL,
    obligation_type     VARCHAR(50) NOT NULL,               -- 'requirement','prohibition','disclosure','reporting','record_keeping'
    source_text         TEXT,                               -- Exact text from regulation
    source_section      VARCHAR(200),                       -- Article/section/paragraph reference
    status              VARCHAR(50) NOT NULL DEFAULT 'active',  -- 'draft','active','under_review','retired','superseded'
    priority            VARCHAR(20) DEFAULT 'medium',       -- 'critical','high','medium','low'
    compliance_deadline DATE,
    recurring_frequency VARCHAR(50),                        -- 'one_time','daily','weekly','monthly','quarterly','annually'
    next_due_date       DATE,
    extraction_method   VARCHAR(50) DEFAULT 'manual',       -- 'manual','ai_extracted','api_imported'
    ai_confidence_score NUMERIC(3,2),                       -- AI extraction confidence 0.00-1.00
    embedding           VECTOR(1536),                       -- For semantic similarity search
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID,                               -- References users table
    UNIQUE (regulation_id, obligation_code)
);

CREATE INDEX idx_obligations_regulation ON obligations(regulation_id);
CREATE INDEX idx_obligations_status ON obligations(status);
CREATE INDEX idx_obligations_type ON obligations(obligation_type);
CREATE INDEX idx_obligations_deadline ON obligations(compliance_deadline);
CREATE INDEX idx_obligations_next_due ON obligations(next_due_date);
CREATE INDEX idx_obligations_embedding ON obligations USING ivfflat(embedding vector_cosine_ops);

-- ============================================================
-- OBLIGATION DEPENDENCIES
-- Some obligations depend on or relate to others
-- ============================================================
CREATE TABLE obligation_dependencies (
    parent_obligation_id UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    child_obligation_id  UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    dependency_type      VARCHAR(50) NOT NULL,              -- 'prerequisite','related','supersedes','conflicts_with'
    notes               TEXT,
    PRIMARY KEY (parent_obligation_id, child_obligation_id),
    CHECK (parent_obligation_id != child_obligation_id)
);
```

### 4. Organisational Structure and Control Framework

```sql
-- ============================================================
-- ORGANISATIONS (tenants for multi-tenant deployment)
-- ============================================================
CREATE TABLE organisations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(500) NOT NULL,
    slug                VARCHAR(100) NOT NULL UNIQUE,
    industry_id         UUID REFERENCES industry_verticals(id),
    subscription_tier   VARCHAR(50) DEFAULT 'standard',
    settings            JSONB DEFAULT '{}',
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- BUSINESS UNITS
-- ============================================================
CREATE TABLE business_units (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    parent_id           UUID REFERENCES business_units(id),
    name                VARCHAR(255) NOT NULL,
    code                VARCHAR(50),
    description         TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_business_units_org ON business_units(organisation_id);
CREATE INDEX idx_business_units_parent ON business_units(parent_id);

-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    email               VARCHAR(320) NOT NULL,
    display_name        VARCHAR(255) NOT NULL,
    job_title           VARCHAR(255),
    business_unit_id    UUID REFERENCES business_units(id),
    role                VARCHAR(50) NOT NULL DEFAULT 'viewer',  -- 'admin','compliance_officer','business_owner','reviewer','viewer'
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at       TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_business_unit ON users(business_unit_id);
CREATE INDEX idx_users_role ON users(role);

-- ============================================================
-- CONTROL FRAMEWORKS
-- NIST CSF, ISO 27001, SOC 2, custom frameworks
-- ============================================================
CREATE TABLE control_frameworks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID REFERENCES organisations(id),  -- NULL for global/standard frameworks
    name                VARCHAR(500) NOT NULL,
    version             VARCHAR(50),
    framework_type      VARCHAR(50) NOT NULL,               -- 'standard','custom','derived'
    source_standard     VARCHAR(100),                       -- 'nist_csf_2.0','iso_27001_2022','soc2','oscal'
    description         TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_control_frameworks_org ON control_frameworks(organisation_id);

-- ============================================================
-- CONTROLS
-- Individual controls within a framework
-- ============================================================
CREATE TABLE controls (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    framework_id        UUID NOT NULL REFERENCES control_frameworks(id) ON DELETE CASCADE,
    parent_id           UUID REFERENCES controls(id),
    control_code        VARCHAR(100) NOT NULL,              -- e.g., 'AC-2', 'A.5.1'
    title               VARCHAR(1000) NOT NULL,
    description         TEXT,
    control_type        VARCHAR(50),                        -- 'preventive','detective','corrective','compensating'
    implementation_status VARCHAR(50) DEFAULT 'not_implemented', -- 'not_implemented','planned','partial','implemented','not_applicable'
    owner_user_id       UUID REFERENCES users(id),
    testing_frequency   VARCHAR(50),                        -- 'continuous','quarterly','annually'
    last_tested_at      TIMESTAMPTZ,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (framework_id, control_code)
);

CREATE INDEX idx_controls_framework ON controls(framework_id);
CREATE INDEX idx_controls_parent ON controls(parent_id);
CREATE INDEX idx_controls_owner ON controls(owner_user_id);
CREATE INDEX idx_controls_status ON controls(implementation_status);

-- ============================================================
-- POLICIES
-- Internal policy documents
-- ============================================================
CREATE TABLE policies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    title               VARCHAR(1000) NOT NULL,
    policy_code         VARCHAR(100),
    version             VARCHAR(50) NOT NULL DEFAULT '1.0',
    status              VARCHAR(50) NOT NULL DEFAULT 'draft', -- 'draft','under_review','approved','published','retired'
    summary             TEXT,
    content             TEXT,                               -- Full policy text
    document_url        VARCHAR(2048),                      -- Link to document management system
    owner_user_id       UUID REFERENCES users(id),
    approver_user_id    UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,
    effective_date      DATE,
    review_date         DATE,                               -- Next review date
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organisation_id);
CREATE INDEX idx_policies_status ON policies(status);
CREATE INDEX idx_policies_owner ON policies(owner_user_id);
CREATE INDEX idx_policies_review_date ON policies(review_date);
```

### 5. Obligation-to-Control-to-Policy Mapping (Traceability)

```sql
-- ============================================================
-- OBLIGATION_CONTROL_MAPPINGS
-- Links obligations to the controls that address them
-- ============================================================
CREATE TABLE obligation_control_mappings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    obligation_id       UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    control_id          UUID NOT NULL REFERENCES controls(id) ON DELETE CASCADE,
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    mapping_status      VARCHAR(50) NOT NULL DEFAULT 'proposed', -- 'proposed','confirmed','rejected','needs_review'
    coverage_assessment VARCHAR(50) DEFAULT 'unknown',     -- 'full','partial','gap','not_applicable'
    notes               TEXT,
    mapped_by           UUID REFERENCES users(id),
    confirmed_by        UUID REFERENCES users(id),
    confirmed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (obligation_id, control_id, organisation_id)
);

CREATE INDEX idx_ocm_obligation ON obligation_control_mappings(obligation_id);
CREATE INDEX idx_ocm_control ON obligation_control_mappings(control_id);
CREATE INDEX idx_ocm_org ON obligation_control_mappings(organisation_id);
CREATE INDEX idx_ocm_status ON obligation_control_mappings(mapping_status);
CREATE INDEX idx_ocm_coverage ON obligation_control_mappings(coverage_assessment);

-- ============================================================
-- OBLIGATION_POLICY_MAPPINGS
-- Links obligations to the policies that implement them
-- ============================================================
CREATE TABLE obligation_policy_mappings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    obligation_id       UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    policy_id           UUID NOT NULL REFERENCES policies(id) ON DELETE CASCADE,
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    mapping_status      VARCHAR(50) NOT NULL DEFAULT 'proposed',
    coverage_assessment VARCHAR(50) DEFAULT 'unknown',
    notes               TEXT,
    mapped_by           UUID REFERENCES users(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (obligation_id, policy_id, organisation_id)
);

CREATE INDEX idx_opm_obligation ON obligation_policy_mappings(obligation_id);
CREATE INDEX idx_opm_policy ON obligation_policy_mappings(policy_id);
CREATE INDEX idx_opm_org ON obligation_policy_mappings(organisation_id);

-- ============================================================
-- CONTROL_POLICY_MAPPINGS
-- Links controls to the policies that describe them
-- ============================================================
CREATE TABLE control_policy_mappings (
    control_id          UUID NOT NULL REFERENCES controls(id) ON DELETE CASCADE,
    policy_id           UUID NOT NULL REFERENCES policies(id) ON DELETE CASCADE,
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (control_id, policy_id)
);
```

### 6. Impact Assessment and Workflow Tables

```sql
-- ============================================================
-- IMPACT_ASSESSMENTS
-- Formal evaluation of how a regulatory change affects the organisation
-- ============================================================
CREATE TABLE impact_assessments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID NOT NULL REFERENCES regulations(id),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    assessment_code     VARCHAR(100) NOT NULL,
    title               VARCHAR(1000) NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'pending', -- 'pending','in_progress','under_review','approved','rejected','closed'
    priority            VARCHAR(20) DEFAULT 'medium',
    overall_impact      VARCHAR(50),                        -- 'none','low','medium','high','critical'
    ai_impact_score     NUMERIC(5,2),                       -- AI-generated impact score 0-100
    ai_impact_summary   TEXT,                               -- AI-generated assessment narrative
    human_summary       TEXT,                               -- Human reviewer summary
    affected_business_units TEXT[],                         -- Array of business unit IDs affected
    estimated_effort_hours NUMERIC(8,1),
    estimated_cost      NUMERIC(12,2),
    currency_code       CHAR(3) DEFAULT 'USD',
    due_date            DATE,
    assigned_to         UUID REFERENCES users(id),
    reviewed_by         UUID REFERENCES users(id),
    approved_by         UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (regulation_id, organisation_id, assessment_code)
);

CREATE INDEX idx_ia_regulation ON impact_assessments(regulation_id);
CREATE INDEX idx_ia_org ON impact_assessments(organisation_id);
CREATE INDEX idx_ia_status ON impact_assessments(status);
CREATE INDEX idx_ia_priority ON impact_assessments(priority);
CREATE INDEX idx_ia_assigned ON impact_assessments(assigned_to);
CREATE INDEX idx_ia_due_date ON impact_assessments(due_date);

-- ============================================================
-- IMPACT_ASSESSMENT_QUESTIONS
-- Structured questionnaire for impact evaluation
-- ============================================================
CREATE TABLE impact_assessment_questions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID REFERENCES organisations(id),  -- NULL for global templates
    question_text       TEXT NOT NULL,
    question_type       VARCHAR(50) NOT NULL,               -- 'yes_no','scale_1_5','free_text','multi_select'
    category            VARCHAR(100),                       -- 'operational','financial','legal','reputational','technology'
    display_order       INTEGER NOT NULL DEFAULT 0,
    is_required         BOOLEAN NOT NULL DEFAULT TRUE,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- IMPACT_ASSESSMENT_RESPONSES
-- Answers to questionnaire items
-- ============================================================
CREATE TABLE impact_assessment_responses (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id       UUID NOT NULL REFERENCES impact_assessments(id) ON DELETE CASCADE,
    question_id         UUID NOT NULL REFERENCES impact_assessment_questions(id),
    respondent_id       UUID NOT NULL REFERENCES users(id),
    response_value      TEXT,
    response_score      NUMERIC(5,2),
    notes               TEXT,
    responded_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (assessment_id, question_id, respondent_id)
);

CREATE INDEX idx_iar_assessment ON impact_assessment_responses(assessment_id);

-- ============================================================
-- IMPACT_ASSESSMENT_BUSINESS_UNITS
-- Which business units are affected
-- ============================================================
CREATE TABLE impact_assessment_business_units (
    assessment_id       UUID NOT NULL REFERENCES impact_assessments(id) ON DELETE CASCADE,
    business_unit_id    UUID NOT NULL REFERENCES business_units(id),
    impact_level        VARCHAR(20),                        -- 'none','low','medium','high','critical'
    notes               TEXT,
    PRIMARY KEY (assessment_id, business_unit_id)
);

-- ============================================================
-- WORKFLOW_TEMPLATES
-- Configurable multi-stage approval processes
-- ============================================================
CREATE TABLE workflow_templates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    workflow_type       VARCHAR(50) NOT NULL,               -- 'impact_assessment','policy_review','obligation_review','remediation'
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- WORKFLOW_STAGES
-- Ordered steps within a workflow template
-- ============================================================
CREATE TABLE workflow_stages (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id         UUID NOT NULL REFERENCES workflow_templates(id) ON DELETE CASCADE,
    stage_order         INTEGER NOT NULL,
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    stage_type          VARCHAR(50) NOT NULL,               -- 'review','approval','notification','auto_action'
    assignee_role       VARCHAR(50),                        -- Role required for this stage
    sla_hours           INTEGER,                            -- Hours allowed for this stage
    auto_escalate       BOOLEAN NOT NULL DEFAULT FALSE,
    escalation_user_id  UUID REFERENCES users(id),
    UNIQUE (template_id, stage_order)
);

-- ============================================================
-- WORKFLOW_INSTANCES
-- Active workflow executions
-- ============================================================
CREATE TABLE workflow_instances (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id         UUID NOT NULL REFERENCES workflow_templates(id),
    entity_type         VARCHAR(50) NOT NULL,               -- 'impact_assessment','policy','obligation'
    entity_id           UUID NOT NULL,                      -- Polymorphic reference
    current_stage_id    UUID REFERENCES workflow_stages(id),
    status              VARCHAR(50) NOT NULL DEFAULT 'active', -- 'active','completed','cancelled','paused'
    started_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wi_template ON workflow_instances(template_id);
CREATE INDEX idx_wi_entity ON workflow_instances(entity_type, entity_id);
CREATE INDEX idx_wi_status ON workflow_instances(status);

-- ============================================================
-- WORKFLOW_STEP_COMPLETIONS
-- Record of each step completion in a workflow
-- ============================================================
CREATE TABLE workflow_step_completions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id         UUID NOT NULL REFERENCES workflow_instances(id) ON DELETE CASCADE,
    stage_id            UUID NOT NULL REFERENCES workflow_stages(id),
    completed_by        UUID NOT NULL REFERENCES users(id),
    action_taken        VARCHAR(50) NOT NULL,               -- 'approved','rejected','returned','escalated'
    comments            TEXT,
    completed_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wsc_instance ON workflow_step_completions(instance_id);
```

### 7. Task and Remediation Tables

```sql
-- ============================================================
-- REMEDIATION_TASKS
-- Actions required to achieve compliance
-- ============================================================
CREATE TABLE remediation_tasks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    assessment_id       UUID REFERENCES impact_assessments(id),
    obligation_id       UUID REFERENCES obligations(id),
    title               VARCHAR(1000) NOT NULL,
    description         TEXT,
    task_type           VARCHAR(50) NOT NULL,               -- 'policy_update','control_implementation','process_change','training','system_change'
    status              VARCHAR(50) NOT NULL DEFAULT 'open', -- 'open','in_progress','blocked','under_review','completed','cancelled'
    priority            VARCHAR(20) DEFAULT 'medium',
    assigned_to         UUID REFERENCES users(id),
    assigned_by         UUID REFERENCES users(id),
    due_date            DATE,
    completed_at        TIMESTAMPTZ,
    estimated_hours     NUMERIC(6,1),
    actual_hours        NUMERIC(6,1),
    external_ticket_id  VARCHAR(200),                       -- Jira/ServiceNow ticket ID
    external_ticket_url VARCHAR(2048),
    escalation_count    INTEGER NOT NULL DEFAULT 0,
    last_escalated_at   TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tasks_org ON remediation_tasks(organisation_id);
CREATE INDEX idx_tasks_assessment ON remediation_tasks(assessment_id);
CREATE INDEX idx_tasks_obligation ON remediation_tasks(obligation_id);
CREATE INDEX idx_tasks_status ON remediation_tasks(status);
CREATE INDEX idx_tasks_assigned ON remediation_tasks(assigned_to);
CREATE INDEX idx_tasks_due_date ON remediation_tasks(due_date);
CREATE INDEX idx_tasks_external ON remediation_tasks(external_ticket_id);

-- ============================================================
-- TASK_COMMENTS
-- Discussion thread on remediation tasks
-- ============================================================
CREATE TABLE task_comments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id             UUID NOT NULL REFERENCES remediation_tasks(id) ON DELETE CASCADE,
    author_id           UUID NOT NULL REFERENCES users(id),
    comment_text        TEXT NOT NULL,
    is_internal         BOOLEAN NOT NULL DEFAULT FALSE,     -- Internal notes vs. visible comments
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_task_comments_task ON task_comments(task_id);

-- ============================================================
-- TASK_ATTACHMENTS
-- Evidence documents attached to tasks
-- ============================================================
CREATE TABLE task_attachments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id             UUID NOT NULL REFERENCES remediation_tasks(id) ON DELETE CASCADE,
    filename            VARCHAR(500) NOT NULL,
    content_type        VARCHAR(200),
    file_size_bytes     BIGINT,
    storage_path        VARCHAR(2048) NOT NULL,             -- S3/GCS path
    uploaded_by         UUID NOT NULL REFERENCES users(id),
    uploaded_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_task_attachments_task ON task_attachments(task_id);
```

### 8. Audit Trail and Reporting Tables

```sql
-- ============================================================
-- AUDIT_LOG
-- Immutable record of all significant actions in the system
-- ============================================================
CREATE TABLE audit_log (
    id                  BIGSERIAL PRIMARY KEY,
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    user_id             UUID REFERENCES users(id),          -- NULL for system actions
    action              VARCHAR(100) NOT NULL,              -- 'obligation.created','assessment.approved','task.completed'
    entity_type         VARCHAR(100) NOT NULL,              -- 'regulation','obligation','impact_assessment','task','policy','control'
    entity_id           UUID NOT NULL,
    old_values          JSONB,                              -- Previous state (for updates)
    new_values          JSONB,                              -- New state
    ip_address          INET,
    user_agent          VARCHAR(500),
    metadata            JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE audit_log_2026_01 PARTITION OF audit_log
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE audit_log_2026_02 PARTITION OF audit_log
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... additional monthly partitions created by automation

CREATE INDEX idx_audit_log_org ON audit_log(organisation_id);
CREATE INDEX idx_audit_log_user ON audit_log(user_id);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_action ON audit_log(action);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);

-- ============================================================
-- COMPLIANCE_SNAPSHOTS
-- Point-in-time compliance status for reporting
-- ============================================================
CREATE TABLE compliance_snapshots (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    snapshot_date       DATE NOT NULL,
    snapshot_type       VARCHAR(50) NOT NULL,               -- 'daily','weekly','monthly','quarterly'
    total_obligations   INTEGER NOT NULL DEFAULT 0,
    compliant_count     INTEGER NOT NULL DEFAULT 0,
    non_compliant_count INTEGER NOT NULL DEFAULT 0,
    in_progress_count   INTEGER NOT NULL DEFAULT 0,
    not_assessed_count  INTEGER NOT NULL DEFAULT 0,
    compliance_pct      NUMERIC(5,2),
    open_tasks          INTEGER NOT NULL DEFAULT 0,
    overdue_tasks       INTEGER NOT NULL DEFAULT 0,
    jurisdiction_breakdown JSONB DEFAULT '{}',              -- Compliance by jurisdiction
    topic_breakdown     JSONB DEFAULT '{}',                 -- Compliance by topic
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, snapshot_date, snapshot_type)
);

CREATE INDEX idx_snapshots_org_date ON compliance_snapshots(organisation_id, snapshot_date);

-- ============================================================
-- NOTIFICATIONS
-- Alert and notification records
-- ============================================================
CREATE TABLE notifications (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    user_id             UUID NOT NULL REFERENCES users(id),
    notification_type   VARCHAR(50) NOT NULL,               -- 'regulatory_change','task_assigned','deadline_approaching','escalation'
    title               VARCHAR(500) NOT NULL,
    body                TEXT,
    entity_type         VARCHAR(100),
    entity_id           UUID,
    channel             VARCHAR(50) NOT NULL DEFAULT 'in_app', -- 'in_app','email','teams','slack'
    is_read             BOOLEAN NOT NULL DEFAULT FALSE,
    read_at             TIMESTAMPTZ,
    sent_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_org ON notifications(organisation_id);
CREATE INDEX idx_notifications_type ON notifications(notification_type);

-- ============================================================
-- HORIZON_SCAN_ALERTS
-- Forward-looking regulatory intelligence alerts
-- ============================================================
CREATE TABLE horizon_scan_alerts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID REFERENCES regulations(id),
    alert_type          VARCHAR(50) NOT NULL,               -- 'proposed_rule','consultation','draft_legislation','enforcement_trend'
    title               VARCHAR(1000) NOT NULL,
    summary             TEXT,
    source_url          VARCHAR(2048),
    expected_effective_date DATE,
    confidence_level    VARCHAR(20),                        -- 'confirmed','likely','possible','speculative'
    jurisdictions       UUID[] DEFAULT '{}',
    topics              UUID[] DEFAULT '{}',
    industries          UUID[] DEFAULT '{}',
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_hsa_type ON horizon_scan_alerts(alert_type);
CREATE INDEX idx_hsa_effective ON horizon_scan_alerts(expected_effective_date);
```

### 9. Integration Tables

```sql
-- ============================================================
-- CONTENT_SOURCES
-- Configuration for regulatory content feeds
-- ============================================================
CREATE TABLE content_sources (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(500) NOT NULL,
    source_type         VARCHAR(50) NOT NULL,               -- 'government_api','rss_feed','licensed_api','manual','scraper'
    provider            VARCHAR(200),                       -- 'federal_register','eur_lex','thomson_reuters','wolters_kluwer'
    endpoint_url        VARCHAR(2048),
    auth_method         VARCHAR(50),                        -- 'none','api_key','oauth2','basic'
    auth_credentials_ref VARCHAR(200),                      -- Reference to secrets manager
    poll_frequency_minutes INTEGER DEFAULT 60,
    jurisdictions       UUID[] DEFAULT '{}',                -- Jurisdictions this source covers
    last_polled_at      TIMESTAMPTZ,
    last_success_at     TIMESTAMPTZ,
    error_count         INTEGER NOT NULL DEFAULT 0,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- EXTERNAL_INTEGRATIONS
-- Connections to GRC platforms, ticketing systems, etc.
-- ============================================================
CREATE TABLE external_integrations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    integration_type    VARCHAR(50) NOT NULL,               -- 'servicenow','jira','salesforce','sap','teams','slack','email'
    name                VARCHAR(255) NOT NULL,
    endpoint_url        VARCHAR(2048),
    auth_method         VARCHAR(50),
    auth_credentials_ref VARCHAR(200),
    sync_direction      VARCHAR(20) NOT NULL DEFAULT 'push', -- 'push','pull','bidirectional'
    last_sync_at        TIMESTAMPTZ,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    configuration       JSONB DEFAULT '{}',                 -- Integration-specific settings
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ei_org ON external_integrations(organisation_id);
CREATE INDEX idx_ei_type ON external_integrations(integration_type);
```

---

## Key Relationships Summary

```
Jurisdiction (1) --< Regulatory Body (1) --< Regulation (1) --< Obligation
                                                    |                  |
                                    Regulation --|-- Impact Assessment  |
                                                    |                  |
                                                    v                  v
                                         Organisation           Obligation-Control Mapping
                                              |                        |
                                    Business Unit                   Control
                                              |                        |
                                           User                    Policy
                                              |
                                     Remediation Task
```

- **Regulation -> Obligation**: One regulation produces many obligations (1:N)
- **Obligation -> Control**: Many-to-many through obligation_control_mappings
- **Obligation -> Policy**: Many-to-many through obligation_policy_mappings
- **Regulation -> Impact Assessment**: One regulation per organisation produces one assessment (1:1 per org)
- **Impact Assessment -> Remediation Task**: One assessment can generate many tasks (1:N)
- **Obligation -> Remediation Task**: One obligation can generate many tasks (1:N)

---

## Pros and Cons

### Pros

1. **Referential integrity enforced at the database level.** Every obligation must reference a valid regulation. Every control mapping must reference both a valid obligation and a valid control. No orphaned records. This is critical for regulatory audit evidence where incomplete data chains are a compliance finding in themselves.

2. **Mature query patterns.** Complex compliance reports --- "show all obligations from DORA mapped to controls with gaps, grouped by business unit" --- translate naturally to SQL joins. Compliance teams need ad hoc reporting, and relational databases support this without pre-defining every query path.

3. **ACID transactions for workflow state machines.** Impact assessment workflows move through multiple stages with approvals. Each state transition must be atomic: update the workflow instance, record the step completion, update the assessment status, and write the audit log entry. PostgreSQL transactions guarantee all-or-nothing semantics.

4. **Row-level security for multi-tenant isolation.** PostgreSQL RLS policies can restrict data access at the row level by organisation_id, ensuring tenant data isolation without application-level filtering bugs.

5. **Proven at scale in regulated industries.** Financial institutions, healthcare providers, and government agencies have decades of experience operating PostgreSQL (and relational databases generally) within regulated environments. Tooling for backup, replication, encryption at rest, and audit logging is mature.

6. **pgvector for AI-native features.** The pgvector extension enables semantic similarity search on regulation and obligation embeddings within the same database, avoiding a separate vector store and the data consistency challenges that entails.

### Cons

1. **Schema rigidity for variable regulatory content.** Regulations from different jurisdictions have different metadata structures. A US Federal Register proposed rule has fields (comment period, docket number) that do not apply to an EU directive. Normalizing all possible metadata fields across all jurisdictions leads to wide, sparse tables or an explosion of nullable columns.

2. **Many-to-many relationship explosion.** The obligation-control-policy traceability matrix creates multiple join tables. Reporting queries that span the full traceability chain (regulation -> obligation -> control -> policy -> business unit) require 5+ joins, which can become performance-sensitive at scale.

3. **Audit log volume.** In an active RCM system processing thousands of regulatory changes per month, the audit_log table grows rapidly. Even with partitioning, the append-only pattern means this table dominates storage. Time-series databases or event stores handle this workload more naturally.

4. **Schema migrations in production.** Adding support for a new jurisdiction or regulatory framework often requires schema changes (new columns, new tables). In a relational model, these are DDL operations that must be coordinated carefully in production, especially with large tables.

5. **Limited expressiveness for regulatory hierarchies.** Recursive relationships (jurisdictions, topics, control hierarchies) require recursive CTEs in PostgreSQL. While functional, these are less natural than hierarchical or graph databases and can be performance-sensitive on deep trees.

6. **Full-text search limitations.** While PostgreSQL's tsvector/tsquery handles basic regulatory text search, it lacks the sophistication of dedicated search engines (Elasticsearch/OpenSearch) for features like multi-language analysis, relevance tuning, and faceted search across thousands of regulations.

---

## Technology Recommendations

| Component | Recommendation | Rationale |
|-----------|---------------|-----------|
| Primary database | PostgreSQL 16+ | ACID, RLS, pgvector, partitioning |
| Connection pooling | PgBouncer or Supavisor | Essential for multi-tenant connection management |
| Search | PostgreSQL tsvector for MVP; OpenSearch for production | OpenSearch adds faceted search, multi-language analysis |
| Vector embeddings | pgvector extension | Keeps embeddings co-located with source data |
| Caching | Redis | Session data, notification queues, rate limiting |
| Schema migrations | Liquibase or Flyway | Version-controlled, auditable DDL changes |
| Backup | pg_basebackup + WAL archiving | Point-in-time recovery for regulatory data |
| Monitoring | pg_stat_statements + Grafana | Query performance tracking |

---

## Migration and Scaling Considerations

### Initial Deployment (MVP)
- Single PostgreSQL instance with streaming replica for read scaling
- All tables in a single schema with organisation_id for logical tenancy
- Monthly partitioning on audit_log table only
- Estimated initial capacity: 50 organisations, 10,000 regulations, 100,000 obligations

### Growth Phase (v1.1 - v2.0)
- Read replicas for reporting and dashboard queries
- Partition regulations and obligations tables by year or jurisdiction
- Introduce connection pooling (PgBouncer) for efficient connection management
- Move full-text search to OpenSearch for production-grade regulatory text search
- Consider Citus extension for horizontal sharding by organisation_id if single-node limits are reached

### Enterprise Scale
- Schema-per-tenant isolation for enterprise customers with strict data residency requirements
- Multi-region PostgreSQL deployment with logical replication for data sovereignty (EU data stays in EU)
- Separate reporting database (materialized views or ETL to analytics warehouse) for complex compliance dashboards
- Archive historical audit log partitions to cold storage (S3 + Athena) after retention period

### Migration Path from Normalized Relational
- The normalized schema provides a clean foundation for migrating to hybrid models later. JSONB columns can be added to specific tables (regulations.metadata, controls.custom_fields) without restructuring existing normalized columns.
- If graph queries become a bottleneck for traceability analysis, a Neo4j shadow graph can be populated via CDC (change data capture) from PostgreSQL without abandoning the relational source of truth.
- Event sourcing can be layered on top by introducing an events table and treating the current normalized tables as read projections, enabling a gradual transition rather than a full rewrite.
