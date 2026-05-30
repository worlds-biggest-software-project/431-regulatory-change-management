# Data Model Suggestion 3: Hybrid Relational + Document (PostgreSQL JSONB)

> Project: Regulatory Change Management (431)
> Pattern: Normalized relational core with JSONB columns for flexible/variable data
> Database: PostgreSQL 16+ with native JSONB
> Generated: 2026-05-25

---

## Rationale

Regulatory change management sits at an intersection between structured workflow data and highly variable regulatory content. Some parts of the data model are inherently stable: users belong to organisations, obligations map to controls, impact assessments follow workflow stages. These benefit from strict relational constraints, foreign keys, and normalized tables.

Other parts of the data are inherently variable:

- **Regulatory metadata varies by jurisdiction.** A US Federal Register proposed rule has a docket number, comment period end date, and agency action type. An EU directive has a CELEX number, ELI identifier, and transposition deadline. An Australian APRA standard has a reporting standard number and prudential framework reference. No single set of columns covers all jurisdictions without becoming a 50-column sparse table.
- **Obligation attributes differ by regulation type.** A GDPR data processing obligation has fields for lawful basis, data categories, and processing purposes. A SOX internal control obligation has fields for control objectives, testing procedures, and material weakness indicators. These are structurally different.
- **AI extraction outputs evolve rapidly.** The fields produced by obligation extraction models change as models improve. Today the output includes confidence scores and source text references; tomorrow it may include reasoning traces, alternative interpretations, and cross-regulation citations. A JSONB column absorbs these changes without schema migrations.
- **Integration payloads are heterogeneous.** Data synced from ServiceNow, Jira, Salesforce, and other external systems has different schemas per integration. JSONB captures the external system's data structure without translation loss.
- **Assessment questionnaires are configurable.** Each organisation defines its own impact assessment questionnaire. The questions, answer types, scoring weights, and conditional logic vary. This is classic document-store territory.

The hybrid approach uses relational tables with strict foreign keys for the stable domain model (organisations, users, obligations, controls, workflows) and JSONB columns for the variable parts (jurisdiction-specific metadata, AI extraction payloads, configurable questionnaire definitions, external integration data). This avoids both the rigidity of pure relational and the query limitations of pure document stores, while staying within a single PostgreSQL database.

---

## Design Principles

1. **Indexed relational columns for everything that is queried, filtered, or joined.** Jurisdiction IDs, dates, statuses, and foreign keys are always typed columns.
2. **JSONB for variable attributes, extended metadata, and integration payloads.** Data that varies by context or changes structure over time goes into JSONB.
3. **JSON Schema validation via CHECK constraints.** JSONB columns are not unstructured free-for-alls. CHECK constraints validate required keys and value types.
4. **GIN indexes on JSONB for query performance.** Frequently queried JSONB paths get dedicated GIN or expression indexes.
5. **No JSONB for foreign key relationships.** Relationships between entities always use relational foreign keys, never references embedded in JSONB.

---

## Complete Schema Definition

### 1. Core Reference Tables (Fully Relational)

```sql
-- ============================================================
-- JURISDICTIONS
-- Stable reference data — fully relational
-- ============================================================
CREATE TABLE jurisdictions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id           UUID REFERENCES jurisdictions(id),
    code                VARCHAR(20) NOT NULL UNIQUE,
    name                VARCHAR(255) NOT NULL,
    jurisdiction_type   VARCHAR(50) NOT NULL,
    iso_country_code    CHAR(2),
    iso_subdivision     VARCHAR(10),
    timezone            VARCHAR(50),
    language_codes      VARCHAR(10)[] DEFAULT '{}',
    -- JSONB for jurisdiction-specific metadata that varies by type
    metadata            JSONB DEFAULT '{}',
    -- e.g., for EU: {"eu_member_state": true, "schengen": true}
    -- e.g., for US state: {"state_fips": "06", "has_comprehensive_privacy_law": true}
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdictions_parent ON jurisdictions(parent_id);
CREATE INDEX idx_jurisdictions_type ON jurisdictions(jurisdiction_type);
CREATE INDEX idx_jurisdictions_metadata ON jurisdictions USING GIN(metadata);

-- ============================================================
-- REGULATORY BODIES
-- ============================================================
CREATE TABLE regulatory_bodies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    name                VARCHAR(500) NOT NULL,
    abbreviation        VARCHAR(50),
    body_type           VARCHAR(50) NOT NULL,
    website_url         VARCHAR(2048),
    -- JSONB for variable feed configuration
    feed_config         JSONB DEFAULT '{}',
    -- e.g., {"rss_url": "...", "api_endpoint": "...", "api_auth": "oauth2", "poll_interval_minutes": 60}
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_reg_bodies_jurisdiction ON regulatory_bodies(jurisdiction_id);

-- ============================================================
-- REGULATORY TOPICS (Hierarchical taxonomy — fully relational)
-- ============================================================
CREATE TABLE regulatory_topics (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id           UUID REFERENCES regulatory_topics(id),
    code                VARCHAR(50) NOT NULL UNIQUE,
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    -- JSONB for taxonomy-specific properties
    properties          JSONB DEFAULT '{}',
    -- e.g., {"oscal_category": "AC", "nist_csf_function": "Protect"}
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_topics_parent ON regulatory_topics(parent_id);
CREATE INDEX idx_topics_properties ON regulatory_topics USING GIN(properties);

-- ============================================================
-- INDUSTRY VERTICALS
-- ============================================================
CREATE TABLE industry_verticals (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code                VARCHAR(20) NOT NULL UNIQUE,
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    naics_codes         VARCHAR(10)[] DEFAULT '{}',
    -- JSONB for industry-specific regulatory context
    regulatory_context  JSONB DEFAULT '{}',
    -- e.g., {"primary_regulators": ["SEC","FINRA","OCC"], "key_frameworks": ["SOX","DORA","Basel III"]}
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 2. Regulatory Content Tables (Hybrid: Relational Core + JSONB Metadata)

```sql
-- ============================================================
-- REGULATIONS
-- Core fields are relational; jurisdiction-specific metadata is JSONB
-- ============================================================
CREATE TABLE regulations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulatory_body_id  UUID NOT NULL REFERENCES regulatory_bodies(id),
    external_id         VARCHAR(500),

    -- Core relational fields (always present, always queried)
    title               VARCHAR(2000) NOT NULL,
    short_title         VARCHAR(500),
    regulation_type     VARCHAR(50) NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'active',
    summary             TEXT,
    publication_date    DATE,
    effective_date      DATE,
    expiry_date         DATE,
    urgency             VARCHAR(20) DEFAULT 'normal',
    source_language     VARCHAR(10),
    supersedes_id       UUID REFERENCES regulations(id),
    parent_regulation_id UUID REFERENCES regulations(id),

    -- ============================================================
    -- JSONB: Jurisdiction-specific metadata
    -- Structure varies by regulatory body type and jurisdiction
    -- ============================================================
    source_metadata     JSONB DEFAULT '{}',
    -- US Federal Register example:
    -- {
    --     "docket_number": "EPA-HQ-OAR-2023-0072",
    --     "document_number": "2026-01234",
    --     "agency_action": "Final Rule",
    --     "cfr_parts_affected": ["40 CFR Part 60"],
    --     "comment_period_end": "2026-08-15",
    --     "rin_number": "2060-AV67",
    --     "federal_register_volume": 91,
    --     "federal_register_page": 12345
    -- }
    --
    -- EU EUR-Lex example:
    -- {
    --     "celex_number": "32022R2554",
    --     "eli": "http://data.europa.eu/eli/reg/2022/2554/oj",
    --     "procedure_reference": "2020/0266(COD)",
    --     "legal_basis": "Article 114 TFEU",
    --     "transposition_deadline": "2025-01-17",
    --     "oj_series": "L",
    --     "oj_number": "333",
    --     "languages_available": ["en","fr","de","es","it"]
    -- }
    --
    -- UK FCA example:
    -- {
    --     "instrument_number": "FCA 2026/01",
    --     "handbook_sections_affected": ["SYSC 15A"],
    --     "consultation_paper": "CP24/23",
    --     "policy_statement": "PS25/01"
    -- }

    -- ============================================================
    -- JSONB: AI processing results
    -- Structure evolves as AI models improve
    -- ============================================================
    ai_analysis         JSONB DEFAULT '{}',
    -- {
    --     "classification": {
    --         "model": "claude-opus-4-2025-04-16",
    --         "timestamp": "2026-05-20T10:30:00Z",
    --         "confidence": 0.94,
    --         "topic_scores": [{"topic_id": "uuid", "score": 0.95}],
    --         "industry_scores": [{"industry_id": "uuid", "score": 0.88}],
    --         "urgency_assessment": "high",
    --         "reasoning": "Mandatory compliance deadline within 6 months..."
    --     },
    --     "summary_generation": {
    --         "model": "claude-opus-4-2025-04-16",
    --         "executive_summary": "...",
    --         "key_changes": ["...", "..."],
    --         "affected_entities": ["banks","insurance","asset_managers"]
    --     },
    --     "embedding": {
    --         "model": "text-embedding-3-large",
    --         "dimensions": 1536,
    --         "generated_at": "2026-05-20T10:31:00Z"
    --     }
    -- }

    -- ============================================================
    -- JSONB: Raw source data preserved
    -- Complete payload from the ingestion source for provenance
    -- ============================================================
    raw_source_data     JSONB DEFAULT '{}',

    -- Full-text search and vector
    full_text           TEXT,
    full_text_url       VARCHAR(2048),
    search_vector       TSVECTOR,
    embedding           VECTOR(1536),

    -- Timestamps
    ingested_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Standard relational indexes
CREATE INDEX idx_reg_body ON regulations(regulatory_body_id);
CREATE INDEX idx_reg_status ON regulations(status);
CREATE INDEX idx_reg_type ON regulations(regulation_type);
CREATE INDEX idx_reg_effective ON regulations(effective_date);
CREATE INDEX idx_reg_publication ON regulations(publication_date);
CREATE INDEX idx_reg_urgency ON regulations(urgency);
CREATE INDEX idx_reg_external ON regulations(external_id);
CREATE INDEX idx_reg_search ON regulations USING GIN(search_vector);
CREATE INDEX idx_reg_embedding ON regulations USING ivfflat(embedding vector_cosine_ops);

-- JSONB indexes for common query patterns
CREATE INDEX idx_reg_source_meta ON regulations USING GIN(source_metadata);
CREATE INDEX idx_reg_ai_analysis ON regulations USING GIN(ai_analysis);
-- Expression index for specific JSONB paths queried frequently
CREATE INDEX idx_reg_docket ON regulations ((source_metadata->>'docket_number'))
    WHERE source_metadata->>'docket_number' IS NOT NULL;
CREATE INDEX idx_reg_celex ON regulations ((source_metadata->>'celex_number'))
    WHERE source_metadata->>'celex_number' IS NOT NULL;
CREATE INDEX idx_reg_comment_period ON regulations ((source_metadata->>'comment_period_end'))
    WHERE source_metadata->>'comment_period_end' IS NOT NULL;

-- CHECK constraint for source_metadata validation
ALTER TABLE regulations ADD CONSTRAINT chk_source_metadata
    CHECK (jsonb_typeof(source_metadata) = 'object');

-- Full-text search trigger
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

CREATE TRIGGER trg_reg_search_vector
    BEFORE INSERT OR UPDATE OF title, short_title, summary, full_text
    ON regulations FOR EACH ROW EXECUTE FUNCTION update_regulation_search_vector();

-- ============================================================
-- REGULATION JURISDICTIONS (many-to-many — relational)
-- ============================================================
CREATE TABLE regulation_jurisdictions (
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    PRIMARY KEY (regulation_id, jurisdiction_id)
);

-- ============================================================
-- REGULATION TOPICS (many-to-many — relational)
-- ============================================================
CREATE TABLE regulation_topics (
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    topic_id            UUID NOT NULL REFERENCES regulatory_topics(id),
    relevance_score     NUMERIC(3,2),
    PRIMARY KEY (regulation_id, topic_id)
);

-- ============================================================
-- REGULATION INDUSTRIES (many-to-many — relational)
-- ============================================================
CREATE TABLE regulation_industries (
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    industry_id         UUID NOT NULL REFERENCES industry_verticals(id),
    PRIMARY KEY (regulation_id, industry_id)
);

-- ============================================================
-- REGULATION VERSIONS
-- Amendment history with JSONB diff
-- ============================================================
CREATE TABLE regulation_versions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID NOT NULL REFERENCES regulations(id) ON DELETE CASCADE,
    version_number      INTEGER NOT NULL,
    change_type         VARCHAR(50) NOT NULL,
    change_summary      TEXT,
    effective_date      DATE,
    publication_date    DATE,
    source_url          VARCHAR(2048),
    -- JSONB for structured diff that varies by regulation type
    change_details      JSONB DEFAULT '{}',
    -- {
    --     "sections_added": ["Article 17a"],
    --     "sections_modified": ["Article 5(2)", "Annex II"],
    --     "sections_removed": [],
    --     "text_diff_summary": "Added new third-party risk requirements...",
    --     "impact_magnitude": "substantial"
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (regulation_id, version_number)
);

CREATE INDEX idx_reg_versions_regulation ON regulation_versions(regulation_id);
```

### 3. Obligation Management (Hybrid)

```sql
-- ============================================================
-- OBLIGATIONS
-- Core fields relational; extraction details and type-specific
-- attributes in JSONB
-- ============================================================
CREATE TABLE obligations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID NOT NULL REFERENCES regulations(id),
    obligation_code     VARCHAR(100) NOT NULL,
    title               VARCHAR(1000) NOT NULL,
    description         TEXT NOT NULL,
    obligation_type     VARCHAR(50) NOT NULL,
    source_section      VARCHAR(200),
    status              VARCHAR(50) NOT NULL DEFAULT 'active',
    priority            VARCHAR(20) DEFAULT 'medium',
    compliance_deadline DATE,
    recurring_frequency VARCHAR(50),
    next_due_date       DATE,

    -- ============================================================
    -- JSONB: Type-specific obligation attributes
    -- Different regulation types produce obligations with different fields
    -- ============================================================
    type_attributes     JSONB DEFAULT '{}',
    -- GDPR data processing obligation:
    -- {
    --     "lawful_basis": "legitimate_interest",
    --     "data_categories": ["personal","sensitive"],
    --     "processing_purposes": ["fraud_detection","kyc"],
    --     "data_subject_rights": ["access","erasure","portability"],
    --     "cross_border_transfer": true,
    --     "dpia_required": true,
    --     "retention_period_months": 84
    -- }
    --
    -- SOX internal control obligation:
    -- {
    --     "control_objective": "Ensure completeness and accuracy of financial reporting",
    --     "assertion_type": "existence",
    --     "material_weakness_risk": "significant_deficiency",
    --     "testing_approach": "substantive",
    --     "key_control": true,
    --     "management_assertion": "completeness"
    -- }
    --
    -- DORA ICT risk obligation:
    -- {
    --     "ict_risk_category": "third_party",
    --     "resilience_testing_required": true,
    --     "testing_frequency": "annually",
    --     "critical_function": true,
    --     "incident_reporting_timeline_hours": 4,
    --     "supervisory_authority": "ECB"
    -- }

    -- ============================================================
    -- JSONB: AI extraction details
    -- Preserves the full AI analysis for provenance and review
    -- ============================================================
    extraction_details  JSONB DEFAULT '{}',
    -- {
    --     "method": "ai_extracted",
    --     "model": "claude-opus-4-2025-04-16",
    --     "confidence_score": 0.94,
    --     "source_text": "Financial entities shall establish and maintain...",
    --     "source_text_location": {"page": 42, "paragraph": 3},
    --     "alternative_interpretations": [
    --         {"interpretation": "...", "confidence": 0.72}
    --     ],
    --     "cross_references": [
    --         {"regulation_id": "uuid", "section": "Article 5", "relationship": "depends_on"}
    --     ],
    --     "extraction_timestamp": "2026-05-20T11:00:00Z",
    --     "reviewed_by": null,
    --     "review_timestamp": null
    -- }

    -- Embedding for semantic similarity
    embedding           VECTOR(1536),

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID,
    UNIQUE (regulation_id, obligation_code)
);

CREATE INDEX idx_oblig_regulation ON obligations(regulation_id);
CREATE INDEX idx_oblig_status ON obligations(status);
CREATE INDEX idx_oblig_type ON obligations(obligation_type);
CREATE INDEX idx_oblig_priority ON obligations(priority);
CREATE INDEX idx_oblig_deadline ON obligations(compliance_deadline);
CREATE INDEX idx_oblig_next_due ON obligations(next_due_date);
CREATE INDEX idx_oblig_embedding ON obligations USING ivfflat(embedding vector_cosine_ops);
CREATE INDEX idx_oblig_type_attrs ON obligations USING GIN(type_attributes);
CREATE INDEX idx_oblig_extraction ON obligations USING GIN(extraction_details);

-- Expression indexes for common type_attributes queries
CREATE INDEX idx_oblig_dpia ON obligations ((type_attributes->>'dpia_required'))
    WHERE type_attributes->>'dpia_required' IS NOT NULL;
CREATE INDEX idx_oblig_key_control ON obligations ((type_attributes->>'key_control'))
    WHERE type_attributes->>'key_control' IS NOT NULL;

-- ============================================================
-- OBLIGATION DEPENDENCIES (fully relational)
-- ============================================================
CREATE TABLE obligation_dependencies (
    parent_obligation_id UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    child_obligation_id  UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    dependency_type      VARCHAR(50) NOT NULL,
    notes               TEXT,
    PRIMARY KEY (parent_obligation_id, child_obligation_id),
    CHECK (parent_obligation_id != child_obligation_id)
);
```

### 4. Organisational Structure (Fully Relational)

```sql
-- ============================================================
-- ORGANISATIONS
-- ============================================================
CREATE TABLE organisations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(500) NOT NULL,
    slug                VARCHAR(100) NOT NULL UNIQUE,
    industry_id         UUID REFERENCES industry_verticals(id),
    subscription_tier   VARCHAR(50) DEFAULT 'standard',
    -- JSONB for configurable organisation settings
    settings            JSONB DEFAULT '{}',
    -- {
    --     "default_language": "en",
    --     "date_format": "DD/MM/YYYY",
    --     "fiscal_year_start_month": 1,
    --     "escalation_hours": 48,
    --     "ai_features_enabled": true,
    --     "sso_provider": "azure_ad",
    --     "notification_channels": ["email", "teams"],
    --     "data_residency": "eu-west-1"
    -- }
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- BUSINESS UNITS (fully relational hierarchy)
-- ============================================================
CREATE TABLE business_units (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    parent_id           UUID REFERENCES business_units(id),
    name                VARCHAR(255) NOT NULL,
    code                VARCHAR(50),
    description         TEXT,
    -- JSONB for BU-specific configuration
    config              JSONB DEFAULT '{}',
    -- {"risk_appetite": "moderate", "primary_jurisdictions": ["US","EU"], "auto_assign_topics": ["data_privacy","cybersecurity"]}
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bu_org ON business_units(organisation_id);
CREATE INDEX idx_bu_parent ON business_units(parent_id);

-- ============================================================
-- USERS (fully relational)
-- ============================================================
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    email               VARCHAR(320) NOT NULL,
    display_name        VARCHAR(255) NOT NULL,
    job_title           VARCHAR(255),
    business_unit_id    UUID REFERENCES business_units(id),
    role                VARCHAR(50) NOT NULL DEFAULT 'viewer',
    -- JSONB for user preferences and profile
    preferences         JSONB DEFAULT '{}',
    -- {"notification_preferences": {"email": true, "in_app": true, "teams": false}, "dashboard_layout": "compact", "timezone": "America/New_York"}
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at       TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_bu ON users(business_unit_id);
CREATE INDEX idx_users_role ON users(role);
```

### 5. Control Framework (Hybrid)

```sql
-- ============================================================
-- CONTROL FRAMEWORKS
-- ============================================================
CREATE TABLE control_frameworks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID REFERENCES organisations(id),
    name                VARCHAR(500) NOT NULL,
    version             VARCHAR(50),
    framework_type      VARCHAR(50) NOT NULL,
    source_standard     VARCHAR(100),
    description         TEXT,
    -- JSONB for framework-specific configuration
    framework_config    JSONB DEFAULT '{}',
    -- OSCAL integration:
    -- {
    --     "oscal_catalog_url": "https://pages.nist.gov/OSCAL/resources/...",
    --     "oscal_profile": "moderate",
    --     "control_families": ["AC","AU","CA","CM","CP"],
    --     "last_oscal_sync": "2026-05-01T00:00:00Z"
    -- }
    -- Custom framework:
    -- {
    --     "risk_rating_scale": {"min": 1, "max": 5, "labels": {"1": "Very Low", "5": "Critical"}},
    --     "testing_methodology": "combined",
    --     "evidence_requirements": {"min_evidence_per_control": 2}
    -- }
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cf_org ON control_frameworks(organisation_id);

-- ============================================================
-- CONTROLS
-- ============================================================
CREATE TABLE controls (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    framework_id        UUID NOT NULL REFERENCES control_frameworks(id) ON DELETE CASCADE,
    parent_id           UUID REFERENCES controls(id),
    control_code        VARCHAR(100) NOT NULL,
    title               VARCHAR(1000) NOT NULL,
    description         TEXT,
    control_type        VARCHAR(50),
    implementation_status VARCHAR(50) DEFAULT 'not_implemented',
    owner_user_id       UUID REFERENCES users(id),
    testing_frequency   VARCHAR(50),
    last_tested_at      TIMESTAMPTZ,

    -- JSONB for control-specific testing details and evidence
    testing_details     JSONB DEFAULT '{}',
    -- {
    --     "test_procedures": [
    --         {"step": 1, "description": "Verify access review was performed", "evidence_type": "screenshot"},
    --         {"step": 2, "description": "Confirm all exceptions were resolved", "evidence_type": "document"}
    --     ],
    --     "last_test_result": "effective",
    --     "test_exceptions": [],
    --     "compensating_controls": ["AC-3", "AC-6"],
    --     "automation_status": "partially_automated",
    --     "key_risk_indicators": [
    --         {"kri": "Failed login attempts > 100/day", "threshold": 100, "current_value": 23}
    --     ]
    -- }

    -- JSONB for OSCAL mapping data
    oscal_data          JSONB DEFAULT '{}',
    -- {
    --     "oscal_control_id": "ac-2",
    --     "oscal_catalog": "NIST_SP-800-53_rev5",
    --     "parameters": [
    --         {"id": "ac-2_prm_1", "value": "quarterly"}
    --     ],
    --     "enhancements": ["ac-2.1", "ac-2.3"],
    --     "related_controls": ["ac-3", "ac-6", "ia-4"]
    -- }

    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (framework_id, control_code)
);

CREATE INDEX idx_controls_framework ON controls(framework_id);
CREATE INDEX idx_controls_parent ON controls(parent_id);
CREATE INDEX idx_controls_owner ON controls(owner_user_id);
CREATE INDEX idx_controls_status ON controls(implementation_status);
CREATE INDEX idx_controls_testing ON controls USING GIN(testing_details);
CREATE INDEX idx_controls_oscal ON controls USING GIN(oscal_data);

-- ============================================================
-- POLICIES
-- ============================================================
CREATE TABLE policies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    title               VARCHAR(1000) NOT NULL,
    policy_code         VARCHAR(100),
    version             VARCHAR(50) NOT NULL DEFAULT '1.0',
    status              VARCHAR(50) NOT NULL DEFAULT 'draft',
    summary             TEXT,
    content             TEXT,
    document_url        VARCHAR(2048),
    owner_user_id       UUID REFERENCES users(id),
    approver_user_id    UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,
    effective_date      DATE,
    review_date         DATE,
    -- JSONB for policy metadata and version history
    policy_metadata     JSONB DEFAULT '{}',
    -- {
    --     "document_type": "policy",
    --     "classification": "internal",
    --     "applicable_jurisdictions": ["US", "EU"],
    --     "applicable_business_units": ["uuid1", "uuid2"],
    --     "version_history": [
    --         {"version": "1.0", "date": "2025-01-15", "author": "uuid", "change_summary": "Initial publication"},
    --         {"version": "1.1", "date": "2026-03-20", "author": "uuid", "change_summary": "Updated for DORA compliance"}
    --     ],
    --     "approval_chain": [
    --         {"role": "policy_owner", "user_id": "uuid", "approved_at": "2026-03-18"},
    --         {"role": "legal_review", "user_id": "uuid", "approved_at": "2026-03-19"},
    --         {"role": "cco", "user_id": "uuid", "approved_at": "2026-03-20"}
    --     ]
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organisation_id);
CREATE INDEX idx_policies_status ON policies(status);
CREATE INDEX idx_policies_owner ON policies(owner_user_id);
CREATE INDEX idx_policies_review ON policies(review_date);
CREATE INDEX idx_policies_metadata ON policies USING GIN(policy_metadata);
```

### 6. Traceability Mappings (Fully Relational)

```sql
-- ============================================================
-- OBLIGATION_CONTROL_MAPPINGS (relational join table)
-- ============================================================
CREATE TABLE obligation_control_mappings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    obligation_id       UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    control_id          UUID NOT NULL REFERENCES controls(id) ON DELETE CASCADE,
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    mapping_status      VARCHAR(50) NOT NULL DEFAULT 'proposed',
    coverage_assessment VARCHAR(50) DEFAULT 'unknown',
    notes               TEXT,
    mapped_by           UUID REFERENCES users(id),
    confirmed_by        UUID REFERENCES users(id),
    confirmed_at        TIMESTAMPTZ,
    -- JSONB for mapping analysis details
    analysis            JSONB DEFAULT '{}',
    -- {
    --     "ai_suggested": true,
    --     "ai_confidence": 0.87,
    --     "coverage_details": {
    --         "addressed_requirements": ["data encryption at rest", "key management"],
    --         "gap_areas": ["encryption in transit for third-party connections"],
    --         "remediation_needed": true
    --     }
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (obligation_id, control_id, organisation_id)
);

CREATE INDEX idx_ocm_obligation ON obligation_control_mappings(obligation_id);
CREATE INDEX idx_ocm_control ON obligation_control_mappings(control_id);
CREATE INDEX idx_ocm_org ON obligation_control_mappings(organisation_id);
CREATE INDEX idx_ocm_coverage ON obligation_control_mappings(coverage_assessment);

-- ============================================================
-- OBLIGATION_POLICY_MAPPINGS (relational join table)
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
```

### 7. Impact Assessment and Workflows (Hybrid)

```sql
-- ============================================================
-- IMPACT ASSESSMENTS
-- Core workflow fields relational; questionnaire and AI results in JSONB
-- ============================================================
CREATE TABLE impact_assessments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id       UUID NOT NULL REFERENCES regulations(id),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    assessment_code     VARCHAR(100) NOT NULL,
    title               VARCHAR(1000) NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'pending',
    priority            VARCHAR(20) DEFAULT 'medium',
    overall_impact      VARCHAR(50),
    due_date            DATE,
    assigned_to         UUID REFERENCES users(id),
    reviewed_by         UUID REFERENCES users(id),
    approved_by         UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,

    -- ============================================================
    -- JSONB: AI-generated analysis
    -- ============================================================
    ai_assessment       JSONB DEFAULT '{}',
    -- {
    --     "model": "claude-opus-4-2025-04-16",
    --     "generated_at": "2026-05-20T10:30:00Z",
    --     "impact_score": 87.5,
    --     "overall_impact": "high",
    --     "impact_summary": "This regulation requires significant changes...",
    --     "affected_areas": [
    --         {"business_unit": "IT Operations", "impact": "high", "reason": "ICT risk framework overhaul required"},
    --         {"business_unit": "Vendor Management", "impact": "critical", "reason": "Third-party oversight gaps"}
    --     ],
    --     "scoring_factors": {
    --         "operational": 0.9, "financial": 0.7, "reputational": 0.5,
    --         "deadline_urgency": 0.85, "jurisdictional_reach": 0.8
    --     },
    --     "similar_past_assessments": [
    --         {"assessment_id": "uuid", "title": "...", "similarity": 0.82}
    --     ],
    --     "recommended_actions": ["Update ICT risk policy", "Review vendor contracts", "Conduct resilience testing"]
    -- }

    -- ============================================================
    -- JSONB: Questionnaire definition and responses
    -- Embeds the full questionnaire within the assessment
    -- ============================================================
    questionnaire       JSONB DEFAULT '{}',
    -- {
    --     "template_id": "uuid",
    --     "template_name": "Standard Impact Assessment v2",
    --     "questions": [
    --         {
    --             "id": "q1",
    --             "text": "Does this regulation apply to your business unit?",
    --             "type": "yes_no",
    --             "category": "applicability",
    --             "required": true,
    --             "weight": 1.0,
    --             "conditional_on": null
    --         },
    --         {
    --             "id": "q2",
    --             "text": "What is the estimated operational impact (1-5)?",
    --             "type": "scale_1_5",
    --             "category": "operational",
    --             "required": true,
    --             "weight": 2.0,
    --             "conditional_on": {"question": "q1", "answer": "yes"}
    --         }
    --     ],
    --     "responses": {
    --         "bu-uuid-1": {
    --             "respondent_id": "uuid",
    --             "responded_at": "2026-05-22T10:15:00Z",
    --             "answers": {
    --                 "q1": {"value": "yes", "notes": "Directly applicable to trading operations"},
    --                 "q2": {"value": 4, "notes": "Significant system changes needed"}
    --             },
    --             "aggregate_score": 4.2
    --         },
    --         "bu-uuid-2": {
    --             "respondent_id": "uuid",
    --             "responded_at": "2026-05-23T14:00:00Z",
    --             "answers": {
    --                 "q1": {"value": "no", "notes": "Not applicable to retail banking"}
    --             },
    --             "aggregate_score": 0
    --         }
    --     }
    -- }

    -- ============================================================
    -- JSONB: Human review summary and decisions
    -- ============================================================
    review_details      JSONB DEFAULT '{}',
    -- {
    --     "human_summary": "Significant impact on IT operations and vendor management...",
    --     "estimated_effort_hours": 240,
    --     "estimated_cost": {"amount": 150000, "currency": "USD"},
    --     "remediation_plan": "Three-phase implementation: 1) Policy update, 2) System changes, 3) Testing",
    --     "timeline": {"start": "2026-06-01", "end": "2026-12-31"},
    --     "risk_acceptance": null,
    --     "exceptions_requested": []
    -- }

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (regulation_id, organisation_id, assessment_code)
);

CREATE INDEX idx_ia_regulation ON impact_assessments(regulation_id);
CREATE INDEX idx_ia_org ON impact_assessments(organisation_id);
CREATE INDEX idx_ia_status ON impact_assessments(status);
CREATE INDEX idx_ia_priority ON impact_assessments(priority);
CREATE INDEX idx_ia_assigned ON impact_assessments(assigned_to);
CREATE INDEX idx_ia_due ON impact_assessments(due_date);
CREATE INDEX idx_ia_ai ON impact_assessments USING GIN(ai_assessment);

-- ============================================================
-- WORKFLOW TEMPLATES (hybrid: relational structure + JSONB config)
-- ============================================================
CREATE TABLE workflow_templates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    name                VARCHAR(255) NOT NULL,
    workflow_type       VARCHAR(50) NOT NULL,
    description         TEXT,
    -- JSONB for the complete workflow definition
    workflow_definition JSONB NOT NULL,
    -- {
    --     "stages": [
    --         {
    --             "id": "stage-1",
    --             "name": "AI Triage",
    --             "type": "auto_action",
    --             "order": 1,
    --             "action": "ai_impact_score",
    --             "auto_advance": true,
    --             "advance_condition": {"ai_score_above": 0}
    --         },
    --         {
    --             "id": "stage-2",
    --             "name": "Business Unit Review",
    --             "type": "review",
    --             "order": 2,
    --             "assignee_role": "business_owner",
    --             "sla_hours": 72,
    --             "auto_escalate": true,
    --             "escalation_role": "compliance_officer",
    --             "required_responses": "all_affected_units"
    --         },
    --         {
    --             "id": "stage-3",
    --             "name": "Compliance Review",
    --             "type": "approval",
    --             "order": 3,
    --             "assignee_role": "compliance_officer",
    --             "sla_hours": 48,
    --             "approval_type": "single",
    --             "rejection_returns_to": "stage-2"
    --         },
    --         {
    --             "id": "stage-4",
    --             "name": "Executive Approval",
    --             "type": "approval",
    --             "order": 4,
    --             "assignee_role": "admin",
    --             "sla_hours": 120,
    --             "conditional": {"only_if": {"overall_impact": ["high", "critical"]}}
    --         }
    --     ],
    --     "notifications": {
    --         "on_stage_start": true,
    --         "on_sla_warning": true,
    --         "sla_warning_hours_before": 8,
    --         "on_completion": true,
    --         "channels": ["email", "in_app"]
    --     }
    -- }
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wt_org ON workflow_templates(organisation_id);
CREATE INDEX idx_wt_type ON workflow_templates(workflow_type);

-- ============================================================
-- WORKFLOW INSTANCES (relational tracking + JSONB state)
-- ============================================================
CREATE TABLE workflow_instances (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id         UUID NOT NULL REFERENCES workflow_templates(id),
    entity_type         VARCHAR(50) NOT NULL,
    entity_id           UUID NOT NULL,
    current_stage_id    VARCHAR(100),                       -- References stage.id in template JSONB
    status              VARCHAR(50) NOT NULL DEFAULT 'active',
    -- JSONB for full workflow execution history
    execution_log       JSONB DEFAULT '[]',
    -- [
    --     {
    --         "stage_id": "stage-1",
    --         "stage_name": "AI Triage",
    --         "started_at": "2026-05-20T10:30:00Z",
    --         "completed_at": "2026-05-20T10:30:05Z",
    --         "action": "auto_advanced",
    --         "result": {"ai_score": 87.5}
    --     },
    --     {
    --         "stage_id": "stage-2",
    --         "stage_name": "Business Unit Review",
    --         "started_at": "2026-05-20T10:30:05Z",
    --         "completed_at": "2026-05-22T16:00:00Z",
    --         "completed_by": "uuid",
    --         "action": "approved",
    --         "comments": "Impact confirmed"
    --     }
    -- ]
    started_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wi_template ON workflow_instances(template_id);
CREATE INDEX idx_wi_entity ON workflow_instances(entity_type, entity_id);
CREATE INDEX idx_wi_status ON workflow_instances(status);
```

### 8. Task and Remediation (Hybrid)

```sql
-- ============================================================
-- REMEDIATION TASKS
-- Core fields relational; integration sync data in JSONB
-- ============================================================
CREATE TABLE remediation_tasks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    assessment_id       UUID REFERENCES impact_assessments(id),
    obligation_id       UUID REFERENCES obligations(id),
    title               VARCHAR(1000) NOT NULL,
    description         TEXT,
    task_type           VARCHAR(50) NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'open',
    priority            VARCHAR(20) DEFAULT 'medium',
    assigned_to         UUID REFERENCES users(id),
    assigned_by         UUID REFERENCES users(id),
    due_date            DATE,
    completed_at        TIMESTAMPTZ,
    estimated_hours     NUMERIC(6,1),
    actual_hours        NUMERIC(6,1),
    escalation_count    INTEGER NOT NULL DEFAULT 0,
    last_escalated_at   TIMESTAMPTZ,

    -- ============================================================
    -- JSONB: External integration sync state
    -- Captures the foreign system's representation of this task
    -- ============================================================
    external_sync       JSONB DEFAULT '{}',
    -- Jira sync:
    -- {
    --     "system": "jira",
    --     "ticket_id": "COMP-1234",
    --     "ticket_url": "https://company.atlassian.net/browse/COMP-1234",
    --     "project_key": "COMP",
    --     "jira_status": "In Progress",
    --     "jira_assignee": "jane.doe@company.com",
    --     "last_synced_at": "2026-05-22T16:00:00Z",
    --     "sync_direction": "bidirectional",
    --     "field_mappings": {"status": "status", "assignee": "assigned_to", "due_date": "due_date"}
    -- }
    --
    -- ServiceNow sync:
    -- {
    --     "system": "servicenow",
    --     "sys_id": "abc123def456",
    --     "number": "REQ0012345",
    --     "url": "https://company.service-now.com/nav_to.do?uri=sc_req_item.do?sys_id=abc123",
    --     "state": "2",
    --     "state_label": "In Progress",
    --     "last_synced_at": "2026-05-22T16:00:00Z"
    -- }

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tasks_org ON remediation_tasks(organisation_id);
CREATE INDEX idx_tasks_assessment ON remediation_tasks(assessment_id);
CREATE INDEX idx_tasks_obligation ON remediation_tasks(obligation_id);
CREATE INDEX idx_tasks_status ON remediation_tasks(status);
CREATE INDEX idx_tasks_assigned ON remediation_tasks(assigned_to);
CREATE INDEX idx_tasks_due ON remediation_tasks(due_date);
CREATE INDEX idx_tasks_sync ON remediation_tasks USING GIN(external_sync);
-- Expression index for external ticket lookup
CREATE INDEX idx_tasks_ext_ticket ON remediation_tasks ((external_sync->>'ticket_id'))
    WHERE external_sync->>'ticket_id' IS NOT NULL;

-- ============================================================
-- TASK COMMENTS (fully relational)
-- ============================================================
CREATE TABLE task_comments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id             UUID NOT NULL REFERENCES remediation_tasks(id) ON DELETE CASCADE,
    author_id           UUID NOT NULL REFERENCES users(id),
    comment_text        TEXT NOT NULL,
    is_internal         BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tc_task ON task_comments(task_id);

-- ============================================================
-- EVIDENCE ATTACHMENTS (relational + JSONB metadata)
-- ============================================================
CREATE TABLE evidence_attachments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type         VARCHAR(50) NOT NULL,               -- 'task','control','obligation','assessment'
    entity_id           UUID NOT NULL,
    filename            VARCHAR(500) NOT NULL,
    content_type        VARCHAR(200),
    file_size_bytes     BIGINT,
    storage_path        VARCHAR(2048) NOT NULL,
    uploaded_by         UUID NOT NULL REFERENCES users(id),
    -- JSONB for document metadata that varies by evidence type
    document_metadata   JSONB DEFAULT '{}',
    -- {
    --     "document_type": "test_evidence",
    --     "classification": "confidential",
    --     "retention_until": "2031-12-31",
    --     "hash_sha256": "abc123...",
    --     "extracted_text_available": true,
    --     "ai_summary": "Screenshot showing access review completion..."
    -- }
    uploaded_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ea_entity ON evidence_attachments(entity_type, entity_id);
CREATE INDEX idx_ea_metadata ON evidence_attachments USING GIN(document_metadata);
```

### 9. Audit Trail and Reporting (Relational + JSONB)

```sql
-- ============================================================
-- AUDIT LOG
-- Structured relational fields for querying + JSONB for variable detail
-- ============================================================
CREATE TABLE audit_log (
    id                  BIGSERIAL PRIMARY KEY,
    organisation_id     UUID NOT NULL,
    user_id             UUID,
    action              VARCHAR(100) NOT NULL,
    entity_type         VARCHAR(100) NOT NULL,
    entity_id           UUID NOT NULL,
    -- JSONB for change details that vary by entity type
    change_details      JSONB DEFAULT '{}',
    -- {
    --     "old_values": {"status": "pending", "priority": "medium"},
    --     "new_values": {"status": "in_progress", "priority": "high"},
    --     "changed_fields": ["status", "priority"],
    --     "additional_context": {
    --         "workflow_stage": "Business Unit Review",
    --         "triggered_by": "manual"
    --     }
    -- }
    ip_address          INET,
    user_agent          VARCHAR(500),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_log_2026_01 PARTITION OF audit_log
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
-- ... monthly partitions

CREATE INDEX idx_al_org ON audit_log(organisation_id);
CREATE INDEX idx_al_user ON audit_log(user_id);
CREATE INDEX idx_al_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_al_action ON audit_log(action);
CREATE INDEX idx_al_created ON audit_log(created_at);
CREATE INDEX idx_al_details ON audit_log USING GIN(change_details);

-- ============================================================
-- CONTENT SOURCES (relational + JSONB config)
-- ============================================================
CREATE TABLE content_sources (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(500) NOT NULL,
    source_type         VARCHAR(50) NOT NULL,
    provider            VARCHAR(200),
    endpoint_url        VARCHAR(2048),
    -- JSONB for source-specific configuration
    source_config       JSONB NOT NULL DEFAULT '{}',
    -- Federal Register API:
    -- {
    --     "auth_method": "none",
    --     "poll_frequency_minutes": 60,
    --     "document_types": ["proposed_rule", "rule", "notice"],
    --     "agencies": ["SEC", "EPA", "FDIC"],
    --     "date_range_days": 30,
    --     "rate_limit_per_second": 10,
    --     "response_format": "json"
    -- }
    --
    -- Thomson Reuters API:
    -- {
    --     "auth_method": "oauth2",
    --     "auth_credentials_ref": "vault://rcm/tr-api-credentials",
    --     "poll_frequency_minutes": 30,
    --     "subscription_topics": ["banking_regulation", "capital_markets"],
    --     "jurisdictions": ["US", "UK", "EU"],
    --     "content_format": "xml",
    --     "enrichment_level": "full"
    -- }
    jurisdictions       UUID[] DEFAULT '{}',
    last_polled_at      TIMESTAMPTZ,
    last_success_at     TIMESTAMPTZ,
    error_count         INTEGER NOT NULL DEFAULT 0,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- EXTERNAL INTEGRATIONS (relational + JSONB config)
-- ============================================================
CREATE TABLE external_integrations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL REFERENCES organisations(id),
    integration_type    VARCHAR(50) NOT NULL,
    name                VARCHAR(255) NOT NULL,
    sync_direction      VARCHAR(20) NOT NULL DEFAULT 'push',
    -- JSONB for integration-specific configuration
    integration_config  JSONB NOT NULL DEFAULT '{}',
    -- {
    --     "endpoint_url": "https://company.atlassian.net",
    --     "auth_method": "oauth2",
    --     "auth_credentials_ref": "vault://rcm/jira-oauth",
    --     "project_key": "COMP",
    --     "issue_type": "Task",
    --     "field_mappings": {
    --         "title": "summary",
    --         "description": "description",
    --         "priority": "priority",
    --         "status": {"open": "To Do", "in_progress": "In Progress", "completed": "Done"},
    --         "assigned_to": "assignee",
    --         "due_date": "duedate"
    --     },
    --     "sync_frequency_minutes": 5,
    --     "webhook_url": "https://rcm.example.com/webhooks/jira",
    --     "webhook_secret_ref": "vault://rcm/jira-webhook-secret"
    -- }
    last_sync_at        TIMESTAMPTZ,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ei_org ON external_integrations(organisation_id);
CREATE INDEX idx_ei_type ON external_integrations(integration_type);
```

---

## Query Examples: JSONB in Action

### Find regulations with DPIA requirements in their obligations

```sql
SELECT r.title, o.obligation_code, o.title,
       o.type_attributes->>'lawful_basis' AS lawful_basis,
       o.type_attributes->>'retention_period_months' AS retention_months
FROM obligations o
JOIN regulations r ON o.regulation_id = r.id
WHERE o.type_attributes->>'dpia_required' = 'true'
  AND o.status = 'active'
ORDER BY o.compliance_deadline;
```

### Search regulations by jurisdiction-specific identifiers

```sql
-- Find by CELEX number (EU)
SELECT * FROM regulations WHERE source_metadata->>'celex_number' = '32022R2554';

-- Find by Federal Register docket (US)
SELECT * FROM regulations WHERE source_metadata->>'docket_number' = 'EPA-HQ-OAR-2023-0072';

-- Find all with open comment periods
SELECT id, title, source_metadata->>'comment_period_end' AS comment_deadline
FROM regulations
WHERE (source_metadata->>'comment_period_end')::date > CURRENT_DATE
  AND status = 'proposed'
ORDER BY (source_metadata->>'comment_period_end')::date;
```

### Get AI analysis with confidence filtering

```sql
SELECT r.title, r.urgency,
       r.ai_analysis->'classification'->>'confidence' AS ai_confidence,
       r.ai_analysis->'summary_generation'->>'executive_summary' AS ai_summary
FROM regulations r
WHERE (r.ai_analysis->'classification'->>'confidence')::numeric > 0.8
  AND r.publication_date > CURRENT_DATE - INTERVAL '30 days'
ORDER BY r.publication_date DESC;
```

### Questionnaire response aggregation from JSONB

```sql
SELECT ia.assessment_code, ia.title,
       bu.name AS business_unit,
       resp.value->>'aggregate_score' AS score
FROM impact_assessments ia,
     jsonb_each(ia.questionnaire->'responses') AS resp(bu_id, value)
JOIN business_units bu ON bu.id = resp.bu_id::uuid
WHERE ia.status = 'in_progress'
  AND ia.organisation_id = 'org-uuid'
ORDER BY (resp.value->>'aggregate_score')::numeric DESC;
```

---

## Pros and Cons

### Pros

1. **Best fit for the domain's variable data problem.** The single biggest data modeling challenge in RCM is that regulatory content from different jurisdictions has fundamentally different metadata structures. JSONB handles this naturally without 50 nullable columns or entity-attribute-value anti-patterns. A US Federal Register rule and an EU directive coexist in the same table with their jurisdiction-specific metadata in source_metadata JSONB, while sharing the same relational columns for title, dates, status, and foreign keys.

2. **Schema evolution without downtime.** When the AI model adds a new field to its obligation extraction output (e.g., "reasoning_trace" or "cross_regulation_citations"), the extraction_details JSONB column absorbs it instantly. No ALTER TABLE, no migration, no deployment. In a domain where AI capabilities evolve quarterly, this is a significant operational advantage.

3. **Single database, single transaction.** Unlike polyglot persistence approaches (PostgreSQL + MongoDB + Elasticsearch), the hybrid model keeps everything in PostgreSQL. Relational data and JSONB data participate in the same ACID transactions. When an obligation is created with its type-specific attributes, the entire operation is atomic. No distributed transaction complexity.

4. **Full relational integrity where it matters.** Foreign keys between obligations and regulations, controls and frameworks, users and organisations --- all enforced by the database. The JSONB columns complement the relational structure rather than replacing it. You get the safety of referential integrity for relationships and the flexibility of documents for attributes.

5. **Progressive query optimization.** Start with GIN indexes on JSONB columns for general queries. As usage patterns emerge, add expression indexes on specific JSONB paths (e.g., `source_metadata->>'docket_number'`). This is more efficient than pre-creating indexes for every possible attribute.

6. **Configurable workflows without code changes.** The workflow_definition JSONB column in workflow_templates allows each organisation to define custom multi-stage approval processes without schema changes. Adding a new workflow stage, changing SLA hours, or adding conditional logic is a JSONB update, not a DDL operation.

### Cons

1. **JSONB columns can become unstructured dumping grounds.** Without discipline, JSONB columns accumulate undocumented fields that no one understands. The source_metadata column could end up with inconsistent key names across different content sources (e.g., "docketNumber" vs "docket_number" vs "docket_no"). JSON Schema validation via CHECK constraints mitigates this but does not eliminate it.

2. **JSONB query performance is lower than typed columns.** Querying `(source_metadata->>'comment_period_end')::date > CURRENT_DATE` is slower than querying a native DATE column because of the text extraction and type cast. For frequently queried JSONB paths, expression indexes help but add write overhead and index maintenance complexity.

3. **Reporting tool compatibility is limited.** Business intelligence tools (Tableau, Power BI, Metabase) handle relational columns natively but require custom configuration or SQL views to extract JSONB fields. Board-ready compliance reports that need data from JSONB columns require SQL views or materialised views that flatten the JSONB into relational columns.

4. **Type safety is weaker in JSONB.** A JSONB field that should contain a date can silently contain a string, null, or an object. PostgreSQL's CHECK constraints can validate structure, but the validation is less comprehensive than column-level type constraints. Application-layer validation becomes essential.

5. **ORM support varies.** Some ORMs (Django, SQLAlchemy, Prisma) have good JSONB support; others treat JSONB as opaque blobs. The application framework must be chosen with JSONB query support in mind, and team members need to understand JSONB operators (`->`, `->>`, `@>`, `?`).

6. **Migration complexity for JSONB structure changes.** While adding new JSONB fields requires no migration, changing existing JSONB field names or restructuring nested JSONB objects across millions of rows requires data migration scripts that parse and rewrite JSONB. This is more complex than an ALTER TABLE RENAME COLUMN.

---

## Technology Recommendations

| Component | Recommendation | Rationale |
|-----------|---------------|-----------|
| Primary database | PostgreSQL 16+ | JSONB, GIN indexes, pgvector, RLS, partitioning |
| ORM / query builder | Prisma, SQLAlchemy, or Drizzle | All have strong JSONB query support |
| JSONB validation | pg_jsonschema extension or CHECK constraints | Prevent unstructured data drift |
| Search | PostgreSQL tsvector + OpenSearch | tsvector for MVP; OpenSearch for multi-language at scale |
| Vector search | pgvector | Co-located with JSONB data for efficient hybrid queries |
| Caching | Redis | Dashboard metrics, session state |
| BI layer | dbt + materialised views | Flatten JSONB into relational views for reporting tools |
| Schema docs | JSON Schema definitions per JSONB column | Document expected structures in version control |

---

## Migration and Scaling Considerations

### Initial Deployment (MVP)
- Single PostgreSQL instance with all JSONB columns
- GIN indexes on the most-queried JSONB columns (source_metadata, ai_analysis)
- JSON Schema documentation for each JSONB column in the codebase (not enforced initially)
- Estimated: handles 50 organisations, 10,000 regulations comfortably

### Growth Phase (v1.1 - v2.0)
- Add expression indexes for frequently queried JSONB paths
- Introduce pg_jsonschema CHECK constraints for critical JSONB columns
- Create materialised views flattening JSONB into relational columns for BI tools
- Partition audit_log and regulations tables
- Add OpenSearch for full-text regulatory search with facets

### Enterprise Scale
- dbt pipeline transforming JSONB into analytics-ready dimensional models
- Schema-per-tenant for enterprise customers needing data isolation
- Multi-region with logical replication for data residency
- JSONB column splitting: if a specific JSONB field becomes a high-frequency filter/join target (e.g., "docket_number"), promote it to a proper relational column with a backfill migration. This is the natural evolution of the hybrid model.

### Migration from Hybrid to Specialised Models
- The hybrid model is the most flexible starting point. From here:
  - **To pure relational**: Promote JSONB fields to columns as patterns stabilise. This is a series of ALTER TABLE ADD COLUMN + UPDATE + ALTER TABLE DROP COLUMN operations.
  - **To event-sourced**: Add an events table alongside the hybrid tables. Existing JSONB change_details in the audit_log is already close to an event payload.
  - **To graph**: Extract the obligation-control-policy traceability mappings into a Neo4j knowledge graph via CDC, keeping the hybrid model as the operational store.

The hybrid model minimises premature commitment while providing a clear upgrade path in any direction as the domain understanding deepens.
